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
import threading
from http.server import ThreadingHTTPServer, BaseHTTPRequestHandler

from winsdk.windows.media.control import (
    GlobalSystemMediaTransportControlsSessionManager as SessionManager,
    GlobalSystemMediaTransportControlsSessionPlaybackStatus as PlaybackStatus,
)

# ============================================================
# Configuration
# ============================================================

HOST = "127.0.0.1"
PORT = 8765

POLL_INTERVAL = 1.0
MANAGER_RETRY_INTERVAL = 5.0

# Application filter:
# Leave empty ("") to automatically use Windows' current media session.
# To monitor a specific application instead, enter part of its Windows app ID.
# Examples:
#   "Spotify"    - Spotify
#   "Chrome"     - Google Chrome
#   "Firefox"    - Mozilla Firefox
#   "VLC"        - VLC Media Player
#   "ZuneMusic"  - Windows Media Player (legacy identifier)
#   "Microsoft.ZuneMusic" - Windows Media Player (app ID, if applicable)
# Use this if another application keeps taking over the media overlay.
FILTER = ""

# Reinitialize the media manager after this many consecutive failures.
MAX_POLL_FAILURES = 3

# Only accept requests addressed to these hosts.
# Helps prevent DNS rebinding attacks.
ALLOWED_HOSTS = {
    f"127.0.0.1:{PORT}",
    f"localhost:{PORT}",
}

# ============================================================
# Shared State
# ============================================================

state = {
    "title": "",
    "artist": "",
    "album": "",
    "playing": False,
    "source": "",
}

lock = threading.Lock()
shutdown_event = threading.Event()


def clear_state():
    """Clear all currently stored media information."""
    with lock:
        state.update({
            "title": "",
            "artist": "",
            "album": "",
            "playing": False,
            "source": "",
        })


async def wait_or_shutdown(seconds):
    """
    Wait for the specified duration, but return immediately
    when shutdown is requested.
    """
    return await asyncio.to_thread(
        shutdown_event.wait,
        seconds
    )


# ============================================================
# Overlay HTML
# ============================================================

OVERLAY_HTML = """<!doctype html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<style>
body {
    margin: 0;
    background: transparent;
    font-family: "Segoe UI", sans-serif;
    overflow: hidden;
}

#card {
    display: inline-flex;
    align-items: center;
    gap: 12px;
    margin: 20px;
    padding: 12px 18px;
    background: rgba(0,0,0,.65);
    border-radius: 12px;
    color: #fff;
    opacity: 0;
    transition: opacity .4s;
}

#card.show {
    opacity: 1;
}

#icon {
    font-size: 28px;
}

#t {
    font-size: 22px;
    font-weight: 600;
}

#a {
    font-size: 16px;
    opacity: .8;
}
</style>
</head>

<body>

<div id="card">
    <div id="icon">&#9835;</div>
    <div>
        <div id="t"></div>
        <div id="a"></div>
    </div>
</div>

<script>
let last = "";

async function tick() {
    try {
        const response = await fetch("/api", {
            cache: "no-store"
        });

        if (!response.ok) {
            throw new Error("API request failed");
        }

        const d = await response.json();
        const card = document.getElementById("card");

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
        }

    } catch (e) {
        document.getElementById("card").classList.remove("show");
    }
}

setInterval(tick, 1000);
tick();
</script>

</body>
</html>
"""


# ============================================================
# Windows Media Session
# ============================================================

async def get_manager():
    """
    Keep attempting to initialize Windows' media manager
    until successful or shutdown is requested.
    """

    while not shutdown_event.is_set():

        try:
            manager = await SessionManager.request_async()

            if shutdown_event.is_set():
                return None

            print("Windows media manager connected.")
            return manager

        except Exception as e:

            if shutdown_event.is_set():
                break

            print(
                f"Media manager unavailable. "
                f"Retrying in {MANAGER_RETRY_INTERVAL:.0f}s:",
                e
            )

            await wait_or_shutdown(MANAGER_RETRY_INTERVAL)

    return None


async def pick_session(manager):
    """
    Select the current media session or find a session
    matching the configured application filter.
    """

    if not FILTER:
        return manager.get_current_session()

    for session in manager.get_sessions():

        source = session.source_app_user_model_id or ""

        if FILTER.lower() in source.lower():
            return session

    return None


