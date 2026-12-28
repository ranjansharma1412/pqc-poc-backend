# Todo API Backend

A basic Node.js + Express.js REST API for a Todo application.

## Libraries Used

- `express` — Web framework for routing and middleware
- `cors` — Cross-Origin Resource Sharing middleware
- `helmet` — Security HTTP headers
- `morgan` — HTTP request logger
- `dotenv` — Environment variable loader

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```

2. (Optional) Create a `.env` file from `.env.example`:
   ```bash
   cp .env.example .env
   ```

3. Start the server:
   ```bash
   # Production
   npm start

   # Development (auto-reloads on file changes)
   npm run dev
   ```

4. Run tests:
   ```bash
   npm test
   ```

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/health` | Health check (`{ "status": "ok" }`) |
| `GET` | `/api/todos` | List all todos (optional `?completed=true\|false`) |
| `GET` | `/api/todos/:id` | Get a single todo by ID |
| `POST` | `/api/todos` | Create a new todo (`{ "title": "...", "description": "..." }`) |
| `PUT` / `PATCH` | `/api/todos/:id` | Update `title`, `description`, or `completed` |
| `DELETE` | `/api/todos/:id` | Delete a todo by ID |

### Example `curl` Requests

```bash
# Create a todo
curl -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn Express", "description": "Build a Todo API"}'

# List all todos
curl http://localhost:3000/api/todos

# Mark a todo as completed
curl -X PATCH http://localhost:3000/api/todos/<id> \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'

# Delete a todo
curl -X DELETE http://localhost:3000/api/todos/<id>
```
# pqc-poc-backend
