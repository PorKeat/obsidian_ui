# 🚀 The Ultimate DevOps Obsidian Setup

This folder contains the complete blueprint to instantly recreate your premium, IDE-like DevOps and Software Engineering workspace in any new Obsidian vault.

---

## 🤖 The AI Automation Prompt
*If you are using an AI assistant (like me), simply copy and paste the block below to have the entire vault built automatically in seconds:*

```text
Please completely overhaul my current Obsidian vault to create a premium, IDE-like DevOps and Software Engineering workspace. Perform backend modifications to my `.obsidian` folder to automatically install and configure everything.

Please execute the following 4 steps exactly as described:

### STEP 1: Install the Theme and Developer Plugins
Write and execute a Python script to query the GitHub API, download the latest releases of the following repositories, and place their `main.js`, `manifest.json`, and `styles.css` into `.obsidian/plugins/` and `.obsidian/themes/`:
1. **Theme:** `kepano/obsidian-minimal` (The ultimate edge-to-edge UI framework)
2. **Style Settings:** `mgmeyers/obsidian-style-settings` (Allows visual theme tweaking)
3. **Editing Toolbar:** `cumany/obsidian-editing-toolbar` (Floating rich-text toolbar)
4. **Omnisearch:** `scambier/obsidian-omnisearch` (MacOS Spotlight-style fuzzy search)
5. **Iconize:** `FlorianWoelki/obsidian-iconize` (SVG icons for files and folders)
6. **Excalidraw:** `zsviczian/obsidian-excalidraw-plugin` (Infinite canvas architecture whiteboarding)
7. **Dataview:** `blacksmithgu/obsidian-dataview` (Turn the vault into a SQL-queryable database)
8. **Kanban:** `mgmeyers/obsidian-kanban` (Agile sprint tracking boards)
9. **Tasks:** `obsidian-tasks-group/obsidian-tasks` (Global action-item tracking)
10. **Obsidian Git:** `denolehov/obsidian-git` (Automated GitHub backups)
11. **Calendar:** `liamcain/obsidian-calendar-plugin` (Visual calendar in the sidebar for daily tracking)
12. **Templater:** `SilentVoid13/Templater` (The ultimate engine for prototyping standard documentation and automating daily notes)

### STEP 2: Configure the App Settings
Create or overwrite `.obsidian/community-plugins.json` with a JSON array containing the exact IDs of the 12 plugins above so they are enabled immediately. 
Create or overwrite `.obsidian/appearance.json` with the following configuration to force automatic dark mode switching and enable our CSS:
{
  "cssTheme": "Minimal",
  "theme": "system",
  "enabledCssSnippets": ["devops-custom"]
}

### STEP 3: Inject the Premium IDE CSS Snippet
Create a file at `.obsidian/snippets/devops-custom.css` and populate it with the CSS snippet provided in the manual installation section below. This will overhaul the UI to include OLED True Black, use the 'Inter' and 'Fira Code' fonts, transform the file explorer into a modern IDE with automatic SVG icons, style the calendar in orange, and create the floating widget aesthetic for the right sidebar.

### STEP 4: Configure Workspace UI
Inform the user how to configure their right sidebar layout natively in the UI:
1. Close all unnecessary tabs in the right sidebar (Backlinks, Tags, Outline) so only Calendar and Local Graph (Prototype) remain.
2. Drag and drop the Local Graph tab icon below the Calendar tab to split the sidebar into a perfect 2-row layout.
```

---

## 🛠️ Manual Installation Reference

If you do not have an AI assistant, or want to do it manually, here is the exact code and configuration used to build the vault.

### 1. The Custom CSS Snippet
*Save this as `.obsidian/snippets/devops-custom.css` and enable it in Settings -> Appearance.*

