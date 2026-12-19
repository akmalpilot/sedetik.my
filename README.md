# SEDETIK.MY — Project Knowledge Base

> **Satu hari, seribu kenangan.**
>
> Working name: SEDETIK.MY | Earlier project names: Ingatan, Kenang and Kenangan  
> Last consolidated: 19 December 2026 (MYT) | Status: planning / pre-development

## 1. Purpose and document map

This is the shared, living knowledge base for the event-memory digital camera product. Start here before making product, design or technical decisions.

- [PROGRESS.md](PROGRESS.md) — project status, owners, action items, dependencies, launch gates and decisions needed.
- [CHANGELOG.md](CHANGELOG.md) — dated discussion and decision history, including changes from the original product brief.

**Reading rule:** User-stated directions take priority over older proposals. Proposed features, prices, stack, dates and deliverables are not commitments until approved by the PM. Do not infer that a feature is implemented merely because it appears here.

## 2. Product vision

Build a simple, emotionally driven Malaysian event-memory service rather than another complicated SaaS dashboard. A host pays for a ready-to-use experience and guests contribute memories from their own perspectives. The product complements professional photography by capturing candid moments a photographer may miss.

**Initial market:** weddings (nikah, sanding, reception) and engagements. Later extend reusable event presets to birthdays, anniversaries, family reunions, graduations and festive gatherings.

**Value proposition:** scan, capture, share and keep the moments through the eyes of loved ones. The product combines a digital experience with optional customized physical QR displays and keepsakes.

