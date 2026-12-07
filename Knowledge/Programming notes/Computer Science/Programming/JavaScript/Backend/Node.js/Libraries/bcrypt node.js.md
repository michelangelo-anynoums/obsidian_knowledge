# 🔐 bcrypt — Password Hashing (Node.js)

> Securely hashes passwords before storing them in the database and verifies passwords during login.

## 📦 Installation

```bash
npm install bcrypt
```

## 1. 🔒 Hash a password

Convert a plain-text password into a secure hash.

```js
const bcrypt = require('bcrypt');

const password = 'myPassword123';

const hashedPassword = await bcrypt.hash(password, 10);
```

- `10` → Salt rounds (cost factor).
- Same password produces different hashes because **bcrypt** generates a random salt.

## 2. 💾 Store the hash

Store the hashed password, **never the original password**.

```js
await User.create({
  username: 'john',
  password: hashedPassword
});
```

## 3. 🔑 Compare passwords (Login)

Check whether the entered password matches the stored hash.

```js
const isMatch = await bcrypt.compare(
  enteredPassword,
  user.password
);

if (isMatch) {
  console.log('✅ Login successful');
} else {
  console.log('❌ Invalid password');
}
```

## ⚡ Quick Reference

|Method|Purpose|
|---|---|
|`bcrypt.hash()`|Hash a password|
|`bcrypt.compare()`|Verify a password|
|`bcrypt.genSalt()`|Generate a salt|

## 🧠 Remember

- 🔐 Hash before saving passwords.
- 🚫 Never store plain-text passwords.
- 🔑 Use `compare()` during login.
- 🧂 bcrypt automatically handles salts.
- ⚙️ `10` is a common starting cost factor; adjust it based on performance and security needs.

**Hashing ≠ Encryption:** Hashes are one-way. You cannot decrypt a bcrypt hash to recover the original password.

---
