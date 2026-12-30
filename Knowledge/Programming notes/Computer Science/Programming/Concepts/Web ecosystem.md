# 🌐 Web Application Ecosystem & Security

> [!abstract] What is a Web Application? A **web application** is software that runs through a browser and communicates with a server to provide functionality and data.

## 🏗️ Application ecosystem

|Component|Purpose|
|---|---|
|🖥️ Frontend|User interface (HTML, CSS, JS)|
|⚙️ Backend|Business logic and processing|
|🗄️ Database|Stores application data|
|🔌 API|Connects frontend and backend|
|🌐 HTTP/HTTPS|Communication protocol|
|🔐 Authentication|Verifies user identity|
|🛡️ Authorization|Controls user permissions|
|☁️ Hosting|Makes the application available online|

## 🔄 How it works

```
👤 User
  |
  v
🖥️ Frontend (Browser)
  |
  v
🔌 API Request (HTTP)
  |
  v
⚙️ Backend (Server)
  |
  v
🗄️ Database
  |
  v
📨 Response → Browser
```

## 🔐 Web application security

Security protects applications, users, and sensitive information.

|Concept|Meaning|
|---|---|
|XSS|Injecting malicious scripts into web pages|
|SQL Injection|Manipulating database queries|
|CSRF|Tricking users into unwanted requests|
|Broken Access Control|Accessing resources without permission|
|Authentication|Verifying identity|
|Encryption|Protecting sensitive information|

## ⚠️ XSS — Cross-Site Scripting

An attacker injects JavaScript into a website that executes in another user's browser.

**Example of vulnerable code:**

```js
element.innerHTML = userInput;
```

If `userInput` contains HTML or JavaScript, the browser may interpret it as code.

**Safer approach:**

```js
element.textContent = userInput;
```

This treats the input as plain text rather than HTML.

### 🛡️ XSS prevention

- Avoid inserting untrusted input with `innerHTML`.
- Encode output according to its context.
- Sanitize HTML when HTML input is necessary.
- Use Content Security Policy (CSP).
- Use secure cookies (`HttpOnly`, `Secure`, `SameSite`).

## 🔑 Essential security principles

- **Validate:** Check incoming data.
- **Authenticate:** Verify who the user is.
- **Authorize:** Check what the user can access.
- **Encrypt:** Protect sensitive information.
- **Update:** Keep dependencies and frameworks patched.
- **Minimize:** Never expose secrets or credentials in frontend code.

## 🎥 Learning resources

- 🌐 ![Everything You NEED to KNOW About Web Applications](https://www.youtube.com/watch?v=_higfXfhjdo)
- ⚠️ [XSS — Cross-Site Scripting](https://www.youtube.com/watch?v=A3R2SDJRDXI)

---

💡 **Remember:** A web application is more than frontend and backend. Security must be considered at every layer, from user input to database access.