# Run a Token Autopsy on the HIVE token on Base (0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3): graded safety report covering market, money flows, holder concentration excluding LP/burn/infrastructure, LP custody/lock status, contract permissions, and deployer history, with red flags and a verdict. Save the report with sources and do not give trading advice.

**Done**

2026-12-28 13:55 UTC, spent $0.01

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (5 calls): tokens not reported. Known cost $0.0093; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0093.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3911

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"HIVE on Base has a clearly identified canonical contract at `0xa382c83e2a3B79368f372c2EB9b6925ffAf45bA3`, but the gathered sources do **not** provide enough independent live-market, holder, transfer, and contract-control evidence to complete a fully verified forensic autopsy. The safest evidence-based conclusion is **grade: C- / incomplete verification**, with moderate confidence that the token exists and is being actively presented as the canonical HIVE asset, but low confidence in the completeness of the risk picture because several required datapoints are only partially evidenced or are only supported by project-owned pages.[1][2][3][4]\\n\\n## 1) Market data\\n\\n- The contract address is confirmed by multiple HivemindOS pages and an independent token listing page.[1][5][2][3]\\n- A third-party listing page identifies HIVE as a Base token at the same contract address, but the available snippet does **not** expose current price, market cap, liquidity, volume, or circulating supply values in the search result itself.[5]\\n- The project’s own “receipts” page explicitly claims to show live market data, but the search result snippet does not expose the numeric values needed for a verifiable market snapshot here.[4]\\n\\n**Status:** price, market cap, liquidity, 24h volume, and supply are **not verifiable from the gathered snippets alone**.[5][4]\\n\\n## 2) Money flows and largest transfers\\n\\n- The available gathered sources do not include transaction-level transfer history, whale flows, or the largest transfers for this token.[1][5][3][4]\\n- The project’s receipts page says it contains on-chain evidence for launch, liquidity architecture, contract controls, holder concentration, and live utility, but the search result does not surface the transfer table or transaction hashes.[4]\\n\\n**Status:** largest transfers and money flows are **unverified / unavailable in the gathered evidence**.[4]\\n\\n## 3) Holder concentration\\n\\n- The available sources confirm the token identity and point to a “holder concentration” section on the project’s receipts page, but the search result does not expose the actual holder distribution or top-holder list.[3][4]\\n- No independent source in the gathered results provides a top-10 holder breakdown excluding LP, burn, or infrastructure addresses.[1][5][3][4]\\n\\n**Status:** top holders and top-10 share are **not verifiable from the gathered snippets**.[4]\\n\\n## 4) LP custody and lock/burn status\\n\\n- HivemindOS states that HIVE has a live on-chain receipts page covering “liquidity architecture,” which suggests the project intends to document LP handling.[4]\\n- The gathered snippets do not show the actual LP token holder addresses, lock contracts, burn proof, or a verifiable custody breakdown.[4]\\n\\n**Status:** LP custody, lock/burn status, and LP token holders are **unverified from the gathered evidence**.[4]\\n\\n## 5) Contract permissions\\n\\n- The gathered sources confirm the token contract address and identify ",
  "outputs": []
}
```
