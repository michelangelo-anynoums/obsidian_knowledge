# 🗄️ better-sqlite3

> A fast, synchronous SQLite library for Node.js. Store, read, update, and delete data using SQL.

## 📦 Installation

```bash
npm install better-sqlite3
```

## 🚀 Basic setup

```js
const Database = require('better-sqlite3');

const db = new Database('app.db');
```

Creates (or opens) an SQLite database called `app.db`.

## 🏗️ Create a table

```js
db.exec(`
  CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    age INTEGER
  )
`);
```

`db.exec()` executes SQL statements.

## ➕ Insert data

```js
const insert = db.prepare(`
  INSERT INTO users (name, age)
  VALUES (?, ?)
`);

insert.run('Alex', 25);
```

- `prepare()` → prepares an SQL statement.
- `run()` → executes INSERT, UPDATE or DELETE.

## 🔍 Read data

```js
// Get one user
const user = db.prepare(
  'SELECT * FROM users WHERE id = ?'
).get(1);

// Get all users
const users = db.prepare(
  'SELECT * FROM users'
).all();

console.log(users);
```

- `get()` → returns one row.
- `all()` → returns all matching rows.
- `iterate()` → returns an iterator over rows.

## ✏️ Update data

```js
db.prepare(`
  UPDATE users
  SET age = ?
  WHERE id = ?
`).run(30, 1);
```

## 🗑️ Delete data

```js
db.prepare(
  'DELETE FROM users WHERE id = ?'
).run(1);
```

## 🔄 Transactions

Execute multiple database operations as a single transaction.

```js
const transfer = db.transaction(() => {
  db.prepare(
    'UPDATE accounts SET balance = balance - 100 WHERE id = 1'
  ).run();

  db.prepare(
    'UPDATE accounts SET balance = balance + 100 WHERE id = 2'
  ).run();
});

transfer();
```

If an operation fails, the transaction is rolled back.

## 🔒 Close database

```js
db.close();
```

Closes the database connection.

---

## 🧠 Quick reference

|Method|Purpose|
|---|---|
|`new Database()`|Open database|
|`db.exec()`|Execute SQL|
|`db.prepare()`|Prepare statement|
|`.run()`|Insert / Update / Delete|
|`.get()`|Get one row|
|`.all()`|Get all rows|
|`db.transaction()`|Run transaction|
|`db.close()`|Close database|

## 🔗 References

- [better-sqlite3 – Official documentation](https://github.com/WiseLibs/better-sqlite3)
- [SQLite – Official website](https://www.sqlite.org/)

---
