# dziekujemy — GPT4Funds post-submit redirect page

Static page for the "Raport Finansowania" Tally form. Reads `branch`, `email`,
`nip` from the URL query string (appended by Tally's global redirect-on-completion
setting) and:

- `branch=report` → forwards to the Stripe Payment Link with `prefilled_email`
  and `client_reference_id` (NIP, digits only) appended, after a 600ms delay
  (to let the Meta Pixel `Lead` event fire) with a manual fallback button in
  case the redirect is slow or blocked.
- `branch=partner` / `branch=vip` → shows the matching short thank-you message.
- `branch=paid` → shown after a successful Stripe payment (set as the Stripe
  Payment Link's success URL). Fires the Meta Pixel `Purchase` event and
  renders the paid confirmation, restating the guarantee.
- anything else → generic thank-you fallback.

### v2 (Tally WJ5bjP, from Dec 2026)

Tally redirect on completion: `?branch=<segment>&email=<email>&nip=<nip>`, where
`segment` is the calculated field (A / BC / D). The form's own thank-you pages
are bypassed.

- `branch=bc` → paywall: price, what's in the report, button to Stripe with
  `prefilled_email` and `client_reference_id` = NIP digits. No auto-redirect.
- `branch=a` → "oddzwonimy w ciągu 24 godzin".
- `branch=d` → "zestawienie w ciągu 2 dni roboczych".

Each fires `Lead` with `content_category` a / bc / d. v1 branches below stay
for the old form dWMzGK until it is switched off.

## Meta Pixel tracking

Pixel ID: `1591442812546453`. Base code (PageView) is loaded in `<head>` on
every branch. Events fired:

| Branch | Event | Params |
|---|---|---|
| `report` | `Lead` | `content_category: "report"` |
| `partner` | `Lead` | `content_category: "partner"` |
| `vip` | `Lead` | `content_category: "vip"` |
| `paid` | `Purchase` | `value: 299.00, currency: "PLN"` (netto) |

`paid` never also fires `Lead` — it's handled as its own branch before the
`Lead` logic runs. The Meta dataset currently has restricted data-sharing
applied, so `content_category` may be stripped server-side; it's sent anyway
in case the category review clears later.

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
- [ ] Test all branches by hitting the URL manually with `?branch=report`,
      `?branch=partner`, `?branch=vip`, `?branch=paid`
- [ ] Confirm HTTPS is active (Vercel does this by default)
- [ ] Set the Stripe Payment Link's success URL to
      `https://dziekujemy.gpt4funds.com/?branch=paid`
- [ ] Verify `Lead` and `Purchase` appear in Meta Events Manager →
      Testowanie zdarzeń
- [ ] Verify `gpt4funds.com` as a domain in Meta Business Manager
