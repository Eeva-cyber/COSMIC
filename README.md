# COSMIC

Landing page and email waitlist for **COSMIC**, a product concept for single-use makeup masks printed to match each person's face and skin tone.

We built it as the website for our product pitch in an entrepreneurship competition, where teams presented a product idea. COSMIC is a concept, not a product on sale.

The site covers the problem, the solution, how it works, features and an FAQ, with animated shader and aurora backgrounds. Waitlist sign-ups are stored in Convex.

## Run it locally

```bash
npm install
npx convex dev        # creates a Convex project and sets NEXT_PUBLIC_CONVEX_URL in .env.local
npm run dev
```

Open http://localhost:3000.

## Stack

Next.js 16, React 19, TypeScript, Tailwind CSS v4, Framer Motion, Paper Design shaders, Convex (waitlist table + `/api/waitlist`).
