# FormFlow 🌊

> The simplest way to create beautiful forms, surveys & quizzes — free forever.

![FormFlow Banner](docs/banner.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-14-black)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)](https://typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38bdf8)](https://tailwindcss.com)

---

## ✨ Features

- **Drag & Drop Builder** — Assemble forms visually with no code required
- **20+ Field Types** — Short text, long text, multiple choice, date, file upload, payment, and more
- **Conditional Logic** — Show or hide fields based on previous answers
- **Real-time Analytics** — View completion rates, drop-off points, and response trends
- **Payment Collection** — Accept Stripe payments directly inside your form
- **Integrations** — Connect to Notion, Airtable, Slack, Google Sheets, Zapier, and 50+ apps
- **Custom Themes** — Match your brand with full color, font, and background control
- **Unlimited Everything** — No response limits, no form limits, no paywalls

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- pnpm (recommended) or npm
- PostgreSQL 15+

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/formflow.git
cd formflow

# 2. Install dependencies
pnpm install

# 3. Set up environment variables
cp .env.example .env.local
# Edit .env.local with your credentials

# 4. Set up the database
pnpm db:migrate
pnpm db:seed     # optional: seeds demo data

# 5. Start the development server
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

---

## 🗂️ Project Structure

```
formflow/
├── public/               # Static assets
├── src/
│   ├── components/       # Reusable UI components
│   │   ├── builder/      # Form builder drag-and-drop components
│   │   ├── fields/       # Individual form field renderers
│   │   ├── analytics/    # Analytics dashboard widgets
│   │   └── ui/           # Base design system components
│   ├── pages/            # Next.js pages & API routes
│   │   ├── api/          # REST API endpoints
│   │   ├── dashboard/    # Authenticated dashboard pages
│   │   ├── forms/        # Public form rendering
│   │   └── templates/    # Template gallery
│   ├── hooks/            # Custom React hooks
│   ├── lib/              # Utilities, DB client, auth, etc.
│   └── styles/           # Global CSS & Tailwind config
├── docs/                 # Documentation & assets
├── prisma/               # Database schema & migrations
└── tests/                # Unit and integration tests
```

---

## 🧩 Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Database | PostgreSQL + Prisma ORM |
| Auth | NextAuth.js |
| Drag & Drop | dnd-kit |
| Payments | Stripe |
| Email | Resend |
| File Storage | Cloudflare R2 |
| Deployment | Vercel / Docker |

---

## 🌐 Environment Variables

Copy `.env.example` to `.env.local` and fill in the values:

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/formflow"

# Auth
NEXTAUTH_SECRET="your-nextauth-secret"
NEXTAUTH_URL="http://localhost:3000"

# OAuth (optional)
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""

# Stripe
STRIPE_SECRET_KEY=""
STRIPE_WEBHOOK_SECRET=""
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=""

# Email
RESEND_API_KEY=""

# File Storage
R2_ACCOUNT_ID=""
R2_ACCESS_KEY_ID=""
R2_SECRET_ACCESS_KEY=""
R2_BUCKET_NAME=""
```

---

## 📡 API Overview

FormFlow exposes a REST API for embedding and managing forms programmatically.

```
GET    /api/forms                  List all forms for the authenticated user
POST   /api/forms                  Create a new form
GET    /api/forms/:id              Get a single form
PATCH  /api/forms/:id              Update a form
DELETE /api/forms/:id              Delete a form

POST   /api/forms/:id/submit       Submit a response (public)
GET    /api/forms/:id/responses    List all responses for a form
GET    /api/forms/:id/analytics    Get analytics summary for a form
```

Full API documentation is available at [/api-docs](http://localhost:3000/api-docs).

---

## 🧪 Running Tests

```bash
# Unit tests
pnpm test

# Integration tests
pnpm test:integration

# End-to-end tests (requires running dev server)
pnpm test:e2e
```

---

## 🐳 Docker

```bash
# Build and start all services
docker compose up --build

# Run migrations inside the container
docker compose exec app pnpm db:migrate
```

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR.

1. Fork the repo
2. Create a feature branch: `git checkout -b feat/my-feature`
3. Commit your changes: `git commit -m 'feat: add my feature'`
4. Push to the branch: `git push origin feat/my-feature`
5. Open a Pull Request

---

## 📄 License

FormFlow is open source under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

Inspired by the simplicity of [Pino](https://pino.so), [Typeform](https://typeform.com), and the indie hacker spirit of shipping fast and making things people actually love.
