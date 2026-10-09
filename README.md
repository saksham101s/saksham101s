# Hi, I'm Saksham 👋

**Full-Stack + AI Engineer** · Final-year B.Tech CS student · Software Engineering Intern @ Biowellth

I build production-style web apps with AI at the core, and I like going deep on the systems underneath: retrieval pipelines, sharding, failover and observability.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/saksham-upreti-15539b288)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sakshamupreti101@email.com)

---

## 💼 What I'm doing now

**Software Engineering Intern, Biowellth** (Jan 2026 – Present)
- Integrating **Microsoft Azure AI Foundry** capabilities into a production application
- Shipping features across the full stack and fixing frontend bugs to improve stability and UX

**Building on the side**
- 🧵 **Distributed RAG System**: a sharded retrieval pipeline with failover and tracing
- 📄 **DocuMind**: chat with your PDFs, with Contextual Retrieval in progress
- 🔍 **Argus**: a GitHub App that reviews pull requests with full-repo context

---

## 📌 Featured projects

### 🧵 [Distributed RAG System](https://github.com/saksham101s/REPLACE-WITH-REPO-NAME)
*Python · FastAPI · gRPC · FAISS · Redis · PostgreSQL · Docker · OpenTelemetry*

A horizontally-sharded retrieval-augmented generation pipeline.
- **Consistent hashing written from scratch** to spread vector embeddings across multiple FAISS nodes, with minimal data movement when nodes join or leave
- **Scatter-gather coordinator over gRPC** that queries all shards concurrently, merges ranked results and tolerates partial shard failures via timeouts
- **Shard replication, health-check failover, Redis caching** and **end-to-end OpenTelemetry tracing**

### 📄 [DocuMind](https://github.com/saksham101s/REPLACE-WITH-REPO-NAME)
*Next.js (App Router) · TypeScript · PostgreSQL/pgvector · Voyage AI · Anthropic API · Clerk · Supabase*

A full-stack AI document-chat app: upload a PDF and ask questions grounded in its content.
- Complete RAG pipeline: chunking → Voyage AI embeddings → pgvector retrieval → grounded generation with the Anthropic API
- Auth with Clerk, file storage with Supabase Storage, custom Tailwind CSS design system
- Now adding **Contextual Retrieval with prompt caching** to improve accuracy beyond standard chunk-based RAG

### 🔍 [Argus: AI Code Review](https://github.com/saksham101s/REPLACE-WITH-REPO-NAME) *(in development)*
*Next.js · TypeScript · pgvector · Voyage AI · Anthropic API · Auth.js · Octokit*

A GitHub App that reviews every pull request with **full-repository context** instead of diff-only analysis, to catch duplicated logic and conflicts with existing patterns.
- Pipeline: GitHub webhooks → Next.js route handlers → pgvector retrieval → Claude-generated structured findings posted back as inline PR comments
- GitHub App + OAuth setup and database foundations are done; webhook/diff pipeline in progress
- Planned: Semgrep security pass and a code-quality dashboard

---

## 🛠️ Tech stack

| | |
|---|---|
| **Languages** | `TypeScript` `JavaScript` `Python` `SQL` |
| **Frontend** | `Next.js` `React` `Tailwind CSS` |
| **Backend** | `FastAPI` `REST` `gRPC` `Auth.js` `Clerk` `Octokit` |
| **AI / RAG** | `Anthropic API` `Azure AI Foundry` `Voyage AI` `pgvector` `FAISS` `Contextual Retrieval` `Prompt Engineering` |
| **Data & Infra** | `PostgreSQL` `Supabase` `Redis` `Docker` `OpenTelemetry` `Semgrep` |
| **Mobile** | `Flutter` `Dart` `Firebase` |
| **Tools** | `Git` `GitHub` `Claude Code` `Cursor` |

---

## 🎓 Education

**B.Tech, Computer Science**, Bipin Tripathi Kumaon Institute of Technology (2023 – 2027)
Data Structures · Algorithms · Databases · Operating Systems · Machine Learning

---

## 🤝 Let's talk

I'm looking for **software engineering roles and internships** (graduating 2027), and I'm happy to chat about AI products, RAG systems or distributed systems.

📫 [LinkedIn](https://linkedin.com/in/saksham-upreti-15539b288) · ✉️ sakshamupreti101@email.com
