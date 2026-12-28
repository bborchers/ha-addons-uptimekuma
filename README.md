# ha-addons-uptimekuma

[![release](https://img.shields.io/github/v/release/bborchers/ha-addons-uptimekuma)](https://github.com/bborchers/ha-addons-uptimekuma/releases/latest)
![project stage](https://img.shields.io/badge/project%20stage-experimental-yellow)
[![license](https://img.shields.io/github/license/bborchers/ha-addons-uptimekuma)](LICENSE)
![architectures](https://img.shields.io/badge/architectures-aarch64%20%7C%20amd64-blue)
[![lint](https://github.com/bborchers/ha-addons-uptimekuma/actions/workflows/lint.yml/badge.svg)](https://github.com/bborchers/ha-addons-uptimekuma/actions/workflows/lint.yml)
![maintenance](https://img.shields.io/maintenance/yes/2026)
![commits](https://img.shields.io/github/commit-activity/t/bborchers/ha-addons-uptimekuma)

Build repo for the Uptime Kuma Home Assistant add-on.

This add-on is in an early, experimental stage — expect rough edges and breaking changes between releases.

This repo automatically builds a multi-arch image on every published [release](https://github.com/bborchers/ha-addons-uptimekuma/releases) and pushes it to `ghcr.io/bborchers/ha-addons-uptimekuma`. The central repository [ha-addons](https://github.com/bborchers/ha-addons) is then automatically notified of the new version.

**To install in Home Assistant, please use [ha-addons](https://github.com/bborchers/ha-addons)**, not this repo directly — this repo is for building the image, not for distribution.

## Release process

1. Use Conventional Commits in your PR (`fix`, `feat`, `BREAKING CHANGE`, or `chore(deps)` for dependency updates).
2. Merge the PR into `main`.
3. The [Release workflow](.github/workflows/release.yml) runs semantic-release using [`.releaserc.json`](.releaserc.json). It determines the next version and publishes a GitHub Release with generated release notes only when a release is warranted.
4. The same workflow builds and publishes the multi-arch images for that version and notifies `ha-addons` to synchronize its metadata and changelog.

No manually maintained changelog or release labels are required. Documentation-only and non-releasing CI updates do not themselves trigger a version bump.

See [uptimekuma/DOCS.md](uptimekuma/DOCS.md) for the add-on documentation and [GitHub Releases](https://github.com/bborchers/ha-addons-uptimekuma/releases) for the version history.
