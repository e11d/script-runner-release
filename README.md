**English** | [日本語](./README_ja.md)

# Script Runner

Script Runner is a Chrome Extension that allows you to execute JavaScript code from GitHub Gists directly in your browser tabs.

## ✨ Features

- **GitHub OAuth Integration**: Securely log in to fetch both your Public and Secret Gists.  
*(⚠️ Note: GitHub login is disabled in this beta release.)*
- **URL Importing**: Import scripts directly from any public Gist URL or fetch all scripts from a specific GitHub user without logging in.
- **Elegant UI Organization**: Automatically separates your "Personal Scripts" from "Imported" scripts.
- **Star & Hide**: Pin frequently used scripts to the top of the UI with Stars, and hide unused ones to keep your list clean.

## 📥 Installation (Beta)

Currently, Script Runner is in Beta and can be installed via Developer Mode in Chrome.

1. Download the latest `.zip` file from the [Releases](../../releases/latest) page and extract its contents to a folder on your computer.
2. Open Google Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer mode** using the toggle switch in the top right corner.
4. Click the **Load unpacked** button in the top left.
5. Select the folder where you extracted the `.zip` file.
6. The Script Runner extension is now installed! Pin it to your toolbar for easy access.

## 🛠 Script Customization (Frontmatter)

You can customize how your scripts appear inside the Script Runner UI by adding metadata to the top of your `.js` files in your GitHub Gists. 

**Format 1 (Recommended: JS Block)**
```javascript
// ---
// filename: Auto Clicker Setup
// icon: 🚀
// description: Automatically clicks the target button on screen.
// ---
console.log("hello");
```

**Format 2 (Raw YAML)**
```yaml
---
filename: Auto Clicker Setup
icon: 🚀
description: Automatically clicks the target button on screen.
---
console.log("hello");
```
*Note: Format 2 may trigger syntax warnings in the GitHub web UI, but Script Runner safely parses and strips both formats before execution.*

---

## ⚡ Progress Tracking (Optional)

For long-running scripts, you can display a progress status bar at the bottom of the extension UI.

To use this feature, call `window.gistrun?.updateProgress(current, total)` inside your script. Since this API is injected by Script Runner at runtime and does not exist in standard browser environments, make sure to use optional chaining (`?.`) to prevent reference errors.

**Example**:
```javascript
const total = 50;
for (let i = 1; i <= total; i++) {
  // Perform some work...
  await new Promise(resolve => setTimeout(resolve, 100));

  // Update progress (e.g., 3 / 50)
  window.gistrun?.updateProgress(i, total);
}
```
*Note: Scripts that do not call this API will still execute normally without showing the progress bar.*

---
**Disclaimer**: Executing arbitrary JavaScript from the internet can be dangerous. Only import and run scripts from sources you trust.
