---
layout: post
title: "Toronto Socratic 003: Topic Summaries"
date: "2026-12-01 18:00:00"
permalink: /2026-12-toronto-socratic-03-summaries
luma: https://luma.com/u96czfi8
description: "Short summaries of each topic on the Toronto Socratic 003 agenda, 1 December 2026."
sitemap: false
---

Short AI-generated summaries of each topic on the [Socratic 003 agenda](/2026-12-toronto-socratic-03). They're primers to help you prepare, not the group's view, and they can contain mistakes, so read the sources. Generated on November 27, 2026 with Claude Haiku 5.5 (Anthropic), then checked and edited with Claude Opus 5.5.


## bitcoin-dev

- [Bitcoin Core security policy update](https://groups.google.com/g/bitcoindev/c/70VSp_ARD5Q)  
  Because AI tools now find easy bugs quickly, Bitcoin Core will backport fixes for "easy to discover" issues to every maintained release right away instead of waiting for the next major version.
    - [CVE-2026-117346: Undo file overflow under extreme conditions](https://bitcoincore.org/en/2026/10/28/disclose-undo-overflow/)  
      Undo files had no size cap, so a miner could push one past 4 GiB and crash a node that later reorgs. Rated low; fixed in 29.5, 30.4, 31.2 and 32.1.
    - [CVE-2026-117349: Memory growth on paused pre-BIP31 peers](https://bitcoincore.org/en/2026/10/28/disclose-fpausesend-oom/)  
      A peer that ignores pings could stay paused forever while memory piles up on your node. Rated medium; fixed in the same releases.
    - [CVE-2026-117350: Unbounded memory growth via TCP urgent data on non-Linux systems](https://bitcoincore.org/en/2026/10/28/disclose-tcp-oom/)  
      On Windows, macOS and BSD, a peer could use TCP urgent data to make a node queue unlimited data and crash. Linux isn't affected; upgrade if you run the others.
    - [Three Bitcoin Core security advisories](https://groups.google.com/g/bitcoindev/c/tOLTRSOz87k)  
      Details of three Core bugs: one that can stop miners getting block templates, one that gave Tor peers whitelist privileges, and one that lets a peer stall block processing. All fixed in 29.2+ and 30.0+.
    - [CVE-2025-62860: thousands of Bitcoin nodes disabled DoS protection](https://antoinep.com/posts/cve-2025-62860/)  
      Nodes that whitelisted the IP range of their local Tor daemon gave every Tor peer full trust, switching off DoS protections on an estimated 5,000 nodes, mostly Knots. Don't whitelist a range that includes Tor; use -whitebind instead.
- [BIP Draft: Post-Quantum Address Format (bc1z) using ML-DSA-65](https://delvingbitcoin.org/t/bip-draft-post-quantum-address-format-bc1z-using-ml-dsa-65)  
  An early single-author draft for a post-quantum output type that hides an ML-DSA public key behind a hash until spending, much like today's P2WPKH. The revised draft now uses bc1r… addresses; nothing is accepted.
- [Quantum Landmines and Vulnerable Coin Auctions](https://groups.google.com/g/bitcoindev/c/ARMwWdWcz9A)  
  Cory Fields floats thought experiments for living with a quantum attacker instead of freezing old coins: hidden "landmine" ownership proofs, and auctions for stolen legacy coins.
- [A novel post-quantum approach: proof-of-decay for unmigrated dormant UTXOs](https://delvingbitcoin.org/t/a-novel-post-quantum-approach-proof-of-decay-cryptographic-half-life-for-unmigrated-dormant-utxos/2970)  
  An idea, not a BIP: after a migration deadline, quantum-exposed coins that haven't moved would slowly lose sats on a schedule, so an attacker never gets one big prize.
- [Notes from a Post-Quantum Workshop](https://lclhost.org/blog/quantum-workshop-2026/)  
  Localhost's recap of a post-quantum workshop: hash-based signatures, SHRINCS, P2TRv2 vs P2MR output designs, and the risks of stateful schemes.
- [Anthropic: Claude finds a theoretical quantum attack on the lattice math behind ML-KEM and ML-DSA](https://x.com/AnthropicAI/status/2127538548119339339)  
  On Nov 30 Anthropic released four papers with Lean 4 proofs: unreleased Claude models found a quantum algorithm for module-lattice problems, the math under ML-KEM and ML-DSA (the scheme in the bc1z draft above). Reviewing cryptographers call its cost "galactic" at real key sizes, so no practical threat, but it lowers long-term confidence in structured lattices.
- [A Deterministic Subexponential-time Algorithm for the Discrete Logarithm Problem](https://eprint.iacr.org/2026/3020)  
  Claims a deterministic subexponential algorithm for discrete logs on prime-order elliptic curves over prime fields, the kind Bitcoin's secp256k1 is. It depends on a construction from OpenAI's unverified "ETH is false" preprint, and subexponential here is nowhere near practical.
    - [A Fast Algorithm for Elliptic-Curve Discrete Logarithms (Kaarelson, proved in Lean 4)](https://github.com/Slait/fast-ecdlp)  
      The earlier randomized version, fully proved in Lean 4. It beats Pollard's rho only for numbers astronomically larger than any real key, so the author says it doesn't affect any curve in use.
    - [Limits and Constants of OpenAI's Claimed ETH Refutation](https://arxiv.org/abs/2611.00517)  
      Works out the constants hidden in OpenAI's result: its speed-up never kicks in for any input that could ever be written down. The math can be right without being a practical attack.
- [Is AI going to break elliptic curve cryptography before quantum does?](https://x.com/drakefjustin/status/2107837081313505768)  
  Justin Drake suggests preparing a "bunker mode": moving coins to addresses with hidden public keys in case elliptic curve crypto breaks early.
    - [Lindell's response](https://x.com/LindellYehuda/status/2107999859219587309)  
      Yehuda Lindell calls it a bad take: there's no evidence the math behind elliptic curve crypto has been broken.
    - [Advancing the frontier of cryptanalysis](https://x.com/pushmeet/status/2118752095859794390)  
      Google DeepMind's AI agents found ways to make attacking old 1024-bit RSA cheaper. Bitcoin doesn't use RSA, but it's real progress in AI cryptanalysis.
- [Tapleaf 0xc2: An overview of the Great Script Restoration (GSR)](https://groups.google.com/g/bitcoindev/c/wTUXHpzpV60)  
  Rusty and Julian's package of BIPs for a new Taproot leaf version that restores the opcodes disabled in 2010, adds a script cost budget and introspection, and would enable covenants. It's a proposal with no activation plan.
- [BIP draft: co-signer spending policies for emulating covenants](https://delvingbitcoin.org/t/bip-draft-co-signer-spending-policies/2955)  
  A draft standard format for the rules a co-signer will sign under, so vault, escrow and lending wallets aren't locked to one provider's co-signer.
- [Make Taproot annexes standard](https://github.com/bitcoin/bitcoin/pull/36466)  
  A Bitcoin Core pull request (still open) to relay transactions with Taproot annexes under strict rules, so future uses of the annex aren't filtered out.
- [BIP54: On fixing time-warp and the (unsoundness) of the forward block idea](https://groups.google.com/g/bitcoindev/c/T9s8nflvlK0)  
  Antoine Riard argues the "forward block" scaling idea doesn't work, which removes one objection to the BIP54 timewarp fix.
- [Full OP_RETURN value pruning](https://delvingbitcoin.org/t/full-op-return-value-pruning)  
  An alternative node, satd, can now prune large OP_RETURN payloads from disk. It's a response to the OP_RETURN debate and not part of Bitcoin Core; the node then behaves as pruned.
- [Testnet 5 launch](https://groups.google.com/g/bitcoindev/c/DmFiHeo-xRw)  
  Anthony Towns kicks off Testnet 5, with a fresh genesis block mined alongside a mainnet difficulty adjustment and pooled solo mining at 0% fee.
- [Multiplication in Tapscript today: 371 bytes, no soft fork](https://delvingbitcoin.org/t/multiplication-in-tapscript-today-371-bytes-no-soft-fork/3010)  
  A 371-byte script that multiplies two numbers in today's Tapscript, no soft fork needed, with a formal proof.
- [BIP 458: Half-Aggregation of BIP 340 Signatures (merged)](https://github.com/bitcoin/bips/pull/2205)  
  The BIP for half-aggregating Schnorr signatures, a step toward compressing many signatures into one, is now in the BIPs repo. That doesn't activate anything on the network.
- [Should wallets default to Taproot or SegWit receive addresses while some services still reject bc1p?](https://delvingbitcoin.org/t/should-wallets-default-to-taproot-or-segwit-receive-addresses-while-some-services-still-reject-bc1p)  
  Gem Wallet asks whether to default to bc1p or bc1q while some exchanges still reject Taproot addresses; sipa argues Taproot is cheaper and more private for everyone. whentaproot.org tracks who supports it.
- [Silent Payments for Multiparty Wallets](https://delvingbitcoin.org/t/silent-payments-for-multiparty-wallets/2960)  
  A proposed protocol that lets FROST or MuSig2 multisig wallets make Silent Payments, which the spec currently advises against. It's still under review.
- [We made the bitcoin-dev mailing list readable: 15 years, 24,699 messages](https://delvingbitcoin.org/t/we-made-the-bitcoin-dev-mailing-list-readable-15-years-24-699-messages/2985)  
  LearnBitcoin.com launched a searchable, readable mirror of 15 years of the bitcoin-dev mailing list.
- [LayerTree](https://layertree.tech/)  
  A design where many users share one output and any of them can exit alone. It needs covenant opcodes that aren't active, so it's a design to evaluate, not something you can use.

## lightning-dev

- [Does Client Diversity Protect the Lightning Network? Evidence from the 2026 Core Lightning Shutdown](https://arxiv.org/abs/2610.20952)  
  Measures what happened when CLN operators were told to disconnect in August: about 22% of CLN nodes went dark, but losing one big hub mattered more than losing them all.
- [What Does It Cost to Force-Close a Lightning Channel? Evidence from 974,000 Channel Closes, 2018-2026](https://arxiv.org/abs/2611.16311)  
  A study of almost a million channel closes: force closes cost 2 to 6 times more than cooperative ones and lock funds for days.
- [Eltoo state chain on signet, third time: TEMPLATEHASH + CSFS + INTERNALKEY](https://delvingbitcoin.org/t/eltoo-state-chain-on-signet-third-time-templatehash-csfs-internalkey)  
  A toy Lightning channel built on signet with the proposed TEMPLATEHASH opcode, testing how eltoo-style channels could work.
- [Lichen: L2s In CHannels ENforced by bitcoin](https://github.com/AdamISZ/lichen/blob/master/papers/lichen.pdf)  
  waxwing's design for a layer 2 where users can withdraw a hub's tokens as bitcoin without trusting the hub, using zero-knowledge proofs and no consensus change.
    - [Licash: Lichen with ecash](https://github.com/lichenbtc-org/licash)  
      An ecash design built on Lichen where each user can exit to bitcoin on-chain without the mint's help. Test networks only; don't use real funds.
- [Linux kernel MPTCP exploit hits lnd and other Go services](https://x.com/thebluematt/status/2116129367986450764)  
  Go turns on MPTCP by default, so lnd nodes were exposed to the Linux kernel bug below. Corallo told operators to shut them down until patched.
    - [LND v0.21.6](https://github.com/lightningnetwork/lnd/releases/tag/v0.21.6-beta)  
      lnd's fix: it now turns MPTCP off by default. Linux operators should still patch the kernel.
- [Fiatjaf joins the Drivechain camp after declaring Lightning broken beyond repair](https://lightning.news/fiatjaf-drivechain-declaring-lightning-broken-beyond-repair/)  
  fiatjaf (LNURL, LNbits) says Lightning is the wrong design and should be shut down in favour of drivechains.
    - [BIP300: can 26% of miners censor a withdrawal?](https://groups.google.com/g/bitcoindev/c/7P0_BHRAYQI)  
      Argues that a miner with about 26% of hashrate could block BIP300 drivechain withdrawals by always voting against them.

## Optech

- [Binance Hack: Tracing the $6.4 Billion Theft to North Korea](https://www.chainalysis.com/blog/binance-exploit-latest-findings-and-response/)  
  The attackers abused Binance's own wallet signing service to approve withdrawals outside the normal process, and on Ethereum used a newer feature (EIP-7702) to hand a hot wallet's control to their own contract, then emptied it in one transfer. About $2.85B has been frozen.
    - [Binance hackers used fake job interview in $6.3 billion attack](https://www.reuters.com/world/binance-says-hackers-used-fake-job-interview-compromise-computer-before-63-2026-11-03/)  
      A Binance engineer was interviewing for a fake job and did the take-home coding assignment, which had malware in it, on his Binance work laptop. From there the attackers reached a colleague's laptop with a saved deployment key and used it to drain the hot wallets.
- [Mercado Bitcoin Hack: $10M in Stolen Funds Frozen by Chainalysis](https://www.chainalysis.com/blog/chainalysis-response-mercado-bitcoin/)  
  The attacker got hold of credentials that could sign transactions and emptied hot wallets on at least 10 chains in about 25 minutes. Mercado hasn't said how the credentials were taken; Chainalysis and stablecoin issuers froze about $10M within hours.
- [Some Polymarket user funds stolen by hackers; exchange referring matter to U.K. authorities](https://www.cnbc.com/2026/10/29/polymarket-reports-outage-on-international-exchange-halts-trading.html)  
  Attackers compromised DebugBear, a website-monitoring script that Polymarket loaded on its site, and used it to slip in a wallet-draining script. About $2.7M was taken, and Polymarket refunded users.
- [Second's Ark server loses 0.75 BTC to attackers](https://x.com/secondhq/status/2108065406665805992)  
  A flaw in Second's Ark boarding step let the attacker board and exit with only their own signature while spending the same coins over Lightning, taking 0.75 BTC of Second's own liquidity. Users' funds were never at risk.
- [Security Incident Affecting BTCPay Server 2.4.1 and Earlier](https://blog.btcpayserver.org/btcpay-server-security-incident-2-4-1-and-earlier/)  
  Attackers found a new way into servers still on 2.4.1 or older, using the bug patched in August that exposed LND credential files without a login. Updating isn't enough: move to a fresh server and a new seed.
- [Electrum: malicious server can replace a just-broadcast tx and try to trick user into RBF-ing it](https://github.com/spesmilo/electrum/security/advisories/GHSA-6jp4-8v48-cc5v)  
  A malicious Electrum server could fake a stuck transaction so that fee-bumping it pays the attacker, and users lost funds. Fixed in Electrum 4.8.3.
- [BitcoinJS security advisories](https://github.com/bitcoinjs/bitcoinjs-lib/security)  
  Six high-severity bugs in the widely used bitcoinjs-lib, including PSBT fee miscalculations. Check your version if you build on it.
- [Ledger: response to the hardware implant attack](https://www.ledger.com/blog-response-hardware-implant-attack)  
  Genuine Ledgers were opened and fitted with a hidden board that records the recovery phrase during setup and reportedly sends it out over a built-in cellular modem, then sold through Southeast Asian resellers. Ledger says its chip and software weren't compromised.
    - [Tampered and fake Ledger wallets, and where they were bought](https://karpeleslab.github.io/ledger_implant_osint/)  
      An open-source investigation into where the tampered and fake Ledgers were sold.
    - [Trezor: Our CryptoBilis investigation, what we found and what we've changed](https://trezor.io/blog/news/our-cryptobilis-investigation-what-we-found-and-what-weve-changed)  
      Trezor found the same trick in three Trezor Safe 5s from the same reseller, CryptoBilis: an extra board listening on the link between the chip and the screen. Trezor cut its reseller network by about 80%. Buy direct from the maker.
- [Coinkite Coldcard Postmortem](https://blog.coinkite.com/coldcard-postmortem-published/)  
  Coinkite's account of the July Coldcard thefts: a firmware bug made seed generation fall back to a predictable random number source, so attackers could recreate keys offline. About 236 customers were hit, and seeds made with more than 50 dice rolls were safe.
    - [Naderi v. Coinkite Inc. et al (Ontario court)](https://courts.ontario.ca/portal/court/68f021c4-6a44-4735-9a76-5360b2e8af13/case/69d7faae-6bfd-4056-95be-f2c5cf5e5fe3)  
      A Coldcard owner's proposed class action in Ontario alleges Coinkite knew about the flaw in May 2025 and didn't warn customers. No class has been certified.
- [eMudhra's private keys compromised, one of them was the number 4](https://www.theregister.com/security/2026/10/20/indian-certification-authority-emudhras-private-keys-compromised-one-of-them-was-the-number-4/5304312)  
  A Python script in eMudhra's 2025 key ceremony threw away 47 of every 48 key bytes, leaving eight certificate-authority keys a single byte long, so anyone could forge trusted website certificates. Browsers have stopped trusting them.
    - [LND affected in eMudhra CA compromise](https://x.com/roasbeef/status/2113102398327529628)  
      roasbeef: the eMudhra compromise affects lnd, btcd, tapd and litd. Update or rebuild with the patched Go.
- [Steal My Bitcoin honeypot](https://stealmybitcoin.com/)  
  A public challenge with real bitcoin on a server; someone drained it in about 19 hours.
    - [Steal My Bitcoin: the winning exploit chain](https://github.com/KillaBoi/StealMyBitcoin-PoC)  
      How the Steal My Bitcoin server was beaten: a chain of PHP memory bugs leading to running commands on the server.
- [Your HDMI cable leaks your screen: Deep-TEMPEST demo](https://x.com/Psalteric/status/2119554566165577768)  
  Researchers can rebuild what's on a screen from the radio leakage of an HDMI cable, using a cheap radio and a neural network. "Air-gapped" doesn't mean leak-free.
- [3 Canadian Armed Forces members among 7 charged in Toronto crypto-motivated kidnapping investigation](https://winnipeg.citynews.ca/2026/10/14/toronto-police-abduction-investigation-canadian-armed-forces/)  
  Seven people, including three Canadian Armed Forces members, are charged over a Toronto man abducted in July for his crypto. A reminder to keep your holdings private.

## Bitcoinomics

- [Bitcoin briefly drops to $17K on Kraken's CAD pairs, exchange upholds trades](https://www.tradingview.com/news/cointelegraph:8169d7dc0094b:0-bitcoin-briefly-drops-to-17k-on-kraken-exchange-upholds-trades/)  
  A big sell-off on Kraken's thin Canadian-dollar markets printed bitcoin at C$24,250, about 71% below the real price, and Kraken let the trades stand.
    - [Adam Back explains why Bitcoin fell to $17,000 on Kraken's Canadian dollar market](https://u.today/adam-back-explains-why-bitcoin-btc-fell-to-17000-on-krakens-canadian-dollar-market)  
      Adam Back's explanation: Kraken's USD/CAD market maker ran out of money, so the price on CAD pairs broke away from the rest of the market.
- [Wealthsimple perpetual futures coming to Canada](https://www.wealthsimple.com/en-ca/presents/something-good)  
  Wealthsimple says perpetual futures are coming to Canadian retail traders this month (bitcoin at 2x leverage); for now it's a waitlist.
    - [Coinbase launches crypto futures with 10x leverage in Canada](https://cointelegraph.com/news/coinbase-launches-regulated-crypto-derivatives-in-canada)  
      Coinbase offers crypto futures in Canada with up to 10x leverage, but only to clients with $5M+ in assets and to registered advisers.
- [How to Live on Bitcoin in Costa Rica, the Real Bitcoin Country](https://www.bullbitcoin.com/blog/how-to-live-on-bitcoin-in-costa-rica)  
  Bull Bitcoin's guide to spending bitcoin day to day in Costa Rica, where about 800 merchants take Lightning. It's also an ad for its service.
- [The Long Road to Bitcoin Payments](https://delvingbitcoin.org/t/the-long-road-to-bitcoin-payments)  
  Lightning and self-custody wallets work, yet few people pay with bitcoin. The thread asks why and suggests experiments to change that.

## Network Data

- [Compact block reconstruction degradation between September - October 2026](https://bnoc.xyz/t/compact-block-reconstruction-degradation-between-september-october-2026/198)  
  Since September, nodes have needed to fetch far more missing transactions to rebuild new blocks; spam transaction chains are the main suspect.
- [Effect of Linux Kernel CVE-2026-99999 (CVSS 9.3, PwnScape) on the Bitcoin network](https://bnoc.xyz/t/effect-of-linux-kernel-cve-2026-99999-cvss-9-3-pwnscape-on-the-bitcoin-network/189)  
  When cloud hosts rebooted servers for a Linux kernel bug in October, up to 27% of nodes on some providers dropped offline, and some never came back. Set bitcoind to start on boot.
- [Linux's October 2026 TCP use-after-free: CVE-2026-98432](https://atlasum.net/blog/cve-2026-98432-linux-ipv4-tcp-uaf)  
  A critical Linux kernel bug lets a remote attacker crash or take over servers, which is why lnd turned MPTCP off. Patch and reboot.
- [TCP hole punching for Bitcoin nodes behind home routers](https://delvingbitcoin.org/t/tcp-hole-punching-for-bitcoin-nodes-behind-home-nats/2497/18)  
  b10c proposes letting two home nodes behind routers connect directly with help from a third node, so more home nodes become reachable.

## Mining

- [Stratum v2 progress](https://x.com/TheBlueMatt/status/2122321920192548963)  
  Matt Corallo's update on Stratum v2, which lets miners build their own blocks instead of the pool doing it.
    - [Stratum v2 blocks](https://sv2blocks.com/)  
      A live tracker of blocks mined with Stratum v2.

## Token Layer

- [Liquid Network fully backed again after the exploit](https://www.theblock.co/news/ecosystems/2026-11-03-liquid-network-restores-full-bitcoin-backing-following-exploit-432387)  
  In September a bug in how Elements cached range-proof checks let an attacker create about 4,000 BTC of unbacked L-BTC and redeem it. It has now all been returned, so L-BTC is backed 1:1 again; peg-outs are partly restored.

## Regulatory

- [Ottawa backtracks on crypto ATM ban. Did the lobbyists win?](https://theijf.org/article/federal-backtrack-crypto-atm-ban)  
  Ottawa dropped its promised national crypto ATM ban; the new bill leaves the decision to provinces and territories.
- [Stop CARF: Bitcoin Well's campaign against crypto reporting in Bill C-31](https://stopcarf.ca/)  
  Bitcoin Well's campaign against CARF in Bill C-31, which would have exchanges and ATMs report every customer's identity and activity to the CRA every year from 2027.
    - [Ottawa detects a suspected AI-assisted cyberattack on federal networks](https://www.cbc.ca/news/canada/livestory/cyberattack-canadian-federal-government-black-october-ai-assisted-9.7442930)  
      On Nov 30 the federal government said hackers apparently using AI tools got into its networks in recent weeks; some public sites may go offline for patching. PM Carney says some data was compromised. Attackers and departments not yet named.
- [France Proposes to Build Registry of All Cryptocurrency Users](https://www.therage.co/france-proposes-to-build-registry-of-all-cryptocurrency-users/)  
  A French parliamentary report proposes making people declare self-custody wallets over €5,000 and building a registry linking wallets to names. It's a proposal, not law.

## New Releases

- [Bitcoin Core v32.1](https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-32.1.md)  
  Raises default connections from 125 to 200, adds a new fee estimator and multisig setup commands, and fixes a -walletnotify security bug. It ends support for 29.x and older.
- [Core Lightning v26.06.9](https://github.com/ElementsProject/lightning/releases/tag/v26.06.9)  
  A batch of security fixes; Core Lightning operators should upgrade.
- [Eclair v0.14.5](https://github.com/ACINQ/eclair/releases/tag/v0.14.5)  
  Security fixes that malicious nodes could exploit; upgrade without closing channels.
- [BTCPay Server v2.4.7](https://github.com/btcpayserver/btcpayserver/releases/tag/v2.4.7)  
  Fixes 85 security findings from an automated code scan. Strongly recommended, especially for servers shared by several merchants.
- [Payjoin Trading: UTXO consolidation and privacy with collaborative transactions by default](https://www.bullbitcoin.com/blog/payjoin-trading)  
  Every on-chain buy and sell through Bull Bitcoin's wallet is now a Payjoin, which consolidates your coins and breaks a common chain-analysis assumption.
- [Would you trust an AI-written bitcoin node? (rbitcoin v0.7.0)](https://stacker.news/items/1598294)  
  A Rust full node written entirely by AI under Brandon Black's direction. He says it's early and not a replacement for Bitcoin Core.

## Miscellaneous

- [Claude reveals ECDSA curve origins](https://www.anthropic.com/research/ecdsa-curve-origins)  
  Anthropic says Claude worked out how the NIST curve seeds were made (a clock-seeded random number generator), which makes a hidden backdoor less likely. Bitcoin uses secp256k1, so it isn't directly affected.
- [She Was the DEA's Premier Crypto Detective. The Clues Led Straight to Her Own Family](https://www.wired.com/story/the-deas-premier-crypto-detective-clues-led-straight-to-her-own-family/)  
  Wired's long read on the DEA agent who led early crypto and darknet cases, and how a mentor's corruption tangled her work.
- [How a digital bank's collapse toppled Paraguay's president](https://www.reuters.com/business/finance/how-digital-banks-collapse-toppled-paraguays-president-2026-11-08/)  
  Paraguay seized the digital bank Ueno, freezing accounts for about 3 million people, and the scandal around the president's ties to it led to an impeachment push.
- [OpenSats grants for Bitcoin development](https://opensats.org/blog/supporting-the-foundations-of-bitcoin-development)  
  OpenSats funds five Bitcoin Core contributors working on reproducible builds, libbitcoinkernel, the wallet and the CLI.
- [BOSS Challenge 2027: Chaincode's free six-week program for new Bitcoin open-source devs (apply by Dec 31)](https://bosschallenge.xyz/)  
  Chaincode Labs' free, online, self-paced program (Jan 11 to Feb 19, 2027, about 10 hours a week) of technical challenges for developers new to Bitcoin open source. Applications Dec 1 to 31.
- [NDS-Signer: SeedSigner on a Nintendo DSi](https://github.com/ndssigner/nds-signer)  
  An experimental air-gapped PSBT signer that runs SeedSigner's code on a Nintendo DSi. Unaudited; test networks or small amounts only.
- [A .bitcoin top-level domain](https://x.com/wiz/status/2108002376372347249)  
  Wiz & Associates has applied to ICANN for a .bitcoin top-level domain on behalf of Bitcoin infrastructure providers.
- [Bitcoin poker on MutinyNet](https://x.com/robin_linus/status/2108255571149480071)  
  Robin Linus finished the poker client Satoshi left unfinished in Bitcoin v0.1, now playable on the MutinyNet test network.
