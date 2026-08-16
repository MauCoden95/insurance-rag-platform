# Insurance RAG Platform

An enterprise-style **Retrieval-Augmented Generation (RAG)** system for querying insurance policies, products, coverages, endorsements, and internal regulations.

The project simulates the knowledge infrastructure of an insurance company and is designed to explore how RAG systems can be built for real-world business use cases.

## 🎯 Project Goals

The main goal is to build a RAG system capable of answering questions using internal insurance documentation instead of relying only on the knowledge contained in an LLM.

The system will eventually support questions such as:

- What coverages does policy `HOG-10004` have?
- Does `HOG-10004` cover content outside the home?
- Since when has that coverage been active?
- What is the difference between `Hogar Básico` and `Hogar Premium`?
- What coverages does `POL-AUTO-10045` have?
- Why is the premium of one policy different from another?
- What are the underwriting rules for a particular vehicle?
- Which documents support a specific answer?

## 🏢 Simulated Company

The project uses a fictional insurance company:

**Río Sur Seguros S.A.**

The dataset contains simulated business documentation covering:

- Automobile insurance
- Home insurance
- Insurance policies
- Coverages
- Endorsements
- Pricing information
- Underwriting policies
- Compliance policies
- Internal regulations

> All company names, customers, policies, documents, and financial values in this repository are fictional and intended exclusively for educational and development purposes.

## 🗂️ Repository Structure

```text
insurance-rag-platform/
│
├── data/
│   ├── productos/
│   │   ├── auto/
│   │   │   ├── auto-basico.md
│   │   │   ├── auto-premium.md
│   │   │   └── auto-premium-plus.md
│   │   │
│   │   └── hogar/
│   │       ├── hogar-basico.md
│   │       └── hogar-premium.md
│   │
│   ├── polizas/
│   │   ├── POL-AUTO-10045/
│   │   ├── POL-AUTO-10054/
│   │   ├── POL-AUTO-10055/
│   │   ├── HOG-10001/
│   │   ├── HOG-10002/
│   │   ├── HOG-10003/
│   │   └── HOG-10004/
│   │
│   └── normativa/
│       ├── politica-indemnizacion.md
│       ├── politica-suscripcion.md
│       └── compliance.md
│
├── src/
│   ├── ingestion/
│   ├── retrieval/
│   ├── generation/
│   └── api/
│
├── tests/
│
├── scripts/
│
├── .env.example
├── docker-compose.yml
├── requirements.txt
└── README.md
