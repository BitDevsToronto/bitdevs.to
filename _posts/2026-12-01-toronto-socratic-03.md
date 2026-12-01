---
layout: post
type: socratic
date: "2026-12-01 18:00:00"
permalink: /2026-12-toronto-socratic-03
title: "Toronto Socratic 003"
luma: https://luma.com/u96czfi8
description: "Discussion agenda for the Toronto Socratic Seminar on 1 December 2026."
---

## Announcements

Please join us for our next Socratic Seminar.

Broadcast your topic proposals to our local node: bitdevstoronto@gmail.com

[Topics with short AI-generated summaries](/2026-12-toronto-socratic-03-summaries)

A special thank you to our sponsors [Bitcoin Bay](https://bitcoinbay.ca) for
providing the venue and [Lygos Finance](https://lygos.finance) for funding the
website domain.

Follow [@BitDevsToronto](https://x.com/BitDevsToronto) on X.

{% include mc.html names="James, Lizzie, Tony" x="BillyHongBeats, Lizzie21, TonyCai_" %}

## Chain Weather Report

- [Clark Moody Dashboard](https://dashboard.clarkmoody.com/)
- [Mempool](https://mempool.space/graphs/mempool#1m)
- [Hashrate & Difficulty](https://mempool.space/graphs/mining/hashrate-difficulty#1y)
- [Block Fee Rates](https://mempool.space/graphs/mining/block-fee-rates#1m)
- [Block Rewards 1m](https://mempool.space/graphs/mining/block-rewards#1m)
- [UTXO Spend Age](https://mainnet.observer/charts/utxoset-spend-age/)

## bitcoin-dev

- [Bitcoin Core security policy update](https://groups.google.com/g/bitcoindev/c/70VSp_ARD5Q)
    - [CVE-2026-117346: Undo file overflow under extreme conditions](https://bitcoincore.org/en/2026/10/28/disclose-undo-overflow/)
    - [CVE-2026-117349: Memory growth on paused pre-BIP31 peers](https://bitcoincore.org/en/2026/10/28/disclose-fpausesend-oom/)
    - [CVE-2026-117350: Unbounded memory growth via TCP urgent data on non-Linux systems](https://bitcoincore.org/en/2026/10/28/disclose-tcp-oom/)
    - [Three Bitcoin Core security advisories](https://groups.google.com/g/bitcoindev/c/tOLTRSOz87k)
    - [CVE-2025-62860: thousands of Bitcoin nodes disabled DoS protection](https://antoinep.com/posts/cve-2025-62860/)
- [BIP Draft: Post-Quantum Address Format (bc1z) using ML-DSA-65](https://delvingbitcoin.org/t/bip-draft-post-quantum-address-format-bc1z-using-ml-dsa-65)
- [Quantum Landmines and Vulnerable Coin Auctions](https://groups.google.com/g/bitcoindev/c/ARMwWdWcz9A)
- [A novel post-quantum approach: proof-of-decay for unmigrated dormant UTXOs](https://delvingbitcoin.org/t/a-novel-post-quantum-approach-proof-of-decay-cryptographic-half-life-for-unmigrated-dormant-utxos/2970)
- [Notes from a Post-Quantum Workshop](https://lclhost.org/blog/quantum-workshop-2026/)
- [Anthropic: Claude finds a theoretical quantum attack on the lattice math behind ML-KEM and ML-DSA](https://x.com/AnthropicAI/status/2127538548119339339)
- [A Deterministic Subexponential-time Algorithm for the Discrete Logarithm Problem](https://eprint.iacr.org/2026/3020)
    - [A Fast Algorithm for Elliptic-Curve Discrete Logarithms (Kaarelson, proved in Lean 4)](https://github.com/Slait/fast-ecdlp)
    - [Limits and Constants of OpenAI's Claimed ETH Refutation](https://arxiv.org/abs/2611.00517)
- [Is AI going to break elliptic curve cryptography before quantum does?](https://x.com/drakefjustin/status/2107837081313505768)
    - [Lindell's response](https://x.com/LindellYehuda/status/2107999859219587309)
    - [Advancing the frontier of cryptanalysis](https://x.com/pushmeet/status/2118752095859794390)
- [Tapleaf 0xc2: An overview of the Great Script Restoration (GSR)](https://groups.google.com/g/bitcoindev/c/wTUXHpzpV60)
- [BIP draft: co-signer spending policies for emulating covenants](https://delvingbitcoin.org/t/bip-draft-co-signer-spending-policies/2955)
- [Make Taproot annexes standard](https://github.com/bitcoin/bitcoin/pull/36466)
- [BIP54: On fixing time-warp and the (unsoundness) of the forward block idea](https://groups.google.com/g/bitcoindev/c/T9s8nflvlK0)
- [Full OP_RETURN value pruning](https://delvingbitcoin.org/t/full-op-return-value-pruning)
- [Testnet 5 launch](https://groups.google.com/g/bitcoindev/c/DmFiHeo-xRw)
- [Multiplication in Tapscript today: 371 bytes, no soft fork](https://delvingbitcoin.org/t/multiplication-in-tapscript-today-371-bytes-no-soft-fork/3010)
- [BIP 458: Half-Aggregation of BIP 340 Signatures (merged)](https://github.com/bitcoin/bips/pull/2205)
- [Should wallets default to Taproot or SegWit receive addresses while some services still reject bc1p?](https://delvingbitcoin.org/t/should-wallets-default-to-taproot-or-segwit-receive-addresses-while-some-services-still-reject-bc1p)
- [Silent Payments for Multiparty Wallets](https://delvingbitcoin.org/t/silent-payments-for-multiparty-wallets/2960)
- [We made the bitcoin-dev mailing list readable: 15 years, 24,699 messages](https://delvingbitcoin.org/t/we-made-the-bitcoin-dev-mailing-list-readable-15-years-24-699-messages/2985)
- [LayerTree](https://layertree.tech/)

## lightning-dev

- [Does Client Diversity Protect the Lightning Network? Evidence from the 2026 Core Lightning Shutdown](https://arxiv.org/abs/2610.20952)
- [What Does It Cost to Force-Close a Lightning Channel? Evidence from 974,000 Channel Closes, 2018-2026](https://arxiv.org/abs/2611.16311)
- [Eltoo state chain on signet, third time: TEMPLATEHASH + CSFS + INTERNALKEY](https://delvingbitcoin.org/t/eltoo-state-chain-on-signet-third-time-templatehash-csfs-internalkey)
- [Lichen: L2s In CHannels ENforced by bitcoin](https://github.com/AdamISZ/lichen/blob/master/papers/lichen.pdf)
    - [Licash: Lichen with ecash](https://github.com/lichenbtc-org/licash)
- [Linux kernel MPTCP exploit hits lnd and other Go services](https://x.com/thebluematt/status/2116129367986450764)
    - [LND v0.21.6](https://github.com/lightningnetwork/lnd/releases/tag/v0.21.6-beta)
- [Fiatjaf joins the Drivechain camp after declaring Lightning broken beyond repair](https://lightning.news/fiatjaf-drivechain-declaring-lightning-broken-beyond-repair/)
    - [BIP300: can 26% of miners censor a withdrawal?](https://groups.google.com/g/bitcoindev/c/7P0_BHRAYQI)

## Optech

- [Binance Hack: Tracing the $6.4 Billion Theft to North Korea](https://www.chainalysis.com/blog/binance-exploit-latest-findings-and-response/)
    - [Binance hackers used fake job interview in $6.3 billion attack](https://www.reuters.com/world/binance-says-hackers-used-fake-job-interview-compromise-computer-before-63-2026-11-03/)
- [Mercado Bitcoin Hack: $10M in Stolen Funds Frozen by Chainalysis](https://www.chainalysis.com/blog/chainalysis-response-mercado-bitcoin/)
- [Some Polymarket user funds stolen by hackers; exchange referring matter to U.K. authorities](https://www.cnbc.com/2026/10/29/polymarket-reports-outage-on-international-exchange-halts-trading.html)
- [Second's Ark server loses 0.75 BTC to attackers](https://x.com/secondhq/status/2108065406665805992)
- [Security Incident Affecting BTCPay Server 2.4.1 and Earlier](https://blog.btcpayserver.org/btcpay-server-security-incident-2-4-1-and-earlier/)
- [Electrum: malicious server can replace a just-broadcast tx and try to trick user into RBF-ing it](https://github.com/spesmilo/electrum/security/advisories/GHSA-6jp4-8v48-cc5v)
- [BitcoinJS security advisories](https://github.com/bitcoinjs/bitcoinjs-lib/security)
- [Ledger: response to the hardware implant attack](https://www.ledger.com/blog-response-hardware-implant-attack)
    - [Tampered and fake Ledger wallets, and where they were bought](https://karpeleslab.github.io/ledger_implant_osint/)
    - [Trezor: Our CryptoBilis investigation, what we found and what we've changed](https://trezor.io/blog/news/our-cryptobilis-investigation-what-we-found-and-what-weve-changed)
- [Coinkite Coldcard Postmortem](https://blog.coinkite.com/coldcard-postmortem-published/)
    - [Naderi v. Coinkite Inc. et al (Ontario court)](https://courts.ontario.ca/portal/court/68f021c4-6a44-4735-9a76-5360b2e8af13/case/69d7faae-6bfd-4056-95be-f2c5cf5e5fe3)
- [eMudhra's private keys compromised, one of them was the number 4](https://www.theregister.com/security/2026/10/20/indian-certification-authority-emudhras-private-keys-compromised-one-of-them-was-the-number-4/5304312)
    - [LND affected in eMudhra CA compromise](https://x.com/roasbeef/status/2113102398327529628)
- [Steal My Bitcoin honeypot](https://stealmybitcoin.com/)
    - [Steal My Bitcoin: the winning exploit chain](https://github.com/KillaBoi/StealMyBitcoin-PoC)
- [Your HDMI cable leaks your screen: Deep-TEMPEST demo](https://x.com/Psalteric/status/2119554566165577768)
- [3 Canadian Armed Forces members among 7 charged in Toronto crypto-motivated kidnapping investigation](https://winnipeg.citynews.ca/2026/10/14/toronto-police-abduction-investigation-canadian-armed-forces/)

## Bitcoinomics

- [Bitcoin briefly drops to $17K on Kraken's CAD pairs, exchange upholds trades](https://www.tradingview.com/news/cointelegraph:8169d7dc0094b:0-bitcoin-briefly-drops-to-17k-on-kraken-exchange-upholds-trades/)
    - [Adam Back explains why Bitcoin fell to $17,000 on Kraken's Canadian dollar market](https://u.today/adam-back-explains-why-bitcoin-btc-fell-to-17000-on-krakens-canadian-dollar-market)
- [Wealthsimple perpetual futures coming to Canada](https://www.wealthsimple.com/en-ca/presents/something-good)
    - [Coinbase launches crypto futures with 10x leverage in Canada](https://cointelegraph.com/news/coinbase-launches-regulated-crypto-derivatives-in-canada)
- [How to Live on Bitcoin in Costa Rica, the Real Bitcoin Country](https://www.bullbitcoin.com/blog/how-to-live-on-bitcoin-in-costa-rica)
- [The Long Road to Bitcoin Payments](https://delvingbitcoin.org/t/the-long-road-to-bitcoin-payments)

## Network Data

- [Compact block reconstruction degradation between September - October 2026](https://bnoc.xyz/t/compact-block-reconstruction-degradation-between-september-october-2026/198)
- [Effect of Linux Kernel CVE-2026-99999 (CVSS 9.3, PwnScape) on the Bitcoin network](https://bnoc.xyz/t/effect-of-linux-kernel-cve-2026-99999-cvss-9-3-pwnscape-on-the-bitcoin-network/189)
- [Linux's October 2026 TCP use-after-free: CVE-2026-98432](https://atlasum.net/blog/cve-2026-98432-linux-ipv4-tcp-uaf)
- [TCP hole punching for Bitcoin nodes behind home routers](https://delvingbitcoin.org/t/tcp-hole-punching-for-bitcoin-nodes-behind-home-nats/2497/18)

## Mining

- [Stratum v2 progress](https://x.com/TheBlueMatt/status/2122321920192548963)
    - [Stratum v2 blocks](https://sv2blocks.com/)

## Token Layer

- [Liquid Network fully backed again after the exploit](https://www.theblock.co/news/ecosystems/2026-11-03-liquid-network-restores-full-bitcoin-backing-following-exploit-432387)

## Regulatory

- [Ottawa backtracks on crypto ATM ban. Did the lobbyists win?](https://theijf.org/article/federal-backtrack-crypto-atm-ban)
- [Stop CARF: Bitcoin Well's campaign against crypto reporting in Bill C-31](https://stopcarf.ca/)
    - [Ottawa detects a suspected AI-assisted cyberattack on federal networks](https://www.cbc.ca/news/canada/livestory/cyberattack-canadian-federal-government-black-october-ai-assisted-9.7442930)
- [France Proposes to Build Registry of All Cryptocurrency Users](https://www.therage.co/france-proposes-to-build-registry-of-all-cryptocurrency-users/)

## New Releases

- [Bitcoin Core v32.1](https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-32.1.md)
- [Core Lightning v26.06.9](https://github.com/ElementsProject/lightning/releases/tag/v26.06.9)
- [Eclair v0.14.5](https://github.com/ACINQ/eclair/releases/tag/v0.14.5)
- [BTCPay Server v2.4.7](https://github.com/btcpayserver/btcpayserver/releases/tag/v2.4.7)
- [Payjoin Trading: UTXO consolidation and privacy with collaborative transactions by default](https://www.bullbitcoin.com/blog/payjoin-trading)
- [Would you trust an AI-written bitcoin node? (rbitcoin v0.7.0)](https://stacker.news/items/1598294)

## Miscellaneous

- [Claude reveals ECDSA curve origins](https://www.anthropic.com/research/ecdsa-curve-origins)
- [She Was the DEA's Premier Crypto Detective. The Clues Led Straight to Her Own Family](https://www.wired.com/story/the-deas-premier-crypto-detective-clues-led-straight-to-her-own-family/)
- [How a digital bank's collapse toppled Paraguay's president](https://www.reuters.com/business/finance/how-digital-banks-collapse-toppled-paraguays-president-2026-11-08/)
- [OpenSats grants for Bitcoin development](https://opensats.org/blog/supporting-the-foundations-of-bitcoin-development)
- [BOSS Challenge 2027: Chaincode's free six-week program for new Bitcoin open-source devs (apply by Dec 31)](https://bosschallenge.xyz/)
- [NDS-Signer: SeedSigner on a Nintendo DSi](https://github.com/ndssigner/nds-signer)
- [A .bitcoin top-level domain](https://x.com/wiz/status/2108002376372347249)
- [Bitcoin poker on MutinyNet](https://x.com/robin_linus/status/2108255571149480071)
