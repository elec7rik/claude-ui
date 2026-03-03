# Claude Local Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build `claude-local.html` — a single-file, no-build, self-hosted Claude chat UI that calls the Anthropic API directly from the browser.

**Architecture:** Module object pattern (App, Store, UI, API, Renderer) in vanilla JS. Static HTML shell with CSS custom properties. All persistence via localStorage/sessionStorage. Streaming via ReadableStream SSE parsing.

**Tech Stack:** HTML5, CSS3, Vanilla JS (ES2020+), marked.js 9.1.6 (cdnjs), highlight.js 11.9.0 (cdnjs), Google Fonts (Sora, Lora, JetBrains Mono).

---

### Task 1: File scaffold with CSS foundation

**Files:**
- Create: `claude-local.html`

**Step 1: Create the file**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Self-hosted Claude chat interface">
  <meta name="theme-color" content="#0e0e10">
  <title>Claude Local</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Sora:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500&family=Lora:ital,wght@0,400;0,500;1,400&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/github-dark.min.css">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/marked/9.1.6/marked.min.js"></script>
  <style>
    :root {
      --bg:          #0e0e10;
      --bg2:         #16161a;
      --bg3:         #1e1e24;
      --bg4:         #26262e;
      --border:      #2a2a34;
      --accent:      #d4a853;
      --accent-dim:  rgba(212,168,83,0.15);
      --accent-dim2: rgba(212,168,83,0.08);
      --text:        #e8e8ec;
      --text2:       #9898a8;
      --text3:       #5a5a6a;
      --text-red:    #f87171;
      --red-dim:     rgba(248,113,113,0.12);
      --sidebar-w:   260px;
      --topbar-h:    52px;
      --radius:      9px;
      --radius-sm:   6px;
      --radius-xs:   4px;
      --transition:  150ms ease;
      --font-ui:     'Sora', sans-serif;
      --font-serif:  'Lora', serif;
      --font-mono:   'JetBrains Mono', monospace;
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    html, body {
      height: 100%;
      font-family: var(--font-ui);
      font-size: 14px;
      color: var(--text);
      background: var(--bg);
      -webkit-font-smoothing: antialiased;
    }

    button { cursor: pointer; border: none; background: none; font-family: inherit; color: inherit; }
    input, textarea, select { font-family: inherit; color: inherit; }
    a { color: var(--accent); text-decoration: none; }
    a:hover { text-decoration: underline; }
    svg { display: block; flex-shrink: 0; }

    ::-webkit-scrollbar { width: 5px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: var(--bg4); border-radius: 10px; }
    ::-webkit-scrollbar-thumb:hover { background: var(--text3); }
  </style>
</head>
<body>
</body>
</html>
```

**Step 2: Open in browser and verify**

Open `claude-local.html`. Expected: black page, no console errors, Sora/Lora/JetBrains Mono loading in Network tab.

**Step 3: Commit**
```bash
git init
git add claude-local.html
git commit -m "feat: scaffold HTML file with CSS foundation and custom properties"
```

---

### Task 2: Layout + sidebar HTML/CSS

**Files:**
- Modify: `claude-local.html` — add body layout and sidebar

**Step 1: Add layout HTML inside `<body>`**

```html
<div id="app">

  <!-- SIDEBAR -->
  <aside id="sidebar">
    <div class="sidebar-header">
      <div class="logo-mark">C</div>
      <div class="logo-text">
        <span class="logo-name">Claude Local</span>
        <span class="logo-sub">Self-Hosted</span>
      </div>
    </div>

    <button id="btn-new-conv" class="btn-new-conv">
      <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><path d="M7 1v12M1 7h12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>
      New conversation
    </button>

    <div class="history-section">
      <div class="section-label">History</div>
      <div id="conv-list" class="conv-list"></div>
    </div>

    <div class="sidebar-footer">
      <button class="sidebar-btn" id="btn-sidebar-settings">
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none"><path d="M8 10a2 2 0 100-4 2 2 0 000 4z" stroke="currentColor" stroke-width="1.3"/><path d="M13.3 6.1l-.9-.5a5.2 5.2 0 000-1.2l.9-.5a.5.5 0 00.2-.7l-1-1.7a.5.5 0 00-.7-.2l-.9.5a5 5 0 00-1-.6V.8a.5.5 0 00-.5-.5H7.6a.5.5 0 00-.5.5v1a5 5 0 00-1 .6l-.9-.5a.5.5 0 00-.7.2l-1 1.7a.5.5 0 00.2.7l.9.5a5.2 5.2 0 000 1.2l-.9.5a.5.5 0 00-.2.7l1 1.7a.5.5 0 00.7.2l.9-.5a5 5 0 001 .6v1a.5.5 0 00.5.5h2a.5.5 0 00.5-.5v-1a5 5 0 001-.6l.9.5a.5.5 0 00.7-.2l1-1.7a.5.5 0 00-.2-.7z" stroke="currentColor" stroke-width="1.3"/></svg>
        Settings
      </button>
      <button class="sidebar-btn" id="btn-sidebar-sysprompt">
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none"><rect x="2" y="2" width="12" height="12" rx="2" stroke="currentColor" stroke-width="1.3"/><path d="M5 5.5h6M5 8h6M5 10.5h4" stroke="currentColor" stroke-width="1.3" stroke-linecap="round"/></svg>
        System Prompt
      </button>
      <button class="sidebar-btn" id="btn-incognito">
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none"><circle cx="8" cy="6" r="3" stroke="currentColor" stroke-width="1.3"/><path d="M2 13c0-3.3 2.7-6 6-6s6 2.7 6 6" stroke="currentColor" stroke-width="1.3" stroke-linecap="round"/><path d="M11 3l2-2M12 3l-2-2" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/></svg>
        Incognito
      </button>
      <button class="sidebar-btn sidebar-btn--danger" id="btn-clear-history">
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none"><path d="M2 4h12M5 4V3a1 1 0 011-1h4a1 1 0 011 1v1M13 4l-.8 9a1 1 0 01-1 .9H4.8a1 1 0 01-1-.9L3 4" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"/><path d="M6.5 7.5v4M9.5 7.5v4" stroke="currentColor" stroke-width="1.3" stroke-linecap="round"/></svg>
        Clear history
      </button>
    </div>
  </aside>

  <!-- MAIN CONTENT -->
  <div id="main-content">
    <!-- topbar, chat, input added in next tasks -->
  </div>

</div>
```

**Step 2: Add sidebar + layout CSS inside `<style>`**

```css
/* === LAYOUT === */
#app { display: flex; height: 100vh; overflow: hidden; }

/* === SIDEBAR === */
#sidebar {
  width: var(--sidebar-w);
  min-width: var(--sidebar-w);
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--bg2);
  border-right: 1px solid var(--border);
  overflow: hidden;
  flex-shrink: 0;
  transition: width 200ms ease, min-width 200ms ease, transform 200ms ease;
}
#sidebar.collapsed { width: 0; min-width: 0; }

