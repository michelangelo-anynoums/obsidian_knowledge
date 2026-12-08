# 🔐 Rolling Codes — How They Work

> A security mechanism that changes the access code every time a remote control is used.

![[Pasted image 20261207194457.png|442]]
## ⚙️ The idea

Unlike a fixed code, a rolling code generates a **new code for every transmission**.

Both the transmitter (remote) and receiver (device) share a secret key and a synchronized counter.

## 🔄 How it works

1. Remote generates a new code.
2. Receiver checks whether the code is valid.
3. If valid, access is granted.
4. Both sides advance their counters.
5. The next transmission uses a different code.

## 💻 Simplified example

```python
secret_key = "MY_SECRET_KEY"
counter = 100

def generate_code(key, count):
    return HMAC(key, count)

code = generate_code(secret_key, counter)

print(code)
```

Each transmission uses a new counter:

```text
Transmission 1 → Counter 100 → Code A
Transmission 2 → Counter 101 → Code B
Transmission 3 → Counter 102 → Code C
Transmission 4 → Counter 103 → Code D
```

🔑 Same secret key. Different counter. Different code.

## 📡 Receiver validation

The receiver maintains its own counter and checks incoming codes against an acceptable synchronization window.

```python
if received_code_is_valid:
    unlock()
    counter += 1
else:
    deny_access()
```

The receiver may accept a small range of future counter values to account for missed transmissions.

## 🛡️ Why is it secure?

- **No fixed code:** Every transmission changes.
- **Replay protection:** Previously accepted codes cannot simply be reused.
- **Secret key:** Code generation depends on a shared cryptographic secret.
- **Synchronization:** Transmitter and receiver keep track of the sequence.

## ⚠️ Important distinction

A rolling code is not simply a random number generator.

It is a predictable sequence for authorized devices, generated through a shared secret and a changing counter.

**In short:** Every press creates a new authenticated code, making captured transmissions much less useful to an attacker.

💡 _Common applications: garage doors, car key fobs, alarm systems and wireless access controls._