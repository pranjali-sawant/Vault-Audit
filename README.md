# 🔐 Vault Audit — Password Drill

> A browser-based password security simulator built with vanilla JavaScript

---

## About

Vault Audit is a browser-based password security simulator built with vanilla JavaScript. It takes a username and password, checks whether the password is strong or weak, hashes it using SHA-256, applies salting to protect against rainbow table attacks, and simulates a dictionary attack to test if the password can be cracked. At the end, the system shows whether the password is SECURE or CRACKED. Users experience firsthand how weak passwords can be easily broken by attackers and how their personal information can be stolen through simple hacking techniques.

> 🔒 **Privacy first** — Nothing you type ever leaves this page. Every guess and hash happens right here in your browser.

---

## Features

- SHA-256 hashing of entered passwords
- Salt generation to protect against rainbow table attacks
- Salted vs Unsalted mode toggle to compare both approaches
- Live dictionary attack simulation with 425 guess attempts
- Password strength analyser on a scale of 1 to 6
- Final verdict — SECURE or CRACKED with attempt count and time

---

## What I Learned

1. **Dictionary Attack** — An attack where the attacker uses a list of common passwords like "admin", "password", "abcde" to try and crack a system. Weak passwords are highly vulnerable to this attack.

2. **Salting** — A technique where a unique random string is generated and added to each password before hashing. This ensures that even if two users have the same password, their hashes will be completely different. Salting also defeats rainbow table attacks.

3. **Rainbow Table Attack** — An attack where the attacker uses a pre-computed table of billions of common passwords and their hashes. Salting makes this attack useless because the salt changes every hash uniquely.

---

## Tech Used

- **HTML** — structure and layout
- **CSS** — styling and design
- **JavaScript** — logic and interactivity
- **Web Crypto API** — secure random salt generation
- **SHA-256** — custom implementation for password hashing
- **Notepad++** — code editor
- **Microsoft Edge** — browser for testing
- **Claude AI** — used for AI guidance during development

---

## Future Features

- **Audit Logging** — Store logs of every drill attempt including username, password strength, mode (salted/unsalted), result and time. Not implemented currently because storing credentials safely requires a secure backend server, database, and proper access control. Implementing it incorrectly would create a privacy and security risk — the opposite of what this tool stands for.

---

## Author

Made with 💛 by Pranjali — 2nd year B.Tech student specializing in Cybersecurity.  
Building real projects to learn real concepts. 🚀

