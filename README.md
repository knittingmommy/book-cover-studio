# 🎨 Book Cover Studio (Ebook 5:8 & KDP Paperback Full Wrap)

A local, browser-based generative outpainting and typography studio built for indie authors. Turn your 3:4 or 4:5 cover artwork into a full **1600×2560 (5:8) Ebook Cover**, or turn your front cover into a complete **300 DPI Amazon KDP Paperback Wrap** with spine lettering, back-cover blurb formatting, and one-click Print-Ready PDF export.

> **✨ What's New in v1.1.1:**
> - **KDP Groundwood Paper Option (Paperback):** Added **B&W Groundwood** (`0.00235"` / page) to the built-in KDP Paperback Calculator and `.zip`/`.png` template parser alongside Cream, White, and Color paper.
> - **One-Click Send Ebook → Paperback:** Send your finished `1600×2560` ebook cover straight to the Paperback tab without exporting and re-uploading.
> - **Solid Color Back & Spine Fill (No AI Needed):** Pick a color with the swatch, paste a hex code, or use the built-in **Pick from Cover** eyedropper.
> - **Vignette Edge Softness:** Adjust the back-cover blurb vignette from a crisp hard edge (`0 px`) to an ultra-soft fade (`100 px`).
> - **Unified Dual-Tab Project Saving:** Switch between Ebook and Paperback freely—**Save Project** now saves both tabs together in one project (`📱 Ebook + 📖 Paperback`).

---

## 📸 Studio Preview

### 📱 Ebook Cover Mode (5:8 • 1600 × 2560)
![Ebook Cover Workspace](screenshots/ebook_workspace.png)

### 📖 KDP Paperback Full Wrap Mode (Official KDP Template Overlay)
![Paperback Full Wrap Workspace](screenshots/paperback_workspace.png)

### 🎛️ Sidebar Controls: KDP Calculator, Seam Blending, Back Cover Blurb & Spine Lettering
| 1. KDP Template & Placement | 2. Seam Blending & Blurb Studio | 3. Spine Lettering & Series Number |
| :---: | :---: | :---: |
| ![KDP & Position Controls](screenshots/sidebar_kdp_and_position.png) | ![Export & Blurb Controls](screenshots/sidebar_export_and_blurb.png) | ![Spine Lettering Controls](screenshots/sidebar_spine_lettering.png) |

### ✨ New in v1.1.0: Updated Controls
| 1. Send Ebook to Paperback Tab | 2. Solid Color Back & Spine Fill | 3. Vignette Edge Softness Slider |
| :---: | :---: | :---: |
| ![Send Ebook to Paperback Tab Button](screenshots/new-button-send-to-paperback-tab.png) | ![Solid Color Back & Spine Fill Controls](screenshots/new-fill-background-solid-color.png) | ![Vignette Edge Softness Slider](screenshots/new-vignette-softness-slider.png) |

---

## 🚀 Quickstart Option A: Let Your AI Set It Up For You

If you use an AI coding assistant (**Antigravity**, **Cursor**, **Claude Code**, **Windsurf**, etc.), just download or clone this repository, open the folder in your AI assistant, and paste this prompt:

> **"Please read `AGENTS.md`, set up the Python environment, install the requirements, and launch the Book Cover Studio for me."**

Your AI will automatically set everything up and give you a link to open **`http://localhost:8765`**.

### Want to customize your studio?
Because this repo includes an `AGENTS.md` blueprint, you can also ask your AI things like:
* *"Add the Google Font 'Cinzel Decorative' to the back-cover font dropdown."*
* *"Add 5.06 × 7.81 to the KDP trim size list."*
* *"Change the default spine text colors to silver and white."*

---

## 🖥️ Quickstart Option B: One-Click Launch (No AI Needed)

1. Make sure **Python 3.9+** is installed on your computer.
2. **Mac / Linux:** Double-click or run `./start_mac_linux.sh` in your terminal.
3. **Windows:** Double-click `start_windows.bat`.
4. Your browser will open to **`http://localhost:8765`**.
5. Click the **`API Key`** button in the top-right corner and paste your [OpenRouter API Key](https://openrouter.ai/keys).

---

## ✨ Features for Authors

### 📱 Mode 1: Ebook Cover Studio (5:8 • 1600 × 2560)
* **Convert 3:4 or 4:5 Art to 5:8:** Drop in artwork from Leonardo, Midjourney, or Flux and choose **Expand Top** (for title headroom), **Expand Bottom** (for author name space), or **Expand Both**.
* **Lock Original Pixels + Feathered Seam Blending:** Keeps 100% of your original character faces, lighting, and front-cover typography crisp while smoothly feathering the seam into the AI-expanded edges.
* **Partial Fine-Tune ("Keep Good Half!"):** Love the top expansion but want to re-roll the bottom? Click **🔒 Keep Top • Redo Bottom** (or vice versa), or mix-and-match the best top and bottom halves from your **Attempts History** bar at the bottom.
* **Fine-Tune Position Nudge:** Nudge your cover in 15px steps or shrink by `-2%` to rescue text from trim edges.
* **One-Click Send to Paperback:** Once your ebook cover looks right, click **📖 Send Ebook to Paperback Tab →** to drop the finished `1600×2560` cover straight onto the Paperback Full Wrap front cover (no exporting and re-uploading required), while keeping your Ebook tab intact.

### 📖 Mode 2: KDP Paperback Full Wrap Studio
* **Official KDP Template Support:** Drop your official Amazon KDP Cover Calculator `.zip` or `.png` template directly onto the page—or use the built-in KDP Calculator (Trim Size, Page Count, and Paper Type: B&W Cream, B&W Groundwood, B&W White, Standard/Premium Color).
* **Automatic Spine & Back Cover Outpainting (or Solid Color Fill):** Snaps your front cover to the right side of the wrap and either uses AI to seamlessly extend your background atmosphere across the spine and back cover, **or** fills the spine and back cover with a **Solid Color (No AI)** using a visual color swatch, hex code input, or the built-in **💉 Pick from Cover** eyedropper.
* **Back Cover Blurb & Spine Typography Studio:**
  * Format your **Hook/Tagline** and **Back Cover Blurb** with book-ready Google Fonts, custom colors, line spacing, and alignment (Left, Centered, or Full Justified).
  * Add a customizable **Readability Vignette (Scrim)** with adjustable **opacity**, **edge softness** (from a `0 px` crisp hard-edged box to a `100 px` ultra-soft feathered transition), and drop shadow behind your blurb.
  * Add **Spine Book Title**, **Spine Author Name** (automatically rotated 90° and centered on the spine), and an upright **Series Number**.
* **One-Click 300 DPI Print-Ready PDF:** Exports a print-ready `.pdf` sized to your exact KDP trim + spine + bleed dimensions (with all guide lines automatically hidden).

### 💾 Unified Project Save & Portable Backups
* Switching between the **Ebook** and **Paperback** tabs preserves both workspaces in memory.
* **Save Project** saves *both* your Ebook and Paperback tabs together (including original artwork, KDP template, typography settings, and every generated/solid-color attempt) into your local `projects/` folder (`📱 Ebook + 📖 Paperback`), or exports a portable `.coverproj.json` file.
