# Hi, I'm Bhavya Sree Veerabathina

I build **security-focused systems prototypes** and **full-stack applied AI tools**, with an emphasis on explicit threat models, reproducible evaluation, and human-in-the-loop design.

I am preparing my portfolio for graduate study in **Computer Science** (areas of interest: **Systems, Cybersecurity, Applied Cryptography, and Practical AI Systems**).

---

## Featured Projects

### 1. [Decentralized EHR Auditing — Cybersecurity Research Prototype](https://github.com/bhavyasreeveerabathina1-lgtm/decentralized-ehr-audit)
`Solidity` · `Node.js` · `Express` · `Hardhat` · `AES-256-GCM`

An educational prototype comparing a blockchain-backed electronic health record (EHR) audit workflow against a matched in-process baseline using identical API routes, encryption, consent checks, and tamper detection.

- **Evaluation & evidence:** On the recorded 100-row public [MIMIC-IV Clinical Database Demo (v2.2)](https://physionet.org/content/mimic-iv-demo/2.2/) benchmark run (aggregate-only JSON output; no dataset committed), both backends denied 100/100 unauthorized reads, rejected 100/100 ciphertext-tamper trials, and enforced 100/100 revocations.
- **Measured overhead:** Local EVM serial throughput was **2.320 records/s** (median create latency **56.881 ms**) vs. **55.366 records/s** (**2.771 ms**) for the in-process baseline, illustrating transaction overhead with deterministic 95% bootstrap intervals.
- **Security rigor:** Documents trust boundaries, linkable pseudonyms, caller-asserted `AccessReported` events, threat model, and non-production limitations across `docs/`.
- **Verification:** **17/17** unit and integration tests passing (`node --test`) plus Solidity contract compilation (`solc 0.8.37`).

### 2. [Relay AI Operations Workspace](https://github.com/bhavyasreeveerabathina1-lgtm/relay-ai-operations-workspace)
`TypeScript` · `React` · `Vite` · `Express` · `tRPC` · `Drizzle ORM` · `MySQL` · `Vitest`

A full-stack prototype that turns unstructured customer messages, business documents, and sales notes into reviewable operational work across three workflows: support ticket triage, structured text extraction, and sales follow-up drafting.

- **Safety & reliability:** Keeps AI outputs as editable drafts or `needs_review` records rather than automating external actions; includes deterministic fallbacks when model calls are unavailable and keeps provider credentials strictly server-side.
- **Scope & validation:** 3 end-to-end workflows, 4 operations API routes, strict TypeScript checking (`pnpm check`), **6/6** automated tests (`vitest`), and full client/server production build (`pnpm build`).
- **Documentation:** Synthetic walkthrough (`docs/DEMO.md`), route contract (`docs/RELAY_OPERATIONS.md`), and ingestion boundary notes (`docs/INGESTION.md`).

---

## Technical Focus

- **Languages:** TypeScript, JavaScript (ES Modules), Solidity, SQL
- **Backend & Systems:** Node.js, Express, tRPC, Drizzle ORM, MySQL, Docker, REST API design
- **Security & Testing:** AES-256-GCM authenticated encryption, SHA-256/keyed commitments, Hardhat Network, threat modeling, Vitest, `node --test`, GitHub Actions CI
- **Frontend:** React, Vite, Tailwind CSS

---

## Engineering Principles

- **Measure before claiming:** Publish reproducible scripts, exact environments, and limitations alongside metrics.
- **Explicit boundaries:** Separate educational prototypes from production guarantees; never commit secrets or real sensitive data.
- **Human review by default:** Treat automated AI outputs as assistive drafts rather than autonomous decisions.

<!-- Optional: uncomment and fill in when ready
---

## Links

- LinkedIn: https://www.linkedin.com/in/YOUR-HANDLE
- Portfolio / CV: https://YOUR-SITE
- Email: mailto:YOUR-EMAIL
-->
