# Sampadino LMS

A private learning-management system with a dependency-free Python backend, SQLite storage, a responsive Persian frontend, secure session authentication, class management, and server-side BigBlueButton meeting creation.

## Features

- Registration, login, logout, and persistent sessions
- PBKDF2-HMAC-SHA256 password hashing
- `HttpOnly`, `Secure`, `SameSite=Lax` session cookies
- CSRF token checks and origin validation
- Student, teacher, and admin roles
- Class creation by teachers and admins
- BigBlueButton create/join API calls kept on the server
- Content Security Policy and other browser security headers

## Run locally

Requires Python 3.10 or newer. No third-party packages are needed.

```bash
python3 run.py
```

Open `http://127.0.0.1:8000`. Register a student account in the browser, then run `python3 create_admin.py` to create an admin account interactively. Teachers and admins can create classes.

## Configuration

Copy `.env.example` to `.env` and set your values. The server reads `.env` automatically.

- `DATABASE_PATH`: SQLite database location
- `SESSION_TTL_SECONDS`: session lifetime in seconds
- `COOKIE_SECURE`: keep `true` when using HTTPS; use `false` only for local HTTP development
- `BBB_API_URL`: full BigBlueButton API URL, for example `https://bbb.example.com/bigbluebutton/api`
- `BBB_SECRET`: BigBlueButton shared secret, kept only on the server
- `PORT`: local port

The browser never receives the BigBlueButton shared secret. Join requests create a meeting on the server and return a signed HTTPS join URL when BigBlueButton is configured correctly.

## Tests

```bash
python3 -m unittest discover -s tests -t . -v
node --check static/app.js
```

## Production notes

The included server binds to `127.0.0.1` for local use. For deployment, use your own hosting setup with HTTPS and a trusted reverse proxy. Do not disable secure cookies or expose the BigBlueButton secret to frontend code.
