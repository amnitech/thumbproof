<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
  <img alt="A wolf drawn with a single line that turns into a phone with a thumb-sized button" src=".github/assets/banner-light.svg">
</picture>

# thumbproof

**Find out your site is broken on an iPhone before your visitors do.**

[![MIT](https://img.shields.io/badge/license-MIT-141414)](LICENSE)

thumbproof is a skill for [Claude Code](https://claude.com/claude-code) that installs mobile and accessibility tests on a website, then blocks the changes that break them. It runs on [Playwright](https://playwright.dev) and [axe-core](https://github.com/dequelabs/axe-core), both free.

It works on a repo you own, or on any public site you only have the address of.

## Quick start

You need Claude Code, Node.js 18 or later, and `gh` signed in if you want the GitHub Actions check.

```bash
git clone https://github.com/amnitech/thumbproof.git && cd thumbproof
./install.sh /path/to/your-repo

cd /path/to/your-repo && claude
> /thumbproof
```

## What it catches

| On a phone | The check |
|---|---|
| The page slides sideways | No horizontal overflow |
| Safari zooms in when you tap a field, and stays there | Every text field is at least 16px |
| The button is too small for a thumb | A 44px minimum, on the controls you point it at |
| The page loads as a tiny desktop site | The viewport tag is present and correct |
| A screen reader cannot use the page | No new serious or critical WCAG 2.1 A/AA violation |

The mobile checks run on a Pixel 5 profile in Chromium and an iPhone 13 profile in **WebKit**, the engine behind Safari. Testing "mobile" in Chrome alone misses what only Safari does.

## A gate people keep switched on

- **It fails on what matters.** Serious and critical problems block. Minor ones are listed in the report.
- **It works on an old site.** Existing problems are written down in one file, with an issue for each. New ones block from the first day.
- **It does not skip in silence.** If the page behind the login breaks, the test fails. It does not quietly decide you were signed out.
- **It is tested in both directions.** Setup ends only once the check has been seen passing and failing.

## Two ways to use it

| | Your repo | Someone else's site |
|---|---|---|
| Runs | On every pull request | On a schedule |
| Covers | Public pages and pages behind a login | Public pages |
| Gives you | A check that blocks the merge | An HTML report |

Setup runs in six stages, described in [`thumbproof/stages`](thumbproof/stages). Everything specific to your site lives in one file, `site.config.ts`. The reasons behind the rules are in [`thumbproof/reference`](thumbproof/reference): [what blocks and what doesn't](thumbproof/reference/gate-policy.md), [why WebKit](thumbproof/reference/engine-matrix.md), [testing behind a login](thumbproof/reference/auth-modes.md).

## Limits

- Automated tools only see part of WCAG. Whether a label makes sense, or a page is pleasant to use with a screen reader, still takes a person.
- WebKit on Linux is Safari's engine, not Safari on a real iPhone. Keyboards, gestures and the address bar still need a real device.
- The ready-made check is for GitHub Actions.

## License

[MIT](LICENSE). Built by [Pierre Lanoy](https://amnitech.xyz). See also [nightpack](https://github.com/amnitech/nightpack), a loop of coding agents that needs a gate like this one.
