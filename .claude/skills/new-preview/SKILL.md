---
name: new-preview
description: Make a new outreach preview page in the site-previews repo, one link per business or offer, deployed on Vercel. Use this whenever the user wants to build a page, demo site, mockup, landing page or pitch for a specific business, prospect or owner so they can send them a link, or wants a page for a new offer of their own. Trigger on phrases like "make a preview for X", "add a page for this business", "new outreach page", "build a demo site for this owner", even when the word "preview" isn't used.
---

# New preview page

This repo holds pages Abdul sends to business owners. Each business gets its own folder in `public/`, which becomes its own link: `https://<domain>/<slug>`. Vercel deploys every push to `main`. Notes about each business live in `outreach/`, which is never deployed.

The example to copy patterns from is `public/clear-to-pay/index.html` (one self-contained file, a `CONFIG` block for contact details, noindex, works on phones).

## 1. Get the inputs

You need four things. Take them from the conversation if they're there, and ask only for what's missing:

- **Who it's for:** business name and their website or public profile.
- **What's on offer:** the one thing the owner can say yes to (a new website, a booking system, a service).
- **The action:** what the owner should do after looking (usually book a call or message on WhatsApp).
- **The slug:** lowercase with hyphens, from the business name, e.g. `delgado-framing`. Check `public/<slug>/` doesn't already exist.

Read the business's own site before writing anything. Every fact on the page (services, city, hours, phone, years in business) must come from there, because one wrong detail makes the owner stop trusting the whole page.

## 2. Build the page

Create `public/<slug>/index.html` as one self-contained file: inline CSS and JS, with any images saved in the same folder. Design each page for that business's world rather than reusing a template look. If a design skill is available (frontend-design), follow it.

Every preview page needs:

- `<meta name="viewport" content="width=device-width, initial-scale=1">`
- `<meta name="robots" content="noindex, nofollow">`: owners shouldn't find a page about them on Google that they never asked for.
- A `<title>`, `og:title` and `og:description`, so the link looks right when pasted into WhatsApp, email or LinkedIn.
- A small visible line saying it's a preview, e.g. "Preview made by Abdul Qudoos for Delgado Framing. Not their live site." A demo that copies a real business's name could otherwise be mistaken for the official site.
- A `CONFIG` block at the top of the script for contact details (see defaults below), so they can be changed in one place.

Leave out:

- Fake reviews, testimonials, ratings, client logos or customer counts. They break trust, and fake reviews are illegal in the US under the FTC's 2024 rule. If something must be sample content, label it as sample once.
- Their logo or photos copied from their site, unless the user says it's fine. Use a text wordmark, illustration or clearly marked placeholders instead.
- Any link to another preview, or any page that lists previews. Each owner should only ever see their own link.

## 3. Contact defaults

Use these unless the user gives others:

- Booking: `https://cal.com/abdul-qudoos-z2g9tg`
- WhatsApp: `+92 316 1980294` → `https://wa.me/923161980294?text=<prefilled message naming this page>`
- Website: `https://abdul-qudoos.com`
- Name: Abdul Qudoos

Add a business email only if the user provides one. Never invent contact details.

## 4. Notes

Copy `outreach/_template/notes.md` to `outreach/<slug>/notes.md` and fill in the link, offer, status and why this business. Put phone numbers, emails and call notes in `outreach/<slug>/private/`, which git ignores. The repo may be public, so anything in `notes.md` should be fine for anyone to read.

If the user wants a message drafted, write it in `notes.md` in Abdul's style (`C:\Users\qkhan\OneDrive\Desktop\abdul-writing-style-prompt.md`). Never send anything. The user sends it, or approves each message first.

## 5. Check before shipping

Open the file in the browser and check:

- At 375px wide: no sideways scrolling, buttons at least 44px tall, text readable.
- At desktop width: the first screen looks finished, with no big empty areas.
- Every link and button goes somewhere real. The booking button opens the booking link.
- No console errors.

## 6. Ship it

Commit with a message like `Add <slug> preview`. Pushing to `main` publishes the link within about a minute, so push only when the user says the page is ready. Then give them the link: `https://<domain>/<slug>`.

To take a page down: delete `public/<slug>/`, set the notes status to "taken down", commit and push. The link then shows the site's 404 page.
