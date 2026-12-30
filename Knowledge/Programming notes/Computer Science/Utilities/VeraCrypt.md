# 🔐 VeraCrypt – Encryption & Basic Usage

> [!important] **VeraCrypt** is a free, open-source encryption tool that protects your files, folders, and drives using strong cryptographic algorithms.

> [!warning] It's the successor to TrueCrypt and is ideal for protecting sensitive information.

![[veracrypt-logo-image.png|363]]
## 🛡️ 1. Main Features

VeraCrypt allows you to:

- 📦 Create encrypted file containers (virtual drives).
- 💾 Encrypt USB drives and partitions.
- 💻 Encrypt entire system disks.
- 🔒 Create hidden volumes for additional privacy.

### 🔑 Encryption Algorithms

|Algorithm|Description|
|---|---|
|AES|⭐ Fast and widely used|
|Serpent|🔐 Strong encryption|
|Twofish|🔐 Alternative encryption|

---

## 📥 2. Installation

Download VeraCrypt from its official website:

🌐 [**VeraCrypt Official Website**](https://www.veracrypt.fr/)

Choose the version for your operating system:

| OS         | Installation File             |
| ---------- | ----------------------------- |
| 🪟 Windows | `.exe`                        |
| 🍎 macOS   | `.dmg`                        |
| 🐧 Linux   | `.tar.bz2` or package manager |

### 🪟 Windows

1. Run the installer.
2. Select **Install**.
3. Follow the setup wizard.

### 🍎 macOS

1. Open the `.dmg` file.
2. Install VeraCrypt.
3. Install macFUSE if required.

### 🐧 Linux

Ubuntu / Debian:

```bash
sudo apt install veracrypt
```

Fedora:

```bash
sudo dnf install veracrypt
```

---

## 📦 3. Create an Encrypted Container

An encrypted container works like a **virtual drive protected by a password**.

Follow these steps:

1. Open VeraCrypt.
2. Click **Create Volume**.
3. Select **Create an encrypted file container**.
4. Choose **Standard VeraCrypt volume**.
5. Select the file location and name.
6. Choose an encryption algorithm (AES is the default).
7. Set the container size.
8. Create a strong password.
9. Choose a filesystem.
10. Click **Format**.

> [!TIP] Recommendation Use a long, unique password and keep a secure backup of important files.

---

## 💻 4. Mount an Encrypted Volume

To access your encrypted files:

1. Open VeraCrypt.
2. Select an available drive letter.
3. Click **Select File**.
4. Choose your encrypted container.
5. Click **Mount**.
6. Enter your password.

> [!SUCCESS] Done! Your encrypted container will appear as a normal drive in your file manager. You can now access your files.

---

## 🔒 5. Dismount an Encrypted Volume

When you're finished:

1. Open VeraCrypt.
2. Select the mounted volume.
3. Click **Dismount**.

> [!IMPORTANT] Remember Always dismount your encrypted volume before disconnecting a USB drive or shutting down your computer.

---

## ⚠️ 6. Security Tips

- 🔑 **Strong Password:** Use a long and unique password.
- 💾 **Backups:** Keep copies of important data.
- 🔒 **Dismount:** Lock your container when finished.
- 🛡️ **Protect Your Keys:** Losing your password or required keyfiles can mean losing access to your data.
- 🔄 **Updates:** Keep VeraCrypt up to date.

---
