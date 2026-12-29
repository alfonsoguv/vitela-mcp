---
name: company-accounts
description: Look up, compare and rank the annual accounts of companies with Vitela's read-only tools. For questions about a company's revenue, profit, balance sheet, cash flow or ratios in past fiscal years.
license: MIT
---

# Annual accounts with Vitela

1. Pick the tool by the question.
   - One company: `cuentas_empresa`, with a name, ticker, ISIN, LEI or regulator ID.
   - Two to ten companies: `comparar_empresas`.
   - The largest or smallest of a country or of the world: `ranking`, with the line item or ratio and the fiscal year.
   - A line item outside the usual ones (dividends, inventories, leases…): `hechos_xbrl`.
   - What is covered: `paises` and `metricas_disponibles`.
2. Check the company. If the result carries `aviso` or `otras_coincidencias`, make sure it is the one the user means; if not, ask.
3. Read the amounts. They are in euros and in units, not thousands. `en_moneda_original` has the main figures in the currency the company reports in.
4. Read the year. `ejercicio` is the fiscal year; a closing from January to May belongs to the previous one. Give the closing date (`fecha_cierre`) next to the figure.
5. Name the source given in `fuente` and link the company's page given in `ficha`.
6. If a company or a year is not in the database, say so. Do not fill the gap with an estimate.

The data are historical: no share prices, no forecasts, no investment advice.
