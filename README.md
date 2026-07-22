# 📦 Amphora Assets Hub

Supplemental binaries and community-verified runtimes for [Amphora](https://github.com/itsmeyessir/amphora).

## 🚀 Purpose & Significance
This repository serves as a high-speed Content Delivery Network (CDN) for heavy assets used by the Amphora desktop application. 

### Why this exists:
1. **Stability:** Certain community-verified builds (like the Legacy Steam foundation) are not available on official GitHub releases. 
2. **Performance:** By hosting these on a GitHub-backed CDN, we ensure users get maximum download speeds compared to community mirrors.
3. **Legal Compliance:** We do not bundle these large binaries inside the main application source code to keep the core repository clean and lightweight.

---

## 🛠 Asset Registry

### 1. Legacy Steam Runtime (v1.0.0)
A "frozen" foundational build of the Steam legacy client (May 2024). This version is critical for bypassing the `steamwebhelper` black-screen errors common in newer Wine-based setups.

* **Status:** Verified Stable
* **Source:** Community provided
* **Attribution:** Special thanks to **MikeTheTech** for providing and verifying the original frozen build foundation.
* **MikeTheTech Channel:** [Visit YouTube](https://www.youtube.com/@mikethetech)

### 2. Wine 10.0 UI Engine (v1.1.0)
Wine 10.0 stable (Homebrew `wine-stable` 10.0_3) built with **wined3d/OpenGL** `d3d11.dll`. Required as the UI engine for Amphora — drives Steam's CEF browser rendering without crashing (unlike newer Wine staging builds that ship D3DMetal).

* **Status:** Verified Stable
* **Source:** Homebrew `wine-stable` formula — official WineHQ stable release
* **Why 10.0:** Wine 11.x staging bundles D3DMetal which crashes CEF's `cross-process swapchain`. Wine 10.0's wined3d fallback lets CEF use SwiftShader, enabling full browser rendering.

---

## ⚖️ License
The metadata and scripts in this repository are licensed under the **MIT License**. The binaries linked in the "Releases" section belong to their respective owners and are redistributed under their own terms.

### Wine (LGPL v2.1+)
The Wine 10.0 binary is distributed under the **GNU Lesser General Public License v2.1 or later**. Source code is available at [gitlab.winehq.org/wine/wine](https://gitlab.winehq.org/wine/wine). You may modify and reverse-engineer this software in accordance with the LGPL. No proprietary modifications have been made — this is a verbatim build of the official `wine-stable` 10.0 release.

### Valve / Steam Acknowledgment
The Legacy Steam Runtime binary is an **unmodified copy** of Valve Corporation's Steam client, preserved at a specific version (May 2024) for Wine interoperability purposes. Steam is a trademark of Valve Corporation. This redistribution is provided solely for **compatibility and educational purposes** — it enables users to run legally purchased games they already own. No modification, reverse engineering, or DRM circumvention is performed on Valve's software. If you are a rights holder and wish this asset removed, please open an issue.
