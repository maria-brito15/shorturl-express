# ShortURL

[Português](README.md) · **English**

A URL shortener with click counting: a REST API in Node.js and TypeScript, with MongoDB for storage, Redis as a cache and a simple web interface.

[![CI](https://github.com/maria-brito15/shorturl-express/actions/workflows/ci.yml/badge.svg)](https://github.com/maria-brito15/shorturl-express/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-7-47A248?logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-FF4438?logo=redis&logoColor=white)

## Features

- Generates 6-character short codes with [nanoid](https://github.com/ai/nanoid)
- Redirects from a Redis cache with a 10-minute lifetime
- Counts clicks with an atomic increment in MongoDB
- Validates incoming URLs with [Zod](https://zod.dev) before they reach the controller
- Lists, looks up and deletes links through the API
- Includes a web interface served by the same server

## Tech stack

| Layer | Choice |
|---|---|
| Language | TypeScript 5 on Node.js 20 |
| Framework | Express 4 |
| Database | MongoDB 7, with Mongoose 8 |
| Cache | Redis 7 |
| Validation | Zod 3 |
| Infrastructure | Docker, Docker Compose and GitHub Actions |

## Getting started

```bash
git clone https://github.com/maria-brito15/shorturl-express.git
cd shorturl-express
cp .env.example .env
```

**With Docker (recommended):** starts the API, MongoDB and Redis.

```bash
docker compose up
```

**Without Docker:** requires Node.js 20+, MongoDB and Redis running on your machine.

```bash
npm install
npm run dev
```

The application runs at `http://localhost:3000`.

### Environment variables

| Variable | Description | Value in `.env.example` |
|---|---|---|
| `PORT` | Server port | `3000` |
| `MONGO_URL` | MongoDB connection | `mongodb://localhost:27017/shorturl` |
| `REDIS_URL` | Redis connection | `redis://localhost:6379` |
| `BASE_URL` | Base used to build the short link | `http://localhost:3000` |

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Starts with hot reload |
| `npm run typecheck` | Checks types |
| `npm run build` | Compiles to `dist/` |
| `npm start` | Runs the compiled version |

## Project structure

```
index.html                  # web interface
src/
├── server.ts               # starts Express, MongoDB and Redis
├── db.ts                   # MongoDB connection
├── routes/urlRoutes.ts     # API routes
├── controllers/urlController.ts  # create, redirect, list, look up and delete
├── middleware/validateUrl.ts     # request body validation
├── models/Url.ts           # Mongoose schema
└── lib/redis.ts            # Redis client
```

### Redirect flow

```
GET /:code
├─ in Redis       → 302 (the click is counted in MongoDB in the background)
└─ not in Redis   → looks it up in MongoDB and counts the click
   ├─ not found   → 404
   └─ found       → stores it in Redis → 302
```

## API

| Method | Route | Description |
|---|---|---|
| `POST` | `/api/urls` | Creates a short link |
| `GET` | `/api/urls` | Lists links, newest first |
| `GET` | `/api/urls/:code` | Returns a link's data without redirecting |
| `DELETE` | `/api/urls/:code` | Deletes the link and clears its cache |
| `GET` | `/:code` | Redirects to the original URL |

Creating a link:

```bash
curl -X POST http://localhost:3000/api/urls \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/my-long-url"}'
```

Response `201`:

```json
{
  "id": "664f...",
  "originalUrl": "https://example.com/my-long-url",
  "shortUrl": "http://localhost:3000/aB3xYz",
  "code": "aB3xYz",
  "clicks": 0,
  "createdAt": "2026-05-15T17:44:11.229Z"
}
```

Invalid URLs return `400`, and unknown codes return `404`. API messages are in Portuguese.

## Troubleshooting

**Port 27017 is taken, or MongoDB Compass shows an empty collection.** You probably have MongoDB installed on your machine, using the same port as the container. Stop the local service and start the containers again:

```bash
sudo systemctl stop mongod      # Linux
Stop-Service -Name MongoDB      # Windows (PowerShell as administrator)
docker compose down && docker compose up
```

To see the data in Compass, connect to `mongodb://localhost:27017` and open the `urls` collection in the `shorturl` database.

---

Developed by [Maria Brito](https://dudabrito.netlify.app/)
