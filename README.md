# FJG Vault Center Companion

The standalone BRAT distribution of **Vault Center Quick Actions**. The plugin ID remains `fjg-vault-center-companion`; existing manual installations can be updated in place.

## Install or update with BRAT

1. Install and enable [BRAT](https://github.com/TfTHacker/obsidian42-brat) in Obsidian Community plugins.
2. In BRAT settings, choose Add beta plugin and enter `jajuangarrett-ctrl/fjg-vault-center-companion`. Choose Latest version.
3. Enable FJG Vault Center Companion in Community plugins. Also install or update [Vault Control Center](https://github.com/jajuangarrett-ctrl/vault-control-center) through BRAT (0.3.83 or newer for reading-first navigation).
4. Open the Vault Center Quick Actions sidebar or the Quick Actions menu.

Updates install to the same plugin ID and preserve settings. The app is compatible with mobile. Optional Omnisearch, Folder Navigator, Agenda Capture and Objective Manager shortcuts use their respective installed plugins.

## Reading-first folder browser

Version 0.1.8 follows your active VCC preview or ordinary Obsidian note. Pin a folder for independent browsing; unpin to follow the current note again. The folder browser supports Up, Back, Forward, a folder filter and current-file highlighting. Global shortcuts stay mounted. In 0.1.10, shortcuts (including Quick Capture), the entire folder browser, folder actions and current-note actions collapse independently; the Home button remains accessible. The folder browser continues following the active note even when hidden. In 0.1.11, only the file browser starts expanded at every sidebar size. Home and the Show shortcuts control remain at the top; the other action sections start collapsed. In 0.1.12, mobile folder navigation is a single row (parent folder, Folder controls, hide/show files). The path, follow/pin, and back/forward controls appear on demand under the ellipsis. Desktop layout is unchanged. VCC 0.3.83 leaves the preview full width and opens this sidebar from Quick Actions.

## Source and releases
The source, tests, and build configuration are maintained in the [Vault Control Center repository](https://github.com/jajuangarrett-ctrl/vault-control-center/tree/main/companion). This repository contains only the built Companion plugin files and release metadata for BRAT. Version 0.1.4 corresponds to Vault Control Center v0.3.74, commit a5257d1.

## 0.1.9 — Compact Quick Actions

- Smaller, readable labels; shortcuts can collapse, with automatic compact mode on short sidebars.
- Flexible independently scrolling folder rows; collapsible folder and note action sections.
- New note · active uses the active note or selected VCC folder; New note here uses the browsed/pinned folder. Exact paths in accessible labels and tooltips.
- Compatible with VCC 0.3.83; no dashboard update required.
