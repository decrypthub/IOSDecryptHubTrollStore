# IOSDecryptHub

<div align="right">
  <a href="./README.md">中文</a> | <b>English</b>
</div>

> [!WARNING]
> **This repository is archived and no longer maintained.**
>
> The TrollStore edition (`IOSDecryptHubTrollStore`) will no longer receive updates or bug fixes; this repository remains read-only for historical reference (final release `v1.27.6`). For active iOS runtime analysis development, please use the Jailbreak edition **[IOSDecryptHub (IDH)](https://github.com/decrypthub/IOSDecryptHub)** or join the [Telegram Group](https://t.me/decrypthubteam).

IOSDecryptHub is a runtime-analysis dylib injected into iOS app processes. It captures cryptography, file, network, Keychain and dynamic-loading behavior, and ships a web panel, decryption (dumping) and MCP analysis capabilities.

For the full feature set and a live demo, visit: [ios.decrypthub.com](https://ios.decrypthub.com/) · Telegram Group: [t.me/decrypthubteam](https://t.me/decrypthubteam)

Final archived release: **v1.27.6**, aligned with the organization’s official v1 source (read-only historical archive). [Download v1.27.6](https://github.com/decrypthub/IOSDecryptHubTrollStore/releases/tag/v1.27.6).

## Separate Projects

This repository hosted the **TrollStore edition** and is now **archived and unmaintained**, kept read-only for historical reference (final release `v1.27.6`).

The Jailbreak edition lives in the independent [IOSDecryptHub](https://github.com/decrypthub/IOSDecryptHub) repository (currently **v2.0.5**), shipping complete Rootless / RootHide `.deb` packages (persistent `idhjd` daemon, native Manager UI, lightweight Loader, and Agent with Inline Hook / QBDI Trace) via the signed APT repository, alongside the `idh` CLI / MCP gateway in `cli/`.

Each project maintains its own `main` branch, versions, and releases. The historical `jailbreak` branch is retained for reference only, not active development. See the [jailbreak product architecture](https://github.com/decrypthub/IOSDecryptHub/blob/main/docs/PRODUCT_ARCHITECTURE.md).

## Getting the dylib

The official download is **v1.27.6** from this independent repository. Older releases remain available for reference.

Download `decrypt_helper.dylib` from [GitHub Releases](https://github.com/decrypthub/IOSDecryptHubTrollStore/releases/tag/v1.27.6), or build it yourself:

```bash
make VARIANT=trollstore dist
```

The build artifact is placed at the project root: `decrypt_helper-1.27.6.dylib`.

## Usage

### Option 1: TrollStore Injector (Recommended)

For devices that already have a TrollStore-based injector installed:

1. Select the target app in the injector.
2. Add `decrypt_helper.dylib` and run the injection.
3. Launch the target app.
4. Open `http://<device IP>:8088` in a browser on the same LAN.

Injector UIs vary slightly, but the core operation is always: inject the dylib into the target app, then relaunch the app.

### Option 2: IPA Repackaging

On macOS, first install `insert_dylib`:

```bash
brew install insert_dylib
```

Run the script bundled with the repo:

```bash
./scripts/inject.sh <input.ipa> decrypt_helper.dylib
```

The script produces `hooked_<input>.ipa`. Install / re-sign it with TrollStore, Sideloadly or AltStore, launch the app, then visit:

```text
http://<device IP>:8088
```

### Option 3: TrollStore Manager App

Build and install the dedicated manager IPA:

```bash
make ipa
```

The artifact is placed under `build/trollstore/`. Once installed via TrollStore, you can select the target app and inject directly from within the app.

### PC Connection & MCP Gateway

Install `idh` on your computer and connect to the device manually (the device IP is shown in the app panel or obtained from your LAN):

```bash
pip install ios-decrypt-hub
idh connect <device IP>:8088
idh mcp
```

`idh mcp` converts the device's HTTP MCP into a local stdio MCP, usable as a fixed MCP configuration for clients such as Codex and Claude. `connect` saves the device as a persistent connection; afterwards `devices` / `tools` / `call` / `mcp` use it directly. You can also pass `--endpoint http://<device IP>:8088` for a one-off connection.

## Build Variants

| Variant | Command | Purpose |
|---------|---------|---------|
| dev (default) | `make` | Manual injection / local debugging for developers |
| trollstore | `make VARIANT=trollstore` | TrollStore injector / manager IPA |

### Jailbreak Edition

Complete deb builds, installation and APT updates belong to [IOSDecryptHub](https://github.com/decrypthub/IOSDecryptHub). Historical rootless / deb entries here remain for legacy reference.

## Notes

- The web and MCP services listen on `0.0.0.0:8088` by default with no authentication — use them on trusted networks only.
- Injection, re-signing and decryption capabilities depend on the device environment and the target app's protections.
- Do not post captured keys, passwords, plaintext or other sensitive data to public issues.

This repository is archived with issues disabled. For active development and support, visit [IOSDecryptHub](https://github.com/decrypthub/IOSDecryptHub) or join the [Telegram Group](https://t.me/decrypthubteam).

## License

[MIT](./LICENSE)

Vendored [fishhook](https://github.com/facebook/fishhook) and [Capstone](https://www.capstone-engine.org/) (both BSD-3-Clause); see [NOTICE](./NOTICE).
