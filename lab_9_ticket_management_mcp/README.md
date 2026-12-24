# Lab 9 — Ticket Management (UI + Backend + MCP)

```
ui/          Vanilla HTML/JS/CSS ticket board (served by the backend)
backend/     Node.js + Express REST API, data saved to backend/data/db.json
mcp-server/  MCP server (Streamable HTTP) that reads/writes via the backend API
```

```
Browser UI ──REST──▶ backend :4000 ◀──REST── mcp-server :3300 ◀──MCP── AI client
                         │
                  data/db.json
```

## Prerequisites

- Node.js 20 or newer
- Ports 4000 and 3300 free (or override them, see [Environment](#environment))

## Setup

```bash
cd lab_9_ticket_management_mcp
npm install --prefix backend
npm install --prefix mcp-server
cp -n mcp-server/.env.example mcp-server/.env
# Edit mcp-server/.env and set JWT_SECRET, GALAMO_PASSWORD and ROMANB_PASSWORD
```

## Run

Use two terminals, both starting in `lab_9_ticket_management_mcp`:

```bash
# terminal 1
cd backend && npm start        # http://localhost:4000

# terminal 2
cd mcp-server && npm start     # http://localhost:3300/mcp
```

## Test

```bash
cd mcp-server && npm test
```

The tests start their own MCP server on a free port. They need `mcp-server/.env` with `JWT_SECRET` set,
and they print 1-hour dev tokens signed with that secret.

## Environment

Each service reads the `.env` file in its own folder.

| Variable | File | Description |
|---|---|---|
| `JWT_SECRET` | `mcp-server/.env` | Required: signs and verifies the JWTs |
| `GALAMO_PASSWORD` | `mcp-server/.env` | Password for `galamo` (admin); login is denied if unset |
| `ROMANB_PASSWORD` | `mcp-server/.env` | Password for `romanb` (viewer); login is denied if unset |
| `JWT_EXPIRES_IN` | `mcp-server/.env` | Token lifetime (default `1h`) |
| `MCP_PORT` | `mcp-server/.env` | MCP server port (default `3300`) |
| `BACKEND_URL` | `mcp-server/.env` | Backend address (default `http://localhost:4000`) |
| `PORT` | `backend/.env` | Optional: backend and UI port (default `4000`) |

If you change `PORT`, change `BACKEND_URL` to match.

On first start the backend seeds dummy users, projects, sprints and tickets.
Delete `backend/data/db.json` to reset.

## UI

- Users: list, add (any email), remove
- Projects and sprints: add a project, add a sprint to a project
- Tickets: create or edit (title, description, project, sprint, status, assignee),
  change status or assignee inline, delete, filter by project, sprint, status, assignee or title

Statuses: `open`, `in_progress`, `in_review`, `done`, `closed`

## REST API (`/api`)

| Method | Path | Notes |
|---|---|---|
| GET | `/meta` | statuses, users, projects, sprints in one call |
| GET/POST | `/users` | POST `{ email, name? }` |
| DELETE | `/users/:id` | that user's tickets become unassigned |
| GET/POST | `/projects` | POST `{ name }` |
| GET/POST | `/sprints` | GET `?projectId=`; POST `{ name, projectId }` |
| GET | `/tickets` | filters: `q`, `assignee` (id/email/name), `status`, `projectId`, `sprintId` |
| GET/PATCH/DELETE | `/tickets/:id` | |
| POST | `/tickets` | `{ title, description, projectId, sprintId, status, assigneeId }` |

## MCP tools

Every MCP session needs a JWT from `POST /auth`. The user's role decides which tools it sees.

| Tool | Roles | Notes |
|---|---|---|
| `get_ticket` | admin, viewer | by `id`, `name` (title contains) and/or `assignee` (name/email) |
| `get_users` | admin, viewer | optional `query` on name or email |
| `create_ticket` | admin | project, sprint and assignee by name or id |
| `close_ticket` | admin | sets status to `closed` |
| `change_ticket_status` | admin | any allowed status |
| `delete_ticket` | admin | permanent |

The backend REST API and UI have no login. `docs/lab9-login-jwt-auth-plan.md` is a plan for adding one;
`backend/lib/auth.js` and `backend/lib/api-keys.js` are its first pieces and are not used yet.

### Get a token

```bash
curl -s http://localhost:3300/auth \
  -H 'Content-Type: application/json' \
  -d '{"username":"galamo","password":"<GALAMO_PASSWORD>"}'
```

### Client config example (Cursor / Claude Code)

```json
{
  "mcpServers": {
    "tickets": {
      "type": "http",
      "url": "http://localhost:3300/mcp",
      "headers": { "Authorization": "Bearer <token from POST /auth>" }
    }
  }
}
```

Tokens expire after `JWT_EXPIRES_IN`; get a new one and update the config when that happens.
