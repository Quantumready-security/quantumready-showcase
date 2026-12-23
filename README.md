# QuantumReady Security

**Offline-first Post-Quantum Cryptography (PQC) Readiness Assessment & CBOM Auditing.**

> *"We run offline
Most organizations still rely on RSA, ECC, and legacy hashing (MD5/SHA-1) without knowing where they live in their codebase. Waiting for large-scale quantum computers creates **Harvest Now, Decrypt Later (HNDL)** risk today.

**QuantumReady Security** helps small businesses, SaaS teams, and engineering leaders map their cryptographic footprint **100% offline**—zero source code ever leaves the local environment.

---

## How the Multi-Agent Pipeline Works

1. **Scanner Agent (Deterministic Python):** Parses source code and configuration files for real cryptographic usage (`RSA`, `ECDSA`, `X25519`, `TLS`, `AES`, `MD5`, `SHA-1/256`) and outputs a structured JSON **CBOM** (Cryptographic Bill of Materials). Zero LLM guesswork.
2. **PQC Auditor Agent:** Maps each verified CBOM finding against **NIST PQC standards** (`ML-KEM`, `ML-DSA`, `AES-256`), flags **HNDL** exposure, and evaluates context (e.g., recommending `Argon2id/bcrypt` for password hashing instead of fast hashes).
3. **Adversarial Verifier Agent (Evals & Gating):** Double-checks every finding against the original CBOM to block hallucinated IDs and false positives (such as flagging `AES-256` or `SHA-256` as broken). Reports are **blocked** unless verification returns `PASS`.
4. **Executive Translator Agent:** Reconciles all findings (`N/N` count check) into two outputs: a technical migration list for engineers and a **plain-language report** for business owners.

---

## Sample Output (Synthetic Demo Repo)

### Clean Pipeline Verification
`STATUS: PASS | Issues: 0 | Total: 9/9 reconciled`

### Adversarial Fault-Injection Test
Injecting a hallucinated finding (`F-999`) and a false positive (`AES-256` flagged as `high`):
`TEST: FAIL`
- `False positive: AES-256 flagged as high.`
- `Hallucination detected: F-999 does not exist in CBOM.`

### Executive Owner Report (Plain Language)
- **Urgent Today (2):** Weak legacy password hashing (`MD5`) and outdated signatures (`SHA-1`).
- **Prepare Before Quantum Era (4):** `RSA-2048`, `ECDSA-P256`, `TLSv1.2`, and `X25519` hybrid upgrade path.
- **Preventive Upgrade (1):** `AES-128` to `AES-256` roadmap.
- **Already PQC-Ready (2):** `AES-256` and `SHA-256`.

---

## Privacy & Deployment

- **100% Offline / Air-Gapped Ready:** Built with pure Python standard library (`re`, `json`, `collections`). No cloud APIs, no external data retention.
- **Human-in-the-Loop:** Automated findings are reviewed before delivery to reduce noise and tailor crypto-agility roadmaps.

## License & Inquiries

This repository is a public architecture and output showcase. The full auditing engine (`pqc_auditor.py`) and custom rule sets are proprietary.

`Copyright (c) 2026 QuantumReady Security. All rights reserved.`

Interested in a **PQC Readiness Assessment** or collaboration? Contact: **quantumready.security@gmail.com**

