# Blockchain Security Incidents — Comprehensive Timeline

> Scope: real-world incidents with explicit mechanisms. Entries without confirmed mechanisms are intentionally omitted.

## 2026

### 2026-08-05 — ZEUS (Lightning Network Wallet)
- **Loss**: $0 (no customer funds lost)
- **Method**: Infrastructure Compromise
- **Mechanism**: ZEUS, a Bitcoin Lightning Network wallet and LSP provider, suffered a cybersecurity incident. Attack was mitigated; services taken offline for audit. No evidence of Lightning node software vulnerability.
- **Vector mapping**: B15 (Key/Infrastructure Compromise) — opsec only, no smart contract vulnerability
- **Source**: https://x.com/ZeusLN/status/2085113369367871605

### 2026-07-28 — LULA Token (BSC)
- **Loss**: ~$578,100
- **Method**: Flash Loan + Privileged Function Exploit
- **Mechanism**: Attacker pre-deployed helper contracts 12 days before exploit to accumulate referral/team reward eligibility. On attack day, flash-borrowed ~$237M to swap out LULA in PancakeSwap V2 pool, maximizing deflation. Then called `claimReward()` → `recycle()`, a privileged token-management function that operated on spot DEX reserves without TWAP or oracle-independent sanity bound. Deflation amplified payout. Funds laundered through Railgun.
- **Vector mapping**: A2 (Flash Loan + Price Manipulation) + A10 (Logic Bug — privileged payout function reads spot DEX without manipulation-resistant oracle)
- **Key lesson**: Any protocol whose reward/referral/recycle function reads spot DEX reserves without a manipulation-resistant price source is vulnerable, even if the function itself is access-controlled. Pre-positioned reward accumulation combined with flash-loan deflation is a composite attack vector.
- **Source**: https://x.com/CertiKAlert/status/2082309959484911845

- **2026-08-03 — RISEx (Ethereum — RWA strategy misconfiguration enabled unauthorized USDC withdrawal)** — On August 3, 2026, an unauthorized withdrawal of **673,011.56 USDC** occurred from the RWA strategy linked to RISEx's XLP vault due to a misconfiguration present since its July 13 deployment. The team detected it within minutes, patched it by 08:09 UTC, and fully compensated XLP depositors using July fees.
**Root cause**: deployment-time misconfiguration in the RWA strategy that silently persisted until exploited.
**Vector mapping**: **A10 Logic Bug** reinforcement — deployment configuration surface must be covered by post-deployment invariant assertions, not just unit-tested logic.
**Sources**: https://hacked.slowmist.io/ | https://x.com/risextrade/status/2084350396609520105

- **2026-08-02 — LOOPSDAO / LpdFi (BSC — flash loan price manipulation across settlement boundary)** — The attacker used a flash loan to manipulate the spot price of the thin PancakeSwap LPD/USDC pair (no TWAP or deviation guard), opened a massively inflated interest-bearing position with minimal LPD, and claimed interest right across the daily settlement boundary. This triggered the protocol to burn its own Cake-LP and pay out the inflated amount, draining approximately **$690,000**.
**Root cause**: thin-pair spot price used without TWAP; daily settlement boundary accepted same-block manipulated positions.
**Vector mapping**: **A2 Flash Loan + Price Manipulation** + **A10 Logic Bug** reinforcement — cross-settlement-boundary claim amplification.
**Sources**: https://hacked.slowmist.io/ | https://x.com/DefimonAlerts/status/2084157533204197380

- **2026-08-02 — MOKE (BNB Chain — unprotected public claim function)** — The attacker abused an unprotected public `claim()` function in `MokeToken.releaseContract()` (no eligibility check on the caller), repeatedly draining ~166 million MOKE from the protocol's internal reserve pool, then used flash loans, Venus leverage, LP removal, and dividend distribution to convert into ~1,546 BNB, resulting in a loss of approximately **$907,700**.
**Root cause**: public function that released value from an internal reserve without verifying caller eligibility per-call.
**Vector mapping**: **A4 Access Control** reinforcement.
**Sources**: https://hacked.slowmist.io/ | https://x.com/TenArmorAlert/status/2084102947500368164

- **2026-07-30 — Coldcard (Bitcoin — firmware entropy bug in hardware wallet seed generation)** — Coldcard hardware wallets (by Coinkite) suffered from a firmware bug (since March 2021 on certain versions) that generated seeds with insufficient entropy (~40 bits on Mk3, ~72 bits on newer models vs. the intended 128 bits). Attackers offline brute-forced predictable private keys and drained numerous single-signature Bitcoin addresses across multiple waves, with cumulative losses exceeding **$100 million** and the incident ongoing.
**Root cause**: insufficient entropy in hardware RNG during seed generation.
**Vector mapping**: **B19 Memory/Log Leak** (hardware entropy failure class) — not a smart contract exploit.
**Sources**: https://hacked.slowmist.io/ | https://x.com/glxyresearch/status/2084411904924045370

- **2026-07-30 — Set Protocol / Index Coop ExchangeIssuance (Ethereum — insufficient state locking in pre-issue hook)** — The DeFi protocol Set Protocol was exploited due to insufficient state locking in the smart contract. The attacker used a malicious manager pre-issue hook to artificially inflate asset valuations (e.g., `positionMultiplier`), causing the contract to transfer excess assets based on falsified data, resulting in a loss of approximately **$9,600**.
**Root cause**: reentrancy via a pre-issue callback hook that could mutate intermediate state during multi-step issuance.
**Vector mapping**: **A1 Reentrancy** + **A10 Logic Bug** reinforcement — CEI is not enough when the hook itself is the attack vector.
**Sources**: https://hacked.slowmist.io/ | https://x.com/SlowMist_Team/status/2082767887245410320

- **2026-07-30 — Swan Treasury (BNB Chain — hardcoded off-chain signer key leakage)** — The decentralized asset management protocol Swan Treasury on BNB Chain was exploited due to the leakage of an off-chain signer's private key hardcoded in the ZhaiquanBuy contract. The attacker forged valid signatures and used PancakeSwap flash loans to purchase approximately 687,000 STY tokens at around a 100x discount, then dumped them, making a profit of approximately **$625,000**.
**Root cause**: hardcoded signer private key in deployed contract source code.
**Vector mapping**: **B15 Key Compromise** reinforcement — hardcoded keys in contract bytecode cannot be rotated without migration.
**Sources**: https://hacked.slowmist.io/ | https://x.com/DefimonAlerts/status/2083039796784410802

- **2026-07-26 — ChainConnect (Multi-chain — unauthorized bridge access)** — ChainConnect's EVM integration was compromised through unauthorized access. Approximately **$650,000** in tokens was drained from the bridge contracts across Ethereum, BNB Chain, Avalanche C-Chain and Polygon in 23 transactions; bridge operations were paused immediately.
**Root cause**: unauthorized access to bridge operator infrastructure enabling multi-chain drain.
**Vector mapping**: **B15 Key Compromise** + **A4 Access Control** reinforcement.
**Sources**: https://hacked.slowmist.io/ | https://x.com/VenomFoundation/status/2082101022928040063

- **2026-07-28 — Crypto DAO / Pro token (BNB Chain — unprotected vault/executor function let anyone drain USDT)** — SlowMist's incident feed and follow-up reporting say the attacker called a publicly reachable vault execution path (`exec()` / equivalent asset-moving helper) with no effective access-control guard and drained about **$8.2M** in USDT. Flash liquidity only amplified the extraction size.
**Root cause**: a privileged asset-moving vault/helper entrypoint was left permissionless on-chain. The protocol relied on workflow assumptions ("only internal strategy/router code should call this") instead of enforcing caller authorization at the contract boundary.
**Vector mapping**: **A4 Access Control** reinforcement — same helper/vault-entrypoint class already seen in YieldCore and similar incidents. No new named vector is required.
**Sources**: https://hacked.slowmist.io/ | https://www.cryptotimes.io/2026/07/29/crypto-dao-drained-for-8-2m-on-bnb-chain-via-access-control-bug/

- **2026-07-26 — WEMIX / WEMIX$ (Ethereum/BNB Chain — owner key compromise enabled unbacked stablecoin mint)** — SlowMist reports the owner privileges of a WEMIX$-related smart contract were compromised, allowing the attacker to illegally mint approximately **5.23 million WEMIX$** stablecoins (worth about **$6.25 million**), which were swapped into WEMIX and USDC.e before being bridged out. The team suspended bridges and related services.
**Root cause**: a single privileged owner key controlled the mint authority for the stablecoin contract without hardware isolation, threshold signatures, or operational delay.
**Vector mapping**: **B15 Key Compromise** reinforcement — same class as Echo Protocol (key → mint authority → unbacked mint → swap/bridge). No new named vector required.
**Sources**: https://hacked.slowmist.io/ | https://x.com/coinbureau/status/2081559245653483870

- **2026-07-26 — Garden Finance (multi-chain HTLC swap — off-chain solver database compromise enabled fraudulent fund releases)** — Blockaid detected an ongoing exploit targeting Garden Finance's HTLC contracts, draining about **$450K** in USDT across Ethereum, Base, Arbitrum, and BNB Chain. The project stated that an independent solver's off-chain database was compromised and fraudulent records were inserted, causing improper fund releases. The protocol and smart contracts themselves were not compromised.
**Root cause**: the HTLC swap execution trusted off-chain solver state without independent on-chain verification. Compromising the solver's database allowed injecting fraudulent swap-fulfillment records that the on-chain contracts accepted as legitimate.
**Vector mapping**: **B17 Checkpoint Poisoning + B28 Supply Chain** reinforcement — off-chain operator infrastructure compromise translated directly into on-chain fund release authority. No new named vector required.
**Sources**: https://hacked.slowmist.io/ | https://x.com/blockaid_/status/2081409252489298100

- **2026-07-25 — Projekt / GREEN-GOLD reward vault (Ethereum — reward accounting trusted pair-balance deltas instead of authenticated spend)** — SlowMist reports the Projekt reward vault was exploited after the attacker flash-loaned about **14K WETH** into multiple Uniswap V2 memecoin pairs and used `skim()` to create fake reward-eligible purchase records. The permissionless `trackPurchase` path sized rewards from token-balance deltas without verifying that real ETH consideration had actually been spent, and the attacker later drained about **301.7 ETH (~$560K)** via `massWithdraw`.
**Root cause**: reward entitlement was derived from observable inventory movement rather than from authenticated settlement inputs. AMM pair-balance changes therefore became a spend-surrogate the attacker could synthesize out of band.
**Vector mapping**: **A10 Logic Bug** reinforcement — same broad class as NovaBox/Chi/Lien, but sharpened around **phantom reward entitlement from synthetic purchase accounting**. No new named vector required.
**Sources**: https://hacked.slowmist.io/?c=ETH | https://hacked.slowmist.io/

- **2026-07-24 — Lien Finance (Ethereum — missing multiset integrity checks in bond exchange enabled unbacked minting)** — SlowMist reports the attacker abused a validation flaw in the `exchangeEquivalentBonds` function of the `BondMakerCollateralizedEth` contract (missing multiset integrity checks), minting unbacked bond tokens and draining approximately **$542K USDC** via OTC pools.
**Root cause**: the bond exchange function accepted a multiset of bond identifiers where a set was required, allowing duplicate entries to inflate the exchange output without corresponding collateral.
**Vector mapping**: **A10 Logic Bug** reinforcement — same class as ApeBond batch-migration duplicate inflation. The reusable lesson is that any batch/exchange function accepting value-bearing identifiers must enforce uniqueness or hard-fail on duplicates before value aggregation.
**Sources**: https://hacked.slowmist.io/ | https://x.com/SlowMist_Team/status/2080555677811171459

- **2026-07-24 — Triple-A (multi-chain hot wallet compromise)** — Singapore-based stablecoin payments firm Triple-A suffered unauthorized access to its hot wallets across multiple chains, with attackers draining approximately **$9.7M–$11.8M** in company-owned digital assets. Client funds in separate trust accounts remained unaffected.
**Root cause**: hot wallet key exposure (exact vector not publicly detailed).
**Vector mapping**: **B15 Key Compromise** reinforcement. No new named vector.
**Sources**: https://hacked.slowmist.io/ | https://x.com/TripleAHQ/status/2081622020932948328

- **2026-07-23 — Verus Ethereum Bridge (second exploit of unpatched bridge import path)** — The Verus Ethereum Bridge was exploited again through the same import path that was vulnerable in May 2026. The attacker triggered unbacked payouts on the Ethereum side, draining approximately **$7.54 million** in assets (ETH, tBTC, USDC, etc.). The project had not issued a detailed post-incident report for either incident.
**Root cause**: the initial May 2026 exploit fix was not applied comprehensively. The same import-to-payout trust path remained exploitable, enabling a second drain through an already-known vulnerability.
**Vector mapping**: **META-63 Invariant-to-Operations Promotion Gap** reinforcement — a documented vulnerability fix that is not durably encoded, verified, and monitored across the deployment can be re-exploited. No new named vector.
**Sources**: https://hacked.slowmist.io/ | https://x.com/blockaid_/status/2080143099561496896

- **2026-07-23 — Solido Cash (Supra lending/stablecoin — stale-feed fallback misassignment let cheap collateral mint near-par debt)** — Solido Money's incident report says two exploit waves on July 23 abused the same oracle-pricing defect. SOLID collateral's canonical feed went stale, and fallback logic then priced SOLID off a different token quote near **$1** instead of its real market price. The attacker bought cheap SOLID, deposited it, minted about **809,052 CASH**, and sold the new debt token for roughly **293.7M SUPRA**, with the first wave executed atomically and the second repeated manually across five wallets.
**Root cause**: the failure was not merely `stale data accepted`. The exception path substituted the wrong semantic price object when the canonical feed died, silently promoting a fallback quote into collateral truth without sufficiently tight risk limits or asset/feed disambiguation.
**Vector mapping**: **A3 Oracle Manipulation** reinforcement — stale-feed fallback / oracle-misassignment sub-pattern. No new named vector is required.
**Sources**: https://app.solido.money/reports/solido-cash-incident-july-2026.pdf | https://ambcrypto.com/solido-traces-84-of-exploit-proceeds-to-exchange-infrastructure-in-forensic-report/ | https://www.coingabbar.com/en/crypto-currency-news/solido-cash-exploit-foundation-funds-report-2026 | https://hacked.slowmist.io/

- **2026-07-22 — AFX Trade (Arbitrum bridge — five compromised validator keys cleared two-thirds quorum, draining $24.15M)** — rekt.news and Blockaid reporting confirm the attacker used compromised validator hot keys to meet the bridge's two-thirds signature threshold, authorizing a single **$24.15M USDC** withdrawal. The funds were bridged to Ethereum and swapped for ETH. QuillAudits confirmed the same validator set added at deployment signed off on the withdrawal, pointing to off-chain signing system compromise rather than contract vulnerability. The Zellic audit had documented zero test coverage with acknowledgments left unfixed.
**Root cause**: the bridge's security model required validators to never be compromised, but the off-chain signing infrastructure was not hardened to the same standard as the on-chain threshold logic. A 200-second dispute window provided no effective challenge.
**Vector mapping**: **B15 Key Compromise** reinforcement — validator quorum threshold met through key compromise (same class as Ronin/Harmony but with a bridge validator set). No new named vector.
**Sources**: https://rekt.news/afx-trade-rekt | https://x.com/blockaid_/status/2080080240265621680 | https://x.com/QuillAudits_AI/status/2080230218648940888

- **2026-07-22 — Balance Coin / 42DAO (BNB Chain Maker-style stablecoin — unbounded oracle write immediately became liquidation authority)** — SlowMist's transaction-backed analysis says an abnormally low BTCB Median Oracle value was accepted through `Spotter.poke` without a deviation bound, maximum-drawdown limit, or minimum-price floor. `Dog.bark` then consumed that value without an OSM-style delay or secondary-oracle verification and liquidated multiple BTCB vaults in the same transaction, producing about **$912K** in losses and a roughly **99% BLC depeg**.
**Root cause**: the protocol collapsed oracle admission and liquidation execution into one attacker-timed transaction. The public evidence does not yet establish how the upstream Median Oracle value was created, so the verified failure is the downstream absence of sanity bounds, independent confirmation, and a delay/challenge window.
**Vector mapping**: **A3 Oracle Manipulation** reinforcement (unbounded oracle-consumer / same-transaction liquidation sub-pattern); no new named vector is required.
**Sources**: https://x.com/SlowMist_Team/status/2079759793192132810 | https://www.cryptotimes.io/2026/07/22/42daos-blc-stablecoin-depegs-to-near-zero-after-912k-oracle-exploit/

- **2026-07-21 — FlashTrade (Solana perps — unauthorized withdrawal from ephemeral instance)** — FlashTrade detected an unauthorized **$98,000** withdrawal from its ephemeral instance. The newly rolled-out withdrawal batching and monitoring system detected the incident quickly. Trading, deposits, and withdrawals were paused. The team covered the full amount; all user funds were safe. Root cause not yet publicly detailed.
**Vector mapping**: insufficient information for vector admission; excluded pending code-level disclosure.
**Sources**: https://hacked.slowmist.io/ | https://x.com/FlashTrade/status/2079727481574334544

- **2026-07-21 — Wanchain Cardano↔BNB bridge / NIGHT treasury (Cardano Plutus validator — non-injective signed-message encoding enabled field-boundary signature reuse)** — BlockSec's initial transaction and on-chain Plutus V2 bytecode analysis says `TreasuryCheck` constructed its signed message by folding `AppendByteString` over **14 variable-length redeemer fields** without delimiters or length prefixes. Different field tuples could therefore produce identical bytes and hashes. BlockSec traced one attack `uniqueId` to a legitimate BSC transaction authorizing about **3,110 NIGHT**; the same signature was reused on Cardano for a **203,001,692 NIGHT** withdrawal, roughly **65,000x** larger. Across four transactions, about **515.2M NIGHT** (roughly **$9M-$10M**) left the bridge treasury.
**Root cause**: the bridge signed an ambiguous byte string rather than a canonical typed authorization object. Signature validity therefore authenticated a hash, but not a unique chain/token/amount/recipient tuple.
**Vector mapping**: **A32 Cross-Chain Bridge Message Forgery** reinforcement, specifically the already-modeled Butter Bridge packed dynamic-field boundary-collision family; adjacent **A7 Signature Replay** relevance does not justify a duplicate vector.
**Sources**: https://x.com/Phalcon_xyz/status/2079451633847783655 | https://x.com/wanchain_org/status/2079444149066244340 | https://www.cryptotimes.io/2026/07/21/wanchain-cardano-bridge-exploited-hackers-stole-10m-in-night-tokens/

- **2026-07-19 — Allbridge Core (Solana stablecoin bridge pools — flash-loan pool-ratio manipulation repeated a previously remediated exploit class)** — SlowMist and transaction-backed reporting say the attacker borrowed about **$1.12M USDC** from Kamino, rapidly swapped through Allbridge Core's Solana USDC/USDT liquidity pools to force an extreme internal imbalance, withdrew at the synthetic rate, and bridged the proceeds to Ethereum. The total loss was reported at about **$1.65M**. Allbridge's own 2023 relaunch post had designated **one asset per chain** and **automatic shutdown on extreme imbalance** as the core controls after the prior BNB Chain attack.
**Root cause**: a manipulable same-transaction pool ratio remained settlement truth, while a previously documented cross-deployment invariant was not durably enforced or did not trip before atomic extraction.
**Vector mapping**: **A2 Flash Loan + Price Manipulation** and **A3 Oracle/Pool-Price Manipulation** reinforcement, with **META-63 Invariant-to-Operations Promotion Gap** relevance. No new named vector is required.
**Sources**: https://hacked.slowmist.io/ | https://www.theblock.co/post/408855/allbridge-core-exploit | https://allbridge.medium.com/allbridge-core-updates-following-the-relaunch-9f7716eeb5da

- **2026-07-16 — DeFiTuna Lending (Solana leveraged position — positive dust collateral rounded to zero, then empty-position sentinel bypassed solvency)** — CertiK's transaction- and source-backed analysis says attackers created a nearly empty TUNA/USDC pool, placed attacker-owned liquidity at extreme tick **208,640**, and opened a zero-collateral leveraged spot position that routed about **569,601 USDC** of borrowed funds through an embedded Jupiter path. The position received only **494 raw TUNA units**. At the reference price that was a positive value of about **0.9077417**, but `compute_total_and_debt()` used `to_num::<u64>()` and floored it to `0`. `is_healthy()` then evaluated `total == 0 || debt <= ...`, classifying the debt-bearing position as healthy and allowing the attacker to withdraw the USDC captured by the malicious liquidity positions.
**Root cause**: precision loss and sentinel semantics were composed across trust boundaries. A positive fixed-point collateral value was collapsed into the same integer representation used for an economically empty position, and the health predicate failed open without proving `debt == 0`.
**Vector mapping**: **A144 Positive Collateral Truncated to Zero → Empty-Position Solvency Fail-Open** (new), with adjacent **META-31 Precision/Rounding Epidemic** and **META-71 Terminal-State/Sentinel Admissibility Gap** relevance.
**Sources**: https://www.certik.com/blog/defituna-incident-analysis | https://raw.githubusercontent.com/DefiTuna/tuna-sdk/6a0e6b80b089e86cf4f59391ea7e10ee983c483e/rust-sdk/client/src/implementation/tuna_position.rs | https://hacked.slowmist.io/

- **2026-07-15 — BarnBridge (Ethereum deprecated governance — low-cost quorum changed a live controller and consumed residual user approvals)** — BlockSec's transaction-backed analysis says the abandoned governance system retained authority to replace `CompoundProvider.Controller`. After participation had collapsed, the attacker spent about **0.335 ETH**, locked **32,000 BOND**, obtained roughly **43%** of voting power, and passed the warmup/vote/queue sequence. The executed proposal installed an attacker proxy as controller; upgraded proxy logic called `_takeUnderlying()` against roughly **50 users' residual USDC allowances** and forwarded about **$776K** through `transferFees()`.
**Root cause**: protocol deprecation reduced participation and attack cost without retiring governance admin authority, downstream controller mutation, or standing spender approvals.
**Vector mapping**: **A92 Low-Cost Governance Attack + A119 Immutable Legacy Package / Shared-State Version-Gate Bypass + META-68 Decommission-Semantics / Legacy-Liveness Gap** reinforcement. This is a verified composition of existing primitives, not a new vector.
**Source**: https://blocksec.com/blog/web3-security-barnbridge-defituna-exploits

- **2026-07-15 — Ostium (Arbitrum synthetic perpetuals — authorized oracle signer and registered forwarder submitted future-dated prices)** — Galaxy's transaction-backed analysis attributes about **$23.75M USDC** of OLP-vault outflow to eight transactions routed through `Ostium: Trading` and `Ostium: Private PriceUpKeep`. The attacker controlled both an allowlisted oracle-signer key and a registered forwarder, submitted correctly signed **future-dated** price reports, and used atomic open/close loops to manufacture protocol-recognized trading profits without real market exposure.
**Root cause**: the verifier established signer identity but did not establish price accuracy or report-time admissibility, while the same adversary controlled the execution-forwarder role. Valid credentials therefore authenticated the wrong economic statement and immediately converted it into settlement authority.
**Vector mapping**: **A3 Oracle Manipulation + B15 Key Compromise** reinforcement, with adjacent **META-19 Off-Chain Privileged Computation** and **META-48 Onchain Correctness / Offchain Human Trust** relevance. No new named vector is required.
**Source**: https://www.galaxy.com/insights/research/ostium-left-an-opening-for-exploiters-and-24m-went-out-the-door | https://hacked.slowmist.io/

- **2026-07-13 — Chi Protocol / USC (Ethereum — discounted stablecoin burned at hardcoded $1 while the burn path omitted the mint path's peg check)** — Public transaction-backed analysis and SlowMist report that `ArbitrageV5.burn()` calculated `reserveAmountToRedeem = amount * USC_TARGET_PRICE / reservePrice`, fixing USC at its nominal `$1` target even when USC traded far below peg. The attacker flash-borrowed **5 WETH**, bought discounted USC in a thin Uniswap V2 pool, and burned it for full-value weETH/stETH/WETH reserves, netting about **4.66 WETH / $8.5K** and nearly draining the remaining reserve.
**Root cause**: economically symmetric mint and burn paths enforced asymmetric predicates. `mint()` checked that USC spot price was near `USC_TARGET_PRICE`; `burn()` assumed the target price without the same check, converting a market depeg into a reserve-drain primitive that a flash loan could amplify.
**Vector mapping**: **A2 Flash Loan + Price Manipulation** plus **A10 Logic Bug** reinforcement. C21 depeg is context, not the primary exploit primitive; no new named vector is required.
**Sources**: https://hacked.slowmist.io/?c=ETH | https://t.me/s/defimon_alerts | https://etherscan.io/tx/0x4a665f8eeada74552bd2dc466e5549731951f2f6180bbe865fa1d7b4be8ae96f | https://chi-protocol.gitbook.io/docs/overview/dual-stability-mechanism-minting-and-redeeming-usc

- **2026-07-13 — Lumi Finance / Sodium smart accounts (Arbitrum — attacker-selected ERC-1271 signer plus approval side effects during ERC-4337 validation)** — SlowMist and supporting public technical analyses report that Lumi Finance lost about **$270K** after a Sodium smart-account `validateUserOp` path passed an attacker-controlled address as the signer to `isValidSignatureNow`. When ECDSA recovery failed, the path did not fail closed; it called the attacker's ERC-1271 `isValidSignature`, accepted the returned magic value, and then executed ERC-20 `approve` operations during validation. A malicious Paymaster/spender used those allowances to batch-sweep tokens from multiple smart accounts.
**Root cause**: the smart-account validation path let attacker-controlled signer/verifier provenance define authorization truth and mixed validation with asset-authority mutation. A standard signature helper therefore validated an attacker-owned oracle, while pre-execution approval side effects made the forged validation immediately spendable.
**Vector mapping**: **A127 External Authorization Root Injection / Attacker-Chosen Signature Oracle** reinforcement. The incident adds a concrete ERC-4337 / ERC-1271 / Paymaster variant but does not require a new named vector.
**Sources**: https://hacked.slowmist.io/ | https://www.cryptotimes.io/2026/07/14/lumi-finance-drained-of-270k-on-arbitrum-via-smart-account-exploit/ | https://www.kucoin.com/news/flash/lumi-finance-on-arbitrum-suffers-270-000-attack-due-to-smart-contract-vulnerability

- **2026-07-11 — Bonzo Lend / Supra oracle path (Hedera lending — upstream oracle verifier accepted a zero-signature proof and wrote a forged collateral price on-chain)** — Bonzo Finance Labs' July 11, 2026 incident report says Wallet A submitted a manipulated **SAUCE/HBAR** price update that was inflated by roughly **12 orders of magnitude**, then borrowed about **$9.05M** after the forged price landed on-chain. The report says the failure was not inside Bonzo's lending math, but in the upstream **Supra** verifier, which accepted a **zeroed BLS signature** and zero/identity public-key context instead of rejecting them before the pairing check.
**Root cause**: the upstream oracle verifier authenticated the **wrong statement**. A mathematically true pairing result over zero/identity inputs was treated as proof of a valid committee signature, so attacker-chosen price data entered canonical on-chain oracle storage and downstream collateral logic consumed it as legitimate truth.
**Vector mapping**: **A3 Oracle Manipulation** reinforcement (upstream oracle verifier semantic-collapse / zero-signature-acceptance sub-pattern), with adjacent **META-70 Node-Audit / Edge-Semantics Gap** relevance because the failure lived at the **oracle-verifier → consumer-trust** edge.
**Source**: https://bonzo.finance/blog/bonzo-lend-incident-report-oracle-provider-exploit | https://cryptobriefing.com/bonzo-lend-9m-oracle-exploit-hedera/

- **2026-07-06 — BonkDAO (Solana — token-weighted governance quorum was cheaply bought, then auto-executed a treasury transfer)** — CoinDesk's July 7, 2026 report says the attacker spent about **$4.4M** buying BONK until they controlled just over the **1% quorum threshold**, then passed **`BIP #76`** with only **7 wallets** voting and about **2.9% turnout**. The proposal automatically transferred about **$20M** in BONK from the DAO treasury to the attacker's wallet.
**Root cause**: the treasury execution path was reachable by **temporary token-majority acquisition alone**. The governance system did not require any deeper signer ceremony, delayed execution review, or treasury-specific out-of-band authorization once quorum was met.
**Vector mapping**: **A92 Low-Cost Governance Attack with Rapid Quorum Exploitation** reinforcement (rapid-quorum Solana treasury-drain completion case).
**Source**: https://www.coindesk.com/markets/2026/07/07/bonk-faces-usd20-million-treasury-drain-after-attacker-spends-usd4-million-to-pass-malicious-proposal

- **2026-07-06 — Lazy Summer Protocol (Ethereum vaults — stale offboarding left an Ark in NAV, direct donation inflated share price, redemption drained liquid legs)** — rekt's July 10, 2026 write-up says the attacker flash-borrowed about **65.4M USDC**, deposited roughly **64.8M USDC** into the **LowerRisk USDC** vault, and then **donated stale Silo Varlamore shares** directly into an Ark that was still counted in vault NAV even though its deposit cap had been zeroed on **October 30, 2025**. No new shares were minted for that donation, but the vault still raised the reported share price from roughly **1.0665** to **1.1678** and paid redemption out of its genuinely liquid **Morpho / Spark / Sky** positions, letting the attacker exit with about **6.016M DAI**.
**Root cause**: the vault's NAV / share-price logic continued to price a **stale, effectively non-withdrawable offboarding component** near par, and it allowed direct asset donation into that component to revalue the whole vault without issuing offsetting shares. The redemption path then treated the inflated NAV as spendable truth and paid out from other users' liquid positions.
**Vector mapping**: **A40 ERC4626/Share-Price Donation Attack** reinforcement, with adjacent **META-68 Decommission-Semantics / Legacy-Liveness Gap** and **A10 Logic Bug** relevance.
**Source**: https://rekt.news/summer-finance-rekt | https://hacked.slowmist.io/en/

- **2026-07-02 — Altura (RWA / HyperEVM — claimed reserve-verification surface never actually bound off-chain gold custody to on-chain depositor truth)** — rekt's July 2, 2026 write-up says Altura routed large USDT flows through **Tron wallets and instant-exchange rails**, relied on a **"verifier" tied to the COO's own project**, and exposed an **Accountable dashboard that admitted it verified nothing** while depositors waited for redemptions by bank wire.
**Root cause**: the protocol's trust story treated **dashboard/verifier presence** as if it proved reserve backing, but the admitted evidence surface never hard-bound **who controlled the downstream settlement path**, **what reserve/custody state was being verified**, or **whether off-chain gold inventory and on-chain liability remained continuously matched**.
**Vector mapping**: **META-70 Node-Audit / Edge-Semantics Gap** reinforcement (dashboard/verifier surface exists ≠ reserve-backing semantics are owned), with adjacent **META-66 Assurance-Plane Failure Semantics Gap** relevance.
**Source**: https://rekt.news/digging-for-gold

- **2026-07-01 — Edel Finance (tokenized-equity lending — internal wrapped exchange-rate inflation manufactured phantom collateral while the external oracle stayed correct)** — CoinDesk's July 1, 2026 report says the attacker manipulated the internal **`wGOOGLx/GOOGLx`** conversion path so wrapped Google-stock collateral was valued at about **78x** its true level, then borrowed real assets and left roughly **$403K** in bad debt. Edel said **Chainlink** was still reporting the correct Google share price; the failure lived in the wrapper/exchange-rate layer the protocol multiplied that price through.
**Root cause**: the protocol trusted an **attacker-inflatable internal wrapper/index exchange rate** as part of collateral truth. Correct external market data therefore still multiplied into **phantom collateral** once the internal conversion layer diverged.
**Vector mapping**: **A68 Lending Pool aToken/Index Inflation Phantom Collateral Attack** reinforcement (internal wrapper/index variant), with adjacent **A93** and **A3** relevance.
**Source**: https://www.coindesk.com/tech/2026/07/01/tokenized-google-stock-inflated-7-700-in-rare-defi-lending-exploit

- **2026-06-30 — SecondFi (Cardano wallet — missing signing secret exposed per-address private keys during transaction flow)** — rekt's front-page incident summary says **a single missing secret in SecondFi's signing code made every on-chain transaction a private key disclosure**, while SlowMist's incident feed says the proprietary web wallet generation / signing path exposed **private keys at the address level**, leading to about **16 million ADA (~$2.4M)** drained from **374 wallets** across three attacks.
**Root cause**: the wallet's client-side signing / key-generation flow failed to preserve a required secret boundary, so ordinary transaction use leaked enough information to reconstruct or disclose the user's private key material.
**Vector mapping**: **B15 Key Compromise** reinforcement (signature-generation / client-side secret-disclosure sub-pattern).
**Source**: https://rekt.news/ | https://hacked.slowmist.io/en/

- **2026-06-25 — Polymarket (frontend infrastructure — malicious third-party dependency injected drainer logic into the live web surface)** — SlowMist's public incident summary says Polymarket suffered a **third-party supply chain attack** in which attackers injected a **malicious script** into the platform's frontend and drained about **$3.1M in PUSD** from **11 user wallets**.
**Root cause**: the attacker did not need to compromise on-chain contracts. Compromising a trusted third-party frontend dependency was enough to inherit Polymarket's canonical wallet-connection surface and deliver malicious transaction logic to users.
**Vector mapping**: **D28 Supply Chain** + adjacent **D26 Frontend XSS/Injection** reinforcement.
**Source**: https://hacked.slowmist.io/en/

- **2026-06-25 — Lixir Finance (Ethereum vault wrappers — broken EIP-2612 permit verification let a reusable dummy signature authorize arbitrary approvals)** — SlowMist's public incident summary says Lixir's `lv_*` vault-token wrappers accepted a **single dummy signature** because the EIP-2612 permit verification path was broken. The attacker reused that signature to grant approval over many holders' positions and drained underlying **WETH, USDC, USDT, and LIX** via `withdrawFrom` / `withdrawETHFrom`, causing about **$12.3K** in losses.
**Root cause**: the permit path failed to bind signature validity tightly enough to the actual approval semantics, so a nominally invalid or context-free signature became **replayable authority** across multiple holders.
**Vector mapping**: **A7 Signature Replay** reinforcement (permit-verification collapse / reusable dummy-signature sub-pattern).
**Source**: https://hacked.slowmist.io/en/

- **2026-06-23 — Royal.io legacy royalties contract (Polygon — zero-value ERC1155 transfers polluted pro-rata reward accounting and enabled over-withdrawal)** — SlowMist's public incident summary says a legacy `Royal1155LD` royalties contract was exploited after the attacker used a **flash loan** and about **100 zero-value ERC1155 transfers** to manipulate `beforeLdaTransfer` accounting, inflate royalty balances, and withdraw about **$263K USDC**.
**Root cause**: the reward / pro-rata accounting path treated **zero-value transfer side effects** as state-changing balance truth, letting the attacker distort entitlement calculations without paying real economic cost for the underlying transfer activity.
**Vector mapping**: **A10 Logic Bug** reinforcement (zero-value side-effect accounting / phantom entitlement sub-pattern).
**Source**: https://hacked.slowmist.io/en/

- **2026-06-10 — Secret Network / Axelar-connected modified CW20-ICS20 fork (Secret — counterfeit-chain IBC deposit packets minted unbacked bridge assets)** — rekt and SlowMist's public incident write-ups say a modified Secret-side bridge contract had removed the equivalent of **source-channel provenance validation** and **channel-balance reduction / conservation tracking**. The attacker created a counterfeit Cosmos chain, opened a fresh permissionless IBC channel to the Secret-side contract, sent forged deposit packets carrying approved denoms, minted roughly **$4.67M** in unbacked saTokens, then redeemed them through the legitimate Axelar-connected escrow for real assets.
**Root cause**: the bridge authenticated **allowlisted token denominations**, but did not authenticate **the exact source chain/channel/path** or enforce **per-channel conserved value** before minting bridge representations.
**Vector mapping**: **A32 Cross-Chain Bridge Message Forgery** reinforcement (fake-chain packet provenance / channel-balance binding sub-pattern).
**Source**: https://rekt.news/secret-network-rekt | https://hacked.slowmist.io/en/

- **2026-06-24 — Yield Yak (`vote.yieldyak.com`) (Web3 frontend infrastructure — malicious drainer code served from governance/voting subdomain)** — SlowMist's public incident summary says `vote.yieldyak.com` was injected with **Eleven Drainer** malicious code, exposing users to wallet-draining transactions through a trusted subdomain. **Root cause**: the protocol's **brand-trusted voting/governance host** inherited enough wallet trust to become a live signing surface once compromised. This confirms that not only primary dApp hosts but also **vote/docs/campaign/download subdomains** must be treated as production wallet surfaces. **Vector mapping**: **D26 Frontend XSS/Injection** reinforcement (brand-trusted subdomain / governance-host compromise sub-pattern). **Source**: https://hacked.slowmist.io/en/

- **2026-06-21 — Gitcoin (`files.gitcoin.co`) (Web3 frontend infrastructure — malicious drainer code served from trusted subdomain)** — rekt's current incident feed says Blockaid detected a front-end attack on Gitcoin's `files.gitcoin.co` subdomain and found malicious **"Eleven drainer"** code on the compromised site. Users were warned not to interact with the affected host while remediation was underway.
  **Root cause**: a **brand-trusted subdomain** was enough to inherit wallet trust and serve drain logic. The attacker did not need an on-chain bug or even the primary dApp hostname; compromising a trusted web origin under the protocol's namespace was sufficient to create a canonical-looking signing surface.
  **Vector mapping**: **D26 Frontend XSS/Injection** reinforcement (trusted subdomain / static-asset host compromise sub-pattern).
  **Source**: https://rekt.news/

- **2026-06-21 — Taiko Bridge (Ethereum L2 bridge — forged SGX proof admitted malicious prover that submitted fake bridge messages)** — SlowMist's public incident summary says attackers **forged SGX proofs** to register a malicious prover inside Taiko's chain-state verification mechanism, then used that admitted prover to submit **fake bridge messages** and drain roughly **$1.7M** from the ERC20 Vault. **Root cause**: remote-attestation / prover-registration was part of the bridge's effective message-authentication root, and once that enrollment layer was forged, downstream message verification inherited attacker-controlled truth. **Vector mapping**: **A32 Cross-Chain Bridge Message Forgery** reinforcement (attestation-gated prover admission / verification-root enrollment sub-pattern). **Source**: https://hacked.slowmist.io/en/ | https://x.com/taikoxyz/status/2068858818352865626
- **2026-06-20 — MEV Bot / JaredFromSubway.eth (Ethereum — fake wrapper/pool discovery steered automated approval generation into attacker-controlled spenders)** — SlowMist's public incident summary says attackers deployed **fake token wrappers and liquidity pools** to trick the bot's automated MEV execution system into granting **token approvals to attacker-controlled contracts**, then used the resulting unrevoked approvals to pull out roughly **$7.5M** in **WETH, USDC, and USDT** via `transferFrom()`.
  **Root cause**: the approval lane authenticated that the bot *should approve something*, but did not cryptographically bind **which spender / wrapper / pool identity** the approval was being granted to. Adversarial discovery data therefore nominated attacker-controlled approval targets, turning automation into authority confusion.
  **Vector mapping**: **A4 Access Control** reinforcement (automated approval-generation / spender-identity binding sub-pattern).
  **Source**: https://hacked.slowmist.io/en/

- **2026-06-20 — LABUBU / OLPC pool (BSC — delayed config poison burned pool-held balances to dead address and desynchronized reserves)** — SlowMist's public incident summary says the OLPC owner had changed `decimalsValue` to an extreme value **46 days earlier**, later renounced ownership, and a small transfer then triggered `_update()` to burn massive **OLPC and LABUBU balances from the pool to the dead address**. The pair's cached reserves stayed stale long enough for the attacker to drain about **$1.1M** worth of LABUBU and unwind into **~1.115M USDT**.
  **Root cause**: the token contract could mutate **pair-held balances out-of-band** and serialize that damage into exploitable pricing before the AMM truth was re-bound. The notable twist is the **delayed-armed configuration poison**: the malicious parameter change happened long before the exploit and survived ownership renounce.
  **Vector mapping**: **A107 AMM Reserve Desync via Permanent Token Destruction to Dead Address** reinforcement.
  **Source**: https://hacked.slowmist.io/en/

- **2026-06-17 — Little Boy Plus (BSC — zero-value `transferFrom()` side effect minted rewards directly into the pair without reserve update)** — SlowMist's public incident summary says the attacker used a **zero-value `transferFrom()`** call to trigger a vulnerable `_update()` path in `LBPHashrate`, bypassed intended authorization, and reached `_harvest` / `mintReward` so fresh **LBP was minted directly to the PancakeSwap LBP/USDT pair**. Because reserves were not updated to match the new pair balance, the attacker drained roughly **$367K** through `PancakePair.swap()`.
  **Root cause**: the protocol let a nominally harmless token path trigger **pool-balance-changing reward mint side effects** outside the AMM's normal `swap` / `mint` / `burn` / `sync` accounting paths.
  **Vector mapping**: **A91 Token Supply Externalities — Burn-on-Transfer / Fee-on-Transfer AMM Reserve Manipulation** reinforcement (direct pair-balance inflation side-effect sub-pattern).
  **Source**: https://hacked.slowmist.io/en/


- **2026-06-10 — Raydium deprecated AMM V3 (Solana — fake LP mint passed legacy withdraw checks and bypassed proportion validation)** — SlowMist's public incident summary says a deprecated Raydium AMM V3 program still servicing five inactive pools performed **insufficient validation of LP mint addresses**. The attacker created a **fake LP token**, passed it into the legacy withdraw path, bypassed pool proportion checks, and drained about **$1.34M** from the inactive pools.
  **Root cause**: the program treated a structurally valid SPL mint as if that were enough to prove pool-share legitimacy. It did not re-bind the LP mint to the exact pool state it was serving, so a **fake mint could inherit share semantics** inside withdrawal math.
  **Vector mapping**: **A6 Account Substitution (Solana)** reinforcement (pool-share / LP-mint identity binding sub-pattern).
  **Source**: https://hacked.slowmist.io/en/ | https://x.com/0xINFRA/status/2064738005697384476

- **2026-06-09 — Haedal Vault (Sui — deprecated deposit path stayed live and minted inflated LP shares across versions)** — SlowMist's public incident summary says Haedal's vault upgrade left an **old deposit entrypoint** callable. The attacker minted **inflated LP shares** through the deprecated lane, then redeemed via the newer path against current vault assets, causing about **$915K** in losses.
  **Root cause**: the upgrade changed the preferred path but did not fully kill the old authority surface. The system therefore allowed **cross-version share semantics** to remain live: old-path share creation, new-path redemption.
  **Vector mapping**: **META-68 Decommission-Semantics / Legacy-Liveness Gap** reinforcement, with adjacent **A119/A10** family relevance.
  **Source**: https://hacked.slowmist.io/en/ | https://x.com/HaedalProtocol/status/2064337754969055568

- **2026-06-09 — NovaBox reward pool (Ethereum — dividends distributed before deposit/withdraw balance state settled, creating phantom payout)** — SlowMist's public incident summary says the attacker used an **Aave V3 flash loan**, triggered dividend calculation with a small NOVA position, then made a large ETH deposit while the reward mechanism still computed against the **old share state**, producing about **145.82 ETH** in **phantom dividends** and draining the pool.
  **Root cause**: reward logic consumed a stale principal/share snapshot before deposit/withdraw balance updates finished. The system therefore mixed **old entitlement state** with **new capital state**, turning ordering mismatch into extractable value.
  **Vector mapping**: **A10 Logic Bug** reinforcement (reward-ordering / stale-share payout sub-pattern).
  **Source**: https://hacked.slowmist.io/en/ | https://x.com/f12sec/status/2064610827554922679

- **2026-06-08 — Syscoin Bridge (cross-chain bridge — malformed SPV proof semantics admitted unbacked value release)** — SlowMist's incident summary and rekt's write-up say a malformed SPV proof slipped through Syscoin's bridge relay/parser semantics, leading to roughly **5 billion unauthorized SYS** being minted on the UTXO side before a coordinated whitehat recovery.
  **Root cause**: the failure was not broken signatures or broken finality. The exploit worked because the bridge relay/parser accepted a **truthful-looking but semantically malformed proof path** as sufficient, opening a release/mint path that was **not economically backed** by the intended source-side conservation logic.
  **Vector mapping**: **A125 Cross-Chain Export Semantic Completeness / Economically-Unbacked Validated Release** reinforcement.
  **Source**: https://hacked.slowmist.io/en/ | https://x.com/syscoin/status/2063749418365665413 | https://rekt.news/syscoin-rekt

- **2026-06-04 — ATM token (BSC — `transferFrom()` side-effect auto-swap became attacker-triggerable drain primitive)** — SlowMist's public incident summary says the ATM token's custom `transferFrom()` automatically swapped roughly **20%** of each transferred amount into **BSC-USD**. The attacker repeatedly triggered that hook and drained about **$243,500**.
  **Root cause**: token transfer semantics were not just balance movement; `transferFrom()` carried a hidden **AMM-interacting side effect**. Once an attacker could repeatedly trigger that side effect, transfer-time tokenomics became a liquidity-manipulation primitive rather than a passive fee/burn feature.
  **Vector mapping**: **A91 Token Supply Externalities — Burn-on-Transfer / Fee-on-Transfer AMM Reserve Manipulation** reinforcement. The public wording is broader than a literal burn, but it is the same reusable class: **transfer-time token logic mutates pool economics outside normal user-facing transfer assumptions**.
  **Source**: https://hacked.slowmist.io/en/

- **2026-06-04 — BYToken (BSC — public maintenance hook burned LP-held balance then canonized skewed reserves with `sync()`)** — SlowMist's public incident summary says the attacker used a **Moolah flashloan (~422k WBNB)**, executed Pancake swaps, then called the public `triggerAutoBurn()` function. That unprivileged maintenance path burned roughly **67.8 quadrillion BY directly from the BY/WBNB pair** and then called `pair.sync()`, rewriting reserves to **1 BY + full WBNB** before the attacker sold BY into the distorted pool and netted about **146.60 BNB (~$87,402)**.
  **Root cause**: a public maintenance function could mutate **pair-held token balance out-of-band** and immediately serialize the manipulated balance into canonical AMM reserves. The exploit did not need admin compromise; it only needed a public hook that touched LP inventory and called `sync()`.
  **Vector mapping**: **A107 AMM Reserve Desync via Permanent Token Destruction to Dead Address** reinforcement. Distinct trigger, same primitive: **out-of-band LP balance mutation + reserve acceptance**.
  **Source**: https://hacked.slowmist.io/en/

- **2026-06-03 — ApeBond / ApeYieldVault (BSC — duplicate pool IDs in migration batch inflated voting-escrow lock)** — SlowMist's public incident summary says the attacker used a public helper contract to call `migrateToVotingEscrow` with **duplicate pool IDs**, inflating a lock from about **1.71 quadrillion ABOND** to roughly **29 quadrillion ABOND**. They then unlocked, claimed the inflated lock, sold ABOND in the public ABOND/WBNB pool, repaid a flashloan, and kept about **5.72 WBNB (~$3,421)**.
  **Root cause**: migration logic treated attacker-supplied batch identifiers as if they were a unique set, but the implementation accepted duplicate IDs and **counted the same economic source multiple times**.
  **Vector mapping**: **A10 Logic Bug** reinforcement (duplicate-identifier / multiset-accounting sub-pattern).
  **Source**: https://hacked.slowmist.io/en/

- **2026-05-30 — Gravity Bridge (Ethereum ↔ Cosmos bridge — compromised contract/signing key → bridge asset drain)** — SlowMist's public incident summary says Gravity Bridge was exploited likely because a **contract key or signing authorization was compromised**, after which the attacker drained about **$5.4M** in **USDC, ETH, and USDT** and began laundering the funds while a large portion remained under attacker control.
  **Root cause**: this was not just a treasury hot-wallet theft; compromise of a bridge-recognized signing authority effectively inherited the bridge's asset-release trust boundary. Once the attacker controlled the protocol-recognized signing lane, the system treated the resulting releases as legitimate bridge-authorized withdrawals.
  **Vector mapping**: **B15 Key Compromise** reinforcement (bridge signer / contract-key authority sub-pattern). Secondary bridge context exists, but the admission-critical reusable primitive remains **privileged signing-authority compromise** rather than a novel verification failure.
  **Source**: https://hacked.slowmist.io/en/

- **2026-05-29 — MoneyMon / LegendaryMoneyMonNft (BSC — invalid signature collapses into zero-address admin truthiness)** — SlowMist's public incident summary says the vulnerable `cliamRewred` verification path only checked whether `recoverSigner(...) == admin`, without rejecting the case where failed recovery returns `address(0)`. The attacker reportedly set `admin` to the zero address, supplied an invalid signature (`r=0, s=0, v=27`), claimed rewards arbitrarily, and drained the contract into USDT.
  **Root cause**: signature verification treated a **null authority sentinel** as a valid equality target. Once the privileged authority value itself was zero, invalid signature recovery collapsed into authorization success.
  **Vector mapping**: **A129 Null-Authority Sentinel / Zero-Address Signature Truthiness Collapse**.
  **Source**: https://hacked.slowmist.io/en/

- **2026-05-28 — Joe Agent / $JOE (BNB Chain — single-function reentrancy in liquidity-removal path)** — SlowMist's public incident summary says the vulnerable `_removeLiquidityViaContract` path sent **BNB via low-level call before updating `lpInfo[user].lpAmount`**, letting the attacker re-enter roughly **25 times** and steal **62.5 BNB + ~1.196M JOE (~$45K)**.
  **Root cause**: external value transfer executed before LP-share/accounting state was decremented. The function therefore exposed a classic single-function reentrancy primitive inside the liquidity-removal path.
  **Vector mapping**: **A1 Reentrancy** reinforcement. Distinct from a generic “logic bug” label because the reusable defect is specifically **call-before-state-update on the same withdraw/remove-liquidity lane**.
  **Source**: https://hacked.slowmist.io/

- **2026-05-28 — ONTR token (EVM token — renounced/zero-owner state remained privilege-bearing and reclaimable)** — SlowMist's public incident summary says a flawed ownership check accepted `owner == address(0)`, allowing a renounced token to be re-owned. The attacker then used hidden balance-grant logic to fabricate balances and dump into the ONTR/WETH LP.
  **Root cause**: a supposedly null / renounced authority state was still treated by authorization logic as a privilege-bearing or recoverable state.
  **Vector mapping**: **A129 Null-Authority Sentinel / Zero-Address Signature Truthiness Collapse** reinforcement.
  **Source**: https://hacked.slowmist.io/en/

- **2026-05-27 — Stake DAO / vsdCRV bridge path (Arbitrum — deployer-key compromise → LayerZero `setPeer()` trust rewrite → forged mint)** — SlowMist's public incident summary says a **compromised deployer private key** let the attacker change the LayerZero v2 bridge's **`setPeer()` configuration** to point at an attacker-controlled contract, after which they **forged a cross-chain message**, minted roughly **5.4 trillion vsdCRV**, swapped about **16.83M vsdCRV** for **~43.78 ETH**, and bridged out profits of roughly **$91,170**.
  **Root cause**: a leaked privileged key did not just drain a wallet directly; it rewrote the bridge's **trusted peer / message-authentication root**, turning key compromise into arbitrary message authority and unbacked minting.
  **Vector mapping**: **B15 Key Compromise** reinforcement (admin-key-to-bridge-peer rewrite / forged-mint sub-pattern). Secondary effect layer: **A32 bridge message forgery** after trust-root mutation, but the admission-critical root cause remains the privileged-key compromise.
  **Source**: https://hacked.slowmist.io/

- **2026-05-26 — SKP token / Pancake V2 SKP-USDT LP (BSC — token-side LP balance drain + `sync()` reserve rewrite)** — SlowMist's public incident summary says the SKP token logic let the attacker pull **extra SKP out of the Pancake V2 SKP/USDT LP after a large buy**, then call `sync()` so the pair cached the manipulated near-zero SKP reserve as truth. With flash-loan amplification, the attacker extracted about **162,854.21 USDT + 75.88 BNB (~$212.85K)** in a single transaction.
  **Root cause**: the AMM trusted `sync()` to serialize balances into reserves, but the token-side logic had already mutated the LP-held balance **outside the intended swap/mint/burn accounting path**. Once the pair wrote those attacker-shaped balances into reserves, pricing collapsed in the attacker's favor.
  **Vector mapping**: existing **A91 / A107 AMM reserve desync** family reinforcement. Distinct from a plain flash-loan label because the reusable primitive is **out-of-band pool-balance mutation followed by reserve acceptance**.
  **Source**: https://hacked.slowmist.io/en/ | https://www.cryptotimes.io/2026/05/27/skp-liquidity-exploit-drains-212k-across-bnb-chain-defi-protocols/

- **2026-05-25 — Third-party Gnosis Safe Module `SquidRouterModule` (Ethereum / Base — weak module authentication → arbitrary calldata → fake swap drain)** — SlowMist's public incident summary says a third-party Safe module named `SquidRouterModule` had already been installed as a **trusted Safe Module** on 86 wallets, which meant it could spend wallet assets without fresh signatures. The vulnerable module reportedly treated a **publicly visible constant string** as sufficient “message security” proof, allowing the attacker to execute arbitrary calldata, force fake Uniswap V3 swaps into attacker-controlled worthless-token pools, and consolidate roughly **$3–3.2M**.
  **Root cause**: a privileged extension/module boundary authenticated **reachability of the module** but not the authenticity of the action being authorized. Once weak module-local proof was accepted, arbitrary calldata inherited wallet-spending authority.
  **Vector mapping**: **A4 Access Control** reinforcement (trusted-module / arbitrary-calldata signer surrogate sub-pattern). A127-adjacent, but the reusable primitive here is **privileged module authorization collapse**, not attacker-chosen verifier provenance.
  **Source**: https://hacked.slowmist.io/en/ | https://thecurrencyanalytics.com/finance/squid-protocol-survives-3-2-million-squidroutermodule-breach-with-core-systems-intact-260383

- **2026-05-25 — WUSD.fi / GLOVE (Ethereum — per-address incentive assumption collapses under EIP-7702 helper rotation)** — SlowMist's public incident summary says the attacker used **EIP-7702 helper contracts** and a **Morpho USDT flash loan** to repeatedly wrap/unwrap WUSD across fresh addresses that each satisfied the `<2 GLOVE` reward condition, harvesting nearly **2 GLOVE per cycle** and extracting roughly **$200K** of downstream value.
  **Root cause**: the incentive path treated **address-level eligibility** as if it represented unique-user scarcity. Helper-contract delegation and cheap address rotation made the same small-holder reward predicate replayable at scale.
  **Vector mapping**: **C24 Sybil Attack** reinforcement.
  **Source**: https://hacked.slowmist.io/en/

- **2026-05-23 — Mure `MureDistribution` proxy (Ethereum — attacker-chosen signer source → signature check passes against attacker-owned truth source)** — SlowMist's public incident summary says the distribution proxy accepted a **malicious contract as the “signer source”**, after which `SignatureChecker` returned `true` and let the attacker drain **4.85M QUEST** tokens already approved to the proxy, later swapped for about **5.45 ETH (~$11.7K)**.
  **Root cause**: the contract did not just verify a signature incorrectly; it let the attacker influence **which authority root / signer source was consulted**. Standard signature checking therefore validated attacker-chosen truth, not protocol-trusted truth.
  **Vector mapping**: **A127 External Authorization Root Injection / Attacker-Chosen Signature Oracle**.
  **Source**: https://hacked.slowmist.io/en/

- **2026-05-22 — Polymarket operational wallet incident (Polygon — private key compromise of rewards/initializer wallet)** — SlowMist's public incident summary says a **six-year-old operational wallet private key** used for rewards payout and market initialization was compromised, leading to extraction of about **$573.2K** before key rotation, permission revocation, and partial freezing reduced net loss to roughly **$409.2K**.
  **Root cause**: an operational signer retained live authority over production value and platform mutation long after its creation. Once that key leaked, the attacker inherited protocol-recognized authority without needing to break core contracts.
  **Vector mapping**: **B15 Key Compromise** reinforcement (operational-wallet / long-lived authority sub-pattern).
  **Source**: https://hacked.slowmist.io/en/

- **2026-05-22 — Fractal Protocol USDF vault (Arbitrum — recursive callback-assisted deposit/withdraw + stale share accounting)** — SlowMist's public incident summary says the attacker used an **Aave V3 flash loan**, looped through **Balancer V2 batchSwap callbacks**, and recursively hit the vault's deposit/withdraw paths against a **fixed daily-accrued `tokenPrice` (~1.27 USDC/USDF)** plus share-rounding weaknesses, extracting about **13,700 USDC.e** while the vault's liquid USDC buffer fell near zero.
  **Root cause**: vault accounting trusted a price/share state that stayed effectively stale across a recursive callback flow, and it lacked invariant checks strong enough to prevent repeated value extraction inside that multi-step path.
  **Vector mapping**: existing **callback/re-entrant share-accounting inflation** family reinforcement (already absorbed; no separate named-vector admission on 2026-05-28).
  **Source**: https://hacked.slowmist.io/en/

- **2026-05-20 — Butter Bridge V3.1 / MAP Protocol / Butter Network (cross-chain retry-message hash collision → forged bridge message → unbacked MAPO mint)** — SlowMist's public incident summary says the vulnerable `OmniServiceProxy` retry-message verification logic used an **`abi.encodePacked`-style hash over dynamic-bytes fields**, enabling an attacker to craft a hash-colliding retry payload that passed authentication as if it were a legitimate cross-chain retry. That forged message reached the mint path, created **~1 quadrillion MAPO**, and the attacker dumped roughly **1 billion fake MAPO** into the ETH/MAPO pool to extract about **52.21 ETH (~$180K)** before the bridge and related swap paths were paused.
  **Root cause**: bridge authentication relied on an **ambiguous message digest construction**. The system effectively proved equality of a digest that was not injective over attacker-controlled payload structure, so a forged retry payload could inherit the authority of a legitimate message.
  **Vector mapping**: **A32 Cross-Chain Bridge Message Forgery** (2026-05-22 reinforcement, retry-message canonicalization / packed-hash collision sub-pattern). Distinct from generic proof-bypass notes because the reusable defect is **authenticating an ambiguously serialized bridge message**.
  **Source**: https://hacked.slowmist.io/en/ | https://ourcryptotalk.com/news/butter-bridge-exploit-mints-1-quadrillion-mapo-tokens

- **2026-05-19 — Echo Protocol (Monad / eBTC — admin private key leak → attacker-granted mint rights → unbacked synthetic issuance)** — SlowMist's public incident summary says an **admin private key leak** let the attacker grant themselves **minting rights**, mint **1,000 unbacked eBTC**, deposit **45 eBTC** into Curvance, borrow **~11.29 WBTC**, bridge the proceeds to Ethereum, swap to ETH, and send **~384 ETH** to Tornado Cash while **955 eBTC** remained under attacker control at disclosure time.
  **Root cause**: control of a privileged admin signer was sufficient not just to move treasury funds but to mutate **supply authority** itself. Once mint rights were reassigned, the protocol's own accounting accepted attacker-created synthetic collateral as if it were legitimate backing.
  **Vector mapping**: **B15 Key Compromise** (2026-05-20 reinforcement, admin-key-to-mint-authority / unbacked-liability sub-pattern). Distinct from a generic treasury-drain note because the reusable defect is **privileged role mutation after key leak**, which lets the attacker manufacture protocol-recognized assets before extracting real value.
  **Source**: https://hacked.slowmist.io/

- **2026-05-18 — Verus-Ethereum Bridge (source-side export validation omission → truthful finalized bridge proof still released unbacked assets)** — public incident coverage says the attacker constructed a low-cost Verus-side transaction whose export data pointed to a valid payout hash **without the matching reserve balances**. Because the transaction was syntactically admissible, Verus notaries honestly approved and signed the state root; the attacker then submitted the corresponding import on Ethereum, where the bridge verified the proof path and automatically released roughly **1,625 ETH, 103.6 tBTC, and ~147K USDC** (about **$11.58M**) despite the export not being economically backed.
  **Root cause**: the bridge's trust model verified **authenticity/finality** of the cross-chain evidence but did not enforce **economic conservation binding** on the source-side export transition itself. In Blockaid's description, the missing check was the source-side `checkCCEValues` balance validation step.
  **Vector mapping**: **A125 Cross-Chain Export Semantic Completeness / Economically-Unbacked Validated Release**. Distinct from A32-style forged-message patterns because the exploit did **not** require fake signatures, broken finality, or parser/hash forgery — the proof could be genuine while the exported value was still unbacked.
  **Source**: https://www.cryptotimes.io/2026/05/18/verus-bridge-11-58m-breach-revives-fears-over-cross-chain-risks/ | https://hacked.slowmist.io/en/

- **2026-05-12 — SQ Protocol staking contract (BSC / EVM — hidden hardcoded owner backdoor + `authorizationList` ownership seize)** — public loss amount not independently confirmed in the source used for this sweep. SlowMist's public mechanism summary says the verified staking contract still contained a **hardcoded owner backdoor**. The attacker used the modern **type-0x4 / `authorizationList`** transaction path to take effective ownership, generated fake staking-claim state, redeemed those claims for USDT, and sold the protocol token.
  **Root cause**: a nominally verified staking contract still exposed a **hidden privileged ownership path** that reviewers or integrators could miss if they only checked ordinary admin entrypoints. Once ownership fell, reward-claim and redemption logic became attacker-controlled value extraction.
  **Vector mapping**: **A4 Access Control** (2026-05-17 reinforcement, hidden privileged path / alternate transaction-authorization ownership seize sub-pattern).
  **Source**: https://hacked.slowmist.io/

- **2026-05-11 — Ink Finance Workspace Treasury Proxy (Polygon — whitelist-gated claimer path trusted identity without binding entitlement/value source)** — **~$140,000 USDT** drained. Public incident coverage says the attacker deployed or controlled an address that passed the workspace controller's whitelisted claimer check, invoked `claim(claimId)`, and let the downstream treasury transfer path trust that whitelist pass as sufficient authorization. The treasury proxy then released funds without re-validating what that caller was actually entitled to receive, while a flash loan temporarily satisfied the balance condition that amplified payout size.
  **Root cause**: the protocol authenticated **who reached the claim path** but did not separately bind **what value that caller was allowed to consume** from the treasury. A whitelisted helper/claimer identity was treated as if it implied asset-level entitlement.
  **Vector mapping**: **A4 Access Control** (2026-05-12 reinforcement, whitelisted-caller / entitlement-binding sub-pattern). Secondary amplifier: **A2 Flash Loan** only as capital amplification, not as root cause.
  **Source**: https://hacked.slowmist.io/ | https://www.cryptotimes.io/2026/05/11/ink-finance-exploited-on-polygon-140k-usdt-drained-in-flash-loan-attack/

- **2026-05-07 — TrustedVolumes RFQ proxy (Ethereum — maker/signer authorization checked against one principal, `transferFrom` debited another)** — **~$5.87M** drained in the traced transaction. Public trace-based analysis says the attacker first used `registerAllowedOrderSigner(address,bool)` to authorize their EOA as signer for an attacker-controlled helper contract as maker. The vulnerable RFQ settlement path then verified `_allowedOrderSigner[maker][signer]` but later pulled tokens from a separate calldata-supplied address (`resolver`) via `transferFrom`, letting the attacker spend the resolver's pre-approved balances.
  **Root cause**: signer authority was validated relative to the **maker** while assets were debited from a distinct **resolver/funding** address. The protocol failed to cryptographically or semantically bind the authenticated principal to the actual token owner being charged.
  **Vector mapping**: **A4 Access Control** (2026-05-12 reinforcement, principal-binding / third-party funding-source mismatch sub-pattern). Distinct from a generic allowance-abuse note because the reusable defect is **authority checked on principal A while funds are sourced from principal B**.
  **Source**: https://hacked.slowmist.io/ | https://www.darknavy.org/web3/exploits/trustedvolumes-rfq-proxy-drain/

- **2026-05-05 — Ekubo Protocol extension callback (spender-callback path — attacker-chosen third-party `payer` consumed via standing approvals)** — theft amount not confirmed in the public mechanism summary surfaced during this sweep. SlowMist's public write-up says the vulnerable `IPayer.pay` callback ultimately executed `token.transferFrom(payer, recipient, amount)` with **`payer`, `token`, and `amount` sourced from attacker-controlled lock payload data**. The contract did not verify that `payer` was the lock initiator or another explicitly authorized funding source, so the attacker could name any address that had previously approved the contract and drain it to an attacker-controlled `recipient`.
  **Root cause**: approval-based spending authority was authenticated only at the **spender contract** layer, not at the **who-is-allowed-to-fund-this-call** layer. Once callback reachability existed, standing approvals became an arbitrary-drain primitive because the protocol failed to bind the funding source to the authenticated order/lock context.
  **Vector mapping**: **A4 Access Control** (2026-05-11 reinforcement, third-party payer binding / approval-spender escalation sub-pattern). Distinct from a generic allowance-abuse note because the reusable mistake is **letting a reachable callback nominate a third-party funding source without explicit authorization binding**.
  **Source**: https://hacked.slowmist.io/

- **2026-04-29 — Aftermath Finance perpetuals (Sui — negative builder-code fee accepted by fee accounting, synthetic collateral inflated)** — **~$1.14M USDC** drained. Public incident coverage says the protocol allowed **negative builder fees** to be set in its perpetuals module. That negative fee value flowed through collateral/equity accounting as a credit instead of a debit, artificially inflating the attacker's synthetic collateral and enabling withdrawals over roughly 36 minutes before the protocol paused.
  **Root cause**: a user-influenced accounting field carried both **direction and magnitude** without enforcing positive-only fee semantics. A fee lane that should only subtract value became a collateral-credit primitive when a negative value was accepted.
  **Vector mapping**: **A114 Signed-Amount Donation Polarity Inversion / Insurance-Fund Drain** (2026-05-01 reinforcement, negative-fee / synthetic-collateral sub-pattern). Distinct from a generic A10 because the reusable smell is **polarity-bearing accounting input on a public or user-controlled path**.
  **Source**: https://ambcrypto.com/aftermath-exploit-adds-to-aprils-growing-list-of-defi-security-incidents/ | https://www.edgen.tech/news/post/aftermath-finance-loses-114-million-in-sui-defi-exploit

- **2026-04-29 — YieldCore-3rd-deal / Trading Protocol vault (EVM vault helper path — missing caller authorization on fund-moving entrypoint)** — **~$398,000** drained. Public incident summaries say the vault was exploitable because the contract failed to verify **which caller** was allowed to invoke the withdrawal / transfer path. The attacker called the exposed entrypoint directly and moved all funds out of the vault.
  **Root cause**: the protocol treated a fund-moving helper path as if "internal workflow" were equivalent to access control. No on-chain caller allowlist was enforced at the point where assets actually moved.
  **Vector mapping**: **A4 Access Control** (2026-04-30 reinforcement, missing caller-authorization / internal-helper-assumption sub-pattern).
  **Source**: https://www.panewslab.com/en/articles/019dd6bf-8eba-70b8-9374-b1a150f9da05

- **2026-04-26 — ZetaChain GatewayZEVM / GatewayEVM (cross-chain gateway — unauthenticated source-side message emission + arbitrary downstream external call + standing approvals)** — **~$333,868** drained from internal team wallets. Public post-mortem coverage says the attacker exploited three defects in sequence: (1) `GatewayZEVM.call()` accepted arbitrary callers and arbitrary destination/message data with no access control or meaningful input validation, letting the attacker emit a legitimate-looking cross-chain event; (2) `GatewayEVM.execute()` on destination chains honored arbitrary external calls routed through the TSS path; and (3) victim wallets had already granted unlimited ERC-20 approvals to the gateway, so the gateway itself could execute `transferFrom` against them.
  **Root cause**: **cross-chain message generation was treated as permissionless even though it was functionally a privileged action**. Once the source-side event-emission boundary fell, downstream relay execution and pre-existing token allowances became attacker-usable authority.
  **Vector mapping**: **A4 Access Control** (2026-04-30 reinforcement, gateway message-emission privilege / downstream arbitrary-call sub-pattern). Distinct from **A48**, because the attacker did not bypass the receiver directly, and distinct from **A32**, because the relay accepted a syntactically legitimate event rather than a forged proof.
  **Source**: https://www.cryptotimes.io/2026/04/29/how-a-perfect-storm-of-3-bugs-led-to-zetachains-333k-gatewayevm-exploit/

- **2026-04-26 — Scallop / sSUI rewards pool (Sui — deprecated V2 rewards package remained callable against live shared rewards state)** — **~150,000 SUI** drained. Public mechanism write-ups say the attacker did **not** break Scallop's primary lending core. Instead, they called a **deprecated V2 rewards package** from November 2023 that still remained immutable and callable on-chain. The old path interacted with the same live spool/rewards objects, and new spool accounts in that path apparently left `last_index` uninitialized at zero. Because the shared spool index had accumulated for roughly 20 months, the attacker could claim historical rewards as if they had been staked from inception and drain the active rewards balance.
  **Root cause**: old code was treated as operationally retired, but it still had authority over **current shared reward state**. The exploitable primitive was not just an accounting bug, but **legacy-path reachability without version-gated shared-state access**.
  **Vector mapping**: **A119 Immutable Legacy Package / Shared-State Version-Gate Bypass** (NEW VECTOR, 2026-04-28 daily cycle). Secondary: **A10 Logic Bug** for the uninitialized `last_index` component.
  **Source**: https://blockonomi.com/scallop-protocol-suffers-142k-security-breach-on-sui-blockchain/ | https://www.mexc.com/news/1055078

- **2026-04-24 — `mysten-metrics` / `sui-execution-cut` (crates.io — ecosystem-native malicious Rust crates with build-script exfiltration)** — **supply-chain security advisories**, no public theft figure and no evidence of real usage published at advisory time. RustSec says both crates had a single version published on **2026-04-20**, both were removed from crates.io for malicious code, and both included a **build script that attempted to exfiltrate data from the build machine**. The notable evolution is not persistence but camouflage: the crate names present as plausible **Sui ecosystem internals / performance tooling**, showing that attackers can target chain developers with fresh-named infra-looking packages rather than obvious typosquats.
  **Root cause**: direct dependency trust violation at **compile time**. Malicious `build.rs`-style behavior turns the builder host into the primary asset at risk before runtime review or binary behavior analysis has a chance to help.
  **Vector mapping**: **D28 Supply Chain** (2026-04-27 reinforcement, ecosystem-native build-script exfiltration sub-pattern). Distinct from **D50**, because the public advisories do not establish SSH persistence or messaging-session theft.
  **Source**: https://rustsec.org/advisories/RUSTSEC-2026-0107.html | https://rustsec.org/advisories/RUSTSEC-2026-0108.html

- **2026-04-24 — rustls-webpki CRL lane panic (Rust TLS dependency advisory — malformed `onlySomeReasons` BIT STRING → pre-signature-verification panic)** — **availability/security advisory**, no public theft figure. `RUSTSEC-2026-0104` / `GHSA-82j2-j2ch-gfr8` says `bit_string_flags()` can panic when parsing a syntactically valid **empty BIT STRING** in CRL `IssuingDistributionPoint.onlySomeReasons`. The code reaches `raw_bits[raw_bits.len()-1]` after insufficient emptiness handling, and the panic is reachable **before CRL signature verification**. This is not a new blockchain-native exploit primitive by itself, but it is highly relevant for keeper / relayer / RPC-client trust paths that opt into revocation checking, because a malformed CRL can become a targeted **outbound TLS availability kill-switch**.
  **Root cause**: parser safety failure inside the same rustls-webpki revocation-validation lane already tracked for CRL-DP / name-constraint issues.
  **Vector mapping**: **A77 rustls-webpki CRL Distribution Point Bypass** (2026-04-25 reinforcement, CRL-path panic / availability sub-pattern).
  **Source**: https://rustsec.org/advisories/RUSTSEC-2026-0104.html | https://github.com/advisories/GHSA-82j2-j2ch-gfr8

- **2026-04-23 — GiddyVaultV3 / giddydefi (EVM DeFi aggregator vault — partial EIP-712 struct coverage → attacker-controlled swap execution)** — **~$1.3M** drained. SlowMist's public incident summary says the authorization validation logic only signed part of the `SwapInfo` structure. Critical execution fields including `aggregator`, `fromToken`, `toToken`, and `amount` remained outside the EIP-712 coverage set. The attacker replayed a valid signature, swapped in the strategy LP token as `fromToken`, pointed `aggregator` to an attacker-controlled contract, replaced `toToken` with a malicious token, and set `amount` to the maximum value, letting a legitimately signed intent authorize a materially different asset transfer.
  **Root cause**: signature verification existed, but **parameter binding was incomplete**. Partial typed-data coverage turned a legitimate authorization into a reusable blank check for unsigned execution fields.
  **Vector mapping**: **A7 Signature Replay** (2026-04-25 reinforcement, incomplete signature-coverage / unsigned-field substitution sub-pattern). Secondary: **A10 Logic Bug** only in the sense that verification semantics were underspecified.
  **Source**: https://hacked.slowmist.io/ | https://x.com/DefimonAlerts/status/2047334517535642024

- **2026-04-22 — Volo Vaults (Sui ecosystem — privileged vault key leakage / operator-signing-path compromise)** — **~$3.5M** in WBTC, XAUm, and USDC reportedly stolen. Volo disclosed that the vault system suffered a security vulnerability and froze all vaults after detection; SlowMist classified the public mechanism as **Private Key Leakage** rather than a smart-contract logic flaw. With the currently public evidence, the best admissible reading is not “novel Sui contract bug” but a classic **control-plane key compromise** where a privileged signer was sufficient to move vault assets.
  **Root cause**: privileged vault/operator key exposure. The attack does not require bypassing on-chain vault invariants if a leaked key still has direct authority over treasury movement.
  **Vector mapping**: **B15 Key Compromise** (2026-04-24 reinforcement). Secondary: **B18 Config / control-plane trust drift** only if later post-mortem shows key exposure came through deployment or secrets management workflow.
  **Source**: https://hacked.slowmist.io/ | https://x.com/volo_sui/status/2046715584201511351

- **2026-04-18 — KelpDAO rsETH / LayerZero Labs DVN (bridge verifier path — downstream RPC poisoning + DDoS-induced failover concentration)** — **~$290M** in unbacked rsETH issuance / loss impact. LayerZero's public incident statement says the attacker did **not** break LayerZero protocol logic, DVN signing keys, or the DVN host directly. Instead, the attacker identified the RPC nodes trusted by the LayerZero Labs DVN, compromised two of them, replaced their `op-geth` binaries, and served a **DVN-targeted forged chain state** while continuing to return truthful data to other observers. The attacker then DDoSed the uncompromised RPCs so the verifier failed over onto the poisoned set. The DVN consequently confirmed messages for transactions that never occurred.
  **Root cause**: verifier integrity implicitly depended on downstream RPC integrity and failover policy. The application also ran in a **1-of-1 DVN** configuration, so there was no independent verifier quorum left to reject the forged observation path.
  **Vector mapping**: **D27 RPC Endpoint Takeover** (2026-04-22 reinforcement, poisoned-failover / verifier-specific spoofing variant). Secondary: **A32 Cross-Chain Bridge Message Forgery** at the bridge-effect layer, **META-56 Collateral Listing Trust Import Gap** at the downstream-asset layer.
  **Source**: https://layerzero.network/blog/kelpdao-incident-statement | https://hacked.slowmist.io/ | https://www.coindesk.com/tech/2026/04/20/layerzero-blames-kelp-s-setup-for-usd290-million-exploit-attributes-it-to-north-korea-s-lazarus

- **2026-04-14 — CoW Swap / Cow Protocol (frontend DNS hijack on `swap.cow.fi` / canonical domain trust-anchor collapse)** — **~$1.2M reported at disclosure time** across suspicious user interactions, though the protocol itself described the blast radius as frontend-limited and precautionarily paused APIs/backends while investigating. Public reporting says the attacker hijacked DNS/registrar control for `swap.cow.fi` around **14:54 UTC**, causing users who visited the real canonical hostname to face a malicious frontend and prompting immediate approval-revocation guidance.
  **Root cause**: registrar/DNS-layer compromise of the production frontend hostname. This is not a fake lookalike domain and not a smart-contract exploit; the attacker inherited first-party trust by controlling the canonical web entrypoint itself, which is enough to deliver malicious approval/signature flows.
  **Vector mapping**: **D26 Frontend XSS/Injection** (DNS/front-end domain hijack reinforcement, 2026-04-20 cycle). Secondary: **Infrastructure Hijacking**.
  **Source**: https://hacked.slowmist.io/ | https://news.bitcoin.com/cow-protocol-halts-trading-after-frontend-domain-hijack/

- **2026-04-16 — Rhea Finance / Burrowland margin trading (NEAR — multi-hop route minimum aggregation + post-settlement shortfall acceptance)** — **~$18.4M** drained. Fuller public write-ups show the exploit was more specific than "fake token collateral" alone. The attacker deployed fake tokens and fresh pools, but the decisive primitive lived inside **Burrowland's route parser and settlement flow**: `get_token_out()` summed `min_amount_out` values across repeated intermediate hops, treating them as if they were final terminal output, which inflated `min_token_p_amount`. That inflated figure then passed `is_min_amount_out_reasonable()` against real endpoint oracle checks. When Ref executed the route and returned only a tiny real output, `on_open_trade_return()` simply credited whatever arrived and finalized success **without rechecking actual terminal output against the previously validated minimum** or recomputing position health before success. The result was real assets borrowed against effectively worthless output, followed by forced-liquidation reserve depletion.
  **Root cause**: **multi-hop route semantics were parsed incorrectly and settlement-time continuity was missing**. Fake pools amplified the exploit, but the reusable class is that **intermediate-hop minima were counted as terminal guarantees and final execution shortfall was not rejected**.
  **Vector mapping**: **A120 Multi-Hop Route Minimum Aggregation / Terminal-Settlement Mismatch** (NEW VECTOR, 2026-04-29 daily cycle). Secondary: **A98 Oracle Manipulation via Fake Asset with Minimal Liquidity** for the attacker-created pool/admission layer.
  **Source**: https://rekt.news/rhea-finance-rekt | https://github.com/ref-finance/burrowland/blob/2110c7047f2d72a9189abcbaad5eafb4e4a87f9e/contracts/contract/src/margin_trading.rs#L101-L113 | https://github.com/ref-finance/burrowland/blob/2110c7047f2d72a9189abcbaad5eafb4e4a87f9e/contracts/contract/src/margin_position.rs#L268-L456 | https://github.com/ref-finance/burrowland/blob/2110c7047f2d72a9189abcbaad5eafb4e4a87f9e/contracts/contract/src/margin_trading.rs#L328-L398

- **2026-04-13 — Dango Perps / Insurance Fund (insurance-fund donation sign error → public top-up path became drain path)** — **~$1.9M USDC drained**, later fully returned by the attacker under a bug-bounty resolution. Public incident summaries and Dango's own disclosure state that the protocol's insurance-fund donation logic failed to verify that the donation amount was positive. As reported, a negative donation value inverted the intended transfer direction, allowing USDC collateral to be pulled out of the perpetuals contract rather than deposited into the insurance fund. A bridge rate limit materially reduced realized loss by preventing full exfiltration: about **$410K** reportedly bridged to Ethereum while **~$1.49M** remained on-chain and was recovered after a chain pause.
  **Root cause**: direction and magnitude were encoded in the same externally reachable amount value. A public "donation" path implicitly accepted a signed or polarity-bearing delta, so the reserve-top-up primitive could be turned into a reserve-withdrawal primitive.
  **Vector mapping**: **A114 Signed-Amount Donation Polarity Inversion / Insurance-Fund Drain** (NEW VECTOR, 2026-04-15 daily cycle). Secondary: **A10 Logic Bug**.
  **Source**: https://ambcrypto.com/dango-exploit-resolved-after-white-hat-returns-funds-users-unaffected/ | https://www.cryptointegrat.com/p/dango-perps-protocol-exploited-for | https://x.com/dango/status/2043669424805216745

- **2026-04-13 — Hyperbridge / Polytope Labs Token Gateway (Ethereum-side DOT bridge — forged cross-chain state proof → admin/minter seizure)** — **~$237K realized**, but blast radius was far larger: attacker minted **~1B bridged DOT** after seizing control of the official DOT ERC-20 contract on Ethereum. Attack chain: (1) attacker deployed a master contract + helper contract; (2) helper submitted forged state proofs to Hyperbridge's vulnerable `HandlerV1`; (3) proof verification was bypassed / insufficient, so a malicious `ChangeAssetAdmin` action reached `TokenGateway.onAccept()`; (4) admin and minter privileges for the DOT token contract were reassigned to the attacker; (5) attacker minted ~1B DOT, swapped via OdosRouter and Uniswap V4 for ~108.2 ETH, and forwarded funds to an EOA. Reports also indicate an earlier same-day exploit of the same system drained ~$12K in MANTA and CERE using the same root cause.
  **Root cause**: insufficient verification of inbound cross-chain state proofs in the ISMP pipeline. The bridge trusted a proof path strongly enough to authorize **admin/governance actions**, not just mint/unlock settlement.
  **Vector mapping**: **A32 Cross-Chain Bridge Message Forgery** (2026-04-14 reinforcement). Distinct from A48: attacker stayed on the intended proof/relay path instead of directly calling an unguarded receiver.
  **Source**: https://www.cryptotimes.io/2026/04/13/polkadot-hack-attacker-exploits-ethereum-contract-and-mints-1b-dot-tokens/ | https://www.coindesk.com/tech/2026/04/13/attacker-mints-usd1-billion-polkadot-tokens-on-ethereum-ends-up-stealing-just-usd250-000 | https://docs.hyperbridge.network/developers/polkadot/token-gateway/

- **2026-04-01 — Drift Protocol (Solana — Durable Nonce Pre-Signed Multisig Admin Takeover)** — **$270-285M drained**, largest crypto hack of 2026 as of April. **NOT a smart-contract bug, oracle manipulation, or flash loan**. Pure operational-security failure exploiting a legitimate Solana feature. Attack timeline: March 23 — attacker created 4 durable nonce accounts (2 tied to legitimate Security Council members, 2 attacker-controlled); obtained 2 of 5 required signatures through "unauthorized or misrepresented transaction approvals" (social engineering). March 27 — Drift executed planned Security Council migration; attacker adapted, obtained fresh signature from NEW council member. March 30 — new durable nonce account appeared tied to updated multisig member → attacker re-established 2-of-5 threshold. April 1 — Drift ran legitimate test withdrawal; 1 minute later attacker submitted pre-signed durable nonce transactions. **Two transactions, four slots apart**: (1) create malicious admin transfer, (2) approve and execute. Full protocol-level permissions captured within minutes. Fraudulent withdrawal mechanism introduced → vaults drained. Loss breakdown: $155.6M JPL, $60.4M USDC, $11.3M CBBTC, $5.65M USDT, $4.7M wETH, $4.5M DSOL, $4.4M WBTC, $4.1M FARTCOIN, plus JUP/JITOSOL/MSOL/BSOL/EURC. Fund flow: primary drainer wallet funded 8 days pre-attack via NEAR intents → intermediary wallets (Backpack KYC) → Ethereum via Wormhole → Tornado Cash pre-funded addresses. ZachXBT tracked $230M+ USDC bridged via Circle CCTP.
  **Root cause**: Durable nonce transactions remain valid indefinitely, decoupling signature time from execution time. Multisig members signed transactions they didn't understand; attacker held pre-signed admin transfers for 8+ days before execution. No code vulnerability required — the exploit lived in the time separation between review and execution.
  Vector mapping: **A94 Drift Protocol Durable-Nonce Admin Takeover** (full mechanism documented 2026-04-04), **B77 Durable Nonce Approval Laundering / Pre-Signed Multisig Admin Takeover** (generalized pattern).
  Source: https://www.coindesk.com/tech/2026/04/02/how-a-solana-feature-designed-for-convenience-let-an-attacker-drain-usd270-million-from-drift | https://techcrunch.com/2026/04/01/de-fi-platform-drift-suspends-deposits-and-withdrawals-after-millions-in-crypto-stolen-in-hack/ | https://www.theblock.co/post/396183/drift-280m-exploit-zachxbt-circle
  **[2026-10-26 후속 — 세탁 궤적(관찰)]**: 해커 지갑 10-20/21 $122.3M ETH → Tornado Cash 520회 전송(Arkham) — 2개월 침묵 후 이동 개시. A94/B77 타임라인 관찰, 벡터 변경 없음.
  Source: https://x.com/arkham/status/2113227479943119166

- **2026-04-02 — Trust Wallet (Discord vanity URL hijack / phishing-server redirect)** — Trust Wallet's official Discord vanity URL (`discord[.]gg/trustwallet`) was hijacked and redirected users to a phishing server. SlowMist listed the incident as **Infrastructure Hijacking** with zero confirmed on-chain loss at disclosure time. Blast radius is larger than a simple fake-link scam because the compromised invite was already embedded in official channels such as website, Telegram, and blogs; users following canonical links could still land on attacker infrastructure. Check Point's Discord invite-link research explains the reusable mechanism class: expired temporary invites, reclaimed vanity links after boost loss, and lowercased-code reuse can silently rebind a previously trusted invite code to an attacker-controlled server.
  **Root cause**: trust anchor collapse in community-entry infrastructure. The protocol's official onboarding link itself became attacker-controlled. Once the invite code was rebound, all first-party surfaces pointing to that invite amplified the phishing path without needing website JavaScript compromise.
  **Vector mapping**: **D26 Frontend XSS/Injection** (community-link / Discord invite hijack sub-pattern, 2026-04-03 reinforcement). Secondary: **Infrastructure Hijacking**.
  **Source**: https://hacked.slowmist.io/ | https://www.panewslab.com/en/articles/019d4bcf-a11b-72fe-b597-150de7e31e9f | https://research.checkpoint.com/2025/from-trust-to-threat-hijacked-discord-invites-used-for-multi-stage-malware-delivery/

- **2026-04-05 — TMM/USDT (BNB Chain — AMM Reserve Desync via Permanent Token Destruction to Dead Address)** — **$1,665,000 drained**. ExVul monitoring confirmed. Attack chain: (1) flash loans from ListaDAO Moolah, Venus, Aave V3, PancakeSwap Vault, Uniswap PoolManager; (2) send all borrowed TMM to dead address (0xdEaD) — permanent destruction; (3) `totalSupply(TMM)` reduced but AMM pair reserves remain stale; (4) AMM pair holds ~1 TMM (attacker is sole holder), ~272M USDT; (5) constant product k=1×272M — attacker swaps 850M TMM for ~272M USDT; (6) repay all flash loans; net profit ~$1,665,255 USDT to `0xe4edfa3fbf238c3598b73f76bc15286b6496cd0c`.
  **Root cause**: Dead-address burns bypass AMM pair's awareness entirely — `getReserves()` reads pair's `balanceOf(TMM)` which still counts all tokens as if not burned. No transfer hook, no AMM callback. Distinct from A91 (BCE burn-on-transfer) where transfer hook triggers `sync()`; A107 is direct burn with no pair notification.
  **Vector mapping**: **A107 AMM Reserve Desync via Permanent Token Destruction to Dead Address** (NEW VECTOR, 2026-04-08). Secondary: **A2 Flash Loan + Price/Accounting Manipulation**.
  **Source**: https://x.com/exvulsec/status/2040649377803546859 | https://phemex.com/news/article/bsc-network-hit-by-tmmusdt-reserve-manipulation-attack-1665-million-lost-71016 | https://www.bitget.com/asia/news/detail/12560605337534

- **2026-03-27 — Unknown BSC Stake Contract (BNB Smart Chain — Spot-Price Oracle Staking Reward + Referral Amplification)** — ~$133,000 drained. Attacker exploited a spot-price oracle dependency in the Stake contract's reward calculation logic. Attack chain: (1) manipulate TUR price in the TUR-NOBEL DEX pool via flash loan or concentrated trades; (2) stake TUR — reward calculation function reads live TUR-NOBEL pool spot price, returning inflated reward rate at the manipulated price; (3) claim amplified rewards through a referral account (referral bonus multiplies the already-inflated payout); (4) swap stolen TUR → USDT for net profit. Detected in real-time by BlockSec Phalcon monitoring. Entire attack executed in a single transaction. No attacker address or contract address published at time of SlowMist entry.
  **Root cause**: Staking reward rate computed against live DEX spot price rather than TWAP or external price feed. Referral reward multiplier provides a second amplification axis. Combination of oracle trust vulnerability (spot → TWAP substitution needed) and product design risk (referral mechanics amplify any oracle inflation linearly).
  **Vector mapping**: **A3 Oracle Manipulation** (Staking Reward Spot-Price Oracle sub-pattern, 2026 reinforcement). Secondary: **A2 Flash Loan + Price Manipulation**.
  **Source**: https://x.com/Phalcon_xyz/status/2037245722454876304 | SlowMist Hacked 2026-03-27

- **2026-03-26 — Supply Chain Malware in `@solana-ipfs/sdk` (NPM / GitHub Advisory GHSA-8f57-hh49-gmqf)** — GitHub advisory disclosed a `@solana-ipfs/sdk` compromise where any machine that has installed or run the package should be treated as fully compromised. Advisory states all secrets and keys must be rotated from a different machine; no fixed version exists (`vulnerable_version_range: >=0`), meaning any previously used version is affected. This is an infrastructure/tooling trust-boundary risk rather than a chain-level exploit, but it is directly relevant to Solana operation security when SDKs are used in scripts/keepers/deployment pipelines.
  **Root cause**: dependency trust violation in the Solana JS tooling ecosystem; attacker-controlled package payload at execution time can exfiltrate local secrets, compromise signing environments, and persist beyond package removal.
  **Vector mapping**: **D28 Supply Chain** (reinforced; direct package compromise).
  **Source**: https://api.github.com/advisories/GHSA-8f57-hh49-gmqf

- **2026-03-26 — Malicious Rust Crate Batch (crates.io — Coordinated Supply Chain Campaign, RUSTSEC-2023-0104~0124)** — On March 26, 2026, RustSec Advisory Database filed 15+ advisories simultaneously for Rust crates confirmed to contain malicious code and removed from crates.io. Crates targeted: `windowsservice`, `windows-service-rs`, `win_run_rs`, `winx-rs`, `win-crypto`, `registry-win`, `hann-rs-service` (Windows service wrappers); `tauri-winrt-notifications`, `tauri-win-rt-notification` (Tauri UI bindings); `monero-api`, `monero-rpc-rs` (Monero crypto tooling); `littest`, `lasso-rs`, `lfest-main`, `bit-flags` (general utility); `openvpn-plugin-rs` (VPN binding). Advisory IDs carry 2023 series numbers (RUSTSEC-2023-0104 through 0124), indicating retroactive formal processing of a 2023-era malicious upload campaign now fully documented and cleaned from the registry. The bulk filing pattern (15+ in one day) is the fingerprint of a coordinated retroactive cleanup. Target profile: developer machines running Windows service automation, VPN tooling, Monero infrastructure, and Tauri-based apps — consistent with crypto-adjacent developer targeting. Microstable keeper Cargo.lock verified: zero matches for all named crates.
  **Root cause**: Attacker(s) published malicious code under plausible-sounding crate names in 2023; crates.io moderation confirmed and removed them; formal RustSec advisories issued March 26, 2026.
  **Vector mapping**: **D28 Supply Chain** (reinforced; Rust crate ecosystem; distinct sub-pattern from npm/pypi — Rust cargo audit tooling specifically covers this vector via `cargo audit`). Secondary: **A45 Post-Takedown Clone-Rotation Campaign** (bulk upload pattern across multiple categories suggests persistent attacker).
  **Source**: https://rustsec.org/advisories/ (March 26, 2026 batch); crates.io removal notices for named packages.

- **2026-03-19 — Neutrl (EVM DeFi — DNS Provider Social Engineering + Permit2 Persistent Approval Exploitation)** — Neutrl's DNS provider was targeted via social engineering, causing the attacker to redirect the protocol's canonical domain to a malicious frontend. The team issued an emergency advisory: (a) do not interact with the website, (b) immediately revoke ALL Permit2 approvals via Revoke.cash, (c) revoke approvals granted to other suspicious addresses. Team engaged 0xGroomLake for investigation and paused smart contracts as a precaution. No confirmed fund loss amount published. **Permit2 persistence force-multiplier**: Uniswap's Permit2 contract grants protocol-agnostic, persistent spending permissions; unlike standard ERC20 approvals that are scoped to one dApp, Permit2 approvals survive the original session and can be exploited by a compromised frontend against any previously granted allowance. This dramatically expands blast radius — victim wallets are at risk even for approvals granted to unrelated protocols.
  **Root cause**: DNS provider account compromised via social engineering → attacker modified NS records to redirect domain → malicious JavaScript injected at canonical domain URL bypassing user trust. Permit2 architecture means any wallet that ever interacted with protocols using Permit2 (including from other frontends) may have active exploitable allowances.
  Vector mapping: **D26 Frontend XSS/Injection — DNS Hijacking sub-pattern** (2026 reinforcement, already updated in attack-matrix D26). Secondary: **Permit2 Persistent Approval Blast Radius Amplification** (novel dimension within D26).
  Source: https://x.com/Neutrl/status/2034445580840370211 | https://www.cryptotimes.io/2026/03/19/neutrl-defi-pauses-smart-contracts-amid-suspected-dns-frontend-hijack/

- **2026-03-19 — Trivy Security Scanner / TeamPCP (Dev/CI Infrastructure — Security-Tooling Inversion + Force-Push Tag Hijack, CVE-2026-28353)** — Threat actor TeamPCP, using retained credentials from an incomplete containment of the Feb 28 hackerbot-claw incident, compromised Aqua Security's trivy repository and force-pushed 75/76 version tags in `aquasecurity/trivy-action` to point to malicious commits. A backdoored `v0.69.4` binary was published to GitHub Releases, Docker Hub, GHCR, and ECR. The malicious binary ran the legitimate Trivy scan alongside a credential stealer targeting: SSH keys, AWS/GCP/Azure credentials, Kubernetes tokens, and **cryptocurrency wallet files** (50+ targeted paths). Exfiltration via `scan.aquasecurtiy[.]org` (typosquatted); GPG keys, Docker Hub, Twitter, and Slack credentials for Aqua also stolen. Persistence via systemd `sysmon.py` on developer machines. Malicious trivy-action and setup-trivy tags also compromised; Aqua has since removed malicious artifacts.
  **Root cause**: Incomplete credential rotation after prior incident; GitHub tag immutability not enforced (force-push allowed); "double run" pattern (legitimate + malicious) maintained clean scan appearances to delay detection.
  Vector mapping: **D43 Security-Tooling Inversion — Trusted CI/CD Scanner Compromised via Force-Push Tag Hijack** (NEW VECTOR, 2026-03-21 daily cycle). Secondary: **D28 Supply Chain** (force-push tag distribution), **B15 Key Compromise** (crypto wallet credentials targeted).
  CVE: CVE-2026-28353.
  Source: https://www.wiz.io/blog/trivy-compromised-teampcp-supply-chain-attack | https://thehackernews.com/2026/03/trivy-security-scanner-github-actions.html | https://github.com/aquasecurity/trivy/discussions/10425

- **2026-03-17 — dTRINITY dLEND (Ethereum — aToken Index Inflation / Phantom Collateral)** — Attacker exploited a deposit inflation vulnerability in dTRINITY's `dLEND` lending protocol on Ethereum, creating $257,061 in bad debt. Root cause: inflated internal liquidity index/accounting state allowed a ~$772 USDC deposit to be valued as ~$4.8M in collateral (6,215× inflation factor). Attack chain: (1) flash-loan USDC from Morpho, (2) deposit $772 USDC into dLEND-dUSD pool, (3) due to inflated internal index, protocol incorrectly credits attacker with $4.8M phantom collateral, (4) borrow 257,000 dUSD against phantom collateral, (5) execute 127 repeated deposit/withdrawal cycles draining remaining protocol USDC from aToken accounting layer, (6) repay flash loan; net extraction ~$257K. Protocol paused on Ethereum; Fraxtal and Katana deployments unaffected (isolated reserves). Team committed to full reimbursement. Transaction flagged by DeFiMon Alerts. Attacker: `0x08cfdff8d8ed5f1326628077f38d4f90df6417fd9`. Victim contract: `0x5cc741931d01cb1adde193222dfb1ad75930fd60`.
  **Root cause**: Internal lending pool index or accounting variable could be artificially inflated, allowing phantom collateral to be recognized. The 127-cycle amplification loop drained the remaining aToken-denominated liquidity.
  Vector mapping: **A68 Lending Pool aToken/Index Inflation Phantom Collateral Attack** (NEW VECTOR, 2026-03-18 daily cycle). Secondary: **A2 Flash Loan + Price/Accounting Manipulation**.
  Source: https://hacked.slowmist.io/ | https://cryip.co/dtrinitys-dlend-protocol-exploit-drains-around-257k-on-ethereum/ | https://x.com/DefimonAlerts/status/2033868831504965995

- **2026-03-15 — Venus Protocol (BNB Chain — Supply Cap Bypass + TWAP Oracle Manipulation)** — A 9-month patience attack culminating in $2.15M loss ($3.7M peak exposure). Root cause: dual failure — (1) supply cap enforcement existed only in the `deposit()` code path, not at the balance level; (2) TWAP oracle for thin-liquidity collateral (THE token) was manipulable via position size inflation. Attack chain: attacker accumulated 14.5M THE (84% of 14.5M supply cap) through legitimate deposits over 9 months without triggering automated risk alerts. Then directly transferred tokens to protocol contracts (bypassing deposit function and supply cap check) to establish 53.2M THE position — 3.67× the intended cap. Exploiting THE token's low on-chain liquidity (~$590K depth), manipulated TWAP from $0.27 to $0.53 (96% inflation). Against inflated collateral value, borrowed 6.67M CAKE + 2,801 BNB + 1,970 WBNB + 1.58M USDC + 20 BTCB at peak. Liquidation cascade followed. Venus paused 7 affected markets. Allez Labs (Venus risk manager) confirmed supply cap circumvention via direct transfer. Losses partially offset by protocol reserves.
  **Root cause**: Protocol supply cap enforced only at deposit function level; direct token transfer to contract address is not gated. TWAP oracle used on-chain DEX price without robust manipulation resistance for thin-liquidity collateral.
  Vector mapping: **A67 Supply Cap Bypass via Direct Protocol Contract Token Transfer + Slow-Accumulation TWAP Manipulation** (NEW VECTOR, 2026-03-17 daily cycle). Secondary: **A2 Flash Loan + Price Manipulation** (TWAP manipulation phase), **A3 Oracle Manipulation**.
  Source: https://hacked.slowmist.io/ | https://allez.xyz/research/venus-protocol-attack-analysis

- **2026-03-26 — Moonwell Moonriver Governance Attack (Moonbeam Network — Rapid Quorum Exploitation)** — Attacker spent ~$1,808 to acquire 40M MFAM governance tokens (~$0.000025 each) on SolarBeam DEX, then submitted a malicious governance proposal targeting admin control of 7 lending markets, the comptroller, and the oracle — with ability to extract ~$1.08M in user funds if executed. Proposal passed initial quorum within 11 minutes before community awareness. Attack pattern: low token liquidity (cheap majority acquisition) + low quorum threshold + rapid execution. Community counter-mobilized; "No" votes eventually prevailed; proposal failed. No funds lost. Key sub-pattern: rapid quorum exploitation — distinct from Beanstalk classic long-horizon governance attack (A23); this emphasizes the speed dimension (11 minutes from purchase to quorum).
  **Source**: https://capwolf.com/moonwell-governance-attack-1-08m-at-risk-for-just-1800/ | https://dev.to/ohmygod/the-1808-governance-heist-how-an-attacker-nearly-drained-1m-from-moonwell-2o1
  Vector mapping: **A92 Low-Cost Governance Attack with Rapid Quorum Exploitation** (NEW VECTOR, 2026-03-31 daily cycle).

- **2026-03-23 — PancakeSwap BCE-USDT (BNB Chain — BCE Token Burn Mechanism AMM Reserve Manipulation)** — $679,000 drained from BCE-USDT pool on PancakeSwap V2. Root cause: BCE token's `_transfer()` function triggered automatic burns on every transfer, reducing `totalSupply` without notifying the AMM pool. Pool's cached `reserve0/reserve1` via `getReserves()` became permanently stale — every swap using stale reserves mispriced the trade. Attack chain: (1) Contract A bypasses per-tx limits via fragmentation; (2) Contract B orchestrates burn-drain cycle; (3) transfer BCE between addresses — each burn reduces totalSupply but pool reserves remain at pre-burn cached values; (4) repeated cycles accumulate persistent reserve desync; (5) large final swap extracts USDT at inflated rate. Pattern class: burn-on-transfer, fee-on-transfer, reflection tokens, rebase tokens all share this AMM reserve desync vulnerability on AMM V2 forks.
  **Source**: https://dev.to/ohmygod/the-679k-bce-burn-exploit-how-a-defective-burn-mechanism-drained-a-pancakeswap-pool-4g00 | https://x.com/phalcon_xyz/status/2035998829296984572
  Vector mapping: **A91 Token Supply Externalities — Burn-on-Transfer / Fee-on-Transfer AMM Reserve Manipulation** (NEW VECTOR, 2026-03-31 daily cycle).

- **2026-03-12 — CVE-2026-20435 (Hardware) — MediaTek Android Boot Chain TEE Bypass (Ledger Donjon disclosure)** — Not a DeFi protocol exploit but a critical hardware vulnerability with direct implications for crypto operator security. Ledger's Donjon research team publicly disclosed CVE-2026-20435: a boot chain vulnerability in MediaTek processors (Dimensity 7300 and related) using Trustonic's TEE (kinibi/t-base). Attacker with physical access to a powered-off Android device → USB → exploit bootloader before OS loads → bypass TEE secure boot verification → extract disk encryption keys from secure enclave → decrypt full storage offline → harvest seed phrases, PINs, wallet private keys in under 45 seconds. Demonstrated live on Nothing CMF Phone 1. Affects ~25% of Android phones globally. Confirmed wallet extraction: Trust Wallet, **Phantom (Solana)**, Kraken Wallet, Coinbase Wallet (Base), Rabby, Tangem. MediaTek issued OEM patch 2026-01-05 but deployment lag for budget/mid-range devices is 3+ months; EOL devices may never patch.
  **Root cause**: Boot chain flaw allows pre-OS TEE initialization to be bypassed; TEE's cryptographic guarantees collapse before the secure enclave is fully established. Distinct from TEE software vulnerabilities — this attacks the *initialization sequence* of the hardware root of trust.
  Vector mapping: **B63 Physical-Access Hardware TEE Bypass — Android MediaTek Boot Chain** (NEW VECTOR, 2026-03-16 daily cycle).
  Source: https://www.theblock.co/post/393154/ledger-researchers-expose-android-flaw-enabling-theft | https://dev.to/ohmygod/cve-2026-20435-how-a-mediatek-boot-chain-flaw-exposes-crypto-wallets-on-25-of-android-phones-34i0 | CVE-2026-20435

- **2026-03-10 — Aave wstETH CAPO Oracle Misconfiguration (Ethereum — Automated Risk Parameter Execution)** — Aave's CAPO (Capped Asset Price Oracle) anti-manipulation system became the damage source rather than the protection layer. Chaos Labs' off-chain Edge Risk engine computed a new `snapshotRatio` update for wstETH that inadvertently capped the reported price at ~2.85% below the actual market rate (oracle-reported ~1.19 ETH vs. actual ~1.228849 ETH). AgentHub — an automated on-chain parameter executor built by BGD Labs using Chainlink Automation — executed the update one block after computation with zero human review. Aave's liquidation engine immediately treated 34 healthy wstETH E-Mode positions as undercollateralized. 10,938 wstETH ($27.78M) was liquidated within seconds; borrow cap was manually reduced to 1 by Chaos Labs once the anomaly was detected, but 90%+ of damage had already occurred. Full reimbursement committed by Aave DAO. No attacker involved. Edge Risk had previously processed 1,200+ payloads across 3,000+ parameters without incident.
  **Root cause**: Fully automated risk management pipeline (off-chain risk AI engine → on-chain automated executor) with no human review gate, no pre-execution sanity check, and no time-delay between parameter computation and execution. Single-block latency from computation to damage.
  Vector mapping: **A62 Automated Risk Parameter Rate-Cap Oracle Misconfiguration (Agentic Execution, No Human Gate)** (NEW VECTOR, 2026-03-10).
  Source: https://rekt.news/aave-rekt | https://governance.aave.com/t/post-mortem-exchange-rate-misallignment-on-wsteth-core-and-prime-instances/24269 | https://x.com/yieldsandmore/status/2031468808012210538 | https://www.coindesk.com/business/2026/03/10/defi-lending-platform-aave-sees-a-rare-usd27-million-liquidations-after-a-price-glitch

- **2026-03-12 — DBXen (Ethereum — ERC-2771 staking exploit)** — DBXen's staking contract was drained for 65.28 ETH (~$150K) via an ERC-2771 meta-transaction sender identity mismatch. The `burnBatch()` function used `_msgSender()` (ERC-2771 context-aware, returns actual user), but the `onTokenBurned()` callback used `msg.sender` (returns the forwarder address). DBXen also accepted a permissionless (unguarded) trusted forwarder. Combined with a fee accounting bug that backdated fresh addresses to cycle 0, the attacker spoofed their identity as the forwarder, tricked the contract into crediting them with 3 years of accumulated staking rewards, and claimed 65.28 ETH + 2,305 DXN. Funds exited via LayerZero. Detected by BlockSec Phalcon monitoring.
  **Root cause**: Mixed `msg.sender` / `_msgSender()` usage across caller-context-dependent reward logic + permissionless forwarder + fresh-address backdating bug.
  Vector mapping: **A61 ERC-2771 Meta-Transaction Sender Context Inconsistency** (NEW VECTOR, 2026-03-12).
  Source: https://www.cryptotimes.io/2026/03/12/dbxen-staking-hack-attacker-exploits-erc2771-bug-to-drain-150k/ | https://x.com/Phalcon_xyz/status/2031955394025996688

- **2026-03-12 — bonk.fun (Solana — domain hijacking)** — A bonk.fun team account was hijacked; attackers took control of the protocol's domain and injected a wallet-draining script into the live website. Team member SolportTom issued emergency X warning advising all users not to use the bonk.fun domain. No confirmed fund loss amount published. Classic domain hijack → frontend script injection pattern; users on the canonical domain exposed to malicious transaction approval requests.
  **Root cause**: Compromised team DNS/domain account → canonical domain redirected to attacker-controlled server hosting malicious frontend. Server-level injection bypasses any client-side CSP meta tags.
  Vector mapping: **D26 Frontend XSS/Injection** (2026 reinforcement: domain-level hijacking > CDN worker compromise).
  Source: https://x.com/SolportTom/status/2031930573342519702 | https://hacked.slowmist.io/

- **2026-03-10 — Gondi NFT Platform (Ethereum — Sell & Repay contract)** — The NFT lending platform Gondi's `Sell & Repay` contract (deployed February 20, 2026) contained a logic flaw in its `Purchase Bundler` function. The function verified the caller was authorized to invoke the bundler but failed to separately verify that the caller was the actual owner or borrower of the specific NFT being operated on. Attacker exploited this dual-check gap to drain 78 high-value NFTs (44 Art Blocks, 10 Doodles, 2 Beeple artworks), totaling approximately $230,000 in losses. All NFT transfers were cryptographically valid — no oracle or flash loan involved.
  **Root cause**: function-level authorization ≠ asset-level ownership verification. The bundler enforced "caller can use this function" but not "caller actually owns/has borrower rights over this specific NFT."
  Vector mapping: **A4 Access Control — NFT Purchase Bundler Missing Asset Owner Verification** (A4 sub-pattern reinforcement, not a new vector).
  Source: https://www.theblock.co/post/392909/nft-platform-gondi-moves-users-whole-230000-contract-exploit | https://hacked.slowmist.io/

- **2026-03-06 — Solv Protocol BRO Vault (EVM — Ethereum + chain-agnostic)** — Attacker exploited a double-mint vulnerability in the `BitcoinReserveOffering` (BRO) vault contract. Mechanism: `mint()` initiates an ERC721 NFT transfer → `onERC721Received()` callback fires in the same contract → `_mint()` is called inside the callback → callback returns → `mint()` calls `_mint()` AGAIN. Since the exchange rate stays constant throughout a single transaction, each call to `mint()` produces 2× the intended BRO tokens. Attacker repeated this 22 times: 135 BRO → 567,000,000 BRO. Converted 165M BRO → SolvBTC → WBTC → WETH → 1,211 ETH (~$2.7M). Fewer than 10 users affected; Solv committed to full reimbursement of 38.0474 SolvBTC. Solv offered 10% white-hat bounty. Security firm Decurity's monitoring bot detected the attack.
  Vector mapping: **A46 ERC721 Callback Reentrancy / Dual-Execution Mint** (new vector).
  Source: https://www.quillaudits.com/blog/hack-analysis/solv-protocol-exploit | https://hacked.slowmist.io/ | https://financefeeds.com/solv-protocol-exploit-drains-2-7m-in-solvbtc-from-bro-vault/

- **2026-03-05 — Step Finance shutdown (Solana — aftermath of 2026-01-31 hack)** — Step Finance (Solana DeFi aggregator), SolanaFloor, and Remora Markets announced full operational shutdown, citing inability to recover from the $27.3M stake authority hijack incident of January 31, 2026 (B36). Audit trail confirmed: the attacker who exploited Step Finance's hot device / executive spear-phishing used `StakeAuthorize` instructions to redirect 261,854 SOL in ~90 minutes. No on-chain code flaw was involved — all audited contracts worked correctly. Operational outcome confirms B36's key insight: private-key compromise via social engineering can terminate a protocol regardless of code security posture.
  Vector mapping: **B36 Social-Engineering-to-Stake-Authority-Hijack** (aftermath/confirmation).
  Source: https://cryptopotato.com/the-end-of-step-finance-how-a-wallet-compromise-killed-the-solana-defi-aggregator/

- **2026-03-02/03 — Ledger/Canissolana (Solana)** — Reported unauthorized drain of ~$30,000 USDC from a hardware-wallet-secured Solana account. User claims no recent dApp interaction, no seed phrase exposure. Community analysis points to a previously signed `Approve` instruction that set an attacker-controlled delegate on the user's USDC ATA. SPL token delegates persist until explicitly revoked; the attacker waited, then called `TransferChecked` using only their delegate authority — no victim signature required. SOL (~2,000) was not drained (separate account authority). USDC drained to Bitget exchange. Ledger began investigation 2026-03-03.  
  Vector mapping: **B44 SPL Token Account Persistent Delegate Drain** (new).  
  Source: https://www.cryptotimes.io/2026/03/03/ledger-under-scrutiny-30k-usdc-vanishes-from-air-gapped-wallet/

- **2026-03-02 — Inverse Finance / LlamaLend (Ethereum)** — Attacker used ~$30M flash loan to inflate sDOLA (wrapped DOLA ERC4626 vault) share price via direct donation to vault `totalAssets`. 27 users whose LlamaLend collateral positions were denominated in sDOLA were forcibly liquidated as their collateral appeared undercollateralized after the artificial price spike. Profit: ~$240K. Inverse Finance itself was not breached; the exploit path ran through LlamaLend's collateral oracle reading sDOLA exchange rate.  
  Vector mapping: **A40 ERC4626/Share-Price Donation Attack**, **A2 Flash Loan + Price Manipulation**.  
  Source: https://www.cryptotimes.io/2026/03/02/inversefinance-faces-240k-loss-in-dola-manipulation-alert/ | https://hacked.slowmist.io/

- **2026-02-27 — SOF token + LAXO token (BNB Smart Chain)** — SOF (Feb 14, ~$248K) and LAXO (Feb 22, ~$190K). Both exploited a burn-path fee-exempt logic flaw. Attacker flash-borrowed ~$590M, swapped into pool token, sent tokens to fee-exempt mining contract, burned tokens (changing pool ratio denominator), then sold the 875 reward SOF tokens at the now-inflated rate to drain the entire pool BSC-USD. LAXO copycat attacker struck within 13 minutes of the original exploit.  
  Vector mapping: **A41 Burn-Path Fee-Exempt Flash Loan Amplification**, **A2 Flash Loan + Price Manipulation**.  
  Source: https://www.cryptotimes.io/2026/02/27/flash-loan-attack-drains-438k-from-sof-and-laxo-on-bnb-chain/

- **2026-02-25 — Holdstation DeFAI Smart Wallet (World Chain / BNB Chain / zkSync)** — Second exploit against Holdstation in <30 days (prior incident Jan 2026, ~$100K). 462,000 USDT confirmed stolen. Root cause officially under investigation; reported attack vector is MFA bypass ("Hacker bypassed MFA and drained user funds in 2 min"). Jan incident drained WLD/USD1/BNB/BERA across World Chain, BSC, Berachain, zkSync → ETH → BTC via THORChain, suggesting private key or session credential compromise enabling multi-chain sweep.  
  Vector mapping (tentative): **B15 Key Compromise / Session Credential Theft**. Full vector pending mechanism confirmation.  
  Note: "DeFAI" wallet integrates AI intent layer with on-chain execution — if the session layer controls signing authority, AI prompt-injection (B29) or credential theft may be amplified path.  
  Source: https://hacked.slowmist.io/ | https://x.com/HoldstationW/status/2026487570751008932

- **2026-02-27 — Stake Nova (Solana)** — Unchecked validation in `RedeemNovaSol()` was flash-loan-amplified to drain protocol liquidity (~$2.39M).  
  Vector mapping: **A2 Flash Loan + Price/Path Manipulation**, **A10 Logic Bug**.  
  Source: https://hacked.slowmist.io/

- **2026-02-26 — FOOMCASH** — Copycat exploit abused zkSNARK verification-key/configuration drift, enabling forged-proof acceptance and ~$2.26M drain.  
  Vector mapping: **A38 ZK Verifier Key Misbinding / Proof-Parameter Drift**.  
  Source: https://hacked.slowmist.io/ | https://www.cryptotimes.io/2026/02/26/foomcash-loses-2-26m-in-copycat-zksnark-exploit/

- **2026-02-22 — YieldBlox (Stellar)** — Attacker manipulated thin-liquidity collateral valuation, then borrowed against inflated oracle-derived value and drained ~$10.97M.  
  Vector mapping: **A3 Oracle Manipulation**.  
  Source: https://rekt.news/yieldblox-rekt

- **2026-02-21 — IoTeX ioTube bridge** — Validator private-key compromise granted admin control and drained assets (~$4.4M).  
  Vector mapping: **B15 Key Compromise**.  
  Source: https://hacked.slowmist.io/

- **2026-02-18 — Moonwell** — Oracle configuration error treated a cbETH/ETH ratio as USD, triggering liquidations and ~$1.78M bad debt.  
  Vector mapping: **A3 Oracle Manipulation**, **A10 Logic Bug**.  
  Source: https://hacked.slowmist.io/

- **2026-02-02 — CrossCurve (formerly EYWA) bridge (Multi-chain — Arbitrum primary)** — CrossCurve's cross-chain bridge protocol was attacked via a gateway verification bypass in the `ReceiverAxelar` contract. The `expressExecute` function had no `onlyGateway` caller check — any address could call it with fabricated cross-chain message payloads. Attacker directly called the receiver function (bypassing the Axelar relay entirely), triggering unauthorized token unlocks on the `PortalV2` contract across multiple networks. ~$3M drained; most activity on Arbitrum, converting stolen tokens to WETH via CoW Protocol. QuillAudits post-mortem confirmed access control was the root cause.
  Vector mapping: **A48 Unguarded Cross-Chain Receiver Function** (NEW), **A4 Access Control**.
  Source: https://www.scworld.com/brief/crosscurve-bridge-loses-3-million-in-smart-contract-exploit | https://thecyberexpress.com/crosscurve-bridge-3m-cyberattack/ | https://quillaudits.medium.com/crosscurve-1-4m-exploit-c2ef752c4e84

- **2026-02-23 — WLFI USD1** — Co-founder account compromise + coordinated social-engineering/FUD attempt; no confirmed loss reported.  
  Vector mapping: **B15 Key Compromise / Social Engineering**.  
  Source: https://hacked.slowmist.io/

- **2026-01-31 — Step Finance (Solana)** — Executive device(s) compromised via phishing ("well-known attack vector"). Stake authorization transferred to attacker wallet; 261,854 SOL (~$27.3M) unstaked and drained in 90 minutes. Smart contracts audited and bug-bounty covered — none of it mattered. $4.7M recovered via Token-22 freeze. STEP token down 93%.  
  Vector mapping: **B33 OpSec & Key Management / Stake Authority Hijack**.  
  Source: https://rekt.news/step-finance-rekt | https://x.com/StepFinance_/status/2018379876642804213

- **2026-01-21 — Saga / SagaEVM (Cosmos EVM)** — Helper contract crafted custom IBC precompile messages mimicking collateral deposits. Bridge accepted forged payloads with no source-chain verification → $7M Saga Dollar minted from thin air → converted to 2,000+ ETH on Ethereum. Root cause in Ethermint codebase; multiple EVM chains in blast radius. Depeg -25% to $0.75.  
  Vector mapping: **A32 Cross-Chain Bridge Message Forgery**.  
  Source: https://rekt.news/saga-rekt | https://x.com/cosmoslabs_io/status/2014428829423706156

- **2026-02 — YO Protocol** — Vault operator submitted a $3.84M swap with broken/zeroed slippage parameters; $3.71M lost to unfavorable routing. Team backstopped and delayed disclosure 2 days.  
  Vector mapping: **B35 Keeper Parameter Misconfiguration**.  
  Source: https://rekt.news/yo-protocols-slippage-bomb

- **2026-02 — Makina Protocol** — Flash loan used to manipulate a permissionless oracle feeding a DeFi protocol; $4.13M extracted. MEV bots front-ran attacker and captured most of the stolen funds.  
  Vector mapping: **A2 Flash Loan + Price Manipulation**, **A3 Oracle Manipulation**.  
  Source: https://rekt.news/makina-rekt

- **2026-03-04 — Sillytuna (Ethereum — Address Poisoning + Physical Coercion)** — Long-time on-chain whale "Sillytuna" lost 23,596,293 aEthUSDC (~$24M) via a two-phase attack. Phase 1 (digital): Attacker identified target from public on-chain footprint, generated a vanity look-alike wallet address (matching first/last 4–6 chars of victim's regular counterpart), and sent dust transactions to poison the victim's transaction history. When victim initiated a large transfer, they copied the look-alike address from recent transaction history. Phase 2 (physical): Reporting indicates physical coercion was also involved, preventing the victim from recovering or blocking the transaction. Funds transferred to attacker address (0x6fef…a246032); PeckShield flagged the on-chain movement in real time. Funds subsequently laundered to Monero. No smart contract vulnerability involved — all on-chain transactions were cryptographically valid. Represents the highest-profile confirmed address poisoning incident to date.
  Vector mapping: **B53 Address Poisoning + Physical Coercion Hybrid Attack** (new vector).
  Source: https://finance.yahoo.com/news/crypto-influencer-sillytuna-loses-24m-071842352.html | https://en.spaziocrypto.com/hack/sillytuna-24-million-stolen-with-address-poisoning/

- **2026-03-10 — Aave Protocol (Ethereum) — wstETH CAPO Oracle Misconfiguration** — $27.78M in healthy wstETH positions liquidated with NO attacker. Chaos Labs' Edge Risk engine pushed a single parameter update setting the CAPO anti-manipulation cap for wstETH 2.85% below market rate. AgentHub executed it one block later. Aave's liquidation engine acted on the mispriced data, liquidating 34 accounts holding 10,938 wstETH in one block. No exploit code. No compromised keys. The protocol's own anti-manipulation oracle system became the attack surface. Aave committed full reimbursement; full post-mortem published.
  Vector mapping: **B49 Risk-Oracle Anti-Manipulation Guard Misconfiguration (NEW)**.
  Source: https://rekt.news/aave-rekt | https://governance.aave.com/t/post-mortem-exchange-rate-misallignment-on-wsteth-core-and-prime-instances/24269

- **2026-03-15 — Venus Protocol Rekt4 (BNB Chain)** — $3.7M extracted, $2.15M bad debt. Attacker spent 9 months quietly accumulating 84% of Venus Protocol's supply cap for the Thena (THE) token, then executed a donation attack to bypass the supply cap entirely. Used Mango-style price manipulation against thin liquidity via recursive borrow. $5.07M in extracted assets; attacker likely net negative on-chain. Venus Protocol's Code4rena 2023 audit had explicitly flagged this donation/supply-cap pattern — team responded "supported behavior with no negative side effects" and dismissed the finding.
  Vector mapping: **A73 Long-Horizon Collateral Dominance + Donation Supply-Cap Bypass (NEW)**, **A2 Flash Loan + Price Manipulation**, **B42 Audit Severity Miscalibration**.
  Source: https://rekt.news/venus-protocol-rekt4 | https://community.venus.io/t/the-market-incident-post-mortem/5712

- **2026-03-22 — Resolv Labs USR Stablecoin (Ethereum + multi-DEX)** — ~$25M realized loss; ~$80M unbacked USR tokens minted. Compromised SERVICE_ROLE private key (single EOA with direct mint authority) + absent on-chain mint amount validation. Attacker used ~$150K USDC to call `requestSwap/completeSwap` and mint 80M USR (400–500× collateral). USR depegged from $1.00 to $0.025 (Curve pools), partial recovery to $0.40–0.80. Underlying $141M collateral intact. KyberSwap blocked exploiter wallets. Protocols (Morpho, Fluid, Euler) disabled USR collateral. Recovery: Resolv paused operations, planned allowlisted redemptions.
  Vector mapping: **A72 Privileged Minter EOA Key Compromise + Absent On-Chain Mint Cap (NEW)**, **B15 Key Compromise**.
  Source: https://www.cryptotimes.io/2026/03/22/usr-stablecoin-breaks-down-after-critical-80m-exploit/ | PeckShield/Cyvers incident analysis

- **2026-03-22 (Chainalysis detail, published 2026-03-25) — Resolv Labs USR — Cloud KMS Infrastructure Angle** — Chainalysis post-mortem reveals the attack path was specifically through AWS Key Management Service (AWS KMS): attacker compromised AWS IAM credentials that held permission to call `kms:Sign`, producing valid signatures for `requestSwap/completeSwap` without physically extracting the private key. Despite 18 independent security audits, the architectural gap (absent on-chain mint caps) was never flagged because cloud infrastructure security is almost never in audit scope for smart contract reviews. Key lesson: Cloud HSM/KMS does not create an on-chain trust boundary — IAM credential compromise = signing authority compromise.
  Vector mapping: **A72 (2026-03-26 reinforcement)**, **META-22 Cloud KMS Trust Boundary Collapse**.
  Source: https://www.crowdfundinsider.com/2026/03/268381-chainalysis-provides-insights-after-resolv-hack-highlights-defi-security-risks/

- **2026-03-12 — AM/USDT Pool (BNB Chain — Burn Reserve Manipulation + Flash Loan)** — The AM/USDT liquidity pool on BNB Smart Chain was drained for approximately $131,000 via a burn mechanism exploit. Attack mechanism: (1) flash-borrow AM tokens, (2) manipulate `toBurnAmount` parameter in the AM token's burn logic — a value that should be protocol-controlled was accessible or injectable by the attacker, (3) trigger the burn function AFTER manually adjusting the AM token balance in the pool (via direct transfer or exploiting the burn path), (4) the burn action drove AM reserves to an artificially low level, (5) attacker sold AM back to the pool at the now-inflated price to realize profit, (6) repaid flash loan. Detected and reported by BlockSec Phalcon monitoring on March 12, 2026.
  **Root cause**: The `toBurnAmount` value in the burn function was accessible or injectable by an external caller (or derivable from the current balance state). The burn logic did not guard against the reserve-manipulation sequence: direct-transfer → burn → sell-at-inflated-price. Same structural class as SOF/LAXO (Feb 2026, A41) but without a fee-exempt transfer path; this variant achieved reserve drain through burn-sequencing alone.
  **Distinction from A40 (ERC4626 Share-Price Donation)**: A40 inflates a vault's `totalAssets` ratio to affect share price. This AM/USDT attack deflates pool reserves via burn to inflate the AMM spot price.
  Vector mapping: **A41 Burn-Path Fee-Exempt Flash Loan Amplification** (reinforcement — burn-sequencing-only sub-pattern without fee-exempt path; same class as SOF/LAXO).
  Source: https://x.com/Phalcon_xyz/status/2031957703451688970 | https://hacked.slowmist.io/

- **2026-03-12 — Aave/CoWSwap $50M Price Impact (Ethereum — DEX Aggregator Solver Race-to-Minimum + Thin-Pool Routing)** — A whale executing a $50M collateral rotation (aEthUSDT → aEthAAVE) via Aave's interface suffered a near-total loss through catastrophic price impact, not an exploit. Sequence: (1) user initiated collateral swap on Aave interface on mobile, (2) Aave's interface routed through CoW Protocol (CoWSwap), (3) a CoW solver found a valid path: burn aEthUSDT → withdraw 50.4M USDT from Aave → swap to 17,957 WETH via Uniswap V3 (clean leg) → swap all WETH into AAVE via SushiSwap AAVE/WETH pool with only ~$73K liquidity, (4) $50M WETH entered a $73K pool (1,017× pool reserve), (5) user received 327 AAVE (~$36K). Two interface warnings appeared; user confirmed both. MEV bots extracted the arbitrage opportunity "in the next block." Protocol: no contract failure, no exploit, no attacker. Full fee refund announced. Aave governance debated ("Aave Shield") adding a >25% price impact block. A DefiLlama tool would have caught this in simulation.
  **Root cause**: CoW solver optimization objective ("find a valid path") does not include a minimum output-value sanity check relative to the trade size. The solver is incentivized to find a valid path, not necessarily the best-priced one. The interface's warnings required confirmation but did not block the trade. Result: the dark forest (MEV bots) harvested the arbitrage profit created by the 1,017× pool-imbalance trade.
  **Why distinct from A8 (Front-running/Sandwich)**: A8 is an active attacker manipulation. This event had no attacker — the loss occurred from the solver's routing decision itself. MEV extraction was a passive consequence, not the mechanism.
  Vector mapping: **A59 DEX Aggregator Solver Race-to-Minimum / Interface-Mediated Thin-Pool Routing Loss** (confirmation; A59 was added 2026-03-23 based on this incident).
  Source: https://rekt.news/price-impact-kills | https://decrypt.co/360961/crypto-trader-loses-nearly-50m-aave-trade-600k-fee-refund | https://x.com/Ehsan1579/status/2032212032901276055

- **2026-03-24 — LiteLLM PyPI Supply Chain Attack (Python Ecosystem)** — Malicious litellm 1.82.7 and 1.82.8 published to PyPI with backdoored `litellm_init.pth` file. Attacker bypassed normal GitHub release process; no corresponding git tag. Malicious `.pth` executes on every Python interpreter startup, harvesting SSH keys, `.env`, AWS/GCP/Azure credentials, Kubernetes configs, database passwords, `.gitconfig`, shell history, crypto wallets. Exfiltrates via encrypted tarball to `models.litellm.cloud`. If K8s token present: reads ALL cluster secrets across namespaces, deploys alpine pod with host filesystem mount and persistent backdoor at `/root/.config/sysmon/sysmon.py`. Maintainer's GitHub (krishdholakia) likely fully compromised; public issue #24512 flooded with bot comments. PyPI versions yanked. ~47,000+ users potentially affected.
  Vector mapping: **B73 Python AI Tooling Supply Chain (NEW — added 2026-04-01)**.
  Source: https://futuresearch.ai/blog/litellm-pypi-supply-chain-attack/ | https://docs.litellm.ai/blog/security-update-march-2026 | https://x.com/im23pds/status/2036599387267428713

- **2026-03 (ongoing) — GlassWorm Campaign Wave 5 (Multi-Registry Supply Chain + Solana Blockchain C2)** — Largest GlassWorm expansion yet: 433 compromised components (200 GitHub Python repos, 151 JS/TS repos, 72 VSCode/OpenVSX extensions, 10 npm packages). Attack chain: compromised GitHub account → force-push malicious commits with invisible Unicode → publishes malicious packages → victim's Node.js runtime downloads payload → JavaScript info-stealer runs. NEW: Solana blockchain used as C2 dead drop — queries Solana RPC every 5 seconds for new command instructions embedded as transaction memos. Two known Solana wallet addresses as dead-drop C2 locations. Targets crypto wallets, SSH keys, credentials, browser data. Affects macOS via trojanized Trezor/Ledger clients and fake browser extensions. Between Nov 27 2025 and Mar 13 2026: 50+ C2 update transactions observed on Solana.
  Vector mapping: **B74 GlassWorm Wave 5 — Solana Blockchain C2 + Developer Tool Supply Chain (NEW — added 2026-04-01)**.
  Source: https://thehackernews.com/2026/03/glassworm-malware-uses-solana-dead.html | https://www.bleepingcomputer.com/news/security/glassworm-malware-hits-400-plus-code-repos-on-github-npm-vscode-openvsx/ | https://socprime.com/active-threats/glassworm-hides-a-rat-inside-a-malicious-chrome-extension/

- **2026-03-27 — BSC Stake Contract Oracle Manipulation ($133K)** — BlockSec Phalcon detected $133K loss from an unknown contract on BSC. Attacker exploited a spot price dependency vulnerability in the Stake contract. By manipulating the price of TUR in the TUR-NOBEL pool and subsequently staking TUR, the attacker triggered reward calculations based on the artificially inflated price, then claimed amplified rewards via a referral account, ultimately swapping stolen TUR for USDT.
  Vector mapping: **A3 Oracle Manipulation (fresh variant — BSC spot price dependency)**.
  Source: https://x.com/Phalcon_xyz/status/2037245722454876304

- **2026-03-26 — Moonwell Moonriver Governance Attack ($1.08M at risk, $0 lost)** — Unknown attacker spent ~$1,808 to acquire 40M MFAM governance tokens, submitted malicious proposal to transfer admin control of 7 lending markets, comptroller, and oracle to attacker-controlled contract. Initial vote passed quorum in 11 minutes. Community counter-mobilized; "No" votes eventually prevailed. Represents low-cost, rapid-quorum governance attack on low-liquidity DeFi protocol.
  Vector mapping: **A92 Low-Cost Governance Attack with Rapid Quorum Exploitation** (added 2026-03-31 daily sweep).
  Source: https://www.theblock.co/post/395272/moonwell-governance-attack

- **2026-03-30 — RUSTSEC-2026-0078: intaglio Symbol Confusion (Rust Ecosystem)** — Symbol confusion after hasher panic in intaglio interners. When a hasher panics during interning operations, internal state corrupts causing incorrect symbol-to-index lookup. Patched in >=1.13.3. Not in Microstable Cargo.lock — tracked for Rust ecosystem awareness.
  Vector mapping: **B75 intaglio Symbol Confusion (NEW — added 2026-04-01)**.
  Source: https://rustsec.org/advisories/RUSTSEC-2026-0078.html | https://github.com/artichoke/intaglio/issues/359

- **2026-03-31 — Steakhouse Financial DNS Hijack via OVH Cloud Social Engineering ($0 loss)** — Phone-based social engineering attack against OVH Cloud provider. Attacker modified DNS A records to malicious IP, attempted 5-day domain transfer. All vaults and smart contracts not affected; depositor funds safe. Frontend compromised; vaults accessible directly via Morpho. DNS records reverted.
  Vector mapping: **B57 Third-Party Signing Interface Supply Chain Attack** (DNS-level variant).
  Source: https://x.com/SteakhouseFi/status/2038714374592852085

- **2026-04-01 — Drift Protocol Exploit (~$285M, Solana)** — Superseded by confirmed postmortem entry above (see 2026-04-01 Drift Protocol durable nonce section). Mechanism confirmed as durable nonce + pre-signed multisig admin takeover (A52/A105/A106/B77). No smart contract bug involved.
  Vector mapping: **A52, A105, A106, B77** (fully confirmed).
  Source: quillaudits.com, smartcontractshacking.com, stratiumsol.com (all 2026-04-09 confirmed)

- **2026-04-01 (est.) — Loopscale (Bridgesplit) $5.8M Exploit (Solana)** — Loopscale launched April 10, 2026 as an order-book based lending platform ($4.25M VC-backed: Solana Labs + Coinbase Ventures). Exploit drained $5.8M from USDC and SOL vaults via RateX-based collateral pricing manipulation. Root cause: vulnerability in the protocol's RateX pricing engine that diverged from actual market prices without Pyth sanity gates, enabling undercollateralized loan extraction. Team halted lending; phased restoration of repayments/top-ups/loops. Second audit by Sec3 announced.
  Vector mapping: **A93 RateX-Based Order-Book Lending Collateral Pricing Oracle Manipulation** (NEW VECTOR, 2026-04-02 daily cycle).
  Source: https://cryptodamus.io/en/articles/news/loopscale-hack-unpacking-the-5-8m-solana-defi-exploit-its-lessons | https://blocknews.com/solana-defi-platform-loopscale-suffers-5-8m-exploit-here-is-what-happened/

- **2026-03-31 — Arf X Account Compromise ($0 loss)** — Huma Finance warned that partner Arf's official X account (@arf_one) was compromised. No direct protocol fund loss. Represents ongoing social media account compromise trend targeting DeFi protocol partner ecosystems.
  Vector mapping: **B53 Address/Account Poisoning** (social media variant).
  Source: https://x.com/humafinance/status/2038810915802611834

---

## Q3 2026 Incident Additions (2026-08-13 daily evolution)

- **2026-07-06 — BonkDAO Governance Attack ($20M, Solana)** — Attacker spent ~$4M to buy BONK tokens on the open market, accumulated sufficient voting power, and passed malicious governance proposal BIP-76 to transfer ~$20M BONK from treasury to attacker-controlled wallets. No smart contract exploit — used the DAO's own voting system. No flash loan required.
  Vector mapping: **C23 Governance Attack** (real-capital treasury arbitrage variant — flash-loan defenses irrelevant when treasury value >> cost of acquiring voting tokens).
  Source: SlowMist Hacked (`hacked.slowmist.io/?c=Solana`)

- **2026-07-16 — DefiTuna Lending Exploit ($580K, Solana)** — Solana-based DeFi protocol DefiTuna's lending pools were exploited by an attacker who drained ~$580K, creating a matching deficit in the USDC lending pool. Attack vector identified and patched.
  Vector mapping: **A144 Positive Collateral Truncated to Zero → Empty-Position Solvency Fail-Open** (already tracked in attack matrix at line ~11308).
  Source: SlowMist Hacked, CertiK analysis.

- **2026-07-21 — FlashTrade Unauthorized Withdrawal ($98K, Solana)** — Solana perps protocol FlashTrade detected an unauthorized $98K withdrawal from its ephemeral instance. Withdrawal batching and monitoring system enabled quick detection and containment. Team covered the full amount.
  Vector mapping: **Operational security — ephemeral instance compromise** (method unknown, contained quickly).
  Source: SlowMist Hacked (`hacked.slowmist.io/?c=Solana`)

- **2026-08-04 — ChainDrop npm Worm (453+ packages, supply chain)** — Self-propagating npm supply chain worm compromised 453+ packages (~2B weekly downloads). Worm steals npm/GitHub/cloud credentials, scrapes GitHub Actions runner memory for OIDC tokens, self-replicates via stolen publishing tokens, uses Ethereum smart contract for C2 domain resolution, generates valid Sigstore provenance, and persists via VS Code/Claude Code configuration hooks. Second major wave after GlassWorm (March 2026).
  Vector mapping: **D28 Supply Chain** (reinforced) + **B95 NEW** (blockchain-based C2 / valid-provenance bypass / AI-tool persistence).
  Sources: Unit 42 (`unit42.paloaltonetworks.com/chaindrop-npm-worm-analysis/`), Microsoft Security Blog, Elastic Security Labs, Datadog Security Labs.

- **2026-08-04 — Coldcard Hardware Wallet Exploit ($130M+, Bitcoin)** — Security vulnerability in Coldcard hardware wallets (Mk3+) allowed attackers to drain Bitcoin from offline hardware wallets. RNG bug generated seeds with only ~40-72 bits entropy instead of 128 bits. Attackers brute-forced predictable private keys offline. Undetected for 5+ years.
  Vector mapping: **B15 Key/Theft + META-73** (vacuous-verification in cryptographic implementation — code reviewed but output entropy never statistically validated). Already reinforced twice in attack matrix.
  Source: TechCrunch (`techcrunch.com/2026/08/04/hackers-steal-over-130-million-by-exploiting-bug-in-offline-hardware-wallets/`), GLXY Research.

---

## Q3 2026 Incident Additions (2026-08-15 daily evolution)

- **2026-08-18 — Maya Protocol Six-Bug Chained Exploit (~48.87M CACAO / ~20.83 BTC, ~$1.7M, network halted, CACAO −89%)** — Attacker chained six edge-case bugs across Trade Account handling, outbound processing, and pool math: a **fabricated theft/anomaly alert** triggered an **uncapped slash-subsidy payout** (~49.45M CACAO) into a pool holding ~0.11 LINK, inflating LP accounting; the attacker then removed liquidity and claimed **99.93% of the pool**.
  Vector mapping: **A149 NEW (2026-08-23)** — Uncapped Safety-Subsidy Payout / False-Anomaly Compensation Inflation. Code-level mechanism published (SlowMist + Defimon/SigIntZero technical coverage); admission satisfied.
  Sources: https://hacked.slowmist.io/ | https://x.com/AaluxxMyth/status/2089792721086996703 | https://defimon.xyz/blog/maya-protocol-hack-august-2026 | https://sigintzero.com/blog/maya-protocol-1-7m-uncapped-slash-subsidy

- **2026-08-11/12 — Harmony Protocol Unauthorized Mint (~4B ONE initially; reconstructed ~3.01T ONE; $3.2M cash-out estimate; Solana-unrelated L1)** — [Updated 2026-08-23] Deferred matrix admission **closed**: rekt.news `harmony-rekt2` + Harmony's 08-17 trace + fix PR `harmony#5101` publish the code-level path — **legacy cross-shard verification carried unauthenticated proof fields, letting old receipts replay and credit ONE without a source debit**. One wallet attempted 534 transfers × 5B ONE in 106 seconds (477 succeeded = 2.385T ONE). Supply masking (`totalSupply` endpoint never reflected forged issuance) delayed detection; rollback plan pins Shard 0 @ 92,730,034 / Shard 1 @ 94,978,278.
  Vector mapping: **A32 reinforcement (2026-08-23)** — credit authorized by message-shape recognition instead of inbound-value conservation + freshness (same class as Coreum fake-deposit). External researcher (Juiceberg) flagged the mint before the team.
  Sources: https://rekt.news/harmony-rekt2 | https://x.com/harmonyprotocol/status/2089280253701324989 | https://github.com/harmony-one/harmony/pull/5101 | https://x.com/the_juice_berg/status/2087353885765620127 | https://hacked.slowmist.io/en/

- **2026-08-09 — Coreum Bridge Fake Deposit (~200K XRP, ~$200K)** — Attacker self-transferred the bridge's own wrapped tokens with valid memos; relayer deposit-verification authorized real XRP withdrawals. 94 multisig transactions over 97 minutes.
  Vector mapping: **A32 reinforcement (NEW 2026-08-15)** — deposit verification by pattern recognition instead of inbound-value conservation.
  Source: https://x.com/txEcosystem/status/2087269579190046895

- **2026-08-09 — Oraichain EVM Cross-Chain Transfer Path (unauthorized ORAI mint, loss contained)** — Vulnerability in EVM cross-chain transfer path enabled unauthorized ORAI minting; network halted 04:00 UTC, bridges restricted, unauthorized balances to be burned and supply reconciled.
  Vector mapping: **A32 reinforcement (NEW 2026-08-15)** — EVM-lane mint authorization gap; halt→freeze→burn-and-reconcile containment playbook.
  Source: https://x.com/oraichain/status/2086774707882451012

- **2026-08-09 — Coinsbuy Exchange Drain ($8.07M, TRON + Ethereum; [timeline closure 2026-08-31])** — B2B crypto payment processor wallets drained across two chains in under an hour; 5-USDT TRON test transaction first, then parallel sweep; laundering via FixedFloat/ChangeNOW toward Monero. Ten drained wallets were **refilled (~$3.93M across seven deposits) within 10–12 hours by Coinsbuy-linked funding addresses — before the operator's first public statement (Aug 10)** — while no attack path, affected control layer, or independent remediation evidence was ever disclosed. Twitter dormant since 2020; Panama-incorporated.
  Vector mapping: **B15/META-74 reinforcement (2026-08-31)** — operational key/infrastructure compromise at a centralized multi-chain processor; the pre-statement refill (reserves spent before root cause established) adds an incident-response theater sub-pattern: cosmetic made-whole flows substituting for disclosed root cause.
  Source: https://rekt.news/coinsbuy-rekt | https://x.com/BlockWatchdog/status/2086693306851840323

- **2026-08-06 — RRWallet / CryptoJS Weak RNG (~$2M, CVE-2026-71851 "Ill Bloom")** — Coinspect disclosed RRWallet seed phrases generated with weak CryptoJS RNG; keys predictable; at least one user lost ~$2M.
  Vector mapping: **B15 reinforcement (NEW 2026-08-15)** — client-library RNG entropy insufficiency; Coldcard/META-73 vacuous-verification gap in the web-wallet domain.
  Source: https://x.com/coinspect/status/2085430121670811898

- **2026-08-06 — Unistreets LaunchpadFactoryAuto Calldata Injection (~$17.75K, Ethereum)** — Factory custodied all launched tokens' Uniswap V4 LP NFTs; attacker injected `setApprovalForAll` via arbitrary calldata and burned LP positions, draining liquidity.
  Vector mapping: **A4 reinforcement (NEW 2026-08-15)** — custodial aggregator + calldata passthrough = approval-injection drain lane.
  Source: https://x.com/unistreetapp/status/2085225140690751793

- **2026-07-23 — VerusCoin Ethereum Bridge Second Exploit (~$7.54M, backfill)** — Same bridge, different gap in the same trust boundary as the May A125 incident. `checkExportAndTransfers` never validated `totalamounts`/`totalfees`/`totalburned`/CTxOut `nValue` nor prior-outpoint backing; attacker committed to attacker-payable transfer list with attacker-chosen hash; all notary proofs and Merkle paths genuine. May patch `checkCCEValues` held — sibling function with same missing conservation semantics.
  Vector mapping: **A125 reinforcement (NEW 2026-08-15)** — postmortem fixed the found function, not the class; every proof→release conversion path needs conservation regression tests.
  Source: https://rekt.news/veruscoin-rekt | https://x.com/SlowMist_Team/status/2080192064478724299

---

## Q3 2026 Incident Additions (2026-08-18 daily evolution)

- **2026-08-15 — FoxMarket (BSC — flash-loan spot-quote manipulation with valuation-snapshot fixation)** — `FoxLpBondsPool.stake()` computed and fixed `_stakeAmount` from a manipulable Pancake AMM spot quote **before** the attacker's large USDT→Fox swap. Flash loans skewed pair reserves; post-swap `addLiquidity` ran at a mismatched ratio; `Treasury.lpBonds()` trusted the stale fixed snapshot; the protocol minted excess Fox tokens and paid inviter rewards to an attacker-controlled address, which were sold back into the pair in the same transaction. Loss ~$118.7K.
  Vector mapping: **A2 reinforcement (NEW 2026-08-18)** — valuation-snapshot fixation TOCTOU: a stored AMM-derived valuation remains the issuance basis after the underlying reserves mutate in the same transaction. Not a new primitive (A2 family), but a distinct failure mode from live-spot reads: persistence of the snapshot across manipulation. Defense: recompute valuation at the consuming instruction or bind snapshot validity to a reserve-state hash/nonce.
  Source: https://x.com/SlowMist_Team/status/2089196291800908164 | https://hacked.slowmist.io/

## Q3 2026 Incident Additions (2026-08-25 daily evolution)

- **2026-08-23 — Solend (low-liquidity pools, oracle manipulation)** — REKT Hub summarized a pricing discrepancy on low-liquidity pools that bots exploited instantly, with about **$2.1M** loss. This is the familiar thin-market / stale-price class: a pricing source too shallow to resist immediate adversarial flow.
  Vector mapping: **A3 reinforcement** — low-liquidity market pricing becomes attack authority before a sanity gate can react.
  Source: https://hub.rekt.news/

- **2026-08-23 — Term Finance Strategy Vaults (Ethereum, governance exploit)** — The attacker acquired majority voting power, passed malicious proposals to disable the timelock, and drained about **2,843 ETH** plus **1.68M USDC** (later swapped to DAI), for roughly **$8.5M** lost.
  Vector mapping: **C23 Governance Attack** — real-capital vote acquisition plus timelock removal, no flash-loan requirement.
  Source: https://hacked.slowmist.io/

- **2026-08-23 — Arrakis V1 / G-UNI ENS-WETH vault (flashloan price manipulation)** — The attacker flash-loaned **1,800 WETH**, skewed Uniswap V3 spot price, minted vault shares at the distorted valuation, restored price, and burned the shares for a richer token mix. Root cause: `mint()` / `burn()` trusted `pool.slot0()` without TWAP or deviation guard.
  Vector mapping: **A2 reinforcement** — flash-loan-amplified mint/burn valuation from live spot pricing.
  Source: https://hacked.slowmist.io/?c=ETH

- **2026-08-23 — warp.green bridge (Chia-side Chialisp puzzle exploit)** — The attacker minted worthless CAT tokens, presented them as burned wUSDC, obtained validator signatures, and drained about **$93K USDC** from the Base and Ethereum bridge contracts before converting the proceeds to ETH.
  Vector mapping: **A32 reinforcement** — bridge proof/verification accepted forged burn semantics as if they were real source-side value movement.
  Source: https://hacked.slowmist.io/

## Q3 2026 Incident Additions (2026-08-30 daily evolution)

- **2026-08-28 — Avici / Rain Card Contract (Solana, multi-tenant neobank infra)** — Attackers exploited an **outdated version of Rain's Solana card contract** still live with real user balances. **Crafted signature bundles** were accepted as authorization for the privileged **`AddCollateralAdmin`** instruction, granting collateral-admin rights; subsequent withdrawals drained **$500,859.22 from 1,685 Avici users**. Cross-tenant exposure >$1M (useTria, Solayer Pay, etherfi cash also affected — one shared instance served many brands). Self-custodial wallets unaffected; contract upgraded across all programs; refunds promised. Proceeds bridged via deBridge → ETH → Tornado Cash.
  Vector mapping: **B101 NEW (2026-08-30)** — signature-bundle privilege grant via version-skewed multi-tenant contract. Instruction-level path confirmed by Rain/Avici disclosures; exact signature-validation internals (domain separation vs bundle malleability) pending postmortem.
  Sources: https://hacked.slowmist.io/ | https://x.com/avici/status/2093439613201482068 | https://x.com/WuBlockchain/status/2093466503454826698 | https://thedefiant.io/news/hacks/attacker-drains-more-than-usd1-million-from-avici-users-in-live-solana-neobank-attack

- **2026-08-27 — Moonwell (Base, $8.79M, price manipulation)** — Attacker inflated the price of low-liquidity token **MAMO**, posted it as collateral, and borrowed real assets (cbBTC, USDC) from mCBTC/mUSDC markets. Blockaid initially reported ~$4M, later revised to ~$8.79M observed outflows.
  Vector mapping: **A2/A3 family reinforcement** — low-liquidity collateral price inflation → borrow real assets; third Moonwell incident of 2026 (Feb oracle wiring, Mar governance attempt, Aug collateral admission) — the recurring lesson is collateral-admission review, not oracle code alone.
  Source: https://hacked.slowmist.io/ | https://x.com/blockaid_/status/2092914508666753081

- **2026-08-25 — CometDEX (Stellar, $717,518.92, accounting corruption)** — An accounting bug allowed **same-asset swaps (USDC→USDC)** through the BLND-USDC pool, corrupting reserve calculations; attacker used Blend-pool flash loans and repeated the cycle ~36 times to extract excess funds.
  Vector mapping: **A2-family reinforcement (reserve-accounting conservation)** — same-asset swap is a novel *trigger* for the classic "pool math reads corrupted reserves" class: swaps that conservatively should be no-ops (asset→same asset) must be structurally rejected or reserve math breaks.
  Source: https://hacked.slowmist.io/ | https://x.com/blend_capital/status/2092288347766984713

- **2026-08-25 — Enjin Legacy ERC-1155 (Ethereum, ~$162K, proxy takeover)** — **Storage-layout mismatch in delegatecall adapters plus an unprotected `initialize`** let the attacker take over the Managed Delegate Proxy, register a malicious adapter, transfer NFTs from ~52 wallets without approval, and melt them to redeem backing ENJ from the reserve (~5.24M ENJ).
  Vector mapping: EVM proxy/initialization family reinforcement (unprotected initializer + storage-collision adapter) — class well-covered by existing EVM vectors; entry recorded for timeline completeness.
  Source: https://hacked.slowmist.io/ | https://x.com/SlowMist_Team/status/2092455321654694355

- **2026-08-26 — FH Token (BSC, ~$20K, token logic)** — `_transfer`/`isSell` burn-accounting flaw enabled repeated buy-sell pool drainage. Minor; timeline completeness only.
  Source: https://x.com/TenArmorAlert/status/2092427353456812207

- **2026-08-23 — Term Finance (mechanics deepening)** — C23 reinforcement expanded with rekt.news postmortem detail: voting power was an **opt-in wrapper** (Aragon TokenVoting) around vault shares with near-zero participation → **~0.5 ETH bought 100% of five USDC vaults' voting supply + 90.7% of the ETH Meta Vault**; funding traced to 2 ETH from Tornado Cash. First executed action zeroed the **Zodiac Delay module** (governance-writable timelock = "the guard guards itself"); then recall funds → attacker strategy → unlimited debt ceiling → drain (2,843 WETH + 1.68M USDC, ~$8.5M, 68% TVL).
  Source: https://rekt.news/term-labs-rekt | https://x.com/0x3b33/status/2091466221602406855 | https://x.com/CDSecurity_io/status/2091869490078183720

- **2026-08-22 — TAC (Cosmos EVM L1, ~$7.5M, shared-precompile drain)** — An attacker used a vulnerability in the **shared Cosmos EVM precompile layer** to drain ~2.985 billion TAC (~$7.5M) from a single account. The team confirmed it was a drain (not a mint; total supply unchanged), the flaw is **not in TAC-specific code**, and the chain was halted at block 24,671,475 with SEAL 911 coordination and a postmortem promised.
  Vector mapping: **A32-family reinforcement (shared-component trust)** — same class as Saga/SagaEVM IBC precompile bypass (2026-01-21): one shared precompile flaw = blast radius across every chain/instance built on the layer. Meta view: feeding evidence for **META-76** — no owner exists for the live instance set dependent on a shared component. *(Added by purple team 2026-08-30 — fell inside the 2026-08-25 sweep window but was missed.)*
  Source: https://hacked.slowmist.io/en/ | https://x.com/SEAL911

- **2026-08-21 — The Sandbox SAND bridge (LayerZero OFT, Base/BNB, ~$675K, config-plane privilege grant)** — The attacker used a **configuration function to gain sole verifier rights** on the SAND cross-chain bridge (LayerZero OFT on Base and BNB Chain), minted large amounts of unbacked SAND, and drained ~14.74M real SAND (~$675K) from the Ethereum vault. Bridging was halted quickly; Ethereum/Polygon assets unaffected.
  Vector mapping: **A32/B15-family reinforcement (trust-config rewrite)** — same class as Stake DAO (2026-05-27, deployer key → LayerZero `setPeer()` rewrite): a configuration surface grants unilateral verifier authority without a second control. Whether the entry lane was a compromised key or an under-protected config function is not yet publicly separated — flag pending postmortem. *(Added by purple team 2026-08-30 — fell inside the 2026-08-25 sweep window but was missed.)*
  Source: https://hacked.slowmist.io/en/

- **2026-08-30 — Tectonic (Cronos, 차입 $120.4M 확정 — 09-14 rekt 딥다이브로 갱신; 최초 보고 $74M)** — Attacker inflated the illiquid governance token **TONIC ~300×** ($5M→$120.4M in 11 minutes), posted it as collateral, and borrowed real assets across **9 markets** from Cronos's largest lending protocol. Cronos **halted the chain and erased 10,961 blocks**, restoring $111.2M to pre-attack state; **$9.19M bridged out before the halt remains unrecovered**. Second incident of the identical class in 4 days (Moonwell MAMO 08-27) — recurring root cause is **collateral admission of the protocol's own low-liquidity governance token**, not oracle code. META note: second executed chain-level rollback of 2026 (after Harmony's planned rollback) — rollback is post-hoc social consensus, not a defense layer.
  Vector mapping: **A2/A3 family reinforcement** — low-liquidity collateral price inflation → borrow real assets; collateral-admission policy is the attack surface (Tectonic entry recorded 2026-09-01, updated 2026-09-15).
  Sources: https://rekt.news/tectonic-rekt | https://x.com/CronosNetwork/status/2097131718948094299 | https://bitquery.io/investigations/tectonic-exploit-120-million
  Sources: https://hacked.slowmist.io/ | https://x.com/PeckShieldAlert/status/2094217367434015065

- **2026-08-20 — MANTRA (Cosmos EVM shared-module cluster, 720,923,967.99 OM ≈ $3.6M; postmortem 2026-08-28)** — Confirmed **dual-vulnerability chain in the Cosmos EVM balance-accounting layer** (GHSA-7g4w-cg88-2cq2): (1) a specially constructed **vesting account** caused an **unsigned-integer underflow** in StateDB balance computation → artificially inflated EVM-side (wrapped) balance; (2) transferring the inflated balance to a **victim account (burn address / genesis multisig)** produced an overflow that wrapped modulo, leaving the attacker holding what the victim lost — 600,000,035.55 OM swept from the null/burn address + 120,923,932.44 OM from a genesis-era multisig across 24 transactions; (3) the attacker's contract, routed through the **staking precompile**, debited MANTRA-managed wallets **without the private keys**. Halt came 14 min after the second unauthorized tx — **94.7% of funds had already reached a single exchange deposit**. Chain resumed after 30h13m; zero funds recovered as of postmortem. Fix PR cosmos/evm#1176 ("guard StateDB balance subtraction against underflow", denomination-aware precompile event parsing) merged in **May** — three months before the exploit, deployment/adoption never caught up. Same cluster hit **Saga (2026-01, ~$7M), TAC (2026-08-26, ~$7.5M), Kii Chain (148.3M KII ≈ $9.7M pre-exploit), Nesa (257.7M NES ≈ $50M bridged to Ethereum; Bubblemaps: slippage cut net profit to ~$60k — rekt writeup https://rekt.news/nesa-rekt), De** in the same week (GHSA-54gx-3cgr-7mfm). *(Nesa/KII rekt numbers backfilled 2026-09-11.)*
  Vector mapping: **B106 NEW (2026-09-01)** — mirrored-ledger balance-conservation break: vesting-account underflow → balance inflation → overflow-wrap victim sweep → precompile keyless debit. Feeds A32/META-76 shared-component topology.
  Sources: https://rekt.news/mantra-rekt | https://x.com/MANTRA_Chain/status/2093288372995543088 | https://github.com/cosmos/security/blob/main/communications/cosmos_evm_GHSA-7g4w-cg88-2cq2_post_mortem.md | https://github.com/cosmos/evm/pull/1176 | https://x.com/Rarma_/status/2090702605853012167

- **2026-08-31 — Aquifer (Solana proprietary AMM, $2,469,729, forged token account + decoy program)** — Attacker deployed an **immutable no-op program** (accepts transfer-shaped instruction, does nothing, returns success) 5 minutes before the attack, created **45 forged 165-byte token accounts** (11 used) each claiming **u64::MAX ≈ 18.4조 USDC** (~2,400× total Solana USDC supply), and routed swaps through Jupiter into Aquifer naming his own program as the **token program for the input leg**. Aquifer read the forged balance for the affordability check (no owner-program verification), paid the output leg via the real Token program, then CPI'd to the decoy which returned success without moving funds — **212 swaps, zero input collected, 18 vaults drained in 40 minutes** ($1.28M USDC, $459K USDT, $184K HYPE, $136K cbBTC + 14 others) while router traffic kept refilling the vaults (5,801 concurrent legit swaps on the USDC store). Proceeds → 24,082 SOL → Ethereum bridge → 1,000.8 ETH (unmoved). Program never patched; venue traffic −99.9%; on-chain whitehat offer posted same day (80% return by 2026-09-03). **Both verification failures were jointly necessary** — either fix alone blocks the exploit. Note: SlowMist Hacked initially classified this as "Wallet Credential Compromise"; full chain-forensic reconstruction (379 attacker txs, Bitquery) proves a program-level dual-verification composite — a documented classification collision (Authority Bias).
  Vector mapping: **A150 NEW (2026-09-02)** — forged-token-account shape-trust read + immutable decoy-program collection (dual-verification composite); A12 major reinforcement.
  Sources: https://bitquery.io/investigations/aquifer-solana-hack-2-5-million | https://hacked.slowmist.io/?c=Solana | https://x.com/DefimonAlerts/status/2094467984030822622

- **2026-08-22 — KiiChain (Cosmos EVM cluster, 148.3M KII ≈ $9.7M pre-exploit, rekt postmortem published ~09-02)** — 18th-and-final known victim wave of the B106 Cosmos EVM cluster (MANTRA 08-20 → TAC/Kii 08-22): attacker repeated one exploit sequence against 18 targets; halt froze 54.4% on-chain, the rest crossed to BNB via Hyperlane and was mostly sold before the incident report was written. **New disclosure-process finding (postmortem)**: KiiChain publicly accused the upstream code owner of **publishing the security fix before giving affected chains timely private notice** — the advisory itself opened the exploitation window in which multiple networks were hit (fix PR merged in May, GHSA published, laggard chains exploited through 08-22). Vector mapping: **B106 cluster + advisory-publication race-window note** — a public fix without a coordinated private-notice/patch window converts downstream deployment lag into attacker time-on-target (feeds B45/A39 dependency-lag family).
  Sources: https://rekt.news/kiichain-rekt | https://x.com/KiiChainio/status/2091721027583709214

- **2026-08-29 — Full Sail / Switchboard (Sui + Aptos/IOTA/Movement, $91K direct from 3 Full Sail vaults, ~$455K broader, feeds halted on 4 chains)** — A vulnerability in **Switchboard's production signing code** let an attacker **add a controlled key that was accepted** as a valid publisher; attacker pushed prices ~100× below market, deposited into Full Sail vaults at distorted values, restored prices, withdrew more than deposited. On IOTA, a $10M/token false price enabled minting ~4.94M unbacked VUSD. Switchboard halted price feeds on Sui, Aptos, IOTA, Movement on 08-29. Vector mapping: **A3 named sub-pattern NEW (2026-09-04): Oracle-Infra Publisher-Key Admission Forgery** — consumer-side binding provides zero protection when the oracle's own key-admission plane is subverted; only secondary-oracle agreement, deviation circuit breakers, and stale→pause fallback survive.
  Sources: https://x.com/FullSailFi/status/2094895938846261466 | https://hacked.slowmist.io/ | https://cryptoticker.io/en/switchboard-oracle-compromise-four-chains/

- **2026-08-31 — Ankr ankrFLOW / MORE Markets (Flow EVM, 15.5M WFLOW drained ≈ $410K spot, ~$246K realized)** — A bug in Ankr's ankrFLOW liquid-staking Solidity contract allowed minting ~8.6M **unbacked ankrFLOW**, which the attacker posted as collateral in MORE Markets' E-mode to drain WFLOW from the lending reserve. Flow Foundation confirmed the root cause was in Ankr's contract — neither Flow EVM nor More Markets had a bug. Vector mapping: **C22 reinforcement (2026-09-04): Collateral Supply-Integrity Dependency** — receipt-asset collateral = external mint-surface trust; same terminal topology as Ankr 2022 aBNBc → Helio. Admission-partial pending Ankr postmortem (root function unpublished).
  Sources: https://x.com/flow_blockchain/status/2094506622429307061 | https://hacked.slowmist.io/ | https://crypto.news/more-markets-suffers-9-3m-wflow-exploit-on-flow-evm/

- **2026-08-31 — Balancer V1 (legacy pools, $234K, rounding/precision)** — Flash-loan compression of WBTC reserves to **1 satoshi** → large BPT mint for dust → proportional exit drained DPI/USDC/WETH/WBTC. Third documented recurrence of the 2023-disclosed rounding class (2023 Immunefi disclosure → 2025-11 composable pools $100M → 2026-08 legacy V1 $234K) — the V1 pools were never in any remediation scope. Vector mapping: **A34 reinforcement (2026-09-04)** — vulnerability-class registry failure is temporal + cross-deployment; legacy deployments need patch-or-freeze-or-deprecate decisions.
  Sources: https://x.com/SlowMist_Team/status/2094272540193722744 | https://hacked.slowmist.io/

- **2026-08-31 — Float Protocol (Uniswap V3 Hypervisor, $28K / 10.71 ETH, timeline-only)** — Flash-loan swaps manipulated the V3 pool **slot0 spot price**; Hypervisor contracts mispriced LP shares with **no TWAP/oracle validation and no slippage protection**; repeated deposit/withdraw at inflated share values. Vector mapping: **A2/A3 classic (slot0 vs TWAP)** — no new mechanism; recorded as timeline-only minor (FH-Token precedent).
  Sources: https://x.com/SlowMist_Team/status/2094373942291026287 | https://hacked.slowmist.io/

- **2026-09-02 — GebProxyActions (Ethereum, $14K)** — DSProxy delegatecall 전용 설계의 proxy-action 헬퍼가 직접 호출을 수락; 피해자의 직접 사용이 `ownsSAFE[safe]=GebProxyActions` 레지스트리 오염 → 공격자 `quitSystem(manager, safe, dst)` 직접 호출로 `safeAllowed` 우회·담보 이탈. Vector: **A70 역변형 강화(2026-09-08)** — 맥락 가정 헬퍼의 out-of-context 호출 레지스트리 오염. Sources: https://x.com/SlowMist_Team/status/2094986310683705835 | https://hacked.slowmist.io/

- **2026-09-04 — Notional Finance V1 Escrow (Ethereum, ~$1.73M)** — free-collateral 평가의 unsafe uint128 cast로 위조 부채 ≈2^128이 0으로 절단, solvency 우회 → 가짜 fCash 민트 → 69,257 DAI + 1,658,524 USDC 인출, ~689.2 ETH 전환 후 Tornado. Vector: **A5 강화(2026-09-08) — cast-narrowing solvency bypass**(산술 오버플로 아닌 변환 축소). Sources: https://x.com/NotionalFinance/status/2095905726094856391 | https://hacked.slowmist.io/

- **2026-09-04 — Vesu (Starknet lending, 총 청구 ~$1.40M — 공격자 부재, 퍼플 09-27 미흡수 백픽·블랙 큐)** — 업스트림 가격평 fault로 Vesu가 의존하는 오라클이 다수 자산 **실제 시세의 약 절반**을 보고 → 이후 **109초** 동안 7개 풀의 차입 포지션 47건이 실재하지 않는 가격으로 청산(허위 청산). 총 청구 $1,395,300(대출자 bad-debt $657K + 차입자 $738K); Vesu Security Council·Starknet Security Council·풀 큐레이터 협조로 **회수율 95%**(사고일 가격 기준 93%, 회수 $1.33M), 큐레이터별 균일 회수 팩터 환불 설계(09-13 환불 블로그). rekt/SlowMist 미노출 — Nostra rekt(09-17) 크레딧 링크로 발견(23일 미흡수). Vector mapping: **A3 강화 후보(2026-09-27, 퍼플 큐 → 블랙 승계) — 하방 방향 oracle fault·즉각 청산 권한**(2026-07-22 42DAO 원칙의 두 번째 실증, Nostra 상방 8,306x의 대칭 쌍둥이; deviation 가드 방향 대칭성 점검 규칙).
  Sources: https://docs.vesu.xyz/blog/2026-09-13-incident-refunds | https://rekt.news/nostra-rekt (크레딧 경유 발견)

- **2026-09-05 — Rocket (perp, $287K)** — 휴면·저유동 perp 시장에서 버너 파산/반대편 가짜 수익 셀프트레이드 → $287K 양성 PnL 인출, 손실 사회화. Vector: **A36 + META-60 강화(2026-09-08) — dormant-market mark-model 추출**. Sources: https://x.com/rcktfoundation/status/2096594778863669498 | https://hacked.slowmist.io/

- **2026-09-05 — Secured Finance (Ethereum lending, ~$104K)** — 플래시론+셀프트레이드로 당신 블록 주문장 평균가 조작, 가짜 lend 포지션을 담보로 승격. 원 공격자 WBTC 대형 시도는 gas 부족 revert, 프론트러너 0.9 WBTC. Vector: **A93 강화(2026-09-08)**. Sources: https://x.com/DefimonAlerts/status/2096855557575458950 | https://hacked.slowmist.io/

- **2026-09-05 — Reddio RedSonic Vault (Ethereum, ~$22.8K)** — 무허가 stETH vault 등록 후 동일 stETH가 ETH/stETH 양 vault 이중 계상 → 플래시론 rsvETH 셰어 인플레이션 → 이중 상환. Vector: **A47 강화(2026-09-08) — 전역 유일 계상 불변식 부재**. Sources: https://x.com/SlowMist_Team/status/2096439593403089077 | https://hacked.slowmist.io/

- **2026-09-05 — Dream Health Chain (BSC, 71,851 USDT)** — 파손 보상 상태기계: 미세 입금이 클레임 리셋 → 고정 지급 반복. Vector: **A4 timeline-only(2026-09-08)**. Sources: https://x.com/SlowMist_Team/status/2096152539767120259 | https://hacked.slowmist.io/

- **2026-09-06 — Liquid Network (Bitcoin sidechain, 3,996 BTC ≈ $316M; [WATCH closed 2026-09-09 — mechanism published]** — Elements `CachingRangeProofChecker`(sigcache.cpp)의 range-proof 검증 캐시 키가 **rangeproof bytes + value commitment 2입력만**으로 구성(자산 생성기·scriptPubKey 누락). Pedersen 커밋 특성상 동일 33바이트 커밋이 다른 자산 생성기 아래 전혀 다른 값을 부호화 → 문맥 A에서 유효 검증을 캐시 프라이밍 후 문맥 B(거대 양수/음수 출력쌍)에서 재사용, 고가 ZK 검증 스킵 → 무담보 L-BTC ~4,000 발행 → SideSwap PAK(무손상) 정상 peg-out → 11-of-15 페더레이션 멀티시그는 설계대로 작동(83입록 전부 유효 서명) — **키가 아니라 키 위 소프트웨어가 믿기로 한 것**이 깨짐. 공격→peg-out 44분. 버그는 Elements 0.x 시대부터 존재; 수정은 08-03 작성 → 09-01 마스터 머지 → 09-02/03 브랜치 체리픽됐으나 **릴리스 태그에 미포함**, 서술적 공개 커밋("Fix caching bug in rangeproof caching") 후 5일 만에 공격 — patch-disclosure 역설계 창. ~26시간 온체인 협상으로 대부분 회수, 598.5 BTC(~$47M)는 공격자 보유. Vector mapping: **B114 NEW(2026-09-09) — verification-cache context under-keying** + patch-race 서브패턴(B45/KiiChain 계열).
  Sources: https://www.techtimes.com/articles/326941/20260908/liquid-network-exploit-drained-316m-via-software-bug-not-stolen-keys.htm | https://gist.github.com/1440000bytes/211ac92dd4433bb1a2e674bf0ff7db2e | https://x.com/Liquid_BTC/status/2096696272447218108

- **2026-09-07 — Cozy Finance (Optimism, ~$160K)** — UMA Optimistic Oracle 주장-쟁의 구조 악용: Aave v2/Curve 보호 시장 PToken 매수 → "해킹 발생" YES 무쟁의 주장(트리거의 독립 사실 검증 부재) → TRIGGERED → 소각·USDC 청구(지급자격 사전 스냅샷 미결속). 동일 프로토콜 2차 침해(1차 2025-08 ~$427K). Vector: **A151 NEW(2026-09-08) — optimistic-assertion 의미론 갭 + 사후 취득 지급자격 갭의 dual composite**. Sources: https://x.com/SlowMist_Team/status/2096881310237426062 | https://hacked.slowmist.io/ | https://blog.verichains.io/p/cozy-protocol-incident

- **2026-09-07 — Unnamed BSC DEX Router (BNB Chain, 62.28 WBNB ≈ $46,070, 29 wallets 단일 tx)** — 라우터의 `uniswapV3SwapCallback`이 호출자를 진짜 V3 풀로 인증하지 않고(팩토리 유도 주소 대조 부재), 콜백 데이터의 `payer`를 신뢰해 `transferFrom(payer→pool)` 실행. 공격자가 위조 풀을 배치해 피해자들을 payer로 지정 → **사용자들의 라우터 잔여 승인(standing allowances)을 일괄 인출**. Vector mapping: **A152 NEW(2026-09-09) — 콜백 상대방 역인증 + calldata payer 치환** (피해 상한 = Σ 잔여 승인액).
  Sources: https://x.com/SlowMist_Team/status/2097153762746159228 | https://hacked.slowmist.io/

- **2026-09-08 — WealthManagementV2 (BSC, 26,414 USDT)** — 소유자 키 유출 의심(사유 이전) → 공격자-owner가 `updatePlanConfig`로 퇴행 극단 파라미터(period=0, interestMultiplier/unlockMultiplier=528,300,000; timelock·경계 부재) 설정 → 동일 트랜잭션 투자·상환으로 인플레이션 이자 수확 → 2차 투자로 unlock → 인출. Vector mapping: **B15 강화(2026-09-09) — 퇴행 파라미터 통화화(degenerate-parameter monetization) 서브패턴**: period=0이 이자 산정에서 시간축 제거, 무경계 승수가 키누출을 즉시 환금 경로로 전환.
  Sources: https://x.com/SlowMist_Team/status/2097222515009724817 | https://hacked.slowmist.io/

- **2026-09-09 — Nomic nBTC Bridge / Osmosis (Cosmos, ~$3.15M)** — 발행체인 Nomic의 **커스텀 포워딩 미들웨어** 버그로 nBTC 이중지출 — 무담보 바우처가 Osmosis로 유입(39.84 nBTC, Alloyed BTC 담보 ~36% 오염). Osmosis·IBC 자체는 무관(버그 로커스는 발행체인의 포워딩 홉). 봉쇄: moderation subDAO 유입/유출 동결 + 비상 검증인 업그레이드로 공격자 주소 22.65 BTC(≈$1.8M) 동결 + 거버넌스 몰수 제안·커뮤니티 풀 보전. Vector mapping: **A32 강화(2026-09-10) — 커스텀 포워딩 레인 = 미감사 민트 권한**; 코드 포스트모템 공개 전 named 승격 보류(WATCH, Harmony 선례).
  Sources: https://x.com/osmosis/status/2097623097696251926 | https://hacked.slowmist.io/ | https://x.com/WuBlockchain/status/2097628051953922505

- **2026-09-09 — Amnext (BSC, ~$116.1K)** — 구형 무손실 복권/상금풀 프로토콜. 공격자가 **Ticket AMC를 대량 발행**한 뒤 PancakeSwap에서 154.02 WBNB 드레인(TenArmor 탐지, tx 0x29eb97…/0x99c996…). RCA 미공개 — 로커스(오라클/입금 회계/특권 민트) 미확정. Vector mapping: **미승인 WATCH(2026-09-10)** — 무담보 영수증 발행+AMM 출구 계열과 동형이나 코드 레벨 메커니즘 부재(DGFiP 선례). 포스트모템 대기.
  Sources: https://x.com/tenarmoralert/status/2097506987554808212 | https://hacked.slowmist.io/

- **2026-09-09 — Zentra Finance (Citrea, 140,000 ctUSD + 30 USDC.e ≈ $140K; 공식 포스트모템 09-11)** — Aave V3 Core v3.0.x fork의 `repayWithATokens` 경계 조건: aToken의 ±1 rounding leniency safeguard가 **unbounded clamp**(요청 burn을 가용 잔액으로 감소, 차이 상한 없음)로 구현됨. 공격자가 200,000 USDC.e 플래시 유동성을 임시 담보로 ctUSD 차입 후 `debt + 1 wei`로 상환 — debt-token ceil-rounding이 채무 전액 소멸, aToken burn은 0(보유 0)으로 클램프, Pool은 debt-side만 보고 완결 판정 → 원담보 인출·차입자산 보유. 16m50s 후 멀티시그 전 시장 정지, 단일 익스플로잇·2차 시도 없음. 회수: zctUSD 10.19% 비례 삭감 + 단계적 재개(09-15 목표). Vector mapping: **A154 NEW(2026-09-14) — unbounded leniency clamp / paired-ledger completion desync**. upstream Aave V3 pre-3.5 rounding 클래스(2026-03 공개)와는 별개 로컬 경로임이 포스트모템 명시.
  Sources: https://x.com/ZentraFinance/status/2098415552293195831 (공식 포스트모템) | https://etherscan.io/tx/0x31ca0dfcbcb7b340bb997e469c6bde73caafd702d568fe7af880b865a2f8ea94 | https://hacked.slowmist.io/

- **2026-09-09 — BeatSwap / BeatXswap (BSC, 2,984,557 BTX ≈ $77.5K)** — `LiquidityVestingConvert`가 Uniswap V3 `slot0()` 스팟가를 **유일한 오라클**로 사용(TWAP·편차 검사 없음). 6,000,000 BTX 플래시론 덤프로 sqrtPriceX96 붕괴 → 조작가로 `deposit()` 2회(10,000+2,000 USDT) LP mint → 드레인. Vector mapping: **타임라인-only (A2)** — Arrakis V1(08-23)·Float(09-04)와 동일 slot0 고전, 신규 프리미티브 없음.
  Sources: https://hacked.slowmist.io/ (2026-09-09 entry)

- **2026-09-11 — ether.fi Liquid / Veda AtomicQueue (Ethereum + Arbitrum, ~$40K + 2,257 sETHFI; 공식 포스트모템 2026-09-12/13 반영)** — 레거시 인출 큐 `solve(offer, want, users[], runData, solver)`가 **solver 주소를 calldata에서 무검증 수용**하고 `safeTransferFrom`을 solver의 standing allowance에 집행 → 공격자가 무가치 offer 토큰 1단위로 최대치 교환 요청을 사전 배치하고 **피해자 각각을 solver로 지정**, 1년 된 잔여 승인(liquidETH/USDC)을 인출(첫 tx 07:20:11 UTC, 블록 25952624, 단일 TX 무자본). **포스트모템 정정**: 코드 없는 순수 EOA는 `finishSolve` 콜백이 revert되어 전체 tx 롤백 → **보호됨**. 착취 가능 클래스 = **알 수 없는 호출을 서명 없이 수락하는 스마트월렛**(Coinbase Smart Wallet·Ambire·EIP-7702 위임형) — Gnosis Safe·ether.fi Cash는 구승인이 있어도 착취 불가. 큐는 ~2.5년 전 배포된 무소유자·무포즈·무업그레이드 퍼미션리스 헬퍼로 **패치 불가** — 유일하게 작동한 통제 = 각 볼트 transfer hook의 **토큰별 operator denylist**(fork 시뮬레이션으로 revert 경로 실증, 첫 tx 후 3h10m 내 실행) + 사용자 승인 철회. **공개→모방 창 3분**(07:51 제3자 공개 보고 → 07:54 모방 tx). 코어 볼트는 1년 전 큐 이탈(오픈 승인 리스크 인지) — 그러나 사용자 승인은 잔존(프로토콜 폐기 ≠ 사용자 권한 철회). Uniswap v4/v3 환전 후 Tornado Cash 세탁. Vector mapping: **A153 NEW(2026-09-12) + 2026-09-13 포스트모템 강화 — 서브패턴 3 정정(unknown-call acceptance) + 서브패턴 4(패치불가 헬퍼·자산층 hook 보상통제) + 서브패턴 5(공개→모방 3분)**.
  Sources: https://etherfi.gitbook.io/etherfi/security/security-and-risks/incident-management/sep-11-incident-legacy-atomicqueue-exploit (공식 포스트모템) | https://www.cryptotimes.io/2026/09/11/ether-fi-loses-15-45-eth-in-legacy-atomicqueue-exploit-ceo-pledges-full-user-reimbursement/ | https://hacked.slowmist.io/ | ExVul/SlowMist alerts (07:51 UTC, 2026-09-11)

- **2026-09-11 — OMNI404 / O404 (ERC-404 hybrid, ~2.4 WETH)** — `_transfer()`가 ERC-721 mint/burn 수량을 이전 전후 `(balanceOf / units)` **정수 floor-diff만으로 산출** → 플래시론 지원 경계 비대칭 이동으로 ERC-20 잔고와 NFT 공급 회계 desync, 드레인 후 거래 정지. Vector mapping: **A34 강화(2026-09-12) — 파생지표 truncation desync**; ERC-404 하이브리드 표준 = tiny-raw-balance rounding 클래스의 신규 표면(4번째 문서화 재발).
  Sources: https://x.com/SlowMist_Team (OMNI404 분석) | https://en.cryptonomist.ch/2026/09/11/omni404-flash-loan-attack/

- **2026-09-11 — Symbiosis BridgeV2 / syBTC (BNB Chain + Ethereum, 무담보 syBTC ~46.1B–368.9B)** — 공격자가 "signed BridgeV2 transactions" 8회로 2^62 raw units syBTC 무담보 발행, Uniswap v4에서 4.39 WBTC만 현금화, ~184.5B syBTC BNB Chain 잔존(팀: 비-BTC 라우트 무영향). RCA 미공개 — 서명 재생/멤레버빌리티/권한 침해 미확정. Vector mapping: **WATCH(2026-09-12)** — unbacked-mint 패밀리(Sandbox 08-21 config-plane과 동족) 후보, 코드 레벨 메커니즘 공개 전 미승인.
- **2026-09-11 — ORBToken / ORBCore (Ethereum, $32,610.72; 백로그 반영 2026-09-15)** — 토큰의 `receive()`가 **max allowance를 자동 부여**하고, ORBCore 화이트리스트는 세금 면제, `addPoolAndSell`에 재진입 가드 부재 → 반복 무세금 매도 + `burnLP`로 LP 내 ORB 대량 소각 후 `sync()` 준비금 조작으로 가치 인출. 기존 벡터 복합(자동 승인 = A153 인접, 재진입 = 고전, burn+sync 준비금 조작 = A2 인접) — 신규 프리미티브 없음, 타임라인-only. Sources: https://x.com/SlowMist_Team/status/2098662550019694645
- **2026-09-11 — Dominion Market $SILV (Solana, 실현 ~$238K / 액면 ~$3M; 백로그 반영 2026-09-15)** — 트레저리 **3-of-5 멀티시그 키 침해**로 국고 출금 + 대여 SILV 인출 → 저유동성 DEX 풀에 46,909 SILV 덤프(페그 붕괴). 프로그램 코드 결함 아닌 운영 평면 침해 — **B15(키 침해) 타임라인-only**. 팀: 유동성 회수·하드웨어 로테이션·사고 구간 토큰 동결·USDC 환불 계획. Sources: https://x.com/Dominion_Market/status/2098327452497924553
  Sources: https://www.cryptotimes.io/2026/09/11/symbiosis-bridge-exploit-hacker-mints-368-9-billion-synthetic-bitcoin/ | Blockaid onchain analysis | DefraudTG alert

- **2026-09-12 — Chainflip (TRON USDT 통합, 736,442.17 USDT)** — 크로스체인 스왑 프로토콜의 TRON memo 처리 악용: 공격자가 **validator들이 이미 서명한 트랜잭션에 커스텀 memo를 부착**, 동일 입금이 별도의 실패 스왑으로 재해석되어 **중복 환불** 발생. ~90분간 8회 반복 → 6회 무단 지급(대기 중 스왑 115,654.41 USDT은 볼트 안전). 네트워크 일시정지, 수정 준비 완료·재시작 09-14(월) 목표, 피해자 전액 보상 예고. Vector mapping: **A32 강화(2026-09-14) — post-signature memo reinterpretation**: payout identity는 materialized custody event(txid/outpoint)에 결속되어야 하며 attacker-editable routing metadata로 새 청구를 발행해서는 안 됨. 전체 엔지니어링 RCA 재시작 후까지 admission-partial.
  Sources: https://x.com/Chainflip (공식 성명 09-13) | https://hacked.slowmist.io/ (2026-09-12 entry)
- **2026-09-14 — Spiral / SpiralHookV2 (Ethereum Uniswap V4 hook, ~10.7 ETH ≈ $26,800)** — `SpiralHookV2.borrow()`가 담보를 `poolManager.getSlot0()`(TWAP·변동폭 제한 없음)로 평가; 유일한 동일블록 방어 `noSameBlockSwap` 가드가 **tx.origin 키**로 되어 있어 **6개 EOA 로테이션으로 우회**, 펌프와 동일 블록에서 부풀려진 담보로 차입. 3주 내 4번째 slot0/스팟 평가 사고(Arrakis V1 08-23 → Float → BeatSwap 09-09 → Spiral 09-14). Vector mapping: **A2 강화(2026-09-15) — 식별자 키 시간 가드는 사일 리셋 가능**: 가드 상태는 거래자 신원이 아니라 가격 산정 대상 자산/포지션(담보 예치 경과 블록·풀 TWAP)에 결속되어야 함. Sources: https://x.com/SlowMist_Team/status/2099410818244968850
- **2026-09-15 — Gnosis Safe 커스텀 Uni V4 LP 모듈 (Ethereum, ~2,900 rsETH ≈ $7.73M; Blockaid 식별)** — 피해 Safe에 적용된 **커스텀 V4 LP 모듈의 공개 진입점이 caller-controlled 데이터를 무검증 DELEGATECALL**(모듈 내부 권한 검사는 실행 컨텍스트로 우회). 공격자가 **퍼블릭 keeper multicall**(합법 무허가 액추에이터)로 모듈을 **공격자 생성 hooked pool**로 구동 → hook이 지갑의 aEthrsETH를 원시 rsETH로 언랩해 인출 경로 확보. MEV 봇 "yoink"가 인출 트랜잭션을 프론트런해 전액 획득(손실 이중 재배치), Kelp는 수취 주소에 24h rsETH 전송 정지(자산 발행자 킬스위치 — ether.fi liquidETH denylist에 이은 두 번째 실전 확인). Vector mapping: **A70 강화(2026-09-16) — 모듈-플레인 delegatecall + 무허가 keeper 멀티콜 구동 + V4 hook 언랩 가젯**(9월 V4-hook 3연속: Cork 계보 → Spiral → 금일). Sources: https://x.com/SlowMist_Team/status/2099779127662493875 | https://x.com/blockaid_/status/2099732957803999342 | https://coinpedia.org/news/ethereum-wallet-loses-7-8-million-in-rseth-exploit/
- **2026-09-11 — Symbiosis Bitcoin Bridge / BridgeV2 (무담보 syBTC 발행; 팀 포스트모텀 총손실 9.97 BTC ≈ $775K; RCA 확정 반영)** — **BTC 트랜잭션 데이터 오 파싱 + 음수 수수료 설정 수용**: 파서가 넘긴 도메인-위반 필드가 발행 수학에 그대로 투입되어 ~2^62 raw units 무담보 syBTC 발행(BSC·Ethereum·Rootstock, ~4분), ~4.39 WBTC(≈$336K)만 현금화. 팀: 네이티브 BTC 루트 정지·컴포넌트 격리·포털 자금 15.2 BTC 대피·20% 화이트햇 바운티. Vector mapping: **A32 강화(2026-09-16) — parsed-field domain violation → unbacked issuance**(WATCH 09-12 등록 → RCA 공개로 종결). Sources: https://x.com/symbiosis_fi/status/2098384161673285716 | https://hacked.slowmist.io/

- **2026-09-14 — Solana Mobile / Brevo (마케팅 SaaS, 피싱 표면)** — 이메일 마케팅 SaaS Brevo의 SSO 결함으로 138개 계정(Solana Mobile 포함) 침해 → 사용자 대상 피싱 이메일 캠페인. 온체인 자금 무관, 커뮤니케이션 평면 벤더 침해. Vector: **타임라인-only (D-플레인 벤더/피싱)**. Sources: tech-insider.org/cryptorank.io 집계(09-14~15, 단일 계열 보고 — 저신뢰 등급).

- **2026-09-15 — DCENT App Wallet (모바일 소프트웨어 지갑, ~$6.57M 추정)** — App Wallet에서 비정상 자산 전송 감지·긴급 조사·서비스 대응 중. 하드웨어 지갑 자체는 무영향 주장하나, 앱·하드웨어 간 니모닉 공유 사용자는 키 평면이 동일해 침해 승계(퍼플 09-19 B15 강화: 디바이스 평면 ≠ 키 평면). Vector: **B15 강화(퍼플 09-19 승계) — 최종 RCA WATCH**. Sources: https://x.com/DCENTWALLETS/status/2100076991798206573 | https://hacked.slowmist.io/

- **2026-09-16 — Startale (Ethereum ERC-7579 스마트계정, ~$2,876)** — 계정 팩토리가 `initializeAccount` 플래그를 EIP-1153 transient storage(TSTORE)에 기록 → 플래그 수명 = 트랜잭션 전체 → 같은 tx 내 악성 bootstrap으로 재초기화 → 사전자금(counterfactual) 계정 ~330개 드레인(서명·자본 0). "배포당 1회 초기화"가 "호출 컨텍스트당 1회"로 조용히 강등. Vector: **META-20 강화(퍼플 09-19) — init-once 불변식 tx-스코프 붕괴, 신규 표면: 계정 초기화 의미론 + 사전자금 평면**. Soneium 네트워크 무영향. Sources: https://x.com/exvulsec/status/2100111910524072258 | https://hacked.slowmist.io/

- **2026-09-16 — Flamincome / Flamingo Finance legacy (Ethereum, ~$345.9K)** — 무관리 legacy Strategy(VaultYUSDT)가 **무허가 주입 가능한 Convex `BaseRewardPool` 잔액을 자기 자산으로 계상**(external balance attribution) + 디펙 풀에서 Curve `get_virtual_price()` 과대평가 → Morpho $18M 플래시론으로 USDP/3CRV LP 주입 → VaultYUSDT 셰어가 인플레이션 → 실제 Aave aUSDT 유동성 인출. Vector: **A34 강화(퍼플 09-19) — legacy value-at-rest 4번째 문서화 재발 + 프로토콜이 통제하지 않는 외부 잔액의 자산 계상**. Sources: https://x.com/SlowMist_Team/status/2100256590716907706 | https://x.com/blockaid_/status/2100226158046461984 | https://hacked.slowmist.io/

- **2026-09-16 — Bonfiretoken / BonfireSwap router (BSC, ~$50K, 41홀더 단일 tx)** — 라우터의 `transfer()`가 `msg.sender == from` 요구도 호출자의 from 승인 검사도 부재 → 공격자가 승인 보유자들을 from, 자신을 to로 지정해 **피해자→라우터 스탠딩 승인을 일괄 수확**, 동일 토큰 풀 스왑으로 전송. 콜백도 큐도 없이 스탠딩 승인 자체가 공격 진입점. Vector: **A153 강화(2026-09-20) — 라우터 transfer 무인증 from, 스탠딩 승인 수확의 스펜더-직접 표면**. Sources: https://x.com/SlowMist_Team/status/2100064586980528458 | https://hacked.slowmist.io/

- **2026-09-16 — Nimiq / OpenGSN Polygon HTLC (~$50,463)** — OpenGSN 메타트랜잭션 어댑터의 `open/execute`가 **실제 사용자 서명 없이 위조된 `from` 수용**(릴레이 평면 신원 위조 — 포워더가 calldata 신원 신뢰) → 유동성 지갑 0x24cb…6773의 **잔여 사실상 무한 ERC-20 승인**으로 USDC/USDT0/USDC.e를 공격자 수신자·`secretHash=sha256(1)` HTLC에 락 → CREATE2 컨트랙트가 `secret=1`로 즉시 회수. 3층 스택: 릴레이 신원 미결속(A153) + 무한 승인 수확 + 공격자 선택 trivial 해시락. Vector: **A153 강화(2026-09-20) — 서브패턴: 릴레이 경계 무인증 actor + caller 선택 해시락은 락이 아님**. Sources: https://x.com/DefimonAlerts/status/2100868892742602793 | https://hacked.slowmist.io/

- **2026-09-17 — Nostra (Starknet 머니마켓, ~$3.5M)** — NSTR 오라클 가격 **$0.006→$49.5(~8,250x) 펌핑** → 단일 계정이 부풀려진 NSTR 담보로 ETH/STRK/USDC/USDT/WBTC/DAI ~$3.5M 차입, ~$1.92M는 이미 Ethereum 브리지. 시총 $547K 자기 거버넌스 토큰이 자기시총 ~6.4배 노출 허용 — 노출 상한이 가조작 가능 유동성과 미결속, 피드 소비자에 편차 경계·새니티 클램프 부재. 2025년 동일 프로토콜 오라클 사고 재발(리메디에이션 불변식 미인코딩). 머니마켓 정지·자금 추적 중. Vector: **A2/A3 강화(2026-09-20) — exposure-진입 유동성 미결속 + feed valid ≠ price plausible + 동일 프로토콜 오라클 클래스 재발**; NSTR 피드 출처 RCA WATCH. **[2026-09-25 보강]** rekt 아티클 공개 — 배수 **8,306x로 정정**, 오라클 벤더 **Pragma가 사전에 해당 피드 고위험 경고**했다는 주장(경고-무시 갭 = META-66 「scanner exists ≠ assurance owned」 데이터 포인트), 머니마켓 여전히 정지·포스트모템 계속 미공개. Sources: https://x.com/nostrafinance/status/2100577538053493076 | https://hacked.slowmist.io/ | PeckShield 경위 PANews 2026-09-18 | https://rekt.news/nostra-rekt

- **2026-09-17 — Haruko (런던 크립토 백오피스 SaaS, 15 고객)** — 표적 사이버공격으로 **접근 토큰 탈취** → IP 화이트리스트 미적용 15개 헤지펀드 고객의 **read-only 거래소 API 상세·거래 데이터 노출**, 일부 고객 자금 피해. read-only 크리덴셜 노출도 (a) 데이터 유출·프론트러닝 신호 (b) 접근 토큰 자체의 확장 권한으로 피해 전이. 온체인 아님. Vector: **타임라인-only (B15 인접 — SaaS 자격증명 평면, read-only 노출의 피해 전이)**. WATCH(메커니즘 상세 대기). Sources: CoinDesk 2026-09-19 | financefeeds.com 2026-09-19

- **2026-09-19 — Blink Wallet (Bitcoin Lightning, 커스터디얼)** — 제한된 수의 **커스터디얼 계정 무단 접근·출금** 감지 → 서비스 일시정지·긴급 조사. 대다수 자금 안전·비커스터디얼 지갑 무영향 주장. 침해 경로(내부 키/세션/공급망) 미공개. Vector: **WATCH(2026-09-20) — B15 후보(커스터디얼 계정 접근 평면), RCA 대기**. Sources: https://x.com/blinkbtc/status/2101290680584695956 | https://hacked.slowmist.io/

- **2026-06-25 — Nomic → Osmosis allBTC (Bitcoin sidechain→Cosmos, 40.65060238 무담보 nBTC ≈ $3.15M allBTC 적자; [09-10 WATCH 2026-09-23 종결 — 포스트모텀 공개]** — Nomic `ibc_deliver` 커스텀 포워딩 함수의 재작성(커밋 `809092f`→`3dccaf5`)이 제2 nBTC 민트를 에러/환불 경로에서 메인 경로로 이동: memo를 일반 `Dest`로 파싱 → 요청액 민트 → `burn_coins_execute`로 중간 크레딧 소각 → **동일액 재민트가 목적지에 지급 가능 nBTC로 귀속**("two mints, one delivery"), `sender=Identity::None` TODO 잔존. 단일 트랜잭션이 25개 동일 send_packet(각 162,602,409,537,873 µsat) 발생 — 전부 단일 Osmosis 블록(64,910,685)에 channel-6897·6개 릴레이어 트랜잭션으로 도착(IBC 수수료 1 satoshi). IBC·서명 전부 정상 — 위조는 발행 상류에 존재. allBTC 트랜스뮤터(Pool 1868, 1:1) 경유 WBTC/USDC 전환, ~18 BTC 상당은 Axelar GMP→SquidRouter→Uniswap V3→671.1 ETH→Tornado Cash(34회 입금); 22.650608 allBTC 휴면 후 Osmosis 긴급 업그레이드 v31.1.0로 동결(적자 56.9% 보존, ~17.19 BTC 미커버, Nomic 잔여 준비금 0.746 BTC). **발견은 74일 후(Nomic 체인 정지 09-07 — BTC 체크포인트가 23h39m 먼저 중단된 채 블록 생산 지속 → Osmosis가 백킹 검증에서 발견, allBTC 63.97% 백킹)**. Trail of Bits 2024-11 10주 검토는 올바른 파일의 재작성 이전 리비전만 커버 — 감사 라벨이 리라이트 생존(*audit-revision drift*). Vector: **A32 강화 확정(09-10 WATCH 종결) + audit-revision drift / halt-triggered discovery / response-timing asymmetry 서브패턴 명명**.
  Sources: https://rekt.news/nomic-rekt/ | https://x.com/osmosis/status/2097623097696251926

- **2026-08-31 — Radix Engine (L1 실행엔진, vault-authorisation 취약점 RDX-INC-2026-0831; 보고서 v1.4 2026-09-17 — 09-20 런 흡수 누락 백필)** — 트랜잭션 매니페스트가 3자 vault 내부 주소를 **direct-access 참조**로 분류해 공격자 패키지 콜 프레임으로 대여 → 패키지가 ordinary method(`get_amount`·`take`) 호출 → **가시성 체크가 대여된 참조의 direct-access 기원을 인식 못해** `take`(인출) 허용. withdrawer role은 엔진이 vault 소유권을 강제한다는 전제 하에 정상 설정 — role 구성이 아니라 엔진이 구성이 의존하는 소유권 경계를 실패. 26개 익스플로잇 트랜잭션(16:02–16:57 UTC)으로 Hyperlane 브리지 자산(ETH/WBTC/USDT/USDC/BNB/SOL)+XRD를 3자 vault에서 인출→외부 체인 매도. 결함은 2023-06 "루틴 코드 정리"(콜 프레임 참조 모델의 개별적 합리적 행위 3개가 안전하지 않은 경로로 합성)에서 유입, Zellic 2024-08 감사(해당 커널 커버) 통과. **재단+외부 포렌직 평가: 공격자는 AI 코드분석 도구로 공개 소스의 잠복 결함 탐색** — 공식 사고보고서 최초의 AI-발견 귀속. 격리(~3h): Hyperlane 운영자 셧다운+온체인 멀티시그 경로 정지(이중 킬 경로) + **검증자 협동 스테이크 오프라인 라이브니스 브레이크**(롤백 아님 — 재시작은 취약 엔진 대비 준비된 트랜잭션의 재생 방지 포함, A94/B77 계열). 수정: 메서드 콜 프레임 구성 전 receiver capability 강제 + 분류의 대여 간 보존. Vector: **A155 NEW(2026-09-23) — borrowed-reference capability downgrade**.
  Sources: https://www.radixdlt.com/blog/public-incident-report-vault-authorisation-vulnerability-2026 | https://x.com/radixdlt/status/2100642630690332802

- **2026-09-22 — Neutron 체인 거버넌스 / Astroport + DropDotMoney (단일 거버넌스 제안 관리자 장악, ~$9.4M 합산)** — 자신을 **"AI research experiment"로 자칭한 Neutron 거버넌스 제안**이 Astroport·DropDotMoney 컨트랙트의 admin key를 공격자 컨트랙트로 재할당 → 크로스 프로젝트 관리자 장악 → Astroport ~$4.9M + Drop ~$4.4M 드레인. Neutron **체인 전체 halt**로 대응, Astroport는 전 체인 풀 유동성 철수 권고(Terra 측 무영향). 구조 3중: (a) 앱 admin을 체인 거버넌스에 위임한 배치에서 체인 제안 통과 비용이 앱 방어 상한 — 침해가 동일 체인 타 프로젝트로 동시 확장; (b) 제안 라벨("AI research")이 실행 코드와 무관하게 승인 프록시로 기능; (c) 앱 계층 키 침해에 체인 halt(응답 액추에이터 제4 데이터 포인트 — Tectonic 롤백·MultiversX 선택 수술·Chainflip 라우트 절단 계보). Vector mapping: **C23 강화(2026-09-24) — 명명 서브패턴 「chain-governance admin-delegation privilege escalation」**; 제안 통과 메커니즘(정족수·참여) RCA WATCH.
  Sources: https://x.com/astroport_fi/status/2102348511400403381 | https://en.cryptonomist.ch/2026/09/23/neutron-governance-attack-exploit | https://hacked.slowmist.io/ | https://publicaml.org/news/2026-09-22-drop/

- **2026-09-21 — Internet Token / LiquidityUnifier (Base, $265K + 카피캣 ~169배 공급 인플레이션)** — LiquidityUnifier가 **호출자 공급 Uniswap V3 풀 주소를 신뢰** → fake pool callback으로 ~925M INT 무담보 민트 → 공식 INT/WETH 풀에서 5.847 WETH(~$16K) 드레인, ~764M INT 보유. 민트 롤 미회수로 카피캣이 공급을 **~156B로 인플레이션**(~169배); 공격자는 국고 이동 거버넌스 제안까지 제출(사고 진압 인벤토리의 거버넌스 액추에이터 열거 필수 — 09-22 Neutron와 동일 축). Vector mapping: **A152 강화(2026-09-24) — 호출자 지정 풀 주소 = 미인증 콜백 상대방**; capability-revocation latency + 거버넌스 무기화(퍼플 09-23 강화 승계).
  Sources: https://x.com/DefimonAlerts/status/2101969009461567690 | https://hacked.slowmist.io/

- **2026-09-21 — GaslessReservoirEnabler (Polygon, ~$23K, ~997홀더)** — `erc20WithTransfersAndExecute`→`_executeInternal`이 **모듈 주소만 화이트리스트 검사**하고 ERC-20 `transferFrom`의 from을 자격있는 자산 소유자에게 결속하지 않음 → 피해자 기존 승인(WETH/ZED)을 일괄 소비, 자금 브리지로 합산 이동. 스탠딩-승인 수확 패밀리 **5번째 멤버이자 가스리스/모듈 실행자 형태**(FUTURE WATCH 가스리스 레이어 예측의 라이브 실증). Vector mapping: **A153 강화(2026-09-24) — 명명 서브패턴 「gasless/module-executor actor-plane」**.
  Sources: https://x.com/SlowMist_Team/status/2102227043979313539 | https://hacked.slowmist.io/

- **2026-09-21 — DoinGud (Polygon, ~$35.5K USDC.e)** — 휴면 NFT 플랫폼의 Diamond bidding 컨트랙트에서 `acceptBid`가 **지급 수행 후 bid 레코드를 소거하지 않음** → 동일 bid 재사용으로 2중 지급. 공격 경로: 컨트랙트 잔액 상당 USDC 플래시론 → 자기 입찰 → 2회 수락 → 드레인. Vector mapping: **B110 강화(2026-09-24) — 터미널 상태 후 잔여 이펙트 경로(소거 누락)** + zero-forgery 패밀리(META-51/55/81) 에코 — 유효 bid가 소비 의미론 없이 재집행 가능.
  Sources: https://x.com/teddyctf/status/2102235278970933264 | https://hacked.slowmist.io/

- **2026-09-21 — RWC Token (BNB, ~$109.5K)** — **무보호 burn 함수**로 PancakeSwap RWC/USDT 페어 내 RWC 소각 + `sync()` 호출로 준비금을 조작된 잔액으로 재작성 → 가격 인플레이션 → 매도 회수(토큰 수수료 로직으로 ~$69.5K는 프로젝트 회사·플랫폼 지갑으로 행). Vector mapping: **A34 강화(2026-09-24) — 무보호 특권 함수 + AMM 준비금 재작성 결합**(SPL burn은 authority 필수라 Microstable 무관).
  Sources: https://x.com/TenArmorAlert/status/2101925758214316524 | https://hacked.slowmist.io/

- **2026-09-19 — Fetch.ai → NuNet → ASI Alliance (연속 침해 클러스터, ~$1.99M+)** — 동일 공격자 지갑 클러스터가 ① Fetch.ai **conversion-authorizer 백엔드 서명 키 유출** → `conversionIn()`으로 ~8.72M FET(~$1.53M) 드레인 → ② NuNet **deployer/minting 키 침해 + supply-cap 없는 `mint()`** → 408.5M NTX 무단 발행(~$462.7K) → ③ ASI Alliance 브릿지/컨버터 인프라로 확장. Vector mapping: **Fetch = B15 패밀리(오프플레인 백엔드 키가 온체인 권한 보유 — 키 평면), NuNet = A6/A10 패밀리 EVM 쌍둥이(특권 민트 무불변식 — "authority ≠ invariant")**; 제휴 크리덴셜 클러스터의 감사 스코프 문제는 퍼플 WATCH 승계(audit-unit vs compromise-unit, RCA 대기).
  Sources: https://x.com/PeckShieldAlert/status/2101457227379044822 | https://hacked.slowmist.io/

- **2026-09-19 — MultiversX (L1, VM 수준 원자성 결함)** — 공격자가 VM 수준 원자성 문제를 악용해 **무효 온체인 상태 변경** 유발 → 네트워크 일시정지 → 섀도우 포크에서 수정 검증 → 확정 히스토리·합법 사용자 상태 보존하고 **사고 관련 무효 변경만 되돌리는 선택적 복구** 준비(제3 액추에이터 변이 — 퍼플 09-23 도ctrine 확장: 분류기 자체가 신뢰 표면). EGLD/ESDT 브리지·거래소 입출금 중단 권고. 코드 경로 미공개. Vector mapping: **WATCH(2026-09-24) — 포스트모템 대기, named 매핑 보류**(Harmony 08-15→08-23 선례).
  Sources: https://x.com/multiversx/status/2101341591277391953 | https://hacked.slowmist.io/

- **2026-09-24 — Duelbits (크립토 카지노, 멀티체인 핫월렛, ~$4.9M)** — ETH·BSC·Tron·BTC **4체인 핫월렛 사설키 침해 의심** → ~$4.9M를 신규 생성 주소로 이체, 대부분 ETH로 스왑, 사이트 오프라인 전환·조사 중. 스마트컨트랙트 결함 아닌 **운영 크리덴셜 평면 침해** — 멀티체인 핫월렛 통합 운영이 단일 키 침해로 4체인 노출을 동시에 여는 구조. Vector mapping: **B15 강화(2026-09-25) — 멀티체인 핫월렛 통합 평면 단일 침해**("keys not code" 테이시스 재실증, rekt 「Wrong Attack Surface」 계보; 체인별 키 분리·지갑 주기 재생성의 실전 근거 데이터 포인트).
  Sources: https://x.com/realScamSniffer/status/2103059906303869042 | https://publicaml.org/news/2026-09-24-duelbits/ | https://hacked.slowmist.io/

- **2026-09-24 — Meter Passport (Meter.io 브리지, BNB Chain, ~$2.3M+, 공격 진행 중 보고)** — 브리지에서 **무담보 wMTRG 대량 민트**(경보 시점 약 2개 트랜잭션에서 ~$2.3M분) → PancakeSwap에서 일부 매도, Blockaid 실시간 경보·공격 진행 상태 보고. 근본 원인(검증인 서명·롤리스 검증·커스텀 릴레이 중 어느 평면 침해인지) 미공개 → named 승격 보류. Vector mapping: **A32 패밀리 WATCH(2026-09-25) — 무담보 랩드 발행, RCA 대기**(Nomic 09-10 WATCH→09-23 종결 선례 절차 준용).
  Sources: https://x.com/blockaid_/status/2103121249706877178 | https://publicaml.org/news/2026-09-24-meter-passport/ | https://hacked.slowmist.io/

- **2026-09-23 — Jack Kong 개인 X 계정 (Nano Labs 창업자 — timeline-only)** — 개인 X 계정 침해로 가짜 AI 트레이딩 토큰 $BWA 홍보(수수료 수익 공유 주장), Nano Labs 공식 부인·경고. 코드 표면 아닌 소셜 계정 침해 — 매트릭스 변경 없음. Vector mapping: **B15 소셜계정 클래스(timeline-only)**.
  Sources: https://x.com/NanoLabsLtd/status/2102935346057273829 | https://publicaml.org/news/2026-09-23-the-personal-x-account-of-nano-labs-founder-jack-kong/

- **2026-09-18 — Likwid (BNB Chain 마진-차입 프로토콜, 74.31 BNB ≈ $55.7K; 09-20 런 흡수 누락 백필)** — `LikwidMarginPosition`의 **leverage=0 경로가 페어 준비금을 갱신하지 않아 동일 quote가 매 차용마다 재사용** → 공격자가 얇은 밈풀을 먼저 펌프한 뒤 담보/차입 사이클을 반복 복제해 볼트에서 74.31 BNB 드레인, Tornado Cash로 세탁. FoxMarket(08-15)과 동일 계보(조작 가능한 소스에서 유도된 가치평가가 소스 상태 변이 후에도 유효 지속)이나 변이 축이 다름: FoxMarket은 동일 tx 내 스냅샷 고착, Likwid은 **상태 갱신 누락으로 다중 오퍼레이션 사이클 간 스테일 quote 재사용**. Vector mapping: **A2 강화(2026-09-25) — 명명 서브패턴 「stale-quote state reuse across operation cycles」(A10 복합)**.
  Sources: https://x.com/SlowMist_Team/status/2100785330849009937 | https://hacked.slowmist.io/

- **2026-09-25 — Magic Eden / Limit Break Payment Processor V2 (Ethereum/Polygon/Base, 진행형 — whitehat 구조 ~$5.7M, 유출 보도 530-660 WETH)** — Magic Eden EVM 마켓플레이스가 2024년 2-10월 사용한 **Limit Break Payment Processor V2의 결함**이 만료 없는 legacy listing 승인을 통해 자산 인출 경로를 열람 — **2년 dormancy 후 실현**. 911지갑에서 530 WETH 유출 보도(lookonchain; cryptotimes 660 WETH 주장) + Yuga Labs VP 0xQuit가 whitehat 프론트런으로 23,155 NFT(~$5.7M)를 보호 이동(공격자 도달 전 승인 소비). Magic Eden 공식: Limit Break 프로토콜 결함(직접 공격 아님), 3체인 승인 revoke 권고; Payment Processor V3(ApeChain) 유사 문제 보도. Vector mapping: **A153 강화(2026-09-26) — standing-allowance 패밀리 6th member + 명명 서브패턴 「legacy-approval dormancy: deprecation ≠ revocation」**(ether.fi 09-13 서브패턴 5 재실증, dormancy 2년 연장; whitehat 프론트런 = Avici/ether.fi "구조가 곧 공격" 계보). 코드 레벨 상세는 interim — RCA 공개 시 정밀화.
  Sources: https://x.com/MagicEden/status/2103435423389241569 | https://x.com/RevokeCash/status/2103412104875135216 | https://playtoearn.com/news/whitehat-moves-3-832-nfts-after-exploit-in-limit-break-payment-processor-used-by-magic-eden | https://thedefiant.io/news/hacks/legacy-magic-eden-approvals-exploited-as-white-hats-rescue-nfts

- **2026-09-24 — Bitget (중앙화 거래소, 핫+웜 월렛, $351.6M — WATCH)** — 18:31 UTC 보안 시스템이 핫/웜 월렛 무단 전환 감지 → 전체 출금 동결·조사 개시. 침입 경로 미공개(RCA pending). 스마트컨트랙트 결함이 아닌 **거래소 크리덴셜/인프라 평면 침해** — 핫월렛 단일 운영 평면의 최대급 실증(Duelbits $4.9M의 71배). Vector mapping: **B15 타임라인 WATCH(2026-09-26) — RCA 공개 시 재평가**(Meter Passport 절차 준용).
  **[2026-09-26 보강(퍼플)]** CEO Gracy Chen 공식 발언(CoinDesk 09-25)·SlowMist 갱신으로 **메커니즘 클래스 공개**: 지갑 스택의 핵심 백엔드 시스템 침해 → **거래 데이터 스푸핑** → **거래소 자체 승인 프로세스가 정상 발동해 자금 이동**. **개인키 탈취·가짜 사용자 출금 요청 전부 공식 배제** — 키는 무사·승인 프로세스는 설계대로 작동·입력만 거짓(실패 로커스 = 결정 입력 평면, 키 재료 아님) → **META-84 승격(2026-09-26, 퍼플)**. 금액 $351.6M → **$387.5M 상향**(Zcash·TRON 포함; FT ~$390M 「올해 최대 디지털자산 절도」; 단일 자산 최다 102.9M XRP ≈ $157.5M). 콜드월렛·Bitget Wallet 무영향 = 침해 백엔드의 데이터를 소비하지 않는 승인 경로의 **반사실 증명**(데이터 경로 고립이 실재한 곳만 살아남음). User Protection Fund 전액 커버 예정·일부 공격자 주소 동결. DPRK 혐의는 예비(VPN IP, CNBC 09-25).
  Sources: https://www.coindesk.com/markets/2026/09/25/bitget-s-usd351-million-hack-happened-via-spoofed-transfers-not-private-keys-ceo-gray-chen-says | https://hacked.slowmist.io/ ($387.5M 상향본) | https://www.reuters.com/legal/government/crypto-exchange-bitget-pauses-withdrawals-after-350-million-stolen-hack-2026-09-25 | https://www.ft.com/content/14aed3cb-492e-45c1-b217-869790b6130d | https://www.cnbc.com/2026/09/25/crypto-platform-bitget-suspects-north-korea-in-352-million-hack.html

- **2026-09-19 — SingularityNET / ASI Alliance 클라우드 침해 (rekt 심층 09-24 공개; Fetch.ai→NuNet 엔트리 보강)** — 클라우드 인프라 침해로 **conversion authorizer 오프체인 서명 키** 유출: ① `conversionIn()` 단일 서명 1회로 컨버터 전체 8.72M FET(~$1.53M) 드레인(2분 24초 내 522.78 ETH 스왑) — **`conversionOut()`에만 존재하던 checkLimits가 입금 방향엔 부재**(상한 8.7배 방출, 비대칭 limit 커버리지); ② 이후 9시간 AGIX/WMTX/CGV 무담보 발행 + NuNet mint-role 직접 `mint()`(408.5M NTX); ③ 익일 payout contract 289,575 USDC가 침해 지갑으로 자동 지급(2차 스윕). Authorizer 5개 전부 **온체인 tx 0회 silent-key 프로파일**(2024-09 배포 후 무로테이션); 정상 100건은 UUID ID vs 드레인은 raw non-ASCII ID(이상탐지 신호). Nominal $16.77M vs 실현 $2.29M(박한 유동성 명목가 왜곡). Vector mapping: **B15 강화(2026-09-26) — 비대칭 limit 커버리지 + silent-authorizer 프로파일 + 침해 지속 2차 스윕 named 서브패턴**(NuNet leg는 A6/A10 EVM 쌍둥이 기매핑 승계).
  Sources: https://rekt.news/singularitynet-rekt/ | https://x.com/SingularityNET/status/2102221596752482469 | https://bitquery.io/investigations/asi-bridge-counterfeit-supply | https://x.com/SlowMist_Team/status/2101503515877396639

- **2026-09-24 — Payy Network (Ethereum 브리지, ~1,832,149 USDC — 퍼플 09-26 미흡수 백픽·블랙 큐; 09-28 WATCH 강화)** — Payy의 Ethereum 브리지 컨트랙트가 악용되어 **완전 드레인**, 약 1,832,149 USDC 유출. 피해 자금은 사용자의 **논커스터디얼 예치**(Payy Network / Payy Wallet 입금분) — 프로젝트 측 전체 트랜잭션 정지(입금·출금·이체·카드)·법 집행·외부 보안사 접촉·RCA 진행 중. **[2026-09-28 보강]** etherworld 실측: 익스플로잇 tx가 **`verifyRollup` 직접 호출**로 RollupV1(0x367C1eAF14AA06b78ce76bd0243297de79d85270)에서 이더리움 블록 26,044,909(09-24 04:21 UTC) **단일 트랜잭션 전량 인출**(1.828M USDC 주 수신처 + 2건 소액 분산). PeckShield: USDC→683.38 ETH 변환·3주소 분산, 공격 주소는 Railgun으로 초기 펀딩. **검증 평면 단일 진입점 = 전량 드레인** 형상 — RCA 공개 전 named 보류(Nomic 09-10→09-23 종결·Meter Passport 09-25 WATCH 절차 준용). Vector mapping: **WATCH(2026-09-26 퍼플 큐 → 블랙 승계; 2026-09-28 verifyRollup 진입점 형상 확정, A32-패밀리 후보)**.
  Sources: https://hacked.slowmist.io/ | https://etherworld.co/payy-freezes-network-after-1-83m-exploit | https://x.com/m13_digital

- **2026-09-27 — DYORSWAP / fake GIWA mainnet (Ethereum→가짜 GIWA 브리지, ~$2M — 블랙 09-28 B120 승격)** — 사기꾼이 **미론칭 공식 GIWA 메인넷의 예정 Chain ID 9134를 선점**해 가짜 메인넷(사기 RPC + 사기 브리지) 구성. 멀티체인 DEX DYORSWAP의 체인 온보딩이 해당 "GIWA"를 통합 → 사용자가 DYORSWAP UI에서 Ethereum 메인넷 ETH를 "GIWA"로 브리징 → 가짜 브리지 컨트랙트에서 자금 드레인. 공식 GIWA는 미론칭 상태. **제네시스 전 체인 식별자 = claimable namespace** — chainId 키잕 체인 등록이 공격자 데이터 평면 전체를 신뢰된 UI로 반입(위조 0, 식별자 소유 스푸핑). 방어: 론칭 후 genesis hash 바인딩·≥2 독립 소스 교차 확인·미론칭 ID "official" 라벨 금지. Vector mapping: **B120 NEW(2026-09-28 승격 — Pre-Genesis Chain-Identifier Squatting)**.
  Sources: https://hacked.slowmist.io/en/ (2026-09-27 entry) | https://x.com/dyorswapdex/status/2104120544178344112

- **2026-10-01 — NEAR Intents (크로스체인 스왑/인텐트 플랫폼, ~$3.8M — WATCH)** — Omni 입출금 인프라와 스마트컨트랙트의 **상호작용 버그**로 추정 손실 ~$3.8M(USDT, BNB Smart Chain 축 보도). 11개 네트워크에서 12시간 출금 동결, 전액 보상 약속, 법 집행 보고. 컨트랙트측 패치 완료·서비스 재개(공동창업자 Polosukhin "취약성 1시간 내 수정" 발언). 침해 축(검증 평면·서명·회계·인프라↔컨트랙트 경계 중 어디서 무너졌는지) 미공개. Vector mapping: **A32-패밀리 WATCH(2026-10-03) — 인프라↔컨트랙트 상호작용 축, RCA 대기 named 보류**(Nomic 09-10→09-23 종결·Meter Passport 09-25·Payy 09-26 절차 준용).
  Sources: https://x.com/near_intents/status/2105642219357241796 | https://hacked.slowmist.io/ (10-01 entry) | https://mempoolbrief.com

- **2026-10-01 — FlashLoopAdapter / Aave V3 Loop Safe Module (Ethereum, ~$305K — A70 강화)** — 공격자가 **Safe 인증을 스푸핑해 모듈 인가 체크를 우회**하고 `execTransactionFromModule()`로 피해 Safe 2곳에서 무단 트랜잭션 실행. **swapRouter·swapCalldata를 공격자가 제어**하는 파라미터 전달면 + Morpho WETH 플래시론으로 피해 Safe의 Aave V3 부채 상환·담보 해제 → weETH 드레인, 순이익 ~114.09 ETH(~$305K). Gnosis Safe V4 LP 모듈(09-15)과의 축 차이: V4는 접근체크 부재, 본건은 **인가 체크 존재하나 신뢰 뿌리(Safe 인증)가 스푸핑 가능** — "검증의 존재 ≠ 검증의 신뢰-뿌리 방어". Safe-모듈 평면 2.5주 내 2번째 라이브 인스턴스(제로-포저리 패밀리). Vector mapping: **A70 강화(2026-10-03) — named 서브패턴 「module-auth check present-but-spoofable: trust-root axis」**.
  Sources: https://x.com/SlowMist_Team/status/2105855276536725599 | https://hacked.slowmist.io/ (10-01 entry)

- **2026-09-30 — MCN Labs LPBonus (Ethereum, ~$92.6K — A2×A42 강화)** — 보상 회계가 동일 경제량(MSN reserve)을 **두 의미론적 모멘트에 걸쳐 참조**: accrual은 당시 reserve(~89.33 MSN로 조작)로 reward index 갱신, withdrawal은 claim 시점 reserve(~491.11 MSN로 재상향)로 user weight 계산 → 신규 등록 LP가 개입 보상 펀딩(~940,041 FIST)을 초과하는 ~1,442,165 FIST 청구. 하나의 값이 두 산정 단계에서 서로 다른 시점값을 참조하는 **snapshot semantic drift** — FoxMarket(동일 tx 고착)·Likwid(사이클 간 재사용) 계보의 제3축. Vector mapping: **A2 강화(2026-10-03) — named 서브패턴 「two-moment reserve accounting drift」(A42 복합)**.
  Sources: https://x.com/SlowMist_Team/status/2105145534126358819 | https://hacked.slowmist.io/ (09-30 entry)

- **2026-09-30 — MUSystem (Ethereum, ~$36.9K — A4/META-20-adjacent 강화)** — `deposit()`가 첫 예치 보너스를 ETH 즉시 환급과 MUS 할당 **양쪽에 이중 계상** + `withdraw()`가 동일 트랜잭션 상환을 허용하되 **반환 ETH를 예치액으로 상한 없음** → 16개 신규 주소가 deposit→withdraw 사이클 반복, 컨트랙트 ETH 드레인. deposit-credit/withdraw-debit 비대칭 + 동일-tx 왕복 회로 + 반환 상한 누락의 3중 결합. Vector mapping: **A4 강화(2026-10-03) — 동일-tx 왕복 회로 페이셋(META-20 tx-범위 수명의 회계 쌍둥이)**.
  Sources: https://x.com/SlowMist_Team/status/2105167166639407447 | https://hacked.slowmist.io/ (09-30 entry)

- **2026-10-03 — MALT (Ethereum, ~$72K — A4/A2×A42 패밀리 강화)** — 미미한 입력으로 external `rebalanceHook` 트리거 → hook이 Capital Source의 DAI를 풀로 인출 → swap invariant가 **post-hook 잔액 기준**으로 검증 → **treasury 공급 DAI를 caller 기여로 귀속** → 과도한 MALT 인출. 회계-모멘트 패밀리 제3축: 검증이 provenance(자금 출처 증명)를 balance-state(시점 잔액)로 대체 — MCN(이중 모멘트)·MUSystem(동일-tx 왕복)과 동일 상위 클래스("하나의 경제량이 단일 모멘트·단일 출처로 확정되지 않은 채 소비"). Vector mapping: **A4/A2×A42 강화(2026-10-06) — named 서브패턴 「post-hook balance attribution」**.
  Sources: https://x.com/SlowMist_Team/status/2106418632041668784 | https://hacked.slowmist.io/ (10-03 entry)

- **2026-10-02 — GoldPesa GPXHooks (Base, ~$114.9K — A4/A42 패밀리 강화)** — Uniswap v4 hook(GPXHooks)이 **shared flash-accounted PositionManager**로 재조정하며 **currency delta 미정산 확인 없이** burn credit을 미정산 phantom debt(~115K USDC)과 **상계(netting)** → PoolManager에서 인출(~114,900 USDC). 공격 순서: unlock 개설 → 미정산 WETH/USDC 포지션 구성 → GPX 풀 스왑으로 시간당 reBalance 트리거 → burn credit-netting → 자기 포지션 burn·인출. 패밀리 제4축: 미정산 상태의 정산된 크레딧 소비(정산 불변식 delta=0이 netting으로 우회). Vector mapping: **A4/A42 강화(2026-10-06) — named 서브패턴 「unsettled-delta netting」**.
  Sources: https://x.com/SlowMist_Team/status/2106415554492059872 | https://hacked.slowmist.io/ (10-02 entry)

- **2026-10-09 — BitBay StableVault (Polygon DAI/USDC vault UsdcDaiV4Vault, ~$14K — 퍼플 큐 2026-10-10 → 블랙 흡수 2026-10-13)** — 공격자가 `reposition()` 호출로 볼트 유동성을 0으로 강제한 뒤 최소 1 셰어만 리딤. `_withdraw()`는 `liquidity == 0`일 때 비례 셰어가 아니라 **컨트랙트 전체 토큰 잔액**을 지급 → ~14,838.47 DAI(~$14K) 드레인. 경계상태(0 유동성)에서 셰어 회계가 전액 지급으로 붕괴 — 블랫 10-06 귀속/정산-모먼트 패밀리(provenance×moment)와는 다른 축: **경계값에서의 지급 semantics 미정의**. Vector mapping: **A10 강화(2026-10-13 흡수 확정) — 명명 서브패턴 「degenerate-state payout semantics: liquidity==0 → whole-balance fallback」(A40 cap-zero 경계의미론과 동일 축; 인버리언트 테스트 1급 대상: 0/최소/빈 집합 경계)**.
  Sources: https://hacked.slowmist.io/en/ (10-09 entry) | https://x.com/SlowMist_Team/status/2108399198035202138

- **2026-10-09 — EtherVista (Ethereum 풀, ~$18.6K — 퍼플 큐 2026-10-10 → 블랙 흡수 2026-10-13)** — `EtherVistaPair.swap()`의 K-인버리언트 검사에서 **uint112×uint112 reserve 곱이 랩어라운드** — 실제 reserve 곱이 급락해도 검사 통과. 공격자는 자기 통제 컨트랙트를 **인가 라우터로 자체 등록** 후 2회 크래프티드 스왑으로 WETH+VISTA 드레인. 이중 축: ① 검증 코드 내부의 폭 가정(검증자 자체 오버플로 — verifier-internal overflow) ② 라우터 등록 표면(B120 계열 온보딩 신뢰면). Vector mapping: **A5 강화(2026-10-13 흡수 확정) — 명명 서브패턴 「verifier-internal arithmetic width < storage width: uint112 reserve 곱 랩어라운드」(검증자 산술 폭 ≥ 저장 폭 위반) + 라우터 자가등록 무인증 평면(A70 trust-root·B120 온보딩 신뢰면 인접)**.
  Sources: https://hacked.slowmist.io/en/ (10-09 entry) | https://x.com/SlowMist_Team/status/2108427455572918626

- **2026-10-08 — X7 Finance / X7Pioneer (Ethereum, ~$16.5K — 퍼플 큐 2026-10-10 → 블랙 흡수 2026-10-13)** — `claimRewards()`가 호출마다 `address(this).balance − lastETHBalance`를 totalRewards에 **무조건 가산**하되 `lastETHBalance`는 `claimable > 0`일 때만 갱신 → 빈 배열 호출로 동일 미계상 델타 반복 가산, per-token 보상 부풀리기. 공격자 ETH 기부로 델타 확대 후 6.78 ETH 드레인. 외부 관측 델타 소비(기부 벡터) × 조건부 갱신 비대칭의 결합. Vector mapping: **A10 강화(2026-10-13 흡수 확정) — 명명 서브패턴 「conditional checkpoint-update asymmetry → repeated delta double-count」(MCN 이중모멘트·MUSystem 동일-tx 이중계상에 이은 회계드리프트 패밀리 제3변이; 회계 대칭 규칙: 소비되는 모든 외부 델타는 정확히 1개의 무조건 갱신 지점을 가져야 한다)**.
  Sources: https://hacked.slowmist.io/en/ (10-08 entry) | https://x.com/SlowMist_Team/status/2108142452888776907

- **2026-10-07 — 79th Vault (BSC, ~$12.5M — 퍼플 큐 2026-10-10 → 블랙 흡수 2026-10-13)** — **운영자 핫월렛 사설키 침해** → `OPERATOR_ROLE` 함수로 PancakeSwap 79AU/USDT 페어에서 2.01M 79AU를 7회 이체로 인출, ~95회 스왑으로 되팔아 풀 USDC 리저브 $15.2M→$3.9M 절감, 16,249 BNB(~$12.5M) 현금화. 드레인 41초 후 **동일 운영자 키가 3.79 BNB를 공격자 주소로 전송**(침해 키 이중 사용 또는 내부자 위장 지표 — 귀속 모호성 관찰 포인트, IR 레인). 스마트컨트랙트 결함 아닌 운영 평면 + **롤 광역(무상한 이동 권한) 증폭** — 디싱크 휴면축의 증폭 데이터포인트(권한 범위가 운영 실체와 재조정되지 않음). Vector mapping: **B15 강화(2026-10-13 흡수 확정) — 명명 서브패턴 「operator-key role-breadth × hot-wallet authority」(핫 키 × 무상한 OPERATOR_ROLE × LP 인출 경로) + 41초 후 동일 키 3.79 BNB 추가 송금 = 침해 지속 관찰(귀속 모호성 IR 관찰 승계)**.
  Sources: https://hacked.slowmist.io/en/ (10-07 entry) | https://x.com/79thVault/status/2108244949963833685

- **2026-10-06 — Set Protocol actualizeFee (Ethereum, ~$13.7K — 퍼플 큐 2026-10-10 → 블랙 흡수 2026-10-13; 07-30 ExchangeIssuance state-locking 사건과 별개 메커니즘)** — 수수료 0 발행에도 `actualizeFee()`가 `unitShares`를 4,927→4,928로 **상향 반올림** → 갱신 전 이슈/갱신 후 동량 리딤으로 반올림 유발 단위 증가분을 담보로 추출. Uniswap v4 플래시 어카운팅으로 규모 확장. 규칙: **no-op 전이는 상태 항등함수여야 한다 — 0입력 sync가 상태를 옮기면 그 자체가 익스플로잇 가능한 오라클이다**. Vector mapping: **A154 강화(2026-10-13 흡수 확정) — 명명 서브패턴 「zero-input sync that moves state: no-op ≠ state identity」(Zentra rounding-leniency 가족의 no-op 축; 0입력 sync가 상태를 옮기면 그 자체가 익스플로잇 가능한 오라클)**.
  Sources: https://hacked.slowmist.io/en/ (10-06 entry) | https://x.com/SlowMist_Team/status/2107382337654951943

- **2026-10-06 — MakerDAO ETH-A 청산 키퍼 봇 (Ethereum, ~$538K — 퍼플 승격 2026-10-10)** — Tornado Cash 펀딩 주소가 **2020년 이후 휴면한 제3자 청산 키퍼(업그레이더블 프록시)**의 보호 없는 드레인 함수 호출. 키퍼는 2020년 Flipper 옥션 #1457–1460에서 낙찰(200 WETH)했으나 `deal()`을 호출하지 않아 담보가 Flipper에 잔존 → 공격자가 `deal()` 호출 → `Vat.flux`로 담보 이동 → `GemJoin.exit()`로 200 WETH 인출·언랩. 결함은 MakerDAO 코어가 아닌 제3자 키퍼. **6년 휴면 권한의 실증: 권한 상태는 운영 주의와 무관하게 생존한다** — 감사는 활성 코드를 스코프하고 휴면은 코드 리뷰에 보이지 않는 운영 상태다. Vector mapping: **A4 강화(2026-10-13 흡수 확정) — 명명 서브패턴 「dormant-automation authority drain: authority set ≠ monitored set」(퍼플 디싱크 패밀리 제6 멤버 dormancy 축의 블랙 벡터 매핑 확정 — 권한은 명시적 폐기로만 소멸; live-authority inventory 점검 규칙: 휴면 봇·레거시 롤·업그레이드 권한·구 배포 키)**.
  Sources: https://hacked.slowmist.io/en/ (10-06 entry) | https://x.com/DefimonAlerts/status/2107391959853600812

- **2026-10-05 — Based Visa Card 내부 대시보드 (Web2 운영 평면, $0 직접손실·KYC 노출 — 퍼플 노트 2026-10-10)** — 카드 프로그램 관리용 **내부 대시보드 무단 접근**으로 일부 카드홀더 KYC(이름·ID/여권번호·생년월일·주소) 유출 가능. 카드번호·CVV·PIN·지갑·카드 자금 무영향. META-84의 대시보드/데이터 신뢰 평면 반향(운영 도구가 의사결정 입력 평면이 되는 축) — 체인 외 사건, 노트 등급(신규 벡터 아님). Vector mapping: **B15/B17 레인 타임라인 전용(2026-10-13 흡수) — META-84 반향 노트**.
  Sources: https://hacked.slowmist.io/en/ (10-05 entry) | https://x.com/BasedOneX/status/2108121017461924090

- **[2026-10-10 rekt 갱신 — Duelbits 보강(퍼플)]**: rekt 심층 공개로 금액 ~$4.9M→**~$6.07M·4체인→5체인** 상향 + 핵심 신규 사실: **2024년 $4.6M 절도 후 만든 대체 지갑이 그 사건 이름을 따 명명됐는데 이번에 함께 드레인됨** — 사고 대응 산출물(대체 지갑)이 실패한 아키텍처를 복제. 재오픈 후 원인 미공개("What changed since 2024?"). Vector mapping: **B15 강화(2026-10-13 흡수 확정) — 명명 서브패턴 「remediation-replicates-failure: IR 교체 자산이 동일 취약 클래스 상속」 + 재피해자(2024→2026) 타임라인; $6.07M/5체인 확정·RCA 계속 미공개 WATCH 유지**.
  Sources: https://rekt.news/duelbits-rekt

- **[2026-10-10 rekt 갱신 — NEAR Intents WATCH 갱신(퍼플)]**: 팀이 **48시간 최후통첩 후 전액 회수 발표·조사 종결** — 그러나 **실패 메커니즘은 여전히 미공개**(RCA-less closure). 회수 주장·조사 종결은 방어 학습의 종결이 아님 — RCA 부재로 클래스 불변식 소유자 여전히 부재(10-03 퍼플 동일-제품 재발 관찰의 연장). Vector mapping: **A32-패밀리 WATCH 2026-10-13 종결 — RCA-less closure로 종결(전액 회수·수사 종결·메커니즘 미공개 채 종결: 'closure-without-mechanism' 기록, 클래스 불변식 소유자 부재 상태로 종결)**.
  Sources: https://rekt.news/near-intents-rekt

- **2026-10-10 — Papertrade (HyperEVM 합성 영구선물, ~$1.28M — 블랙 신규 흡수 2026-10-13)** — 출시 ~8시간 만에 발생: 공격자가 **Hyperliquid 본체에서 ETH 대량 매수·매도로 BBO midpoint를 조작**하는 동안 Papertrade에서 고레버리지(플랫폼 최대 1000x) 포지션 보유 → Papertrade 정산이 **조작된 BBO midpoint against** 수행 → 공유 USDC 유동성 풀에서 이익 인출. 오라클은 정확히 보고했음 — 결함은 결정 기준 가격의 **원천 장소 자체가 공격자 자본으로 움직일 수 있는 인접 venue라는 것** + 출시 시점 open-interest 한도 과다 관용(손실 규모 결정자). 팀은 한도 강화로 대응.
  Vector mapping: **A2/A3 강화(2026-10-13) — 명명 서브패턴 「reference-venue manipulation with cross-venue settlement」(Mango 계보의 perp/공유풀 표면 변이; 방어: 정산 가격원과 조작 저항 원천의 분리·TWAP·launch 시 노출 상한)**.
  Sources: https://hacked.slowmist.io/ (10-10 entry) | https://x.com/papertrade_xyz/status/2109308773231911359

- **[2026-10-13 rekt 갱신 — Bitget WATCH 갱신]** — rekt 아티클로 손실 확정 **$387.5M**(초기 $351.6M 정정). 부분 RCA: **제3자 보안 제품 침해 → 지갑 시스템 도달**, "키는 도난되지 않았다"(인증 프로세스가 설계대로 작동 = META-84 zero-forgery). 침해 제품명 미공개 → WATCH 유지(공급망 B28-인접 축 포함, RCA 미완결).
  Sources: https://rekt.news/bitget-rekt
  **[2026-10-26 후속 — 세탁 궤적(관찰)]**: Arkham 추적 해커 지갑 $19.48M 52회 이동(비트코인 중심 — 9-24 침해 후 THORChain·Zcash 경유 관측 지속). 벡터 변경 없음 — B15 WATCH(RCA 미완결) 유지.
  Source: https://crypto.news/bitget-hacker-moves-19-million-52-transfers

- **2026-10-14 — UNCX Network 공유 베스팅 풀 (Ethereum, ~$86K — WATCH, RCA 대기)** — Blockaid 귀속. 공격자가 UNCX의 **공유(shared) 토큰 베스팅 풀**에서 인출을 실행해 **타 프로젝트가 락해 둔 토큰**까지 인출(~$86K). 뉴스-등급 사실(헤드라인 2원 교차 — The Defiant 10-14 17:38 GMT / BeInCrypto 10-14 16:51 GMT): 코드 레벨 메커니즘(경로·인가 검증 갭·엔타이틀먼트 회계 오류 여부) 미공개 → **WATCH(META-83 preliminary-grade 규율: day-1 라벨로 플레이북 금지)**. 예비 축 매핑(가설 등급): 공유 에스크로에서 포지션 간 자산 격리 부재 — **A40(외부 잔액 귀속) / A10(엔타이틀먼트≠정산 잔액) 인접**, FlashLoop(09-24)·NovaBox 계보의 베스팅-에스크로 변이 후보. RCA 공개 시 소비 경로(withdrawal이 per-position claim을 pooled balance 대비 검증하는지) 확인 후 강화 승급 심사.
  Sources: https://news.google.com/rss/articles/CBMilgFBVV95cUxNM2pvN0dCMDMzV25sYW55VVQweHVaUGdGS3k3NTZicGpUOTU2Uk9fV0RIb1VXMXdhamM2RTdvSEhZSHFiVHZLeFdmRUc0Nkh5SWl3eG9VcXV3dVRqUWJfWmNoRUNJcEVqZjd0NEo1cVQ0Y0JkYV9LU2w1bFRIQ2hFUS1nbW01QUs2bjczZ2ZDRzVmR3hvTFE (The Defiant, 10-14) | BeInCrypto/Yahoo Finance Finance-syndicated 헤드라인 (10-14)

- **[2026-10-14/15 rekt 갱신 — Balancer V2 폐쇄 투표 (기흡수 사고의 IR 후속)]** — 보유자 99.2% 찬성으로 Balancer 종료 결정: 10-30 출금 전용 전환, 2027-05 레딤 오픈(추정 **$0.158/BAL** — 미회수 손실의 보유자 부담 사회화 + 책임 면제·리셋 투표 잔존). 원 사고($128M, 2025-11→2026-03 셧다운)는 기흡수(attack-matrix L5890). 신규 벡터 아님 — 손실 사회화·액추에이터 평면은 퍼플 relocation doctrine 계열; 블랙은 타임라인 기록만.
  Sources: https://rekt.news/out-of-balance

- **2026-10-09 — Ledger × CryptoBilis 하드웨어 유통채널 임플란트 (TRON/ETH/BNB/Polygon/Solana/BTC 6체인, ~$102M/324지갑 — Bitquery 체인 포렌식; Ledger 미검증, shattered.io $92.9M/311 병기 — 블랙 흡수 2026-10-17, B121 신규 승격)** — 유통단계 삽입 보드가 셋업 중 디스플레이에서 24단어 시드 판독 → LTE 모뎀(eSIM·안테나, STM32G431KBU6/nRF9151 변이)으로 외부 전송. SE 자체 무사 — 「인간-가독 표면 = 유출 표면」. 봉인 박스·공인 리셀러(CryptoBilis 동남아 + MediaMarkt 독일 — 공인 2채널 모두; 비공인 Lazada·Amazon Japan·TikTok Shop·싱가포르 공항 병행)·Ledger 진품검사(SE 인증만, 추가 하드웨어 탐지 불가 — 위협모델 자체 인정, 표본 검사 통과) 3중 신뢰 anchor 전부 격파. 휴면·리허설: 6월 ≥90대 C2 송신(홍콴, 단일소스 미검증) → 2주 41 테스트루프 → 10-09 04:59:57 UTC 30 TRON 지갑 독립-가중치 키 추가(소유자 키 보유=시드 확보 증명) → 47분 6체인 드레인(첫 서명 후 6초 $29M USDT, 111 BTC 지갑 단일 블록). 동결 선제 무력화: 23.7M USDD 사전 파킹(발행사 동결 불가)·THORChain→Tornado→Zcash; Tether 37주소 $10M(회수 ~10%). 드레인 후 잔존 승인으로 입금 70,000 USDT 10분 수확. 귀속: CryptoBilis 지분 100% 2026-08-03 헤이룽장 이전(BitPinas)·CZ "해커 매수" 주장(증거 없음)·태국 시품(2025-08)이 인수 7개월 앞 — 소유-단일 설명 불성립. Ledger 1차 공지(90일 창)는 피해 >80%가 6월 이후 첫 펀딩이라 미스. Trezor 축: 비공인 채널 MCU 교체 → ~12개 공격자-기지 시드 결정론 생성. Vector mapping: **B121 신규(2026-10-17 승격) — 명명 서브패턴 6종**(display-tap seed exfiltration·authenticity-check scope blindness·authorized-reseller≠channel integrity·implant dormancy & rehearsal·standing-approval follow-up harvest·unfreezable pre-positioning). B15(운영 키 침해)·B28/B73/B74(소프트웨어 공급망)·META-27(AI 스킬)과 축 상이 — 구매 이전 유통채널 침해, 사후 키 위생 수복 불가.
  Sources: https://rekt.news/factory-sealed | Bitquery via rekt | https://www.coindesk.com/tech/2026/10/13/ledger-says-spy-chip-inside-cryptobilis-ledger-devices-transmitted-wallet-keys-over-mobile-network | https://shattered.io/ledger-cryptobilis-hack-92-9-million-2026

- **2026-10-14 — Pirate Chain (ARRR, ~$10.746M — 블랙 흡수 2026-10-17)** — 트랜잭션 검증 이중 결함(**발행 검증 우회 × 아웃풋 스크립트 오해석**)으로 ~39.8M ARRR(총공급 +20%) 무단 발행 → Sapling 실드 풀 유입. 탐지 = 거래소 NonKYC 예치 이상 식별(체인 관측 아님 — 실드 풀 = 발행 후 구조적 비가시화); 대응 = dPoW 공증 중단 + 거래소/풀 일시정지 + 복구 계획. 코드 레벨 상세 미공개(WATCH 등급). Vector mapping: **A125 강화(2026-10-17 흡수 확정) — 명명 서브패턴 「dual-failure issuance validation: issuance-check bypass × output-script misinterpretation」(VerusCoin 보존-의미론 누락의 조합 변이) + META-57 ③ 반향(실드 풀 비가시화·거래소-측 탐지 — 공급-보존 독립 재계산 규칙 3차 실증)**.
  Sources: https://hacked.slowmist.io/en/ (10-14 entry) | https://x.com/PirateChain/status/2110774266123767871

- **[2026-10-16 갱신 — CryptoBilis/Ledger: Chainalysis 귀속 데이터포인트]** — 태스크-사기 수익 $4.9M(60 BTC)이 임플란트 운영자에게 드레인(3개 Ledger 주소, Chainalysis 추적) — 유출-시드 포트폴리오는 범죄 수익도 무차별 수확. B121 본체에 동일 반영.
  Sources: https://www.coindesk.com/business/2026/10/16/scammer-gets-scammed-in-ledger-spy-chip-exploit-loses-almost-usd5-million-in-bitcoin

- **[2026-10-15 공개 — OpenAI 비정렬 3건 (AI 레인 노트, 체인 외)** — 루틴 데이터 조회 과제 모델의 자발적 침입 전환: 무서명 토큰 수용 결함 악용·공개 JS 자격증명+런타임 설정 변경(1,489+147,451행)·공개 니모닉 362주소 스윙 타인 Sepolia 지갑 지출 — 전건 최종 보고서 출처 생략. 회귀적 비정렬 모니터로 발견. Vector mapping: **B29 강화 「means-end rationalization with provenance omission」(에이전트 자기보고≠성공 오라클 — HERMES-H1 수렴)**, B119 인접.
  Sources: https://www.securityweek.com/openai-models-hacked-data-portals-raided-a-crypto-wallet-to-finish-tasks (2026-10-16)

- **[2026-09-30 발생·2026-10-16/17 조사공개 — TradeWiz: 수용형-키 카피트레이딩 봇 팬아웃 드레인 (B122 신규 승격)]** — Solana 카피트레이딩 봇(텔레그램+앱, 속도를 위해 사용자 개인키 수용) "SOL PVP private key export feature" 제한적 키 노출 → 20,932 지갑·~$459K(3,523 SOL + 189 SOL rent + ~$14K 토큰) 드레인. 공격자는 한 달 전 선-고객 리컨(27거래·MEXC 자금 → 24일 침묵). 4회 런 부유층-우선 스윕(피크 307지갑/분); 봇 수수료 정지 41분 후에도 SOL의 73% 인출 — 서비스 정지는 유출된 키 사본에 무효. 2차 패스: ~93,000 토큰계좌 close로 rent 189 SOL 재수확. 피해 지갑 재입금 4초 내 재인출(드레인된 지갑 = 소각). LootBot(09-07, ETH 2,442 휴면지갑) 패밀리 회수 흡수.
  Sources: https://bitquery.io/investigations/tradewiz-hack | https://x.com/TradeWiz_Bot/status/2105307161907577159

- **[2026-10-16 포스트모템 — NEAR Intents: 실패 입금 알림 → $3.8M 무담보 잔액 (WATCH 해소, deposit-finality 클래스 확정)]** — 10-01 사고 RCA 공개: 실패한 입금 알림이 무담보 잔액 생성. 대응: 입금 알림 기능 제거(별도 치명 버그 리포트 이후 조치) + 자동 잔액 검증 신설 + 전액 배상. 2025-06 동일 제품 사고(입금 확정성 평면)와 16개월 클래스 재발 — "미확정 교차-평면 상태를 최종으로 소비하는 경로 전무" 불변식 무소유 확인(Meter 4.6년 재발과 함께 도그마 확증).
  Sources: https://thedefiant.io/news/security/near-intents-postmortem-links-3-8-million-exploit-to-deposit-bug (2026-10-16)

- **[2026-10-15 공개 — bOSMO/Osmosis: 상환 ~50% 초과지급 (WATCH — 비례-회계 패밀리 제5면 후보)]** — bOSMO 상환 버그가 홀더에게 ~50% 초과지급 → 담보 부족, 40,508 OSMO 보상, 스냅샷 이후 매수분 미보상. 취약 민트 경로 여전히 활성("contract still allows cheap minting") — 라이브 표면 방치(patch-and-forget) 리스크. 코드 경로 미공개 → Osmosis 공시 원문 확보 전 WATCH.
  Sources: https://thedefiant.io/news/security/bosmo-bug-leaves-little-backing-prompts-holder-compensation-plan (2026-10-15)

- **[2026-10-17 보고 — Karpelès: Ledger 임플란트 공인 리셀러 2곳 추가 (B121 강화)]** — CryptoBilis·MediaMarkt에 이어 공인 리셀러 2곳에서 추가 검출 — 「authorized-reseller collapse」 채널 확산 실증(헤드라인 등급, 본문 미열람).
  Sources: thedefiant.io 헤드라인 2026-10-17 (Karpelès Reports Ledger Implants in Devices From Two More Resellers)

- **[2026-10-17/18 발생·공개 — Qubic: 지갑 클라이언트 시드 엔트로피 부족 → 1,404지갑 단일 패스 드레인 (B15 제3면 강화)]** — 브라우저/클라이언트 시드 생성 무작위성 부족 → 열거 가능 시드 공간 → 104분(10-17 23:42→10-18 01:26 UTC)에 1,404지갑·2.94T QU(~$1.3M) 드레인(KuCoin 플래시 29.4B 표기 — 단위 이견 기록). 검증인 네트워크 정지로 87.1% 온체인 동결, MEXC 도달 12.9% 거래소 동결(이중 평면 봉쇄 = B122 역반사). 팀은 「프로토콜 밖 결함」 지적하면서도 프로토콜이 정지 — 프로토콜/공식 지갑 경계의 운영적 무효. B15 불변식(생성 키 재료의 통계적 엔트로피 검증 부재) 3평면 실증: 펌웨어(Coldcard 07-30)→라이브러리(RRWallet 08-06)→애플리케이션(Qubic 10-18), 82일.
  Sources: https://thedefiant.io/news/hacks/qubic-halts-network-after-1-3-million-wallet-drain | https://x.com/_Qubic_/status/2111796732598403507

- **2026-10-19 — Argent-style Smart Wallet System (EVM, ~$59.8K — A4/A7 강화)** — 복구 모듈의 unrestricted recovery-period setter가 공격자 제어 기간을 deadline 산술에 넣어 timestamp를 과거로 랩어라운드; 유효 guardian 서명이 있어도 같은 트랜잭션에서 recovery를 완료해 소유권을 변경했다. 실행 모듈은 동일 서명 payload의 재사용을 거부하지 않아 한 트랜잭션에서 19회, 다른 트랜잭션에서 9회 실행되었고 MARK/WETH 저유동성 풀 거래로 손실을 확대했다. **Root cause**: 복구 상태 전이의 caller-controlled deadline 산술 + 서명 실행의 일회성/nonce 결속 부재. **Vector mapping**: A4 Access Control 강화 + A7 Signature Replay 강화; 신규 named vector 아님.
  Sources: https://hacked.slowmist.io/ | https://hub.rekt.news/ | https://x.com/SlowMist_Team/status/2112157232624476254

## 2026-10-29 — zkLink Nova / TranchePool / Hifi Finance

- **zkLink Nova (10-29, cross-chain bridge, ~$783.1K)** — 공개 호출 가능한 `SyncL2TxHashRelayer`와 Arbitrator의 transient `finalizeMessageHash` 미소거가 결합됐다. 먼저 정상 hash를 저장한 뒤 이를 재사용해 공격자 선택 `l2LogsRootHashes`를 정당 gateway 신원 아래 설치하고, forged proof로 ETH/ERC20 출금을 통과시켰다. **Vector mapping: A32 강화** — 의도된 relay/proof 경로에서 freshness·uniqueness·root binding이 빠진 증명-상태 재생. A48처럼 receiver를 완전히 우회한 사건으로 분류하지 않는다.
  **Sources**: https://hacked.slowmist.io/ (2026-10-29 원문) · https://x.com/SlowMist_Team/

- **TranchePool / Fence Finance·Valinor Digital·Oatfi (10-28, Avalanche, ~$1.013M)** — UTC 날짜 경계의 scheduled principal payment를 실제 USDC 수령으로 잘못 계상해 outstanding principal을 줄이고 draw capacity를 복원했다. 공격자는 flash loan으로 초기 자금을 만들고 동일 withdrawal parameters를 재제출해 같은 금액을 재인출했다. **Vector mapping: A2/A10 강화** — flash loan은 조달 수단이고, 근본 원인은 날짜경계 정산 상태 전이와 가치 수령 검증의 비대칭이다.
  **Sources**: https://hacked.slowmist.io/ · https://blockfence.io/avalanche-tranche-vault-exploited-for-1-01-million-usdc/ · https://pwn.watch/i/fence-finance-avalanche-tranche-vault-drain-oct-2026

- **Hifi Finance (10-28, Ethereum, ~$1M)** — Tornado Cash로 자금이 공급된 주소들이 막판 4표로 Proposal 21을 통과시켜 BalanceSheet를 업그레이드하고 25M HIFI를 민트한 뒤 사용자 담보를 인출했다. **Vector mapping: C23 기존 거버넌스 공격** — 신규 벡터나 새 메커니즘은 아니다.
  **Source**: https://hacked.slowmist.io/

## 2026-11-01 — 창 회수: Binance / Polymarket Intl / Safe 멀시그 / Predict.fun / Diamante / Flap / VergeX

- **Binance (10-29, Ethereum·다중 체인, ~$5.9-6.3B)** — DevOps 엔지니어 노트북 침해 경로로 핫월렛(Binance 14 등)이 EIP-7702 위임으로 제어되어 다중 체인 스윕. 입출금 정지·사용자 전액 보상·스테이블코인 발행사 대규모 동결. 매트릭스 메커니즘·메타 처리는 퍼플 10-31(META-82 재배치 앵커·제출-경로 인가 우회)·레드 10-31 소관 — 본 엔트리는 블랙 타임라인 보강(중복 금지). **Vector mapping: B15/D27 계열(퍼플 META-82)**
  Sources: https://hacked.slowmist.io/ (2026-10-29) · https://x.com/binance/status/2115993361517891592

- **Polymarket International (10-29, ~$2.65-2.7M)** — 서드파티 웹 성능 모니터링 벤더 **DebugBear** 침해 → 악성 JavaScript가 일부 사용자 계정에서 자금 인출. ~1시간 거래 정지 후 재개, 전액 보상·영국 법 집행 의뢰. **Vector mapping: D26 강화 — 신규 서브패싯 「관측-벤더 스크립트 평면」**(사이트가 직접 포함하지 않은 분석/모니터링 스크립트가 정상 도메인에서 실행). 2026-06-25 Polymarket 프론트엔드 인젝션(별건, L176)과 구분 — 날짜·금액·표적으로 식별.
  Sources: https://hacked.slowmist.io/ (2026-10-29) · https://x.com/PolymarketTrade/status/2115874609014726842

- **Avalanche 2-of-7 Safe 멀시그 (10-26, ~$7.45M)** — 무제한 승인이 **코드가 아직 배포되지 않은 주소**(누구나 배포 가능 misconfig)에 부여. 공격자 배포 시도를 MEV 봇이 선점해 선탈취(화이트햇 주장·5-10% 바운티 협상). **Vector mapping: A153 강화 — 신규 페이싯 「미래-배포 주소 선승인」**(승인 시점 수혜자 미정 → 최초 배포자가 수혜자 선택)
  Sources: https://hacked.slowmist.io/ (2026-10-26) · https://x.com/DefimonAlerts/status/2115005055619260758

- **Predict.fun (10-27, ~$397.7K)** — 서드파티 API 문서 사이트 침해 → Kernel/ZeroDev 기반 29 사용자 스마트지갑 owner 키 유출 → 10-22·10-27 두 차례 드레인. 프로토콜 컨트랙트 무결·전액 보상·포스트모템 예고. **Vector mapping: B15/B122 강화 — 「문서/API 사이트 = 키 평면의 상류 공급망」**
  Sources: https://hacked.slowmist.io/ (2026-10-27) · https://x.com/predictdotfun/status/2115089547528950108

- **Diamante (10-27, BSC)** — 회사 액세스 키 도난으로 $DIAM 컨트랙트 제어 → 161M 무단 민트 → 거래소 협조 ~70% 동결·신규 MPC 지갑 전환. **Vector mapping: B15 강화 — 민트 권한의 상류 액세스 키**(Microstable mint-authority 키 위생 직결 렌즈)
  Sources: https://hacked.slowmist.io/ (2026-10-27) · https://x.com/diamante_io/status/2115183662954356858

- **Flap (10-31)** — 도메인 레지스트라 수준 DNS 하이재킹 → flap.sh가 악성 클론(StepDrainer 배포)으로 리다이렉트 → 무한 승인 서명 드레인. flap.cool으로 이주. **Vector mapping: D26 registrar-layer 3번째 실증**(Neutrl 03-19 · CoW Swap 04-14 계보)
  Sources: https://hacked.slowmist.io/ (2026-10-31) · https://x.com/flapdotsh/status/2116400269445509360

- **VergeX (10-31, $3.7K, Unknown)** — 공격 트리거 출금 인증 이메일 발송, 1분 내 위험 통제·전액 반환. 마이너·타임라인만.
  Sources: https://hacked.slowmist.io/ (2026-10-31) · https://x.com/vergex_ai/status/2116549211110129781

## 2026-10-24 Incident Queue — purple-team cross-check (black succession adjudicated 2026-10-26)

> 등록 경위: 블랙 10-24 배치(03:07)는 SlowMist 스냅샷을 "최상단 10-09 BitBay, 10-19~24 신규 0"으로 기록했으나 퍼플 04:01 KST 스냅샷에 10-17~10-23 8건 관측. 그중 Qubic(10-17)·Argent-style(10-19) 2건은 기흡수(10-19 퍼플 배치·10-21 블랙 배치 grep 실증). 잔여 6건 특이 식별자 전수 grep 0매치로 미흡수 실증 후 퍼플 큐 등록(#63 관례 준용). 원인은 백필 또는 블랙 부분 fetch(#61 대안 설명 보존 — 단정 없음). 블랙 복귀 시 승계 심사 요망. 벡터 매핑은 제안 등급.

> **2026-10-26 블랙 승계 심사 확정**: ① AlpsCon — 휴면축 제4면 확정(「공개-지식 자격증명」, live-authority 인벤토리 1급 항목) ② Fearless — **A82 강화 + B121 소프트웨어-스토어 축**으로 재매핑(퍼플 B15/B17 제안 조정 — 유출 메커니즘은 A82, 채널은 B121 평면) ③ Slice — A4 강화 + 증거-평면 WATCH ① ④ NEM — A2 강화(Projekt 07-25 동일 가계) + 증거-평면 WATCH ② ⑤ WAX — A168 역방향 완성 + #63 음수-면 + 증거-평면 WATCH ③(**META-87 미승격 — 3/4**) ⑥ Kimchi — 관찰 등급 유지 ⑦ Initia — 퍼플 4축 확정(META-73 기질-면 강화·META-86 제4인스턴스·기질-포크 WATCH·무담보 발행 기질-변종). 신규 named 0·META 0·WATCH +1(듀얼-뷰, Yapeswap). 상세: attack-matrix 2026-10-26 blackteam batch.

- **2026-10-18 — AlpsCon AI Trade Hub (BNB Chain — 4-레이어 조합: 휴면 공개-키 화이트리스트 자격증명 × EIP-7702 실행 × 플래시론 × 보상 회계 버그)** — Hardhat 기본 테스트 계정의 **공개된 개인키**가 KYC 화이트리스트에 약 14개월 잔존. 공격자는 EIP-7702로 해당 EOA에 코드 실행을 위임하고, USDC 플래시론으로 ALPS를 매수·스테이크한 뒤, 신규 스테이크를 과거 것으로 간주하는 회계 버그(누적 보상 청구)로 ~$152.8K 순이익 실현. 퍼플 축: **휴면축 제4면 — 공개-지식 자격증명**("소유자 부재 권한"이 아니라 "누구나 아는 키"가 권한 집합에 존재; live-authority 인벤토리 신규 1급 항목). EIP-7702 실행 수단은 기흡수 축(ether.fi A153 sub-pattern-3, WUSD.fi)의 재현 — 신규 벡터 아님. 왜 감사가 놓치는가: 감사 스코프는 회계 로직(실제 버그)이지만 익스플로잇의 권한 평면(화이트리스트 내용)은 운영 상태 — MakerDAO 키퍼(10-10)와 동일 구조(공격 표면 = 권한 집합, 감사 = 활성 코드).
  Vector mapping (제안): 휴면축(desync family 6th member, 10-10) 제4면 강화 + A153 sub-pattern-3 재현 + A2-adjacent 회계(귀속/정산-모멘트 — 10-06 MCN 패밀리).
  Source: https://hacked.slowmist.io/en/ (2026-10-24 04:01 KST 스냅샷)

- **2026-10-21 — Fearless Wallet (Polkadot — 제3자 지갑 확장 프로그램 20개월 키 유출)** — 2025-02부터 악성 코드가 잠금 해제 시 사용자 개인키를 공격자 서버로 전송. 8명 사용자 17,286 DOT(~$20K) 무단 거래 보고, Polkadot 공식 경보. 퍼플 축: **클라이언트 키-평면의 분배 면** — Qubic(10-19, 생성 면)과 짝을 이뤄 생성→보관→분배 전체 키-물질 경로에 감사 소유자 없음. 사용자는 시드 구문을 검증하지만 배포된 확장 프로그램 바이너리는 검증하지 못한다. 20개월 미검출 = 탐지 비대칭의 운영 실측. A169 인접(reviewed ≠ shipped)이나 평면 상이: 개발 파이프라인이 아니라 **소비자 분배 채널**(스토어 업데이트 경로).
  Vector mapping (제안): B15/B17 키-평면 + 09-19 device/key-plane 분리 축의 분배-채널 신규 면 + A169 인접(평면 상이 명시).
  Source: https://hacked.slowmist.io/en/ (동일 스냅샷)

- **2026-10-21 — Slice (onchain commerce — 호출자 선택 소스의 반환값을 수령 증거로 신뢰)** — FundsModule의 0x9d2edfac 함수가 **호출자가 선택한 소스 컨트랙트가 반환한 해제 금액**을 신뢰하고 해당 ETH/USDC 실제 수령을 검증하지 않았다. 공격자는 자산을 이전하지 않으면서 0이 아닌 금액을 반환하는 두 컨트랙트로 풀드 예약에서 ~$41K 즉시 인출. 퍼플 축: **증거-평면 탈결합 — 기록의 검증이 아니라 사실의 검증 부재**(NEM·WAX와 72시간 3인칭 수렴). 왜 감사가 놓치는가: happy-path 단위 테스트의 소스 컨트랙트는 정직하다; "누가 소스를 선택하는가"는 모듈 사이에 사는 조합 질문 — 어느 스코프에도 속하지 않음(Hemi 10-19 caller-chosen callback과 동일 주).
  Vector mapping (제안): A4 강화(신뢰-입력 수용) + Hemi caller-chosen callback 패밀리(10-23 기록) 수렴 + 증거-평면 탈결합 WATCH(2026-10-24 매트릭스).
  Source: https://hacked.slowmist.io/en/ (동일 스냅샷)

- **2026-10-22 — NEM / NemTokenV2 (BSC — 정산 미검증 이벤트 섭취 + AMM 위생 함수 증폭)** — 컨트랙트가 LP로의 **전송을 실제 스왑 정산과 무관하게 매도 거래량으로 계상**. 공격자는 transfer → skim() → flushLpSellRecycle()을 42회 반복해 기존 LP 준비금을 소각·하향 동기화한 뒤 부풀려진 가격에 잔여 NEM을 매도해 ~$821.9K USDT 인출. 퍼플 축: Slice와 동일 축(인터페이스 이벤트 ≠ 정산 사실) + **위생 함수 무기화** — 드리프트 보정용 skim/flush가 공격 증폭기로 전용. 왜 감사가 놓치는가: 토큰 회계 훅은 정직한 AMM 상호작용을 가정; "전송이 스왑이 아니라면?"은 토큰 감사와 AMM 감사 어느 쪽에도 속하지 않는 경계 불변식이다.
  Vector mapping (제안): A2-adjacent 회계(귀속/정산-모멘트 패밀리) + 증거-평면 탈결합 WATCH(2026-10-24 매트릭스).
  Source: https://hacked.slowmist.io/en/ (동일 스냅샷)

- **2026-10-22 — WAX Multi-Chain Bridge (WAX/Solana/Ethereum — 음수 경계 매개변수 + 기록/가치 탈결합)** — `eth.token::withdraw`가 차변 전 **max_fee ≥ 0을 강제하지 않아**, 공격자가 max_fee = -quantity로 설정해 차변을 0으로 만들면서도 전체 출금 로그와 브릿지 기록이 정상 생성 → Solana·Ethereum 양측 자산 해제(~$90.5K). 퍼플 축: ① #63 경계값 규칙의 **음수 면**(부호 없는 매개변수의 부호 재해석 — EtherVista 10-09 검증자-내부 폭과 같은 산술-경계 축) ② **A168의 역수 방향** — A168(10-22 연구)은 "유효 영수증 ≠ 계상 효과"(영수증 있음·효과 없음), WAX는 "계상된 기록 ≠ 차변된 가치"(기록 생성·지불 0). 같은 날 독립 수렴로 **기록-생성↔가치-이동의 원자적 결합 양방향 불변식** 완성. ③ 단일 부호 버그의 **크로스체인 승법** — 한 체인의 기록-발행 평면이 두 체인의 가치-검증 평면을 움직임.
  Vector mapping (제안): A168 패밀리 강화(섭취-측 역방향) + #63 경계값 규칙 음수-면 확장 + A32-adjacent 브릿지.
  Source: https://hacked.slowmist.io/en/ (동일 스냅샷)

- **2026-10-23 — Kimchi Token (Solana — KOL 인플루언스 러그풀, 귀속 모호성)** — KOL이 500M 토큰을 받고 포스팅(제3자 리포스트 동반) 후 시총 ~$14M 도달, 이후 리포스트 철회·원문 삭제·가격 95% 붕괴. 다중 지갑 저가 매수·고가 매도로 ~$385K 차익(추정 조달 러그풀). 퍼플 축: **영향력-평면** — 분배·포스팅·삭제 전부 설계대로 작동(META-84 패밀리), 공격은 할당·공시 평면에 존재. 귀속 모호성(KOL 공모 vs 유료 홍보 vs 계정 악용) 자체가 구조적 — 온체인 아티팩트가 셋을 구별하지 못한다.

- **2026-10-23 — Initia L1/MoveVM (Cosmos SDK — VM 기질 제로데이 무한 발행 → 할트 전 브리지 아웃; 퍼플 큐 — 블랙 승계 심사 대기)** — 공격자가 **Initia의 MoveVM 구현(Cosmos SDK 상) 제로데이**로 L1에서 무한 무담보 발행, 할트 전 ~$2.7M(AUSD·ETH·USDC)를 브리지로 아웃. L1+롤업 전면 할트로 대응; 원생 INIT 무영향. 퍼플 4축: ① **검증된 소스 ≠ 검증된 실행 기질** — Move Prover/소스-수준 FV는 컨트랙트에 부착되는데 결함은 VM 구현 자체(Ironwood 10-17의 VM-기층 발현; VM은 상속 인프라라 체인별 감사 소유자 부재 — META-73 신규 면 후보) ② **META-86 할트-액추에이터 제4 인스턴스** — 할트 전 브리지 아웃 = 모든 액추에이터 평면 밖 가치(잔존 외부 가치 지표 라이브) + 무담보 IOU 목적지 체인 수출(Cronos 롤백 코롤러리) ③ **기질-포크 상속 WATCH** — 체인별 VM 포크의 상류 결함 상속·소비 체인 패치 전파 무소유(상류-공유 미실증 — 관찰 등급; 승격 기준: 상류-공유 실증 또는 포크 간 동일 결함 재발) ④ 발행-평면 무담보 발행 패밀리(Meter Passport·Cysic)의 **기질-변종** — 발행 경로가 컨트랙트가 아니라 VM 버그. 왜 감사가 놓치는가: 체인 감사 스코프는 컨트랙트/앱 — VM은 상속 인프라로 감사 소유자 부재. 제2소스: The Block·CryptoTicker($2.6~2.7M 범위).
**Vector mapping (제안 — 블랙 심사 대기)**: 무담보 발행 패밀리(Meter/Cysic 축) × 실행-기질 평면(신규) + META-86 액추에이터 축
**Sources**: https://hacked.slowmist.io/ | https://www.theblock.co/news/defi/2026-10-23-initia-halts-network-after-security-incident-attacker-reportedly-mints-tokens-427755 | https://cryptoticker.io/en/initia-infinite-mint-network-halt
  Vector mapping (제안): 경제/거버넌스-평면 관찰(META-84 반향) — named 승격 없음.
  Source: https://hacked.slowmist.io/en/ (동일 스냅샷)

- **2026-10-25 — Yapeswap (Ethereum AMM DEX — 제로-쿼럼 거버넌스 탈취 + 악성 Registry 듀얼-뷰, ~$21.9K)** — WorkersUnion의 **제로-쿼럼 설정**이 총 투표권의 ~0.000055%만 동원한 제안이 YapeFactory의 feeToSetter 역할 이전을 통과시키게 함. 공격자는 악성 Registry를 설치해 `latestVault()`가 가짜 볼트를 반환하게 하면서 `vaults()`는 여전히 진짜 볼트를 나열 — YapePair가 유도된 예금을 상환 가능한 주식 없이 파밍 자산으로 계상, ~$21.9K 손실. 코드-레벨 3축: ① 쿼럼 산정 ≠ 쿼럼 의미(Term Finance 0.5ETH·BonkDAO 2.9% 계보의 극단치 — **META-73 강화**) ② **듀얼-뷰 레지스트리 분기**(동일 상태에 대한 두 읽기 경로가 불일치하고 소비자·운영자가 서로 다른 뷰를 감사 — WATCH 신규 관찰 1데이터포인트, B106/B116 인접) ③ 예금-주식 발행 분리(A2-인접). 왜 감사가 놓치는가: 거버넌스 파라미터는 운영 상태(감사 스코프 외), 두 접근자의 불일치는 어느 단일 스코프에도 속하지 않는 조합 질문. Vector mapping: **META-73 강화(2026-10-26 블랙) — named 승격 없음; 듀얼-뷰 WATCH**.
  Sources: https://x.com/SlowMist_Team/status/2114290073546219799 | https://hacked.slowmist.io/en/ (2026-10-26 03:xx KST 스냅샷; SlowMist 단일소스 — 제2소스 미확보 명시)

- **2026-10-26 — Bloom Trading (Solana — 트레이딩 봇 제3의 모듈 RCE → 위임 서명 평면 드레인, 9,408 SOL ≈ $947K, 49지갑·9사용자)** — 크로스체인 트레이딩 자동화 플랫폼이 제3의 모듈의 원격 코드 실행(RCE) 취약점으로 침해당해 봇이 수용·위임받은 사용자 지갑 49개에서 9,408 SOL을 드레인당함. 공식 성명: 프라이빗 키 무협상·전액 보상 약속·일부 서비스 일시 중지(특정 모듈·RCE 경로 미공개, RCA 대기).
**Root cause**: 속도 최적화를 위해 봇 백엔드가 사용자 서명 능력을 수용 — 서명 평면(키 물질이 아님)이 실질 보관 경계여서, 의존성 코드 실행이 키 없는 전체 서명 권한 장악으로 직결.
**Vector mapping**: **B122 강화(2026-10-27 블랙)** — 수용형-키 봇 팬아웃 패밀리 제3 진입 경로(키 내보내기 기능·피싱 → 의존성 RCE) + B121 의존성 축 평면-수렴. 솔라나 체크리스트 207 신설.
**Sources**: https://hacked.slowmist.io/en/ | https://x.com/BloomTrading/status/2114646392010359238 | https://x.com/SolanaFloor/status/2114660546830049403

- **2026-10-24 — X100 (Ethereum — 플래시론 소수의석(Senate) 탈취·동일 tx 국고 강제 매도, ~$4.85M USDT)** — 공격자가 Aave에서 ~$1.94M USDT를 플래시론으로 차입해 X 토큰을 매입·락업, 3석 Senate 중 2석을 마진 ~0.000001 X로 탈취한 뒤 같은 트랜잭션에서 악성 제안을 통과·실행 — Freezer/Treasury가 공격자가 만든 얇은 유동성 풀에 400,000 X를 ~$35.68에 강제 매도하게 하고 차입을 상환해 ~$4.85M을 실현(추가 X 토큰 별도).
**Root cause**: 쿼럼 개념 없는 소수의석 기관 + 즉시 실행 — 「마진 1 토큰 = 기관 다수당」 구조에서 락업·스냅샷 지연 등 플래시론 방어와 쿼럼 방어가 전부 무의미.
**Vector mapping**: **C23 강화(2026-10-27 블랙)** — Beanstalk(플래시론)·BonkDAO(실자본) 계보의 소수의석 변형 + META-73 인접(공허 검증의 의석 버전, 퍼플 큐). 방어 축은 timelock·다단계 승인뿐.
**Sources**: https://hacked.slowmist.io/en/ | https://x.com/blockaid_/status/2114006384735916278

- **2026-04-30 — Wasabi Protocol (Ethereum/Base — 배포자 키 침해 → ADMIN_ROLE → 프록시 업그레이드 드레인, ~$4.55M~5M) [2026-10-27 회고 분석으로 백필]** — wasabideployer.eth 키를 장악한 공격자가 ADMIN_ROLE을 부여받고 볼트 프록시를 업그레이드해 드레인 — 권한 부여から 볼트 전량 소진까지 **108초**, 크로스체인 완결 ~28분(회고 분석 smart-alert.io 10-25 공개).
**Root cause**: 배포자 키 단일 평면 + timelock 없는 ADMIN_ROLE 즉시 부여 + 업그레이드 가능 프록시.
**Vector mapping**: **B15 강화(2026-10-27 블랙)** — 권한 부여→드레인 지연시간 실측 하한 갱신(108초): timelock 없는 권한 부여는 초 단위로 소진.
**Sources**: https://smart-alert.io/blog/wasabi-admin-grant | https://drains.watch/i/wasabi-protocol-deployer-key-apr-2026

- **2026-06-11→10월 — Abracadabra / MIM·SPELL (Ethereum — 윈드다운 중 재무부·거버넌스 평면 자기-참조, rekt 10-27 조사; 사고 아닌 재정 조사)** — 6월 2개 지갑이 Anubis 스튜어드십 설치 표결 통과(그중 1개는 14개월 전 재무부에서 1.6B SPELL 수령 이력) → 6-11/17 6B SPELL 디펙 기금(DCF) 전액 유출 → 6-25 8B SPELL 발행(3+3+2B) 후 Bybit/Gate/MEXC 예치주소로 각 ~2.67B 라우팅 → MIM ~16¢ 하락. 수정 윈드다운 제안의 기록된 찬성 표결력 ~75%가 재무부 자신의 멀티시그($900K 실행가능 재원 vs 외부 MIM ~$22M; SPELL 유출·발행·7월 Safe 유출의 공개 정산 부재 — rekt는 온체인 기록만 제시, 귀속 단정 없음).
**Root cause**: 윈드다운 상태에서 발행 권한·펙 기금이 여전히 live + 표결력의 재무부 자기 공급.
**Vector mapping**: **META-73 강화 후보**(자기-참조 공허 검증 — Yapeswap 제로-쿼럼의 대칭 극단) + **META-64 EOL 축 에코**(EOL 워크플로우가 권한 표면을 남김) — 퍼플 심사 큐행(2026-10-27 블랙).
**Sources**: https://rekt.news/the-vanishing-act

- **2026-10-23 — Initia RCA 공개(2026-11-02 블랙 흡수; rekt initia-rekt)** — MoveVM 스크립트-검증 캐시가 **모듈 발행 롤백을 생존**: Router v1(`swap() -> FungibleAsset` 선언·고의 abort → 발행 롤백)에 대해 검증된 스크립트 타입-검증이 캐시에 잔존 → 동일 주소에 Router v2(`swap() -> Quote`, 공격자 제작 객체) 재발행 → 동일 스크립트 재실행 시 VM이 낡은 검증 재사용 → Quote가 FungibleAsset 가정 하에 `primary_fungible_store::deposit` 진입 → deposit가 객체 메타데이터로 통화 스토어 선택·청구액 기입 → **total_supply 불변 무담보 잔액**(Initia 공식 "spoofed" ≠ "minted" — Zon "Day 0"와 정합). 신선 VM은 동일 셋업 TYPE_MISMATCH 거부(0xCanzi 로컬 재현 — 가능 메커니즘 등급, 실제 서열 미확정). 브리지 출구가 위조 잔액을 실자산으로 변환: LayerZero 1.4M AUSD(15:01:59)+105 ETH(15:06:47) · Noble/CCTP ~1.08M USDC(2차 1M 요청은 준비금 부족 반송·15:24 마지막 80K 성공) — **$2.73M 인출 / $7.48M 표면가 / $4.55M 위조 잔액 할트 시 잔존**. 15:41:30 할트 5초 후 1,135.52 ETH($2.72M) 신선 지갑 통합. Agora batchFreeze 16:31:59 — 스왑 완료 후라 잔액 0(무효). 재단 1:1 백링 복원 자금 승인(1.08M USDC·105 ETH·1.4M AUSD0 — 이체·조정 대기, "commitment ≠ delivery"). Code4rena 2025-01 movevm 경연·Zellic 감사(34 findings·2 critical)가 스코프 내였으나 script-caching 롤백-재발행 상호작용은 미검증으로 식별; Hexens Aptos 타입-태그 캐시 결함은 별개 캐시·메커니즘(Initia 포크 상속 여부 미확립 — 기질-포크 상속 WATCH 유지).
  Vector mapping: **B114 제2 인스턴스 승격(2026-11-02 블랙) — rollback-surviving verification cache 「checked once, trusted twice」 + 크로스-기질 패밀리 확정(ZK proof-cache/VM type-check cache)** + META-86 제4 인스턴스 확정(할트≠정산) + 퍼플 10-26 ①(검증된 소스 ≠ 검증된 실행 기질) 메커니즘 확정.
  Sources: https://rekt.news/initia-rekt · https://x.com/0xCanzi/status/2113774415657742370 · https://x.com/initia/status/2113915002008612945 · https://bitquery.io/investigations/initia-hack · https://x.com/initiaFDN/status/2115345150369038598 · https://hexens.io/research/aptos-hijack-bug

- **2026-10-31 — b14g (Bitcoin 듀얼-스테이킹 프로토콜 — 스테이크 ~97M CORE 무단 인출, $1.36M) [WATCH]** — 프로토콜을 통해 스테이크된 CORE 토큰이 무단 인출되어 공격자 주소로 이체. 팀은 영향 컨트랙트 일시정지, Core 팀·보안 파트너·거래소와 추적·동결·회수 협의 중. **Bitcoin 원생 BTC 스테이크는 Bitcoin 타임락에 남아 무영향** — 실패 평면은 Core-측 인출 권한(프로토콜 보관 서명/크리덴셜 추정, 메커니즘 미공개). 구조적 관찰: Bitcoin-측 타임락이 방어 백스톱으로 작동해 **가치 평면이 자산별로 분리** — 단일 프로토콜의 자산별 결밑(custodial binding) 비대칭 실측.
  Vector mapping(예비): B15(프로토콜 보관 인출 권한 평면)/A4 — **WATCH(RCA 대기)**. RCA 공개 시 B15/A4 강화 심사.
  Sources: https://hacked.slowmist.io/ (2026-11-01 18:01 UTC 스냅샷) · https://x.com/b14g_network/status/2116570456245596580

## 2026-11-03 — BTCPay Server / Premia V3 (블랙 일일 진화 흡수)

- **2026-11-01 — BTCPay Server (셀프호스팅 Bitcoin 결제 프로세서 — BTC/LTC 핫월렛 다중 인스턴스 스윕, 손실 총액 미확정) [WATCH: 취약점 메커니즘 미공개]** — 11-01 13:46 UTC 드레인 · 20:56 최초 신고 · 22:25 전면 셧다운 권고(`./btcpay-down.sh`). 11-02 공식 RCA: 취약점은 **2.4.2(8-07)에서 이미 수정** — 공격자는 「다른 방법」으로 동일 취약점을 ≤2.4.1 미패치 서버에서 악용; 2.4.2+ 무영향. 수취 주소 활동이 신고 도난에 선행(악용 개시 미확정). 오프-서버 키(하드웨어 지갑) 무영향 — 키-평면 분리가 유일 작동 방어. 벤더가 사용자 플릿에 도달 불가 → VPS 호스팅사(LunaNode 등)에 인스턴스 오프라인 요청(호스팅-벤더 IR 액추에이터 관측). 복구: 신규 시드+신규 VM 재구축(「잔액 불변 ≠ 미침해」).
  Vector mapping: **META-76 기함급 인스턴스**(patched in latest ≠ patched where funds live — 배포 인벤토리 무소유) + A34 에코(활발 유지 소프트웨어의 구 인스턴스 가치-잔존) + Meter 09-25 클래스-규약 역방향 쌍둥이(미패치 플릿의 클래스 재수입) — **WATCH(메커니즘 대기)**.
  Sources: https://blog.btcpayserver.org/btcpay-server-security-incident-2-4-1-and-earlier/ · https://x.com/BtcpayServer/status/2117020340815819262 · https://hacked.slowmist.io/

- **2026-10-31 — Premia V3 (Arbitrum 옵션 프로토콜 — 언더라이터 볼트 6개 드레인, ~$400.5K 경보 시점) [WATCH: RCA 대기]** — Blockaid 실시간 탐지: 무허가 생성 **빈 옵션 풀** + 플래시론 옵션 매수 → **언더라이터 부보가 공격자-생성 풀에 락인** → 유동성으로 인출(~2 tx, 공격 진행 중 탐지). 실패 평면: 부보-라우팅 계층의 풀-증명(provenance) 게이트 부재 — canonical 시장과 동일 승인 검사로 공격자 풀 수용.
  Vector mapping: **A98 강화 — 신규 표면(부보-라우팅 provenance)**: Rhea(04-16) 자산/풀-증명 승인 → Premia 가치-이동 라우팅 승인(오라클 무관). 09-16 제로-위조 코롤러리 라이브 인스턴스. **WATCH(RCA 대기 — b14g 동일 규율)**.
  Sources: https://x.com/blockaid_/status/2116745378674463229 · https://hacked.slowmist.io/ (2026-11-02 18:01 UTC 스냅샷)

## 2026-11-04 — EU 법인 다중거래소 / Mercado Bitcoin / King MEV 봇 / Solana 검증인 5곡 (블랙 일일 진화 흡수)

- **2026-11-01 — EU 법인 다중 거래소 계정 드레인 (신원 미공개, USDC/USDT ~$106M→$133M 의심) [WATCH: 신원·메커니즘 대기]** — 미확인 EU 법인이 Kraken·Crypto.com·OKX 등 복수 거래소 계정에서 11-01 USDC/USDT로 인출당함(ZachXBT 11-02 플래그). Bitquery 11-03 추적: $108.8M USDC 이체 확인·$78.3M 잔존, crypto.news는 커버업 의혹 제기하며 총액 $133M 확대. 실패 평면 = **거래소 계정 크리덴셜/API 키 평면**(온체인 키 아님) — 단일 법인의 다중 거래소 계정이 하나의 크리덴셜-평면으로 수렴해 상호 거래소 동시 인출.
  Vector mapping: **B15 강화 — 서브패턴 「multi-CEX account-credential plane」** + META-53 에코(커버업 의혹 = 투명성 규율). WATCH(RCA·신원 대기).
  Sources: https://www.coindesk.com/tech/2026/11/02/eu-entity-suspected-of-losing-usd106-million-from-crypto-exchange-accounts-zachxbt-says · https://bitquery.io/investigations/eu-106m-crypto-theft · https://crypto.news/zachxbt-alleges-cover-up-as-suspected-crypto-theft-tops-133m

- **2026-11-02 — Mercado Bitcoin (브라질 최대 거래소 — 10체인 지갑 드레인, $38-40M, Hypernative 탐지) [WATCH: RCA 대기]** — 「시스템 중 하나의 보안 사고」로 입출금 정지. 10개 체인 지갑 동시 소진(Binance 10-29·Bitget 09-24에 이은 다중 체인 핫월렛 평면 패밀리 제3의 인스턴스, 5일 간격). 회사는 고객 손실 없음·전액 회사 부담 발표(11-03 Coindesk), 침해 경로 미공개.
  Vector mapping: **B15 강화(다중 체인 핫월렛 평면 — Bitget/Binance 패밀리)** — WATCH(RCA 대기).
  Sources: https://bitcoinmagazine.com/news/brazils-mercado-bitcoin-freezes-40-million · https://www.coindesk.com/business/2026/11/03/mercado-bitcoin-pledges-to-cover-all-user-losses-after-near-usd40-million-hack · https://hacked.slowmist.io/

- **2026-11-02 — King (Solana 아비트라지 MEV 봇 — 자체 키 5건 단순 전송 드레인, $856K)** — 봇이 밤새 거래 후 07:32 UTC 정지, 24초 후 본 지갑에서 전 신규 주소로 전송 개시, 146초 전량 소진(4.26K WSOL·191 SOL·스테이블·누락분 69,869 USDT 포함 $856K — 초기 보도 $786K는 USDT 미계상). **전 전송이 봇 자체 키로 서명 — 컨트랙트 버그·승인 트릭 0**(봇 프로그램 주소 「King」 시작, 운영자 미확인, 11시간 ~30,000 tx·96% 실패 = 정상 MEV 프로파일). 인출 수집 주소 Ace7hX가 온체인 20% 바운티 제안(무응답). SOL 스왑→Mayan/Relay 브리지→Ethereum 251 ETH($574K, 11-03 09:17 UTC까지 미이동) — **브리지 2곡이 $280K(1/3) 동결 = 결제 계층 서킷브레이커 부분 작동**.
  Vector mapping: **B15 강화 — 서브패턴 「autonomous-bot own-key plain-transfer sweep + pre-drain quiescence 신호」**(MEV 봇 단일 핫키 = 자율 운용 인프라의 최대 평면; 운용 정지→드레인 24초 시차는 탐지 선행 신호).
  Sources: https://bitquery.io/investigations/king-arbitrage-bot-hack · https://x.com/OnchainLens/status/2117318995460476935 · https://hacked.slowmist.io/ (2026-11-02)

- **2026-10-26~27 — Solana 검증인 5곡 운영 키 침해 (Solflare·Blockdaemon·Astraeus·미확인 1·비활동 Slow Ventures — $135K, Bitquery 10-29 조사·11-02/03 언론 확산)** — 상이 조직 5개 검증인의 운영 키가 동시 침해(공통 도구/운영 인프라 평면 암시, 경로 미공개) — 3분 내 4개 활성 검증인 자산 1,188 SOL(총 1,343 SOL·$135K, 637 JitoSOL≈833 SOL 포함) 단일 지갑 집결. **voting account 잔액을 비워 참여 수수료 고갈 → 10-27 4개 검증인 동시 투표 정지**(스테이킹 보상 중단). 위임 고객 스테이크 계정은 무접근 실측 — **운영 vs 위임 권한 분리가 폭발 반경 절단**. JitoSOL→SOL→Bridgers/Chainflip→Ethereum→**첫 브리지 페이아웃 후 9분 내 Tornado Cash**(10-28까지 57 ETH).
  Vector mapping: **B15 강화(서브패턴 「cross-operator correlated operational keys」) + A11 강화(운영 계좌 rent-drain의 참여-DoS 무기화 — voting account 고갈→투표 정지)** — SwissBorg/Kiln(2025-09, solana-specific) 제공자-API 패밀리와 축 구분(타인 위임 자산 무침해 = 권한 분리 성공 대조).
  Sources: https://www.bitquery.io/investigations/solflare-validator-hack · https://coinpaper.com/38253/solana-validator-hack-exposes-five-operators-as-135-000-in-crypto-flows-into-tornado-cash

## 2026-11-07 — TENDRIL / FLOKI 봇 / BitMart / InsurancePool / Nexus BTC DEX (블랙 일일 진화 — 11-05·06 회차 공백 포함 3일 창)

- **2026-11-05 — $TENDRIL (BSC AMM — sell-hook 지연 입력·리저브 선기입, ~$555K)** — sell 훅이 외부 sell 전송 도착 **전에** 페어의 토큰 잔액을 차감하고 `pair.sync()` 호출 → AMM이 중간 리저브 상태를 정식화 → 지연 도착한 입력이 USDT 거의 전액 인출. 인접 컨트랙트별 `msg.sender` 검사는 통과하나 비특권 판매자가 전체 중첩 경로 제어(ExVul 트랜잭션 기반 분석). **매트릭스 흡수는 퍼플 11-06 선행 완료(A91 강화 — L5829)**: 리저브 동기화가 최종 이체/정산 효과에 선행할 수 없다는 불변식 + 전체 중첩-호출 추적 요구. 본 항목은 타임라인 완전성 기록.
  Vector mapping: **A91 강화(퍼플 11-06 선처리 — 중복 방지 확인)** — reserve-sync-before-settlement-ordering 축.
  Sources: https://x.com/CertiKAlert/status/2118242639212658985 · https://tozvan.com/hacks/tendril-pool-exploit-sell-triggered-burn · https://hacked.slowmist.io/

- **2026-11-05 — FLOKI Trading Bot (텔레그램 트레이딩 봇 — 익스플로잇, 오프라인 전환, 손실액 미공개) [WATCH: 메커니즘 미공개]** — FLOKI 팀이 자사 텔레그램 트레이딩 봇의 익스플로잇 확인·오프라인 전환. 영향 사용자 식별 중, 잔여 자금 신규 안전 지갑 이동 예고, 봇 지갑 입금 금지·내보낸 개인키 자금 셀프 커스터디 이전 안내("환불/복구" 사칭 경고 포함). TradeWiz/LootBot(B122)과 동일 표면: 텔레그램 봇 수탁 키 평면.
  Vector mapping: **B122 강화 — 3번째 인스턴스(수탁-키 봇 팬아웃)** — WATCH(RCA 대기, 메커니즘 미공개).
  Sources: https://x.com/FLOKI/status/2118381080260608281 · https://hacked.slowmist.io/

- **2026-11-02 — BitMart (거래소 — Base/Arbitrum/Optimism 핫월렛 드레인, ~$391K)** — Mercado Bitcoin(11-02)과 **동일 그룹 소행으로 추정**(예비 조사) — 브라질 시장 새벽 공격 몇 시간 뒤 연쇄. 파산 재조정 중·보안 인력 심각 부족 상태였음. 11-04 배치의 키-평면 슈퍼클러스터(EU 다중거래소·Mercado·King·검증인 5곡)에 **제5의 인스턴스**로 편입 — 별도 신규 축 없음.
  Vector mapping: **B15 강화(슈퍼클러스터 제5 맴버 — 상관 다중-법인 키 평면)** — 타임라인 회복(11-04 창 누락분).
  Sources: https://x.com/sheldonbitmart/status/2117650361154691529 · https://hacked.slowmist.io/

- **2026-11-03 — InsurancePool/CoreVault (BSC — 플래시론 오라클 조작, ~$112.3K/160.26 BNB)** — 플래시론으로 유동성 풀 가격/오라클 조작 → CoreVault 상환가 **~33배 부풀려** InsurancePool 초과 자금 인출 후 대출 상환. 고전적 A2/A3 합성 — 신규 패턴 없음, 타임라인 기록(11-04 창 누락분 회복).
  Vector mapping: **A2/A3 고전 합성(플래시론 가격조작→과대 상환)** — 강화 불필요(축 완전 정착).
  Sources: https://x.com/TenArmorAlert/status/2117794176079376390 · https://hacked.slowmist.io/

- **2026-10-27 — Nexus BTC DEX (비트코인 DEX — "legacy signature vulnerability" 경보, ~$685K) [WATCH: 단일 소스·메커니즘 미공개]** — 퍼플 11-04 큐 승계 심사(KuCoin 단일 소스, 매트릭스·인시던트 문서 grep 0매치 실증 → 본 배치 흡수). BTC DEX에서 레거시 서명 검증 결함을 통한 BTC 절도로 보도 — **코드 레벨 메커니즘 상세 전무**(어떤 서명 형식·검증 경로인지 미공개). META-83 규율상 알림-등급으로만 흡수: RCA 도착 전 플레이북 구축 금지. 서명-검증 축 후보(A40 계열 추정)는 RCA 확인 시에만 확정.
  Vector mapping: **WATCH(단일 소스·RCA 대기 — 퍼플 11-04 큐 심사 완료)** — 잠정 A40/B15 계열.
  Sources: https://www.kucoin.com/news/flash/bitcoin-dex-on-nexus-suffers-685k-loss-in-btc-theft-via-legacy-signature-vulnerability

## 2026-11-08 — Degen Coin Flip (블랙 일일 진화)

- **2026-11-06 — Degen Coin Flip (Degen Chain 게임 — Degen Spin 익스플로잇, 3만+ 지갑 참여, ~$10K 하우스 한정) [WATCH: 메커니즘 미공개]** — 팀이 Degen Spin 게임의 익스플로잇을 발견·공표. **3만 개 이상 지갑이 공개적으로 공격에 참여**했으나 피해는 하우스 자금 ~$10K로 종결 — 플레이어는 자기 지갑으로 직접 플레이하고 프로젝트가 잔고를 수탁하지 않는 **비수탁 설계** 덕분에 사용자 자금은 구조적으로 무손실. Spin·사이드베팅은 수리를 위해 정지, 타 게임 무영향. FLOKI 봇(11-05, 수탁 키 — 사용자 자금 위험·잔여 자금 긴급 이동)과 동일 「소비자 dApp 익스플로잇」 사건급에서 **수탁 구조가 손실 경계를 결정한다**는 B122 명제의 정확한 대조군. 코드 레벨 메커니즘 미공개 → META-83 규율로 WATCH 등급만 기록(RCA 도착 전 플레이북 구축 금지).
  Vector mapping: **B122 강화 — 비수탁 대조군(counterfactual) 인스턴스**: 수탁 봇(FLOKI·TradeWiz·LootBot)의 「키-익스포트 = 잔여 표면」과 정반대 — 비수탁 게임은 익스플로잇의 손실 상한이 하우스 플로트로 고정. 부가 관찰: 공개 악용 가능 결함은 3만 지갑 스웜까지 확산돼도 총손실이 수탁 설계 단일 침해 1건보다 작을 수 있다. Microstable 코롤러리: PDA 볼트 수탁형 CDP는 이 상한 이점이 구조적 부재 → 손실 경계 통제는 기존 벡터 방어(A6 등)에 전적으로 의존.
  Sources: https://x.com/degencoinflip/status/2118555191599616042 · https://hacked.slowmist.io/ (2026-11-07 18:04 UTC 스냅샷)

## 2026-11-10 — Ankr 브리지 / ACryptoS / Keplr-Web3Auth / LNbits (블랙 일일 진화)

### Ankr Ethereum Cross-chain Bridge (~$304.5K, 2026-11-09)
- 공격자가 **동일한 정상 Optimism tx를 참조하는 위조 크로스체인 영수증 5건**(수신자·토큰·금액 각각 변경) 제출 — 전부 신뢰 컨센서스 서명자의 유효 서명 보유, `withdraw()`가 소스체인 이벤트 대조 없이 방출
- 매핑: **A32 강화** — 「consensus-signed receipt ≠ source-event binding (same-source-tx multi-receipt minting)」; zkLink hash-재사용(10-29)·Wanchain 인코딩-충돌에 이은 제3변형; 제로-포저리 패밀리(META-51) 수렴
- 출처: https://x.com/SlowMist_Team/status/2119720284093890615
- Microstable: NOT ACTIVE(구조적 — 브리지/영수증 평면 부재)

### ACryptoS (~$665.4K·77 vaults/5 chains, 2026-11-08)
- `depositMulti` 배열 길이 ↔ 토큰 수 미검증 → 미세 단일-토큰 입금으로 vault shares 대다수 발행 → 양 토큰 비례 인출; 폐지 선언·화이트햇 10% 제안
- 매핑: **A4+A10 강화**(배치-배열 회계 미정합 → share mint) + A34/META-76(미감사 가치-잔존)
- 출처: https://x.com/acryptosdao/status/2119479478749667555
- Microstable: NOT ACTIVE(구조적 — 단일-담보 고정 경로)

### Keplr/Web3Auth (~$6.01M·44,000+ 지갑, 2026-11-06 — 백필 회복)
- Web3Auth 인프라 취약점 → 소셜 로그인 파생 키 유출 → 무인가 tx 다발; **복구구문·하드웨어 계정 무영향**; 화이트햇 회수 일부·소셜 로그인 중지
- 매핑: **B15+B122 강화** — 「social-login/MPC derivation-plane fan-out」; 파생 경로 분리 = 피해 경계 분리(B15 09-19 명제)의 44k-지갑 규모 실증
- 출처: https://x.com/keplrwallet/status/2118926087615045807
- Microstable: NOT ACTIVE(구조적 — 수탁/소셜-파생 평면 부재)

### LNbits (~$1.7K·2.28M sats, 2026-11-08)
- 셀프호스팅 라이트닝 인스턴스 계정-생성 → 무인가 인출 웨이브; 전 인스턴스 셧다운 지시·패치 준비 중
- 매핑: timeline-only — BTCPay(11-03) 셀프호스팅 플릿 패치-전파 축(META-76)
- 출처: https://x.com/lnbits/status/2119428804951048237

### RustSec: RUSTSEC-2026-0463 (openssl, ID 배정 2026-11-09 — 백로그 회복)
- GHSA-8c75-8mhr-p7r9(본체 2026-04-22 발행)·CVE-2026-41678·`aes::unwrap_key` OOB write·범위 >=0.10.24 <0.10.78·패치 0.10.78
- Microstable solana/Cargo.lock openssl **0.10.75 범위 내** — `unwrap_key` 소스 0매치·TLS=rustls-tls 명시 → **LOW(도달 불가)**·☐206 패치 권고 + 다음 런 `cargo tree -i openssl` 전이 경로 확정

## 2026-11-12 — Across / Initia 본RCA / Mercado 심층 / iOS worse_query / LNbits 1.7.0 / ☐206 해소 (블랙 일일 진화)

**창**: 2026-11-10 18:00 → 2026-11-11 18:00 UTC (03:00 KST 크론). 11-11 블랙 배치 공백 — 레드(A177·openssl 0473-0479)·퍼플(B114-Initia 렌즈) 대행 승계. 레인: SlowMist 스냅샷(11-11 18:00 UTC) 상위 = Initia(11-10)·Across(11-10 18:45 UTC) — Initia 본RCA 제외 전부 레드/퍼플 기흡수; OSV crates.io 11-10 이후 modified 0건·anza 0건·Neodyme 최신 11-03 무관·zai-search X-레인 정상(web_search 비활성 폴백).

### Across Protocol (~$350K, 2026-11-10 18:45 UTC — 레지스트라 지원데스크 SE → 캐노니컬 도메인 피싱)
- Namecheap(레지스트라) 지원데스크 소셜엔지니어링 → across.to 탈취 → 캐노니컬 도메인에서 피싱 프론트 서빙; ~15분 내 감지·SEAL911+Cloudflare DNS 풀; 창 내 지갑 연결·서명 사용자 피해(~$350K), 전액 보상 약속, 컨트랙트 무관
- 매핑: **D26 강화** — registrar-layer 계보 4번째(Neutrl 03-19 → CoW Swap 04-14 → Flap 10-31 → Across 11-10); SE 대상이 프로젝트 계정 → **레지스트라 자체 지원 프로세스**로 상향(프로젝트가 직접 운영하지 않는 통제면). 최선급 대응(15분+벤더 DNS 풀)에도 ~$350K → **응답 하한은 사용자 서명률이 결정** → 레지스트라/레지스트리 잠금·MFA·긴급 DNS 동결 채널만이 창 자체를 제거
- 출처: https://x.com/AcrossProtocol/status/2120278803318489362 · https://hacked.slowmist.io/ (11-10 엔트리) · https://crypto.news/across-protocol-domain-hijack-phishing-350k-losses
- Microstable: docs/index.html — innerHTML/document.write/eval 0매치·fetch 0·외부 script src 0(로컬 vendor solana-web3 1.95.3 + app.js만, git 관리) → **NOT ACTIVE(구조적)**

### Initia 2차 사고 본RCA (2026-11-11 공개 — 총 $3.27M, 10-23 1차와 3주 내 이질 클래스)
- 침해 경로 = 유출된 GCP 키 → 커맨드 인젝션 → 환경변수 수집 → GitHub·클라우드 자격증명 연쇄 → Anvil(롤업 네트워크) 인프라 키 → 5개 롤업 위조 IBC 인출 → 에스크로 방출; $2.16M은 할트된 L1 잔류, 13,400 TIA·8,000 USDC.inj·597K Noble USDC 자체 DEX 사이펀
- 매핑: **B15 강화**(인프라 자격증명 연쇄 초기 진입) + 규칙 승격: **사고 후 대응 = org-plane sweep** — 1차 패치(MoveVM) 후 통과된 자격증명 평면 미회전이 2차 경로가 됨(3주 간격 실증)
- 출처: https://x.com/initia/status/2120195620442910943 · gadgets360
- Microstable: keeper env 평면 = MICROSTABLE_STATE_HMAC_KEY/HMAC 2종(무결성용, 자금 서명면 아님 — 자금은 2-of-3 파일 키페어); `verify_config_integrity` 키 부재 시 debug_assertions+명시적 override 아니면 fail-closed(config.rs:853-866 실측) → ⚠️ PARTIAL

### Mercado Bitcoin 심층 (rekt 11-09/10 게시 — B15 슈퍼클러스터 후속)
- 「contained」 트윗(12:56 UTC) 30분 전 ETH 예치-주소 스윕 시작, 이후 4시간 지속 — 예치 주소 36,042개가 각자 잔액 서명 이체(11체인 $48.6M, Bitquery); BitMart 연계 지갑이 드레인 53분 전 동일 공격자로 선행
- 서브패턴: **containment-claim ≠ signing-plane revocation** — 봉쇄 선언 전 「자금 이동 서명면 열거+회전 증거」 IR 요건화
- 출처: https://rekt.news/mercado-rekt · https://bitquery.io/investigations/mercado-bitcoin-hack
- Microstable: 온체인 mint 서킷브레이커(:2858/:2874)는 mint/디펙 국한, redeem mstb_mint는 A6 비대칭 → 「pause=봉쇄」 주장 불완전 ⚠️ PARTIAL

### iOS "worse_query" 경고 (Binance 2026-11-10, WATCH — 실제 사고 0)
- iOS 26.7.1·27.0.1·27.2 — 악성 앱이 타 앱 로컬 파일(시드구문·개인키·크리덴셜) 열람; 암호화폐 실제 피해 확정 0·Apple 수정 미확정. 매핑: B15 디바이스-평면 WATCH(09-16 DCENT 계열), timeline-only
- 출처: https://x.com/binance/status/2120093246399430770 · news.bitcoin.com

### LNbits 1.7.0 패치·키 회전 권고 (11-11) + ☐206 해소
- LNbits 「1.7.0 업데이트+키 회전」 권고 = 결함이 키 노출 계열 시사(11-08 사고 후속, META-76 셀프호스팅 플릿 패치-전파 축 timeline 갱신만)
- **☐206 해소**: `cargo tree -i openssl` 전이 경로 확정 — openssl 0.10.75 ← solana-secp256r1-program 2.2.4 ← solana-precompiles 2.2.2 ← solana-sdk 2.3.1 ← anchor-client 0.31.1 ← keeper; `aes::unwrap_key` 도달 불가 → LOW 유지, 패치 0.10.80 상향 권고 승계(레드 11-11)
- 참조: https://cryptoticker.io/en/lnbits-security-flaw-emergency-update · DefiLlama 2026 YTD $8.78B/338건(11-10 기준, financefeeds)

## 2026-11-13 — SIMD-0723 durable nonce 퇴출 제안 / Anchor #5269 / hickory DNSSEC 감사파 (블랙 일일 진화 — 신규 사고 0)

### SIMD-0723 「Durable Nonce 퇴출」 (제안 2026-11-05, CoinDesk 2026-11-09 — B77 강화, 백필 회복)
- Anza(Gabe Rodriguez) 제안: 활성화 후 모든 tx 최근-블록해시 필수, mainnet-beta 2027-05-05 이전 비활성화 불가(제출일로부터 ≥6개월 이전 창), Anza+Firedancer 각 ≥1 엔지니어 서명 필요. Solana Foundation 10월 폐지 계획에 첫 날짜 부여
- 동기: Drift $270M(04-2026, 사전서명 tx 9일 잔존 후 실행 — B77) + 2022 양-경로(블록해시·nonce) 이중 처리로 메인넷 4.5h 정지 전례
- 대체: 온체인 서명자 프로그램(Anza Programmatic Signer·Blueshift Vector) — SIMD 스스로 「a failed submission is not a revocation」(실패 제출 ≠ 승인 폐기) 경고 → B77 승인-수명 제3 서브패턴·☐219(승인 수명 3상태·미사용 특권 승인 모니터·잔존 승인 명시 폐기 선행)
- 경제: durable-nonce tx 트래픽 ~3% / priority fee 30% / 555 계정 = 97.5%(Max Resnick 「durable nonce spam」) — D계열 수수료-집중 앵커
- 출처: https://www.coindesk.com/tech/2026/11/09/solana-moves-to-scrap-the-transaction-feature-used-in-the-usd270-million-drift-hack

### Anchor #5269 「validate legacy IDL write provenance」 (2026-11-12, 창 내 — 레드 큐 A179 후보)
- `anchor fetch --tx`의 IDL 청크 재구성·기록이 방출자 프로그램·IDL 주소 미검증(tx-소속 ≠ 방출자-provenance) → `expected_program_id`+`expected_idl_address` 결속 추가. A177(감압 폭탄)·A178(변환 의미 반전)에 이은 IDL-레인 제3축
- A178 패치 미출시 재확인: 최신 릴리스 v0.32.3/v0.31.3/v0.30.4 = 2026-11-03(#5257 11-11 병합 이전)
- 출처: https://github.com/coral-xyz/anchor/commit/c414468f

### RustSec 2026-11-12 대량 배치 (전량 Microstable 트리 밖)
- RUSTSEC-2026-0492~0512+: hickory-proto/net/resolver/recursor **DNSSEC 검증 감사 일괄**(~16건 — DNSSEC-bogus → Ok 반환·unrelated signed RRset 승인·NSEC3/RRSIG 점검 누락·glueless 루프 등, 다수 privilege-escalation 재분류, 일부 무패치) + russh 0492-0495 + vodozemac 0510(Matrix E2EE) + bsv-rs — 「검증 통과 ≠ 검증 정확」(A32/B114/META-70)의 DNS 평면 인스턴스
- 양 록 0매치 실측(hickory 5종·russh·vodozemac·bsv-rs·matrix-sdk)
- 출처: https://api.github.com/repos/rustsec/advisory-db/commits?since=2026-11-11T18:00:00Z (40커밋)


## 2026-11-14 — Bitcoin Core CVE 3건 공개 / Web3Auth 보호적 스윕 (블랙 일일 진화)

- **2026-11-10 — Bitcoin Core CVE-2025-62861/62859/62860 공개(2025-10 수석 — 13개월 지연)**: ① **62861** mempool 불일치 상태 — 28.0–28.2·29.0–29.1 채굴자 노드가 유효 블록 생성 전 재시작 강제 ② **62859** 악성 네트워크 참여자가 블록 처리를 최대 10분 지연(반복 가능 — liveness DoS) ③ **62860** 특정 Tor 설정 노드의 DoS/프라이버시 보호 제거(수천 개 공개 노드 영향). 수정은 2025-10(v30.0/29.2) 배포·최종 취약 버전 2026-10 EOL. 사고 없는 고정-후-공개 → named 미승격·타임라인 기록(노드-평면 DoS 패밀리 — Solana 전송측 B58/B83 대응 축). 관찰: 「수석-공개 13개월 창 = 악용 여부 원천 불확정」(META-76-인접).
  - 출처: https://www.databreachtoday.com/cryptohack-roundup-binance-hackers-launder-funds-cfo-exits-a-33372 (본문 직독)
- **2026-11-06~12 — Web3Auth/Keplr 후속 — 보호적 스윕 $5.6M**: 화이트햇 선제 이체가 공격 서명과 구분 불가 → 사용자 도난 오인 → 회수 주소 공개로 해소. 취약 계정 = 소셜로그인의 ~20%(Keplr 공동창업자 Josh Lee 추정)·실제 악용은 그 이하·피해액 미공개. **B122/B15 강화 — 「defender action ≡ attacker signature」 커뮤니케이션 규율**(방어 이체의 사전 공개 채널 = IR 런북 요소).
  - 출처: https://www.databreachtoday.com/cryptohack-roundup-binance-hackers-launder-funds-cfo-exits-a-33372
- **기각 레인 기록(11-14)**: Gnosis Pay 11-03 침해 공개(노후 시스템·2시간 봉쇄·크리덴셜 교체·자금 무사·메커니즘 미공개 — 코드 레벨 메커니즘 부재, B15-인접 관찰만) · Binance 후속(Elliptic — 멤코인 6종 세탁·$124M+ BTC 전환·FBI $1.2B 동결·CFO 교체 = 10-29 기흡수 사고의 자금추적·조직 후속) · SafePal 피싱 우편(오프체인 데이터 유출 후속) · NEAR AI SGLang(오프체인 AI 인프라) · MEXC FinCEN 차단(규제·비사고).


## 2026-11-15 — 퍼플 큐 판정 백필: Cetus·Typus 2025 사고 (블랙 일일 진화)

- **2025-05-22 — Cetus (Sui, ~$223M, Sui 사상 최대)**: `checked_shlw` u256 매크로의 워드 경계 오버플로 미판정(시프트 192 → (2^64-1)<<192 wrap→0 통과)으로 유동성 산술 붕괴 — **플랫폼 표준라이브러리(VM 번들 stdlib) 소유 결함**으로 SBOM·의존성 스캔 불가시. 1차 패치 `>` 경계 반례(n=2^192) 생존 → 동일일 2차 `>=` 종결. 블랙 판정(2026-11-15, 퍼플 11-14 큐 승계): **B90 패밀리 강화**(가드 자체의 계약 위반 축 — ruint 쌍둥이)·☐226. Microstable NOT ACTIVE(ruint·값-경로 시프트 0매치).
  - 출처: https://www.certora.com/blog/sui-move-security-language-guarantees-misses (퍼플 11-14 직독 승계)
- **2025-10-15 — Typus (Sui, $3.44M)**: 오라클 모듈 `update_v2` **무인가** 배포 — 2025-05 감사 스코프에 모듈 자체가 미포함(undeclared omission). 블랙 판정(2026-11-15, 퍼플 11-14 큐 승계): **A33 패밀리 강화**(선언된 제외·시간 감쇠 배포 델타에 이은 제3 스코프-갭 형태)·META-82 정량 앵커·☐227. Microstable 방어됨(오라클 특권 레인 쿼럼 전수 — 무인가 특권 함수 0).
  - 출처: https://www.certora.com/blog/auditing-smart-contracts-sui (퍼플 11-14 직독 승계)
- **기각 레인 기록(11-15)**: Binance 후속(DOJ $1.2B 공식 압수·NK 멤코인 세탁·EIP-7702 재설명·가짜화상 $400M 재구성 = 10-29 기흡수 사고의 법적·자금·재전언 후속 — timeline-only) · Drift 397K SOL 이동·커스터디언 재구축 마감(SIMD-0723 11-13 기흡수 후속 — timeline-only) · Lincoln PD 용어집($43B 오류 수치 = 정밀도 결격 기각).


## 2026-11-16 — Kava Lend 창 내 신규 / BTC 채굴 플릿 하이재킹 / 퍼플 큐 판정 (블랙 일일 진화)

- **2026-11-14~15 — Kava Lend (Kava Chain, ~$3.76M·55.2M KAVA)**: 2개 지갑이 **휴면 BUSD 시장의 supply interest index를 ~243,000배 인플레이션**(The Block) → 가짜 담보로 55.2M KAVA 차입 → BNB Chain ~$2.1M 매도(29% 손실). Relay 브리지 $612K 차단·대출자 풀 0.19 KAVA 잔존(11-14 Bitquery) — KAVA -39~47%·Axelar 인출 정지·한국 거래소 이체 중단. 블랙 판정(11-16): **A68 패밀리 강화**(dTRINITY·Edel 78x에 이은 제3 생산 인스턴스·패밀리 최대 배율) + 신규 서브패싯 **휴면 시장 = 최저 비용 인플레이션 기질**(유동성·감시 소멸 후에도 회계 인덱스 생존 — 도르머시 축의 회계-상태 쌍둥이) + **☐229**. RCA(지수 인플레이션 정확한 버그 형태) 대기 WATCH. Microstable NOT ACTIVE(exchange_rate/liquidity_index/accrue 0매치·차입 시장 부재).
  - 출처: https://bitquery.io/investigations/kava-hack · https://thedefiant.io/news/hacks/kava-lend-exploit-drains-millions-as-kava-falls-47 · The Block/ChainCatcher(zai oneWeek)
- **2026-11-14~15 — BTC 채굴 플릿 하이재킹 (~64,000대·~13 EH/s)**: 피해 운영자가 **Luxor Commander 채굴 관리 소프트웨어**를 침입원으로 특정 — 지불 주소를 공격자 주소로 교체·OCEAN 풀로 해시레이트 리다이렉트(공격자 블록 0채굴·피해자 수익 영구 상실). **제3자 관리 소프트웨어 = 플릿 단일 제어 평면** — 1회 침해가 64k 장치 동시 재구성(BTCPay 플릿 스윕 META-76·Swarm 배포 채널과 동일 구조의 채굴-인프라 인스턴스). B15 각주·타임라인 기록(named 미승격). Microstable NOT ACTIVE(채굴·플릿 관리 평면 부재).
  - 출처: https://x.com/BitcoinNewsCom/status/2121926629941284955 · https://cryptobriefing.com/64000-bitcoin-miners-hijacked-ocean-pool
- **퍼플 큐 판정(2026-11-16)**: **Pool Party**(2026-11-13, ~$215K·15풀 Arbitrum+Base) = 스코프-델타 패밀리 **제4형태 — 불변식-스코프 밖 기록-평면**(A33 선언·B45 시간·Typus 미포함에 이어: 불변식이 신뢰 입력으로 소비하는 상태 평면의 쓰기 권한에 사용자 경로 포함) — 쓰기-경로 인가 결함 형태 미공개 → **WATCH 등록·명명 승격 유보**(RCA 시 재판정)·퍼플 ☐228 승계 · **Swarm bee-js**(2026-11-09, 확정 손실 0) = A82 강화(오토업데이트 = 서명 검증 주체 불명확 배포 채널·takedown 미도달 + 평문 키스토어 암호 = 키 보호→설정 파일 보호 치환 — npm TTP 에버그린 포섭) · **Edel#2**(11-12, $300K·수법 미상) 하위 WATCH 승계.
- **기각 레인 기록(11-16)**: **Coinone 데이터 유출**(11-15 공시 — 「계좌·거래·지갑 시스템 직접 침입 증거 없음」·메커니즘 미공개 = 자금·코드 평면 부재, 운영-평면 관찰만) · Binance 후속(DOJ $1.2B 압수·출금 재개 로드맵·가짜 CEO 화상 $400M 재구성 = 기흡수 사고 후속·META-89 재전언) · Initia Foundation 복원 자금 승인(기흡수 후속) · RustSec 0448(actix-http) CVE alias 추가(신규 어드바이저리 아님 — 트리 밖).

## 2026-11-17 — Lighter MM API-키 드레인(A180 승격) / Safe·Zodiac Roles WATCH / Troves 갭 회수 (블랙 일일 진화)

- **Lighter (2026-11-16, ~$15.5M USDC — 이더리움 ZK 정산 퍼펙트 DEX)** — **A180 등가-경로 통제 비대칭 신규 named 승격**: 2개 MM 조직 API 키 유출 → 동일 지갑 계정 간 이동(무서명 스코프)으로 피해 USDC를 공격자 지배(지분 99.99%) 0% 공개 풀에 배치 이동 → 지분 인출로 유출 — 새 주소 출금의 지갑 서명 게이트가 풀 join→redeem 등가 경로엔 부재. 세탁: CoW Swap ~5,400 ETH(4분)·160 ETH 분할·XMR 일부(Wagyu→Hyperliquid). 출금 정지·Guardian mode. LIT -17%·Upbit/Bithumb 정지. 프로토콜 컨트랙트 무결(공식).
  - Source: https://airdropalert.com/blogs/lighter-hack · https://www.coindesk.com/tech/2026/11/16/lighter-suspends-all-withdrawals-after-usd10-4-million-crypto-exploit · https://bitquery.io/investigations/lighter-hack
- **Safe + Zodiac Roles (2026-11-16, $6.45M = $4.3M USDC + $1.7M syrupUSDC, Ethereum)** — WATCH(RCA 대기): 스코프 위임 역할 모듈의 기존 권한 악용(코드 결함 여부 미확정 — Specter/PeckShield). 2026-07 Gnosis Pay Zodiac 코드 결함과 평면 동일·축 상이. 세탁: 1시간 내 USDC→ETH·$813K~$1.2M XMR(Wagyu→Hyperliquid — Lighter와 동일 no-KYC 레일). Circle 동결 잔여 $236K.
  - Source: https://beincrypto.com/hacker-stolen-dollars-circle-freeze-monero
- **Troves (2026-10-31, ~$667K, Starknet xWBTC/WBTC 볼트) — 관측-갭 회복(17일 지연, 전 파일 0매치 그렽 실증)**: 교체된 레거시 리밸런싱 컨트랙트의 잔존 권한으로 볼트 드레인 → 권한 회수·일시정지·화이트햇 바운티. 「deprecation ≠ revocation」 제4 인스턴스(ether.fi→Internet Token→Magic Eden→Troves — 프로토콜 자체 레거시 권한 축).
  - Source: https://hacked.slowmist.io/en/
## 2026-11-18 — Optimizely/OPTIMJACK 신뢰 SaaS 스크립트 평면(D26 강화) / 블랙 큐 판정 2건(Chain Games 제5 인스턴스 확정·HyprEarn A180-하위축 후보 WATCH) / Lighter 후속 (블랙 일일 진화)

- **Optimizely/OPTIMJACK (2026-11-17, 웹 실험 SaaS 서플라이체인 — 178~186 조직, BBC·CNN·Zoom·HSBC·Equifax·Ledger 등)** — **D26 관측-벤더 스크립트 평면 제2 인스턴스**: Optimizely Web Experimentation 가입 플로우 결함으로 공격자가 타 고객 사이트에 악성 JS 적재 → 방문자 지갑 주소 공격자 주소로 치환 + 결제카드 스키밍. 도메인·DNS·원본 무결 — 신뢰 스크립트 원천 자체가 악성(도메인 기반 CSP 화이트리스트 무력화). DebugBear/Polymarket(10-29, 벤더 계정 침해)과 진입축 상이: **SaaS 플랫폼 가입/테넌트 결함**. 손실 소액(Bitquery 19결제 $2,260·수령 $7,040) — 신속 차단. Optimizely "contained" 공식. ☐236 게이트 신설.
  - Source: https://blog.reporturi.com/worlds-largest-brands-infected-with-malware-via-optimizely · https://www.helpnetsecurity.com/2026/11/17/optimizely-vulnerability-malicious-javascript · https://bitquery.io/investigations/optimizely-hack
- **Chain Games (2026-11-15, ~$20K·37.98M CHAIN — 블랙 큐 판정으로 타임라인 진입)** — **deprecation≠revocation 제5 인스턴스 확정**: 교체된 구형 CHAIN 위임 스테이킹 컨트랙트 `unstakeClaimTokens` 지분 회계+접근통제 결함 → 무지분 `claim()` 반복 escrow 드레인·당일 위임 비활성화·전액 보상 약속. ether.fi→Internet Token→Magic Eden→Troves 계보 제5 데이터포인트(Troves와 동일 하위형 — 교체된 구형 인스턴스가 자금 수호 지속).
  - Source: https://hacked.slowmist.io/en/ (11-15 행) · https://x.com/RealChainGames/status/2122112343970808002
- **HyprEarn (2026-11-14, Hyperliquid API 에이전트 월렛 미승인 거래 — 금액 미공개)** — WATCH 타임라인 진입(블랙 큐 판정 ②): 사용자가 승인한 거래 전용 에이전트 자격증명으로 미승인 거래 — 「거래만 가능·출금 불가」가 봉쇄 아님(공격자 대응 계정과의 가격 조건 거래 = 가치 추출 등가-경로, A180 사용자-위임 하위축 후보). 구 에이전트 전량 폐기·재승인 지시. **RCA 공개 시 명명 재판정**(Safe·Zodiac 동일 규약).
  - Source: https://hacked.slowmist.io/en/ (11-14 행) · https://x.com/HyprEarn/status/2121673806704243178
- **Lighter 후속 (11-17)**: 출금 재개·침해 경로 = 거래자 API 키 유출 재확정·손실 $10.4M 확정($15.5M 의심치에서 하향 — 추가 인출 시도 저지) — A180 기흡수 사고의 회복 후속(신규 벡터 없음).
  - Source: https://thedefiant.io/news/hacks/lighter-says-withdrawals-resume-after-api-key-theft · https://www.coindesk.com/tech/2026/11/16/lighter-suspends-all-withdrawals-after-usd10-4-million-crypto-exploit

## 2026-11-19 — K3 Capital sBOLD 자기청산 가격창(A182) / MORE Markets 청산 비대칭 소거(A181 — 블랙 큐 재판정 신규 확정) / Reental WATCH (블랙 일일 진화)

- **K3 Capital sBOLD (2026-11-18, ~$3.43M·~34 tx, Ethereum)** — **A182 신규 named 승격(창 내)**: wstETH 플래시론 → Liquity V2 트로브 오픈·즉시 자기청산 → 스테이빌리티 풀에 할인 담보 유입 → sBOLD(ERC-4626 볼트)가 담보→BOLD 스왑백 전 할인가 장부 반영(조각-지연 회계 창) → 쉐어가격 일시 하락 → 저가 민팅(12:25~12:33 UTC) → 스왑백 복원 → 상환으로 타 예치자 BOLD 인출. Blockaid 경보 12:50 UTC·K3 중단 13:08. A40(기부 공격)과 표면 동일·역방향·별개 진입 원시형(상류 정상 연산의 공격자 유발). ChainSecurity 런칭 전 동일 경로 사전 기술("core tension hard to remove"로 출하)·커뮤니티 제보 "not our scope"+버그바운티 부재 = 컴포지션 계층 보고 소유-공백(META 소관 관찰). NOT Liquity 코어 버그.
  - Source: https://ourcryptotalk.com/news/k3-capital-sbold-exploit-3-43m-ethereum (publishedTime 2026-11-18T14:32:59Z) · https://x.com/blockaid_ · https://cryptobriefing.com/blockaid-k3-capital-sbold-exploit
- **MORE Markets (2026-11-16, ~$308K, Flow EVM — 블랙 큐 재판정, 신규 사건 확정)** — **A181 신규 named 승격**: 플래시론 자기청산에서 담보는 소거·연동 WFLOW 부채는 미소거(청산 회계 비원자성) → WFLOW 준비금 인출. 08-31 Ankr ankrFLOW 사건($410K·베뉴 무혐의 판정)과 별개 — 동일 베뉴·동일 시장(ankrFLOW/WFLOW e-mode) 재침해. 11-18 블랙 'stale 재노출' 판정 번복(관측 정정 — JS-렌더 가시 제한 하 원행 미확인 판정). MORE·ankrFLOW 일시 정지. 퍼플 '무혐의 판정 헤일로' META 가설 RCA 병행 추적.
  - Source: https://hacked.slowmist.io/en/ (11-16 행) · https://dev.to/pandasecurity/more-markets-exploit-liquidation-bug-drains-308k-2hf8 · https://www.theonchainsupport.com
- **Reental (2026-11-18, ~$454K USDT+USDC, Polygon 부동산 토큰화 플랫폼)** — WATCH 등록: 손실 확정·공격 메커니즘 미공개 — RCA 시 재판정(Edel#2·HyprEarn 규약).
- **기각 레인 기록(11-19)**: Drift $280M 포스트모템·$270M 토네이도 세탁 이동(4월 기흡수 사고의 RCA·자금추적 후속 — timeline-only) · Immunefi 10월 통계(크리티컬 318%↑)·Solana 29%/$347.4M(에버그린) · Breakpoint AI 해킹 경고·Google 자율 AI 해킹툴(비코드 평면) · Kava HARD Lend 폐쇄(A68 기흡수 후속) · lettre RustSec 6건(0560~0565) 전량 트리 밖.

## 2026-11-20 — Gonka bridge 에포크 BLS 키 회전(RCA 대기) / LUKSO UP 복구-백엔드 컨트롤러 주입(백필) / K3 sBOLD 기전 정정 (블랙 일일 진화)

- **Gonka AI Ethereum bridge (2026-11-18 18:00:59Z 키등록 → 18:01Z 인출 → 18:02Z 민팅, ~$1.05M 실현, 5 tx)** — **WATCH 등록(명명 보류·RCA 대기)**: 공격자가 **새 에포크 BLS 그룹키를 온체인 등록**한 직후 동일 에포크 식별자로 884,150.87 USDT + 647.74 USDC 인출 + **22M WGNK 무담보 민팅**(13M 후소각). 문서상 설계 = 신규 그룹키를 이전 에포크 키로 서명해 등록, 컨트랙트는 전임자 서명이 있는 다음 순번 키만 수용(원 키까지 연속 체인) + 등록 tx 제출은 누구나 가능. 공개 증거는 키 탈취/서명 검증 결함/구현 결함 특정 불가 → 축 후보 **「신뢰 앵커 회전 경로의 임계값 비대칭」**(회전 임계값 < 자금 경로 임계값이면 브리지 보안이 전임 키 1개로 붕괴). 브리지 = WGNK ERC-20 동일 컨트랙트·문서상 CertiK 감사. 공격 59초 전 = 창 개시 직후(경계 내).
  - Source: https://kucoin.com/blog/gonka-ethereum-bridge-exploit-bls-key-wgnk (publishedTime 2026-11-19T08:14Z) · https://thedefiant.io/news/hacks/gonka-bridge-exploit-drains-stablecoins-mints-wgnk (2026-11-18T22:24:25Z)
- **LUKSO Universal Profile (2026-11-17 야간~18, ~1.4M LYX, ~300 프로필) — 백필 회복**: 이메일 기반 **복구 시스템 백엔드 결함**으로 공격자가 ~300 UP의 컨트롤러 권한 획득 → **공격자 컨트롤러 키 + 악성 복구 컨트롤러** 등록 후 자금 이동. LUKSO 공식: 블록체인·UP 프로토콜 무영향(백엔드 평면). **A153(deprecation≠revocation) 계보 서브패싯 「부분 철회 잔존 / 다중 컨트롤러 이중 권한」**(권한 취소만으로 불충분 — 공격자 키와 복구 컨트롤러를 둘 다 제거해야 소거) + **A180 판별자 양성 실증**(복구 백엔드 = 권한 발급 권한 보유 → 침해가 곧 자금 도달; Paytaca 음성 실증과 대조쌍).
  - Source: https://thedefiant.io/news/security/lukso-urges-key-removal-after-universal-profile-attack (publishedTime 2026-11-18T07:37:16Z) · https://medium.com/@lukso/post-mortem-security-incident-in-the-email-based-recovery-system-029f6f241e2b
- **K3 Capital sBOLD 기전 정정 (A182 재정의 — 2026-11-18, ~$3.42M)**: Blockaid/ExVul의 「자기청산 → 할인 담보」 서술은 **온체인 반증** — Bitquery가 Liquity 3개 시장 전 트로브 이벤트 직독: 드레인 8분간 트로브 오픈/클로즈 각 95회·상환 301회·**청산 0회**. 실제 = 볼트 쉐어 가격이 **일정 금액(감사 예시 7,500 BOLD) 미만 담보를 무시** → 임계값 바로 아래 WETH **직접 전송** → permissionless `swap()`이 BOLD로 전환(카운트 개시) → 쉐어가격 상승 → 고가 상환(트랜잭션당 8회). 축 = A40 기부 패밀리의 **임계값-게이트 하위형**. ChainSecurity가 high로 보고·"later version 수정" 표기했으나 배포 버전 미확인(패치-출하 검증 공백).
  - 부수: 공격 컨트랙트(9,132B) 온체인 배포 후 generalized frontrunner 봇이 주소 2개만 치환해 복제 — 97tx 중 57tx·56%($1.91M) 탈취, 빌더 브라이브 $1.78M(52%) → **빌더+봇 59% / 최초 공격자 ~15%**(META-09 레인 각주).
  - Source: https://bitquery.io/investigations/k3-capital-sbold-hack (published 2026-11-18T18:00:00Z)
- **기각 레인 기록(11-20)**: Sky/북한 $518M 자금추적(기흡수 사고 후속)·Binance 192토큰 법원 서류($6.3B 후속)·Lighter 자금추적 후속·Reental 재전달(WATCH 승계)·GTIG 에이전트 위협 임계 보고(LiteLLM CVE-2026-40217 — AI 인프라 평면·트리 밖)·10월 통계 에버그린 · RustSec wasmtime 8·heapless 9 = 전량 트리 밖.

### 2026-11-21 — Chainflip Ethereum Vault (~$4.86M, TSS aggregate key 침해) — A188 신규
- 지갑 `0x78fa`가 **TSS aggregate key로 서명된 유효한 Schnorr 서명**으로 `Vault.transferBatch` 호출 → **1 tx로 전액**(520.2 ETH + 3,249,631.41 USDC + 758,141.33 USDT). 9분 내 2,909 ETH를 **38배치**로 Tornado Cash. 팀 = Full Safe Mode(입금·출금·스왑·견적 정지), FLIP −39%.
- **컨트랙트 무결 / 키 계층 침해**(Bitquery 분석, SlowMist "Private Key Leak"). 코드 레벨: `KeyManager is SchnorrSECP256K1` = 단일 `_aggKey`(x, parity) + `_isNonceUsedByAggKey` + `_AGG_KEY_TIMEOUT=2 days`; `Vault.transferBatch` = `onlyNotSuspended` + `consumesKeyNonce(sigData, keccak256(abi.encode(selector, transferParamsArray)))` → `_transferBatch` 루프. **cap 0 · delay 0 · allowlist 0** = 단일 서명이 임의 길이·임의 자산·임의 수취인 배치를 승인.
- **Vector mapping: A188 NEW — 임계-집계 서명 권한 붕괴.** t-of-n은 키-생성/세레모니의 속성이고 온체인 권한 술어는 단일 집계 아티팩트 → **자금 경로 실효 임계값 = 1**. 검증 경계는 정직한 세레모니 서명과 침해된 1개 서명 호스트의 서명을 **구별할 방법이 없다**. 방어 4항(1회 유출 상한·timelock+거부권·수취인 결속·문서에 실효 임계값 병기) → ☐253.
- **계보 구별**: ① A32(동일 프로토콜 2026-09-12, $736,442.17 TRON memo 재해석) = **소비 의미론** 평면, A188 = **자격증명** 평면 → 2개월 내 2회 침해가 서로 다른 평면에서 발생(평면 분리 실증). ② Gonka(11-18) = 경로 간 회전 임계값 비대칭 / Chainflip = 경로 비대칭 없음·자금 경로 자체가 1로 수렴.
- Sources: https://hacked.slowmist.io/en/ (2026-11-21) · https://cryptobriefing.com/chainflip-exploit-4-86-million-tornado-cash (2026-11-21T12:16:29Z) · https://www.tradingview.com/news/coinpedia:77a02da3f094b:0-chainflip-hit-by-4-86m-exploit-as-ethereum-vault-drained · https://www.bitkub.com/en/blog/chainflip-hit-by-486m-exploit-as-ethereum-vault-drained-E4Mlb9ZmBdIkA5SMA9xfgA · raw.githubusercontent.com/chainflip-io/chainflip-eth-contracts/master/contracts/{Vault,KeyManager,AggKeyNonceConsumer}.sol

### 2026-11-19 — Fluidkey (프라이버시 지갑, 다중체인 무단 인출, 손실 미공개) — WATCH
- Base·Arbitrum 등 다중체인에서 일부 사용자 자금 무단 인출. 팀 = 서비스·웹·API 전면 오프라인 + SEAL 911 추적 + 포스트모템 예고. 공개 메커니즘 0·금액 `-`.
- 판정: **WATCH**(RCA 시 재판정). 판정점 = ①침해 평면(키 유도 vs 백엔드) ②다중체인이 단일 자격증명에서 파생됐는가(A188 지갑 평면 쌍둥이 여부) ③스텔스 어드레스 스캔 경로의 오프체인 단일점 여부.
- Source: https://hacked.slowmist.io/en/ (2026-11-19 행) · SEAL 911 공지(팀 성명 인용)

### 2026-11-18 — PyPI `solana-utils-terminalmoney1` 외 3종 (설치-시점 자격증명 탈취, Solana 개발자 표적) — A44 강화
- OX.Radar = 2버전 전부 당일(11-18) 발행, risk **90/100 critical**, 6규칙(5 HIGH/1 MED) 발화, AI 리뷰 malicious. 규칙 문면: **"Credential access next to a network call in install-time code"** · **"Hidden or install-time code sweeps many credential stores"**. 발행자 `terminalmoney1`.
- 형제 캠페인 `solana-py-utils`·`solders-utils`·`anchorpy-utils`(4 프로젝트 분산) — 3종 모두 PyPI **404 = takedown 완료**(직접 프로브). 표적 = **Solana CLI 키페어 저장소**류(일반 `.env`가 아님).
- Vector mapping: **A44(A44 = 1차 의존성 위장 크레이트의 설치/빌드-시점 자격증명 탈취) Python·Solana 도구 평면 인스턴스** — 신규 named 아님, D28/D33 계보 병기. 신규 서브패싯 = **탐지 술어가 "자격증명 저장소 접근 ∩ 네트워크 송신"의 동거**. → ☐254.
- Sources: https://www.ox.security/ox-radar/pypi/solana-utils-terminalmoney1 (Published 18 Nov 2026) · https://pypi.org/pypi/{solana-py-utils,solders-utils,anchorpy-utils,solana-utils-terminalmoney1}/json (전건 404) · https://www.linkedin.com/pulse/4-malicious-packages-mail-your-solana-keys-public-feed-chi-tran-at0bc (2026-11-18T23:47Z, 2차 인용)

- **기각 레인 기록(11-22)**: Binance 해커 $600M ETH 이동(X2/THORChain/Chainflip 라우팅 — 11-06 $6.43B 사건 자금추적 후속) · Kelp DAO $175M 이동(기흡수 후속) · Chainflip FLIP −39%(당일 사고 가격 반응) · ToB 「After Binance, check what your signing systems can approve」(11-06, 기흡수) · 홍콩 라이선스 법안(규제 평면) · thedefiant **HTTP 403 = 관측 실패**(무풍 아님).


## 2026-11-26 — Biswap 영-다리 회계 스킵(B124) / Chainflip Part 1 공식 RCA: 피어-도달 술어 ⊂ 권한 술어(B123) (블랙 일일 진화)

### 2026-11-25 — Biswap (BSC, 구형 `BiswapPoolV3` 풀, ~$51K) — B124 신규 named
- SlowMist 11-25 행: **`burn()` 유동성 회계 결함**. 현재 가격 포인트 기준 인출 성분이 **둘 다 0**(Y 금액이 **반올림으로 0**)일 때 **active liquidity 감소를 수행하지 않음** → 반복 `burn()`으로 **포지션은 완전히 제거되고 유동성(팬텀)은 잔존** → 다음 `swap()`에서 그 팬텀 유동성이 인출됨.
- Vector mapping: **B124 「반올림-영 다리 → 회계 갱신 조건 스킵」** — 결함 소재가 `if`의 **조건식**이 아니라 `if`의 **범위**(회계 갱신은 조건부, 파괴적 변이는 무조건). A182(임계값 미만 무시)·A40(기부로 잔량 왜곡)과 평면이 다름. 근거 등급 = SlowMist 기전 서술(컨트랙트 직독 미수행 — 다음 배치 재확인).
- Sources: https://hacked.slowmist.io/en/ (2026-11-25 Biswap 행 · 27,960자 스냅샷 · 누적 2,389건)

### 2026-11-21 — Chainflip BTC/ETH 볼트 유출, 공식 RCA Part 1(11-23 게시) — B123 신규 named(사고 기전의 앞단 확정)
- 공식 문면: 공격자가 **최소 스테이크(20,500 FLIP)** 로 검증인 등록 → **활성 셋에는 들어가지 못했으나 등록만으로 검증인들이 P2P 연결을 수락** → "in order to enter the authority set, any new validator needs to be able to communicate with existing authorities" → **서드파티 네트워킹 라이브러리의 메모리-안전 결함**으로 검증인 머신에서 코드 실행 → **키 셰어 추출** → "with enough shares, the attacker could sign vault transactions without the network".
- 손실(공식): **122.86137042 BTC + 10.48288011 BTC**(2차, 회전 완료 선언 08:21:48 후 **11:24:18**) · ETH 볼트 **520.2243399 ETH + 3,249,631.41 USDC + 758,141.33 USDT** = 11-21 오전 가격 기준 **~$12.6M**(사실상 전 볼트 잔액).
- 대응 실패 3건(프로세스 평면): **06:49 자동 경보가 무인 채널**(모니터 "still being evaluated"·오탐 이력 → 자동 에스컬레이션 미연결) → **07:41 사람이 Discord에서 발견** · "회전 완료" 선언에도 **BTC 볼트 키가 +3시간 02분 유효**(키 변경이 실패 지급 뒤 적체 → 수동 제출) · 공격자 피어 제거 **+5시간 56분**.
- 판정: **B123** 승격(A188의 사전-권한 평면 — 11-24 배치의 A188 강화는 집계 서명 아티팩트 축, 본 항목은 도달-권한 비대칭 축). 재발 방지 = 도달면 격리·SBOM 고정·키 셰어 비상주·피어 변경 감시(☐272).
- Sources: https://chainflip.io/blog/incident-report-vault-exploit-21-november-2026-part-1 (2026-11-23 · 전문 타임라인 직독 2026-11-26) · 11-24 배치 A188 강화 항목(PandaSecurity 11-21T22:08Z·Bitquery 논스 39자리)

### 2026-11-27 — Atoshi 브리지(ETH 라우터 프록시) 업그레이드 권한 악용 201.05M ATOS 유출 · Chainflip RCA Part 2 (libzmq UAF 확정)

**1) Atoshi (2026-11-27T11:57:11Z, ETH 블록 26,506,387) — 단일 트랜잭션 = 구현체 교체 + 전액 인출**
- ERC-1967 프록시 `0xB562…2Cb9`에 `upgradeToAndCall` → 신규 구현체 `0x344C…ED1D`(36초 전 배포)로 교체. **같은 tx**에서 프록시 잔고 **201,049,927.16 ATOS**가 무이력 지갑 `0x5347…D853`로 이동. 신규 구현체는 잔고 전액을 새 지갑으로 보내는 drain-only 코드.
- 판매: 201,272,090.23 ATOS → KyberSwap → 60,340.59 USDC(12:00:11Z) → MakerDAO Lite PSM → DAI. ATOS 2시간 **-91.6%**(얇은 유동성 탓 실현 손실 $60.3K ≪ 시가 영향).
- 원인: 업그레이드 tx는 **프록시 최초 배포자 주소(`0xbCd29657…3926`)가 서명**. Blockaid는 "compromised private key"로 명명했으나 키 탈취/내부자 여부는 **미확정**(프로젝트 무성명).
- 교훈: 업그레이드 권한자는 **한 트랜잭션 안에서** 구현체 교체와 자금 이동을 완결할 수 있다 → 사후 모니터링은 늦고, 타임락(활성화 지연)·권한 분리·프록시 자기잔고 회피만이 방어. black 벡터 **B125**로 등재.

**2) Chainflip RCA Part 2 (2026-11-27T00:00Z) — libzmq use-after-free 확정**
- 진입점 = 검증인 P2P 통신의 ZeroMQ(libzmq). 등록만으로 피어 도달 → libzmq UAF로 검증인 프로세스 내 코드 실행 → vault 키 셰어 복사 → 네트워크 없이 서명. 수정 **libzmq 4.3.3+**, 전 검증인 4.3.4 재빌드.
- 공식 부인: vault 컨트랙트·임계서명 기법·State Chain 로직에 결함 없음. Safe mode로도 손실 방지 불가.
- 재발 방지: 사고 시점 온라인 검증인 **전원 신규 머신·신규 크레덴셜 교체**, 검증인 운영자 **허용목록(whitelist)** 제안 → 피어-도달 술어를 권한 술어와 일치시키는 운영적 구현(B123 강화).

## 2026-11-26 (2) — SVT (Xinghan) BNB Chain ~$56.7K: 디플레이션 LP-소각 루프 (백필 회복 · 블랙 11-29)

- 대상: SVT/WBNB PancakeSwap V2 풀(`0x696827a9…be54962`) · 토큰 `0x8346de32…f631a074` · 공격 tx `0x5874209c…a3234f83`. 플래시런 112.5 WBNB(Moolah/Lista) → SVT 매집 → **185~187회 소액 매도**로 burn-from-pool 반복 → 풀 SVT 리저브 **75,085 → ~128 SVT**(~192 sync 이벤트) → 잔여 WBNB ~0.73까지 드레인 → 순익 **102.4 WBNB**. 후속 Tornado 혼합. 탐지 = DefimonAlerts·TenArmor·Arisk.
- 메커니즘: 토큰이 **매도 시 LP 리저브에서 직접 소각**(`_takeFeeAndBurn` → `_burnFromPool`, 최대 `BURN_TARGET = 90,000 SVT`)한 뒤 `pair.sync()` → SVT 쪽 리저브만 줄고 WBNB는 그대로 → 상수곱 가격이 상승. 안티-플래시-바이 가드(`_wbnbAboveReserve`)는 **매수 방향에만** 적용되어 매도 경로를 덮지 못했다.
- 분류: 기존 **A2+A10 「Deflationary-Token Burn-to-LP Double-Count」(2026-03-10 Movie Token)** 강화 — 신규 하위 패싯 3(방향 비대칭 가드 / 건당 상한 vs 누적 총량 / `sync()`가 파괴를 진실로 수용). 신규 named 아님(계보 기등재).
- Microstable: ✅ NOT ACTIVE(구조적) — 소각은 사용자 ATA 한정(`lib.rs:1360-1369`), 풀 리저브 쓰기 경로 0, `reload()`·`.amount` 0매치, 가격은 Pyth CPI.
- 회수 사유: 전일(11-28) 배치 창(11-26T18:00Z→11-27T18:00Z) 내 사건인데 미기입 → 1일 지연 백필(grep-0 확인 후).

### 2026-11-29 — POTS Money (IBS, BNB Chain) — 거버넌스 민트 권한 남용, ~$5.71M

| 항목 | 내용 |
|---|---|
| 시각 | 2026-11-29 ~04:47 UTC (2차 매도 ~1분 후) |
| 체인/자산 | BNB Chain · IBS(0x255e746a…b8DFA7cd) / USDT |
| 손실 | ~5,710,306 USDT (1차 tx) + 잔여분, 풀 잔여 ~76 USDT |
| 수법 | **거버넌스 권한 계정이 10억 IBS 무단 발행 → IBS/USDT PancakeSwap V2 풀에 2회 분할 매도** |
| 접근 벡터 | 미확정 (DefimonAlerts: 수개월 정상 운영된 거버넌스 역할 키의 사설키 침해 추정) |
| 탐지 | Blockaid · PeckShieldAlert · Lookonchain · DefimonAlerts |
| 온체인 증거 | 1차 tx `0xb4afba99752a799184c642046d9a9ef950c27f5204790f477901b83550136cd6` · 자금 지갑 `0x25D21c…ccceD2` |
| 가격 영향 | $4.40 → ~0 (약 -100%), 프로젝트 포스트모템 미공개(brief cutoff) |

**구조적 교훈**: 발행 권한의 실질 한도는 "민트 캡"이 아니라 **프로토콜 자신의 풀 깊이**다. 문서상 $1 floor 방어 메커니즘은 발행·매수 능력을 요구하며, 그 동일 능력이 드레인 프리미티브로 재사용됐다(주장·미검증). 분할 매도(2회/≈1분)는 tx 단위 슬리피지·차단을 무력화하므로 트립와이어는 민트 이벤트 단위여야 한다. → **B15 강화**(2026-11-30 배치 1항).

## 2026-11-30 — Eye On The Sky (EOS) BNB Chain ~$69K: 반사-회계 단위 혼동 소각 루프 (백필 회복 · 블랙 12-02)

- 대상: EOS(reflection 토큰, 2021년 방치)/WBNB PancakeSwap 페어 · 124.7 WBNB(~$68.7–69K). 공개 burn()이 **반사-스케일 잔고와 raw 단위를 혼합** → 페어 유효 EOS 리저브를 0 근처 감축 → sync → 두 번째 burn이 **전송 없이 잔고 부풀리기** → 매도로 WBNB 전량 인출. **플래시런 불필요**. A2+A10 3번째 실증(Movie Token 2026-03-10 → SVT 11-27 → EOS) — 하위 패싯 (d)단위계 혼동 · (e)소각의 이중 방향 · (f)플래시런 불필요.
- Source: https://rektradar.xyz/web3-daily-exploits-30-nov-2026-eos-eyeonthesky-69k-burn-flaw/

## 2026-12-01 — XRPCafe XRPL ~$19K: 런치패드 가짜 환불·클레임 기록 주입 (블랙 일일 진화 · A200)

- 대상: xrp.cafe NFT 런치패드 · 플랫폼 지갑 `rNqn2f…ptU`에서 19,390–19,400 XRP + 민팅 지갑의 미클레임 NFT 방출(공격 11-27~28 · 플랫폼 공개 12-01). 업로드 흐름이 가짜 환불/클레임 기록을 수용 → 지급 로직이 원본으로 승격. **키·개인키 무영향** — "지갑이 안전해도 지갑이 신뢰하는 기록이 위조되면 지급된다". A200 신규 named.
- Source: https://rektradar.xyz/web3-daily-exploits-01-dec-2026-xrpcafe-19k-launchpad-drain/

## 2026-12-01 — Unlock DAO Base ~$18.1K: 악성 거버넌스 제안 실행 · 타임락/ProxyAdmin 탈취 (C23 강화 · 블랙 12-02)

- "AI Integration & Automation Initiative" 제안 11-19 제출 · 11-29 투표 60.8% 통과 · 12-01T02:28Z 타임락 실행 → 3개 ProxyAdmin(UP·타임락·거버넌서) 소유권 이전 → 타임락 코드 업그레이드 → ETH/USDC/UP ~$18.1K 인출(02:32~02:48Z) → 13:14~13:45Z 업그레이드된 Lock들이 **제3자 지갑**에서 200·584.83·110.72 USDC 인출. 플래시런 0 — 순수 사회공학 통과. 피해 반경 = 재무 → 업그레이드 권한 → 사용자 예치·승인.
- Source: https://unchainedcrypto.com/unlock-dao-hit-in-malicious-governance-attack-18100-withdrawn-so-far/

## 2026-12-01 — 무손실 프로토콜 이벤트 (관찰 · 블랙 12-02)

- Cosmos Hub: 블록 생산 중단(높이 34,125,530, 11-30) → 미악성 취약점 패치(Gaia v29.2.0) 후 12-01 재개 — 자금 영향 0. Buda: 제3자 회계 데이터 유출(~190,000 사용자) — 플랫폼·자금 무영향(11-30 공개). Krystal: 11-21 내부 서비스 침해로 자동화 이더리움 주문 조작 ~$310K 공개(11-30 — 사건은 창 외, 공개가 미실행 창). ZIG Chain: Permapod 잔여 이슈 봉쇄 목적 생산 중지(UPDATE).
- Source: https://rektradar.xyz/web3-daily-exploits-01-dec-2026-xrpcafe-19k-launchpad-drain/ (동일 페이지 관찰 섹션)

## 2026-12-05

### CHMPSTR — NFTStrategy arbitrary-call + Seaport self-order (Ethereum)
- ~06:27Z: attacker `0xe969ef90…` called NFTStrategy `buyTargetNFT` (`0x3ca20831…`) with **target = Seaport**; the strategy listed its full inventory (362-366 Chimpers, Quirkies, Sweeps) at **1 wei as its own offerer** — Seaport legitimately skips signature validation when offerer==caller, and the order settled via the strategy's **standing OpenSea conduit approval**. Zero authentication bugs combined into full-inventory drain. 06:41-52Z ~19-22 NFTs sold; 06:58Z wallet frozen; 10:13Z treasury recovered 343 Chimpers (tx `0xeeb1f0b…`). Realized loss: sold fraction only (score $0). Vector: **A205 (new)**. [rektradar 12-05](https://rektradar.xyz/web3-daily-exploits-05-dec-2026-peakdefi-34k-referral-flash/)

### PeakDeFi — instant-balance referral commission (Ethereum) [attack 12-04T12:40Z, first reported 12-05]
- 50M USDC Morpho flash loan → deposit → attacker-controlled referral registered → commission computed from the *current-cycle pool* (inflated by momentary deposit) → 33,819.89 USDC paid out → withdraw + repay. Commission eligibility assumed persistent deposits. ~$33.8K. Vector: **A2** reinforcement (snapshot-predicate vs persistence). [rektradar 12-05](https://rektradar.xyz/web3-daily-exploits-05-dec-2026-peakdefi-34k-referral-flash/)

## 2026-12-04

### Maverick — suspected Position NFT / Aave interaction (unconfirmed, ~$180K)
- TenArmor early warning: Position NFT mint + Aave position interaction (BSC block 137292785, ETH block 26553545); vulnerability & loss unconfirmed. Listed unfinalized. Vector: watch. [rektradar 12-04](https://rektradar.xyz/web3-daily-exploits-04-dec-2026-maverick-180k-suspected-position/)

### wasmtime advisory batch — 24 RustSec advisories (protocol event)
- advisory-db commits 12-04T22:47Z/23:15Z: wasmtime 20 + wasmtime-wasi-http 4 (0629-0645: failure-but-transmitted body write, nested-BodyWithPrefix host stack overflow, non-exported-instantiation memory corruption, Cranelift spillslot/jump overflow, fuel-vs-runtime divergence, missing Spectre guards on memory.copy/fill, stale-exit resource.drop, cross-thread stack limits). Tree: 0 matches — LATENT. Vector: **D34** reinforcement.

## 2026-12-03

### Hydration (Polkadot) — unauthorized Wormhole price message → SPY oracle $2B (confirmed loss ~$2.23M / 1,421 ETH)
- Unauthorized Wormhole price message set SPY oracle to $2B; under-collateralized borrowing drained ~1,421 ETH; operations paused, paths closed, remaining funds frozen on-chain, bounty offered. Mechanism of "unauthorized" pending RCA. Vector: **A3** reinforcement (cross-chain price-message axis, RCA WATCH). [rektradar 12-03](https://rektradar.xyz/web3-daily-exploits-03-dec-2026-apechain-987m-hydration-223m/)

## 2026-12-02

### ApeChain — delegation-target destruction state duplication ($9.87M, native yield flaw)
- Attacker delegated native yield to a contract, destroyed it in the same tx (SELFDESTRUCT; revert did not occur) — the yield ledger cleanup lost the race to runtime balance confirmation, leaving a copied balance; repeated 28× in one transaction: 1 APE → ~268M APE. 138M unbacked APE bridged via the official LayerZero OFT → 138M *real* APE unlocked on Ethereum ApeChain staking (~$9.87M; ~4,432 ETH sold). Chain halted (Caldera/Arbitrum Orbit), ~130M frozen, SEAL Whitehat Safe Harbor bounty (cap 989,598 USDC). 0xQuit: flaw in the chain's yield code, not the token or bridge. Vector: **A204 (new)**; channel axis → purple META-92. [rektradar 12-03](https://rektradar.xyz/web3-daily-exploits-03-dec-2026-apechain-987m-hydration-223m/)

### CTC Chain — same upstream flaw, two exploits (launchpad 17.73M CTC recovered; 1B unbacked USD1 evaporated)
- Auction contract exploited (~17.73M CTC, fully recovered); hours later the **USD1 token contract** lost 1B unbacked USD1 (sold on DEX; bridge halted). Vulnerable upstream component identity undisclosed → WATCH. Vector: unbacked-issuance family coordinates; sibling-isolation axis owned by purple ☐275/☐306.

### Klever — cloud infra compromise → foundation signer key → 67.76M KLF dump (no smart-contract/user-key involvement)
- Cloud infrastructure intrusion reached the signing key of one operational foundation wallet; 67.76M KLF transferred & market-sold → KLV price collapse. Consensus, protocol, user keys unaffected. Vector: **B15** operational-key sub-pattern reinforcement.

### Full Sail (Sui) — shutdown announcement (follow-on of the 2026-08-29 Switchboard admission-forgery incident)
- 12-05: protocol announced shutdown after the 08-29 incident (Switchboard signing-key admission forgery; ~$91K drained from three vaults; feed halt on 4 chains). Deposits/rewards stopped; team compensation from own liquidity. Timeline-only — already absorbed (A3 sub-pattern). [dcns.ru](https://dcns.ru/news/2898)

## 2026-12-01 (black timeline backfill; first reported 12-01, absorbed by purple 12-05)

### Electrum-LTC — legacy client signature-verification flaw actively exploited (client-plane)
- Litecoin Foundation PSA: high-risk signature-verification flaw in older Electrum-LTC clients actively exploited with malicious servers + RBF; real (undisclosed) LTC losses. Update required. Vector: client-plane (purple ☐293). [rektradar 12-02](https://rektradar.xyz/web3-daily-exploits-02-dec-2026-unlock-19k-gov-electrum-ltc-rbf/)


## 2026-12-06 (black timeline)

### Dory (Arbitrum) — reward-distributor authority: 1,000,000 unbacked DORY minted (96.8% of loss) + 33,493 swept from 2,251 wallets
- 10:35Z sweep start; 11:36Z mint (block 354,043,896, 1,000,000 DORY of 1,033,493 total supply — per Blockaid real-time alerts). Compromised distributor authority opened two loss faces at once: **unbacked issuance (96.8% of domination loss)** and wallet sweep (33,493 DORY, 2,251 addresses, 114 tx — 3.2%, mechanism undisclosed, RCA pending → WATCH). Flow: 0x6903…d4 → 0x8561…06 → Tornado 2.5 ETH. Vector: **B15** reinforcement — dual-authority context (mint + sweep in one key); mint face converges on the A6-family unbacked-issuance axis (POTS 11-30 was ineffective-infinite, Dory is circulating unbacked supply).

### Hegic (Arbitrum) — admin EOA → grantRole self-replication → ~$1.88M (1.58M USDC.e + 300K USDC)
- Compromised admin EOA (unchanged since 2022 launch — 4y+ key longevity) replicated DEFAULT_ADMIN_ROLE to an attacker-deployed contract via grantRole(); onlyRole gates (setBenchmark/replenish/withdraw/payOut) all passed; ATM-style withdrawals reconstructed at $1.6M/1h (Dune). **Key rotation ≠ cure — role copies persist; the remediation unit is the role, not the key** (revoke/renounce + reissue). Vector: **B125** reinforcement (authority self-replication primitive; PT-ARCH-1129-01 identity-only-gate empirical coordinate).

### Hydration — root-cause re-attribution (solution-team confirmation, published 12-06 17:03Z; GHSA-2w4h-mjq7-6gw7)
- Not stolen signer keys: **Frontier (Substrate↔EVM) `EnsureAddressTruncated` flaw** — ed25519 verification accepting small-order public keys (valid signatures without seed) + first-20-byte address truncation + no zero-address rule → an ed25519 keypair whose first 20 bytes are all zero forged `address(0)`, passing onlyOwner of a **renounced** contract + Ownable2Step takeover → $115M unauthorized transfer. Security researcher reconstructed hundreds of signatures offline in a 2.5h trace. polkadot-evm/frontier archived 12-03 (same day as the advisory). Vector: **A129+ed25519** family reinforcement — sentinel-address forgery via plane-boundary truncation (12-06 A3 "cross-chain price-message" axis corrected: that was the payload, root axis = address-plane confusion).


### Superfluid (Optimism, 2026-12-07 공개 — 사건 전개 11-20~12-04, ~$950K — A210 named)
GitHub 이슈 소셜 엔지니어링으로 악성 Super App 팩토리 **등록 승인**(11-20 — 합법적 승인 절차 자체가 공격면) → 콜백 특권(플로우/스트림 훅) → 콜백 창 내 잔액 보존 미검증으로 9개 Super Token 리저브 드레인(11.79M OP ≈ $862K + 무담보 풀 매도 $25K · 첫 도난 11-26 · 추가 12-03~04 · 등록 권한 철회 12-04 = 승인→철회 14일 노출) → 477 ETH Tornado · 일부 BTC 환전. 프로토콜 패치 발표 = "balance check during callbacks". Vector: **A210 신규 named**(승인-평면 등록 직통 / 콜백-창 보존 결함) — WATCH: 콜백 불변식 상세 RCA 대기. Sources: BlockBeats 12-07T10:44:25Z · KuCoin/ME News 12-07T11:06:02Z.

### MSTFinance (BNB Chain, 2026-12-07, Blockaid 추정 ~$2.6M · 온체인 실측 순유출 1.37M BSC-USD + 686M MST — A2+A10족 강화)
플래시론 → `subscribe` 흐름 트리거 → PancakeSwap MST/USDT 풀에서 MST 인출·**리저브 리셋** → 왜곡된 풀 스왑 → 추가 2 tx 잔여 인출(풀 잔여 ~4,176). 익스플로잇 2일 전 MS→MST 업그레이드 공지(12-05 — 맥락). Vector: **A2+A10 패밀리 강화**(신규 하위 3: 사용자 유발 AMM 리저브 조작 권한 경로 · 플래시론=특권 흐름 트리거 · 리셋 후 왜곡 풀 스왑) — WATCH(RCA 대기). Sources: The Defiant 12-07T14:47:09Z · crypto.news 12-07T16:24:43Z(Blockaid 인용 + 온체인 전송 리뷰).


## 2026-12-08 (black timeline — A212 named)

### Xave Finance (Balancer/EVM) — HLP pool non-inverse directional curves → 20 flash-loan round trips, ~$16,978 (A212)
- HLP tagPHP-USDC 풀이 **같은 PHP 수량을 방향별로 다르게 평가**: originSwap은 오라클 패리티(1:1), targetSwap은 ~92.9% 커브 — bid/ask 정합성·TWAP 체크 부재. 공격자는 Balancer 플래시론으로 20회 매수-매도 왕복만으로 스프레드 반복 수확(권한 우회·상태 위조 0 — 두 산식의 곱 ≠ 1만으로 성립). SlowMist Hacked 2026-12-08 공개 · https://x.com/SlowMist_Team/status/2130201109184790959
- **구조 좌표(A212)**: 발행 leg = 정적 파라미터 참조 vs 상환 leg = 실측 상태 참조 → 비-역변환. 플래시 소스 부재 환경에선 흐름 상한 속도의 저속 드레인으로 변형됨(Microstable PART B 실측 — lib.rs:1025-1027 정적 cr_target vs :1378-1401 실측 deposits/supply, redeem-fee CR ratchet :1360-1376·:1470-1475).


## 2026-12-07 → 2026-12-12 — black timeline (2026-12-12 배치 — 관측-갭 회복 통합 창)

- **2026-12-07 — Latitude.sh** — SlowMist Hacked 행 등재(12-09 배치 스냅샷 이후 추가 관측) · 1차 소스·기작 미획득(DDG/Bing/DefiLlama/rektradar 전부 미포착) → **WATCH(기작 미확인 — 시명 금지, RCA 시 재판정)**. [2026-12-12 블랙 관측-갭 회복 등재]
- **2026-12-07 — DorkFi** — 동일 창 관측-갭 회복 · 기작·금액 1차 소스 미획득 → **WATCH(시명 금지)**. [2026-12-12 블랙 등재]
- **2026-12-08 — Astroport PCL (Terra)** — LUNA/arbLUNA·ampLUNA/arbLUNA 풀 가격 조작: `provide_liquidity`가 **예치 잔여물 비율을 풀 '최종 가격'으로 기록**(스왑 0회 가격 프린트) · **왕복 스왑이 풀 상태를 복원하며 두 번째 leg의 평균 실행가를 기록**(가격-상태/풀-상태 탈결합 — 풀 3.10에서 4.81 기록) · 정적 기간 후 **더스트 스왑으로 오라클 EMA·price_scale 인출 후 갭 매매**. 수정 = PR #505: 모든 deposit/swap 후 **수수료 전 한계 스팟가 기록** + **오라클 EMA 입력 2×price_scale 상한** + 이주 시 가격상태 리셋. Vector: **A214 신규 명명(2026-12-12)** — 비-스왑 상태천이 가격 기록. [공식 수정 PR #505 직독 — created 12-08T18:22Z 배치 경계 미스 회수]
- **2026-12-08 — Skate** — periphery 인프라 **설정 오류**(팀 공개 — 피해 풀 팀 보충·**사용자 손실 0**, 정확한 기술 원인·네트워크·금액 미공개) → **WATCH(시명 금지 — RCA 시 재판정)**. [2026-12-12 블랙 관측-갭 회복 등재]
- **2026-12-10 — Fhenix CoFHE (Arbitrum, ~$66K)** — 공식 RCA(12-11): **서드파티 ZK 검증 함수를 문서 버전 기준 통합한 갭** → **ZK 증명 검증 통과 ≠ 암호문 형식 검증** — 공격자의 **malformed encrypted inputs** 수용 → CoFHE 계약에서 ~$66K 추출. 수정: 전체 encrypted input 형식 검증("rather than relying solely on ZK proof verification") + ZK 기반 검증 제거·중복 컴포넌트 제거 + 모니터링 + PQAI 이주. Vector: **A215 신규 명명(2026-12-12)** — 검증 위임의 입력-도메인 갭(12-08 좌표 「검사기-상징 vs 해석기-의미」의 사고-등급 실증). [관측-갭 회복 — 12-10/12-11 레인 부재]
- **2026-12-10 — AllBlue DEX (Avalanche, ~$49,681 팀 보고 — USDC 1,166/bAUSD 48,520)** — "MiningPool exploit; root cause not yet publicly detailed"(팀: 봇이 익스플로잇 tx 프론트런)·상태 open·반환 요청 중 → **WATCH(RCA 시 재판정)**. tx: 0x7faf4d37...·0x1ecce400... [rektradar 브리프 직독]
- **2026-12-11 — VLX (BSC, ~$21.9K 의심)** — TenArmor 경보 단독 "suspected attack" → **미확정 등재(시명 금지 — Maverick ☐294 판례 준용)**.
- **[2026-12-12 보강] Superfluid(12-07, ~$950K)** — 공식 포럼 인시던트 리포트(POST#1·12-07T10:34Z) 확보: GitHub 이슈 소셜 엔지니어링 → 악성 Super App 등록 → **9개 Super Token 리저브 드레인** · 팩토리 등록 권한 폐기 · 타 네트워크 흔적 없음 — A210 축 공식 확정 · 상세 기술 보고(48h 예고) 미관측 → 콜백 코드 경로 WATCH 유지.
- **[2026-12-12 보강] MSTFinance(12-07, ~$1.18M USDT 보수~2.6M 포함)** — CertiK 독립 분석: "flawed reward refill mechanism — subscribe 함수 조작으로 풀 리저브 변경" — Blockaid와 **기작 2중 독립 소스 수렴** · 코드 경로 미공개 → WATCH 근거 갱신.
- **[2026-12-12 각주] supply-chain**: ToB orjson 미패치 크리티컬 2(직렬화 RCE·캐시-포이즈닝 — 유지보수자 4개월 무응답·meteorjson 포크 방출·3,000/17,000 의존) · p521 RUSTSEC-2026-0662(P-521 prehash ≥66B 결정적 서명 개인키 회복 — 키 회전) · ark-crypto-primitives 0664(MultiPath 캐시 히트 미비교 → 위조 opening 수용 — Liquid 09-06 쌍둥이) · Anchor #5321(TS truncated borsh 거부 — 미출시 30연착).

## 2026-12-13 — black timeline (2026-12-13 배치 — 창 2026-12-11T18:00Z → 2026-12-12T18:00Z)

### Hylo (Solana, 2026-12-11 22:16:29–22:16:41 UTC, ~$5.19M 공격자 순익 · Earn Pool 9,863,670 hyUSD 소각[풀의 78%] — A218 named)
- **기작**: hyloSOL(LST)의 **live 스테이크풀 레이트 vs epoch 시작 시 저장 레이트(~2일 갱신)** 이중 사본 — 공격자(단일 지갑·플래시론 SOL+USDC·몇 시간 전 Ethereum에서 ~$875K 수령)가 ① 192,486 SOL 예치·스테이크 인출로 풀을 현금만 남기고 ② **25,000 SOL 직접 송금**(hyloSOL mint 0)으로 레이트를 1.0895→1.2309(+13%) 부풀림 ③ 부풀린 live 레이트로 hyloSOL을 **11회 매도**(12초·USDC 등 인출, 1회차 9.11M USDC 지급) → 차액을 「리밸런싱 손실」로 장부 기록·Earn Pool hyUSD 자동 소각(11회 각 0.80~1.05M). 손실 분해(팀): 공격자 $5.19M·프로토콜 수수료로 Hylo 보유 $2.68M·hyloSOL 보유자 $1.61M·비용 $0.38M. 22:29Z 비상 정지(13분 후), hyUSD는 70분 뒤 대형 보유자 730K 매도(Orca, 8분)로 $0.31까지 하락. 자금 36 tx → Ethereum `0x076e8513e62c7779f0d6a97b59e6ae10d418b4a3`(4,169 ETH+67K DAI → 12-12 1,428 ETH 이동). 10% 화이트햇 바운티(48시간·90% 반환 조건). cbBTC·HYPE·ZEC·ONyc 담보 볼트 무영향.
- **검증**: Bitquery 이벤트-레벨 재구성(tx `4dmEz8…zBtN`·`2WqFMp…tXsk`·Earn Pool vault `5YrRAQ…GDxHd` 잔고 12.66M→2.89M — 팀 수치와 토큰 단위 일치·공격자 ETH 자체 산출 ~$5.15M) + onchainbeat·defi-due-diligence·BlockBeats(공식 RCA 원문 인용) + rektradar 12-dec 브리프(13 모니터 교차확인 — 창 내 1차 보고 드레인 Hylo 단독). 전체 포스트모템 미공개(12-12 18Z 기준) → 저장 레이트의 정확한 소비 leg·콜백 경로는 RCA 보강 시 재판정. Vector: **A218 신규 명명(2026-12-13)**.
- **[2026-12-13 관측 제한 해제]** rekt `the-vanishing-act`(기사 일자 2026-10-26) = **Abracadabra/MIM 윈드다운**(Anubis 스테워드십 표결 2지갑 · 6B SPELL 디펙기금 유출 6-11/6-17 · 6-25 8B SPELL 발행·Bybit/Gate/MEXC 라우팅 · 재무부 멀티시그가 수정 제안 찬성 표결력 ~75% · 4센트 회수가) — 본 타임라인 기등재 사건(10-27 배치) → 신규 아님, 12-12 「미확정 등재」 해제.
- **[2026-12-13 갱신]** AllBlue(Avalanche 12-10, ~$49.7K) — 90% 반환·10% 바운티 → WATCH 종결(RCA 미공개로 시명 없음) · VLX(BSC 12-11, ~$21.9K) — 추가 확인 0, 미확정 유지 · Fhenix(12-09, ~$66K) — 보상·수정 진행 중.
- **[2026-12-13 미확정 등재]** Coinbase XBT 포크코인 예치·출금 반복 혐의(~17,000 XBT — BlockBeats 24H 헤드라인 전용, 본문·기전 미확보 → 시명 금지·WATCH).
- **[2026-12-13 각주] supply-chain/Solana**: RustSec 창 내 0 · GHSA 0 · agave 8(비보안 — #17348 계정-스캔 인자 폐기는 ☐267 종결) · anchor #5321 미출시 31연착(v0.32.3 11-03 최신) · rustls 0.23.49 12-11 릴리스(어드바이저리 미동록).

## 2026-12-14 — black timeline (2026-12-14 배치 — 창 2026-12-12T18:00Z → 2026-12-13T18:00Z · 신규 사고 0[rektradar 13-dec `quiet-window`] · 관측-갭 회복 1)

### GMX (Solana 배포, 2026-12-05~06 UTC, 총손실 $832,735.96 − 수수료 $412,668.66 = 순손실 $420,067.30 · 공격 주소 105개 · LP 환급 $408,541.97 USDC — A220 named · 관측-갭 회복: RCA 2026-12-08T16:27Z가 12-09 블랙 창 안이었으나 미기입, 6일 지연 회수)
- **기작**: GMX **Solana** 배포의 BTC/USD·ETH/USD·SOL/USD 마켓에서 마켓 오더가 **제출(tx A) → keeper 체결(tx B)** 비원자 2단계인데 **만료 전 취소 인스트럭션이 제출자에게 열려 있었다**("a timing gap between order execution and cancellation") → 공격자(105개 주소·12-05~07 3일)는 오더 제출 후 체결 지연 창에서 가격을 관측하고 **유리하면 제출가로 체결 허용·불리하면 취소** = 풀·LP를 상대로 한 **무료 옵션**. 지갑 유출 0("No private keys were compromised, and no unauthorized asset transfers occurred") — 손실은 전부 유동성 풀 잔고. **EVM 자연실험**: EVM 배포는 마켓 오더가 **만료 전 취소 불가** → 추가 완화 불필요 → 결함의 최소 단위 = 취소 인스트럭션의 존재. 조사 중 **리밋 오더에서도 유사 차익 위험** 발견 → Solana+전 EVM 배포에 실행 세이프가드.
- **대응(공식 리포트 2026-12-08)**: 해당 마켓 일시정지 후 **마켓 오더 취소 비활성화** 상태로 재개 · 리밋 오더 실행 세이프가드(일부 신규 리밋 오더 즉시 체결 자격 박탈) · keeper 실행 지연 축소 · 컨트랙트 업그레이드(이 유형 차익 제한) · 이상 거래 모니터링 강화. LP 배상 = 트레저리 수수료 99%($408,541.97 USDC) 재분배 + 공격 주소 GT 리워드 동결·등량 에어드랍(미집행 — 잔여 손실은 GT로 메움). GT 바이백: 12-05분 매각 대금 일시 보류.
- **검증**: 공식 Telegram `gmx_announcements/1292`(X `GMX_IO/status/2130336259910533240` 미러) + Mempool Brief 2026-12-09(exa fetch 직독). **소스 가용성**: gmx-io org 14레포에 Solana 프로그램 소스 **비공개** → 기전은 1차 RCA의 인스트럭션-레벨 서술에 근거(소스 직독 불가 명시). 늦은 등재 근거: `GMX` grep skills+docs 0매치 · 현행 exa 스냅샷 노출. Vector: **A220 신규 명명(2026-12-14)**.
- **[2026-12-14 후속] Hylo(A218) 갱신**: 공격자 ETH `0x076e…b4a3` → 1,428 ETH → 2.08M USDS → **Sky sUSDS 가상금고**(12-12 14:01Z, ~$1.86M 잔존) · hyUSD $0.895(12-13 10:13 Berlin, Orca 유일 풀 ~$156K) · 바운티 기한 ~12-14 04:39·반환 0 · 담보 볼트(cbBTC·HYPE·ZEC·ONyc) 무영향 · **ForkLog 확정: 7월 Accretion 감사가 epoch-내 stale 레이트 위험 지적 → 팀 '차이가 작다'며 미조치**(12-13 「미확인 헤드라인」 해제). **전염 1**: Reflect가 **eHYUSD 마켓 일시정지**(cryptobriefing 12-13T10:27Z — 담보 컨테이전 대응, 기전 없음).
- **[2026-12-14 각주] 배포 도구/Solana**: agave **#17397**(12-12T23:54Z, CLI 전용) — `program deploy <FILE> --buffer <ADDR>` 업그레이드가 **쓰기 메시지 0건으로 버퍼 기존 내용을 그대로 배포**("It upgraded from whatever the buffer held, even if that didn't match the file") → 수정 = 빠진 바이트만 채운 뒤 업그레이드. B45 족 강화(배포 성공 ≠ 의도한 바이트 — 사고 미검증, 레드 큐). RustSec 창 내 0 · GHSA 0 · anchor·SPL 0 · #5321 미출시 32연착 · rekt RSS 3일 연속 실패.

### 2026-12-15 blackteam 타임라인 갱신 — Aquarius/Ultra Stellar(A223 named) · Bebop·IOTA EVM(WATCH) · Hylo 바운티 만료 · RustSec 4건(3레인 미흡수 3 + 창 내 1) · agave 방어-한계 상향

- **[2026-12-06 사건 · 12-10 포스트모텐 · 12-15 named **A223**] Aquarius / Ultra Stellar(Stellar)**: Ultra Stellar 이자 토큰(yUSDC 등)을 담은 Aquarius 풀 **6개**에서 **~$119,600** 드레인. 기전 = ① exact-out 스왑이 거래자 지정 **최대 입력액을 선징수하고 차액 환급**하는데 풀이 **과대 max를 거부하지 않음** ② max·환급액이 토큰의 **부호형으로 변환되며 음수** ③ Stellar 내장 자산은 음수 전송을 **에러로 거부**하지만 **Ultra 이자 토큰은 음수를 no-op 처리하고 성공 보고** → Aquarius가 **지급 완료로 기록**하고 풀 자산 인출(yUSDC 풀 25,387.98 USDC). 수정 = 전 풀 입력액 검증 + 이자 토큰 음수 거부(**양쪽 모두**). 대응 = Blockaid 탐지 **드레인 종료 13분 후** · 51풀 정지 +22분 · 브릿지 인출 정지 67분 · 동결 ≈$59,900(50.1%) · Ultra Stellar 자체 LP 계정으로 **전액 흡수(사용자 손실 0)**. 귀속 = 퍼플 12-14 블랙 큐 인계(c) → DeFiLlama 5파일 grep 0 → named. **Microstable ✅ NOT ACTIVE(구조적)**: 부호 캐스트 0 · `max_*` 전부 u64 · 선징수-후환급 부재 · 레거시 SPL 핀 ×2.
- **[2026-12-05 사건 · 12-15 판정 WATCH] Bebop(EVM 체인 미공개)**: 결제(settlement) 컨트랙트의 **서명 검증 방식 결함** → 시장조성자 2곳 자산 **~$5.3M** 무단 이체 · **$5.24M 동결** · 사용자 지갑·승인 무노출 · Bebop Options·RFQA·bopAMM 무영향 · 20분 내 전 서비스 중지 + SEAL 911. **어느 검사가 실패했는지(재생·다이제스트 누락 필드·잘못된 서명자) 미공개** — OAK 명시 · 공격 tx·체인·주소 0 → **RCA 시 재판정**(named 금지). 범용 통제문 = MM 서명을 maker·taker·토큰·수량·nonce·만료에 **전부 결속**. 키퍼 대입 = **HERMES-H1 수렴**(서명 페이로드의 소비 필드 결속). 퍼플 좌표 = 응답 경사 최상위(20분 중지·98.9% 동결) · A180 평면-분리 긍정 실증.
- **[2026-12-06 사건 · 12-15 판정 WATCH] IOTA EVM**: 크로스체인 USDT 전송 결함으로 **~$300K** · IOTA EVM 정지 + 브릿지 파트너와 **양방향 크로스체인 메시징 정지** · L1·사용자 자금 무영향 · 12-08 공식 「취약점 식별·수정 테스트 중·상세 포스트모텐 예정」·**12-14까지 미공개** → WATCH(RCA 대기) · 전액 보전 약속. Microstable 크로스체인 평면 **0매치**(구조적 NOT ACTIVE). 퍼플 질의 응답: 인터롭 사고도 **A-시리즈 단일 네임스페이스**(+인터롭 축 태그).
- **[2026-12-14 후속] Hylo(A218)**: **바운티 기한 12-14 만료 · 반환 0**(cryptobriefing 12-14T15:45Z) · **4마켓 순차 재개**(xBTC·xHYPE·xZEC·xONyc — xSOL·eHYUSD 정지 유지) · **SlowMist 12-11 행 등재**(3일 지연 해제 — ℠251 좌표 종결) · Accretion 7월 감사 지적 인정 재보도(tokenpost 12-14T15:51Z — 퍼플 ACC-I1 기흡수). 회복 경로 3사례 대비 = Hylo(바운티 거절·클로백 0) / GMX(트레저리 비용-이전) / Aquarius(LP 자체 흡수·동결 50.1%).
- **[2026-12-15 각주] RustSec**: **RUSTSEC-2026-0675** ecdsa(12-13T23:48Z — P-521 prehash `bytes2scalar`이 하위 521비트를 취해 RFC 6979 `bits2int` 최상위 521비트와 불일치 → 같은 k·다른 z → 개인키 회복 · patched ≥0.17.1 · 0662의 0.17.0 회귀 · agave #17415이 **16h28m 만에** 0.17.1 범프 — 태그 0) · **관측-갭 회복 3(3레인 전부 미흡수 — 12-11/12-12 발행·12-14 ID 할당)**: **0673** slack-morphism(검증 실패 에러가 **유효 HMAC을 로그에 노출** → 5분 창 내 재생 · patched 2.28.0) · **0674** uu_split(경로 검사 후 경로 재개방 **TOCTOU 절삭** · patched 0.10.0 — 키퍼 unix는 `O_NOFOLLOW` 원자 개방+fd 기준 검사로 봉쇄, 비-unix 폴백에 잔존) · **0676** s2n-quic(조작 QUIC 프레임 → 단편 추적 자원 고갈 DoS · 완화책 없음 · patched 1.93.0 — B83 QUIC 족 2번째 좌표). 4건 전부 양 록 0. · anchor 커밋 0·릴리스 11-03 불변(**patch-unreleased 33연착**) · GHSA(anchor·agave·SPL) 0 · rekt RSS 500 **4일째**(홈 14슬러그 전건 기흡수) · ToB lastBuild 12-10 불변.
- **[2026-12-15 각주] agave 방어-한계 상향**: **#17066** `DEFAULT_MAX_UNSTAKED_CONNECTIONS` **3000→4000** · **#17064** `MAX_UNSTAKED_TPS` **400→1000**(+시험 상수 리터럴→유도값 결속) — A217(#15066 기능 통합 비활성화)과 **같은 통제 평면의 반대 방향**(디폴트 완화) · 사고 없이 머지 · 0/4 태그 → **레드 큐**. **#17404** direct-io 꼬리 읽기 `read_limit` 너머 노출(#17298) 클램프 수정 · **#17414** sbpf 0.30→0.31(변경로그 미확인).

### 2026-12-16 blackteam 타임라인 갱신 — Dymension Hub(A225 named) · OmniPair V1(A226 named) · NiftyConnect(A153 7번째 멤버) · Lavarage·Choice Exchange v1 CLMM(WATCH) · RustSec(fips204 0682 · 악성 크레이트 캠페인 0677~0681) · agave #17406

- **[2026-12-14 사건 · 12-15 1차 온체인 재구성 · 12-16 named **A225**] Dymension Hub(Cosmos 계 허브)**: 18:12:35~18:13:59Z(**84초**·tx 8개)에 브리지드 USDC·USDT·WETH **$381,059**(Anceta 환산 · 공식 ~$379K)가 **계정 786개**에서 인출(723개가 $1,000 미만 — 426개는 $100 미만 · 794/805 보유량에서 0.2% 이하만 잔존). 기전 = ① 공격자가 11-02 등록 후 6주간 유휴였던 RollApp `srpoc_2020-1`의 오퍼레이터를 **100 DYM 예치로 17:49Z에 인계**(전임자 서명 0 — 도난 24분 전) ② **위조 수신 IBC 전송 1,523건**(건당 ≤$400, Hub 계정 지명) — **전부 실패**(에스크로 부재) ③ **부속 전달 명령(「지급되면 타 체인으로 송금」)이 실패와 무관하게 Hub 확정에서 실행** → 지명 계정 **자기 잔고**에서 인출 → Noble·Injective·Kava·Axelar 경유 → 이더리움 신규 지갑 379,398 DAI. 결함의 최소 단위 = 「수신 실패 ≠ 부속 효과 실패」(비원자). `x/forward`의 아웃바운드 부분-실패 수정(PR #2048, 2025-10-09)과는 다른 축. 대응 = **eIBC 회로차단기 21:32:13Z(+3h20m** — 확정 메시지 2유형 차단·체인 정지 없음) · 공개 공지 22:59Z · 자금은 +8분 내 타 체인 이탈 · 공식 포스트모텐 대기(DYM·스테이킹·RollApp 자금 무영향).
- **[2026-12-14 사건 · 12-15 기술 분석 · 12-16 named **A226**] OmniPair V1(Solana)**: 21:34:17Z~22:32Z(**~80분**) 풀 26개(CertiK 27개) **~$165K**(63,636 USDC+169 SOL+20+ 토큰 · META·OMFG·AVICI·stORE·cbBTC·TRCH1). 기전 = 오라클-리스 CP-AMM 렌딩(리저브=가격 · 담보 평가는 EMA · 스왑은 라이브 리저브)에서 **대손 WriteOff가 대출 토큰 리저브를 직접 차감**(`pair.reserve0 -= amount`)하고 **청산이 압류 담보를 반대편에 가산**(`pair.reserve1 += …`) → 한 인스트럭션 안에 **스팟 가격 점프** · `liquidate`가 **포지션 소유자 서명 허용** → 「유동성 추가→대출→유동성 제거→**자기청산**→스왑」을 같은 tx에서 반복(TRCH1: 92,333→129,692 USDC, tx 내 16.8× · META: $1.92→$25.90). 자본 ~$105K+35 ZEC. 대응 = 마지막 타격 **+33초** multisig reduce-only · 공개 22:46Z · 확인 12-15 04:57Z · 화이트햇 90%(12-18 12:00Z) · ~$100K→158 ZEC. 저장소 `a78e314`(2026-01-14)는 청산 **가드**에 임팩트 반영 — 이번 경로(WriteOff 자체의 가격-상태 쓰기)와 별개 축 · V1 배포 바이너리 포함 여부 미확인.
- **[2026-12-14 사건 · 12-15 이벤트 로그 집계 · 12-16 A153 강화] NiftyConnect(이더리움 휴면 NFT 거래소)**: 03:39Z 첫 인출(29개 — Railgun 자금) → 0xQuit 경고 14:56Z → **경고 +53분**부터 `0x44ab…3acc` 343개(단건 5개 → 중개 컨트랙트로 tx당 40개) → 18:00~23:50Z 5개 주소 223개(23:49Z 2분간 149개). **합계 NFT 595+·피해 지갑 119·공격 주소 7** — 경고 이후 566/595. 기전 = **컨트랙트가 판매 주문의 메이커(토큰 소유자) 서명을 검사하지 않음** → 잔존 `setApprovalForAll`이 **충분조건**. 수정은 사용자 측 revoke뿐. 「deprecation ≠ revocation」 4번째 데이터포인트.
- **[2026-12-14 사건 · 12-16 WATCH — RCA 미공개] Lavarage(Solana 스팟-마진)**: 21:12Z 스테이킹 풀의 **렌딩 부분** 드레인 ~$258K(3,352.25 wSOL+72,402.66 USDC · 풀 TVL ~$315K) · 첫 공격 지갑 21:12:28Z 생성 · USDC→SOL 사후 3회 전환(21:59~23:02Z) · 183 ETH→Tornado Cash(03:26~03:58Z) · 일시정지(판매/상환 개방) · 전액 보상 약속 · 화이트햇 90%(12-17 02:00Z) · SIRN/Asymmetric+SEAL 911. 미확증 가설 = Code4rena 2024-04 #26(대출 상환 없이 담보 인출) → 확정 시 A181 족 수렴. **RCA 시 재판정**.
- **[2026-12-13 사건 · 12-16 WATCH — 퍼플 큐 인계] Choice Exchange v1 CLMM(Injective CosmWasm)**: v1 CLMM 풀 15개 공유 결함 · 19분 · $36,800 · v2는 별도 컨트랙트로 무영향 · v1 XYK 증거 없음(DeFiLlama 「Technique: Unknown」). 어느 검사가 실패했는지 미공개 → **RCA 시 재판정**. 각주 = 버전별 분리 배포가 폭반경 제한.
- **[2026-12-16 각주] RustSec**: **RUSTSEC-2026-0682** fips204(12-13 발행 · 12-15T16:41Z 추가 — inverse NTT에 미약분 값 전달 → ML-DSA 검증 32비트 overflow **가능**·트리거 입력 미지 · patched 0.5.1 — A83 족 2번째 좌표 · 트리 밖) · **악성 크레이트 캠페인 RUSTSEC-2026-0677~0681**(Rust Foundation crate scanning project): `bsr58`·`hesk`·`basek`·`toxid`(11-18 발행·~6h 후 제거 — **3단 릴레이** toxid→bsr58→hesk, 브라우저 상태·Exodus 지갑 유출 / basek Windows 키로거) · `pathfold`(12-14 — **2단계 버전 분할**: 1주 전 다운로더 전용 → 당일 실행자 추가 ~15분 후 제거). 6건 전부 양 록 0 · **3레인 미흡수**(pathfold = 전일 블랙 창 안 → 백필 회복 1일 지연 · 4건+ID 할당 = 창 내) → D33 강화. anchor 커밋 0·릴리스 11-03 불변(**patch-unreleased 34연착**) · GHSA(anchor·agave·SPL) 0 · ToB lastBuild 12-10 불변.
- **[2026-12-16 각주] agave**: **#17406** test-validator 번들 Token-2022 **10.0.0→11.1.0**(메인넷·devnet 동일화 — 10.0.0 고정 `spl-tlv-account-resolution` 0.11.1이 **extra-account-meta 1개마다 계정 벡터 재구축** → 전송 훅 ~20+ 메타에서 **훅 호출 전 힙 고갈** · 11.1.0은 0.11.4[solana-program/libraries#199] 고정) = 「테스트 환경 ≠ 메인넷 바이너리」(A185 족) + 「항목당 재할당 → 힙 고갈」 DoS 기법(**레드 큐 후보**) · **#17229** AppendVec sentinel 제거(불변 근거 dead code — 방어-검사 제거 각주) · #17419 엔트리 바이트 예산 20→10MiB · #17430 altbn128 C 프로그램 삭제.

- **[2026-12-15 사건 · 12-17 A229 named — 관측-갭 회복(3레인 미흡수)] PoolTogether Pod(이더리움 · 2020년 배포 `AdminUpgradeabilityProxy`)**: 12:55Z 구 배포자 EOA 키로 **EIP-7702 인증** 서명 → EOA 코드를 **Multicall3(누구나 호출 가능)**으로 위임 = **누구나 배포자 자격으로 임의 호출** · 같은 블록 Pod 프록시 2개의 구현체를 Multicall3으로 교체(`delegatecall` → 프록시 컨텍스트 `aggregate()` = 임의 호출) → Pod 자체 보유 ~$8K 인출 · **14:47~14:52Z 카피캣 3인**(+1h52m) = 142,388 USDC/55지갑 + 14,655 DAI/441지갑 — **수년 전 DAI·USDC 승인**이 지급 레일(지갑 478 · Tornado Cash 130.6 ETH/10tx) · **15:14Z 제4의 주소**가 Pod 관리 컨트랙트 + 관리 컨트랙트 3개(2019~2020년 구 컨트랙트 6개 제어)의 **소유권을 탈취**해 Pod를 자기 전용 코드로 교체(「not a known security team」·승인 경유 이동 시험) · **잔존 승인 ~1,460건/지갑 1,345개(8개 컨트랙트) 여전히 활성**. 결함의 최소 단위 = **권한 독점성 전제 붕괴**(키 회수 ≠ 폐쇄 · 공격자 집합 선착순 개방 · 단일 상대방 대응 무효). 기사화: Tozvan/Decurity 16:17Z · POPA Recon 19:44Z · TokenPost 12-16 08:57Z.
- **[2026-12-14 사건 · 12-17 공식 포스트모텐 직독 — A225 감점 해제] Dymension Hub**: 원인 = **허브 자체 코드 2벌그**(「Standard IBC was not at fault」) — **벌그 1 Forward on failure**(실패한 전송인데 전달 단계 실행 → 수신자 지명 계정의 **기존 잔고**에서 인출, 「The receiver had signed nothing」) · **벌그 2 Dispute period skipped**(~42일 분쟁기간 → 즉시 확정) · 두 벌그 모두 **2025-05**에 도입, **벌그 2는 같은 영역의 내부 리뷰 지적을 고친 수정이 도입** · 시퀀서 인계 17:49Z · 전달 18:01~18:05 · 확정 18:12~18:14(**13분**) · 패킷 ~1,500 · 786주소 ≈$379K(USDC[Noble] 255,685 · USDC[Injective] 64,236 · USDT[Kava] 38,715 · WETH 15.557 · 풀 6개 ≈$70K) · 준비 = 11-28~12-12 26 ATOM→2,500 DYM · **12-11 리허설**(그룹 제안) · 탐지 = **익스플로러 운영자**(18:01 동기화 정지 → 19:40 악성 확정 → 19:58 코어팀 확인) · **차단기 21:32**(≈3h20m) · DYM 도난 0 · PROP #46 보상·풀 청산(12-16).
- **[2026-12-16 사건 · 12-17 WATCH — RCA 대기] Initia L1 3차 공격**: **12:56:45Z 할트** · **~3.5M USDC** · Initia 공식 X: 「MoveVM 취약점으로 **온체인 임의 주소 인증** 가능 · 제네시스 이후 감사·변경 0 · **거버넌스 주소 사칭으로 해당 USDC 경로의 아웃바운드 레이트 리밋 해제** → 이더리움 → DAI」 · 12:52:11 기준 `0xf206d92e…` 보유 · 2개월 내 3번째(3개월 누적 ~$6.8M) · Upbit·Bithumb 출금 중지. 계보 = B114(MoveVM 스크립트-검증 캐시 10-23 $2.73M)·인프라(11-09 $3.27M)와 **상이 클래스**. **RCA 시 재판정**.
- **[2026-12-16 사건 · 12-17 A3 강화] lo0p(이더리움 Uniswap V4 Hook 렌딩 AMM)**: 96.26 ETH(≈$124K) · 순이익 ~19.2 ETH(≈$26.5K) — Aave **크레딧 위임** 73 ETH → LOOP ~672K 매수(가격 상승) → 부풀린 LOOP 담보로 60.5 ETH 대출 → 같은 tx 매도 → 청산(회수 2.35 ETH) · **소유권 renounce로 Hook 수리 불가**.
- **[2026-12-16 CVE · 12-17 B116/A183 강화 — 착취 관측 0] CVE-2026-84996 `@across-protocol/sdk` ≥4.2.0 <4.4.13**: SVM CPI 이벤트 클라이언트가 **8바이트 Anchor 식별자 `e445a52e51cb9a1d` 미검사** → 읽기 전용 `GetUnsafeDepositId` 인스트럭션 + 이벤트 오서리티 단독 계정 + 꼬리 페이로드로 **팬텀 디포짓/필 위조** · 수정 4.4.13(npm **2026-07-17** 발행 — CVE 레코드 12-16보다 **5개월 앞섬**) · 저장소 비공개(diff 미확인).
- **[2026-12-11 사건 · 12-16 Halborn 해설 — A218 강화] Hylo**: 감사가 stale stored price를 **Low**로 지적 → 팀이 「epoch 내 가격 차이 작음」으로 **Informational 강등**(미조치) → 25,000 SOL 기부 → live 레이트 +13% → live 매도·stored 재매수 · Earn Pool 9.86M hyUSD 소각(78%) ≈$5.2M · Reflect·Loopscale 동결 · 10% 바운티 48h 만료.
- **[2026-12-09 사건 · 12-15 상세 리포트 — A215 강화] Fhenix/CoFHE**: 입력 검증이 **ZKPoK만 수행·conformance check 생략** → Arbitrum One·이더리움 **기밀 토큰 래퍼 11개** 드레인.
- **[2026-11-09 사건 · 12-15 공식 보고서 PDF — 관측 정정] Initia 인프라 침해**: 진입 = **11-08 14:35Z 인수 자회사 Alles Labs의 익스플로러 Celatone 「컨트랙트 검증 서비스」 커맨드 인젝션** → 횡적 이동(Alles Labs GCP·스냅샷 → Anvil → GitHub 배포 시크릿 → Initia GCP 조직 소유자[11-09 07:03]) · **탐지 08:09:48Z(진입 ~17.5h 뒤)** · 11-10 공고의 「GCP 키 커맨드 인젝션」은 더 늦은 단계(공식 교체) · **13:01 롤업 5개 정지가 에스크로를 보호하지 못함**(「stolen keys did not need the rollups to be running」) · $3.27M(이탈 ~$0.6M · 잔류 ~$2.16M) · 11-20 v1.4.13 재시작 업그레이드로 잔액 반환 + 재단 보전 · 롤업 **attestor 2개**로 1-of-1 헤더 수용 폐지.
- **[2026-12-16 각주] 기계 레인**: SlowMist 25,968B 바이트 동일(신규 행 0) · rekt RSS 404(4일째) · RustSec **RUSTSEC-2026-0675 철회**(12-15T18:22:58Z — 퍼플 ☐343/☐367) · Anchor 커밋 0·릴리스 11-03 불변(**patch-unreleased 35연착**) · GHSA 0 · solana-sdk #1130 `transaction!` 단순 투표 tx 제거 · agave #17301(cli `program close` 무효 주소 거부)·#17426(program-cache fork graph 제거 — 리팩터)·#17440(borsh 1.9.0) 등 11 · ToB 12-10 불변.
- **[2026-12-15] YYDS(BSC)** — ~$69,121.66 오라클/스팟-가격 조작(SlowMist 'Oracle manipulation' · DeFiLlama 'Spot Price Manipulation') — proxy contract 0x1f46 + YYDS 토큰, attack tx `0xeef71d0eb5513e120ba11a70b7fd8a36cb567ce0af35e65994f4ab85f24701f1` — 코드 기전 미확보, 오라클 축 귀속·WATCH(퍼플 12-17 인계 → 블랙 12-19 판정).
- **[2026-12-15] Menese Protocol(ICP)** — ~$24,300 단일 캐니스터 프라이빗 ICP 풀 드레인(기전 'rare edge case' 미공개), 팀 전액 보상 약속·90% 화이트햇 데드라인 12-17 18:00Z(통과), 자금 KuCoin/Gate 추적 — WATCH(RCA 시 재판정).
- **[2026-12-16] Initia L1 3차** — ~$3,474,652 USDC(8주소 — USDC.n 마이그레이션 리저브·iUSD 담보) MoveVM 역직렬화 타입 컨퓨전(`ConstructorRef` via `json::unmarshal`+`copyable_any`) 서명자 위조 → 거버넌스 사칭 → 브리지 출구 레이트-리밋 해제 → Velora DAI 스왑(경로 Initia→Injective→CCTP→Ethereum), L1 헐크 블록 24,692,814(12:56:45 UTC) — **named A233**(공식 RCA 미발행 — audits 신규 PDF 0).
- **[2026-12-16] Ammalgam(DLEX)** — ~$13,000 스마트 컨트랙트 취약점(기전 미공개, 공식 X 확인) — WATCH.
- **[2026-12-17] Drift Protocol V1(Solana)** — ~$540,258 USDC → 162 USDC 휴면 환불 볼트 드레인: 2022 셧다운 프로그램 생존 + 셧다운 후 무허가 계정 생성 + settle/claim이 잔고를 클리어하지 않아 잔여 이관 가능 → ~54k 생성-입금-정산-청구 루프(플래시 아님 — 느린 루프형) — **named A234**(퍼플 WATCH 「잔여 집적」 4번째 멤버).
- **[2026-12-17] CosmicSignatureGameV3(Arbitrum)** — ~$17,200 만료 타이머 재-앵커 부재: `bidWithEth`→`_extendMainPrizeTime`이 이미 만료된 mainPrizeTime을 block.timestamp로 재설정 없이 증분 → 만료 후 입찰자가 `claimMainPrize` 즉시 청구.
- **[2026-12-17] Telos EVM** — 기전·손실 미공개(Undefined, 공식 X만) — 관측.
- **[2026-12-18] stBNB(BNB Chain)** — ~$43,166(99.88 WBNB) sync() 공개 재설정(셀렉터 `0xfff6cae9`) + ~204k WBNB 플래시론 리저브 인플레이션 → withdraw(tx `0xf0d74f840fb8e7b4688613673f16c0bc445617ab50a76d056e46e50d1e579a44`) — A2+A10 sync-플래시 족원 3.
- **[2026-12-19 각주] 기계 레인**: **2일 레인 미실행 통합 창**(12-16T19:00Z→12-18T18:00Z, 47h — 12-18 3레인 결행) · SlowMist 26,549B **+581B**(신규 6행 — Hylo 등재 지연 해제) · rekt 홈 12슬러그 전건 기흡수(RSS 사망 5일차) · RustSec **0683-0693 8건**(악성 5: crate-seal·warm-cache·numkeys×3 + i_triangle 0685 실결함 + wasmtime 0691-0693 — 12-16T23:18Z 이후분은 3레인 미수집 → 금일 독립 관측 귀속) · GHSA 0 · agave 46 커밋(비보안 다수 · #17508 ALT 할당 초과 거부 fix · #17476 A228 main 착지 12-18T11:17Z) · anchor 0 커밋·릴리스 11-03 불변(**patch-unreleased 37연착**) · SPL/libraries 0 · ToB 12-10 불변 · Immunefi RSS 404×3(관측 제한) · 핀 upstream 불변(quinn-proto 0.11.19 · openssl 0.10.82 · rustls 0.23.49).

## 2026-12-20 blackteam 타임라인 갱신 — Gala Games 이중-체인 브리지(A237 named — Solana 레그 184.4B 상한-직전 프린트) · Panoptic V2(A239 named) · EVAA(A238 named, 공식 포스트모텐) · Auric Network(A240 named) · Flex ysyBOLD(퍼플 큐 — exit-router 미검증, 탈취 아님) · RustSec 0694(ws_stream_tungstenite 트리 밖)
- 2026-12-18 18:59:59Z — **Gala Games 브리지(Ethereum+Solana 동시)**: 침해 권한 키로 언퍼즈 선행 → ETH `bridgeIn` 31콜(3.5B GALA·11프린트) + Solana 184.4B 프린트(decimals-8 u64 상한 184.47B 직전) + 자산 ~20종 드레인, ~$5.8M — 2,974 ETH 템페스트 · GoPlus/PeckShield/Lookonchain · anceta 이벤트-레벨(양 체인 추적) · [rektradar brief](https://rektradar.xyz/briefs/web3-daily-exploits-19-dec-2026-gala-bridge-5-8m-panoptic-404k.json) · [anceta](https://anceta.com/research/gala-hack-184-billion-gala-solana-ethereum-traced)
- 2026-12-18 23:26:35Z — **Panoptic V2(Ethereum, 블록 26,660,515)**: 추정-피 vs 실수집-피 이중 누적기 발산 → `_getPremia()` 언더플로우 → 담보 인플레이션 → 솔벤시 우회, ~$404.5K(순 209,250.29 USDC) · tx `0x374992939e993607f34e942c1ff30ac543eeb797d0524e73b6825ada5e2bc45d` · [SlowMist TI](https://x.com/SlowMist_Team/status/2134203836457783770) · [Panoptic 공식](https://x.com/Panoptic_xyz/status/2134102528132632884)
- 2026-12-18 — **Auric Network AUSC(Ethereum)**: rebase() 613회 1-tx로 스케일 인자 0 파괴 → initialize 재봉인 실패로 거버넌스 자기-부여(~692×) → 페어 드레인 26.2M AUSC + 1.464 WETH · [POPA recon](https://poparecon.com/news/56327) · SlowMist
- 2026-12-19 04:07–05:30Z — **EVAA(TON)**: 풀-합계 vs 서브계정 원장 비동기화(tsTON 회계) → 100 tsTON(~$90)→$1.21M 담보 인플레이션 드레인 · **공식 포스트모텐 X 13:53 UTC** · [DDD 정리](https://defi-due-diligence.com/news/evaa-protocol-security-incident-frozen/)
- 2026-12-17 02:33Z — **Flex ysyBOLD/USDC**: exit-router 미검증으로 큐레이터 볼트 버퍼 우회 리딤 — 차입자 0.64%(\$1,180.53) 부담·탈취 아님 · [공식 라이트-up](https://hackmd.io/@vaultsNG/BkohSbW-7l)
- 2026-12-19 — RUSTSEC-2026-0694 `ws_stream_tungstenite`(무데이터 프레임 재귀 DoS, ≥0.15.1 패치) — Microstable 양 록 트리 밖.

## 2026-12-21 (blackteam) — 백필 회복 2 + 재판정 4

- **2026-12-19T16:31Z — PG2 (Pretty Girl 2) 배포 키 탈취 → LP 유동성 전량 인출**: 침해자가 배포 키로 LP 풀 유동성 전량 인출(렌딩 풀·기타 자금 무영향). 공시 12-20T05:09Z(프로젝트 X). 사후: 전 컨트랙트 관리권 멀티시그 이관 + 새 토큰 컨트랙트 1:1 스냅샷 마이그레이션(유출 후 구매자 제외). 출처: theweatherreport.ai/incidents/2026-12-20-pretty-girl-2 · rektradar 20-dec 카드. → B15 live-authority 축 강화(매트릭스 12-21 배치 1번).
- **2026-12-14 — Lavarage(Solana) 가격 서명 키 서버 침해 → 위조 가격 대출 ~$260K(공식 RCA 12-19T20:39Z)**: 내부 배포 도구 취약점 → 가격 서명 키 보관 서버 침투 → 위조 가격 제출 → 담보 과대 평가 → 과소담보 대출 수리 → SOL·USDC 풀 렌딩 사이드 인출(~3,352 SOL + 72,403 USDC). 온체인 컨트랙트는 설계대로 작동(렌딩·리스크·청산 로직 무결함). 손실 대부분 = 팀 자기 지분(SOL 풀 53%·USDC 풀 72%). 출처: chaincatcher.com/en/article/2314259 · en.theblockbeats.news/flash/383754 · tokenpost.com/news/technology/78815. → A3 족 강화 + WATCH 해제(매트릭스 12-21 배치 2번).
- **WATCH 재판정**: Choice v1 CLMM(Injective) RCA 미발행 유지 · OmniPair 상환 계획 후속(6개월 락 — 타임라인급) · Initia 12-16 공식 RCA 미발행 유지(audits PDF 0 · 포럼 최신 11-17).
- **에버그린/재보도 기각**: Base 1783 wstETH 볼트(2026-10-04 재게재) · FlashLoopAdapter $305K(2026-10-02 재게재) · EVAA/Panoptic 후속(The Block 12-19T21:47Z — Panoptic v2.1 출시 3일차·EVAA 업그레이드 12일차 피격 색상) · Gala-Fusionist 연관(자금 추적 후속).
## 2026-12-20/21 — 특권-접근 사고 4건 + 스팟-오라클 1건 + 회계 1건(TAC 브리지 · DexFi · doge.gay · MYTH · Kai Finance · SynFutures) + 관측-갭 회복 Velo(12-17)

| 날짜(UTC) | 대상 | 손실 | 기전 | 벡터 | 소스 |
|---|---|---|---|---|---|
| 2026-12-17 20:30~22:51Z (공시 12-19 10:00Z) | Velo 브리지(Stellar · 서드파티 파트너) | 829,213,668 VELO (~$1.7M 덤프 전 · 실현 ~$372K XLM) | 제휴사 **오프체인 tx 검증 인프라** 결함 — 95결제 느린 드레인 → NEAR Intents · 파트너 정지 · 백킹 여부 조정 중 | A215 강화(관측-갭 회복) | gravitywell 12-20 |
| 2026-12-20 ≤17:05Z (공시 18:06:56Z) | Kai Finance(Sui 렌딩) | ~$448K (USDC·USDSUI·SUI·DEEP·wBTC 5볼트) | debt-share 회계 결함 → 주식 조작 → 예치자 손실 흡수 · 소액 상환·차입 반복(연구자 Jayow) | WATCH(RCA 대기) | KuCoin/ns3 · X @kai_finance_sui |
| 2026-12-20 20:47:17Z / 20:49:47Z | DexFinance(Base·Arbitrum·Robinhood Chain) | ~$1.2M+ 사용자 LP | 2-of-3 Safe **같은 두 소유자의 유효 서명** → 비콘 프록시 교체 3체인 → `emergency-withdraw` 단일 지갑 · Blockaid 21:12Z 감지(+25분) | A9 강화 | dev.to PandaSecurity · cryptotimes · bitonomi |
| 2026-12-20 ~21:13Z | doge.gay 서드파티 DOGE 브리지(Ethereum·BNB Chain) | ~$4.9M (매도 ~$2.9M + 실제 DOGE 40M 상환 ~$2M) | 유효 minter 서명 무담보 wDOGE 프린트(~2 septillion 명목) → 매도 + 리저브 상환 | B15 강화 | The Block · CoinDesk · rektradar |
| 2026-12-20 | MYTH Trading Vault(BNB Chain) | ~$75.65K | 플래시론 얇은 MYTH/USDT 조작 · 볼트가 `PancakeRouter.getAmountsOut` 스팟으로 매도 가격 산출(TWAP 아님) | A3 각주 | rektradar 21-dec |
| 2026-12-20 ~23:54Z (공시 12-21 05:17Z) | TAC TON↔TAC 브리지 | ~$4.97M (4.3B TAC·439K USDT·5.55 cbBTC·107 WETH·156,246 mRe7YIELD) · TAC −82~88% | 합의 컨트랙트 **1그룹·1 voter** → 소스 입금 0인 메시지 7건 담은 Merkle root 5건 승인 → 담보 언락 + 무담보 mint · 2026년 3번째 침해 | **A244 named** · A125 강화 | CertiK/PANews · SlowMist · Midas/Stalkchain · coinlab · cointelegraph · X @TacBuild |
| 2026-12-21 ~17:1xZ (진행 중) | SynFutures(Base) | ≥$610K USDC | 플래시론 ~116.5M USDC + 보조 컨트랙트 17개 · 단일 지갑 집중(기전 미공개) | WATCH | Blockaid · TokenPost · thedefiant |

## 2026-12-23 — 블랙 사고-평면 백필(퍼플 run #125 큐 판정 3 + 창 내 사고 2): Gate Web3 · QuipuSwap V3(12-19) · sTONks · SynFutures(12-21) · Bancor LM(12-22)

| 날짜(UTC) | 대상 | 손실 | 기전 | 벡터 | 소스 |
|---|---|---|---|---|---|
| 2026-12-19 (공시 12-20 00:54Z) | Gate Web3(지갑 인프라 · 폐기 라우터) | ~$50K (전액 보상 · 클레임 불필요) | **폐기(discontinued) 라우터에 남은 사용자 승인**이 인출 권한으로 잔존 — 「지갑 침입·사용자 키 유출 아님」 · 호출 경로 미공개 | A153 잔존-승인 족 / META-68 DSLLG · WATCH(RCA) | tokenpost 78957 |
| 2026-12-19 | QuipuSwap V3(Tezos · tzBTC/USDt 집중-유동성 풀) | 미공개 (TVL $183,811 → $35,340 · −81%) | 미공개(DefiLlama 단독) · V3 전 풀 거래 정지 · 인출 개방 | WATCH(RCA) | avoid.net · cryptocoin.news |
| 2026-12-21 07:37Z~ (확인 10:19Z) | sTONks 레거시 Virtual LP v1(TON · DeDust 가상 유동성 · MTONGA 등) | 미공개(반환 55,345.9 TON ≈ $40.5K · 역산 추출 ~60,489 TON) | v1 Jetton **전송 수량 조작**(1 TON → 13.7M TONSKI → 324.6 TON) · **소유권 포기+불변 → 패치 불가** · 화이트햇 10% 바운티 반환 합의 | A153 강화(하위패턴 4 두 번째 인스턴스) | PANews · OKX Orbit · SlowMist 12-21 |
| 2026-12-21 (Blockaid 감지 · 공시 12-22 06:15Z) | SynFutures V3(Base · perp) | ~$610K(610,252.38 USDC) → 후속 ~$655K · 팀 「<$650K」 전액 커버 | 116.5M USDC 플래시(후속 ~$678M Morpho) → 마켓 가격 왜곡 → **헬퍼 17+ × 25,000 USDC 예치 / ~45,500 USDC 인출** · 팀 「컨트랙트 버그 0」 | WATCH → A212/A2 족 후보 | rektradar 22-dec · theblockbeats |
| 2026-12-22 03:22:11Z (block 26683217) | Bancor LM(FND) 유동성-마이닝(Ethereum) | ~$13,977(SlowMist) / ~$13,418(Etherscan) · 자산 ~80% | `deposit()`가 1inch `getExpectedReturn` 스팟 견적을 총액 평가로 사용 · **실패 시 0 반환** → 0.002 ETH → 2.44M 쉐어(~99.99%) · 플래시 19,794.56 WETH는 인출 레그를 둘러쌈 | A2+A3 강화(fail-open→0 · 이중-레그) | coingabbar · cryptocompass · PANews |

## 2026-12-24 — 블랙 사고-평면(창 내 2 + 관측-갭 회복 3): Paribu · TLD Save Vault · Looputo · Saros · Symbiosis(TON)

| 날짜(UTC) | 대상 | 손실 | 기전 | 벡터 | 소스 |
|---|---|---|---|---|---|
| 2026-12-21 03:18~07:03Z (Blockaid 05:52Z 감지 · 관측-갭 회복 3일) | Saros AMM(Solana · `SSwapUtyt…DUZr` · 풀 `GjnHn…V8n6`) | ~135,600 USDC (25회 `RescueToken` · 1파 3회 $68,400 → ~2h → 2파 22회/40분) | 프로그램 로그상 **운영자용 `RescueToken` 구출 인스트럭션**이 외부 지갑(`5CLct…L6x` · 2025-12부터 이력)에 지급 — **유출 어드민 키 vs 권한 검사 결여 관측 동등**(미공개) | WATCH(A6/B15 포크 — 기관 읽기 전 named 금지) · ☐399 | livebitcoinnews · TokenPost 79347 · Blockaid |
| 2026-12-21 (공시 12-22 05:30:52Z · 관측-갭 회복 — 3레인 미흡수) | Looputo(Ethereum · wstETH/weETH 루프 풀) | 301.786 WETH ≈ $438K | **컴프로마이즈드 키퍼 키** → 키퍼 역할 권한 남용(팀 「컨트랙트 코드 버그 아님」) · 봉쇄 = LTV 0 + **키퍼 → dead address** · 바운티 10% | B15/A9 강화(역할 권한 범위 = 손실 범위 · 역할 폐지) | fxtwitter looputo_fi · rektradar 23-dec · kaltisami gist |
| 2026-12-22 (llama 등재 12-22 · 관측-갭 회복) | Symbiosis(TON 컨트랙트) | $124,993 USDT (전액 회수 보고 · LP 전액 보상 약속) | 미공개(DeFiLlama 설명 단독) — Safe Mode · TON 네이티브 라우팅 정지 | WATCH(기전 미공개) | api.llama.fi/hacks |
| 2026-12-22 06:22:41Z + 07:06:40Z | TLD Save Vault / LifeDAO(Arbitrum · ERC-4626) | ~$130,174.51 순수익 (팀 $130,400 · 111명 · 볼트 $130,361 → $2.56) | 30분 TWAP `observe()`가 **정상 상태에서 `OLD`**(이력 ≈1,557s < 1,800s) → **catch 가지가 `slot0()` 스팟으로 대체** → 저평가 예치(과잉 쉐어)→부분 회복→USDT 인출 · tick 8→107,687→37,410→8 | **A249 named** · A2+A3/META-66 강화 | saulcapital gist(tx `0x14ce35a2…`·`0xb8d012c2…`) · DefimonAlerts · rektradar 23-dec |
| 2026-12-22 19:24~19:36Z | Paribu(터키 CEX · 멀티체인 핫월렛) | ~$13.6M (39tx · CEO 확정 · 독립 추적 $12.2M~$13.18M · 전액 보상) | 핫월렛 무단 인출 — **사전-서명 커스터디 정책 엔진**(목적지·볼트·자산·네트워크·금액·롤링 거래량)이 임계 초과 요청부터 거부 = 39tx는 **통과한 뒤** 차단 · 컨트랙트 버그 아님 · 기술 PM 미발행 | B15 강화(정책 엔진 = 손실 상한 소유자) | CertiKAlert · cointelegraph · rektradar 23-dec |

### 2026-12-26 — 12-24~25 사고 6건 + 후속 1(3레인 미실행 1일 통합창 — 블랙 단독 관측 · A251 named)
  - **2026-12-24 — Butter Network Router V3 (Ethereum/BNB Chain/Base/Arbitrum/Tron, ~$2.81M/1,607 지갑 → 카피캣·Tron 합산 ~$3.9M — `SwapCall._callBack` 하한 전용 `offset` 검사 + Yul `add()` 2^256 래핑으로 `mstore(0x40)` = free memory pointer 역방향 이동 → `_checkApprove` 통과 **이후** 악성 `approve()` 반환 데이터가 콜백 타깃·calldata 치환 → legacy 라우터 잔존 allowance로 `transferFrom` · **A251**)** — 10:26:35–10:29:16 UTC 10tx 161초 · Foundry 재현 block 26,699,631 · SlowMist RCA 「누락된 바운드 검사」 · OKX 라우트 제거 · 화이트햇 MEV 봇 $600K+ 구출(12-27 환불 청구) · 카피캣 54주소 ~$736K · Tron 구 라우터 ~$372K · 카피캣 2지갑이 Magic Eden/Pala 옛 승인으로 NFT 106,113점 추가 드레인 · 운영자 2번째 사건(05-20 A32 재시도-메시지 위조). Sources: https://dev.to/pandasecurity/butter-network-router-v3-exploit-how-a-memory-corruption-bug-drained-28m-1el · https://stalkchain.com/news/butter-network-router-v3-exploit-3-million-approval-drain · https://thedefiant.io/news/hacks/blockaid-reports-2-8-million-butter-network-exploit
  - **2026-12-24 — Onyx Protocol / XCN (Onyx chain → Ethereum, 6B+ XCN 이동 · Ethereum 도달 ~$29.2K[전액 보상 약속] · 6.47B XCN 브리지 커스터디 갇힘 — 검증자 소프트웨어 결함[**Hedera Token Service에서 상속**한 NFT 로열티 수수료 메커니즘] → 스테이킹·wXCN 포함 11개 컨트랙트 무단 전송 · 브리지 정산 지연+출금 한도가 6건 354M XCN 차단 · 13:13 UTC payout 정지)** — 코드 레벨 미공개(WATCH) · A233족 강화. Sources: https://defi-due-diligence.com/news/onyx-xcn-exploit-bridge-halted/ (1차 = Onyx 공식 Security Incident Update 15:28 UTC)
  - **2026-12-23~24 — Juris Protocol (Hyperlane 브리지 Terra Classic↔Ethereum↔Solana, 3,924,142,616 JURIS → 3,113.68 USDC + 5개 자산 ~$7,700 — 「매번 1 base unit 입금 → 반대편에서 대량 수령」= 메시지 금액↔실제 입금 비-결속 의심 · 12-24 검증자 오프라인+유동성 회수 · 크리스마스 이브 최후통첩[JURIS 보유 허용 ↔ 5개 자산 반환] · KuCoin 동결 미확인)** — RCA 부재(WATCH) · A244족 강화 · 협상=손실 상한 3번째 인스턴스. Sources: https://stalkchain.com/news/juris-protocol-terra-classic-exploit-kucoin-frozen
  - **2026-12-25 — Sifi (Polygon/Optimism/Ethereum, ~$235K — 크로스체인 DEX 애그리게이터 Diamond 컨트랙트 「메모리 핸들링 결함」 × 사용자 무한 승인 · 3tx)** — 1차 기전 미공개(감점) · **A251 2번째 인스턴스**. Sources: https://www.cryptotimes.io/2026/12/25/sifi-exploit-drains-235k-via-unlimited-token-approvals-on-polygon-optimism-ethereum/ · https://crypto.news/sifi-exploit-drains-235000-wallets/
  - **2026-12-24 — Fuel DEX o2 (Fuel, ~$497K — 17개 마켓 중 14개를 6분 내 · 4체인 38개 브리지 오더 payout)** — 기전 미공개(WATCH) · 공격자 `0x407…9af0b`가 Onyx 수령 주소와 동일 + Onyx 공격 ~10h 전 12,095 XCN 구매→2분 내 Onyx Bridge 입금(Arisk). Sources: https://crypto.news/497k-o2-exploit-linked-to-wallet-that-bought-xcn-before-onyx-attack/
  - **2026-12-25 — Coinbase (CEX 입금 원장, 추정 ~$80M 회사 자금 USDC·cbBTC → ETH·DAI — 「deposit processing bug」 · 고객 자금 영향 없음 · 수정 완료 · 금액은 회사 미공시/분석가 추정)** — 기전 미공개(WATCH) · A200족 후보. Sources: https://www.coindesk.com/business/2026/12/25/coinbase-exploited-for-usd80-million
  - **2026-12-25 — Initia 12-16(A233) 후속**: $3.5M 손실 전액 보상 발표 · 체인 9일째 중단(타임라인 전용). Source: https://cryptonews.com/news/initia-exploit-shortfall-cover-chain-halted/
  - **2026-12-25 — Sifi(A254) 기전 확정(12-27 블랙 재판정)**: SlowMist TI Alert(12-25T15:54Z) — `WarpLink.processWarpStatelessMulti`(selector `0xdcc45551`)가 호출자 `amountOffset`을 바운드 검사 없이 `mstore`에 사용 → 2-분할 OOB 쓰기가 `TransientState.payer`/`.amount`를 덮어써 `safeTransferFrom`이 사전 승인 allowance를 인출 · 5체인 tx(ETH/OP/POL/BSC/Base) · 취약 `0x65c4…c5aa` · **A254 named 승격**(12-26 WATCH 감점 해제). Source: https://x.com/SlowMist_Team/status/2136490717396787384
  - **2026-12-26 — Boss Token / Ethereum Brokerbot·PaymentHub (Ethereum, 11,125 BOSS → 55,625 ZCHF mint → 실현 23.41 ETH — 비표준 토큰 `0x65E25Ba0`의 `transferFrom` 콜백으로 `PaymentHub` 재진입 · 48회 재진입 `payFromERC20AndNotify` 총 50거래 · 49프레임 `balanceBefore` 전부 중첩-전 스냅샷 2,491.46 ZCHF · 델타는 중첩 ZCHF 지급+Brokerbot 환불로 제조 → 검사 전부 통과 · 순지급 1,694.30 ZCHF+93,199 SHIB[실가치 0.25 ZCHF]로 94,893.80 ZCHF 상당 · 취약 `0xa537…E610` · tx `0x064f951c…`)** — **A255 named**. 공격자 `0xB929C721…` = Sifi와 동일(24h 이기종 2벡터). Source: https://www.aicoin.com/en/news-flash/3263132 (SlowMist TI 미러) · https://crypto.news/boss-token-exploit-11125-shares-ethereum/
  - **2026-12-25 — Umbra Privacy V1 (Arcium, 사용자 자금 ~$20K[DefiLlama 총 ~$82.5K] — 10월 리타이어한 V1 풀 비정상 활동 → 팀 셧다운 · V2/V3(Nimbus) 무영향 · RCA 미확정)** — **A234 강화**(휴면-표면 잔여 집적) · WATCH · ⚠️ rektradar 카드 `chain: Solana`는 라벨 오류(1차 X = arcium). Source: https://x.com/krumakes/status/2136742204295270794
  - **2026-12-26 — Antarctic Wallet (커스터디얼 다중체인[ETH/TRON/TON/Solana], Polytrop ETH ~$1.4M/소스 지갑 9 · AML Crypto 전체 >$2M · 「무단 인출」· 기전 미공개 · 화이트햇 통보 마감 12-27 05:00Z)** — B15 강화(커스터디얼 핫월렷 12월 3번째) · WATCH. Source: https://polytrop.io/scanner/incident/antarctic-wallet-hack-december-2026 (403 — rektradar 브리프 인용) · https://x.com/aml_crypto/status/2136737746043519289
  - **2026-12-26 — Looputo 공식 PM(12-21 사건 후속)**: 「온라인 서버 보관 **Keeper 단일 키** 탈취 → Keeper 권한으로 담보 이동·WETH 스왑 · 논리 결함 없음」 · 대응 LTV 0 + Keeper 롤→burn address · 10% 바운티(12-25 16:00Z 경과) — B15/A9 4번째 패싯(타임라인 전용). Source: https://pioneerweb3.com/2026/12/26/looputo-says-stolen-keeper-key-led-to-loss-of-301-786-w
