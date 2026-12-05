# HTB Starting Point — Crocodile

**Difficulty:** Very Easy | **OS:** Linux | **XP:** 150

Target IP (example from session): `10.129.1.15`

```bash
export ip=10.129.1.15
```

---

## 1. Nmap Scan

```bash
nmap -sC -sV $ip
```

- `-sC` — runs Nmap's default scripts
- `-sV` — service/version detection

### Results

| Port | State | Service | Version |
|------|-------|---------|---------|
| 21/tcp | open | ftp | vsftpd 3.0.3 |
| 80/tcp | open | http | Apache httpd 2.4.41 (Ubuntu) |
| 1433/tcp | filtered | ms-sql-s | — |
| 38292/tcp | filtered | landesk-cba | — |

Key finding on port 21:
```
ftp-anon: Anonymous FTP login allowed (FTP code 230)
-rw-r--r--  1 ftp ftp  33 allowed.userlist
-rw-r--r--  1 ftp ftp  62 allowed.userlist.passwd
```

---

## 2. Anonymous FTP Access

Connect and log in anonymously (username `anonymous`, any/blank password):

```bash
ftp $ip
Name: anonymous
```

- FTP response code for successful anonymous login: **230**
- Username supplied at the login prompt: **anonymous**

List and download available files:

```bash
ls
get allowed.userlist
get allowed.userlist.passwd
```

### File Contents

**allowed.userlist**
```
aron
pwnmeow
egotisticalsw
admin
```
> Higher-privilege-sounding username: **admin**

**allowed.userlist.passwd**
```
root
Supersecretpassword1
@BaASD&9032123sADS
rKXM59ESxesUFHAd
```

These two files look like a potential username/password list pairing for the login portal found later on the web service.

---

## 3. Web Enumeration

### Confirm web server version
```bash
nmap -sV $ip
```
Confirms: **Apache httpd 2.4.41 (Ubuntu)** on port 80.

### Directory/File Brute Force with Gobuster

```bash
gobuster dir -u http://$ip -w /usr/share/wordlists/dirb/common.txt -x php
```

- `-x php` — tells Gobuster to also look for files with the `.php` extension

### Results

| Path | Status | Notes |
|------|--------|-------|
| `/assets` | 301 | redirect |
| `/config.php` | 200 | empty response (size 0) |
| `/css`, `/js`, `/fonts` | 301 | static asset dirs |
| `/dashboard` | 301 | redirect — likely post-auth area |
| `/index.html` | 200 | "Smash - Bootstrap Business Template" homepage |
| `/login.php` | 200 | **Login form — authentication entry point** |
| `/logout.php` | 302 | redirects to `login.php` |
| `/server-status` | 403 | forbidden |

> Key file identified: **`login.php`** — a Bootstrap-based sign-in form (`Username` / `Password` fields), the entry point for authenticating to the web service.

---

## 4. Next Steps (for credential access)

- Try credential pairs combining usernames from `allowed.userlist` with passwords from `allowed.userlist.passwd` against `/login.php`.
- Likely candidate: `admin` + one of the listed passwords.
- After authenticating, check `/dashboard` for the flag.

---

## Summary of Task Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Nmap switch for default scripts | `-sC` |
| 2 | Service version on port 21 | `vsftpd 3.0.3` |
| 3 | FTP code for anonymous login allowed | `230` |
| 4 | Username to log in anonymously | `anonymous` |
| 5 | Command to download files from FTP | `get` |
| 6 | Higher-privilege-sounding username | `admin` |
| 7 | Apache version | `2.4.41` |
| 8 | Gobuster switch for specific filetypes | `-x` |
| 9 | PHP file for authentication | `login.php` |

---

## Tools Used
- `nmap` — port/service scanning
- `ftp` — anonymous FTP file retrieval
- `gobuster` — web directory/file brute forcing
- `curl` — manual HTTP requests

## Key Takeaways
- Anonymous FTP access exposed credential-related files that were not meant to be public.
- Default/misconfigured services (anonymous FTP) can leak information useful for attacking other services (web login).
- Directory brute-forcing revealed hidden endpoints (`login.php`, `dashboard`) not linked from the main site.
