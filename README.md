# R. Carr Plumbing — Demo Site

Single-page demo for **R. Carr, Inc. Plumbing**, a long-established residential plumber in Safety Harbor, FL. Built demo-first for outreach (noindex until sold).

- **Live (after deploy):** https://wilsonramstead.github.io/r-carr-plumbing/
- **Status:** noindex demo. Stock photos are labeled placeholders — swap for real job photos after sale.

## Business facts (as built — verified, nothing invented)
- **Name:** R. Carr, Inc. Plumbing
- **Address:** 250 9th Ave N, Safety Harbor, FL 34695
- **Serves:** Safety Harbor, Clearwater & North Pinellas (Oldsmar, Palm Harbor, Dunedin implied by area)
- **Phone:** (727) 725-1687 — `tel:+17277251687` / `sms:+17277251687`
- **Google:** 4.5 stars, 102 reviews
- **Hours:** unknown — deliberately omitted (no invented hours, no 24/7 claim)
- **Not claimed:** no "licensed & insured", no founding year, no emails, no staff bios

## The angle
The plumber this town has trusted for **decades** — "probably over 20 years: always reliable, always on time, professional, very fair priced." Understated, solid, trust-earned-over-time. Bob appears only inside a review quote (no owner shrine).

## Design (distinct from all six existing plumbing demos)
- **Palette:** warm walnut/ink + dusty harbor slate-blue accent + limestone/bone neutrals + restrained ochre-gold (stars/keyline only). No teal+copper (Bob Frank), black+yellow (Sewer Squad), indigo+brass (TaylorMade), stone+flame-blue (Rick & Beth), gulf-teal+aqua (Pasadena), or plum+marigold (Plumax).
- **Fonts:** Faustina (serif display) + Sarabun (sans body) — pairing unused across all ~48 sites.
- Sticky header click-to-call (no fixed bottom call bar), brand name wraps at ≤560px, mobile overflow guardrails, IntersectionObserver fade-ins respecting reduced-motion, LocalBusiness (Plumber) JSON-LD with aggregateRating, semantic HTML, alt text, AA contrast, lazy-loaded below-fold images. Self-contained, works from `file://` and with JS disabled.

## Testimonials used (5★, lightly trimmed)
1. **Robert V.** — 20+ years, reliable, on time, professional, fair priced.
2. **Don H.** — "10-star service. Bob was outstanding diagnosing a difficult ongoing issue."
3. **Vinette S.** — under-foundation pipe leak needed immediate handling; they did.

## Images (Unsplash, verified HTTP 200, globally unique across all sites)
- Hero / og:image — `photo-1553265381-674034b34554` (faucet service)
- Heritage/about — `photo-1454988501794-2992f706932e` (tools on workbench)
- Urgent dark band bg — `photo-1584774354932-62ceb99e6053` (copper coil)
- Work: leaks/valves — `photo-1562159937-194305937c6a`
- Work: repipes — `photo-1694827893591-af9b80361599`
- Work: water heaters — `photo-1620653713380-7a34b773fef8`

## Domain
- **rcarrplumbing.com is THEIRS** (R. Carr Plumbing, owner Tom Shores) — but its **SSL certificate is expired** (site loads over http only). Strong "point your existing domain at a clean, modern, secure site" pitch. Do **not** buy a new domain for the pitch.
- Fallback if needed: **carrplumbingfl.com** — verified **available** (RDAP 404).

## Deploy
```
cd websites/r-carr-plumbing
git init && git add -A && git commit -m "R. Carr Plumbing demo site"
gh repo create wilsonramstead/r-carr-plumbing --public --source . --push
gh api -X POST repos/wilsonramstead/r-carr-plumbing/pages -f "source[branch]=master" -f "source[path]=/"
```

_Website by Wilson Innovations — https://wilsoninnovations.net_
