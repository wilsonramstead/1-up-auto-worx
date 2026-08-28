# 1 Up Auto Worx — demo site

Unsolicited demo built by Wilson Innovations. **Not the business's official site.**
Live: https://wilsoninnovations.net/1-up-auto-worx/

## Provenance

- **Wave:** 81 (south file), lead index 4
- **Built:** 2026-08-28
- **Tier:** 2 — dark glow (aurora + film grain + glass panels + gradient text)
- **Palette:** ink `#070a09` canvas, silver `#d6dae1` / `#aeb6c0`, and a single pixel-green
  accent `#00e436` (ramp `#5cff8d` / `#00a02a`). The green was picked by sweeping every hex
  in all 802 sibling `index.html` files: the lime-yellow band (`#8ff000`, `#a4ff1a`,
  `#b7f03c`, `#c4ff4d`) and the mint/emerald band (`#34d399`, `#5fe08f`, `#43d6a0`) are both
  crowded, but `#00e436` — the true 8-bit phosphor green — is unused, with no sibling color
  within 53 units of it in RGB space. Nothing in the portfolio reads like this page.
- **Fonts:** Coiny (display) + Inter (body). Coiny was verified live on
  `fonts.googleapis.com/css2` on build day and grep-verified absent from the entire
  portfolio (`websites/` and `templates/`) before use.
- **Motif — the restraint rule:** the shop's name is a video-game gift, and the temptation
  was arcade wallpaper. There is exactly **one** 8-bit element on the page: a pixel-block
  up arrow, drawn as a single SVG path and used only in brand positions — the favicon, the
  header mark, the closing-panel mark and the footer mark. No pixel fonts, no scanlines, no
  arcade texture. Coiny's rounded coin-shaped letterforms carry the rest of the wink.
  Premium body shop first, joke second.

## Business facts (all verified against the Google Places API on build day)

- Phone: **(941) 276-4365** — matches the manifest and the live Google Business Profile.
  It is the only phone number that appears anywhere on the page.
- Rating: **4.9 across 138 Google reviews** — displayed in full (hero, reviews heading,
  aggregate line, JSON-LD).
- Hours: **Mon–Fri 8:30 AM – 5:00 PM, Sat 9:00 AM – 1:00 PM, Sun closed**, exactly as the
  GBP posts them. Note the manifest note said "Mon–Fri 8:30–5" but the manifest's own hours
  array (and the live API) include the Saturday half-day; the site uses the full array.
- Address: **4780 S Tamiami Trl, Port Charlotte, FL 33980** — a commercial address, so the
  street address is printed in full and linked to Google Maps.
- Website status: **none** — re-verified as null via the Places API at build time.
- Owner: **Jason**, named in all five surfaced reviews.

## Content sourcing

- Every review quote is **verbatim** from the Google Business Profile, attributed first name
  + last initial, no dates. Typos are preserved as written ("progres", "didnt", "my friends
  vintage car").
- Three reviewers are quoted twice, as **two separate contiguous, non-overlapping excerpts**
  (Marie S. in the refinishing band and the review grid; Barbara D. in the vintage band and
  the review grid; Samantha H. in the collision band and the review grid). Nothing is
  stitched together across an ellipsis.
- The aggregate line ("4.9 out of 5 across 138 Google reviews") is plain text, never styled
  as a quotation.
- The "what keeps coming up" block is built only from phrases that repeat across the real
  reviews — three reviewers use the word "fair" about price, two mention speed, two mention
  the finish holding, two describe a favor done for free. Nothing invented.
- Service cards are bounded by evidence: the faded-Cadillac respray, the two-day bumper
  blackout, and the vintage Lincoln all trace to specific reviews. Manufacturer names appear
  only inside verbatim customer quotes or in our own copy where a review already named them.
- No pricing, no licenses, no certifications, no founding year, no service radius, no email,
  no contact form — none were evidenced, and forms are banned by house rule.

## Images — 100% the business's own

All eight images came from **1 Up Auto Worx's own Google Business Profile** via the Places
API. **No stock photography was used at all**, so cross-site image overlap is structurally
impossible — the pre-commit grep for Unsplash IDs across this file returns **0**.

Two are attributed to the business itself (the classic-car lineup used for the hero-adjacent
vintage band and the OG image; the collision-damage photo). The rest are customer-posted
photos of their own vehicles. All re-encoded with PIL to ≤350KB.

Every image was opened and inspected before shipping. Two required edits:

| File | Edit |
|---|---|
| `damage-rear.jpg` | Cropped the top 11.5% off to remove a **third-party tow truck's 1-800 number** visible at the top-left edge. Not this shop's number, so it had to go. |
| `truck-blackout.jpg` | Gaussian blur over a parked car's **license plate** visible in the open garage at the left of frame. |

The GBP also carries a customer's before-photo of a crushed rear bumper with a fully legible
Georgia license plate and a third-party sticker across the damage; it was **rejected** rather
than shipped. One duplicate of the classic-car lineup (posted by both the business and a
customer) was also dropped.

No visible license plates and no painted-on phone numbers remain anywhere on the page. The
vintage service-station signage in the lineup photo is collector decor on a wall, not a
competing business's storefront.

## Call items for Wilson

1. **The vintage angle is the pitch.** Barbara D.'s review names a "vintage Lincoln he
   painted," and the shop's own lead photo is a row of restored classics under old
   service-station signs. Nobody else in Port Charlotte is showing that. Open with it.
2. **Ask for the before/after originals.** Two reviewers (Phil M., Barbara D.) say their
   posts include before-and-after photos. The GBP only surfaces one usable "before," and it
   had plate/sticker problems. Real before/after pairs would make this site much stronger —
   easy, concrete ask on the call.
3. **Confirm the Saturday hours.** The site shows Sat 9:00–1:00 because the GBP posts it.
   The manifest note only mentioned Mon–Fri. Worth a sentence of confirmation.
4. **Confirm whether (941) 276-4365 takes texts.** The site links it as `tel:` only, with no
   SMS CTA, because the line type is unknown. If it's a cell, adding a text CTA is a
   one-line change.
5. **The faded-paint niche is searchable.** Marie S.'s 2006 Cadillac — badly faded, resprayed,
   still holding color and gloss three years later, parked outside every day — is the single
   best proof point on the page and a very common Florida problem. Lead the reviews talk
   with it.
6. **Re-check website status at call time.** Verified none on build day, but leads age.
