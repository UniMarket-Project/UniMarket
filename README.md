# 🎓 UniMarket — Verified Campus Marketplace Platform

> **A secure, verified C2C and B2C marketplace ecosystem designed specifically for university communities (launch baseline: Addis Ababa University).**

---

## 📌 Project Submission & Overview

This project submission is prepared according to the required submission format:

### 🌐 Live Application Demo
* **Live App URL:** **[https://unimarket-web-bm0y.onrender.com/](https://unimarket-web-bm0y.onrender.com/)**
* **Deployment Platform:** Hosted on Render (Production React 18 SPA + Express Modular Monolith API)

### 🎥 Video Presentation (5-Minute Walkthrough)
* **Watch Video:** **[UniMarket 5-Minute Project Demo & Walkthrough (Voiceover Included)](https://drive.google.com/file/d/1vTiRR9Qe8w9ma4cdM2P4SgxcS5zRCkjz/view?usp=sharing)**
* **Content:** Complete demonstration of user onboarding, student ID verification, listing creation, student demand board (requests), context-aware messaging, two-sided deal confirmation, review system, and admin moderation queue.

### 📄 Project PRD & Specifications Document
* **Document Link:** **[UniMarket Product Requirements Document (PRD v1.1)](https://drive.google.com/file/d/1w48m2F3sFv3ASqx1FDJX1r68-b0g8WBB/view?usp=sharing)**

### 👥 Team Information (Full Names & CTC IDs)

| Full Name | CTC ID | Team Role & Domain |
| :--- | :--- | :--- |
| **Bekam Dawit Mulugeta** | `CTC-6256-26` | **Backend Engineering-System Architecture and database design** |
| **Samuel Belihu Lencho** | `CTC-4166-26` | **Backend Engineering-API Development** |
| **Daniel Worku Gemehu** | `CTC-1453-26` | **Backend Engineering-authentication and authorization ** |
| **Desalegn Teresa Tadele** | `CTC-2097` | **Frontend Engineering and UI/UX** |
| **Nafyad Aman Guye** | `CTC-1402-26` | **Frontend Engineering-State Management** |
| **Naol Kefeni Midekesa** | `CTC-1389-26` | **Frontend Engineering-Component Design** |

---

## 🏷️ Project Domain & Industry Focus
* **Domain:** **Campus E-Commerce / Student-to-Student (C2C) & Provider-to-Student (B2C) Hyperlocal Commerce**
* **Target Audience:** University undergraduate & postgraduate students, faculty/staff, and verified local campus service providers.
* **Geographic Baseline:** Addis Ababa University (AAU campuses), expandable to universities across Ethiopia and East Africa.

---

## 🚨 The Problem We Solve

Campus commerce currently relies on fragmented, insecure, and informal channels (Telegram groups, WhatsApp chats, unmoderated social media, and physical bulletin boards). This creates critical challenges:

* **Fragmented & Ephemeral Discovery:** Listings and student requests get buried within minutes under hundreds of spam messages, resulting in missed deals and wasted time.
* **Zero Identity Verification & High Fraud Risk:** Anyone can join campus groups anonymously. Buyers and sellers face scams, impersonation, ghosting, and stolen merchandise with no accountability.
* **Unstructured & Risky Transactions:** Deals are agreed informally with no transaction receipts, no delivery confirmation mechanism, and zero proof of handover.
* **No Reputation or Recourse:** Students have no way to verify seller credibility beforehand, no seller rating history, and no dispute or abuse reporting mechanism.

---

## 💡 The Solution: UniMarket

**UniMarket** transforms informal campus trading into a structured, safe, and accountable campus marketplace:

* **Mandatory Identity Verification:** Only users who submit a valid student ID, staff credential, or vetted business license can transact.
* **Campus-Centric Features:** Built specifically around student budgets, campus dormitory pick-ups, textbook swaps, equipment rentals, and peer services.
* **Protected Deal Lifecycle:** A two-sided confirmation state machine ensures deals are only marked completed when both parties verify receipt and handover.
* **Community Safety & Moderation:** Automated 3-strike hiding threshold on reported items, paired with administrative review and suspension mechanisms.

```
┌────────────────┐      ┌────────────────┐      ┌────────────────┐      ┌────────────────┐      ┌────────────────┐
│  1. Sign Up &  │ ──►  │ 2. List Item / │ ──►  │ 3. Discover &  │ ──►  │ 4. Two-Sided   │ ──►  │ 5. Rate, Review│
│  Verify ID     │      │ Post Request   │      │ In-App Chat    │      │ Handover Deal  │      │ & Build Trust  │
└────────────────┘      └────────────────┘      └────────────────┘      └────────────────┘      └────────────────┘
```

---

## ⭐ Main Features in Detail

* **🔐 Mandatory Campus Identity Verification:**
  * **Students, staff, and campus providers submit institutional credentials** before obtaining trading privileges.
  * **AES-256-GCM encryption and HMAC-SHA256 indexing** protect sensitive student identification numbers from data leaks.
  * **Admin approval workflow** guarantees only verified members of the academic community can publish listings or initiate transactions.

* **📦 Multi-Category 8-Type Listing System:**
  * **Supports 8 distinct commerce types:** **Sell**, **Rent**, **Lend**, **Exchange/Swap**, **Service**, **Food**, **Transport**, and **Donation/Other**.
  * **Media upload with client-side compression** supporting up to 5 images per listing via cloud object storage (S3/Cloudflare R2) and local fallback.
  * **Fast search and multi-facet filtering** by campus, price bounds, item condition, listing type, and category.

* **📢 Student Demand Board ("Requests"):**
  * **A reverse-marketplace where students post what they need** (e.g., specific textbooks, dorm essentials, lab coats, calculators, or peer tutoring).
  * **"Have / Want" exchange specifications** enable direct peer-to-peer bartering without cash outlays.
  * **Instant connection trigger** allowing sellers or peers who have the item to respond with a single click.

* **💬 Context-Aware Private Messaging:**
  * **Direct 1-on-1 conversations** anchored directly to the listing or transaction being negotiated.
  * **Integrated price negotiation and deal status chips** embedded directly in the message thread.
  * **Unread counters and low-latency polling updates** keep communication active and transparent.

* **🤝 Two-Sided Deal Confirmation State Machine:**
  * **Eliminates ghosting and transaction ambiguity** through strict state progression: `pending` $\rightarrow$ `in_progress` $\rightarrow$ `completed` (or `cancelled`).
  * **Mutual confirmation requirement:** Both the buyer and the seller must explicitly click "Confirm Handover" for the transaction to finalize.
  * **Automatic inventory reservation** prevents double-selling while a deal is in progress.

* **💵 Recorded Offline Campus Payments:**
  * **Supports campus-friendly payment modes** including cash on handover and mobile banking transfers (Telebirr, CBE Birr).
  * **Explicit safety disclaimers** and non-escrow payment records create an audit trail for both parties.

* **⭐ Trust Score & Verified Reputation:**
  * **1 to 5 star ratings and written reviews** can only be left by verified parties who have successfully completed a confirmed transaction.
  * **Public reputation profiles** displaying cumulative score, completed deals count, and verification badges to build campus-wide credibility.

* **🛡️ Community Moderation & Auto-Hide Protection:**
  * **Crowdsourced reporting system** for suspicious items, prohibited goods, harassment, or fraudulent listings.
  * **Automated 3-report threshold:** Any listing flagged by 3 independent verified members is automatically hidden immediately until admin review.
  * **Comprehensive Admin Portal:** Verification queue review, report resolution, official warnings, and temporary or permanent account suspensions.

* **🌐 Bilingual Localization (i18n):**
  * **Seamless dual-language interface** supporting **English** and **Amharic (አማርኛ)**.

---

## 🎯 MVP Scope vs. Phase 2 Roadmap

In accordance with the **MVP Product Requirements Document (PRD v1.1)**, the project enforces a clear boundary between the MVP showcase and Phase 2 features:

| Feature Area | MVP Scope (Phase 1) | Phase 2 Backlog |
|---|---|---|
| **Authentication** | Email + phone + password, custom JWT (in-memory access token, HttpOnly rotating refresh cookie) | University SSO / OAuth |
| **Verification** | Student ID / Provider license submit, AES-256-GCM encryption, admin queue approval | Automated student ID OCR / registrar API sync |
| **Listings** | 8 listing types, up to 5 images, category & price filters, status toggles | Map/radius search, favorites/saved searches |
| **Requests** | Post and browse demand board, "I can help" message trigger | Automated matching algorithm & push alerts |
| **Messaging** | In-app polling (5–10s interval), thread views, unread counters | WebSockets (Socket.io) real-time streaming |
| **Transactions** | Two-sided confirmation state machine, inventory reservation | Formal disputes tribunal & evidence review |
| **Payments** | Offline payment recording (`cash`, `transfer`, `other`) | Chapa online payment gateway & escrow service |
| **Ratings** | 1–5 stars + review comment between verified deal participants | Detailed category sub-ratings |
| **Moderation** | Report system, 3-report auto-hide, user warning/suspension, audit log | User-to-user blocking, public audit UI |
| **Notifications** | In-app bell with unread count (polled every 30s) | Push notifications (Firebase/APNs), SMS alerts |
| **Architecture** | Monorepo modular monolith, PostgreSQL, `node-cron`, in-memory rate limiting | Redis caching, BullMQ background queues |

---

## 🛠️ Tech Stack & Implementation Details

Built using an enterprise-grade TypeScript Monorepo architecture **(React SPA + Express Modular Monolith)**:

### Frontend Application (`apps/web`)
* **Framework & Build Tool:** React 18, Vite, TypeScript, React Router v7
* **Styling & UI Components:** Tailwind CSS, Lucide React icons, Radix UI primitives
* **State Management & Data Fetching:** TanStack React Query (server state cache), Zustand (client/auth state)
* **Form Management & Validation:** React Hook Form integrated with Zod schemas shared from `@unimarket/shared`
* **Networking & Resilience:** Axios with automatic token refresh interceptors via secure HttpOnly cookies
* **Client-Side Optimization:** Browser image compression before upload (max 5MB limit)
* **Internationalization:** i18next support (English & Amharic)

### Backend API (`apps/api`)
* **Runtime & Framework:** Node.js (LTS), Express 4, TypeScript
* **Database & ORM:** PostgreSQL with Prisma ORM (14 normalized data models)
* **Validation & Security:**
  * Shared Zod schemas ensuring end-to-end type safety between client and server
  * Short-lived access JWTs (in-memory) + rotating refresh tokens (HttpOnly cookie, SHA-256 hashed in DB)
  * AES-256-GCM encryption for student ID documents and HMAC-SHA256 for blinded indexed lookups
  * Helmet security headers, strict CORS policy, and express rate limiting
* **Logging & Observability:** Structured JSON logging with Pino & Pino-HTTP (automatic PII redaction)
* **Background Scheduling:** In-process `node-cron` jobs for auto-expiring stale offers and lifting temporary suspensions
* **Media Storage:** Dual-mode storage engine supporting S3/Cloudflare R2 presigned uploads and local disk fallback

### Monorepo & Shared Packages
* **`packages/shared`:** Shared Zod validation schemas, TypeScript DTOs, domain enums, error codes, and campus constants
* **`packages/tsconfig`:** Shared base TypeScript compiler configs

---

## 🏗️ System Architecture

```
                                  CLIENT LAYER
                     React 18 SPA (Vite) — Responsive Web App
               Tailwind CSS, TanStack Query, Zustand, Axios Client
                                       │
                               HTTPS REST & Polling
                                       │
                                   API LAYER
                       Express.js — Modular Monolith
             JWT Auth, Access Guards, Rate Limiting, Pino Logger,
                   In-Process Event Bus, node-cron Scheduler
                                       │
                   ┌───────────────────┴───────────────────┐
                   │                                       │
              PERSISTENCE                             MEDIA STORAGE
         PostgreSQL + Prisma ORM               S3-Compatible / Cloudflare R2
   (14 Models: Users, Deals, Moderation)        / Local Storage Fallback
```

### Module Boundaries
```
apps/api/src/
├── platform/               # Shared cross-cutting concerns (config, db, security, logger, errors)
└── modules/
    ├── auth/               # Register, login, refresh tokens, logout
    ├── verification/       # Student & provider identity verification
    ├── users/              # Profiles, statistics, and settings
    ├── listings/           # CRUD, search, filter, and inventory
    ├── requests/           # Student demand board
    ├── messages/           # Private 1-to-1 polling chat
    ├── transactions/       # Deal state machine and two-sided confirmations
    ├── payments/           # In-person payment recording
    ├── ratings/            # Trust scores and reviews
    ├── reports/            # Community reports and auto-hide logic
    ├── notifications/      # In-app notification center
    ├── uploads/            # Presigned URL generator and media upload handler
    └── admin/              # Moderation queues, suspensions, and platform stats
```

---

## 🗄️ Database Schema (MVP Models)

Data is modeled using **Prisma ORM** targeting **PostgreSQL**. All primary keys are UUIDs, timestamps are in UTC, and sensitive PII is encrypted:

| Model / Table | Purpose & Notes |
|---|---|
| `users` | Core user identity, role (`user`, `admin`), verification status, warning count, suspension timestamps |
| `user_profiles` | Extended profile, avatar, bio, average rating, deal counts |
| `user_verification` | Encrypted student/provider verification records and document references |
| `profile_change_requests` | Audit queue for requesting changes to verified profile data |
| `refresh_tokens` | SHA-256 hashed rotating refresh tokens (replaces external session caches) |
| `listings` | Items, rentals, and services (8 listing types, status: `active`, `hidden`, `removed`) |
| `requests` | Student demand board postings (`product`, `service`, `exchange`) |
| `messages` | Chat messages between users, linked to listings or transactions |
| `transactions` | Two-sided deal lifecycle (`pending` $\rightarrow$ `in_progress` $\rightarrow$ `completed` / `cancelled`) |
| `payments` | Recorded offline payment details (`cash`, `transfer`, `other`; `status: recorded`) |
| `ratings_reviews` | 1–5 star reviews with composite unique constraint `[transaction_id, reviewer_id]` |
| `reports` | Community abuse reports with auto-hide trigger at 3 reports |
| `notifications` | In-app user notifications for messages, deals, ratings, and warnings |
| `audit_log` | Append-only immutable log recording administrative actions |

---

## 🔌 API Overview

* **Base URL:** `/api/v1`
* **Authentication:** Bearer JWT in `Authorization` header; refresh token transmitted via HttpOnly cookie
* **Response Format:** Standardized JSON envelopes

```json
// Success Response Envelope
{
  "success": true,
  "data": { ... },
  "meta": {
    "timestamp": "2026-10-27T18:30:00.000Z",
    "requestId": "req_c9a1b2..."
  }
}

// Error Response Envelope
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": [{ "field": "email", "code": "INVALID_EMAIL", "message": "Invalid email format" }]
  },
  "meta": {
    "timestamp": "2026-10-27T18:30:00.000Z",
    "requestId": "req_c9a1b2..."
  }
}
```

### Core Endpoints

| Group | Method & Path | Description | Access |
|---|---|---|---|
| **Auth** | `POST /auth/register` | Register student, staff, or provider | Public |
| | `POST /auth/login` | Login and receive access token + refresh cookie | Public |
| | `POST /auth/refresh` | Rotate refresh token and get new access token | Public (Cookie) |
| | `POST /auth/logout` | Revoke active refresh session | Authenticated |
| **Verification** | `POST /verification/student/submit` | Submit student ID for verification | Authenticated |
| | `POST /verification/provider/submit` | Submit provider/business verification | Authenticated |
| | `GET /verification/status` | Check current user's verification progress | Authenticated |
| **Listings** | `GET /listings` | Search and filter listings | Public |
| | `POST /listings` | Create a new listing | Verified only |
| | `GET /listings/:id` | View listing details and seller info | Public |
| | `PATCH /listings/:id` | Update own listing | Owner only |
| | `DELETE /listings/:id` | Soft-delete own listing | Owner only |
| **Requests** | `GET /requests` | Browse student demands board | Public |
| | `POST /requests` | Post a need or exchange request | Verified only |
| | `GET /requests/:id` | View request details and related listings | Public |
| | `PATCH /requests/:id` | Update or close request | Owner only |
| **Messages** | `GET /messages/conversations` | List conversation threads with unread counts | Authenticated |
| | `GET /messages/conversations/:userId` | Get chronological chat history with a user | Authenticated |
| | `POST /messages` | Send a private message (linked to item/deal) | Authenticated |
| **Transactions** | `POST /transactions` | Initiate a deal from a listing or request | Verified only |
| | `GET /transactions` | View my active and historical deals | Authenticated |
| | `GET /transactions/:id` | View specific deal details | Deal participant |
| | `POST /transactions/:id/accept` | Accept pending deal and reserve inventory | Seller only |
| | `POST /transactions/:id/decline` | Decline deal offer | Seller only |
| | `POST /transactions/:id/cancel` | Cancel active deal before completion | Deal participant |
| | `POST /transactions/:id/confirm` | Confirm handover (requires both sides) | Deal participant |
| **Payments** | `POST /payments/record-offline` | Record offline cash or transfer payment | Deal participant |
| **Ratings** | `POST /ratings` | Submit 1–5 star review after deal completion | Deal participant |
| | `GET /users/:id/ratings` | View public reviews for a user | Public |
| **Reports** | `POST /reports` | Report a listing, user, or transaction | Authenticated |
| **Notifications**| `GET /notifications` | List user notifications | Authenticated |
| | `PATCH /notifications/:id/read` | Mark notification as read | Recipient only |
| | `POST /notifications/read-all` | Mark all notifications as read | Recipient only |
| **Profile** | `GET /me` | Fetch private profile of current user | Authenticated |
| | `PATCH /me` | Update bio, avatar, and contact preferences | Authenticated |
| | `GET /users/:id` | Fetch sanitized public profile | Public |
| **Uploads** | `POST /uploads/presign` | Generate direct S3/R2 presigned upload URL | Authenticated |
| **Admin** | `GET /admin/stats` | Platform metrics (users, listings, reports) | Admin only |
| | `GET /admin/verifications` | Verification review queue | Admin only |
| | `PATCH /admin/verifications/:id`| Approve or reject verification submission | Admin only |
| | `GET /admin/reports` | Community abuse report queue | Admin only |
| | `PATCH /admin/reports/:id` | Resolve report, warn user, or remove listing | Admin only |
| | `POST /admin/users/:id/suspend` | Temporarily suspend or ban user account | Admin only |
| | `POST /admin/users/:id/unsuspend` | Lift suspension on user account | Admin only |

---

## 📁 Repository Structure

```
unimarket/
├── apps/
│   ├── api/                         # Backend Express Modular Monolith
│   │   ├── prisma/
│   │   │   ├── schema.prisma        # Complete Prisma schema
│   │   │   ├── migrations/          # SQL migrations
│   │   │   └── seed/                # Fixtures for Ethiopian campus demo
│   │   ├── src/
│   │   │   ├── main.ts              # HTTP & Express bootstrap
│   │   │   ├── app.ts               # Middleware chain configuration
│   │   │   ├── routes.ts            # Top-level API route registration
│   │   │   ├── modules/             # Business domain modules
│   │   │   │   ├── auth/
│   │   │   │   ├── verification/
│   │   │   │   ├── users/
│   │   │   │   ├── listings/
│   │   │   │   ├── requests/
│   │   │   │   ├── messages/
│   │   │   │   ├── transactions/
│   │   │   │   ├── payments/
│   │   │   │   ├── ratings/
│   │   │   │   ├── reports/
│   │   │   │   ├── notifications/
│   │   │   │   ├── uploads/
│   │   │   │   └── admin/
│   │   │   └── platform/            # Core runtime & cross-cutting utilities
│   │   │       ├── config/          # Environment validation (Zod)
│   │   │       ├── database/        # Prisma client singleton
│   │   │       ├── errors/          # AppError classes & HTTP error mappers
│   │   │       ├── events/          # In-process EventBus
│   │   │       ├── jobs/            # node-cron scheduled background tasks
│   │   │       ├── logger/          # Pino logger & PII redaction
│   │   │       ├── middleware/      # Auth, role guard, rate limit, validation
│   │   │       ├── security/        # JWT service, crypto (AES-256-GCM), bcrypt
│   │   │       └── storage/         # S3/R2 presigner & local fallback
│   │   ├── tests/                   # Unit & E2E integration test suites
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   └── web/                         # Frontend React 18 SPA (Vite)
│       ├── public/
│       │   └── locales/             # i18n JSON files (en, am)
│       ├── src/
│       │   ├── main.tsx
│       │   ├── App.tsx              # React Router v7 routes & layout setup
│       │   ├── features/            # Feature-sliced modules
│       │   │   ├── auth/            # Login, register, auth store
│       │   │   ├── verification/    # ID submission and status
│       │   │   ├── listings/        # Marketplace feed, cards, create wizard
│       │   │   ├── requests/        # Student demand board
│       │   │   ├── chat/            # In-app polling conversation view
│       │   │   ├── deals/           # Deals page & confirmation actions
│       │   │   ├── profile/         # User profile & public review page
│       │   │   ├── admin/           # Moderation & verification queue UI
│       │   │   └── landing/         # Public marketing landing page
│       │   └── shared/              # Reusable UI primitives and utilities
│       │       ├── api/             # Axios client with refresh interceptors
│       │       ├── components/ui/   # Button, Card, Modal, Input, Badge, Sheet
│       │       ├── hooks/           # useNavBadges, useDebounce, etc.
│       │       ├── i18n/            # Internationalization config
│       │       └── utils/           # Utility helpers (cn, formatters)
│       ├── nginx/                   # Production reverse-proxy config
│       ├── Dockerfile
│       ├── vite.config.ts
│       └── package.json
│
├── packages/
│   ├── shared/                      # Contracts shared between api and web
│   │   ├── src/
│   │   │   ├── constants/           # Categories, regex, error codes, limits
│   │   │   ├── enums/               # Enums matching database state machines
│   │   │   ├── schemas/             # Zod validation schemas
│   │   │   └── types/               # TypeScript DTOs & API response shapes
│   │   └── package.json
│   └── tsconfig/                    # Shared TypeScript configs
│
├── docs/                            # Documentation (PRD, API Contract, Split)
├── docker/                          # Multi-stage Docker definitions
├── docker-compose.yml               # Complete containerized local stack
├── package.json                     # Root monorepo workspace configuration
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
* **Node.js**: `v20.x` or `v22.x LTS` (configured in `engines: >=22.0.0`)
* **npm**: `v10.x` or higher
* **Docker & Docker Compose** (optional, for fully containerized setup)

---

### Option A: Local Development Setup (Recommended)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/UniMarket-Project/UniMarket.git
   cd UniMarket
   ```

2. **Install all monorepo dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   Copy the master `.env.example` file to `.env`:
   ```bash
   cp .env.example .env
   ```
   Ensure `DATABASE_URL`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `ENCRYPTION_KEY`, and `HMAC_SECRET` are properly set.

4. **Build the Shared Contract Package:**
   ```bash
   npm run build --workspace=packages/shared
   ```

5. **Initialize Database & Seed Data:**
   ```bash
   # Run Prisma migrations
   npm run db:migrate

   # Seed sample Ethiopian campus listings, users, and requests
   npm run db:seed
   ```

6. **Start Frontend & Backend Concurrently:**
   ```bash
   npm run dev
   ```
   * **Frontend SPA:** [http://localhost:5173](http://localhost:5173) (or [http://localhost:3000](http://localhost:3000))
   * **Backend API:** [http://localhost:5000](http://localhost:5000)
   * **Prisma Studio:** `npm run db:studio` (available at [http://localhost:5555](http://localhost:5555))

---

### Option B: Docker Compose Setup

Run the full containerized stack (PostgreSQL database, Node.js API, and Nginx-served SPA):

```bash
docker compose up -d --build
```

* **Web Application:** [http://localhost:3000](http://localhost:3000)
* **API Health Check:** [http://localhost:5001/health](http://localhost:5001/health)
* **Database:** `localhost:5433`

To stop the containers:
```bash
docker compose down
```

---

## 🧪 Testing & Code Quality

The monorepo includes workspace-wide quality checks:

```bash
# Type check all packages and applications
npm run typecheck

# Run unit and integration test suites
npm run test

# Run backend unit tests specifically
npm run test:unit --workspace=apps/api

# Run backend end-to-end integration tests
npm run test:e2e --workspace=apps/api
```

---

## 🔐 Security & Governance Highlights

* **Encrypted Student Identifiers:** Student ID numbers and verification documents are encrypted using AES-256-GCM before storage, and HMAC-SHA256 is used for unique lookup indexing to prevent plain-text PII leakage.
* **Privacy Enforcement:** Sensitive contact details (email, phone number, physical address) are stripped from public user profiles. Only authenticated counterparts in an active deal may access communication channels.
* **Audit Logging:** Administrative actions (verifications, suspensions, and content moderation) are recorded in an append-only `audit_log` table with timestamps and administrator IP metadata.
* **Anti-Fraud Safeguards:** Unverified users cannot create listings, post requests, or initiate transactions. Listings receiving 3 independent community reports are automatically hidden pending administrator review.

---

## 📄 License

This project is licensed under the MIT License.
