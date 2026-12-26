# Todo API

A small REST API for managing todo items, built with Express.

## Requirements

- Node.js
- npm

## Run locally

```bash
npm install
npm start
```

The server listens on port `3000` by default. Set the `PORT` environment
variable to use a different port.

Todo data is stored in memory, so it resets whenever the server restarts.

## Deploy to Render

1. Sign in to [Render](https://render.com/) with GitHub and open the New Web
   Service flow.
2. Select the `Tconnectt/todo-api-tconnectt` repository.
3. Configure the service:
   - **Name:** `todo-api-tconnectt`
   - **Environment:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Plan:** Free
4. Leave environment variables empty unless your deployment needs them; Render
   sets `PORT` automatically.
5. Create the web service and wait for the build and deploy to finish.

The service URL will be `https://todo-api-tconnectt.onrender.com`. On the free
plan, the service may sleep when idle and take a short time to wake up.

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/` | Check that the API is running and see route hints |
| `GET` | `/todos` | List all todos |
| `GET` | `/todos/:id` | Get a todo by ID |
| `POST` | `/todos` | Create a todo |
| `PATCH` | `/todos/:id` | Update a todo |
| `DELETE` | `/todos/:id` | Delete a todo |

### Create a todo

Send a JSON body with a required `task` field:

```json
{
  "task": "Write the README"
}
```

Example request:

```bash
curl -X POST http://localhost:3000/todos \
  -H "Content-Type: application/json" \
  -d "{\"task\":\"Write the README\"}"
```

New todos have `completed: false`. A missing `task` returns `400`; requests
for an unknown ID return `404`. Deleting a todo returns `204` on success.
