<p align="right">
  <a href="README.md">🇧🇷 Português</a> · <strong>🇺🇸 English</strong>
</p>

# 🐾 Cats Office

**A cozy retro cat-stationery personal & financial organizer** — bringing **Notes**, a **3-Shift Calendar**, and **Past + Future Personal Finance** together in one calm, clutter-free workspace.

![Next.js 15](https://img.shields.io/badge/Next.js_15-4A3728?style=flat-square&logo=next.js&logoColor=FFFDF7)
![TypeScript](https://img.shields.io/badge/TypeScript-5C4433?style=flat-square&logo=typescript&logoColor=FFFDF7)
![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS_v4-76996D?style=flat-square&logo=tailwindcss&logoColor=FFFDF7)
![Supabase](https://img.shields.io/badge/Supabase_PostgreSQL-6F9167?style=flat-square&logo=supabase&logoColor=FFFDF7)
![PWA](https://img.shields.io/badge/PWA_%2B_Web_Push-C98A5B?style=flat-square&logo=pwa&logoColor=FFFDF7)

> *This public repository serves as a Product & Engineering Case Study. The full source code is kept private ahead of the upcoming commercial Android release on the Google Play Store.*

---

## 🖼️ Screen Preview *(Live App Screenshots · Sample Data)*

| 1. Actionable Home Desk 2.0 | 2. Notebook (Text & Paw Checklists) |
| :---: | :---: |
| ![Home Desk](assets/01-menu-principal.jpg) | ![Notebook](assets/02-bloco-de-notas.jpg) |

| 3. 3-Shift Calendar | 4. Finance 2.0 (Past + Future) |
| :---: | :---: |
| ![Calendar](assets/03-agenda.jpg) | ![Finance 2.0](assets/04-financeiro.jpg) |

---

## ✨ What Cats Office Solves

Most productivity tools split **time** and **money** into separate, stressful apps. **Cats Office** connects your upcoming calendar events directly to your monthly category budgets and real-time free balance:

- **🖥️ Actionable Desk & Daily Habit:** live next-shift preview, free balance pill, interactive paw-print checklist, **Global Unified Search**, a **Reactive Cat** reflecting real budget health, and a 1-minute **"Close the Day"** modal.
- **📝 Notes & 📅 3-Shift Agenda:** loose or date-linked notes/checklists + a gentle **Morning / Afternoon / Evening** calendar with custom pastel categories and **recurring events** (weekly/monthly).
- **💰 Past + Future Personal Finance:** Open Finance bank sync (**Pluggy REST v2**), custom Brazilian **`.OFX`/`.CSV` statement parser** (UTF-8 & Windows-1252, SHA-256 deduplication), **Auto-Categorization Rules**, **Fixed Monthly Bills**, **Credit Card Installments** (`1/3..3/3` + monthly invoice), **Cat Savings Goals**, and an illustrated **Monthly Cat Report**.
- **📱 Installable PWA & Smart Web Push:** zero-email, noise-free **Web Push notifications (VAPID)** triggered daily at ~08:00 BRT **only on days with scheduled events or due bills**.

---

## 🏗️ Engineering Highlights

- **Financial Integrity:** integer-cent arithmetic across client & server + atomic PostgreSQL `SECURITY INVOKER` RPCs with strict **Row Level Security (`auth.uid() = user_id`)** across 13 tables.
- **Resilient Auth & Infrastructure:** fail-closed Next.js middleware with session-cookie pre-check and 6s timeout, privacy-safe Service Worker (zero caching of financial/auth routes), and scheduled Vercel Crons (database keep-alive + daily push).
- **Cozy 2.0 Design System:** 100% flat solid colors (zero gradients), delicate `1.5px` cocoa borders, warm caramel-sand shadows, and a cohesive set of 11 custom retro stationery cat illustrations.

---

## 📚 Deep-Dive Documentation *(PT-BR)*

- **[🎨 Product, Features & Design System](docs/PRODUTO_E_DESIGN.md)**
- **[🏗️ Architecture, Data Model & Engineering Decisions](docs/ARQUITETURA_E_ENGENHARIA.md)**

---

## 🚀 Next Milestone — Google Play Store (Android)

Currently in live personal validation (Web/PWA). The upcoming Android release will introduce a **Local-First architecture (Capacitor + SQLite)** with offline support, JSON backup/restore, **i18n**, custom notification schedules, personalized greetings, extra stationery themes, and a **Freemium + Coupon** model for early testers.

---

*Built by **Giulia Granado** (`@giuliagranado`) · All Rights Reserved.*
