<p align="center"><img src="docs/images/banner.svg" alt="homebrew-akou banner" width="900"/></p>

<h1 align="center">homebrew-akou</h1>

The Homebrew tap for [akou](https://github.com/GeiserX/akou), the app that records your calls locally, transcribes them live and answers questions about them.

```sh
brew install --cask geiserx/akou/akou
```

akou runs on Macs with Apple silicon and macOS 14.4 or later. It is not signed by Apple yet, so macOS refuses its first open; [getting-started.md](https://github.com/GeiserX/akou/blob/main/docs/getting-started.md) has the step that lets it open.

`Casks/akou.rb` is written by akou's release workflow on every tag. Change it there, in [scripts/bump-cask.ts](https://github.com/GeiserX/akou/blob/main/scripts/bump-cask.ts), not here.

## Useful tools & discounts

If you record and transcribe calls on a Mac, these pair well with akou:

- **[Vast.ai](https://cloud.vast.ai/?ref_id=452772)** — GPUs rented by the hour, for transcribing a backlog of long recordings with a larger speech model.
- **[Raycast](https://raycast.com/?via=sergio-fernandez)** — a keyboard launcher for macOS, to open akou and run its commands from anywhere; **10% off Raycast Pro**.
- **[CashPilot](https://github.com/GeiserX/CashPilot)** — another project by the same author: a self-hosted dashboard that puts idle homelab hardware to work.
- More tools and discounts across GeiserX projects: **[geiserx.github.io/referrals](https://geiserx.github.io/referrals/)**.

<sub>Some links above may be affiliate links — if you use them, the author may earn a small commission at no extra cost to you, which helps keep this project maintained. Direct support: [GitHub Sponsors](https://github.com/sponsors/geiserx) · [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).</sub>

## License

[GPL-3.0-or-later](LICENSE)
