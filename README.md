# 🚀 Next.js with shadcn/ui Starter

This repository is a starter setup for building modern web applications using **Next.js (App Router)**, **shadcn/ui**, **Tailwind CSS**, and **TypeScript**.

It focuses on clean project structure, reusable UI components, and scalable frontend architecture.

---

## 🛠 Tech Stack

- **Next.js** (App Router)
- **React**
- **TypeScript**
- **Tailwind CSS**
- **shadcn/ui**
- **Radix UI**
- **PostCSS**

---

## 📁 Project Structure
```
Nextjs-with-Shadcn/
│
├── app/ # Next.js App Router
│ ├── layout.tsx # Root layout
│ ├── page.tsx # Home page 
│ └── globals.css # Global styles 
│
├── components/ # Reusable components
│ └── ui/ # shadcn/ui components
│ ├── button.tsx
│ ├── card.tsx
│ └── ...
│
├── lib/ # Utility functions
│ └── utils.ts 
│
├── public/ # Static assets
│ └── favicon.ico
│
├── components.json # shadcn/ui configuration
├── tailwind.config.js # Tailwind CSS config
├── postcss.config.mjs # PostCSS config
├── next.config.ts # Next.js configuration
├── tsconfig.json # TypeScript configuration
├── eslint.config.mjs # ESLint rules
├── package.json # Dependencies & scripts
└── README.md # Documentation
```
---
## 📂 Folder Explanation

### `app/`
Uses **Next.js App Router**.  
Each folder inside `app/` represents a route.

- `layout.tsx` → Root layout (navbar, theme provider, etc.)
- `page.tsx` → Home page (`/`)
- `globals.css` → Tailwind base styles

Example:
```
app/
├── page.tsx → /
├── about/
│ └── page.tsx → /about
```
---

### `components/ui/`
Contains **shadcn/ui components**.

These are **copy-pasteable, customizable components**, not a locked library.

Add new components using:
```bash
npx shadcn@latest add button
```
---
### `lib/`

- Utility/helper functions used across the app.
---

## Install dependencies
```
npm install
```
## Run development server

```
npm run dev
```
 ## 🎯 Why shadcn/ui?

- No vendor lock-in

- Full control over components

- Built on Radix UI

- Tailwind friendly

- Production ready

## 📌 Ideal For

- Learning Next.js App Router
- Building real-world UI projects
- Portfolio projects
- Scalable frontend architecture

## 💡 What This Project Demonstrates

- Understanding of Next.js App Router architecture
- Hands-on experience with shadcn/ui and Tailwind CSS
- Component-based UI design
- Clean folder structure & scalable setup
- Type-safe development using TypeScript
---

` ⭐ If you find this helpful, consider giving the repo a star!⭐`

