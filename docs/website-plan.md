# Reach Theory — Website Build Plan (React + Node.js)

> Goal: a site that *feels* like the agency knows the game. Not a template with stock icons —
> a cinematic, tactile, lit-stone world (from the Instagram look) that moves, reacts and proves results.

---

## 1. Creative direction — "Light on Stone"

Taken from the IG feed and pushed further:

| Element | Rule |
|---|---|
| Palette | Near-black `#0E0C0A`, warm stone `#2A2420`, travertine `#C9B79C`, gold/amber accent `#D9A774`, bone white `#F2ECE3` |
| Type | Display serif, high-contrast caps (e.g. *Canela*, *Ogg* or free *Cormorant Garamond / Playfair Display SC*) + wide-tracked small caps sans (*Neue Montreal*, free alt *Manrope*) for labels like `REACH THEORY ———` |
| Signature motifs | Single shaft of light, travertine blocks/plinths, gold thin rules, "1 word in gold" headlines, people walking past (attention ≠ intent) |
| Motion language | Slow, heavy, expensive. Easing `cubic-bezier(.16,1,.3,1)`, 0.8–1.4 s. Nothing bouncy. Light *moves*, objects *settle*. |
| Voice | Short, sharp, contrarian: "Being seen isn't the same as being wanted." Every section answers *why stop / why believe / why act*. |

The whole site is one story: **Attention → Interest → Belief → Action** (your own funnel from the carousel). Scroll *is* that funnel.

---

## 2. Sitemap

```
/                     Home (cinematic scroll story)
/services             Services hub (3D carousel of plinths)
  /services/meta-ads
  /services/content-strategy
  /services/reels-video-editing
  /services/social-media-management
  /services/websites
  /services/branding-growth
/work                 Case studies grid (filterable)
  /work/:slug         Case study (before/after metrics, scroll-driven)
/audit                "DM AUDIT" → interactive free audit tool (lead magnet)
/theory               Blog / insights (the carousel posts as articles)
/about                Team, process, principles
/contact              Booking + form
/admin                Private CMS dashboard (case studies, posts, leads)
```

---

## 3. Home page — scene by scene

1. **Hero — "The Light Shaft"**
   Full-screen Three.js scene: dark stone hall, volumetric light beam, a travertine plinth. Cursor moves the light angle. Headline types in: `YOU'RE GETTING ATTENTION.` → gold word reveals. Subline: *So why aren't you getting customers?* Scroll cue = thin gold line growing.
2. **The Problem — "1,842 Views. 37 Likes. 0 Enquiries."**
   Three glass display cases (from post 2/9) in 3D. Counters animate up as you scroll; the third case stays empty and its light flickers out. Pinned section.
3. **Attention ≠ Intent** — blurred crowd walking past a lit window (looping video or particle silhouettes); scroll slows the crowd until one figure stops. Copy: *Being seen isn't the same as being wanted.*
4. **The Funnel** — horizontal pinned scroll through 4 doorways (post 6/9): ATTENTION → INTEREST → BELIEF → ACTION. Each doorway lights up and shows which service handles that stage.
5. **Services** — stone tiles carved with icons (the travertine Instagram block style) — Meta, Reels, Web, Content, Brand. Hover = tile tilts in 3D, light sweeps across the carving.
6. **Proof** — case-study strip; numbers in big serif (ROAS, CPL, enquiries) with real before/after.
7. **Live "Hook Lab"** — mini interactive: user types their business; we generate 3 hooks (AI) in the brand style. Shows we *do*, not just say.
8. **Process** — "Don't create content to fill a calendar." Calendar pages physically fall/curl away (post 7/9) to reveal a 4-step process.
9. **CTA — "DM AUDIT"** — the walking-man-into-light scene; button pulls user into the audit tool. Light fills the screen on click as a page transition.

---

## 4. Signature interactions ("we know the game" moments)

- **Cursor = light source** across the site (soft radial light that reveals stone texture).
- **Magnetic buttons** + gold underline draw.
- **Phone mockup in 3D** on Reels page: scroll scrubs through an actual edited reel; side-by-side "raw clip vs our edit" slider.
- **Ad Builder Playground** (Meta Ads page): pick audience/creative/hook → live mock Instagram ad preview + estimated CPL range.
- **ROAS calculator** with animated gauge.
- **Website page**: page builds itself wireframe → design → live as you scroll.
- **Before/after drag sliders** for creatives and profiles.
- **Page transitions**: light shaft wipe between routes.
- **Sound (opt-in)**: low ambient hum + soft clicks (default off).
- **Preloader**: `RT` monogram carved in stone, light sweeps, then hall opens.
- **Reduced-motion & low-power fallback**: static renders of each 3D scene; site stays premium without WebGL.

---

## 5. Tech stack

