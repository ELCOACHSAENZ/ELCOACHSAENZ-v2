# ELCOACHSAENZ — Starter (Next.js + Supabase + Stripe)

Pasos rápidos:
1) Sube el contenido de esta carpeta a un repo **vacío** en GitHub (a la raíz).
2) Importa el repo en Vercel y haz Deploy.
3) En Vercel → Settings → Environment Variables, añade:
   - NEXT_PUBLIC_SUPABASE_URL
   - NEXT_PUBLIC_SUPABASE_ANON_KEY
   - NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY
   - STRIPE_SECRET_KEY
   - SUPABASE_SERVICE_ROLE
   - IMAGE_SIGNING_SECRET
   - ADMIN_EMAIL
   - APP_URL
4) Crea el webhook en Stripe a /api/stripe/webhook y pega STRIPE_WEBHOOK_SECRET en Vercel.

Estructura esperada en la raíz del repo:
- package.json
- pages/
- styles/
- lib/
- next.config.js
- tailwind.config.js
- postcss.config.js
- README.md
- .env.example