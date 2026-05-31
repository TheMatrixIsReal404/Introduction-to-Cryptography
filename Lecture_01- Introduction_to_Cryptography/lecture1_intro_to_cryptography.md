# Lecture 1: Introduction to Cryptography
 
 
## 1. Overview of the Field: Cryptology
 
**Cryptology** is the overarching discipline, split into two branches:
 
- **Cryptography** — the science of *designing* secure communication systems
- **Cryptanalysis** — the science of *breaking* cryptographic systems
### Taxonomy of Cryptographic Algorithms
 
```
Cryptology
├── Cryptography
│   ├── Symmetric Ciphers
│   │   ├── Block Ciphers (e.g., DES, AES)
│   │   └── Stream Ciphers (e.g., OTP)
│   ├── Asymmetric Ciphers (e.g., RSA, Diffie-Hellman, ECC)
│   ├── Hash Functions (e.g., SHA-256, MD5)
│   └── Protocols (e.g., TLS/SSL, Diffie-Hellman Key Exchange)
└── Cryptanalysis
```
 
| Term | Definition |
|------|------------|
| **Cryptology** | The broad science encompassing both the design and the breaking of secret communication systems. |
| **Cryptography** | The practice of designing algorithms and protocols to secure data — ensuring confidentiality, integrity, and authenticity. |
| **Symmetric Ciphers** | Encryption schemes where the *same key* is used for both encryption and decryption; fast and efficient for bulk data. |
| **Block Ciphers** | Symmetric ciphers that encrypt data in fixed-size chunks (blocks), e.g., DES (64-bit blocks) and AES (128-bit blocks). |
| **Stream Ciphers** | Symmetric ciphers that encrypt data one bit (or byte) at a time, combining each bit of the plaintext with a matching bit from the key to produce ciphertext (e.g., OTP). |
| **Asymmetric Ciphers** | Ciphers using a *key pair* — a public key for encryption and a private key for decryption; used for key exchange and digital signatures (e.g., RSA, Diffie-Hellman, ECC). |
| **Hash Functions** | One-way functions that map input data of arbitrary size to a fixed-size output (hash/digest); used for integrity checking, digital signatures, and password storage. |
| **Protocols** | Structured procedures that combine cryptographic primitives (ciphers, hashes, signatures) to achieve secure communication goals, e.g., TLS/SSL. |
| **Cryptanalysis** | The study of methods for breaking or weakening cryptographic systems — analyzing ciphers to find vulnerabilities without knowing the key. |
 
---
 
## 1a. Modern Applications of Cryptography
 
Cryptography is not just for computers — it is embedded in nearly every piece of consumer and enterprise technology today.
 
| Domain | Examples |
|--------|---------|
| **Network & PC Security** | VPNs, SSH (secure remote login), TrueCrypt (disk encryption), PGP & S/MIME (email encryption) |
| **Mobile & Wireless** | GSM cell phone voice encryption (one of the first mass-consumer crypto deployments), Wi-Fi (WPA2/WPA3) |
| **Embedded Systems & Hardware** | Smart bank cards (chip-and-PIN), ATMs, electronic passports (e-Passports), national citizen ID cards |
| **Digital Rights Management (DRM)** | iTunes media protection, Amazon Kindle eBook encryption |
| **Web & Internet** | HTTPS/TLS securing every browser session, online banking, e-commerce |
 
### Cryptography vs. Full IT Security
 
> Cryptography is a **necessary but not sufficient** condition for security.
 
You cannot build secure applications *without* cryptography — but cryptography alone is not enough. Full security also requires:
- Secure hardware (tamper-resistant chips)
- Secure operating systems and software (no exploitable bugs)
- Correct implementation of cryptographic protocols
- Sound key management practices
---
 
## 2. Historical Context & Basic Facts
 
| Era | Development |
|-----|-------------|
| ~2000 B.C. | Earliest known encryption signs in ancient Egypt |
| Ancient–1976 | All ciphers were **symmetric** (single shared key) |
| **1976** | Public-key (asymmetric) cryptography introduced by **Diffie, Hellman & Merkle** |
| Today | Most protocols use **hybrid schemes** (symmetric + asymmetric) |
 
> **Hybrid Schemes:** Combine symmetric ciphers (for fast bulk encryption and message authentication) with asymmetric ciphers (for key exchange and digital signatures).
 
### A Third Class: Hash Functions
 
Alongside symmetric and asymmetric ciphers, **hash functions** form a third fundamental class of cryptographic algorithm. They take any input and produce a fixed-size fingerprint of it (called a digest or hash) — and crucially, you cannot reverse the process to recover the original input. You will encounter them regularly in the context of digital signatures and password storage.
 