### Frontend
| Need | Choice |
|---|---|
| Framework | **React 18 + Vite + TypeScript** (or Next.js if SEO-heavy blog matters most — recommended: **Next.js App Router** for SEO + SSR, still React) |
| 3D | **three.js + @react-three/fiber + @react-three/drei**, `@react-three/postprocessing` (bloom, god rays, film grain, vignette) |
| Scroll motion | **GSAP + ScrollTrigger**, **Lenis** smooth scroll |
| UI motion | **Framer Motion** (route transitions, layout, micro-interactions) |
| Text effects | GSAP SplitText (free since 2025) |
| Lottie/Rive | **Rive** for interactive icons/state machines |
| Styling | **Tailwind CSS** + CSS variables for tokens |
| Forms | React Hook Form + Zod |
| 3D assets | Blender → glTF/GLB, Draco + KTX2 compressed; baked lighting for travertine scenes |

### Backend (Node.js)
| Need | Choice |
|---|---|
| API | **Node 20 + Express** (or Fastify) + TypeScript |
| DB | **PostgreSQL + Prisma** (leads, case studies, posts, audits) |
| CMS | Own `/admin` panel (React) **or** headless **Sanity/Strapi** to save time — recommended: **Strapi** (Node, self-hosted) |
| Auth (admin) | JWT + bcrypt, or Clerk |
| Media | Cloudinary / Mux (video streaming for reels) |
| Email | Resend / Nodemailer — auto-reply to leads + notify team |
| AI | Claude API for the Hook Lab + audit report text |
| Integrations | Meta Graph API (pull IG feed + insights for the audit), Calendly embed, WhatsApp click-to-chat, Meta Pixel + Conversions API (server-side), GA4 |
| Hosting | Frontend: Vercel. API + DB: Railway / Render / Hostinger VPS |

### Repo layout (monorepo)
```
apps/
  web/        Next.js site
  api/        Express API
  admin/      (or Strapi)
packages/
  ui/         shared components, tokens
  three/      shared R3F scenes, shaders
  config/     eslint, tsconfig, tailwind preset
```

---

## 6. Backend features

- `POST /leads` — contact + audit leads, spam protection (Turnstile), CRM webhook (HubSpot/Sheets).
- `POST /audit` — takes IG handle/website → pulls public data → scores Hook, Clarity, Consistency, CTA, Offer → returns PDF + emails it. *This is the "DM AUDIT" turned into a product.*
- `POST /hooks` — Hook Lab generator (rate-limited).
- `GET /work`, `/posts`, `/services` — CMS content.
- `GET /instagram` — cached IG feed for footer/gallery.
- Server-side Meta Conversions API events for every lead (shows we practice what we preach).

---

## 7. Performance & quality budget

- LCP < 2.5 s on 4G; ship 3D lazily after hero poster image.
- GLB per scene < 1.5 MB; textures KTX2; `dpr` capped at 1.5 on mobile.
- Detect GPU tier (`detect-gpu`) → high/medium/static modes.
- Lighthouse ≥ 90 perf on desktop, ≥ 80 mobile; a11y ≥ 95.
- `prefers-reduced-motion` respected everywhere.
- SEO: per-service landing pages, schema.org `LocalBusiness` + `Service`, OG images auto-generated in brand style.

---

## 8. Build phases

| Phase | Scope | Est. |
|---|---|---|
| 0. Foundation | Brand tokens, type, motion spec, Figma/moodboard of 5 key screens, copy draft | 1 wk |
| 1. Setup | Monorepo, Next.js, Tailwind, Lenis+GSAP, Express+Prisma+Postgres, CI, deploys | 3 days |
| 2. 3D world | Blender scenes (hall + light shaft, plinths, glass cases, doorways, carved tiles); R3F loaders, postprocessing, GPU tiers | 2 wks |
| 3. Home page | 9 scenes, scroll choreography, preloader, transitions | 2 wks |
| 4. Service pages | Template + 6 pages with their signature interaction (ad builder, reel scrubber, site-builds-itself, ROAS calc) | 2 wks |
| 5. Work + Theory | Case study template, blog from CMS, filters | 1 wk |
| 6. Backend | Leads, audit tool, Hook Lab, Meta CAPI, emails, admin/CMS | 1.5 wks |
| 7. Polish | Sound, cursor, micro-interactions, mobile tuning, a11y, SEO, analytics | 1 wk |
| 8. Launch | QA on real devices, Lighthouse, domain, monitoring (Sentry), launch content push on IG | 3 days |

**Total: ~10–11 weeks** for one strong dev; ~6 weeks with dev + 3D artist in parallel.
MVP shortcut (3–4 wks): hero 3D + funnel scroll + services + contact + audit form; rest static.

---

## 9. What we need from you

1. Real case-study numbers (even 2–3) — proof beats 3D.
2. Services list with pricing approach (packages vs custom).
3. Logo files (RT), any reels/footage you've edited for showcase.
4. Domain + where you want it hosted.
5. Decide: custom admin vs Strapi; Next.js vs plain React SPA.

---

## 10. Next step

Approve this plan (or edit sections), then Phase 0 + 1 starts: tokens, motion spec, monorepo scaffold, and a working **hero light-shaft prototype** so you can feel the direction before everything else is built.
