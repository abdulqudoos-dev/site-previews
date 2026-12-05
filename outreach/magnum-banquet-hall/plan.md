# Magnum Banquet Hall: landing page plan

- **Link:** `https://site-previews-two.vercel.app/magnum-banquet-hall`
- **Page file:** `public/magnum-banquet-hall/index.html`
- **Research behind this plan:** `private/research-hotel.md` and `private/research-market.md`. Both are kept out of git because they contain phone numbers and a name.
- **Status:** approved 2026-12-05, page built, then redesigned the same day after feedback (v2, below)

## v2 changes (5 Dec 2026)

Abdul's feedback on v1: the date card on the right was too long, the page felt generic, the 4.3 rating should go (it reads as low), and it needed their real photos, a mockup simulation, more animation and stronger selling points. What changed:

- **Their photos.** Five photos from the hall's Google listing (hall, ceiling, stage, entrance, front at night), with Abdul's OK. Watermarked photos and ones showing identifiable guests were left out. The gallery credits them: "Photos from Magnum's Google listing, used for this preview only." They are placeholders until the owner sends their own.
- **No rating anywhere.** The rating, the review count and the "read all reviews" link are gone. The two real review quotes and the review topics stay. Section 3's goal of the owner recognising "its Google rating" no longer applies.
- **Hero.** A full-bleed photo of the hall replaces the drawn arches. Two lattice doors open on the first visit (once per session, skipped for reduced motion). The tall date card is now a short date bar under the headline.
- **Mockup simulation.** A phone shows a WhatsApp chat that plays out a booking: the family's message (built from the date bar), the hall's reply, a visit, and the location card. It is labelled "Example chat".
- **Selling points.** A "Why families book Magnum" section: the hall looks good in photos, it's easy for elders (lift, step-free entrance), it's air-conditioned, guests mention the food, and it's close to Saddar, CMH and Faizabad.
- **v3, same day:** Abdul flagged the "ceiling" photo (it was mostly a wallpapered pillar from another setup) and asked for less template feel. It's gone. The "why" section now leads with a crop of the aisle and stage from the main hall photo, plus two small tiles (the floral stage, a red-sash chair). A strip of the carved ceiling runs full width and slides sideways as you scroll. The three identical menu cards became one printed menu card with tabs and a running total. The phone is now a realistic device (status bar, chat header with the hall's sign as its picture, map pin and photo messages). Diamond rules under every heading, icon lists and fade-ins on every block were removed.
- Sections 6 and 7 below still describe v1; the page file is the source of truth for v2.

## 1. What this is and why

The lead was "Magnum Hotel, Chaklala Scheme 3". There is no hotel by that name. The Magnum business in Scheme 3 is **Magnum Banquet Hall**, a wedding and event venue on Bostan Khan Road. So the page sells **weddings and events, not rooms**.

The page is a preview Abdul sends to the hall's owner. It shows what their own website could look like and makes it easy for them to say yes to having it built.

**Why this hall is a good lead** (all checked on Google on 5 Dec 2026):

- Rated **4.3 from 132 Google reviews**. Guests praise the decor, the food and the staff.
- **No website.** The Google listing shows "Add website".
- **Unclaimed Google listing.** It shows "Claim this business", so nobody is replying to reviews.
- **Facebook page dormant.** 44 followers, and the last post was in December 2021.
- **Weak local competition online.** Of the 11 nearby halls and marquees checked, none has a working website of its own. Families find prices only on Shadiyana.pk, and some venues hide them behind a sign-up there. A fast, honest one-page site would be the best online presence in the area.

## 2. Who uses the page and what they do

**The guest it's designed for.** A Rawalpindi family planning a mehndi, barat or walima. They found the hall on Google Maps or through relatives, and they're checking it on a phone over mobile data. The questions they ask, in the order they usually ask them:

1. Is my date free, for lunch or dinner?
2. What's the per-head price, and what does it include?
3. How many guests fit?
4. Parking, the ladies' section with AC, generator backup, a bridal room.
5. How much advance, and what's the refund if we cancel?

**The one action we want:** send the hall a WhatsApp message that already says the date, the slot, the function and the guest count. Calling is the second option.

**The owner** sees the same page, plus a slim preview bar at the top and a short "For the owner" section at the bottom.

## 3. Goals, non-goals, anti-goals

**Goals**
- A family can ask about their date in under 30 seconds on a phone.
- The first questions families ask are answered on the page, or clearly marked as "ask us".
- The owner instantly recognises their hall: its name, its road and its Google rating.

