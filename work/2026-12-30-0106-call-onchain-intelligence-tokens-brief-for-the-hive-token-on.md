# Call onchain-intelligence tokens.brief for the HIVE token on Base (0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3) and ask for its top holder list with each holder's address and percentage of total supply, plus the concentration figures, returning the top 10 holders. Label any holder that is a liquidity pool, burn address, or infrastructure wallet separately from the rest, and flag any figure that cannot be verified against the chain. Do not query any other service, post anything, or give trading advice.

**Done**

2026-12-30 01:06 UTC, spent $0.05

Thought with claude-haiku-5-5, deepseek/deepseek-v4.1-flash (6 calls): tokens not reported. Known cost $0.0520; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0520.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3911

```json
{
  "read": "tokens.brief",
  "subject": "0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3 on base",
  "status": "complete",
  "summary": "Token intelligence for 0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3 on base: money flows, buyers and sellers, price history.",
  "cards": [
    {
      "title": "Money flows",
      "summary": "Money flows: Public figure net flow USD $0.00; Public figure wallet count 0; Top PnL net flow USD $0.00.",
      "metrics": [
        {
          "label": "Public figure net flow USD",
          "value": "$0.00"
        },
        {
          "label": "Public figure wallet count",
          "value": "0"
        },
        {
          "label": "Top PnL net flow USD",
          "value": "$0.00"
        },
        {
          "label": "Top PnL wallet count",
          "value": "0"
        },
        {
          "label": "Whale net flow USD",
          "value": "$0.00"
        },
        {
          "label": "Whale wallet count",
          "value": "0"
        },
        {
          "label": "Smart trader net flow USD",
          "value": "$0.00"
        },
        {
          "label": "Smart trader wallet count",
          "value": "0"
        }
      ],
      "observations": [
        "row"
      ],
      "attributionRequired": true
    },
    {
      "title": "Buyers and sellers",
      "summary": "Buyers and sellers: Bought token volume $253,850,850; Sold token volume $79,408,392; Token trade volume $333,259,242.",
      "metrics": [
        {
          "label": "Bought token volume",
          "value": "$253,850,850"
        },
        {
          "label": "Sold token volume",
          "value": "$79,408,392"
        },
        {
          "label": "Token trade volume",
          "value": "$333,259,242"
        },
        {
          "label": "Bought volume USD",
          "value": "$493"
        },
        {
          "label": "Sold volume USD",
          "value": "$152"
        },
        {
          "label": "Trade volume USD",
          "value": "$646"
        },
        {
          "label": "Net token volume",
          "value": "$174,442,458"
        },
        {
          "label": "Net volume USD",
          "value": "$341"
        }
      ],
      "observations": [
        "row",
        "row",
        "row",
        "row",
        "row",
        "row"
      ],
      "attributionRequired": true
    },
    {
      "title": "Buyers and sellers",
      "summary": "Buyers and sellers: Bought token volume $111,169,717; Sold token volume $859,000,000; Token trade volume $970,169,717.",
      "metrics": [
        {
          "label": "Bought token volume",
          "value": "$111,169,717"
        },
        {
          "label": "Sold token volume",
          "value": "$859,000,000"
        },
        {
          "label": "Token trade volume",
          "value": "$970,169,717"
        },
        {
          "label": "Bought volume USD",
          "value": "$236"
        },
        {
          "label": "Sold volume USD",
          "value": "$1,269"
        },
        {
          "label": "Trade volume USD",
          "value": "$1,505"
        },
        {
          "label": "Net token volume",
          "value": "$747,830,283"
        },
        {
          "label": "Net volume USD",
          "value": "$1,033"
        }
      ],
      "observations": [
        "row",
        "row",
        "row",
        "row",
        "row",
        "row"
      ],
      "attributionRequired": true
    },
    {
      "title": "Price history",
      "summary": "Price history: Token address 0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3; Volume $80,202,302; Volume USD $139.",
      "metrics": [
        {
          "label": "Token address",
          "value": "0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3"
        },
        {
          "label": "Volume",
          "value": "$80,202,302"
        },
        {
          "label": "Volume USD",
          "value": "$139"
        },
        {
          "label": "Volume",
          "value": "$290,741,822"
        },
        {
          "label": "Volume USD",
          "value": "$492"
        },
        {
          "label": "Volume",
          "value": "$14,073,928"
        },
        {
          "label": "Volume USD",
          "value": "$23.51"
        },
        {
          "label": "Volume",
          "value": "$1,138,453"
        }
      ],
      "observations": [
        "row $139",
        "row $492",
        "row $23.51",
        "row $1.93",
        "row $16.60",
        "row $64.16"
      ],
      "attributionRequired": false
    }
  ],
  "riskFlags": [],
  "attribution": {
    "required": true,
    "text": "Powered by Nansen API"
  },
  "generatedAt": "2026-12-30T01:06:03.607Z"
}
```
