# 🟢 Node.js Ecosystem

> [!abstract] What is Node.js? **Node.js** is a JavaScript runtime that allows us to execute JavaScript outside the browser, mainly on the server.

## ⚙️ Core ecosystem

|Tool|Purpose|
|---|---|
|**Node.js**|Runs JavaScript|
|**npm**|Installs and manages packages|
|**npx**|Executes packages without global installation|
|**package.json**|Project configuration and dependencies|
|**node_modules/**|Stores installed packages|
|**Express**|Simplifies backend development|
|**Vite**|Frontend development and build tool|

## 📦 Basic commands

```bash
node -v           # Check Node.js version
npm -v            # Check npm version
npm init -y       # Create package.json
npm install       # Install dependencies
npm install express
npm run dev       # Run development script
```

## 🟨 JavaScript with Node.js

**hello.js**

```js
const message = "Hello from Node.js!";

console.log(message);
```

Run it:

```bash
node hello.js
```

## 📁 Modules

Organize code into reusable files.

**math.js**

```js
export const add = (a, b) => a + b;
```

**index.js**

```js
import { add } from "./math.js";

console.log(add(5, 3)); // 8
```

## 🌐 Simple HTTP server

```js
const http = require("node:http");

const server = http.createServer((req, res) => {
  res.end("Hello, server!");
});

server.listen(3000);
```

Open: `http://localhost:3000`

## 📄 package.json

The heart of a Node.js project.

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js"
  }
}
```

Run scripts:

```bash
npm start
npm run dev
```

## 🔗 Learning resource

🎥 [Node.js Ecosystem – YouTube](https://www.youtube.com/watch?v=yMbUr5op98Y)

---

💡 **Remember:** Node.js runs JavaScript, npm manages packages, and libraries/frameworks help us build applications faster.

