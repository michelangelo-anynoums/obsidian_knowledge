# 🔄 Reverse Shell — Netcat

> [!warning] A reverse shell is a connection where the target machine initiates a connection back to the listener.

## 🧠 How it works

Unlike a bind shell, the target connects to the attacker's machine.

```
┌──────────────────┐       ┌──────────────────┐
│  Attacker        │       │  Target          │
│                  │       │                  │
│  Netcat Listener │◄──────│  Netcat Client   │
│                  │       │                  │
│  Receives        │       │  Initiates       │
│  connection      │       │  connection      │
└──────────────────┘       └──────────────────┘
```

## ⚙️ Netcat basics

**1. Start a listener**

```bash
nc -lv 4444
```

Listens for incoming TCP connections on port `4444`.

**2. Connect from another terminal**

```bash
nc 127.0.0.1 4444
```

Connects to the listener running on localhost.

**3. Test communication**

Type a message in either terminal.

```bash
Hello from client!
```

The message appears in the other terminal.

> [!important] 💡 This demonstrates the basic client-to-listener communication used by reverse connections.

## 🔍 Important concepts

|Term|Meaning|
|---|---|
|Listener|Waits for incoming connections|
|Client|Initiates the connection|
|LHOST|Listening machine's IP|
|LPORT|Listening port|
|Shell|Command-line interface|
|TCP|Connection-oriented protocol|

## ⚠️ Remember

- Reverse shell: target connects back.
- Bind shell: target listens for connections.
- Firewalls and NAT can affect connectivity.
## 🎥 Video Reference

![](https://www.youtube.com/watch?v=bXCeFPNWjsM)