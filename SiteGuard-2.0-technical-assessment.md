# Technical assessment of SiteGuard 1.1.0 (the package that was supplied)

Scope: every file in `siteguard-v1_1_0.zip` (manifest, service worker, content script, 5 libraries, popup, options, report, icons).

## What was already good — and was kept

| Area | Observation | Decision |
|---|---|---|
| Manifest V3, service-worker architecture | Correct; listeners registered at top level; per-tab state in `chrome.storage.session` with an ordered per-tab queue | Kept as-is |
| Evidence model | Findings already carried severity, confidence, evidence quality, plus an "explanation" layer | Kept; extended with `evidenceType` (detected / inference / external) and a finding *class* |
| Safety gate for blocking | Block required score **and** confidence **and** strong evidence | Kept; tightened (see below) |
| Local-first privacy | Query strings stripped from history, cookie values never read, backend opt-in with consent | Kept and extended |
| Safe rendering | HTML built with escaping, no `eval`, no remote code | Kept; now enforced by an AST-based test |
| Passive-only scanning | No attack traffic | Kept (stated in the UI and docs) |

## Weaknesses found

| # | Finding | Impact | Resolution in 2.0.0 |
|---|---|---|---|
| 1 | **"Blocking" was a post-load content-script overlay.** The page had already loaded and run its scripts; the overlay lived in the page's DOM (a hostile page could remove it); "Go back" used `history.back()`/`window.close()` and dead-ends in a new tab. | Not real-time protection; bypassable; poor UX | Dedicated warning page (extension origin, cannot be removed by the page), reached via a `declarativeNetRequest` redirect before any request, or at navigation start, or by replacing the page (`location.replace`, so *Go back* returns to the previous site) |
| 2 | The user block list used a DNR `block` action → Chrome's generic `ERR_BLOCKED_BY_CLIENT` page, no reason, no way back. | Confusing; looks like a bug | Redirect to the warning page with an explanation and a "remove from block list" action |
| 3 | No threat intelligence at all; no look-up of known-bad hosts. | Core feature missing | Feed ingestion (OpenPhish, opt-in), optional backend (Safe Browsing / Web Risk / URLhaus), built-in self-test |
| 4 | No IDN / punycode handling; 24 brands; the "Cyrillic а in apple.com" class of attack was invisible. | Missed the most common modern lookalike technique | RFC 3492 decoder, mixed-script detection, confusable-skeleton matching, 55 brands incl. regional ones |
| 5 | No visibility of certificate / TLS errors. | Spec item unmet | `webRequest.onErrorOccurred` → Chrome's error code (see "limits" below) |
| 6 | No download, open-redirect, session-in-URL, SRI, secret-format, reflected-markup, SQL/XSS-payload checks. | Spec items unmet | Added as passive, labelled-as-inference rules |
| 7 | **Scoring over-warned configuration weaknesses.** Bands were 0–14/15–34/35–59/60–79/80–100 and the warn threshold was 35. A plain-HTTP static site with a few missing headers computed ≈ 38 and would trigger a warning although nothing suggests malice. | False alarms erode trust | New bands (0–20 / 21–40 / 41–60 / 61–80 / 81–100); hygiene findings count at 60 % and are capped at 30 points; **blocking requires threat-class evidence** — hygiene or exposure alone can warn but never block |
| 8 | "Continue anyway" only suppressed the overlay for 30 min in memory; not time-selectable, not tied to navigation, not visible/revocable. | Weak exception model | Session DNR allow-rule per host (10 min / 30 min / 1 h / session), listed and revocable, never a permanent trust |
| 9 | No notifications, no alert history, no log of the user's decisions. | Spec item unmet | Alert log (no permission needed) + optional desktop notifications (optional permission), de-duplicated and rate-limited |
| 10 | No `content_security_policy` for extension pages; no `web_accessible_resources` design. | Hardening gap | Strict CSP; one WAR (warning page) with anti-framing and anti-scripted-click defences |
| 11 | Report page used the `?domain=` parameter without validating it before using it as a storage key suffix (read-only, low risk). | Hygiene | Validated with `normalizeDomain` before use; tested with hostile inputs |
| 12 | The README and `test/scoring.test.js` mentioned in comments were not in the package; no tests shipped. | Maintainability | 189 automated tests, mutation-checked |
| 13 | Backend bearer token stored in `chrome.storage.local` in clear text. | Unavoidable (MV3 has no secure store), but worth stating | Kept; documented; the token only unlocks the user's own backend, and never ships in source |

## Compatibility and migration considerations

* **Manifest V3 limits that shaped the design.** `webRequest` is observe-only for normal extensions, so true pre-request blocking is only possible through `declarativeNetRequest`. DNR can match hosts, not scores, so it is used for *whole-host* entries (user list, feed hosts, self-test). Heuristic and URL-level verdicts are enforced at navigation start by the service worker (`onBeforeRequest` → `tabs.update`), i.e. within milliseconds but **not** strictly before the first request. This is documented rather than hidden.
* **Redirect rules are "unsafe" dynamic rules** (limit 5,000, `declarativeNetRequest.MAX_NUMBER_OF_UNSAFE_DYNAMIC_RULES`). Domains are packed 250 per rule and capped at 5,000 hosts.
* **Dynamic rules persist across extension updates.** 1.x rules (`block` actions with ids from 1) are removed and replaced on `onInstalled`; verified by test.
* **Shared hosting is never blocked wholesale.** Feeds list pages on `docs.google.com`, `github.io`, compromised small-business sites, etc. Blocking the host would be a false-positive disaster, so such entries are matched at URL-path level only (and a protected-host list prevents host-wide rules for hundreds of popular platforms).
* **Existing users and permissions.** New *required* permission: `alarms` (no install warning, to my knowledge). `notifications` is **optional** and requested only when the user turns notifications on, so it does not trigger Chrome's "new permissions" disable-on-update flow. `webNavigation`, `tabs`, `history`, `cookies`, `downloads`, `scripting` are deliberately **not** used. Confirm the warning list in the Developer Dashboard when you upload.
* **Stored data.** Settings are re-sanitised on read, so 1.x settings load unchanged and gain defaults. History entries keep their old band keys, but the UI always recomputes the band from the stored score. Full URLs from old history are scrubbed on update.
* **Privacy behaviour change avoided.** 1.x promised that nothing leaves the device unless a backend is configured. Silently downloading a phishing feed on update would break that promise, so the feed is **off by default** and offered through a one-time, explicit prompt.

## Limits that cannot be engineered away (and are stated in the product)

* Chrome does **not** expose certificate contents, chain, or TLS version to extensions. SiteGuard can report *that* Chrome refused a certificate (and the error code), nothing more. It does not claim to validate certificates.
* The extension is passive. SQL-injection / XSS findings are *indicators* (payload text in the URL, database error text, reflected markup) and are labelled as heuristic inferences, never as confirmed vulnerabilities.
* No machine-learning model runs in the extension; the scoring is deterministic and explainable. The brief's phrase "AI-assisted" is therefore **not** used in the product copy.
* Threat lists are incomplete and sometimes wrong; "not listed" is never reported as "safe".
