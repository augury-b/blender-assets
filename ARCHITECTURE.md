# Architecture & Versioning Guide (`blender-assets`)

## 1. Why Two Repositories Exist

This workspace holds two companion repositories with distinct roles:

| Aspect | [`blender-assets`](https://github.com/augury-b/blender-assets) | [`blender-remote-template`](https://github.com/augury-b/blender-remote-template) |
| :--- | :--- | :--- |
| **Purpose** | Augury's live, branded production asset library (`https://augury-b.github.io/blender-assets/`). | A clean, unopinionated **"Use this template"** starter repo for other creators. |
| **Catalogs** | Programmatically generates deterministic UUIDv5 catalogs in `blender_assets.cats.txt` under `Augury Assets/...`. | Lets each creator organize catalogs freely inside Blender's Asset Browser (or add their own `.cats.txt`). |
| **Tagging & Routing** | Auto-normalizes tags (preserving acronyms like `PBR`, `NPR`, `UV`, `HDRI`), adds `Augury`, stamps `author`, sets `APPEND`, and routes assets by keyword unless already placed in a specific catalog. | Light-touch helper: warns on unpacked external data, stamps default `author` (if configured) and `APPEND` on unset assets, and leaves catalog structure alone. |
| **Audience** | End users connecting Blender to Augury's assets + Augury maintaining releases. | 3D artists & educators spinning up their own remote library in minutes. |

Keeping the live production library separate from the starter template prevents Augury-specific catalog trees, branding, and binary `.blend` history from leaking into forks created from the template.

---

## 2. How the Publishing Pipeline Works

1. **Catalog Sync (`sync_catalog_file`):** Generates `blender_assets.cats.txt` with deterministic UUIDv5 IDs (`VERSION 1` format) so catalog UUIDs stay stable across machines and rebuilds. Only rewrites the file if its contents changed.
2. **Orphan & Size Checks:** Removes stale `*_thumbnails/` folders left behind after `.blend` renames/deletions and warns if any `.blend` file exceeds `50 MiB` or approaches GitHub's `100 MiB` limit.
3. **Single-Session Headless Consolidation:** Launches one headless Blender instance (`--factory-startup`) to open each `.blend` file:
   * Checks for unpacked external images, fonts, or sounds (or packs them with `--pack-external`).
   * Computes normalized tags, catalog IDs (respecting manual specific-catalog placements unless `--reclassify` is passed), `author = "Augury"`, and `preferred_import_method = "APPEND"`.
   * **Idempotent Saving:** Only calls `bpy.ops.wm.save_mainfile(compress=True)` (with `save_version = 0` so `.blend1` backups aren't overwritten) if metadata or packed data actually changed.
4. **Native Index Generation:** Runs `blender -b -c asset_listing generate .`, which extracts `.webp` thumbnails and builds `_asset-library-meta.json`, `_v1/asset-index.json`, and `_v1/assets-00000.json` with SHA-256 hashes.
5. **Integrity Validation & Web Gallery:** `validate_repository()` checks `.nojekyll`, JSON schemas, SHA-256 hashes, thumbnails, and `.blend` coverage (both locally and via `.github/workflows/validate.yml`). `index.html` reads those same `_v1/` JSON files to render a live searchable web catalog.

---

## 3. Squaring Blender `5.2 LTS` with `5.3` and Future Releases

Upgrading your workstation from **Blender 5.2 LTS** to **5.3** (or **5.4 / 6.0**) works cleanly with this repository because two separate versioning mechanisms are at play:

### A. Dynamic Blender Discovery (No Hardcoded Versions)
`publish.py` never hardcodes `5.2` or `5.3` installation paths. Instead, it dynamically scans `BLENDER_BIN`, `PATH`, and platform install directories (e.g., `C:\Program Files\Blender Foundation\Blender*`), probes `blender --version`, ignores anything older than `5.2` (when `asset_listing` was introduced), and picks the newest installed version by default:
* Install Blender `5.3` alongside `5.2 LTS` → `publish.py` automatically uses `5.3`.
* Need to pin an LTS release? Run `python publish.py --prefer-lts` or `--blender-version 5.2`.

### B. How `bl_versions.min` Works Inside `_v1/assets-*.json`
Blender's `asset_listing generate` command sets each asset's `"bl_versions": {"min": "X.Y"}` from the **`.blend` file's internal header** (`data_from.version` when saved in Blender), **not** from the version of Blender executing `asset_listing generate`.

Because `publish.py` checks for actual metadata changes before calling `save_mainfile()`:
* **Existing `5.2` `.blend` files** whose metadata is already up to date are **never re-saved**, so their file headers stay at `5.2` and `5.2 LTS` users continue to see and load them—even when `publish.py` runs under Blender `5.3+`.
* **New or edited `5.3` `.blend` files** saved in Blender `5.3` automatically receive `"bl_versions": {"min": "5.3"}` in `_v1/assets-00000.json`. Blender `5.3+` clients display them normally, while `5.2 LTS` clients safely hide assets that rely on `5.3`-only nodes or features.

### Practical Rule of Thumb
* Author assets using nodes available in `5.2 LTS` inside **Blender 5.2 LTS** when you want maximum audience reach.
* Use **Blender 5.3+** freely for assets that require newer `5.3` features—the index automatically communicates the per-asset minimum version to every user's Asset Browser.
