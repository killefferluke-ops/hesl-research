# Decision log • 31 December 2026

Research proposal   /   31 December 2026

Helios Ledger

Can a reader pay for a small digital extra as easily as sending a message? Our first experiment measures what the reader pays, how long it takes and what the merchant keeps.

Private prototype · Working name   No live contract, official market or token sale is announced here. Test balances have no value or promised conversion. This site never requests funds, keys or wallet access.

01   /   Design decision

## Test payments on Base first

Use a single experimental ERC-20 on Base Sepolia. A native chain would require a separate network, security budget, wallet and exchange infrastructure. Revisit it only if direct ASIC mining becomes essential. A Base token cannot be mined by a Bitcoin miner.

Transfer target

< $0.01

95th percentile network cost for a simple transfer. A target to benchmark with real fee data, separate from exchange costs.

Usability target

18 of 20

First-time testers complete a transfer without help. A wrong-network request must never pass validation.

Exit cost target

≤ 1%

For a $100 round trip, including entry, sale and withdrawal. No live HESL quotes exist in this study.

### How a reader would pay

Open a payment link or scan a QR code. Review the verified asset, network, recipient, net amount, total fee and expiry. Confirm once. Display submission, confirmation and final credit separately. Offer a capped gas subsidy to eligible smart accounts with clear approval if the subsidy runs out. The sponsor bears the network cost.

### What can a cheap transfer hide?

Edit the synthetic dollar amounts to test a complete route. The values are hypothetical. For a sponsored transfer, enter zero buyer gas and record sponsor expense separately.

Total cost = buyer gas + starting amount × percentage ÷ 100 + other fees. This local calculator cannot check available liquidity or minimum deposits.

02   /   Luuk Novels concept

## A separate collection for readers

Propose a “Night Shelf” collection with an HESL-only checkout in a simulation. Preserve conventional checkout for the regular catalog. The first test measures whether people want the product, whether they can acquire the token and whether they would choose this route twice.

Digital first

### Bonus story

A short original story and celestial wallpaper with a $5 reference price. No physical inventory. Deliver once after verified payment.

Physical follow-up

### Constellation patch

Test a $25 bundle only after measuring production, shipping, returns and conversion. Keep cash reserves for suppliers.

Achievement

### First Light

Unlock free artwork by completing a practice transfer or reconciling a simulated receipt. No cash value, paid entry or promised token reward.

### Store safeguards

Require a trustworthy executable rate and a time-limited quote. When pricing or liquidity is unavailable, pause checkout. Verify the network, contract, recipient, amount, unique order and confirmation on the server. Never place a customer or book title on-chain. Test expiry, duplicates, refunds and service outages.

Existing Coinbase Business payment links do not establish support for HESL. A WooCommerce payment adapter would need independent testing. The retail concept depends on legal review of cash acceptance, tax, consumer protections, refunds and applicable provider rules. All commerce stays outside GitHub Pages.

03   /   Proposed business models

## Who pays and what they receive

These are pricing hypotheses, with no subscriptions or products on sale here. Software services would use ordinary invoices or an eligible payment provider. Operating revenue does not give holders a claim on profits.

04   /   What the evidence says

## Availability and demand are different

Households • US Federal Reserve

2%

US adults reporting a crypto financial transaction in the previous year in the 2025 survey. Nine percent bought or held it as an investment.

Businesses • NCA / Harris Poll

39%

Reported acceptance in an industry survey of 619 US payment decision-makers in four sectors. The sample does not measure independent bookstores or demand for HESL.

A crypto-only books and clothing seller, CITIZEN_ERASED, describes accepting several established currencies. That demonstrates a possible retail format. It gives no conversion estimate for a new single-token shop.

## What would change the decision?

- Show 20 readers the same digital extra using three simulated routes in rotating order. Compare conventional payment, a familiar stablecoin on Base and test HESL. Include funding steps and keep the public catalog unchanged.

- Count unassisted completion, elapsed time, out-of-pocket cost, support requests, refunds and voluntary repeat use after four weeks. Separate users who had to obtain HESL from those already holding test units.

- Interview ten independent sellers. Ask what they accept today, the margin they require and who bears conversion risk. Seek two written pilot commitments before claiming external merchant demand.

- Publish anonymized outcomes, including failures and sample sizes. If a token adds friction without a benefit people return for, keep the software and defer issuance.

Observed • private 0.3.0

### Three processes on one host

Native lab logs recorded 283 submissions, 268 selected blocks and 15 side blocks. Rehearsals covered rollback and restart. The Base experiment used separate balances. These are simulations.

Open decisions

### Before real value

No claim of production readiness, liquidity, audit, compatibility or prior adoption. Resolve control of issuance, treasury, contract review, backups, merchant settlement, refunds, security reporting and legal approvals first.

### Mining remains a separate activity

Existing Bitcoin miners could supply read-only, local activity records for personal achievements. No mining equipment needs to be repointed. A hardware personal best does not increase the odds of the next attempt. The native SHA-256d lab has no public exchange rate or conversion rights.

05   /   Identity review

## The name is provisional

The December 31, 2026 screening found no combined-mark phrase result for CM:"helios ledger" in the USPTO search. The HESL wordmark returned a live furniture registration (88845153) and an abandoned eyewear application (97197266). Massachusetts returned zero records for the phrase and 12 incidental matches for HESL under “Contains anywhere.”

Related records include LEDGER (87794704, registered), HELEOS (99801227, pending) and HELIOS (86644656, registered). An existing blockchain software project also uses Helios. The initials, logo and name still require a professional review of similar uses, including unregistered rights. No affiliation is claimed.

[Models](MODELS.md) · [Source register](SOURCES.md)
