# t_security_headers — Cloudflare Transform Rule recipe (pages.sg1-labs.us)

nosniff already live via the HSTS panel's No-Sniff toggle.
Remaining: X-Frame-Options, Referrer-Policy, Content-Security-Policy.
GitHub Pages origin can't set headers — all three go in ONE Transform Rule.

## Site resource inventory (12/8, evidence for the CSP allowlist)
- 18 pages with <script>: ALL inline, first-party; no eval/document.write
- 0 external <script src>, 0 <iframe>, 0 external stylesheets
  (only relative product-pages.css)
- 1 external font: Google Fonts @import on previews/doggio-customs
- 1 fetch target: https://vibecheck.shipdrop.dev (stakeshot waitlist)
- 1 form post: https://go.sg1-labs.us/subscribe
→ CSP is safe to ENFORCE on day one (the audit's Report-Only caution targets
blind strict CSPs; this allowlist covers every observed subresource).

## Rule (Scot's dashboard hand)
Cloudflare → sg1-labs.us → Rules → Transform Rules → Modify Response Header
→ Create rule.
- Rule name: security-headers
- If: Hostname equals pages.sg1-labs.us
- Then, three actions, each "Set static":
  1. X-Frame-Options            SAMEORIGIN
  2. Referrer-Policy            strict-origin-when-cross-origin
  3. Content-Security-Policy    default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' data: https://fonts.gstatic.com; img-src 'self' data: https:; connect-src 'self' https://vibecheck.shipdrop.dev; form-action 'self' https://go.sg1-labs.us; frame-ancestors 'self'; base-uri 'self'; upgrade-insecure-requests
- Deploy.

## Rollback
Disable the rule — GitHub Pages responses (no headers) serve again instantly.

## Verify
    curl -sI https://pages.sg1-labs.us/ | grep -iE "content-security|x-frame|referrer"
Then click through every main page once (esp. stakeshot waitlist + doggio fonts).

## APPLIED 12/8 10:18 — verified, zero violations
Real-browser check (headless Chrome, console log) on stakeshot, doggio-customs
fonts page, hub, recallary, products, nook: 0 CSP violations after adding
https://static.cloudflareinsights.com (script-src) + https://cloudflareinsights.com
(connect-src) — Cloudflare auto-injects its Web Analytics beacon into proxied
pages; it never appears in repo HTML and was invisible to the static inventory.
