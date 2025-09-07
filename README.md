# Kerbrute Guide

Kerbrute is a powerful tool written in Go that interacts directly with Kerberos (port 88) to enumerate and brute-force Active Directory accounts without locking them out (most of the time). It’s widely used in **red teaming** and **CTFs**.

---

## 🔹 Features

* **Username Enumeration**
  Finds valid AD usernames by requesting a TGT (Ticket Granting Ticket). If a user exists, Kerberos responds differently than when they don’t.

* **Password Spraying**
  Test one password against many users. Useful for catching weak/common passwords (e.g., `Spring2025!`, `Welcome123`).

* **Brute Force**
  Try multiple passwords against one or many accounts.

---

## 🔹 Installation

### Build from Source

```bash
git clone https://github.com/ropnop/kerbrute.git
cd kerbrute
go build -o kerbrute .
```

### Download Precompiled Binary

```bash
wget https://github.com/ropnop/kerbrute/releases/download/v1.0.3/kerbrute_linux_amd64
chmod +x kerbrute_linux_amd64
mv kerbrute_linux_amd64 /usr/local/bin/kerbrute
```

---

## 🔹 Usage Examples

### 1. Username Enumeration

```bash
kerbrute userenum -d DOMAIN.local --dc 192.168.187.140 users.txt
```

* `-d` = AD domain name (e.g., corp.local)
* `--dc` = Domain Controller IP
* `users.txt` = wordlist of possible usernames

### 2. Password Spray (one password for many users)

```bash
kerbrute passwordspray -d DOMAIN.local --dc 192.168.187.140 users.txt "Password123!"
```

### 3. Brute Force (many passwords for one user)

```bash
kerbrute bruteuser -d DOMAIN.local --dc 192.168.187.140 passwords.txt administrator
```

---

## 🔹 Why Kerbrute is Useful

* Faster and stealthier than Hydra/Medusa for Kerberos.
* Helps identify valid usernames early (critical for AD attacks like **AS-REP roasting** and **Kerberoasting**).
* Less chance of triggering lockouts (depends on AD policies).

---

## 🔹 Disclaimer

This repository is for **educational and ethical penetration testing purposes only**. Do not use Kerbrute against networks without explicit permission.

---

## 🔹 References

* Original Repo: [ropnop/kerbrute](https://github.com/ropnop/kerbrute)
* Kerberos Protocol Docs: [Microsoft Docs](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)

