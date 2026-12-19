# CardRails Methodology

How CardRails counts. Sources, rules, known limits, the pull notes behind each data post, and a full change log.

Last updated: 2026-12-19

## What CardRails covers

Payments rails: cards and networks, real-time payment systems (Pix, UPI, FedNow, RTP, FPS and others), stablecoin payments and stablecoin cards, wallets, BNPL, and cross-border links.

## Sources

**Central banks, operators and regulators**
Banco Central do Brasil (Pix daily settlement series), NPCI (UPI monthly statistics), Federal Reserve (FedNow quarterly statistics, Federal Reserve Payments Study), The Clearing House (RTP volume page), ECB, EBA, Bank of England, HKMA, Payments Canada, US DOJ.
Used for: counts, values and rules. We cite the release or dataset and its date. When a figure is relayed by press and we couldn't open the primary page, the pull note says so.

**Company filings and releases**
Visa, Block, Circle, Klarna, Affirm, Stripe and others. 8-Ks and earnings materials first, press releases second.
Each company uses its own window and definitions. We quote them side by side and don't average them.

**Stablecoin and onchain trackers**
DefiLlama (supply by chain and peg, transfer volume), CoinGecko, Etherscan, Allium, CertiK, 21shares, Paymentscan, Birdeye.
Trackers disagree on the same metric. When they do, we show each one with its own label instead of picking one.

**Commerce data**
Adobe Analytics and similar vendor panels. Panel figures cover the vendor's own merchants only.

## Rules

1. Equal windows, or daily averages, and the post says which.
2. Payment counts and payment values reported separately.
3. Every data post has a pull note with source, exact page or dataset, pull time and date range. The post gives the date range or check date.
4. Figures stay in the source's currency (R$, Rs, EUR, HK$, £). We don't convert unless the post says so.
5. USD: under $1 in dollar decimals ($0.25); $1 and up with K / M / B.
6. Time in UTC in pull notes. Rolling dashboard windows labeled with pull date.
7. Three significant figures for counts and amounts. Whole-number percentages, except under 10%. "~" means rounded or estimated. "Our math" marks anything we derived.
8. Authorized, cleared, settled and received are different events. Onchain transfer volume is not payment volume.
9. No usage data: "announced", "pilot", "volume not disclosed".
10. No causal claims the data doesn't show.
11. Each post gets a pull note and a change log line within 24 hours.

## Known limits

- Real-time rails publish on different calendars (daily, monthly, quarterly). Comparisons say which window each side uses.
- Stablecoin card spend has no single tracker. Allium, CertiK, 21shares, Paymentscan and Birdeye each count differently.
- Onchain data shows wallets and transfers, not merchants or consumers.
- Vendor panels (Adobe and others) aren't the whole market.

## Disclosures

No sponsors. No token or equity positions in anything we cover.

## Layout

README.md this file
CHANGELOG.md every post, methodology change and correction, one line each
queries/ one pull note per data post: source, pull time, raw figures and arithmetic

Pull notes from Dec 17 to Dec 19, 2026 were moved here when CardRails got its own repo on Dec 19, 2026.
