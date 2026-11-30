# 🔮 Augury 3D Asset Library

A curated remote asset library for **Blender 5.2+** (`5.2 LTS`, `5.3`, and newer) featuring procedural materials, Geometry Node toolkits, and production-ready assets streamed directly from GitHub Pages.

> **Live Web Catalog:** [https://augury-b.github.io/blender-assets/](https://augury-b.github.io/blender-assets/)

---

## 🚀 Quick Setup

Connect the remote library directly in Blender in 3 quick steps:

1. In Blender **5.2+**, go to **Edit → Preferences → Asset Libraries**.
2. Click the **`+`** icon and select **Add Remote Asset Library**.
3. Configure the library settings:
   * **Name:** `Augury Assets`
   * **URL:** `https://augury-b.github.io/blender-assets/`

Open the **Asset Browser** (`Shift + F1`) and select **Augury Assets** from the library dropdown.

---

## ⚙️ Import Behavior: Pre-Configured for `Append`

Assets in this library are stamped with `preferred_import_method = APPEND`.

* Leaving your Asset Browser header on **Follow Asset or Preferences** (or **Append**) drops an independent, editable copy of shader graphs, Geometry Node trees, and datablocks into your scene.

---

## 📂 Included Categories

* **Shaders (`Materials` & `Node Groups`):** Stylized/NPR and photoreal procedural surface shaders and reusable shader node groups.
* **Geometry Nodes (`Selectors`, `Generators`, `Deformers`):** Parametric rigs, procedural asset generators, and modifier setups.
* **Models:** Production props and assemblies with packed dependencies.
* **Compositor (`Node Groups`):** Reusable compositing effects and utilities.

---

## 🌐 Want to Make Your Own?

Want to host your own free Blender 5.2+ Remote Asset Library on GitHub Pages? Check out the starter template repository:

👉 **[augury-b/blender-remote-template](https://github.com/augury-b/blender-remote-template)** — click **"Use this template"** and follow the quick start guide to set up your own library in minutes.
