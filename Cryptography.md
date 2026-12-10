# Cryptography

The science of securing information through mathematical techniques. Five tools at its core:

- **Hashing** (verifying integrity)
- **Symmetric encryption** (fast, shared-key confidentiality)
- **Asymmetric encryption** (no shared secret needed, but slower)
- **MACs** (proving authenticity to someone who shares your key)
- **Digital signatures** (proving authenticity to anyone)

### What is a private key?

A large random number. Nothing else.
## 1. What is each primitive for?
### Hash

- One-way function, fixed size, deterministic
- Provides: integrity
- Does not provide: secrecy, authenticity

**When is a hash cryptographic?**
- Preimage resistant, second-preimage resistant, collision resistant, avalanche effect

### Symmetric encryption

- One shared key for encryption and decryption, fast
- Provides: confidentiality
- Does not provide: integrity (on its own)

### Asymmetric encryption

- A key pair: public and private
- Provides: confidentiality to the key holder, with no shared secret
- Costs: slow, small inputs only

### MAC (Message Authentication Code)

- A hash with a key: HMAC (Hash-based MAC)
- Provides: integrity and authentication
- But not: non-repudiation, replay protection
- Needs: a pre-shared secret

### Signature

- Hash the message, "encrypt" with the private key
- Provides: integrity, authenticity, non-repudiation
- Verifier needs: only the public key

### Which tool for which job?

| You want to... | Use |
|----------------|-----|
| Detect accidental corruption | Hash |
| Store a password | Password hashing function |
| Keep data secret in transit | Symmetric encryption, AEAD mode |
| Prove a message is genuine to someone who shares your key | MAC (HMAC) |
| Prove a message is genuine to anyone, with no shared secret | Signature |
| Agree a key with a stranger | Key agreement |

## 2. When is a hash "broken"?

- **Preimage:** given a hash, find an input
- **Second preimage:** given an input, find another with the same hash
- **Collision:** find any two inputs that agree

They break independently:

- Eve has Alice's password hash. She needs a **preimage** of that hash.
- Eve writes both contracts herself, and Alice signs one: Eve needs a **collision**.
- Eve must match the contract Alice already signed: she needs a **second preimage**.

### Case studies

**Flame, 2012:** An MD5 collision forged a Microsoft code-signing certificate. Malware, signed by a name every Windows machine trusted. Collision resistance alone; preimage resistance was never needed.

**SHAttered, 2017:** Two different PDFs, one SHA-1 digest.

```
38762cf7f55934b34d179ae6a4c80cadccbb7f0a
```

Demonstrated, not theorised. Certificates and signing moved off SHA-1.

## 3. Storing a password

The server must not know your password. It stores a one-way function of it (hash) and compares.

**Not any hash function will do. Why?**

General-purpose hashes are fast, so an attacker can try billions of guesses per second. Password hashes are deliberately slow.

### Fast is the attacker's advantage
- You hash once, at login
- An attacker with the database hashes billions of guesses, offline, on hardware you do not control
- A general-purpose hash is designed to be cheap

### Use a function with a cost you choose
- Argon2id — memory-hard. First choice
- scrypt — memory-hard
- bcrypt — long-standing, widely available
- PBKDF2 — Password-Based Key Derivation Function 2. Iteration count only; the compliance option
- The work factor is a parameter. You set it, and raise it over time

### The standard account creation flow
- Client sends password over TLS to Server
- Server generates a **salt** (random, unique per user)
- Server requests a **pepper** from a Vault/HSM (secret, kept in memory only)
- hash = Argon2id(password + salt + pepper)
- Server stores: user | salt | hash — no pepper in the database
- The salt travels to the database with the hash; the pepper stays in the vault, so a stolen dump is missing one input

### Salt
- A unique random value per user, stored alongside the hash
- Stops: one precomputed table breaking every account at once
- Does not stop: guessing your password
- It is not secret — whoever stole the hash stole the salt with it

### Nonce, Salt, Pepper
| | Nonce | Salt | Pepper |
|---|---|---|---|
| Context | Encryption, sessions | Password hashing | Password hashing |
| Unique | per message | per user | per system |
| Secret? | No | No | Yes |
| Place | Sent over the wire | In the database | In a secure vault or env config |
| Works against | Replay attacks | Rainbow tables | Full database compromise |

### Cracking is guessing, intelligently
- Leaked wordlist + mutation rules + salt → candidate hash, compared against the stored password hash
- SHA-256: millions of guesses/second. Argon2id: a few/second
- Hash each candidate, compare, repeat. The salt makes this per user — the hash function is the only throttle

### The same mechanism: your Wi-Fi
- WPA2 derives its key with PBKDF2 — and uses the network name (SSID) as the salt
- A common SSID has precomputed tables. A unique one does not
- So `NETGEAR` is a worse network name than `hildur-og-jon-2024`

## 4. Where do the numbers come from?
- Every secret so far was "a random value": salt, shared key, public key, private key, nonce…
- Will any random value do? What does "random" mean?

### Predictable, or unpredictable
- **PRNG** — Pseudo-Random Number Generator. Looks random. Knowing its internal state gives you every future output
- **CSPRNG** — Cryptographically Secure PRNG. Knowing past output tells you nothing about the next
- The function name does not tell you which you called

### Where the operating system gets it
- Unpredictable physical events: interrupt timings, key presses, disk latency
- Read it from `/dev/urandom` or `getrandom()`. Do not invent your own
- The hard case: a device with no keyboard, no disk and no user, generating its key the first time it boots

### Debian, 2008
- A patch removed entropy from OpenSSL's generator. Nobody noticed for two years
- The number of possible keys became small enough to simply list
- Every key generated on an affected machine had to be replaced

