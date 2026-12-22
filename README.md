# Express Backend Starter

A small Express.js learning repository exploring basic HTTP routing, environment configuration and server startup.

## Tech stack

- Node.js
- Express
- dotenv

## Routes

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Hello World response |
| GET | `/twitter` | Example text response |
| GET | `/login` | Example HTML response |
| GET | `/youtube` | Example text response |

These are sample routes rather than a complete authentication system.

## Run locally

```bash
git clone https://github.com/sppatelshiv-11y/shivambackend.git
cd shivambackend
npm install
```

Create a local `.env` containing `port=4000` and run:

```bash
node index.js
```

Open http://localhost:4000 in your browser.

## Learning goals

- Set up an Express server.
- Understand HTTP GET routes and responses.
- Load environment variables with dotenv.

For a larger backend project, see [SlotSafe Backend](https://github.com/sppatelshiv-11y/SlotSafe-Backend).
