# 緯創文件比對網頁版 (Wistron Document Compare Web Edition) - V1.00.20

A lightweight, single-file web clone of **Wistron Compare** built with pure HTML, CSS, and JavaScript. Designed to be deployed directly on **GitHub Pages** with zero build tools or backend required.

## Features
- **Text Compare**: Side-by-side LCS-based diff with line-level and character-level inline highlighting.
- **Trilingual UI (`繁體中文 / 简体中文 / English`)**: Quick language selector on the right side of the toolbar supporting Traditional Chinese, Simplified Chinese, and English (persisted via `localStorage`).
- **Drag & Drop Compare (Files & Folders)**: Drag 1 file/folder onto the left or right half of the window, or drag 2 files/folders together to load both sides and compare instantly in Text Compare or Folder Compare.
- **Bi-directional Merge & Copy Selection**: Copy selected text to the Left or Right pane (keeping source intact and undoable), or copy the entire file between panes using the toolbar buttons.
- **Overview Minimap**: Visual diff marker bar on the left edge with click-to-jump navigation.
- **Folder Compare**: Load local folders via `Browse Folder...`, view comparison symbols (`=`, `≠`, `<`, `>`), and double-click any file to open it in Text Compare.
- **Keyboard Shortcuts**:
  - `F7`: Next difference
  - `Shift + F7`: Previous difference
  - `Ctrl + E`: Toggle Edit Mode
  - `Ctrl + Z`: Undo last edit or copy action (in View Mode)

## How to Deploy on GitHub Pages
1. Create a new repository on GitHub (e.g., `webcompare`).
2. Upload `index.html`, `README.md`, and `.nojekyll` to the root of the repository (`main` branch).
3. Go to **Settings** → **Pages**.
4. Under **Build and deployment** → **Source**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
5. Wait ~1 minute and open `https://<your-username>.github.io/<repo-name>/`.

## Contact
- **Email**: Simon_YC_Chen@wistron.com
