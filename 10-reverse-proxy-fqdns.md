## Reverse Proxy: Friendly Internal Hostnames

### Goal
Replace IP:port addressing (`192.168.1.38:9000`) with friendly hostnames (`portainer.framboise`) for every internally-used service, without making anything newly reachable from the public internet.

---

### Architecture

- **Pi-hole local DNS records** map each `*.framboise` hostname to framboise's own LAN IP (`192.168.1.38`), not a Tailscale IP. This was a deliberate choice: a Tailscale IP is only reachable by devices actually running the Tailscale client, which would have broken access for any plain LAN device (phones, TVs, other household members) not on the tailnet. Remote/away access was already solved separately via Tailscale MagicDNS (`http://framboise:<port>`), this project was about killing port numbers for local use, not building a new remote-access path.
- **NPM Proxy Hosts**: one per hostname, each forwarding to the service's real LAN IP:port.
- **NPM Access List ("LAN + Tailscale Only")** applied to every proxy host created here: allows `192.168.1.0/24` (LAN) and `100.64.0.0/10` (Tailscale CGNAT range), denies everything else. This is the control that actually keeps these internal; the public port-forward routes by Host header regardless of hostname, so the access list (not just "nobody publicized the name") is what makes these non-public.
- **Plain HTTP, no TLS cert (first pass only).** `.framboise` isn't a real public domain, so the usual HTTP-01 cert method doesn't apply, and NPM's DNS-01 DuckDNS integration has open reliability issues upstream. Skipped for this first pass. Later replaced by real HTTPS on a domain I own, see Part 2 below.

---

### Discovery: half of this already existed, unused

Before building anything, found that Pi-hole already had local DNS records for 5 of these hostnames, dating back months, sitting completely unused; the NPM side had never been built, so visiting any of them just landed on NPM's default page. An earlier, undocumented attempt at this same project had apparently been half-started and abandoned. Finished it rather than redoing it from scratch.

---

### Hostname → Port Mapping

All forward to `192.168.1.38`:

| Hostname | Service | Port |
|---|---|---|
| pihole.framboise | Pi-hole | 8080 |
| portainer.framboise | Portainer | 9000 |
| stats.framboise | Glances | 61208 |
| dash.framboise | Homepage | 85 |
| ha.framboise | Home Assistant | 8123 |
| npm.framboise | Nginx Proxy Manager (its own UI) | 81 |
| kuma.framboise | Uptime Kuma | 3001 |
| duplicati.framboise | Duplicati | 8200 |
| media-tools.framboise | Media tooling | 9696 |

*These were the original names. They have since been replaced by names under a real domain, see Part 2.*

### Deliberately not given a friendly name
- **UniFi/UDR7**: a separate device with its own IP and certificate; folding it into framboise's naming scheme would be a conceptual mismatch.
- **Tailscale**: the dashboard tile just links to Tailscale's own cloud admin console; nothing self-hosted to proxy.
- **A media service**: already intentionally public via a separate dynamic-DNS name; adding an internal-only name too would be low-value, not harmful if ever wanted later.

---

### Gotcha: Homepage rejected its own new hostname

`dash.framboise` returned HTTP 400 "Host validation failed" the moment its NPM proxy host went live. Homepage (Next.js-based) checks incoming requests against a `HOMEPAGE_ALLOWED_HOSTS` environment-variable allow-list as a CSRF protection, and that list only had the old port-based host strings. Fixed by adding `dash.framboise` to the list, but env var changes require a full container recreate to take effect, not a live config reload, which cost an extra round-trip before the fix actually applied.

**How to apply if this happens again**: any other Next.js-based service added to this reverse proxy should be checked for the same kind of host-header allow-list before assuming a 400 means a proxy misconfiguration.

### Gotcha: a `sed` substring collision while fixing dashboard tile links

Once `dash.framboise` resolved on its own, its dashboard *tiles* still linked to the old port-based URLs, fixing that meant a batch `sed` pass across `services.yaml` replacing each `framboise:<port>` with its new friendly name. One rule targeting `framboise:81` (NPM) silently partial-matched inside `framboise:8123` (Home Assistant), since `sed` does plain substring matching with no word boundary, producing a mangled `npm.framboise23` instead of leaving Home Assistant's link alone. Caught only by eyeballing the full `grep href:` output after the edit, not automatically.

**How to apply**: when chaining several numeric-port `sed` replacements where one port is a prefix of another (`81` vs. `8123`, `80` vs. `8080`), either order the replacements longest-pattern-first or anchor the match (trailing `/` or line-end) instead of trusting the replacements to be independent.

### Gotcha: `sed -i` failed with "Permission denied" despite a writable file

The YAML file itself was owned by the regular user, but the *containing directory* was root-owned, and `sed -i` creates its replacement via a temp file in that same directory before renaming it into place, which fails even though the target file is directly writable. Worked around by redirecting to `/tmp` first, then overwriting the real file via shell redirection rather than letting any tool create-and-rename inside that directory.

---

### NPM API automation pattern (reusable)

Rather than clicking through NPM's UI for 9 near-identical proxy hosts, scripted it against NPM's own API: credentials pulled via grepping the two exact environment-variable names needed (never a broad `docker inspect`/env dump; a past incident had already shown how easily that over-exposes unrelated secrets), then `POST /api/tokens` with `{identity, secret}` to get a short-lived JWT, used as a bearer token for the subsequent `/api/nginx/proxy-hosts` calls.

