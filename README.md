# DeckyMods — Chinese and English

A bilingual edition of [DeckyMods](https://github.com/18798aa12/DeckyMods), a Decky Loader plugin for downloading, inspecting, installing, and reversibly managing game mods on SteamOS/Linux.

**Localization revision 1** is based on upstream **v0.3.1**, commit [153cb76e828db27acb4847c54cd056c8116536c1](https://github.com/18798aa12/DeckyMods/commit/153cb76e828db27acb4847c54cd056c8116536c1). The repository release tag is **v0.3.1-i18n.1**. The runtime/package version remains **0.3.1** to preserve compatibility with the existing signed-update format.

## What changed

- Chinese or English interface labels, buttons, dialogs, notifications, installation previews, and accessibility labels, selected from the Steam console language before loading the panels.
- Matching backend status, requirement, warning, and error messages, including messages created before startup language detection.
- Chinese originals and reviewed English translations for the bundled installation guides and catalog requirements; the original game and guide data files are preserved.
- A visible notice in the update panel identifying this edition and explaining the upstream update behavior.
- English documentation and updated text expectations in the existing regression tests.

The plugin's runtime name remains **DeckyMods**. Existing RPC names, game IDs, Steam AppIDs, Nexus domains, file destinations, dependency requirements, mod layers, backups, launch-option handling, and signed-update verification retain their upstream behavior. This edition adds no game support and makes no new hardware-compatibility claims.

Game and mod names, user-entered content, and externally fetched Nexus descriptions retain their original text. The backend still recognizes localized Downloads/Documents/Desktop folder names. Historical developer documents are preserved in their original language.

## Language / 语言

The plugin reads the console's Steam interface language before mounting its data panels. Chinese Steam locales (`schinese`, `tchinese`, and `zh-*` variants) use the exact original Chinese text. Every other language, including an unavailable or unknown locale, uses English. Traditional Chinese console locales use the preserved upstream Chinese wording; this edition does not claim a separate Traditional Chinese translation.

The frontend and Python backend complete a language handshake before status, account, game, or mod panels load. If that handshake fails, the plugin offers a retry instead of showing mismatched data. Reload DeckyMods after changing the Steam interface language. There is no browser-language override.

插件启动时读取 Steam 界面语言：中文语言环境保留上游原始中文，其他语言及无法识别的语言使用英文。界面与后端完成语言同步后才加载账户、游戏和 MOD 面板。修改 Steam 界面语言后，请重新加载 DeckyMods。游戏名称、用户输入、路径与外部来源的说明保持原样。

Developer details and localization boundaries are documented in [LOCALIZATION.md](docs/LOCALIZATION.md).

## Install or replace an existing DeckyMods installation

1. Download **DeckyMods-v0.3.1.zip** from this repository's release page.
2. In Decky settings, enable Developer Mode if needed, then choose **Install Plugin from ZIP File**.
3. Select the ZIP. Its internal plugin name and directory are still **DeckyMods**, so it replaces that plugin rather than creating a second mod manager.
4. Reopen DeckyMods. The update panel identifies **Bilingual edition · revision 1** or **中英双语版 · 修订 1**, depending on the Steam interface language.

Keep the existing plugin data/settings directory. No data migration or renaming is required: this edition preserves the upstream identity used for accounts, game roots, installed-mod records, file backups, tasks, launch-option backups, and NXM preferences. Installing a replacement ZIP does not require uninstalling the plugin first.

This build has not been installed or tested on your Steam Deck during preparation. Automated tests and package inspection do not establish compatibility with a particular game, mod, SteamOS build, or Decky runtime.

## Updating without losing the translation

Use the bilingual ZIP releases from **Mikaru0Mystic/DeckyMods-English** for this edition.

The in-plugin signed updater is deliberately unchanged: its existing trusted key and GitHub source belong to **18798aa12/DeckyMods**. It does **not** fetch this fork. Installing an upstream release can replace the bilingual edition. Avoid installing the upstream DeckyMods entry or updates from DeckyHub over this edition.

This fork does not weaken signature checks, accept arbitrary update feeds, or replace the trusted signing key. Automatic checks only notify; upstream's update installation still requires Decky's confirmation. Existing update preferences are preserved.

## What DeckyMods supports

DeckyMods combines local archive import with Nexus mod lookup/download workflows and tracked, reversible deployment.

- Preview destination files and conflicts before confirming installation.
- Enable, disable, or uninstall managed mods while preserving original-file backups.
- Keep external file changes rather than silently overwriting them.
- Recover interrupted deployment operations using the existing transaction records.
- Configure recognized REFramework launch options while retaining existing arguments such as frame-generation settings.
- Inspect game-specific installation guidance before choosing a supported method.

The upstream catalog contains **145 games**, but catalog recognition is different from automatic deployment. It includes **12 automatic mappings**, **7 external-loader entries**, and **126 recognition/query entries**. The bundled research covers **113 games**, with **18 limited file-installation methods** exposed by reviewed code. These numbers do not mean every mod for every listed game is supported.

The specialized Resident Evil workflows include supported legacy resource replacements and REFramework scripts, plugins, or resources. General FOMOD execution, arbitrary installers, automatic Bethesda load-order management, and configuration merging are not provided.

Only the upstream **RE7 Item Unlocker** workflow is explicitly documented as verified on a physical Steam Deck. Check each mod author's game version, loader, dependencies, installation instructions, and compatibility notes.

## Local archives

Select the game, choose the correct supported installation method, and import a ZIP, 7z, or RAR archive using the native picker. Review the preview and resolve or confirm conflicts before installing.

For a game without a dedicated mapping, use manual game-root installation only when the mod author explicitly instructs you to extract into the game root. It preserves the archive's folder layout and does not run installers, install loaders, or infer unknown destinations.

Exit the game before installing, enabling, disabling, or uninstalling mods. Let Steam finish updates or verification first. Use one mod deployer for a given set of files.

## Nexus account and downloads

A local archive does not require a Nexus account.

For Nexus lookup/downloads, connect your personal Nexus API key. Website sign-in is separate from API authentication. Free members must sign in on the website with the same account and confirm the selected file through the ordinary **Slow Download / Mod Manager Download** flow. Premium accounts can obtain download links through the API.

On first use, browser/NXM association may need to be confirmed in Desktop Mode. The plugin preserves the previous association and restores it when its receiver is disabled. You can always download an archive manually and import it locally.

The plugin does not collect account passwords or browser cookies. Never publish API keys, signed download URLs, account files, private backups, or mod files in bug reports.

## Build from source

The locked toolchain uses **Node 22 or Node 24+**, **pnpm 10.33.0**, and **Python 3.11** for the upstream CI runtime.

```sh
corepack pnpm install --frozen-lockfile
corepack pnpm typecheck
corepack pnpm test
corepack pnpm build

python -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt -r requirements.txt
.venv/bin/python -m pytest
.venv/bin/python -m scripts.package
.venv/bin/python -m scripts.verify_release release/DeckyMods-v0.3.1.zip
```

Packaging creates an installable ZIP, the corresponding source bundle, and SHA-256 checksums under `release/`. Dependencies and their licenses remain included according to the upstream packaging rules. The ZIP contains one top-level **DeckyMods/** directory with the compiled frontend and Python backend.

For local package-import verification without a Steam Deck, use the upstream `scripts/linux_smoke.py` against an extracted package. This checks imports and packaging; it does not test actual games.

## Attribution and license

Original project: [18798aa12/DeckyMods](https://github.com/18798aa12/DeckyMods). The original DeckyMods contributors and third-party authors retain their copyrights. Chinese/English localization and accompanying documentation are maintained in **Mikaru0Mystic/DeckyMods-English**.

Licensed under **GPL-3.0-only**, as specified by the upstream package. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Distributions include the corresponding source and third-party notices; no proprietary game files or mod archives are bundled.

This is an independent translation edition. It is not an official Nexus Mods, Valve, Decky Loader, or game-developer release.
