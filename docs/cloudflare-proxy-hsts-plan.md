# Cloudflare proxy flip + HSTS — pages.sg1-labs.us

## Current state (measured 12/8 09:52)
- HTTPS serving: PASS — GitHub Pages, Let's Encrypt cert valid to Feb 17 2027
- HTTP→HTTPS redirect: PASS — http://pages.sg1-labs.us/ → 301 → https
- HSTS header: MISSING — `Strict-Transport-Security` absent from every response
  (GitHub Pages does not allow custom response headers — this is a platform
  ceiling, not a config mistake)

## Why Cloudflare is the fix
`sg1-labs.us` DNS already lives on Cloudflare (kipp/lana nameservers).
`pages.sg1-labs.us` is currently **DNS-only** (grey cloud), pointing straight
at GitHub Pages. Flipping it to **proxied** (orange cloud) puts Cloudflare in
front, where headers are settable.

## The flip (Scot's hand, ~2 min)
1. Cloudflare dashboard → `sg1-labs.us` zone → DNS
2. Find the `pages` record → toggle **Proxy status** to "Proxied"
3. SSL/TLS → Edge Certificates → **Enable HSTS**:
   - Max age: 31536000 (12 months)
   - includeSubDomains: ON
   - Preload: OFF (leave off until the whole zone is confirmed https)
4. SSL/TLS mode must be **Full (strict)** — GitHub Pages serves a valid cert

## After the flip, also becomes possible (same flip, two audit findings)
- Real HTTP 301 redirects for `/x/index.html` → `/x/` variants
  (c_duplicate_titles escape hatch — needs a Transform Rule or Bulk Redirect)
- Cache + TLS termination at the edge

## Rollback
Flip Proxy back to DNS-only — GitHub Pages serves directly again, zero
downtime risk beyond the one-minute TTL window.

## Verification after flip
    curl -sI https://pages.sg1-labs.us/ | grep -i strict-transport
    # expect: Strict-Transport-Security: max-age=31536000; includeSubDomains
    curl -sI http://pages.sg1-labs.us/ | grep -iE "301|location"

## APPLIED 12/8 10:00 — verified live
- Proxy flip: DONE (cf-ray IAD/EWR, server: cloudflare)
- HSTS: ON, max-age=31536000 — verified from 3 edge PoPs
- No-Sniff: ON (x-content-type-options: nosniff verified)
- includeSubDomains: OFF — www.sg1-labs.us is 526 (origin cert invalid) and
  api.sg1-labs.us has no TLS; flip ON after www cert fix
- Preload: OFF
- http→https 301 still passing through CF

## www 526 FIXED 12/8 10:06
Root cause: nginx sg1-labs.us server block lacked www.sg1-labs.us in server_name,
so SNI www fell through to the default vhost (expired ownruntime.com cert,
2026-10-04). Cert itself already covered www (valid to 2027-01-22).
Fix: one-line server_name edit in /etc/nginx/sites-enabled/wordpress-ssl +
reload. www now 301s to apex, end-to-end 200. api.sg1-labs.us has no DNS
record (non-issue). includeSubDomains flip now unblocked — Scot's hand.

## includeSubDomains ON 12/8 10:07 — final
Header now: Strict-Transport-Security: max-age=31536000; includeSubDomains
(verified via DFW edge). t_https fully closed at audit spec. Preload stays OFF.
