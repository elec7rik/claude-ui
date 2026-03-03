# Tools + Cost Display Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add web search (server-side via Anthropic), URL fetch (client-side via browser), and per-response cost display (lightning bolt icon) to `claude-local.html`.

**Architecture:** `API.send()` gains a tool loop: after each streaming turn, if the model issued `fetch_url` tool calls the browser executes them and the results are sent back as a new turn; web_search is handled automatically server-side in the same stream. Usage tokens are accumulated across all turns and passed to `onDone`; the UI renders cost per assistant message.

**Tech Stack:** Vanilla JS, Anthropic Messages API with `anthropic-beta: web-search-2025-03-05`, browser `fetch()` for URL fetching, inline SVG lightning bolt icon.

---

## Key facts about the codebase

- **Single file:** `claude-local.html` — all CSS, HTML, JS in one file. No build step.
- **Module pattern:** plain JS objects — `Store`, `Renderer`, `UI`, `API`, `App` — declared sequentially in a single `<script>` block.
- **CSS custom properties:** 21 vars in `:root` starting at line 16. Add new styles in the existing `<style>` block.
- **`UI` object** has all DOM methods. Add new methods before `scrollToBottom` (around line 952).
- **`API` object** lives around line 1095. `send()` and `_parseStream()` are the two methods.
- **`App.sendMessage()`** is around line 1226. It owns the `onToken`/`onDone`/`onError` callbacks passed to `API.send()`.
- **No test runner.** Verification is: open `claude-local.html` in browser, check in DevTools console and visually.

---

## How tool use works in the Anthropic API

**web_search (server-side automatic):**
- Declare `{ type: "web_search_20250305", name: "web_search" }` in the `tools` array
- Add `anthropic-beta: web-search-2025-03-05` header
- When the model searches, Anthropic executes it server-side and injects the result into the same stream
- Client sees `tool_use` content block (the query) then `tool_result` content block (Anthropic's results), all in one HTTP response — no extra API call needed
- Client only needs to show a "Searching..." indicator

**fetch_url (client-side manual):**
- Declare as a custom tool with JSON schema
- When the model calls it, the stream ends with `stop_reason: "tool_use"`
- Client executes `fetch(url)` in the browser and sends back a `tool_result` message
- Requires an extra API call (the tool loop)

---

## Task 1: CSS — tool call row and cost display

**File:** `claude-local.html`
**Where to add:** Inside the `<style>` block, after the `.message-actions` rule (search for `.message-actions`).

**Step 1: Locate the insertion point**

Search for `.message-actions` in the CSS. Add the new rules immediately after its closing brace.

**Step 2: Add the CSS**

```css
/* === TOOL CALL ROW === */
.tool-call-row {
  display: flex; align-items: center; gap: 8px;
  padding: 4px 0 4px 44px;
  color: var(--text3); font-size: 12px; font-style: italic;
  animation: fadeUp 200ms ease both;
}
.tool-call-row svg { flex-shrink: 0; }

/* === MESSAGE COST === */
.msg-cost {
  display: inline-flex; align-items: center; gap: 3px;
  font-family: var(--font-mono); font-size: 10px;
  color: rgba(212,168,83,0.55);
  margin-left: 8px; cursor: default;
  user-select: none;
}
.msg-cost svg { flex-shrink: 0; }
```

**Step 3: Open in browser and verify**

Open `claude-local.html` in the browser. No visible change yet — these styles are just waiting to be used. No errors in the console.

**Step 4: Commit**

```bash
git add claude-local.html
git commit -m "feat: add CSS for tool call indicator and cost display"
```

---

## Task 2: UI methods — renderToolCall, removeToolCalls, addCost

**File:** `claude-local.html`
**Where to add:** In the `UI` object, immediately before the `scrollToBottom` method (around line 952). Find `scrollToBottom(force = false)` and add these three methods before it.

**Step 1: Add `renderToolCall(name, detail)` before `scrollToBottom`**

```js
renderToolCall(name, detail) {
  const mc = this.getOrCreateMessageContainer();
  const el = document.createElement('div');
  el.className = 'tool-call-row';
  el.dataset.toolCall = '1';
  const searchIcon = `<svg width="12" height="12" viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"><circle cx="5" cy="5" r="3.5"/><line x1="7.5" y1="7.5" x2="11" y2="11"/></svg>`;
  const linkIcon = `<svg width="12" height="12" viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"><path d="M5 7a3 3 0 004.2.1l1.4-1.4a3 3 0 00-4.2-4.2L5.1 2.8"/><path d="M7 5a3 3 0 00-4.2-.1L1.4 6.3a3 3 0 004.2 4.2l1.3-1.3"/></svg>`;
  const icon = name === 'web_search' ? searchIcon : linkIcon;
  const label = name === 'web_search'
    ? `Searching "${escHtml(detail)}"`
    : `Fetching ${escHtml(detail)}`;
  el.innerHTML = `${icon}<span>${label}</span>`;
  mc.appendChild(el);
  return el;
},