> Hash functions are covered in full in Lecture 20.
 
---
 
## 3. Symmetric Cryptography
 
**Also called:** Private-key, single-key, or secret-key cryptography.
 
### The Core Problem
Alice and Bob want to communicate securely over an insecure channel (e.g., the Internet), while an adversary **Oscar** can read everything on the channel.
 
### Solution: Encryption with a Shared Key
 
```
Alice                         Bob
  |   -- encrypt(x, K) → y -->  |
  |                            decrypt(y, K) → x
  |              [Oscar sees only y]
```
 
**Key Terms:**
- **x** = plaintext (original message)
- **y** = ciphertext (encrypted message)
- **K** = secret key (shared securely in advance)
- **Key space** = the set of all possible keys {K₁, K₂, ..., Kₙ}
**How it works:**
- Encryption turns plaintext x into ciphertext y using key K
- Decryption reverses the process — applying the same key K to y recovers x
- Security is reduced entirely to keeping the key K secret
> ⚠️ **Critical point:** The key must be shared via a *secure channel* (e.g., in-person, courier, WPA setup). If an attacker learns the key, the entire system is broken.
 
---
 
## 3a. Kerckhoffs's Principle — The Golden Rule of Cryptography
 
For over 4,000 years, the prevailing belief was that keeping an encryption *algorithm* secret made the system more secure. This is now recognized as a **dangerous fallacy**.
 
In **1883**, Auguste Kerckhoffs formulated a principle that became the cornerstone of modern cryptographic design:
 
> **"A cryptosystem should be secure even if everything about the system — except the key — is public knowledge."**
 
### Why This Matters
 
- **Secret algorithms cannot be trusted.** History is full of designers who built "homemade" proprietary ciphers they believed were unbreakable — the Enigma machine being a famous example. Many were broken.
- **Public scrutiny is the only proof of strength.** If the world's best cryptanalysts study an algorithm for years and cannot break it, we can have reasonable confidence in it. A secret algorithm gets no such scrutiny.
- **The key is the only legitimate secret.** All security must rest on the secrecy of the key, not the obscurity of the algorithm.
### Practical Takeaway
 
| ❌ Do NOT use | ✅ DO use |
|--------------|----------|
| Proprietary or "home-grown" algorithms | Publicly standardised algorithms (AES, RSA, SHA-2, etc.) |
| Unreviewed or unproven cryptographic schemes | Algorithms vetted by the global cryptographic community |
| "Security through obscurity" | Open, peer-reviewed, standardised protocols |
 
> This principle directly explains why AES was chosen through an open public competition, and why you should never roll your own crypto.
 
---
 
## 4. Brute-Force (Exhaustive Key Search) Attack
 
- Does not need to know how the cipher works internally — it simply tries keys one by one and checks whether the decrypted output makes sense
- Requires at least one known plaintext-ciphertext pair — that is, the attacker knows both the original message and its encrypted form for a sample piece of data
- Tries all keys until the correct one is found
### Key Length vs. Security
 
| Key Length | Key Space | Security Estimate |
|------------|-----------|-------------------|
| 64 bits | 2⁶⁴ | **Insecure** — breakable in days or less |
| 128 bits | 2¹²⁸ | **Secure** — decades (without quantum computers) |
| 256 bits | 2²⁵⁶ | **Secure** — also resistant to quantum computers |
 
> ⚠️ **Important:** A large key space alone does *not* guarantee security. The cipher must resist **all** types of attack, including analytical ones.
 
---
 
## 5. One-Time Pad (OTP)
 
### A Quick Note on XOR
The OTP is built on a simple operation called **XOR** (written ⊕), which works on individual bits (0s and 1s):
 
| Plaintext bit | Key bit | Result (ciphertext bit) |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 1 | 1 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
 
The pattern: XOR outputs **1 only when the two bits differ**. The useful property: applying XOR twice with the same key bit always recovers the original — which is exactly what makes it work for encryption and decryption.
 
### Definition
The OTP is an **unconditionally secure** cryptosystem — it cannot be broken even with infinite computational resources.
 
- Based on Vernam's stream cipher, formalized by Mauborgne
- Operates on individual bits: each bit of the plaintext is combined with a matching bit from the key using XOR
**Encryption:** combine each plaintext bit with a key bit using XOR → produces a ciphertext bit
**Decryption:** apply XOR again with the same key bit → recovers the original plaintext bit
 
### Why Is It Secure?
If every key bit is **truly random and independent**, then for every observed ciphertext bit, both possible plaintext values (0 and 1) are equally probable — meaning an attacker gains zero information about the original message. The system is provably unbreakable.
 
