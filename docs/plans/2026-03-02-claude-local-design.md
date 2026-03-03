# Claude Local — Design Document

**Date:** 2026-03-02
**Deliverable:** `claude-local.html` — single-file, no-build, self-hosted Claude chat UI

---

## Overview

A premium-feeling, dark-themed chat interface that calls the Anthropic API directly from the browser. No server, no build step, no npm. Opening the file in any modern browser produces a fully working application.

---

## Visual Design

- **Palette:** Near-black layered backgrounds (`#0e0e10`, `#16161a`, `#1e1e24`, `#26262e`). Single warm gold accent `#d4a853` for interactive states, active indicators, and the logo mark.
- **Typography:** `Sora` (UI chrome/body), `Lora` serif (assistant message content), `JetBrains Mono` (code, timestamps, char counts). All loaded from Google Fonts.
- **No emojis anywhere.** All icons are inline SVGs.
- **Borders:** 1px `#2a2a34`. Radius 8–10px for cards/containers, 6–7px for buttons/inputs.
- **Shadows:** Soft gold glow only on logo mark and focused input container. No heavy drop shadows.
- **Animations:** 200ms fade-up on new messages. 150ms hover transitions. Three-dot typing indicator in accent color.

---

## Layout

Fixed two-column, full-viewport-height. No page scroll — only the message list scrolls.

### Sidebar (`260px`, `var(--bg2)`, right border)
- Logo mark (gold gradient square "C") + "Claude Local" / "SELF-HOSTED" label
- Full-width dashed "New conversation" button (gold on hover)
- "HISTORY" section label (small-caps, muted)
- Scrollable conversation list: SVG chat icon, truncated title, hover-reveal delete button; active item has 2px left gold bar
- Footer: Settings, System Prompt, Incognito toggle, Clear all history (red hover) — all with inline SVG icons

### Topbar (`52px`, `var(--bg)`, bottom border)
- Hamburger sidebar toggle
- Conversation title (double-click to rename inline)
- Incognito badge (red-tinted pill + X-circle SVG, only when active)
- Model selector dropdown (dark-themed)
- Settings icon button

### Chat area (flex-1, scrollable)
- **Empty state:** centered welcome screen — logo mark, headline, description, 2×2 suggestion cards (text labels: Write / Code / Analyse / Brainstorm; no emojis)
- **Populated:** messages in `max-width: 780px` centered container. 30×30 rounded-square avatar, role label, optional timestamp, content. User: `Sora`. Assistant: `Lora` at larger size, line-height 1.75. Hover reveals "Copy" action.

### Input area (bottom, fixed)
- `max-width: 780px` centered rounded-rectangle container, gold glow on focus
- Auto-resizing textarea (52px–220px)
- Send button (gold, 34×34, up-arrow SVG) and Stop button (outlined, square SVG, only while generating)
- Footer bar inside container: "System prompt" button (turns gold when set), char count (mono), keyboard hint

---

## Architecture

**Pattern:** Module object pattern — plain JS objects acting as namespaced modules.

```
App       — init, event wiring
Store     — all state, localStorage/sessionStorage persistence
UI        — all DOM mutations and renders
API       — fetch wrapper, SSE streaming, AbortController
Renderer  — marked.js + hljs post-processing
```

**File structure:** Single `claude-local.html` with:
1. `<head>` — Google Fonts, hljs CSS, hljs JS, marked JS
2. `<style>` — CSS custom properties + full component styles + hljs overrides
3. `<body>` — static HTML shell (sidebar, topbar, chat area, input area, modals, toast)
4. `<script>` — all application JS

---

## Data Model

```js
// sessionStorage only — never localStorage
Store.apiKey = string

// localStorage: 'cl_convs'
Store.convs = {
  [id]: {
    id: string,
    title: string,           // auto-set from first 48 chars of user's first message
    messages: [{ role, content, ts }],
    createdAt: number,
    model: string,
    systemPrompt: string
  }
}

// localStorage: 'cl_settings'
Store.settings = {
  saveHistory: boolean,      // default true
  stream: boolean,           // default true
  showTimestamps: boolean,   // default false
  maxTokens: number          // default 4096, range 256–8192
}

Store.activeId = string | null
Store.incognito = boolean
Store.generating = boolean
Store.controller = AbortController | null
```

---

## State Flow

1. **User action** → `Store` mutation → targeted `UI.render*()` call
2. **Send message** → `API.send()` with `AbortController` → stream tokens → `UI.appendToken()` → re-render markdown + hljs on each chunk
3. **Response complete** → `Store.saveConvs()` → `UI.refreshSidebar()`
4. **Abort** → `controller.abort()` → keep streamed tokens, mark generation done

---

## Key Implementation Decisions

- **XSS safety:** `escHtml()` utility wraps all user-inputted text inserted via `innerHTML`. Markdown output from `marked` is trusted (it sanitizes by default with `gfm: true`).
- **SSE parsing:** Manual line-by-line parser on `ReadableStream` — `EventSource` doesn't support POST requests.
- **Code block enhancement:** After each `marked.parse()`, inject language header bar + copy button into each `pre code` block before running `hljs.highlightElement()`.
- **Mobile:** Below `768px`, sidebar is `position:fixed; z-index:100; transform:translateX(-100%)`. JS toggles a `.open` class on the sidebar element to show it as an overlay.
- **Incognito mode:** All writes to `localStorage` are gated on `!Store.incognito`. Toggling incognito off returns to the last active persisted conversation.

---

## Models

Selector includes (in order):
1. `claude-opus-4-6` — Opus 4.6
2. `claude-sonnet-4-6` — Sonnet 4.6 (default)
3. `claude-haiku-4-5-20251001` — Haiku 4.5

---

## Dependencies

All from CDN, no npm:
- Google Fonts: Sora, JetBrains Mono, Lora
- `highlight.js` 11.9.0 (cdnjs) + `github-dark` theme
- `marked` 9.1.6 (cdnjs)

---

## Error Handling

- API errors: parse `error.message` from response body, display inline in chat (red-styled message) and via toast
- Abort: handled gracefully — streamed content preserved
- Missing API key: prompt user to open settings before sending

---

## Toast Notifications

Floating bar, centered bottom, slides up. Gold dot for info/success, red dot for error. Auto-dismiss after 3 seconds. Used for: API key saved, incognito toggled, copy success, API errors.
