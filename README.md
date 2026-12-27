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

- `branch=bc` and `branch=a` → sales page (decision 11.12.2026): "Twoje dane są
  gotowe do analizy", two plans — Raport Finansowania 299 zł z VAT (featured,
  button to Stripe with `prefilled_email` and `client_reference_id` = NIP
  digits) and "Finansowanie pod klucz" od 1 900 zł netto na start, credited toward the success fee (GPT4F_CENNIK, 22.12.2026; anchor,
  tel: button, not Stripe) — then the sample report and the
  "Mówimy prawdę o pieniądzach" line. No mention of the free match. No
  auto-redirect. Segment A gets the same page; call priority is set by the
  ActiveCampaign tag, never promised on the page.
- `branch=d` → only ZUS/US arrears without a payment plan (decision 11.12.2026;
  firms younger than 1 year now go to BC). Honest page: no report sale, next
  step = układ ratalny, then fill the form again.

- `branch=free` → free-report test (GPT-222). Tally redirect:
  `?branch=free&segment={{segment}}&pm={{przychod_max}}&email=…&nip=…`.
  "Twój bezpłatny raport jest w drodze": spam / Oferty hint, three bullets about
  the report, contact. No price, no Stripe button (the paid report is offered
  only in the e-mail). The phone number and the call button show only when
  `Number(pm) > 500000` **and** `segment` is not `D` (case-insensitive);
  `pm` is Tally's `przychod_max` (0, 500000, 2000000, 4000000, 10000000,
  1000000000); a missing or invalid `pm` means no phone, WhatsApp only.
  Fires `Lead` with `content_category: "free"` (once per NIP/e-mail, `trackOnce`)
  and `Contact` (`tel` / `whatsapp`) on clicks, like the sales page. The current
  flow (Tally WJ5bjP → bc / a / d sales page → Stripe) is untouched and runs in
  parallel as the control version of the test.

Each fires `Lead` with `content_category` a / bc / d / free. v1 branches below stay
for the old form dWMzGK until it is switched off.

## Meta Pixel tracking

Pixel ID: `1591442812546453`. Base code (PageView) is loaded in `<head>` on
every branch. Events fired:

| Branch | Event | Params |
|---|---|---|
| `free` | `Lead` | `content_category: "free"` |
| `free` (click) | `Contact` | `content_category: "tel"` / `"whatsapp"` |
| `report` | `Lead` | `content_category: "report"` |
| `partner` | `Lead` | `content_category: "partner"` |
| `vip` | `Lead` | `content_category: "vip"` |
| `paid` | `Purchase` | `value: 243.09, currency: "PLN"` (netto; 299 zł brutto) |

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
