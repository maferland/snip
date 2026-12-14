<div align="center">

<img src="assets/icon.png" width="128" height="128" alt="Snip app icon">

<p>Automatically strip tracking junk from URLs when you copy them</p>
</div>

---

<p align="center">
  <img src="assets/popover.png" width="220" alt="Snip menu bar popover">
</p>

## Why?

Every link you share is full of tracking garbage. `utm_source`, `fbclid`, `gclid` — they let companies track where you came from and follow you around the web.

Snip removes them automatically. Copy a link, share a clean link.

You copy `https://example.com/article?utm_source=twitter&utm_medium=social&fbclid=abc123`

Your clipboard gets `https://example.com/article`

No action needed. Just copy links like normal.

## Install

The prebuilt app requires Apple Silicon and macOS 14 (Sonoma) or later. It uses about 5 MB of disk space.

**Homebrew** (recommended):

The `brew trust` step is required on Homebrew 6.0 and later. If you use an earlier Homebrew version, run only the tap and install commands.

```bash
brew tap maferland/tap
brew trust --cask maferland/tap/snip
brew install --cask maferland/tap/snip
```

**Manual**: Download the DMG from the [latest release](https://github.com/maferland/snip/releases/latest), open it, and drag `Snip.app` to Applications. Then open Snip from Applications.

**Build from source**:
```bash
git clone https://github.com/maferland/snip.git
cd snip
make install
```

## Usage

Run `Snip`. A link icon appears in your menu bar. That's it.

- **Enabled/Disabled** — Toggle cleaning on/off
- **Start at Login** — Run automatically when you log in
- **Edit Rules** — Customize which tracking params get stripped
- **Quit** — Stop the app

## What Gets Removed

| Tracker | Source |
|---------|--------|
| `utm_*` | Google Analytics |
| `fbclid` | Facebook |
| `gclid`, `dclid` | Google Ads |
| `msclkid` | Microsoft/Bing |
| `twclid` | Twitter/X |
| `si` | Spotify |
| `igshid` | Instagram |
| `mc_eid`, `mc_cid` | Mailchimp |
| `_hsenc`, `_hsmi` | HubSpot |
| `ref`, `ref_src` | Generic referral |
| `s`, `t` | X/Twitter (domain-scoped) |
| `pd_rd_*`, `pf_rd_*` | Amazon (domain-scoped) |
| `_encoding`, `th`, `psc` | Amazon (domain-scoped) |

[Full list in source](Snip/TrackingParamsConfig.swift) — customizable via Edit Rules

## Privacy

Snip runs entirely on your Mac. No network requests. No data collection. No analytics (ironic, right?).

## Support

If Snip saves you from tracking junk, consider buying me a coffee:

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow?style=for-the-badge&logo=buy-me-a-coffee)](https://buymeacoffee.com/maferland)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT — see [LICENSE](LICENSE)
