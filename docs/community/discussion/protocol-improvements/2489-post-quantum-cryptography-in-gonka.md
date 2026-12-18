---
title: "#2489 — Post-Quantum Cryptography in Gonka"
source: https://github.com/gonka-ai/gonka/discussions/2489
discussion_number: 2489
category: protocol-improvements
synced_at: 2026-12-18T01:25:01Z
---

> 🔄 **Auto-sync:** from [Discussion #2489](https://github.com/gonka-ai/gonka/discussions/2489) every hour. 

# Post-Quantum Cryptography in Gonka

**Автор:** [@heitor-lassarote](https://github.com/heitor-lassarote) · **Категория:** :gear: Protocol Improvements · **Создано:** 2026-12-17 21:38 UTC · **Обновлено:** 2026-12-17 21:38 UTC

---

## 📝 Описание

## Why does Gonka need post-quantum cryptography?

On December 2, 2026, the USA's Office of the National Cyber Director, NSA, and CISA released [a joint statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities), which, to summarize, asks organizations to upgrade to post-quantum cryptography (PQC) sooner rather than later. The same day, Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle published [a joint statement](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) supporting this guidance. On December 5, Anthropic and OpenAI released [another joint statement](https://www.anthropic.com/news/joint-statement-cryptography) saying that their researchers found weaknesses in some of the cryptography that protects the internet, and reiterating the guidance.

We don't know how serious these findings are, since the statement doesn't name the algorithms, but we should take them seriously and protect Gonka against attacks on pre-quantum algorithms. Someday, quantum computers will become a reality, so Gonka must migrate anyway. This discussion is about how Gonka can prepare.

[Shor's algorithm](https://en.wikipedia.org/wiki/Shor%27s_algorithm), run on a large enough quantum computer, can recover a private key from its public key in elliptic-curve-based schemes. Every key Gonka uses is based on elliptic curves: secp256k1 accounts (which also sign devshard settlements), ed25519 validators, and BLS12-381 for the bridge group key.

Other blockchains are already planning post-quantum migrations. Cardano has [a proposed migration CIP](https://github.com/cardano-foundation/CIPs/pull/1371), and Ethereum has [EIP-8051](https://eips.ethereum.org/EIPS/eip-8051), a draft that adds ML-DSA signature verification.

NIST has standardized two post-quantum signature schemes, ML-DSA ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)) and SLH-DSA ([FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)), and also selected Falcon (FN-DSA). ML-DSA-65 is the first candidate to evaluate, since Cosmos SDK v0.55 and CometBFT v0.40 already ship it. In the [`upgrade-v0.2.18-sdk`](https://github.com/gonka-ai/gonka/tree/upgrade-v0.2.18-sdk) branch, there is ongoing work to move Gonka to SDK v0.55, which is a prerequisite. We also want to compare ML-DSA-65's impact on Gonka with Falcon and SLH-DSA, starting from a theoretical point of view.

## Current state

Mainnet enables no PQC schemes. The upcoming SDK v0.55 branch keeps ML-DSA off for consensus keys, but accepts ML-DSA-65 account keys. Although some types of keys may be safely moved to a PQC scheme, upgrading all code paths to support them poses a challenge, which we describe in this section.

Gonka has live Inter-Blockchain Communication (IBC) enabled with Kava and Injective. According to the [Cosmos docs](https://docs.cosmos.network/sdk/latest/keys/enable-ml-dsa-keys), ML-DSA consensus keys must not be enabled on chains that use IBC because existing IBC light clients and relayers may not be able to verify them, causing IBC to halt. Neither Kava nor Injective supports ML-DSA.

The `RotateConsPubKey` message, which lets a validator replace its consensus key, is disabled in Gonka's Cosmos SDK v0.55, and with all mainnet validators on ed25519, Gonka would need a way to move the validators to post-quantum (PQ) keys. With BFT, consensus is safe if more than ⅔ of the voting power is healthy, which means that consensus will count as PQ once more than ⅔ of voting power is signing using PQC.

The Ethereum bridge uses a BLS threshold key via a non-upgradeable Solidity smart contract on Ethereum. Gonka has paused the bridge since the [November exploit](https://www.cryptotimes.io/2026/11/19/gonkas-ethereum-bridge-reportedly-hit-in-1-05m-exploit-involving-wgnk-minting/). As mentioned, EIP-8051's ML-DSA proposal is a draft in Ethereum, but it might still be worth considering whether this pause window could be used to prepare the bridge for PQC, moving it to a new address due to its non-upgradeable nature.

Devshard settlements currently recover secp256k1 addresses from slot signatures. With a PQ scheme, settlements won't be able to recover an address from a signature, so each slot would also need to send its public key, or the chain would need to look it up.

## Post-quantum versus pre-quantum algorithms

NIST defines 5 levels (security categories) to measure how hard a PQ scheme is to break, shown in Table 1; the higher the level, the more secure the scheme is.

| Level | At least as hard to break as |
|------:|------------------------------|
|     1 | Finding an AES-128 key       |
|     2 | Finding a SHA-256 collision  |
|     3 | Finding an AES-192 key       |
|     4 | Finding a SHA-384 collision  |
|     5 | Finding an AES-256 key       |

**Table 1:** NIST's difficulty categories.

In Table 2, we relate each pre- and post-quantum scheme to its corresponding NIST level, key size in bytes, and signature size in bytes. Note how ML-DSA-65, supported by SDK v0.55, grows the public key size around 59–61 times in comparison to secp256k1 and ed25519, and around 51 times for the signature size. ML-DSA-44, Falcon schemes, and SLH-DSA schemes also significantly grow the public key and/or signature sizes.

| Scheme       | NIST level | Public key | Signature |
|--------------|-----------:|-----------:|----------:|
| ed25519      |       none |       32 B |      64 B |
| secp256k1    |       none |       33 B |   64–65 B |
| BLS12-381    |       none |       96 B |      48 B |
| ML-DSA-44    |          2 |    1,312 B |   2,420 B |
| ML-DSA-65    |          3 |    1,952 B |   3,309 B |
| Falcon-512   |          1 |      897 B |    ~666 B |
| Falcon-1024  |          5 |    1,793 B |  ~1,280 B |
| SLH-DSA-128s |          1 |       32 B |   7,856 B |
| SLH-DSA-128f |          1 |       32 B |  17,088 B |

**Table 2:** A comparison of pre- and post-quantum algorithms.

The pre-quantum schemes (ed25519, secp256k1, and BLS12-381) don't have a NIST level, as Shor's algorithm breaks them, so they don't reach even level 1. Against classical computers alone, ed25519, secp256k1, and BLS12-381 might be comparable to level 1. Note that Table 2 shows Gonka's BLS sizes. Ethereum's beacon chain puts keys in G1 and signatures in G2, and Gonka puts keys in G2 and signatures in G1, hence Gonka's sizes are the reverse of Ethereum's.

## Possible actions for Gonka

Given the sizes in Table 2, we believe that, before any work is done, a theoretical impact analysis, followed by measurements, should be performed to answer the following questions:

1. How do PQ signatures affect network throughput, measured as the maximum inferences per second recorded on chain?
   - A first look suggests throughput might be closer to 10% worse than 10 times worse for ML-DSA-65, but we haven't measured it. We also haven't measured larger keys in state.
2. How do ML-DSA, Falcon, and SLH-DSA compare, and which is the best choice for Gonka?
3. If recovering a private key is still slow and expensive, do only long-lived, high-value keys need PQ (like validators, hosts, bridge, governance, large accounts), or does every key, including small user accounts, need it?
   - If it becomes cheap, then every key will need it.
4. The move to Cosmos SDK v0.55 enables ML-DSA account keys by default. Should Gonka keep them enabled?
   - The IBC warning only covers consensus keys, so plain accounts can move first.
   - Host accounts can't move yet because BLS key generation requires secp256k1 account keys.
5. What to do about PQ slot signatures? Possibly send each slot's public key, or look it up on chain?
6. What would the design for the Ethereum bridge look like, with EIP-8051 or a Solidity verifier?
7. What to do about consensus keys?
   - Gonka needs to wait for PQ support in IBC, in relayers such as Hermes, and on the chains (Kava, Injective) that Gonka connects to.

Questions 1 to 3 should be answered first, as the rest depends on their results.

## Open questions

We'd like the community's input on the following questions:

1. Should Gonka plan for key recovery staying expensive, or becoming cheap? And by when?
2. What is the smallest NIST level accepted by Gonka for a PQ scheme?
3. Keep IBC with Kava and Injective, or accept losing it when consensus moves?
4. Does Gonka want hybrid signatures (classical plus PQ) during the move?

## Who we are

We are [Serokell](https://serokell.io), a software engineering company founded in 2015 that works on Haskell, compilers, and blockchains. We developed the core of [Cardano SL](https://serokell.io/project-cardanosl), the first Cardano node, and the backend of its Daedalus wallet, and maintained it on mainnet. For Tezos, we built the [Morley, Lorentz, and Indigo](https://serokell.io/project-lorentz-indigo) toolchain, and a language server, debugger, and web IDE for [LIGO](https://serokell.io/project-ligo). We also maintained Kiln and built Tandoor, [tools for running Tezos bakers](https://serokell.io/project-kiln-and-tandoor).

In early 2026 we worked with the Gonka team on scalability. [Our report](https://serokell.notion.site/30a6c9c166b380aa8e13f0d2c1a4166b) includes a benchmark showing that, before devshards, the chain handled up to 180 inference requests per second, with block application time as the bottleneck. The impact analysis proposed here would extend that benchmark to post-quantum signatures. We then worked on devshards: [security analyses of subnets](https://serokell.notion.site/31b6c9c166b380d8b30ed73dfe28c0b2) and [their rewards](https://serokell.notion.site/32c6c9c166b380bfb2b9dc0b7e32ad32), the [applicability of aggregated BLS signatures](https://serokell.notion.site/31a6c9c166b380b49068d5574277dfd8), [deterministic warm keys](https://serokell.notion.site/32f6c9c166b380e4a63cf8f5292128d6), and PRs such as [#894](https://github.com/gonka-ai/gonka/pull/894), [#963](https://github.com/gonka-ai/gonka/pull/963), and [#965](https://github.com/gonka-ai/gonka/pull/965).

## Conclusion

LLMs are helping humanity advance many sciences, including cryptanalysis, and we must also advance Gonka for a post-quantum cryptography world. The Gonka core maintainers, hosts, and the community must decide how Gonka will move forward, and so we wish to collect feedback in this discussion. As a first step, answering the open questions would unblock further discussions in this direction.

We at Serokell plan to perform the impact analysis and post the results as comments in this thread. If you'd like to reach us, please ping `heitor-lassarote` in this thread or `herrkuchen` in the `#improvement-proposals` channel on Gonka's Discord server.
