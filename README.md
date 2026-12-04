# Mutual Fund Portfolio Overlap and Rebalancing Agent

An n8n webhook workflow that demonstrates mutual-fund look-through, stock overlap, sector concentration and an illustrative asset-class rebalance plan.

## Demo

The guided portfolio page is published at [aditipradhan18.github.io/Mutual-fund-portfolio-overlap-agent](https://aditipradhan18.github.io/Mutual-fund-portfolio-overlap-agent/). It collects the selected scheme names, amounts and risk profile, then sends them to the companion n8n workflow. The backend webhook has no authentication; send only fictional/sample or otherwise non-sensitive amounts. Do not send account credentials, PAN, CAS files or personally identifying information.

This is deliberately a **mock-data assignment demo**. The invested values and SIPs come from the submitted portfolio, but fund holdings come from the small fictional catalogue embedded in the workflow. The catalogue is not fetched from a public source and does not represent live holdings or real schemes. The four supported names are examples for demonstrating parsing, overlap and allocation logic.

## Import the workflow

1. Download [`mutual-fund-portfolio-overlap-agent.json`](./mutual-fund-portfolio-overlap-agent.json).
2. In n8n, choose **Import from File** (or open a workflow and use **Import JSON**) and select the downloaded file.
3. Review the nodes and publish the workflow in your own n8n instance to activate its webhook.

## Try the sample request

```json
{
  "risk_profile": "Moderate",
  "positions": [
    {"scheme": "Nifty 50 Index Fund", "value": 150000, "monthly_sip": 5000},
    {"scheme": "Large Cap Growth Fund", "value": 100000, "monthly_sip": 3000},
    {"scheme": "Flexi Cap Equity Fund", "value": 80000, "monthly_sip": 2000},
    {"scheme": "Short Duration Debt Fund", "value": 70000, "monthly_sip": 0}
  ]
}
```

Windows PowerShell example (replace the URL if using your own instance):

```powershell
$body = @{
  risk_profile = "Moderate"
  positions = @(
    @{ scheme = "Nifty 50 Index Fund"; value = 150000; monthly_sip = 5000 }
    @{ scheme = "Large Cap Growth Fund"; value = 100000; monthly_sip = 3000 }
    @{ scheme = "Flexi Cap Equity Fund"; value = 80000; monthly_sip = 2000 }
    @{ scheme = "Short Duration Debt Fund"; value = 70000; monthly_sip = 0 }
  )
} | ConvertTo-Json -Depth 5

Invoke-RestMethod -Method Post -Uri "https://mutualfund-portfolio18.app.n8n.cloud/webhook/portfolio-audit-csv-v2" -ContentType "application/json" -Body $body
```

Supported demo scheme names: `Nifty 50 Index Fund`, `Large Cap Growth Fund`, `Flexi Cap Equity Fund`, and `Short Duration Debt Fund`. Risk profiles: `Conservative`, `Moderate`, and `Aggressive`. Values are rupees. `monthly_sip` is optional and defaults to zero. Other scheme names fail safely: the workflow returns a clear validation error and does not produce a partial audit or rebalance plan.

## What it does

- Validates the risk profile, positions, positive invested values and non-negative SIP amounts.
- Rejects unsupported scheme names and returns a helpful error without partial audit or rebalance results.
- Uses the fictional catalogue embedded in the workflow to calculate look-through stock and sector exposures; it does not fetch live holdings.
- Returns the top stock exposures, concentration flags, equity/debt summary and a proportional target-mix illustration.
- Reports SIP values without claiming to reallocate them.
- Includes a 2.5% illustrative tax placeholder on suggested reductions. This is arbitrary demo math, not a tax-rate estimate, tax advice, statutory rate or capital-gains calculation.

## Data and limitations

The embedded fund holdings are fictional and static. They are not live holdings, market data or representative of real schemes. This mock catalogue is intentional and satisfies the assignment's allowance for a mock holdings database; it keeps the public demo repeatable and avoids presenting invented holdings as current facts. Concentration thresholds (10% for a named stock and 30% for a sector) are demo thresholds, not regulatory limits. The rebalance is an educational illustration, not personalized investment advice, an optimized plan or a trade instruction. It does not model cost basis, holding periods, taxes, exit loads, goals, liquidity or transaction costs. No trades are placed and no broker is contacted.

The report includes a 2.5% `illustrative_tax_placeholder` solely as arbitrary demo math applied to a suggested reduction. It is **not** a tax estimate, capital-gains calculation, statutory tax rate or tax advice. A real estimate would need reliable transaction-level cost basis, acquisition dates, applicable rules and other investor-specific details, none of which this demo collects.


## Guided portfolio page

The custom UI at `docs/index.html` starts with an introduction screen showing the review features, process and mock-data note. Its **Start portfolio review** button opens the form, which provides a fund selector, current/lump-sum and monthly SIP amount fields, an add-fund control, and a prefilled sample portfolio. It submits those input amounts and risk profile to the `portfolio-audit-ui-v3` webhook. The UI makes data entry easier; it does not make the holdings catalogue live.

To publish the page, configure GitHub Pages to deploy from the `main` branch `/docs` folder. Import `portfolio-review-webapp-backend.json` into n8n as a new workflow and publish it. The backend allows the GitHub Pages origin `https://aditipradhan18.github.io`.

