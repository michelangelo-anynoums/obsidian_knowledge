# Express Session (`express-session`)

> [!important] Middleware for managing user sessions in Express.js.

## 📦 Installation

```bash
npm install express-session
```

## ⚙️ Basic Setup

```JavaScript
const session = require("express-session");

app.use(
  session({
    secret: "my-secret-key",
    resave: false,
    saveUninitialized: false,
    cookie: {
      maxAge: 1000 * 60 * 60 // 1 hour
    }
  })
);
```

### Configuration Options

- **secret** → Signs the session ID cookie.
    
- **resave** → Avoids saving unchanged sessions.
    
- **saveUninitialized** → Doesn't save empty sessions.
    
- **maxAge** → Cookie lifetime in milliseconds.
    
## 🔐 Creating a Session (Login)

```JavaScript
app.post("/login", (req, res) => {
  req.session.user = {
    id: 1,
    username: "Alex"
  };

  res.send("Logged in!");
});
```

> [!abstract] Note `req.session` stores user data across requests.

## 👤 Accessing Session Data

```JavaScript
app.get("/profile", (req, res) => {
  if (!req.session.user) {
    return res.status(401).send("Unauthorized");
  }

  res.json(req.session.user);
});
```

## 🚪 Destroying a Session (Logout)

```JavaScript
app.post("/logout", (req, res) => {
  req.session.destroy((err) => {
    if (err) return res.sendStatus(500);

    res.clearCookie("connect.sid");
    res.send("Logged out!");
  });
});
```

> [!WARNING] Production Best Practices
> 
> - Use **HTTPS** in production.
>     
> - Set `httpOnly: true` and `secure: true` for production cookies.
>     
> - **Never** use the default `MemoryStore` in production (use a persistent store like Redis or MongoDB).
>     
> - Store sensitive session data on the **server**, not in the cookie.
>     

> [!TIP] Core Concept The browser stores a session ID cookie; the server uses that ID to retrieve the user's session.
