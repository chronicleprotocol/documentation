---
sidebar_position: 2
description: Real-world asset (RWA) partnerships and case studies for Chronicle Proof of Asset, including BlackRock BUIDL, Superstate, Centrifuge, and M0.
keywords: [Proof of Asset, RWA Oracle, Tokenized Assets Oracle, BlackRock BUIDL, Superstate, Centrifuge, M0]
---

# Proof of Asset Integrations
## What are RWAs?

In the context of blockchain, Real-World Assets (RWAs) refer to physical assets and traditional financial instruments represented as digital assets on a blockchain network. These assets can range from assets such as real estate, commodities, art, and even intellectual property, to financial assets such as bonds, stocks, or ETFs. RWAs provide a bridge between traditional and decentralized finance opening up new opportunities for market inclusion, accessibility, and innovation.

<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/rwa.png"
    alt="What are RWAs Illustration"
/>
</div>

## Chronicle Proof of Asset
Proof of Asset can securely and transparently verify the integrity and quality of any offchain asset, transport the resulting data onchain, and distribute it directly to smart contracts and onchain products.

Proof of Asset leverages the unique advantages and long-standing reputation of Chronicle, extending them to any asset that originated offchain, such as Treasury Bills, FIAT currency, real estate, and gold, among others.

### Leveraging Chronicle

