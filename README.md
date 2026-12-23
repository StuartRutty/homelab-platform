# Homelab Platform: a three-host hybrid Linux/Windows platform with verified backups, a written threat model, and an agent gateway

I'm a systems and infrastructure engineer. This repo documents the hybrid
Linux/Windows platform I run at home — not as a hobby tour, but as an
operations case study: how it's built, monitored, backed up, audited for
exposure, and extended for AI agent clients without weakening any of that.

Sanitized public version: patterns, decisions, and verified numbers.
Hostnames, addresses, credentials, and personal-data details are omitted by
design.

## The platform at a glance

| | |
|---|---|
| Hosts | 3 server hosts — an ops host (low-power mini PC, 16 GB, Windows), a media host (Ryzen 7, 32 GB, mid-range GPU, Windows), and an Ubuntu infrastructure node (Dell OptiPlex, i7-8700, 8 GB) — administered from an Ubuntu Linux desktop |
| Running containers | 60+ across the three server hosts via Docker Compose |
| Ingress & DNS | **One** Caddy reverse proxy with Let's Encrypt TLS (ACME DNS-01) and internal Pi-hole/Unbound DNS; **zero inbound ports** on the router; database containers publish no host ports |
| Public edge & access | Cloudflare Tunnel with Cloudflare Zero Trust access policies on sensitive services; the same URLs work on and off the LAN with real certificates in both directions |
| Monitoring & security | Uptime Kuma with ntfy alerts, Beszel host metrics, CrowdSec at the public reverse proxy, and weekly exposure and security sweeps |
| Backups | Nightly encrypted restic snapshots from all three server hosts into one central, append-only repo; retention 7 daily / 4 weekly / 6 monthly |
| Restore assurance | A restore drill that runs **itself monthly**: integrity check plus an actual restore of live data, verified, then cleaned up, paired with a coverage audit mapping every named volume in use to a snapshot |
| Unattended assurance | A weekly container vulnerability scan, a weekly fleet patch/CVE sweep, a weekly automated audit of public exposure against the proxy config, and a monthly scheduler-hygiene sweep |
| Documentation | Markdown docs and an operations runbook, git-versioned; the deployment pattern is a template, not folklore |

![The platform shape](docs/platform-shape.svg)

## Operating posture

- **The public surface is deliberately small.** A weekly exposure audit
  compares public DNS against the proxy config; when it flagged a
  divergence, the resolution was to retire most per-service public
  names outright and move day-to-day access onto the private overlay
  network. What remains public is a short, explicit list — the audit
  catches drift, a human decides whether it's the design.
- **The document archive is LAN-only by design**, with no public name
  at all: local embeddings for search and on-prem AI for triage
  suggestions, so personal documents never leave the house for
  indexing.
- **The agent gateway grows by reviewed routes, not by access.** New
  capability arrives as narrow allowlist additions (for example,
  media-file deletes for library maintenance, numeric IDs only) chosen
  over blanket shell access, and the refusal list grows alongside:
  least privilege is a list you maintain, not a posture.
- **Three-host hybrid Linux/Windows split.** The ops and media hosts run
  Docker Compose on Windows while the third server host (Dell OptiPlex on
  Ubuntu) runs headless Linux infrastructure, monitoring, DNS, and utility
  workloads — leaving the media host's GPU free for interactive jobs.

## Start with the interesting parts

- **[Incident: VPN egress outage](docs/incident-vpn-outage.md)** — a
  post-mortem: a provider's regional server pool died, a health-check
  sidecar turned it into a restart flap, and the fix taught a lasting lesson
  about editing YAML with the wrong tool.
- **[Backup & disaster recovery](docs/backup-and-dr.md)** — the strongest
  story here. Everyone has backups; this one proves them monthly, on a
  schedule, and the coverage audit has a quarantine-then-delete discipline
  behind it.
- **[Security review](docs/security-review.md)** — a written threat model, an
  exposure audit that probed every public hostname through the real edge and
  classified what it found, and the remediation trail: plaintext secrets
  scrubbed from stale copies, an abandoned public endpoint retired with its
  keys rotated, and an intrusion-prevention layer that had to be redesigned
  around how a tunnel hides client IPs.
- **[Architecture](docs/architecture.md)** — the shape: tunnel → single
  reverse proxy → containers, split-horizon DNS, and the constraint that
  shaped all of it (no cross-host container networking, so nothing publishes
  dozens of LAN ports).
- **[Deployment pattern](docs/deployment-pattern.md)** — the nine-step
  template every new service follows, including the DNS failure that bit
  twice (a wildcard record that answers A queries while returning NXDOMAIN
  for everything else, which per RFC 8020 poisons the whole name — on mobile
  clients only, naturally) and the sync check that now gates every deploy.
- **[The agent gateway](docs/agent-gateway.md)** — how an external AI
  assistant got useful access to this lab with exactly one credential,
  per-service credentials it never sees, allowlisted routes — and two routes
  deliberately narrowed or refused because the upstream semantics were
  unsafe to expose.
- **[The scripts](scripts/README.md)** — the automation behind the claims
  above: the monthly restore drill, the weekly vulnerability scan and
  exposure audit, the patch sweep collector, and the read-only prompt that
  audits the scheduler itself. Real code, fix history in the comments,
  scrubbed for publication.

## Design principles that recur

1. **One ingress pattern.** Every service sits behind the same proxy, on a
   private container network, publishing no ports of its own. New services
   are a folder, a proxy block, a DNS line, and a backup entry — the pattern
   doc is the whole onboarding.
2. **The edge is outbound-only.** Nothing listens on the router. Public
   reachability is a per-service decision made in the tunnel config, never
   an accident of a published port.
3. **Backups are a claim you verify.** Snapshot counts are trivia; the
   monthly automated restore — with content-level integrity checks — is the
   evidence.
4. **Audit through the real surface.** The exposure review probed hostnames
   through the public edge itself, because what a config file says and what
   the internet sees are different documents.
5. **Agents get least privilege by construction.** One credential,
   server-side injection of the real ones, per-route permissions — and the
   willingness to refuse a route entirely when the upstream app can't be
   exposed safely.
6. **Write it down or it didn't happen.** Threat model, deployment pattern,
   incident post-mortems, per-host inventory — all versioned, and updated
   as part of the work rather than after it.

---

*Stuart Rutty — Systems & Infrastructure Engineer, NYC.
[LinkedIn](https://www.linkedin.com/in/stuartrutty/)*
