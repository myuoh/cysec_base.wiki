# Cryptography

The science of securing information through mathematical techniques. Five tools at its core:

- **Hashing** (verifying integrity)
- **Symmetric encryption** (fast, shared-key confidentiality)
- **Asymmetric encryption** (no shared secret needed, but slower)
- **MACs** (proving authenticity to someone who shares your key)
- **Digital signatures** (proving authenticity to anyone)

## What is a private key?

A large random number. Nothing else.

## Hash

- One-way function, fixed size, deterministic
- Provides: integrity
- Does not provide: secrecy, authenticity

**When is a hash cryptographic?**
- Preimage resistant, second-preimage resistant, collision resistant, avalanche effect

## Symmetric encryption

- One shared key for encryption and decryption, fast
- Provides: confidentiality
- Does not provide: integrity (on its own)

## Asymmetric encryption

- A key pair: public and private
- Provides: confidentiality to the key holder, with no shared secret
- Costs: slow, small inputs only

## MAC (Message Authentication Code)

- A hash with a key: HMAC (Hash-based MAC)
- Provides: integrity and authentication
- But not: non-repudiation, replay protection
- Needs: a pre-shared secret

## Signature

- Hash the message, "encrypt" with the private key
- Provides: integrity, authenticity, non-repudiation
- Verifier needs: only the public key

## Which tool for which job?

| You want to... | Use |
|----------------|-----|
| Detect accidental corruption | Hash |
| Store a password | Password hashing function |
| Keep data secret in transit | Symmetric encryption, AEAD mode |
| Prove a message is genuine to someone who shares your key | MAC (HMAC) |
| Prove a message is genuine to anyone, with no shared secret | Signature |
| Agree a key with a stranger | Key agreement |

## When is a hash "broken"?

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

## Storing a password

The server must not know your password. It stores a one-way function of it (hash) and compares.

**Not any hash function will do. Why?**

General-purpose hashes are fast, so an attacker can try billions of guesses per second. Password hashes are deliberately slow.
..........