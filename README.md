<p align="center"><img src="icon.png" width="120" height="120" alt="Credit Season logo"></p>

[![Credit Season MCP connector](https://glama.ai/mcp/connectors/com.creditseason/mcp-server/badges/score.svg)](https://glama.ai/mcp/connectors/com.creditseason/mcp-server)

# Credit Season MCP Server

A provider advertises loans of up to R4,000. Does that mean you can borrow R3,000 for three months? The amount fits, but the repayment period may be missing.

Credit Season helps your AI assistant check both figures. It groups direct lenders and loan-matching services separately, shows which providers publish a suitable repayment period and flags the ones that leave it unclear.

Use English or Afrikaans. No Credit Season account or API key is required. This repository contains connection settings and documentation for the hosted service.

- **Server URL:** `https://creditseason.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none
- **Registry name:** `com.creditseason/mcp-server`
- **Documentation:** [creditseason.com/mcp-server](https://creditseason.com/mcp-server/), also [in Afrikaans](https://creditseason.com/af/mcp-server/)

**What you can check**

- Compare published amounts and repayment periods for selected South African credit products.
- See whether a business lends directly or helps you find a lender.
- Check first-time and repeat borrowing limits where published. Follow each source and see when it was checked.

**Try it**

1. Which direct lenders in the Credit Season comparison publish terms that cover R3,000 over three months? List providers with missing repayment periods separately.
2. Which direct lenders and matching services does Credit Season compare? What does each type of provider do?
3. Kies een van die direkte leners in die Credit Season-vergelyking. Watter voorwaardes publiseer dié uitlener vir nuwe kliënte? Wys die bron en die datum waarop dit nagegaan is.

**How to interpret the results**

Published limits describe products. Only the lender can confirm your terms and decide whether to approve an application. A displayed NCR number comes from the stated source. Check the lender in the NCR register before relying on it.

Credit Season covers selected providers and may earn referral fees through its website. Partner agreements decide which providers are included; they do not change the order or the figures. The connector takes no applications and lists providers alphabetically within each group.

## Tools

| Tool | What it does |
|---|---|
| `list_providers` | Lists selected providers and product IDs, with published ranges and sources. |
| `compare_loans` | Checks an amount and an optional repayment period. Returns confirmed matches and entries with missing information separately. |
| `get_loan_terms` | Looks up one product by ID and shows its published terms, limitations and source dates. |

All three tools only read public information. Each takes an optional `language`: `en` (default) or `af`.

### Reading a response

- Amounts are strings in rand, such as `"3000.00"`. Input amounts are whole rand, not cents.
- A `null` value has a reason in `null_reasons`, for example `UNKNOWN`, `CONFLICTING` or `STALE`.
- `first_loan_max` is the published limit for a new customer. When it is `null`, the general maximum is not a promise to a first-time borrower.
- `evidence` lists the source URL and the date each field was last checked. Figures checked more than 60 days ago carry a warning. Figures older than 90 days are left out.
- Interest, fees and total repayment are not covered, so the results cannot show which loan is cheapest.

## Connect

In your MCP client, add a remote server using the URL above. Choose Streamable HTTP and no authentication. Start a new conversation and ask the assistant to list the available providers. If the connection fails, check the exact hostname and path against the documentation.

Copy the server URL exactly as shown. Use HTTPS, leave out www and do not add a trailing slash after /mcp. The documentation page is for your browser. Paste the server URL into your MCP client.

### Claude Code

```bash
claude mcp add --transport http creditseason https://creditseason.com/mcp
```

### Codex CLI

```bash
codex mcp add creditseason --url https://creditseason.com/mcp
```

### Project file

Claude Code also reads [`.mcp.json`](.mcp.json) from the project folder:

```json
{
  "mcpServers": {
    "creditseason": {
      "type": "http",
      "url": "https://creditseason.com/mcp"
    }
  }
}
```

The server was tested with Codex CLI and the official MCP SDK client. Other clients that support Streamable HTTP can use the same URL, but we have not tested them yet.

### Plugin

This repository also has the files of a Claude Code plugin with the server settings and a short skill:

```
/plugin marketplace add meelis545/creditseason-mcp
/plugin install creditseason@creditseason
```

## Troubleshooting

| Response | Meaning |
|---|---|
| 301, 308 or 404 | The URL has a trailing slash, `www` or a typo. Use `https://creditseason.com/mcp`. |
| 403 | The website's security service blocked your network, or a browser app called the server from an origin that is not allowed. |
| 405 | The address was opened in a browser. The server only answers `POST`. |
| 406 | The client must accept both `application/json` and `text/event-stream`. |
| 429 | A limit was reached: about 60 requests a minute per address, or the daily limit of the service. Wait for the time in `Retry-After`. |
| `isError` with a code | An argument is invalid. The message says which one and what to use instead. |

## Privacy and support

Only send the filters needed for the comparison. Leave out names, ID numbers, income, bank statements and account details. If a figure looks wrong, send the product name and public source URL to the support address below. Please keep personal financial information out of public GitHub issues.

The server does not store your amounts, terms, questions or answers. It keeps daily totals of calls per tool, result type and kind of client, such as Claude, OpenAI or robot. Cloudflare hosts the server and uses the IP address for a one-minute rate limit. Its technical request logs are kept for up to 7 days and can include the IP address and the name of the client, but not the content of the request. Details are in the [privacy section of the documentation](https://creditseason.com/mcp-server/#privacy).

Credit Season is run by Credit Season OÜ, which is not a lender. Support: [credit@creditseason.com](mailto:credit@creditseason.com)
