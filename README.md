# Vitela: company accounts worldwide (MCP server)

Vitela gives an AI assistant the **annual accounts of more than 25,000 companies in about 120 countries**, taken from official filings: income statement, balance sheet, cash flow, ratios and rankings, in euros.

```text
https://vitela.ai/mcp
```

- Remote server, Streamable HTTP. **Free, read-only, no account and no API key.**
- In the official MCP Registry as `ai.vitela/cotizadas`, in [Claude's connector directory](https://claude.ai/directory/vitela) and on [Glama](https://glama.ai/mcp/connectors/ai.vitela/cotizadas).
- Documentation: <https://vitela.ai/en/mcp/> · Every company also has a public page on <https://vitela.ai/en/>.

The server is hosted and its code is not public. This repository holds what you need to use it: this guide, a Claude Code plugin with a skill, a Gemini CLI extension and the registry record.

## Connect

**Claude (web and desktop):** Settings → Connectors → Add custom connector, and paste `https://vitela.ai/mcp`.

**ChatGPT:** in developer mode, create a connector with the same address.

**Claude Code**

```bash
claude mcp add --transport http vitela https://vitela.ai/mcp
```

Or install the plugin, which adds the server and a skill that explains which tool fits which question:

```text
/plugin marketplace add alfonsoguv/vitela-mcp
/plugin install vitela@vitela-mcp
```

**Cursor** (`~/.cursor/mcp.json`) and other clients that use an `mcpServers` file

```json
{
  "mcpServers": {
    "vitela": { "type": "http", "url": "https://vitela.ai/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "vitela": { "type": "http", "url": "https://vitela.ai/mcp" }
  }
}
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/alfonsoguv/vitela-mcp
```

## Tools

All nine are read-only.

| Tool | What it does |
|---|---|
| `cuentas_empresa` | The accounts of one company by fiscal year, up to 20 years: income statement, balance sheet, cash flow and ratios. Takes a name, brand, ticker, ISIN, LEI or regulator ID |
| `buscar_empresas` | Finds companies by name, brand or ticker, or lists those of a country, market or sector |
| `ranking` | The largest or smallest companies by a line item or ratio in a fiscal year, in one country or worldwide |
| `comparar_empresas` | Puts 2 to 10 companies side by side, even from different countries |
| `hechos_xbrl` | Any line item exactly as tagged in the company's filing (dividends paid, inventories, leases…) |
| `paises` | The countries covered, with their number of companies and years |
| `metricas_disponibles` | The line items and ratios, with their definitions, and the coverage of the database |
| `search`, `fetch` | Search, and the full accounts of one company as a document with a link to cite, for research tools |

## Examples

Answers checked against the server on 29 December 2026.

- **"Which ten companies in the world had the highest revenue in 2025?"** Amazon (€634.5bn), Walmart (€624.6bn), UnitedHealth (€396.1bn), Apple (€376.4bn), Alphabet (€356.5bn), CVS Health, PetroChina, McKesson, Sinopec and Berkshire Hathaway.
- **"Compare revenue, net profit and net margin of Toyota, Stellantis and Ford in their latest fiscal year."** Toyota €290.0bn and €22.8bn (year ending in March 2026), Stellantis €153.5bn and −€22.3bn, Ford €165.7bn and −€7.2bn.
- **"Which Spanish listed company had the highest net profit in 2025?"** Banco Santander (€15.5bn), then BBVA (€11.1bn) and Iberdrola (€6.8bn).
- **"How much did Iberdrola pay in dividends in 2025, according to its annual report?"** €1,275 million, as tagged in its cash flow statement.

## Reading the figures

- **Euros, and units.** Amounts are in euros and in units, not thousands. Accounts in other currencies are converted at European Central Bank reference rates: the balance sheet at the closing date, flows at the average of the year. The main figures also come in the currency the company reports in.
- **Fiscal year.** It is the year of the closing date, except for closings from January to May, which belong to the previous year. Inditex's year ending on 31 January 2026 is its fiscal year 2025.
- **Net profit** includes minority interests, so it can differ from the profit attributable to shareholders that companies announce.
- **Source.** Every company comes with the source of its accounts and a link to its page on vitela.ai.

## Sources and limits

SEC EDGAR for the United States and foreign companies that file there; ESEF reports for the EU, the UK, Norway and Iceland; CNMV (Spain), CNINFO (China), DART (South Korea), KAP (Turkey), CVM (Brazil), CNBV and BIVA (Mexico), and the exchanges or company registers of other countries. How the data are built: <https://vitela.ai/en/metodologia/>.

- Annual figures only. No quarterly reports, no share prices, no forecasts and no investment advice.
- Coverage is uneven. Germany, Japan, India and Switzerland are thin, and most unlisted companies are missing. If a company is not in the database, the server says so.
- Where accounts are published only as PDF, figures are extracted from the document and kept only if the statements add up.
- All users share one request limit per minute. If you reach it, wait a minute.

**What it sends:** nothing runs on your computer. The skill is plain text. When the assistant calls a tool, the arguments of that call (for example, a company name, a country and a year) go to `https://vitela.ai/mcp` over HTTPS and the accounts come back. Nothing else is sent, and there is no other destination.

**Privacy:** the server keeps no record of what you ask or of IP addresses. It only counts how often each tool is used. See the [privacy policy](https://vitela.ai/en/privacidad/) and the [terms of use](https://vitela.ai/en/aviso-legal/).

A figure that does not add up? <hola@vitela.ai>

## Licence

The contents of this repository are under the [MIT licence](LICENSE). The data served by vitela.ai are not part of it: their terms are in the [terms of use](https://vitela.ai/en/aviso-legal/).
