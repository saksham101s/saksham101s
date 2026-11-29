# Hi, I'm Saksham 👋

**Full-Stack + AI Engineer** · Final-year B.Tech CS student (graduating 2027)

I build production-style web apps with AI at the core, and I like going deep on the systems underneath: retrieval pipelines, sharding, failover and observability.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/saksham-upreti-15539b288)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sakshamupreti101@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-222222?style=for-the-badge&logo=netlify&logoColor=white)](https://saksham101portfolio.netlify.app/)

---

## 💼 Experience

**Software Engineering Intern** · *Company under NDA* · Jan 2026 – Aug 2026
- Integrated **Microsoft Azure AI Foundry** into a production application and changed its AI pipeline and graph
- Deployed to **Azure** and shipped full-stack features, including admin tools and frontend UI work
- Fixed frontend bugs to improve stability and UX

---

## 🚀 What I'm building now

- 🔍 **Argus**: an AI code reviewer for GitHub pull requests, live and reviewing real PRs ([try the demo](https://argus-sooty-eight.vercel.app/demo))
- 🧵 **Distributed RAG System**: a sharded retrieval pipeline with failover and tracing
- 📄 **DocuMind**: chat with your PDFs, now adding Contextual Retrieval

---

## 📌 Featured projects

### 🔍 Argus: AI Code Review · [Live site](https://argus-sooty-eight.vercel.app) · [Demo](https://argus-sooty-eight.vercel.app/demo)
*Next.js · TypeScript · Supabase Postgres + pgvector · Voyage AI · Claude / OpenRouter · Semgrep · GitHub Actions · Vercel*

A GitHub App that reviews every pull request with **context from the whole repository**, not just the diff, so it can catch a change that breaks a caller three files away.
- Indexes the repository into pgvector and keeps it current on every push; for each changed file it retrieves the related code and reviews the diff with it
- Returns **structured findings** (category, severity, confidence, exact lines) as inline PR comments and a check run; it advises and never blocks a merge
- **Semgrep through GitHub Actions + OIDC** confirms model findings with no secrets to configure
- **Measured**: an eval set of planted bugs and clean traps; with context, a free model caught 8/8 bugs (3/3 cross-file) vs 7/8 from the diff alone
- Dashboard with findings drawn inside their diff, per-repository settings, `/argus why?` answers in the PR, and any model from one setting

### 🧵 [Distributed RAG System](https://github.com/saksham101s/Distributed-rag-system)
*Python · FastAPI · gRPC · FAISS · Redis · PostgreSQL · Docker · OpenTelemetry*

A horizontally-sharded retrieval-augmented generation pipeline.
- **Consistent hashing written from scratch** to spread vector embeddings across multiple FAISS nodes, with minimal data movement when nodes join or leave
- **Scatter-gather coordinator over gRPC** that queries all shards concurrently, merges ranked results and tolerates partial shard failures via timeouts
- **Shard replication, health-check failover, Redis caching** and **end-to-end OpenTelemetry tracing**

### 📄 [DocuMind](https://github.com/saksham101s/DOCUMIND)
*Next.js (App Router) · TypeScript · PostgreSQL/pgvector · Voyage AI · Anthropic API · Clerk · Supabase*

A full-stack AI document-chat app: upload a PDF and ask questions grounded in its content.
- Complete RAG pipeline: chunking → Voyage AI embeddings → pgvector retrieval → grounded generation with the Anthropic API
- Auth with Clerk, file storage with Supabase Storage, custom Tailwind CSS design system
- Now adding **Contextual Retrieval with prompt caching** to improve accuracy beyond standard chunk-based RAG

---

## 🛠️ Tech stack

| | |
|---|---|
| **Languages** | `TypeScript` `JavaScript` `Python` `SQL` `C++` |
| **Frontend** | `Next.js` `React` `Tailwind CSS` |
| **Backend** | `FastAPI` `REST` `gRPC` `Auth.js` `Clerk` `Octokit` |
| **AI / RAG** | `Anthropic API` `Azure AI Foundry` `OpenRouter` `Voyage AI` `pgvector` `FAISS` `Contextual Retrieval` `Prompt Engineering` |
| **Data & Infra** | `PostgreSQL` `Supabase` `Redis` `Docker` `Vercel` `Azure` `GitHub Actions` `OpenTelemetry` `Semgrep` |
| **Mobile** | `Flutter` `Dart` `Firebase` |
| **Tools** | `Git` `GitHub` `Claude Code` `Cursor` |

---

## 🎓 Education

**B.Tech, Computer Science**, Bipin Tripathi Kumaon Institute of Technology (2023 – 2027)
Data Structures · Algorithms · Databases · Operating Systems · Machine Learning

---

## 🤝 Let's talk

I'm looking for **software engineering roles and internships** (graduating 2027), and I'm happy to chat about AI products, RAG systems or distributed systems.

📫 [LinkedIn](https://linkedin.com/in/saksham-upreti-15539b288) · ✉️ sakshamupreti101@gmail.com
