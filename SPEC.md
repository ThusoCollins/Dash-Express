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
- [x] 2. Browse: list shops and products for Mayfield Mall. Done 2026-12-18
- [ ] 3. Login, cart and checkout: email + password login, cash on delivery, order saved through a database function (place_order) so prices cannot be tampered with
- [ ] 4. Shop and driver screens: accept, ready, collect, deliver. Roles are set by hand in SQL (profiles.role and shops.owner_id). Order status changes only through the advance_order database function. Orders store customer_name and customer_phone (filled by a trigger).
- [ ] 5a. Polish: PWA install (manifest.json, sw.js, icons), shop new-order beep and vibration, driver "Open in Maps" link, shop and driver accounts land on their own screen and do not see cart or customer orders
- [ ] 5b. Later: background push notifications (needs a server), WhatsApp order alerts, live map tracking, online payments (PayFast or Yoco, needs a registered business), second mall

## Notes for a new chat
Paste this file and say which slice you are on. Never paste the Supabase secret or service_role key into any chat or into front-end code.
