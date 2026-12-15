# ☁️ Cloudflare Edge Security Showcase

![Cloudflare](https://img.shields.io/badge/-Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![GCP](https://img.shields.io/badge/-GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/-GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/-Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

A small public website comparing two real-world deployment patterns: hosting static assets directly on **Cloudflare**, or running a private **Google Cloud** origin behind **Cloudflare Tunnel**. The app stays intentionally minimal so the repo stays focused on DNS, TLS, WAF, DDoS protection, origin isolation, cost, and reproducible Terraform.

> *The website is deliberately simple. The threat model has enough hobbies already.*

---

## Two Tracks, One Sensible Cloud Bill

| Track | Best For | Hosting & Tooling | Why |
| :--- | :--- | :--- | :--- |
| **Option A — Workers Static Assets** *(recommended always-on site)* | Portfolio, résumé, docs, or brochure site | Cloudflare edge + Wrangler; Terraform for DNS/WAF/TLS | Free static requests/storage, zero servers to patch, and no origin IP to expose. *Sometimes the best server is the one that doesn't need a 02:00 patch window.* |
| **Option B — GCP VM + Cloudflare Tunnel** *(implemented Terraform lab)* | Cloud/security portfolio demos, private-origin labs, or future containers | Private GCP VM + Nginx + `cloudflared` via Terraform | Demonstrates VPCs, deny-all ingress, Cloud NAT, VM hardening, outbound-only tunnels, and IaC lifecycle. Deploy on demand, destroy when done. |

In both tracks, **Namecheap** remains the registrar (pointed to [Cloudflare nameservers](https://www.namecheap.com/support/knowledgebase/article.aspx/9607/2210/how-to-set-up-dns-records-for-your-domain-in-a-cloudflare-account/)) while Cloudflare provides authoritative DNS and edge security.  
See [docs/deployment-options.md](docs/deployment-options.md) for detailed scenarios, trade-offs, and the responsibility matrix.

---

## Architecture

### Option A — Cloudflare-hosted static site

```mermaid
flowchart LR
    V[Visitor] -->|HTTPS| E[Cloudflare edge]
    E -->|TLS, WAF, DDoS| A[Workers Static Assets]
    G[GitHub repository] -->|reviewed deployment| A

    R[Namecheap registrar] -. delegates nameservers .-> E
    TF[Terraform] -. manages DNS and security settings .-> E
```

- Cloudflare is both edge and origin: free unlimited static requests, no VM/NAT/origin cert/Tunnel token to manage.

### Option B — GCP origin through Cloudflare Tunnel

```mermaid
flowchart LR
    V[Visitor] -->|HTTPS| E[Cloudflare edge]
    E -->|CDN, WAF, DDoS| T[Cloudflare Tunnel]
    T -->|outbound-only encrypted connection| N[Nginx on GCP VM]
    N --> S[Static site files]

    R[Namecheap registrar] -. delegates nameservers .-> E
    TF[Terraform] -. manages .-> E
    TF -. manages .-> T
    TF -. manages .-> N
```

- **Secure default:** Private VM + Cloud NAT (small hourly/data charge — see [Cloud NAT pricing](https://cloud.google.com/nat/pricing)).
- **Lower-cost lab mode:** Set `enable_cloud_nat = false` and `assign_external_ip = true` — GCP still enforces an explicit deny-all ingress rule, the IP is never published in DNS, and visitor traffic stays on Tunnel. *(An `e2-micro` qualifies for [GCP Free Tier](https://docs.cloud.google.com/free/docs/free-cloud-features) in eligible US regions, though supporting resources may still incur small charges.)*

---

## Cloudflare Free Plan Security Controls

| Control | How it's used here | Key boundary |
| :--- | :--- | :--- |
| **Browser TLS** | Universal SSL auto-issues and renews edge certs | DNS records must stay proxied |
| **DDoS** | Automatic, unmetered L3–L7 protection | Advanced tuning requires paid tiers |
| **WAF** | Free Managed Ruleset + custom rule blocking non-read HTTP methods | Update custom rule before adding forms or APIs |
| **CDN** | Static assets cached at Cloudflare | HTML revalidates so updates appear quickly |
| **Origin isolation** | No origin (Option A) or private GCP VM + Tunnel (Option B) | Option B stores a sensitive Tunnel token in Terraform state |
| **DNS hygiene** | DNS records depend on the Tunnel so Terraform deletes them first | Cloudflare Security Insights flags dangling records as a backstop |
| **DNSSEC** | Optional Terraform toggle (`enable_dnssec = true`) | Not active until you publish the DS record at your registrar |

<details>
<summary><strong>Official Cloudflare references &amp; optional paid upgrades</strong></summary>

**References:** [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) · [Static asset billing](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/) · [Universal SSL](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/) · [DDoS protection](https://developers.cloudflare.com/ddos-protection/) · [Free WAF rules](https://developers.cloudflare.com/waf/get-started/) · [Security Insights](https://developers.cloudflare.com/security/security-insights/)

**Optional paid add-ons** *(verify current plan entitlements before enabling)*:
- **Cloudflare Pro** — broader managed WAF ruleset and extra bot controls
- **Argo Smart Routing** — lower latency for dynamic origin traffic
- **Cache Reserve** — persistent cache storage with fewer origin fetches
- **Load Balancing** — failover across a second Tunnel connector/VM
- **Advanced Certificate Manager** — custom hostname coverage beyond Universal SSL

</details>

---

## Repository Layout

| Path | Purpose |
| :--- | :--- |
| [`site/`](site) | Static site (`index.html`, `styles.css`, `script.js`), `nginx.conf`, and `Dockerfile` (digest-pinned base image) |
| [`infra/terraform/`](infra/terraform) | GCP VPC/NAT/VM + Cloudflare Tunnel, DNS, WAF, and zone settings (`terraform.tfvars.example` included) |
| [`docs/deployment-options.md`](docs/deployment-options.md) | Full Option A vs. Option B comparison, scenarios, and responsibility matrix |
| [`.github/`](.github) | SHA-pinned validation workflow (`validate.yml`) and Dependabot config |
| [`SECURITY.md`](SECURITY.md) | Threat model, security invariants, secret-handling rules, and vulnerability reporting |
| [`.gitignore`](.gitignore) | Blocks Terraform state/plans, `.tfvars`, env files, and cloud credentials — *Git cannot leak what Git never receives.* |

---

## Bootstrap & Deploy the GCP Lab (Option B)

### 1. Accounts & domain *(manual ownership steps)*
1. Create a GCP project with billing enabled.
2. Register a domain (e.g., Namecheap) and add it to Cloudflare on the Free plan.
3. At your registrar, switch to **CustomDNS** with Cloudflare's two nameservers *(recreate any existing mail/verification records in Cloudflare first)*.
4. Wait until Cloudflare reports the zone as **Active**.

### 2. Least-privilege credentials

Create a Cloudflare API token scoped strictly to your target account & zone:
- `Account: Cloudflare Tunnel: Edit`
- `Zone: DNS: Edit`
- `Zone: Zone Settings: Edit`
- `Zone: DNSSEC: Edit` *(only if `enable_dnssec = true`)*

Authenticate locally without placing secrets in `.tfvars`:

```sh
# GCP (Application Default Credentials)
gcloud auth application-default login
gcloud config set project YOUR_GCP_PROJECT_ID

# Cloudflare token (Bash)
export CLOUDFLARE_API_TOKEN='replace-me'
```

```powershell
# Cloudflare token (PowerShell)
$env:CLOUDFLARE_API_TOKEN = 'replace-me'
```

> **Security guardrails:** Never commit secrets, `.tfvars`, state, or plan files (use GitHub **Environment secrets** and **OIDC** for CI/CD). All GitHub Actions are pinned to full 40-char commit SHAs and container images to `sha256` digests. If a secret leaks, revoke/rotate it *before* cleaning Git history. Full rules in [SECURITY.md](SECURITY.md).

### 3. Configure & apply Terraform

```sh
cp infra/terraform/terraform.tfvars.example infra/terraform/terraform.tfvars
# Fill in your GCP project, Cloudflare account/zone IDs, and domain

terraform -chdir=infra/terraform init
terraform -chdir=infra/terraform fmt -check -recursive
terraform -chdir=infra/terraform validate
terraform -chdir=infra/terraform plan -out=tfplan
terraform -chdir=infra/terraform apply tfplan
```

- Editing files in `site/` updates the VM startup script and intentionally replaces the small demo VM so running content stays synced with Git.
- Terraform state stores the sensitive Tunnel token — use an encrypted, access-controlled remote backend before treating this as production.

### 4. Verify

```sh
curl -I https://YOUR_DOMAIN
curl -I http://YOUR_DOMAIN
```

- [ ] `HTTPS` returns `200` with security headers; `HTTP` redirects to `HTTPS` at Cloudflare.
- [ ] `dig YOUR_DOMAIN` returns Cloudflare anycast IPs (never an origin IP).
- [ ] GCP shows zero inbound allow rules for the VM, and the Tunnel reports **Healthy**.
- [ ] `curl -X POST -I https://YOUR_DOMAIN` is blocked by the custom WAF rule (when enabled).

### 5. Safe teardown

```sh
terraform -chdir=infra/terraform plan -destroy
terraform -chdir=infra/terraform destroy
```

Terraform removes proxied DNS records before deleting the Tunnel. Confirm no dangling records remain in **Cloudflare Security Insights**, and remove the DS record at your registrar before disabling DNSSEC.
