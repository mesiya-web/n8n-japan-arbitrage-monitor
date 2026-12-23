# n8n Japan Arbitrage Monitor (Mercari Japan × Yahoo! Auctions Sold Comps)

Free, import-ready **n8n** workflows (standard nodes only — no community nodes required) that spot underpriced listings on **Mercari Japan** by benchmarking them against real **Yahoo! Auctions Japan** completed sales (sold comps), and send rich **Discord** alerts.

Useful for cross-border resellers, collectors, eBay/Buyee sourcing, TCG traders, camera buyers, and JDM car-parts hunters.

---

## Why Two Marketplaces?

Checking Mercari alone only tells you what sellers *ask*. Pairing it with Yahoo! Auctions Japan `closedsearch` gives you the actual **median finalized sold price** (`medianSoldPriceJpy`) so you immediately see the real JPY spread before buying.

- **Mercari Japan**: [mesia/mercari-japan-price-monitor](https://apify.com/mesia/mercari-japan-price-monitor) — active listings, price-drop delta tracking, English condition grades, noise filtering.
- **Yahoo! Auctions Japan**: [mesia/yahoo-auctions-japan-monitor](https://apify.com/mesia/yahoo-auctions-japan-monitor) — completed auction sold comps (`searchMode: "sold"`), bid counts, watch counts, shipping totals.

---

## Included Workflows

| File | Description | Nodes Used |
| :--- | :--- | :--- |
| [`workflows/mercari-yahoo-arbitrage-discord.json`](workflows/mercari-yahoo-arbitrage-discord.json) | Fetches active Mercari listings, Yahoo! Auctions sold comps, and live ECB `JPY → USD` FX rate **in parallel**, applies `excludeKeyword` symmetrically to both marketplaces, computes median sold price & spread, caps to top 5 deals, and posts rich embeds to Discord. | Schedule Trigger, Manual Trigger, Set, HTTP Request (v4.2), Merge (v3), Code (v2), If (v2.2), Sticky Note |
| [`workflows/mercari-price-drop-simple-discord.json`](workflows/mercari-price-drop-simple-discord.json) | Lightweight standalone Mercari monitor that alerts Discord only on **new listings** and **price drops** using persistent delta state (`changesOnly: true`). | Schedule Trigger, Manual Trigger, Set, HTTP Request (v4.2), Code (v2), If (v2.2), Sticky Note |

> No secrets, API tokens, or webhook IDs are hardcoded in either JSON.

---

## Architecture

```mermaid
flowchart LR
    T["Schedule / Manual Trigger"] --> C["Config (Set)"]
    C --> M["Apify: Mercari Japan<br/>(on_sale listings)"]
    C --> Y["Apify: Yahoo! Auctions<br/>(sold comps)"]
    C --> FX["Free FX API<br/>(Frankfurter JPY → USD)"]
    M --> J["Merge (Append, 3 inputs)"]
    Y --> J
    FX --> J
    J --> K["Code: Symmetric Exclude Filter,<br/>Median + USD Spread & Embeds (max 5)"]
    K --> I{"Has Deals? (dealCount > 0)"}
    I -->|Yes| D["POST Discord Webhook"]
```

### Workflow Canvas

![n8n Workflow Canvas](docs/n8n-workflow-canvas.jpg)

---

## 5-Minute Setup

1. **Create an Apify account** (Free tier includes **$5/month** in credits, no credit card needed) and copy your **Personal API Token** from *Settings → Integrations*.
2. **Create a Discord Webhook**:
   - Open your Discord server → *Server Settings → Integrations → Webhooks → New Webhook* → **Copy Webhook URL**.
3. **Import the workflow into n8n**:
   - Open n8n → *Workflows → Import from File* → select `workflows/mercari-yahoo-arbitrage-discord.json` (or the simpler Mercari-only file).
4. **Add Apify authentication** (no token in JSON):
   - Open **Fetch Mercari Listings** → *Credential for HTTP Header Auth* → **Create New**:
     - **Name**: `Authorization`
     - **Value**: `Bearer YOUR_APIFY_API_TOKEN`
   - Select the same credential in **Fetch Yahoo Sold Comps**.
5. **Edit the `Config` node**:
   - Set `keyword`, `excludeKeyword`, `minPriceJpy`, `maxPriceJpy`, `minDiscountPctVsSoldMedian`, and paste your `discordWebhookUrl`.
6. **Test it**:
   - Click **Execute Workflow** (`Manual Trigger`). Leave `changesOnly: false` on your first run so matching deals appear right away.
   - Once verified, switch `changesOnly` to `true` and activate the workflow schedule.

---

## Cost Estimate (Transparent Breakdown)

Both Apify Actors use **Pay-Per-Event (PPE)** pricing with **platform compute usage included** (256 MB RAM, zero browser overhead):

| Actor | Start Fee | Per-Item Fee | Unchanged Items (`changesOnly: true`) |
| :--- | :---: | :---: | :---: |
| `mesia/mercari-japan-price-monitor` | `$0.002` | `$0.0012` (`$1.20 / 1K`) | **`$0` (skipped)** |
| `mesia/yahoo-auctions-japan-monitor` | `$0.002` | `$0.00075` (`$0.75 / 1K`) | **`$0` (skipped)** |

**Typical workflow totals:**
- **Arbitrage workflow (full 40 Mercari + 40 Yahoo! comps)**: up to **`~$0.08` per run** (or **`~$0.024`** if you lower `maxItems` to `10` while testing). The Apify **$5/month free tier** covers **~60 full runs** or **200+ light test runs**.
- **Simple Mercari workflow (`changesOnly: true`)**: **`$0.002` per check** when nothing changed (up to **2,500 checks/month** on the $5 free tier), plus `$0.0012` per new/dropped listing.

---

## Common Customization Presets

Edit these values in the `Config` node:

| Niche | `keyword` | `excludeKeyword` | `minPriceJpy` | `maxPriceJpy` | `minDiscountPctVsSoldMedian` |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **New Nintendo 3DS LL (Default)** | `Newニンテンドー3DS LL` | `ジャンク 画面割れ ソフトのみ 箱のみ 充電器` | `12000` | `38000` | `15` |
| Vintage Film Cameras | `Nikon FM2` | `ジャンク モルト 説明書 ストラップ レンズのみ` | `15000` | `60000` | `20` |
| PS Vita Handhelds | `PS Vita PCH-2000` | `ジャンク ソフトのみ 箱のみ 充電器` | `8000` | `25000` | `15` |
| Pokemon Cards (PSA10 / Box) | `ポケモンカード 151 BOX` | `オリパ 空箱 レプリカ` | `5000` | `30000` | `15` |
| JDM Car Parts | `RAYS TE37` | `ステッカー センターキャップ` | `15000` | `180000` | `20` |
| Luxury Bags | `ルイヴィトン バッグ` | `空箱 保存袋 紙袋 ショッパー` | `15000` | `120000` | `20` |

> Tip: `excludeKeyword` is applied to **both** Mercari listings and Yahoo! Auctions sold comps so junk, broken units, and empty boxes never skew the sold median. Live `JPY → USD` estimates come from the free ECB [Frankfurter API](https://frankfurter.dev/) (no API key required; automatically falls back to JPY-only if unreachable).

---

## Sample Output & Discord Preview

- Parsed JSON output: [`sample-output/sample-deals.json`](sample-output/sample-deals.json)
- Raw Discord Webhook payload: [`sample-output/sample-discord-payload.json`](sample-output/sample-discord-payload.json)

### Discord Alert Preview

![Discord Alert Preview](docs/discord-alert-preview.jpg)

---

## Notes & Rate-Limit Safety

- Discord messages are capped at **5 embeds per execution** to stay within webhook rate limits.
- Both Actors run at **256 MB RAM** via direct HTTP/API requests with built-in exponential backoff (and JP Residential Proxy fallback on HTTP 403/429 for Mercari).
- Default delta state stores (`n8n-japan-arbitrage-mercari` and `n8n-mercari-simple-monitor`) keep tracking separate per workflow.

## License

MIT — see [`LICENSE`](LICENSE).