async def poll_loop():
    """
    Monitor Windows media sessions.

    Automatically reconnects to the media manager after
    repeated polling failures.
    """

    manager = await get_manager()

    last_source = None
    consecutive_failures = 0

    while not shutdown_event.is_set():

        # Reinitialize the manager if necessary.
        if manager is None:

            clear_state()

            manager = await get_manager()

            if manager is None:
                break

            consecutive_failures = 0
            last_source = None

        try:
            session = await pick_session(manager)

            if session:

                props = await session.try_get_media_properties_async()

                playing = (
                    session.get_playback_info().playback_status
                    == PlaybackStatus.PLAYING
                )

                data = {
                    "title": props.title or "",
                    "artist": props.artist or "",
                    "album": props.album_title or "",
                    "playing": playing,
                    "source": session.source_app_user_model_id or "",
                }

            else:

                data = {
                    "title": "",
                    "artist": "",
                    "album": "",
                    "playing": False,
                    "source": "",
                }

            # Report media source changes.
            if data["source"] != last_source:

                print(
                    "Now watching source:",
                    data["source"] or "(none)"
                )

                last_source = data["source"]

            # Update shared state safely.
            with lock:
                state.update(data)

            # Successful polling resets the failure counter.
            consecutive_failures = 0

        except Exception as e:

            if shutdown_event.is_set():
                break

            print("Polling error:", e)

            clear_state()
            last_source = None

            consecutive_failures += 1

            print(
                f"Consecutive polling failures: "
                f"{consecutive_failures}/{MAX_POLL_FAILURES}"
            )

            # Reinitialize Windows' media manager.
            if consecutive_failures >= MAX_POLL_FAILURES:

                print(
                    "Too many consecutive failures. "
                    "Reinitializing media manager..."
                )

                manager = None
                consecutive_failures = 0

        # Interruptible polling delay.
        await wait_or_shutdown(POLL_INTERVAL)

    clear_state()
    print("Media polling stopped.")


# ============================================================
# HTTP Server
# ============================================================

class Handler(BaseHTTPRequestHandler):

    def send_body(self, status, body, content_type):

        self.send_response(status)

        self.send_header("Content-Type", content_type)
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")

        self.send_header(
            "X-Content-Type-Options",
            "nosniff"
        )

        self.send_header(
            "X-Frame-Options",
            "DENY"
        )

        self.send_header(
            "Content-Security-Policy",
            "default-src 'self'; "
            "script-src 'unsafe-inline'; "
            "style-src 'unsafe-inline'; "
            "connect-src 'self'; "
            "object-src 'none'; "
            "base-uri 'none'; "
            "frame-ancestors 'none'"
        )

        self.end_headers()

        try:
            self.wfile.write(body)

        except (BrokenPipeError, ConnectionResetError):
            # Client disconnected before receiving the response.
            pass

    def do_GET(self):

        # Reject requests addressed to unauthorized hosts.
        if self.headers.get("Host", "") not in ALLOWED_HOSTS:

            self.send_body(
                403,
                b"Forbidden",
                "text/plain; charset=utf-8"
            )

            return

        # Ignore query strings.
        path = self.path.split("?", 1)[0]

        if path == "/api":

            with lock:
                body = json.dumps(state).encode("utf-8")

            self.send_body(
                200,
                body,
                "application/json; charset=utf-8"
            )

        elif path == "/":

            self.send_body(
                200,
                OVERLAY_HTML.encode("utf-8"),
                "text/html; charset=utf-8"
            )

        else:

            self.send_body(
                404,
                b"Not Found",
                "text/plain; charset=utf-8"
            )

    def log_message(self, *args):
        pass

    def log_error(self, *args):
        pass


class OverlayServer(ThreadingHTTPServer):

    daemon_threads = True
    allow_reuse_address = True


# ============================================================
# Application Entry Point
# ============================================================

def main():

    server = OverlayServer(
        (HOST, PORT),
        Handler
    )

    poll_thread = threading.Thread(
        target=lambda: asyncio.run(poll_loop()),
        daemon=True,
        name="MediaPollingThread"
    )

    try:

        poll_thread.start()

        print()
        print("Media overlay started successfully.")
        print(f"Address: http://{HOST}:{PORT}/")
        print("Press Ctrl+C to stop.")
        print()

        server.serve_forever(poll_interval=0.5)

    except KeyboardInterrupt:

        print("\nShutting down overlay...")

    finally:

        # Signal the polling thread to stop immediately.
        shutdown_event.set()

        # Close the HTTP server.
        server.server_close()

        # Wait briefly for the polling thread to finish.
        poll_thread.join(timeout=3)

        clear_state()

        print("Overlay stopped.")


if __name__ == "__main__":
    main()

```
## Troubleshooting

- Nothing shows up: Make sure the player is actually playing and that its media controls are enabled (Windows sometimes hides them if the app is set to not show in the volume flyout). The console prints which source the script is watching, so you can see if it's latching onto the wrong app.
- Wrong app is picked: Set FILTER to part of the player's app ID and restart the script.
- Overlay is stuck or blank in OBS: Right-click the Browser source and choose "Refresh." OBS's Browser source needs the script running before it loads.