Chronicle powers Proof of Asset, providing the infrastructure behind its unique capabilities.

    - **Industry-Leading Validators:** Chronicle’s decentralized and distributed network comprises reputable Validators like Gnosis, Etherscan, Sky (MakerDAO), ETHGlobal, Nethermind, and many more. This network enhances the typical Byzantine Fault Tolerance of decentralized Validators with a unique 'Proof of Reputation' model, where each Validator effectively stakes its reputation. The canonical value of an Oracle is derived through the majority consensus of this community consortium, making the trust requirements for using a Chronicle Oracle equivalent to the trust in the crypto applications people use every day. The more Validators that join, the stronger this trust guarantee becomes.

    - **Unrivaled Transparency & Verifiability:** A uniquely transparent oracle network, every piece of information on Chronicle can be cryptographically verified by using the online dashboard, The Chronicle. This ensures the highest levels of transparency and data integrity, creating the first truly trustless Oracle network.

    - **Cost-efficient:** By using Schnorr signature aggregation, Chronicle [cuts gas costs for onchain data delivery by 79% compared to competitors](https://messari.io/report/state-of-chronicle-q2-2024#key-insights).
    
## Chronicle's Proof of Asset Integrations
:::note
For a full overview of Proof of Asset integrations, check out the [Chronicle Proof of Asset Dashboard](https://chroniclelabs.org/dashboard/proofofassets).
:::

Chronicle's Proof of Asset network spans every major category of real-world asset, from short-duration treasuries to private credit and real estate. Explore the integrations below by asset type.

### Treasury & Cash Management

Continuous, onchain reserve and NAV data for stablecoins and tokenized money market funds backed by U.S. Treasuries and cash.

- Chronicle launched its Proof of Asset with an integration with [M0](https://www.m0.org/). [M0 uses Proof of Asset](https://chroniclelabs.org/dashboard/vao/m-by-m0) to provide proof of reserves for the M0 network supply, which is backed by U.S. Treasuries. By verifying offchain collateral before minting, Chronicle enables M0's stablecoin platform to scale with continuous solvency guarantees, eliminating unbacked issuance risk and supporting programmable digital dollars. To learn more, please refer to the following [article](https://chroniclelabs.org/blog/m-0-and-chronicle-raising-the-standard-in-collateral-verification-with-the-rwa-oracle).

- [BUIDL, tokenized by Securitize, is now verified onchain by Chronicle Proof of Asset](https://chroniclelabs.org/blog/buidl-tokenized-by-securitize-is-now-verified-onchain-by-chronicle-proof-of-asset). The BlackRock USD Institutional Digital Liquidity Fund (BUIDL) is the largest tokenized money market fund, backed by short-term U.S. Treasuries, repurchase agreements, and cash. Chronicle Proof of Asset provides independently verified holdings-level data onchain, enabling institutions, allocators, and DeFi protocols to integrate BUIDL with confidence and transparency.

- [Chronicle partnered with Superstate](https://chroniclelabs.org/blog/superstate-opts-for-chronicle-verified-asset-oracle-for-ustb-fund), an asset management firm focused on modernizing investing for institutional investors through tokenized financial products. [Proof of Asset](https://chroniclelabs.org/dashboard/vao/superstate-ustb) provides onchain, verified financial data for Superstate's Short Duration US Government Securities Fund (USTB), including AUM (Assets Under Management), share price, and 7-day yield.

- [Chronicle partnered with Centrifuge](https://chroniclelabs.org/blog/raising-the-standard-of-real-world-assets-with-centrifuge-anemoy-and-the-rwa-oracle), a leading platform for innovative financial technology, to enhance the transparency of the Anemoy Liquid Treasury Fund (LTF). By [integrating Chronicle's Proof of Asset](https://chroniclelabs.org/dashboard/vao/janus-henderson-anemoy-treasury-fund), Centrifuge can now provide continuous price updates and third-party verification for LTF, bringing unprecedented transparency to the fund's operations.

### Private Credit & Structured Credit

Continuous, holdings-level verification for tokenized CLOs, high-yield credit, and institutional credit protocols — replacing periodic disclosures with onchain data.

- [Chronicle provides Proof of Asset verification for Galaxy Digital's first tokenized CLO](https://chroniclelabs.org/blog/chronicle-provides-proof-of-asset-verification-for-galaxy-digital-s-first-tokenized-clo). Galaxy Digital brought structured credit onchain with GACLO-1, its debut tokenized collateralized loan obligation, tokenized on Avalanche and anchored by an approximately $50 million allocation from Grove. By replacing periodic disclosure with continuous, holdings-level verification, Chronicle Proof of Asset enables broader distribution for issuers and unlocks automated risk management and more capital-efficient allocation for lending platforms.

- [Chronicle Powers Grove and Galaxy Digital's First $500M Warehouse Facility](https://chroniclelabs.org/blog/chronicle-powers-grove-and-galaxy-digital-s-first-usd500m-warehouse-facility). Galaxy Digital originates senior secured loans to institutional borrowers, overcollateralized by Bitcoin and Ether, including natively staked and liquid-staked ETH, held with qualified custodians, while Grove commits USDS capital through a dedicated warehouse lending vehicle. Chronicle's Proof of Asset layer reads collateral balances, loan positions, and independent pricing to continuously test the facility's loan-to-value, concentration, and custody conditions onchain, turning covenants once checked quarterly into a real-time, verifiable signal.

- [Chronicle provides Proof of Asset data verification for NYLIM's first tokenized fund, issued via Centrifuge](https://chroniclelabs.org/blog/chronicle-provides-proof-of-asset-data-verification-for-nylim-s-first-tokenized-fund-issued-via). New York Life Investment Management (NYLIM), which manages approximately $807 billion in assets, launched the NYLIM Anemoy U.S. High Yield Corporate Bond Segregated Portfolio, its first tokenized product and one of the first high-yield corporate bond strategies available onchain, with subscriptions and redemptions settled in USDC. Chronicle verifies portfolio composition and holdings-level data through its Proof of Asset framework. This gives institutions and DeFi platforms more granular information for evaluating the fund and managing risk.

### Real Estate

Property-level data and fund financials brought onchain to collateralize real estate-backed lending markets.

- [Chronicle powers the first onchain market for loans backed by real estate](https://chroniclelabs.org/blog/chronicle-powers-the-first-onchain-market-for-loans-backed-by-real-estate). Chronicle's Proof of Asset infrastructure is powering the first REIT-backed loans to come onchain: Groma's REIT shares, managed by Birch Hill, used as collateral for USDC loans in a Morpho market on Base. Chronicle reports the data from Groma's property portfolio, fund assets, and liabilities as onchain data that Morpho's liquidation infrastructure and Birch Hill's risk parameters can operate against.

### Equities

Continuous, 24/7 pricing for tokenized stocks and ETFs, extending reference data beyond traditional market hours.

- [Chronicle powers 25 equity and ETF price feeds for Bitget on Arbitrum](https://chroniclelabs.org/blog/chronicle-powers-25-equity-and-etf-price-feeds-for-bitget-on-arbitrum). The integration supports Reality-issued rTokens on Arbitrum One, covering individual equities such as rAAPL (Apple), rGOOGL (Alphabet), and rCRCL (Circle), alongside ETFs like rEWY (iShares MSCI South Korea ETF), within Bitget's Stocks 2.0 offering. Chronicle's feeds deliver pricing 24/7, including weekends and market holidays, giving these tokenized equities a continuous reference price for collateral valuation, risk management, and other DeFi integrations beyond traditional trading hours.

### Ecosystem & Platform Partnerships

Platform-wide agreements that extend Proof of Asset's verification across entire tokenization ecosystems, rather than a single fund.

- [Chronicle has been named the Exclusive Oracle Partner to Grove](https://chroniclelabs.org/blog/chronicle-named-exclusive-oracle-partner-to-grove-enabling-a-new-era-of-onchain-credit), an institutional-grade credit protocol built by members of Steakhouse Financial and incubated as a Star within the Sky ecosystem. Grove recently committed $1B to a tokenized asset strategy, including initial allocations to the Janus Henderson Anemoy AAA CLO Fund (JAAA) and the JTRSY Treasury Fund (JTRSY), both issued natively through Centrifuge. As Grove's exclusive oracle partner, Chronicle provides the oracle infrastructure required to safely and transparently scale credit allocation to the RWA issuers, DeFi protocols, and structured vaults that draw on Grove's liquidity.

- [Chronicle has been selected by Centrifuge as its primary oracle partner](https://chroniclelabs.org/blog/centrifuge-selects-chronicle-as-primary-oracle-partner-for-tokenized-assets). Centrifuge empowers asset issuers to bring real-world assets onchain - tokenizing, managing, and distributing funds through a single, transparent platform. By selecting Chronicle as its oracle partner, Centrifuge leverages Chronicle Proof of Asset to verify the underlying assets and holdings-level data of tokenized funds.

- Chronicle announced that its Proof of Asset technology is [enabling all winners of the Spark $1 Billion Tokenization Grand Prix](https://chroniclelabs.org/blog/chronicle-powers-grand-prix-winners-with-innovative-verified-asset-oracle-technology) to verify and manage their tokenized assets. BlackRock's BUIDL, Superstate, and Centrifuge were named as the winners of the Spark Tokenization Grand Prix, securing allocations from Sky's planned $1 Billion investment in tokenized real-world assets.