removeToolCalls() {
  const mc = this.els.chatMessages.querySelector('.message-container');
  if (!mc) return;
  mc.querySelectorAll('[data-tool-call]').forEach(el => el.remove());
},

addCost(el, inputTokens, outputTokens, model) {
  const prices = {
    'claude-opus-4-6':           { in: 15,   out: 75  },
    'claude-sonnet-4-6':         { in: 3,    out: 15  },
    'claude-haiku-4-5-20251001': { in: 0.80, out: 4   }
  };
  const p = prices[model] || prices['claude-sonnet-4-6'];
  const cost = (inputTokens / 1e6 * p.in) + (outputTokens / 1e6 * p.out);
  const fmt = cost < 0.0001 ? '<$0.0001' : '$' + cost.toFixed(4);
  const header = el.querySelector('.message-header');
  if (!header) return;
  const costEl = document.createElement('span');
  costEl.className = 'msg-cost';
  costEl.title = `${inputTokens.toLocaleString()} in · ${outputTokens.toLocaleString()} out`;
  const boltSvg = `<svg width="8" height="11" viewBox="0 0 8 11" fill="currentColor"><path d="M4.5 0L0 6.5h3L2 11l6-6.5H5L6.5 0z"/></svg>`;
  costEl.innerHTML = `${boltSvg}${fmt}`;
  header.appendChild(costEl);
},
```

**Step 2: Verify in browser**

Open DevTools console and run:
```js
// Temporarily test renderToolCall
const mc = document.querySelector('.message-container');
// Will be null on welcome screen — switch to a conversation with messages first,
// or just verify no JS errors on page load.
```

No errors on page load = correct.

**Step 3: Commit**

```bash
git add claude-local.html
git commit -m "feat: add UI.renderToolCall, removeToolCalls, addCost methods"
```

---

## Task 3: API module — tools, tool loop, usage tracking

**File:** `claude-local.html`
**Where:** Replace the entire `API` object (from `const API = {` to the closing `};`).

This is the largest change. Read the current API object carefully before replacing.

**Step 1: Locate the API object boundaries**

Search for `const API = {` — it starts around line 1093. Search for the next `};` after `_parseStream` — it's the end of the API object around line 1174.

**Step 2: Replace the API object**

Replace the entire `const API = { ... };` block with this:

```js
const API = {
  BASE: 'https://api.anthropic.com/v1/messages',

  TOOLS: [
    {
      type: 'web_search_20250305',
      name: 'web_search'
    },
    {
      name: 'fetch_url',
      description: 'Fetch the content of a URL and return it as plain text. Use this to read web pages, API documentation, or any publicly accessible URL provided by the user.',
      input_schema: {
        type: 'object',
        properties: {
          url: { type: 'string', description: 'The full URL to fetch (must start with http:// or https://)' }
        },
        required: ['url']
      }
    }
  ],

  async _executeTool(name, input) {
    if (name !== 'fetch_url') return 'Error: unknown tool';
    const url = input.url;
    if (!url) return 'Error: no URL provided';
    try {
      const res = await fetch(url, { headers: { 'Accept': 'text/html,text/plain,application/json,*/*' } });
      if (!res.ok) return `Error: HTTP ${res.status} from ${url}`;
      const raw = await res.text();
      // Strip HTML tags and collapse whitespace for readability
      const text = raw
        .replace(/<style[^>]*>[\s\S]*?<\/style>/gi, '')
        .replace(/<script[^>]*>[\s\S]*?<\/script>/gi, '')
        .replace(/<[^>]+>/g, ' ')
        .replace(/&nbsp;/g, ' ')
        .replace(/&lt;/g, '<').replace(/&gt;/g, '>').replace(/&amp;/g, '&')
        .replace(/\s+/g, ' ')
        .trim();
      return text.slice(0, 20000) + (text.length > 20000 ? '\n\n[truncated at 20,000 chars]' : '');
    } catch (err) {
      const msg = err.message || String(err);
      if (msg.toLowerCase().includes('cors') || msg.toLowerCase().includes('failed to fetch')) {
        return `Error: CORS — ${url} blocked cross-origin requests. The page cannot be fetched from the browser.`;
      }
      return `Error: ${msg}`;
    }
  },

  async _parseStream(res, onToken, onWebSearch, onFetch) {
    const reader = res.body.getReader();
    const decoder = new TextDecoder();
    let buffer = '';
    const blocks = {};
    let usage = { input_tokens: 0, output_tokens: 0 };

    try {
      outer: while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        buffer += decoder.decode(value, { stream: true });
        const lines = buffer.split('\n');
        buffer = lines.pop();

        for (const line of lines) {
          if (!line.startsWith('data: ')) continue;
          const raw = line.slice(6).trim();
          if (raw === '[DONE]') break outer;
          let event;
          try { event = JSON.parse(raw); } catch { continue; }

          switch (event.type) {
            case 'message_start':
              usage.input_tokens += event.message?.usage?.input_tokens || 0;
              break;

            case 'content_block_start': {
              const cb = event.content_block;
              blocks[event.index] = {
                type: cb.type,
                id: cb.id || null,
                name: cb.name || null,
                inputBuf: '',
                textBuf: ''
              };
              break;
            }

            case 'content_block_delta': {
              const b = blocks[event.index];
              if (!b) break;
              const d = event.delta;
              if (b.type === 'text' && d.type === 'text_delta') {
                b.textBuf += d.text;
                onToken(d.text);
              } else if (b.type === 'tool_use' && d.type === 'input_json_delta') {
                b.inputBuf += d.partial_json;
              }
              break;
            }

            case 'content_block_stop': {
              const b = blocks[event.index];
              if (b && b.type === 'tool_use') {
                try { b.input = JSON.parse(b.inputBuf || '{}'); } catch { b.input = {}; }
                if (b.name === 'web_search' && onWebSearch) {
                  onWebSearch(b.input.query || '');
                } else if (b.name === 'fetch_url' && onFetch) {
                  onFetch(b.input.url || '');
                }
              }
              break;
            }

            case 'message_delta':
              usage.output_tokens += event.usage?.output_tokens || 0;
              break;

            case 'message_stop':
              break outer;

            case 'error':
              throw new Error(event.error?.message || 'Stream error');
          }
        }
      }
    } catch (err) {
      if (err.name === 'AbortError') throw err;
      throw err;
    }

    const idxs = Object.keys(blocks).map(Number).sort((a, b) => a - b);
    const contentBlocks = idxs.map(i => {
      const b = blocks[i];
      if (b.type === 'text') return { type: 'text', text: b.textBuf };
      if (b.type === 'tool_use') return { type: 'tool_use', id: b.id, name: b.name, input: b.input || {} };
      return null;
    }).filter(Boolean);

    const toolCalls = contentBlocks.filter(b => b.type === 'tool_use' && b.name === 'fetch_url');
    return { contentBlocks, toolCalls, usage };
  },

  async _parseNonStream(res) {
    const data = await res.json();
    const contentBlocks = data.content || [];
    const toolCalls = contentBlocks.filter(b => b.type === 'tool_use' && b.name === 'fetch_url');
    const text = contentBlocks.find(b => b.type === 'text')?.text || '';
    const usage = {
      input_tokens: data.usage?.input_tokens || 0,
      output_tokens: data.usage?.output_tokens || 0
    };
    return { text, contentBlocks, toolCalls, usage };
  },

  async send({ messages, model, systemPrompt, maxTokens, stream, onToken, onWebSearch, onFetch, onDone, onError }) {
    const key = Store.getKey();
    if (!key) { onError('No API key set. Open Settings to add your key.'); return; }

    const controller = new AbortController();
    Store.controller = controller;

    let currentMessages = messages;
    const totalUsage = { input_tokens: 0, output_tokens: 0 };

    try {
      for (let iter = 0; iter < 10; iter++) {
        const body = {
          model, max_tokens: maxTokens,
          messages: currentMessages,
          stream,
          tools: this.TOOLS
        };
        if (systemPrompt && systemPrompt.trim()) body.system = systemPrompt.trim();

        const res = await fetch(this.BASE, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'x-api-key': key,
            'anthropic-version': '2023-06-01',
            'anthropic-dangerous-direct-browser-access': 'true',
            'anthropic-beta': 'web-search-2025-03-05'
          },
          body: JSON.stringify(body),
          signal: controller.signal
        });

        if (!res.ok) {
          let errMsg = `API error ${res.status}`;
          try { const e = await res.json(); errMsg = e.error?.message || errMsg; } catch {}
          onError(errMsg); return;
        }

        let turn;
        if (stream) {
          turn = await this._parseStream(res, onToken, onWebSearch, onFetch);
          // For streaming, text was already emitted via onToken; turn.text not needed here.
          // For non-streaming, turn.text has the full response.
        } else {
          turn = await this._parseNonStream(res);
        }

        totalUsage.input_tokens += turn.usage.input_tokens;
        totalUsage.output_tokens += turn.usage.output_tokens;

        // No client-side tool calls → done
        if (!turn.toolCalls || turn.toolCalls.length === 0) {
          onDone({ text: stream ? null : turn.text, usage: totalUsage });
          return;
        }

        // Execute fetch_url tool calls in the browser
        const toolResults = [];
        for (const call of turn.toolCalls) {
          const result = await this._executeTool(call.name, call.input);
          toolResults.push({ type: 'tool_result', tool_use_id: call.id, content: result });
        }

        // Build next turn: append assistant message (with tool_use blocks) + tool results
        currentMessages = [
          ...currentMessages,
          { role: 'assistant', content: turn.contentBlocks },
          { role: 'user', content: toolResults }
        ];
      }

      onError('Tool loop limit reached (10 iterations)');
    } catch (err) {
      if (err.name === 'AbortError') { onDone({ text: null, usage: totalUsage }); }
      else { onError(err.message || 'Network error'); }
    } finally {
      Store.controller = null;
    }
  }
};
```

**Step 3: Open in browser and verify no JS errors**

Open DevTools → Console. No errors on page load.

Open Settings, enter your API key, send a plain message (no tools). It should work as before.

**Step 4: Test web search**

Send: `"What is the latest version of the Anthropic API?"` — the model should search and return an answer with current info. Check that no errors appear in the console.

**Step 5: Test fetch_url**

Send: `"Fetch https://httpbin.org/get and tell me what it returns"` — `httpbin.org` has CORS enabled. The model should fetch the URL and report the JSON response.

**Step 6: Commit**

```bash
git add claude-local.html
git commit -m "feat: add tool loop, web search, and URL fetch to API module"
```

---

## Task 4: Update App.sendMessage() to wire tool callbacks and cost display

**File:** `claude-local.html`
**Where:** `App.sendMessage()` method, around line 1226.

The key changes:
1. `onDone` callback now receives `{ text, usage }` instead of a bare string/null
2. Add `onWebSearch` and `onFetch` callbacks that call `UI.renderToolCall()`
3. After `onDone`, call `UI.removeToolCalls()` + `UI.addCost()`

**Step 1: Read `App.sendMessage()` current code**

Read from `async sendMessage()` to the `await API.send({...})` call to understand the current shape.

**Step 2: Replace the callbacks and API.send() call**

Find this block in `sendMessage()`:

```js
    const onDone = (fullText) => {
      Store.generating = false;
      UI.setGenerating(false);
      UI.removeTypingIndicator();

      const final = fullText !== null ? fullText : this._streamContent;

      if (!assistantEl && final) {
        assistantEl = UI.renderAssistantPlaceholder();
        UI.updateMessageContent(assistantEl, final);
      } else if (assistantEl && final) {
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
```

Replace it with:

```js
    const onDone = ({ text: fullText, usage }) => {
      Store.generating = false;
      UI.setGenerating(false);
      UI.removeTypingIndicator();
      UI.removeToolCalls();

      const final = fullText !== null ? fullText : this._streamContent;

      if (!assistantEl && final) {
        assistantEl = UI.renderAssistantPlaceholder();
        UI.updateMessageContent(assistantEl, final);
      } else if (assistantEl && final) {
        UI.updateMessageContent(assistantEl, final);
      }

      if (final) {
        Store.addMessage(conv.id, { role: 'assistant', content: final, ts: Date.now() });
        Store.saveConvs();
        if (assistantEl && usage) {
          UI.addCost(assistantEl, usage.input_tokens, usage.output_tokens, freshConv.model);
        }
      }
    };

    const onError = (errMsg) => {
      Store.generating = false;
      UI.setGenerating(false);
      UI.removeTypingIndicator();
      UI.removeToolCalls();
      UI.showToast(errMsg, 'error');
      UI.renderMessage({ role: 'assistant', content: errMsg, error: true, ts: Date.now() });
    };

    const onWebSearch = (query) => { UI.renderToolCall('web_search', query); };
    const onFetch = (url) => { UI.renderToolCall('fetch_url', url); };

    await API.send({
      messages: apiMessages,
      model: freshConv.model,
      systemPrompt: freshConv.systemPrompt,
      maxTokens: Store.settings.maxTokens,
      stream: Store.settings.stream,
      onToken, onWebSearch, onFetch, onDone, onError
    });
```

**Step 3: Open in browser and do a full end-to-end test**

1. Send a plain message — response works, ⚡ cost appears in message header, tooltip shows token counts.
2. Send `"Search for today's Claude API pricing"` — "Searching..." indicator appears briefly, then disappears, response shows with cost.
3. Send `"Fetch https://httpbin.org/json and tell me the keys in the response"` — "Fetching httpbin.org/json" indicator appears, model responds with the fetched data, cost shows.
4. Switch model from Sonnet to Opus, send a message — cost updates to use Opus pricing. Switch back.
5. Test abort: start a long response, press Stop — no JS errors, partial response preserved.

**Step 4: Commit**

```bash
git add claude-local.html
git commit -m "feat: wire tool callbacks and cost display into App.sendMessage"
```

---

## Done

After Task 4 passes all manual tests, the feature is complete:
- Web search works (Anthropic server-side, no extra key)
- URL fetch works (browser-side, subject to CORS)
- ⚡ cost shows on every assistant message with token tooltip
- Model switching correctly affects both API calls and cost calculation
