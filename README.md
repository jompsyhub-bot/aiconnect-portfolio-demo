# AI Connect portfolio demo

A one-page portfolio whose AI chat answers on each visitor's own
ChatGPT / Claude / Gemini account, using
[TensorPass AI Connect](https://github.com/tensorpass/aiconnect)
(`@tensorpass/aiconnect-elements` Web Components build). No build step,
no API key on the page, no per-answer cost to the site.

## Run it

Serve the folder over HTTP (the chat needs http://localhost or https):

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Install [AI Wallet](https://tensorpass.app) in your browser and connect an
AI account, then ask the chat about my stack or projects.

## Site key (free answers for visitors without a wallet)

```bash
npx @tensorpass/aiconnect site-key <your-domain>
```

Then add `data-site-key="tpk_..."` to the script tag in `index.html` and
publish `tensorpass-key=tpk_...` at `/.well-known/tensorpass-site.txt`.

## Notes from building this

- Omitting the `mcp` attribute gives a chat grounded only in the system
  prompt — right for a static page. Pointing `mcp` at an address with no
  MCP server behind it fails every question, so don't add it until a
  server exists.
- Next step: a small FastAPI MCP server exposing `search_projects` so
  answers come from live data instead of the prompt.

Built by Owoeye Moses ([@jompsyhub-bot](https://github.com/jompsyhub-bot)) —
backend engineer, Python/FastAPI/Node.js/PostgreSQL/AWS.
