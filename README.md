# Model-Left: Symmetrical Reciprocity Licenses

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](./LICENSE)
[![Status: Draft](https://img.shields.io/badge/Status-Draft_Proposal-amber.svg)](#disclaimer)

**Model-Left** is a collection of modified licence texts that adapt standard open-source software licenses (`MIT`, `GPLv3`, `AGPLv3`, `Apache-2.0`) to enforce **symmetrical fair use** for AI and machine learning model training.

> *"You may freely harvest the public commons — provided your harvest feeds back into the commons."*

---

## Why Model-Left?

Permissive and copyleft licenses were written before internet-scale pretraining. In practice, that gap created an asymmetric dynamic: frontier AI labs ingest public codebases under permissive terms, while reserving the right to restrict public users from conducting basic ML research, withholding model weights, and obscuring training provenance.

Pure **anti-AI / vendor-exclusion licenses** (such as `MITNC` or `NAI` bans) send a clear protest signal, but they turn software into closed-off silos that fracture dependency ecosystems.

**Model-Left** takes a copyleft-inspired middle path: it **allows** model training and ingestion, conditioned on **at least one form of reciprocal return to the commons**, while carving out explicit safe harbors for everyday developers, hobbyists, academics, and infrastructure.

---

## How It Works

### 1. Reciprocal Conditions (Pick at least one)

Any entity training, pretraining, fine-tuning, distilling, or aligning a **Derived Model** using covered code must satisfy **at least one** of the following:

| Condition | Requirement |
| :--- | :--- |
| **(a) Open Artifact Parity** | Release the Derived Model's complete weights, parameters, tokenizers, architecture code, and runtime under an OSI-approved or [Open Source AI Definition (OSAID)](https://opensource.org/ai)-compliant license. |
| **(b) Symmetrical Research Freedom Parity** | If served via an API, product, or hosted interface, do **not** restrict or censor external users from conducting foundational ML/LLM pretraining, tokenization, architecture, or scaling research. Capabilities accessible to internal researchers must remain equally unrestricted for external users. |
| **(c) Equitable Access & Provenance Parity** | Publish a machine-readable **Training Data Bill of Materials (D-BOM)** indexing ingested code and attribution metadata, **and** provide an equitable, non-discriminatory free tier or compute allowance for independent open-source developers and academic researchers. |

If none of these conditions are met, rights to ingest or train on the work are withheld and expressly reserved under applicable law, including **Article 4(3) of EU Directive 2019/790** (text and data mining opt-out).

### 2. Safe Harbors & Exceptions

Reciprocal obligations **do not apply** to:

1. **Ephemeral Inference & RAG:** Transient in-memory processing of code for prompt answering, in-context learning, or retrieval-augmented generation without retention for continual training.
2. **Private, Local Fine-Tuning:** Non-commercial local experimentation (e.g., LoRA adapters) never conveyed or served externally.
3. **Non-Profit Academic Research:** Accredited non-profit educational and scientific research whose methodologies and findings are published open-access.
4. **Deterministic Tools:** Compilers, AST parsers, linters, static analysis, vulnerability scanners, and vector embeddings used strictly for code search or navigation.
5. **Neutral Infrastructure & Mirroring:** Code hosts, package registries, mirrors, transit routing, and web search indexers intended for human discovery.
6. **Legal & Safety Mandates:** Query filtering strictly required to comply with binding criminal statutes, export controls, or child safety laws (distinguishing legal compliance from anti-scientific or competitive gatekeeping).
7. **Notice & 30-Day Cure Period:** Inadvertent, non-willful non-compliance receives a 30-day window after written notice to cure before license rights terminate.

---

