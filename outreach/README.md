# Outreach notes

One folder per business or campaign, named with the same slug as its page in `public/`.

```
outreach/
├── _template/notes.md      copy this for each new business
├── clear-to-pay/notes.md   my own Clear to Pay service
└── <slug>/
    ├── notes.md            link, offer, status, message draft, log (committed)
    └── private/            phone numbers, emails, call notes (never committed)
```

Nothing in `outreach/` is deployed. Only `public/` goes live on Vercel.

If this GitHub repo is public, anything in `notes.md` is public too. Keep real names, emails and phone numbers in `private/`.
