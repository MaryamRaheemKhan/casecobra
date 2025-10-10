# CaseCobra - A Modern Fullstack E-Commerce Shop for Custom Phone Cases

Built with the Next.js 14 App Router, Postgres, TypeScript, Tailwind & Kinde Auth

![Project Image](https://github.com/joschan21/casecobra/blob/master/public/thumbnail.png)

## Features

- 🛠️ Complete shop built from scratch in Next.js 14
- 💻 Beautiful landing page included
- 🎨 Custom artworks made by a professional illustrator
- 💳 Secret admin dashboard to manage orders
- 🖥️ Drag-and-drop file uploads
- 🛍️ Customers can purchase directly from you
- 🌟 Clean, modern UI on top of shadcn-ui
- 🛒 Completely custom phone case configurator
- 🔑 Authentication using Kinde
- ✉️ Beautiful thank-you email after purchase
- ✅ Apple-inspired configuration design
- ⌨️ 100% written in TypeScript
- 🎁 ...much more
## 🧱 Tech Stack

| Layer | Technologies |
|-------|---------------|
| **Frontend** | Next.js 14 (App Router), TypeScript, Tailwind CSS, shadcn/ui |
| **Backend** | Next.js API Routes, Prisma ORM |
| **Database** | PostgreSQL |
| **Authentication** | [Kinde Auth](https://kinde.com) |
| **Payments** | [Stripe](https://stripe.com) (with webhook integration) |
| **Deployment** | Vercel / Docker (optional) |
| **Email Service** | Automated transactional emails |

---
## ⚙️ Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/yourusername/casecobra.git
cd casecobra
```

# Install Dependencies

npm install
# or
yarn install

cp .env.example .env

# Fill in the credentials

# .env

DATABASE_URL=your_postgres_connection_url

STRIPE_SECRET_KEY=your_stripe_secret_key

STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret

KINDE_CLIENT_ID=your_kinde_client_id

KINDE_CLIENT_SECRET=your_kinde_client_secret

KINDE_ISSUER_URL=your_kinde_domain

NEXT_PUBLIC_SITE_URL=http://localhost:3000


# Run database migrations
npx prisma migrate dev

# Start the development server
npm run dev

# Project Structure

casecobra/
├── app/                # Next.js App Router routes & layouts

├── components/         # Reusable UI components

├── lib/                # Utility functions & helpers

├── prisma/             # Prisma schema & migrations

├── public/             # Static assets (images, icons, etc.)

├── styles/             # Tailwind CSS setup & globals

└── types/              # Global TypeScript types

# Webhooks (Stripe)
This project uses Stripe webhooks to handle payment confirmations.

To test locally, use the Stripe CLI:

stripe listen --forward-to localhost:3000/api/webhooks/stripe


## Acknowledgements

- [Kinde](https://link.joshtriedcoding.com/kinde) for making this project possible

## License

[MIT](https://choosealicense.com/licenses/mit/)
