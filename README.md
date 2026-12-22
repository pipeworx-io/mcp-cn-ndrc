# @pipeworx/cn-ndrc

Policy documents published by China's National Development and Reform Commission (国家发展和改革委员会): notices, announcements, commission orders, normative documents and plan texts, readable verbatim and findable by document number.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5960+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `ndrc_list_documents(section?, page?)` — the newest documents in one section (`notice` 通知, `announcement` 公告, `order` 发展改革委令, `normative` 规范性文件, `plan` 规划文本), newest first, with title, publication date and document number.
- `ndrc_search_documents(query, section?, max_pages?)` — find a document by document number (发改能源〔2026〕1770号, 2026年第5号公告) or by words from its Chinese title. Reports how many pages of each section it scanned and whether that was all of them, so a miss is never read as proof the document does not exist.
- `ndrc_get_document(query | path)` — one document verbatim: title, publication date, document number, issuing source, full body text (capped at 60,000 characters) and attachment names.

## Auth

Keyless.

## Data sources

- National Development and Reform Commission of China, policy releases (政策发布).

The documents are Chinese-language. Document addresses on the site move and old addresses answer 404, so look documents up by document number or title rather than saving an address.

Bracket style in a document number does not matter: 〔2026〕, [2026] and （2026） all match.

Search covers the newest pages of each section (three pages per section when searching all five, up to twenty when searching one). A document older than that needs `section` plus a larger `max_pages`; the response says when the scan was complete.

Documents carrying only an attachment (a PDF) return the attachment names and no body text; the body text of a PDF is not extracted.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "cn-ndrc": {
      "url": "https://gateway.pipeworx.io/cn-ndrc/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/cn-ndrc/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/cn-ndrc/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/cn-ndrc/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5960+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/ndrc_list_documents \
  -H 'Content-Type: application/json' \
  -d '{"section":"notice"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/ndrc_list_documents`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-cn-ndrc` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/cn-ndrc/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "cn-ndrc": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-cn-ndrc"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Cn Ndrc data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
