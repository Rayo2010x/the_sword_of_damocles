# The Sword of Damocles

> **A Strategic Assessment of Bitcoin's Quantum Fragility Facing the Age of Cryptographically Relevant Quantum Computers (CRQC) and the BIP-360/361 Migration Path.**

## Table of Contents
- [The Cryptographic Lifecycle: From Entropy to Address](#the-cryptographic-lifecycle-from-entropy-to-address)
- [The Quantum Threat: A Temporal and Technical Assessment](#the-quantum-threat-a-temporal-and-technical-assessment)
- [Anatomy of Bitcoin Outputs: A Vulnerability Matrix](#anatomy-of-bitcoin-outputs-a-vulnerability-matrix)
- [Analyzing Permanent vs. Short-Term Exposure](#analyzing-permanent-vs-short-term-exposure)
- [Systemic Risk: The 34% Exposure Threshold](#systemic-risk-the-34-exposure-threshold)
- [BIP-360: The Pay-to-Merkle-Root (P2MR) Protocol](#bip-360-the-pay-to-merkle-root-p2mr-protocol)
- [BIP-361: The Migration and Sunset Framework](#bip-361-the-migration-and-sunset-framework)
- [Bitcoin's Trilemma Under Post-Quantum Migration](#bitcoins-trilemma-under-post-quantum-migration)
- [Conclusion: The Strategic Path Forward](#conclusion-the-strategic-path-forward)

---

## The Cryptographic Lifecycle: From Entropy to Address

The security of the Bitcoin network relies on a multi-stage deterministic process that converts raw entropy into a Bitcoin address. This process begins with a seed, typically generated from a high-entropy source to ensure statistical uniqueness. Industry standards recommend using 12, 24, or more randomly selected words to create a mnemonic seed. 

> [!WARNING]
> Although some users may be tempted to derive keys from personalized phrases (brainwallets), this approach is strongly discouraged, as it significantly reduces the search space and makes the keys vulnerable to attack.

This seed is processed through the SHA-256 (Secure Hash Algorithm 256-bit) function to generate a 256-bit Private Key. Classically, the relationship between the Private Key and its corresponding Public Key is governed by the Elliptic Curve Digital Signature Algorithm (ECDSA) and the Schnorr Algorithm (introduced via the Taproot upgrade).

These two algorithms are currently among the most secure available, guaranteeing that the transformation from a Private Key to a Public Key is strictly one-way. However, the advent of **Cryptographically Relevant Quantum Computers (CRQC)** could compromise this asymmetric relationship in just a few years.

Initially, Satoshi Nakamoto used the Public Key directly as the address for Bitcoin payments in a process called P2PK (Pay-to-Public-Key). We will return to this later, as it now plays a crucial role in the decisions that must be made to secure Bitcoin against the quantum threat.

Today, the final stage of address generation involves hashing the Public Key, alongside a Checksum algorithm and Encoding, to produce a standard Bitcoin address. This abstraction layer provides a critical defense: the actual Public Key remains obfuscated behind a cryptographic hash, provided the address is used solely to receive funds.

![The Cryptographic Lifecycle: From Entropy to Address](assets/Bitcoin%20Address.png)

## The Quantum Threat: A Temporal and Technical Assessment

The "Sword of Damocles" hanging over Bitcoin is the realization of CRQC hardware capable of executing Shor's algorithm at a scale sufficient to factorize the large numbers underpinning ECDSA and Schnorr signatures. While classical computers would require timeframes exceeding the age of the universe to derive a Private Key from a Public Key, a quantum computer using Shor's algorithm can solve this problem in a fraction of that time.

Current projections from government, defense, and financial institutions identify "Q-Day" (the moment quantum computers break existing encryption) as arriving as early as 2029. Google's recent research on the "Willow" chip and the development of the Microsoft "Majorana 1" chip have significantly tightened this window. 

> [!IMPORTANT]
> Resource estimates suggest that breaking 256-bit elliptic curve cryptography could require as few as 500,000 physical qubits in a fault-tolerant system—a 20-fold improvement over earlier estimates. We encourage readers to conduct independent research on these rapid advancements.

## Anatomy of Bitcoin Outputs: A Vulnerability Matrix

Throughout its evolution, Bitcoin has seen the development of eight distinct output types:

1. **Pay-to-Public-Key (P2PK) Uncomp**
2. **Pay-to-Public-Key-Hash (P2PKH) Uncomp**
3. **Pay-to-Public-Key-Hash (P2PKH) Comp**
4. **Pay-to-Script-Hash (P2SH)**
5. **Pay-to-Witness-Public-Key-Hash (P2WPKH)**
6. **Pay-to-Witness-Script-Hash (P2WSH)**
7. **Pay-to-Tap-Root (P2TR)**
8. **Pay-to-Merkle-Root (P2MR)** - *Proposed in BIP-360*

Each handles the exposure of the Public Key differently, dictating its specific risk profile in a post-quantum environment. Seven of these types are currently traceable on the blockchain using tools like Mempool.space or Blockchair, while the eighth is in active testing.

The following table provides a comprehensive technical breakdown of these output types, validating the data provided in the network's cryptographic audits.

| # | Output Type | Address Format | Algorithm | Vulnerable to CRQC? | Pubkey Exposure Event | Risk Horizon |
|---|-------------|----------------|-----------|---------------------|-----------------------|--------------|
| 1 | **P2PK** (Legacy Uncomp) | S/F (130 Char) | ECDSA | **Yes** | Known at all times | **Permanent** |
| 2 | **P2PKH** (Legacy Uncomp) | `1...` | ECDSA | **Yes** | On first spend | Short-Term* |
| 3 | **P2PKH** (Legacy Comp) | `1...` | ECDSA | **Yes** | On first spend | Short-Term* |
| 4 | **P2SH** (Legacy) | `3...` | ECDSA | **Yes** | On first spend | Short-Term* |
| 5 | **P2WPKH** (SegWit V0) | `bc1q...` (42 Char) | ECDSA | **Yes** | On first spend | Short-Term* |
| 6 | **P2WSH** (SegWit V0) | `bc1q...` (62 Char) | ECDSA | **Yes** | On first spend | Short-Term* |
| 7 | **P2TR** (SegWit V1) | `bc1p...` (62 Char) | Schnorr | **Yes** | Known at all times | **Permanent** |
| 8 | **P2MR** (SegWit V2) | `bc1z...` | ECDSA, Schnorr, or Dilithium | **Yes** (if using ECDSA/Schnorr) <br> **No** (if using PQC like Dilithium) | On first spend | Varies** |

*\* Short-term risk becomes permanent if any funds remain in that address after its first spend.*
*\*\* Permanent if P2PK/P2TR algorithms are somehow embedded. Short-Term if ECDSA/Schnorr are used. None if Post-Quantum Cryptography (PQC) is used.*

![Bitcoin Vulnerability Matrix](assets/vulnerability_matrix.png)

## Analyzing Permanent vs. Short-Term Exposure

Bitcoin's primary quantum risk is the unauthorized derivation of Private Keys from exposed Public Keys on the ledger. Audits reveal a critical regression in quantum security with the adoption of Pay-to-Taproot (P2TR). Unlike SegWit v0 (P2WPKH), which hashes the Public Key, P2TR encodes a 32-byte x-only Public Key directly into the address and output script. 

This means that the 1.1 million BTC held by Satoshi Nakamoto in P2PK addresses, alongside all funds in modern P2TR addresses (and any addresses with funds remaining after a first spend), share the same **Permanent risk profile**: a quantum attacker has unlimited time to derive the Private Key offline.

Conversely, hashed address types (P2PKH, P2SH, P2WPKH, P2WSH) only reveal the Public Key during transaction broadcast. In this **Short-Term exposure window**, an attacker must derive the key and broadcast a competing transaction with a higher fee within the roughly 10-minute block window. While significantly harder, research suggests that a mature CRQC could execute this "mempool attack" in under 9 minutes with a 41% success rate.

## Systemic Risk: The 34% Exposure Threshold

As of early 2026, the Bitcoin network faces a staggering concentration of risk. Approximately 1.7 million BTC remain in P2PK addresses, representing early mining rewards and founder holdings that are permanently exposed to quantum derivation. Beyond these legacy coins, address reuse and the growing adoption of Taproot have resulted in more than **34% of the circulating supply (approximately 6.9 million BTC)** having exposed Public Keys on the ledger.

> [!CAUTION]
> This exposure represents a market risk of hundreds of billions of dollars. The presence of such a massive "bounty" on the chain creates a perverse incentive for state actors and private entities to accelerate CRQC development. If these coins were compromised, subsequent liquidations would trigger a non-economic sell-off, likely collapsing the market value of the remaining "safe" supply.

## BIP-360: The Pay-to-Merkle-Root (P2MR) Protocol

The proposal known as BIP-360 (Pay-to-Merkle-Root) represents a conservative yet critical evolution of the Bitcoin output structure. P2MR is essentially a "hardened" version of Taproot designed to facilitate Post-Quantum Cryptography (PQC) algorithms.

### The Inevitability of Public Key Revelation

It is a common technical misconception that P2MR completely hides the public key forever. While P2MR hides the key while the output is **unspent** (protecting against long-range attacks), the spending process still requires the revelation of the script leaf.

The quantum risk of a P2MR output depends entirely on the signature algorithm used within that script leaf:
- **ECDSA/Schnorr Algorithms:** The public key is revealed in the witness stack during broadcast, generating a **Short-Term Risk** (mempool-speed attack vulnerability).
- **Post-Quantum Algorithms (Dilithium/ML-DSA):** The public key is revealed, but the exposure is **irrelevant**. Because the algorithm is quantum-resistant, revelation provides a CRQC with no mathematical path to private key derivation.

### Economic Impact and Network Scalability

The transition to post-quantum security is an economic challenge as much as a cryptographic one. Post-quantum signature schemes, such as Dilithium (ML-DSA) or SPHINCS+, produce signatures that are significantly larger than ECDSA.

| Algorithm | Signature Size (Bytes) | Impact on Block Capacity |
|-----------|------------------------|--------------------------|
| **ECDSA** | ~72 Bytes | Baseline |
| **Dilithium 2** | 2,420 Bytes | **~33x Reduction in TPS*** |
| **Dilithium 5** | 4,627 Bytes | **~64x Reduction in TPS*** |
| **SPHINCS+** | 8,000 - 40,000 Bytes | **~100x+ Reduction in TPS*** |

*\* TPS: Transactions Per Second*

If the network mandates Dilithium without structural changes, a single block could fit as few as 20-50 transactions unless the block size is drastically increased. This scenario threatens a "Block Size War 2.0," forcing the community to choose between extreme decentralization (small blocks) and practical utility (large blocks to accommodate PQC signatures).

## BIP-361: The Migration and Sunset Framework

While BIP-360 provides the destination, BIP-361 (Post-Quantum Migration and Legacy Signature Sunset) provides the enforcement mechanism. This proposal outlines a phased timeline to move the entire Bitcoin network away from ECDSA and Schnorr signatures.

### The Three-Phase Transition

The framework is designed to create private incentives for users to upgrade their security before the quantum threat materializes.

1. **Phase A (The Inflow Restriction):** Expected approximately three years post-activation, the network will prohibit the creation of new outputs using legacy (vulnerable) address types. Users can move funds *out* of legacy addresses but cannot send funds *to* them.
2. **Phase B (The Global Freeze):** Beginning roughly five years after activation, legacy signatures (ECDSA and Schnorr) will be invalidated at the consensus level. Any funds remaining in legacy addresses become effectively frozen and unspendable under current network rules.
3. **Phase C (The Rescue Mechanism):** Still in the research stage, this phase proposes a way for holders of frozen funds to prove ownership using Zero-Knowledge Proofs (ZKP) tied to their BIP-39 seed phrases, allowing the recovery of funds without ever exposing the Private Key to the network.

![BIP-361 Migration Timeline](assets/bip361_timeline.png)

### The Governance Crisis: Immutability vs. Survival

BIP-361 is highly controversial because it challenges Bitcoin's principle of absolute ownership. Critics argue that a "freeze" is functionally equivalent to confiscation and sets a dangerous precedent for future intervention. Proponents argue that the alternative—allowing quantum attackers to drain 34% of the supply—is a far greater violation of network integrity.

Furthermore, the "Phase C" rescue mechanism has a fatal limitation: it only works for wallets generated after the 2013 Hierarchical Deterministic (HD) standards. Approximately 1.7 million BTC from the "Satoshi era" (2009-2012) do not use seed phrases and cannot be recovered via ZKPs. Implementation of BIP-361 would result in the permanent lockdown of Satoshi's fortune, effectively burning roughly 8% of the total supply.

## Bitcoin's Trilemma Under Post-Quantum Migration

The introduction of post-quantum cryptography through frameworks like BIP-360/361 has profound implications for Bitcoin's fundamental trilemma: **Security, Decentralization, and Scalability**.

From a **Security** standpoint, the shift represents a dramatic improvement. Post-quantum schemes (Dilithium, SPHINCS+) are resistant to adversaries equipped with CRQCs, effectively neutralizing the existential threat of Shor's algorithm.

However, this gain in security comes at a significant cost to **Decentralization**. Substantially larger signature sizes and increased computational requirements place heavier demands on storage, bandwidth, and validation resources. Running a fully validating node could become prohibitively expensive for average participants, concentrating network power in the hands of well-capitalized actors.

Finally, **Scalability** faces severe constraints at the base layer. Given the impracticality of dramatically increasing block sizes without further compromising decentralization, transaction throughput on Layer 1 would plummet. This accelerates Bitcoin's architectural shift toward a layered ecosystem, where solutions like the Lightning Network (Layer 2) become essential for transactional utility.

![Bitcoin Quantum Trilemma](assets/quantum_trilemma.png)

## Conclusion: The Strategic Path Forward

The "Sword of Damocles" is not emotional hyperbole; it is a measurable cryptographic deadline. The potential emergence of CRQCs by 2029 requires the Bitcoin network to initiate its transition immediately.

The implementation of BIP-360 represents the "scaffold" upon which Bitcoin's future resilience will be built. It is a conservative, non-disruptive first step that allows users to opt-in to a higher security tier. However, the ultimate survival of the network depends on the collective governance decision regarding BIP-361. The community must decide if the preservation of immutability for dormant coins (including Satoshi's) is worth the risk of a total system failure.

The technical data is clear: 34% of the circulating supply is at risk, and the 1.7 million BTC in P2PK addresses are the primary targets. Whether Bitcoin adapts or falls to the "Sword" depends on its ability to execute an orderly migration while maintaining its core principles. **By carefully navigating the trade-offs of the scalability-decentralization-security trilemma, the network can neutralize the quantum threat without sacrificing the decentralized architecture that gives Bitcoin its value.** The deployment of BIP-360 on testnets proves the technology is ready; the only remaining variable is the social consensus of the network.
