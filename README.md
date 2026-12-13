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

PORT = 8765
# Leave empty to use Windows' current media session. If another app (like a browser)
# keeps stealing the overlay, set this to part of your player's app ID, e.g. "ZuneMusic".
FILTER = ""

state = {"title": "", "artist": "", "album": "", "playing": False, "source": ""}
lock = threading.Lock()

OVERLAY_HTML = """<!doctype html>
<html><head><meta charset="utf-8"><style>
body{margin:0;background:transparent;font-family:"Segoe UI",sans-serif;overflow:hidden}
#card{display:inline-flex;align-items:center;gap:12px;margin:20px;padding:12px 18px;
background:rgba(0,0,0,.65);border-radius:12px;color:#fff;opacity:0;transition:opacity .4s}
#card.show{opacity:1}
#icon{font-size:28px}
#t{font-size:22px;font-weight:600}
#a{font-size:16px;opacity:.8}
</style></head><body>
<div id="card"><div id="icon">&#9835;</div><div><div id="t"></div><div id="a"></div></div></div>
<script>
let last = "";
async function tick() {
  try {
    const d = await (await fetch("/api", {cache: "no-store"})).json();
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
  } catch (e) {}
}
setInterval(tick, 1000);
tick();
</script></body></html>"""


async def pick_session(manager):
    if not FILTER:
        return manager.get_current_session()
    for s in manager.get_sessions():
        if FILTER.lower() in s.source_app_user_model_id.lower():
            return s
    return None


async def poll_loop():
    manager = await SessionManager.request_async()
    last_source = None
    while True:
        try:
            session = await pick_session(manager)
            if session:
                props = await session.try_get_media_properties_async()
                playing = session.get_playback_info().playback_status == PlaybackStatus.PLAYING
                data = {
                    "title": props.title or "",
                    "artist": props.artist or "",
                    "album": props.album_title or "",
                    "playing": playing,
                    "source": session.source_app_user_model_id,
                }
            else:
                data = {"title": "", "artist": "", "album": "", "playing": False, "source": ""}

            if data["source"] != last_source:
                print("Now watching source:", data["source"] or "(none)")
                last_source = data["source"]

            with lock:
                state.update(data)
        except Exception as e:
            print("poll error:", e)
        await asyncio.sleep(1)


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path.startswith("/api"):
            with lock:
                body = json.dumps(state).encode()
            ctype = "application/json"
        else:
            body = OVERLAY_HTML.encode("utf-8")
            ctype = "text/html; charset=utf-8"
        self.send_response(200)
        self.send_header("Content-Type", ctype)
        self.send_header("Access-Control-Allow-Origin", "*")
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *args):
        pass


if __name__ == "__main__":
    threading.Thread(target=lambda: asyncio.run(poll_loop()), daemon=True).start()
    print(f"Overlay running at http://localhost:{PORT}/  (Ctrl+C to stop)")
    ThreadingHTTPServer(("127.0.0.1", PORT), Handler).serve_forever()
```
## Troubleshooting

- Nothing shows up: Make sure the player is actually playing and that its media controls are enabled (Windows sometimes hides them if the app is set to not show in the volume flyout). The console prints which source the script is watching, so you can see if it's latching onto the wrong app.
- Wrong app is picked: Set FILTER to part of the player's app ID and restart the script.
- Overlay is stuck or blank in OBS: Right-click the Browser source and choose "Refresh." OBS's Browser source needs the script running before it loads.
