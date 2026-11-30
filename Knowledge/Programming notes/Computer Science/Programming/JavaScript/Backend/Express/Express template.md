# 🚀 Express.js — Essential Guide & Starter Template

> Express.js is a lightweight Node.js framework for building APIs and web servers using routes, middleware and HTTP methods.

## 📦 1. Installation

```bash
npm init -y
npm install express dotenv cors helmet morgan
npm install -D nodemon
```

**Useful packages:**

- `express` → Web server and routing.
- `dotenv` → Environment variables.
- `cors` → Cross-origin requests.
- `helmet` → HTTP security headers.
- `morgan` → HTTP request logging.
- `nodemon` → Automatic server restart.

Add scripts to `package.json`:

```json
{
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js"
  }
}
```

## 📁 2. Project structure

```text
project/
│
├── src/
│   ├── config/
│   │   └── env.js
│   │
│   ├── middleware/
│   │   ├── auth.js
│   │   └── errorHandler.js
│   │
│   ├── routes/
│   │   └── user.routes.js
│   │
│   ├── controllers/
│   │   └── user.controller.js
│   │
│   ├── app.js
│   └── server.js
│
├── .env
├── .gitignore
└── package.json
```

**Architecture:**

- `server.js` → Starts the server.
- `app.js` → Configures Express.
- `config/` → Environment configuration.
- `middleware/` → Functions executed during requests.
- `routes/` → API endpoints.
- `controllers/` → Request handling and business logic.

---

## ⚙️ 3. Environment variables

Never hardcode secrets, passwords or configuration values.

**.env**

```env
PORT=3000
NODE_ENV=development
DATABASE_URL=./database.db
JWT_SECRET=change_this_secret
```

**config/env.js**

```js
require('dotenv').config();

module.exports = {
  PORT: process.env.PORT || 3000,
  NODE_ENV: process.env.NODE_ENV || 'development',
  DATABASE_URL: process.env.DATABASE_URL,
  JWT_SECRET: process.env.JWT_SECRET
};
```

Usage:

```js
const config = require('./config/env');

console.log(config.PORT);
```

**.gitignore**

```gitignore
node_modules/
.env
```

---

## 🧩 4. Middleware

Middleware functions execute between receiving a request and sending a response.

```js
function myMiddleware(req, res, next) {
  console.log(req.method, req.url);

  next();
}
```

`next()` → Passes control to the next middleware.

### Built-in middleware

```js
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
```

- `express.json()` → Parses JSON request bodies.
- `express.urlencoded()` → Parses form submissions.

### Third-party middleware

```js
const cors = require('cors');
const helmet = require('helmet');
const morgan = require('morgan');

app.use(cors());
app.use(helmet());
app.use(morgan('dev'));
```

- `cors()` → Controls cross-origin access.
- `helmet()` → Adds security-related HTTP headers.
- `morgan()` → Logs HTTP requests.

### Custom middleware

```js
const logger = (req, res, next) => {
  console.log(`${req.method} ${req.path}`);
  next();
};

app.use(logger);
```

### Authentication middleware

```js
function authenticate(req, res, next) {
  const token = req.headers.authorization;

  if (!token) {
    return res.status(401).json({
      error: 'Unauthorized'
    });
  }

  next();
}
```

Protect a route:

```js
app.get('/private', authenticate, (req, res) => {
  res.json({ message: 'Welcome!' });
});
```

---

## 🛣️ 5. HTTP methods & routes

|Method|Purpose|
|---|---|
|GET|Read data|
|POST|Create data|
|PUT|Replace data|
|PATCH|Update part of data|
|DELETE|Delete data|

```js
app.get('/users', (req, res) => {
  res.json({ message: 'All users' });
});

app.post('/users', (req, res) => {
  res.status(201).json(req.body);
});

app.put('/users/:id', (req, res) => {
  res.json({ id: req.params.id });
});

app.patch('/users/:id', (req, res) => {
  res.json({ updated: true });
});

app.delete('/users/:id', (req, res) => {
  res.status(204).end();
});
```

### Request properties

```js
req.params  // URL parameters
req.query   // Query string
req.body    // Request body
req.headers // HTTP headers
```

Example:

```http
GET /users/12?active=true
```

```js
req.params.id  // "12"
req.query.active // "true"
```

---

## 🧱 6. Router

Separate routes into independent files.

**routes/user.routes.js**

```js
const express = require('express');
const router = express.Router();

router.get('/', (req, res) => {
  res.json({ message: 'Users list' });
});

router.get('/:id', (req, res) => {
  res.json({ id: req.params.id });
});

module.exports = router;
```

Register it in `app.js`:

```js
const userRoutes = require('./routes/user.routes');

app.use('/api/users', userRoutes);
```

Result:

```text
GET /api/users
GET /api/users/123
```

---

## 🎮 7. Controllers

Keep route definitions separate from business logic.

**controllers/user.controller.js**

```js
exports.getUsers = (req, res) => {
  res.json([
    { id: 1, name: 'Alex' },
    { id: 2, name: 'Sam' }
  ]);
};

exports.getUserById = (req, res) => {
  const { id } = req.params;

  res.json({ id });
};
```

**routes/user.routes.js**

```js
const router = require('express').Router();
const user = require('../controllers/user.controller');

router.get('/', user.getUsers);
router.get('/:id', user.getUserById);

module.exports = router;
```

---

## ❌ 8. Error handling

### 404 middleware

