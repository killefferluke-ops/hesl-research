# HESL exchange experiment • 31 December 2026

**Local simulation only.** No live token sale, market, wallet connection, dollar backing or redemption is offered. The units below have no monetary value. This study tests how a reader could acquire HESL, unlock a Luuk Novels Night Shelf story and exchange the balance back.

## Reader and merchant results

The test pool began with 500 HESL from ten lab claims and 500 mock dollars (mUSD). The opening ratio was an arbitrary test input. Each swap retained a 0.30% fee in a constant-product pool.

| Action | Reader HESL | Reader mUSD | Store mUSD |
| --- | ---: | ---: | ---: |
| Start | 0 | 100 | 0 |
| Exchange 10 mUSD | 9.77508480 | 90 | 0 |
| Pay for sample | 4.90676781 | 90 | 5 |
| Sell remaining HESL | 0 | 94.941113 | 5 |
| Optional refund | 0 | 99.941113 | 0 |

The reader paid 4.86831699 HESL for the story. After selling the rest, total spend was 5.058887 mUSD. The extra 0.058887 is 1.18% of the item price before network, funding and withdrawal costs. The refund covered the item price only. Merchant receipts are gross proceeds. An immediate conversion by the merchant largely offsets a reader buying just to pay. Independent demand remains unmeasured.

## Liquidity stress

Each row starts a fresh pool at equal numerical reserves. One miner sells 50 test HESL with no intervening buyer.

| Opening units of each asset | Mock dollars received | Shortfall vs opening ratio including fee |
| ---: | ---: | ---: |
| 100 | 33.266599 | 33.47% |
| 500 | 45.330544 | 9.34% |
| 5,000 | 49.357901 | 1.28% |
| 50,000 | 49.800349 | 0.40% |

For reserves x and y, exact input a produces floor(997 × a × y / (1000 × x + 997 × a)). Exact output b costs ceil(1000 × x × b / (997 × (y − b))). Compute in atomic units with eight HESL decimals and six mock dollar decimals. Update reserves after each trade. These examples illustrate price impact and give no funding recommendation.

## Verification and next steps

The private 0.4.0 lab passed 21 automated checks including inherited token tests, invoice expiry, stale quotes, duplicate payment, refund and mocked quote readings. The offline demo reproduced the scenario at 360, 412 and 1280 pixels. No external audit, public network transaction or live pool was verified.

Compare the same content and price across conventional, direct test stablecoin and HESL routes with 20 private testers. Measure completion, time, cost and willingness to repeat. Track exclusivity separately. Keep the native mining lab separate and review issuance, security, licensing, trademarks and refund policy before considering real value.

[Pool pricing](https://developers.uniswap.org/docs/protocols/v2/concepts/pricing) · [Price impact](https://support.uniswap.org/hc/en-us/articles/8643794102669-Price-Impact-vs-Price-Slippage) · [Base fees](https://docs.base.org/specifications/transactions/network-fees) · [Massachusetts FAQ 19](https://www.mass.gov/info-details/chapter-312-of-the-acts-of-2024-money-transmission-law) · [FinCEN §5.1](https://www.fincen.gov/system/files/2019-05/FinCEN%20Guidance%20CVC%20FINAL%20508.pdf#page=24)
