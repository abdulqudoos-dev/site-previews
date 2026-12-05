# site-previews

Pages I build for outreach: one link per business or offer, deployed on Vercel.

```
https://<domain>/                → abdul-qudoos.com for now (main site comes later)
https://<domain>/clear-to-pay    → Clear to Pay pre-sell page
https://<domain>/<slug>          → one page per business I reach out to
```

## Folder structure

```
site-previews/
├── public/                     everything in here goes live
│   ├── clear-to-pay/index.html
│   ├── <slug>/index.html       one folder per business, one self-contained page
│   ├── 404.html                shown for removed or mistyped links
│   └── robots.txt              keeps previews out of search engines
├── outreach/                   notes per business, never deployed
│   ├── _template/notes.md
│   └── <slug>/notes.md         (+ private/ for contact details, never committed)
├── .claude/skills/new-preview/ step-by-step for making the next page
├── vercel.json                 serves public/, clean URLs, noindex, root redirect
└── README.md
```

## Rules

- **One slug per business.** Lowercase with hyphens, like `delgado-framing`. The link is `/<slug>`.
- **No page links to another.** Each business only ever sees its own link. Nothing lists all previews.
- **Previews stay out of Google.** Every page has a noindex header from `vercel.json` and a `robots` meta tag.
- **Real facts only.** Business details come from their own site or public profile. No made-up reviews, logos or numbers.
- **Nothing goes out without a check.** Messages are drafted in `outreach/<slug>/notes.md` and sent only after review.
- **Taking a page down:** delete `public/<slug>/` and push. The link then shows the 404 page.

## Make a new page

Ask Claude Code in this folder to "make a new preview for <business>". It follows `.claude/skills/new-preview/SKILL.md`. Or follow those steps by hand.

## Deploy

1. Push to GitHub: `git push`.
2. First time only: on vercel.com, choose **Add New → Project**, import `abdulqudoos-dev/site-previews`, keep the default settings (the `vercel.json` here sets everything), and deploy.
3. After that, every push to `main` deploys automatically. A new page is live at `https://<project>.vercel.app/<slug>` about a minute after you push.

## Main site

The root (`/`) redirects to abdul-qudoos.com for now. When the main site is ready, add `public/index.html` and remove the redirect from `vercel.json`.