### The Fatal Flaw
**The key must be as long as the message and used only once.**
- Reusing the key destroys security entirely
- Impractical for most real-world uses (e.g., a 1 GB attachment needs a 1 GB key)
---
 
## 6. Historical Ciphers
 
### 6.1 Substitution Cipher
 
**Idea:** Replace each plaintext letter with a fixed, different letter according to a substitution table.
 
Example mapping: A→k, B→d, C→w, ...
So "ABBA" encrypts to "kddk"
 
**Key space:** 26! ≈ 2⁸⁸ possible substitution tables — huge!
 
#### Attack 1: Brute-Force
26! keys are far too many to try exhaustively — brute-force is infeasible.
 
#### Attack 2: Letter Frequency Analysis ← **this breaks it**
- Letter frequencies in English are well-known (e.g., 'E' ≈ 13%, 'T' ≈ 9%)
- Substitution ciphers **preserve letter frequencies** from plaintext to ciphertext
- By matching frequency patterns, an attacker can recover the key without exhaustive search
**Example:**
Ciphertext: `iq ifcc vqqr fb rdq vfllcq na rdq cfjwhwz hr bnnb hcc hwwhbsqvqbre hwq vhlq`
Most frequent letter 'q' → maps to 'E' → iteratively decode → plaintext:
`WE WILL MEET IN THE MIDDLE OF THE LIBRARY AT NOON ALL ARRANGEMENTS ARE MADE`
 
Also useful: bigram frequencies (e.g., "TH" is very common in English), trigrams, etc.
 
> **Key Lesson:** A large key space is *not sufficient*. An encryption scheme must withstand **all** possible attacks.
 
---
 
## 6a. Complete Classification of Attacks
 
### The Fundamental Asymmetry of Attack vs. Defence
 
> The designer of a cryptosystem must defend against **every possible attack**.
> The attacker only needs to find **one** successful attack vector for the entire system to collapse.
 
This asymmetry is why cryptographic security is so difficult — and why even a single overlooked weakness is fatal.
 
### Attack Categories
 
#### 1. Classical Cryptanalysis
Attacks that operate on the mathematical or statistical properties of the cipher itself.
 
| Type | Description |
|------|-------------|
| **Brute-Force / Exhaustive Key Search** | Try every possible key until the correct one is found; feasibility depends entirely on key space size |
| **Analytical Attacks** | Exploit mathematical structure or statistical patterns (e.g., letter frequency analysis on substitution ciphers) |
 
#### 2. Social Engineering
Bypasses the mathematics entirely by **attacking the human element**.
 
- Tricking employees into revealing passwords or keys (phishing, pretexting)
- Bribery or coercion of insiders
- Impersonating IT support to gain access credentials
> A system with unbreakable 256-bit encryption is instantly compromised if an employee can be convinced to hand over their password.
 
#### 3. Implementation Attacks (Side-Channel Analysis)
Does not attack the algorithm — attacks the **physical hardware running it**. For example, an attacker can monitor a device's power consumption during encryption, or measure how long certain operations take; both can leak information about the secret key without ever breaking the algorithm mathematically.
 
> Side-channel attacks are a major concern for embedded systems (smart cards, IoT devices, ATMs) and are an active area of modern cryptographic research.
 
---
 
### 6.2 Shift Cipher (Caesar Cipher)
 
**History:** Allegedly used by Julius Caesar; one of the oldest known ciphers.
 
**Idea:** Shift each letter k positions forward in the alphabet, wrapping from Z back to A.
 
**Example (k = 7):**
 
| Plaintext letter | Position | +7 | Ciphertext letter |
|:---:|:---:|:---:|:---:|
| A | 0 | 7 | H |
| T | 19 | 26 → wraps to 0 | A |
| T | 19 | 26 → wraps to 0 | A |
| A | 0 | 7 | H |
| C | 2 | 9 | J |
| K | 10 | 17 | R |
 
Plaintext "ATTACK" → Ciphertext "HAAHJR"
 
To decrypt, simply shift each letter back by k positions.
 
**Is it secure? No.** There are only 26 possible shift values, so every possibility can be tried in seconds. It is also vulnerable to letter frequency analysis.
 
> Lecture 2 introduces modular arithmetic, which gives us the compact mathematical language to express the shift cipher precisely.
 
---
 
### 6.3 Affine Cipher
 
An extension of the shift cipher using a two-part key.
 
**Idea:** Instead of only shifting each letter, also multiply its position by a second value before shifting. This produces a more scrambled result than a plain shift, but the total number of usable key combinations is still only 312 — far too small to be secure.
 
