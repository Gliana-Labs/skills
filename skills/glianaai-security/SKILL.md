---
name: glianaai-security
description: "GlianaAI security / Drakmoat (drakmoat.com): load this whenever the user mentions Drakmoat, a deep scan, a security check or audit, a pentest or vulnerability scan, leaked secrets, or asks whether their site or app is secure, wants their site watched, asks whether an MCP server, repository or smart contract is safe, and before deploying an AI-built app. Covers code in the workspace (secrets, risky code, dependencies, server/Docker/CI/Terraform config, OpenAPI, Solidity, Anchor, mobile apps), outside-in and active checks of a live site, the Drakmoat deep scan of a verified domain with step-by-step fixes for its stack, and Drakmoat Watch (a daily check)."
license: MIT
---

# GlianaAI security (Drakmoat)

Cheapest first. Do sections 1 and 2 on your own initiative when the user is about to ship.
Sections 3 to 5 send traffic to the user's site, cost more or keep charging, so they need the
user's yes and a verified domain.

Current prices, inputs and example bodies for every tool: `GET https://api.glianalabs.com/v1/tools`
(category `security`). Pay with `Authorization: Bearer $GLIANA_API_KEY` or a wallet (see the
`glianaai` skill). Each finding carries `fix`: the concrete change to make.

## 1. Code, configs and designs (no domain, no terms)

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
| `mcp-review` | `{"manifest": "<tools/list result or client config>"}` | An MCP server before you install or trust it: instructions hidden in tool text, credential paths, shell or fund-moving tools, unpinned packages, plaintext keys. Nothing is executed. |
| `solidity-review` | `{"code": "<Solidity source>"}` | Contract pitfalls: `tx.origin` auth, delegatecall, unchecked calls, reentrancy candidates, open initializers. Pattern lint, not an audit |
| `anchor-review` | `{"code": "<Anchor Rust source>"}` | Solana account-validation mistakes: authority not a Signer, unchecked accounts, PDA seeds without bump. Pattern lint, not a verifier |
| `repo-scan` | `{"repo": "owner/name", "ref": "<optional>"}` | Leaked credentials across a whole public GitHub repository: file, line and kind, the match redacted |
| `app-scan` | the APK, IPA, JAR, exe or other app file itself as the request body, `content-type: application/octet-stream`, up to 40 MB (not JSON) | Dangerous permissions, secrets and URLs inside an app. Light triage: it does not disassemble or run anything |
| `threat-model` | `{"description": "<the system in plain words>"}` | A first-draft STRIDE threat model: threats per component with the control that answers each. Use at design time |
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
| `assessment` | `{"domain": "example.com"}` | One report instead of many calls: headers, HTTPS, CSP, CORS, exposed files, JavaScript, mail and takeovers mapped onto the checklist, with a score and `report_markdown`. With `"include_active": true` it adds TLS, ports, sensitive paths, HTTP methods and nameservers, and then needs section 3's verified domain, terms and key |

These read only what any visitor sees. Use them on the user's own site after a deploy.

## 3. Single active checks (verified domain and terms required)

Every tool here connects to the target itself. Each needs all three: a `gk_` key (never a
wallet), a domain verified as in section 4 step 1, and `"accept_terms": true`, which you may send
only after the user read `GET /v1/security/terms` and said yes. Read-only: nothing is written,
no login is tried.

| Tool | Body (plus `"accept_terms": true`) | Checks |
|---|---|---|
| `vibe-check` | `{"domain": "app.example.com"}` | The Supabase or Firebase behind an AI-built app: tables, buckets and collections anyone can read, a secret key in the bundle. Returns names and counts, never row values |
| `port-check` | `{"host": "app.example.com"}` | Common TCP ports open to the internet: databases, Docker, RDP, SSH, admin ports |
| `tls-check` | `{"host": "app.example.com"}` | Old TLS versions, and an expired, expiring, mismatched or weak certificate |
| `deep-paths` | `{"url": "https://app.example.com"}` | Exposed backups, configs, logs, `.git`, debug endpoints and admin panels, confirmed by content |
| `http-methods` | `{"url": "https://app.example.com"}` | TRACE and advertised PUT/DELETE/WebDAV methods (PUT and DELETE are never sent) |
| `graphql-check` | `{"url": "https://app.example.com/graphql"}` | Introspection, field-name suggestions and batching left on |
| `dns-zone-check` | `{"domain": "example.com"}` | Nameservers that allow a zone transfer or open recursion |

## 4. Drakmoat deep scan of a domain the user owns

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

## 5. Drakmoat Watch: a verified domain checked every day

A daily check of the site, certificate, headers, exposed files, mail records, takeovers, lookalike
domains and injected spam, with an email to the account owner only when something changes. Paid
per period from the `gk_` balance and **renewed automatically until it is turned off**. The key's
daily spending cap does not apply to these charges. Needs the
key, the verified domain (section 4 step 1) and the accepted terms. In `gliana-ai-mcp`:
`security_watch_start`, `security_watch_status`, `security_watch_renewal`,
`security_watch_deep_scan`.

1. **Ask first.** `GET /v1/security/deep-scan` → `watch_price_micro_usd` and `watch_period_days`
   (absent = Watch is not on sale). Tell the user the price, that it renews by itself and how to
   stop it, and show the terms. Continue only on their explicit yes.
2. **Check it is not on already.** `GET /v1/security/watch?lang=en` lists every watched domain with
   `period_end`, `auto_renew`, open `problems` (with `fix`) and `changes`. Starting a watch that is
   already paid charges nothing but turns a cancelled renewal back on.
3. **Start.** `POST /v1/security/watch {"domain": "example.com", "accept_terms": true, "lang": "en"}`
   (`lang` is the language of the emails, `en` or `id`).
4. **Stop renewing.** `POST /v1/security/watch/renewal {"domain": "example.com", "auto_renew": false}`.
   The days already paid still run. `"auto_renew": true` restarts the charge from `period_end` on:
   send it only after the user agreed to the price and that date.
5. **Monthly deep scan (optional, included).** `POST /v1/security/watch/deep {"domain":
   "example.com", "on": true, "accept_terms": true}`. It sends far more traffic than the daily
   checks, so ask about it separately. `"on": false` turns it off.

## Rules

- Scan only what the user owns or is authorised to test. Sections 3 to 5 enforce this with
  the ownership proof; section 2 does not, so do not point it at other people's sites.
- If a secret was exposed, the fix includes rotating it, not only removing it.
- Do not paste found secrets back into the chat in full.
- Attack simulation (actually trying to break in) is not available to agents: it needs the owner's
  own written consent in the Drakmoat console, https://drakmoat.com/en/console.
