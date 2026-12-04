# Kofi Express (working name): build plan for the real thing

Goal: make the shipper's week easier. Customers book, price-check and track on WhatsApp; the shipper sees pickups by day and route, fills containers, and sends one status update to a whole container. Not an end-to-end logistics system.

## 1. How to run WhatsApp: three ways to start

| Option | What you get | Cost (verify current pricing) | Setup / approval |
|---|---|---|---|
| **A. WhatsApp Business app** (free phone app) | Catalog with barrel/box prices, quick replies (`/price`, `/pay`), labels (Booked, Picked up, Unpaid, Container KE-25), greeting and away messages, broadcast lists | Free | Install on the business phone. No approval. Broadcasts only reach people who saved the number. No real bot. |
| **B. No-code bot tool on the API** (WATI, Interakt, Twilio Studio, AiSensy, etc.) | Menu bot, button flows, shared team inbox, template broadcasts, CSV/Sheets export | Tool subscription (unverified; roughly $40–$100+/month on entry plans, check each vendor) **plus** Meta per-message fees | Meta Business verification, a phone number dedicated to the API (it can't stay on the phone app at the same time, unless the vendor supports "coexistence"), message templates approved by Meta |
| **C. WhatsApp Cloud API directly** + small custom backend | Full control: this prototype's flow, your own dashboard, payments, QR labels | Meta per-message fees only + hosting (~$10–25/month) + your build time | Meta developer app, Business verification, display-name approval, template approval, webhook server |

**Recommendation:** start the client on **A this week** (zero cost, immediate relief), build **C** as the product (or B if he needs it live in days). C is what David can resell to other diaspora shippers.

### Meta pricing and policy facts (cited; verify before quoting the client)
- Billing is **per delivered message** from the business, priced by **category** (marketing, utility, authentication, service) and the **recipient's country code**. Messages customers send in are free. [Meta pricing reference via hello24 PDF, July 2025][r3]; [Texterz, Oct 2026][r1]
- **24-hour customer service window:** opens when the customer messages; replies inside it can be free-form. Outside it you must use a pre-approved **template**. [r3]
- **Change from Oct 1, 2026:** service replies are free only for the first **1,000 per business number per month**, then charged; **utility templates sent inside the window are now charged** too. [r1][r2] *(Secondary sources; confirm on Meta's own page: https://developers.facebook.com/docs/whatsapp/pricing)*
- Chats opened from a Click-to-WhatsApp ad or Facebook Page button get a **72-hour free entry window**. [r3]
- Practical effect here: most booking chats are customer-started (cheap). Container status broadcasts are **utility templates**, charged per recipient. Per-message rates for US (+1) and Ghana (+233) numbers: **unverified, look up the current rate card**. Expect cents per message, so a 40-customer update costs dollars, not hundreds.

[r1]: https://texterz.ai/blog/whatsapp-business-api-pricing
[r2]: https://mixdesk.com/blog/en/whatsapp-business-api-pricing-october-2026/
[r3]: https://hello24.ai/wp-content/uploads/2025/07/July-1st-New-Per-Message-Pricing-Meta-WhatsApp-API.pdf

## 2. Data model (fits in Google Sheets or Postgres)
- **customers**: id, name, whatsapp_phone, language_pref (English/Twi), default_address, zip, notes
- **receivers**: id, customer_id, name, ghana_phone, city (Accra/Kumasi/Takoradi/Tamale/other), area/landmark
- **bookings**: code (GH-1042), customer_id, receiver_id, pickup_address, zip, route_zone, pickup_date, pickup_window, quoted_total, paid_amount, payment_status (unpaid/deposit/paid), payment_method, container_id, current_status, created_at
- **items**: id, booking_code, type (barrel / big box / medium box / other), qty, description, declared_value, label_qr_id
- **containers**: id (KE-25), capacity (barrel-equivalents), warehouse, cutoff_date, departure_date, vessel, eta_tema, status
- **status_events**: booking_code or container_id, status (Picked up → At warehouse → Container loaded → Departed US → Arrived Tema → Cleared customs → Ready for delivery/pickup), timestamp, note, photo_url, sent_to_customer (y/n)
- **rates**: item_type, destination_city, price, effective_from (shipper edits these; the bot reads them)

## 3. Phased MVP
**Phase 1 (2–3 weeks): booking bot + sheet/dashboard + broadcast updates**
- Bot menu: book, price, track, talk to a person. Short messages, buttons, voice notes passed to a human.
- Every booking writes a row in Google Sheets (the shipper already understands spreadsheets); a simple dashboard reads it: pickups by day, grouped by ZIP area.
- Container view + "send status to everyone in this container" using one approved utility template.
- Day-before pickup reminder.

**Phase 2 (3–4 weeks): payments, routing, receipts and labels**
- Payment links (Square/Stripe) plus manual "mark paid" for Zelle/Cash App/cash; unpaid balance shown.
- Route ordering per day (Google Maps link with all stops in order).
- PDF receipt sent on WhatsApp; printable item labels with a QR code per barrel/box. Scanning at pickup/warehouse/loading updates status automatically.

**Phase 3: Ghana-side delivery confirmation**
- Ghana agent's simple phone page: scan QR, take a photo, receiver signs or gives a code; customer in the US gets "Delivered to Kwame in Accra" with the photo.
- Customs/clearing notes, pickup-at-warehouse option in Accra/Kumasi.

## 3b. Photo estimates ("Not sure? Send a photo")
Customers who don't know box sizes send a WhatsApp photo; the bot replies "Got it 👍 Checking your items…" and later an estimate card. **The final price is always confirmed at pickup**, and every estimate message says so.

- **Phase A (manual, launch with this):** the photo lands in the dashboard's "Photo estimates to review" queue. The shipper looks, taps Approve (or Edit the items/price), and the estimate card goes back to the customer as a reply. No AI, no extra cost. Reply time depends on the shipper, so the bot says "We'll reply within about 1 hour."
- **Phase B (AI suggests, shipper approves):** a vision model reads the photo and pre-fills "2 large boxes + 1 bag of rice ≈ $260"; the shipper still approves with one tap before anything is sent. Only after weeks of the AI being right most of the time should auto-replies be considered, and still always marked "estimate".
- **Accuracy limits:** a photo can't show weight, what's packed inside, or true size (no scale reference; ask the customer to stand a familiar item like a chair or a barrel next to it). Stacked or hidden items get missed, and bags vary a lot. Treat estimates as ±1 size and ±20–30%. Overweight or oversized items get repriced at pickup, and the shipper's terms should say so. Photos are customer data: store them privately and delete after delivery.
- Data model add: **photo_estimates** (booking_code, photo_url, suggested_items, suggested_total, source = manual/ai, status = pending/approved/edited, reviewed_by, reviewed_at).

## 3c. Choosing the container
After the items, the bot shows open containers as tap cards (ship date, port, % full, pickup cutoff). Pickup days offered are only those before that container's cutoff. Containers need a **cutoff_date** and **capacity** so the bot hides full or closed ones automatically.

## 4. What David can charge (pricing ideas)
- **Setup fee:** $1,500–$3,000 for Phase 1 (bot, sheet/dashboard, templates, Meta verification hand-holding). Phase 2 and 3 as $1,500–$2,500 add-ons each.
- **Monthly:** $150–$300/month for hosting, bot changes, rate updates and support, **plus Meta message fees passed through at cost** (or a small markup).
- Alternative for a cash-tight client: low setup ($500) + **$2–$3 per booking** handled by the bot. Aligns with his volume.
- Productize: the same system for other Ghanaian/Nigerian/Caribbean barrel shippers in DMV/NJ/NY is the bigger revenue path.

## 5. Top 3 recommendations
1. **Start on the free WhatsApp Business app now** (catalog, quick replies, labels) while building the API version; it proves value immediately.
2. **Phase 1 on the Cloud API with Google Sheets as the database**: booking bot + container broadcast. That one-tap update to 40 customers replaces hours of individual "where is my barrel?" replies.
3. **Charge setup + monthly, and pass Meta fees through**; confirm current per-message rates for +1 and +233 numbers on Meta's page before quoting, since billing changed on Oct 1, 2026.
