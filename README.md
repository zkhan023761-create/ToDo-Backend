# Todo App - Backend

Express.js REST API for Todo application with MongoDB.

## Tech Stack

- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment variables

## Setup

1. Install dependencies:
```bash
npm install
```

2. Configure environment variables in `.env`:
```
PORT=5000
MONGODB_URL=mongodb://localhost:27017/to-do
```

3. Make sure MongoDB is running on your system

4. Start the development server:
```bash
npm run dev
```

The server will run on **http://localhost:5000**

## API Endpoints

### Todos

- `GET /api/todos` - Get all todos
- `GET /api/todos/:id` - Get single todo
- `POST /api/todos` - Create new todo
- `PUT /api/todos/:id` - Update todo
- `PATCH /api/todos/:id/toggle` - Toggle todo completion
- `DELETE /api/todos/:id` - Delete todo

### Health Check

- `GET /api/health` - Server health check

## Example Requests

### Create Todo
```bash
POST http://localhost:5000/api/todos
Content-Type: application/json

{
  "title": "Learn Node.js",
  "description": "Complete Node.js tutorial"
}
```

### Get All Todos
```bash
GET http://localhost:5000/api/todos
```

### Toggle Todo
```bash
PATCH http://localhost:5000/api/todos/:id/toggle
```
"# ToDo-Backend" 
