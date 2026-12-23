
# <img src="https://raw.githubusercontent.com/A-verse/luxoree/main/public/favicon.ico" width="50" valign="middle" /> LUXORÉE : Luxury Fragrance E-commerce

<p align="justify">
Luxorée is a luxury fragrance e-commerce platform designed to deliver an elegant and seamless online shopping experience. Built with React, TypeScript, TanStack Start, and Supabase, it features curated fragrance collections, detailed product experiences, wishlist and cart management, and a streamlined checkout flow. The platform combines editorial-style design with a responsive shopping experience and a PostgreSQL-powered backend.
</p>

<br>

<p align="center">
  <img src="https://skillicons.dev/icons?i=react,ts,tailwind,supabase,postgres,git,github,vercel,vscode" /> <br>
  <img src="https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/TanStack_Start-FF6B35?style=for-the-badge" />
  <img src="https://img.shields.io/badge/TanStack_Router-FF6B35?style=for-the-badge" />
  <img src="https://img.shields.io/badge/TanStack_Query-FF6B35?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/Zustand-443E38?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white" />
  <img src="https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=black" />
  <img src="https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white" />
  <img src="https://img.shields.io/badge/Lucide-000000?style=for-the-badge" />
  <img src="https://img.shields.io/badge/React_Hook_Form-EC5990?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Zod-3068B7?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />
</p>


<br>

<p align="center">
  <a href="https://luxoree.vercel.app">
    <img src="https://img.shields.io/badge/Visit%20Luxor%C3%A9e-black?style=for-the-badge&logo=vercel&logoColor=white" />
  </a>
</p>

---


### Key Features

**01. Product Discovery**
- Browse a curated fragrance catalogue.
- Explore dedicated collections, including Discovery Sets and Gift Collections.
- View related products and discover fragrances through organized categories.
- Add products to a personal wishlist.

**02. Detailed Product Experience**
- Editorial-style product pages with dedicated fragrance galleries.
- Product image showcase with zoom functionality.
- Fragrance notes and storytelling sections.
- Occasion-based and seasonal recommendations.
- Sticky Add to Cart interaction.

**03. Shopping Cart**
- Add and manage products in the shopping cart.
- Select product variants where available.
- Review cart items and order summaries.
- Maintain a streamlined shopping experience.

**04. Checkout & Ordering**
- Customer address collection.
- Order summary and checkout flow.
- Cash on Delivery option.
- WhatsApp-based order placement.
- Order success and confirmation experience.

**05. Local Delivery**
- Free delivery within 3 km of Mahesh Nagar, Jaipur.
- Configurable delivery rules.
- Delivery availability indicator.
- Backend-configurable delivery settings.

**06. Responsive User Experience**
- Mobile-first responsive layouts.
- Smooth transitions and interactive animations.
- Reusable UI components.
- Optimized image loading and route-level code splitting.

---

### Architecture

```text
                 LUXORÉE
                    |
        +-----------+-----------+
        |                       |
    Frontend                 Backend
        |                       |
  React + TypeScript       Supabase
        |                       |
  TanStack Start          +-----+------+
        |                 |            |
  TanStack Router      PostgreSQL   Storage
        |                 |
  TanStack Query       Row Level
        |              Security
  UI Components           |
        |             Edge Functions
        |
  Zustand + Tailwind
        |
    Vercel
```

---

### Backend & Database Architecture

Luxorée uses Supabase as its backend infrastructure, with PostgreSQL for structured data management.

**Database capabilities:**
- Customer data management.
- Product and order data.
- Order items and order records.
- Wishlist management.
- PostgreSQL Row Level Security (RLS).

**Supabase services:**
- PostgreSQL database.
- Supabase Edge Functions.
- Supabase Storage.
- Row Level Security policies.

---

### Security & Reliability

- PostgreSQL Row Level Security for database access control.
- Environment variables for sensitive configuration.
- Input validation using React Hook Form and Zod.
- Structured database-backed order management.
- Secure client-to-backend communication through Supabase.

---

### Performance & Deployment

- Route-based code splitting.
- Lazy loading and dynamic imports.
- Optimized asset loading.
- Responsive image handling.
- SEO-friendly application architecture.
- Deployed using Vercel.
- Supabase Cloud for backend infrastructure.

---

### Project Structure

```text
luxoree/
├── public/
│   └── favicon.ico
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── site/
│   │   └── ui/
│   ├── data/
│   ├── hooks/
│   ├── integrations/
│   │   └── supabase/
│   ├── lib/
│   ├── routes/
│   ├── styles.css
│   ├── router.tsx
│   └── start.ts
├── .env.example
├── package.json
└── README.md
```

---

### Getting Started

**Prerequisites**
- Node.js
- npm
- Supabase project

**1. Clone the repository**

```bash
git clone https://github.com/A-verse/luxoree.git
cd luxoree
```

**2. Install dependencies**

```bash
npm install
```

**3. Configure environment variables**

Create a `.env` file in the root directory:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key

SUPABASE_URL=your_supabase_url
SUPABASE_PROJECT_ID=your_supabase_project_id
```

**4. Start the development server**

```bash
npm run dev
```

**5. Build for production**

```bash
npm run build
```

**6. Preview the production build**

```bash
npm run preview
```

---

### Planned Integrations

The following integrations are intended for future development and are not presented as currently active features:

- Razorpay for online payment processing.
- Twilio WhatsApp API for automated messaging.
- Resend for transactional email delivery.

---

<p align="center">
  If you like this project, consider giving it a ⭐ on GitHub!
</p>

<p align="center">
  © 2026 Luxorée. All Rights Reserved.
</p>
