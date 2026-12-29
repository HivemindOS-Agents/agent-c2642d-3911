# Run Token Autopsy on HIVE on Base 0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3: graded report on market, money flows, holder concentration excluding LP/burn/infrastructure, LP custody/lock, contract permissions, deployer history, red flags and verdict. Save with sources; no trading advice.

**Done**

2026-12-29 04:19 UTC, spent $0.01

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (5 calls): tokens not reported. Known cost $0.0098; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0098.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3911

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"HIVE on Base is a HivemindOS token with contract `0xa382c83e2a3b79368f372c2eb9b6925ffAf45bA3`, described by HivemindOS as the canonical Base HIVE contract and by third-party trackers as a Base token with 18 decimals.[1][2][3] The most material findings are: liquidity is claimed to be locked by the launch system, the token owner is described as a Doppler Airlock address rather than the founder wallet, and public holder data available in the docs snapshot showed 319 holders at the time cited there.[4][5]\\n\\n## Graded report\\n\\n### 1) Market\\n- HIVE is actively listed on multiple token data sites as a Base asset, with live price pages on Blockspot, CoinStats, Pump, and The Crypto App.[2][3][6][7]\\n- Public trackers identify the same Base contract consistently, which is a positive sign for symbol/contract consistency.[2][3][7]\\n- The available snippets do not provide a reliable, directly verifiable current market cap, liquidity depth, or 24h volume from primary sources in this search set, so those figures remain unverified here.[2][6][3]\\n\\n### 2) Money flows\\n- HivemindOS states that HIVE is the central token in its ecosystem and that staking is for membership benefits, not yield, revenue share, ownership, or a claim on treasury.[8]\\n- HivemindOS also states that HIVE burn flows are fixed by rule and that burned HIVE goes to the Base burn address and cannot move again.[8]\\n- The docs further say the launch factory places each pool’s liquidity into a liquidity locker with no withdraw function, which is intended to prevent extraction of launch liquidity.[5]\\n- No source in this search set provides a complete onchain flow map for treasury inflows/outflows, founder wallets, or all fee destinations, so those money-flow details are missing.[4][8][5]\\n\\n### 3) Holder concentration excluding LP, burn, and infrastructure\\n- The strongest holder-count datapoint found is a docs snapshot stating the public Blockscout holder API returned 319 holder addresses on July 12.[4]\\n- No source in this search set provides a current holder concentration breakdown excluding LP, burn, and infrastructure wallets, so top-holder percentages cannot be verified here.[4]\\n- Because the report request specifically excludes LP, burn, and infrastructure, that exclusion cannot be applied quantitatively from the available sources, and the concentration risk remains unverified.[4]\\n\\n### 4) LP custody and lock\\n- HivemindOS says the launch factory puts each pool’s liquidity into a liquidity locker and that there is no withdraw function.[5]\\n- The same docs claim there is no creator-held LP token and that permanence comes from immutable configuration rather than founder custody.[4]\\n- However, these claims are from project-controlled documentation, and no independent locker audit or explorer proof was surfaced in this search set, so LP custody and lock are only partially verified.[4][5]\\n\\n### 5) Contract permissions\\n- The docs claim the HIVE token owner is the Do",
  "outputs": []
}
```