---

## Lessons Learned

- **Half-finished infrastructure is easy to miss without checking state first.** The unused Pi-hole DNS records sitting there for months were a reminder to check what already exists before assuming a project is starting from zero.
- **"Internal-only" is enforced by the access list, not by obscurity.** The same public port-forward sits in front of every proxy host regardless of hostname; the IP-range access list is the actual control.
- **An environment-variable change and a live config change are not interchangeable**: some fixes need a full recreate, others hot-reload, and assuming the faster one applies to both costs a confusing extra debugging pass.
- **Plain-text substring tools like `sed` need explicit boundaries once two values share a prefix.** A quiet partial match is worse than an outright failure, since nothing flags it; only a manual diff caught it here.

---

## Part 2: Real HTTPS With a Wildcard Certificate

### Goal
Get a trusted certificate on every internal name, so there are no browser warnings and no "not secure" labels, while keeping everything LAN and Tailscale only. The first pass used plain HTTP because `.framboise` is not a real domain. Owning a real domain with DNS hosted at Cloudflare removed that blocker.

### How it works
- **DNS-01 challenge through Cloudflare**, requested from Nginx Proxy Manager. This validates by creating a temporary DNS record, so no inbound port needs to be open, it works for names that only exist internally, and it is the only challenge type that allows a wildcard.
- **One wildcard certificate** (`*.example.com`) covers every internal service. NPM renews it automatically about 30 days before expiry.
- **A narrowly scoped API token.** The Cloudflare token can edit DNS records for that one zone and nothing else (Zone DNS Edit and Zone Read, limited to the single domain, no account-level permissions). If it ever leaked, the worst case is DNS tampering on one domain, not control of the whole account. It lives in a password manager and was entered into NPM by hand, never pasted into scripts or chats.
- **Same internal-only controls as before.** Each new proxy host reuses the LAN and Tailscale access list, with Force SSL and HTTP/2 on. Pi-hole local DNS maps each new name to the Pi's LAN IP.

### Decision: wildcard on the main domain, or a dedicated subdomain?
The cautious option was a certificate for a lab-only subdomain (`*.lab.example.com`), so a wildcard could never overlap anything public. I weighed it against putting the wildcard on the main domain and chose the main domain, because nothing public lives on it. The real tradeoffs:
- A wildcard certificate and its private key can impersonate any name under the domain, so the key has to be protected like a password.
- Certificate transparency logs publish that a wildcard exists but not which hostnames sit under it, which is actually better for privacy than one certificate per service.
- If a public service ever moves onto that domain, the separation argument comes back and the subdomain approach is worth revisiting.

### Rollout
1. Created the new proxy hosts alongside the old `.framboise` ones, scripted through the NPM API as before, so nothing broke while testing.
2. Added a Pi-hole local DNS record for each new name and updated the dashboard tile links.
3. Confirmed every name loaded with a valid certificate and working websockets.
4. After a few days of normal use, deleted the old hosts and DNS records.

### Gotchas
- **Homepage rejected the new name again**, same `HOMEPAGE_ALLOWED_HOSTS` allow-list as in Part 1. Adding the new hostname and recreating the container fixed it. Having this written down turned a mystery into a two-minute fix.
- **Pi-hole's web UI returned 404 at the root of its new name.** Pi-hole serves under `/admin/`, so the proxy host needed a redirect from `/` to `/admin/` in its advanced config.
- **Pi-hole local DNS lags a few seconds after a change.** The first lookups right after a reload returned nothing, and rechecking a moment later was fine.
- **The DuckDNS certificate for the two public names is flakier than the Cloudflare one.** It covers a wildcard plus the bare name, which both need a TXT record at the same DNS name, and DuckDNS holds only one value there at a time. A manual renewal test failed with "Incorrect TXT record found" and then succeeded on the retry. Earlier renewals had worked, so it behaves like a race, not a broken setup. Testing the renewal weeks before the deadline made it a non-event.
- **A dynamic DNS updater container ran for days with its token commented out** and nothing visibly broke, because the public IP hadn't changed yet. It would only have failed the next time the ISP changed the address. Found by reading logs during a review, not by an alarm.

### Hardening and monitoring
- **NPM's default site is set to "No Response (444)."** Requests for a hostname NPM doesn't know, including anyone hitting the IP directly, now get no answer instead of a welcome page. Tested from the Pi: the bare IP and an invented hostname return nothing, while every real name still responds.
- **A daily check script** reads the expiry date of both certificates and sends a push notification if either has less than 21 days left. A silent failed renewal is the kind of problem nobody notices until the day it expires.

### Lessons Learned
- **Test a renewal before it matters.** Automatic renewal that has never been tested is a hope, not a control.
- **A tightly scoped API token turns a scary question into a small one.** Limiting it to DNS edits on one zone made "what if this leaks" a short answer.
- **Build the new alongside the old, then delete the old.** Running both for a few days meant any problem was a rollback of nothing.
- **Writing gotchas down pays off within weeks.** The Homepage host-validation error from Part 1 came back and cost minutes instead of an hour.
- **Quiet failures are the dangerous ones.** The dynamic DNS container and the flaky renewal both worked fine on the surface. Reading logs and testing on purpose is what found them.