.sidebar-header {
  display: flex; align-items: center; gap: 10px;
  padding: 18px 16px 14px;
  border-bottom: 1px solid var(--border);
  flex-shrink: 0;
}
.logo-mark {
  width: 28px; height: 28px; border-radius: 7px;
  background: linear-gradient(135deg, #e6b96b, #c49040);
  display: flex; align-items: center; justify-content: center;
  font-weight: 600; font-size: 13px; color: #1a1208;
  box-shadow: 0 0 40px rgba(212,168,83,0.15);
  flex-shrink: 0;
}
.logo-text { display: flex; flex-direction: column; gap: 1px; }
.logo-name { font-size: 13px; font-weight: 600; letter-spacing: 0.01em; color: var(--text); }
.logo-sub { font-size: 9px; font-weight: 500; letter-spacing: 0.1em; text-transform: uppercase; color: var(--text3); }

.btn-new-conv {
  display: flex; align-items: center; gap: 8px;
  width: calc(100% - 24px); margin: 12px auto 0;
  padding: 9px 14px;
  border: 1px dashed var(--border); border-radius: var(--radius-sm);
  background: transparent; color: var(--text2);
  font-size: 13px; font-weight: 500;
  transition: all var(--transition);
  white-space: nowrap; flex-shrink: 0;
}
.btn-new-conv:hover { border-color: var(--accent); color: var(--accent); }

.history-section { flex: 1; display: flex; flex-direction: column; overflow: hidden; padding-top: 16px; }
.section-label { font-size: 10px; font-weight: 600; letter-spacing: 0.12em; text-transform: uppercase; color: var(--text3); padding: 0 16px 8px; flex-shrink: 0; }

.conv-list { flex: 1; overflow-y: auto; padding: 0 8px; }
.conv-item {
  display: flex; align-items: center; gap: 8px;
  padding: 7px 8px; border-radius: var(--radius-sm);
  cursor: pointer; position: relative;
  transition: background var(--transition);
}
.conv-item:hover { background: var(--bg3); }
.conv-item.active { background: var(--bg3); box-shadow: inset 2px 0 0 var(--accent); }
.conv-item-icon { color: var(--text3); flex-shrink: 0; }
.conv-item-title { flex: 1; font-size: 13px; color: var(--text2); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.conv-item.active .conv-item-title { color: var(--text); }
.conv-item-delete { opacity: 0; transition: opacity var(--transition); color: var(--text3); border-radius: var(--radius-xs); padding: 2px; }
.conv-item-delete:hover { color: var(--text-red); }
.conv-item:hover .conv-item-delete { opacity: 1; }

.sidebar-footer { border-top: 1px solid var(--border); padding: 8px; display: flex; flex-direction: column; gap: 2px; flex-shrink: 0; }
.sidebar-btn { display: flex; align-items: center; gap: 9px; width: 100%; padding: 8px 10px; border-radius: var(--radius-sm); font-size: 13px; color: var(--text2); transition: all var(--transition); text-align: left; white-space: nowrap; }
.sidebar-btn:hover { background: var(--bg3); color: var(--text); }
.sidebar-btn--danger:hover { background: var(--red-dim); color: var(--text-red); }
.sidebar-btn.active { color: var(--accent); }

#main-content { flex: 1; display: flex; flex-direction: column; overflow: hidden; min-width: 0; }
```

**Step 3: Verify**

Expected: two-column layout, sidebar visible with logo mark ("C" in gold gradient), four footer buttons, "HISTORY" section label.

**Step 4: Commit**
```bash
git add claude-local.html
git commit -m "feat: add layout structure and sidebar HTML/CSS"
```

---

### Task 3: Topbar HTML/CSS

**Files:**
- Modify: `claude-local.html` — add topbar inside `#main-content`

**Step 1: Replace `<!-- topbar, chat, input added in next tasks -->` with:**

```html
<!-- TOPBAR -->
<div id="topbar">
  <button id="btn-hamburger" class="topbar-btn" title="Toggle sidebar">
    <svg width="18" height="18" viewBox="0 0 18 18" fill="none"><path d="M2 4.5h14M2 9h14M2 13.5h14" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>
  </button>
  <div id="conv-title-wrap">
    <span id="conv-title" class="conv-title">New conversation</span>
    <input id="conv-title-input" class="conv-title-input" type="text" maxlength="80" style="display:none">
  </div>
  <div id="incognito-badge" class="incognito-badge" style="display:none">
    <svg width="12" height="12" viewBox="0 0 12 12" fill="none"><circle cx="6" cy="6" r="5" stroke="currentColor" stroke-width="1.3"/><path d="M4 4l4 4M8 4l-4 4" stroke="currentColor" stroke-width="1.3" stroke-linecap="round"/></svg>
    Incognito
  </div>
  <div class="topbar-right">
    <select id="model-select" class="model-select">
      <option value="claude-sonnet-4-6">Sonnet 4.6</option>
      <option value="claude-opus-4-6">Opus 4.6</option>
      <option value="claude-haiku-4-5-20251001">Haiku 4.5</option>
    </select>
    <button id="btn-topbar-settings" class="topbar-btn" title="Settings">
      <svg width="16" height="16" viewBox="0 0 16 16" fill="none"><path d="M8 10a2 2 0 100-4 2 2 0 000 4z" stroke="currentColor" stroke-width="1.3"/><path d="M13.3 6.1l-.9-.5a5.2 5.2 0 000-1.2l.9-.5a.5.5 0 00.2-.7l-1-1.7a.5.5 0 00-.7-.2l-.9.5a5 5 0 00-1-.6V.8a.5.5 0 00-.5-.5H7.6a.5.5 0 00-.5.5v1a5 5 0 00-1 .6l-.9-.5a.5.5 0 00-.7.2l-1 1.7a.5.5 0 00.2.7l.9.5a5.2 5.2 0 000 1.2l-.9.5a.5.5 0 00-.2.7l1 1.7a.5.5 0 00.7.2l.9-.5a5 5 0 001 .6v1a.5.5 0 00.5.5h2a.5.5 0 00.5-.5v-1a5 5 0 001-.6l.9.5a.5.5 0 00.7-.2l1-1.7a.5.5 0 00-.2-.7z" stroke="currentColor" stroke-width="1.3"/></svg>
    </button>
  </div>
</div>

<!-- CHAT AREA -->
<div id="chat-area">
  <!-- added in next tasks -->
</div>
```

**Step 2: Add topbar CSS:**

```css
/* === TOPBAR === */
#topbar {
  height: var(--topbar-h); display: flex; align-items: center; gap: 10px;
  padding: 0 12px 0 10px;
  border-bottom: 1px solid var(--border);
  background: var(--bg); flex-shrink: 0;
}
.topbar-btn {
  width: 32px; height: 32px; display: flex; align-items: center; justify-content: center;
  border-radius: var(--radius-sm); color: var(--text2);
  transition: all var(--transition); flex-shrink: 0;
}
.topbar-btn:hover { background: var(--bg3); color: var(--text); }

#conv-title-wrap { flex: 1; min-width: 0; overflow: hidden; }
.conv-title { font-size: 14px; font-weight: 500; color: var(--text); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; display: block; cursor: default; }
.conv-title-input { background: transparent; border: none; border-bottom: 1px solid var(--accent); outline: none; font-size: 14px; font-weight: 500; color: var(--text); width: 100%; padding: 1px 0; }

.incognito-badge {
  display: flex; align-items: center; gap: 5px;
  padding: 3px 8px; border-radius: 20px;
  background: var(--red-dim); border: 1px solid rgba(248,113,113,0.25);
  color: var(--text-red); font-size: 11px; font-weight: 500; letter-spacing: 0.02em;
  flex-shrink: 0;
}

.topbar-right { display: flex; align-items: center; gap: 4px; flex-shrink: 0; }
.model-select {
  background: var(--bg3); border: 1px solid var(--border); border-radius: var(--radius-sm);
  padding: 5px 8px; font-size: 12px; font-weight: 500; color: var(--text2);
  cursor: pointer; transition: all var(--transition); outline: none;
}
.model-select:hover, .model-select:focus { border-color: var(--accent); color: var(--text); }

#chat-area { flex: 1; display: flex; flex-direction: column; overflow: hidden; }
```

**Step 3: Verify**

Expected: topbar with hamburger, "New conversation" title, model selector (Sonnet 4.6 default), settings icon.

**Step 4: Commit**
```bash
git add claude-local.html
git commit -m "feat: add topbar HTML/CSS"
```

---

### Task 4: Chat area HTML/CSS — welcome screen + message structure

**Files:**
- Modify: `claude-local.html` — add chat messages area and welcome screen

**Step 1: Replace `<!-- added in next tasks -->` inside `#chat-area` with:**

```html
<div id="chat-messages">
  <div id="welcome-screen">
    <div class="welcome-logo">C</div>
    <h1 class="welcome-title">Claude Local</h1>
    <p class="welcome-desc">A private, self-hosted interface to Claude.<br>Your API key stays in this browser tab.</p>
    <div class="suggestions">
      <button class="suggestion-card" data-prompt="Write a professional email to a client explaining a project delay and proposing a revised timeline.">
        <span class="sug-label">Write</span>
        <span class="sug-desc">Draft a professional email explaining a project delay</span>
      </button>
      <button class="suggestion-card" data-prompt="Write a Python function that parses a JSON config file and validates required fields, raising helpful errors.">
        <span class="sug-label">Code</span>
        <span class="sug-desc">Python function to parse and validate a JSON config</span>
      </button>
      <button class="suggestion-card" data-prompt="Analyse the trade-offs between REST and GraphQL APIs for a new product with complex relational data.">
        <span class="sug-label">Analyse</span>
        <span class="sug-desc">REST vs GraphQL trade-offs for complex relational data</span>
      </button>
      <button class="suggestion-card" data-prompt="Brainstorm ten unconventional marketing strategies for a developer tool targeting indie hackers.">
        <span class="sug-label">Brainstorm</span>
        <span class="sug-desc">Ten unconventional marketing ideas for a dev tool</span>
      </button>
    </div>
  </div>
</div>
```

**Step 2: Add chat area CSS:**

```css
/* === CHAT AREA === */
#chat-messages {
  flex: 1; overflow-y: auto; padding: 24px 16px;
  display: flex; flex-direction: column;
}

/* === WELCOME SCREEN === */
#welcome-screen {
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  flex: 1; padding: 40px 16px; text-align: center; gap: 12px;
}
.welcome-logo {
  width: 48px; height: 48px; border-radius: 12px;
  background: linear-gradient(135deg, #e6b96b, #c49040);
  display: flex; align-items: center; justify-content: center;
  font-weight: 600; font-size: 22px; color: #1a1208;
  box-shadow: 0 0 40px rgba(212,168,83,0.15);
  margin-bottom: 4px;
}
.welcome-title { font-size: 22px; font-weight: 600; color: var(--text); letter-spacing: -0.02em; }
.welcome-desc { font-size: 14px; color: var(--text2); line-height: 1.6; max-width: 340px; }
.suggestions { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 20px; max-width: 560px; width: 100%; }
.suggestion-card {
  display: flex; flex-direction: column; align-items: flex-start; gap: 4px;
  padding: 14px 16px;
  background: var(--bg2); border: 1px solid var(--border); border-radius: var(--radius);
  text-align: left; transition: all var(--transition);
}
.suggestion-card:hover { background: var(--bg3); border-color: var(--accent); }
.sug-label { font-size: 13px; font-weight: 600; color: var(--text); }
.sug-desc { font-size: 12px; color: var(--text2); line-height: 1.5; }

/* === MESSAGES === */
.message-container { max-width: 780px; width: 100%; margin: 0 auto; display: flex; flex-direction: column; }
.message {
  display: flex; gap: 12px;
  padding: 16px 0; border-bottom: 1px solid var(--border);
  animation: fadeUp 200ms ease both;
  position: relative;
}
.message:last-child { border-bottom: none; }

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}

.message-avatar {
  width: 30px; height: 30px; border-radius: 7px;
  display: flex; align-items: center; justify-content: center;
  font-size: 12px; font-weight: 600; flex-shrink: 0; margin-top: 1px;
}
.message-avatar.user { background: var(--bg4); color: var(--text2); }
.message-avatar.assistant { background: linear-gradient(135deg, #e6b96b, #c49040); color: #1a1208; }

.message-body { flex: 1; min-width: 0; }
.message-header { display: flex; align-items: center; gap: 8px; margin-bottom: 6px; }
.message-role { font-size: 12px; font-weight: 600; color: var(--text2); text-transform: capitalize; }
.message-ts { font-family: var(--font-mono); font-size: 10px; color: var(--text3); }

.message-content { font-size: 14px; line-height: 1.65; color: var(--text); }
.message-content.assistant-content { font-family: var(--font-serif); font-size: 15px; line-height: 1.75; }

/* Prose styles within messages */
.message-content p { margin-bottom: 0.75em; }
.message-content p:last-child { margin-bottom: 0; }
.message-content ul, .message-content ol { padding-left: 1.4em; margin-bottom: 0.75em; }
.message-content li { margin-bottom: 0.25em; }
.message-content h1, .message-content h2, .message-content h3 { font-family: var(--font-ui); font-weight: 600; margin: 1em 0 0.5em; color: var(--text); }
.message-content h1 { font-size: 1.3em; }
.message-content h2 { font-size: 1.15em; }
.message-content h3 { font-size: 1.05em; }
.message-content code:not(pre code) { font-family: var(--font-mono); font-size: 0.85em; background: var(--bg4); border: 1px solid var(--border); border-radius: 3px; padding: 1px 5px; }
.message-content blockquote { border-left: 3px solid var(--border); padding-left: 12px; color: var(--text2); margin: 0.5em 0; }
.message-content table { border-collapse: collapse; width: 100%; margin: 0.75em 0; font-family: var(--font-ui); font-size: 13px; }
.message-content th, .message-content td { border: 1px solid var(--border); padding: 6px 10px; text-align: left; }
.message-content th { background: var(--bg3); font-weight: 600; }
.message-content a { color: var(--accent); }

/* Code blocks */
.code-block-wrap { border-radius: var(--radius-sm); overflow: hidden; border: 1px solid var(--border); margin: 0.75em 0; font-family: var(--font-mono); }
.code-block-header { display: flex; align-items: center; justify-content: space-between; padding: 6px 12px; background: #161b22; border-bottom: 1px solid var(--border); }
.code-lang { font-family: var(--font-mono); font-size: 11px; font-weight: 500; color: var(--text3); text-transform: lowercase; }
.code-copy-btn { font-family: var(--font-mono); font-size: 11px; color: var(--text3); padding: 2px 6px; border-radius: 3px; transition: all var(--transition); }
.code-copy-btn:hover { background: var(--bg4); color: var(--text); }
.code-block-wrap pre { margin: 0 !important; border-radius: 0 !important; border: none !important; }
.code-block-wrap pre code { font-size: 13px !important; line-height: 1.6 !important; }

/* Message copy action */
.message-actions { display: none; margin-top: 8px; }
.message:hover .message-actions { display: flex; }
.msg-copy-btn { font-size: 12px; color: var(--text3); padding: 3px 8px; border: 1px solid var(--border); border-radius: var(--radius-xs); transition: all var(--transition); }
.msg-copy-btn:hover { color: var(--text); border-color: var(--text3); }

/* Typing indicator */
.typing-indicator { display: flex; gap: 5px; align-items: center; padding: 4px 0; }
.typing-dot { width: 7px; height: 7px; border-radius: 50%; background: var(--accent); animation: pulse 1.2s infinite; }
.typing-dot:nth-child(2) { animation-delay: 0.2s; }
.typing-dot:nth-child(3) { animation-delay: 0.4s; }
@keyframes pulse {
  0%, 80%, 100% { opacity: 0.3; transform: scale(0.85); }
  40%            { opacity: 1;   transform: scale(1); }
}

/* Error message */
.message-error { color: var(--text-red); background: var(--red-dim); border: 1px solid rgba(248,113,113,0.2); border-radius: var(--radius-sm); padding: 10px 14px; font-size: 13px; font-family: var(--font-ui); }
```

**Step 3: Verify**

Expected: Welcome screen centered, 2×2 suggestion grid, "C" logo mark. No emojis.

**Step 4: Commit**
```bash
git add claude-local.html
git commit -m "feat: add chat area HTML/CSS with welcome screen and message structure"
```

---

### Task 5: Input area HTML/CSS

**Files:**
- Modify: `claude-local.html` — add input area after `#chat-messages`, inside `#chat-area`

**Step 1: Add input area HTML:**

```html
<div id="input-area">
  <div id="input-container" class="input-container">
    <textarea
      id="chat-input"
      class="chat-input"
      placeholder="Message Claude..."
      rows="1"
      maxlength="200000"
    ></textarea>
    <div class="input-controls">
      <button id="btn-send" class="btn-send" title="Send (Enter)">
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none"><path d="M8 13V3M3.5 7.5L8 3l4.5 4.5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg>
      </button>
      <button id="btn-stop" class="btn-stop" style="display:none" title="Stop generation">
        <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><rect x="3" y="3" width="8" height="8" rx="1.5" stroke="currentColor" stroke-width="1.5"/></svg>
      </button>
    </div>
    <div class="input-footer">
      <button id="btn-sysprompt-input" class="input-footer-btn" title="Set system prompt">
        <svg width="13" height="13" viewBox="0 0 13 13" fill="none"><rect x="1.5" y="1.5" width="10" height="10" rx="1.5" stroke="currentColor" stroke-width="1.2"/><path d="M4 4.5h5M4 6.5h5M4 8.5h3" stroke="currentColor" stroke-width="1.2" stroke-linecap="round"/></svg>
        System prompt
      </button>
      <div class="input-footer-right">
        <span id="char-count" class="char-count">0</span>
        <span class="kbd-hint">Enter to send · Shift+Enter for newline</span>
      </div>
    </div>
  </div>
</div>
```

**Step 2: Add input area CSS:**

```css
/* === INPUT AREA === */
#input-area { padding: 12px 16px 16px; background: var(--bg); border-top: 1px solid var(--border); flex-shrink: 0; }
.input-container {
  max-width: 780px; margin: 0 auto;
  background: var(--bg2); border: 1px solid var(--border); border-radius: 10px;
  padding: 10px 10px 8px;
  transition: border-color var(--transition), box-shadow var(--transition);
}
.input-container:focus-within {
  border-color: var(--accent);
  box-shadow: 0 0 0 1px var(--accent-dim), 0 0 20px var(--accent-dim);
}
.chat-input {
  width: 100%; background: transparent; border: none; outline: none;
  resize: none; font-size: 14px; line-height: 1.6; color: var(--text);
  padding: 2px 4px; min-height: 28px; max-height: 220px; overflow-y: auto;
}
.chat-input::placeholder { color: var(--text3); }

.input-controls { display: flex; justify-content: flex-end; gap: 6px; margin-top: 6px; }
.btn-send { width: 34px; height: 34px; border-radius: var(--radius-sm); background: var(--accent); color: #1a1208; display: flex; align-items: center; justify-content: center; transition: all var(--transition); }
.btn-send:hover { background: #e6b96b; }
.btn-send:disabled { opacity: 0.4; cursor: not-allowed; }
.btn-stop { width: 34px; height: 34px; border-radius: var(--radius-sm); border: 1px solid var(--border); color: var(--text2); display: flex; align-items: center; justify-content: center; transition: all var(--transition); }
.btn-stop:hover { border-color: var(--text2); color: var(--text); }

.input-footer { display: flex; align-items: center; justify-content: space-between; margin-top: 6px; padding-top: 6px; border-top: 1px solid var(--border); }
.input-footer-btn { display: flex; align-items: center; gap: 5px; font-size: 11.5px; color: var(--text3); padding: 3px 6px; border-radius: var(--radius-xs); transition: all var(--transition); }
.input-footer-btn:hover { background: var(--bg3); color: var(--text2); }
.input-footer-btn.active { color: var(--accent); }
.input-footer-right { display: flex; align-items: center; gap: 12px; }
.char-count { font-family: var(--font-mono); font-size: 11px; color: var(--text3); }
.kbd-hint { font-size: 11px; color: var(--text3); }
```

**Step 3: Verify**

Expected: Input area fixed to bottom, gold glow on focus, send button (gold), system prompt button in footer, char count, keyboard hint. Stop button hidden.

**Step 4: Commit**
```bash
git add claude-local.html
git commit -m "feat: add input area HTML/CSS with send/stop buttons"
```

---

### Task 6: Modals + toast HTML/CSS

**Files:**
- Modify: `claude-local.html` — add modals and toast before `</body>`

**Step 1: Add this HTML just before `</body>`:**

```html
<!-- SETTINGS MODAL -->
<div id="settings-modal" class="modal-overlay" style="display:none">
  <div class="modal">
    <div class="modal-header">
      <h2 class="modal-title">Settings</h2>
      <button class="modal-close" data-modal="settings-modal">
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none"><path d="M4 4l8 8M12 4l-8 8" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>
      </button>
    </div>
    <div class="modal-body">
      <div class="setting-group">
        <label class="setting-label">API Key</label>
        <div class="api-key-row">
          <input type="password" id="api-key-input" class="setting-input" placeholder="sk-ant-...">
          <button id="btn-save-key" class="btn-save-key">Save</button>
        </div>
        <div id="key-status" class="key-status" style="display:none">
          <span class="key-dot"></span>
          <span class="key-preview"></span>
        </div>
      </div>
      <div class="setting-group">
        <label class="setting-label">Max Tokens</label>
        <input type="number" id="max-tokens-input" class="setting-input" min="256" max="8192" value="4096" style="width:120px">
      </div>
      <div class="setting-toggles">
        <label class="toggle-row">
          <span class="toggle-label">Save conversation history</span>
          <label class="toggle-switch">
            <input type="checkbox" id="tog-save-history" checked>
            <span class="toggle-thumb"></span>
          </label>
        </label>
        <label class="toggle-row">
          <span class="toggle-label">Stream responses</span>
          <label class="toggle-switch">
            <input type="checkbox" id="tog-stream" checked>
            <span class="toggle-thumb"></span>
          </label>
        </label>
        <label class="toggle-row">
          <span class="toggle-label">Show timestamps</span>
          <label class="toggle-switch">
            <input type="checkbox" id="tog-timestamps">
            <span class="toggle-thumb"></span>
          </label>
        </label>
      </div>
    </div>
  </div>
</div>

<!-- SYSTEM PROMPT MODAL -->
<div id="sysprompt-modal" class="modal-overlay" style="display:none">
  <div class="modal">
    <div class="modal-header">
      <h2 class="modal-title">System Prompt</h2>
      <button class="modal-close" data-modal="sysprompt-modal">
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none"><path d="M4 4l8 8M12 4l-8 8" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>
      </button>
    </div>
    <div class="modal-body">
      <p class="modal-desc">Applied to the current conversation. Clears when you start a new one.</p>
      <textarea id="sysprompt-input" class="sysprompt-textarea" placeholder="You are a helpful assistant..."></textarea>
      <div class="modal-actions">
        <button id="btn-clear-sysprompt" class="btn-modal-secondary">Clear</button>
        <button id="btn-save-sysprompt" class="btn-modal-primary">Apply</button>
      </div>
    </div>
  </div>
</div>

<!-- TOAST -->
<div id="toast" class="toast" style="display:none">
  <span class="toast-dot"></span>
  <span id="toast-msg" class="toast-msg"></span>
</div>

<!-- MOBILE SIDEBAR BACKDROP -->
<div id="sidebar-backdrop"></div>
```

**Step 2: Add modal + toast CSS:**

```css
/* === MODALS === */
.modal-overlay {
  position: fixed; inset: 0;
  background: rgba(0,0,0,0.6); backdrop-filter: blur(4px);
  display: flex; align-items: center; justify-content: center;
  z-index: 200; padding: 16px;
}
.modal { background: var(--bg2); border: 1px solid var(--border); border-radius: var(--radius); width: 100%; max-width: 440px; overflow: hidden; }
.modal-header { display: flex; align-items: center; justify-content: space-between; padding: 16px 20px; border-bottom: 1px solid var(--border); }
.modal-title { font-size: 15px; font-weight: 600; color: var(--text); }
.modal-close { width: 28px; height: 28px; display: flex; align-items: center; justify-content: center; border-radius: var(--radius-xs); color: var(--text3); transition: all var(--transition); }
.modal-close:hover { background: var(--bg3); color: var(--text); }
.modal-body { padding: 20px; display: flex; flex-direction: column; gap: 16px; }
.modal-desc { font-size: 13px; color: var(--text2); margin-top: -8px; }

.setting-group { display: flex; flex-direction: column; gap: 6px; }
.setting-label { font-size: 12px; font-weight: 600; color: var(--text2); text-transform: uppercase; letter-spacing: 0.06em; }
.setting-input { background: var(--bg3); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 8px 10px; font-size: 13px; color: var(--text); outline: none; width: 100%; transition: border-color var(--transition); }
.setting-input:focus { border-color: var(--accent); }
.api-key-row { display: flex; gap: 8px; }
.btn-save-key { background: var(--accent); color: #1a1208; font-size: 12px; font-weight: 600; padding: 0 14px; border-radius: var(--radius-sm); transition: background var(--transition); flex-shrink: 0; }
.btn-save-key:hover { background: #e6b96b; }
.key-status { display: flex; align-items: center; gap: 6px; font-size: 12px; font-family: var(--font-mono); color: var(--text2); }
.key-dot { width: 7px; height: 7px; border-radius: 50%; background: #4ade80; flex-shrink: 0; }

.setting-toggles { display: flex; flex-direction: column; gap: 2px; }
.toggle-row { display: flex; align-items: center; justify-content: space-between; padding: 8px 0; border-bottom: 1px solid var(--border); cursor: pointer; }
.toggle-row:last-child { border-bottom: none; }
.toggle-label { font-size: 13px; color: var(--text); }
.toggle-switch { position: relative; width: 36px; height: 20px; flex-shrink: 0; cursor: pointer; }
.toggle-switch input { opacity: 0; width: 0; height: 0; }
.toggle-thumb { position: absolute; inset: 0; background: var(--bg4); border-radius: 20px; border: 1px solid var(--border); transition: all var(--transition); }
.toggle-thumb::after { content: ''; position: absolute; left: 2px; top: 2px; width: 14px; height: 14px; border-radius: 50%; background: var(--text3); transition: all var(--transition); }
.toggle-switch input:checked + .toggle-thumb { background: var(--accent-dim); border-color: var(--accent); }
.toggle-switch input:checked + .toggle-thumb::after { left: 18px; background: var(--accent); }

.sysprompt-textarea { background: var(--bg3); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 10px 12px; font-size: 13px; font-family: var(--font-ui); color: var(--text); outline: none; resize: vertical; min-height: 160px; width: 100%; line-height: 1.6; transition: border-color var(--transition); }
.sysprompt-textarea:focus { border-color: var(--accent); }
.modal-actions { display: flex; justify-content: flex-end; gap: 8px; }
.btn-modal-secondary { padding: 7px 16px; border: 1px solid var(--border); border-radius: var(--radius-sm); font-size: 13px; color: var(--text2); transition: all var(--transition); }
.btn-modal-secondary:hover { background: var(--bg3); color: var(--text); }
.btn-modal-primary { padding: 7px 16px; background: var(--accent); border-radius: var(--radius-sm); font-size: 13px; font-weight: 600; color: #1a1208; transition: background var(--transition); }
.btn-modal-primary:hover { background: #e6b96b; }

/* === TOAST === */
.toast {
  position: fixed; bottom: 80px; left: 50%;
  transform: translateX(-50%) translateY(8px);
  background: var(--bg3); border: 1px solid var(--border); border-radius: 20px;
  padding: 8px 16px; display: flex; align-items: center; gap: 8px;
  font-size: 13px; color: var(--text); z-index: 300;
  box-shadow: 0 4px 20px rgba(0,0,0,0.4);
  transition: opacity 300ms ease, transform 300ms ease;
  white-space: nowrap; pointer-events: none;
}
.toast.visible { transform: translateX(-50%) translateY(0); opacity: 1; }
.toast:not(.visible) { opacity: 0; }
.toast-dot { width: 7px; height: 7px; border-radius: 50%; background: var(--accent); flex-shrink: 0; }
.toast-dot.error { background: var(--text-red); }

/* === MOBILE BACKDROP === */
#sidebar-backdrop { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.5); z-index: 99; }
#sidebar-backdrop.visible { display: block; }

/* === MOBILE RESPONSIVE === */
@media (max-width: 768px) {
  #sidebar {
    position: fixed; top: 0; left: 0; height: 100vh; z-index: 100;
    transform: translateX(-100%); width: var(--sidebar-w) !important; min-width: var(--sidebar-w) !important;
  }
  #sidebar.open { transform: translateX(0); }
  #sidebar.collapsed { transform: translateX(-100%); }
  .suggestions { grid-template-columns: 1fr; }
  .kbd-hint { display: none; }
}
@media (max-width: 480px) {
  #topbar { padding: 0 8px; }
  #chat-messages { padding: 16px 8px; }
  #input-area { padding: 8px 8px 12px; }
  .welcome-title { font-size: 18px; }
}

/* === HIGHLIGHT.JS OVERRIDES === */
.hljs { background: #0d1117 !important; padding: 14px 16px !important; font-size: 13px !important; line-height: 1.6 !important; }
```

**Step 3: Verify modals render**

Temporarily change `style="display:none"` to `style="display:flex"` on `#settings-modal`. Confirm it centers on screen, has correct form fields and toggles. Revert.

**Step 4: Commit**
```bash
git add claude-local.html
git commit -m "feat: add modals, toast, mobile responsive layout, and hljs overrides"
```

---

### Task 7: Store module

**Files:**
- Modify: `claude-local.html` — add `<script>` block before `</body>`

**Step 1: Add `<script>` before `</body>` (after toast/backdrop HTML):**

```html
<script>
'use strict';

// ============================================================
// UTILITIES
// ============================================================

function escHtml(str) {
  return String(str)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#039;');
}

function genId() {
  return Date.now().toString(36) + Math.random().toString(36).slice(2, 7);
}

function fmtTs(ts) {
  return new Date(ts).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
}

// ============================================================
// STORE
// ============================================================

const Store = {
  convs: {},
  activeId: null,
  incognito: false,
  generating: false,
  controller: null,
  _incognitoConv: null,
  settings: {
    saveHistory: true,
    stream: true,
    showTimestamps: false,
    maxTokens: 4096
  },

  getKey()  { return sessionStorage.getItem('cl_key') || ''; },
  setKey(k) { sessionStorage.setItem('cl_key', k); },

  loadConvs() {
    try { this.convs = JSON.parse(localStorage.getItem('cl_convs') || '{}'); }
    catch { this.convs = {}; }
  },

  saveConvs() {
    if (this.incognito || !this.settings.saveHistory) return;
    try { localStorage.setItem('cl_convs', JSON.stringify(this.convs)); } catch {}
  },

  loadSettings() {
    try { const raw = localStorage.getItem('cl_settings'); if (raw) Object.assign(this.settings, JSON.parse(raw)); }
    catch {}
  },

  saveSettings() {
    try { localStorage.setItem('cl_settings', JSON.stringify(this.settings)); } catch {}
  },

  newConv(model) {
    const id = genId();
    const conv = { id, title: 'New conversation', messages: [], createdAt: Date.now(), model: model || 'claude-sonnet-4-6', systemPrompt: '' };
    if (!this.incognito && this.settings.saveHistory) this.convs[id] = conv;
    this.activeId = id;
    return conv;
  },

  getConv(id) {
    if (this.incognito && id === this.activeId) return this._incognitoConv;
    return this.convs[id] || null;
  },

  setActive(conv) {
    if (this.incognito) { this._incognitoConv = conv; }
    else { this.convs[conv.id] = conv; }
  },

  updateTitle(id, title) {
    const conv = this.getConv(id); if (!conv) return;
    conv.title = title; this.setActive(conv); this.saveConvs();
  },

  addMessage(id, msg) {
    const conv = this.getConv(id); if (!conv) return;
    conv.messages.push(msg); this.setActive(conv); this.saveConvs();
  },

  updateLastMessage(id, content) {
    const conv = this.getConv(id); if (!conv || conv.messages.length === 0) return;
    conv.messages[conv.messages.length - 1].content = content;
    this.setActive(conv); this.saveConvs();
  },

  deleteConv(id) {
    delete this.convs[id];
    if (this.activeId === id) {
      const ids = Object.keys(this.convs);
      this.activeId = ids.length ? ids[ids.length - 1] : null;
    }
    this.saveConvs();
  },

  clearAll() {
    this.convs = {}; this.activeId = null;
    localStorage.removeItem('cl_convs');
  },

  sortedConvs() {
    return Object.values(this.convs).sort((a, b) => b.createdAt - a.createdAt);
  }
};
</script>
```

**Step 2: Verify in browser console**

```js
Store.newConv('claude-sonnet-4-6')
Store.getConv(Store.activeId)
// → { id, title: 'New conversation', messages: [], ... }
```

Check Application > Local Storage: `cl_convs` key should appear.

**Step 3: Commit**
```bash
git add claude-local.html
git commit -m "feat: add Store module with CRUD and localStorage persistence"
```

---

### Task 8: Renderer module

**Files:**
- Modify: `claude-local.html` — append to `<script>` block after Store

**Step 1: Append inside `<script>` after Store:**

```js
// ============================================================
// RENDERER
// ============================================================

const Renderer = {
  init() {
    marked.setOptions({ gfm: true, breaks: true });
  },

  parse(markdown) {
    let html = marked.parse(markdown || '');
    html = this._enhanceCodeBlocks(html);
    return html;
  },

  _enhanceCodeBlocks(html) {
    const temp = document.createElement('div');
    temp.innerHTML = html;
    temp.querySelectorAll('pre > code').forEach(codeEl => {
      const pre = codeEl.parentElement;
      const langClass = Array.from(codeEl.classList).find(c => c.startsWith('language-'));
      const lang = langClass ? langClass.replace('language-', '') : 'text';

      const wrap = document.createElement('div');
      wrap.className = 'code-block-wrap';

      const header = document.createElement('div');
      header.className = 'code-block-header';
      header.innerHTML = `<span class="code-lang">${escHtml(lang)}</span><button class="code-copy-btn">Copy</button>`;

      wrap.appendChild(header);
      pre.parentNode.insertBefore(wrap, pre);
      wrap.appendChild(pre);

      hljs.highlightElement(codeEl);

      header.querySelector('.code-copy-btn').addEventListener('click', function () {
        navigator.clipboard.writeText(codeEl.textContent).then(() => {
          this.textContent = 'Copied';
          setTimeout(() => { this.textContent = 'Copy'; }, 2000);
        }).catch(() => {});
      });
    });
    return temp.innerHTML;
  },

  reRender(contentEl, markdown) {
    contentEl.innerHTML = this.parse(markdown);
  }
};
```

**Step 2: Verify in console**

```js
Renderer.init();
document.body.innerHTML += Renderer.parse('```js\nconsole.log("hi")\n```');
// → should see highlighted code block appended to page
```

**Step 3: Commit**
```bash
git add claude-local.html
git commit -m "feat: add Renderer module with marked, hljs, and code block enhancement"
```

---

### Task 9: UI module

**Files:**
- Modify: `claude-local.html` — append to `<script>` block after Renderer

**Step 1: Append inside `<script>` after Renderer:**

```js
// ============================================================
// UI
// ============================================================

const UI = {
  els: {},

  init() {
    this.els = {
      sidebar:           document.getElementById('sidebar'),
      convList:          document.getElementById('conv-list'),
      convTitle:         document.getElementById('conv-title'),
      convTitleInput:    document.getElementById('conv-title-input'),
      convTitleWrap:     document.getElementById('conv-title-wrap'),
      incognitoBadge:    document.getElementById('incognito-badge'),
      modelSelect:       document.getElementById('model-select'),
      chatMessages:      document.getElementById('chat-messages'),
      welcomeScreen:     document.getElementById('welcome-screen'),
      chatInput:         document.getElementById('chat-input'),
      btnSend:           document.getElementById('btn-send'),
      btnStop:           document.getElementById('btn-stop'),
      btnSyspromptInput: document.getElementById('btn-sysprompt-input'),
      charCount:         document.getElementById('char-count'),
      settingsModal:     document.getElementById('settings-modal'),
      syspromptModal:    document.getElementById('sysprompt-modal'),
      apiKeyInput:       document.getElementById('api-key-input'),
      keyStatus:         document.getElementById('key-status'),
      maxTokensInput:    document.getElementById('max-tokens-input'),
      togSaveHistory:    document.getElementById('tog-save-history'),
      togStream:         document.getElementById('tog-stream'),
      togTimestamps:     document.getElementById('tog-timestamps'),
      syspromptInput:    document.getElementById('sysprompt-input'),
      toast:             document.getElementById('toast'),
      toastMsg:          document.getElementById('toast-msg'),
      toastDot:          document.querySelector('.toast-dot'),
      btnIncognito:      document.getElementById('btn-incognito'),
      btnSidebarSysprompt: document.getElementById('btn-sidebar-sysprompt'),
      sidebarBackdrop:   document.getElementById('sidebar-backdrop'),
    };
  },

  // ---- WELCOME / MESSAGES ----

  showWelcome() {
    this.els.welcomeScreen.style.display = 'flex';
    const mc = this.els.chatMessages.querySelector('.message-container');
    if (mc) mc.remove();
  },

  hideWelcome() {
    this.els.welcomeScreen.style.display = 'none';
  },

  getOrCreateMessageContainer() {
    let mc = this.els.chatMessages.querySelector('.message-container');
    if (!mc) {
      mc = document.createElement('div');
      mc.className = 'message-container';
      this.els.chatMessages.appendChild(mc);
    }
    return mc;
  },

  renderMessage(msg) {
    this.hideWelcome();
    const mc = this.getOrCreateMessageContainer();
    const el = document.createElement('div');
    el.className = 'message';
    el.dataset.msgId = String(msg.ts);

    const isUser = msg.role === 'user';
    const tsHtml = Store.settings.showTimestamps && msg.ts
      ? `<span class="message-ts">${fmtTs(msg.ts)}</span>` : '';

    let contentHtml;
    if (isUser) {
      contentHtml = `<div class="message-content">${escHtml(msg.content).replace(/\n/g, '<br>')}</div>`;
    } else if (msg.error) {
      contentHtml = `<div class="message-error">${escHtml(msg.content)}</div>`;
    } else {
      contentHtml = `<div class="message-content assistant-content">${Renderer.parse(msg.content)}</div>`;
    }

    el.innerHTML = `
      <div class="message-avatar ${isUser ? 'user' : 'assistant'}">${isUser ? 'U' : 'C'}</div>
      <div class="message-body">
        <div class="message-header">
          <span class="message-role">${isUser ? 'You' : 'Claude'}</span>
          ${tsHtml}
        </div>
        ${contentHtml}
        <div class="message-actions">
          <button class="msg-copy-btn">Copy</button>
        </div>
      </div>`;

    el.querySelector('.msg-copy-btn').addEventListener('click', () => {
      navigator.clipboard.writeText(msg.content).then(() => {
        const btn = el.querySelector('.msg-copy-btn');
        btn.textContent = 'Copied';
        setTimeout(() => { btn.textContent = 'Copy'; }, 2000);
      }).catch(() => {});
    });

    mc.appendChild(el);
    this.scrollToBottom();
    return el;
  },

  renderTypingIndicator() {
    this.hideWelcome();
    const mc = this.getOrCreateMessageContainer();
    const el = document.createElement('div');
    el.className = 'message';
    el.id = 'typing-indicator';
    el.innerHTML = `
      <div class="message-avatar assistant">C</div>
      <div class="message-body">
        <div class="message-header"><span class="message-role">Claude</span></div>
        <div class="typing-indicator">
          <span class="typing-dot"></span>
          <span class="typing-dot"></span>
          <span class="typing-dot"></span>
        </div>
      </div>`;
    mc.appendChild(el);
    this.scrollToBottom();
    return el;
  },

  removeTypingIndicator() {
    const el = document.getElementById('typing-indicator');
    if (el) el.remove();
  },

  renderAssistantPlaceholder() {
    this.removeTypingIndicator();
    const msg = { role: 'assistant', content: '', ts: Date.now() };
    return this.renderMessage(msg);
  },

  updateMessageContent(el, content) {
    const contentEl = el.querySelector('.message-content.assistant-content');
    if (!contentEl) return;
    Renderer.reRender(contentEl, content);
    el.querySelector('.msg-copy-btn').onclick = () => {
      navigator.clipboard.writeText(content).then(() => {
        const btn = el.querySelector('.msg-copy-btn');
        btn.textContent = 'Copied';
        setTimeout(() => { btn.textContent = 'Copy'; }, 2000);
      }).catch(() => {});
    };
  },

  renderConversation(conv) {
    const mc = this.getOrCreateMessageContainer();
    mc.innerHTML = '';
    if (!conv || conv.messages.length === 0) { this.showWelcome(); return; }
    this.hideWelcome();
    conv.messages.forEach(msg => this.renderMessage(msg));
  },

  scrollToBottom() {
    const cm = this.els.chatMessages;
    cm.scrollTop = cm.scrollHeight;
  },

  // ---- SIDEBAR ----

  refreshSidebar() {
    const convs = Store.sortedConvs();
    const list = this.els.convList;
    list.innerHTML = '';
    convs.forEach(conv => {
      const item = document.createElement('div');
      item.className = 'conv-item' + (conv.id === Store.activeId ? ' active' : '');
      item.dataset.id = conv.id;
      item.innerHTML = `
        <svg class="conv-item-icon" width="14" height="14" viewBox="0 0 14 14" fill="none">
          <path d="M2 2h10a1 1 0 011 1v6a1 1 0 01-1 1H8l-3 2v-2H2a1 1 0 01-1-1V3a1 1 0 011-1z" stroke="currentColor" stroke-width="1.2"/>
        </svg>
        <span class="conv-item-title">${escHtml(conv.title)}</span>
        <button class="conv-item-delete" data-id="${conv.id}" title="Delete">
          <svg width="13" height="13" viewBox="0 0 13 13" fill="none"><path d="M3 3l7 7M10 3l-7 7" stroke="currentColor" stroke-width="1.3" stroke-linecap="round"/></svg>
        </button>`;

      item.addEventListener('click', (e) => {
        if (e.target.closest('.conv-item-delete')) return;
        App.switchConv(conv.id);
      });
      item.querySelector('.conv-item-delete').addEventListener('click', (e) => {
        e.stopPropagation();
        App.deleteConv(conv.id);
      });
      list.appendChild(item);
    });
  },

  updateTopbar(conv) {
    if (conv) {
      this.els.convTitle.textContent = conv.title;
      this.els.modelSelect.value = conv.model;
    } else {
      this.els.convTitle.textContent = 'New conversation';
    }
  },

  // ---- SIDEBAR TOGGLE ----

  toggleSidebar() {
    const isMobile = window.innerWidth <= 768;
    if (isMobile) {
      this.els.sidebar.classList.toggle('open');
      this.els.sidebarBackdrop.classList.toggle('visible', this.els.sidebar.classList.contains('open'));
    } else {
      this.els.sidebar.classList.toggle('collapsed');
    }
  },

  closeMobileSidebar() {
    this.els.sidebar.classList.remove('open');
    this.els.sidebarBackdrop.classList.remove('visible');
  },

  // ---- INCOGNITO ----

  setIncognito(active) {
    this.els.incognitoBadge.style.display = active ? 'flex' : 'none';
    this.els.btnIncognito.classList.toggle('active', active);
    this.els.convList.style.opacity = active ? '0.4' : '1';
    this.els.convList.style.pointerEvents = active ? 'none' : '';
  },

  // ---- MODALS ----

  openModal(id)  { document.getElementById(id).style.display = 'flex'; },
  closeModal(id) { document.getElementById(id).style.display = 'none'; },

  // ---- TOAST ----

  _toastTimer: null,

  showToast(msg, type = 'info') {
    const { toast, toastMsg, toastDot } = this.els;
    toastMsg.textContent = msg;
    toastDot.className = 'toast-dot' + (type === 'error' ? ' error' : '');
    toast.style.display = 'flex';
    requestAnimationFrame(() => toast.classList.add('visible'));
    if (this._toastTimer) clearTimeout(this._toastTimer);
    this._toastTimer = setTimeout(() => {
      toast.classList.remove('visible');
      setTimeout(() => { toast.style.display = 'none'; }, 300);
    }, 3000);
  },

  // ---- SETTINGS ----

  updateSettingsUI() {
    const s = Store.settings;
    this.els.togSaveHistory.checked = s.saveHistory;
    this.els.togStream.checked      = s.stream;
    this.els.togTimestamps.checked  = s.showTimestamps;
    this.els.maxTokensInput.value   = s.maxTokens;
  },

  updateKeyStatus() {
    const key = Store.getKey();
    if (key) {
      this.els.keyStatus.style.display = 'flex';
      this.els.keyStatus.querySelector('.key-preview').textContent = key.slice(0, 10) + '...' + key.slice(-4);
    } else {
      this.els.keyStatus.style.display = 'none';
    }
  },

  // ---- INPUT ----

  clearInput() {
    this.els.chatInput.value = '';
    this.els.charCount.textContent = '0';
    this.els.chatInput.style.height = '';
  },

  setGenerating(v) {
    this.els.btnSend.style.display = v ? 'none' : 'flex';
    this.els.btnStop.style.display = v ? 'flex' : 'none';
    this.els.chatInput.disabled = v;
  },

  updateSyspromptBtn(conv) {
    const active = !!(conv && conv.systemPrompt && conv.systemPrompt.trim().length > 0);
    this.els.btnSyspromptInput.classList.toggle('active', active);
    this.els.btnSidebarSysprompt.classList.toggle('active', active);
  }
};
```

**Step 2: Verify in console**

```js
UI.init();
UI.showToast('Toast works!', 'info');
// → toast slides up at bottom
```

**Step 3: Commit**
```bash
git add claude-local.html
git commit -m "feat: add UI module with message rendering, sidebar, modals, toast"
```

---

### Task 10: API module

**Files:**
- Modify: `claude-local.html` — append to `<script>` block after UI

**Step 1: Append inside `<script>` after UI:**

```js
// ============================================================
// API
// ============================================================

const API = {
  BASE: 'https://api.anthropic.com/v1/messages',

  async send({ messages, model, systemPrompt, maxTokens, stream, onToken, onDone, onError }) {
    const key = Store.getKey();
    if (!key) { onError('No API key set. Open Settings to add your key.'); return; }

    const controller = new AbortController();
    Store.controller = controller;

    const body = { model, max_tokens: maxTokens, messages, stream };
    if (systemPrompt && systemPrompt.trim()) body.system = systemPrompt.trim();

    try {
      const res = await fetch(this.BASE, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'x-api-key': key,
          'anthropic-version': '2023-06-01',
          'anthropic-dangerous-direct-browser-access': 'true'
        },
        body: JSON.stringify(body),
        signal: controller.signal
      });

      if (!res.ok) {
        let errMsg = `API error ${res.status}`;
        try { const e = await res.json(); errMsg = e.error?.message || errMsg; } catch {}
        onError(errMsg); return;
      }

      if (stream) {
        await this._parseStream(res, onToken, onDone, onError);
      } else {
        const data = await res.json();
        onDone(data.content?.[0]?.text || '');
      }
    } catch (err) {
      if (err.name === 'AbortError') { onDone(null); }
      else { onError(err.message || 'Network error'); }
    } finally {
      Store.controller = null;
    }
  },

  async _parseStream(res, onToken, onDone, onError) {
    const reader = res.body.getReader();
    const decoder = new TextDecoder();
    let buffer = '';

    try {
      while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        buffer += decoder.decode(value, { stream: true });
        const lines = buffer.split('\n');
        buffer = lines.pop();

        for (const line of lines) {
          if (!line.startsWith('data: ')) continue;
          const data = line.slice(6).trim();
          if (data === '[DONE]') { onDone(null); return; }
          try {
            const event = JSON.parse(data);
            if (event.type === 'content_block_delta' && event.delta?.type === 'text_delta') {
              onToken(event.delta.text);
            } else if (event.type === 'message_stop') {
              onDone(null); return;
            } else if (event.type === 'error') {
              onError(event.error?.message || 'Stream error'); return;
            }
          } catch {}
        }
      }
    } catch (err) {
      if (err.name !== 'AbortError') onError(err.message);
    }
    onDone(null);
  }
};
```

**Step 2: Verify**

```js
typeof API.send    // "function"
typeof API._parseStream  // "function"
```

**Step 3: Commit**
```bash
git add claude-local.html
git commit -m "feat: add API module with streaming SSE parser and AbortController"
```

---

### Task 11: App module — init and event wiring

**Files:**
- Modify: `claude-local.html` — append App module and boot to `<script>` after API

**Step 1: Append to `<script>` after API:**

```js
// ============================================================
// APP
// ============================================================

const App = {
  _streamContent: '',

  init() {
    Store.loadSettings();
    Store.loadConvs();
    Renderer.init();
    UI.init();
    UI.updateSettingsUI();
    UI.updateKeyStatus();

    const convs = Store.sortedConvs();
    if (convs.length > 0) {
      this.switchConv(convs[0].id);
    } else {
      this._startFresh();
    }
    UI.refreshSidebar();
    this._wireEvents();
  },

  _startFresh() {
    const model = UI.els.modelSelect.value;
    const conv = Store.newConv(model);
    Store.setActive(conv);
    UI.showWelcome();
    UI.updateTopbar(conv);
    UI.updateSyspromptBtn(conv);
  },

  switchConv(id) {
    Store.activeId = id;
    const conv = Store.getConv(id);
    if (!conv) return;
    UI.updateTopbar(conv);
    UI.renderConversation(conv);
    UI.refreshSidebar();
    UI.updateSyspromptBtn(conv);
  },

  deleteConv(id) {
    Store.deleteConv(id);
    if (Store.activeId) { this.switchConv(Store.activeId); }
    else { this._startFresh(); }
    UI.refreshSidebar();
  },

  async sendMessage() {
    const text = UI.els.chatInput.value.trim();
    if (!text || Store.generating) return;

    if (!Store.getKey()) {
      UI.showToast('No API key set — open Settings first', 'error');
      UI.openModal('settings-modal');
      return;
    }

    let conv = Store.getConv(Store.activeId);
    if (!conv) {
      conv = Store.newConv(UI.els.modelSelect.value);
      Store.setActive(conv);
    }

    if (conv.messages.length === 0) {
      const autoTitle = text.slice(0, 48) + (text.length > 48 ? '...' : '');
      Store.updateTitle(conv.id, autoTitle);
      UI.updateTopbar(Store.getConv(conv.id));
      UI.refreshSidebar();
    }

    const userMsg = { role: 'user', content: text, ts: Date.now() };
    Store.addMessage(conv.id, userMsg);
    UI.renderMessage(userMsg);
    UI.clearInput();

    Store.generating = true;
    this._streamContent = '';
    UI.setGenerating(true);
    UI.renderTypingIndicator();

    const freshConv = Store.getConv(conv.id);
    const apiMessages = freshConv.messages.map(m => ({ role: m.role, content: m.content }));
    let assistantEl = null;

    const onToken = (token) => {
      this._streamContent += token;
      if (!assistantEl) {
        assistantEl = UI.renderAssistantPlaceholder();
      }
      UI.updateMessageContent(assistantEl, this._streamContent);
      UI.scrollToBottom();
    };

    const onDone = (fullText) => {
      Store.generating = false;
      UI.setGenerating(false);
      UI.removeTypingIndicator();

      const final = fullText !== null ? fullText : this._streamContent;

      if (!assistantEl && final) {
        assistantEl = UI.renderAssistantPlaceholder();
        UI.updateMessageContent(assistantEl, final);
      } else if (assistantEl && fullText !== null) {
        UI.updateMessageContent(assistantEl, final);
      }

      if (final) {
        Store.addMessage(conv.id, { role: 'assistant', content: final, ts: Date.now() });
        Store.saveConvs();
      }
    };

    const onError = (errMsg) => {
      Store.generating = false;
      UI.setGenerating(false);
      UI.removeTypingIndicator();
      UI.showToast(errMsg, 'error');
      UI.renderMessage({ role: 'assistant', content: errMsg, error: true, ts: Date.now() });
    };

    await API.send({
      messages: apiMessages,
      model: freshConv.model,
      systemPrompt: freshConv.systemPrompt,
      maxTokens: Store.settings.maxTokens,
      stream: Store.settings.stream,
      onToken, onDone, onError
    });
  },

  _wireEvents() {
    const { els } = UI;

    // Hamburger
    document.getElementById('btn-hamburger').addEventListener('click', () => UI.toggleSidebar());

    // Mobile backdrop
    els.sidebarBackdrop.addEventListener('click', () => UI.closeMobileSidebar());

    // New conversation
    document.getElementById('btn-new-conv').addEventListener('click', () => {
      this._startFresh(); UI.refreshSidebar();
    });

    // Send / Stop
    els.btnSend.addEventListener('click', () => this.sendMessage());
    els.btnStop.addEventListener('click', () => { if (Store.controller) Store.controller.abort(); });

    // Textarea: auto-resize + char count + keydown
    els.chatInput.addEventListener('input', () => {
      els.charCount.textContent = els.chatInput.value.length;
      els.chatInput.style.height = 'auto';
      els.chatInput.style.height = Math.min(els.chatInput.scrollHeight, 220) + 'px';
    });
    els.chatInput.addEventListener('keydown', (e) => {
      if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); this.sendMessage(); }
    });

    // Suggestion cards
    document.querySelectorAll('.suggestion-card').forEach(card => {
      card.addEventListener('click', () => {
        els.chatInput.value = card.dataset.prompt;
        els.charCount.textContent = card.dataset.prompt.length;
        this.sendMessage();
      });
    });

    // Model selector
    els.modelSelect.addEventListener('change', () => {
      const conv = Store.getConv(Store.activeId);
      if (conv) { conv.model = els.modelSelect.value; Store.setActive(conv); Store.saveConvs(); }
    });

    // Title double-click rename
    els.convTitle.addEventListener('dblclick', () => {
      const conv = Store.getConv(Store.activeId); if (!conv) return;
      els.convTitle.style.display = 'none';
      els.convTitleInput.value = conv.title;
      els.convTitleInput.style.display = 'block';
      els.convTitleInput.focus(); els.convTitleInput.select();
    });

    const finishRename = () => {
      const newTitle = els.convTitleInput.value.trim();
      if (newTitle && Store.activeId) { Store.updateTitle(Store.activeId, newTitle); UI.refreshSidebar(); }
      els.convTitleInput.style.display = 'none';
      const conv = Store.getConv(Store.activeId);
      els.convTitle.textContent = conv ? conv.title : 'New conversation';
      els.convTitle.style.display = 'block';
    };
    els.convTitleInput.addEventListener('blur', finishRename);
    els.convTitleInput.addEventListener('keydown', (e) => {
      if (e.key === 'Enter')  { e.preventDefault(); finishRename(); }
      if (e.key === 'Escape') { els.convTitleInput.value = Store.getConv(Store.activeId)?.title || ''; finishRename(); }
    });

    // Incognito
    document.getElementById('btn-incognito').addEventListener('click', () => {
      Store.incognito = !Store.incognito;
      UI.setIncognito(Store.incognito);
      if (Store.incognito) {
        const conv = Store.newConv(els.modelSelect.value);
        Store._incognitoConv = conv; Store.activeId = conv.id;
        UI.showWelcome(); UI.updateTopbar(conv); UI.updateSyspromptBtn(conv);
        UI.showToast('Incognito mode on — nothing will be saved', 'info');
      } else {
        const convs = Store.sortedConvs();
        if (convs.length > 0) { this.switchConv(convs[0].id); } else { this._startFresh(); }
        UI.showToast('Incognito mode off', 'info');
      }
      UI.refreshSidebar();
    });

    // Clear all history
    document.getElementById('btn-clear-history').addEventListener('click', () => {
      if (!confirm('Clear all conversation history? This cannot be undone.')) return;
      Store.clearAll(); this._startFresh(); UI.refreshSidebar();
      UI.showToast('History cleared', 'info');
    });

    // Settings modal (both open buttons)
    [document.getElementById('btn-sidebar-settings'), document.getElementById('btn-topbar-settings')]
      .forEach(btn => btn.addEventListener('click', () => { UI.updateKeyStatus(); UI.openModal('settings-modal'); }));

    // Save API key
    document.getElementById('btn-save-key').addEventListener('click', () => {
      const key = els.apiKeyInput.value.trim();
      if (key) { Store.setKey(key); UI.updateKeyStatus(); els.apiKeyInput.value = ''; UI.showToast('API key saved for this session', 'info'); }
    });
    els.apiKeyInput.addEventListener('keydown', (e) => {
      if (e.key === 'Enter') document.getElementById('btn-save-key').click();
    });

    // Settings toggles
    els.togSaveHistory.addEventListener('change', () => { Store.settings.saveHistory = els.togSaveHistory.checked; Store.saveSettings(); });
    els.togStream.addEventListener('change',      () => { Store.settings.stream       = els.togStream.checked;      Store.saveSettings(); });
    els.togTimestamps.addEventListener('change',  () => {
      Store.settings.showTimestamps = els.togTimestamps.checked; Store.saveSettings();
      const conv = Store.getConv(Store.activeId); if (conv) UI.renderConversation(conv);
    });
    els.maxTokensInput.addEventListener('change', () => {
      const val = Math.min(8192, Math.max(256, parseInt(els.maxTokensInput.value) || 4096));
      els.maxTokensInput.value = val; Store.settings.maxTokens = val; Store.saveSettings();
    });

    // System prompt modal (both open buttons)
    [document.getElementById('btn-sidebar-sysprompt'), document.getElementById('btn-sysprompt-input')]
      .forEach(btn => btn.addEventListener('click', () => {
        const conv = Store.getConv(Store.activeId);
        els.syspromptInput.value = conv?.systemPrompt || '';
        UI.openModal('sysprompt-modal');
      }));

    document.getElementById('btn-save-sysprompt').addEventListener('click', () => {
      const conv = Store.getConv(Store.activeId); if (!conv) return;
      conv.systemPrompt = els.syspromptInput.value;
      Store.setActive(conv); Store.saveConvs();
      UI.updateSyspromptBtn(conv); UI.closeModal('sysprompt-modal');
      UI.showToast('System prompt applied', 'info');
    });
    document.getElementById('btn-clear-sysprompt').addEventListener('click', () => { els.syspromptInput.value = ''; });

    // Close modals on overlay click or close button
    document.querySelectorAll('.modal-overlay').forEach(overlay => {
      overlay.addEventListener('click', (e) => { if (e.target === overlay) overlay.style.display = 'none'; });
    });
    document.querySelectorAll('.modal-close').forEach(btn => {
      btn.addEventListener('click', () => UI.closeModal(btn.dataset.modal));
    });
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') document.querySelectorAll('.modal-overlay').forEach(m => { m.style.display = 'none'; });
    });
  }
};

// ============================================================
// BOOT
// ============================================================
document.addEventListener('DOMContentLoaded', () => App.init());
```

**Step 2: Verify full boot**

Open the file in browser. Expected:
- No console errors
- Welcome screen visible
- Typing in textarea updates char count
- Enter key in API key input triggers Save
- Settings modal opens from both sidebar and topbar buttons
- Sidebar toggle (hamburger) works

**Step 3: Commit**
```bash
git add claude-local.html
git commit -m "feat: add App module with full event wiring and DOMContentLoaded boot"
```

---

### Task 12: End-to-end smoke test

**No code changes — manual verification only.**

**Step 1: Set API key and send a message**
- Open Settings, enter a real Anthropic API key, click Save
- Verify key status indicator appears (green dot + masked preview)
- Type "Say exactly: Hello from Claude Local" and press Enter
- Expected: user message renders, typing indicator appears, assistant message streams in

**Step 2: Verify streaming behavior**
- Confirm tokens appear incrementally (not all at once)
- Confirm typing indicator is removed when done
- Confirm conversation auto-titled in sidebar

**Step 3: Test stop mid-stream**
- Type a long prompt, press Enter, click Stop mid-stream
- Expected: generation halts, partial content preserved, no error

**Step 4: Test non-streaming**
- Open Settings, toggle "Stream responses" off
- Send a message
- Expected: typing indicator shows until full response, then all text appears at once

**Step 5: Test system prompt**
- Click System Prompt in sidebar, add "Always respond in rhyming couplets."
- Send "Tell me about the weather."
- Expected: system prompt button turns gold, response rhymes

**Step 6: Test incognito**
- Click Incognito in sidebar footer
- Verify red badge in topbar, sidebar history dims, toast appears
- Send a message — conversation should NOT appear in sidebar after toggling off
- Toggle off — verify history reappears, new messages no longer tracked

**Step 7: Test conversation management**
- Create 3 conversations, verify all appear in sidebar
- Delete one via hover-reveal X — verify it disappears
- Double-click title to rename — verify rename persists after page reload

**Step 8: Test mobile at 380px**
- Use DevTools device emulation at 380px
- Verify sidebar is hidden, hamburger shows/hides it as overlay with backdrop
- Verify suggestion cards stack to 1 column

---

### Final checklist

Before considering the build complete, verify:

- [ ] Fonts: Sora (UI), Lora (assistant messages), JetBrains Mono (code/timestamps)
- [ ] No emojis in any button, label, toast, heading, or suggestion card
- [ ] Gold accent only on: logo mark, active conv bar, send button, focused input border, active system prompt button
- [ ] Three text color levels visible: `--text`, `--text2`, `--text3`
- [ ] Code blocks: language header + copy button, hljs highlighted
- [ ] Messages fade up on entry (200ms)
- [ ] Typing indicator: three gold pulsing dots
- [ ] Toast: slides up, auto-dismisses, gold/red dot variants
- [ ] Modals: close on backdrop click, close button, and Escape key
- [ ] Incognito: badge, history dims, nothing in localStorage
- [ ] Title rename: double-click, Enter to confirm, Escape to cancel
- [ ] Suggestion cards: click fills input and sends
- [ ] Char count: updates in real time in JetBrains Mono
- [ ] Stop button: visible only while generating
- [ ] No console errors on load
- [ ] Responsive at 380px

**Final commit:**
```bash
git add claude-local.html
git commit -m "feat: complete claude-local.html single-file Claude chat UI"
```
