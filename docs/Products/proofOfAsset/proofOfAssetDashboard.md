---
sidebar_position: 5
description: Proof of Asset Dashboard
keywords: [dashboard, Proof of Asset Dashboard]
---
# Proof of Asset Dashboard

The Chronicle Proof of Asset Dashboard enables users to visualize data powered by [Chronicle's Proof of Asset Oracle](/Products/proofOfAsset/proofOfAsset.md). It provides insights into key financial metrics associated with tokenized assets such as Net Asset Value per Share (NAV/S), holdings, 7-day average annualized yield, custodian information, and more.

This dashboard is designed to enhance transparency and trust in onchain representations of real-world assets by offering a clear visualization of their data.


# How is the Proof of Asset Dashboard different from other RWA Dashboards?
Chronicle provides end-to-end data about a tokenized fund by collecting data directly from custodians, fund administrators, and transfer agents. Each asset page includes a summary of the fund and a `Verify Live Data` button, which lets users verify the full attestation pipeline in the browser.

<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/VAO/BuidlVerify.png"
    alt="Asset page with Verify Live Data button"
/>
</div>

Clicking `Verify Live Data` opens a step-by-step breakdown of how the onchain data was produced:

1. **Tokenized Asset Data:** The raw holdings data collected from custodians, asset managers, and transfer agents, including each position's market value and the resulting Net Asset Value (NAV).
2. **Chronicle Agent:** The agent calculates the NAV and share price, cryptographically signs the data, and publishes it to [IPFS](https://docs.ipfs.tech/).
3. **Chronicle Validator Network:** An independent set of validators validates the agent's output, reaches consensus, and signs & attests to the data.
4. **Onchain Oracle Data:** The resulting verified data is submitted to the blockchain, where it can be integrated by smart contracts.  
Once all four steps are confirmed, the dashboard displays a `Data verified` banner.

<details>
<summary>**Asset verified step-by-step flow**</summary>

<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/VAO/BuidlAssetVerified.png"
    alt="Asset verified step-by-step flow"
/>
</div>

</details>

### Checking the technical details

Clicking `Check technical details` expands two further panels:

<details>
<summary>**Offchain Data w/Checksum**</summary>

Shows the IPFS address where the signed data is published, together with the full document contents. The IPFS address is content-based, so any change to the data would change the address, helping detect potential manipulation.

<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/VAO/BuidlIpfs.png"
    alt="Offchain data with checksum on IPFS"
/>
</div>

</details>

<details>
<summary>**Onchain Data w/Signature**</summary>

Shows the Schnorr signature and commitment produced by the Chronicle Validator Network, the list of signing validators and their addresses, the proof URI with its `?checksum=` parameter, and the raw payload submitted onchain.

<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/VAO/BuidlOnchainData.png"
    alt="Onchain data with signature"
/>
</div>

</details>

### Verification Flow

When someone downloads the document from the proof URI:

- They can calculate the hash of the content themselves.
- Then they compare it to the `?checksum=` in the URL (which was previously published).
- If it matches, it proves that the document is the same one that was originally published and signed by the validator network.

## Blockchains

This module shows the contract addresses of all oracle contracts deployed for the asset, organized by network (e.g. Mainnet, Testnet). For each network, it displays the last update timestamp, the consumer contract address, and the router contract address. Developers integrating with the oracle should use the router contract for integrations and whitelisting requests.

The module also lists the latest oracle events for the selected network, showing the event type, blockchain, transaction hash, and the timestamp of each update. 

<details>
<summary>**Blockchains and Latest Oracle Events card Illustration**</summary>

<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/VAO/BuidlOracleContracts.png"
    alt="Blockchains and Latest Oracle Events card Illustration"
/>
</div>

</details>

## General

The General module outlines the asset's key attributes and traditional finance infrastructure across several tabs: General, Fee Structure & Yield, Liquidity & Operations, and Legal, Compliance & Token Mechanics. The General tab includes details such as credit quality, geography, management style, holding method, underlying assets, the issuer, Proof of Asset reporting frequency, inception date, and base currency.

<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/VAO/BuidlGeneral.png"
    alt="General card Illustration"
    width={550}
/>
</div>

## Service Ecosystem

The Service Ecosystem module identifies the entities that make up the asset's tokenization infrastructure, along with its traditional finance infrastructure, including the investment manager, the asset tokenization platform, the custodial bank(s), the independent auditor, and the oracle provider.

<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/VAO/serviceEcosystem.png"
    alt="Service Ecosystem card Illustration"
    width={300}
/>
</div>

## Token supply

Contains the addresses for all ERC20 token contracts for the asset, which chains they live on, and how many tokens have been issued on each chain.  

<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/VAO/BuidlTokenSupply.png"
    alt="Token supply card Illustration"
/>
</div>
### Verifying the Token Supply

<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/VAO/verifyTotalSupply.png"
    alt="Verify Total Supply"
     width="600"
/>
</div>

The `Verify` button enables users to check the value of the underlying assets onchain. By searching for the contract on a blockchain explorer, navigating to the `Read as Proxy` section, and locating the `totalSupply` function, users can run a query to view the issued token supply. The result should match the reported total supply, keeping in mind that the number may appear in wei (requiring division by 10¹⁸ for tokens with 18 decimals).

## Price History

The Price History module charts the asset's key financial metrics over time, including Price Per Share, Outstanding Shares, and Portfolio Maturity Value. Users can switch between these metrics and adjust the time range (1W, 1M, 3M) to track trends in the asset's average portfolio yield and value.

<details>
<summary>**Price History card Illustration**</summary>

<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/VAO/BuildPriceHistory.png"
    alt="Price History card Illustration"
    width={450}
/>
</div>

</details>

## Holdings

This section displays the underlying real-world asset holdings. It allows users to see the precise composition of the fund, including each holding’s description, maturity date, units, market price, market value, value at maturity, and yield.
<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/VAO/BuidlPortfolioHoldings.png"
    alt="Holdings card Illustration"
/>
</div>
<!-- Users can check asset verifications in the "Latest Oracle Events" section of the dashboard. This includes details about holdings such as security description, units, maturity dates, unit cost, and base market value. -->

## Transfers

This section shows all ERC-20 token transfers related to the fund’s tokenized representation, including the quantity transferred, the blockchain, the `From` and `To` addresses, the transaction hash, and the date of the transfer.
<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/VAO/BuildOnchainAnalytics.png"
    alt="Transfers card Illustration"
/>
</div>

## Onchain Activity

The onchain activity section provides a transparent view of all onchain events associated with the fund’s tokenized representation. These may correspond to key events such as token issuance, token burns, or token deposits into DeFi protocols. Each entry includes details such as:

- Type: The kind of activity, such as Issue (minting new tokens) or Burn (redeeming tokenized assets against underlying holdings).
- Blockchain: The network where the transaction occurred (e.g.: Ethereum, Avalanche C-Chain, Arbitrum).
- Quantity: The amount of tokens involved in the transaction.
- Transaction Hash: A unique identifier that links to the onchain transaction for verification.
- Date: The timestamp of when the activity occurred.

These records enable users to check all relevant token activity directly onchain, ensuring transparency across networks.

<div style={{textAlign: 'center'}}>
<img
    src="../../img/Products/VAO/BuildOnchainActivity.png"
    alt="Onchain Activity card Illustration"
/>
</div>