**Commercial principles (Akmal's direction):**

- Lead with human emotion: family, love, nostalgia, sentimental value and pride; sell the outcome, not a list of software features.
- Be as frictionless as possible: little setup for hosts and no accounts or installations required for guests.
- Earn trust and word of mouth through a pleasing product and exceptional fulfilment.
- Use honest urgency: real production capacity, event-date deadlines, seasonal booking slots or limited physical stock; no fabricated scarcity.
- Prefer a sustainable one-time event model over unnecessary subscriptions or permanent image-hosting obligations.
- Consider direct payment and personal sales support to allow genuine consultation and relevant upselling.

## 3. Branding and domain

| Item | Status |
|---|---|
| Ingatan / Kenang / Kenangan | Earlier working names; prior product artwork and developer brief use KENANG. |
| SEDETIK.MY | Leading working name and requested shared Drive folder name. Final registration/brand clearance not verified. |
| Suggested slogan | “Satu hari, seribu kenangan.” Alternative earlier concept: “Kerana setiap kenangan berharga.” |
| Visual direction | Classic, nostalgic, tactile editorial style, with custom event themes. |

### Domain research snapshot — 19 December 2026

All 29 candidates below were recorded as available in the earlier Exabytes recheck, not a guarantee of present availability. Displayed registration prices: .my RM89.40/1 year or RM445.00/5 years; .com.my RM60.70/1 year or RM299.50/5 years. Renewal, checkout taxes and surcharges were not confirmed. No purchase was documented.

**Leading shortlist:** sedetik.my, abadikan.my, kenangi.my, terakam.my, seketika.my, pernah.my, detika.my, kenangku.my, saatkita.my, detikabadi.my.

**Best three:** sedetik.my, abadikan.my, kenangi.my.

**Compact (up to three syllables):** pernah.my, detika.my, kenangi.my, kenangku.my, rakamkan.my, sedetik.my, sejenak.com.my, terakam.my. Best compact: sedetik.my, kenangi.my, pernah.my.

**Full A–Z list (29):** abadikan.my, abadikita.my, albumkita.my, bingkaikita.my, detika.my, detikabadi.my, detikita.com.my, gambarkita.com.my, kenangbersama.my, kenangi.my, kenangindah.my, kenangku.my, kenangselalu.my, kisahkita.com.my, kitacipta.my, kitaingat.my, kitakenang.my, kitasimpan.my, lensakita.my, momenkita.com.my, pernah.my, rakamkan.my, rakamkita.my, saatindah.my, saatkita.my, sedetik.my, sejenak.com.my, seketika.my, terakam.my.

A competitor/reference named Sedetik was mentioned in the original research. Check trademark, business-name and social handle availability before commercial commitment; domain availability alone does not establish ownership or rights.

## 4. Golden user journeys

### 4.1 Host / customer

1. Register or sign in; select an event package or request a quotation.
2. Pay once per event. Direct bank transfer/DuitNow and manual verification are under consideration as the leaner launch flow; automated payment was an earlier proposal.
3. Provide a short event brief: event type, names, date, optional venue, cover image and preferred theme/design notes. Apply defaults automatically.
4. Receive a stable event QR code, guest URL, printable QR artwork and preview. The target is near-instant QR creation after verified payment and a brief setup; this is an aspirational UX target, not an SLA.
5. If physical products are included, receive a design proof where needed, then print, pack, ship and provide tracking. QR remains usable independently of the physical order.
6. After the event, review, moderate, download and transfer the memories to the customer's own Google Drive before the defined expiry.

Host home: QR ready, preview, album, order status. Keep advanced settings optional.

### 4.2 Guest

1. Scan the QR or open the short link using a phone browser.
2. See the personalized welcome page; take a photo, upload existing photos, or leave a wish.
3. Optionally join a challenge, preview a vintage frame, retake or choose another photo.
4. Submit anonymously in an event-scoped session; show per-file progress, accurate success, retry and slow-network feedback.
5. Optionally save/share their own authorized framed souvenir, or add another memory.

No guest login, mandatory name, app download, or complex onboarding. Camera permissions only when needed; native file-picker fallback. Guests must not gain access to other guests' private media.

### 4.3 After the event

- Host-private album: media grid, filters, favourites, hide/delete and moderation, select/download or ZIP export (original photos, framed copies and wishes).
- Short-term media collection and access; transfer to the client's Google Drive, with delivery verification before server-side expiry/deletion.
- Notify the host of transfer and expiry, with a clearly disclosed upload-close date and grace period.
- Do not promise indefinite gallery hosting. The exact retention window, Google Drive transfer method and failure/retry policy are still open.

## 5. Scope and prioritization

The core product requirements are agreed direction; the **proposed** priority below should be reviewed before development starts.

| Function | Proposed MVP / pilot | Later / subject to approval |
|---|---|---|
| Marketing | Product page, live QR demo, contact/WhatsApp, package summary | Partner storefront, campaigns, referrals |
| Host / staff access | Secure sign-in, event ownership, simple setup, admin | Co-host invitations, vendor accounts |
| Orders | Order record, package selection, manual payment verification if selected, receipt/status | Gateway with verified, idempotent webhooks |
| QR | Stable random public contribution URL, PNG/print PDF, preview, copy link | Multiple placement codes, analytics |
| Capture/upload | Camera + upload, front/rear, retake, optional multi-photo, per-file retry | Burst/timer, resumable files, video where viable |
| Frames | Event-themed original vintage 35mm-inspired frame, preserve original | Film strips, more filters and photobooth |
| Guestbook | Optional text wishes/name | Voice/video wishes |
| Challenges | Wedding presets, optional tagged uploads | Custom packs, additional event missions |
| Gallery | Private host view, filter, favourite, moderate, ZIP export | Approved public gallery, live wall, reactions |
| Share | Native share where available, save, copy link, WhatsApp-friendly share | Story export, approved share cards and highlights |
| Archive | Temporary private storage, manual ZIP/Google Drive handover, expiry notices | Automated Drive transfer with secure permissions |
| Fulfilment | Track add-ons, print-ready proof, address, packing/dispatch | Printer integrations, inventory/NFC keepsakes |
| Admin | Event/order/payment status, theme library, support, storage/fulfilment monitoring | Analytics, commissions, automation |

### Photo challenges

Wedding: candid photo of the bride; selfie with bride's parents; family photo at the event; funniest moment; your couple photo; décor/food; wish for the couple. Birthday/family variants: birthday star, group photo, cake, funny moment, favorite person, special wish. Challenges are optional, reusable and event-specific; upload is never blocked by challenges.

### Sharing

Inspired by the convenience of TikTok share interactions, not its visual UI. Design an original share panel with preview, native device share, copy link, download, optional WhatsApp, and later 1080 × 1920 Story exports. Native targets depend on device/browser support; do not promise direct posting to TikTok or Instagram. Public event contribution links and private memory-sharing links must be separate.

## 6. Design and physical offering

Classic visual system: cream paper, warm ink, elegant serif headings, readable sans-serif UI, fine grain, restrained antique gold and olive. Wedding/nikah: traditional floral botanical feel; engagement: dusty rose/cream; birthday: more colorful/playful; family: warm scrapbook; anniversary: warm sepia/champagne. Coordinate guest landing, frame, album, QR artwork and share panel through theme tokens.

Vintage film inspiration (Kodak-like nostalgic aesthetic) must be original: no copying logos, branded film packaging/assets or another app's interface. Keep a clean original photo and separate optional decorated copy. Do not make theme selection or an elaborate design editor mandatory.

Physical concepts: folded QR table cards, acrylic tabletop stand, welcome board, keepsake, extra cards, custom design, printed photo book, highlight video or future NFC plaque. Print a stable fallback URL under QR; test contrast, scan reliability, proof and event deadline before dispatch. Offer only items with confirmed cost, inventory and lead time.

## 7. Package and business model — provisional, NOT a price list

The original 17 December developer brief proposed tiers. These are retained for discussion only because the 18 December direction supersedes the long-term storage assumption.

| Earlier package | Earlier proposed price | Earlier concept |
|---|---:|---|
| Digital Basic | RM59 | QR, photos/text wishes, printable QR; 3-month retention |
| Digital Plus | RM99 | Basic + voice/video wishes, photobooth/live gallery; 12 months |
| Seri Collection (flagship) | RM149 | Plus + 10 customized table cards, acrylic QR stand, personalized theme; Plus retention assumption |
| Abadi Collection | RM249 | Seri + 30 cards total, premium welcome board, QR keepsake; 24 months |

Previous optional concepts: extra cards RM3–5, extra stand RM19, custom design RM29, digital invite/RSVP RM39, photo book from RM89, highlight video from RM59. Earlier storage extension RM29/year is **not a current commitment** and should be reconsidered given the temporary-retention policy.

**Next decision:** recost packages around a capped, temporary collection window, client archive delivery, digital/physical inclusions, support effort, production, postage and payment fees. Do not advertise these old retention promises or unbuilt features. Direct payment is being considered to facilitate WhatsApp consultation and upsell; PM must confirm before launch.

Costing template (proposed):
- Per-event revenue = package price + accepted add-ons.
- Variable cost = storage/requests/egress/processing + QR materials/printing + packaging/postage + payment fees + fulfilment/support labour.
- Contribution per event = revenue − variable cost.
- Monthly operating result = total contribution − recurring server/domain/email/tool/operating costs.
- Break-even event count = monthly fixed costs ÷ positive average contribution; model low/base/high event volume and seasonality.
- Do not promise unlimited photos, video or permanent storage. Define transparent per-event quotas, upload limits, format and delivery window.

## 8. Technical direction — recommendation, not provisioned infrastructure

| Layer | Initial proposed stack |
|---|---|
| Web | Next.js + TypeScript + Tailwind CSS; mobile-first responsive PWA (installation optional) |
| Backend | Next.js App Router route handlers and application services |
| Authentication | Better Auth for hosts and staff; guest event-scoped anonymous session |
| Data | PostgreSQL + Prisma |
| Media | Private S3-compatible object storage with scoped uploads, derivatives, lifecycle expiry |
| Client archive | MVP manual verified ZIP/Drive handover; automation later after consent/auth design |
| Payments | Manual verification if direct transfer is approved; future Malaysian FPX/DuitNow-capable gateway |
| Background jobs | Media processing, export, notifications, lifecycle expiry, fulfilment, reconciliation |
| Hosting | Server/storage/email providers and dev/prod design to be selected by the team |

Illustrative deployment flow:

    Phone browser / PWA
          | HTTPS (public QR contribution or authenticated host/admin)
    Web app + API ---- PostgreSQL (metadata, orders, access)
          |                     |
    Private object storage      Background jobs / monitoring
          | 
    Host ZIP / verified client Google Drive handover
          |
    Expiry / deletion after agreed retention and exception process

Suggested domain model: User, Event, EventMember, Theme, Package, Order, Payment, PhysicalOrder, Shipment, GuestSession, Media, Wish, Challenge, ChallengeSubmission, ShareLink, ArchiveJob, AuditLog.

Suggested pages: /, /demo, /checkout or /order, /setup, /host/events/[id], /e/[eventToken], /e/[eventToken]/camera, /s/[shareToken], /display/[token] (future approved gallery), /admin.

### Technical safeguards and acceptance rules

- HTTPS; test iOS Safari, Android Chrome and social in-app browsers. No full-offline promise. Retain pending uploads safely where supported and never show completion until server confirms.
- Enforce server-side role and event isolation; random non-enumerable contribution URLs, revocable sharing tokens and short-lived signed media URLs. Do not index private albums.
- Validate file signatures, formats, size/count limits and event expiry; rate-limit anonymous uploads; prevent malicious content/filename use. Preserve originals separately; strip sensitive metadata from shared derivatives when reasonable.
- Explicit upload/guest privacy consent, private-by-default media, host moderation, reporting and removal; document retention and deletion.
- Do not activate a paid order based only on user assertion or a browser redirect. If gateway added later, verify signed callbacks, reconcile and make processing idempotent.
- Use authorized, customer-specific Drive access only; no public share requirement. Verify archive completeness (manifest/count/size or checksums), record delivery and handle transfer failures before deletion.
- Secure environment variables/secrets, least privilege, separate environments, backup/restore tests, audit log, error monitoring and operational alerts.
- No feature is considered complete without functional, permission/isolation, mobile and poor-connectivity tests.

## 9. Project structure and governance

| Role | Owner |
|---|---|
| Project manager / business & infrastructure | Akmal |
| Developer 1 | Helmi |
| Developer 2 | Atin |

Akmal owns infrastructure/domain/storage/email evaluation, physical QR product research, second mockup, costing/ROI/sustainability, timeline and promotion. Helmi and Atin jointly own study of brief/discussions, development planning, development environment/repository creation, first mockup and implementation. Individual dev module allocation is pending.

Working process (proposed): use a single repository with protected main, feature branches, PR review, issues and acceptance criteria; keep README/PROGRESS/CHANGELOG current. Keep credentials out of Git. No repo URL/branch/production environment or code implementation was confirmed in retrieved discussions.

## 10. Launch strategy and non-goals

Pilot weddings/engagements first; validate with 3–5 real events and approach wedding planners, bridal shops, photographers, event halls and printers. Earlier validation idea: speak to 3 planners and target 5 paying events before full build. Use real scan-to-upload demos, optional branded share cards, attractive physical samples and authentic customer stories.

Monitor scan-to-first-upload rate, participating guests/event, successful upload and transfer rates, QR-ready time, support incidents, challenges/shares, host satisfaction and contribution margin. Establish real capacity and print cut-offs before promoting limited booking slots.

Non-goals: complex event-management suite, mandatory guest registration, full native app, social inbox, automatic third-party social posting, permanent hosting, facial recognition and feature bloat.

## 11. Source and evidence notes

Knowledge consolidated from the available/retrieved Ingatan conversations dated 16–19 December 2026: SaaS brainstorming; TikTok/product plan and package discussions; Akmal action plan and org chart; domain naming and Exabytes shortlist. Original supporting files:
- KENANG_Developer_Brief.md (17 Dec), including functional reference research: GaleriKawen, Kisandah, Sedetik and MemoriLensaKita TikTok examples; visual/caption review only.
- domain-shortlist-A-Z.md (updated 19 Dec; 29 domain checks).
- Earlier discussion context and saved product/price graphics.

A complete project-thread export was not available; direct enumeration of ChatGPT project chats was blocked. This document is a consolidated baseline, not a verbatim or guaranteed exhaustive archive. Later confirmed decisions must be recorded in the changelog and reflected here.