Like the shift cipher, it is broken easily by brute-force or letter frequency analysis.
 
> Lecture 2 covers the modular arithmetic behind the affine cipher in full.
 
---
 
## 7. The Enigma Machine (WWII)
 
- A mechanical cipher device used by Nazi Germany
- Famously broken by Allied cryptanalysts (most notably Alan Turing's team at Bletchley Park)
- Represented a major leap in cipher complexity over simple substitution, but still fell to analytical attacks
- Illustrates that complexity and secrecy of design do not guarantee security
---
 
## 8. DES — Data Encryption Standard
 
- Encrypts **64-bit blocks** of data
- Developed by IBM, influenced by the NSA; design criteria were never published
- Key length: **56 bits** → now considered insecure (key space too small)
- **3DES** (triple DES): applies DES three times with different keys → still widely used
- **Replaced by AES in 2000**
### Shannon's Building Blocks: Confusion & Diffusion
 
Claude Shannon identified two primitive operations for building strong ciphers:
 
1. **Confusion** — obscures the relationship between the key and ciphertext
   → Achieved via *substitution* (used in both DES and AES)
2. **Diffusion** — spreads the influence of a single plaintext bit across many ciphertext bits, hiding statistical structure
   → Achieved via *permutation* (bit shuffling in DES)
Neither alone is sufficient. They must be **combined** to form **product ciphers**.
 
### Product Ciphers
- Apply rounds of confusion + diffusion repeatedly
- Achieve the **avalanche effect**: flipping 1 plaintext bit changes ~50% of ciphertext bits on average
- Most modern block ciphers (DES, AES) are product ciphers
---
 
## 9. AES — Advanced Encryption Standard
 
- Currently the **most widely used symmetric cipher**
- Selected by NIST through a multi-year public competition
### Requirements for AES Candidates
- Block size: **128 bits**
- Supported key lengths: **128, 192, or 256 bits**
- Strong security, efficient in both software and hardware
### The AES Competition (5 Finalists, 1999)
| Algorithm | Submitter |
|-----------|-----------|
| Mars | IBM |
| RC6 | RSA Laboratories |
| **Rijndael** | J. Daemen & V. Rijmen ← **WINNER** |
| Serpent | Eli Biham et al. |
| Twofish | B. Schneier et al. |
 
**Rijndael was selected as AES in October 2000.**
No effective analytical attacks have been found that significantly reduce its effective key space.
 
---
 
## 9a. Real-World Use Cases
 
Cryptographic algorithms are rarely used in isolation — real systems combine multiple techniques:
 
| Use Case | Cryptographic Tools Used | Why |
|----------|--------------------------|-----|
| **Banking / Financial systems** | Symmetric (AES) + Asymmetric (RSA/DH) hybrid | Asymmetric for key exchange; symmetric for fast bulk data encryption |
| **Web security (HTTPS/TLS/SSL)** | Asymmetric key exchange + Symmetric encryption + Hash functions | Establishes a shared session key securely, then encrypts traffic efficiently |
| **Password storage** | Hash functions (e.g., bcrypt, SHA-256 with a salt) | Passwords are never stored in plaintext — only their hash is stored. A *salt* is a random value added to the password before hashing so that two users with the same password still produce different hashes, making bulk attacks harder. |
| **Digital signatures** | Asymmetric keys + Hash functions | Allows the sender to mathematically prove a message came from them and wasn't tampered with. Covered in depth in later lectures. |
 
> The practical art of cryptography is choosing and combining the **right tools for the right job**, balancing speed, security strength, and operational complexity.
 
---
 
## 10. Lessons Learned
 
1. **Never design your own crypto algorithm** unless you have a team of experienced cryptanalysts reviewing it.
2. **Do not use unproven algorithms or protocols.**
3. **A large key space alone does not make a cipher secure** — it must resist analytical attacks too.
4. **Key length guidelines for symmetric ciphers:**
   - 64 bits → insecure (except for extremely short-lived data)
   - 128 bits → secure for several decades (absent quantum computers)
   - 256 bits → likely secure even against quantum computers
---
 
## 11. Recommended Resources
 
**Textbook:**
- Paar & Pelzl, *Understanding Cryptography* (Springer) — [crypto-textbook.com](http://www.crypto-textbook.com)
**Further Reading:**
- Menezes, van Oorschot, Vanstone — *Handbook of Applied Cryptography*
- Simon Singh — *The Code Book* (history of cryptography, accessible read)
- David Kahn — *The Codebreakers*
**Software:**
- [CrypTool](http://www.cryptool.de) — interactive demos of many classical and modern ciphers