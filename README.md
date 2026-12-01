<div align="center">
  <img src=".github/assets/vela-logo.svg" width="112" height="112" alt="VELA" />
  <h1>VELA</h1>
  <p><strong>A fast, private browser and work environment for people and their AI agents.</strong></p>
  <p>Unofficial community rebrand of <a href="https://github.com/zephium-browser/Zephium">Zephium</a>.</p>
</div>

---

VELA is a personal fork of the open-source Zephium browser. It retains the upstream project's Rust/Tauri browser foundation and its features, including native ad and tracker blocking, browser extensions, and a Work canvas for agent-assisted tasks.

This repository is an independent rebrand, is not affiliated with or endorsed by the Zephium maintainers, and does not imply ownership of upstream trademarks. The upstream Zephium name and logo are not licensed under the MPL; see the original project's [README](https://github.com/zephium-browser/Zephium) and this repository's [license](LICENSE).

## Build from source

Requirements: Rust via `rustup`, Node.js (see `.node-version`), pnpm via Corepack, and the [Tauri platform prerequisites](https://v2.tauri.app/start/prerequisites/).

```sh
git clone https://github.com/lalithsuryajagarlamudi67-clarus/VELA.git
cd VELA
corepack enable
pnpm install --frozen-lockfile
pnpm dev
```

See [CONTRIBUTING.md](CONTRIBUTING.md) and [docs](docs/README.md) for development guidance and architecture. The original project's build and feature documentation remains useful, but references to upstream services, signing, and releases do not automatically apply to VELA.

## Release setup

VELA's updater is intentionally not configured to install Zephium releases. Before publishing VELA builds, configure an updater endpoint and signing key owned by this project, review the app identifier and bundle metadata, and replace inherited product artwork throughout the app.

## Upstream

- Source project: [zephium-browser/Zephium](https://github.com/zephium-browser/Zephium)
- License: [Mozilla Public License 2.0](LICENSE); bundled filter-list assets retain their separate notices and licenses.