### How common? Scan of the internet, 2012
- TLS certificates sharing a key: 0.75%
- Suspected same faulty implementations: 1.70%
- TLS hosts whose private key was computed: 0.50%
- SSH hosts, RSA private key computed: 0.03%
- SSH hosts, DSA private key computed: 1.03%
- If keys were picked uniformly at random, the expected number of shared primes in that whole scan is about 10⁻¹³⁷

### A nonce is not a key
- Nonce: a number used once. Signing needs a fresh one every time
- Sign two messages with the same nonce, and anyone who sees both signatures can solve for your private key
- Sony's PlayStation 3 used a constant. Shown at 27C3, 2010

### So: how does a CA key become 4?
- Not broken mathematics. A key that was never generated properly
- What it should have been: a 384-bit number — about 116 decimal digits
- What it was: an integer below 256, so recovering it is a loop over 256 candidates
- Why nobody noticed: a weak key is a valid key. It signs correctly, it verifies correctly, no test fails
- Every other defence assumes the number was unguessable

## 5. Two kinds of encryption
- Symmetric: fast. Needs a shared key first
- Asymmetric: no shared secret needed. Slow, small inputs
- Use the slow one to agree on a shared key. Use the fast one for the data

### Agreeing on a secret in public
- Diffie-Hellman key exchange
- Each side combines its own secret with the other's public value

### The same shape, in four places
- TLS 1.3 — every connection to an https:// site
- SSH — the tool used in labs
- Signal, WhatsApp — end-to-end messaging
- WPA3 (SAE) — Wi-Fi, replacing WPA2 (SAE = Simultaneous Authentication of Equals)
- Recognising the shape matters more than any one protocol

### A shared secret with whom?
- Key agreement alone gives you an encrypted channel to somebody — nothing so far says it is who you think
- Man-in-the-Middle Attack (MitM): Eve runs separate key agreements with Alice and Bob, decrypting and re-encrypting between them, each side thinking they have a secure connection to the other

## 6. Certificates and trust
- What a certificate actually says: "This public key belongs to this name — according to this issuer"
- It is a signed statement. The signature is the only thing doing work
- Standard format: X.509
- Used by TLS/SSL (and therefore HTTPS), smart cards, Secure Boot…

### The chain ends somewhere
- Your browser trusts a leaf (website certificate) because an intermediate signed it
- It trusts the intermediate because a root signed it
- It trusts the root because it was already on your machine
- You did not choose that list. Your operating system and browser vendor did
- See, e.g., in Chrome: F12 → Security tab → View certificate

### eMudhra, one more time
- The eight compromised certificates were intermediates
- They chained to a root in the trust stores of browsers and operating systems worldwide
- Nobody in this room chose emSign. emSign could certify your bank

### Who watches the authorities?
- Certificate Transparency: every issued certificate is published to a public, append-only log
- Browsers refuse certificates that are not in one
- In the eMudhra case: no fraudulent certificate was ever found in the logs

## 7. Keys have a lifecycle
- You have already done this: Tuesday, Lab 2 — `ssh-keygen -t ed25519`
- Two files. One you may copy anywhere. One you may never copy
- `id_ed25519.pub` — hand it out freely
- `id_ed25519` — the number from the start of this lecture

### Who says that key is yours?
- RU credentials → log in → Canvas checks the login, keeps your `.pub` → lab server fetches it, copies it into `~/.ssh/authorized_keys`
- Trust, and no signature anywhere in the chain
- The server trusts your key because it trusts Canvas's login

### Assume it leaked. Now what?
- Where does the key live, and who can read that?
- How do you replace it — and everything trusting it?
- How long until every copy is gone?

## 8. Summary
| You want to… | Use |
|---|---|
| Detect accidental corruption | Hash |
| Store a password | Argon2id |
| Keep data secret in transit | Symmetric encryption, AEAD mode |
| Prove a message is genuine to someone who shares your key | MAC (HMAC) |
| Prove a message is genuine to anyone | Signature |
| Agree a key with a stranger | Key agreement (+ Certificate) |

- The maths was never the weak part
- Don't roll your own crypto
- Use a vetted implementation, and its defaults
- Keep private keys private: not in a repo or a log
- Take keys and nonces from the operating system
- Replace keys that leaked or were easy to guess
- Renew certificates before they expire
- Salt passwords, and raise the cost over time
- Use an AEAD mode; never raw encryption

## 9. Further research
**Q: The eMudhra keys were valid for about eighteen months before anyone noticed. What check would have caught a one-byte private key at issuance, and why does no authority appear to run it?**

A: A key-strength check. Test if the private key falls within a certain range, or test against known weak key blocklists. CA audits (WebTrust, ETSI) check policy and procedure compliance, not the actual randomness of generated key. A weak key  still signs and verifies correctly, so normal certificate validation does not catch it.

**Q: Why is a password manager's master password not subject to the work-factor argument in the same way?**

A: It is still subject to is. A server can rate limit login attempts, a stolen vault file cant be rate limited, the attacker can just guess unlimited times offline. So the work factor is the only defence in this case, not one layer among several.

**Q: Post-quantum key exchange: which rows of the table above are actually threatened, and which are not?**

A: Key agreement and asymmetric encryption/signatures (RSA, Diffie-Hellman, ECDSA) are broken by quantum computers. Hashing and symmetric encryption are only weakened, not broken, bigger key/output sizes fix it.

**Q: What stops an attacker who records today's traffic from reading it after stealing the server's key next year?**

A: Forward secrecy. Each session uses a temporary key that's thrown away afterward, so stealing the server's long term key later does not help decrypt old sessions.