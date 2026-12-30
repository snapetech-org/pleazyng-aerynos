# Pleazyng for aerynOS

<p align="center">
  <a href="https://github.com/snapetech-org/pleazyng-aerynos/actions/workflows/sync.yml"><img src="https://github.com/snapetech-org/pleazyng-aerynos/actions/workflows/sync.yml/badge.svg" alt="Package synchronization status"></a>
  <a href="https://github.com/snapetech-org/pleazyng-aerynos/releases"><img src="https://img.shields.io/github/v/release/snapetech-org/pleazyng-aerynos?sort=date&amp;include_prereleases&amp;label=preview&amp;color=007ec6" alt="Latest prerelease"></a>
  <a href="feed/"><img src="https://img.shields.io/badge/moss-feed-007ec6?logo=linux&amp;logoColor=white" alt="moss feed"></a>
  <br>
  <a href="#install"><img src="https://img.shields.io/badge/aerynOS-x86--64-346da6?logo=linux&amp;logoColor=white" alt="aerynOS x86-64"></a>
  <a href="https://github.com/snapetech-org/pleazyng"><img src="https://img.shields.io/badge/base-Pleazyng-873aac" alt="base Pleazyng"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-de5a32" alt="license GPL-3.0"></a>
  <a href="https://github.com/snapetech-org/pleazyng-aerynos/issues"><img src="https://img.shields.io/badge/support-issues-5865F2?logo=github&amp;logoColor=white" alt="support issues"></a>
</p>

An independent **x86-64 preview channel** for the Pleazyng media client. This feed is maintained separately from the official aerynOS repository.

[Install](#install) · [Package feed](feed/) · [Qualification](qualification.json) · [Last known good build](sync-state/last-good.json) · [Licensing](guides/feed-maintenance.md#source-and-licensing) · [All guides](guides/README.md)

## Before installing

Check [qualification.json](qualification.json) for the tested package and platform. Compare the [build recipe](recipe/stone.yaml) with the [publication receipt](publication-receipt.json). For systems pinned to a known version, keep the existing repository information until the new package has been tested.

| Task | Guide |
| --- | --- |
| Install or update a workstation | [Moss commands](#install) |
| Check hardware input coverage | [Native input testing](guides/qualification-and-builds.md#native-input-qualification) and [qualification history](guides/qualification-and-builds.md#qualification-history) |
| Build locally | [Recipe instructions](guides/qualification-and-builds.md#build-the-recipe) |
| Maintain the feed | [Release delivery](guides/feed-maintenance.md#automatic-release-delivery) and [hold or resume updates](guides/feed-maintenance.md#hold-and-resume-delivery) |

After installation, open Pleazyng and try a local file before adding a media server. Include the package version, architecture and desktop session in a packaging report. For application behaviour, see the [Pleazyng project](https://github.com/snapetech-org/pleazyng).

## Install

Tested on aerynOS 2026.11. Review [qualification.json](qualification.json) and the
[recipe](recipe/stone.yaml) before enabling this preview.

```sh
sudo moss repo add pleazyng-aerynos https://github.com/snapetech-org/pleazyng-aerynos/raw/refs/heads/main/feed/stone.index
sudo moss -y pkg add pleazyng
```

If Pleazyng is already installed, inspect `sudo moss sync --dry-run`, then use
`sudo moss -y sync` to apply the selected updates. Moss `pkg add` alone does not
upgrade an installed version. Each snapshot also supplies a versioned
`stone.index` for clients that prefer a pinned package. The
[last-good receipt](sync-state/last-good.json) records the current qualified
source and feed URLs.

When moving from a pinned snapshot to the live feed, remove the old repository
entry with `sudo moss repo remove pleazyng-aerynos`, then repeat the `repo add`
command shown above. Removing the repository entry leaves the installed app in
place; `moss sync` performs the upgrade.

The initial seed passed public feed fetch, checksum comparison, removal/reinstall
and ordinary relaunch; see its [seed receipt](seed-publication-receipt.json).
Current source and per-snapshot checks appear in the last-good receipt.

## Guides

<a id="build-the-recipe"></a><a id="native-input-qualification"></a><a id="qualification-history"></a>

**[Qualification and builds](guides/qualification-and-builds.md)**

<a id="automatic-release-delivery"></a><a id="hold-and-resume-delivery"></a><a id="source-and-licensing"></a>

**[Feed maintenance](guides/feed-maintenance.md)**

[License](LICENSE) · [Issues](https://github.com/snapetech-org/pleazyng-aerynos/issues)
