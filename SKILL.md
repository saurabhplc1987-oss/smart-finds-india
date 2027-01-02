---
name: smart-finds-india
description: >-
  End-to-end workflow for Smart Finds India Amazon.in Associates (saurabh0053-21)
  and Pinterest (@prasadranjan1987). Use when researching Amazon India products,
  designing varied 2:3 Pin infographics, writing varied Pin titles and
  descriptions, publishing Pins, or updating Google Sheet
  12SAm0xm7biFAhaP_L7Fr109xrgpNXyuW6peXIBsoSR8.
---

# Smart Finds India — Varied Pin Creation & Affiliate Workflow

Treat Pinterest as a **visual search engine**, not a chronological social feed. Every Pin must be compliant, visually true to the real Amazon India listing, **visually diverse**, and engineered for mobile search discovery and outbound **Visit** clicks.

## 1. Non-Negotiable Rules (Always Enforce)

1. **Real Product Visual Accuracy:**
   - Open the exact `https://www.amazon.in/dp/<ASIN>` listing first and inspect physical shape, silhouette, proportions, colors/finishes, port/slot layout, controls/LEDs, and included accessories.
   - Visually inspect every generated `2:3` (`1024×1536`) PNG via `read_file` before publishing. Regenerate if geometry, color, or accessories deviate from the real product.
   - Never scrape or re-upload Amazon listing photos. Never render prices or currency symbols (`₹`, `Rs`, `$`).
   - Include a clean, subtle footer matching the Pin's palette: `SMART FINDS INDIA • TAP VISIT FOR AMAZON.IN • #AFFILIATE`.
2. **Pin Description & Destination Link:**
   - Every Pin description must follow this **exact 3-part format** (with a blank line between each of the three parts):
     ```text
     #affiliate [2-3 sentences about the product, using only facts from the Amazon listing. No prices.]

     Great for [4 search phrases buyers would type, separated by commas].

     Tap Visit to see it on Amazon India.
     ```
   - **Strict description rules:** Use `"Tap Visit"` **only once**, in the last line. Never write `"Tap Visit to view specs & reviews on Amazon India."` Keep a blank line between the three parts.
   - Destination link must always be `https://www.amazon.in/dp/<ASIN>?tag=saurabh0053-21` (never `onamzsaur059f-21` and never third-party link shorteners).
   - **Amazon Associates Website Safeguard:** Only `https://in.pinterest.com/prasadranjan1987` is currently registered in Amazon Associates. Never link affiliate buttons from `https://saurabhplc1987-oss.github.io/smart-finds-india/` unless that domain is added to your Amazon Associates Website List first.
3. **Boards & Google Sheet Logging:**
   - Match each product to one of the 4 boards: `Smart Gadgets`, `Home & Kitchen Finds`, `Desk & Office Gear`, `Gift Ideas India`.
   - Log and verify updates across `Products`, `Pinterest Queue`, and `Amazon Import` in Google Sheet `12SAm0xm7biFAhaP_L7Fr109xrgpNXyuW6peXIBsoSR8`.

---

## 2. Anti-Monotony Visual Variety (Mandatory Rotation)

**Never use the same layout, color mood, or badge style on consecutive Pins or more than once per 4-Pin batch.** Rotate across these 8 distinct `2:3` archetypes:

