# Pixagram

**Where blockchain meets pixel art.** Pixagram is a social network for pixel art that runs on its own public blockchain. Every artwork is stored fully on chain, and creators and curators are paid directly out of protocol inflation.

The chain is a fork of [Hive](https://hive.io), so the standard Hive RPC surface, tooling and libraries work out of the box. Mainnet has been live since 4 September 2026.

[pixagram.com](https://pixagram.com) · [Documentation](https://pixa.org/wiki/) · [Witness status](https://pixagram.com/witness-status/) · [pixa.org](https://pixa.org)

---

## The chain at a glance

| | |
|---|---|
| Consensus | Delegated Proof of Stake with Proof of Brain, 3-second blocks |
| Tokens | **PIXA**, the native token; **PXS** (Pixa Supra); **PXP** (Pixa Power), which is staked PIXA |
| Key prefix | `PIX` |
| Public RPC | `https://api.pixagram.com` |
| P2P seed | `api.pixagram.com:2001` |
| Current release | hived **1.32.1**, for [hardfork 32](https://pixa.org/wiki/governance/hardfork-32.html), set for 2026-12-31 12:00 UTC: conversions between PIXA and PXS limited by Pixa Power, and two lists with which 17 witnesses can restrict an account. Every node needs this release by then. [Hardfork 31](https://pixa.org/wiki/governance/hardfork-31.html), with native NFTs, a new voting bar and a new author reward curve, has been active since 2026-12-21, block 3,107,583 |

Pixagram has **no passive yield by design**. PXS interest and the vesting reward are both fixed at zero in consensus code. Rewards go to people who create, curate and run the network.

## Start here

| I want to… | Repository |
|---|---|
| Understand the chain and its code | [`pixacore`](https://github.com/pixagram-blockchain/pixacore) — the blockchain node (`hived`), C++ |
| Run a witness | [`pixa-node-witness`](https://github.com/pixagram-blockchain/pixa-node-witness) — minimal Docker setup that joins mainnet |
| Run a public API node | [`pixa-node-api`](https://github.com/pixagram-blockchain/pixa-node-api) — hived, PAF, Pixamind, Jussi and TLS |
| See where the two setups come from | [`alphanet`](https://github.com/pixagram-blockchain/alphanet) — the original development stack they were split out of; it still pins the 1.30.1 images |
| Publish a witness price feed | [`bigmac-feed`](https://github.com/pixagram-blockchain/bigmac-feed) — Go |
| Build an app in JavaScript | [`pixaclient`](https://github.com/pixagram-blockchain/pixaclient) — RPC client library, published on npm as `@pixagram/dpixa` |
| Read or correct the documentation | [`information`](https://github.com/pixagram-blockchain/information) — the wiki published at [pixa.org/wiki](https://pixa.org/wiki/) |
| Give an AI agent chain context | [`pixagram-skill`](https://github.com/pixagram-blockchain/pixagram-skill) — Claude skill with endpoints, tokens and differences from Hive |

Supporting infrastructure: [`paf`](https://github.com/pixagram-blockchain/paf) (PAF, Pixagram's fork of Hive's HAF) and [`pixamind`](https://github.com/pixagram-blockchain/pixamind) index the chain for the social and NFT APIs, and [`pafah`](https://github.com/pixagram-blockchain/pafah) (PAFAH, the fork of HAfAH) is the account history application Pixamind installs. [`witness-status`](https://github.com/pixagram-blockchain/witness-status) powers the live witness dashboard.

## Pixel-art toolkit

Open-source libraries behind the Pixagram app, most of them usable on their own:

- **Rendering and scaling:** [`pixagram-upscaler`](https://github.com/pixagram-blockchain/pixagram-upscaler), [`smart-downscaler`](https://github.com/pixagram-blockchain/smart-downscaler), [`depixelize`](https://github.com/pixagram-blockchain/depixelize)
- **Originality checks:** [`paph-js`](https://github.com/pixagram-blockchain/paph-js), a perceptual hash for detecting pixel-art plagiarism
- **On-device safety:** [`toxicity`](https://github.com/pixagram-blockchain/toxicity), [`nsfw`](https://github.com/pixagram-blockchain/nsfw), [`sanitizer`](https://github.com/pixagram-blockchain/sanitizer)
- **Keys and storage:** [`pixa-bip39`](https://github.com/pixagram-blockchain/pixa-bip39), [`pixa-vault`](https://github.com/pixagram-blockchain/pixa-vault), [`LacertaDB`](https://github.com/pixagram-blockchain/LacertaDB)
- **Fast primitives:** [`pixahash`](https://github.com/pixagram-blockchain/pixahash), [`turboserial`](https://github.com/pixagram-blockchain/turboserial), [`heic`](https://github.com/pixagram-blockchain/heic)

## Try it

```bash
curl -s https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_dynamic_global_properties","params":[],"id":1}'
```

## Governance

Witnesses are elected by stake-weighted vote and produce blocks in turn. Protocol changes ship as hardforks that activate only after 17 of the 21 scheduled witnesses run them. From hardfork 32 on, 17 of the 21 most-voted witnesses can together stop an account's transfers or its votes, through [public lists](https://pixa.org/wiki/governance/hardfork-32.html). Community projects are funded through the **DPF** (Decentralized Pixa Fund), which receives 15 % of inflation. From hardfork 32 on its payments shrink when the debt ratio is above 10 % and stop at 15 %.

