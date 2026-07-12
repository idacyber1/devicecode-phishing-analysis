# Device-Code Phishing — `indecodesign[.]net` → Cloudflare Workers — Analysis

**Timeframe:** mid-2026 · **Verdict:** 🔴 **MALICIOUS (live)** · **Confidence:** High
**Technique:** Microsoft 365 OAuth 2.0 Device Authorization Grant phishing (AitM token theft, **MFA-bypassing**)

> This is the technical companion to the narrative writeup (`DeviceCode-Phishing-Awareness-Article.md`). Indicators are **defanged** (`hxxps://`, `[.]`); victim-identifying names, addresses, and internal telemetry have been redacted. Re-fang IOCs before loading into tooling; never visit live infrastructure from an unprotected browser.

---

## 1. Reported link

```
hxxps://indecodesign[.]net/<target>/<name>opendocaccess.html
```

### 1a. Delivery evidence (Stage 0 — email)

The link was **reported by a user** and confirmed in the organization's **email-security gateway logs**: a "shared document" lure themed around a real (impersonated) business, delivered to multiple recipients across the targeted organizations, carrying the Stage-1 `indecodesign[.]net/<target>/<name>opendocaccess.html` URL. (Sender, subjects, recipients, and console captures are redacted — they identify the affected parties.)

## 2. Full attack chain

```
 Email lure ("a document was shared with you")
   │
   ▼
① hxxps://indecodesign[.]net/<target>/<name>opendocaccess.html            [STAGE 1 — gate]
   • Compromised legitimate site (registered ~2013; HostGator shared hosting)
   • Fake "🔐 Automation Protection Active" text-CAPTCHA (pure client-side; human filter)
   • EVASION: fetch("hxxps://ipinfo[.]io/json"); if org contains "Leaseweb" or "M247"
     (VPN/hosting ASNs used by sandboxes/researchers) → window.location = yahoo.com
   │  (human solves the code)
   ▼
② hxxps://www[.]the********ker[.]com/articlesfront/banner_click?url=...   [STAGE 2 — launder]
   • LEGITIMATE site's OPEN REDIRECT, weaponized (confirmed: HTTP 302 to arbitrary url=)
   • Launders the click through a trusted news domain to beat URL-reputation filters
   │
   ▼
③ hxxps://jzqs-udkz-yhxx[.]hutton-aasir-dropons-com-s-account[.]workers[.]dev/?email=<victim>   [STAGE 3 — harvester]
   • Hosted on Cloudflare Workers (free, instant, valid TLS, throwaway)
   • Page body is AES-GCM ENCRYPTED and decrypted in-browser via crypto.subtle
     (static crawlers/urlscan see only ciphertext + a tiny loader)
   • Injected anti-analysis JS: blocks right-click, F12, Ctrl+Shift+I/J/C, Ctrl+U;
     debugger-timing trap wipes the page if DevTools opens; nulls console.*
   • Decrypts to a Microsoft OneDrive "Shared Document" lure ("Confidential_Memo.docx")
   │
   ▼
④ DEVICE-CODE BROKER (the actual theft)                                   [STAGE 4 — token theft]
   • POST /api/session/init  (header X-Antibot-Token: <64-char-token>)
       → { sessionId:"dev_…", userCode:"DPJQSDJDF",
           verificationUri:"https://login.microsoft.com/device", expiresIn:900 }
   • Lure tells the victim: copy the code → "Continue to Microsoft" (popup to the
     GENUINE microsoft.com/devicelogin) → sign in + COMPLETE MFA
   • Backend polls /api/session/status/<id>; on completion Microsoft issues the
     ATTACKER access + refresh tokens for the victim's account
   • Success → decoy redirect to hxxps://jumpshare[.]com/v/Y6VlDMJUIr7jJCSiE139 (real doc)
```

### Why this beats MFA
The victim never types a password into a fake form. They complete a **real** login at
`microsoft.com/devicelogin`, including any MFA challenge. The device-code flow the
attacker initiated then yields valid OAuth tokens bound to the victim — to the
**attacker's** backend. Result: full mailbox/Graph access, resistant to password
resets, valid until the **refresh token is revoked**.

### Captured stages (live)

**① Stage 1 — the CAPTCHA/evasion gate** (compromised `indecodesign[.]net` host):

![Stage 1 gate — indecodesign[.]net, "correct! redirecting…"](screenshots/stage1-gate-live.png)

**③ Stage 3 — the decrypted OneDrive lure** (Cloudflare Workers host; device code `GLMD47C95`):

![Stage 3 lure — workers.dev OneDrive "Shared Document", code GLMD47C95](screenshots/stage3-lure-live.png)

**④ Stage 4 — the genuine Microsoft device-login page** (`login.microsoftonline.com/common/oauth2/deviceauth`). Left: Microsoft's own built-in warning; right: the same Stage-3 code (`GLMD47C95`) entered on the real page:

![Stage 4 — genuine MS deviceauth, "Do not enter codes from sources you don't trust"](screenshots/stage4-deviceauth-warning.png)

![Stage 4 — the Stage-3 code GLMD47C95 entered on the genuine MS device-login page](screenshots/stage4-deviceauth-code-entered.png)