**Non-goals**
- Online booking or payment. Halls take bookings in person with a token payment.
- A live availability calendar. One wrong "available" costs more trust than it earns.
- A multi-page site.

**Anti-goals** (any of these makes it a failure, even if it works)
- Made-up facts: capacity, prices, facilities or reviews that aren't real and aren't labelled.
- Looking like the hall's official site without saying it's a preview.
- A heavy page that's slow on Pakistani mobile data.

## 4. Approaches considered

| | Approach | Trade-off |
|---|---|---|
| **A (picked)** | **One page, "check your date" first.** A date-check card builds the WhatsApp message. Then menus, a facilities grid, a "good to know" box, reviews, location and a corporate block | Matches how families actually book. Fast to build and load. Gaps in the information are easy to fill later |
| B | Multi-page site (Weddings / Events / Menus / Gallery) | More to maintain. The owner hasn't shared enough content to fill it. Too much for a preview |
| C | A copy of a Shadiyana-style listing | Familiar to families, but generic. It doesn't show what a site of their own adds |

## 5. Rules for the content

- **Real facts only.** Name, road, area, plus code, Google rating and count, review topics, real review quotes, and the facilities Google lists (lift, AC, wheelchair access, parking, washrooms).
- **The law, which applies to every hall in Rawalpindi:** wedding functions end by **10 pm** and serve **one-dish** menus under the Punjab Marriage Functions Act 2016. Stated in general terms, with no legal fine print copied.
- **Unknowns stay hidden until filled in.** Capacity, the ladies' section, generator, bridal room, advance and refund terms, and slot times live in the `CONFIG` block. Anything left empty doesn't appear on the page. This is the same pattern as Clear to Pay.
- **Menus are shown as samples.** There are three menu cards with prices inside the local band (Rs 1,850 to Rs 2,750 per head + tax). The section carries one clear "Sample menus: prices are placeholders until Magnum shares its rate card" label.
- **Photos:** v1 used none. v2 uses five from the Google listing with Abdul's OK (see v2 changes). No logo is copied.
- **Contact:** the hall's number as listed on Google, used for both Call and WhatsApp. Whether it takes WhatsApp needs confirming; that's noted in `private/`.

## 6. Page sections, top to bottom

1. **Preview bar.** A slim strip: "Preview made by Abdul Qudoos for Magnum Banquet Hall. Not their live site." It links to the owner section.
2. **Hero, at night.**
   - Wordmark: **MAGNUM** in large gold capitals, with BANQUET HALL underneath, echoing the gold illuminated sign on their front.
   - Line: "Weddings & family events · Bostan Khan Road, Chaklala Scheme 3, Rawalpindi"
   - Urdu accent line: شادی ہال · مہندی · بارات · ولیمہ
   - **Google ★ 4.3 · 132 reviews**, linked to the Google listing.
   - Buttons: **Check your date on WhatsApp** (primary, scrolls to the card) and **Call**.
   - Art: lattice arch panels and twinkling string lights, drawn in CSS/SVG.
3. **Date-check card.** Like an RSVP card. Fields:
   - date picker
   - Lunch / Dinner toggle
   - function chips: Mehndi, Barat, Walima, Aqiqa, Milad, Corporate, Other
   - guest count stepper
   
   The button opens WhatsApp to the hall with a ready message in English, e.g. "Assalam o Alaikum, is Sat 14 Feb (dinner) free for a Walima, about 300 guests?". Under the button: "Prefer to talk? Call ..."
4. **Functions.** Five tiles: Mehndi, Barat, Walima, family events (aqiqa, Milad, birthdays) and corporate (seminars, dinners, expos). The hall has really hosted a corporate gala and retail expos, so those count as real.
5. **Menus (sample).**
   - Three one-dish menu cards. Each lists its items, the per-head price, and what's included.
   - A guest slider (100–600) updates an estimate on every card: "300 guests ≈ Rs 6.75 lakh + tax".
   - Labelled "sample" once, plus one line: "One-dish menus as per Punjab law."
6. **The hall (facilities grid).**
   - Shown now: lift, air conditioning, wheelchair-accessible entrance, parking, washrooms and in-house food.
   - Hidden until set: capacity, separate ladies' section, generator backup and bridal room.
7. **What guests say.**
   - The Google score, plus the topics Google pulls from reviews: *decorated hall, tasty food, caring staff, lift, air conditioning*.
   - Two short real quotes: "their interior is captivating" and "well decorated banquet hall… great tasty lunch".
   - A link: "Read all 132 reviews on Google".
