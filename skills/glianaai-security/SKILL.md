---
name: glianaai-security
description: "GlianaAI security / Drakmoat (drakmoat.com): load this whenever the user mentions Drakmoat, a deep scan, a security check or audit, a pentest or vulnerability scan, leaked secrets, or asks whether their site or app is secure, and before deploying an AI-built app. Covers code in the workspace (secrets, risky code, dependencies, server/Docker/CI/Terraform config, OpenAPI), outside-in checks of a live site, and the Drakmoat deep scan of a verified domain with step-by-step fixes for its stack."
license: MIT
---

# GlianaAI security (Drakmoat)

Three levels, cheapest first. Do the first two on your own initiative when the user is about to
ship; the third needs the user's yes because it costs more and sends traffic to their site.

Current prices, inputs and example bodies for every tool: `GET https://api.glianalabs.com/v1/tools`
(category `security`). Pay with `Authorization: Bearer $GLIANA_API_KEY` or a wallet (see the
`glianaai` skill). Each finding carries `fix`: the concrete change to make.

## 1. The code in this workspace (no domain needed)

`POST https://api.glianalabs.com/v1/tools/<name>` with the file contents in the body.

| Tool | Body | Finds |
|---|---|---|
| `secret-scan` | `{"text": "<file or diff>"}` | API keys, tokens and passwords left in text. Run before every commit you make. |
| `code-audit` | `{"code": "..."}` | Risky calls: eval, string-built SQL, shell from strings, disabled TLS checks, weak crypto |
| `ai-code-review` | `{"code": "..."}` | What pattern rules miss: missing authorization (IDOR), tainted flows, logic holes |
| `dependency-audit` | `{"manifest": "<package-lock.json or pinned requirements.txt>"}` | Dependencies with known vulnerabilities (OSV) |
| `supply-chain-review` | `{"manifest": "<package.json>", "lockfile": "<optional>"}` | Install scripts that reach the network, typosquatted names, floating versions |
| `config-review` | `{"config": "<nginx/apache conf>"}` | Server settings: old TLS, directory listing, version banners |
| `container-review` | `{"content": "<Dockerfile>"}` | Root user, `latest` tags, remote ADD |
| `cicd-review` | `{"workflow": "<GitHub Actions yaml>"}` | `pull_request_target`, broad permissions, secret exposure |
| `iac-review` | `{"config": "<Terraform>"}` | Open security groups, public buckets |
| `openapi-review` | `{"spec": "<openapi json/yaml>"}` | Unauthenticated admin paths, plain-HTTP servers |
| `security-fix` | `{"findings": <any tool result>, "artifact": "...", "artifact_type": "nginx.conf"}` | A prioritised fix plan, and a patched file when you pass one |

A clean result means these checks found nothing, not that the code is safe. Apply fixes in the
workspace, then re-run the same tool on the changed file.

## 2. A live site, from the outside (no verification needed)

| Tool | Body | Checks |
|---|---|---|
| `security-headers` | `{"url": "https://..."}` | CSP, HSTS, frame and content-type headers, graded |
| `web-exposure` | `{"url": "https://..."}` | Files left public by mistake (`.env`, `.git`, backups, debug pages) |
| `js-recon` | `{"url": "https://..."}` | Credential-shaped strings, source maps and staging hosts in the shipped JavaScript |
| `email-auth` | `{"domain": "example.com"}` | SPF, DKIM, DMARC: can someone send mail as this domain |

These read only what any visitor sees. Use them on the user's own site after a deploy.

## 3. Drakmoat deep scan of a domain the user owns

Detection only (GET/HEAD/OPTIONS), a few minutes, paid from the `gk_` balance and refunded if it
fails. Needs a GlianaAI key: deep scans run only on an account. With the `gliana-ai-mcp` server,
the same steps are the tools `security_verify_domain`, `security_deep_scan`,
`security_scan_result` and `security_fix_guide`.

1. **Prove ownership.** `POST /v1/security/verify {"domain": "example.com"}` returns a DNS TXT
   record and a file; either one works and covers every subdomain for 30 days. If this workspace
   deploys the site, you may add the file and deploy it, with the user's OK. Then
   `POST /v1/security/verify/check {"domain": "example.com"}` until `verified: true`.
2. **Ask first.** Show the user the price (`GET /v1/security/deep-scan` → `price_micro_usd`, 1 USD
   = 1,000,000) and the terms (`GET /v1/security/terms`). Continue only on their explicit yes.
   Never accept the terms on their behalf.
3. **Start.** `POST /v1/tools/deep-scan {"domain": "example.com", "accept_terms": true}`. The job id
   is in the `x-deep-job` response header; the body is a live event stream you may close (the scan
   carries on).
4. **Result.** `GET /v1/security/jobs/<job id>` answers 404 while it runs, then the result:
   `controls[]` (status, severity, findings with `fix`), `scanner_findings[]`, `stack`,
   `report_markdown`. Lead with the WORST severity, not the score: one critical finding outweighs
   a high percentage.
5. **Fix.** `POST /v1/security/fix-guide {"job_id": "<id>", "lang": "en"}` returns, per finding,
   where to change it, steps, a config snippet and how to check it worked, written for the
   detected stack. Pass `"platform"` (`wordpress`, `php`, `node`, `nextjs`, `python`, `builder`,
   `ai`) when detection is wrong. Apply the fixes in this workspace, deploy, and run a new deep scan
   to confirm.

All requests in this section use `Authorization: Bearer $GLIANA_API_KEY`.

## Rules

- Scan only what the user owns or is authorised to test. Section 3 enforces this with the
  ownership proof; sections 1 and 2 do not, so do not point them at other people's sites.
- If a secret was exposed, the fix includes rotating it, not only removing it.
- Do not paste found secrets back into the chat in full.
- Attack simulation (actually trying to break in) is not available to agents: it needs the owner's
  own written consent in the Drakmoat console, https://drakmoat.com/en/console.
