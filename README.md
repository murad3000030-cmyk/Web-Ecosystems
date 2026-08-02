# Web-Ecosystems
Cryptography

# Cryptography in Web Ecosystems
> **A Curated, Applied Study of 12 Essential Web-Sites for Mastering Web Security**

---

## 📌 Project Overview
This project serves as a comprehensive educational and practical roadmap for mastering modern applied cryptography within web applications[cite: 1, 2]. Based on the core principle that **over 95% of real-world cryptographic failures stem from implementation and configuration mistakes rather than underlying mathematical flaws**[cite: 1, 2], this repository presents a structured **Four-Pillar Framework** to guide developers and security professionals from foundational theory to practical defense and browser APIs[cite: 1, 2].

---

## 👤 Author Information
* **Student Name:** Murad Bashar Hussein Khalil (مراد بشار حسين خليل)[cite: 1, 2]
* **University ID:** `s12028121`[cite: 1, 2]
* **Email:** [s12028121@stu.najah.edu](mailto:s12028121@stu.najah.edu)[cite: 1, 2]
* **Institution:** An-Najah National University - Computer Engineering Department (2026)[cite: 1, 2]

---

## 🏛️ The Four-Pillar Framework
The project organizes 12 essential web platforms into four distinct pillars designed to balance theory, attack mechanisms, defense strategies, and industry context[cite: 1, 2]:

| Pillar | Focus Area | Essential Resources[cite: 2] | Core Objective |
| :--- | :--- | :--- | :--- |
| **Pillar I** | **Theory & Foundations**[cite: 1, 2] | LearnCryptography.com, GaryKessler.net, IACR.org, TikZ[cite: 1, 2] | Master math basics, primitive properties, and academic papers[cite: 1, 2]. |
| **Pillar II** | **Offense & Practical Exploitation**[cite: 1, 2] | CryptoHack.org, Cryptopals.com, FactorDB.com, ECC Calc, StackExchange, Reddit[cite: 1, 2] | Hands-on attack scenarios (padding oracles, bit flipping, RSA factorization)[cite: 1, 2]. |
| **Pillar III** | **Defense & Systems Hardening**[cite: 1, 2] | BetterCrypto.org (Applied Crypto Hardening), W3C WebCrypto API[cite: 1, 2] | Secure TLS configurations, web server hardening, native browser crypto[cite: 1, 2]. |
| **Pillar IV** | **Context & Web Identity**[cite: 1, 2] | Keybase.io, Crypto Market Dashboards[cite: 1, 2] | Web-of-Trust models, identity verification, and ecosystem awareness[cite: 1, 2]. |

---

## 🗺️ Recommended 12-Week Roadmap
To get the most out of this repository, follow this structured learning path[cite: 2]:

1. **Phase 1: Math & Fundamentals (Weeks 1–3)**[cite: 2]
   * Complete basic modular arithmetic and RSA/AES theory on *LearnCryptography* and *CryptoHack*[cite: 1, 2].
2. **Phase 2: Practical Attacks (Weeks 4–6)**[cite: 2]
   * Solve Sets 1–3 on *Cryptopals* (CBC bit-flipping, ECB decryption)[cite: 1, 2].
3. **Phase 3: Hardening & TLS Setup (Weeks 7–8)**[cite: 2]
   * Implement configuration guides from *BetterCrypto.org* for Web Servers (Nginx/Apache)[cite: 1, 2].
4. **Phase 4: In-Browser Cryptography (Weeks 9–10)**[cite: 2]
   * Practice key generation and encryption using the native `window.crypto.subtle` API[cite: 1, 2].
5. **Phase 5: Real-World Audit & Identity (Weeks 11–12)**[cite: 2]
   * Setup PGP identity on *Keybase.io* and research current vulnerabilities via *IACR ePrint*[cite: 1, 2].

---

## ⚠️ Critical Security Rules for Web Developers
* ❌ **Never Roll Your Own Crypto:** Always use peer-reviewed, standard cryptographic libraries[cite: 1, 2].
* ❌ **Avoid AES-ECB:** ECB mode leaks patterns in plaintext; always use AEAD modes like **AES-GCM** or **ChaCha20-Poly1305**[cite: 1, 2].
* ❌ **No Hardcoded Secrets:** Never embed keys or API tokens inside source code or frontend bundles[cite: 1, 2].
* ✔️ **Key Length Minimums:** Ensure RSA $\ge$ 2048 bits (3072+ recommended) and ECC $\ge$ 256 bits[cite: 2].

