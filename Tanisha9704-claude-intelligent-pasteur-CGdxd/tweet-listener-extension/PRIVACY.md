# Privacy Policy — Tweet Listener

_Last updated: 2026-05-25_

Tweet Listener is a Chrome extension that reads public tweets aloud using
your browser's built-in speech synthesis.

## Data the extension collects

**None.** We do not collect, transmit, sell, or share any personal
information. There are no analytics, no telemetry, no tracking, and no
remote servers operated by us.

## Data stored locally on your device

The extension uses `chrome.storage.local` to remember your preferences
between sessions:

- Preferred voice
- Speech rate
- Speech pitch
- The last tweet URL you loaded (so the field is pre-filled next time)

This data never leaves your device. Uninstalling the extension clears it.

## Network requests

When you load a tweet, the extension makes a single request to Twitter's
public syndication endpoint:

```
https://cdn.syndication.twimg.com/tweet-result?id=<tweet id>
```

This is the same public endpoint used by embedded tweets on blog posts and
news sites. It does not require a login. We do not proxy, log, or
intercept this request — it goes directly from your browser to Twitter.

## Permissions and why we need them

- **`activeTab`** — lets the "Use tab" button read the URL of the tab
  you're currently on, so you don't have to copy-paste it.
- **`storage`** — saves your voice / rate / pitch preferences locally.
- **`host_permissions: cdn.syndication.twimg.com`** — required to fetch
  tweet text from Twitter's public syndication endpoint.

## Contact

Questions? Open an issue at
<https://github.com/Tanisha9704/tweet-listener-extension/issues>.