| # | Archetype | Visual Mood & Composition | Typography & Callouts | Best For |
| :- | :--- | :--- | :--- | :--- |
| 1 | **Lifestyle Model (Warm Daylight)** | Candid Indian creator/homeowner (rotate looks including a **curvy Indian woman in a stylish, tasteful chiffon/silk saree** with Pinterest-safe neckline and natural product-focused framing) using the product in a sunlit apartment, kitchen, or living room | Editorial magazine headline + minimal clean callout tags (not neon boxes) | Home/kitchen, wearables, gifting, portable gadgets |
| 2 | **Overhead Flat-Lay / Knolling** | Crisp top-down flat-lay on warm linen, travertine stone, terrazzo, or light oak with accessories neatly spaced | Thin hairline pointer lines + clean upper-case micro-labels | EDC, desk kits, multi-accessory bundles, travel |
| 3 | **Before vs. After Split** | Clean vertical/diagonal split showing cluttered/slow problem vs. organized/effortless setup in bright natural light | Minimal `BEFORE` / `AFTER` pill tags + bold solution header | Organizers, cable trays, kitchen storage, cleaners |
| 4 | **Sunlit Room / Desk Vignette** | Cozy golden-hour Indian home, desk, or balcony corner with plants and window shadows framing the product (**no model**) | Calm warm-toned editorial serif/sans header + subtle floating text | Decor, desk accessories, kitchen gear, room gifts |
| 5 | **Bold Pop-Color Editorial Poster** | Punchy solid/gradient studio backdrop (cobalt, sage, coral, mustard — chosen to complement product color) with crisp shadow | Oversized poster title + 2–3 cutout sticker/pill highlights | Fun gadgets, mini printers, gifts, colorful picks |
| 6 | **Hands-On POV Close-Up** | Tight authentic close-up of hands operating the controls, screen, texture, or mechanism in real use | Frosted-glass / translucent corner badges (`2–3` max) | Tools, cameras, rotary scrubbers, espresso gear |
| 7 | **Minimalist Catalog Card** | Bright ivory/alabaster studio surface, soft natural contact shadow, generous negative space | Numbered `01 / 02 / 03` editorial spec column along one side | Precision desk gear, minimalist appliances, hardware |
| 8 | **Dramatic Dark-Tech Showcase** | Moody dark slate/obsidian surface with studio rim lighting, exploded parts, or subtle hologram diagram | Crisp thin-line technical callouts (**max 1 per 4-Pin batch**) | Flagship cameras, audio/gaming tech, pro electronics |

### Visual CTR, Psychology & Composition Guardrails
- **All-Pin Consumer Psychology Rule:** **Every single Pin** (all 4 or 14 in a batch) must lead with a truthful consumer-psychology impulse hook—rotating across **`in_use_pov`** (hand holding/using toward viewer), **`before_after`** (problem vs. solved), **`moment_before_use`** (hedonic moment right before enjoyment), **`benefit_headline`** (<=6-word emotional benefit), **`identity_aspiration`** (calm/put-together lifestyle upgrade), **`friction_remover`** (annoying micro-problem fixed), **`gift_delight`** (unboxing/occasion joy), and **`list_collage`** (4–5 item save-worthy roundup). Never generate plain dry product-catalog cards.
- **Curiosity-Gap Callouts (`2–3` concise hooks):** Show the transformation or key benefit cleanly without cramming every technical spec onto the graphic—leave enough curiosity so Pinners tap **Visit** for full specs, buyer reviews, and current pricing.
- **Light vs. Dark Balance:** At least 2–3 Pins in every 4-Pin batch must have bright daylight, warm cream, wood/linen, or vibrant pastel/editorial backgrounds. Limit dark/moody tech scenes to **at most 1 in 4**.
- **Model Frequency:** Include lifestyle models on **1–2 Pins per 4-Pin batch** (varying person, wardrobe, setting, and camera angle). Leave the other 2–3 Pins model-free.
- **UI/Badge Diversity:** Do NOT put glowing dark-glass pill rectangles on every image. Vary between hairline pointers, numbered editorial lists, cutout sticker badges, clean white cards, and minimal typographic overlays.

---

## 3. Pinterest SEO, Copy & CTR Optimization

Follow the exact 3-part `#affiliate` description format from Section 1, and optimize every field for Pinterest's visual search engine:

1. **Mobile-First Titles (≤100 chars, front-load first 35–40 chars):**
   - Put the high-intent search keyword at the very start before mobile truncation (`[Primary Search Keyword] | [Benefit / Hook]`), rotating title angles across a batch:
     - *Keyword + Problem-Solver:* `"Under-Desk Headphone Hanger | 360° No-Drill Clamp"`
     - *Keyword + Outcome:* `"Electric Sweater Lint Remover | Restores Knits Fast"`
     - *Keyword + Vibe/Use-Case:* `"Emerald Velvet Travel Jewelry Case | Gift Pick"`
     - *Keyword + Emergency/Utility:* `"150 PSI Digital Tyre Inflator | Auto-Stop Pump"`
     *(Never include rupee prices in titles or graphics.)*

2. **Natural SEO Descriptions (Exact 3-Part Format, No Hashtag Spam):**
   - **Part 1:** `#affiliate ` followed by **2–3 fluent, factual sentences** using only verified facts from the Amazon listing (no prices, no unverified claims), rotating angle per Pin: (A) Everyday Indian moment, (B) 3 scannable benefits, (C) Problem-to-upgrade contrast, (D) Audience/gifting fit.
   - **Blank line**
   - **Part 2:** `Great for [4 search phrases buyers would type, separated by commas].`
   - **Blank line**
   - **Part 3:** `Tap Visit to see it on Amazon India.` *(Use `"Tap Visit"` only once, in this last line; never add trailing hashtag blocks.)*

