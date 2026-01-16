# Engineering Projects

A growing collection of architectural breakdowns, technical case studies, and code demonstrations.

---

## 💵 Commercial / SaaS

### [Essential Oil Knowledge Engine](./essentialEngine/README.md)
**Status:** In Development (Private Proprietary)  
**Stack:** Go, PostgreSQL (pgvector), Redis, HTMX, Docker

A B2B RAG platform for evidence-based aromatherapy protocols.
Since the code is closed-source, I have published a detailed architectural breakdown focusing on:
*   RAG pipeline for user prompt vectorization.
*   Cost-optimization strategies using Redis.
*   The "Bounded Generation" logic to prevent hallucinations.

[**→ View Architecture & Logic**](./essentialEngine/README.md)

---

## 🔧 Open Source & Tools

### [KeyCrypt](https://github.com/theaaronn/keycrypt)
**Stack:** Go (Standard Library)

A minimalist CLI utility for generating cryptographically secure keys with support for multiple encoding specs (Hex, Base32, Base64, URL-Safe).
*   **Unix Philosophy:** Designed to be used in pipelines (piping to clipboard or env files).
*   **Security-First:** Implementation relies strictly on `crypto/rand` for maximum entropy.
*   **Zero Dependencies:** Built entirely with the Go standard library for portability.

[**→ View Source**](https://github.com/theaaronn/keycrypt)

---

*Return to profile: [github.com/theaaronn](https://github.com/theaaronn)*
