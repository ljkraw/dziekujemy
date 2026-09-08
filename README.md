# dziekujemy — GPT4Funds post-submit redirect page

Static page for the "Raport Finansowania" Tally form. Reads `branch`, `email`,
`nip` from the URL query string (appended by Tally's global redirect-on-completion
setting) and:

- `branch=report` → forwards to the Stripe Payment Link with `prefilled_email`
  and `client_reference_id` (NIP) appended.
- `branch=partner` / `branch=vip` → shows the matching short thank-you message.
- anything else → generic thank-you fallback.

## Deploy on Vercel

```bash
git init
git add .
git commit -m "Initial dziekujemy redirect page"
```

Push to a GitHub repo, then in Vercel: **New Project → Import** that repo.
No build step needed — it's a single static `index.html`, so leave the
Framework Preset as "Other" and the Build Command / Output Directory blank.
Vercel will serve `index.html` at the project's root URL automatically.

Once deployed, you'll get a URL like `https://gpt4funds-dziekujemy.vercel.app`
(or attach it to a subdomain like `dziekujemy.gpt4funds.com` under
Vercel → Project → Settings → Domains).

## Wire up in Tally

Point Tally's global **redirect on completion** URL at:

```
https://<your-vercel-url>/?branch={{branch}}&email={{email}}&nip={{nip}}
```

using Tally's field picker to insert the `branch`, `email`, and `nip` values —
`branch` should be the same calculated field used for the `oszczednosc` field.

## Before going live

- [ ] Confirm the Stripe link in `index.html` is correct and in live mode (not test mode)
- [ ] Test all three branches by hitting the URL manually with `?branch=report`,
      `?branch=partner`, `?branch=vip`
- [ ] Confirm HTTPS is active (Vercel does this by default)
