<div align="center">
  <img src="assets/us-logo-light.png" alt="Utsav Studio Monogram" width="96" />

  # Utsav Studio

  **Bespoke Digital Celebration Cinema for Indian Milestones**

  Interactive, mobile-first digital invitations for **Weddings, Engagements, Receptions, Birthdays & Anniversaries** — engineered for instant WhatsApp opening, ceremony-level guest privacy, and print-ready HD QR passes.

  [![Live Site](https://img.shields.io/badge/Live_Demo-Visit_Utsav_Studio-d4af37?style=for-the-badge)](https://utsav-studio.aaryankumar9873.workers.dev/)
  [![Platform](https://img.shields.io/badge/Hosted_on-Cloudflare_Pages-6e1f2f?style=for-the-badge)](#architecture-overview)
  [![License](https://img.shields.io/badge/Source-Proprietary_Private-2b0b14?style=for-the-badge)](LICENSE)
</div>

---

![Utsav Studio Royal Atelier Banner](assets/atelier-banner.jpg)

## Key Product Highlights

- **5 Complete Celebration Worlds** — Wedding, Sagai/Engagement, Birthday Soirée, Grand Reception, and Anniversary Keepsake Folio (1st to Golden Jubilee).
- **20+ Handcrafted Luxury Themes & Opening Gates** — Rose Garden, Royal Emerald, Midnight Gold, Twilight Lanterns, Peacock Royale, Jharokha Arch, Velvet Curtain, Shagun Box, 3D Velvet Book & more.
- **Tactile Interactive Reveals** — 24-Petal Rose Bloom, Spin the Mandala Dial, Scratch Gold Foil, Chandelier Sway, Pull Royal Scroll, Sacred Diya, and Sky Lanterns.
- **Live Studio Builder & Bilingual Toggle** — Real-time customization of palettes, borders, florals, hangings, typography, memory frames, section toggles, and instant **English ↔ हिंदी** switching.
- **Zero-Database 30-Second Audio Trimmer** — Live song search, MP3 upload, or YouTube link with a draggable waveform window to lock the exact entrance beat.
- **Smart Ceremony Privacy Passes & HD QR** — Separate links/QRs controlling who sees *All Functions*, *Wedding Day + Ghar Bhoj*, or *Reception Only*.
- **Guest Essentials** — Built-in RSVP, live blessings counter, Add to Calendar (`.ics`), interactive venue map, WhatsApp/Telegram/SMS/Email sharing, and print-ready HD QR export.

---

## Live Studio Preview

![Utsav Studio Live Builder Preview](assets/studio-preview.jpg)

> **Note:** This public repository serves exclusively as a **product showcase & architecture overview**. The production application, bespoke templates, payment verification, and authentication logic are maintained privately.

---

## Architecture Overview

```mermaid
flowchart LR
  U["Guest / Couple (Mobile, Tablet, Desktop)"] --> CF["Cloudflare Global CDN & Pages"]
  CF --> UI["Static Cinema Showcase & Studio Client"]
  UI --> API["Serverless API (Payments, Auth & Signed Access)"]
  API --> PG["Payment Gateway Webhooks"]
  API --> DB["Cloud Purchase & Entitlement Store"]
```

### Engineering & Security Principles
- **Zero-Install Global Delivery** — Deployed on Cloudflare Pages with immutable asset caching, strict security headers, and instant HTTPS.
- **Clean Public / Private Separation** — Public repo documents architecture and showcases visuals; commercial source code, templates, and serverless verification live in a private repo.
- **Server-Verified Entitlements** — Payment confirmation, invite unlock tokens, and private guest links are designed to validate server-side rather than trusting client storage.
- **SEO & Analytics Ready** — Clean Open Graph/Twitter metadata, `robots.txt` protecting personalized invite links, `sitemap.xml`, and lightweight analytics integration.

---

## Tech Stack
- **Frontend:** Vanilla HTML5, CSS3 (Custom Properties, Grid, 3D Transforms), Modular JavaScript (ES6+)
- **Graphics & Audio:** Inline Vector SVG Craft, Canvas Particle Systems, Web Audio API Waveform Engine
- **Deployment & Edge:** GitHub (Private CI/CD) → Cloudflare Pages (`_headers`, HTTPS, Global CDN)
- **Backend Architecture (Private):** Serverless Workers / Functions for Payment Webhooks, Auth & Cloud-Saved Purchases

---

## Contact & Inquiries
- **Website:** https://utsav-studio.aaryankumar9873.workers.dev/
- **Email:** concierge@utsavstudio.in
- **WhatsApp:** +91 98100 25025
- **Instagram:** `@utsav.atelier`

---

## License
© 2026 **Utsav Studio / Utsav Atelier**. **All Rights Reserved.**  
See [LICENSE](LICENSE) for details. No permission is granted to copy, fork, redistribute, or reuse source code or assets.