8. **Good to know.** A plain box covering:
   - functions end by 10 pm under Punjab law
   - one-dish wedding menus
   - prices are per head + tax
   - lunch and dinner slots
   - Advance, refund and CNIC terms are hidden until set in `CONFIG`.
9. **Find us.**
   - A drawn map card with the pin, the address, plus code H3JX+X6F and landmarks (Bostan Khan Road, Ch. Jan Colony, Dhok Chaudhrian).
   - Approximate drive times from Google Maps: Saddar about 10 min, CMH about 12, Bahria Town Phase 7 about 14, Faizabad about 17, Islamabad Airport about 46.
   - Buttons: **Directions** (Google Maps) and **Call**.
10. **Corporate & events strip.** One line selling weekday and daytime slots for seminars, company dinners and launches, with a WhatsApp button whose message is written for corporate enquiries.
11. **For the owner.** Shown only on the preview:
    - "This is a preview Abdul made of what your website could look like. To make it live: your photos (or a one-hour shoot), your rate card and capacity, and claiming your Google listing so the site and reviews connect."
    - Buttons: Abdul's WhatsApp and booking link.
12. **Footer.** Name, address, phone, and the preview line again.

**On phones:** a sticky bottom bar with **WhatsApp · Call · Directions**.

## 7. Visual direction

**Concept: the wedding card at night.** The page feels like a Pakistani shaadi card and like the hall's lit-up front at night.

- **Palette:**
  - night ink `#1b0d13` for the hero, map and footer
  - sash red `#9b1c31`, taken from the red chair sashes in their real photos
  - gold `#d6a64a`, with a subtle foil gradient on headings and rules
  - card ivory `#f7f0e3` for the light sections, which read like invitation paper
- **Type:**
  - *Marcellus* for the wordmark and section titles. Its inscription-style capitals match their sign.
  - *Figtree* for body text and buttons.
  - *Noto Nastaliq Urdu* for the Urdu accent lines, loaded only for the characters used.
- **Ornament:**
  - thin double gold rules
  - corner flourishes on cards, like an invitation border
  - a jaali (lattice) pattern drawn in SVG behind the hero
  - string lights that twinkle slowly; they stay still if the visitor's device asks for reduced motion
- **Memorable moment:** the date-check card. It looks like an RSVP card with a gold border, and the WhatsApp preview text updates live as you fill it in.

## 8. Technical

- One self-contained `index.html`: inline CSS and JS, Google Fonts only. Target under 150 KB before fonts, with no images.
- `CONFIG` block at the top of the script:
  - hall name and phone (also used for WhatsApp)
  - Google listing URL and Maps directions URL
  - capacity, ladies' section, generator, bridal room, advance, refund and slot times; each is hidden while empty
  - menu prices
  - Abdul's contact details
- `noindex`, `og:title`, `og:description`, an inline SVG favicon, and EventVenue JSON-LD with no rating, ready for the live site.
- Checks: 375px and desktop widths, no sideways scroll, buttons at least 44px, every link works, the WhatsApp message is encoded correctly, and no console errors.

## 9. Left to the builder

Exact copy, menu item lists, illustration details, spacing and animation timing, within the rules above.

## 10. For the owner to confirm before going live

1. Capacity, and how the hall is laid out (floors, gents' and ladies' sides).
2. Real menus and per-head prices.
3. Whether the Google number takes WhatsApp.
4. Generator backup, bridal room, and AC on the ladies' side.
5. Advance, refund terms and slot times.
6. Photos: their own, or a one-hour shoot. Fix the stained furniture first; one review mentions it.

## 11. v4 premium redesign (supersedes the look in section 7)

Built from the full redesign brief. The facts rules above still hold.

- **Look:** warm ivory and champagne, espresso and burgundy sections, restrained gold. Bodoni Moda for headings, Jost for text, Noto Nastaliq Urdu for the function names.
- **Order:** hero ("Some moments deserve a grand setting."), the venue, a ceiling band, celebrations (Mehndi, Baraat, Walima, Aqiqa and Milad), gallery, dining, facilities, guests' Google reviews, the date form, location, a note for the owner, footer.
- **Booking:** the form builds a WhatsApp message to the hall's number and shows it in a phone preview as you type. Past dates and malformed phone numbers are blocked.
- **No made-up facts:** no prices, capacity or extra facilities. Those stay hidden until they are set in `CONFIG`.
- **Motion:** plain CSS and JS, no libraries: a hero entrance, photo reveals and a slow parallax band. All of it is switched off when the visitor's device asks for reduced motion.
