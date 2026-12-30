# 🌐 XSS — Cross-Site Scripting

> [!info] What is XSS? **Cross-Site Scripting (XSS)** is a web vulnerability that allows malicious JavaScript to execute in another user's browser through a vulnerable website.

🎯 **Main idea:** Untrusted input gets interpreted as executable HTML or JavaScript.

![](https://youtu.be/EoaDgUgS6QA)


---

## 🔥 1. Types of XSS

### 1️⃣ Reflected XSS

📌 Malicious input is included in an HTTP request and reflected immediately in the server's response.

**Example — Vulnerable code:**

```js
app.get("/search", (req, res) => {
    res.send(`Results for: ${req.query.q}`);
});
```

**Problem:**

User input is inserted directly into HTML without proper encoding.

**Flow:**

```
Attacker → Malicious URL
              ↓
         Server receives input
              ↓
         HTML response
              ↓
         Victim's browser
```

🛡️ **Prevention:** Context-aware output encoding.

---

### 2️⃣ Stored XSS (Persistent)

📌 Malicious input is saved in a database and executed when another user views the affected content.

**Example — Vulnerable code:**

```js
app.post("/comment", (req, res) => {
    database.save(req.body.comment);
});

app.get("/comments", async (req, res) => {
    const comments = await database.getComments();

    res.send(comments.join("<br>"));
});
```

**Problem:**

User-generated content is stored and later rendered as HTML without sanitization or safe output handling.

**Flow:**

```
Attacker → Injects content
              ↓
          Database
              ↓
       Another user visits
              ↓
        Browser renders it
```

🛡️ **Prevention:** Sanitize HTML when HTML is necessary and use context-aware output encoding.

---

### 3️⃣ DOM-Based XSS

📌 Happens when client-side JavaScript takes untrusted data and inserts it into the DOM unsafely.

**Example — Vulnerable code:**

```js
const input = location.hash.substring(1);

document.getElementById("output").innerHTML = input;
```

**Problem:**

`innerHTML` interprets the input as HTML.

**Secure alternative:**

```js
const input = location.hash.substring(1);

document.getElementById("output").textContent = input;
```

🛡️ **Prevention:** Prefer `textContent` instead of `innerHTML` for plain text.

---

## 🧠 2. Important Differences

|Type|Where input comes from|Persistence|
|---|---|---|
|Reflected|HTTP request|No|
|Stored|Database|Yes|
|DOM-Based|Browser-side JavaScript|Depends|

---

## 🛡️ 3. XSS Prevention

**1. Output Encoding**

Convert special characters into safe representations before displaying untrusted data.

**2. HTML Sanitization**

Use a trusted HTML sanitizer when users are allowed to submit HTML.

**3. Avoid Dangerous DOM Methods**

```js
// ❌ Unsafe for untrusted input
element.innerHTML = userInput;

// ✅ Safe for plain text
element.textContent = userInput;
```

**4. Content Security Policy (CSP)**

An additional browser security layer that restricts which scripts can execute.

Example HTTP response header:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'
```

---

## ⚡ 4. Remember

- 🔴 **Reflected:** Input comes back in the response.
- 🔴 **Stored:** Input is saved and displayed later.
- 🔴 **DOM-Based:** Client-side JavaScript handles input unsafely.
- 🟢 **Output encoding:** Prevents data from being interpreted as code.
- 🟢 **textContent:** Prefer it for displaying plain text.
- 🟢 **CSP:** Adds another layer of protection.

> 💡 **Golden Rule:** Never trust user input. Treat it as data, never as executable code.