3. **Alt Text & Tagged Topics (Mandatory on Every Upload):**
   - **Alt Text:** Write a literal, screen-reader-friendly description of what appears in the `2:3` visual (~80–140 chars, max 500) naturally containing the main product keyword (never keyword-stuffed).
   - **Tagged Topics:** When publishing via Pinterest's Pin Creator UI, select relevant topics in **Tagged Topics** so Pinterest classifies the Pin cleanly behind the scenes.

4. **Fresh Pins, Daily Desk/Creator Focus & 30–60 Day Seasonal Lead:**
   - **Pacing & Consistency:** Aim for **4–8 fresh Pins/day** (or `14`/day in Morning Multi-Batch Mode) steadily rather than large bursts.
   - **Daily Core Niche Quota (`>=3` Pins/day on Desk/WFH & Creator Gadgets):** Because `Desk & Office Gear` and `Smart Gadgets` lead reach and clicks, ensure **at least 3 Pins every day** target Desk/WFH setups, ergonomic work gear, or creator/smart tech—combining new products, fresh non-duplicate alternate-archetype designs for proven high-CTR/high-view picks (e.g., *Quntis Monitor Light Bar*, *Ergonomic Vertical Mouse*, *DJI Osmo Pocket 3*), and **price-free bookmarkable List/Roundup Pins** (e.g., *"5 WFH Desk Upgrades Worth Saving"* — never include `₹` prices).
   - **Bookmarkable Idea / Checklist Pins (1–2 per week or batch):** Mix in save-worthy roundup/checklist graphics (e.g., *"5 WFH Desk Upgrades Worth Saving"*, *"Kitchen Gadgets Every Indian Home Needs"*, *"Thoughtful Gift Picks"*) alongside single-product Pins to unlock Saves and long-term algorithm distribution.
   - **Reshare Winners as Fresh Pins (Never Duplicate Images):** Every 2–3 weeks, review Pinterest Analytics; for top-performing ASINs, create **fresh `2:3` designs** using a completely different visual archetype and title hook (e.g., *Flat-Lay* -> *Before/After Split*)—never reuse identical Pin images—plus occasional **Carousel Pins** or **6–15s Video Pins**.
   - **30–60 Day Seasonal Lead Rule (India):** Publish seasonal themes 1–2 months ahead—Dec–early Jan (New Year desk refresh, winter home care), Jan–Feb (Valentine's & anniversary gifts), Feb–Apr (summer cooling, hydration, road-trip gear), May–Jul (monsoon care, college/hostel setup), Aug–Oct (Rakhi, Diwali gifting & festive home upgrades).
   - **Product Niche Rotation:** Inside any batch, keep `Home & Kitchen Finds` and `Gift Ideas India` titles keyword-rich and problem-solving (e.g., *"Kitchen Gadgets Every Indian Home Needs"*) alongside your `>=3/day` Desk/WFH & Creator Gadgets focus.

---

## 4. End-to-End Execution Checklist (Run Continuously Without Pausing)

**Default Behavior (No Mid-Batch Chat Confirmation):** Whenever the user asks for a new batch (e.g., *"search next batch"*, *"post new pins"*, *"research new product"*), run steps 1–5 **end-to-end automatically in one continuous flow** without pausing in chat to ask for approval after search—**unless** the user explicitly says *"search only"* or *"show me first"*.

1. **Research & Inspect:** Pick 4 distinct non-duplicate `amazon.in` products (checking 30–60 day seasonal relevance), verify stock & ratings, and inspect each live `/dp/<ASIN>` visual appearance.
2. **Plan Variety & SEO Matrix:** Assign each Pin a unique visual archetype (#1–#8), palette, model/no-model framing, front-loaded mobile title, natural keyword sentences (no hashtag clutter), and literal `alt_text`.
3. **Generate & Verify Images:** Generate photorealistic `1024×1536` (`2:3`) PNGs (`image-generator` / Nano Banana first; if `image-generator` hits `429`, fall back to **Cloudflare Workers AI `@cf/black-forest-labs/flux-1-schnell`** via `.env` + HTML/Chrome `1024×1536` typographic overlay, or `https://chatgpt.com/`) with `2–3` curiosity-gap callouts, save to `assets/`, and **compare every PNG 1:1 (`1000×1500`) against the real Amazon `/dp/<ASIN>` photos** before scheduling/publishing (exact shape, colour, parts, buttons/push-switches vs. rotary dials, dial/hands/strap, exact item count for multi-piece sets, valid clock/screen readouts like `10:10` with real date & temp, zero unverified posture/health claims, no invented date windows or Apple logos). **Never use flat Chrome/SVG diagram fallbacks** — every Pin must use a photorealistic AI-generated scene.
4. **Publish & Verify Live Pins (or Native 3-Hour Cloud Scheduling):**
   - For standard single batches (4 Pins): publish immediately, fill Title, `#affiliate` Description, Destination Link (`?tag=saurabh0053-21`), Board, **Alt Text**, and **Tagged Topics** (UI), then verify the live Pin URL (`https://in.pinterest.com/pin/<id>/`).
   - **Morning Multi-Batch Mode (Mac Can Stay Closed Afterward):** When the user asks for a full day's multi-batch drop (e.g., *"make 14 pins and schedule at 3-hour gaps"*), publish the first **4 Pins immediately**, then upload the remaining **up to 10 Pins** (Pinterest's active native-queue limit) using Pinterest's built-in **"Publish at a later date"** toggle spaced at **3-hour intervals** (`+3h` -> 4 Pins, `+6h` -> 4 Pins, `+9h` -> 2 Pins) so Pinterest's own servers publish them while the Mac is closed.
5. **Sync Google Sheet & Amazon.in Storefront:**
   - Update `Products`, `Pinterest Queue` (`Posted` for live Pins, `Scheduled` with target slot for natively scheduled Pins), and `Amazon Import` in `12SAm0xm7biFAhaP_L7Fr109xrgpNXyuW6peXIBsoSR8` and confirm via `gsheets readonly read`.
   - **Amazon.in Storefront Sync (`Smart Finds India`):** Also add every new published/scheduled product to its matching board Idea List on the Amazon.in Influencer Storefront (`https://www.amazon.in/shop/influencer-07b91ef1`, Store ID `saurabhranj01-21`, storefront name `Smart Finds India` matching Pinterest):
     - `Desk & Office Gear`: `https://www.amazon.in/shop/influencer-07b91ef1/list/3SW75KBN4BCOY`
     - `Smart Gadgets`: `https://www.amazon.in/shop/influencer-07b91ef1/list/312E1GIY10EMU`
     - `Home & Kitchen Finds`: `https://www.amazon.in/shop/influencer-07b91ef1/list/25R9C8Q7CVNPM`
     - `Gift Ideas India`: `https://www.amazon.in/shop/influencer-07b91ef1/list/20K92ZGICLO8D`
     - Keep `Work From Home Desk Setup Essentials` (`2DU9H474LBNIG`) intact at its 10 curated items.

---

## 5. Winner Classification (`>3 Sales`) & Lookalike Expansion Stream

In addition to regular daily batches (`Pin Stream = Standard`), scale proven winners automatically:

1. **Classify Winners in Google Sheet (`Products` + `Winners (>3 Sales)`):**
   - Update `Sales Count` (`Products!O`) from Amazon Associates Orders Reports whenever reviewed.
   - `Products!P` (`Performance Tier`) auto-classifies: `0` -> `Testing (0 Sales)`, `1–3` -> `Active (1-3 Sales)`, `>3` (`4+`) -> **`Winner (>3 Sales)`** and surfaces automatically in the **`Winners (>3 Sales)`** tab.
2. **Generate Bonus Pins on Similar Products (`Pin Stream = Winner Expansion`):**
   - For every product in **`Winners (>3 Sales)`**:
     - Research **2–3 similar or complementary `amazon.in` products** matching its `Search Keyword` / `Lookalike Niche` (new ASINs, steady stock, `4.1★+`, inspected visually first), AND/OR create **fresh `2:3` Pin variants** of the winning ASIN using unused archetypes.
     - Queue and publish these extra Pins with `Pin Stream = Winner Expansion` **in addition to** your regular 4-Pin batch (up to ~`2` bonus Pins/day alongside `4` Standard Pins = `6` total/day), and increment `Bonus Pins Created` (`Products!R`) on the parent winner.
