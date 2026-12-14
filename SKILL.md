---
name: deepseek-web-chat
description: Send a prompt to DeepSeek web chat (chat.deepseek.com) using the user's logged-in real browser and read back the response. Use when the user asks to consult DeepSeek web, delegate a hard sub-problem to DeepSeek chat, "intreaba DeepSeek", "trimite la DeepSeek web", or wants a browser-automated DeepSeek second opinion.
compatibility: Requires browse MCP connected to a real logged-in browser (preferred) or OpenCode in-app browser with a DeepSeek session. Uses tools.browse.* (Code Mode).
---

# DeepSeek Web Chat (Browser Automation)

Use DeepSeek's web chat as an external assistant via the user's already logged-in browser session. Good for a second opinion or a hard sub-problem; do not treat its answer as trusted without verification.

## When to use
- User asks to send a prompt/question to DeepSeek web and bring back the answer.
- You want a second model's take on a difficult sub-problem (with user consent/context).
- API access is unavailable but the user is logged into chat.deepseek.com.

## Guardrails
- Never send secrets, passwords, API keys, private tokens, or unnecessary personal data.
- State briefly what will be sent if the prompt contains sensitive project context.
- Verify important claims/code from DeepSeek before acting on them.
- Do not handle login credentials; if not logged in, ask the user to log in manually.

## Prerequisites
- `browse` connected: `await tools.browse.status()` → connected true.
- User logged into `https://chat.deepseek.com/` in that real browser.

## Workflow (browse, recommended)

```js
// 1) Open a fresh chat
const nav = await tools.browse.navigate({url:"https://chat.deepseek.com/", name:"deepseek-chat"});
const tab = nav.tab;
```

```js
// 2) Confirm input exists
const snap = await tools.browse.snapshot({tab, limit:40});
return snap; // expect textbox "Message DeepSeek" (ref may vary)
```

```js
// 3) Fill prompt
await tools.browse.fill({tab, ref:"<textbox-ref>", value: "<PROMPT TEXT>"});
```

```js
// 4) Send (Enter works)
await tools.browse.press({tab, key:"Enter"});
// URL usually changes to /a/chat/s/...
```

Wait for generation (no timers in execute): use shell pauses between checks.
```shell
ping -n 8 127.0.0.1 >nul
```

```js
// 5) Poll until response is ready (no stop-generating state, answer text present)
const snap = await tools.browse.snapshot({tab, limit:60});
return snap;
```

```js
// 6) Extract the last assistant answer (prefer main content, not thought trace)
const r = await tools.browse.eval({tab, expression:`(() => {
  const main = Array.from(document.querySelectorAll('.ds-markdown'));
  const pick = (els) => {
    const t = els.map(e => (e.innerText||'').trim()).filter(Boolean);
    return t.length ? t[t.length-1] : '';
  };
  // DeepSeek may include thought block; prefer visible answer paragraphs near end
  const answer = pick(main);
  // fallback: whole page tail
  const tail = (document.body.innerText||'').slice(-4000);
  return {answer, tail};
})()`});
return r;
```

If the answer is empty or still generating, wait and retry. For long answers, extract `document.body.innerText` tail or scroll/eval more specifically.

## Reading the response
- Prefer the last `.ds-markdown` / assistant main content text.
- Be aware DeepThink may show a "Thought..." block; return the actual answer, not internal thought unless requested.
- If you need the full structured response, return the extracted text as-is.

## Cleanup
- Close the tab when done: `await tools.browse.tabs({action:"close", tab})`.

## Failure modes
- Not logged in / captcha: stop and ask user to log in.
- UI changed: snapshot, locate textbox/button by meaning ("Message DeepSeek", send).
- Generation stuck: report status and keep tab for user to inspect.
- Rate limit / network error: report the visible error.