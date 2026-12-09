---
sidebar_position: 1
description: Reading from Chronicle Oracles on Solana.
keywords: [Solana, oracles, read, uScribe, router]
---

# Reading from Chronicle Oracles on Solana

To read from a Chronicle oracle on Solana ([uScribe-solana](https://github.com/chronicleprotocol/uscribe-solana/)), use its **router** account.

## No whitelisting step

Unlike the EVM flow, there's no `SelfKisser`/`selfKiss()` equivalent on Solana testnet: reading a router account is a plain account fetch.

## 1. Find the router address

The [Chronicle dashboard](https://chroniclelabs.org/dashboard) lists the router address for each oracle. For example, Schroder International Selection Fund EM Bond (ASISF)'s router address is `Cxdtrroy6wSgJY1r8GRM7Dkspz5GRumPAZ5Nry9FJdL9`.

<div style={{textAlign: 'center'}}>
<img
    src="../../img/Developers/Solana/routerSol.png"
    alt="Router address on the Chronicle dashboard"
    width={500}
/>
</div>

## 2. Fetch and read the account

The router program is built with [Anchor](https://www.anchor-lang.com/) (Solana's most common smart-contract framework). Every Anchor account starts with an 8-byte **discriminator**, followed here by the uScribe `single_val` ABI: `wat` (32 bytes), then `val`, `age`, `poke_age`, and `poke_slot` at fixed byte offsets. Because the layout is fixed, reading it is a plain buffer decode: you don't need the program's IDL (its interface schema, comparable to an ABI on EVM) or a CPI (a Cross-Program Invocation, Solana's equivalent of one contract calling another).

- **discriminator**: the Anchor account-type tag, confirming the bytes are a `Router` account and not some other account type.
- **`wat`**: an identifier for this router, computed as `keccak256(name)` from the `name` string given to `create()` when the router was made (e.g. `"ETH/USD"`). It need not match the underlying consumer's `wat`.
- **`val`**: the copied value (e.g. a price, or a fund's NAV per share, depending on the feed), fixed-point at `DECIMALS` (18) places. Zero until the router's first pull.
- **`age`**: Unix timestamp when Chronicle's validators signed `val` offchain.
- **`poke_age`**: the chain-clock timestamp of the consumer's poke that produced this value, copied into the router when it last pulled. This is Solana's `Clock::unix_timestamp`, an estimate derived from slot timing rather than an exact measurement, so it can drift slightly from true wall-clock time.
- **`poke_slot`**: the Solana slot of that same poke, copied the same way, if you need a slot rather than a timestamp.

```ts
import { Connection, PublicKey } from "@solana/web3.js";

const connection = new Connection(RPC_URL);
const routerAddress = new PublicKey("Cxdtrroy6wSgJY1r8GRM7Dkspz5GRumPAZ5Nry9FJdL9");
const ROUTER_PROGRAM_ID = new PublicKey("Fp6eJ9m1rNBAH73Y5G1YL8RjPNcZfPqgHNkM6wTkeSai");

const accountInfo = await connection.getAccountInfo(routerAddress);
if (!accountInfo) throw new Error("router account not found");

// Anyone can craft an account with a matching discriminator, so the owner
// check must come first: only the router program can write genuine data.
if (!accountInfo.owner.equals(ROUTER_PROGRAM_ID)) {
  throw new Error("account not owned by the router program");
}

const data = Buffer.from(accountInfo.data);

// Anchor discriminator of the Router account: sha256("account:Router")[..8]
const ROUTER_DISCRIMINATOR = Buffer.from([94, 226, 217, 169, 186, 4, 198, 7]);
const VAL_OFFSET = 40;
const AGE_OFFSET = 56;
const POKE_AGE_OFFSET = 64;
const POKE_SLOT_OFFSET = 72;
const DECIMALS = 18;

if (!data.subarray(0, 8).equals(ROUTER_DISCRIMINATOR)) {
  throw new Error("not a router account");
}

// val is a u128, read as two little-endian u64 halves.
const val =
  data.readBigUInt64LE(VAL_OFFSET) |
  (data.readBigUInt64LE(VAL_OFFSET + 8) << 64n);
const age = data.readBigUInt64LE(AGE_OFFSET);
const pokeAge = data.readBigUInt64LE(POKE_AGE_OFFSET);
const pokeSlot = data.readBigUInt64LE(POKE_SLOT_OFFSET);

if (age === 0n) throw new Error("oracle holds no value yet");

// Format exactly for display; retain val as bigint for calculations.
const scale = 10n ** BigInt(DECIMALS);
const price = `${val / scale}.${(val % scale).toString().padStart(DECIMALS, "0")}`;
```

Check `age` against your own staleness threshold before using `val`. A router with `age === 0` has never been pulled from its consumer yet.

:::tip
If you're integrating from a Solana program rather than an offchain client, Chronicle publishes a Rust crate, `uscribe-single-val-sdk`, that performs this same decode for you, along with the owner and discriminator checks. You still apply your own staleness check against `age`, the same as in the TypeScript example above.

```toml
[dependencies]
uscribe-single-val-sdk = { git = "https://github.com/chronicleprotocol/uscribe-solana" }
```
:::

## Audits

The uScribe-solana programs have been audited by Cantina. See the report [here](https://github.com/chronicleprotocol/uscribe-solana/blob/main/audits/Cantina%40v1.0.0.pdf), or on the [Audits](/Resources/Security/Audits.md) page.
