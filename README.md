# WMP-OBS-overlay
Shows the current song titled being played by wmp in your obs stream 


# Instructions

## Setup

1. Install Python 3.10+ on Windows, then run: `pip install winsdk`
2. Save the code below as nowplaying.py and run `python nowplaying.py`
3. In OBS, add a Browser source with URL http://localhost:8765/, width 800, height 120. Leave the background transparent.

nowplaying.py
```python

import asyncio
import json
import os
import socket
import threading
from http.server import ThreadingHTTPServer, BaseHTTPRequestHandler
from urllib.parse import urlsplit

from winsdk.windows.media.control import (
    GlobalSystemMediaTransportControlsSessionManager as SessionManager,
    GlobalSystemMediaTransportControlsSessionPlaybackStatus as PlaybackStatus,
)

HOST = "127.0.0.1"
PORT = 8765
POLL_INTERVAL = 1.0
MANAGER_RETRY_INTERVAL = 5.0
MAX_POLL_FAILURES = 3
REQUEST_TIMEOUT = 5

# Leave empty to use Windows' current media session.
# Otherwise, enter part of an app ID, e.g. "Spotify", "Chrome", "ZuneMusic".
FILTER = ""

ALLOWED_HOSTS = {f"127.0.0.1:{PORT}", f"localhost:{PORT}"}
CSP = (
    "default-src 'none'; script-src 'unsafe-inline'; "
    "style-src 'unsafe-inline'; connect-src 'self'; "
    "frame-ancestors 'none'; base-uri 'none'"
)

EMPTY = {"title": "", "artist": "", "album": "", "playing": False, "source": ""}
state = dict(EMPTY)
lock = threading.Lock()
stop_event = threading.Event()


def clear_state():
    with lock:
        state.update(EMPTY)


def limit(value, max_length=512):
    return str(value or "")[:max_length]


OVERLAY_HTML = """<!doctype html>
<html>
<head>
<meta charset="utf-8">
<style>
body { margin: 0; background: transparent; font-family: "Segoe UI", sans-serif; overflow: hidden; }
#card { display: inline-flex; align-items: center; gap: 12px; margin: 20px; padding: 12px 18px;
        background: rgba(0,0,0,.65); border-radius: 12px; color: #fff; opacity: 0; transition: opacity .4s; }
#card.show { opacity: 1; }
#icon { font-size: 28px; }
#t { font-size: 22px; font-weight: 600; }
#a { font-size: 16px; opacity: .8; }
</style>
</head>
<body>
<div id="card">
  <div id="icon">&#9835;</div>
  <div><div id="t"></div><div id="a"></div></div>
</div>
<script>
let last = "";
async function tick() {
  const card = document.getElementById("card");
  try {
    const d = await (await fetch("/api", { cache: "no-store" })).json();
    if (d.title && d.playing) {
      const key = d.title + "|" + d.artist;
      if (key !== last) {
        document.getElementById("t").textContent = d.title;
        document.getElementById("a").textContent = d.artist;
        last = key;
      }
      card.classList.add("show");
    } else {
      card.classList.remove("show");
      last = "";
    }
  } catch (e) {
    card.classList.remove("show");
  }
}
setInterval(tick, 1000);
tick();
</script>
</body>
</html>
"""


# ---------- Windows media session ----------

def pick_session(manager):
    if not FILTER:
        return manager.get_current_session()
    for session in manager.get_sessions():
        if FILTER.lower() in (session.source_app_user_model_id or "").lower():
            return session
    return None


async def read_session(manager):
    session = pick_session(manager)
    if session is None:
        return dict(EMPTY)

    props = await session.try_get_media_properties_async()
    return {
        "title": limit(props.title),
        "artist": limit(props.artist),
        "album": limit(props.album_title),
        "playing": session.get_playback_info().playback_status == PlaybackStatus.PLAYING,
        "source": limit(session.source_app_user_model_id, 256),
    }


async def get_manager():
    while not stop_event.is_set():
        try:
            manager = await SessionManager.request_async()
            print("Windows media manager connected.")
            return manager
        except Exception as e:
            print(f"Media manager unavailable ({type(e).__name__}). Retrying...")
            await asyncio.sleep(MANAGER_RETRY_INTERVAL)
    return None


async def poll_loop():
    manager = await get_manager()
    last_source = None
    failures = 0

    while manager is not None and not stop_event.is_set():
        try:
            data = await read_session(manager)

            if data["source"] != last_source:
                print("Now watching:", data["source"] or "(none)")
                last_source = data["source"]

            with lock:
                state.update(data)
            failures = 0

        except Exception as e:
            failures += 1
            print(f"Polling error ({type(e).__name__}), failure {failures}/{MAX_POLL_FAILURES}")
            clear_state()
            last_source = None

            if failures >= MAX_POLL_FAILURES:
                print("Reinitializing Windows media manager.")
                manager = await get_manager()
                failures = 0

        await asyncio.sleep(POLL_INTERVAL)

    clear_state()


def run_polling():
    try:
        asyncio.run(poll_loop())
    except Exception as e:
        print(f"Media polling stopped unexpectedly ({type(e).__name__}).")
        clear_state()


# ---------- HTTP server ----------

class Handler(BaseHTTPRequestHandler):
    server_version = "LocalMediaOverlay"
    sys_version = ""
    timeout = REQUEST_TIMEOUT  # applied to each client socket

    def send_body(self, status, body, content_type):
        self.send_response(status)
        self.send_header("Content-Type", content_type)
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")
        self.send_header("X-Content-Type-Options", "nosniff")
        self.send_header("X-Frame-Options", "DENY")
        self.send_header("Content-Security-Policy", CSP)
        self.end_headers()
        if self.command != "GET":
            return
        try:
            self.wfile.write(body)
        except OSError:
            pass  # client disconnected

    def do_GET(self):
        if self.headers.get("Host", "").lower() not in ALLOWED_HOSTS:
            self.send_error(403, "Forbidden")
            return

        path = urlsplit(self.path).path

        if path == "/api":
            with lock:
                body = json.dumps(state).encode("utf-8")
            self.send_body(200, body, "application/json; charset=utf-8")
        elif path == "/":
            self.send_body(200, OVERLAY_HTML.encode("utf-8"), "text/html; charset=utf-8")
        else:
            self.send_error(404, "Not Found")

    def log_message(self, *args):
        pass


class OverlayServer(ThreadingHTTPServer):
    daemon_threads = True
    allow_reuse_address = False

    def server_bind(self):
        if os.name == "nt":
            # Prevent another process from sharing this port.
            self.socket.setsockopt(socket.SOL_SOCKET, socket.SO_EXCLUSIVEADDRUSE, 1)
        super().server_bind()


def main():
    try:
        server = OverlayServer((HOST, PORT), Handler)
    except OSError as e:
        print(f"Could not start on port {PORT} ({e}). Is another copy already running?")
        return

    threading.Thread(target=run_polling, daemon=True).start()

    print(f"Overlay running at http://{HOST}:{PORT}/  (Ctrl+C to stop)")
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        pass
    finally:
        stop_event.set()
        server.server_close()
        clear_state()
        print("Overlay stopped.")


if __name__ == "__main__":
    main()

```
## Troubleshooting

- Nothing shows up: Make sure the player is actually playing and that its media controls are enabled (Windows sometimes hides them if the app is set to not show in the volume flyout). The console prints which source the script is watching, so you can see if it's latching onto the wrong app.
- Wrong app is picked: Set FILTER to part of the player's app ID and restart the script.
- Overlay is stuck or blank in OBS: Right-click the Browser source and choose "Refresh." OBS's Browser source needs the script running before it loads.
