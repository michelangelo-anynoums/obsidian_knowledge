# 💾 connect-sqlite3

> Store Express sessions in an SQLite database.

## 🎯 What is it?

> [!important] `connect-sqlite3` is an Express session store that saves session data in an SQLite database.
Unlike the default MemoryStore, sessions survive server restarts.

## 📦 Install

```bash
npm install express-session connect-sqlite3
```

## ⚙️ Basic setup

```javascript
const session = require('express-session');
const SQLiteStore = require('connect-sqlite3')(session);

app.use(session({
  store: new SQLiteStore({
    db: 'sessions.sqlite',
    dir: './'
  }),
  secret: 'my-secret',
  resave: false,
  saveUninitialized: false
}));
```

## 🔍 How it works

- `express-session` → Manages user sessions.
- `connect-sqlite3` → Stores sessions in SQLite.
- `db` → Database filename.
- `dir` → Database directory.
- `secret` → Signs the session ID cookie.

## 💡 Example: Save session data

```javascript
app.get('/login', (req, res) => {
  req.session.user = 'John';
  res.send('Session saved!');
});
```

Retrieve session data:

```javascript
app.get('/profile', (req, res) => {
  res.send(`Hello, ${req.session.user}`);
});
```

🔄 **Result:** Session data remains available even after restarting the Node.js server.

## 🔗 Reference

[connect-sqlite3 – npm](https://www.npmjs.com/package/connect-sqlite3)

---
