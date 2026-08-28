# Deployment

ip-space.com is served by **Vercel** (project `whats-my-ip-address`, auto-deploying
from `main`). It is not served from Hostinger.

## The recurring "403 Forbidden"

The apex domain has **two conflicting A records**, so DNS round-robin sends each
visitor to one of two different servers:

| Record            | Value                                | Host      | Result             |
| ----------------- | ------------------------------------ | --------- | ------------------ |
| `ip-space.com` A  | `216.198.79.1`                       | Vercel    | 200 — working site |
| `ip-space.com` A  | `212.85.6.121`                       | Hostinger | **403 Forbidden**  |
| `ip-space.com` AAAA | `2a02:4780:13:2137:0:2444:9823:10`  | Hostinger | **403 Forbidden**  |

The Hostinger document root is empty — `https://ip-space.com/index.html` returns
Hostinger's stock "This Page Does Not Exist" page — so LiteSpeed has no index file
to serve and answers 403. Every IPv6 visitor goes to Hostinger and always sees the
403.

**This is not an Apache problem.** `public/.htaccess` has been rewritten three
times chasing this 403; none of it can help, because the requests that fail never
reach a server that has the site on it. Do not "fix" it there again.

## The fix (Hostinger hPanel → Domains → DNS Zone Editor)

DNS for ip-space.com is authoritative on Hostinger's nameservers
(`hermes.dns-parking.com`, `artemis.dns-parking.com`), so the change is made in
Hostinger's DNS editor even though the site itself lives on Vercel.

1. Delete the A record `@` → `212.85.6.121`.
2. Delete the AAAA record `@` → `2a02:4780:13:2137:0:2444:9823:10`.
3. Keep the A record `@` → `216.198.79.1` (Vercel).
4. Point `www` at the CNAME target shown in Vercel → Project Settings → Domains
   (normally `cname.vercel-dns.com`).

Allow for DNS TTL before re-testing, and check over IPv6 as well as IPv4.

## Hostinger leftovers

`public/.htaccess`, `serve.json`, and `ip-space-upload.zip` are from an earlier
attempt to host the static export on Hostinger manually. They are inert on Vercel
and can be removed once the DNS change is confirmed.
