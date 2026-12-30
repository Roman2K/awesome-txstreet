# Awesome TxStreet

[Awesome list][awesome-list] of projects and resources related to
[TxStreet][txstreet], the live blockchain transaction and mempool visualizer
created by [@tomx-eth].

[awesome-list]: https://github.com/topics/awesome-list
[txstreet]: https://txstreet.com/
[@tomx-eth]: https://github.com/tomx-eth

## Official resources

- [Website](https://txstreet.com/) - Live TxStreet v3 visualizer, blockchain
  explorer, and character gallery
  - [Mods](https://txstreet.com/mods) - Community mod library, TypeScript mod
    creator, and playable Destruction Mode
  - [Other versions](https://txstreet.com/versions) - Directory of community
    forks and inspired projects
  - [Media archive](https://txstreet.com/d/media) - Coverage, videos, and
    community highlights
- [Telegram](https://t.me/txstreetdevs) - Developers discussion group
- [Instagram](https://www.instagram.com/txstreetcom/)
- [X/Twitter](https://x.com/txstreetCom)

## Community-run instances

_Known online forks of TxStreet._

- [tx.town](https://tx.town) - Built on TxStreet v3 by [@Roman2K], adding
  support for privacy streets, live glass-island UI, 10 languages, and a
  multi-provider backend
  - [About](https://tx.town/about)
  - Updates [on X/Twitter](https://x.com/TxDotTown)
- [txcity.io](https://txcity.io) - Run by [@web3dopamine], featuring NEAR Intent
  City, the Dash ⇄ Evolution Bridge, and Quantum Bunker
  - Updates [on X/Twitter](https://x.com/web3dopamine)
- [gaswithfriends.com](https://gaswithfriends.com) - Featuring Validator City
  and the PLS ⇄ ETH Bridge

## Inspired by TxStreet

_Independent transaction visualizers built on their own codebases._

- [VeilStreet](https://street.veil-info.org)
  ([source](https://github.com/ohcee/veil-txstreet)) - Live Canvas 2D
  privacy-transaction visualizer for Veil (VEIL)
- [ORE Quarry](https://github.com/raaruofficial/ore-quarry) - 3D (Three.js)
  visualizer for ORE mining rounds (early scaffold)

## Source code

_Sources of the various components that make up a TxStreet instance._

### v3

- [v3-frontend](https://github.com/txstreet/v3-frontend) - Visualizer, explorer,
  launcher, and mod engine (Svelte 5, PixiJS v8)
- [v3-processor](https://github.com/txstreet/v3-processor) - Go backend for live
  chain data, mempool reconciliation, and statistics
- [v3-mods](https://github.com/txstreet/v3-mods) - Community mod catalog,
  submission process, and validation
- [v3-registry](https://github.com/txstreet/v3-registry) - Curated project
  metadata and contract classifications
- [v3-protocol](https://github.com/txstreet/v3-protocol) - Open relay wire
  protocol and compatibility tests

### v2 (legacy)

- [Frontend](https://github.com/txstreet/txstreet)
- [processor](https://github.com/txstreet/processor) - Backend: REST API,
  websocket server, recurring tasks
- [wiki](https://github.com/txstreet/wiki) - Not a wiki. Blockchain details,
  translations
- [tmp-bulk-geth-api](https://github.com/txstreet/tmp-bulk-geth-api) - Bulk IPC
  requests to the geth node
- [storage](https://t.me/txstreetdevs/176) - Static resources hosted at
  `storage.txstreet.com`

#### Forks (v2)

_Known forks of the v2 stack._

- Of the frontend:
  - [Roman2K/txstreet](https://github.com/Roman2K/txstreet)
- Of `processor`:
  - [Roman2K/txstreet-processor](https://github.com/Roman2K/txstreet-processor)
- Of `tmp-bulk-geth-api`:
  - [Roman2K/txstreet-bulk-eth-api](https://github.com/Roman2K/txstreet-bulk-eth-api)
  - [Roman2K/txstreet-bulk-geth-api](https://github.com/Roman2K/txstreet-bulk-geth-api)

## Official announcements

- [TxStreet v3 launch](https://x.com/txstreetCom/status/2135412379814941119)
  ([@tomxeth's post](https://x.com/tomxeth/status/2135416502442455431))
- [Completely community-run](https://x.com/txstreetCom/status/1749132283930353809)
- [Decommissioning of the official instance](https://t.me/txstreetdevs/172)
- [Phasing out of official instance](https://t.me/MWEB_Testnet/1/21654)
- [First fork](https://x.com/txstreetCom/status/1725159931534340472)
- [Open-sourcing of the
  frontend](https://x.com/txstreetCom/status/1691536989580034048)
- [Vitalik Buterin's
  endorsement](https://x.com/vitalikbuterin/status/1299892964160749570)

### Litecoin MWEB integration

- [MWEB transaction decoding](https://t.me/MWEB_Testnet/1/18938)
- [Logo for MWEB transactions](https://t.me/MWEB_Testnet/1/19137)
- [Feedback before deployment](https://t.me/MWEB_Testnet/1/19265)

## Author

_The mind behind this awesome and successful idea._

- [GitHub][@tomx-eth]
- [X/Twitter](https://x.com/tomxeth)
- MoonHeads (formerly at ~~`https://moonheads.io/`~~) - Official NFTs of
  TxStreet with perks (offline)

## Documentation

- [txstreet-deploy](https://github.com/Roman2K/txstreet-deploy) - Self-hosting
  tools and instructions (v2)

## Meta

_About this list._

Format loosely inspired by that of [Awesome Go][awesome-go].

Open to contributions, please open a pull request.

License: [GNU AGPLv3][agplv3]

[awesome-go]: https://github.com/avelino/awesome-go
[agplv3]: https://choosealicense.com/licenses/agpl-3.0/
[@Roman2K]: https://github.com/Roman2K
[@web3dopamine]: https://github.com/web3dopamine
