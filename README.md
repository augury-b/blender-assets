# 🔮 Augury 3D Asset Library

A curated remote asset library for **Blender 5.2+** (`5.2 LTS`, `5.3`, and newer) featuring procedural materials, Geometry Node toolkits, compositor node groups, and production-ready assets streamed directly from GitHub Pages.

> **Live Web Catalog:** [https://augury-b.github.io/blender-assets/](https://augury-b.github.io/blender-assets/)

---

## 🚀 Quick Setup (For Blender Users)

Connect the remote library directly in Blender in 3 quick steps:

1. In Blender **5.2+**, go to **Edit → Preferences → Asset Libraries**.
2. Click the **`+`** icon and select **Add Remote Asset Library**.
3. Configure the library settings:
   * **Name:** `Augury Assets`
   * **URL:** `https://augury-b.github.io/blender-assets/`

Open the **Asset Browser** (`Shift + F1`) and choose **Augury Assets** from the library dropdown.

---

## ⚙️ Import Behavior: Pre-Configured for `Append`

Assets in this library are stamped with `preferred_import_method = APPEND` in their asset metadata.

* If your Asset Browser header is left on **Follow Preferences** (or set to **Append**), dragging an asset into your scene creates an independent, fully editable copy of its shader graphs, Geometry Node trees, and datablocks.
* You can inspect, tweak exposed sliders, and save your project without relying on external linked library paths.

---

## 📂 Included Categories

* **Shaders (`Materials` & `Node Groups`):** Stylized/NPR and photoreal procedural surface shaders and reusable shader node groups.
* **Geometry Nodes (`Selectors`, `Generators`, `Deformers`):** Parametric rigs, procedural asset generators, and modifier setups.
* **Models:** Production props and assemblies with packed dependencies.
* **Compositor (`Node Groups`):** Reusable compositing effects and utilities.

---

## 🛠️ Maintainer Workflow

Add or edit `.blend` files under `assets/`, mark datablocks as assets in Blender, and run:

```bash
python publish.py
```

### Useful Flags

* `python publish.py --build-only` — Update metadata (only if changed), regenerate `_v1/` JSON indexes and `.webp` thumbnails, and validate everything locally without committing or pushing.
* `python publish.py --reclassify` — Re-run keyword catalog routing even for assets already assigned to a specific catalog.
* `python publish.py --pack-external` — Automatically pack any unpacked external images, fonts, or sounds into their `.blend` files.
* `python publish.py --prefer-lts` — Prefer the newest installed Blender LTS release (e.g., `5.2 LTS`) over newer non-LTS releases (`5.3+`).
* `python publish.py --blender-version 5.3` or `--blender <path>` — Target a specific Blender installation (`BLENDER_BIN` env var is also supported).
* `python publish.py --validate` — Verify `.nojekyll`, JSON schemas, SHA-256 hashes, thumbnails, and `.blend` coverage without launching Blender (also runs in GitHub Actions).

In VS Code, press `Ctrl + Shift + B` to publish or select **Build Asset Library (Local Only)** / **Validate Asset Library Index** from the command palette.

---

## 🌐 Want to Host Your Own Remote Asset Library?

This repository is Augury's live, customized production library. If you want a clean starter template to publish your own Blender 5.2+ asset library on GitHub Pages, use the companion template repository:

👉 **[augury-b/blender-remote-template](https://github.com/augury-b/blender-remote-template)**

For a deeper explanation of how these two repositories relate, how the publishing pipeline works, and how Blender `5.2 LTS` vs `5.3+` compatibility is handled, see **[ARCHITECTURE.md](ARCHITECTURE.md)**.
