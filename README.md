# DRIEPE

![Driepe Logo](frontend/public/logo.png)

**Not an ordinary clothing brand. Not just an ordinary project.**

Driepe is a high-performance full-stack fashion commerce platform focused on bold design, type-safe architecture, and production-grade infrastructure.

---

## ⚙️ Tech Stack

### Frontend
- **Framework:** [Next.js 15](https://nextjs.org/) (App Router + Turbopack)
- **Language:** [TypeScript](https://www.typescriptlang.org/) (Strict Mode)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **State Management:** [Zustand](https://github.com/pmndrs/zustand)
- **Hosting:** [Vercel](https://vercel.com/)

### Backend
- **Runtime:** [Node.js](https://nodejs.org/)
- **Framework:** [Express.js](https://expressjs.com/)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **ORM:** [Prisma](https://www.prisma.io/)
- **Hosting:** [Google Cloud Run](https://cloud.google.com/run)

### Database, Media, Infra
- **Database:** [PostgreSQL](https://www.postgresql.org/) on [Neon](https://neon.tech/)
- **Media Storage:** [Cloudinary](https://cloudinary.com/)
- **DNS / Security Layer:** [Cloudflare](https://www.cloudflare.com/)

### Core Services (Highlight)
- **Neon:** Serverless Postgres for production data
- **Cloudinary:** Image/video optimization and delivery CDN
- **Cloud Run:** Scalable backend container deployment
- **Vercel:** Fast edge delivery for the storefront

---

## ✨ Core Features

- Brutalist-inspired modern storefront UI
- Full product catalog with media-rich listings powered by Cloudinary
- Secure auth and protected admin flows
- Cart and checkout pipeline
- Order tracking and management flows
- API rate limiting and hardened security headers
- Strict CORS + proxy-aware production setup
- CI pipeline with linting and type checks on pull requests
- Scalable deployment with Neon + Cloud Run + Vercel infrastructure

---

## 👨‍💻 Developer

Built by **Abhinav**  
GitHub: [@abhinxvz](https://github.com/abhinxvz)

---

## 🛡️ Production & Quality

This repository uses a PR-first workflow with CI checks to keep `main` stable:

- Backend and frontend validations in CI
- Type checks and build checks before merge
- Protected branch workflow for safer releases

---

## 🔐 Security Highlights

- Strict CORS and allowed-origin strategy
- API rate limiting for global and sensitive routes
- `trust proxy` configuration for Cloudflare/GCP routing
- Hardened HTTP headers using Helmet
- JWT-based authentication with hashed credentials
