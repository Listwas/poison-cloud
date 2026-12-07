# Developing Poison Cloud

`service/poisoncloud` runs a Python `HTTPServer`. It reads `users.json` from its working directory if present and keeps active session keys in memory. Keep the service on loopback for development.

With the service running, check its response with `curl http://127.0.0.1:7708/ping`. From `web/`, run `npm run build` to build the frontend.

The web entry point always renders the login screen. The main-page prototype includes a user-list component whose URL is tied to the original LAN setup. Login, registration, uploads, and downloads are not available as complete web workflows.
