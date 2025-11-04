# YTProKit - Your Ultimate YouTube Growth Companion

**YTProKit** is a full-stack web application that provides AI-powered and automation tools for YouTube content creators to grow their channels efficiently.  
It combines analytics, content generation, and optimization tools in one unified platform.

> 🔗 **Live Demo:** [https://yt-pro-kit.vercel.app/](https://yt-pro-kit.vercel.app/)  
> ⚙️ **Codebase:** Private (available upon request)

---

## 🧩 Overview

YTProKit offers over **10+ tools** designed to assist creators in improving video ideas, SEO, descriptions, titles, and more.  
It includes a **credit-based payment system** integrated with **Razorpay**, allowing users to access premium AI tools while keeping some utilities free.

The system leverages **Next.js (App Router)** for frontend + backend API routes, **PostgreSQL (NeonDB)** for structured user/account data via **Prisma ORM**, and **MongoDB** (via **Mongoose**) for fast, flexible storage of AI-generated tool histories.

---

## 🧠 Key Features

- 🔹 **AI-Powered Tools** – Uses Google Generative AI API for YouTube content ideas, descriptions, and trend analysis.
- 🔹 **Credit System** – Each AI operation deducts a credit; credits can be purchased securely using Razorpay.
- 🔹 **User Authentication** – Implemented with NextAuth (Google OAuth) using Prisma adapter and PostgreSQL.
- 🔹 **Free + Premium Tools** – Hybrid model balancing free utilities (e.g., thumbnail downloader) and AI-driven premium tools.
- 🔹 **Responsive UI** – Built with TailwindCSS and Shadcn/ui components, styled for performance and accessibility.
- 🔹 **Data Persistence** – Dual database model:
  - PostgreSQL (NeonDB) – User accounts, sessions, payments, reviews.
  - MongoDB – History of AI-generated content for each tool.

---

## ⚙️ Tech Stack

| Layer              | Technologies                                                    |
| ------------------ | --------------------------------------------------------------- |
| **Frontend**       | Next.js 15 (TypeScript), TailwindCSS, ShadCN/UI, Radix UI       |
| **Backend / API**  | Next.js API routes (Edge + Node), Prisma ORM, You Tube Data API |
| **Databases**      | NeonDB (PostgreSQL), MongoDB (Mongoose)                         |
| **Authentication** | NextAuth.js (Google OAuth, Prisma Adapter)                      |
| **Payments**       | Razorpay (Credit-based model)                                   |
| **AI Integration** | Google Generative AI API                                        |
| **Deployment**     | Vercel (Next.js App Router)                                     |
| **Dev Tools**      | TypeScript, ESLint, Zod, PostCSS, PNPM                          |

---

## 🧾 Folder Structure

```
├── app/
│ ├── (tools-no-layout)/ # Tools that bypass main layout
│ ├── (tools)/ # Core tool pages (AI features)
│ ├── api/
│ │ ├── auth/[...nextauth]/ # NextAuth (Google)
│ │ ├── history/ # CRUD for user histories
│ │ ├── payment/order/ # Create Razorpay order
│ │ ├── reviews/ # Users’ reviews endpoints
│ │ ├── tools/ # AI tool handlers (server-side)
│ │ └── webhook/ # Razorpay webhook verify + credit top-up
│ ├── coming-soon/ # Placeholder for upcoming tools
│ ├── pricing/ # Razorpay integration + plans
│ ├── reviews/ # Reviews and feedback page
│ ├── layout.tsx # Root layout component
│ ├── page.tsx # Landing page
│ ├── providers.tsx # Context providers (Theme, Auth, etc.)
│ └── globals.css # Global TailwindCSS styles
│
├── components/ # Reusable UI components
├── hooks/ # Custom React hooks
├── lib/ # Helper functions and utilities
├── models/ # Mongoose models for MongoDB
│ └── UserHistory.ts
├── prisma/ # Prisma schema and client setup
├── public/ # Static assets and images
├── types/ # TypeScript type definitions
├── .env.local # Environment variables (local dev)
├── package.json
├── tsconfig.json
└── next.config.ts
```

## 🧱 System Architecture

```
 ┌──────────────────────────────────────────────────────────────┐
 │                         CLIENT (Next.js)                     │
 │--------------------------------------------------------------│
 │ • Renders all UI pages (tools, pricing, reviews)             │
 │ • Sends API requests via fetch() or server actions           │
 │ • Auth handled by NextAuth (Google OAuth)                    │
 └──────────────────────────────────────────────────────────────┘
               │
               │ 1️⃣ User signs in via Google OAuth
               ▼
 ┌──────────────────────────────────────────────────────────────┐
 │           /api/auth/[...nextauth]  (NextAuth Route)          │
 │--------------------------------------------------------------│
 │ • Uses @auth/prisma-adapter to store users, sessions, etc.   │
 │ • On first signup → NeonDB.User.credits = 10                 │
 └──────────────────────────────────────────────────────────────┘
               │
               │
               ▼
 ┌──────────────────────────────────────────────────────────────┐
 │               NeonDB (PostgreSQL via Prisma)                 │
 │--------------------------------------------------------------│
 │ • Stores: Users, Accounts, Sessions, Orders, Reviews, etc.   │
 │ • Credits are updated here (initial + decremented + top-up)  │
 └──────────────────────────────────────────────────────────────┘
               ▲
               │
               │ 2️⃣ User runs AI Tool (Video Idea, Description, etc.)
               ▼
 ┌──────────────────────────────────────────────────────────────┐
 │                    /api/tools/[toolName]                     │
 │--------------------------------------------------------------│
 │ • Checks user credits in NeonDB                              │
 │ • If available: decrement credit count                       │
 │ • Calls Google Generative AI API                             │
 │ • Saves input/output to MongoDB history                      │
 │ • Returns AI response to client                              │
 └──────────────────────────────────────────────────────────────┘
               │
               │
               ▼
 ┌──────────────────────────────────────────────────────────────┐
 │               MongoDB (via Mongoose)                         │
 │--------------------------------------------------------------│
 │ • Stores per-user AI history (prompt + output + timestamp)   │
 │ • Enables retrieving previous results without recomputation  │
 └──────────────────────────────────────────────────────────────┘
               │
               │ 3️⃣ User purchases credits
               ▼
 ┌──────────────────────────────────────────────────────────────┐
 │                /api/payment/order (Razorpay)                 │
 │--------------------------------------------------------------│
 │ • Creates a Razorpay order with selected credit pack         │
 │ • Redirects user to Razorpay Checkout                        │
 └──────────────────────────────────────────────────────────────┘
               │
               │ 4️⃣ Razorpay callback (payment event)
               ▼
 ┌──────────────────────────────────────────────────────────────┐
 │                  /api/webhook (Razorpay)                     │
 │--------------------------------------------------------------│
 │ • Verifies HMAC signature                                    │
 │ • Updates Order.status = 'paid'                              │
 │ • Increments user credits in NeonDB                          │
 └──────────────────────────────────────────────────────────────┘
               │
               │ 5️⃣ User now has updated credits
               ▼
 ┌──────────────────────────────────────────────────────────────┐
 │                       Frontend (UI)                          │
 │--------------------------------------------------------------│
 │ • Displays updated credits in header                         │
 │ • Allows user to continue using AI tools                     │
 └──────────────────────────────────────────────────────────────┘

```

## Environment 

```
DATABASE_URL=       # NeonDB Postgres (Prisma)
MONGODB_URI=          # Mongo Atlas

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

NEXTAUTH_SECRET=
NEXTAUTH_URL=http://localhost:3000

YOUTUBE_API_KEY=
GEMINI_API_KEY=

RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=

NEXT_PUBLIC_RAZORPAY_KEY_ID=
```

## Author

Yogesh Chilwal — Full-Stack (MERN) + DevOps

- LinkedIn: https://www.linkedin.com/in/yogesh-singh-chilwal-7b9a5a35b/
- Email: yogeshsinghchilwal714@gmail.com

This repo is a technical overview of a private codebase. Code access provided on request for hiring purposes.