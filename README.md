# railway-node-app

A small compliant Node.js service for Railway.

## Endpoints

- `GET /` returns `ok` as plain text with HTTP 200.
- `GET /health` returns JSON with `status`, `service`, `region` (from `RAILWAY_REGION`, or `null`), and `timestamp`.
- Other paths return HTTP 404 JSON.

## Port

The server listens on `0.0.0.0` and `Number(process.env.PORT || 8080)`. On Railway, it uses the `PORT` environment variable injected by the platform; locally it defaults to `8080`.

## Run

```sh
npm start
```