## 3. Proof of life (captured)

`POST /api/session/init` returned a live Microsoft device code:

```json
{"sessionId":"dev_<epoch-millis>_<hex>","userCode":"DPJQSDJDF",
 "verificationUri":"https://login.microsoft.com/device","expiresIn":900}
```

`dev_` session prefix = device flow · genuine MS device-login URI · `expiresIn:900` =
Microsoft's exact device-code TTL. A later **replay** of the same `X-Antibot-Token`
returned `{"error":"Invalid"}` → the token is server-validated with **anti-replay**
(single-use / IP-bound cooldown), a sign of a maintained kit.

## 4. Infrastructure

| Element | Assessment | Action |
|---|---|---|
| `indecodesign[.]net` | **Compromised**, not attacker-owned. ~12-year-old domain, registrar eNom, HostGator NS. Pages dropped into subfolders. | Block the URLs; report to host. **Do not** sinkhole the domain. |
| IP `192[.]185[.]48[.]147` | AS19871 (Newfold/Unified Layer/HostGator), Apache, US — **shared hosting**, 40+ sites. | Block URLs, **not** the IP. |
| `the********ker[.]com` | Legitimate; **open-redirect vuln** (`/articlesfront/banner_click?url=`) abused for laundering. | Report vuln; filter the `banner_click?url=` pattern. |
| `*.workers.dev` (Cloudflare) | Harvester host; IPv6 `2a06:98c1:3120::8` = **shared Cloudflare**. | Block the **hostname**, not the IP. |
| Workers account `hutton-aasir-dropons-com-s-account` | Attacker's Cloudflare account subdomain — pivot for sibling workers. | Hunt/monitor; report to Cloudflare. |

**Campaign scope (same kit, other captured paths on the compromised host):**
`/accessportal/safe.html`, `/<target>/<name>.html`,
`/<target>/<name>opendocaccess.html` — the `…opendocaccess.html`
filename pattern is a campaign signature.

## 5. MITRE ATT&CK

- **T1566.002** Phishing: Spearphishing Link
- **T1656** Impersonation (Microsoft / OneDrive)
- **T1528** Steal Application Access Token (device-code OAuth)
- **T1621** MFA Request Generation / device-code MFA bypass
- **T1204.001** User Execution: Malicious Link
- **T1027** Obfuscated/Encrypted payload (AES-GCM in-browser decrypt)
- **T1480** Execution Guardrails (ipinfo.io ASN geo/host fencing)
- **T1584.004** Compromise Infrastructure: Server (`indecodesign[.]net`)

## 6. Response checklist

1. **Identity hunt (highest priority).** This steals **tokens, not passwords** — hunt
   Entra ID sign-ins for the device-code flow:
   `SigninLogs | where AuthenticationProtocol == "deviceCode"`
   focus on anyone who received this link; flag unexpected IP/geo/time. Review new
   refresh tokens / OAuth consent grants for those users.
2. **Find recipients/clickers.** Search the mail gateway for `indecodesign[.]net`,
   `opendocaccess`, and `the********ker[.]com/articlesfront/banner_click`. Quarantine/recall.
   Interview the reporting user: *did you enter a code at microsoft.com/devicelogin?*
3. **If anyone completed it:** revoke sessions + refresh tokens
   (`Revoke-MgUserSignInSession`), reset credentials, then audit for persistence —
   inbox/forwarding rules, OAuth app consents, added MFA methods, new app registrations.
4. **Conditional Access:** block the device-code flow where not required
   (Entra → Conditional Access → *Authentication flows* → Block device code flow).
   This neutralizes the entire technique class.
5. **Block IOCs** at proxy/EDR (URLs + workers.dev hostname + banner_click pattern).
   Do **not** block the shared IPs.
6. **Report:** Cloudflare abuse (workers.dev), HostGator/Newfold abuse (compromised
   `indecodesign[.]net`), the abused news site (open redirect), Microsoft + urlscan + VT.

## 7. How the payload was recovered

The harvester ships the AES key + IV in-page (it must, to self-decrypt). A small script
reads the ciphertext+GCM tag, the IV, and the key from the loader and AES-GCM-decrypts
to the real OneDrive lure HTML, then base64-decodes the injected anti-analysis script.
Re-runnable on any future capture.

The page actively resists live inspection: opening DevTools trips a `debugger` timing
trap that freezes execution ("Debugger paused") and greys the lure, and injected handlers
block right-click and the F12 / Ctrl+Shift+I / Ctrl+U shortcuts.

![Stage 3 anti-analysis — DevTools opens, the debugger trap fires and the lure greys out](screenshots/stage3-antianalysis-debugger.png)

*The `debugger` trap firing on DevTools open. The decrypted source shows
the anti-analysis handlers and the `window.open(...microsoft.com/devicelogin...)` pop-up call.*

![Stage 3 anti-analysis — the "Continue to Microsoft" button's onclick=gm() handler](screenshots/stage3-antianalysis-onclick.png)

*Inspecting the "Continue to Microsoft" button: `onclick="gm()"` — the handler that opens the
genuine Microsoft device-login pop-up once the victim has copied the brokered code.*
