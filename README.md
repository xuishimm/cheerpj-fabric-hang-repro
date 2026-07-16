# Reproduction steps

1. Serve this directory over HTTP with Range-request support:
   ```
   python3 range_server.py 8020
   ```
   (plain `python3 -m http.server` does not support Range requests, which CheerpJ requires; use the included script)

2. Open `http://localhost:8020/index.html` in a browser, devtools console open.

3. Console prints boot progress up through:
   ```
   [LOG] [FabricLoader/Mixin] Prepared 0 mixins in X sec (...)
   ```

4. After that line, no further console output, no further network requests, and no error ever appears. Confirmed hung (not merely slow) by:
   - Waiting several minutes with zero new network requests or console lines.
   - Attempting to run a trivial script in the page via devtools - it times out, confirming the JS main thread itself is blocked, not just idle.

## Versions tested

- CheerpJ 4.2 and 4.3 (both reproduce identically, same trigger point)
- Fabric Loader 0.19.3 (`jars/fabric-loader.jar`)
- Minecraft 1.16.5 (`jars/client.jar`, real, unmodified)
- Test mod: AppleSkin 2.5.1+mc1.16.5 (`jars/test-mod.jar`) - not required to reproduce; not yet tested with `fabric.addMods` unset entirely

## Environment

- Served locally via the included `range_server.py` (Python `http.server.SimpleHTTPRequestHandler` subclass adding Range support, `socketserver.ThreadingTCPServer`, HTTP/1.1 keep-alive)
- Reproduced in Chrome