Handles requests to routes that don't exist.

```js
app.use((req, res) => {
  res.status(404).json({
    error: 'Route not found'
  });
});
```

### Global error handler

Always register this after your routes and 404 handler.

```js
function errorHandler(err, req, res, next) {
  console.error(err);

  res.status(err.status || 500).json({
    error: 'Internal server error'
  });
}
```

Register:

```js
app.use(errorHandler);
```

### Async errors

In Express 5, rejected promises from async route handlers are automatically forwarded to error handling middleware.

```js
app.get('/data', async (req, res) => {
  const data = await getData();

  res.json(data);
});
```

---

## 🔐 9. Security essentials

```js
app.use(helmet());

app.use(cors({
  origin: 'http://localhost:5173'
}));
```

Remember:

- Validate incoming data.
- Never expose passwords or secrets.
- Use parameterized database queries.
- Restrict CORS to trusted origins.
- Use authentication and authorization where necessary.
- Apply rate limiting to sensitive endpoints.

---

## 🔄 10. Response methods

```js
res.send('Hello world');

res.json({ message: 'Hello' });

res.status(201).json({ created: true });

res.redirect('/login');

res.sendStatus(204);
```

---

# 🏁 11. Complete working Express.js template

A minimal, reusable REST API starter.

### 📁 Structure

```text
project/
├── src/
│   ├── config/env.js
│   ├── middleware/errorHandler.js
│   ├── routes/user.routes.js
│   ├── controllers/user.controller.js
│   ├── app.js
│   └── server.js
├── .env
├── .gitignore
└── package.json
```

### 1. `.env`

```env
PORT=3000
NODE_ENV=development
```

### 2. `src/config/env.js`

```js
require('dotenv').config();

module.exports = {
  PORT: process.env.PORT || 3000,
  NODE_ENV: process.env.NODE_ENV || 'development'
};
```

### 3. `src/controllers/user.controller.js`

```js
const users = [
  { id: 1, name: 'Alex' },
  { id: 2, name: 'Sam' }
];

exports.getUsers = (req, res) => {
  res.json(users);
};

exports.getUser = (req, res) => {
  const user = users.find(
    user => user.id === Number(req.params.id)
  );

  if (!user) {
    return res.status(404).json({
      error: 'User not found'
    });
  }

  res.json(user);
};

exports.createUser = (req, res) => {
  const { name } = req.body;

  if (typeof name !== 'string' || !name.trim()) {
    return res.status(400).json({
      error: 'Name is required'
    });
  }

  const user = {
    id: Math.max(0, ...users.map(u => u.id)) + 1,
    name: name.trim()
  };

  users.push(user);

  res.status(201).json(user);
};
```

### 4. `src/routes/user.routes.js`

```js
const router = require('express').Router();

const {
  getUsers,
  getUser,
  createUser
} = require('../controllers/user.controller');

router.get('/', getUsers);
router.get('/:id', getUser);
router.post('/', createUser);

module.exports = router;
```

### 5. `src/middleware/errorHandler.js`

```js
module.exports = (err, req, res, next) => {
  console.error(err);

  res.status(err.status || 500).json({
    error: 'Internal server error'
  });
};
```

### 6. `src/app.js`

```js
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const morgan = require('morgan');

const userRoutes = require('./routes/user.routes');
const errorHandler = require('./middleware/errorHandler');

const app = express();

// Global middleware
app.use(helmet());
app.use(cors());
app.use(morgan('dev'));
app.use(express.json());

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'OK' });
});

// API routes
app.use('/api/users', userRoutes);

// 404 handler
app.use((req, res) => {
  res.status(404).json({
    error: 'Route not found'
  });
});

// Global error handler
app.use(errorHandler);

module.exports = app;
```

### 7. `src/server.js`

```js
const app = require('./app');
const { PORT, NODE_ENV } = require('./config/env');

const server = app.listen(PORT, () => {
  console.log(`🚀 Server running on port ${PORT}`);
  console.log(`🌍 Environment: ${NODE_ENV}`);
});

// Graceful shutdown
process.on('SIGTERM', () => {
  server.close(() => {
    console.log('Server closed');
  });
});
```

### ▶️ 8. Run the server

```bash
npm run dev
```

|Request|Endpoint|
|---|---|
|GET|`localhost:3000/health`|
|GET|`localhost:3000/api/users`|
|GET|`localhost:3000/api/users/1`|
|POST|`localhost:3000/api/users`|

POST body:

```json
{
  "name": "John"
}
```

Expected response:

```json
{
  "id": 3,
  "name": "John"
}
```

---

## 🧠 Express.js mental model

```text
CLIENT REQUEST
      |
      ▼
   MIDDLEWARE
      |
      ▼
    ROUTER
      |
      ▼
  CONTROLLER
      |
      ▼
   DATABASE
      |
      ▼
  JSON RESPONSE
```

**Remember:**

- Middleware → Processes requests.
- Router → Defines endpoints.
- Controller → Handles application logic.
- Model → Handles database operations.
- Error handler → Centralizes errors.
- Server → Starts and stops the application.

## 🔗 References

- [Express.js Official Documentation](https://expressjs.com/)
- [Express.js API Reference](https://expressjs.com/en/5x/api.html)
- [Node.js Environment Variables](https://nodejs.org/en/learn/command-line/how-to-read-environment-variables-from-nodejs)
- [Helmet.js](https://helmetjs.github.io/)

---
