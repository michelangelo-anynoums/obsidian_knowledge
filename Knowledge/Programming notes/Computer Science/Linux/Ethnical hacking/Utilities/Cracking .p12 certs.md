# 🔐 Python — Working with Certificates

## 1. PKCS#12 (.p12 / .pfx)

> [!important] A PKCS#12 file is a password-protected container that can hold:

- 🔑 Private key
- 📜 Certificate
- 🔗 Optional certificate chain

**Load a PKCS#12 file:**

```python
from cryptography.hazmat.primitives.serialization import pkcs12

with open("certificate.p12", "rb") as f:
    p12_data = f.read()

private_key, certificate, chain = pkcs12.load_key_and_certificates(
    p12_data,
    b"password"
)

print(certificate)
print(private_key)
print(chain)
```

**Important:** `load_key_and_certificates()` is specifically designed for PKCS#12 files.

## 🔓 Working payload

> [!warning] Simple python script to brute-force the certificate and guess the password.

> [!danger] It's important to install the `cryptography` library.

```bash
pip3 install cryptography # Linux
pip install cryptography # Windows
```
### Payload

```python
from cryptography.hazmat.primitives.serialization import pkcs12

print("Brute-forcing has just started!\n")

# open the certificate
with open("certificate.p12", "rb") as f:
    p12_data = f.read()

wordlist_path: str = "wordlist.txt"
# /usr/share/wordlists/rockyou.txt

# open the wordlist
with open(wordlist_path, "r", encoding="latin-1") as wordlist:
    for password in wordlist:

        encoded_password: bin = password.strip().encode("utf-8")

        try:
            # brute-force
            pkcs12.load_key_and_certificates(p12_data, encoded_password)
            print("Password found! " + password)
            break
        except Exception as wrong_password:
            print("Wrong password! " + password)
            continue

print("Done.")
```

---

## 2. Other Certificate Formats

|Format|Extension|Content|Loader|
|---|---|---|---|
|PKCS#12|`.p12`, `.pfx`|Key + certificate|`pkcs12.load_key_and_certificates()`|
|PEM|`.pem`, `.crt`, `.key`|Text-based key/cert|`load_pem_*()`|
|DER|`.der`, `.cer`|Binary key/cert|`load_der_*()`|

## 3. Loading Different Formats

### 📜 PEM — Certificate

```python
from cryptography import x509

with open("certificate.pem", "rb") as f:
    cert = x509.load_pem_x509_certificate(f.read())

print(cert.subject)
```

### 🔑 PEM — Private Key

```python
from cryptography.hazmat.primitives import serialization

with open("private.key", "rb") as f:
    key = serialization.load_pem_private_key(
        f.read(),
        password=None  # Or b"password"
    )

print(key)
```

### 📦 DER — Certificate

```python
from cryptography import x509

with open("certificate.der", "rb") as f:
    cert = x509.load_der_x509_certificate(f.read())

print(cert.subject)
```

---

## 4. Quick Reference 🧠

|File|Function|
|---|---|
|`.p12` / `.pfx`|`pkcs12.load_key_and_certificates()`|
|`.pem` / `.crt`|`x509.load_pem_x509_certificate()`|
|`.key` (PEM)|`serialization.load_pem_private_key()`|
|`.der` / `.cer`|`x509.load_der_x509_certificate()`|

---

**Remember:**

- 🔐 PKCS#12 → Container holding keys and certificates.
- 📜 PEM → Text-based encoding.
- 📦 DER → Binary encoding.
- 🔑 Private keys may be password-protected independently of the certificate format.

**Useful rule:** Identify the certificate format first, then choose the appropriate loader.

