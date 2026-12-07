# Poison Cloud

A local file-storage prototype with a Python HTTP service and a React interface. The service implements basic API and login endpoints, while the web interface contains early login, registration, and file-list screens.

![Poison Cloud login screen](docs/images/login-prototype.png)

## Features

- JSON endpoints for service status, API discovery, and active users.
- A login endpoint backed by a local user file and in-memory sessions.
- A browser prototype that opens on the login screen. The registration and file-management flows are incomplete.

## Tech stack

Python 3 standard library, React, and Vite.

## Run locally

Start the service on loopback from the repository root.

```sh
cd service
python poisoncloud 127.0.0.1 7708
```

In another terminal, with Node.js 20 or newer, start the web interface from the repository root.

```sh
cd web
npm install
npm run dev
```

Open [http://localhost:5173/](http://localhost:5173/). The web prototype and service can be inspected separately. See [development notes](docs/DEVELOPMENT.md) for the current limits and a service check.
