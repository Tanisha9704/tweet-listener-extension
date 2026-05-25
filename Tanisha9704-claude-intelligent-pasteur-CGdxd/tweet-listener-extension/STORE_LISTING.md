# Chrome Web Store — submission checklist

Everything you need to copy-paste into the Developer Dashboard at
<https://chrome.google.com/webstore/devconsole>.

## Before you start

1. Sign in with the Google account you want to publish under.
2. Pay the **one-time $5 developer registration fee** (Google charges
   this per account, not per extension).
3. Upload `tweet-listener-extension.zip` (built from this folder — see
   "Build the upload ZIP" below).

## Build the upload ZIP

From inside the `tweet-listener-extension/` folder:

```bash
zip -r ../tweet-listener-extension.zip . \
  -x "STORE_LISTING.md" "PRIVACY.md" "README.md" "LICENSE" ".*"
```

The ZIP must contain `manifest.json` at its root (not nested in a
subfolder).

## Listing fields

### Name
```
Tweet Listener
```

### Short description (≤ 132 chars)
```
Paste a tweet link and listen to it as audio. Adjustable voice, speed, and pitch. No accounts, no API keys, no tracking.
```

### Detailed description
```
Tweet Listener turns any public tweet into spoken audio so you can keep
working while you catch up on your timeline.

HOW IT WORKS
• Paste a tweet URL (or click "Use tab" if you're already on one)
• Press Play
• Adjust voice, speed (0.5×–2×), and pitch on the fly

FEATURES
• Uses your browser's built-in voices — no API keys, no accounts, no
  subscriptions
• Voice / speed / pitch preferences are remembered between sessions
• Works in any Chromium browser
• Tiny: no background scripts, no content scripts, no remote code

PRIVACY
• No analytics, no tracking, no telemetry
• Preferences are stored locally on your device only
• Tweet fetches go directly from your browser to Twitter's public
  syndication endpoint (the same one embedded tweets on blogs use)

WHAT IT CAN'T READ
• Private or protected accounts
• Deleted or age-restricted tweets

Source code: https://github.com/Tanisha9704/tweet-listener-extension
```

### Category
**Accessibility** (primary) — or "Productivity" if you prefer.

### Language
English

## Permission justifications

The store now asks you to justify each permission. Use these:

| Permission | Justification |
|---|---|
| `activeTab` | Used by the "Use tab" button to read the URL of the user's current tab so they can listen to the tweet they're already viewing without copy-pasting. |
| `storage` | Stores the user's preferred voice, speech rate, and pitch locally so they persist between sessions. |
| `host_permissions: cdn.syndication.twimg.com` | Required to fetch public tweet text from Twitter's official syndication endpoint (the same endpoint used by embedded tweets on third-party sites). No login required. |
| Single purpose | Read public tweets aloud using the browser's built-in speech synthesis. |
| Remote code | **No** — all JavaScript ships inside the extension package. |
| Data usage disclosures | Check **none** of the user-data boxes. The extension does not collect or transmit user data. |

## Privacy policy URL

You must host the `PRIVACY.md` content at a public URL and paste that URL
into the dashboard. Easiest option:

1. In the GitHub repo settings → Pages → enable Pages from `main`.
2. Your privacy policy will be at:
   `https://tanisha9704.github.io/tweet-listener-extension/PRIVACY`

(Or paste the content into a GitHub Gist and use the gist URL.)

## Required graphic assets

You need to take these manually — I can't generate screenshots of the
extension because it has to run in real Chrome.

| Asset | Size | Required? | Notes |
|---|---|---|---|
| Icon | 128×128 PNG | ✅ already in `icons/icon128.png` | |
| Screenshot | 1280×800 or 640×400 PNG/JPEG | ✅ at least 1, up to 5 | Load the unpacked extension, take screenshots of the popup |
| Small promo tile | 440×280 | optional | |
| Marquee promo | 1400×560 | optional, needed only for featured placement | |

**How to take the screenshots:**

1. Load the unpacked extension (`chrome://extensions` → Developer mode →
   Load unpacked → select this folder).
2. Open the popup, load a real tweet (try a long one so the preview
   panel is visible).
3. Take a screenshot of just the popup, then pad it to 1280×800 with a
   colored background (any image editor — or use a tool like
   <https://screenshot.rocks>).

## Review timeline

Chrome Web Store reviews usually complete in **1–3 business days** for
simple extensions like this one. First-time publishers sometimes see
longer (up to a week) while Google does extra account verification.

If it's rejected, the email will tell you why — common reasons are
unjustified permissions (already addressed) or a missing privacy policy
(already addressed).
