# 🏛️ CobbleCart | The Victorian Promenade & AI Deal Aggregator

[![Live Demo](https://img.shields.io/badge/Live%20Demo-cobblecart--vintage--bazaar.onrender.com-C59B27?style=for-the-badge&logo=render&logoColor=white)](https://cobblecart-vintage-bazaar.onrender.com)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Cobblecart--vintage--bazaar-181717?style=for-the-badge&logo=github)](https://github.com/mohan2-hash/Cobblecart-vintage-bazaar)

[![Next.js](https://img.shields.io/badge/Next.js-14.2-black?logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-3.4-38B2AC?logo=tailwind-css)](https://tailwindcss.com/)
[![Gemini AI](https://img.shields.io/badge/Google%20Gemini-1.5%20Flash-orange?logo=google)](https://deepmind.google/technologies/gemini/)
[![CI Build](https://github.com/mohan2-hash/Cobblecart-vintage-bazaar/actions/workflows/ci.yml/badge.svg)](https://github.com/mohan2-hash/Cobblecart-vintage-bazaar/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Live Website:** **[https://cobblecart-vintage-bazaar.onrender.com](https://cobblecart-vintage-bazaar.onrender.com)**  
> **GitHub Repository:** **[https://github.com/mohan2-hash/Cobblecart-vintage-bazaar](https://github.com/mohan2-hash/Cobblecart-vintage-bazaar)**

An immersive full-stack e-commerce marketplace featuring a **Victorian Shopping Street** desktop aesthetic, a **multi-store real-time price comparison engine** (comparing **Flipkart**, **Amazon India**, **Croma**, and specialty **Boutiques**), and an integrated **GenAI Shopping Concierge & Review Sentiment Synthesizer**.

---

## 🌐 Live Demo & Quick Access Links

Explore the deployed application directly in your browser (note: hosted on Render free tier, so initial wake-up may take ~30 seconds if idle):

| Promenade Section | Live URL | Description |
| :--- | :--- | :--- |
| 🏛️ **Main Victorian Promenade** | **[cobblecart-vintage-bazaar.onrender.com](https://cobblecart-vintage-bazaar.onrender.com)** | Full cobblestone market, Gaslight Day/Night toggle, live search & deal comparator |
| ⚖️ **Bargain Alley (Top Arbitrage)** | **[cobblecart-vintage-bazaar.onrender.com/#deals](https://cobblecart-vintage-bazaar.onrender.com/#deals)** | Live spotlight on the largest price discrepancies between Indian merchants |
| 🎧 **Sony WH-1000XM5 Deep-Dive** | **[.../product/audio-sony-wh1000xm5](https://cobblecart-vintage-bazaar.onrender.com/product/audio-sony-wh1000xm5)** | Price comparison matrix (Flipkart vs Amazon: Save ₹3,000) + GenAI review breakdown |
| 💻 **MacBook Air M3 Showcase** | **[.../product/elec-macbook-air-m3](https://cobblecart-vintage-bazaar.onrender.com/product/elec-macbook-air-m3)** | Compare Amazon vs Flipkart (Save ₹5,000 on Amazon) with 30-day price ledger |
| ⌚ **Tissot Swiss Automatic Watch** | **[.../product/watch-tissot-heritage-visodate](https://cobblecart-vintage-bazaar.onrender.com/product/watch-tissot-heritage-visodate)** | All-time low ₹52,400 deal on Flipkart (Save ₹5,600) + GenAI purchase verdict |
| 📻 **Pro-Ject Walnut Turntable** | **[.../product/audio-pro-ject-turntable](https://cobblecart-vintage-bazaar.onrender.com/product/audio-pro-ject-turntable)** | Audiophile vinyl deck comparison with curator savings |

---

## 🌟 Key Highlights & Engineering Competencies

This project was architected from the ground up to showcase production-grade engineering across Full-Stack Development and Generative AI:

### 1. 🚀 Full-Stack Engineering
- **Next.js 14 App Router & TypeScript**: Clean separation of Client and Server components, typed REST API routes (`/api/products`, `/api/ai/concierge`), dynamic routing (`/product/[id]`), and strict TypeScript typing.
- **Custom Victorian Design System**: Handcrafted aesthetic featuring warm gaslight lanterns, amber glows, cobblestone textures, parchment cards, and bespoke Tailwind color tokens (`#FAF5E9` parchment, `#C59B27` brass, `#2C1810` mahogany) with responsive mobile-first layouts.
- **Interactive Filtering & Watchlists**: Real-time multi-filter queries (by storefront category, merchant, savings, price, and customer rating), bookmarkable price-drop watchlists, and user session management.

### 2. 🧠 GenAI & AI/ML Engineering
- **"Barnaby Sterling" — Conversational Deal Concierge**: Powered by **Google Gemini 1.5 Flash** (`@google/generative-ai`) with a structured catalog-grounded system prompt and an automatic heuristic fallback engine so the assistant works seamlessly with or without an API key.
- **Cross-Store Review Sentiment Synthesizer**: Summarizes buyer feedback across Flipkart and Amazon into concise **Pros**, **Cons**, and an actionable **Buy Now vs. Wait** recommendation.
- **Price Trend & Volatility Ledger**: Tracks 30-day historical pricing movements and displays estimated price-drop probabilities.

### 3. ⚖️ Multi-Store Arbitrage & Checkout Redirection
- **Automated Price Comparator**: Compares live prices, stock availability, delivery timelines, and bank/card offers across **Flipkart**, **Amazon India**, **Croma**, **Official Stores**, and **Vintage Emporium**.
- **Arbitrage Savings Calculator**: Computes and highlights exact rupee savings (e.g., *"Save ₹5,600 on Flipkart"* or *"Save ₹5,000 on Amazon"*).
- **Dual Outbound Dispatch Modal**:
  1. Direct outbound redirection to the cheapest verified merchant for checkout & payment.
  2. One-click **Simulated Victorian Dispatch Docket** with confetti celebration for instant portfolio demonstrations.

---

## 🏛️ System Architecture

```mermaid
flowchart TD
    User["👤 Patron / Shopper"] --> Web["🖥️ Next.js 14 Promenade Frontend\n(Victorian Street / Gaslight UI)"]
    
    subgraph Core ["Application Core"]
        Web --> Search["🔍 Live Search & Filter Engine"]
        Web --> Comp["⚖️ Multi-Store Price Comparator\n(Flipkart vs Amazon vs Croma)"]
        Web --> AI["🎩 Barnaby Sterling AI Drawer\n(Gemini GenAI Concierge)"]
    end
    
    subgraph Data ["Data & Services"]
        Comp --> Catalog["📦 Unified Catalog Repository\n(Products, Specs, Reviews)"]
        AI --> Gemini["✨ Google Gemini 1.5 Flash API\n(+ Heuristic Fallback)"]
        AI --> Sentiment["📊 Review Sentiment & Pros/Cons Analyzer"]
    end
    
    subgraph Checkout ["Outbound Dispatch"]
        Comp --> Redirect["🚀 Merchant Redirection Modal"]
        Redirect --> Amazon["🛒 Amazon India Checkout"]
        Redirect --> Flipkart["📦 Flipkart Checkout"]
        Redirect --> Invoice["📜 Simulated Victorian Dispatch Docket"]
    end
```

---

## 🛍️ Promenade Storefronts (Categories)

| Storefront Façade | Category | Featured Wares |
| :--- | :--- | :--- |
| **The Edison Electric Guild** | Electronics & Computing | Apple MacBook Air 15" (M3, 16GB/512GB) |
| **The Gramophone & Valve Works** | Audio & Hi-Fi Acoustics | Sony WH-1000XM5 ANC, Pro-Ject Debut Carbon EVO Turntable |
| **Crown & Escapement Horologists** | Mechanical Horology | Tissot Heritage Visodate Powermatic 80 Automatic |
| **Savile Row Heritage Clothiers** | Bespoke Fashion | Harris Tweed Victorian Herringbone Overcoat |
| **The Antiquarian Scriptorium** | Books & Stationery | Parker Duofold Centennial 18k Gold Nib Fountain Pen |
| **Victorian Foundry & Home Goods** | Home Decor & Lighting | Solid Cast Brass Banker's Desk Lamp (Emerald Glass) |

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/products` | Query catalog with `category`, `search`, `store`, and `sort` parameters |
| `POST` | `/api/ai/concierge` | Send natural-language shopping & price comparison queries to Barnaby Sterling AI |

---

## 📁 Project Structure

```text
cobblecart/
├── .github/workflows/ci.yml      # Automated GitHub Actions build & typecheck
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── ai/concierge/     # Gemini AI concierge route handler
│   │   │   └── products/         # Product catalog & filtering API
│   │   ├── product/[id]/         # Product detail, price matrix & AI sentiment page
│   │   ├── globals.css           # Victorian theme styles & lantern animations
│   │   ├── layout.tsx            # Root metadata & parchment shell
│   │   └── page.tsx              # Main Promenade storefront & arbitrage spotlight
│   ├── components/
│   │   ├── AIConciergeDrawer.tsx # Interactive Gemini chat drawer
│   │   ├── AuthModal.tsx         # Login/Register modal with 1-click demo profiles
│   │   ├── Header.tsx            # Gaslight toggle, live clock & global search
│   │   ├── PriceComparisonCard.tsx # Flipkart/Amazon/Croma comparison matrix
│   │   ├── ProductCard.tsx       # Storefront product cards with savings badges
│   │   ├── RedirectModal.tsx     # Merchant redirect & simulated Victorian invoice
│   │   ├── ReviewSentimentAnalyzer.tsx # AI pros/cons & buy-or-wait verdict
│   │   └── VictorianPromenade.tsx # Interactive cobblestone streetfront navigation
│   ├── lib/
│   │   ├── gemini.ts             # Google Gemini SDK client & heuristic fallback
│   │   ├── products-data.ts      # Multi-category catalog, specs & price history
│   │   └── utils.ts              # INR currency formatter & discount helpers
│   └── types/index.ts            # Shared TypeScript interfaces
├── package.json
└── tailwind.config.ts
```

---

## 🛠️ Tech Stack

- **Framework**: [Next.js 14](https://nextjs.org/) (App Router, React 18, TypeScript 5.6)
- **Styling**: [Tailwind CSS 3.4](https://tailwindcss.com/)
- **GenAI**: [@google/generative-ai](https://www.npmjs.com/package/@google/generative-ai) (Google Gemini 1.5 Flash)
- **Icons & UI**: [Lucide React](https://lucide.dev/), [canvas-confetti](https://www.npmjs.com/package/canvas-confetti)
- **CI/CD & Hosting**: GitHub Actions + [Render](https://cobblecart-vintage-bazaar.onrender.com)

---

## ⚡ Running Locally

### 1. Clone the Repository
```bash
git clone https://github.com/mohan2-hash/Cobblecart-vintage-bazaar.git
cd Cobblecart-vintage-bazaar
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables (Optional)
The app works 100% out of the box using the built-in heuristic AI fallback. To enable live Google Gemini responses:
```bash
cp .env.example .env.local
# Edit .env.local and add:
# GEMINI_API_KEY=your_gemini_api_key_here
```

### 4. Start Development Server
```bash
npm run dev
```
Open **[http://localhost:3000](http://localhost:3000)** in your browser.

### 5. Production Build
```bash
npm run build
npm start
```

---

## 🧑‍💻 Quick Test Profiles for Reviewers

Click **"Sign In"** in the top navigation bar to test authenticated features with 1-click demo profiles:
- **Arthur Pendelton (Dev Profile)**: `arthur.dev@cobblecart.com`
- **Lady Eleanor Vance (Shopper Profile)**: `eleanor@cobblecart.com`

---

## 📄 License
Distributed under the **MIT License**.
