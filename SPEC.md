# Dash Express: project spec

Delivery web app (PWA) for groceries and takeaways. Pilot: Mayfield Mall. More malls later with the same code.

## Decisions
- Frontend: mobile-first web app, installable as a PWA
- Backend: Supabase (auth, Postgres, realtime). Free plan
- Hosting: Vercel or Netlify free plan
- Maps later: OpenStreetMap with Leaflet
- Payments first: cash on delivery and EFT. Card payments later
- Delivery fee R25 flat, driver gets R18 (adjustable)
- Order status flow: placed, accepted, ready, picked_up, delivered (or cancelled)
- Roles: customer, shop, driver, admin (set by hand in Supabase for now)

## Database tables
malls, profiles, shops, products, orders, order_items. Row level security is on for all of them.

## Slices
- [x] 1. Supabase project and database (tables, security rules, sample data). Done 2026-12-18
  - Project URL: https://txphhbdwymxnkkxabtuw.supabase.co (publishable key is in index.html)
- [ ] 2. Browse: list shops and products for Mayfield Mall
- [ ] 3. Cart and checkout: cash on delivery, order saved
- [ ] 4. Shop and driver screens: accept, ready, collect, deliver
- [ ] 5. Polish: PWA install, maps, notifications, online payments

## Notes for a new chat
Paste this file and say which slice you are on. Never paste the Supabase secret or service_role key into any chat or into front-end code.