```css
/* 🎨 DevOps Premium Aesthetic Snippet */

/* Import Google Fonts for a gorgeous modern look */
@import url('https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500&family=Inter:wght@400;500;600;700&display=swap');

body {
    /* 🖋️ Typography overrides */
    --font-default: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    --font-monospace: 'Fira Code', 'JetBrains Mono', Consolas, monospace;
    --font-ui: 'Inter', sans-serif;
    
    /* 🔵 Modern Blue Accent Colors (Matches our new icons!) */
    --interactive-accent: #3b82f6;
    --interactive-accent-hover: #2563eb;
    --text-accent: #3b82f6;
    --text-accent-hover: #2563eb;
    
    /* 📦 Clean up borders for a sleeker look */
    --window-border: none;
    --file-margins: 40px;
}

/* 🌑 True Black OLED Dark Mode (Perfect for Developers) */
body.theme-dark {
    --bg1: #000000;          /* True black editor background */
    --bg2: #0a0a0a;          /* Very dark gray sidebar */
    --bg3: #111111;          /* Slightly lighter gray for active items */
    --ui1: #000000;
    --ui2: #0a0a0a;
    
    /* Gorgeous neon-blue headers in dark mode */
    --h1-color: #60a5fa;
    --h2-color: #93c5fd;
    --h3-color: #bfdbfe;
    
    /* Code block refinements */
    --code-background: #0f1115;
    --code-normal: #e2e8f0;
}

/* ☀️ Crisp, High-Contrast Light Mode */
body.theme-light {
    --bg1: #ffffff;
    --bg2: #f8fafc;
    --bg3: #f1f5f9;
    
    /* Deep blue headers in light mode */
    --h1-color: #1e3a8a;
    --h2-color: #1e40af;
    --h3-color: #1d4ed8;
    
    /* Code block refinements */
    --code-background: #f1f5f9;
    --code-normal: #0f172a;
}

/* ✨ Make checkboxes look modern and pop */
input[type=checkbox]:checked {
    background-color: var(--interactive-accent);
    border-color: var(--interactive-accent);
}

/* ✨ Add subtle hover animations to all links */
a.internal-link, a.external-link {
    transition: all 0.2s ease;
}
a.internal-link:hover, a.external-link:hover {
    text-shadow: 0px 0px 8px rgba(59, 130, 246, 0.4);
}

/* 🏷️ Premium Tags (Sleek pill design like GitHub/Jira) */
.tag {
    background-color: rgba(59, 130, 246, 0.15) !important;
    color: var(--interactive-accent) !important;
    border: 1px solid rgba(59, 130, 246, 0.3) !important;
    border-radius: 6px !important;
    padding: 3px 10px !important;
    font-size: 0.85em !important;
    font-weight: 600 !important;
    text-decoration: none !important;
    transition: all 0.2s ease !important;
}
.tag:hover {
    background-color: rgba(59, 130, 246, 0.3) !important;
    box-shadow: 0 0 8px rgba(59,130,246, 0.3) !important;
}

/* 📝 Beautiful Inline File Titles (At the top of the file) */
.inline-title {
    font-weight: 800 !important;
    letter-spacing: -0.02em !important;
    background: -webkit-linear-gradient(45deg, #60a5fa, #3b82f6);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    padding-bottom: 10px !important;
    margin-bottom: 20px !important;
}
body.theme-light .inline-title {
    background: -webkit-linear-gradient(45deg, #1e3a8a, #3b82f6);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

/* 📂 Modern File Explorer (Sleek active files in the left sidebar) */
.nav-file-title, .nav-folder-title {
    border-radius: 6px !important;
    margin: 2px 8px !important;
    padding: 4px 8px !important;
    transition: background-color 0.2s ease, transform 0.1s ease;
}
.nav-file-title.is-active, .nav-folder-title.is-active {
    background-color: rgba(59, 130, 246, 0.15) !important;
    color: var(--interactive-accent) !important;
    font-weight: 600 !important;
    border-left: 3px solid #3b82f6 !important;
    border-radius: 0 6px 6px 0 !important;
}
.nav-file-title:hover, .nav-folder-title:hover {
    background-color: rgba(59, 130, 246, 0.08) !important;
    transform: translateX(2px);
}

/* --- IDE FILE EXPLORER OVERHAUL --- */

/* Vertical Indentation Guides (Like VS Code) */
.nav-folder-children {
    border-left: 1px solid rgba(255, 255, 255, 0.1);
    margin-left: 14px;
    padding-left: 4px;
}
body.theme-light .nav-folder-children {
    border-left: 1px solid rgba(0, 0, 0, 0.1);
}

/* Hide Default Arrows */
.nav-folder-collapse-indicator {
    display: none !important;
}

/* Auto-inject crisp SVG Icons based on file type */
/* 1. Folders */
.nav-folder-title-content::before {
    content: "";
    display: inline-block;
    width: 16px;
    height: 16px;
    margin-right: 8px;
    vertical-align: -3px;
    background-color: #60a5fa;
    -webkit-mask-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z'%3E%3C/path%3E%3C/svg%3E");
    -webkit-mask-size: contain;
    -webkit-mask-repeat: no-repeat;
}
.nav-folder:not(.is-collapsed) > .nav-folder-title .nav-folder-title-content::before {
    background-color: #93c5fd;
}

/* 2. Markdown Files */
.nav-file-title[data-path$=".md"] .nav-file-title-content::before {
    content: "";
    display: inline-block;
    width: 14px;
    height: 14px;
    margin-right: 8px;
    vertical-align: -2px;
    background-color: #94a3b8;
    -webkit-mask-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z'%3E%3C/path%3E%3Cpolyline points='14 2 14 8 20 8'%3E%3C/polyline%3E%3Cline x1='16' y1='13' x2='8' y2='13'%3E%3C/line%3E%3Cline x1='16' y1='17' x2='8' y2='17'%3E%3C/line%3E%3Cpolyline points='10 9 9 9 8 9'%3E%3C/polyline%3E%3C/svg%3E");
    -webkit-mask-size: contain;
    -webkit-mask-repeat: no-repeat;
}

/* 3. Image Files */
.nav-file-title[data-path$=".png"] .nav-file-title-content::before,
.nav-file-title[data-path$=".jpg"] .nav-file-title-content::before {
    content: "";
    display: inline-block;
    width: 14px;
    height: 14px;
    margin-right: 8px;
    vertical-align: -2px;
    background-color: #f472b6; /* Pink accent for images */
    -webkit-mask-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Crect x='3' y='3' width='18' height='18' rx='2' ry='2'%3E%3C/rect%3E%3Ccircle cx='8.5' cy='8.5' r='1.5'%3E%3C/circle%3E%3Cpolyline points='21 15 16 10 5 21'%3E%3C/polyline%3E%3C/svg%3E");
    -webkit-mask-size: contain;
    -webkit-mask-repeat: no-repeat;
}

/* 4. Special Highlight for README */
.nav-file-title[data-path="README.md"] .nav-file-title-content::before {
    background-color: #3b82f6; /* Bright blue for main index */
    -webkit-mask-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z'%3E%3C/path%3E%3Cpolyline points='9 22 9 12 15 12 15 22'%3E%3C/polyline%3E%3C/svg%3E");
}

/* --- FLOATING RIGHT SIDEBAR WIDGETS --- */

/* Make the sidebar container background transparent */
.workspace-split.mod-right-split .workspace-leaf {
    background-color: transparent !important;
}

/* Style the sidebar panels to look like floating cards */
.workspace-split.mod-right-split .workspace-leaf-content {
    background-color: #121212 !important; 
    border-radius: 12px !important;
    margin: 8px !important;
    border: 1px solid rgba(255,255,255,0.08) !important;
    box-shadow: 0 4px 12px rgba(0,0,0,0.5) !important;
    overflow: hidden !important;
}
body.theme-light .workspace-split.mod-right-split .workspace-leaf-content {
    background-color: #ffffff !important;
    border: 1px solid rgba(0,0,0,0.05) !important;
    box-shadow: 0 4px 12px rgba(0,0,0,0.05) !important;
}

/* Make tab headers blend in better when showing widgets */
.workspace-split.mod-right-split .workspace-tab-header-container {
    background-color: transparent !important;
    border-bottom: none !important;
    padding-top: 4px !important;
}

/* --- ORANGE CALENDAR AESTHETIC --- */
#calendar-container {
    padding: 10px;
    --color-text-title: #f97316 !important;
    --color-text-today: #f97316 !important;
    --color-dot: #f97316 !important;
    --color-background-heading: transparent !important;
    --color-background-day-empty: transparent !important;
}
/* Style the month/year header */
#calendar-container .title {
    color: #f97316 !important; /* Vibrant Orange for the Year/Month */
    font-weight: 800 !important;
    font-size: 1.2em !important;
}
/* Style today and active dates */
#calendar-container .today {
    color: #f97316 !important;
    font-weight: bold !important;
}
#calendar-container .dot {
    background-color: #f97316 !important; /* Orange dots for tasks */
}
#calendar-container .active {
    background-color: rgba(249, 115, 22, 0.15) !important;
    color: #f97316 !important;
    border-radius: 6px !important;
}

```

### 2. The Configuration Files
To bypass clicking settings manually, these two JSON arrays tell Obsidian to automatically turn on everything we downloaded.

**`.obsidian/appearance.json`**
```json
{
  "cssTheme": "Minimal",
  "theme": "system",
  "enabledCssSnippets": [
    "devops-custom"
  ]
}
```

**`.obsidian/community-plugins.json`**
```json
[
  "obsidian-style-settings",
  "editing-toolbar",
  "omnisearch",
  "obsidian-icon-folder",
  "obsidian-excalidraw-plugin",
  "dataview",
  "obsidian-kanban",
  "obsidian-tasks-plugin",
  "obsidian-git",
  "calendar",
  "templater-obsidian"
]
```
