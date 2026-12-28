---
name: creditseason
description: Check published South African loan terms with the Credit Season MCP server. Use when the user asks which South African lenders cover an amount and repayment period, whether a provider lends directly or passes enquiries to lenders, or what a first-time borrower can get by the published limits.
---

# Credit Season

The `creditseason` MCP server (https://creditseason.com/mcp) is read-only and needs no API key. Its explanations are in English or Afrikaans.

- `list_providers(product_type?, provider_type?, language?)`: covered products and their IDs.
- `compare_loans(amount, term_months?, product_type?, provider_type?, language?)`: checks a whole rand amount and a term in months against published ranges.
- `get_loan_terms(product_id, language?)`: one product's limits, first-loan and repeat-customer maximums, NCR number and sources.

How to use it:

1. Pass the amount in whole rand: 3000 means R3 000.
2. Set `language` to `af` when the user writes in Afrikaans.
3. Report `matches` and `unconfirmed` separately. An unconfirmed product has a missing or conflicting term or limit, so do not say it fits.
4. Keep direct lenders and matching services apart. A matching service passes the enquiry to a lender and does not lend.
5. Do not present a repeat-customer or general maximum as a first-loan limit. If `first_loan_max` is `null`, say that it is not confirmed.
6. A match is not an approval. Never predict whether a lender will accept the user, and do not ask for income, ID numbers or bank data.
7. The data has no interest, fees or total repayment, so do not name a cheapest loan.
8. Give the source and check date with each figure. Say that Credit Season covers selected partner providers, not the whole market.
9. If the result has an error code, correct the named argument or ask the user. Do not drop a filter silently.
