# Pair catalog

The December 8, 2026 catalog is shipped in
[`src/launch/pairs.ts`](../src/launch/pairs.ts), keyed by chain and token address.
Symbols are display metadata; use the address when selecting a paired asset.

| Base paired assets | Catalog | Shipped v2 modules |
| --- | ---: | ---: |
| Tokenized stocks | 479 | 128 |
| WETH | 1 | 1 |
| OUSD | 1 | 1 |
| RWAGMI | 1 | 1 |
| BAES | 1 | 1 |
| Total | 483 | 132 |

The stock list includes all 478 addresses returned by Coinbase on December 8
and the previously listed COINc. Version 0.4.2 adds 63 candidates to the public
SDK. Base Sepolia has a separate WETH fact and no shipped v2 pair module or v3
deployment. [Coinbase stock catalog](https://api.coinbase.com/v1/tokenized-stocks?page_size=500)

## Chain verification

At Base block 67,504,208 the V3 launcher accepted 440 candidates, including
20 stocks added since the November SDK update. The remaining 43 were initialized
eight-decimal B20s awaiting owner enablement. All 43 had zero supply at block
67,498,748. `readLaunchPairsV3` returns an enabled pair once its symbol and
decimals can be read. [Allowlist snapshot block](https://basescan.org/block/67504208)

ANTc: [`0xb20000000000000000000016e38FD364d271Ba28`](https://basescan.org/address/0xb20000000000000000000016e38FD364d271Ba28).
Its `usdPriceFeed` is the verified Coinbase ANT/USD feed
[`0xeEDc7412E991a3F2BD693eb2aC7fB0F27d4660dA`](https://basescan.org/address/0xeEDc7412E991a3F2BD693eb2aC7fB0F27d4660dA),
published by Coinbase's [NAV feed API](https://api.coinbase.com/v1/tokenized-stocks/nav-feeds).
The quote is already in raw-token units. Read its decimals and update time,
reject stale or invalid rounds, and do not apply a second multiplier.

The v2 module mapping remains the snapshot verified on November 17:

At [Base block 58,771,641](https://basescan.org/block/58771641), read-only contract
calls confirmed:

- `pairedTokenEnabled(token)` was true for all 382 Base entries on the
  [v3 launcher](https://basescan.org/address/0xB205c9e7B43ca3a4aA99b82D449354CCB3294B20).
- For each of the 132 v2 defaults, the module's `pairedToken()` matched the
  catalog token, and both `pairedTokenEnabled(token)` and
  `mevModuleEnabled(module)` were true on the
  [v2 launcher](https://basescan.org/address/0x274D92df0d1CEfF9080360191feE0d3299c21B49).
- `feeSourceEnabled(module)` was true on the
  [v2 locker](https://basescan.org/address/0x68275200408371a3B34D36F1Ce058Cba2423F41F)
  for all 132 modules.

The other 351 stocks are `v3Only`. `resolveLaunchPairs` excludes them from v2
even if a caller supplies a module address. For example, HOODc is the 8-decimal
token [`0xb2000000000000000000006F944897540579D3f2`](https://basescan.org/address/0xb2000000000000000000006F944897540579D3f2)
and is available through v3 candidate discovery.

These checks record a specific block. `readLaunchPairsV3` filters candidates
against live state, and `preflightLaunchV3` re-checks a selected launch before
signing. Neither an entry in the catalog nor an allowlist flag guarantees
nonzero supply, liquidity, transfer availability or issuer safety.

## Prices and integration changes

`defaultOpeningPrice` is a static decimal string in paired-token units per
launch token. Each pair's stored USD reference seeds a roughly $6,000 opening
value for a 100 billion token supply. The 43 December additions use December 8
observations of the underlying share price and the onchain B20 multiplier. These are
editable form defaults and can become stale. Supply a current raw-token USD
reference when building a v3 launch using `openingMarketCapUsd`, or explicitly
acknowledge advanced per-pool prices. A quoted stock price and a tokenized
stock's raw-token value can differ.

`usdPriceFeed` is optional, including for v2 stocks with deployed modules.
Without a suitable feed or your own price source, display paired-token units.

`LaunchPairRiskLabel` now has four cases:

| Label | Assets | Integration considerations |
| --- | --- | --- |
| `canonical-weth` | WETH | 18 decimals; the only ETH creator-buy pair |
| `admin-controlled-b20-stock` | Tokenized stocks | 8 decimals; issuer admin and transfer controls |
| `admin-controlled-b20-stablecoin` | OUSD | 6 decimals; issuer controls and peg risk |
| `ecosystem-token` | RWAGMI, BAES | 18 decimals; asset-specific controls and liquidity risk |

Update exhaustive switches over this union. These labels describe asset
categories, not safety ratings. V3 pairs returned by `readLaunchPairsV3` carry
live decimals and symbols; use `launchPairFactsFor(chainId, pair.token)` to
look up optional catalog metadata. Custom candidates can have no catalog entry.

Candidate discovery defaults to this catalog. Pass an explicit address list
to `readLaunchPairsV3` when your deployment accepts additional assets. It does
not enumerate the complete onchain allowlist or fetch a remote stock catalog.
