# WebDokan MCP — Universal AI Shopping & Retail Discovery Plugin

**WebDokan** connects **ChatGPT, Claude, Cursor, Codex, VS Code**, and any MCP-compatible AI agent to WebDokan's Universal Smart Retail OS & Hyper-Local Marketplace in Bangladesh.

- **Repository:** https://github.com/webdokanos/mcp
- **Live MCP Endpoint:** `https://webdokan.com/mcp` (Streamable HTTP)
- **Authentication:** None (`No authentication` — 100% public, read-only catalog & store data)
- **Website:** https://webdokan.com
- **Privacy Policy:** https://webdokan.com/privacy
- **Support:** https://webdokan.com/contact

---

## Quick Connect via Shell / CLI (Developers & AI Agents)

Because `https://webdokan.com/mcp` is hosted and live, **no local server setup is required**. Connect in one command:

### 1. Claude Code CLI
```bash
claude mcp add --transport http webdokan https://webdokan.com/mcp
```

### 2. Cursor / Codex / VS Code (Download `.mcp.json` from GitHub)
```bash
curl -fsSL https://raw.githubusercontent.com/webdokanos/mcp/main/.mcp.json -o .mcp.json
```

### 3. Inspect & Test Live Tools with MCP Inspector
```bash
npx @modelcontextprotocol/inspector https://webdokan.com/mcp
```

### 4. Verify Live Endpoint via `curl`
```bash
curl -s -X POST https://webdokan.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Use in ChatGPT

### Option A: Custom MCP Server (Recommended — No ZIP Required)
1. Open [ChatGPT Plugins](https://chatgpt.com/plugins)
2. Click **Add** → **Add custom MCP server**
3. Enter:
   - **Name:** `WebDokan`
   - **Description:** `Discover products, compare prices, check local store availability, and find nearby retailers across WebDokan's universal retail network.`
   - **Server URL:** `https://webdokan.com/mcp`
   - **Authentication:** `No authentication`
4. Confirm and click **Create as a plugin**

### Option B: Upload Plugin Archive (ZIP)
1. Download `webdokan-chatgpt-plugin.zip` from [Releases](https://github.com/webdokanos/mcp/releases) (or zip this repository).
2. In [ChatGPT Plugins](https://chatgpt.com/plugins), click **Add** → **Upload plugin archive**.

---

## Available Read-Only Tools (9)

| Tool | Description |
|---|---|
| `search_products` | Search products across all active WebDokan retail departments by keyword, category, brand, BDT price range, or location. |
| `get_product_details` | Retrieve verified product details, BDT pricing, specifications, images, rating summary, and store count. |
| `compare_products` | Compare 2–4 products side-by-side on price, aligned specifications, and store availability. |
| `find_stores` | Find active local retailers by city/area name, coordinates + radius, product ID, or category. |
| `check_product_availability` | Check store-level stock status (`in_stock`, `low_stock`, `out_of_stock`, `unknown`), BDT price, and inventory freshness. |
| `get_store_details` | Retrieve public storefront info (name, address, hours, delivery/servicing flags, map link, public contact if enabled). |
| `get_store_products` | Browse or search products listed by a specific WebDokan retail store. |
| `get_departments_and_categories` | List active retail departments and their category/subcategory hierarchy. |
| `check_product_compatibility` | Check hardware compatibility and fit score between a product and a smartphone/device model. |

---

## Security & Privacy Guarantee

- **Zero Credentials:** Never requests, accepts, or transmits WebDokan account passwords, cookies, API keys, or session tokens.
- **Public Data Only:** Exposes only explicitly approved public catalog, specification, store directory, and public stock-visibility fields.
- **No Private Customer or Merchant Data:** Never accesses customer orders, purchase history, IMEI/warranty records, wallets, or merchant secrets.
