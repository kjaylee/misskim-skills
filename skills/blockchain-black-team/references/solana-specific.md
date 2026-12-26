# Solana-Specific Attack Patterns

## Account Model Vulnerabilities

### Missing Owner Check
Solana accounts have an `owner` field (the program that controls them). If a program reads data from an account without verifying the owner, an attacker can pass a fake account owned by their own program with crafted data.

```rust
// VULNERABLE
let data = account.try_borrow_data()?;
let amount = u64::from_le_bytes(data[0..8]);

// SAFE (Anchor handles this via Account<> type)
#[account(owner = expected_program)]
pub data_account: Account<'info, MyData>,
```

### Function Authorization ≠ Asset Ownership / Target Authority
Solana programs often verify that a caller is *a* valid signer or keeper, but still fail to prove that the **specific position, vault, ATA, or CPI target being touched belongs to that authority**. This is the Solana form of the broader A4 lesson from Gondi, YieldCore, and ZetaChain: being allowed to enter a helper path does **not** automatically mean being allowed to operate on this asset or emit this privileged side effect.

```rust
// VULNERABLE: keeper role is checked, but target position ownership is never rebound
pub fn liquidate_position(ctx: Context<LiquidatePosition>, position_id: u64) -> Result<()> {
    require!(ctx.accounts.keeper.is_signer, ErrorCode::Unauthorized);
    // MISSING: require_keys_eq!(ctx.accounts.position.owner, ctx.accounts.user.key());
    // MISSING: verify the vault / ATA / CPI target belongs to the expected authority
    Ok(())
}

// SAFE: caller authority AND asset/target authority are both bound explicitly
pub fn liquidate_position(ctx: Context<LiquidatePosition>, position_id: u64) -> Result<()> {
    require!(ctx.accounts.keeper.is_signer, ErrorCode::Unauthorized);
    require_keys_eq!(ctx.accounts.position.owner, ctx.accounts.user.key(), ErrorCode::WrongOwner);
    require_keys_eq!(ctx.accounts.vault.authority, ctx.accounts.protocol_state.key(), ErrorCode::WrongOwner);
    Ok(())
}
```

- **Solana review checklist**:
  1. signer/keeper/admin 검증과 **대상 자산 소유권 검증** 이 분리돼 있는지 본다.
  2. ATA, vault PDA, position account, escrow account 각각이 **예상 owner / authority / seeds** 와 다시 결박되는지 본다.
  3. helper instruction이 CPI 또는 privileged event를 내보낼 때, **"내부 flow에서만 호출될 것"** 이라는 가정을 access control로 착각하지 않는지 본다.
  4. user-provided account가 privileged CPI target, transfer destination, write authority로 승격되지 않는지 본다.

### Missing Discriminator Check
Anchor uses an 8-byte discriminator (SHA256 hash of account type name) to prevent account type confusion. Raw Solana programs or non-Anchor accounts may lack this.

### Writable Account Not Required
If an instruction modifies an account but doesn't require `mut`, the runtime won't persist changes — but the instruction may still execute logic based on stale reads.

## CPI (Cross-Program Invocation) Patterns

### Unchecked CPI Target
```rust
// VULNERABLE: attacker can substitute any program
invoke(&instruction, &[account1, account2])?;

// SAFE: verify program ID
require!(token_program.key() == spl_token::ID);
```

### Signer Privilege Escalation
CPI can propagate signer status. If a PDA signs via `invoke_signed`, ensure seeds are not predictable or reusable by attacker.

### Arbitrary CPI with User-Provided Program
Never allow users to specify which program to CPI into for sensitive operations.

## PDA (Program Derived Address) Patterns

### Seed Grinding
PDA derivation uses `find_program_address` which searches for a valid bump. If seeds are predictable, attacker may find collisions.

### Missing Bump Verification
```rust
// VULNERABLE: attacker can provide wrong bump
pub fn init(ctx: Context<Init>, bump: u8) -> Result<()> {
    // uses attacker-provided bump

// SAFE: use canonical bump
#[account(seeds = [b"vault", user.key().as_ref()], bump)]
pub vault: Account<'info, Vault>,
```

### Cross-Seed Collision
If two different account types use overlapping seed patterns, they may derive to the same PDA.

```rust
// Type A: seeds = ["data", user_pubkey]
// Type B: seeds = ["data", user_pubkey]  ← COLLISION
// Fix: seeds = ["data_a", user_pubkey] / ["data_b", user_pubkey]
```

## Token Program Patterns

### SPL Token vs Token-2022
- SPL Token (classic): No transfer hooks, predictable behavior
- Token-2022: Transfer hooks enable callbacks during transfers → reentrancy surface
- Always verify which token program is being used

### Mint Authority Check
```rust
// Ensure only protocol can mint
require!(mint.mint_authority == Some(protocol_pda));
```

### LP Mint Identity Must Be Bound to Pool State
Raydium's deprecated AMM V3 incident (2026-06-10) showed that Solana pool logic can fail even when the attacker supplies a perfectly valid SPL mint account. The missing check was not “is this a mint?” but **“is this the exact LP mint that belongs to this pool?”**.

```rust
// VULNERABLE: accepts any mint-shaped account as the pool share mint
pub lp_mint: Account<'info, Mint>,
// MISSING: require_keys_eq!(lp_mint.key(), pool_state.lp_mint, ErrorCode::InvalidLpMint);

// SAFE: pool state and LP/share mint identity are rebound explicitly
require_keys_eq!(ctx.accounts.lp_mint.key(), ctx.accounts.pool_state.lp_mint, ErrorCode::InvalidLpMint);
```

- **Solana review checklist**:
  1. pool/vault withdraw or redeem path가 `Mint` owner/discriminator만 확인하고 끝나지 않는지 본다.
  2. LP/share mint가 반드시 **pool state / vault config / PDA** 와 동일한 identity로 다시 결박되는지 본다.
  3. deprecated pool/program path에서도 동일한 mint-binding 검증이 유지되는지 본다.
  4. proportion check가 `lp_mint` 신뢰에 기대면, 그 신뢰가 exact-address binding까지 닫혀 있는지 확인한다.

**Sources**:
- https://hacked.slowmist.io/en/
- https://x.com/0xINFRA/status/2064738005697384476

### Close Authority Drain
When closing a token account, remaining tokens + lamports go to destination. Verify destination is correct.

## Rent & Lamport Accounting

### Rent-Exempt Minimum
Accounts below rent-exempt minimum get garbage collected. Attacker can drain lamports to just below threshold.

### Account Close Lamport Drain
```rust
// When closing: all lamports go to `close` destination
#[account(mut, close = receiver)]
pub account_to_close: Account<'info, MyData>,
// Ensure `receiver` is the intended recipient
```

## Timing & Ordering

### Slot-Based vs Real-Time
Solana uses slots (~400ms) not wall-clock time. `Clock::get()?.unix_timestamp` is approximate and can be manipulated by validators within bounds.

### Transaction Ordering
Validators can reorder transactions within a block. MEV is possible on Solana via Jito and similar infrastructure.

## Oracle Composition & Unit Safety

### Ratio Feed Misuse (Unit Normalization Bug)
When protocols compose feeds (e.g., token/base ratio + base/USD), missing one leg can convert a ratio into a false USD price.

```rust
// VULNERABLE: ratio treated as final USD price
let cbeth_eth = ratio_feed.price;
let usd_price = cbeth_eth; // missing ETH/USD multiplier

// SAFE: explicit composition + sanity guard
let eth_usd = base_usd_feed.price;
let usd_price = cbeth_eth
    .checked_mul(eth_usd)
    .ok_or(ErrorCode::MathOverflow)?
    / SCALE;
require!(usd_price >= MIN_PRICE && usd_price <= MAX_PRICE, ErrorCode::InvalidPrice);
```

### Timelock Recovery Gap
If oracle config changes require long governance delay, attacker can exploit the gap before rollback.

Mitigation:
- Emergency oracle pause path (separate authority with strict scope)
- Fast rollback for feed misconfiguration
- Deployment-time invariant checks (unit tests + on-chain sanity range)

### Upstream Oracle Verifier Trust Boundary
Bonzo Lend's July 11, 2026 incident on Hedera showed a different oracle failure mode: the consumer protocol did not misread the price itself. The upstream oracle verifier accepted a **zero / identity BLS signature context** and wrote a forged price on-chain, so the consumer later read a value that looked canonical but had never been semantically authenticated correctly.

**Solana-specific risk**:
- Teams often treat `PriceUpdateV2 exists on-chain` as if it automatically means `the whole upstream authentication story held`.
- Even when Pyth/Switchboard-style infrastructure does the heavy verification, the consumer still must bind **owner, discriminator, verification level, write authority, feed identity, freshness, confidence, and sanity drift** at the last trust boundary it controls.
- If a future Solana oracle adapter, bridge-fed price lane, or verifier CPI path ever accepts identity/sentinel values, wrong program ownership, downgraded verification level, or mismatched feed identity, the protocol can recreate the Bonzo class while "reading the oracle exactly as designed."
- The highest-probability bypass after teams harden the canonical Pyth path is the **exception lane**: `manual oracle mode`, external fallback writers, or recovery scripts that accept a price because it is merely cross-source-consistent. That silently downgrades **semantically authenticated oracle truth** into **close-enough off-chain quote truth**.

```rust
// VULNERABLE: assumes any oracle-shaped on-chain account is semantically authenticated truth
let price = read_external_price_update(&ctx.accounts.oracle_account)?;
// MISSING: owner / discriminator / verification level / write authority / feed_id / staleness / drift checks

// SAFE: re-bind the oracle truth boundary at the consumer edge
require_keys_eq!(ctx.accounts.oracle_account.owner, PYTH_RECEIVER_PROGRAM, ErrorCode::BadOwner);
require!(verification_level == Full, ErrorCode::WeakVerification);
require!(write_authority == TRUSTED_WRITE_AUTHORITY || write_authority == oracle_account.key(), ErrorCode::BadAuthority);
require!(feed_id == EXPECTED_FEED_ID, ErrorCode::WrongFeed);
require!(publish_age <= MAX_AGE, ErrorCode::StaleOracle);
require!(confidence_bps <= MAX_CONFIDENCE_BPS, ErrorCode::WideConfidence);
require!(spot_vs_twap_deviation_bps <= MAX_DEVIATION_BPS, ErrorCode::BadOracleDrift);
```

**Mitigation**:
1. Treat the consumer's oracle-read path as the last authorization boundary, not mere plumbing.
2. Reject zero/identity/sentinel-like authority results before interpreting them as successful verification outcomes.
3. Pin exact feed identity and trusted write authority, not just "a valid oracle account".
4. Add spot-vs-TWAP / cross-source sanity guards so an upstream verifier bug cannot instantly become borrowable collateral truth.
5. Make `manual oracle` / `fallback oracle` paths inherit the same parity checklist as the canonical path where possible: explicit activation reason, bounded lifetime, slot monotonicity, TWAP-drift cap, rollback condition, and proof of which weaker trust assumptions are being accepted.

**Sources**:
- https://bonzo.finance/blog/bonzo-lend-incident-report-oracle-provider-exploit
- https://cryptobriefing.com/bonzo-lend-9m-oracle-exploit-hedera/

## New 2026 Patterns (Anchor/SPL/Jito Surface)

### Anchor IDL External-Account Overtrust
Anchor patched IDL generation to exclude externally owned account types from internal account definitions (`idl: Exclude external accounts`, 2026-02-22).

**Risk pattern**:
- Client/wallet tooling treats generated IDL as a trust source.
- External accounts appear “first-party safe” in automation or signing UX.
- Integrator skips owner/program checks because metadata looked authoritative.

**Mitigation**:
- Keep runtime owner checks in on-chain code as source of truth.
- In off-chain clients, validate `account.owner` and expected program IDs before signing.
- Treat IDL/schema as descriptive, never as an authorization boundary.


### Anchor IDL Program-ID Drift (PMP Refactor Surface)
Anchor `Refactor IDL PMP commands` (2026-02-27) introduced `--allow-localnet` and optional `--program-id` for IDL init/upgrade flows.

**Risk pattern**:
- CI/ops scripts that previously depended on implicit workspace/program resolution can now execute IDL writes against the wrong cluster/program when flags are omitted or environment variables drift.
- If a privileged deploy key runs the command with a wrong `program-id`, the wrong IDL metadata account may be initialized/upgraded.
- Off-chain clients that auto-consume IDL metadata can then trust a mismatched schema, creating a metadata-confusion foothold (D31 bypass variant).

**Mitigation**:
1. In production, pin both cluster and `program-id` explicitly in scripts (never rely on defaults)
2. Block `--allow-localnet` in release pipelines
3. Preflight check: fetch on-chain program metadata and assert expected authority + program id before `idl upgrade`
4. Postflight check: compare deployed IDL hash against expected artifact hash

**Sources**:
- https://github.com/solana-foundation/anchor/commit/21e67c99471134fe565c5dc6f3e23d7ee481a66a
- https://github.com/solana-foundation/anchor/commits/master.atom

### Slot-Flow Quota Capture (Redemption Griefing)
Protocols with global per-slot caps can be DoSed by one actor who consumes most of the quota early each slot.

**Attack shape**:
1. Attacker prepares redeemable balance.
2. Sends burst redeems at slot boundary.
3. Honest user redeems revert with slot-limit errors despite healthy collateral.

**Mitigation**:
- Per-actor fair-share limits (or stake-weighted quotas).
- Priority lanes for small/organic redeems.
- Burst scoring + grief penalties.

### Redeem Path Validation Bypass (Stake Nova Pattern)
Stake Nova (2026-02-27, Solana) was drained (~$2.39M) after an unchecked validation path in `RedeemNovaSol()` was combined with flash-loan liquidity.

**Solana-specific risk**:
- Redeem code may appear safe under normal flow but fail when atomic liquidity is amplified in one slot.
- If redeem output/account constraints are incomplete, attacker can drain vaults before invariant checks catch up.

**Mitigation**:
- Enforce strict `min_out` and account-binding checks at instruction boundary.
- Apply per-TX + per-slot redeem caps even for keeper-assisted flows.
- Require invariant assertions before and after transfer CPI (`supply`, `vault balances`, `user position`).

**Source**: https://hacked.slowmist.io/

### Typosquat Waves Targeting Solana Rust Tooling
Recent RustSec advisories (`rpc-check`, `tracing-check`) show short-lived malicious crates aimed at credential theft in a specific ecosystem.

**Mitigation**:
- Cargo.lock hash attestation in CI/runtime.
- Registry-source allowlist (crates.io only unless explicitly approved).
- Two-person review for dependency additions/renames near common crate names.

### Transitive Payload Relay (tracings → tracing_checks, 2026-02-26)
New RustSec advisories (`RUSTSEC-2026-0027`, `RUSTSEC-2026-0028`) show a second-stage pattern: the top-level crate looks lightweight while malware is hidden in a transitive dependency.

**Solana/Anchor impact pattern**:
- Keeper teams often add telemetry crates (`tracing*`) during incident response.
- Direct dependency review can miss transitive payload crates that execute build/runtime hooks.
- Cargo.lock attestation protects against *unexpected* lock changes, but if a malicious dependency is deliberately merged and attested, runtime checks will still pass.

**Mitigation upgrade**:
- CI must diff full transitive graph (`cargo tree --locked`) for every dependency change.
- Quarantine newly published crates (<7 days) unless emergency security override is approved.
- Add crate-name distance checks (e.g., `tracing` vs `tracings`) before merge.
- Require two-person security sign-off specifically on Cargo.lock hash updates.

**Sources**:
- https://rustsec.org/advisories/RUSTSEC-2026-0027.html
- https://rustsec.org/advisories/RUSTSEC-2026-0028.html

### Solana SDK Supply Chain Takeover (NPM Trusted Tooling)
GHSA-8f57-hh49-gmqf (2026-03-26) reported malicious behavior in `@solana-ipfs/sdk` (`>=0` vulnerable, first patched version: none): any computer using it should be considered fully compromised; all local secrets should rotate from a clean machine. This is a high-risk **off-protocol**, yet protocol-relevant risk because Solana JS tooling and infra scripts are part of the signing/operations trust boundary.

**Solana-specific risk**:
- A single compromised SDK in local/off-chain tooling can leak KMS/env credentials, RPC private keys, wallet seed material, or keeper operator tokens before a tx reaches chain.
- Impact is often non-deterministic: uninstalling package rarely fully restores trust because prior process execution may have dropped persistent payloads.
- Even if protocol code is clean, operational compromise can authorize privileged keeper actions, oracle feed tampering, or signing abuse.

**Mitigation**:
- Freeze/add to denylist any dependency with advisory `ghsa_id` from GitHub Advisory DB unless explicit exception signed by security owner.
- Keep tooling dependency allowlist with 2-person change gate + 7-day quarantine for newly published versions.
- Use separate ephemeral CI/runner host for any Solana JS tooling that touches signing material; rotate and attest credentials after package alerts.
- Add CI policy that blocks dependency install if `npm` package has security advisory severity ≥ HIGH and no patched version unless exception.

**Source**: https://api.github.com/advisories/GHSA-8f57-hh49-gmqf

### ZK Verifier Key Binding Drift (FOOMCASH Pattern)
FOOMCASH (2026-02-26, ~$2.26M) was exploited after verification-key configuration drift enabled forged/invalid zkSNARK proof acceptance.

**Solana-specific risk**:
- Programs integrating zk verifiers (Groth16/Plonk wrappers or proof-verification CPI) may trust mutable verifier account/config without strict hash binding.
- If verifier key, circuit ID, or public-input schema changes without hard invariants, proof checks can pass for the wrong statement.

**Pattern to detect in codebase**:
```rust
// RISKY: verifier account accepted from mutable config with weak governance
let verifier = load_verifier_account(ctx.accounts.verifier_config)?;
require!(verify_proof(proof, public_inputs, verifier), ErrorCode::InvalidProof);

// SAFER: pin expected verifier key hash / circuit id and assert on every call
require!(verifier.key_hash == EXPECTED_VK_HASH, ErrorCode::VerifierMismatch);
require!(public_inputs.version == EXPECTED_CIRCUIT_VERSION, ErrorCode::CircuitVersionMismatch);
```

**Mitigation**:
1. Immutable verifier-key hash (or two-step timelocked update with quorum)
2. Circuit ID + public-input schema version checks (domain separation)
3. Upgrade pipeline canary proofs (expected-pass + expected-fail)
4. Emergency pause if verifier-integrity check fails

**Sources**:
- https://hacked.slowmist.io/
- https://www.cryptotimes.io/2026/02/26/foomcash-loses-2-26m-in-copycat-zksnark-exploit/

### Proof Domain ≠ Settlement Domain (Aztec Connect Pattern)
Aztec Connect (2026-06-14, ~$2.19M + residual follow-on drain) showed that a Solana-adjacent proof integration can fail even when the proof system itself remains cryptographically honest. The danger is **scope mismatch**: the verifier accepts a wider batch/effect domain than the executor actually settles.

**Solana-specific risk**:
- Solana programs that adopt zk rollup exits, proof-verification CPI, compressed-state settlement, or merkle/attestation batch processors can accidentally let `verified rows` diverge from `credited/withdrawable rows`.
- If a `count`, `active_rows`, `processed_prefix`, or sparse-row flag lives outside the proven statement, a valid proof may still authorize phantom credit.

**Pattern to detect in codebase**:
```rust
// RISKY: proof covers batch_rows, but settlement only executes caller-supplied processed_rows
require!(verify_proof(&proof, &batch_rows), ErrorCode::InvalidProof);
for row in batch_rows.iter().take(processed_rows as usize) {
    settle_row(row)?;
}

// SAFER: processed/effective row set is part of the proven statement and every
// credited row must be fully settled or the batch aborts.
require!(verify_proof(&proof, &statement_with_processed_rows), ErrorCode::InvalidProof);
require_eq!(statement_with_processed_rows.processed_rows, batch_rows.len());
for row in batch_rows.iter() {
    settle_row(row)?;
}
```

**Mitigation**:
1. Make `processed_rows == proven_rows == credited_rows == withdrawable_rows` an explicit invariant.
2. Bind batch cardinality / sparse-row semantics inside the proof statement, not as unchecked executor input.
3. Add adversarial regression: **valid proof + mismatched executed subset must fail**.
4. Unused/filler rows in fixed-size proof chunks must be forced to zero-effect semantics.

**Sources**:
- https://aztec-labs.com/blog/aztec-connect-incident.html

## Hot Key & Stake Authority Patterns (2026 Addition)

### Social-Engineering-to-Stake-Authority-Hijack
Step Finance (2026-01-31, $27.3M): Executive device phished → stake delegation authority transferred to attacker wallet → 261,854 SOL unstaked in 90 minutes. Audited contracts, bug bounties, and security reviews were irrelevant.

**Solana-specific risk**: Stake delegation model separates `StakeAuthority` and `WithdrawAuthority`. Both can be re-assigned unilaterally by the current controller via a single signed instruction. No program code involved. Indistinguishable from legitimate on-chain operations.

**Keeper relevance**: Keeper hot keys on operator's machine have the same exposure. If keeper host is compromised:
- Attacker signs privileged keeper instructions (oracle updates, rebalance)
- Steals treasury-authority keypair → drains treasury
- If MANUAL_ORACLE_MODE path is accessible via keeper key, attacker gains price manipulation surface

**Pattern to detect in codebase**:
```rust
// Check: is the keeper keypair also the stake withdrawal authority?
// If yes → compromise of keeper host = loss of staked collateral
// SAFE: separate keypairs for keeper ops vs treasury/stake authority
```

**Defense**:
1. Hardware keys for any keypair controlling SOL stake or treasury withdrawal
2. Stake accounts split into small sub-accounts (cap loss per account)
3. `StakeAuthorize` changes require M-of-N signatures (multisig delegate)
4. Keeper keypair scope-limited: can only submit to program, cannot re-assign authority
5. EDR on all operator machines; phishing simulation training

## Solana-Specific Defense Checklist

1. ☐ All accounts have owner checks (Anchor `Account<>` type)
2. ☐ All PDAs use canonical bump (`bump` in Anchor constraints)
3. ☐ No seed collisions between different account types
4. ☐ CPI targets verified (`Program<'info, Token>`)
5. ☐ Signer checks on all privileged operations
6. ☐ Token program ID pinned (not user-provided)
7. ☐ Mint/freeze authority verified
8. ☐ Account close destinations verified
9. ☐ Checked arithmetic (no unchecked in release builds)
10. ☐ Oracle staleness + confidence + status validated
11. ☐ No sensitive data in logs or error messages
12. ☐ Upgrade authority secured (multisig or frozen)
13. ☐ Oracle feed composition enforces unit normalization + price sanity range
14. ☐ Keeper keypair is NOT the stake/treasury withdrawal authority (principle of least privilege)
15. ☐ Stake accounts split into sub-accounts (no single monolithic stake)
16. ☐ Dependency audit: `bytes`, `libcrux-psq`, `libcrux-ecdh` pinned to patched versions in Cargo.lock
17. ☐ Audit scope exclusions tracked as open backlog items (never ship with known-excluded vectors)
18. ☐ Transitive dependency review enforced (`cargo tree --locked`) + newly published crate quarantine window for keeper builds
19. ☐ ZK verifier integrations pin verification-key hash/circuit version and enforce canary-proof checks on upgrades
20. ☐ Any proof-backed batch settlement or attestation executor proves **effect-set equality** (`processed == proven == credited == withdrawable`) and rejects valid-proof / partial-settlement mismatch cases

## Third-Party Staking Provider Authority Risk (Cross-Customer Blast Radius)

### Provider-API-to-Multi-Platform Authority Hijack (SwissBorg/Kiln, Sep 2025)
Staking providers (Kiln, Figment, Blockdaemon etc.) that hold `StakeAuthority`+`WithdrawAuthority` on behalf of multiple DeFi clients create a **cross-customer blast radius**. Compromise of the provider's central API → all clients' stake accounts simultaneously exposed.

**Solana on-chain mechanics**: `StakeAuthorize` instruction requires only current-authority signature. No program code. Indistinguishable from legitimate ops on-chain.

**Attack timeline**: Authority transfer (instant) → stake deactivation → 1 epoch cooldown (~2–2.5 days) → withdrawal.

**Microstable-specific risk**: LOW for core protocol (no third-party staking custodian). ELEVATED if LST collateral is added whose backing depends on a centralized provider API.

**Red-team application**:
- When evaluating new LST collateral: enumerate whose API holds stake/withdraw authority for that LST's backing validators.
- If a third-party custodian holds multi-customer authority: model a cascade attack on that custodian to assess collateral safety.

**Mitigation**:
1. Require LST collateral integration docs to detail staking authority model.
2. Prefer LSTs backed by validator networks using distributed or hardware-secured authority.
3. Apply additional haircut to LST collateral with known-centralized custodian authority.
4. Track known providers and their authority architecture in a curated registry.

**Sources**: SwissBorg/Kiln (Sep 2025, $41.5M); infstones.com (Feb 2026)

### 2026-11-18 — 신뢰 SaaS 스크립트 평면 제2 인스턴스(OPTIMJACK) + Rust 트리 unmaintained 위생

**OPTIMJACK/Optimizely (2026-11-17, 178~186 조직)**: 웹 실험 SaaS 가입 플로우 결함 → 타 고객 사이트에 악성 JS → 방문자 지갑 주소 치환·결제카드 스키밍(Ledger 포함 — 크립토 페이로드 직결). D26 관측-벤더 스크립트 평면 제2 인스턴스. Polymarket/DebugBear(10-29) = 벤더 계정 침해 축, Optimizely = **SaaS 플랫폼 자체 가입/테넌트 결함 축** — 도메인·DNS·원본이 무결하므로 도메인 신뢰 기반 방어(CSP 화이트리스트·도메인 허용 SRI)가 무력화됨. Solana 프론트엔드/대시보드 함의: 지갑 연결 UI가 있는 모든 페이지에서 '실험/분석 스크립트'는 주소 치환의 직접 운반체(아래 ☐236).

**RustSec unmaintained 배치(11-17)**: solana/Cargo.lock 트리 내 humantime 2.3.0·chrono 0.4.43 — RUSTSEC-2026-0542/0543(수정버전 부재, INFO급 — 감시 목록 항목). zip 4·hickory-proto/net 3(DNSSEC 검증 우회)·libz-sys HIGH·actix-http 3.21.x 전량 트리 밖(양 록 0매치). agave는 libz-sys HIGH 대응 1.1.31→1.1.33 범프(창 내 #16952) — Microstable 무영향.

### Microstable risk
- **D26/OPTIMJACK**: docs/index.html 외부 script src 0 — ✅ DEFENDED. ☐236 게이트: 프론트엔드 SaaS 스크립트 도입 시 인벤토리·SRI·CSP·지갑 페이지 금지 계약 선행.
- **unmaintained 2크레이트**: LOW-LATENT — 즉시 위험 아님, 다음 의존성 접촉 시 교체 검토.

### Sources
- https://blog.reporturi.com/worlds-largest-brands-infected-with-malware-via-optimizely
- https://www.helpnetsecurity.com/2026/11/17/optimizely-vulnerability-malicious-javascript
- https://bitquery.io/investigations/optimizely-hack

## Solana-Specific Defense Checklist Update
20. ☐ LST collateral staking authority model audited (no single-custodian blast radius)
21. ☐ crates.io ecosystem namespace provenance check before adding new DeFi SDK dependencies (CI + manual review)

## Anchor Post-CPI Stale Account Cache (A42)

### Mechanism
Anchor `Account<'info, T>` deserializes PDA data once at instruction entry. If a subsequent CPI modifies that PDA on-chain (e.g., via Token-2022 transfer hook), the in-memory Rust struct remains stale. Reads from the struct post-CPI yield pre-CPI values.

```rust
// VULNERABLE: no reload after CPI that may modify vault
let price = ctx.accounts.vault.price;           // cached at entry
token_2022::transfer_checked(cpi_ctx, amount)?; // hook may write vault.price
let minted = collateral * price / SCALE;        // uses stale pre-hook price!

// SAFE: reload after CPI
token_2022::transfer_checked(cpi_ctx, amount)?;
ctx.accounts.vault.reload()?;                   // re-fetch from on-chain bytes
let price = ctx.accounts.vault.price;
```

**Trigger condition**: Any CPI (transfer, callback, hook) that writes to an account that the outer program also reads.

**Microstable risk**: LOW currently (SPL Token classic — no hooks). HIGH if any collateral migrates to Token-2022 with transfer hooks.

**Source**: https://blog.asymmetric.re/invocation-security-navigating-vulnerabilities-in-solana-cpis/

## ACE Fairness / Keeper Oracle-Freshness Ordering (B40)

### Mechanism
Solana's Alpenglow/ACE execution model reduces priority-fee-based ordering advantage. Keeper oracle-update TXs no longer predictably precede user mint/redeem TXs under congestion. Protocols that rely on keeper ordering guarantees face increased staleness windows.

**Microstable defense**: `MINT_ORACLE_STALENESS_MAX = 20 slots` is the guard. Under ACE congestion, keeper cycle may exceed 20 slots → OracleDegraded → liveness degradation (not value extraction).

**Mitigation**: Redundant keeper on second node; pre-benchmark keeper latency under ACE congestion scenarios.

**Source**: Blockdaemon Solana 2026 Technical Roadmap (2026-02-19)

## Commit/Reveal Threshold Segmentation Bypass (A43)

### Mechanism
Protocols with `if turnover >= threshold { require_commit_reveal() }` can be bypassed by splitting one large operation into multiple sub-threshold calls. Cumulative effect equals the large operation; commit/reveal delay is never triggered.

```rust
// Per-call check only (BYPASSABLE via segmentation):
if turnover >= LARGE_THRESHOLD { verify_commit_reveal()?; }

// Fix: add cumulative epoch tracking
if turnover >= LARGE_THRESHOLD
    || epoch_drift + turnover >= LARGE_THRESHOLD {
    verify_commit_reveal()?;
}
```

**Microstable specifics**: WEIGHT_STEP_LIMIT=2%, LARGE_THRESHOLD=4%, BATCH_WINDOW_SLOTS=32. 5 calls × 32 slots = 160 slots to zero any collateral weight.

**Requires**: 2-of-3 keeper compromise. Eliminates commit/reveal MEV-protection once keepers are compromised.

## Solana-Specific Defense Checklist Update
22. ☐ Post-CPI `.reload()` called on any PDA that a CPI hook may have modified (mandatory for Token-2022 integration)
23. ☐ ACE/Alpenglow ordering impact assessed for keeper oracle-freshness model; redundant keeper runner in place
24. ☐ Commit/reveal threshold checks include cumulative epoch drift (not per-call only)

### Utility-Impersonating Env-Stealer Crate (A44, RUSTSEC-2026-0030)
Fresh-named malicious crate (not a typosquat) added as a direct dependency that silently exfiltrates `.env` files via HTTP POST at build or init time. Distinct from Typosquat Waves and Transitive Payload Relay (D33).

**Microstable keeper specific attack path**:
1. Keeper's `Cargo.toml` gains a new crate added via social engineering or compromised PR.
2. `cargo build` runs on MiniPC (`/home/spritz/microstable-keeper/`); crate reads `.env` at same path.
3. `DEFAULT_KEEPER_ENV_PATH = "/home/spritz/microstable-keeper/.env"` — signing key exfiltrated.
4. Attacker issues malicious oracle/rebalance/circuit-breaker transactions with the leaked keypair.

**Defense (Solana keeper specific)**:
- Strict crate allowlist in `cargo deny` (`[bans]` section); reject any unlisted crate.
- `cargo audit --deny` in CI + `cargo deny check bans` pre-build gate.
- Run `cargo build` in a sandboxed environment with NO access to the production `.env` path (Docker/nsjail with `/home/spritz/microstable-keeper/.env` not bind-mounted).
- Move signing key out of `.env` into a hardware signer or remote KMS; no plaintext key at build path.
- Enforce mandatory >7-day quarantine window before any new crate is permitted in the production build.

**Sources**:
- RUSTSEC-2026-0030: https://rustsec.org/advisories/RUSTSEC-2026-0030.html

### Campaign-Clone Env-Stealer Rotation (A45, RustSec 0031/0032)
After `time_calibrator` takedown, near-clone crates (`time_calibrators`, `dnp3times`) appeared within hours with the same `.env` exfiltration objective and fake `timeapi.io`-style endpoint theme.

**Solana keeper-specific risk**:
- Incident response often adds/changes utility crates quickly under uptime pressure.
- Name-level denylisting (`block time_calibrator`) is too narrow; next clone passes unless policy is campaign-wide.
- Cargo.lock attestation remains green if the malicious clone is intentionally merged and hash is re-attested.

**Mitigation upgrade**:
1. Security quarantine: reject newly published crates (<7 days) for keeper builds unless emergency waiver + dual review.
2. Campaign-level deny rule: when one malicious crate is confirmed, block semantic siblings (`time*`, `slot*`, `rpc*`) until manual clearance.
3. CI static scan for outbound HTTP/file-read in `build.rs` and global initializers of new crates.
4. Maintainer trust gate: require minimum maintainer age/history for newly added dependencies.

**Sources**:
- https://rustsec.org/advisories/RUSTSEC-2026-0031.html
- https://rustsec.org/advisories/RUSTSEC-2026-0032.html

### Solana Leader-Isolation / Stopping Liveness Attack (B47)
New comparative research (`arXiv:2603.02661`) identifies Solana as vulnerable to leader-isolation and stopping attacks under adversarial communication conditions.

**Solana-specific risk to protocol operators**:
- Deterministic leader schedule enables targeted pre-slot disruption of expected leaders.
- Even with honest keepers/oracles, slot progression/finality lag can push protocol freshness gates into repeated fail-closed mode.
- Availability degradation can cascade into rebalance delay, watchdog churn, and user-facing mint/redeem rejection spikes.

**Mitigation**:
1. Add leader-isolation chaos drills to ops runbook (targeted packet loss around known leader windows).
2. Track chain-liveness SLOs (`finalized slot lag`, `slot production continuity`) separately from RPC endpoint health checks.
3. Define explicit degraded-mode behavior (safe pause + operator escalation) when liveness SLO breaches persist.
4. Keep geographically/network-diverse keeper runners to reduce correlated path disruption.

**Source**: https://arxiv.org/abs/2603.02661

## Solana-Specific Defense Checklist Update
25. ☐ Dependency policy handles campaign-level clone waves (semantic sibling block + new-crate quarantine)
26. ☐ Leader-isolation/stopping chaos tests executed and linked to oracle freshness SLO alarms

### RPC Proxy HTTP Request Smuggling (D35, RUSTSEC-2026-0033)
Cloudflare `pingora-core` <0.8.0 allows HTTP request smuggling via premature Upgrade handling. CVSS 9.3 CRITICAL.

**Solana keeper-specific risk**:
- Microstable keeper does NOT directly depend on pingora-core (confirmed via Cargo.lock scan).
- However, if any RPC endpoint, oracle feed relay, or internal API used by the keeper is fronted by a Cloudflare/Pingora proxy (as documented in TOOLS.md: GCP VM 34.19.69.41 + Cloudflare), an unpatched proxy instance exposes internal services to request smuggling that bypasses WAF and IP allowlist controls.
- JSON-RPC over HTTPS has no valid use case for the `Upgrade` header — any Upgrade-bearing request to an RPC proxy should be considered anomalous and rejected.

**Mitigation**:
1. Patch all `pingora-core` deployments to >=0.8.0 (CVE-2026-2833).
2. Configure proxy/WAF to strip `Upgrade` and `Connection` headers for all RPC-bound routes.
3. Verify Cloudflare CDN edge is on patched Pingora for all keeper/oracle traffic paths.
4. Add chain-infra monitoring rule: alert on `Upgrade` headers observed in RPC request logs.
5. Migrate critical keeper↔RPC connections to HTTP/2 where possible.

**Defense Checklist Item**:
27. ☐ All proxy layers in RPC/oracle traffic path use pingora-core ≥0.8.0 or HTTP/2 (CVE-2026-2833 defense)

**Source**: https://rustsec.org/advisories/RUSTSEC-2026-0033 | https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-2833

### ZK Trusted Setup Misconfiguration Future Watch (A49)
Microstable is currently Solana-native with no ZK components. However, if ZK proof integration is ever planned (private transactions, ZK oracle attestation, ZK governance proofs):

**Solana-specific ZK risks**:
- Solana's `zk-token` (SPL Token Confidential Transfers) uses BulletProofs, not Groth16 — different trusted setup model, but same class of ceremony verification requirement.
- Any custom Groth16 verifier implemented as a Solana program (on-chain verification) must have its verifying key cross-checked against the ceremony transcript.
- Program-level verifying key storage (as PDA data or hardcoded constants) can be inspected on-chain — publish and verify before deployment.

**Defense Checklist Item**:
28. ☐ If any ZK proof verifier is introduced: third-party ceremony verification (gamma2 ≠ delta2, correct circuit hash, Powers of Tau transcript) completed BEFORE deployment

**Source**: https://rekt.news/the-unfinished-proof | https://blog.zksecurity.xyz/posts/groth16-setup-exploit/

## Token-2022 Hook Security Patterns (2026 Addition)

### A51. ExtraAccountMetaList Account Injection (Transfer Hook Context Confusion)
**Signal**: Zealynx Security Blog "Solana Smart Contract Audit Guide 2026" (2026-03)

Token-2022 transfer hooks receive additional accounts via `ExtraAccountMetaList`. If the hook program doesn't validate that these accounts match expected PDA seeds, an attacker can inject a malicious account (e.g., spoofed whitelist) to bypass transfer logic.

**Code pattern to find**:
```rust
// VULNERABLE: ExtraAccountMetaList account accepted without seed verification
fn execute_hook(ctx: Context<HookCtx>) -> Result<()> {
    require!(ctx.accounts.whitelist.allowed, ErrorCode::Blocked);  // attacker-supplied → always true
}

// SAFE: derive and verify PDA address before trusting account data
fn execute_hook(ctx: Context<HookCtx>) -> Result<()> {
    let (expected, _) = Pubkey::find_program_address(
        &[b"whitelist", ctx.accounts.mint.key().as_ref()],
        ctx.program_id,
    );
    require_keys_eq!(ctx.accounts.whitelist.key(), expected, ErrorCode::InvalidAccount);
    require!(ctx.accounts.whitelist.allowed, ErrorCode::Blocked);
}
```

**Microstable risk**: LOW (SPL Token classic, no hooks). HIGH if Token-2022 migration.

**Secondary: Confidential Transfer Auditor Key**: If `auditor_elgamal_pubkey` ≠ `[0u8; 32]`, auditor can decrypt all confidential balances — compliance backdoor. Explicitly disable unless required.

**Mitigation**:
1. Anchor `seeds` + `bump` constraints on ALL hook context accounts (no exceptions)
2. Explicitly set `auditor_elgamal_pubkey = None` in Confidential Transfer config
3. Include hook account seed validation in Token-2022 audit checklist

### A52. Transfer Hook Infinite Recursion Griefing (Asset Freeze DoS)
**Signal**: Zealynx Security Blog "Solana Smart Contract Audit Guide 2026" (2026-03)

If a transfer hook triggers a CPI that transfers the *same mint*, the runtime invokes the hook again — recursive chain. Runtime halts with compute budget exceeded → every transfer of that mint reverts → asset freeze DoS.

**Microstable risk**: LOW currently. HIGH risk if Token-2022 mints are used.

**Attack surface**: Protocols that accept user-supplied Token-2022 collateral with user-controlled hooks.

**Mitigation**:
1. **Acyclicity invariant**: hook must never initiate a transfer of the same mint (prove mathematically, not just code-review)
2. Freeze hook upgrade authority post-deployment
3. Reject collateral mints with mutable hook authority or unverified hook acyclicity

## Firedancer Finality Patterns (2026 Addition)

### B50. Skip-Vote Structural Finality Lag
**Signal**: Zealynx Security Blog "Solana Smart Contract Audit Guide 2026" (2026-03); Solana SIMD-0370

Under Firedancer dynamic block sizing, validators running Agave or older hardware may skip voting on oversized blocks → structural finality delay. During the lag window, transactions may appear "on-chain" but not finalized — creating a micro-reorg risk window for finality-dependent operations.

**Distinct from B40**: B40 is about TX ordering (ACE fairness). B50 is about finality *timing* from heterogeneous validator hardware.
**Distinct from B47**: B47 requires an adversary targeting leaders. B50 is structural (no adversary needed).

**Microstable-specific risk**:
- Slot-based staleness guards (`STALE_ORACLE_PENALTY_PER_SLOT`, `Clock::get()?.slot`) are NOT directly affected (slots advance continuously)
- `Confirmed` commitment (keeper default) has a skip-vote micro-reorg window
- If bridge/large-withdrawal instructions using `Finalized` are added, they face unexpected latency

**Pattern to detect**:
```rust
// RISKY: hard-coded 400ms finality assumption
let deadline = current_slot + 1;  // assumes 400ms = finalized → no longer holds under Firedancer

// SAFER: use slot range with skip-vote buffer
let deadline = current_slot + 3;  // +2–3 slot buffer for heterogeneous validator lag
// AND: require Finalized commitment for irrevocable operations
```

**Mitigation**:
1. Use `Finalized` commitment for all irrevocable/large-value keeper operations
2. Add +2–3 slot slack to any deadline calculation assuming 400ms finality
3. Monitor `confirmed → finalized` slot delta in keeper telemetry; alert if > 3 slots

## Solana-Specific Defense Checklist Update
29. ☐ Token-2022 hooks: all ExtraAccountMetaList accounts verified via seed derivation (not caller-supplied)
30. ☐ Token-2022 hooks: acyclicity proven (no same-mint CPI transfer within hook); hook upgrade authority frozen
31. ☐ Firedancer skip-vote buffer: irrevocable operations use `Finalized` commitment; deadline calculations include +2–3 slot slack

---

## Firedancer Write-Lock LDoS — Single Global PDA Starvation (B64, 2026-03-16)

**Signal**: DreamWork Security (dev.to, 2026-03-13). New attack class specific to Firedancer era throughput.

**Pattern**: Protocols with a single monolithic global state PDA required for all writes are vulnerable to targeted write-lock flooding. An attacker submits high-priority-fee minimal-compute TXs write-locking the PDA. Firedancer's higher block density means more competing lock TXs per slot. Legitimate operations (oracle updates, liquidations) are starved.

```rust
// VULNERABLE ARCHITECTURE: single PDA for all writes
pub protocol_state: Account<'info, ProtocolState>,  // appears in every instruction context

// ATTACK: 10,000 TXs/slot each requesting write lock on protocol_state
// → oracle update keeper TX queued behind attacker flood
// → staleness accumulates → circuit breaker or hard halt
```

**Solana-specific checklist additions**:
32. ☐ Identify all global-state PDAs required as `writable` in critical paths (oracle update, liquidation)
33. ☐ For each global-state PDA: assess write-lock LDoS cost/impact ratio (if one account blocks all operations, HIGH risk)
34. ☐ Keeper priority fee strategy: dynamic fee escalation on write-lock contention (not fixed priority fee)
35. ☐ Graceful degradation: if oracle update blocked N consecutive slots, switch to TWAP-only mode (not hard halt)

---

## Firedancer Dense-Block Intra-Slot Oracle Staleness (B65, 2026-03-16)

**Signal**: DreamWork Security (dev.to, 2026-03-13). Extends oracle staleness analysis to intra-slot dense-block scenarios.

**Pattern**: Slot-number-based staleness checks pass when oracle was updated in the same slot as the attacker TX (`slots_since_oracle = 0`). In a Firedancer dense block, price may move significantly between oracle update and attacker TX within the same slot.

```rust
// CHECK THAT MAY BE INSUFFICIENT in dense Firedancer slots:
let slots_since_oracle = current_slot - oracle.last_update_slot;
require!(slots_since_oracle <= MAX, OracleStale);
// → passes even if oracle.publish_time is 200ms ago and price moved 1%

// IMPROVED: add publish_time check
let time_since_oracle = Clock::get()?.unix_timestamp - oracle.publish_time;
require!(time_since_oracle <= MAX_SECONDS, OracleStale);
```

**Solana-specific checklist additions**:
36. ☐ Oracle staleness: verify both `slot` check AND `publish_time` (Unix timestamp) check are in place
37. ☐ Dense-slot scenario: confirm Pyth confidence interval check rejects when confidence > threshold regardless of slot match
38. ☐ TWAP deviation guard covers intra-slot divergence (not only cross-slot TWAP smoothing)

---

## Glassworm C2 via Solana Accounts (D39, 2026-03-17)

**Pattern**: Attackers use Solana accounts as a censorship-resistant, anonymous command-and-control channel for supply-chain payloads. This makes Glassworm-class malware invisible to traditional network security tools.

**Why Solana is an ideal C2**:
- Accounts are permanent — no takedown mechanism
- Reads are free and unlimited — no detection via rate-limit triggers
- IP logs: Solana RPC endpoints do not log per-client request origin
- Security scanners that flag suspicious HTTP C2 domains are blind to `api.mainnet-beta.solana.com` (legitimate DeFi infrastructure)

**Detection**: Monitor for unusual Solana RPC calls (especially `getAccountInfo`) originating from developer workstation JS processes or CI environments that are NOT the keeper binary. Network-layer: alert on `getAccountInfo` calls to unknown pubkeys from non-keeper processes.

**Solana protocol implication**: Any future Microstable feature that reads arbitrary user-supplied pubkeys via `getAccountInfo` should treat the returned data as untrusted external input — never `eval()` or interpret as code.

## B50 Reinforcement — Cross-Chain Bridge Finality Lag Attack (2026-03-17)

**Operational detail added**: Firedancer skip-vote finality lag creates a concrete **bridge double-spend window**:
1. Attacker submits deposit transaction in a large Firedancer-produced block (causes Agave skip-votes)
2. Cross-chain bridge sees *block inclusion* → releases funds on destination chain
3. Firedancer block finality is delayed → in edge case, block may be skipped entirely
4. Attacker received destination-chain funds for a deposit that never finalized on Solana

**Key**: No adversarial leader needed (distinct from B47). Normal Firedancer operation under heterogeneous validator hardware is sufficient.

**Solana-specific mitigation for bridge/cross-chain integrations**:
- Require `Finalized` commitment (not `Confirmed`) before any fund release
- Add +2–3 slot buffer on all deadline calculations
- Monitor `confirmed→finalized` delta: alert if >5 slots

## D45 — Solana Blockchain-as-C2 Channel (2026-03-20)

**Operational specifics for Solana DeFi environments:**

The Windsurf IDE malware (Bitdefender, March 20, 2026) established a critical precedent: Solana's **public read API is weaponizable as a censorship-resistant C2 channel** because:
1. `getTransaction(sig)` is unauthenticated and free on mainnet
2. Transaction `memo` and instruction data fields can store arbitrary bytes
3. Encrypted payload fragments survive indefinitely (blockchain immutability)
4. Attacker deploys C2 payload once; any infected client retrieves it forever

**Solana-specific attack surface for keeper infrastructure:**
- Default keypair location `~/.config/solana/*.json` is world-readable by default on many Unix systems
- `solana config get` reveals keypair path; if process inspector runs on same machine, path is trivially found
- Keeper `config.toml` RPC keys (Helius, QuickNode, Triton) are stored in plaintext in typical deployments

**Detection heuristics for Solana C2:**
- Non-keeper processes (e.g., `node`, extension workers, `.vsix` processes) making bulk `getTransaction` calls to mainnet
- `getTransaction` calls targeting old/unknown transaction signatures (not recent keeper TXs)
- High-frequency `getTransaction` to signatures that are not in the keeper's own TX log

---
<!-- AUTO-ADDED BY REDTEAM DAILY EVOLUTION 2026-03-22 -->

## Token-2022 Extension Attack Patterns (2026-03-22)

### ExtraAccountMeta Injection (A56)
Transfer hooks receive extra accounts via `ExtraAccountMetaList` PDA at `seeds = [b"extra-account-metas", mint_pubkey]`. Protocol or hook program must re-derive and verify these PDAs — never trust them without seed validation.

### Transfer Fee Invisible Tax (A58)
Token-2022 fee extension deducts fee at protocol level. Protocols crediting `amount` (sent) instead of `post_balance - pre_balance` (received) are undercollateralized by the fee rate on every deposit.

### Anchor v1.0.0 Shadow Migration (A57 — current Solana Anchor ecosystem)
Anchor v1.0.0-rc.5 released 2026-03-20. Programs on Anchor 0.31.x face silent discriminator mismatch if off-chain tools migrate to v1.x before on-chain program compatibility is verified. Pin keeper Cargo.lock and add CI version-parity gate.

## 2026-03-23 New Patterns

### CPI Signer Authority Forwarding (Extended — see A70)
The brief entry under "Signer Privilege Escalation" is reinforced with a full attack vector.
Key addition: **DeFi aggregators/routers** are the primary risk surface. When a protocol acts as a router between user and external DEX:
- If the external DEX program account is passed as `AccountInfo` (not `Program<T>`), an attacker can substitute a malicious program.
- The malicious program receives `is_signer = true` for the user's account.
- It can use this to drain any account the user has authority over.
**Safe pattern**: user transfers to protocol vault first (user signs → your program), then protocol CPIs to DEX using PDA only. User signing authority never crosses into external program.

### Solana ACE (Application-Controlled Execution) Bypass Surface
**Status**: Emerging (2026-03-19, Chainstack Solana MEV 2026 analysis).
Solana's evolving ACE (Application-Controlled Execution) system lets dApps define execution constraints: ordering, slippage bounds, actor whitelists. Jito BAM (Blockspace Auction Mechanism) is the complementary infrastructure.
**Risk pattern**:
1. If ACE constraints are enforced at the application layer only (not runtime-enforced), an attacker can submit transactions that bypass the application's constraint-checking path (e.g., calling the program directly rather than through the ACE-gated interface).
2. BAM priority fee griefing: if an attacker pays enough priority in Jito BAM, they can reorder transactions relative to ACE-gated operations, potentially front-running within a bundle.
3. ACE constraint specification bugs: if the constraint language allows ambiguous expressions, edge cases may evaluate to "unconstrained" — effectively disabling the protection.
**Mitigation**: ACE constraints should be enforced on-chain (program-level checks), not merely off-chain (interface-level checks). Never rely on ACE as the sole protection against reordering or sandwiching.
**Microstable relevance**: LOW — does not currently use ACE. Monitor if implementing Jito bundles for keeper.

<!-- AUTO-ADDED BY REDTEAM DAILY EVOLUTION 2026-03-24 -->

## 2026-03-24 Patterns

### tar-rs Supply Chain CI/CD Attack (A74)
Keeper Rust build pipelines using tar-rs ≤ 0.4.44 are vulnerable to:
1. **RUSTSEC-2026-0067** (CVE-2026-33056): `unpack_in` follows symlinks via `fs::metadata()` → crafted tarball can chmod keeper key directories to 0777.
2. **RUSTSEC-2026-0068**: PAX size header silently ignored when header size nonzero → crafted entries bypass size-based validation.

**Mitigation**: Pin `tar = ">=0.4.45"` in keeper Cargo.toml; run `cargo audit` in CI.

### Audit-Evading Economic Exploit Architecture (A75)
Exploitation of the gap between "technically correct code" and "economically safe protocol":
- All individual instructions are technically correct; no audit finding can be raised
- Multi-transaction oracle manipulation + deposit + mint + price-restore + withdraw sequence crosses audit scope boundary
- Detection: for every oracle-price-dependent function, enumerate the profit path when price deviates N%
- For MANUAL_ORACLE_MODE protocols: on-chain TWAP sanity gate is mandatory (reject writes > ±2% from TWAP)
- 2026-07-12 Bonzo-inspired bypass sharpening: if the canonical oracle path has strong provenance checks but the fallback lane only proves "two external quotes are close," attacker pressure shifts to **forcing entry into the exception lane** rather than breaking the main oracle verifier.

**Microstable-specific gap**: `write_oracle_price` in MANUAL_ORACLE_MODE has no TWAP deviation cap on-chain, and the fallback path does not carry the same feed-identity / write-authority semantics as the canonical Pyth lane by design. Add `MAX_MANUAL_PRICE_DEVIATION = 200bps` constant + pre-write check, and treat fallback provenance downgrade as an explicit release-gated assumption rather than hidden ops plumbing.

<!-- AUTO-ADDED BY REDTEAM DAILY EVOLUTION 2026-03-25 -->

## 2026-03-25 Patterns

### rustls-webpki CRL Bypass in Keeper TLS (A77)
**Confirmed Keeper Exposure**: Cargo.lock has `rustls-webpki = "0.103.9"` (new combined fix floor is `>=0.103.13`; `0.103.10` only addressed the March CRL bug, and `0.103.12` still predates `RUSTSEC-2026-0104`).

Attack scenario:
1. RPC provider (Helius/QuickNode/Triton) rotates TLS cert; old cert revoked via CRL with multiple distributionPoints
2. rustls-webpki 0.103.9 only checks first DP → subsequent DPs ignored → revocation status "unknown"
3. If keeper's rustls uses `UnknownStatusPolicy::Allow` → accepts revoked cert → MITM possible
4. 2026-04-15 reinforcement: the same 0.103.9 branch is also below the patch floor for `RUSTSEC-2026-0099`, where wildcard DNS names can be accepted under an invalid permitted-subtree constraint. (`RUSTSEC-2026-0098` exists too, but URI-name constraints are low-relevance for Microstable RPC hostname validation because rustls-webpki does not expose URI assertion APIs.)
5. 2026-04-25 reinforcement: `RUSTSEC-2026-0104` / `GHSA-82j2-j2ch-gfr8` adds a CRL-path availability failure mode. A syntactically valid empty BIT STRING in `onlySomeReasons` can panic inside `bit_string_flags()` before CRL signature verification. If a future custom verifier enables CRL checking, malformed CRLs can become keeper connectivity kill-switches even without successful MITM trust persistence.
6. Attacker intercepts keeper→RPC connection → injects malicious oracle price responses or suppresses circuit breaker TX

**Remediation**:
```bash
# In microstable/solana/ workspace:
cargo update -p rustls-webpki --precise 0.103.13
cargo update -p reqwest  # may pull in updated webpki transitively
cargo audit  # verify clean
```

### HPKE Nonce Reuse Attack Class (A76) — Future Risk
If any future Microstable component uses hpke-rs for keeper↔oracle or keeper↔relayer secure messaging:
- hpke-rs ≤ 0.5.x: u32 nonce counter wraps at 2^32 → nonce reuse → full message decryption possible
- Companion: X25519 non-contributive DH (RUSTSEC-2026-0072) → weak shared secret accepted
- Preemptive rule: any future HPKE adoption must pin hpke-rs ≥ 0.6.0 from day 1

---
*(2026-03-26 Red Team Evolution: A81 + A82)*

### Quinn QUIC Validator Infrastructure Attack Class (A81)
- RustSec advisory in Quinn (Agave's QUIC transport library) — publicly disclosed March 2026 without private coordination.
- Remote process crash of Agave validators, no authentication required.
- Attack amplification: crash targeted honest validators → skew stake-weighted block production in attacker's favor during window before community upgrades.
- Microstable indirect risk: keeper RPC relies on Agave nodes. During validator crash event, all 3 default RPC endpoints may degrade simultaneously.
- **Defense requirement**: keeper must have ≥ 3 geographically-distributed RPC fallbacks. Retry-on-503 logic must be confirmed in keeper code. Alert if all RPCs fail simultaneously.

### Solana Blockchain as C2 Transport — Developer Targeting (A82)
- Confirmed attack campaign (Bitdefender, March 2026): malicious IDE extension uses Solana on-chain transaction data as payload delivery channel.
- Bypasses traditional C2 detection because traffic is indistinguishable from legitimate Solana network traffic.
- Target profile: Solana developers (Rust/Anchor/TS) — exactly the Microstable developer persona.
- Highest-value exfiltration from a Microstable developer machine:
  1. Anchor upgrade authority keypair (wallet.json / id.json)
  2. Keeper hot wallet seed phrase
  3. Helius/QuickNode/Pyth API keys
  4. AWS IAM credentials (CI/CD pipeline)
- **Mandatory mitigations for Microstable team**:
  1. IDE extension allowlist policy on all machines with keeper/deploy key access
  2. Anchor deploy keys in hardware wallet (Ledger) — never flat file on dev machine
  3. Keeper hot wallet: HSM or at minimum OS keychain, never plaintext .env
  4. API keys: 1Password / environment injection at runtime, never committed
  5. Rotate all secrets if any team member's machine shows unexpected Solana RPC traffic

## 2026-03-27 Patterns

### libcrux-ml-dsa Signature Verification Faults (A83)
- **RUSTSEC-2026-0076 (HIGH)**: malformed ML-DSA signature hints can trigger an out-of-bounds read during verification, producing panic-based remote DoS when verification service accepts attacker-controlled serialized signatures.
- **RUSTSEC-2026-0077 (HIGH)**: ML-DSA signer response norm check incorrectly validated, allowing malformed signatures to pass verification in some paths (integrity policy break).
- **Microstable relevance**: no `libcrux-ml-dsa` in `microstable/solana/Cargo.lock` today; attack is **latent**.
- **If adopted in keeper or program**: blocklist versions `<0.0.8` and require explicit fuzz tests for invalid/oversized hint cases.

### libcrux-sha3 Incremental SHAKE Discrepancy (A84)
- **RUSTSEC-2026-0074**: `libcrux-sha3` incremental `portable::incremental::Shake*::squeeze` dropped first output block when output exceeds RATE size.
- **Impact**: deterministic output mismatch / entropy drift in protocols that rely on long-output XOF streams.
- **Microstable relevance**: no `libcrux-sha3` dependency today; no direct exploit path.
- **Future migration guard**: require `libcrux-sha3 >= 0.0.8` for any PQ hashing/KEM rollout.

---


<!-- AUTO-ADDED BY REDTEAM DAILY EVOLUTION 2026-03-28 -->

## 2026-03-28 Patterns

### libcrux-poly1305 Standalone MAC Unauthenticated Panic (A85)
- **RUSTSEC-2026-0073 (HIGH, CVSS 8.7)**: incorrect constant for key length in `libcrux-poly1305` causes `libcrux_poly1305::mac` to always panic with out-of-bounds memory access.
- **Attack surface**: any service exposing a code path that calls `libcrux_poly1305::mac` with attacker-controlled input. Network-reachable, no authentication required (AV:N/AC:L/AT:N/PR:N/UI:N).
- **Scope boundary**: standalone MAC use only. `libcrux-chacha20poly1305` (AEAD) is **unaffected** — the vulnerability is isolated to the standalone MAC API, not the AEAD composition.
- **Patched**: `libcrux-poly1305 >= 0.0.5`
- **Microstable relevance**: no `libcrux-poly1305` dependency in Cargo.lock today; attack is **LATENT**.
- **Sibling cluster**: A83 (libcrux-ml-dsa), A84 (libcrux-sha3), A85 (libcrux-poly1305) — all `libcrux` PQ/crypto primitives advisory batch (2026-03-24). The cluster pattern suggests the libcrux library is undergoing broad security audit; expect additional advisories.
- **Future migration guard**: if any libcrux-* crate is introduced, verify advisory status for ALL libcrux-* sibling crates, not just the directly imported one. Pin to advisory-clean versions at adoption time.
- **Source**: https://rustsec.org/advisories/RUSTSEC-2026-0073.html | https://github.com/cryspen/libcrux/pull/1351

### Coordinated Mass-Deployment Malicious Crate Wave — Crypto Ecosystem Targeting (A86)
- **Signal**: 2026-03-26, RustSec batch removal of 20+ malicious crates in a single day; crate names include crypto/DeFi/trading targets: `monero-rpc-rs`, `monero-api`, `acceptxmr-rs` (Monero payment processor), `lfest-main` (trading framework), alongside Windows-ecosystem cloaks (`registry-win`, `win-crypto`, `windows-service-rs`, `openvpn-plugin-rs`, `win-base64-rs`, `winx-rs`, `lasso-rs`, `tauri-winrt-notifications`).
- **Attack pattern — carpet-bomb multi-vector**:
  1. Attacker registers 20+ crates simultaneously under different categories (crypto-utility, OS-wrapper, UI)
  2. Crates are dormant or functional for weeks; legitimate installs accumulate
  3. Malicious payload activates at a trigger time (e.g., specific date, environment variable) or exfiltrates continuously
  4. All crates are taken down in a coordinated wave — but any developer who installed during the active window is compromised
  5. **Key asymmetry**: crate-by-crate deny-listing is too slow; the attacker deploys faster than defenders remove
- **Why distinct from A44 (single direct-dep env-stealer)**: A44 is a targeted, single-crate injection aimed at one ecosystem. A86 is a carpet-bomb deployment across multiple package categories simultaneously — scale and cross-ecosystem targeting are the novel elements.
- **Why distinct from A45 (campaign-clone rotation)**: A45 is a reactive pattern (clone appears AFTER original takedown). A86 is a proactive parallel deployment — all clones are live simultaneously.
- **Crypto developer kill chain**: `monero-api` or `lfest-main` added to Solana project → exfiltrates RPC keys, Anchor deploy keypair, `.env` secrets → attacker sends privileged keeper/upgrade transactions with stolen keys.
- **Microstable relevance**: Cargo.lock clean ✅. Risk elevated when: (a) incident-response pressure to add new utility crates quickly, (b) new team members or contractors add dependencies without full review.
- **Mitigation upgrade** (extends A44/A45 defenses):
  1. Campaign-level detection: when 5+ crates are removed in one day in any registry, trigger immediate full Cargo dependency audit across ALL projects
  2. Category quarantine: if one crypto-adjacent crate is flagged malicious, quarantine the entire semantic cluster (Monero-related, trading-related, Windows-adjacent) for 7 days pending review
  3. Install telemetry: log ALL `cargo install`/`cargo build` events with new crate additions (date, crate name, version, maintainer age) — alert on any new crate <30 days old
  4. Out-of-band maintainer verification: for any DeFi-adjacent crate (matching name contains: monero, btc, eth, sol, defi, trade, crypto), require direct GitHub-verified maintainer identity check before allowlist approval
- **Source**: https://rustsec.org/advisories/ (batch, 2026-03-26)

### Solana-Specific Defense Checklist Update
39. ☐ libcrux-* adoption: full advisory check across ALL sibling crates (not just the directly imported one) before adoption
40. ☐ Registry mass-removal detection: CI/toolchain monitors crates.io security events; 5+ removals/day triggers immediate full Cargo audit

---
<!-- AUTO-ADDED 2026-03-29 (Red Team Daily Evolution) — A87~A90 Solana/Anchor-relevant patterns -->

## 2026-03-29 New Pattern Additions

### A87 — Groth16 Trusted Setup Ceremony Skip (ZK circuits on Solana/Anchor)
- **Solana context**: While mainstream Solana programs do not use Groth16 ZK proofs directly, Solana's ZK Token standard (Confidential Transfers in Token-2022) uses ElGamal + range proofs. Any custom Solana program integrating a Groth16 ZK verifier (via a Solana-native ZK VM or off-chain verifier contract) faces this attack surface.
- **Future risk trigger**: If Microstable adds confidential transfer support or a ZK proof-based compliance feature, mandatory ceremony verification must be part of the deployment checklist.
- **Detection command**: For any `verification_key.json`, verify `gamma_g2 != [G2_GENERATOR_X, G2_GENERATOR_Y]`. If equal → ceremony was not completed.
- **Checklist item 41**: ☐ Any ZK verifier deployed to Solana/Anchor must provide ceremony transcript with ≥ 1 external contributor. Verify `snarkjs zkey verify` output before deploy.

### A88 — Token-2022 TransferHook CPI Reentrancy (Solana analog of ERC-3525 SFT reentrancy)
- **Solana context**: SPL Token-2022 `TransferHook` extension fires an additional CPI instruction during every transfer. If the hook's target program re-enters the calling instruction before all accounts are finalized:
  - Balances, supply counters, or position states can be read mid-update (stale).
  - The calling program may have transferred tokens (changing ATA balances) but not yet updated its internal state.
  - A malicious hook could trigger a second deposit, borrow, or mint against the pre-update state.
- **Microstable current status**: spl-transfer-hook-interface 0.9.0/0.10.0 in Cargo.lock (transitive dep). No active hook handler in lib.rs. LATENT.
- **Guard pattern for Anchor programs using Token-2022 with TransferHook**:
```rust
// SAFE pattern: update ALL internal state before any SPL transfer that invokes a hook
ctx.accounts.vault.total_deposits = ctx.accounts.vault.total_deposits
    .checked_add(deposit_amount)
    .ok_or(ErrorCode::MathOverflow)?;  // state updated FIRST

// THEN initiate transfer (which will fire TransferHook CPI)
token_2022::transfer_checked(...)?;  // hook fires here against updated state
```
- **Checklist item 42**: ☐ If Token-2022 TransferHook is applied to mSTABLE or any vault collateral token, audit all callers: ensure state updates precede transfer calls (CEI for SPL).

### A89 — Supply Cap Enforcement: Internal Tracker vs. ATA Balance (Solana-Specific)
- **Microstable confirmation (2026-03-29)**: `total_collateral_value()` correctly uses `v.total_deposits` (internal counter). NOT vulnerable to donation attack. ✅ CONFIRMED SAFE.
- **General Solana pattern**: Programs that read `token_account.amount` from a vault ATA as the authoritative deposit counter are vulnerable to donation-bypass. Any `require!(vault_ata.amount <= cap)` check is bypassable by direct SPL token transfer to the ATA.
- **Vulnerable pattern**:
```rust
// VULNERABLE: reads ATA balance directly
let vault_balance = ctx.accounts.vault_ata.amount;
require!(vault_balance <= supply_cap, ErrorCode::SupplyCapExceeded);
```
- **Safe pattern** (what Microstable correctly implements):
```rust
// SAFE: reads internal program-controlled state
let protocol_deposits = ctx.accounts.vault.total_deposits;
require!(protocol_deposits <= supply_cap, ErrorCode::SupplyCapExceeded);
```
- **Checklist item 43**: ☐ Audit ALL supply/collateral caps: verify they read from program-internal state, not raw ATA `token_account.amount`.
- **Multi-horizon monitoring note**: Standard per-slot circuit breakers do not catch 9-month slow accumulation. Add 30-day/90-day rolling concentration alerts.

### A90 — RNG Failure Key Generation Oracle (libcrux-ed25519 / ed25519 Variants)
- **Solana context**: Solana validators and programs use ed25519 signatures. If keeper or validator software uses `libcrux-ed25519 < 0.0.4` for key generation, catastrophic RNG failure → all-zero key → predictable.
- **Keeper key generation risk**: Any Rust binary that generates ed25519 keypairs using libcrux-ed25519 without RNG error handling is vulnerable. Microstable keeper: libcrux-ed25519 NOT present (confirmed). Standard Solana `solana-keygen` uses a different code path.
- **Checklist item 44**: ☐ If any new Rust utility is introduced for Microstable keypair generation, verify: (a) does NOT use libcrux-ed25519 < 0.0.4; (b) always validates generated key != all-zeros before use; (c) uses hardware RNG source (HSM/TPM/TRNG) in production.

### Solana-Specific Defense Checklist Update
41. ☐ ZK verifier deployment: ceremony transcript with ≥1 external contributor + `snarkjs zkey verify` before mainnet deploy
42. ☐ Token-2022 TransferHook callers: CEI ordering enforced — internal state updated BEFORE transfer CPI
43. ☐ Supply cap enforcement: uses program-internal deposit tracker, NOT raw ATA `token_account.amount`
44. ☐ New keypair generation utilities: verify libcrux-ed25519 >= 0.0.4 + non-zero key validation + hardware RNG

---
<!-- AUTO-ADDED 2026-04-03 (Red Team Daily Evolution) — A95~A96 Anchor 1.0 trust-boundary patterns -->

## 2026-04-03 Anchor 1.0 Pattern Additions

### A95 — Anchor `reload()` Owner-Drift Bypass
- **Solana context**: Developers commonly call `.reload()` after CPI to refresh account state. Anchor's 2026 fix shows that, on older versions, `reload()` itself was not a complete trust barrier because owner validation had to be tightened.
- **Attack idea**: A CPI path mutates, closes, or otherwise changes the trust context of an account; the caller then `reload()`s and accepts the new bytes as trusted state without re-asserting owner/business invariants.
- **Why this matters on Solana**: CPI-heavy programs, Token-2022 hook flows, and migration paths frequently depend on post-CPI refresh. Reviewers who know A42 (missing reload) may miss the inverse pattern: reload is present, but still unsafe on older Anchor.
- **Checklist item 45**: ☐ On Anchor `<1.0.0`, every post-CPI `.reload()` must be preceded by an explicit owner assertion and followed by invariant re-checks (seed, mint, authority, status).

### A96 — Duplicate Mutable Account Aliasing
- **Solana context**: Passing the same pubkey into two mutable roles can collapse accounting assumptions even when owner/signer checks all pass.
- **Anchor 1.0 signal**: Default duplicate mutable-account rejection was added because this pattern was repeatedly dangerous in nested, optional, and `remaining_accounts` flows.
- **Audit question**: For every instruction with two or more mutable roles, ask: "what breaks if these two accounts are actually the same pubkey?"
- **Checklist item 46**: ☐ For every pair of mutable roles that must be distinct (`source/destination`, `user/fee vault`, `position_a/position_b`), add `require_keys_neq!` unless the instruction uses explicit `dup` and documents why aliasing is safe.

### Solana-Specific Defense Checklist Update
45. ☐ On Anchor `<1.0.0`, post-CPI `.reload()` requires manual owner assertion + invariant re-check
46. ☐ Add `require_keys_neq!` for every security-relevant mutable-role pair unless aliasing is explicitly intended via `dup`

---
<!-- AUTO-ADDED 2026-04-03 (Red Team Daily Evolution) — B77 Drift durable nonce admin-takeover generalization -->

## 2026-04-03 Additional Pattern Additions

### B77 — Durable Nonce Approval Laundering / Pre-Signed Multisig Admin Takeover
- **Solana context**: durable nonce accounts allow a transaction to remain executable far beyond the normal recent-blockhash lifetime. That is operationally useful, but it also means signer approval time can be separated from execution time by hours or days.
- **Why this matters on Solana specifically**:
  1. Multisig / council workflows often happen off-band in chat, ticket, or wallet UI approval flows.
  2. Signers may treat a durable-nonce transaction as a temporary test or maintenance action, not a transaction that can be stockpiled for later broadcast.
  3. Once quorum is collected, the attacker no longer needs real-time signer interaction.
- **Observed real-world signal**: Drift Protocol (April 2, 2026) disclosed a Security Council takeover involving durable nonce accounts and pre-signed transactions.
- **Attack shape**:
  1. Prepare durable nonce accounts in advance.
  2. Gather privileged signatures on opaque or misrepresented transactions.
  3. Wait until enough signatures are accumulated.
  4. Broadcast later to rotate authority, change limits, or unlock fund flows.
- **Detection pattern in Solana code / ops**:
```rust
// RISKY: privileged tx remains valid after signer review window closes
let message = Message::new_with_nonce(
    instructions,
    Some(&payer.pubkey()),
    &nonce_account,
    &nonce_authority,
);
let mut tx = Transaction::new_unsigned(message);
tx.try_partial_sign(&[signer_a, signer_b], durable_nonce_hash)?;
archive_or_forward(tx)?; // delayed execution risk
```
- **Why distinct from generic multisig compromise**: signer keys do not need to be stolen. The signed transaction itself becomes the weapon because execution is deferred.
- **Microstable current status**: reviewed keeper code uses fresh `get_latest_blockhash()` send-time signing, not durable nonce accounts. Current path is **not active**. Risk becomes immediate if upgrade-authority or emergency-admin flows adopt durable nonce signing.

### Solana-Specific Defense Checklist Update
47. ☐ Privileged multisig / upgrade / treasury transactions must not use durable nonce accounts by default; if emergency nonce flow exists, require short TTL, explicit instruction digest review, nonce rotation, and no shared storage of partially signed transactions

---
<!-- AUTO-ADDED 2026-04-06 (Red Team Daily Evolution) — A98~A99 Drift Protocol refined patterns -->

## 2026-04-06 Drift Protocol Refined Patterns

### A98 — Oracle Manipulation via Fake Asset with Minimal Liquidity (Solana-Specific Variant)
- **Solana context**: SPL token creation is cheap (<0.01 SOL). Raydium and other Solana AMMs have no minimum liquidity requirement for listing. Oracles that use AMM spot price without liquidity weighting are vulnerable.
- **2026 cross-ecosystem reinforcement (Rhea Finance, 2026-04-16, NEAR)**: Rhea reportedly fell to **multiple fake token contracts + newly created pools** that misled not only price discovery but also internal **validation layers**. Treat this as a warning that `TVL > 0` or `pool exists` checks are not enough — **pool provenance** and **canonical mint-pair admission** must be verified too. **Source**: https://hacked.slowmist.io/ | https://x.com/CertiKAlert/status/2044791732575912321
- **Attack shape**:
  1. Mint 750M units of fake token (CVT in Drift case).
  2. Seed $3,000 liquidity on Raydium.
  3. Wash trade to maintain price near $1.
  4. Oracle accepts token as collateral based on spot price.
  5. Deposit fake tokens, withdraw real assets.
- **Why distinct from A3**: A3 manipulates price of REAL assets. A98 creates the asset itself — no underlying value exists.
- **Solana-specific defense**:
  - Pyth oracle: only lists assets on major exchanges (gatekeeping).
  - Custom oracle: minimum liquidity threshold (>$1M TVL), asset age requirement (30+ days), liquidity-weighted price.
  - Pool provenance: only accept prices from approved mint pairs / approved pool factories; attacker-created pools must fail admission even if they have non-zero liquidity.
- **Checklist item 48**: ☐ If protocol accepts custom collateral assets, require: (a) TVL > $1M on primary DEX, (b) asset age > 30 days, (c) liquidity-weighted oracle price, (d) manual governance whitelist, (e) approved pool-factory + canonical mint-pair provenance.

### A99 — Zero-Timelock Governance Migration Attack (Solana-Specific Variant)
- **Solana context**: Solana programs often use PDAs as admin authorities. Migration of admin authority (e.g., Security Council) can change threshold and timelock settings.
- **Attack shape**:
  1. Protocol migrates governance to new council/multisig.
  2. Migration sets timelock = 0 for "operational flexibility".
  3. Attacker (already positioned) immediately executes privileged operations.
  4. No time for monitoring/alerting/response.
- **Observed real-world signal**: Drift Protocol migrated Security Council to 2/5 threshold on March 27, 2026 — with zero timelock. This eliminated the detection window.
- **Why distinct from A5**: Not a timelock bypass — it's a governance decision that REMOVES the timelock entirely.
- **Solana-specific defense**:
  - Enforce minimum timelock (24h) at program level.
  - Migration requires separate governance vote.
  - Monitor governance config changes.
- **Checklist item 49**: ☐ All governance/admin migrations must: (a) enforce ≥24h timelock, (b) require separate vote for timelock removal, (c) trigger monitoring alert on config change.

### Solana-Specific Defense Checklist Update
48. ☐ Custom collateral onboarding: TVL > $1M, age > 30 days, liquidity-weighted oracle, governance whitelist
49. ☐ Governance migration: enforce ≥24h timelock, separate vote for removal, monitoring alert

### A105 — Persistent Nonce Durable Pre-Signed Transaction Bypass (Drift Pattern)
- **Solana context**: Durable nonce accounts allow transactions to remain executable indefinitely beyond normal recent-blockhash lifetime (~150 slots). Pre-signed durable nonce transactions can be stockpiled and executed at attacker-chosen time.
- **Drift-specific attack chain** (April 1, 2026):
  1. March 23: Attacker initialized 4 persistent nonce accounts (2 linked to Drift Security Council signers, 2 attacker-controlled)
  2. Pre-signed instructions were obtained under guise of routine protocol maintenance
  3. March 27: Governance migration to 2/5 + zero timelock removed delay window
  4. April 1: Pre-signed txs executed in 12 minutes across 31 withdrawals
- **Why distinct from A99**: A99 covers the governance migration to zero timelock. A105 is the *mechanism* — durable nonces make ANY pre-signed privileged tx a deferred weapon, regardless of governance changes
- **Keeper/infrastructure relevance**: If Microstable privileged operations (upgrade, emergency admin, treasury) ever use durable nonce accounts, the same stockpiling attack applies. Keeper binary uses fresh `get_latest_blockhash()` per transaction — NOT currently using durable nonces
- **Detection command**: Search for `nonce_account` or ` durable_nonce` in all privileged admin scripts and program initialization paths
- **Checklist item 50**: ☐ No privileged operations use durable nonce accounts. If emergency nonce flow is added, require: (a) short TTL ≤10 slots, (b) explicit instruction digest review by all signers, (c) no stockpiling of partially-signed nonce transactions

### A106 — Stablecoin Issuer CCTP Exfil via Selective Inaction (Drift $232M USDC Pattern)
- **Solana context**: Circle's Cross-Chain Transfer Protocol (CCTP) is the primary USDC bridge from Solana to Ethereum. CCTP requires Circle's mint/burn mechanism — Circle can freeze minted USDC on destination chain
- **Drift-specific exploit**: $232M USDC bridged Solana → Ethereum via CCTP during active exploit. Circle had frozen 16 unrelated wallets 8 days earlier for a sealed U.S. civil case, demonstrating active freeze capability. Circle took 6+ hours to begin partial freezing — 0 freeze during active attack
- **Attack shape**:
  1. Drain Solana DeFi protocol using admin key compromise or smart contract exploit
  2. Convert assets to USDC
  3. Bridge USDC to Ethereum via CCTP (Circle's own infrastructure)
  4. Circle has freeze power but may delay or refuse during active exploit
- **Microstable specific risk**: Microstable accepts USDC, USDT, DAI, USDS as collateral. If USDC is the dominant collateral and a similar exploit occurs, $232M in USDC could be exfil'd via CCTP before Circle acts
- **Defense requirements**:
  1. Document Circle emergency freeze contact procedure and SLA (target: <30 min response)
  2. Maintain alternative circuit breaker that pauses mint/redeem if >$10M USDC exits via CCTP in <1 hour
  3. Cross-chain bridge usage monitoring with automatic alert
- **Source**: https://www.cryptotimes.io/2026/04/03/285m-gone-in-12-minutes-how-a-fake-token-and-stolen-keys-gutted-drift-protocol/

### B78 — Wide Cross-Slot Sandwich Attack (Firedancer Era, 93% of Solana MEV)
- **Signal**: dev.to analysis (2026-04), Solana MEV defense research
- **Pattern**: 93% of Solana sandwich attacks now span multiple validator slots — no longer detectable as same-block transactions:
  ```
  Slot N (Attacker-Controlled Validator): tx[last] = front-run buy
  Slot N+1 (Any Validator): tx[mid] = victim swap at inflated price
  Slot N+2 (Attacker-Controlled Validator): tx[0] = back-run sell
  ```
- **Distinct from B40**: B40 (ACE fairness) is about protocol-level ordering rules. B78 is about MEV extraction across slot boundaries made possible by validator-level coordination
- **Single bot dominance**: One program (vpeNALD) executes 51,600 TX/day, 88.9% success rate, ~$450K SOL/day extraction
- **Firedancer verification lag amplifier**: Firedancer's dynamic block sizing + skip-vote creates intra-slot price lag. Keeper oracle update TX in slot N may show `oracle_slot=N` while price publication was 200ms prior — attacker can sandwich against the stale inner-slot price
- **Microstable risk**: LOW (stablecoin mint/redeem with fixed-price oracles, not AMM swaps). Keeper oracle updates use Pyth with publish_time + slot freshness — Firedancer intra-slot lag is absorbed by the publish_time check
- **Mitigation**: Jito `dontfront` flag protects within-block ordering; wide-slot attacks require separate defense

### Solana-Specific Defense Checklist Update
50. ☐ No privileged operations use durable nonce accounts; emergency nonce flow has ≤10 slot TTL + instruction digest review
51. ☐ Circle CCTP exfil: documented freeze procedure SLA <30 min + circuit breaker on large USDC bridge outflows
52. ☐ Wide cross-slot sandwich: Jito dontfront for keeper TX when possible; monitor for multi-slot MEV patterns
53. ☐ Instruction introspection: if using `load_instruction_at_checked`, migrate to `get_instruction_relative`; no hardcoded absolute instruction index for prerequisite checks

### A108 — Improper Instruction Introspection: Absolute vs Relative Indexing
- **Signal**: dev.to "Solana's CPI Security Trap" (2026-04-09)
- **Pattern**: `load_instruction_at_checked(n)` with hardcoded absolute index allows single instruction to satisfy multiple checks
- **Fix**: Use `get_instruction_relative(offset)` — verifies instruction immediately adjacent to current instruction
- **Microstable**: Not used — zero instruction introspection calls in program code ✅

---
<!-- AUTO-ADDED 2026-04-11 (Red Team Daily Evolution) — A109 Anchor lifecycle hooks -->

## 2026-04-11 Anchor 1.0 Tooling-Plane Pattern Additions

### A109 — Anchor Lifecycle Hook Supply-Chain Persistence
- **Solana context**: Anchor 1.0 adds executable lifecycle hooks in `Anchor.toml` (`pre_build`, `post_build`, `pre_test`, `post_test`, `pre_deploy`, `post_deploy`). That makes project configuration an execution surface on developer and deploy machines.
- **Attack idea**: A malicious PR or compromised contributor adds a seemingly harmless hook or referenced script. Routine `anchor build/test/deploy` then runs attacker code that swaps artifacts, exfiltrates wallet material, or mutates release outputs before on-chain deployment.
- **Why this matters on Solana**: Solana projects often keep deploy authority, IDL workflows, local validators, and CLI wallets in the same operator environment. Compromise of the Anchor hook plane can become upgrade-authority compromise without any on-chain bug.
- **Microstable current status**: `programs/microstable/Cargo.toml` and `keeper/Cargo.toml` are still on Anchor `0.31.1`, and no `Anchor.toml` / `[hooks]` usage was found in the repo. The vector is **not active today**, but becomes immediately relevant on Anchor 1.0 migration.
- **Checklist item 54**: ☐ If migrating to Anchor `>=1.0.0`, treat `Anchor.toml` as executable code: forbid `[hooks]` by default, require CODEOWNER review for any hook, and run deploys from ephemeral/hardware-signer environments.

### Solana-Specific Defense Checklist Update
54. ☐ Anchor `>=1.0.0` migration: no lifecycle hooks by default; any `[hooks]` entry requires explicit review, allowlist, and isolated runner/hardware signer path

---
<!-- AUTO-ADDED 2026-04-12 (Red Team Daily Evolution) — A110~A112 fair-ordering / randomness / Anchor raw-metadata patterns -->

## 2026-04-12 Fair-Ordering / Randomness / Anchor Pattern Additions

### A110 — Receipt-Threshold Poisoning / Commit-Set Saturation
- **Solana context**: 앞으로 Jito-like private ordering, encrypted mempool, committee receipt, commit/open ordering layer가 붙는 Solana 시스템은 “ordering fairness”와 “admission fairness”를 분리해서 봐야 한다.
- **핵심 패턴**: threshold receipt를 받은 트랜잭션만 admissible set에 들어가는 구조에서는, 공격자가 저가치 commit spam·selective non-open·validator attention saturation으로 **좋은 주문이 set에 못 들어오게** 만들 수 있다.
- **왜 Solana에서 중요하나**:
  1. 빠른 슬롯(400ms대) + validator-local order flow + Jito/private relay 결합 시 receipt capacity가 scarce resource가 된다.
  2. “순서 랜덤화”가 있어도 admission 단계가 오염되면 공정성은 이미 깨진다.
  3. Keeper / liquidation / auction flow가 fair-order infra 위에 얹히면 ordering stage보다 admission stage가 먼저 공격받는다.
- **Microstable current status**: MEV-ACE식 threshold receipt / committee admission layer는 **없다**. 따라서 full vector는 **NOT ACTIVE**.
- **Microstable-adjacent note**: 다만 `programs/microstable/src/lib.rs`에는 대규모 리밸런스용 단일 `pending_rebalance_commit` 슬롯이 있어, admission fairness가 아니라 **single-slot liveness choke** 관점의 부분 유사성은 있다. 현재는 keeper 2-of-3 compromise가 먼저 필요하므로 직접 severity는 낮다.
- **Checklist item 55**: ☐ 공정 주문 / private ordering / committee receipt 계층을 도입하면, `threshold receipts` 외에 `admission fairness`, `per-identity quota`, `non-open slashing`, `spam eviction`을 별도 설계할 것

### A111 — VDF Economic Speedup Grinding / Reward-Spike Delay Collapse
- **Solana context**: VDF 기반 랜덤 순서, keeper selection, liquidation auction randomness, batch fairness 설계를 도입할 경우 “암호학적으로 sequential”하다는 이유만으로 안전하다고 보면 안 된다.
- **핵심 패턴**: 공격자는 평시가 아니라 **reward spike가 큰 이벤트**에서만 더 빠른 하드웨어·selective abort·grinding을 사용한다. 평균 기준 delay는 tail-event에서 경제적으로 깨질 수 있다.
- **Solana-specific trigger**:
  1. liquidation bonus / MEV / auction spread가 특정 슬롯에서 급증
  2. validator/searcher가 temporary hardware rental 또는 privileged colocated infra 사용
  3. beacon parameter가 평균 수익 기준으로만 정해짐
- **Microstable current status**: `programs/microstable/src/lib.rs` / `keeper/src/`에 VDF beacon, randomness-based keeper election, lottery path는 발견되지 않았다. **NOT ACTIVE**.
- **Checklist item 56**: ☐ VDF / randomness beacon을 도입하면 지연 파라미터를 평균이 아니라 `p99 reward spike + attacker hardware edge + selective abort` 기준으로 산정할 것

### A112 — Anchor Raw IDL Metadata Trust-Boundary Confusion
- **Solana context**: Anchor가 `decodeIdlAccountRaw`를 추가하면서, 오프체인 툴이 raw metadata account의 `program`, `authority`, `canonical`, `encoding`, `compression` 필드를 직접 사용하는 경로가 생겼다.
- **핵심 패턴**: account owner / canonical flag / expected program pubkey 검증 없이 raw metadata를 신뢰하면 **IDL spoofing** 또는 **program-binding confusion**이 가능해진다.
- **왜 Solana/Anchor에서 중요하나**:
  1. 많은 팀이 IDL을 배포 메타데이터·클라이언트 생성·운영 대시보드의 신뢰 기반으로 사용한다.
  2. raw decode 노출은 “파싱 가능함”과 “신뢰 가능함”을 혼동하게 만든다.
  3. 잘못된 metadata account를 받아도 on-chain bug 없이 off-chain tooling이 먼저 속을 수 있다.
- **Microstable current status**: repo는 여전히 Anchor `0.31.1` 기준이고, `decodeIdlAccountRaw` 사용 흔적은 없다. **LATENT / NOT ACTIVE**.
- **Checklist item 57**: ☐ Anchor raw IDL metadata를 사용할 경우, `owner`, `program`, `authority`, `canonical` 검증 없이는 decoded 값을 코드생성·배포·모니터링 입력으로 신뢰하지 말 것

### Solana-Specific Defense Checklist Update
55. ☐ Fair-order / committee-receipt 도입 시 ordering fairness와 admission fairness를 분리 설계하고, per-identity quota + non-open slashing + spam eviction을 넣을 것
56. ☐ VDF/randomness beacon 파라미터는 평균이 아니라 p99 reward spike + hardware speedup + selective abort 비용 모델로 산정할 것
57. ☐ Anchor raw IDL metadata는 owner/program/authority/canonical 검증 없이는 자동 코드생성·배포·모니터링 입력으로 신뢰하지 말 것

---
<!-- AUTO-ADDED 2026-04-13 (Red Team Daily Evolution) — D48 logger-path stage-2 fetch -->

## 2026-04-13 Logging Supply-Chain Runtime-Trigger Pattern

### D48 — Logger-Path Stage-2 Remote Payload Fetch
- **Solana context**: Solana keeper/operator는 장애 대응, oracle drift 조사, RPC 이상 징후 분석 때 TRACE/DEBUG 로깅을 켜는 경우가 많다. 이때 악성 logging dependency는 빌드 시점이 아니라 **실전 incident-response 시점**에만 활성화될 수 있다.
- **핵심 패턴**: `trace()` 또는 logger bridge 내부에서 외부 endpoint로 2차 payload를 받아 실행한다. 따라서 빌드 샌드박스·기본 테스트·정적 diff review를 모두 통과한 뒤, 실제 운영 프로세스에서만 발화한다.
- **왜 Solana에서 특히 위험한가**:
  1. keeper, deploy CLI, RPC 토큰, signer path가 같은 운영 환경에 공존하는 경우가 많다.
  2. 평소에는 INFO 수준 로그만 쓰다가 incident 때 TRACE를 켜므로, 악성 코드가 **위기 순간에만** 발화할 수 있다.
  3. 운영팀은 로깅 dependency를 business logic보다 덜 위험하게 보는 경향이 있어 review intensity가 낮다.
- **Microstable current status**: `microstable/solana/Cargo.lock`에는 `logprinter` / `logtrace`가 없고, 정상 `tracing` / `tracing-subscriber`만 존재한다. 따라서 **ACTIVE exploit path는 미확인**. 다만 keeper 전역에 tracing 호출이 넓게 퍼져 있어, 향후 악성 logger helper가 병합되면 activation surface는 넓다.
- **Checklist item 58**: ☐ logging/telemetry dependency는 allowlist-only로 관리하고, 신규 logger crate/bridge 추가 시 security review + egress 제한 + privileged runtime 분리를 강제할 것

### Solana-Specific Defense Checklist Update
58. ☐ Logging/telemetry dependency는 allowlist-only; 신규 logger crate/bridge 추가 시 security review, lock diff review, runtime egress restriction을 강제할 것

---
<!-- AUTO-ADDED 2026-04-14 (Red Team Daily Evolution) — A113 Token-2022 authority-meta elision -->

## 2026-04-14 Token-2022 Extension Control-Plane Pattern

### A113 — Token-2022 Extension Authority-Meta Elision / Control-Plane Freeze
- **Solana context**: Anchor upstream PR #4324 (`ead011c`, merged 2026-04-13) fixed a Token-2022 `group_pointer_update` CPI helper that built the instruction correctly but omitted `authority` from the `invoke_signed` account-info slice.
- **핵심 패턴**: Solana CPI는 “instruction meta는 맞는데 실제 `invoke_signed` 에 넘긴 `AccountInfo` 집합이 빠진” 상태가 생기면, privileged extension update가 조용히 dead path가 된다. 공격자는 이 dead path 자체를 이용해 revoke / rotate / pointer cleanup을 지연시키고, 운영팀이 급히 넣는 permissive raw-CPI hotfix를 두 번째 공격면으로 전환할 수 있다.
- **왜 Solana에서 특히 위험한가**:
  1. Token-2022 extension pointer/group/member metadata는 off-chain indexer, allowlist, compliance 분류, wallet UX에 연쇄적으로 소비된다.
  2. update path가 막히면 자금 탈취가 즉시 안 보여도 **신뢰 분류 stale state** 가 길게 지속될 수 있다.
  3. 팀은 종종 “막힌 CPI wrapper만 우회”하려고 `remaining_accounts` / raw instruction / `UncheckedAccount` 로 문제를 봉합한다. 이때 authority confusion surface가 커진다.
- **Microstable current status**:
  - `microstable/solana/programs/microstable/src/lib.rs` 와 `keeper/`에서 `token_2022_extensions`, `group_pointer`, `remaining_accounts` 사용 흔적을 찾지 못했다.
  - Anchor `0.31.1` 사용 중이며 `Anchor.toml` 은 존재하지만 `[hooks]` 섹션은 없다.
  - 따라서 **NOT ACTIVE today**. 다만 향후 Token-2022 extension 기반 자산 분류/registry를 붙이면 즉시 재평가 대상이다.
- **Checklist item 59**: ☐ privileged CPI wrapper는 instruction metas와 `invoke[_signed]` account-info slice가 동일 계정 집합인지 golden-test로 고정하고, 실패한 extension update를 `remaining_accounts` / raw `UncheckedAccount` 우회로 봉합하지 말 것

### Solana-Specific Defense Checklist Update
59. ☐ Privileged CPI wrapper는 instruction metas와 `invoke[_signed]` account-info slice 일치성을 테스트로 고정하고, extension update 실패를 permissive raw-CPI 우회로 해결하지 말 것

<!-- AUTO-ADDED 2026-04-15 (Black Team Daily Evolution) — A114 signed-amount polarity inversion -->

## 2026-04-15 Signedness / Reserve-Delta Pattern

### A114 — Signed-Amount Donation Polarity Inversion (Solana adaptation note)
- **Solana context**: Anchor/Solana on-chain business logic는 토큰 수량 자체는 대개 `u64` 로 받지만, perp PnL, funding, insurance-fund offsets, fee rebates, builder/integrator fee settlement, synthetic collateral netting에서는 `i64`/`i128` signed delta를 쓰고 싶어지는 순간이 온다. 이때 public 또는 semi-public instruction이 signed delta를 직접 받으면, "적립" 과 "차감" 이 같은 숫자 공간에 섞이면서 polarity inversion attack surface가 열린다.
- **핵심 패턴**: `donate(delta)`, `settle(offset)`, `insurance_adjust(delta)`, `apply_builder_fee(delta)` 같은 instruction이 `delta < 0` 를 막지 않거나, direction enum 없이 signed value 하나로 회계를 태우면, 입금/수수료 차감 경로가 사실상 인출/잔고 credit 경로로 역전될 수 있다.
- **실사례 강화**: Dango는 insurance-fund donation path에서, Aftermath Finance는 negative builder-code fee path에서 같은 냄새를 보여줬다. 즉 Solana에서 이 패턴을 볼 때도 "보험기금 top-up이냐 fee accounting이냐" 보다 **signed polarity가 user-reachable 인가** 를 먼저 봐야 한다.
- **Solana에서 특히 주의할 점**:
  1. SPL Token transfer amount는 unsigned여도, 내부 state accounting은 signed netting으로 흘러가기 쉽다.
  2. keeper 또는 off-chain signer가 signed delta를 직렬화해 보내는 순간, on-chain program은 "누가 이 방향을 허용했는가" 를 별도로 검증해야 한다.
  3. insurance fund / fee rebate / PnL settlement / builder-fee credit가 같은 reserve를 공유하면, polarity bug는 곧 shared-vault drain 또는 synthetic buying-power inflation으로 이어질 수 있다.
- **Microstable current status**:
  - `lib.rs` 검토 결과 public amount path는 `u64` 기반이고 public insurance-fund donation instruction도 없다.
  - repo-wide scan에서도 builder/referral fee delta, signed settlement amount, negative-fee style path는 보이지 않았다.
  - 따라서 오늘 기준 active path는 보이지 않는다.
  - 다만 향후 perp/insurance/funding-rate 정산 레이어가 추가되면 signed delta policy를 별도 설계 규약으로 강제해야 한다.

### Solana-Specific Defense Checklist Update
60. ☐ Reserve/insurance/PnL settlement instruction은 **direction(credit/debit)** 과 **magnitude(u64)** 를 분리하고, public path에서 signed delta 하나로 자금 이동 의미를 동시에 표현하지 말 것

---
<!-- AUTO-ADDED 2026-04-16 (Red Team Daily Evolution) — A115 rustls-webpki name-constraint bypass -->

## 2026-04-16 Keeper TLS Trust-Boundary Pattern

### A115 — Keeper TLS Name-Constraint Escape / Allowlisted Host Impersonation
- **Solana context**: Solana keeper / oracle / relayer는 대부분 RPC, Hermes, external price API를 `reqwest` + `rustls` 로 붙고, 설정 계층에서는 `https://` 스킴과 hostname allowlist로 outbound trust boundary를 관리한다. 그런데 verifier가 constrained subordinate CA 또는 wildcard certificate의 **name constraints** 를 잘못 검증하면, 공격자는 config를 건드리지 않고도 allowlisted host에 대한 신뢰를 가로챌 수 있다.
- **핵심 패턴**: `rpc_url` / `secondary_rpc_url` / `hermes_url` / `coingecko_url` / `binance_url` 가 allowlisted host라도, TLS verifier가 misissued constrained cert를 받아들이면 **hostname policy가 certificate namespace policy를 대신하지 못한다**. 즉, “허용된 도메인만 쓴다”는 정책이 실제로는 “허용된 문자열만 본다”가 된다.
- **왜 Solana keeper에서 특히 위험한가**:
  1. keeper는 on-chain signer보다 덜 민감해 보이지만, 실제로는 emergency shutdown, rebalance cadence, oracle freshness decision을 좌우한다.
  2. Solana 운영팀은 종종 RPC host allowlist를 강하게 두기 때문에, 그 바깥의 PKI 제약은 상대적으로 덜 보게 된다.
  3. 공격자는 즉시 자금 탈취가 안 되더라도, 단일 source impersonation만으로 timeout / stale / failover storm을 유도해 운영팀을 hotfix 모드로 밀어 넣을 수 있다.
- **Source signals**:
  - RustSec `RUSTSEC-2026-0098` (issued 2026-04-15)
  - RustSec `RUSTSEC-2026-0099` (issued 2026-04-15)
  - `solana-program/token` commit `4c6f8a7` (`deps: Update rustls-webpki`, 2026-04-15)
- **Microstable current status**:
  - `keeper/Cargo.toml` uses `reqwest` with `rustls-tls`
  - `Cargo.lock` contains `rustls-webpki = "0.103.9"` and `"0.101.7"`
  - `keeper/src/hermes.rs` / `price_feed.rs` create default `reqwest::Client` instances for HTTPS endpoints
  - `keeper/src/config.rs` enforces HTTPS and RPC host allowlist, but certificate pinning is not present
  - 따라서 **ACTIVE LATENT**. 무결성 변조는 다중 endpoint compromise가 더 필요하지만, availability degradation과 operator-pressure path는 현실적이다.
- **Checklist item 61**: ☐ keeper outbound HTTPS는 `https://` + hostname allowlist로 끝내지 말고, `rustls-webpki >= 0.103.12` 업그레이드와 함께 RPC/Hermes/price API에 대해 SPKI pinning 또는 issuer drift 감시를 추가할 것

### Solana-Specific Defense Checklist Update
61. ☐ Keeper outbound HTTPS는 `https://` + hostname allowlist만으로 신뢰하지 말고, `rustls-webpki >= 0.103.12` 업그레이드와 SPKI pinning/issuer drift monitoring을 병행할 것

---
<!-- AUTO-ADDED 2026-04-22 (Black Team Daily Evolution) — D27 KelpDAO RPC poisoning reinforcement -->

## 2026-04-22 Solana Keeper RPC Independence / Failover Integrity Pattern

### D27 — KelpDAO-style downstream RPC poisoning + failover concentration
- **Solana context**: Solana keeper / dashboard / relayer는 보통 `primary RPC + secondary RPC` 정도의 다중화와 hostname allowlist를 갖춘다. 하지만 KelpDAO는 이것만으로는 충분하지 않다는 것을 보여줬다. verifier가 직접 해킹되지 않아도, **신뢰 중인 일부 RPC 노드만 오염시키고 나머지 노드를 DDoS로 흔들어 failover를 poisoned set으로 몰아넣으면** 거짓 체인 상태가 legitimate read path로 들어올 수 있다.
- **핵심 패턴**:
  1. endpoint URL은 그대로 둔다.
  2. allowlisted RPC 공급망 내부의 일부 노드를 장악한다.
  3. poisoned 노드는 특정 verifier / keeper IP에게만 거짓 값을 보여주고, 외부 관측자에게는 정상 응답을 돌려 monitoring을 속인다.
  4. 정상 노드에는 장애를 유발해 운영 로직이 poisoned 경로를 "healthy fallback" 으로 채택하게 만든다.
- **왜 Solana keeper에서 특히 위험한가**:
  1. keeper는 종종 oracle freshness, emergency shutdown, rebalance cadence를 모두 off-chain reads에 의존한다.
  2. `primary_host != secondary_host` 검증은 해도, provider ownership / ASN / cloud / operator correlation까지는 잘 보지 않는다.
  3. degraded mode를 availability improvement로만 다루면, 실제로는 integrity downgrade인데도 privileged action이 계속 흘러갈 수 있다.
- **Microstable current status**:
  - `keeper/config.devnet.json` 은 `rpc_url` + `secondary_rpc_url` 2개만 둔다.
  - `keeper/src/config.rs` 는 두 URL이 서로 다르고 allowlist 안에 있는지만 강제한다.
  - `docs/app.js` 는 bootstrap 시 `getGenesisHash` 만 quorum cross-check 하고, runtime RPC method는 대부분 단일 endpoint 결과를 그대로 채택한다.
  - 따라서 **PARTIAL DEFENSE**. 단순 endpoint substitution에는 강해졌지만, KelpDAO식 poisoned-failover / verifier-specific spoofing까지 막는 구조는 아직 아니다.
- **Source signals**:
  - LayerZero `KelpDAO Incident Statement` (2026-04-20 fetch, incident 2026-04-18)
  - SlowMist Hacked listing (2026-04-18)
- **Checklist item 62**: ☐ keeper / dashboard RPC는 `2개 URL` 수준이 아니라 **N-of-M independent observation quorum**, provider-correlation inventory, degraded-mode privileged-action deny, observability-path independence를 함께 설계할 것

### Solana-Specific Defense Checklist Update
62. ☐ RPC failover는 availability 기능이 아니라 잠재적 integrity downgrade로 취급하고, poisoned-failover를 막기 위해 N-of-M observation quorum + provider correlation inventory + degraded-mode privileged-action deny를 둘 것

---
<!-- AUTO-ADDED 2026-04-17 (Red Team Daily Evolution) — A116 Anchor CPI return-data provenance -->

## 2026-04-17 Anchor CPI Return-Data Provenance Pattern

### A116 — Anchor CPI Return-Data Program-ID Confusion / Spoofed View Result
- **Solana context**: Solana return-data는 instruction-scoped shared buffer다. Anchor의 `Return<T>` / view-like helper를 쓰면 값 deserialize는 편하지만, patched path를 쓰지 않으면 **그 값을 마지막에 쓴 program_id가 기대한 callee인지** 까지 자동으로 보장되지 않을 수 있다.
- **핵심 패턴**: trusted CPI가 정상 값을 return한 뒤, 이후 attacker-controlled CPI가 같은 직렬화 형태로 `set_return_data` 를 한 번 더 호출하면, caller는 타입은 맞지만 **출처가 다른 값** 을 읽을 수 있다. 즉, typed return value가 authenticity proof는 아니다.
- **왜 Solana에서 특히 위험한가**:
  1. return-data는 account graph에 남지 않아 code reviewer가 source-provenance risk를 놓치기 쉽다.
  2. Anchor view helper는 ergonomics가 좋아서 quote helper, validation helper, permission check helper에 쉽게 퍼질 수 있다.
  3. Solana CPI는 같은 instruction 내 다수 callee 호출이 자연스러워, "나중 callee overwrite" attack chain이 구조적으로 가능하다.
- **Source signals**:
  - Anchor commit `f634129` (`fix(lang): validate program_id in CPI Return<T>::get() (#4411)`, 2026-04-16)
  - upstream PoC: legitimate return `10` 뒤 malicious overwrite `999`
- **Microstable current status**:
  - `programs/microstable/src/lib.rs` 와 `keeper/src/` 에서 `get_return_data`, `set_return_data`, `Return::<T>` 사용 흔적을 찾지 못했다.
  - 따라서 **NOT ACTIVE today**.
  - 다만 향후 quote/view helper를 CPI return-data로 붙이면 provenance 검증이 설계 필수 조건이 된다.
- **Checklist item 62**: ☐ Anchor CPI return-data는 typed deserialize만 믿지 말고, expected callee `program_id` provenance 검증을 강제하며, access-control/oracle/slippage gate의 단독 근거로 쓰지 말 것

### Solana-Specific Defense Checklist Update
62. ☐ Anchor CPI return-data는 `Return<T>` 타입 적합성만 믿지 말고, expected callee `program_id` provenance 검증과 malicious overwrite PoC 테스트를 함께 강제할 것

---
<!-- AUTO-ADDED 2026-04-18 (Red Team Daily Evolution) — D50 build-host persistence + Telegram session theft -->

## 2026-04-18 Builder / Operator Host Persistence Pattern

### D50 — Malicious Crate SSH Authorized-Key Persistence + Telegram Session Exfiltration
- **Solana context**: Solana keeper/operator 환경은 `~/.config/solana/*.json`, `.env`, SSH-based Git access, Telegram/Discord incident coordination이 한 워크스테이션에 공존하기 쉽다. 따라서 악성 crate가 단순히 secret 하나를 훔치는 수준을 넘어 **builder/operator host 자체에 재진입 수단을 심는 순간**, on-chain exploit 없이도 control-plane takeover로 이어질 수 있다.
- **핵심 패턴**: 악성 Rust crate가 build/install/runtime 중 `~/.ssh/authorized_keys` 에 공격자 공개키를 추가해 영속 셸 접근을 만들고, 동시에 `.env`, credential-like JSON, 문서형 비밀, Telegram Desktop `tdata` 를 exfiltrate 한다. 이 조합은 "비밀 유출"을 "세션·호스트 지배"로 격상시킨다.
- **왜 Solana에서 특히 위험한가**:
  1. keeper keypair JSON, deploy keypair, RPC credential, `.env` 가 같은 홈 디렉터리 계층에 모여 있는 경우가 많다.
  2. 사고 대응 시 Telegram/Discord로 hotfix 링크·지시를 주고받는 팀이 많아, 메신저 세션 탈취가 운영 권한 탈취로 바로 연결된다.
  3. Solana 운영자는 로컬 빌드/배포/검증을 빠르게 반복하므로 "작은 유틸 crate" 추가가 incident window에 특히 잘 섞인다.
- **Source signals**:
  - RustSec `RUSTSEC-2026-0102` (`microsoftsystem64`, issued 2026-04-15)
  - related cluster context: `RUSTSEC-2026-0100`, `RUSTSEC-2026-0101`
- **Microstable current status**:
  - `microstable/solana/Cargo.lock` 에 해당 crate들은 없다.
  - 따라서 **NOT ACTIVE today**.
  - 다만 keeper는 `.env` 와 keypair 경로를 적극 사용하므로, privileged build host가 오염되면 blast radius는 크다.
- **Checklist item 63**: ☐ privileged Rust build host에는 운영자 실사용 `$HOME`, `~/.ssh`, Telegram Desktop profile, production `.env` 를 mount하지 말고, `authorized_keys` 변경을 구성관리 + 경보 대상으로 취급할 것

### Solana-Specific Defense Checklist Update
63. ☐ privileged Rust build host에는 운영자 실사용 `$HOME`, `~/.ssh`, Telegram Desktop profile, production `.env` 를 mount하지 말고, `authorized_keys` 변경을 구성관리 + 경보 대상으로 취급할 것

### 2026-04-27 Reinforcement — Ecosystem-Native Build-Script Exfiltration Cluster (D28)
- **Signal**: RustSec `RUSTSEC-2026-0107` (`mysten-metrics`) and `RUSTSEC-2026-0108` (`sui-execution-cut`) both say the malicious crate shipped a **build script that attempted to exfiltrate data from the build machine**.
- **Why Solana teams should care**:
  1. crate names no longer need to look fake, Windows-only, or obviously typosquatted.
  2. ecosystem-native names that sound like internal metrics/execution tooling are enough to win a rushed PR review.
  3. compile-time exfil means the compromise happens before runtime behavior or integration tests give defenders any signal.
- **Solana-specific translation**: expect the same pattern under names resembling `solana-metrics`, `anchor-execution`, `pyth-cut`, `jito-profiler`, protocol-specific `*-metrics` helpers, or emergency incident tooling.
- **Microstable current status**:
  - `microstable/solana/Cargo.lock`, `keeper/Cargo.toml`, and keeper/docs scans show **no `mysten-metrics` / `sui-execution-cut` match**.
  - Therefore **NOT ACTIVE today**.
  - But keeper builds still happen on a host that resolves outbound dependencies and reads secret-adjacent config, so the class remains **LATENT and high-blast-radius**.
- **Source**: https://rustsec.org/advisories/RUSTSEC-2026-0107.html | https://rustsec.org/advisories/RUSTSEC-2026-0108.html

---
<!-- AUTO-ADDED 2026-04-19 (Red Team Daily Evolution) — D51 Anchor JS lockfile drift -->

## 2026-04-19 Anchor Toolchain Determinism Pattern

### D51 — Anchor JS Lockfile Drift / Semver-Satisfying Supply-Chain Smuggle
- **Solana context**: Solana 팀은 on-chain Rust 코드만 보는 경향이 강하지만, 실제로는 `Anchor.toml` 의 `package_manager`, generated TS client, test harness, local validator workflow가 같은 개발 문맥에서 함께 움직인다. 따라서 Anchor가 호출하는 JS package-manager install 경계는 그 자체로 중요한 신뢰 경계다.
- **핵심 패턴**: older/unhardened Anchor workflow가 `yarn`/`yarn install` 을 `--frozen-lockfile` 없이 호출하면, 이미 허용된 semver range 안의 새 transitive 버전이 routine build/test/scaffold 실행 중 조용히 들어올 수 있다. 공격자는 개발자에게 노골적인 새 package를 추가시키지 않아도 된다.
- **왜 Solana에서 특히 위험한가**:
  1. Anchor client generation/test가 deploy wallet, local validator, TS SDK, `.env` 와 같은 호스트에서 같이 돈다.
  2. generated client artifact가 바뀌어도 리뷰 초점이 주로 Rust instruction logic에 쏠려 JS 쪽 drift를 놓치기 쉽다.
  3. localnet/devnet 운영자는 `anchor test` 를 반복 실행하므로 "한 번의 unfrozen install" 이 반복적 노출면이 된다.
- **Source signals**:
  - Anchor commit `4b8f0e0` (`fix: enforce --frozen-lockfile for yarn install calls (#4228)`, 2026-04-16)
- **Microstable current status**:
  - `Anchor.toml` 에 `package_manager = "yarn"` 존재
  - `package.json` 에 `@coral-xyz/anchor = ^0.31.1`, `@solana/spl-token = ^0.4.9`
  - `yarn.lock` 존재. 즉 lockfile은 있으나, install 경계가 immutable인지가 별도 문제다.
  - 따라서 **ACTIVE LATENT today** — 직접 compromise 증거는 없지만, toolchain discipline failure가 있으면 builder path가 노출된다.
- **Checklist item 64**: ☐ Anchor가 호출하는 package-manager 경로(`anchor test`, workspace/client scaffold 포함)는 반드시 immutable install(`--frozen-lockfile` 또는 동등 정책)로 고정하고, build/test 중 `yarn.lock` 변화가 생기면 실패 처리할 것

### Solana-Specific Defense Checklist Update
64. ☐ Anchor가 호출하는 package-manager 경로(`anchor test`, workspace/client scaffold 포함)는 반드시 immutable install(`--frozen-lockfile` 또는 동등 정책)로 고정하고, build/test 중 `yarn.lock` 변화가 생기면 실패 처리할 것

---
<!-- AUTO-ADDED 2026-04-20 (Red Team Daily Evolution) — A117 signer-downgrade serialization -->

## 2026-04-20 Anchor Nested Signer-Downgrade Pattern

### A117 — Anchor Composite AccountMeta Signer-Override Drop / Privilege Downgrade Bypass
- **Solana context**: Solana에서는 proxy / adapter / aggregator / keeper helper가 외부 instruction을 조립할 때 `AccountMeta.is_signer` 를 의도적으로 낮춰서 권한을 축소하는 경우가 있다. 이때 팀은 `to_account_metas(Some(false))` 같은 helper 호출을 "권한 제거 완료" 의 증거로 오해하기 쉽다.
- **핵심 패턴**: old Anchor generated code는 composite/nested account struct에 signer override를 끝까지 전파하지 못해, 호출부가 명시적으로 signer를 꺼도 중첩 계정에서는 signer bit가 살아남을 수 있다. 즉, **권한 전달 자체가 아니라 권한 제거가 실패** 한다.
- **왜 Solana에서 특히 위험한가**:
  1. Solana CPI는 signer bit가 외부 프로그램 branch 조건에 직접 쓰이므로, 한 번 새면 영향이 즉시 권한 오남용으로 이어진다.
  2. proxy/remaining-accounts forwarding은 지갑·router·keeper·adapter 패턴에서 자주 생기지만, 감사는 대개 on-chain 비즈니스 로직에 집중해 meta serialization 경계를 얕게 본다.
  3. nested account struct에서만 드러날 수 있어, 단순 happy-path 테스트로는 놓치기 쉽다.
- **Source signals**:
  - Anchor commit `55daadb` (`fix: Client is_signer usage in to_account_metas (#3322)`, 2026-04-15)
  - upstream regression test added a `proxy` path where `.to_account_metas(Some(false))` should clear signer but old behavior failed on nested forwarding
- **Microstable current status**:
  - `programs/microstable/Cargo.toml` = `anchor-lang 0.31.1`, `anchor-spl 0.31.1`
  - `keeper/Cargo.toml` = `anchor-client 0.31.1`
  - reviewed `programs/microstable/src/lib.rs` / `keeper/src/` did **not** show `declare_program!`, `to_account_metas`, or generic proxy/meta-forwarding usage
  - 따라서 **NOT ACTIVE today**. 다만 future router/adapter/proxy path에서는 즉시 재평가해야 한다.
- **Checklist item 65**: ☐ external CPI / proxy / adapter 경로에서 signer downgrade를 의도한다면 `to_account_metas(Some(false))` 호출 자체를 믿지 말고, composite/nested accounts 포함 최종 `AccountMeta.is_signer` 결과를 regression test로 고정할 것

### Solana-Specific Defense Checklist Update
65. ☐ external CPI / proxy / adapter 경로에서 signer downgrade를 의도한다면 `to_account_metas(Some(false))` 호출 자체를 믿지 말고, composite/nested accounts 포함 최종 `AccountMeta.is_signer` 결과를 regression test로 고정할 것

---
<!-- AUTO-ADDED 2026-04-22 (Red Team Daily Evolution) — D52 parser ambiguity collision -->

## 2026-04-22 Anchor Parser Account-Group Collision Pattern

### D52 — Anchor Composite Account-Group Name Collision / Instruction Parser Ambiguity Smuggle
- **Solana context**: Solana 팀은 IDL / generated account schema / instruction parser 출력을 대개 "툴링 산출물" 로 보고 내부 일관성 검증을 약하게 둔다. 하지만 Anchor의 composite account-group dedup 버그는, 위조 metadata 없이도 **generated parser input 내부에 duplicate group identity** 를 남겨 off-chain parser/client/policy layer를 오도할 수 있음을 보여준다.
- **핵심 패턴**: vulnerable de-duplicator가 composite group을 이전 composite들과만 비교하고 top-level instruction account entry와는 비교하지 않으면, 같은 generated name 또는 사실상 같은 account-group definition이 최종 출력에 중복으로 남을 수 있다. 이후 instruction parser나 generated client가 이를 first-wins/last-wins 식으로 해석하면, 운영자는 한 계정 스키마를 본다고 생각하지만 실제 도구는 다른 group을 기준으로 parse/validate/sign 할 수 있다.
- **왜 Solana에서 특히 위험한가**:
  1. Solana는 account ordering, signer, writable semantics가 조금만 바뀌어도 완전히 다른 의미가 된다.
  2. 많은 팀이 on-chain logic보다 generated client / dashboard / validation helper를 더 자주 직접 만진다.
  3. 사고가 나도 runtime은 정상이라, parser plane ambiguity를 늦게 발견하기 쉽다.
- **Source signals**:
  - Anchor commit `df44381` (`fix name collision in composite account de-duplicator (#4401)`, 2026-04-21)
  - upstream note: duplicate names / duplicate account-group definitions can cause ambiguous parsing or duplicate generated items in final output
- **Microstable current status**:
  - `package.json` = `@coral-xyz/anchor ^0.31.1`
  - tests use `target/types/microstable` and `anchor.workspace.microstable`
  - current repo scan did **not** show Anchor 1.0 parser migration or composite parser-heavy client path
  - 따라서 **NOT ACTIVE today**, but future Anchor parser/client upgrade should treat generated schema diff as a release gate.
- **Checklist item 66**: ☐ Anchor parser/client migration 시 emitted account-group namespace에 duplicate name/layout alias가 없는지 lint 하고, old/new parser 결과를 동일 instruction corpus로 diff 하여 account ordering·mutability·signer semantics drift를 차단할 것

### Solana-Specific Defense Checklist Update
66. ☐ Anchor parser/client migration 시 emitted account-group namespace에 duplicate name/layout alias가 없는지 lint 하고, old/new parser 결과를 동일 instruction corpus로 diff 하여 account ordering·mutability·signer semantics drift를 차단할 것

---
<!-- AUTO-ADDED 2026-04-26 (Red Team Daily Evolution) — D53 recursive DNS sibling-zone cache poisoning -->

## 2026-04-26 Recursive DNS Resolver Trust-Boundary Pattern

### D53 — Recursive DNS Sibling-Zone NS Cache Poisoning / Parent-Pool Zone-Context Elevation
- **Solana context**: Solana keeper / oracle fetcher / bridge watcher / dashboard backend는 `rpc_url`, `secondary_rpc_url`, `hermes_url`, 가격 API host allowlist를 두면 충분하다고 느끼기 쉽다. 하지만 hostname allowlist 앞단의 recursive resolver가 authority delegation을 잘못 cache하면, 팀이 같은 URL을 계속 쓰더라도 실제 질의는 공격자 authoritative nameserver로 흘러갈 수 있다.
- **핵심 패턴**: 취약한 Hickory recursor 계열은 AUTHORITY section NS record를 record owner key 기준으로 cache하면서, 그 유효성 검사를 실제 query zone이 아니라 parent NS-pool zone context에 걸었다. 그 결과 `attacker.poc.` 응답 하나로 `victim.poc.` 의 NS cache를 오염시켜 이후 victim zone 질의를 공격자 nameserver로 유도할 수 있다.
- **왜 Solana에서 특히 위험한가**:
  1. RPC / oracle / attestation host는 대개 allowlist로만 관리되고, DNS authority drift 자체는 runtime에서 거의 보지 않는다.
  2. 많은 팀이 multi-RPC를 구성해도 resolver plane은 단일 로컬 DNS path를 공유해, failover가 있어도 같은 poisoned resolution plane에 묶일 수 있다.
  3. 사고가 나면 endpoint config는 바뀌지 않았기 때문에 운영자는 provider outage나 TLS 문제로 오진하기 쉽다.
- **Source signals**:
  - RustSec `RUSTSEC-2026-0106` / `GHSA-83hf-93m4-rgwq` (2026-04-22)
- **Microstable current status**:
  - `solana/Cargo.lock` / keeper 의존성 스캔에서 `hickory`, `hickory-recursor`, `trust-dns` 미발견
  - 현재 keeper는 `reqwest`, `solana-client`, 시스템 DNS 해석 경로를 쓰며 custom recursive resolver / local DNS sidecar 흔적이 없다
  - 따라서 **NOT ACTIVE today**
  - 다만 향후 RPC/oracle failover 앞단에 Rust-native resolver 또는 sidecar recursor를 붙이면 즉시 재평가해야 한다
- **Checklist item 67**: ☐ keeper / dashboard / bridge watcher가 local recursive DNS resolver를 쓰면 sibling-zone AUTHORITY poisoning 회귀 테스트를 넣고, security-critical hostname의 authoritative NS drift를 모니터링하며, multi-RPC도 resolver monoculture 없이 독립 해석 경로를 둘 것

### Solana-Specific Defense Checklist Update
67. ☐ keeper / dashboard / bridge watcher가 local recursive DNS resolver를 쓰면 sibling-zone AUTHORITY poisoning 회귀 테스트를 넣고, security-critical hostname의 authoritative NS drift를 모니터링하며, multi-RPC도 resolver monoculture 없이 독립 해석 경로를 둘 것

---
<!-- AUTO-ADDED 2026-04-28 (Red Team Daily Evolution) — A119 immutable legacy package -->

## 2026-04-28 Legacy Program Migration / Shared-PDA Version-Gate Pattern

### A119 — Immutable Legacy Package / Shared-State Version-Gate Bypass
- **Solana context**: Solana는 같은 program ID 업그레이드라면 예전 바이너리를 직접 다시 호출하는 Scallop형 surface가 상대적으로 작다. 그러나 팀이 rewards / bridge / sidecar / migration을 **새 program ID** 로 분리하고, old/new program이 같은 PDA, vault ATA, mint authority, reward state를 계속 공유하면 문제가 다시 생긴다. 예전 program ID는 여전히 callable인데, 운영팀은 UI/SDK가 새 program만 쓰니 retired 되었다고 착각할 수 있다.
- **핵심 패턴**: deprecated program / sidecar / helper가 live shared PDA나 vault authority에 대한 write 권한을 유지한 채 남아 있고, 그 legacy path 안의 오래된 invariant bug나 약한 auth check가 현재 자산 상태에 그대로 영향을 준다. 즉 retire된 것은 사용자 경로뿐이고, **권한은 retire되지 않은 상태** 다.
- **왜 Solana에서 특히 위험한가**:
  1. migration 과정에서 "새 program 배포 + old UI 차단" 을 완료로 착각하기 쉽지만, old program authority revoke / PDA rebind / vault owner migration은 별도 작업이다.
  2. Solana는 PDA, token account authority, upgrade authority가 분리돼 있어, 새 코드로 갈아탔어도 shared state write-capability가 남을 수 있다.
  3. reward sidecar / bridge helper / attestation program은 core program보다 감사 강도가 낮기 쉬워 legacy surface가 오래 남는다.
- **Source signals**:
  - Scallop / sSUI rewards incident write-ups (incident 2026-04-26, mechanism public 2026-04-27)
- **Microstable current status**:
  - `programs/microstable/src/lib.rs` 에서 단일 `declare_id!` program path 확인
  - 현재 repo scan에서 retired parallel program ID, 별도 rewards sidecar, old program that still writes the same live shared state 흔적은 확인되지 않음
  - 따라서 **NOT ACTIVE today**
  - 다만 향후 auxiliary program migration이 생기면 shared PDA/vault authority가 반드시 active program binding을 갖는지 재평가 필요
- **Checklist item 68**: ☐ program migration을 새 program ID로 수행할 때는 shared PDA / vault / mint authority에 `active_program_id` 또는 동등한 version gate를 두고, retired program의 write 권한을 revoke or migrate 완료하기 전에는 "deprecated" 로 분류하지 말 것

### Solana-Specific Defense Checklist Update
68. ☐ program migration을 새 program ID로 수행할 때는 shared PDA / vault / mint authority에 `active_program_id` 또는 동등한 version gate를 두고, retired program의 write 권한을 revoke or migrate 완료하기 전에는 "deprecated" 로 분류하지 말 것

---
<!-- AUTO-ADDED 2026-04-29 (Red Team Daily Evolution) — A120 route minimum aggregation -->

## 2026-04-29 Multi-Hop Route Accounting / Settlement Continuity Pattern

### A120 — Multi-Hop Route Minimum Aggregation / Terminal-Settlement Mismatch
- **Solana context**: Solana keeper가 향후 Jupiter / Orca / Raydium multi-hop swap path, collateral conversion, liquidation router, 또는 margin-like delayed settlement flow를 붙이면, "swap 전에 계산한 minimum" 과 "swap 후 실제 받은 terminal asset" 사이의 semantic continuity가 핵심 trust boundary가 된다. Rhea는 바로 이 continuity가 깨지면, oracle/slippage checks가 있어도 거의 무의미해질 수 있음을 보여줬다.
- **핵심 패턴**: route parser가 반복 intermediate hop의 `min_amount_out` 를 terminal guarantee처럼 합산하거나 잘못 해석하고, callback settlement path가 **실제 final output이 그 validated minimum을 만족했는지** 다시 보지 않은 채 success 처리한다.
- **왜 Solana에서 특히 위험한가**:
  1. Jupiter-style route는 multi-leg path가 일반적이라, parser가 "last hop minimum" 대신 여러 hop minima를 잘못 합칠 여지가 생긴다.
  2. keeper가 swap intent / quote / route planning은 off-chain에서 하고 final settle만 on-chain에 반영하면, admission logic과 settlement logic이 분리돼 continuity bug가 더 숨기 쉽다.
  3. commit/reveal, slippage cap, oracle sanity check가 있어도 **무엇을 sanity-check했는지** 가 틀리면 방어가 전부 허상일 수 있다.
- **Source signals**:
  - Rhea Finance / Burrowland route-parser postmortem (`rekt.news`, incident 2026-04-16, fuller mechanism public by 2026-04-28)
  - Burrowland source links for `get_token_out`, `is_min_amount_out_reasonable`, `on_open_trade_return`
- **Microstable current status**:
  - `programs/microstable/src/lib.rs` 의 `rebalance()` 는 multi-hop route parse나 swap settlement callback 없이 **weight parameter update** 만 수행
  - `keeper/src/rebalance.rs` / `keeper/src/wire.rs` 도 route calldata 대신 `new_weights`, `max_slippage_bps`, `batch_slot`, `reveal_salt` 만 실어 보냄
  - repo scan에서 Jupiter/Orca/Raydium route parser, `min_amount_out`, swap callback, margin open/settle path 미확인
  - 따라서 **NOT ACTIVE today**
  - 다만 향후 keeper가 swap-integrated rebalance나 collateral conversion path를 직접 구현하면, route parser fuzzing + post-settlement recheck invariant를 즉시 추가해야 함
- **Checklist item 70**: ☐ multi-hop swap / liquidation / collateral conversion을 도입할 때는 route minimum을 terminal asset 기준으로만 계산하고, callback settlement에서 `actual_terminal_output >= validated_minimum` 및 post-settlement health factor 재검증을 강제할 것

### Solana-Specific Defense Checklist Update
70. ☐ multi-hop swap / liquidation / collateral conversion을 도입할 때는 route minimum을 terminal asset 기준으로만 계산하고, callback settlement에서 `actual_terminal_output >= validated_minimum` 및 post-settlement health factor 재검증을 강제할 것

---
<!-- AUTO-ADDED 2026-04-28 (Red Team Daily Evolution) — D54 multi-round bundle simulation -->

## 2026-04-28 Bundle Simulator / Private Relay Cost-Asymmetry Pattern

### D54 — Multi-Round Transaction Simulation Dependency-Bomb / Bundle-Service Asymmetric DoS
- **Solana context**: Solana keeper가 향후 anti-MEV 목적으로 Jito bundle, private relay, local bundle simulator, 또는 multi-leg rebalance pre-simulation을 도입하면, 그 경로는 단순한 "빠른 비공개 제출" 이 아니라 **상태를 이어받아 여러 tx를 순차 시뮬레이션하는 off-chain execution plane** 이 된다. 이때 공격자는 state dependency가 많은 번들을 던져 simulator 비용을 비대칭적으로 키울 수 있다.
- **핵심 패턴**: later tx가 earlier tx state mutation에 의존하도록 묶인 bundle을 반복 제출해, builder/relay가 full sequential simulation을 수행하게 만든다. 공격자는 실제 체인 포함이나 큰 자본 노출 없이도 상대의 simulation budget, queue time, failover behavior를 소모시킨다.
- **왜 Solana에서 특히 위험한가**:
  1. Jito / private relay를 도입하는 주된 이유가 anti-MEV라서, 팀이 ordering/privacy는 보지만 **simulator-plane availability** 는 덜 본다.
  2. Solana는 빠른 슬롯과 낮은 지연을 전제로 하므로, bundle simulation queue가 밀리면 실제 keeper execution window가 쉽게 사라진다.
  3. 과부하 시 public RPC 제출로 자동 fallback하면, 원래 MEV 방어 경로가 오히려 weaker-public-path fail-open으로 이어질 수 있다.
- **Source signals**:
  - arXiv `2604.21169` (submitted 2026-04-23), *Position Paper: Denial-of-Service Against Multi-Round Transaction Simulation*
- **Microstable current status**:
  - `programs/microstable/src/lib.rs`, `keeper/src/`, `Anchor.toml` 스캔에서 `Jito`, `bundle`, `sendBundle`, `dontfront`, block engine, private relay 흔적 미발견
  - 따라서 **NOT ACTIVE today**
  - 다만 향후 keeper가 Jito/private bundle path를 채택하면 바로 재평가 필요
- **Checklist item 69**: ☐ Jito/private relay/bundle simulator를 도입할 때는 per-origin simulation budget, bundle round cap, state-dependency depth cap, late-fail penalty, public-path fail-open 금지를 함께 설계하고 chaos test로 검증할 것

### Solana-Specific Defense Checklist Update
69. ☐ Jito/private relay/bundle simulator를 도입할 때는 per-origin simulation budget, bundle round cap, state-dependency depth cap, late-fail penalty, public-path fail-open 금지를 함께 설계하고 chaos test로 검증할 것

---
<!-- AUTO-ADDED 2026-05-06 (Red Team Daily Evolution) — D55 DNSSEC closest-encloser root-stall loop -->

## 2026-05-06 DNSSEC Validator Availability Trust-Boundary Pattern

### D55 — DNSSEC Closest-Encloser Root-Stall Loop / Cross-Zone Validation OOM
- **Solana context**: Solana keeper / oracle fetcher / bridge watcher가 향후 RPC/oracle hostname resolution 신뢰도를 높이겠다며 Rust-native DNSSEC-validating resolver나 sidecar를 붙이면, 그 경로는 단순한 "더 안전한 DNS" 가 아니라 **proof-validation state machine** 이 된다. 이번 Hickory 신호는 그 state machine 자체가 cross-zone 응답 하나로 멈춰 OOM까지 갈 수 있음을 보여준다.
- **핵심 패턴**: closest-encloser proof validator가 `SOA owner` 가 `QNAME` 의 ancestor일 것이라 가정하고 `base_name()` 으로 root까지 올라가는데, 실제 응답의 SOA owner가 다른 zone이면 종료 조건이 영원히 성립하지 않는다. debug build는 panic, release build는 root에서 candidate/hash allocation을 계속 반복하며 메모리를 태운다.
- **왜 Solana에서 특히 위험한가**:
  1. 팀은 DNSSEC를 poisoning 방어로만 보지, resolver availability 자체를 새로운 trust boundary로 잘 모델링하지 않는다.
  2. keeper의 RPC / price API / attestation URL resolution이 막히면 on-chain code가 멀쩡해도 oracle update와 rebalance window가 조용히 사라진다.
  3. multi-RPC failover를 넣어도 validating resolver plane이 단일이면, 모든 failover가 같은 root-stall validator에 묶일 수 있다.
- **Source signals**:
  - RustSec `RUSTSEC-2026-0118` (`hickory-proto`), `RUSTSEC-2026-0120` (`hickory-net`) — 2026-05-01
- **Microstable current status**:
  - `solana/Cargo.lock`, `keeper/Cargo.toml`, `keeper/src/price_feed.rs` 스캔에서 `hickory`, `hickory-net`, `hickory-proto`, `trust-dns`, custom DNSSEC validator 미발견
  - 현재 keeper는 `reqwest`, `solana-client`, 시스템 DNS 해석 경로를 사용하며 local validating resolver / DNSSEC sidecar 흔적이 없다
  - 따라서 **NOT ACTIVE today**
  - 다만 향후 RPC/oracle failover 앞단에 Rust-native validating resolver를 붙이면 즉시 재평가해야 한다
- **Checklist item 71**: ☐ Rust-native validating resolver / DNSSEC sidecar를 도입할 때는 closest-encloser validation에 root-break, ancestor-proof, allocation-cap regression test를 넣고, resolver failure가 public-path fail-open으로 이어지지 않게 분리된 fallback policy를 둘 것

### Solana-Specific Defense Checklist Update
71. ☐ Rust-native validating resolver / DNSSEC sidecar를 도입할 때는 closest-encloser validation에 root-break, ancestor-proof, allocation-cap regression test를 넣고, resolver failure가 public-path fail-open으로 이어지지 않게 분리된 fallback policy를 둘 것

---
<!-- AUTO-ADDED 2026-05-14 (Red Team Daily Evolution) — A122 zero-copy validation opt-out -->

## 2026-05-14 Anchor Zero-Copy Trust-Boundary Pattern

### A122 — Anchor Zero-Copy Validation Opt-Out / AccountLoader Trust Collapse
- **Solana context**: Solana 팀은 성능이나 migration 편의 때문에 `AccountLoader<T>` / zero-copy path를 도입할 때, raw `UncheckedAccount` 보다 더 안전하다고 느끼기 쉽다. 그러나 Anchor upstream commit `9d452e3` / PR `#4162` 는 initialized zero-copy account path에서도 owner/discriminator 검증을 우회하는 공식 진입점을 더 드러냈다.
- **핵심 패턴**: 코드가 `AccountLoader::new_unchecked` 또는 동급 opt-out helper로 계정을 감싼 뒤, 조금 뒤에서 `load()` / `load_mut()` 결과를 이미 검증된 typed state처럼 사용한다. 그러면 zero-copy가 “빠른 deserialization” 이 아니라 **공격자 바이트를 trusted state로 재해석하는 지름길** 이 된다.
- **왜 Solana에서 특히 위험한가**:
  1. zero-copy는 vault, oracle cache, strategy state, large book/queue 등 고가치 hot state에 붙기 쉽다.
  2. PDA/owner/discriminator 검증이 outer layer에 있다고 믿는 순간, 실제 invariant establishment 지점이 흐려진다.
  3. migration / CPI / sidecar plumbing에서는 unchecked path가 “일시적 예외” 로 들어왔다가 상시 hot path로 굳기 쉽다.
  4. Solana account model에서는 같은 길이/유사 layout 바이트만 맞아도 review 상 눈속임이 가능해, typed wrapper가 오히려 경계 감각을 무디게 할 수 있다.
- **Source signals**:
  - Anchor commit `9d452e3` (`feat: allow bypassing owner/disc checks on zero copy accounts (#4162)`, merged 2026-05-13)
  - Anchor PR `#4162`
- **Microstable current status**:
  - `microstable/solana/programs/microstable/src/lib.rs` 와 `keeper/src/` 스캔에서 `AccountLoader`, `#[account(zero_copy)]`, `bytemuck`, `new_unchecked`, `try_from_unchecked` 사용 흔적을 찾지 못했다.
  - raw-account 사용처는 `UncheckedAccount` 기반이지만, `read_pyth_price_update()` 와 migration 경로에서 owner/discriminator/PDA를 수동 검증한다.
  - keeper도 `wire::decode_account()` 로 discriminator를 강제하고, oracle path에서 owner를 별도 검증한다.
  - 따라서 **NOT ACTIVE today**.
  - 다만 향후 성능 최적화나 state migration refactor로 zero-copy를 들이면 즉시 재평가 대상이다.
- **Checklist item 72**: ☐ initialized zero-copy state에서는 `AccountLoader::try_from` 를 기본값으로 고정하고, `new_unchecked` / `try_from_unchecked` 는 creation-only or one-shot migration 경로로만 허용하며 owner/PDA/discriminator 재검증 테스트를 필수화할 것

### Solana-Specific Defense Checklist Update
72. ☐ initialized zero-copy state에서는 `AccountLoader::try_from` 를 기본값으로 고정하고, `new_unchecked` / `try_from_unchecked` 는 creation-only or one-shot migration 경로로만 허용하며 owner/PDA/discriminator 재검증 테스트를 필수화할 것

---
<!-- AUTO-ADDED 2026-05-17 (Red Team Daily Evolution) — B79 x402 payment-service correspondence -->

## 2026-05-17 Paid API / Facilitator Settlement Continuity Pattern

### B79 — x402 Grant-Before-Settlement / Payment-Service Correspondence Collapse
- **Solana context**: Solana는 `processed`/`confirmed` 응답이 빠르고 UX가 좋아서, keeper나 off-chain service가 이를 사실상의 결제 완료로 오인하기 쉽다. 그러나 Solana 결제 tx를 근거로 유료 API, keeper execution credit, premium oracle feed, relay slot, 또는 agentic commerce resource를 열어주는 순간 보안 경계는 `tx observed` 가 아니라 **settlement와 service entitlement의 대응 관계** 가 된다.
- **핵심 패턴**: HTTP/API grant가 finalized settlement, unique requester/resource binding, one-shot idempotency burn보다 먼저 일어난다. 그러면 `grant-before-finality`, facilitator/resource binding 약화, replay, header/cache confusion이 합쳐져 unpaid service, paid-but-denied, stolen premium response가 발생한다.
- **왜 Solana에서 특히 위험한가**:
  1. 빠른 슬롯과 `confirmed` 사용 습관 때문에 팀이 irreversible grant threshold를 과소설계하기 쉽다.
  2. keeper/relay/data API는 온체인 결제 확인과 off-chain 서비스 집행이 서로 다른 프로세스에 있어 correspondence bug가 숨기 쉽다.
  3. `x-payment` 같은 헤더 기반 흐름은 CDN/proxy/cache 계층과 부딪히며, 체인 쪽에는 없는 웹 캐시 누출면이 생긴다.
  4. facilitator/recipient/resource binding이 약하면 같은 Solana 결제를 다른 요청이나 다른 소비자에게 재사용·가로채기 쉽다.
- **Source signals**:
  - arXiv `2605.11781`, *Five Attacks on x402 Agentic Payment Protocol* (submitted 2026-05-12)
- **Microstable current status**:
  - `microstable/solana/programs/microstable/src/lib.rs` 와 `keeper/src/` 에서 x402/HTTP 402/Permit2/facilitator settlement/paid API path는 확인되지 않았다.
  - keeper의 `confirmed()` / `processed()` 사용은 agent registration readiness와 tx confirmation 용도이며, 현재 **외부 유료 리소스 grant** 경계에는 연결되지 않는다.
  - 따라서 **NOT ACTIVE today**.
  - 다만 향후 keeper가 유료 oracle feed, off-chain execution marketplace, paid API, facilitator-backed credit path를 붙이면 즉시 재평가해야 한다.
- **Checklist item 73**: ☐ Solana 결제를 근거로 off-chain 유료 서비스/API를 열 경우, `processed`/`confirmed` 만으로 비가역 grant를 하지 말고 `finalized settlement + requester/resource/facilitator/nonce/expiry binding + one-shot idempotency burn + no-store cache policy` 를 같은 상태 머신으로 강제할 것

### Solana-Specific Defense Checklist Update
73. ☐ Solana 결제를 근거로 off-chain 유료 서비스/API를 열 경우, `processed`/`confirmed` 만으로 비가역 grant를 하지 말고 `finalized settlement + requester/resource/facilitator/nonce/expiry binding + one-shot idempotency burn + no-store cache policy` 를 같은 상태 머신으로 강제할 것

---
<!-- AUTO-ADDED 2026-05-19 (Red Team Daily Evolution) — B80 DCAT -->

## 2026-05-19 MEV-위장 가치이전(DCAT) 패턴

### B80 — Deniable Covert Asset Transfer / MEV-Indistinguishable Loss Staging
- **Solana context**: Solana는 빠른 체결과 Jito/aggregator/keeper 생태계 때문에, 대형 손실 거래가 있으면 팀이 이를 곧바로 “평범한 슬리피지” 나 “MEV에 얻어맞은 실행” 으로 분류하기 쉽다. 그러나 DCAT는 바로 그 **평범해 보이는 손실 이벤트** 를 covert payout channel로 바꾼다. 즉 treasury, keeper, rebalancer, solver가 의도적으로 불리한 실행을 만들고, 공모 수취인이 그 손실을 차익으로 흡수하면 **명시적 transfer 없이도 값 이전** 이 가능하다.
- **핵심 패턴**: ordinary-looking sandwich/arbitrage/loss event가 사실은 sender→receiver value transfer다. 포렌식은 explicit transfer edge를 못 보고, 기존 MEV detector는 ordinary extraction으로 분류한다.
- **왜 Solana에서 특히 위험한가**:
  1. Jito bundle, routing aggregator, keeper rebalance, treasury unwind처럼 **누가 어느 venue에서 어떤 가격 한도로 실행했는지** 가 분산된 경우가 많다.
  2. 빠른 슬롯과 복수 venue 구조 때문에 나쁜 체결을 “시장 소음” 으로 넘기기 쉽다.
  3. `manual override`, `emergency unwind`, `fallback route` 는 합법적 예외처럼 보이지만 covert transfer의 은닉 껍데기로 쓰기 좋다.
  4. explicit token transfer 모니터링만으로는 sender loss ↔ receiver gain correspondence를 놓친다.
- **Source signals**:
  - arXiv `2605.13132`, *Extending Blockchain Untraceability with Plausible Deniability* (submitted 2026-05-13)
- **Microstable current status**:
  - `microstable/solana/programs/microstable/src/lib.rs` 와 `keeper/src/` 스캔에서 `jupiter`, `raydium`, `orca`, `amm`, `dex`, `swap`, `bundle`, `jito` 기반 **실제 체결 경로** 는 확인되지 않았다.
  - `rebalance` 는 현재 route execution이 아니라 weight/commit coordination 의미가 강하고, keeper에도 solver/venue adapter가 없다.
  - 따라서 **NOT ACTIVE today**.
  - 다만 향후 DEX 기반 collateral rebalance, treasury unwind, hedge leg, external solver를 붙이면 즉시 재평가해야 한다.
- **Checklist item 74**: ☐ keeper/treasury가 시장 체결을 수행하게 되면 `max price impact + venue allowlist + override dual approval + realized-loss logging + repeated same-beneficiary profit correlation` 을 같은 통제 묶음으로 강제하고, ordinary MEV-looking loss도 covert transfer 가능성으로 triage 할 것

### Solana-Specific Defense Checklist Update
74. ☐ keeper/treasury가 시장 체결을 수행하게 되면 `max price impact + venue allowlist + override dual approval + realized-loss logging + repeated same-beneficiary profit correlation` 을 같은 통제 묶음으로 강제하고, ordinary MEV-looking loss도 covert transfer 가능성으로 triage 할 것

---
<!-- AUTO-ADDED 2026-05-20 (Red Team Daily Evolution) — A123/A124 Anchor typed validation collapse -->

## 2026-05-20 Anchor Typed Validation Collapse Patterns

### A123 — Anchor System Program Identity Collapse / Arbitrary Executable CPI Surrogate
- **Solana context**: `Program<'info, System>` 는 거의 모든 Solana 코드에서 boilerplate처럼 보이기 때문에, 팀이 이를 별도 보안 경계로 잘 보지 않는다. 하지만 Anchor 1.0 계열의 이번 신호는 그 typed wrapper가 실제로는 **임의 executable program acceptance** 로 붕괴할 수 있음을 보여준다.
- **핵심 패턴**: `Program<'info, System>` 가 untyped executable sentinel 경로와 충돌해, 공격자가 다른 executable program을 system program 대신 주입한다. 그러면 downstream CPI/account-creation/payment logic는 **정상 system semantics가 보장된다고 착각한 채** 진행된다.
- **왜 Solana에서 특히 위험한가**:
  1. `system_program` 은 거의 모든 instruction 계정 집합에 있어, surface area가 넓다.
  2. 계정 생성, lamport transfer, rent, PDA bootstrap처럼 “체인 기본 의미” 를 기대하는 곳에 쓰여 피해가 미묘하게 숨을 수 있다.
  3. 리뷰어는 보통 `Program<'info, System>` 자체를 증거로 보고, 별도의 explicit key check를 생략한다.
- **Source signals**:
  - RustSec `RUSTSEC-2026-0144` (published 2026-05-14)
  - GitHub advisory `GHSA-c6rc-8jpp-2fgc`
- **Microstable current status**:
  - `programs/microstable/src/lib.rs` 에 `Program<'info, System>` 사용처가 존재한다 (`:2129`, `:2196`, `:2334`, `:2429`, `:2624`, `:2995`).
  - 그러나 `programs/microstable/Cargo.toml` / `solana/Cargo.lock` 기준 실제 버전은 `anchor-lang = 0.31.1` 이고, RustSec는 `< 1.0.0` 을 unaffected 로 명시한다.
  - 따라서 **NOT AFFECTED today**.
  - 다만 Anchor `1.0.0` / `1.0.1` 구간으로 올라가면, 현재 이미 존재하는 모든 `system_program` call-site가 즉시 재감사 대상이다.
- **Checklist item 75**: ☐ `Program<'info, System>` 를 사용하는 경로는 Anchor major upgrade 시 `actual key == system_program::ID` negative test를 반드시 돌리고, 다른 executable program 주입 케이스를 회귀 테스트로 고정할 것

### A124 — Anchor Interface Owner-Only Type Confusion / `InterfaceAccount` Cross-Type Substitution
- **Solana context**: Solana 프로그램은 같은 owner 아래 여러 account type을 두는 경우가 흔하고, `InterfaceAccount<T>` 는 이런 다중 프로그램/다중 타입 환경에서 추상화 편의 때문에 매력적이다. 이번 신호는 그 wrapper가 잘못 구현되면 **owner는 맞지만 type은 틀린 account** 를 trusted typed state처럼 통과시킬 수 있음을 보여준다.
- **핵심 패턴**: `InterfaceAccount` 가 owner allowlist만 확인하고 discriminator/type binding을 놓친다. 결과적으로 공격자는 **같은 accepted owner 아래의 다른 타입** 을 기대 타입처럼 밀어 넣을 수 있다.
- **왜 Solana에서 특히 위험한가**:
  1. owner check가 통과하면 팀이 type check도 됐다고 착각하기 쉽다.
  2. Token-2022, plugin abstraction, cross-program interface wrapper처럼 interface-based 설계가 늘수록 blast radius가 커진다.
  3. same-owner wrong-type 케이스는 정상 happy-path 테스트로는 거의 드러나지 않는다.
- **Source signals**:
  - RustSec `RUSTSEC-2026-0146` (published 2026-05-18)
  - GitHub advisory `GHSA-429q-fhh4-r6hj`
- **Microstable current status**:
  - `programs/microstable/src/lib.rs` 와 `keeper/src/` 스캔에서 `InterfaceAccount` 사용 흔적이 없다.
  - 코드베이스는 unaffected `anchor-lang 0.31.1` 을 사용 중이다.
  - 따라서 **NOT ACTIVE / NOT AFFECTED today**.
  - 다만 향후 interface-wrapper abstraction을 도입하면 same-owner wrong-type negative test를 릴리스 게이트에 올려야 한다.
- **Checklist item 76**: ☐ `InterfaceAccount<T>` 또는 동급 interface wrapper를 도입할 때는 same-owner / wrong-discriminator substitution negative test를 필수화하고, owner allowlist만으로 type binding이 증명됐다고 간주하지 말 것

### Solana-Specific Defense Checklist Update
75. ☐ `Program<'info, System>` 를 사용하는 경로는 Anchor major upgrade 시 `actual key == system_program::ID` negative test를 반드시 돌리고, 다른 executable program 주입 케이스를 회귀 테스트로 고정할 것
76. ☐ `InterfaceAccount<T>` 또는 동급 interface wrapper를 도입할 때는 same-owner / wrong-discriminator substitution negative test를 필수화하고, owner allowlist만으로 type binding이 증명됐다고 간주하지 말 것

---
<!-- AUTO-ADDED 2026-05-22 (Red Team Daily Evolution) — A126 zero-copy truncation panic -->

## 2026-05-22 Anchor Zero-Copy Truncation Panic Pattern

### A126 — Anchor Zero-Copy Truncation Panic / Discriminator-Only Size Admission Collapse
- **Solana context**: Solana 팀은 `AccountLoader<T>` 나 `#[account(zero)]` 경로를 raw parser보다 안전한 typed wrapper로 여긴다. 하지만 이번 신호는 discriminator만 맞는 **짧은 account data** 가 structured reject가 아니라 panic abort로 바뀔 수 있음을 보여줬다.
- **핵심 패턴**: 코드가 discriminator prefix만 확인하고 typed body 전체 길이를 확인하지 않은 채 zero-copy slice / reinterpretation으로 들어간다. 그러면 `wrong account rejected` 가 아니라 **`correct discriminator + truncated body` 가 availability kill-switch** 가 된다.
- **왜 Solana에서 특히 위험한가**:
  1. zero-copy는 vault, queue, oracle cache, sidecar처럼 hot path에 붙기 쉬워 malformed-input panic이 반복되면 liveness 손실이 커진다.
  2. public instruction은 공격자가 계정 길이와 discriminator를 어느 정도 조절할 수 있어, 잘못된 happy-path test만으로는 안심할 수 없다.
  3. 운영팀은 종종 malformed input reject와 panic abort를 같은 것으로 취급하지만, 실제로는 모니터링·재시도·경보 품질이 크게 달라진다.
  4. `typed wrapper니까 길이 체크도 내부에서 끝났겠지` 라는 리뷰 직관이 가장 큰 함정이다.
- **Source signals**:
  - otter-sec/anchor issue `#4509` (`AccountLoader::{load, load_mut, load_init} and #[account(zero)] panic on under-sized accounts instead of returning AnchorError`, opened 2026-05-21)
  - Anchor commit `b05a219` (`fix(lang): prevent panic on undersized zero-copy account deserialization (#4555)`)
- **Microstable current status**:
  - `microstable/solana/programs/microstable/src/lib.rs` 와 `keeper/src/` 스캔에서 `AccountLoader`, `#[account(zero)]`, `#[account(zero_copy)]`, `bytemuck`, `new_unchecked`, `try_from_unchecked` 사용 흔적은 없다.
  - 온체인 `read_pyth_price_update()` 는 `data.len() >= 8` 선검사 뒤 discriminator와 Borsh decode error로 닫고, keeper `wire::decode_account()` 와 `utils.rs` upgradeable-loader decode는 필요한 최소 길이를 먼저 확인한다.
  - 따라서 **NOT ACTIVE today**.
  - 다만 향후 zero-copy refactor를 붙이면 A122와 별개로 truncated-body panic regression을 따로 막아야 한다.
- **Checklist item 77**: ☐ zero-copy / fixed-layout account decode에서는 discriminator 일치만 확인하고 바로 typed slice에 들어가지 말고, `disc.len() + size_of::<T>()` full-length 검사를 먼저 강제하며 `correct discriminator + short body` 회귀 테스트를 필수화할 것

### Solana-Specific Defense Checklist Update
77. ☐ zero-copy / fixed-layout account decode에서는 discriminator 일치만 확인하고 바로 typed slice에 들어가지 말고, `disc.len() + size_of::<T>()` full-length 검사를 먼저 강제하며 `correct discriminator + short body` 회귀 테스트를 필수화할 것

---
<!-- AUTO-ADDED 2026-05-24 (Red Team Daily Evolution) — B81 imperfect commitment in sealed MEV auctions -->

## 2026-05-24 Sealed MEV Auction Builder-Defection Pattern

### B81 — Imperfect Commitment in Sealed MEV Auctions / Builder Ex-Post Bundle Replication
- **Solana context**: Solana에서는 Jito block engine, private relay, bundle path가 종종 “public mempool보다 안전한 anti-MEV 제출 경로” 로 이해된다. 그러나 이번 신호는 그 경로가 안전하려면 ordering privacy만이 아니라 **builder가 본 payload를 그대로 존중할 credible commitment** 도 필요하다는 점을 보여준다.
- **핵심 패턴**: searcher/keeper가 sealed bundle을 올리면 builder는 winning bid와 payload를 모두 본다. 그런데 builder를 경매 결과에 묶는 장치가 약하면, builder는 그 전략을 복제·치환·지연·재협상해 **원래 searcher가 가져가야 할 surplus를 ex post로 흡수** 할 수 있다.
- **왜 Solana에서 특히 위험한가**:
  1. Jito/private relay는 anti-MEV control처럼 도입되기 쉬워, 팀이 오히려 그 경로의 trust assumption을 덜 의심한다.
  2. 빠른 슬롯과 bundle economics 때문에 builder-side appropriation은 public mempool leak보다 포렌식이 더 어렵다.
  3. liquidation, treasury unwind, keeper rebalance처럼 가치가 큰 flow는 한 번 private path에 얹히면 builder neutrality를 사실상 보안 가정으로 받아들이기 쉽다.
  4. commit/reveal은 keeper intent 은닉에는 도움될 수 있지만, **builder가 reveal 이후 payload를 재사용하는 위험** 까지 자동으로 막아주지는 않는다.
- **Source signals**:
  - arXiv `2605.22667`, *Imperfect Commitment in Maximal Extractable Value Auctions* (submitted 2026-05-21)
- **Microstable current status**:
  - `microstable/solana/programs/microstable/src/lib.rs`, `keeper/src/main.rs`, `keeper/src/rebalance.rs` 스캔에서 `Jito`, `bundle`, `sendBundle`, `block engine`, `private relay` 흔적은 확인되지 않았다.
  - 현재 keeper `rebalance` 는 commit/reveal coordination을 사용하지만 builder auction 제출기가 아니라 일반 RPC 기반 조율에 가깝다.
  - 따라서 **NOT ACTIVE today**.
  - 다만 향후 Jito/private bundle path로 keeper execution을 옮기면, “public mempool 노출이 없다” 는 이유만으로 anti-MEV가 해결됐다고 보면 안 되고 B81을 즉시 재평가해야 한다.
- **Checklist item 78**: ☐ Jito/private relay/sealed bundle execution을 도입할 때는 builder neutrality를 기본 가정으로 두지 말고, `submitted intent ↔ realized inclusion` 사후 대조, high-value bundle dual approval, builder-side appropriation anomaly logging, public-path fail-open 금지를 함께 설계할 것

### Solana-Specific Defense Checklist Update
78. ☐ Jito/private relay/sealed bundle execution을 도입할 때는 builder neutrality를 기본 가정으로 두지 말고, `submitted intent ↔ realized inclusion` 사후 대조, high-value bundle dual approval, builder-side appropriation anomaly logging, public-path fail-open 금지를 함께 설계할 것

---
<!-- AUTO-ADDED 2026-05-27 (Red Team Daily Evolution) — B82 out-of-order ACK identity rebinding -->

## 2026-05-27 ACK-Driven Trusted-Peer Rebinding Pattern

### B82 — Out-of-Order Control-Plane ACK Identity Rebinding / Trusted-Peer Rewrite
- **Solana context**: Solana keeper, relayer, off-chain signer, price-poster, operator mesh는 온체인 안전성만큼이나 **누구와 세션을 맺고 누구의 endpoint를 신뢰하느냐** 가 중요하다. 이번 신호는 ACK/handshake message가 단순 상태 업데이트가 아니라, **다음 단계에서 자금을 맡길 peer identity 자체를 바꾸는 권한 경계** 가 될 수 있음을 보여준다.
- **핵심 패턴**: 클라이언트나 sidecar가 세션 진행 중 **out-of-order ACK** 를 받아 trusted peer / arbitrator / node address를 공격자 endpoint로 갱신한다. 그러면 deposit, multisig bootstrap, signing coordination, recovery flow가 공격자와의 세션 위에서 계속 진행된다.
- **왜 Solana에서 특히 위험한가**:
  1. 많은 Solana 시스템은 on-chain instruction보다 off-chain coordinator, RPC, keeper mesh, signer service가 먼저 state transition을 결정한다.
  2. 빠른 슬롯과 재시도 로직 때문에 stale ACK / retry ACK / fallback notice가 정상 복구 메시지처럼 보이기 쉽다.
  3. endpoint 교체가 config drift가 아니라 runtime message 처리 문제면, 감사가 네트워크/UX 코드로 밀어 보안 경계에서 놓치기 쉽다.
  4. value-bearing instruction 전에 peer identity가 고정됐다고 착각하면, 실제론 **pre-fund 단계에서 trust root가 바뀌는 invisible compromise** 가 된다.
- **Source signals**:
  - SlowMist Hacked front page — **RetoSwap** (event 2026-05-20, fetched 2026-05-27 KST)
- **Microstable current status**:
  - `microstable/solana/keeper/src/` repo-wide scan에서 `ack`, `arbitrator`, `peer` rebinding, handshake-driven node rewrite state machine은 확인되지 않았다.
  - reviewed live path는 `KeeperConfig` 의 `rpc_url`, `secondary_rpc_url`, `hermes_url` 을 로컬 config에서 읽고 `main.rs` / `oracle.rs` 가 그 configured endpoint에만 연결한다.
  - 따라서 현재는 **NOT ACTIVE today**.
  - 다만 향후 remote signer / operator sidecar / dynamic failover mesh / session-based relayer를 붙이면 B82는 즉시 실전 relevance를 가진다.
- **Checklist item 79**: ☐ ACK / handshake / failover notice / peer-update message가 trusted endpoint를 바꿀 수 있다면, `session id + monotonic phase/epoch + prior peer hash + explicit rebind approval` 없이는 peer identity를 갱신하지 말고, `out-of-order ACK`·`stale ACK`·`cross-session replay` 회귀 테스트를 필수화할 것

### Solana-Specific Defense Checklist Update
79. ☐ ACK / handshake / failover notice / peer-update message가 trusted endpoint를 바꿀 수 있다면, `session id + monotonic phase/epoch + prior peer hash + explicit rebind approval` 없이는 peer identity를 갱신하지 말고, `out-of-order ACK`·`stale ACK`·`cross-session replay` 회귀 테스트를 필수화할 것

---

### B100. Peer-Rotation Pending-VAA Redemption Bricking

- **Solana context**: bridge and messaging programs that rotate trusted peers, managers, or transceiver authorities through PDA-backed config state.
- **Core pattern**: a new peer assignment overwrites the only stored identity for a `(config, chain_id)` pair, so older VAAs or receipts still in flight fail redemption after the rotation.
- **Why it matters**: the chain remains live, but historical messages become unredeemable unless the protocol preserves overlap, versioning, or a grace window.
- **Microstable current status**: NOT ACTIVE
- **Checklist item 100**: preserve historical peer overlap for a bounded window, and add regression coverage for `old peer still redeemable` after rotation.

### Solana-Specific Defense Checklist Update

100. ☐ Peer rotation, guardian swap, or transceiver rewrite must keep historical redemption paths alive for already-emitted messages until a bounded expiry or explicit migration completes.

<!-- AUTO-ADDED 2026-05-28 (Red Team Daily Evolution) — A128 serialized shrink-tail ghost bytes -->

## 2026-05-28 Serialized Shrink-Tail Ghost-Byte Pattern

### A128 — Anchor Serialized-Account Shrink-Tail Ghost Bytes / Post-Shrink Stale-Byte Reinterpretation
- **Solana context**: Solana account는 같은 backing buffer를 오래 재사용하고, migration helper / custom codec / TLV-like extension parser / foreign reader가 공존하기 쉽다. 이번 신호는 **logical state가 짧아졌다고 해서 raw bytes까지 사라지는 것은 아니다** 는 점을 공식화한다.
- **핵심 패턴**: typed account가 더 짧게 serialize될 때 old payload tail을 zeroize하지 않으면, 공격자는 이전에 심어둔 residual bytes를 남긴 채 겉보기엔 benign한 shorter state로 shrink할 수 있다. 이후 다른 parser나 extension walker가 새 logical end 밖의 tail을 다시 읽으면 **ghost state** 가 부활한다.
- **왜 Solana에서 특히 위험한가**:
  1. 한 account를 on-chain program, migration helper, off-chain decoder가 각각 다른 codec/consumed-length 가정으로 읽는 경우가 흔하다.
  2. Solana는 TLV/extension-like tail parsing, custom metadata suffix, reserved padding 재활용이 많아 **dead bytes가 다시 semantic surface** 로 바뀌기 쉽다.
  3. happy-path 테스트는 보통 deserialize된 값만 확인하고 raw tail zeroization은 놓친다.
  4. same-size backing buffer 안에서의 shorter reserialize는 `realloc` 없이 일어나므로, 리뷰어가 storage ghost 문제를 과소평가하기 쉽다.
- **Source signals**:
  - otter-sec/anchor PR `#4603` — `Pad shrunken serialized account tails` (patch dated 2026-05-27)
- **Microstable current status**:
  - `microstable/solana/programs/microstable/Cargo.toml`, `keeper/Cargo.toml` 기준 repo는 `anchor-lang/anchor-spl/anchor-client 0.31.1` 을 사용하며, reviewed code에 Anchor `lang-v2::SerializedAccount` path는 없다.
  - `programs/microstable/src/lib.rs:3023-3033` 의 `write_anchor_account()` 는 tail scrub 없이 payload를 다시 쓰지만, 현재 reviewed 대상 `ProtocolState`, `CircuitBreakerState`, `CollateralVault` 는 fixed-width state라 immediate exploit surface는 보이지 않는다.
  - repo-wide 스캔에서 `Vec`, `String`, TLV-style variable-length account state writeback은 확인되지 않았다.
  - 따라서 **NOT ACTIVE today**.
  - 다만 향후 variable-length account migration, custom codec, reserved-tail semantics를 도입하면 A128은 즉시 실전 relevance를 가진다.
- **Checklist item 80**: ☐ variable-length account를 shorter reserialize하는 경로에서는 `old_len 추적 + new_len..old_len tail zeroization + raw-byte postcondition test` 를 필수화하고, logical deserialize success만으로 이전 state가 지워졌다고 간주하지 말 것

### Solana-Specific Defense Checklist Update
80. ☐ variable-length account를 shorter reserialize하는 경로에서는 `old_len 추적 + new_len..old_len tail zeroization + raw-byte postcondition test` 를 필수화하고, logical deserialize success만으로 이전 state가 지워졌다고 간주하지 말 것

## 2026-06-03 Anchor Optional-Sentinel / Tail-Scrub Reinforcement

- **Anchor PR #4617** (`Fix v2 CPI optional sentinel handles`) 는 optional CPI account `None` 가 invoked program id sentinel meta로 encode되는 path를 고쳤다. 핵심 교훈은 **absence를 identity value와 같은 값 공간에 싣는 순간, framework special-case가 곧 auth/dispatch boundary** 가 된다는 점이다.
- **Anchor PR #4603** (`Pad shrunken serialized account tails`) 는 shorter serialized writeback 후 `new_len..old_len` tail scrub을 추가했다. 즉 Solana account에서 **logical delete / shrink는 raw-byte zeroization까지 끝나야 truly dead state** 라는 점을 공개적으로 재확인했다.
- 따라서 Solana 리뷰에서는 아래 둘을 함께 본다.
  1. optional / unset / `None` 상태가 **presence bit** 없이 sentinel pubkey, program id, default value로 운반되는가
  2. shorter reserialize / migration / custom codec writeback 후 old tail이 남아 다른 parser에서 다시 semantic surface가 되는가

**Microstable current status**:
- `solana/programs/microstable/src/lib.rs:1179-1188,2360-2364` 의 `Pubkey::default()` 사용은 빈 `user_position` 초기화 sentinel에 한정되고, 이후 same-PDA + `constraint = user_position.owner == user.key()` 로 다시 결박돼 현재 auth-collapse lane으로 보이지 않는다.
- `solana/programs/microstable/src/lib.rs:3018-3031` 의 `write_anchor_account()` 는 tail scrub이 없지만, 현재 reviewed state는 fixed-width account 위주이고 repo-wide scan에서 variable-length account migration / `SerializedAccount` 기반 shrink path는 확인되지 않았다.
- 그래서 **today verdict = NOT ACTIVE**, 다만 향후 optional external authority object, peer manifest, variable-length account migration이 들어오면 즉시 재평가 대상이다.

**Sources**:
- https://github.com/otter-sec/anchor/pull/4617
- https://github.com/otter-sec/anchor/pull/4603

---
<!-- AUTO-ADDED 2026-06-05 (Red Team Daily Evolution) — A130 CPI return-data snapshot gap -->

## 2026-06-05 Anchor CPI Return-Data Snapshot Pattern

### A130 — Anchor CPI Return-Data Invoke-Time Snapshot Gap / Same-Program Late-Overwrite
- **Solana context**: Solana return-data는 instruction 전체가 공유하는 전역 버퍼다. `Return<T>` 같은 typed helper를 쓰면 많은 팀이 값을 "이미 캡처한 handle" 로 느끼지만, 실제 구현이 lazy read면 **같은 프로그램으로 가는 나중 CPI가 earlier trusted result를 덮어써도 그대로 통과** 할 수 있다.
- **핵심 패턴**: caller가 trusted CPI의 `Return<T>` wrapper를 받아 둔 뒤 `.get()` 을 늦게 호출한다. 그 사이 attacker-influenced flow가 **같은 program id** 로 한 번 더 CPI를 날려 return-data를 같은 타입으로 덮어쓰면, old path는 `program_id` 검사를 통과하면서도 **wrong call instance** 의 값을 읽는다.
- **왜 Solana에서 특히 위험한가**:
  1. many reviewers stop at `program_id` provenance validation and never model **temporal freshness** of return-data.
  2. shared return-data buffer는 account graph에 남지 않아, later same-program overwrite가 감사/포렌식에서 잘 안 보인다.
  3. quote helper, simulation helper, permission helper처럼 “나중에 읽어도 되겠지” 라는 사용 습관과 잘 결합한다.
  4. 동일 `program_id` 이므로 A116류 provenance alarm이 울리지 않아 patched 후에도 blind spot이 남는다.
- **Source signals**:
  - otter-sec/anchor PR `#4624` — `fix(lang): snapshot CPI return data for Return::get()` (merged 2026-06-04)
  - otter-sec/anchor commit `e5a4715` (`get() (#4624)`)
- **Microstable current status**:
  - `microstable/solana/programs/microstable/Cargo.toml` 는 `anchor-lang = 0.31.1` 이고, live-path scan에서 `programs/microstable/src/lib.rs` / `keeper/src/` 에 `Return::<T>`, `get_return_data`, `set_return_data` 사용 흔적은 없다.
  - 따라서 **NOT ACTIVE today**.
  - 다만 future CPI quote/view helper를 도입하면 **invoke-time snapshot 또는 immediate decode before any later CPI** 를 릴리스 게이트로 강제해야 한다.
- **Checklist item 81**: ☐ CPI return-data helper는 `program_id` 검증만으로 충분하다고 보지 말고, trusted CPI 직후 `(program_id, bytes)` 를 snapshot/decode한 뒤 later same-program CPI overwrite 회귀 테스트를 필수화할 것

### Solana-Specific Defense Checklist Update
81. ☐ CPI return-data helper는 `program_id` 검증만으로 충분하다고 보지 말고, trusted CPI 직후 `(program_id, bytes)` 를 snapshot/decode한 뒤 later same-program CPI overwrite 회귀 테스트를 필수화할 것

## 2026-06-13 Anchor Custom Discriminator Nullification Pattern

### A132 — Anchor Custom Discriminator Nullification / Empty-Prefix Type Boundary Collapse
- **Solana context**: Anchor의 account discriminator는 단순 메타데이터가 아니라 **typed account admission boundary** 다. custom discriminator override를 허용하는 순간, 그 prefix 자체가 auth/type separation의 일부가 된다.
- **핵심 패턴**: old validation이 `0` literal만 막고 `b""`, `[]`, `[0; N]`, `&[0, (0)]`, `b"\x00\x00"` 같은 empty/all-zero-equivalent 표현을 놓치면, 개발자나 악성 변경이 **비어 있거나 의미 없는 discriminator** 를 가진 account type을 ship할 수 있다. 그러면 runtime gate는 `exact type identity` 보다 `same owner + decodable body` 에 가까운 형태로 약화된다.
- **왜 Solana에서 특히 위험한가**:
  1. Solana program은 같은 owner 아래 여러 PDA/state variant를 많이 두므로, discriminator prefix가 약해지면 sibling account confusion이 바로 현실 surface가 된다.
  2. migration / backward-compat 작업에서 "구버전과 맞추려고 discriminator를 조절" 하는 유혹이 크다.
  3. keeper/off-chain decoder도 Anchor typed layout을 전제로 삼는 경우가 많아, on-chain과 off-chain이 함께 잘못된 안전감에 빠질 수 있다.
  4. deserialize success가 곧 type authenticity라는 착각을 만들기 쉽다.
- **Source signals**:
  - otter-sec/anchor commit `e47eda0` — `fix account zeroed discriminator detection (#4645)` (fetched 2026-06-13)
- **Microstable current status**:
  - reviewed live path `programs/microstable/src/lib.rs` 에 `#[account(discriminator = ...)]` override 사용은 보이지 않았다.
  - `read_pyth_price_update()` 는 `data.len() >= 8` + exact discriminator equality를 먼저 강제한다.
  - keeper `wire::decode_account()` 역시 explicit 8-byte discriminator mismatch를 먼저 reject한다.
  - 따라서 **NOT ACTIVE today**.
  - 다만 future compatibility migration이나 foreign-account shim에서 custom discriminator override를 도입하면 즉시 재평가 대상이다.
- **Checklist item 82**: ☐ custom discriminator override를 도입할 때는 empty/all-zero equivalent (`b""`, `[]`, `[0; N]`, ref-wrapped zero forms) 금지 + same-owner/wrong-type negative tests + off-chain decoder exact-prefix regression을 함께 묶을 것

### Solana-Specific Defense Checklist Update
82. ☐ custom discriminator override를 도입할 때는 empty/all-zero equivalent (`b""`, `[]`, `[0; N]`, ref-wrapped zero forms) 금지 + same-owner/wrong-type negative tests + off-chain decoder exact-prefix regression을 함께 묶을 것

## 2026-06-16 Anchor Inner-Instruction Event Elision Pattern

### A133 — Anchor Inner-Instruction Event Elision / CPI Event-Plane Blindness
- **Solana context**: Solana 팀은 Anchor `emit!`, `emit_cpi!`, `program.addEventListener()`, log subscription을 종종 단순 observability가 아니라 **keeper trigger / anomaly detector / settlement reconciler / ops actuator input** 으로 승격시킨다. 이때 event plane은 읽기 전용 로그가 아니라 **off-chain privileged branch의 조건문** 이 된다.
- **핵심 패턴**: old event parser가 inner instruction(CPI)에서 emit된 이벤트를 누락하거나 wrong program/depth로 귀속하면, 공격자는 privileged state transition을 **직접 outer log가 아닌 CPI 내부 emit 경로** 로 밀어 넣어 watcher가 "이 이벤트는 없었다" 고 오판하게 만들 수 있다.
- **왜 Solana에서 특히 위험한가**:
  1. 많은 팀이 on-chain access control은 엄격하게 보면서도, event consumer는 SDK helper가 알아서 맞게 파싱한다고 믿는다.
  2. Solana의 CPI-heavy 구조에서는 outer instruction만 보면 정상처럼 보이지만, 실제 business signal은 inner helper에서 emit될 수 있다.
  3. alert/pause/reconcile bot이 event 감지를 근거로 움직이면, parser blind spot은 단순 telemetry miss가 아니라 **automation non-trigger** 로 이어진다.
  4. 포렌식에서도 "이벤트가 안 찍혔다" 는 관찰이 곧 "그 경로가 실행되지 않았다" 는 증거처럼 오해되기 쉽다.
- **Source signals**:
  - otter-sec/anchor issue `#4450` — `Events not being detected in inner instruction logs`
  - otter-sec/anchor commit `0bc86d6` — `Fix inner instruction events not being detected (#4451)` (merged 2026-06-11)
- **Microstable current status**:
  - `microstable/solana/programs/microstable/src/lib.rs`, `keeper/src/`, `scripts/`, `tests/` live-path scan에서 `program.addEventListener`, `EventParser`, `onLogs`, `logsSubscribe`, `emit!`, `emit_cpi!` 기반 privileged actuator path는 확인되지 않았다.
  - 현재 keeper는 RPC/quorum/oracle freshness 중심 로직이며, Anchor event stream을 pause/reconcile/settlement authority 입력으로 쓰는 흐름은 보이지 않는다.
  - 따라서 **NOT ACTIVE today**.
  - 다만 future dashboard / ops bot / reconciliation worker가 Anchor events를 보안 경계로 승격하면 즉시 재평가 대상이다.
- **Checklist item 83**: ☐ event-driven keeper / monitor / reconciler가 있으면 outer log만 믿지 말고 **inner CPI event detection regression** 을 고정하며, privileged action은 `event observed` 단독 근거가 아니라 account/state diff·signature·source program/depth 검증과 함께 묶을 것
- **Checklist item 84**: ☐ zk/attestation/bridge batch settlement를 도입할 때는 `processed_rows == proven_rows == credited_rows == withdrawable_rows` effect-set equality invariant를 강제하고, **valid proof + partial executor subset** 회귀 테스트를 필수화할 것

### Solana-Specific Defense Checklist Update
83. ☐ event-driven keeper / monitor / reconciler가 있으면 outer log만 믿지 말고 **inner CPI event detection regression** 을 고정하며, privileged action은 `event observed` 단독 근거가 아니라 account/state diff·signature·source program/depth 검증과 함께 묶을 것


## 2026-06-23 QUIC Sparse-Fragment Reassembly Memory Exhaustion Pattern

### B83 — QUIC Out-of-Order Stream Gap Memory Exhaustion / Solana RPC Fragment-Hole Liveness Kill
- **Solana context**: Solana keeper와 RPC stack은 `solana-client` 아래에서 QUIC(`quinn` / `quinn-proto`)를 깊게 의존한다. 따라서 on-chain logic이 안전해도, QUIC reassembly가 깨지면 oracle freshness, tx confirmation, rebalance liveness가 함께 흔들린다.
- **핵심 패턴**: malformed packet이 아니라 **early-gap를 남긴 out-of-order fragment stream** 을 반복 주입해 receiver-side assembler가 sparse fragment를 과도한 메모리 오버헤드와 함께 계속 붙잡게 만든다. 프로세스는 즉시 죽지 않아도 RSS가 늘고 RPC path가 사실상 마비된다.
- **왜 Solana에서 특히 위험한가**:
1. 많은 Solana 팀이 `quinn-proto` 를 직접 쓰지 않더라도 `solana-client` 전이 의존성으로 이미 끌고 들어온다.
2. 장애가 crash가 아니라 **부분적 liveness 저하** 로 나타나면, operator는 RPC provider flake나 chain congestion으로 오판하기 쉽다.
3. stale oracle / confirm timeout / failover churn은 결국 protocol safety gate를 발동시켜 **가치 탈취 없이도 서비스 정지** 를 유발한다.
4. 기존 B58을 패치했더라도, 이번 클래스는 **panic이 아닌 memory exhaustion** 이라 별도 regression과 버전 문턱이 필요하다.
- **Source signals**:
- RustSec `RUSTSEC-2026-0185` / `GHSA-4w2j-m93h-cj5j` (issued 2026-06-22)
- quinn PR `#2694`
- **Microstable current status**:
- `microstable/solana/Cargo.lock` 는 여전히 **`quinn-proto 0.11.13`** 을 해석하며, patch floor는 **`>= 0.11.15`** 다.
- 같은 lockfile에는 **`solana-client 2.3.13` → `solana-quic-client 2.3.13` → `quinn-proto 0.11.13`** 경로가 남아 있다.
- 2026-07-15 reachability 재검토에서 current keeper source는 HTTP JSON-RPC `RpcClient` 와 `send_transaction_with_config` 만 구성하며, `TpuClient`, QUIC client, WebSocket, PubSub client 생성 경로는 확인되지 않았다.
- 따라서 dependency는 남아 있지만 현재 원격 공격 경계는 **NOT REACHABLE / INFO-LATENT** 다. 향후 TPU/QUIC 제출 경로를 도입하기 전 패치 버전을 강제해야 한다.
- **Checklist item 85**: ☐ keeper lockfile / SBOM gate에서 **`quinn-proto >= 0.11.15`** 를 강제하고, QUIC reconnect churn + RSS growth + RPC latency 상승을 함께 모니터링하며, incident mode에서는 patched/non-QUIC fallback 경로를 즉시 전환 가능하게 둘 것

### Solana-Specific Defense Checklist Update
85. ☐ keeper lockfile / SBOM gate에서 **`quinn-proto >= 0.11.15`** 를 강제하고, QUIC reconnect churn + RSS growth + RPC latency 상승을 함께 모니터링하며, incident mode에서는 patched/non-QUIC fallback 경로를 즉시 전환 가능하게 둘 것

## 2026-07-01 Anchor Commitment Shadow-Downgrade Pattern

### B84 — Commitment Shadow-Downgrade / Finality-Policy Desynchronization
- **Solana context**: Solana keeper나 relayer는 흔히 `confirmed` / `finalized` commitment를 safety policy처럼 설정하고, 그 설정이 account fetch, latest blockhash, signature polling, send-and-confirm 전 구간에 동일하게 적용된다고 믿는다. 하지만 client helper가 내부에서 더 약한 commitment를 박아두면, 보안 경계는 config 파일에 적힌 정책이 아니라 **실제로 호출된 helper의 숨은 default** 로 결정된다.
- **핵심 패턴**: 코드가 stronger commitment를 설정해도 helper 내부가 `processed()` 또는 다른 약한 경로로 state/confirmation을 읽고, 상위 로직은 그것을 이미 policy-compliant 결과처럼 취급한다. 그러면 팀은 `finalized` 를 쓴다고 생각하지만 실제 privileged branch는 **provisional state** 를 근거로 열릴 수 있다.
- **왜 Solana에서 특히 위험한가**:
  1. `processed` / `confirmed` / `finalized` 차이가 속도 문제처럼 보이기 쉬워, 이 설정이 auth boundary라는 감각이 약하다.
  2. Anchor / SDK helper는 여러 RPC 단계를 convenience API 하나로 감싸므로, 내부 downgrade가 코드 리뷰에서 잘 안 보인다.
  3. Solana는 빠른 슬롯 덕분에 localnet/devnet에서는 이런 drift가 잘 드러나지 않아 test green이 false confidence를 준다.
  4. keeper가 follow-up tx, settle, unlock, pause 해제를 자동으로 이어 붙이면 provisional-state 오판이 곧 value-sensitive action으로 이어진다.
- **Source signals**:
  - Anchor commit `ab55fe8` — `client: Fix ignored commitment level (#4666)` (merged 2026-06-29)
- **Microstable current status**:
  - `microstable/solana/Cargo.lock` 는 `anchor-client 0.31.1` 를 포함하지만, reviewed `keeper/src/` live path에서 `anchor_client` import/use는 확인되지 않았다.
  - current keeper는 raw `RpcClient` 를 직접 쓰며 `CommitmentConfig::confirmed()` 와 일부 `processed()` 호출을 **명시적으로** 사용한다.
  - 따라서 오늘 기준 B84는 **NOT ACTIVE today** 다. 현재 노출은 숨은 downgrade가 아니라, 의도된 soft-finality policy(B50 carry-forward)에 더 가깝다.
  - 다만 future refactor가 Anchor client helper를 privileged keeper path에 다시 올리면 즉시 재평가 대상이다.
- **Checklist item 86**: ☐ privileged keeper / relayer / settlement flow에서 commitment policy를 설정했으면, account fetch·blockhash fetch·send-confirm·signature polling이 **같은 commitment를 실제로 사용한다는 propagation regression** 을 고정하고, hard-coded `processed()` / `confirmed()` default가 config policy를 몰래 약화시키지 못하게 할 것

### Solana-Specific Defense Checklist Update
86. ☐ privileged keeper / relayer / settlement flow에서 commitment policy를 설정했으면, account fetch·blockhash fetch·send-confirm·signature polling이 **같은 commitment를 실제로 사용한다는 propagation regression** 을 고정하고, hard-coded `processed()` / `confirmed()` default가 config policy를 몰래 약화시키지 못하게 할 것

## 2026-07-02 Anchor Subtractive-Realloc Refund Pattern

### A135 — Anchor Subtractive Realloc Rent-Refund Siphon / Extra-Lamport Payer Reassignment
- **Solana context**: Solana PDA는 metadata와 lamports를 한 계정에 함께 들고 있기 쉬워, 개발자가 `realloc` 를 단지 layout helper로 오해하기 쉽다. 그런데 shrink 방향 `realloc` 는 바이트만 줄이는 것이 아니라 **새 rent floor 위 lamports를 `realloc::payer` 로 돌려보내는 transfer primitive** 다.
- **핵심 패턴**: value-bearing PDA가 extra lamports를 들고 있을 때 subtractive `realloc` 를 허용하면, 공격자는 shrink path와 `realloc::payer` binding을 이용해 **rent savings가 아니라 surplus lamports 전체** 를 payer 쪽으로 빼낼 수 있다. 계정은 살아남기 때문에 감사/운영이 “단순 schema update” 로 착각하기 쉽다.
- **왜 Solana에서 특히 위험한가**:
  1. rent, close, realloc semantics가 계정 생명주기 API로 흩어져 있어 value transfer 관점이 약해지기 쉽다.
  2. migration / metadata compaction / variable-length state trim은 보통 low-risk maintenance code로 분류돼 vault threat model 밖으로 밀린다.
  3. `realloc::payer` 는 비용 지불자처럼 보여도 shrink 시점에는 **refund recipient authority** 가 된다.
  4. shrink 후 계정 discriminator와 owner가 멀쩡하면, value가 이미 빠졌다는 사실이 사후 점검에서 늦게 드러난다.
- **Source signals**:
  - Anchor commit `3958d5b` — `warn about subtractive realloc refund footgun in v1 (#4664)` (merged 2026-06-29)
- **Microstable current status**:
  - `microstable/solana/programs/microstable/src/lib.rs` 와 `keeper/src/` repo-wide scan에서 Anchor `realloc`, `realloc::payer`, `AccountLoader` 기반 shrink path는 확인되지 않았다.
  - current live path의 lamport mutation은 escrow/treasury claim 정산과 rent top-up helper에 국한되며, framework-mediated shrink refund surface는 보이지 않는다.
  - 따라서 오늘 기준 **A135는 NOT ACTIVE today** 다.
  - 다만 future PDA migration에서 lamports를 쥔 state account를 in-place shrink하면 즉시 재평가 대상이다.
- **Checklist item 87**: ☐ value-bearing PDA에는 subtractive `realloc` 를 금지하고, shrink가 불가피하면 `post_lamports == pre_lamports - exact_rent_delta` 와 refund recipient binding을 테스트로 고정하며, `realloc::payer` 를 임의 caller 입력으로 받지 말 것

### Solana-Specific Defense Checklist Update
87. ☐ value-bearing PDA에는 subtractive `realloc` 를 금지하고, shrink가 불가피하면 `post_lamports == pre_lamports - exact_rent_delta` 와 refund recipient binding을 테스트로 고정하며, `realloc::payer` 를 임의 caller 입력으로 받지 말 것

## 2026-07-03 Hybrid Validator Path-Downgrade Pattern

### A136 — Hybrid Validation-Path Selector Downgrade / Self-Asserted Issuer Fallback Forgery
- **Solana context**: Solana 팀도 점점 on-chain state만 보지 않고 **off-chain attestation / issuer registry / proof-of-reserve artifact / partner credential** 를 keeper나 dashboard gate에 연결한다. 이때 validator가 `registry-backed strict path` 와 `decentralized fallback path` 를 함께 가지면, selector 하나가 **authority strength** 자체를 바꿀 수 있다.
- **핵심 패턴**: canonical validator는 그대로인데, untrusted metadata가 **"이번 검증은 약한 fallback으로 해도 된다"** 는 선택을 내려 strong issuer-binding path를 건너뛴다. 그러면 공격자는 issuer branding + self-hosted profile/URL + own wallet/keypair만으로도 **validator-passed artifact** 를 만들 수 있다.
- **왜 Solana에서 특히 위험한가**:
  1. Solana 앱은 dashboard / keeper / partner bridge / reserve monitor에 off-chain JSON, PDF metadata, DID, registry payload를 섞어 쓰기 쉬워 path selector가 UI plumbing처럼 숨는다.
  2. `proof anchored on-chain` 이라는 사실이 issuer authenticity까지 보장하는 것처럼 오해되기 쉽다.
  3. fallback path는 "decentralized mode" 나 "offline survivability" 라는 좋은 이름으로 들어오므로, stronger path보다 약한 provenance guarantees가 릴리스에서 정상화되기 쉽다.
  4. validator code는 하나라서 리뷰어가 **"검증기는 바뀌지 않았다"** 고 안심하지만, 실제 공격면은 **무슨 검증을 생략하게 만들 수 있느냐** 에 있다.
- **Source signals**:
  - arXiv `2606.31462` — *A forgery attack on the Block.co blockchain-based digital credential certification system* (published 2026-06-30)
- **Microstable current status**:
  - reviewed live path `programs/microstable/src/lib.rs`, `keeper/src/`, `keeper/src/hermes.rs` 에 issuer DID / URL / wallet provenance validator나 registry-vs-fallback selector surface는 보이지 않았다.
  - current Pyth / Hermes / write-authority flow는 untrusted payload가 **더 약한 trust root로 downgrade** 할 수 있는 구조가 아니라, feed allowlist와 trusted authority pinning 쪽에 가깝다.
  - 따라서 **NOT ACTIVE today** 다.
  - 다만 future partner attestation, reserve certificate ingestion, proof-of-reserve PDF/JSON, DID/issuer registry를 붙이면 즉시 재평가 대상이다.
- **Checklist item 88**: ☐ off-chain issuer / attestation / reserve-proof validator에 strong registry path와 fallback path가 공존하면, **path selector 자체를 auth-critical input** 으로 취급하고 untrusted metadata가 stronger verification을 비활성화하지 못하게 하며, forged-but-self-consistent fallback artifact negative test를 릴리스 게이트로 둘 것

### Solana-Specific Defense Checklist Update
88. ☐ off-chain issuer / attestation / reserve-proof validator에 strong registry path와 fallback path가 공존하면, **path selector 자체를 auth-critical input** 으로 취급하고 untrusted metadata가 stronger verification을 비활성화하지 못하게 하며, forged-but-self-consistent fallback artifact negative test를 릴리스 게이트로 둘 것

## 2026-07-04 Anchor Custom-Cluster Scheme Boundary Reinforcement

- **Solana context**: Solana 개발/운영 툴은 `Anchor.toml`, CLI flag, test harness, local script를 통해 custom cluster URL을 자주 받는다. 팀은 대개 이를 "HTTP(S) RPC endpoint string" 으로 이해하지만, parser가 `starts_with("http")` 같은 느슨한 판정을 쓰면 **transport boundary 자체** 가 흐려질 수 있다.
- **핵심 패턴**: 입력이 `http://` 나 `https://` 인지 **정확히** 검증하지 않고, 단지 `http*` prefix만 보면 `httpx://`, `http+unix://`, `https+foo://` 류 custom scheme가 통과할 수 있다. 그러면 리뷰어와 operator는 여전히 "HTTP RPC만 받는다" 고 믿는데, 실제 parser/output path는 **예상과 다른 connector / socket / ws-derivation lane** 으로 흘러갈 수 있다.
- **왜 Solana에서 특히 위험한가**:
  1. Anchor/SDK helper는 cluster URL 하나에서 HTTP RPC + WebSocket URL을 함께 파생시키므로, input parser bug가 **두 transport plane** 을 동시에 오염시킨다.
  2. localnet/devnet 스크립트는 편의상 custom endpoint를 자주 받아들이므로, production-grade exact-scheme validation이 빠지기 쉽다.
  3. 이 클래스는 generic config injection(B18)보다 더 좁고 교활하다. endpoint host를 바꾸지 않아도, **허용된 것처럼 보이는 문자열 형태만으로 transport semantics** 를 바꿀 수 있다.
  4. "URL parse 성공" 과 "우리가 의도한 RPC transport boundary 안에 있다" 는 다른 명제다.
- **Source signals**:
  - Anchor commit `3f0255a` — `fix(client): reject non-http custom cluster URL schemes (#4741)` (merged 2026-07-03)
- **Microstable current status**:
  - `microstable/solana/keeper/src/config.rs` 는 `extract_https_host()` 에서 **정확히 `https://` prefix** 만 허용하고, allowlist도 parsed host에 다시 결박한다.
  - live keeper path는 `main.rs` 에서 raw `RpcClient::new_with_commitment(...)` 를 직접 만들며, reviewed code에서는 `anchor_client::Cluster::from_str` 사용이 보이지 않았다.
  - `Anchor.toml` 의 provider는 static `localnet` 이고, current live runtime RPC path는 custom scheme이 아니라 allowlisted HTTPS URL로 제한된다.
  - 따라서 오늘 기준 이 reinforcement는 **NOT ACTIVE today** 다.
  - 다만 future tool/script/test helper가 Anchor client의 custom cluster parsing에 다시 의존하면 즉시 재평가 대상이다.
- **Checklist item 89**: ☐ cluster / RPC URL parser는 `http` prefix가 아니라 **exact `http`/`https` scheme equality** 를 강제하고, 파생 WebSocket URL 생성 전에도 scheme을 재검증하며, allowlist를 raw string이 아니라 **parsed scheme + host + port policy** 에 묶을 것

### Solana-Specific Defense Checklist Update
89. ☐ cluster / RPC URL parser는 `http` prefix가 아니라 **exact `http`/`https` scheme equality** 를 강제하고, 파생 WebSocket URL 생성 전에도 scheme을 재검증하며, allowlist를 raw string이 아니라 **parsed scheme + host + port policy** 에 묶을 것

## 2026-07-09 Async Share-Mint Lifecycle Pattern

### A137 — External Share-Mint Lifecycle Authority / Async Claim-Path Brick
- **Solana context**: Solana의 Token-2022 extension surface는 direct drain만 문제가 아니다. 특히 **async deposit/redemption vault** 가 외부 share mint를 받아 queue를 나중에 settle하는 구조에서는, share mint가 곧 **claim/refund/redeem completion authority surface** 가 된다.
- **핵심 패턴**: protocol이 pre-configured share mint를 받지만 `MintCloseAuthority`, freeze authority, `default-frozen` 같은 adjacent lifecycle authority를 죽이지 않는다. 그러면 attacker/compromised operator는 vault core accounting을 깨지 않고도 **mint close** 또는 **reserve/pending-vault freeze** 로 queue settlement를 브릭할 수 있다.
- **왜 Solana에서 특히 위험한가**:
  1. many teams stop after moving **mint authority** to a PDA and forget that `MintCloseAuthority` / freeze / default-frozen are separate levers.
  2. sync vault에서는 nuisance처럼 보이는 권한이 async vault에서는 **future completion precondition** 이 된다.
  3. Solana token accounts / mints / queue extensions가 분리돼 있어, authority inventory가 한 곳에 안 모이면 adjacent lifecycle control이 빠지기 쉽다.
  4. 포렌식 때도 “queue just failed to settle” 로 보일 뿐, root cause가 share mint lifecycle authority였다는 점이 늦게 드러난다.
- **Distinct from B44**: B44는 active delegate / `PermanentDelegate` 로 **token movement authority** 가 남아 direct drain이 가능한 패턴이다. A137은 **async queue completion이 external lifecycle authority에 hostage 되는 liveness-collapse** 패턴이다.
- **Microstable current status**:
  - `microstable/solana/programs/microstable/src/lib.rs` 는 classic SPL Token via `anchor_spl::token` 을 쓰고, protocol-owned mint/vault를 직접 초기화한다.
  - reviewed live path에는 external share mint onboarding, async deposit/redemption queue, `pending_vault`, Token-2022 extension acceptance가 없다.
  - 따라서 **NOT ACTIVE today** 다.
  - 다만 future RWA / queued redemption / external share-token integration을 붙이면 즉시 재평가 대상이다.
- **Checklist item 90**: ☐ async vault / queued redemption 구조에서 external share mint를 받으면 **mint authority 외에** `MintCloseAuthority`, freeze authority, `default-frozen`, external lifecycle controller까지 inventory하고, protocol-owned or burned 상태를 release gate로 고정할 것
- **Checklist item 91**: ☐ `request created` 와 `request can still settle later` 를 다른 invariant로 분리하고, zero-supply close / reserve freeze / pending-vault freeze가 queued claim/refund/redeem을 브릭하지 못한다는 negative test를 필수화할 것

### Solana-Specific Defense Checklist Update
90. ☐ async vault / queued redemption 구조에서 external share mint를 받으면 **mint authority 외에** `MintCloseAuthority`, freeze authority, `default-frozen`, external lifecycle controller까지 inventory하고, protocol-owned or burned 상태를 release gate로 고정할 것
91. ☐ `request created` 와 `request can still settle later` 를 다른 invariant로 분리하고, zero-supply close / reserve freeze / pending-vault freeze가 queued claim/refund/redeem을 브릭하지 못한다는 negative test를 필수화할 것

## 2026-06-05 Token-2022 `init_if_needed` Constraint-Carveout Reinforcement

- **Anchor PR #4632** (`Document that Token2022 extension constraints are not checked with init_if_needed`, merged 2026-06-04) 는 새 exploit primitive를 추가했다기보다, 팀이 `init_if_needed` 를 "create-or-validate" 로 읽으며 놓치기 쉬운 **scope carveout** 을 공식 문서에 못 박았다.
- 핵심 교훈은 `extensions::*` constraint가 써 있어도 **초기화 경로와 검증 경로가 동일하지 않을 수 있다** 는 점이다. 즉, 개발자는 Token-2022 extension invariant가 항상 enforced 된다고 느끼지만 실제로는 `init_if_needed` 분기에서 빈틈이 남을 수 있다.
- 현재 Microstable live path는 classic SPL Token + ATA path만 사용하고, `Token2022`, `token_2022`, `extensions::*`, mint extension constraint 사용 흔적이 없다. 그래서 **NOT ACTIVE today**.
- 다만 future Token-2022 adoption에서는 이것을 **A113 Token-2022 Extension Authority-Meta Elision** 과 **META-58 Default-Path / Scope-Carveout Responsibility Gap** 강화 신호로 취급해야 한다. "constraint가 선언돼 있다" 와 "모든 분기에서 실제 검증된다" 는 다른 명제다.

**Additional sources**:
- https://github.com/otter-sec/anchor/pull/4624
- https://github.com/otter-sec/anchor/commit/e5a4715e9cad1d7e66f18244325b82aa880a0ecd
- https://github.com/otter-sec/anchor/pull/4632
- https://github.com/otter-sec/anchor/commit/94df365f8442a3acb6403ba4348d1b5b0a90f3ed

## 2026-07-16 State-Transition and Controller-Blind Flow Patterns

### A139 — Collateral-Factor Zeroing Liquidation Dead Path

- A Solana risk/governance instruction that sets a collateral weight or factor to zero must not accidentally disable liquidation, redemption, or forced unwind for positions created under the old factor.
- Model `new entry disabled`, `existing exposure can exit`, and `asset fully removed` as three different states.
- Current Microstable has no debt/liquidation engine and zero weight does not block pro-rata redemption, so this is **NOT ACTIVE**.
- **Checklist item 92**: ☐ for every collateral-offboarding transition, prove that existing debt/claims remain liquidatable or redeemable after new entry is disabled

### A140 — Duplicate Registration Accounting Reset

- Solana program registration instructions must reject an already-initialized PDA/key instead of reserializing a zero/default accounting record over live state.
- Retry-safe automation should distinguish create, configure, and migrate instructions; cumulative accounting fields must never be reset by a registration retry.
- Current Microstable canonical PDAs use `init`; the only analogous force-reinit path is excluded from the default build behind `devnet-admin`.
- **Checklist item 93**: ☐ replay every initialize/register/migrate instruction against existing state and assert failure or strict accounting preservation

### A141 — Sponsored Self-Churn Volume Quota Poisoning / Controller-Blind Flow Inflation

- **Signal**: arXiv `2607.12575` measured x402 settlements and showed how gas sponsorship plus meta-transaction indirection lets one linked operator manufacture apparently independent activity.
- **Solana-specific path**: low transaction fees, fee-payer separation, address fan-out, and priority-fee sponsorship make signer count a weak proxy for economic independence. A bot can cycle the same SPL-token principal across wallets while each transaction remains valid.
- If an Anchor program increments a global gross-flow counter and uses it as a hard quota, fee curve, or circuit-breaker input, the attacker can consume the shared safety budget before honest users arrive.
- Current Microstable's per-slot gross counters are controller-blind. A first 1.5%-of-supply redemption followed by a second redemption consuming the remaining recalculated allowance (about 1.455% of initial supply) can fill the slot cap. The effect is bounded to a slot and repeated cycling incurs protocol and capital costs, so the current rating is **LOW / CONDITIONAL**.
- Keeper `should_throttle_redemptions` is not currently amplified by this path because production evaluation passes `recent_volume = 0`; wiring real volume into it later must include adversarial self-churn tests.
- **Checklist item 94**: ☐ test global flow/rate limits against one beneficial controller cycling the same principal through many fee-payer/signer addresses; do not equate signer count with independent demand
- **Checklist item 95**: ☐ pair controller-blind gross safety caps with net-flow, short-horizon capital-reuse, sponsor concentration, and bounded-starvation monitoring before using volume for fees or automated risk state

### Solana-Specific Defense Checklist Update
92. ☐ for every collateral-offboarding transition, prove that existing debt/claims remain liquidatable or redeemable after new entry is disabled
93. ☐ replay every initialize/register/migrate instruction against existing state and assert failure or strict accounting preservation
94. ☐ test global flow/rate limits against one beneficial controller cycling the same principal through many fee-payer/signer addresses; do not equate signer count with independent demand
95. ☐ pair controller-blind gross safety caps with net-flow, short-horizon capital-reuse, sponsor concentration, and bounded-starvation monitoring before using volume for fees or automated risk state

---

## 2026-07-17 Stake-Account Reincarnation and Anchor Reload Drift

### A142 — Solana Account Reincarnation + Cached Lifecycle Desync

- **Source**: Certora Solana Stake Pool report (`2026-07-16`)
- **Solana context**: closed/reinitialized account lifecycle에서 계정 역할/소유권/퍼시스턴트 캐시가 분리되면, 다시 할당된 같은 pubkey 또는 같은 슬롯 연계 자원이 이전 권한/형태를 떠안아 잘못된 계정 타입 경로로 들어갈 수 있다.
- **Mechanism**: close/close-like transition 직후에도 캐시/인터페이스 단의 이전 owner/discriminator 기대치가 남아 있으면, 재초기화된 상태를 “기존 라이프사이클 연속체”로 처리하게 된다. 특히 수치형 라이프사이클 상태와 잔고 보존이 결합되면, 오인한 쿼터 계산/결제 경로/권한 판정이 가능한 경로가 열린다.
- **Microstable current status**:
  - `microstable/solana/programs/microstable/src/lib.rs`와 `keeper/src/`에서 스테이크형 close/reinit 또는 닫힘 후 재초기화 패턴은 발견되지 않았다.
  - `AccountLoader`/`new_unchecked`/`try_from_unchecked`가 직접적으로 재초기화 캐시 데싱크를 유도하는 형태로 쓰이지 않는다.
  - 따라서 **NOT ACTIVE today**.
  - 향후 지표형 스테이크/펀딩/재초기화 계정 설계를 붙이면 **A142를 즉시 재평가**할 것.
- **Checklist item 96**: ☐ account lifecycle mutation (`close`/`reinit`/`force_reset`) 이후 동일 지점에서 owner/discriminator/cached state를 동기화하고 재시도 가능성이 없음을 state-machine test로 고정할 것
- **Checklist item 97**: ☐ close-reinitialize 경계에서 이전 캐시 기반 계정 재활용을 block하고, 실제 계정 타입·서명·권한 재생성 경로를 각각 분리해 테스트할 것

### A95 reinforcement — Anchor `LazyAccount::unload()` 재검증 보류점

- **Source/trigger**: non-public release Anchor boundary scan (reload/unload 경계) and `anchor-lang` history from recent reports.
- **Solana context**: `LazyAccount::unload()` 계열 패턴은 Anchor 마이그레이션 시점에서 owner/discriminator 재검증/캐시 정합성을 다시 점검해야 한다.
- **Microstable status**: 현재 Microstable은 Anchor `0.31.1` 고정이고 `LazyAccount::unload()` 경로가 보이지 않아 즉시 적용 경로는 없음.
- **Reinforcement guidance**:
  - Anchor 1.0/1.1 업그레이드 시 프레임워크-기본값 변화(`reload`/`unload` 신뢰 경계)가 `protocol-level` 권한 판단을 건드리지 않는지 확인.
  - 라이프사이클 경계 재검증을 문서화하고, `owner`/`discriminator` 불일치 시 fail-fast 테스트를 릴리스 게이트에 넣을 것.

### Solana-Specific Defense Checklist Update
96. ☐ account lifecycle mutation (`close`/`reinit`/`force_reset`) 이후 동일 지점에서 owner/discriminator/cached state를 동기화하고 재시도 가능성이 없음을 state-machine test로 고정할 것
97. ☐ close-reinitialize 경계에서 이전 캐시 기반 계정 재활용을 block하고, 실제 계정 타입·서명·권한 재생성 경로를 각각 분리해 테스트할 것

---

## 2026-07-19 Encrypted-Ordering Reaction Gap and Anchor Namespace Reinforcement

### A143 — Encrypted-Mempool Correction Exclusion / Self-Authored State-Distortion Claim

- **Solana context**: Jito/BAM, private bundles, encrypted orderflow, commit/open execution을 도입하면 public frontrunning은 줄어도 **reveal 후 adaptive correction이 들어갈 시간** 도 함께 사라질 수 있다. 공격자는 자기 transaction payload를 이미 알고 있으므로 victim-order visibility가 없어도 된다.
- **Mechanism**: attacker가 sealed batch 안에서 mark/oracle-adjacent state, pool skew, dynamic-fee input, auction signal을 움직이고, 그 state를 소비하는 funding/rebate/redemption/keeper-reward claim도 보유한다. 공개 후 정직한 searcher는 왜곡을 보지만 committed batch에 들어갈 수 없고, settlement가 먼저 실행되면 attacker가 uncorrected state로 지급받는다.
- **Distinct from A110**: A110은 receipt admission을 spam으로 막는다. A143은 admission/decryption이 정상이어도 **information schedule이 correction을 settlement 뒤로 미루는 문제** 다.
- **Microstable current status**:
  - live program에는 large rebalance용 `pending_rebalance_commit` / reveal이 있다.
  - 그러나 private/encrypted batch, Jito submission, perpetual funding, auction settlement은 없고, reveal된 target weight로 같은 window에 지급되는 claim도 없다.
  - `redeem()`은 actual vault deposits 기준 pro-rata payout이라 새 weight reveal이 공격자 payout을 직접 키우지 않는다.
  - 따라서 **NOT ACTIVE today**. future private ordering + dynamic fee/reward/settlement 결합 시 즉시 재평가한다.
- **Checklist item 98**: ☐ encrypted/private ordering을 도입하면 attacker-known/honest-unknown self-authored transaction을 threat model에 넣고, state-linked payout은 `reveal → correction window → settle` 순서를 강제할 것

### A112/D52 Reinforcement — Anchor `declare_program!` Foreign-IDL Namespace Collision

- **Signal**: Anchor commit `d2b2c0a` (`fix(declare-program): preserve IDL namespace boundaries`, merged 2026-07-16).
- foreign IDL의 `Key` 같은 defined type가 `anchor_lang::Key` prelude item과 충돌해 generated binding을 깨뜨릴 수 있어, Anchor가 IDL-defined account/event/type를 `__defined` namespace로 격리했다.
- 현재 공개 diff가 입증하는 영향은 **compile/build integrity failure** 이며 runtime authority confusion exploit은 아니다. 따라서 새 번호를 만들지 않고 A112(raw IDL trust)와 D52(generated parser/schema ambiguity)를 강화한다.
- Microstable은 Anchor `0.31.1`을 사용하고 repo scan에서 `declare_program!`이 보이지 않아 **NOT ACTIVE**다.
- **Checklist item 99**: ☐ foreign IDL codegen은 untrusted compiler input으로 취급하고 prelude/reserved-name collision corpus를 빌드 테스트하며, generated definitions를 명시적 namespace 밖으로 glob-import하지 말 것

### Solana-Specific Defense Checklist Update
98. ☐ encrypted/private ordering의 state-linked payout은 attacker-known self-authored mutation을 포함해 `reveal → correction window → settle` 순서를 검증할 것
99. ☐ foreign IDL codegen은 reserved/prelude-name collision 테스트와 explicit generated namespace 격리를 릴리스 게이트로 둘 것

---

## 2026-07-22 DeFiTuna Solvency Precision Fail-Open

### A144 — Positive Collateral Truncated to Zero → Empty-Position Solvency Fail-Open

- **Solana context**: CLMM/aggregator 경로는 극단 tick, raw token decimals, Q64.64 fixed-point, 라우터가 반환한 dust를 한 instruction 안에서 결합한다. 이때 양수 collateral value를 `u64`로 floor한 뒤 `0`을 “빈 포지션” sentinel로 재사용하면, **실제 자산은 공격자 LP로 이동했고 부채는 남았는데도 health check는 비어 있다고 판정**할 수 있다.
- **Confirmed incident**: DeFiTuna Lending (`2026-07-16`, 약 `$569,601 USDC`). 공격자는 거의 빈 TUNA/USDC pool과 extreme-tick limit liquidity를 만들고, zero-collateral position에서 borrowed USDC를 embedded Jupiter route로 흘렸다. 받은 494 raw TUNA의 평가액 약 `0.9077417`이 `to_num::<u64>()`에서 `0`으로 절삭됐고, `is_healthy()`의 `total == 0 || ...` 분기가 비영 부채 포지션을 healthy로 승인했다.
- **Mandatory Solana checks**:
  1. health 비교는 collateral/debt를 같은 fixed-point domain에 유지하고, transfer boundary 밖에서 조기 정수화를 금지한다.
  2. `total == 0` shortcut에는 반드시 `debt == 0`을 함께 요구한다.
  3. arbitrary Jupiter/Orca/Raydium route 뒤 actual terminal token balance와 exact terminal mint/pool을 재검증한다.
  4. `epsilon`, `1 raw unit - epsilon`, extreme tick, zero user collateral + non-zero loan shares, attacker-owned terminal liquidity를 negative test로 고정한다.
  5. `debt > 0 && valued_collateral < minimum_accounting_unit`는 fail-closed liquidation/abort 상태여야 한다.
- **Microstable current status**:
  - current program/keeper에는 per-user debt, health factor, liquidation, leveraged LP, Jupiter/Orca arbitrary swap route가 없다.
  - redemption은 tracked vault deposits와 total supply의 pro-rata 계산이며 `total == 0 => healthy` 같은 debt-bearing shortcut이 없다.
  - 따라서 **NOT ACTIVE today**. lending/router 기능 도입 시 A144를 release-blocking suite로 승격한다.
- **Sources**:
  - https://www.certik.com/blog/defituna-incident-analysis
  - https://github.com/DefiTuna/tuna-sdk/blob/6a0e6b80b089e86cf4f59391ea7e10ee983c483e/rust-sdk/client/src/implementation/tuna_position.rs#L45-L85
- **Checklist item 100**: ☐ Solana debt/health 계산은 양수 dust collateral을 integer zero로 절삭한 뒤 empty-position shortcut으로 우회할 수 없게 하고, `debt > 0 => total > 0 && full health evaluation` 불변식을 extreme-tick/zero-collateral/arbitrary-route 테스트로 고정할 것

### Solana-Specific Defense Checklist Update
100. ☐ debt/health 계산에서 `total == 0`을 healthy로 쓰지 말고 같은 precision domain의 `debt == 0`을 함께 증명하며, positive-dust→zero 경계와 attacker-owned terminal liquidity를 negative test로 고정할 것

---

## 2026-07-27 x402 Sponsored ATA Rent Extraction

### A145 — Facilitator Fee-Payer Instruction Smuggling / Sponsored ATA Rent Extraction

- **Signal**: arXiv `2607.19545`, *When HTTP 402 Meets the Blockchain: Risks on Emerging x402 Payments* (USENIX Security 2026, submitted `2026-07-21`).
- **Solana context**: x402 Solana 결제 payload는 직렬화된 `VersionedTransaction`이며 facilitator가 fee payer로 서명할 수 있다. 따라서 payment proof는 단순 서명 증거가 아니라 **실행 가능한 instruction graph + sponsor budget request**다.
- **Mechanism**: 검증기가 amount/mint/recipient만 보고 최종 instruction set, program ID, account metas, signer/writable bits를 정확히 고정하지 않으면 공격자가 정상 `transfer_checked` 옆에 attacker-owned ATA 생성을 끼울 수 있다. facilitator가 rent-exempt deposit과 수수료를 내고, attacker는 ATA를 비운 뒤 `CloseAccount`로 lamports를 자기 주소에 회수하거나 대량 계정을 방치해 sponsor 자본을 잠근다.
- **Why existing checks miss it**:
  1. payment amount가 정확하고 settlement도 성공하므로 B79류 unpaid-service alarm이 울리지 않는다.
  2. fee payer는 signer이지만 생성된 ATA의 token authority가 아니므로 **비용 지불자와 환급 통제자**가 분리된다.
  3. nonce deduplication은 동일 proof replay만 막고 fresh owner/mint tuple의 rent churn은 막지 못한다.
  4. Solana의 한 transaction 안에서 compute-budget, ATA creation, token transfer가 자연스럽게 조합돼 extra instruction이 정상 SDK plumbing처럼 보인다.
- **Measured risk evidence**: 논문은 facilitator-funded ATA creation `37,959`건, 약 `77.3 SOL`의 rent deposit, 그리고 3회 미만 transfer 뒤 닫힌 ATA 비율 `60.59%`를 관측했다. 저자들은 이 수치를 confirmed exploitation이 아니라 abuse와 일치하는 risk signal로 제한했다.
- **Microstable current status**:
  - 요청된 `programs/microstable_core/src/lib.rs`는 없고 실제 live path는 `programs/microstable/src/lib.rs`다.
  - keeper에는 x402/facilitator/attacker-supplied `VersionedTransaction` fee sponsorship path가 없다.
  - `Mint`는 `user: Signer`, canonical user/protocol ATA constraints를 요구하며 attacker-selected ATA를 생성하지 않는다.
  - `init_if_needed` 대상 `UserPosition`의 payer도 `user`다.
  - 따라서 **NOT ACTIVE today**. future gasless mint/redeem, paid keeper API, agent-to-agent payment, sponsored relay가 붙으면 즉시 release-blocking gate로 전환한다.
- **Checklist item 101**: ☐ sponsored Solana settlement는 최종 compiled message의 instruction 순서, program IDs, accounts, signer/writable bits를 exact allowlist로 고정하고, unquoted ATA creation·alternate token program·address-table 추가·extra signer를 거부할 것
- **Checklist item 102**: ☐ facilitator가 ATA rent를 지원하면 ATA를 declared recipient+mint에서 canonical derive하고, beneficial-controller별 누적 sponsor budget과 close-refund destination을 sponsor/escrow에 결박하며 create→close→recreate churn 테스트를 필수화할 것

### Solana-Specific Defense Checklist Update
101. ☐ sponsored transaction은 nominal transfer fields만 검증하지 말고 final compiled instruction graph와 facilitator lamport delta를 deterministic manifest에 결박할 것
102. ☐ sponsor-funded ATA의 owner/authority/refund recipient를 분리 검토하고 fresh wallet/mint fan-out 및 close/recreate에도 누적 비용 한도가 유지되는지 검증할 것

### B86 State-Invariant Blockspace Saturation / Safety-Actuator Starvation

- **Signal**: arXiv `2604.00234v2` (`posted 2026-07-21`) + arXiv `2607.24172` (`submitted 2026-07-27`).
- **Solana context**: Solana 같은 고처리량 체인에서는 공격자가 꼭 단일 PDA write-lock을 잡지 않아도 된다. 서로 다른 계정과 route를 쓰는 probe/state-invariant transaction을 대량으로 밀어 넣어 **global inclusion/confirmation pressure** 를 만들면, oracle refresh·manual fallback·emergency shutdown 같은 safety actuator가 정시에 안 들어갈 수 있다.
- **Why this differs from B64**: B64는 특정 writable PDA의 lock queue를 경제적으로 선점한다. B86은 동일 계정을 건드리지 않아도 blockspace와 confirmation budget만으로 defensive deadline을 태울 수 있다.
- **Microstable code evidence**:
  - `keeper/src/utils.rs` 의 `send_instructions()` 는 generic `Transaction::new_signed_with_payer` 경로로 tx를 만들고 송신하지만, current repo scan에서 `ComputeBudgetInstruction::set_compute_unit_price` 기반 **dynamic priority fee escalation** 은 보이지 않는다.
  - `keeper/src/monitor.rs` 의 `emergency_shutdown`, `keeper/src/oracle.rs` 의 manual oracle mode enable / fallback update가 모두 이 generic submission lane에 의존한다.
  - 따라서 current Microstable은 **time-sensitive actuator correctness** 는 강하지만, **adversarial inclusion pressure** 에 대한 방어는 약하다.
- **Checklist item 108**: ☐ safety-critical keeper tx (`oracle update`, `manual fallback`, `emergency shutdown`) 는 일반 tx와 분리된 priority-fee escalation lane, deadline-aware retry, blockspace-starvation telemetry를 가져야 한다
- **Checklist item 109**: ☐ write-lock contention이 없어도 state-invariant/probe spam 하에서 confirmation window가 안전하게 유지되는지 stress test로 검증하고, fixed `confirmed()` polling window를 security parameter로 관리할 것

### A146 Oracle Verifier Zero-Default Acceptance — Solana Application

- **Solana-specific pattern**: Pyth receiver program writes `RawPythVerificationLevel::Full` or `Partial { num_signatures }` into on-chain account data. Downstream consumers (like Microstable) deserialize this enum and trust the Pyth receiver's internal verification semantics without independently re-verifying signatures.
- **Attack surface**: if the Pyth receiver program is upgraded, forked, or has a bug where `Full` is written without proper signature checks, all downstream consumers accept unverified prices.
- **Microstable code**: `read_pyth_price_update()` in `programs/microstable/src/lib.rs:3243` matches on `RawPythVerificationLevel::Full => {}` and rejects `_ => PythVerificationLevelTooLow`. Keeper `oracle.rs:497` mirrors this check.
- **Defense gap**: neither the on-chain program nor the keeper independently verifies Pyth signature count or signer set. The trust is entirely delegated to the Pyth receiver program.
- **Checklist item 103**: ☐ any oracle integration (Pyth, Switchboard, custom) must either independently verify the signature set or pin the oracle receiver program to a verified deploy hash and monitor upgrades
- **Checklist item 104**: ☐ zero-valued verification fields (zero sig count, zero pubkey, default enum) must be rejected by construction, not just by matching against a known-good variant

### A147 Trusted Forwarder Price Injection — Solana Application

- **Solana-specific pattern**: the `PYTH_TRUSTED_WRITE_AUTHORITY` constant (`3fimeXDHiEK9oeJX6XM1rXNoavTCWhzbxNXVmwFzh6Kk`) is a single point of trust. If this authority key is compromised at the Pyth infrastructure level, an attacker can push arbitrary prices into Pyth accounts that Microstable will accept.
- **Microstable defense layers**: write-authority allowlist (`is_allowed_pyth_write_authority`), price bounds (`PRICE_MIN`/`PRICE_MAX`), confidence cap (`ORACLE_CONFIDENCE_MAX`), staleness limit, TWAP smoothing, circuit breaker, and cross-RPC validation.
- **Residual risk**: infrastructure-level compromise bypasses all consumer-side checks. No protocol-level recovery path exists if Pyth pushes persistently wrong prices.
- **Checklist item 105**: ☐ for critical DeFi protocols, implement a secondary independent oracle (e.g., Switchboard or Chainlink) that must agree within a bound, or implement an emergency price-floor that limits maximum extractable value per slot

### A148 Deprecated Feed Phantom Valuation — Solana Application

- **Solana-specific pattern**: `set_pyth_feed` can disable a vault by setting `pyth_price_feed = Pubkey::default()`. The vault struct persists with its last-known `price`, `twap_price`, and `total_deposits` fields.
- **Microstable defense**: oracle update skips vaults with `pyth_price_feed == Pubkey::default()`. Mint path checks `vault_oracle_degraded()` which checks slot staleness. But `assert_invariants` still reads all 4 vaults.
- **Attack surface**: if a vault is retired (feed disabled) but its `price` field is not zeroed, and `assert_invariants` uses `price` for aggregate checks, the stale price could influence accounting.
- **Checklist item 106**: ☐ retiring a vault must atomically zero `price`, `twap_price`, `confidence`, and exclude the vault from aggregate valuation in `assert_invariants`
- **Checklist item 107**: ☐ add an invariant: `require!(pyth_price_feed == Pubkey::default() implies price == 0)` to enforce that disabled feeds cannot echo stale prices

### Solana-Specific Defense Checklist Update
103. ☐ oracle receiver / adapter trust는 `enum says Full` 에서 멈추지 말고, receiver deploy hash / upgrade path / weak verification artifact rejection까지 포함해 운영 모니터링할 것
104. ☐ zero/default/identity verification artifact는 known-good variant mismatch가 아니라 **invalid by construction** 으로 거부할 것
105. ☐ push-based oracle/forwarder를 쓰면 consumer-side sanity bound와 별도 독립 oracle 또는 emergency price floor를 둘 것
106. ☐ retiring a vault must atomically zero `price`, `twap_price`, `confidence`, and exclude the vault from aggregate valuation in `assert_invariants`
107. ☐ `pyth_price_feed == Pubkey::default() => price == 0` 불변식을 코드와 테스트에 동시에 고정할 것
108. ☐ safety-critical keeper tx (`oracle update`, `manual fallback`, `emergency shutdown`) 는 일반 tx와 분리된 priority-fee escalation lane, deadline-aware retry, blockspace-starvation telemetry를 가져야 한다
109. ☐ write-lock contention이 없어도 state-invariant/probe spam 하에서 confirmation window가 안전하게 유지되는지 stress test로 검증하고, fixed `confirmed()` polling window를 security parameter로 관리할 것

### Transaction Simulation Preview Divergence

- **Signal**: arXiv `2607.28747` (2026-07-30) — transaction simulation phishing against blockchain wallets.
- **Mechanism**: attacker crafts a contract whose execution path depends on mutable on-chain state, so `simulateTransaction` or wallet preview shows a benign result while the actual committed transaction routes value to attacker-controlled accounts.
- **Microstable relevance**: current live path uses `simulateTransaction` only in devnet/e2e scripts and not as a wallet-signing trust root. Exact preview-phishing variant is therefore **NOT ACTIVE** today, but any future preview gate or operator approval flow must treat simulation output as advisory only.
- **Checklist item 110**: ☐ any transaction preview/simulation used for approval must pin the exact slot, account set, and program graph, then re-check those same inputs at signing time
- **Checklist item 111**: ☐ do not let `simulateTransaction` results alone authorize custody or payout; require a post-sim manifest match or a deterministic on-chain state assertion before signature

### Relay Verification Cache Poisoning / Unverified Event Acceptance

- **Signal**: RustSec `RUSTSEC-2026-0231`, `RUSTSEC-2026-0232`, `RUSTSEC-2026-0224` (2026-07-31 ~ 2026-08-02) — relay auth challenge memory exhaustion, processing of unverified relay events, and verification cache poisoning.
- **Mechanism**: memoized verification or partial admission in an off-chain relay can turn cache hits into trusted state, letting stale or forged events bypass signature validation or exhaust relay memory before the real admission predicate runs.
- **Microstable relevance**: **NOT ACTIVE today**. The current live path has no relay auth plane, but any future queue, gossip bridge, or off-chain admission cache must treat verification state as part of the cache key.
- **Checklist item 112**: ☐ cache keys must include event hash, signer, nonce, expiry, and verification status; `seen` is never equivalent to `verified`
- **Checklist item 113**: ☐ admission caches must fail closed on verification miss / auth-challenge replay rather than converting stale cache hits into trusted messages

### Solana-Specific Defense Checklist Update
110. ☐ transaction preview/simulation used for approval must pin the exact slot, account set, and program graph, then re-check those same inputs at signing time
111. ☐ `simulateTransaction` results alone must never authorize custody or payout; require a post-sim manifest match or deterministic on-chain state assertion before signature
112. ☐ cache keys for any future relay / admission cache must include event hash, signer, nonce, expiry, and verification status; `seen` is never equivalent to `verified`
113. ☐ admission caches must fail closed on verification miss / auth-challenge replay rather than promoting stale cache hits into trusted messages

### Zero-Copy Deserialization Composite-Type Validation Bypass

- **Signal**: RustSec `RUSTSEC-2026-0233`, `RUSTSEC-2026-0234`, `RUSTSEC-2026-0235` (2026-08-04) — rkyv 0.8.8–0.8.16 safe checked deserialization has structural validation gaps for composite types.
- **Mechanism (three sub-patterns)**:
  1. **Shared-pointer metadata confusion**: validation caches validated pointees by address+type but not metadata (e.g., slice length). Multiple Rc/Arc/weak pointers sharing a data address but using different metadata cause the second pointer to skip pointee validation → forged slice length → OOB read via safe API.
  2. **Hash-table count mismatch**: verifier accepts malformed ArchivedHashTable where occupied bucket count ≠ declared length → OOB read in later lookup, validation, or deserialization.
  3. **Relative-pointer range confusion**: insufficient archive range validation lets invalid relative pointers reach `ArchivedString::deserialize` → heap use-after-free under AddressSanitizer.
- **Why the `checked` label is a false promise**: each per-entry validation check fires correctly; the gap is in **cross-entry and cross-metadata invariants** — the validator never asks "does the metadata on pointer N match the metadata used when the shared target was first validated?"
- **Microstable relevance**: **NOT ACTIVE today**. Microstable uses borsh 0.10.4 (not rkyv). No `AccountLoader` or `#[account(zero)]` path in the codebase. However, the meta-pattern transfers to any deserialization framework that caches or skips validation for composite types.
- **Checklist item 114**: ☐ if rkyv is ever adopted for off-chain state parsing, pin ≥ 0.8.17; fuzz the `checked_deserialize` entrypoint with AddressSanitizer for every collection type
- **Checklist item 115**: ☐ audit borsh upgrade changelogs for validation-cache changes; treat `BorshDeserialize::try_from_slice` as necessary-but-not-sufficient and layer explicit length/metadata assertions at the application boundary for nested collections
- **Checklist item 116**: ☐ any off-chain keeper code that deserializes untrusted JSON/Rust structs from API responses must use checked deserialization and validate collection lengths independently

### Solana-Specific Defense Checklist Update
114. ☐ if rkyv is ever adopted for off-chain state parsing, pin ≥ 0.8.17; fuzz `checked_deserialize` with ASan for every collection type
115. ☐ audit borsh upgrade changelogs for validation-cache changes; layer explicit length/metadata assertions at the application boundary for nested collections
116. ☐ any off-chain keeper code that deserializes untrusted API responses must use checked deserialization and validate collection lengths independently
117. ☐ if ruint or any big-integer crate is adopted, pin ≥ fixed versions; do not rely solely on `checked_*` API for security-critical range validation — add independent bounds assertions
118. ☐ fuzz arithmetic paths with edge-case bit widths (U160, U256) and shift amounts near limb/word boundaries
119. ☐ any future verification/signature cache must bind keys to full event hash + signer + nonce + timestamp + verification-status; never promote unverified relay events on cache hit alone
120. ☐ if a keeper-level signature cache is added for Hermes/Pyth updates, include full payload hash + signer set + timestamp in the cache key — not just a payload digest or accumulator address

### Custom-Crypto Degenerate-Point Universal Signature Forgery

- **Signal**: RustSec `RUSTSEC-2026-0240` (2026-08-09) — dcrypt-sign <2.0.0, Ed25519 identity public keys permit universal signature forgery.
- **Mechanism**: a custom Ed25519 implementation accepts the Edwards identity point as a public key. A signature with R = B, S = 1 then verifies for every message. Noncanonical and small-order inputs are also accepted, widening the forgery surface.
- **Why this matters for Solana**: Solana uses Ed25519 for transaction signing. While the Solana runtime's built-in verification is not affected, any off-chain component (keeper, relayer, monitoring, auth service) that pulls in a custom Ed25519 crate inherits its correctness. A keeper that verifies keeper-quorum signatures via a vulnerable crate would accept forged authorizations.
- **Microstable relevance**: **NOT ACTIVE today**. On-chain uses Solana native ed25519. Keeper uses `solana-sdk`. No dcrypt-* dependency.
- **Checklist item 121**: ☐ audit all off-chain signature verification paths for library provenance; any non-`solana-sdk` Ed25519/ECDSA verifier must pass Wycheproof test vectors and reject identity/small-order/noncanonical points
- **Checklist item 122**: ☐ add a CI test that asserts `verify(PK_IDENTITY, arbitrary_msg, SIG_CRAFTED) == false` for every signature verification library in the dependency tree

### Streaming AEAD Structure Non-Authentication

- **Signal**: RustSec `RUSTSEC-2026-0239` (2026-08-09) — dcrypt-symmetric <2.0.0, streaming AEAD does not authenticate stream structure.
- **Mechanism**: per-frame AEAD tag validates, but stream-level ordering, completeness, termination, and length fields are unauthenticated. Attacker can truncate, replay, reorder frames, or trigger large allocations.
- **Microstable relevance**: **NOT ACTIVE today**. No streaming AEAD in keeper or on-chain. Transport uses TLS.
- **Checklist item 123**: ☐ any future keeper-to-keeper encrypted channel must authenticate stream structure: bind sequence, length, final flag, stream ID, and version into AEAD AAD; enforce authenticated finality

### Safe-API Type-Erasure Undefined Behavior

- **Signal**: RustSec `RUSTSEC-2026-0242` (2026-08-09) — dcrypt-api <2.0.0, safe ErrorRegistry APIs cause UB via type erasure.
- **Mechanism**: safe public APIs internally use `Box<E> → raw ptr → Box<()>` type erasure. Unchecked cast on retrieval enables type confusion. Concurrent access enables UAF. `#![forbid(unsafe_code)]` badge creates false security signal.
- **Microstable relevance**: **NOT ACTIVE today**. No dcrypt-api in dependency tree.
- **Checklist item 124**: ☐ audit transitive dependencies for type-erasure patterns (`Box<dyn Any>`, raw pointer storage in safe code); `#![forbid(unsafe_code)]` does not guarantee UB-free code when type erasure is involved
- **Checklist item 125**: ☐ run `cargo audit` quarterly against RustSec for all transitive dependencies; add `cargo deny` to CI for automated advisory checking

### Solana-Specific Defense Checklist Update
121. ☐ audit all off-chain signature verification paths for library provenance; reject identity/small-order/noncanonical points
122. ☐ CI test: `verify(PK_IDENTITY, msg, SIG_CRAFTED) == false` for every sig-verification library in the dependency tree
123. ☐ future keeper-to-keeper encrypted channels must authenticate stream structure in AEAD AAD
124. ☐ audit transitive dependencies for type-erasure UB patterns; `#![forbid(unsafe_code)]` is not sufficient when type erasure exists
125. ☐ quarterly `cargo audit` + CI `cargo deny` for all transitive dependencies

126. ☐ audit all data structure dependencies for panic-safety in Drop implementations; focus on structures with manual Drop and multi-step mutations
127. ☐ cargo fuzz with panic-inducing inputs (custom Ord/PartialEq/Hash that randomly panic) against critical data structures in keeper and validator-adjacent code
128. ☐ pin lru, sized-chunks, circular-buffer, orx-split-vec to fixed versions when they enter the dependency tree; block pre-fix versions via cargo deny
129. ☐ treat Drop::drop as an unsafe boundary in code review; require panic-safety documentation for any struct with manual Drop implementation

### Build-Time BPF Toolchain Compromise via crates.io Yank-Forced Resolution (arrayref 2026-08-20)

**Incident class**: attack-matrix B99. A maintainer-credential compromise republished `arrayref` 0.3.10 with a typosquat build-script dependency and yanked the clean 0.3.9 — forcing unconstrained resolutions onto malware for ~86 minutes.

**Solana-specific chain (verified in microstable/solana/Cargo.lock)**:
`arrayref 0.3.9 ← blake3 1.5.5 ← solana-blake3-hasher 2.2.1 ← solana-program 2.3.0 ← anchor-lang 0.31.1 ← {on-chain program, keeper}`

Every Anchor program build transitively executes `arrayref`'s dependency tree; a malicious in-range version means attacker code runs on the **BPF build host** — with access to the upgrade-authority keypair and the ability to tamper the .so before deployment. Program-digest verification downstream does not detect a compromised builder.

**Solana-Specific Defense Checklist Update**
- Release/program builds: `cargo build-sbf --locked` (or equivalent locked invocation) only; `cargo update` is a reviewed operation, not routine hygiene.
- Any pinned dependency being **yanked** upstream = supply-chain alarm (crates.io monitor), not housekeeping — yank-forced resolution is the attacker's forcing function.
- Baseline release cadence of foundational crates (blake3, borsh, bytemuck, solana-*): a years-dormant stable crate republishing at patch level with new direct deps = block-and-investigate.
- Deployment evidence: record builder host + rustc/toolchain digest alongside program digest; treat builder integrity as a distinct boundary from program-signing integrity.

### Signature-Bundle Privilege Grant on Version-Skewed Multi-Tenant Program (Rain Card / Avici 2026-08-28)

**Incident class**: attack-matrix B101. Crafted signature bundles invoked a privileged `AddCollateralAdmin` instruction on an **outdated but still-live** Rain card contract, granting attacker collateral-admin rights and draining 1,685 Avici users' card balances ($500,859.22; cross-tenant >$1M incl. useTria, Solayer Pay, etherfi cash exposure). Self-custodial wallets unaffected — custodial lane only. Proceeds: deBridge → ETH → Tornado Cash.

**Solana-specific pattern**:
1. Card/session infra settles off-chain-authorized operations on-chain as bundles carrying backend signatures — a **second authorization lane** parallel to Solana's native Signer model.
2. The privileged instruction (`AddCollateralAdmin`) was reachable through that lane: signature *validity* was checked, but the signature did not bind to the full action domain (program id + instruction discriminator + accounts + tenant + nonce + expiry).
3. Version skew: patched program existed, stale instance kept custoding balances for multiple tenant brands — one instance's staleness = every brand's users drained.

**Microstable verification (2026-08-30, live read)**: NOT ACTIVE — no off-chain signature verification in the on-chain program at all; privileged paths gate on `Signer`/`require_keeper_quorum` (2-of-3 fixed set)/`TRUSTED_INITIALIZER`/timelocked rotation (`KEEPER_ROTATION_DELAY_SLOTS = 100`, constant not writable); mainnet program immutable (no upgrade authority → no version-skew lane); Pyth path is CPI-verified against pinned receiver program + feed accounts; keeper signs standard transactions, config has separate integrity signature file.

**Solana-Specific Defense Checklist Update**
130. ☐ any privileged instruction and any signature-settlement lane must be structurally disjoint instructions with disjoint account shapes — a role-grant instruction that can appear in the same bundle as user-settlement signatures is a standing exploit
131. ☐ if session keys / cards / off-chain authorization are ever added: signatures must cover program id, instruction discriminator, full account list, tenant id, nonce, expiry — partial-coverage bundles rejected
132. ☐ per-tenant deployment inventory: an instance that stopped receiving upgrades but still custodies balances = standing exploit surface; superseded versions must auto-freeze privileged instructions (version-skew kill switch)
133. ☐ shared-infra blast-radius cap: one program instance per tenant brand, or per-tenant admin domains that cannot cross-grant (AddCollateralAdmin must be tenant-scoped and unforgeable across tenants)
134. ☐ monitoring: alert on any transaction invoking a role/authority-grant instruction that carries off-chain signature material in instruction data

### Client-Side Signature-Count Verification Bypass in solana-transaction (B102)

**Pattern**: The Rust SDK's `verify`/`verify_partial` did not assert `signatures.len() == message.header.num_required_signatures` before verifying — misaligned or short signature vectors passed off-chain gates (fix: `solana-transaction 4.3.0`, 2026-08-19; disclosed in Changelog 2026-08-27). Attack surface is every off-chain system that treats library `verify` as an authorization boundary: relayers, partial-signature multisig assemblers, MPC co-signers, session-key validators, CI sim gates.

**Microstable verification (2026-08-30)**: NOT ACTIVE — keeper self-signs all transactions (Keypair), zero third-party tx verification, no relay lane. On-chain program relies on runtime `Signer` semantics, unaffected by SDK-side bug.

**Solana-Specific Defense Checklist Update**
135. ☐ SDK-level `verify` is diagnostics, never authorization; derive the expected signer set from the message and require exact positional match + count equality
136. ☐ dependency policy: on 4.x pin `solana-transaction ≥ 4.3.0`; on older lines (2.x/3.x) confirm backport status before trusting local verification of externally-assembled transactions
137. ☐ partial-signature collection flows must re-derive the required signer list per assembly step, not accumulate "verified so far" state

### Durable-Nonce Account Role Conflation — Self-Withdrawal & Nonce-Address-as-Program-ID (B103)

**Pattern**: Runtime still permits (a) self-withdrawal from Nonce/Vote accounts and (b) durable-nonce transactions invoking their own nonce account address as a program id — SIMDs proposed 2026-08-20 and 2026-08-27 to prohibit both, confirming the primitives are live and unexploded. An address that is simultaneously replay-protection authority and executable callee breaks the signing-time ↔ execution-time semantic binding.

**Microstable verification (2026-08-30)**: NOT ACTIVE — no durable nonce accounts or nonce-account instructions anywhere in program or keeper (grep-verified; on-chain "nonces" are in-memory RNG seeds only).

**Solana-Specific Defense Checklist Update**
138. ☐ if durable nonces are ever adopted: construction-time ban on the nonce account address appearing as program id in any instruction of the same tx
139. ☐ nonce authority ≠ withdraw authority; abandoned nonce accounts are deactivated/drained deliberately — standing risk, not inert state
140. ☐ track SIMD feature-gate activation per cluster; re-test nonce-role assumptions when gates land (differential behavior = new attack surface)

**Off-Chain Keeper Instrumentation Hardening (2026-08-31 — B104/B105, arXiv 2608.26858 + 2608.25600)**

Solana 프로그램의 실제 공격 표면 절반은 keeper/oracle 같은 오프체인 컴포넌트에 있다. 이번 주 학술 결과 두 건이 오프체인 경계의 새로운 우회 원시를 고정한다:

- **Blocking-construct encoding (B104)**: 루프가 없는 오프체인 컴포넌트라도 recursive method call로 blocking construct를 인코딩할 수 있어, 온체인↔오프체인 순차성 가정 위에 세운 정적 정보흐름 검증(IFC/taint)이 무효화된다(arXiv 2608.26858). keeper를 taint 라벨·정적 검증으로 보호하려는 설계는 이 동시성 블라인드 스팟을 명시적으로 다뤄야 한다.
- **Debounce-counter oscillation (B105)**: `consecutive_breach_cycles >= debounce_cycles` 형태의 카운터 디바운스 탐지기(Microstable `monitor.rs` 포함)는 정상 관측 시 카운터를 0으로 리셋하는 한, 임계 경계 진동 패턴에 구조적으로 취약하다. 방어 수단이 공격 지도가 된다(arXiv 2608.25600 — Bi-LSTM 페그 방어 recall 97.7%·추론 1.5–2.8ms 수치 자체가 우회 설계도).

141. ☐ keeper/monitor 디바운스 카운터는 단순 리셋 대신 leaky bucket 또는 지수 감쇠(decay)로 — 정상 관측 한 번에 이전 비상 누적이 소멸되지 않게 설계
142. ☐ 비상 임계 *누적 노출 시간*(exposure-time) 기반 보조 트리거를 카운트 디바운스와 병렬 운영 — 진동으로 두 트리거를 동시에 무력화하기 어렵게
143. ☐ 임계 교차 빈도(crossing rate) 자체를 경보 지표로 — 비정상적 진동은 정상 상태 회복이 아니라 공격 또는 오라클 불안정 신호
144. ☐ ML 기반 이상탐지 도입 시: 학습 분포 밖 slow-drift, 단일 관측 임계 하회 분할, 추론 지연 창 내 고주파 버스트 세 가지 우회 경로를 레드팀 테스트로 필수화
145. ☐ 오프체인 컴포넌트에 taint/IFC 라벨 검증을 도입하는 경우 recursive-call blocking construct로 인한 동시성 우회를 위협 모델에 명시 — 정적 증명의 오프체인 한계를 보증 문서에 기록

## 2026-09-01 Mirrored-Ledger Conservation Break / Governance-Token Collateral Admission Pattern

**Origin**: MANTRA (2026-08-20, Cosmos EVM GHSA-7g4w-cg88-2cq2 — vesting-account StateDB underflow → EVM-mirror balance inflation → overflow-wrap victim sweep → staking-precompile keyless debit; 4+ chain cluster) + Tectonic (2026-08-30, Cronos, $74M — TONIC governance-token ~100× inflation → collateral → borrow real assets; chain halt froze $68M).

**Solana 매핑 (B106)**: Solana에는 EVM mirror가 없지만 동일 클래스가 도입될 수 있는 표면: (1) liquid-staking receipt(wSOL/stSOL 계열)이나 wrapped 토큰에서 **파생 잔액 산술** — redemption 수수료/잠금 반영 subtraction이 underflow 나면 영수증 가치가 인플레이션됨; (2) **vesting/escrow 스케줄 계정**의 남은 잔액 계산이 u64 wrap되는 경우; (3) CPI로 타 프로그램 계정 잔액을 소유 서명 없이 이동시키는 privileged 경로(staking precompile의 무서명 debit에 대응). 방어 인바리언트: 잔액 파생은 checked 산술 + 양측 보존 증명, privileged CPI debit 금지.

**Solana 매핑 (Tectonic/A2-A3)**: 거버넌스/저유동성 토큰 담보 승인은 오라클 정밀도와 무관하게 CR을 무너뜨림 — 담보 승인 정책 자체가 공격 표면. 담보 세트는 승인된 고유동성 자산으로 고정하고, 신규 담보 추가는 지연 + 이해관계자 승인 게이트를 거쳐야 함.

146. ☐ 파생/영수증 잔액(liquid-staking receipt, wrapped 토큰) 도입 시 모든 잔액 산술은 checked — underflow가 부분 성공이 아니라 전체 tx 실패로 귀결되는지 검증
147. ☐ vesting/escrow/locked 계정 타입 도입 시 남은 잔액·스케줄 계산에 u64 wrap 경로가 없는지 fuzz 검증 — 두 표현(원본/파생)의 합이 보존되는 인바리언트 테스트 명시
148. ☐ 담보 승인 정책: 프로토콜 자신의 거버넌스 토큰·저유동성 토큰은 담보 배제가 원칙(Tectonic/Moonwell 4일 2연발 교훈) — 신규 담보는 유동성 심사 + 지연 게이트 필수

## 2026-09-01 Capability-Sandbox Escape & LLM-Scanner-Resistant Audit (B107)

**Origin**: RUSTSEC-2026-0269 / GHSA-vqjp-4c8c-hfgg (2026-08-31) — wasmtime-wasi 파일시스템 샌드박스가 cap-std의 trailing-slash + symlink 경로 해석 버그로 완전 탈출. Linux ≥5.6(openat2/RESOLVE_BENEATH)은 무영향, **macOS·구형 Linux만 영향** — 같은 바이너리도 호스트 커널이 보안 경계를 결정. 같은 날 0268(WASIp3 guest-size host alloc, D34 인스턴스)·0272(stack_dst, B96 인스턴스) 동시 발표.

**Solana keeper 매핑**: 온체인 BPF엔 파일시스템 의미가 없어 직접 표면 0. 위험은 전적으로 오프체인 — keeper/시뮬레이터가 wasm 플러그인(전략·quote·시뮬레이션 엔진)을 wasmtime으로 격리 실행하는 순간, macOS 호스트(Mac Studio 포함)에서 "게스트에 샌드박스 dir 하나 쓰기 권한"만으로 keeper 키(id.json)·시크릿·바이너리가 노출. A74(tar-rs supply-chain symlink)의 런타임 상동 — 침투 경로만 아티팩트→실행 중 게스트로 바뀜.

149. ☐ keeper/simulator에 wasm 게스트 임베딩 시 wasmtime은 패치 라인(≥24.0.13/36.0.14/46.0.3/47.0.4, 또는 48.0.0+)으로 핀 — Cargo.lock에 미패치 wasmtime/cap-std 있으면 배포 차단
150. ☐ 파일시스템 격리는 커널 매개 격리로만 강제: Linux openat2(RESOLVE_BENEATH) 확인, macOS는 Seatbelt/sandbox-exec 프로파일; 커널 프리미티브 부재 환경(macOS 구축 CI 등)에서는 게스트 실행 자체를 fail-closed
151. ☐ 샌드박스 회귀 테스트에 trailing-slash + symlink 탈출 프로브 포함 — `"link/"` 형태 경로가 외부 경로로 열리는지 CI에서 매 빌드 검증; 경로 문자열 동등성 기반 권한 판정 로직 정적 금지
152. ☐ (DeLLMGuard 역적용) 타 프로토콜 감사·레드팀 시 심층 CPI 체인 뒤 2차 프로그램·IDL-less 프로그램·커스텀 역직렬화에 취약성이 배치됐는지 반드시 CPI 그래프 전체를 역추적 — entry program 소스 검증만으로 "검증됨" 판정 금지 (B51/META-75 계열)

## 2026-09-02 Forged-Token-Account Shape-Trust + Immutable Decoy-Program Collection (A150 / Aquifer)

**Origin**: Aquifer (Solana AMM, 2026-08-31, $2.47M / 212 swaps / 40 min, chain-forensics verified). Jupiter-routed venue paid out swaps while reading a forged 165-byte "token account" (u64::MAX ≈ 18.4조 USDC, ~2,400× total on-chain USDC supply) owned by the attacker's own **immutable no-op program**, and then CPI'd to that same attacker program (nominated by the trader as the "token program" for the input leg) which returned success without moving anything. Both verification failures were **jointly necessary**: owner-check alone would have failed the real-Program transfer; program-pin alone would have failed the affordability read.

**Solana 매핑 (A150)**: (1) `AccountInfo`/raw 165바이트 판독으로 잔액을 신뢰하는 모든 경로(affordability, quote, balance-based gating) — owner 프로그램 검증 없이는 전부 위조 가능; (2) `to_account_info()` 기반 수동 CPI에서 프로그램 계정을 호출자 지정값으로 수용; (3) Token-2022 다형성(`interface::token`) 도입 시 "아무 토큰 인터페이스 프로그램" 수용이 디코이 통로가 됨; (4) 트랜잭션 원자성 착각 — 디코이 CPI가 success를 반환하는 순간 "모든 instruction이 성공했다"와 "자금이 실제로 이동했다"가 분리됨. 위조 프로그램의 **immutability(업그레이드 권한 반납)**는 회수 불가능한 영구 무기화 — 디코이 차단은 프로그램 차단이 아니라 **검증 추가**로만 가능.

153. ☐ 모든 잔액 판독 경로는 `Account<'info, TokenAccount>` 타입 또는 수동 `owner == &spl_token::ID` 검증을 통과해야 함 — 165바이트 형태 일치/discriminator 일치는 진위 증명이 아니며, 사용자 공급 계정의 raw 데이터 판독 금지
154. ☐ 모든 토큰 이동 CPI는 `Program<'info, Token>`(또는 명시적 ID 비교)로 고정 — 호출자가 지정한 프로그램 계정을 CPI 대상으로 수용하는 경로 정적 스캔으로 배제; `interface::token` 다형성 채택 시 허용 프로그램 집합을 명시적으로 화이트리스트
155. ☐ 입금-지급 복합 경로(swap, mint, redeem)는 회수 레그의 CPI success를 효과 검증 없이 신뢰하지 않음 — 회수 후 잔액/`transfer` 결과 재확인 또는 회수 실패 시 전체 revert가 구조적으로 보장되는지 검증
156. ☐ 위조계정+디코이 조합 프로브를 회귀 테스트에 포함 — (a) attacker-program 소유 위조 토큰계정(u64::MAX), (b) no-op 프로그램을 토큰프로그램으로 지정한 스왑이 각각 단독으로도 전체 거부되는지, (c) 잔액 상식 범위 검사(공급 대비 배수 sanity bound)가 위조를 조기 차단하는지

### 2026-09-02 redteam — B108 stubbed-crypto impostor (RUSTSEC-2026-0273 manzana)

157. ☐ 모든 sign/verify/암호 경로는 부정-제어(negative-control) 테스트를 동반 — verify는 오류 서명을 반드시 거부하고, sign/encrypt 출력은 키·메시지 변화에 따라 반드시 달라져야 함. 결정론적 양성 테스트만으로는 스텁·약한 암호 모두 통과(Coldcard·RRWallet·manzana 3중 실증)하므로 증거 불충분
158. ☐ 암호 의존성 채택 게이트 — 신규 signer/enclave/attestation/verify 래퍼 크레이트는 (a) 성숙한 감사 이력, (b) KAT 테스트 벡터 공개, (c) `patched = []` 스텁 어드바이저리 부재를 확인한 뒤 도입. 메인스트림 감사 크레이트(RustCrypto 등) 외 신규 암호 크레이트는 기능 증명 없이 도입 금지 (B108)
159. ☐ 온체인 상동 — 검증 호출의 '존재'가 아니라 '효력'을 단정할 것: 서명 검증·오라클 어테스테이션·권한 증명 프로그램 CPI는 성공 반환 ≠ 검증 수행이므로, 알려진 실패 케이스(오염된 입력에서 반드시 revert)로 실제 검증 동작을 회귀 테스트 — A150 immutable no-op 디코이와 동일 원리의 위임·검증 계층 확장

### 2026-09-03 redteam — B109 dead-credential wire-type neutralization (RUSTSEC-2026-0278 zbus_polkit)

160. ☐ 권한·자격증명은 instruction data(borsh 필드)가 아니라 `Signer<'info>` 계정으로만 전달 — Args/데이터 구조체에 authority·owner·signer류 필드가 있으면 '드롭 가능한 방어 입력'이므로 정적 스캔으로 금지 (B109; Microstable은 현재 전 경로 계정-경로로 준수 중)
161. ☐ 보안 인자 직렬화 왕복 테스트 + 부정-제어 — 자격증명 필드를 변조했을 때 인가 결과가 반드시 변하는지 회귀 검증(변하지 않으면 죽은 방어 — zbus_polkit에서 신뢰 UID가 인가 결정에 0효과였던 실증). 역직렬화 unknown/mismatch 필드 silent-skip 금지, fail-hard
162. ☐ keeper IPC·서비스 프로토콜 경계에서 uid·peer 자격증명·시간·금액 전달 시 타입 폭(u/i, 32/64, base58 vs [u8;32]) 와이어 규격과 일치 검증 — geteuid/커널 직접 소스는 안전, 손실 있는 채널 재인코딩 시 B109 활성 경로
163. ☐ 권한 수명주기 종단 상태(작업 완료·권한 회수·멤버 해제·로테이션·셧다운)마다 선행 grant의 잔류 효과 경로를 열거·부정 회귀 — 종단 직후 이전 주체의 모든 상태 변경 시도가 revert되는지. '해제 명령 존재'가 아니라 '해제 후 잔류 효과 0'이 감사 완료 조건. 지속 grant(SPL approve/delegate, 세션 PDA)는 목적 달성과 동일 트랜잭션에서 소멸(scope-bound)하거나 즉시 revoke (B110; EFFECTBOUND)
164. ☐ 타임락 pending 제안(keeper 회전·지연 실행)은 (a) 명시적 cancel 경로가 있거나 (b) 활성화가 신규 다중서명 재확인을 요구하는지 점검 — 무장 pending이 취소 불가로 남아 낡은 쿼럼 의도가 나중에 자동 실행되는 창 방지. Microstable rotate_keeper_set은 (b)로 방어(활성화 재호출도 require_keeper_quorum), cancel 명령은 부재(INFO) (B110)
165. ☐ 이벤트에 호스트 실행을 바인딩하는 모든 구성(lifecycle 훅·크론 정의·CI 워크플로·스케줄러·에이전트 플러그인 메타데이터)은 자체적으로 서명/HMAC 무결성 게이트 — '구성 갱신 = 코드' 원칙. 미서명 탈출구는 런타임 플래그가 아니라 컴파일 타임(cfg!(debug_assertions)) 게이트로만; HMAC 비교는 상수시간(subtle/ct). 갱신이 관측 불능 시점에 발화하는지(주 에이전트가 못 보는 이벤트 바인딩)를 threat model에 명시 (B111; Microstable keeper verify_config_integrity가 모범 방어 실증, 경미 경화: config.rs:893 비상수시간 비교)
166. ☐ 사설 제출(릴레이·번들)은 '유출 불가'가 아니라 '유출 난이도 하락'일 뿐 — pending TX 릴레이 가시성(bundle-leak)과 일시적 소유권 이전 속성 세탁(authority-hop)을 전제로: (a) 고위험 리더 슬롯 회피(leader-risk 스코어링), (b) 다중 경로 제출(단일 릴레이 의존 금지), (c) 샌드위치 상관 기반 리더 행동 분석에 일시적 소유권 이전 시간창 상관 추가 (B78/A91 강화, bloXroute 2026-09)

### 2026-09-06 redteam — B112 LazyAccount post-CPI re-validation + Anchor v1.2.0 batch discipline

1. **Lazy accounts must never span a CPI unvalidated.** Deferred deserialization (`LazyAccount`) defers owner/discriminator checks to `load()`; pre-v1.2.0 Anchor does not re-run them after a CPI that may have rewritten the account (#4784 fixed 2026-09-04). On Anchor <1.2.0: eager `Account<'info, T>` or drop-and-re-fetch around CPI. Treat every account consumed after CPI like post-CPI lamports — re-validate before trusting.
2. **`_unchecked` constructors are manual re-validation debt.** `AccountLoader::new_unchecked` (#4162) bypasses owner + discriminator checks by design (migration aid). Any review hit on `_unchecked` requires an explicit proof of the compensating check at that call site. All-zero discriminator = reject (#4645), never an "uninitialized" marker to interpret.
3. **Prove guards at runtime, not by presence.** anchor-spl's `cpi_guard_enable/disable` used the wrong owner pubkey and never actually guarded anything (#4322, deprecated #4465). Controls should be verified by observable behavior (e.g., a CPI the guard should have blocked actually failing).
4. **Commitment can be configured-but-ignored.** Anchor client ignored the configured commitment level until #4666. Verify confirmation semantics by observed finality behavior, not constructor args; keep finalized-only for irrevocable operations.
5. **Repo-org migration = hijack window.** Anchor's canonical origin is now `otter-sec/anchor` (release artifacts, CHANGELOG), `verifiedBuild` uses `verify.osec.io`. Pin post-migration org immediately; stale org redirects are prime re-registration/typo targets (D43 family).

### 2026-09-07 redteam — SIMD repo rename: pinning rule materialized as availability event

6. **`anza-xyz/simds` → `solana-foundation/solana-improvement-documents`** (verified 2026-09-06: both `anza-xyz/simds` and `solana-foundation/simds` return hard 404 — **no redirect**, latest commit at new canonical = 2026-09-01). Rule #5's org/rename-hijack window did not materialize as a compromise here, but as silent feed breakage: any automation or doc pinning the old path now reads "no activity" and mistakes it for quiet. Concrete countermeasure: canonical-source URLs get a two-week post-rename watch with an explicit not-found alarm (distinguish 404 from empty feed), not just content diffs. Applies equally to dependency git sources (`anchor = { git = ... }`) — a renamed upstream serves a build break today and a re-registration target tomorrow.


### 2026-09-08 blackteam — A151 Optimistic-Assertion Resolution (Cozy/UMA)

167. **Dispute-window oracle 소비자는 의미론을 스스로 검증하라.** 온체인 "확정"(`무쟁의`, 챌린지 창 통과, 멀티시그 승인 완료)이 증명하는 것은 *프로세스 속성*이지 *사실 발생*이 아니다(META-81 치환). Solana 맥락: (a) 키퍼 쿼럼 승인을 사실 검증으로 쓰는 트리거(서킷브레이커·보험 지급)는 승인 외에 관측 가능치(가격 이탈·준비금·pause)와 교차 확인; (b) 주장-쟁의 구조(화이트햇 조건·바운티 지급)를 온체인 구현 시 지급자격을 **사전 제안 스냅샷**에 결속 — TRIGGERED 시점 홀더 지급은 사후 취득을 보상한다(Cozy 실증: 미트리거 시장 헐값 매수 → YES 주장 → 무쟁의 확정 → 소각·청구, $160K); (c) 쟁의 liveness의 경제성(감시자 인센티브 vs 사건 규모)을 위협모델에 명시 — 무쟁의 창이 무료 위조 창이 되지 않는지.

### 2026-09-09 blackteam — A152/B114 Solana translations

168. **(A152) CPI·콜백 응답을 신뢰하기 전에 상대방을 인증하고 자금원을 자기 유도하라.** BSC 라우터 사고(09-07, $46K)의 Solana 번역: (a) 검증되지 않은 호출자가 프로그램의 콜백·CPI 응답 처리를 호출할 수 있으면(Anchor `UncheckedAccount`·raw `invoke`·수동 디직스트 채택 레인), 상대방 주소는 캐노니컬 유도(PDA/씨드/프로그램 ID)로 재계산해 `require_keys_eq!` — "누가 나를 불렀다"가 "진짜 상대"를 의미하지 않는다; (b) **자금 출처(payer/source account)는 절대 상대방 제공 데이터에서 받지 않는다** — 외부 `msg.sender` 파생 또는 진입 시점 결속; Microstable Pyth 레인이 정답형(`vault.pyth_feed` 핀 + feed_id + owner + discriminator + Full 검증 + 신선도); (c) 프로그램의 `transfer`/`transfer_from` 권한이 제3자 서명 권한(토큰 delegate·approvals) 위에 서 있으면 피해 상한은 프로토콜 TVL이 아니라 `Σ(사용자 잔여 승인액)`이다 — 위임·승인 잔액을 위협모델 자산으로 계상하고 spend cap/만료를 문서화하라.
169. **(B114) 검증 결과의 메모이제이션은 '전제 결합 함수'로만 키잉하라.** Liquid $316M의 교훈: 옳은 증명이라도 캐시 키가 증명 문장을 고유하게 식별하지 못하면 문맥 B에서 문맥 A의 검증이 재사용된다(자산 생성기·scriptPubKey 누락). Solana/키퍼 맥락: (a) 검증된 가격·계정 스냅샷·서명을 캐싱할 때 키에는 문장 의미를 바꾸는 모든 입력(feed 계정 주소 + feed_id + publish slot/time + 프로그램 ID + 자산/계정 주소)이 포함되어야 한다 — 심볼 문자열만으로 키잉 금지; (b) 음성 테스트 필수: 동일 아티팩트·다른 결속 문맥은 캐시 MISS여야 한다; (c) 쿼럼·멀티시그는 서명자에게 유효해 보이는 상태를 만드는 소프트웨어 계층의 버그에 대해 **0의 방어**를 제공한다 — 키퍼 쿼럼 승인(2-of-3)도 그 아래 검증 레인의 결속 무결성을 대체하지 않는다(HERMES-H1 posted/consumed 갭 = B114의 온프레미스 쌍둥이); (d) 합의-크리티컬 수정은 서술적 공개 커밋 마스터 푸시가 아니라 조정 릴리스로 — 공개 diff 자체가 5일짜리 역설계 창을 연다(Elements 실증).

### 2026-09-10 blackteam — A32 Nomic custom-forwarding double-spend

170. **(A32) 커스텀 중계·전달 레인은 '미감사 민트 권한'이다.** Nomic nBTC(09-09, $3.15M)의 Solana 번역: 표준 전송 모듈(토큰 프로그램 CPI·anchor-spl)의 감사 이력은 그 위에 얹힌 커스텀 래퍼(Pyth `UncheckedAccount` 레인·수동 CPI 조립·커스텀 중계/포워딩 로직)에 **0의 보증**을 제공한다. (a) 값류를 재발행·차감 해제·재시도할 수 있는 모든 커스텀 경로는 **매 홉마다 자산별 보존 불변식**(에스크로/담보 ≥ 유통 바우처)을 강제 — forward/timeout-refund/retry 전 경로 포함; (b) 전달·재시도 패킷은 원본 차변 소비 증명(단일 사용 nullifier)을 동반 — '전달'이 '새 발행 권한'이 되지 않도록; (c) 목적지 측 담보-유통량 괴리 모니터가 자동 알림(Nomic은 Alloyed BTC 담보 36% 오염 후에야 동결); (d) Microstable의 유추 커스텀 레인 = Pyth 가격 경로 — 전결속 실증(lib.rs:3147-3178)이 정답형이며, 보존 표면은 A6/A10(Redeem `mstb_mint` 미결속) 캐리포워드에 귀속.

## 2026-09-10 — Anchor v1 self-payer realloc 코드젠 차단 (PR #4804, A135 강화)

- v1 브랜치 `e21a464d`(merged 2026-09-09T16:43Z): `generate_constraint_realloc` 코드젠에 `realloc::payer.key() == field.key()`(자기-지불) 시 `InvalidArgument` 반환 추가 + `ReallocSelfPayer` 계정 구조(+`realloc::payer = sample` 자기 참조) 부정 테스트("fails when realloc payer matches target"). 동일일 docs #4953 "clarify security boundaries".
- 패턴 함의: `realloc::payer`는 A135가 정식화한 refund-recipient authority — 상류가 이제 **payer==target 조합 자체를 정의되지 않은 동작이 아니라 명시적 오류**로 분류. 하위 호환 파괴(셀프-페이어 사용 프로그램은 v1 업그레이드 시 컴파일은 되나 실행 거부).
- 감사 렌즈: Anchor 제약에서 `payer = <같은 계정>` 표기 발견 시 구버전 파인은 「의도된 셀프 환급」이 아니라 「코드젱 미정의 동작」으로 취급할 것.

### 2026-09-11 redteam — B118 Anchor hidden-IDL-instruction account-type-confusion drain (Beosin PoC / Accretion primitives)

171. ☐ 배포 바이너리의 IDL 진입점 부재를 CI가 증명할 것 — `default = ["no-idl", ...]` 유지 게이트 + 배포 아티팩트(.so)에서 IDL 인스트럭션 식별자 부재 검사. `no-idl` 제거·`--no-default-features` 빌드·프론트 IDL 호환성 명분의 IDL 재주입이 B118의 1차 활성화 트리거. 판별자 없는 원시 `AccountInfo`/`UncheckedAccount` 선언 프로그램 소유 lamport PDA(에스크로·수수료 풀)는 금지 — SOL 보관은 판별자 기록 타입 계정 또는 시스템 계정만 (Microstable 실증: Cargo.toml:12 no-idl 기본 + escrow/treasury 타입 계정)
172. ☐ no-idl을 끊을 수 없는 프로그램은 **배포 직후 IdlCreateAccount를 선점 호출**해 IDL authority를 확보 — 방치 시 permissionless 탈취로 악성 IDL 주입(익스플로러 라벨 조작·IDL 소비 클라이언트 러그·프론트 낚시). 온체인 IDL은 진실원이 아니라 조작 가능한 공개 아티팩트로 취급 — keeper/클라이언트가 IDL 기반 역직렬화·인스트럭션 분류를 자동 신뢰하는 순간이 서브프리미티브 (a)의 활성화 시점
173. ☐ owner 검사만으로 프로그램 소유 계정을 로드하는 경로(타입 코스프레 노면)를 전수 열거 — IdlCreateBuffer가 임의 콘텐츠·임의 길이의 프로그램 소유 계정을 무료로 찍어 준다는 전제 하에(서브프리미티브 b), 모든 계정 로딩은 구조체 판별자/타입 결속이 필수. `#[account(zero)]`·zero-discriminator 수용부는 프레임워크 내부 코드 포함 전수 조사 대상 — 전제거 계정은 "미초기화"가 아니라 "아직 프레임워크가 서명할 수 있는 계정"이다
174. ☐ **(B14 강화, 2026-09-12) 오라클 페치 파이프라인의 결정 필드는 서명 페이로드와 필드 결속 후에만 수용하라.** Hermes류 REST 게이트웨이의 `parsed` JSON(price/conf/publish_time)은 전송계 평문이지 서명 아티팩트가 아니다 — 서명 검증이 '그 결정이 서명된 것'을 증명하지 않는다(Whisper, arXiv 2609.11757). (a) merkle/VAA `message`를 디코딩해 feed_id·price·conf·publish_time 필드 동등성 게이트 통과 전 observation 승인 금지; (b) `parsed[i]`↔`updates[i]` 인덱스 페어링 금지 — 디코딩된 feed_id로 페어링(재배열 교차-피드 오귀속 차단); (c) 신선도 게이트는 서명 검증된 publish_time에만 적용 — 미결속 필드의 publish_time은 공격자 시계(stale-as-fresh); (d) 게이트웨이 URL은 빌드 고정 상수 + override 시 경보(설정 변수화 = B17 체인), TLS pinning 또는 scheme+host allowlist. Microstable 실증: hermes.rs:327 pinning 없는 reqwest, hermes.rs:361-377 인덱스 페어링, oracle.rs:297 미결속 신선도, config.rs:329 hermes_url override — MEDIUM latent(전제: MITM/설정 쓰기/오리진 오염), 온체인 불변식은 PTV2-002/003로 유지.

### 2026-09-12 blackteam — A153 Solana 쌍둥이: SPL delegate 승인의 standing-allowance 평면 (ether.fi/Veda AtomicQueue 계열)

- **EVM 원형**: `solve(..., solver)`가 calldata actor를 미인증하고 제3자 ERC-20 allowance를 소비(A153 본문). **Solana 번역**: SPL Token의 `approve`(delegated spending)가 ERC-20 무한 승인의 구조적 쌍둥이 — `delegate`가 설정된 ATA는 프로그램이 서명 없이 `transfer_checked(delegate)`로 인출 가능. 폐기된 워크플로가 `approve`를 해지(`revoke`)하지 않으면 dormant 위임이 영구 잔존.
- **점검 패턴**: (a) `anchor_spl::token::approve` / `approve_checked` 호출부 — 위임량이 `u64::MAX`인지, 만료/청산 경로가 `revoke`를 호출하는지; (b) `transfer_checked`의 authority가 인스트럭션 인자·UncheckedAccount에서 유도되는지(PDA/서명자 고정인지); (c) 폐기된 프로그램이 위임된 ATA 잔고를 그대로 두고 업그레이드/마이그레이션 했는지(EOL 시 위임 회수 캠페인 소유자 확인 — A153 서브패턴 2).
- **Microstable 현재 상태**: `approve`/`delegate` 0매치(2026-09-12 grep) — 위임 평면 자체 미사용, NOT ACTIVE.


### 2026-09-13 redteam — B119 승격(Whisper/AP2)과 #174 링크 + Anchor/SPL 무보안변화

- **B119 named 승격**(attack-matrix 본문 참조): Whisper Attacks 원 논문 표면(에이전트 지급 의사결정 × 프로토콜 서명 분리)의 일반형 등재. 블랙팀 09-12 #174(B14 강화)는 전송계 결정 필드 vs VAA 서명 필드 결속 — B119는 형성된 의도 자체의 미결속. 결속 대상 상이, 상호 참조 확립(#174 ↔ B119).
- **Anchor 창 내(09-10 이후)**: `905a5f367`(rustc argfile CLI 확장)·`5e12a0253`(access_control 표현식 파싱) — 빌드 호환성·매크로 기능 확장, 보안 경계 무관 기각. #4804/#4953는 09-10 배치 기커버.
- **SPL/RustSec**: 창 내 보안 관련 0건.
- **Microstable**: B119 NOT ACTIVE — keeper 결정론적 실증(agent_loop.rs, aig.rs 챌린지 티어, tournament). LATENT: LLM 파라미터 탐색·자연어 인터페이스·x402 계열 자율 지급 도입 시 즉시 재평가.

175. ☐ **(A154 쌍둥이, 2026-09-14) 값 전송량에 대한 "감소 후 수용" 분기는 반드시 유계여야 한다.** SPL Token `burn`은 소유 계정 요구로 클램프 자체가 불가능하므로 EVM형 unbounded leniency clamp(Zentra repayWithATokens)는 프로토콜 자체 수학 안의 합성 쌍대 원장에서만 재현된다. 감사 대상: `saturating_sub`/`.min()`이 **값 전송량(지급·소각·상환 수량)**에 적용되고 클램프된 잔여가 완결 연산으로 묵인되는 경로. 필수 불변식: `요청량 − 실제량 ≤ 명시적 허용오차(1)` 위반 시 revert; `완결 기록 ⇔ 상대 원장 실델타 ≥ 기록 델타 − 1`; `settlement==0 && debt_delta>0`는 구조적으로 익스플로잇 형태이므로 즉시 거부. Microstable 실증: lib.rs saturating/.min 13곳 전수 — 전부 유계 게이트·방어적 파라미터 클램프·보수 연산, 값 전송 clamp 부재 (NOT ACTIVE).

176. ☐ **(A32-Chanflip 쌍둥이, 2026-09-14) 지급 멱등성 키는 서명·구체화된 커스터디 이벤트에서 유도하라 — memo/참조 메타데이터에서 유도 금지.** Chainflip TRON 사고: validator 서명 트랜잭션에 커스텀 memo 부착 → 동일 입금이 제2 스왑으로 재해석 → 중복 환불($736K, 8회 시도 6회 지급). 서명 의식은 "어느 스왑에 속하는가"를 커버하지 않는다 — 멱등성 검사는 오프체인 인덱싱에 살고, 키관리 경로 감사는 도달하지 않는다. Solana 적용: (a) SPL Memo 데이터는 advisory — 지급·청구·환불 수용 로직이 memo 내용을 키로 소비하면 안 됨(입력은 instruction-account 결속으로만); (b) 입금 1건 = 스왑/청구 라이프사이클 1개, 동일 커스터디 이벤트의 제2 결속 시도는 환불이 아니라 경보; (c) 불변식 모니터 `Σ지급 ≤ Σ(구별된 정산 입금)` per asset/vault. Microstable 실증: 프로그램 memo 파싱 0, keeper 유일 memo 사용처 = watchdog 아웃바운드 텔레메트리(watchdog.rs:230)로 소비 로직 부재 (NOT ACTIVE).

177. ☐ **(A2/A3-Nostra 쌍둥이, 2026-09-20) 담보의 차입력은 가조작 가능한 유동성 깊이에 결속하라 — 시가총액이 아니라.** Nostra: 시총 $547K NSTR이 $0.006→$49.5(8,250x) 리프레이스되는 동안 $3.5M 차입 허용(자기시총 ~6.4배). Solana 적용: (a) 담보 등록 시 오라클 소스(Pyth/어그리게이터/DEX TWAP)와 함께 **공격 비용 곡선**(피드를 움직이는 데 필요한 통과 유동성)을 산정하고 차입 한도·LTV·총 노출을 그 곡선에서 유도; (b) 오라클 소비자는 서명 검증과 별개로 **크기 검증**(절대 경계·슬롯당 이동폭·TWAP 편차) — feed valid ≠ price plausible; (c) 불변식 모니터: `Σ담보 평가액 ≤ 가조작 유동성 × 배수`. Microstable 실증 (PART B 2026-09-20, HEAD 23c0163): **DEFENDED 5중** — PRICE_MIN $0.50/PRICE_MAX $1.50 절대 경계(lib.rs:123-124), 신뢰구간 상한 일반 5%/민트 2%(lib.rs:52/82/1009), publish_time ≤60s(lib.rs:81), canonical_twap_price TWAP 우선 소비, 피드 계정·feed-id·authority 3중 핀; 담보 4개 전부 주요 스테이블코인 — 저유동 자기토큰 담보 등록 부재. LATENT: 변동자산 담보 추가 시 PRICE_MIN/MAX 담보별 파라미터화 + 노출-유동성 결속 필수(스테이블코인 전제 하드코딩 해제).

178. ☐ **(A153-Bonfire/Nimiq 쌍둥이, 2026-09-20) 신원 필드는 서명·필요-서명자 결속 없이 값 이동에 소비되면 안 된다 — SPL 위임 평면 도입 시 스탠딩 위임은 부채다.** 9월 5일 내 4실증(ether.fi solver 파라미터→ORBToken 자동 max 승인→Bonfire 라우터 transfer from→Nimiq 릴레이 from): 무인증 actor 필드가 제3자 승인/위임을 소비하는 4개 코드 형태. Solana 적용: (a) 프로그램 인자로 전달되는 owner/from 상당 계정은 `Signer` 강제 또는 `require_keys_eq!(owner, authority)` 없이 토큰 이동·위임·청구에 소비 금지; (b) SPL `approve`/`delegate` 도입 시(수수료 대납·메타플랜·인텐트) 스탠딩 위임은 **만료·한도 결속·레지스트리 스윕 대상 부채**로 취급; (c) 릴레이/스폰서 트랜잭션 설계 시 릴레이어가 공급한 신원을 서명 없이 수용하는 포워더 패턴 금지(서명은 nonce+chainid+target+calldata-hash 결속); (d) HTLC/해시락 계열(브리지 바우처)은 caller 선택 해시락의 trivial preimage(sha256(1) 등) 거부. Microstable 실증 (PART B 2026-09-20): **NOT ACTIVE** — 프로그램 remaining_accounts 0매치·approve/delegate 0매치·invoke 2지점 전부 구성된 시스템 전송(446/3002), UncheckedAccount 11지점 전부 require_keys_eq 재유도(pyth 핸들러 lib.rs:3145 라이브 재확인), keeper 스탠딩 승인 평면 부재. LATENT: SPL delegate 기반 수수료 대납·인텐트 파이프라인 도입 시 즉시 재평가.

### 2026-09-20 redteam — Anchor exit() 직렬화 ownership-gate(잔여 쓰기-평면) + cluster-URL 자격증명 레드랙션

- **Anchor c3e977052** (2026-09-16, #5011 "skip exit re-serialization when the account is no longer owned by the program"): 인스트럭션 진입 시점 검증(Anchor 제약·owner 체크)과 exit() 재직렬화 사이에 CPI 평면이 끼어들면 **소유권 재배정이 entry-time 직렬화 가정을 무효화**한다. 읽기 거울(§"CPI modifies PDA → in-memory struct stale")은 기등재 — 이번 확정은 **쓰기 거울**: (a) pre-fix 동작에서 CPI가 소유권을 바꾼 계정에 프레임워크가 프로그램 레이아웃 데이터를 재기록(교차-소유권 상태 크로버)하거나, (b) post-fix 동작에서 소유권 이전 계정의 영속화가 **묵시적으로 생략**되어 exit 쓰기에 의존하던 상태 갱신이 조용히 유실된다. 감사 프리미티브: `SystemProgram::assign`·realloc+assign 가젯·close-reopen 등 **소유권을 바꿀 수 있는 모든 CPI 경로 × exit/재직렬화 경로의 교차 행렬** — "entry-time 불변식이 exit-time까지 유효하다"는 프레임워크 암묵 가정을 감사가 명시적으로 깨야 한다. (PR 본문 미열람 — 커밋 제목·프레임워크 구조 기반 흡수, 0.31.1 내부 구현 단정은 보류)
- **Anchor 8039acf14** (2026-09-18, #5061 "redact secrets from cluster URLs printed during deploy/keys sync"): RPC 엔드포인트 URL userinfo(`https://key@rpc`) 자격증명이 deploy/keys-sync 출력에 평문 노출되던 툴체인 평면. 2026-07-04 스킴-스머글링 항목과 같은 입력의 다른 오염면(기밀성). 일반화: **운영 자산의 URL-embedded credential은 로그·에러 메시지·파노믹 익셉션·배포 출력 전 경로에서 레드랙션 대상**.
- **arXiv 09-16/17 배치**(회차 결손 09-17~19의 창 흡수): 「Competition, Collusion, and Corruption: MEV Attacks on DAG-Based BFT Consensus」(09-17) — MEV의 합의-오더링 일반화(경쟁·공모·부패 스펙트럼). Solana는 DAG-BFT 아님, Jito 오더링 레인은 기존 D27/MEV 커버 — 방법론 참고급, named 미달. 「AgentLSD」(09-16) — 보안 에이전트 대상 adversarial task contamination, B119 인접 강화(우리 keeper 결정론 AIG+tournament라 NOT ACTIVE 불변).
- **RustSec 창 내 신규 4건**: RUSTSEC-2026-0286(cryptoki)·0287/0288(cosmian_kyber)·0289/0290(pqc_kyber) — PQC Kyber AVX2 cmov가 FO implicit rejection을 건너뛰는 키 회복 계열. `microstable/solana/Cargo.lock` 4크레이트 전부 **0매치 — 무관**.
- **Anchor 창 내 기타**(09-16~09-18): #5064(AVM self-copy)·#5057(create_account_allow_prefund v1)·#5052/security.json 메타·#5010(IDL 주소 `ID` 결정론)·#4931(CPI return data Vec 저장 — return-data 평면은 ☐62 기커버, 버퍼 저장 각도만 미흡 신규성)·#4668/#4623(코드젱 경로 위생)·#4807/#4525(TS 클라)·CLI류 — 전부 툴체인/코드젠/클라이언트, 비보안 기각.
- **Microstable 실측 (2026-09-20, HEAD 23c0163)**: exit-크로버 **NOT ACTIVE(구조적)** — `assign`/`SystemProgram::assign` 코드 0매치(lib.rs:784·2912는 주석·에러 문자열), remaining_accounts 0, CPI 전수(446/3002 시스템 전송 + token transfer_checked/burn/mint_to)에 소유권 재배정 경로 부재. URL-credential **NOT ACTIVE** — keeper rpc_url 로깅 0매치, `extract_https_host()` https 정밀 매칭(2026-07-04 항목 실증 유지).

179. ☐ **(2026-09-20) CPI 평면에서 소유권을 재배정할 수 있는 모든 경로 × exit/재직렬화 경로의 교차 행렬을 감사하라.** (a) `SystemProgram::assign`·realloc-assign 가젯·close-reopen을 호출하거나 허용하는 CPI 전수 열거; (b) 사용 Anchor 버전의 exit()가 소유권 상실 계정을 재직렬화(크로버)하는지 생략(조용한 상태 유실)하는지 확인 — 어느 쪽이든 "entry-time 불변식 ≠ exit-time 상태"이며 이 간극을 명시적 불변식으로 닫을 것; (c) 방어: 치명 계정은 exit 재직렬화 암묵 의존 대신 명시적 재검증+커밋 경로로 영속화, 소유권 변경 CPI는 정책상 금지 목록화. Microstable: NOT ACTIVE(구조적 — 소유권 재배정 CPI 부재). LATENT: 소유권 이전 기반 핸드오프(에스크로 양도·프로그램 마이그레이션) 도입 시 즉시 재평가.

180. ☐ **(2026-09-20) URL-embedded 자격증명(userinfo)은 파싱 거부 + 전-로그-경로 레드랙션 대상이다.** RPC/게이트웨이/DB 엔드포인트의 `scheme://user:pass@host` 형태: (a) 설정 로더에서 userinfo 존재 자체를 거부하거나 분리-비밀 저장소로 강제; (b) 로그·에러·파노믹 익셉션·배포 출력은 host만 렌더(Anchor #5061의 자산-운영판); (c) 커밋 히스토리·CI 아티팩트·디버그 덤프에서 userinfo 패턴 정기 스윕. Microstable: NOT ACTIVE(rpc_url 로깅 0매치 + https 정밀 파싱).

### 2026-09-23 blackteam — A155(Radix borrowed-reference downgrade) Anchor 쌍둥이

- **Radix 엔진 결함의 Anchor 일반형**: 권한이 참조의 *분류*(타입·서명자 상태·소유자·PDA 유도 여부)에서 유도되고, 참조가 신뢰 경계(엔트리 컨텍스트→헬퍼 함수→CPI→콜백)를 가로지를 때 분류가 재평가되지 않으면 **대여 자체가 분류 세탁 단계**가 된다. Anchor 표면: (a) `UncheckedAccount`/`AccountInfo` 전달은 소비 프레임에서 `require_keys_eq!`/owner/discriminator 재유도 없이 소비되면 A155 — 소비 지점 재유도 교리와 정확히 일치; (b) PDA 참조는 소비 지점에서 유도 시드 재계산으로 기원 증명; (c) CPI 수신자는 "호출자가 갖고 있었으니 인가됐다"는 상속 금지 — CPI 프레임에서 서명자/소유자 독립 재확립(A70 계열과 교차). Radix 공식 포렌직의 **AI 코드분석 발견** 귀속 주목: 공개 소스의 잠복 결함이 AI 탐색 비용으로 노출됨 — 인가/발행 경로의 연속 자동 재검토가 방어의 대칭 의무가 됨.

181. ☐ **(A155 쌍둥이, 2026-09-23) 참조의 권한 분류는 모든 프레임/대여 경계에서 재유도되거나 증명 가능하게 보존되어야 한다 — 이전 프레임의 분류 상속 금지.** (a) 값 보유 객체(토큰 계정·민트·vault 상태)의 참조가 헬퍼 함수·CPI·콜백으로 전달되는 전수 경로에서, 소비 지점이 해당 프레임의 실제 기원(key 동등·owner·서명자·PDA 재유도)으로 권한을 재확립하는지 검증; (b) "엔트리에서 검증됐으므로 콜리에서 재검증 불필요" 관행은 A155 정의상 결함 — 엔트리 검증과 콜리 재검증의 비대칭이 있는 경로를 명시적 불변식으로 문서화하거나 폐쇄; (c) 프레임워크·엔진 수준 권한(Anchor 제약·SPL 소유권)에 의존하는 설정(role·allowlist)은 그 엔진 강제가 실패할 경우의 잔여 폭을 명시 — role이 "allow all"이면 엔진 소유권 강제가 유일한 방어선임을 위협모델에 기록; (d) 감사·검증 아티팩트는 commit×path에 결속되어야 하며 커버된 인가/발행 경로의 재작성은 재검토 트리거(audit-revision drift). Microstable 실증 (PART B 2026-09-23, HEAD 23c0163): **DEFENDED(소비-프레임)** — pyth `UncheckedAccount` 소비 함수 내 권한 재유도(require_keys_eq lib.rs:3159-3162 + feed_id 동등 + publish_time + PRICE_MIN/MAX + confidence + owner), 마이그레이션 UncheckedAccount 전부 바디 결속, remaining_accounts 0. LATENT: 헬퍼로 참조를 넘기는 신규 경로 도입 시 소비 지점 재유도 강제.
182. ☐ **(RUSTSEC-0285 자산화, 2026-09-23) keeper TLS 백엔드는 단일 평면이다 — 어드바이저리 추적·lockfile 패치를 CI가 소유하라.** keeper reqwest는 `rustls-tls` 단일 백엔드(`default-features = false`, native-tls 폴백 부재 — keeper/Cargo.toml:23)로 Hermes/RPC HTTPS 전 경로를 수행한다. (a) TLS 스택 크레이트(rustls·hyper-rustls·quinn-proto·ring·rustls-webpki)의 RustSec 발행을 cargo-audit/deny CI가 상시 추적 — MEDIUM 이상 발행 시 lockfile 갱신 없는 배포 금지; (b) lockfile-only 패치는 프로덕션 빌드 전 즉시 반영 — 선례: SPL token #179(09-18)이 RUSTSEC-2026-0285로 rustls 0.23.37→0.23.45를 lockfile-only로 즉시 반영, Microstable은 `cargo update -p rustls` 권고(09-15 블랙팀 배치) 8일째 미집행; (c) 어드바이저리 영향 판정은 원문 텍스트 기준으로 — 0285는 "handshake transcript is still authenticated"(I:N)로 MITM이 핸드셰이크 변조·완성 불가, 따라서 B14/RTD-2026-0912-01(Hermes 결속 갭)과의 합성 상향은 불성립: CVSS 라벨(5.3 MEDIUM)과 실질 무결성 영향(없음)을 구분해 기록할 것; (d) Microstable 실증: Cargo.lock rustls 0.23.36(영향 범위 ≥0.23.13 <0.23.45) + 0.21.12(unaffected) 이중 엔트리 — MEDIUM 캐리포워드.
183. ☐ **(C23-Neutron 번역, 2026-09-24) admin/upgrade authority를 DAO·체인 거버넌스에 위임한 배포는 위임 대상 권한 평면의 침해 비용을 자기 위협 모델에 포함해야 한다.** (a) 온체인 프로그램의 upgrade authority·admin이 SPL Governance DAO/멀티시그에 위임된 경우 해당 거버넌스의 제안 정족수·참여율·지연이 곧 프로그램 방어의 상한 — 감사는 앱 코드만 커버(audit-unit ≠ compromise-unit); (b) admin 재할당/권한 이전 명령은 timelock + 이중 서명(2-of-N)으로 게이트 — 단일 통과 제안이 권한 평면 전체를 재작성해서는 안 됨; (c) 거버넌스 제안의 설명 라벨("research"/"upgrade")은 검증이 아니라 메타데이터 — 투표자·자동화의 승인 프록시로 사용 금지(META-73 거버넌스 평면 번역); (d) Microstable 실증 (PART B 2026-09-24, HEAD 23c0163): **NOT ACTIVE(구조적)** — 권한 평면 TRUSTED_INITIALIZER `require_keys_eq` + 2-of-3 keeper_set(lib.rs:153-163), EmergencyShutdown 이중 서명(lib.rs:2602-2610), 온체인 거버넌스 평면·admin 재할당 명령 부재, `devnet_force_reinit`은 devnet-admin 피처 게이트; 메인넷 프로그램 불변성은 `security/program-immutability-proof.txt`(2026-02-22 검증)로 문서화 — 업그레이드 오소리티 폐기 상태. LATENT: 향후 DAO 위임·업그레이드 가능 배포 전환 시 제안 정족수·참여율·지연을 위협 모델에 포함 필수.
184. ☐ **(Anchor #4845 번역, 2026-09-24) `*_if_needed` 초기화 분기는 "이미 존재해서 스킵한" 계정의 Token-2022 extension 세트를 온체인 재검증하라.** (a) anchor-spl `init_mint_if_needed`/`init_token_if_needed`의 스킵 분기는 기존 계정을 프로그램 가정(보통 "확장 없음")과 동일하다고 암묵 취급한다 — 해당 계정의 extension 구성(TransferHook·TransferFee·NonTransferable·InterestBearing·MetadataPointer)을 init 직후 assert할 것(otter-sec/anchor #4845, 09-23 커밋 2bfd1fe가 상류에서 수정한 암묵 가정); (b) 선점(pre-init) 경로: mint 주소가 프로그램 PDA가 아니거나 seeds 예측 가능하면 공격자가 extension-laden mint을 선제 생성해 if_needed 스킵을 유도 — mint PDA 유도 강제, 불가 시 extension 세트 명시 검증; (c) TransferHook extension은 기존 Token-2022 CPI-callback/stale-data 벡터(matrix 해당 섹션)와 직접 결합하므로 extension 세트 검증은 그 벡터의 사전 차단 계층; (d) 한계: PR 본문 미열람 — 커밋 제목+구조 기반 흡수(#5011 관행 동일). Microstable 실증 (2026-09-24, HEAD 23c0163·mtime 02-28 동결): **NOT ACTIVE(구조적)** — `init_mint`/`InitMint`/`token_2022`/`Token2022`/`extension` 프로그램 전수 0매치, mstb_mint·담보 mint은 init 시 canonical 바인딩(FIX CR-01, lib.rs:2188). LATENT: Token-2022 전환·신규 담보 mint 추가 시 즉시 재평가.

### 2026-09-25 redteam — 보호 오더플로 잔여 샌드위치(arXiv 2609.28115) + 실패 tx 팬텀 이벤트(Anchor #4884)

- **arXiv 2609.28115 "No Place to Hide: An Analysis on Protected Order Flow Sandwich Attacks"**(09-23 리스팅, 3년 종단측정): Ethereum·**Solana**·Tron·Base·Arbitrum·Monad 6체인에서 프라이빗 RPC·네이티브 보호(protected order flow) 대상 샌드위치 **2,800만 건 식별**(초록 기준) — 블록 내·**크로스블록 wide** 공격 탐지 휴리스틱 + 봇 행동 필터링으로 합법 거래와 구분. 기존 매트릭스(A8/C25/A71/META-09·Aave/CoW 흡수)의 '보호 실패→공개 멤풀 노출' 고장 모드와 달리 **보호가 설계대로 작동해도 잔여 샌드위치가 존재함을 측정으로 실증** — 제출 레인 사유화는 경계(boundary)가 아니라 확률적 완화(mitigation).
- **Anchor #4884 "fix(client): Don't report failed transactions in events listener"**(97e2d91, 09-23 23:22 UTC, merged): pre-fix 클라이언트가 **실패 tx의 이벤트를 정상 이벤트로 보고**. Solana 런타임은 실패 tx의 상태 변경을 전량 롤백하지만 실행 중 발행된 이벤트/로그는 관측 가능 — 이벤트 소비자가 커밋되지 않은 상태 전이에 반응한다. D27(RPC 오염, 이벤트 '내용' 위조)과의 구분: 여기선 이벤트가 진짜 프로토콜 이벤트이고 오염면은 '실행 상태' 채널.

185. ☐ **(2026-09-25) 사유/보호 제출 레인(Jito·프라이빗 RPC)은 MEV 방어 '종결' 주장의 근거가 될 수 없다 — 잔여 노출을 위협모델에 명시하라.** (a) 사유 레인 채택·권고 문서에서 "제출 경로 사유화 = 샌드위치 차단" 서술 금지 — 크로스블록 wide 샌드위치·레인 유출·경매 내부 우선권(A71 Jito tip auction)은 레인 작동과 무관하게 실증된 잔여 경로; (b) 모니터링은 단일 블록/단일 베뉴 시야를 넘는 종단 wide-샌드위치 휴리스틱(블록 경계 횡단 가격 왜곡 지속 + 봇 행동 필터) 포함 — 표준 모니터는 이 클래스에 구조적으로 맹목; (c) 방어 클레임 감사: "protected flow 사용"을 컨트롤로 기록한 문서는 완화(mitigation) 항목으로 재분류. Microstable 실증 (2026-09-25, HEAD 23c0163): **NOT ACTIVE(구조적)** — keeper 표준 RPC 제출, jito/bundle/private-rpc 전수 0매치(사유 레인 방어 클레임 자체가 부재). LATENT: 프론트러닝 방어 목적 사유 레인 도입 시 '종결' 아닌 '완화'로 위협모델 기록 + wide-샌드위치 모니터링 동반 필수.
186. ☐ **(2026-09-25) 이벤트/로그 소비 지점은 트랜잭션 실행 상태(tx status)와 결속하라 — 실패 tx의 팬텀 이벤트가 오프체인 자동화를 오염시킨다.** Solana 실패 tx = 계정 상태 전량 롤백이지만 프로그램 이벤트/로그는 관측 가능(Anchor #4884가 상류에서 수정한 클라이언트 암묵 가정 "이벤트 발행 = 상태 커밋"). (a) 모든 이벤트/로그 소비 지점 전수 열거 — meta.status/err 결속 없이 이벤트를 상태기계 입력으로 소비하는 경로는 결함; (b) 상태기계는 event-without-commit을 비이벤트로 처리하고, 경보·리밸런스·지급 트리거는 커밋 확인 후에만; (c) 공격 원가가 저렴함에 주목 — 실패하는 후속 인스트럭션만 붙이면 되므로 이벤트 모방 공격에 서명·권한 불필요(공격자가 가짜 이벤트를 발행하는 게 아니라 **진짜 프로토콜 이벤트가 커밋 없이 관측되게** 만든다 — D27 내용-위조와 직교하는 상태-채널 오염); (d) Anchor 클라 체인 의존 시 #4884 수정 포함 버전으로. Microstable 실증 (2026-09-25): **NOT ACTIVE(구조적)** — keeper Anchor 클라 이벤트 리스너 소비 부재(addEventListener/onLogs/Event::decode 전수 0매치; utils.rs:651 events HashMap은 로컬 레이트리밋 상태, 온체인 소비 아님). LATENT: 이벤트 기반 상태 동기화·인덱서·얼러터 도입 시 tx-status 결속 강제.

187. ☐ **(ToB TEE+MPC 번역, 2026-09-26) 파괴적 키-상태 전이(논스·프리시그니처 소비/삭제)는 롤백-저항적 종결을 요구한다 — 호스트 제어 저장장치에서 '삭제'는 어태스테이션 없이는 되돌릴 수 있다.** Trail of Bits 「Don't let TEEs break your MPC」(2026-09-25): TEE 내 threshold signer가 사용된 pre-signature를 삭제한 뒤 **악성 호스트가 파일시스템 상태를 롤백**하면 논스 쉐어가 재사용되어 개인키 쉐어가 유출된다 — MPC의 임계값 보호가 TEE 호스트의 상태-되감기와 조합되는 지점에서 무너지는 경로. (a) 일회용 암호상태(논스·프리시그니처·시퀀스)의 소비·삭제는 단조 카운터·어태스테이션 결속 영속 계층에서만 종결로 인정; (b) 어태스테이션은 MPC 당사자 신원에 결속(ToB 권고) — 무기명 TEE 증명은 롤백 호스트를 걸러내지 못함; (c) 커스터디·서명 인프라 감사 체크리스트에 '삭제 후 호스트 롤백 재현' 시나리오 명시. Microstable 실증 (2026-09-26): **NOT ACTIVE(구조적)** — keeper 서명 키는 평문 키파일(TEE/MPC 커스터디 부재), Solana 리플레이 보호는 블록해시 기반·durable nonce는 온체인 권한 → 호스트 파일시스템 롤백으로 '소비된 논스'를 부활시킬 수 없음(ToB 패턴에 대한 구조적 방어 관찰). LATENT: 키 커스터디를 TEE/MPC 서명자로 이전하는 시점 즉시 재평가 + 일회용 상태 종결에 온체인 단조 권한(논스 어카운트·시퀀스) 강제.
188. ☐ **(레드팀 전방 변형, 2026-09-28, 미발생 — B120 축) 클러스터/프로그램 정체성은 주소·URL 동일성이 아니라 제네시스 해시·빌드 증명으로 검증하라.** (a) 키퍼·클라이언트는 기동 시 `getGenesisHash` 1회 호출 + 상수 핀(불일치 시 부팅 거부) — 교차-RPC 검증은 엔드포인트 간 *일관성*만 보증하고 *클러스터 정체성*은 보증하지 않는다(일관된 가짜 클러스터를 가리키는 양 엔드포인트에 무력화 — Microstable 키퍼 실측: 핀 부재, 파인딩 2026-09-28 MEDIUM; 대시보드 `docs/app.js` 부트스트랩 genesis 교차검증 존재와의 비대칭); (b) SVM 신규 체인·롤업 배포 시 정규 프로그램 주소(SPL Token·ATA)는 선점 배치 선소유 — 멀티체인 확장 시 program identity ≠ address equality, 배포자 서명·verify.osec.io 빌드 증명 결속 필수(B115/D43 축). 활성화 트리거: 멀티체인 SVM 배포 개시, 양 RPC 엔드포인트 동일 인프라로 통합, RPC 도메인 DNS 인계.

### 2026-09-29 redteam — Anchor #5105 매크로 하이젠 식별자 충돌(제약 자기비교 우회) → A156 승격

- **Anchor bce16223 / PR #5105** (2026-09-28T15:07Z, "fix(lang/syn): Fix macro hygiene to avoid shadowing between user code and macro generated variables"): 매크로 생성 변수가 `call_site()` 위생으로 전개되어 사용자 식별자와 섀도잉 충돌 시 **키 검증이 자기 자신과 비교되어 우회** — 상류 원문 "This causes keys to be compared against themselves, bypassing validation". PR 본문+전체 패치(103KB) 열람으로 영향 식별자 전수 확정(~50종 `private_ident`): has_one/close 축 `my_key`·`target_key`·`close_authority`, address 축 `actual`·`expected`, 일반 핸들러/CPI 축 `ctx`·`ix`·`accounts`·`value`·`result`·`space`·`lamports`, Token-2022 코드젠 축 `transfer_hook`·`permanent_delegate`·`extensions` 등 + `__`-family. 수정은 **master 전용** — Microstable anchor-lang 0.31.1 포함 출시 라인 전부 잔류. **매트릭스 A156 승격(미발생 전방 벡터)** + 체크리스트 189. Microstable 실측: **NOT ACTIVE** — 충돌 세트 필드 선언 0매치, `close = claimant`(lib.rs:2515)·`address = token::ID`(2331/2401)·seeds 전부 무충돌. LATENT: 신규 Accounts 필드 일반명 + 제약 참조 시 즉시 활성화.
- **Anchor 창 내 기타 3건**: #5120(safety check 필드 위치 정확화 — 진단 품질)·#5111(CLI cluster URL 경로 토큰 레드랙션 — #5061 연속, 툴체인 기밀성 1줄)·#5119(빌드 toolchain 인자 — 비보안)·#5086(v2 CPI 문서). 기각/1줄 처리.
- **RustSec 신규 2건** (09-28 오전, 0310/09-25 경계 이후 첫 증분): RUSTSEC-2026-0312 **x509-validator — excluded all-zero iPAddress name constraints not applied**(이름제약 조용한 미적용 — "검증 존재·조용히 미작동" 패밀리, A156과 같은 날 수렴 관찰)·RUSTSEC-2026-0311 latex-rust 스택 오버플로. `microstable/solana/Cargo.lock` **양 크레이트 0매치 — 무관**(리스팅 atom 직접 확인).
- **arXiv 09-25 제출 배치 재스캔**(API 최신 40편 전수, 경계 09-25T17:52Z 이후 신규 제출 0 — 주말 skipDays): 어제 주카테고리(cs.CR) 38편 스윕의 커버리지 갭 보완 — 교차등재(cs.GT 주카테고리) **"How Much Must a Private Mempool Hide? Exact Leakage Thresholds for Sandwich Attacks"**(09-25T15:15Z): 상수적 AMM 1차가격 샌드위치 경매의 정확 해 — 유출된 피해자 크기 구간 중 **하한만** 수익성·실행가능성을 결정하고 상한은 무관; 2인 이상 대칭 입찰 시 경매인이 기대 순 있 전액 흡수. MEV 이론 INFO — Microstable NOT ACTIVE(AMM 부재·공개 멤풀 샌드위치 표면 부재, ☐185 보완). Werracle(EVM 인트라블록 AI 서킷브레이커)·복권 커밋-리빌 설문 = 방어 제안/설문, 신규 공격 0.
- **Halborn 경로 해소**(09-28 미해결 이월): `/blogs/` 404 → **`halborn.com/blog` 정상**(사이트맵 인덱스+서브맵 직접 확인, 전 페이지 lastmod 09-22 사이트 재생성). 포스트 목록은 readability 미추출(JS 렌더링 추정) — 신규 포스트 시그널 획득 불가, 한계 명시 후 이월. CTF: DVD 챌린지 1-18 불변(직접 실측)·Paradigm/Ethernaut 신규 라이팅업 검색 무신호(검색 품질 한계 명시).

189. ☐ **(Anchor #5105 번역 / A156, 2026-09-29) Accounts 필드명·제약 표현식 타깃·`#[instruction]` 인자명은 프레임워크 코드젠 내부 식별자와 충돌하지 않는지 기계 검증하라 — call_site 하이젠 시대 Anchor에서 이름 충돌은 제약 자기비교 우회가 된다.** (a) 충돌 세트 금지 목록을 CI lint로 강제(전수: `my_key`·`target_key`·`my_owner`·`actual`·`expected`·`actual_owner`·`actual_field`·`wallet_address`·`owner_address`·`owner_program`·`close_authority`·`space`·`required_lamports`·`lamports`·`value`·`result`·`ix`·`ctx`·`accounts`·`e`·`_arg`·`transfer_hook`·`permanent_delegate`·`pausable`·`extensions`·`metadata_pointer`·`group_pointer`·`group_member_pointer`·`cpi_program_id`·`cpi_ctx`·`cpi_context`·`cpi_accounts`·`return_data` + `__`-접두 family) — #5105 포함 버전 이전 빌드 전체가 대상; (b) 특히 `close =`/`has_one =`/`address =` 타깃 필드명 — 상류 예시 그대로 `close = my_key`+필드 `my_key`가 자기비교 우회; (c) "제약이 존재한다"≠"제약이 유효 참조를 검사한다" — 치명 제약은 `cargo expand` 산출물의 실제 비교문을 감사 증거로 샘플링; (d) anchor-lang #5105 포함 릴리스 출시 즉시 업그레이드(현재 master 전용). Microstable 실증 (2026-09-29, HEAD 23c0163·anchor-lang 0.31.1): **NOT ACTIVE** — 충돌 세트 필드 선언 프로그램 전수 0매치, 제약 사이트 전수 무충돌(`close = claimant` lib.rs:2515·`address = token::ID` 2331/2401·seeds). LATENT: 신규 Accounts 필드 일반명(`space`/`value`/`result`/`ctx`)+제약 참조 조합 도입 시 즉시 활성화 — 명명 정책으로 예방.

**패턴: Optional-None 제약 문법 (anchor #5007, 2026-10-02 머지 29d3231)** — `mint::authority`·`mint::freeze_authority` 제약식에 `None` 리터럴 허용. (a) 판별은 `parser::expr_is_none()` **구문 테스트** — None으로 평가되는 비리터럴 식은 계정 경로로 빠지는 구문↔의미 간극(A156 섀도잉과 동일 구조); (b) None 제약은 `generate_optional_account_check`가 `quote! {}`로 계정 검사 무음 스킵 — 컨텍스트 계정 제거가 "정리"로 위장(A157); (c) `freeze_authority = None`+`init` 허용 vs `authority = None`+`init` 금지 비대칭 — 문법 전이 실수 표면; (d) Microstable (2026-10-03, anchor-lang 0.31.1): 문법 부재로 NOT ACTIVE — lib.rs:2320 `mint::authority = protocol_state`이 반전 대상 형태, #5007 포함 릴리스 업그레이드 시 ☐190 lint 선행 필수.

**패턴: 계정 타입 내 참조 보유·내부 가변성 (anchor #5107, 2026-09-28 커밋 1cecf30)** — Context 계정 타입은 소유 값만 보유할 것. (a) `Cell<Option<&'info u64>>`·`RefCell`류 내부 가변성 참조 유지는 Anchor 1.0 단순화 수명 체계에서 참조가 대상보다 오래 생존(댕글링) 가능 — 컴파일러 수명 보증이 매크로 경계에서 소멸(A158, #5007·#5105와 같은 매크로 경계 패밀리); (b) `AccountInfo`의 lamports/data 배킹 참조를 `ctx.accounts` 필드 참조로 교체 금지 — 계정 내용 자체를 변경할 것(상류 문서 지침 원문); (c) 발견 원시자: Anchor 1.0 프로그램 계정 타입 정의 전수 `Cell<`/`RefCell`/`Option<&'info` grep; (d) Microstable (2026-10-04, anchor-lang 0.31.1): NOT ACTIVE 이중 근거 — 수명 체계 이전 버전 + lib.rs 4,669행 Cell/RefCell 0매치(소유 값 전용). 1.0 업그레이드 시에도 참조-보유 계정 타입 도입이 선행돼야 활성화(☐191 업그레이드 게이트).

### 2026-10-05 redteam — Anchor #5129 deploy program-id 의도-정체성 분기 → A159 승격 + Keychain 서명 경로 클러스터 가족 강화

- **Anchor #5129** (09-30T15:41Z open 미머지, swaroop-osec): `anchor program deploy`가 `--program-id`를 무시하고 키페어 공유키로 배포·IDL 기록 — 의도-효과 침묵 분기의 아티팩트 세탁. 수정(`resolve_program_id()`)은 mismatch를 RPC·지갑·security-metadata 해석 이전에 거부. **매트릭스 A159 승격** + 체크리스트 192.
- **OtterSec Solana Keychain 감사(09-22, 46pp 4M/15L/8I — 레인 열화기 부채 청산)**: 서명 경로 클러스터 — `.slice()` 공유 뷰 비동기 서명 중 변조(검증-서명 스냅샷 분기), 이중 직렬화 인증 무효화, 가변 서명자 참조 저장, BOM 제거 서명 파괴, 공백 길이검증 우회, 비정규 서명 식별자 반환. B84/B97/B102 가족 강화(신규 벡터 아님 — 기지 메커니즘의 신규 위치, 미발생).

192. ☐ **(Anchor #5129 / A159, 2026-10-05) 배포 도구의 의도 파라미터는 효과와 일치하는지 기계 단언하라 — `anchor program deploy --program-id X`는 X에 배포했다는 증거가 아니다.** (a) CI 배포 게이트: `anchor deploy` 전 `program-id == 키페어 공유키` 단언(또는 배포 후 `IDL address == 의도 주소` + 온체인 program account owner 이중 확인) — #5129 미머지 시점 모든 출시 CLI에서 `--program-id`는 무시되고 키페어 주소가 IDL까지 오염; (b) 배포 결과 주소의 출처는 명령줄이 아니라 **온체인 program account + IDL 비교**로 — 단일 출처(도구 출력) 증거 금지; (c) deploy 키페어 파일은 CI 변조 표면 — 키페어 해시를 리포에 핀, 불일치 시 중단; (d) #5129 머지·릴리스 즉시 CLI 업그레이드(현재 open). Microstable 실증 (2026-10-05, HEAD 23c0163): **NOT ACTIVE** — `--program-id` 사용 0매치(Anchor.toml localnet 핀만 존재, scripts/ deploy 플래그 부재). LATENT: 메인넷 배포 파이프라인이 `--program-id` 관행 채택 시 즉시 상속.

**패턴: 제너릭 계정 타입 디스크리미네이터 공유 (anchor #5136, 10-01 open — footguns.mdx +28행 전문, A160)** — `#[account]` 기본 디스크리미네이터 파생은 구조체 이름만 사용, 제너릭 인자 미포함. (a) `State<u128>` 계정이 `State<u64>` 컨텍스트로 역직렬화 통과 — 값 앞 8바이트만 해석, 잔여 무검증(타입 혼동이 기본 동작); (b) 완화는 별개 구조체+별개 디스크리미네이터 또는 저장 타입 태그 명시 검증(상류 문서 지침); (c) 발견 원시자: `#[account]` 구조체 정의 전수 grep — `struct .*<T`형(수명 `'info` 제외) 매치 시 즉시 경보; (d) Microstable (2026-10-06, anchor-lang 0.31.1): NOT ACTIVE — 제너릭 `#[account]` 0건(매치 전수 `<'info>` 수명뿐). LATENT: 제너릭 상태 타입 도입 즉시 활성화(☐193).

**패턴: 클라이언트 SDK 아티팩트-정체성 결합 (anchor #5143, dcdd885 10-05 머지·v1.2.1 시점, A159 소비축)** — pre-fix `Program.at(X)`는 fetch한 IDL의 `address` 필드를 무검증 결합: X≠Y 어긋남이어도 반환 Program은 Y에 묶여 이후 인스트럭션·PDA 파생 전부 Y 네임스페이스로 침묵 이동(A159 #5129 세탁 사슬의 소비 다리). (a) `Program.at` 사용 지점은 반환 `programId == 요청 주소` 런타임 단언 필수(수정 버전은 mismatch throw — v1.2.1+); (b) `new Program(idl)` 직접 생성은 여전히 IDL 출처 신뢰에 전가 — IDL 출처는 온체인 조회로 고정; (c) 수복≠배포 — 기존 fleet 무기한 잔존, 프론트 종속성 버전 핀. Microstable (2026-10-06): `Program.at(` 0매치 — NOT ACTIVE(구조적).

**감시: v2 dup-mut 검사 재배치 (anchor #5091, 09-23 open·10-05 갱신)** — 전역 dispatch 수준 mut 비트마스크 중복검사를 `load`/`load_mut` 수준으로 이전(바이너리 4-10% 감소). 이동 후 비-load 경로(raw AccountInfo 접근 등)의 에일리어싱 보호 커버리지는 미검증 — v2 채택 전 load 경로 전수 통과 + raw 접근 잔존 grep 선행. 미머지 감시 대상(벡터 미승격).

193. ☐ **(Anchor #5136 / A160, 2026-10-06) `#[account]` 데이터 타입은 제너릭 타입 파라미터를 가져서는 안 된다 — 기본 디스크리미네이터는 구조체 이름만 파생하므로 서로 다른 구체화가 같은 검증 통과권을 공유한다.** (a) CI lint: `#[account]` 부착 구조체의 타입 파라미터(`<T>`형, 수명 `'info` 제외) 정적 금지; (b) 불가피한 제너릭 상태는 저장 타입 태그 필드 + 핸들러 진입 검증(상류 권고); (c) 라이브러리·프레임워크 계정 래퍼 도입 시 구체화 충돌 매트릭스(동일 구조체·서로 다른 T 조합) 명시 검토; (d) 파생 알고리즘 변경 없음 — #5136은 문서화이므로 모든 anchor-lang 버전 적용. Microstable 실증 (2026-10-06, HEAD 23c0163·anchor-lang 0.31.1): **NOT ACTIVE** — 제너릭 `#[account]` 구조체 0건(lib.rs 전수 grep, 매치 전수 `<'info>` 수명뿐). LATENT: 제너릭 상태 컨테이너 도입 시 즉시 활성화.

**패턴: zero↔init 가변 별칭 (anchor #4871, 10-06 머지 035797c, A161)** — (a) 동일 인스트럭션(및 composite 구조 경계 전체)에서 `zero` 필드와 `init` 필드의 주소 동일성은 수정 전 버전(후방 전용 스캔 시대 전체)에서 검출 불가 — init가 다른 제약보다 먼저 실행해 제로 충전된 계정이 zero를 통과, 동일 주소가 두 쓰기 가능 타입 래퍼에 결속; (b) `zero`는 "미사용 계정" 의미론(원타임 가드·재생 방지)으로 쓰이므로 별칭 결속은 가드 우회가 된다; (c) pure-init의 duplicate-mutable 검사 제외가 composite 경계 별칭을 놓친다 — `dup`는 zero 고유성 스캔을 재개하지 않음; (d) 발견 원시자: Accounts 구조체(composite 하위 포함) 전수에서 zero+init 혼재 grep; (e) Microstable (2026-10-11, anchor-lang 0.31.1): `zero` 0매치 — NOT ACTIVE. LATENT ☐194.

194. ☐ **(Anchor #4871 / A161, 2026-10-11) `zero` 제약(원타임/미사용 계정 보증)과 `init` 필드의 주소 동일성은 기계 배제하라 — 제약 실행 순서 간극이 가드를 우회한다.** (a) CI lint: 하나의 Accounts 구조(composite 하위 포함)에서 `zero`+`init` 혼재 정적 거부, 불가피 시 주소 동일성 런타임 단언; (b) `zero` 통과는 수정 전 전 버전에서 "한 번도 초기화 안 됨"을 보증하지 않음(원타임·1회 청구 의미론 사용 인스트럭션 전수 재검); (c) anchor-lang #4871 포함 릴리스(v1.2.2 시점, 추정·미검증) 출시 즉시 업그레이드; (d) `dup`는 별칭 방어가 아니다. Microstable 실증 (2026-10-11, HEAD 23c0163·anchor-lang 0.31.1): **NOT ACTIVE** — `zero` 제약 0매치(init 8곳과 별칭 평면 부재). LATENT: zero 가드 도입 시 즉시 활성화.

**패턴: IDL 타입 별칭 첫-정의 포획 (anchor #5131, 10-08 머지 3da9877, A162)** — (a) 동일 이름·상이 정의 타입 별칭이 모듈 분산 존재 시 IDL이 첫 정의 레이아웃으로 전체를 조용히 인코딩(수정 전 or_insert_with 전 시대); (b) TS 클라이언트의 잘못된 폭 인코딩/디코딩이 런타임 오류 없이 필드 해석 어긋남 — 소스 리뷰는 모듈별 올바른 정의를 봄(아티팩트만 어긋나는 감사 맹점); (c) 발견 원시자: `grep -rnE "^(pub )?type "` 이름 충돌·정의 상이 검사; (d) Microstable (2026-10-11): 타입 별칭 0건 — NOT ACTIVE. LATENT ☐195.

195. ☐ **(Anchor #5131 / A162, 2026-10-11) 타입 별칭 이름은 크레이트 전역 유일하게 — IDL 직렬화 레이아웃 결정권이 첫 정의에 조용히 포획된다.** (a) CI lint: 별칭 이름 중복(정의 상이) 정적 거부(#5131 포함 빌드부터 상류 에러 — 구버전은 조용함); (b) IDL 아티팩트 감사: 소스 타입 정의와 IDL 타입 폭 기계 대조, 어긋남 시 배포 차단; (c) 멀티 모듈 프로그램에서 공통 별칭명(`Amount`·`Fee`·`Index`) 사용 금지 — 모듈 한정 이름. Microstable 실증 (2026-10-11, HEAD 23c0163·anchor-lang 0.31.1): **NOT ACTIVE** — lib.rs 타입 별칭 0건. LATENT: 별칭 도입+모듈 분산 시 즉시.

**패턴: 클라이언트 음수 시드 인코딩 분기 (anchor #5153, 10-07 open — 전 출시 TS 잔류, A163)** — (a) TS 리졸버의 음수 i16~i256 시드 인코딩이 Rust `to_le_bytes`와 불일치(2의보수 미적용, i8만 우발 정상) — 동일 논리값이 다른 PDA 파생; (b) 오프체인 주소 신뢰(모니터·인덱서·화이트리스트)가 오파생 주소에 고정되면 프로그램 미검증 계정을 PDA로 오인 소비; (c) 2의보수 하 부호↔무부호 바이트 동가치(i16 -2 ≡ u16 65534) — 범용 클라이언트 크로스 타입 혼동; (d) Microstable (2026-10-11): 부호 정수 시드 0건(바이트 리터럴+as_ref+u8 배열 전수) — NOT ACTIVE. LATENT ☐196.

196. ☐ **(Anchor #5153 / A163, 2026-10-11) 클라이언트 PDA 파생은 프로그램 인코딩과 바이트 수준 동치 테스트로 고정하라 — 음수 부호 시드에서 리졸버와 프로그램이 다른 주소를 파생한다.** (a) 모든 arg-seed 타입에 TS 파생 바이트 ↔ Rust `to_le_bytes` 동치 단위 테스트(경계값: -1·최솟값) — #5153 미머지 시점 전 출시 TS가 대상; (b) 부호 정수 시드 도입 재검(가능하면 u64·바이트로 정규화); (c) 오프체인 주소 기반 제어(화이트리스트·모니터링)는 클라이언트 파생값이 아닌 온체인 seeds 검증 결과에 결속. Microstable 실증 (2026-10-11, HEAD 23c0163): **NOT ACTIVE** — seeds 전수가 리터럴/pubkey/u8 배열, 부호 정수 0건. LATENT: 부호 정수 시드 도입 시 즉시.

**관찰: owner= 제약과 Owner 트레잇 (anchor #5149, 10-07 머지 8d47347 — 승격 없음)** — `#[account(owner = X)]`는 Owner 트레잇 구현 계정 타입(Account<T> 등)의 소유자 검사를 재정의하지 못함(T::owner() 선행 거부). 기본이 더 엄격해 우회가 아니라 혼동/DoS 축 — "명시적 제약이 실제 검사를 대체한다는 착각" 관찰로만 기록. 올바른 패턴은 UncheckedAccount+owner=(상류 문서화).

**감시 갱신: dup-mut 검사 구조 유동 (#4871·#4874 머지, #5091 open)** — #4871이 pure-init의 dup-mut 제외를 has_composites 조건으로 변경, #4874가 HashSet→키 스캔 재작성, #5091(v2 dispatch 수준 제거 제안) 잔존 open — 중복 가변 계정 보호막 구조가 유동 중. v2 채택 전 load/load_mut 경로 전수 통과 + raw AccountInfo 접근 잔존 grep 재선행(기존 감시 유지·강화).

### 2026-10-13 redteam — Anchor #5168 AccountLoader exit 직렬화 재발견 → A164 승격 + 창内 Anchor 패턴 관찰

**A164 (PR #5168, 10-12 open 미머지)**: AccountLoader는 exit에서 `T::DISCRIMINATOR`를 바이트 0..8에 기록한다(`AccountsExit for AccountLoader`) — "AccountLoader는 exit 직렬화 없음"이라는 #4871(A161) 코드젱 타입 필터의 전제가 거짓으로 실증됨. zero/init 가변 별칭 검사에서 AccountLoader 제외 → 단일 신규 계정이 init 슬롯 + (cross-composite) `#[account(zero)] AccountLoader<T>` 슬롯 동시 만족. Solana 특유의 함정: **zero_copy(`#[account(zero_copy(unsafe))]`)·`load_init()` 경로가 Account 계열과 다른 직렬화 관습을 가지므로 'exit 부작용 없음' 직관이 문서가 아닌 구현에서 반증된다** — 검사·래퍼 타입 열거는 직렬화 부작용 표(모든 `AccountsExit` 구현 전수)에서 파생해야 한다. Microstable NOT ACTIVE(AccountLoader/zero_copy/load_init 전수 0매치) / LATENT ☐197.

**창内 Anchor 관찰(승격 없음)**: (1) #5165 — TS `SystemAccountsCoder.memcmp`가 `appendData` 인자 무시(사전 TODO 원문 존재): nonce 계정 fetch가 dataSize 필터만 적용, 의도 부분집합 아닌 전체 반환 — 오프체인 계정집합 신뢰 오염(A163 소비축 가족). (2) #5170 (lang-v2) — IDL 타입 저하의 Pod 래퍼 원시형 표기(PodU64→u64, 구조체 패딩·bool zero-copy 무효): declare_program! 재구성 레이아웃 어긋남 — 단, 컴파일 실패로 침묵 경로 부재(방어형, A162 가족의 라우드-실패 변형). (3) #5172 — `bump(canonical)` 문법 추가: IDL에 PDA 시드 유지·프로그램은 주어진 bump 검증 — 커스텀 bump 사용 시 IDL 시드 탈락(#5121)이라는 클라이언트 리졸버 공백의 상류 해소(기능, 비보안). (4) #5169 — 보안 어드바이저리 제출 프로세스 문서화(비보안, Anchor 보안 채널 정비 관찰).

**B83(RustSec quinn-proto 0338·0339·0342 — 0.11.13 라이브 핀 무조건 3건 적중, 패치 목표 ≥0.11.18)**: Solana 스택 특수성 — solana-client/QUIC 경로의 전이 의존성 quinn-proto가 신규 원격 DoS 5건 배치 등록(10-12). keeper 표준 RPC(HTTP/WS) 구성에서 악용 전제는 '악의 QUIC 피어'이므로 런타임 도달성은 2차(신뢰 RPC 가정). 의존성 감사 규칙: **Cargo.lock 핀 버전의 RustSec 영향 범위는 어드바이저리 단위(unaffected/patched 구간)로 매번 재평가** — 이번 3건은 'unaffected <0.5.0/0.6.0'처럼 사실상 전 버전 구간이라 노출 판정이 자동 갱신됐다.

### 2026-10-14 redteam — Anchor v2.0.0-rc.2 페이스 마커: A161 탑재·A164 미탑재(☐197 갱신) + #5124 security.json 소비측 도구

**☐197/A164 페이스 갱신 (v2.0.0-rc.2 = #5173, 10-13T12:22Z)**: CHANGELOG [Unreleased](rc2 본문)에 #4871(A161) "Block mutable aliasing between accounts marked `zero` and `init`" 탑재 확정 — 반면 **#5168(A164 수정) 미탑재**: PR API 실측 `state: open`·`merged_at: null`. fix-of-fix 갭(remediation↔coverage desync)이 v1.2.x 전 출시 버전에 이어 **v2 라인 첫 RC까지 지속** — AccountLoader 채택 즉시 활성 트리거(☐197)와 '출시 버전 AccountLoader 포함 실증' 종료조건 모두 잔류. v2 정식 출시 시점 #5168 머지 여부 재실증 의무.

**#5124 소비측 강제(관찰, Microstable 비적용)**: `anchor security fetch`가 온체인 `security.json` 판독·검증 + mainnet 배포 시 `--security-metadata` 부재 경고 + `anchor init` 템플릿과 동일한 security.json **거부** — META-82(security.json 온체인, 09-23 #4177 등록) future-watch의 '소비자 등장' 트리거 진전. 템플릿-미변경 거부는 배포 평면의 보증-세탁(A156 계열) 차단 인스턴스. Microstable은 보안 메타데이터 미사용 — NOT ACTIVE. 배포 파이프라인 채택 시 ☐192(CI deploy gate)와 결합 리뷰.

### 2026-10-15 redteam — Anchor #5177 리터럴 시드 소스텍스트 재구성 → A165 승격(☐198) + ☐182 rustls 0349 네트워크 벡터 양핀 적중

**A165 (PR #5177, 10-14T12:41:52Z 마스터 머지 8beae71 — v2.0.0-rc.2 이후 머지, 전 출시 라인 잔류)**: IDL `parse_seed`가 리터럴 시드값을 **소스텍스트 `.` 분할 복원**으로 생성 — `b"v1.0".as_ref()`는 IDL에 `v1`로, `"pool.config".as_bytes()`는 `pool`로, 이스케이프는 미디코드 원문 기록 → **IDL 소비 클라이언트가 프로그램 실제 PDA와 다른 주소를 파생**(PR 본문 원문 "clients derive the wrong PDA"). Solana 특수성: PDA 주소가 시드 바이트열에 전적으로 의존하므로 1바이트 재표현 오차가 완전히 다른 주소를 만든다 — 프로그램의 seeds 제약 검증은 정상 통과하고 오프체인 허용목록·모니터링·UI 파생만 어긋나는 **비대칭**(A163과 쌍대: A163은 클라이언트 인코딩축, A165는 아티팩트 생성축 — '선언≠아티팩트' 원칙의 시드 인스턴스). 감사 규칙: 시드 리터럴에 `.`·이스케이프가 있으면 IDL JSON const 시드값을 프로그램 소스 리터럴과 바이트 단위 대조하라 — 소스텍스트 토큰화 재결합(경로 파싱 규칙 재사용)은 상수 재표현 오염의 원천. Microstable NOT ACTIVE(전 시드 무점·무이스케이프 실측 — b"v2:agent_escrow"의 콜론은 무관) / LATENT ☐198(CI lint: 리터럴 시드 내 `.`·이스케이프 금지 + IDL↔소스 교차검증). 동창: #5180(&str const 시드 .as_ref() → E0282 빌드 실패 — 라우드, 승격 없음)·#5176(spl-v2 pausable mint 기능)·#5167(v2 alloc 제거 강화).

**☐182/RUSTSEC-0285 에스컬레이션 (rustls 0.23.46 배치 0346-0349, 10-14, 원문 전수 열람)**: **0349 네트워크 벡터가 듀얼 핀 0.21.12(Cargo.lock:3296)+0.23.36(:3308) 모두 적중**(unaffected 없음, patched ≥0.23.46) — 미인증 ServerHello가 서버명별 KX 그룹 예측 기록을 오염시켜 이후 핸드셰이크를 X25519MLKEM768→X25519 고전으로 강등(PQ 기밀성 상실, 세션 스토어 잔류 기간 지속, 공격자는 온패스 네트워크 위치만 필요·서버 인증 불요). keeper↔RPC TLS(keeper/Cargo.toml reqwest `rustls-tls` 실측) 경로 — 신뢰 RPC·사설망 가정 하 2차 노출, MEDIUM 유지·심화. 0346(Debug TLS 시크릿, AV:L)·0347(ECH, unaffected <0.23.44)·0348(Brotli 인증서 감압 DoS — rustls `brotli` 기능 비활성 실측, lock 내 brotli 크레이트는 reqwest HTTP 본문 압축 별개축) 전부 NOT ACTIVE. **구조적 사실: 0.21 라인에 패치 미제공 → 0.21.12 듀얼 핀 구조적 잔류(해소=핀 제거·상위 패키지 업그레이드). 패치 목표: 0.23.46+ 상향 + 0.21 의존 제거.** wasmtime 0350-0364는 블랙 10-15 런 0매치 확정 승계(레드 독립 실측 수렴: wasmtime lock 0매치, wasi 0.9.0/0.11.1 쉼 크레이트 별개 패키지).

**SPL pushed_at 정정**: 금일 solana-foundation/solana-program-library repo API 실측 **2026-09-30T10:55:38Z**(직전 런 기록 2025-03-11과 불일치 — 어느 쪽이 아카이브/리다이렉트 변인지 미판정, 다음 런 커밋 API 재실증 이월). 어느 쪽이든 창 개시(10-13 18:30Z) 이전 → 창 내 활동 0.

**arXiv cs.CR 레인 3차 시도 회복**(http 2회 빈 응답 → https 성공): 최신 20편 제목 전수 — 블록체인 신규 공격 메커니즘 0. LLM 에이전트 방어 클러스터(Kairos 거래적 보안 강제·Jev-Guard 편집가능 정책 트리 감사·Computer Use 자율성)는 B119 standing 매핑(결정론 Rust keeper — NOT ACTIVE 구조적).

### 2026-10-16 redteam — A166 승격: 폐쇄소스 Solana 프로그램 비트정합 소스 재구축(OtterSec GoonFi V2, ☐199 신설)

**A166 (https://osec.io/blog/goonfi-decompilation/, 2026-10-15 발행 — 창 내)**: 폐쇄소스 propAMM GoonFi V2를 온체인 바이너리와 **동일 바이너리를 산출하는 Rust 소스로 재구축** — 정지조건 = 재컴파일 바이트 정합. 판정기: 함수별 명령어 diff 스코어(누락/추가 100·순서 60·레지스터/즉시값 5·스택오프셋 1/바이트) + 결정론 1단계(무 LLM), 컴파일러를 결정론적 오라클로 사용 — "총점 상향+어떤 함수도 악화 없음+부정행위 없음"일 때만 머지. 입력 전부 공개: 배포 바이너리 + IDL + 온체인 tx + crates.io 시그니처. Rust 결정론 단서 익스플로잇: `items_in_deterministic_order`(로컬=소스 순·크로스크레이트=심볼명 순 → 소스 배치 복원), `core::panic::Location`(파일:라인:컬럼 임베드 → 소스 구조 누출), 라이브러리 함수 Cargo.toml 분리. 결과: hash-perfect 재컴파일 공개(renato-osec/goonfi-v2-decompiled) + $6.1M 크리티컬 발견(볼트 라이브 SPL 잔고 신뢰 → 증여로 스큐 바닦 → 반대편 자산 무료화 — **A34 external balance attribution의 Solana 쌍둥이**, 고전 정적분석이 놓치는 회계 오류).

**솔라나 특수성**: 프로그램 바이너리가 온체인에 영구 공개되므로 **'비공개 소스'는 배포 순간 무의미** — 적대자 감사 표면과 방어자 감사 표면이 대칭화된다. desync 패밀리(A153-A165, 주장≠아티팩트 발산)의 역축: 발산이 아니라 아티팩트의 완전 공개성.

**감사 규칙**: (1) 폐쇄소스 배포의 보안 평가는 재컴파일 정합 검증 가능성을 은폐 가정에 포함하지 말 것. (2) 가치 보유 프로토콤이라면 배포 .so를 독립 재컴파일과 바이트 diff — ☐199(A159 pub키 게이트의 바이너리 확장, 도구 자기증언이 아닌 아티팩트측 검증).

**Microstable**: NOT ACTIVE(오픈소스·증여-스큐 가격산정 부재 실측 — lib.rs `usd_balance`는 포지션 회계 필드, 가격=HERMES/Pyth). LATENT: 첫 메인넷 배포 시 ☐199 게이트 적용.

### 2026-10-17 blackteam — B121 파생 배포 게이트 ☐200 신설 (CryptoBilis/Ledger 물리 유통채널 임플란트)

200. ☐ **(B121 / CryptoBilis-Ledger, 2026-10-09) 하드웨어 서명자 도입 시 조달 증명을 배포 게이트에 포함하라 — 진품검사 통과는 장치 무결성이 아니다.** (a) 트레저리·민트 권한·키퍼 쿼럼용 하드웨어 서명자는 제조사 직송 + 배송 추적 경로만 허용 — "공인 리셀러"는 명단이며 훼손 증거가 아니다(CryptoBilis·MediaMarkt 양 공인 채널 임플란트 실증); (b) 벤더 진품검사(genuine-check) 통과를 장치 무결성 증거로 기록하지 말 것 — 검사는 보안요소(SE) 인증이며 추가 하드웨어 탐지 불가(Ledger 위협모델 자체 인정; 표본은 밀봉 박스·검사 통과 상태였음); (c) 프로토콜 키의 시드 노출 경로 최소화 — 디스플레이-탭·전파 유출이 무의미한 생성/보관 경로(HSM·TEE 내 생성, 무화면) 우선; (d) 사고 런북에 잔존 승인 전량 revoke 포함(드레인 후에도 standing approval이 입금을 계속 수확 — 70,000 USDT 10분 수확 실증); (e) 키퍼/트레저리 모니터링 트리거: 서명자-집합 변이(독립 가중치 키 추가)·소액 인→승인→출 테스트루프 패턴 — 임플란트 휴면기(수집→드레인 4개월)의 유일한 관측 창. Microstable 실증 (2026-10-17, HEAD 23c0163): **NOT ACTIVE(구조적)** — 서명 경로 하드웨어 지갑 0참조(keeper 파일기반 키페어, main.rs:203 `load_keypairs` + :205 `pin_keypair_integrity`); keeper-set 순환은 pending→commit 2단계(lib.rs:186/337) + 2-of-3 게이트. LATENT: 하드웨어 서명자 도입 즉시 활성화.

### 2026-10-18 blackteam — B122 TradeWiz: 수용형-키 서비스 팬아웃 드레인의 Solana 고유 축

**본체: attack-matrix B122(TradeWiz 09-30, ~$459K/20,932지갑 + LootBot 09-07 패밀리).** 여기엔 Solana 고유 패턴만:

1. **Rent 재수확 2차 패스**: 키 유출 드레인의 경제학에 토큰계좌 rent 포함 — 별도 가스 지갑으로 1차 SOL 스윕 후 ~3,000지갑의 잔여 SPL 회수 + **~93,000 토큰계좌 close로 189 SOL(총액 ~5%)** 회수. CloseAccount는 잔액 있으면 실패 → 1차 스윕 이후에만 가능한 후속 수익원. 모니터링: Transfer 버스트와 **CloseAccount 버스트** 둘 다 기계-케이던스 드레인 시그니처.
2. **온체인 구분 불가 원칙**: 피해 서명은 전부 합법적 소유자 서명 — Solana에는 approve/allowance 표면이 없어 키 유출 = 즉시 전량 이동. 방어는 사전(키 비수용 아키텍처: 만료 위임 서명/세션 지갑) 또는 탐지(수렴-컬렉터 패턴)뿐.
3. **수렴-컬렉터 포렌식 시그니처**: 수천 서명자 → 단일 컬렉터 수렴 + 수수료-지갑 이중서명으로 고객 집합 역식별(TradeWiz fee-payers 1/6 드레인 vs 대조군 1/400 = 70배 리프트). 수용형 서비스의 고객-집합 역식별 공격 표면.
4. **재인출 센트리**: 드레인된 주소 재입금 4초 내 재인출 — 키 유출 사고의 보상/환불은 **새 주소 + 소유증명**으로만 집행 가능(기존 주소 환불 = 재도난).

**Microstable (2026-10-18 실측, HEAD 23c0163)**: NOT ACTIVE(구조적) — 유저 키 수용 부재(사용자 지갑 직접 서명·담보는 PDA/ATA), keeper는 파일 기반 운영 키 3개 2-of-3(config.rs:68·315-316·432-434), export 표면 0매치(config.rs/main.rs grep), rotate_keeper_set(lib.rs:1895) 키 교체 경로 존재. LATENT: 수용형 키 성분(예: 프론트엔드 수용 지갑) 도입 시에만 활성화.

201. ☐ **(B122 / TradeWiz, 2026-09-30) 수용형 키 성분 도입 시(현재 Microstable 부재 — 조건부 게이트): (a) 대량 키 노출 경로(export/bulk-derivation)에 속도제한+알림, (b) N-지갑 기계-케이던스 스윕→단일 컬렉터 수렴 탐지(CloseAccount 버스트 포함), (c) 사고 시 보상은 새 주소+소유증명으로만, (d) 서비스 정지가 키 사본 무효화가 아님을 IR 플레이북에 명시.**
202. ☐ **(A4/A7, Argent-style smart wallet 2026-10-19) 복구·서명 실행 평면을 도입할 때 deadline과 일회성 실행을 함께 결속하라.** 복구 기간 setter는 `checked_add`/범위 제한과 owner·쿼럼 결속 없이 허용하지 말고, guardian 서명은 wallet·program/domain·caller·nonce·deadline·실행 파라미터 전체에 서명해야 한다. 실행 전 used-digest 또는 monotonic nonce를 저장하고 **같은 트랜잭션에서 동일 payload를 두 번 호출하는 부정 테스트**를 포함한다. Microstable은 EVM smart-wallet recovery/execution module과 사용자 서명 payload 소비 경로가 없어 **NOT ACTIVE**; 향후 세션 복구·대리 실행 PDA를 도입할 때 이 항목을 배포 게이트로 승격한다. Sources: https://hacked.slowmist.io/ | https://hub.rekt.news/

### 2026-10-22 — A168 Solana 거버넌스 Silent Veto / terminal-path 영수증 손실

203. ☐ **(A168, svmgov 2026-07 수정·10-14 공개) 보류된 위임 표·승인·청구 영수증은 상대방의 선택적 후속 호출에 의존해 terminal state로 닫지 말 것.** `cast_vote_override`처럼 선행 입력이 per-validator cache에 적재되면, 후속 주체가 영원히 호출하지 않는 순서를 상태 기반 퍼징으로 생성하고 `finalize/close/settle` 자체가 (a) 모든 pending을 합산하거나 (b) pending=0을 요구하도록 한다. 불변식은 `signed receipts = counted effects + pending`, finalized 이후 `counted effects = signed receipts`이며 exactly-once를 요구한다. Microstable은 `svmgov`·delegator vote·VoteOverrideCache가 없어 **NOT ACTIVE**; keeper quorum은 서명자 선택이고 tournament proposals는 로컬 평가 구조다. 향후 비동기 승인·위임 투표·상환 큐 도입 시 즉시 활성화.

### 2026-10-23 — A169 Automated AST-Targeted Repository Poisoning / Agent-Steered Low-Salience Backdoor

**Source**: arXiv 2610.23109, “Trojan Horse: Automated Repository Poisoning against Coding Agents” (2026-10-16).

- AST로 저장소 구조와 에이전트 실행 흔적을 매핑한 뒤, 가장 눈에 띄지 않는 삽입 위치를 고르고 탐지 원인을 역으로 학습해 위장하는 공격이다. 새 크레이트나 명령 주입이 없어도 정상 컴파일·정상 행복경로 테스트를 유지한 채 접근제어·PDA·비상 분기·빌드 보증 코드를 오염시킬 수 있다.
- **기존 항목과 구별**: D32는 스킬/정책 파일의 행동 오염, D51은 앵커 자바스크립트 의존성 갱신 경계, A156/A165는 앵커 코드젠·아이디엘 재현 오류다. A169는 저장소 코드의 저가시성 배치와 에이전트 피드백 루프가 핵심이다.
- **솔라나 우선 점검면**: `mint`/`burn` 권한 제약, PDA 시드·범프 헬퍼, stale/failover/emergency 분기, `build.rs`, 키퍼 서명자 선택과 오라클 신선도 게이트. 희귀 분기를 의도적으로 호출하는 부정 테스트가 없으면 에이전트가 고른 행복경로 회귀만으로는 방어되지 않는다.
- **Microstable**: **NOT ACTIVE(코드 런타임)** / **LATENT(에이전트 개발 경계)**. 현재 검토 트리에서 에이전트 실행 도구는 확인되지 않았고, 키퍼의 `Cargo.lock` 해시·레지스트리 출처 검증은 의존성 무결성만 보증한다. 소스 트리·최종 바이너리의 의미적 일치나 리뷰 흔적의 독립성을 보증하지는 않는다.
- 204. ☐ **에이전트가 읽거나 수정한 솔라나 저장소는 최종 트리 기준 클린룸 독립 리뷰·서명 커밋·소스 트리 매니페스트·권한/PDA/비상/마이그레이션 부정 테스트를 모두 통과해야 한다.** `Cargo.lock` 고정만으로 저장소 오염을 닫았다고 판정하지 말고, 리뷰된 소스와 배포 바이너리의 빌드 출처를 별도로 대조한다. **(2026-10-24 근거 강화)** arXiv 2607.22140('No Edges, No Verdict')는 실제 SBOM 78,612건 중 52.9%가 의존성 엣지를 전혀 선언하지 않고 8.8%는 컴포넌트 대부분을 고립시키며, '경로 없음=도달 불가'라는 소비자 추론이 입증 불완전 산출물 위의 불건전한 폐쇄세계 결론임을 실증했다 — 선언 그래프·락파일 어테스테이션이 소스 출처 보증이 아니라는 이 항목의 전제에 대한 대규모 독립 뒷받침. https://arxiv.org/abs/2607.22140

### 2026-10-26 blackteam — WAX 브리지 음수-경계(A168 역방향) + 증거-평면 섭취-측 3데이터포인트 + Alpenglow 후 상수 재도출 (Solana 체크리스트 205-206)

- **WAX Multi-Chain Bridge(10-22, ~$90.5K — WAX/Solana/Ethereum 스팬, 블랙 승계 확정)**: `eth.token::withdraw`가 차변 전 `max_fee ≥ 0` 미강제 — 공격자가 `max_fee = -quantity`로 차변을 0으로 만들면서도 전체 출금 로그·브리지 기록이 정상 생성 → **Solana·Ethereum 양측 해제**. 단일 부호 버그의 크로스체인 승법: 한 체인의 기록-발행 평면이 두 체인의 가치-검증 평면을 움직임. A168의 역방향(계상 기록 ≠ 차변 가치) — 기록-생성↔가치-이동 양방향 원자결합 불변식. 왜 감사가 놓치는가: 부호 검사는 브리지 컨트랙트 감사·원청 토큰 감사 어느 쪽 스코프에도 속하지 않는 경계 불변식.
- 205. ☐ **브리지/크로스체인 해제 경로는 기록(log/event) 생성을 가치 차변과 원자적으로 결합하고, 모든 수량+수수료 산술은 차변 선행 검증(부호·하한·오버플로) 후에만 기록을 발행한다.** `quantity + fee` 오버플로/음수 재해석 프로브를 부정 테스트에 포함 — "기록은 있는데 지불이 0" 상태를 재현하는 테스트가 없으면 A168-역방향 무방비.
- **Slice(10-21)·NEM(10-22)·WAX(10-22) 72시간 3인칭 수렴 — 증거-평면 탈결합 WATCH(섭취-측, 3/4 데이터포인트)**: 검증 계층이 상대방이 생산한 증거(반환값·이벤트·로그)를 소비하고 상태(실제 수령·정산)를 검증하지 않는 구조. Microstable 매핑: 키퍼 오라클 섭취는 Pyth 검증 레벨·계정 결속(`vault.pyth_price_feed` + `Pubkey::default()` 거부 oracle.rs L205)·is_stale(L297)·deviation_bps(L849) 게이트 존재 — 섭취-측 방어 있음; 잔여 = 단일 오라클(Pyth) 구조 의존(☐105 보조 오라클 미구현 캐리). Slice 패턴(호출자-선택 소스 원시 신뢰)은 온체인 계정 결속으로 NOT ACTIVE.
- 206. ☐ **Alpenglow(2026-10-21 메인넷 활성, 에포크 1064, ~150ms 확정성) 이후 슬롯-기반 상수를 재도출한다** — `ORACLE_STALENESS_MAX`(lib.rs L702)·`mint_staleness_limit`(L1005)·브레이커 `last_trigger_tick` 창(L1690)은 슬롯 시간 가정에 결합. 슬롯/초 파라미터가 바뀌면 시간 환산 임계값이 조용히 왜곡 — 코드 동결 해제 시 우선 재계산. 커밋먼트 혼재(confirmed 주·processed agent_record 읽기 main.rs L510/rebalance.rs:1055)도 finalized 승격 비용 하락국에서 재검토. **(2026-10-26 블랙 신설 — 운영환경 변화 관찰, 취약점 아님)**

### 2026-10-27 blackteam — Bloom 봇-평면 서드파티 RCE (체크리스트 207)

- **Bloom Trading (10-26, Solana, 9,408 SOL ≈ $947K, 49지갑·9사용자)**: 크로스체인 트레이딩 자동화 플랫폼이 제3의 모듈의 RCE로 봇 서명 평면을 장악당함 — 프라이빗 키 무협상(공식 성명), 전액 보상 약속, 일부 서비스 일시 중지. B122(수용형-키 봇 팬아웃) 패밀리의 신규 진입 경로: 종전 인스턴스(TradeWiz/LootBot)는 키 내보내기 기능·피싱이었고, Bloom은 **의존성 RCE가 서명 권한으로 직결** — 키가 아니라 서명 능력을 수용한 구조에서 코드 실행 = 키 없는 지갑 드레인. 솔라나 트레이딩 봇 생태계 표적화 3번째 대형 사고.
- 207. ☐ **자동화 서명자(키퍼·봇·오서라이저)의 제3의 모듈/의존성은 서명 키와 프로세스를 공유하는 순간, 공급망 코드 실행 곧 키 무협상 전체 서명 권한이 된다.** 점검: (1) 런타임 모듈/플러그인 로딩 금지(동적 로딩 표면 부재 실증) (2) 네트워크 대면 파싱 코드와 키 물질의 프로세스 격리(서명자 분리·HSM) (3) 의존성 최소화·고정·출처 검증(☐204 결합) (4) 위임 범위 상한(계정별 노출 한도). **Microstable 키퍼**: 런타임 모듈 로딩 0매치(libloading/dlopen/plugin 전부 0 — 런타임 클래스 구조적 부재)·Cargo.lock 고정 — 잔여 = 컴파일 시점 의존성 공급망 평면(quinn/rustls 등 네트워크 대면, ☐204와 결합), 프로세스 격리 부재는 동결 코드의 구조 관찰(신규 취약점 아님).

### 2026-10-27 redteam — A170 zstd 압축 계정데이터 오류-경로 미초기화 출력군(연구등급) + 패치 천장(208)

- **A170 요지**: 2026-10-16 zstd-rs 감사 배치(gyscos/zstd-rs PR #384 — 2026-10-26/27 advisory-db 발행, RUSTSEC-2026-0391~0406+ 23건·클로다 보조 감사). 오류-경로에서 C 라이브러리가 출력을 전량 기록된 것처럼 허위 보고하면 소비자가 오류 검사 *전*에 수신한 stale heap(버퍼 기본 32KiB)이 하류 싱크로 흐른다. 오류 전 부분 출력을 '사용'하는 소비자(라이브 라이터 싱크·부분 데이터 수용)에서만 노출로 실현된다. 변형군: `with_context` 재사용 시 버려진 스트림 잔여물 차기 스트림 유출(0391, 최대 128KiB) · `Seekable` 오프셋 past-end `Vec::set_len`(0396/0398) · 사전+원샷 혼용 UAF(0400) · experimental `StableInBuffer` UAF(0395) · `OutBuffer::around_pos`(0397) · try_clone double-free/heap-overflow.
- **키퍼 실측(Phase 4)**: Cargo.lock zstd 0.13.3 / zstd-safe 7.2.4 / zstd-sys 2.0.16+zstd.1.5.7 — solana-account-decoder·-client-types 2.3.13 경유(cargo tree -i 실측). 콜사이트: 부호화 `write::Encoder::new(Vec::new(),0)` 회차별 신규 생성(registry lib.rs:69), 복호화 `read::Decoder::new`+`read_to_end` 후 오류 시 `.ok()`→None — **부분 출력 폐기**(client-types lib.rs:46-51). `with_context`·Seekable·사전·experimental·try_clone·멀티스레드 ctx 전부 트리 내 미사용. **판정 NOT ACTIVE(콜사이트 fail-closed) / LATENT(버전 범위 내)** — 오류 시 누적 data가 폐기되므로 역직렬화 평면 도달 경로 현재 부재.
- 208. ☐ **압축 전송(base64+zstd) 계정데이터 복호화는 '오류 시 부분 출력 폐기'를 불변식으로 고정하고, 컨텍스트 재사용·Seekable·사전(dictionary)·experimental 파라미터·try_clone 도입 순간 A170 활성화로 본다.** 키퍼는 `cargo update -p zstd-safe` 상한이 7.3.0(dry-run 실측 — 패치선 8.2.0 미달). zstd ≥0.14.3 승격은 solana-account-decoder 상류 요구(0.13 라인) 천장 아래 불가하므로 '버전 위' 통제가 유일 방어: (1) base64+zstd 디코드 실패는 RPC 템퍼 신호로 이중 대조(D27/B50 결합) (2) 가능 시 base64 단독 인코딩 요청으로 zstd 평면 우회 검토 (3) solana-labs 상류 zstd bump 추적 — Hacken Q3 루트-2(공개 패치 미배치 28%)·ToB 10-27 백포트 디싱크 포스트의 Microstable 구체 인스턴스.
- 부수 어드바이저리(전부 NOT ACTIVE — lock grep 0매치): RUSTSEC-2026-0413 rustls-ffi 0.12.0~0.15.6(문서-구현 수명 계약 괴리: 호출자 `server_name` 버퍼를 복사 없이 보유 — 키퍼 rustls 0.21.12/0.23.36은 별개 패키지) · RUSTSEC-2026-0412 cargo-nextest(rerun 인자 주입 — dev-plane CI 위생, 키퍼 테스트 실행기 무관) · skiplist <1.3.0(비일관 비교자 단일 호출 내 UAF — 프로그램 정렬 컨테이너 grep 0, 패턴 관찰로만 기록).

### 2026-10-28 redteam — Anchor 리포지토리 소유권 이전 coral-xyz→otter-sec (공급망 와치, 209)

- **관측(전부 직접 실측)**: `api.github.com/repos/coral-xyz/anchor` → **301 Moved Permanently** → `otter-sec/anchor`(repo id 325891672 — 원본 리포의 안정 식별자, 포크가 아닌 이전). otter-sec 조직: 2022-02-05 생성·공개 리포 58개 = OtterSec(Solana 상주 감사업체) 실재 조직. 커밋 히스토리 연속 — 최신 3커밋 10-21 Jamie Hill-Daniel/Swaroop Maddu/Akash Thota(기존 Anchor 메인테이너), pushed_at 10-25T17:27Z. 원조직 coral-xyz 잔존(28 리포). crates.io `anchor-lang` repository 필드 이미 `otter-sec/anchor`로 정합, **max_version 2.0.0-rc.2(10-12 발행) — 유지보수 정체였던 Anchor가 신소유 체제에서 2.0 RC 라인 발행 중**. 정상 인수 강하게 추정하나 공식 발표 원문은 이번 회차 검색 레인에서 미확보 → 발표 확인 전 WATCH 등급.
- **이전이 여는 공격 경로(아직 실전 미발)**: (a) **리다이렉트 재등록** — `coral-xyz/anchor` git-URL 핀은 현재 리다이렉트 추종으로 정상 동작하나, coral-xyz 조직이 향후 해소·개명되면 이름이 재등록 가능해져 정통 경로 자체가 타포지셔닝 표면이 됨(avm `--git` 설치·CI 소스 빌드). (b) **이전 후 릴리스 무결성** — 향후 anchor-lang 릴리스·태그는 otter-sec 통제 리포+CI(이전 시 Actions 시크릿 동반)에서 생산되며, 스타·히스토리·리다이렉트가 축적한 신뢰를 그대로 상속 — 전환 직후 기간이 오염 릴리스의 은폐력이 최대인 창. (c) **도구·문서 split-brain** — avm 릴리스 채널·docs·anchor.so 경로가 구조직을 참조한 채 남으면 다운그레이드/믹스매치 벡터.
- **Microstable Phase 4 판정**: `solana/programs/microstable/Cargo.toml` → anchor-lang **0.31.1**, crates.io 레지스트리 소스·Cargo.lock 고정(앵커 트리 9항목) — 리포 이전은 레지스트리 체크섬 빌드에 무관 → **NOT ACTIVE(오늘의 빌드 무결성)**. **LATENT(버전 승격 시)** — 0.31→2.0.0-rc 승격은 (1) 메이저 재작성 표면 (2) 신뢰 사슬이 otter-sec CI로 이동 (3) rc 등급 — 승격 정책은 ☐204 클린룸 리뷰·레지스트리 합계 대조와 결합해서만. keeper(off-chain)는 anchor 미사용이라 무관.
- 209. ☐ **프레임워크 리포 소유권 이전 관측 시 3중 확인+변경관리 명시**: (1) 신소유 조직 실재성·커밋 히스토리 연속성·원조직 잔존을 실측으로 대조 (2) 레지스트리 고정 의존은 당일 빌드 무결성이 유지됨을 확인하되, 버전 승격 순간 신뢰 사슬이 신소유 CI로 이동함을 변경 관리에 명시(승격 전 크레이트 퍼블리셔·릴리스 diff 대조, ☐204 결합) (3) 구조직 git-URL 핀 전수 조사 + 공식 이전 발표 대조 — 발표 확인 전 WATCH 등급 유지, 원조직 해소·개명 관측 시 redirect-reclaim 경로로 즉시 승격 재평가.

### 2026-10-29 — ☐210 zkLink Nova형 transient bridge-root replay 방어 게이트

210. ☐ **브리지 proof/root 경로는 transient authorization state를 exactly-once로 소비하고, root·source chain·gateway·nonce를 같은 finalized context에 결속하라.** 공개 호출 가능한 relayer가 있더라도 `authorized relayer`라는 표식만으로 호출자를 신뢰하지 말고, (a) `finalizeMessageHash` 같은 임시 상태는 성공·실패·재진입 모든 경로에서 삭제, (b) hash/root/nonce는 한 번만 소비되도록 저장·소진, (c) 공격자 선택 root가 정당 gateway 신원을 상속하지 못하도록 source chain·source contract·message type·recipient·asset·amount와 함께 검증, (d) proof acceptance와 실제 release를 별도 상태 전이로 두고 finalized-source 및 inbound-value conservation을 재검증한다. zkLink Nova(2026-10-29)의 `SyncL2TxHashRelayer` + stale `finalizeMessageHash` + attacker-chosen `l2LogsRootHashes` 조합을 A32 강화로 흡수한 체크리스트다. **Microstable**: bridge/relayer/proof/root/release 경로 0매치로 **NOT ACTIVE**; 향후 Wormhole/IBC/브리지 추가 시 배포 게이트로 승격.

211. ☐ **PDA 시드의 프로그램 소유권(seeds::program)을 지정하는 모든 계약에서, init/init_if_needed와의 병용 거부는 속성 나열 순서와 무관하게 컴파일러가 강제해야 한다.** 점검: (1) seeds::program 사용 전수 조사 + 인접 속성 순서 무관성 실증(#5192 전 프레임워크 버전은 반대 순서가 통과) (2) IDL 파생 주소 ↔ 프로그램 실 파생 주소 바이트 단위 교차검증(CI) (3) 프레임워크 업그레이드 시 #5192 탑재 릴리스 확인(remediation↔coverage desync — 전 출시 라인 잔류). **Microstable**: seeds::program 0매치 NOT ACTIVE; 도입 시 즉시 게이트.

212. ☐ **계정 공간 파생(InitSpace·SPACE 상수)은 배열 길이 복합 표현식의 연산자 우선순위를 보증해야 한다.** 점검: (1) `#[account]` 배열 필드 복합 길이 표현식(`N ± c`형) 금지 또는 InitSpace 파생값 손계산 대조 lint (2) InitSpace derive 사용 시 생성 코드의 괄호·우선순위 대조(코드젠 산술 무신용 — `[u16; N+1]`이 `N + 1 * 2`로 산출된 #5212 전 사례) (3) 공간 상수와 실 직렬화 크기의 불일치가 라우드 실패인지 절산 수용 경로 부재 확인. **Microstable**: InitSpace 0매치·복합 길이 0매치 이중 근거 NOT ACTIVE.

### 2026-10-31 redteam — ☐209 이전 후 첫 안정 릴리스(v1.2.2) 실측 + RustSec 0414~0428 전량 트리 밖 (신규 공격 기법 0)

- **☐209 상태 갱신(전부 직접 실측)**: otter-sec/anchor 이전(10-28 최초 관측) 이후 **첫 안정 릴리스 v1.2.2** 발행 — GitHub 태그 2026-10-28T15:26Z·crates.io anchor-lang 1.2.2 2026-10-28T15:24Z(레지스트리 repository 필드 정합 승계, 최신 max 2.0.0-rc.2 10-12). 이전 창 커밋 6건(10-28~10-30): 릴리스 머지백 #5225·CI 3건(#5230/#5231/#5220)·문서 #5197·**#5224 declare_program! u256/i256→[u8;32] 코드젠 수정(10-29)**. #5224는 컴파일-타임 정합성 수정(해당 IDL 타입이 이전엔 컴파일 실패) — Borsh 와이어 포맷은 전후 동일(32 리틀엔디언 바이트)이므로 직렬화 드리프트 공격면 부재, 비보안. 릴리스 파이프라인이 신소유 체제에서 정상 작동함을 실증하나 **공식 이전 발표 원문은 여전히 미확보**(검색 레인 노이즈뿐) → WATCH 등급 유지, 정상성 추정 강화.
- **RustSec 신규 15건(0414~0428, 10-28~10-30 발행) 전량 Microstable 트리 밖**: pulldown-cmark 0414 · juniper 0415~0417/0419 · libz-sys 0418 · wasmtime군 0420~0424 · nix-nar 0425 · orion 0426/0428 · sn-releases 0427 — solana/Cargo.lock(keeper 포함 워크스페이스 단일 락) 전 크레이트 grep 0매치. zstd-safe 7.2.4·anchor-lang 0.31.1 lock 재실증(☐208 전제 불변).
- **신규 공격 기법 0(7일 창)**: SPL 0커밋 · arXiv cs.CR 10-30 신규 63편 블록체인 관련 0 · 감사보고서(7일 검색) 0 · CTF/MEV 레인 노이즈. Anchor #4884(실패-tx 이벤트 리스너)는 09-23 머지·☐186 흡수 완료 상태 — 중복 제외 확인.
- **Microstable Phase 4**: #5224 대입 — `declare_program!`·`u256`·`i256` microstable_core·keeper 전부 0매치(**NOT ACTIVE**) · keeper anchor-client 이벤트 구독 미사용(☐186 무관) · 신규 CRITICAL/HIGH/MEDIUM 0.

### 2026-11-03 blackteam — BTCPay 키퍼-플릿/키-평면 렌즈 + Premia A98 부보-라우팅 provenance 게이트 (신규 체크리스트 번호 없음 — 기존 게이트 재강조·신규 통합 예정문 2)

**Premia → Anchor 렌즈 (A98 부보-라우팅 provenance)**: 프로토콜 소유 가치(부보·국고·리저브)가 외부 계정으로 이동하는 모든 명령에서, 상대방 계정의 provenance는 채널 무결성과 별개의 **승인 검사(admission check)**여야 한다 — 호출자가 공급하는 market/pool/venue 계정은 canonical 배포 경로(PDA 시드·소유자 프로그램·파생 주소 핀) 검증 없이는 가치 유입 상대방이 될 수 없다. 「풀 존재 + 초기화됨 + 유동성 존재 ≠ canonical 시장」(Rhea 04-16·Premia 10-31 연속 실증). Microstable 현재: 해당 라우팅 다리 구조적 부재(lib.rs venue 키워드 0매치 — NOT ACTIVE). 향후 스왑/베뉴 통합 시 게이트: **가치 유입 상대방 = canonical 배포 경로 검증 통과 계정만** — 검사 목록에 owner-program·seeds·canonical-mint-pair 포함.

**BTCPay → 키퍼 인프라 렌즈 (META-76 자체호스트 변형)**: ① 자체호스트 키퍼 바이너리가 「자금이 사는 곳」 평면 — 의존성 패치 상태(Cargo.lock quinn-proto 0.11.13 = B83, rustls 듀얼스택 = ☐182)가 존속 META-76 인스턴스; 패치 정책은 코드 헤드가 아니라 **배포된 바이너리의 lockfile**을 기준으로 측정할 것. ② 키퍼 온-호스트 키(2-of-3 파일 키페어) = BTCPay 핫월렛 동형 — BTCPay 실증에서 유일하게 작동한 방어는 **오프-서버 키 분리**(하드웨어 지갑 무영향). 키퍼 키-평면 오프-서터화(HSM/서명-프록시/멀티-장치 쿼럼) 평가 항목화. ③ 변형-방법 재악용 교리: 최초 패치 후 탐지 시그니처는 인스턴스가 아니라 **클래스**(취약점의 전 악용 경로)에 대해 재유도할 것 — BTCPay는 8월 패치 이후에도 변형 경로가 3개월간 무탐지 체류(주소 선행 활동 실증).

### 2026-11-03 redteam — A171·A172 승격(☐211·☐212 신설) + ☐208 zstd 패치 천장 확정 + RustSec 0429~0435 전량 트리 밖

**패턴: seeds::program×init 검사 순서 비대칭 (anchor #5192, 11-02 머지 6c4cecb, A171)** — (a) `seeds::program`+`init`/`init_if_needed` 거부가 init 선행 시에만 실행, `add_init`은 `program_seed` 무검사 → 반대 속성 순서 컴파일 통과; (b) 프로그램은 자기 program_id로 PDA 파생, IDL은 seeds::program 광고 → 클라이언트가 다른 프로그램 소유 주소를 파생(온체인 seeds 검증은 정상 통과하는 비대칭); (c) 발견 원시자: Accounts 구조체 전수에서 `seeds::program` 인접 속성 순서 grep + IDL program 필드↔실 파생 주소 대조; (d) Microstable (2026-11-03, anchor-lang 0.31.1): `seeds::program` 0매치(init_if_needed :2296·:2421 전부 자기 프로그램 시드) — NOT ACTIVE. LATENT ☐211. 수정은 마스터 머지 — v1.2.2·2.0.0-rc.2 전 출시 라인 잔류(remediation↔coverage desync).

**패턴: InitSpace 복합 배열 길이 미괄호 (anchor #5212, 11-02 머지 a92e993, A172)** — (a) `[u16; N + 1]` → `N + 1 * 2` 우선순위 오류로 init 공간 과소산정(N=10: 58→18바이트 PR 실측 예); (b) lang-v2 #5069 선행수정 vs v1 라인 잔류 — 라인 간 remediation↔coverage desync; 절단 수용 설계(realloc·부분 소비)에서 조용한 데이터 손실 경로; (c) 발견 원시자: `#[account]` 배열 필드 전수에서 복합 길이 표현식 grep(`; [^]]*[+*]`) + InitSpace 파생값 손계산 대조; (d) Microstable: 이중 근거 — InitSpace derive 0매치(`space = ::SPACE` 상수 전용) + 복합 길이 배열 0매치 — NOT ACTIVE. LATENT ☐212.

**☐208 패치 천장 확정**: 11-02 advisory-db 갱신 — 0391 zstd 0.13.4 · 0395~0406 zstd-safe 7.4.0 패치 명시. Microstable zstd 0.13.3/zstd-safe 7.2.4 양측 미달 → 업그레이드 목표 **zstd ≥0.13.4 · zstd-safe ≥7.4.0** 확정(A170 콜사이트 판정 불변). RustSec 신규 0429~0435(zip·rio-vt·evtx·codeq·pulldown-cmark·ant-releases·thrift) solana/Cargo.lock 전수 0매치. 레인: SPL v12.0.0 퍼블리시 체어(보안 델타 0)·Ethernaut 마스터 0커밋·DVD canonical=theredguild(2025-03-21 동결)·OtterSec/Certora/Jito 조용·arXiv 100편 신공격 0.

### 2026-11-04 blackteam — MEV 봇 자체-키 스윕(King) + 검증인 운영 키·voting-account 고갈(5곡)

**패턴: 자율 트레이딩 봇 단일 핫키 평면 (King, 2026-11-02, $856K)** — (a) 봇 자체 서명 키가 5건의 단순 전송으로 146초 전량 소진 — 컨트랙트 버그·토큰 승인·위임 트릭 전부 부재, 실패 평면은 순수 키 보관; (b) 봇이 드레인 24초 전 정지(마지막 프로그램 호출→첫 도난 전송) — **운용 정지가 드레인의 선행 신호**: 자율 에이전트의 갑작스런 침묵은 침해 지표로 와치독 트리거여야 한다; (c) 사후 통제만 작동: Mayan(232,875 USDC)·Relay(500 SOL) 브리지 동결로 1/3 회수 차단 — **결제 계층이 서킷브레이커**; (d) Microstable 대조: keeper 2-of-3 파일 키페어(main.rs:203-205 `load_keypairs`+`pin_keypair_integrity`, utils.rs:320-326 공개키 중복 제거)·인벤토리는 PDA 볼트 — 단일 핫키 자율 지갑 부재 → NOT ACTIVE. 잔여 권고: keeper 자기-생존(마지막 성공 tx 경과시간) 와치독 부재 — King 신호의 대응 공백(경화 노트).

**패턴: 검증인 운영 키 상관 침해 + voting-account 고갈 참여-DoS (2026-10-26/27, $135K)** — (a) 상이 조직(Solflare·Blockdaemon·Astraeus 등) 운영 키 동시 침해 = **공통 운영 도구/인프라 평면** 암시(경로 미공개) — 「다섯 조직이 우연히 동시에」가 아니면 공유 평면이 존재한다는 역증; (b) **voting account 잔액 드레인 → 투표 수수료 고갈 → 4개 검증인 동시 투표 정지**: rent-exempt 운영 계좌조차 참여 자격의 선결제 조건 — A11 rent-drain이 자산 절도가 아니라 **네트워크 참여 질식 무기**로 쓰인 첫 실측; (c) 위임 고객 스테이크 무접근 = 운영/위임 권한 분리의 성공 대조(SwissBorg/Kiln cross-customer 폭발의 정반대); (d) Microstable 대조: 투표 계좌·검증인 운영 평면 부재(구조적), keeper 수수료 지갑 잔액 자체 점검 0매치(get_balance/lamport grep 11-04) — **keeper fee-payer 고갈 시 라이브니스 정지(B20)** 가능하나 특권 평면과 분리 — 경화 권고: monitor.rs 와치독에 (i) fee-payer SOL 최소액 경보 (ii) 마지막 성공 tx 경과시간 경보 추가.
Sources: https://www.bitquery.io/investigations/solflare-validator-hack · https://bitquery.io/investigations/king-arbitrage-bot-hack

### 2026-11-04 redteam — A173 TS 클라이언트 제네릭 레이아웃 분기 + A174 verifiable-deploy 레인 사멸 (Anchor 3중 패치 릴리스 무보안 확인)

- **Anchor v0.30.4/v0.31.3/v0.32.3(2026-11-03 동시 컷)** — 태그 compare 실측 전량 CI·SBPF v3 빌드플래그 백포트·TS v1 tx 파서. **0.31.x 레인 보안 내용 0 → Microstable 0.31.1 핀 무영향·무업그레이드 압박.** #5158/#5223은 main 머지로 패치 릴리스 미포함(다음 1.x까지 잔류).
- **A173(#5158, 11-03 14:13Z 머지)**: 중첩 제네릭 IDL에서 TS BorshCoder `resolveGenericArgs` 치환 불완전 — 인자 시프트·내부 평탄화·배열길이 NaN. **정당한 IDL + 공식 클라이언트가 오해석 레이아웃 생산**(A159 자기증명의 역방향). 온체인 아님·클라이언트 코덱 축 — 제네릭 계정 없는 프로그램은 비발화. Microstable NOT ACTIVE(programs 제네릭 0·IDL 무제네릭 실측). ☐213: 제네릭 계정 도입 시 TS 클라이언트 #5158 포함 릴리스 상향 후 도입.
- **A174(#5223, 11-03 14:03Z 머지)**: #4099가 `anchor deploy`→`anchor program deploy` 이관하며 `--verifiable` 미이관 — 하드코딩 `false`로 **항상 native 빌드만 배포**, target/verifiable 산출물 소비 경로 부재. 감사 규칙: **보안 플래그마다 산출물을 소비하는 하류 단계를 지목하라 — 없으면 플래그는 장식.** Microstable NOT ACTIVE(동결·anchor-deploy 무사용) — 첫 mainnet 배포 게이트 ☐214에서 온체인 배포 바이너리 해시 대조로 아티팩트 정합 증명(☐192 신원 대조와 한 쌍).
- 매트릭스 red 250→252/225 · A6 CRITICAL day 88 승계(HEAD 23c0163·keeper 무변경) · RustSec 0436 calamine 트리 밖(블랙 11-04 선행 흡수).

### 2026-11-05 redteam — A175 zkVM 컴파일러 오컴파일 유도형 wrong-program proof (솔라나 체크리스트 215)

- **외부 신호**: arXiv `2611.04701`(11-03 제출)은 SP1/Jolt에서 rustc·LLVM 오컴파일이 guest의 잘못된 출력과 유효 proof를 만들 수 있음을 실증했다. 공격자 기여 코드가 정상 최적화처럼 보이는 트리거를 숨길 수 있어, guest 소스·zkVM·검증키를 각각 검토해도 compiler 경계가 빠진다.
- **솔라나 공격면**: 향후 zk 오라클, 증명형 담보 적정성, proof-backed keeper 계산이 Solana 프로그램의 mint/redeem/settlement 입력이 되면, 공격자는 guest PR 또는 toolchain 변형으로 잘못된 가격·담보·정산 결과를 증명할 수 있다. 이는 A118 파서 위조·A50 transcript 미바인딩·D46 Wasm backend 탈출과 다른 **컴파일된 guest 의미와 소스 의미의 분기**다.
- **Microstable**: `programs/microstable/src/lib.rs`와 `keeper/src/` 전수 검색에서 `sp1`·`jolt`·`risc0`·`zkvm`·RISC-V guest/prover/verifier가 0매치이고, `Proof::WormholeMerkle`는 Pyth accumulator/Merkle 경로다. **NOT ACTIVE / LATENT**.
- 215. ☐ **증명형 Solana 경로는 guest 소스만 검토하지 말고 compiler+LLVM+target/backend를 증명 신뢰 경계에 포함한다.** `cargo build --locked`와 재현 빌드·guest 바이너리 해시·`rustc --version --verbose`·LLVM commit을 고정하고, 알려진 rustc/LLVM miscompilation corpus를 SP1/Jolt target별 differential compile로 회귀시킨다. 검증 직전 공개 출력은 독립 실행기 또는 온체인 보수 재계산과 교차검증하며, proof가 유효하다는 사실을 source-level 의미 보증으로 승격하지 않는다.
- **Source**: https://arxiv.org/abs/2611.04701

### 2026-11-08 redteam — A176 다중 소스 quote 집계 규칙 캡처 (솔라나 체크리스트 216)

- **외부 신호**: Flashbots Collective 11-03 연구 노트(BlazePhoenix 사전출시 집계기 설계) — quote는 무료 위조 가능하고 「다수 신뢰」는 표가 무료한 투표. count-median은 더스트 Sybil에, balanceOf 앵커는 회수가능한 plain-transfer 기부에 캡처되고, 죽은 풀 합의가 유일한 깊은 풀을 배제한다. depth 가중 중앙값(breakdown point = 실 유동성 절반)만 생존, same-block JIT depth 스푸핑은 미해결. 관측 갭 회복 스윕(11-05 런 미프로브·11-07 런 빈 응답).
- **솔라나 공격면**: 폴백/manual 오라클 레인이나 키퍼 가격 sanity가 「N개 소스 근접」 증거를 수용하면 — 그 N이 무비용으로 창발 가능(count Sybil)하거나 소스별 가중치가 balanceOf·TVL 같은 회수가능 신호면 집계 규칙 자체가 캡처된다. Pyth/Wormhole 정준 경로는 서명·accumulator 검증이 자본 비용을 부과하므로 이 축과 무관하다. Switchboard 08-29(A3 계열)과 축이 다르다: 저쪽은 발행자 면 키 승인 위조, A176은 소비자 입장 집계 규칙 캡처.
- **Microstable**: quote/median/pool_price 프로그램 0매치 · keeper 「pool」은 에이전트 선택·RPC URL · MANUAL_ORACLE_MODE는 단일 작성자 권한 레인(쿨다운·에포크 상한). **NOT ACTIVE / LATENT**.
- 216. ☐ 다중 소스 quote/가격 집계 도입 시 (a) 가중치는 평가 시점에 잠긴 depth 또는 실제 거래 크기 시뮬레이션 출력이어야 하고 count·balanceOf 가중 금지 (b) breakdown point(중앙값 이동에 필요한 실 유동성 비용)를 문서화 (c) same-block JIT 유동성 가중치 인플레이션 대응(직전 슬롯 depth 고정 등) (d) 광고된 집계 알고리즘과 구현의 정합 테스트.
- **Source**: https://collective.flashbots.net/t/which-pools-quote-to-believe-when-quotes-are-free-to-forge-three-rules-three-attacks-one-depth-weighted-median/6122

---

## On-Chain Compressed-Artifact Decompression Bomb (A177, Anchor #5226/#5261, 2026-11-10 master 병합)

### Mechanism
Legacy `IdlAccount` = [8B discriminator][32B authority][4B data_len][zlib-compressed IDL]. Anchor TS `decodeIdlAccount`/`Program.fetchIdl` and CLI `anchor legacy-idl fetch` inflated the payload without a decompressed-size cap — a few-KB compressed payload (writable by anyone controlling a program's IDL authority) expands to GB-scale allocations and OOM-kills/latency-jams explorers, indexers, and test harnesses that auto-fetch untrusted programs' IDLs. Fix caps decompression at 16 MiB (`DEFAULT_MAX_IDL_DATA_SIZE` = CLI `MAX_IDL_BUFFER_BYTES`), rejects non-UTF-8, and errors (instead of panicking) when declared `data_len` exceeds actual account data.

```text
// VULNERABLE (off-chain consumer, pre-fix): unbounded inflate of on-chain artifact
const idl = decodeIdlAccount(account.data);   // pako inflate, no decompressed-size cap
const idl = await program.fetchIdl();         // same path

// SAFE (#5226/#5261 semantics)
// - cap decompressed size at 16 MiB while inflating (throw past it)
// - reject non-UTF-8 decoded IDL
// - declared length > account data => error, never panic
// - never auto-fetch IDLs for untrusted programs
```

**Solana review checklist**:
1. 온체인 압축 아티팩트(IDL·zstd 계정압축·압축 메타데이터·압축 증명)를 소비하는 오프체인 코드 전수에 감압 후 크기 상한(16 MiB 정합)이 있는지 본다.
2. 신뢰하지 않는 프로그램의 IDL 자동 fetch 경로(탐색기·인덱서·테스트 하네스·범용 연결 도구)를 폐쇄하거나 샌드박스한다.
3. 감압 실패·인코딩 위반·선언 길이>실제 데이터가 panic이 아닌 에러로 처리되는지 확인한다.
4. 상한 정책이 구현 조각(TS/CLI/커스텀 파서)마다 일관 적용됐는지 대조한다 — 한 구현의 상한이 형제 구현을 보증하지 않는다(수정 전 CLI fetcher에는 상한이 있었으나 TS/legacy에는 없었다).

**Microstable risk**: keeper NOT ACTIVE(관련 API·감압 호출 0매치, anchor 0.31.1). TS면 LATENT — @coral-xyz/anchor 0.31.1(취약·패치 미출시) 설치됐으나 자체 소스 fetchIdl/decodeIdlAccount 호출부 0건(node_modules 내부 구현만 해당). 활성 조건: 제3자 프로그램 IDL 수집 도구 추가, 또는 패치 출시 전 잔류 상태의 신규 소비 코드.

**Sources**:
- https://github.com/otter-sec/anchor/commit/4abbcbf
- https://github.com/otter-sec/anchor/commit/d0ea75c

## Solana-Specific Defense Checklist Update
217. ☐ 온체인 압축 아티팩트를 소비하는 모든 오프체인 경로에 감압 크기 상한(16 MiB 정합)·인코딩 검증·길이 불일치 에러화 적용; 신뢰하지 않는 프로그램의 IDL fetch 금지

### A45 강화 — 보안도구 위장 네이밍 악성 크레이트 파형 (RustSec 0464~0472, 2026-11-10)
신규 악성 크레이트 9종(webhook_commands·electrumd·build_dep·top_level_crate·shinchina·env-test-guard·gabby-types-sec·sec-gemini·shinchina-test) 중 보안/빌드 도구 사칭 이름(`sec-gemini`·`gabby-types-sec`·`env-test-guard`·`build_dep`) 등장 — 「보안 크레이트니까」라는 리뷰 심리와 cargo-deny 예외를 노린다. 캠페인 급 차단(☐25)에 위 계열 이름의 신규 크레이트 강경 처리 조항 추가 권고. 마이크로스테이블 양 록 9종 전수 0매치(2026-11-11 실측).

## IDL Version-Conversion Semantic Inversion (A178, Anchor #5257/#5255/#5256, 2026-11-11 master 병합·미출시)

### Mechanism
Legacy→current IDL conversion in **released** anchor-idl/CLI silently corrupted trust metadata in two ways (fix merged to master 48a1575, 2026-11-11T14:30:37Z — unreleased, so every released version still misconverts):
1. **Const-seed JSON-quotes (#5255)**: a legacy string const seed (`"vault"`) was converted to the bytes of its *JSON form* (quotes included) instead of the raw string bytes — every PDA derivation, codegen, or address display from the converted IDL computes an address the on-chain program does not actually use. Regression test `legacy_string_const_seed_has_no_quotes` asserts `b"vault"`.
2. **Relation declarer↔named inversion (#5256)**: legacy IDLs record `has_one` relations on the *declaring* account (`vault` lists `authority`); the current spec records them on the *named* account (`authority` lists `vault`). The converter copied entries in place, attaching constraint edges to the wrong account — IDL-driven verification tooling validates the wrong graph and issues false assurance that can mask real has_one violations. Round-trip conversion fixed symmetrically (`invert_relations`/`invert_relations_legacy`).

```text
// VULNERABLE (released anchor-idl, pre-#5257): trust the converted IDL blindly
let current = convert_idl(legacy_bytes)?;   // const seeds carry JSON quotes
let pda     = derive_pda(&current);         // silently wrong address
verify_relations(&current);                 // edges on wrong account → false pass

// SAFE (#5257 semantics)
// - legacy string const seed => raw string bytes, never its JSON encoding
// - relations: declarer -> named account on convert (and back on round-trip)
// - pin the converter version as part of artifact integrity
// - before trusting a converted IDL: round-trip check + spot-check seed bytes
//   and relation direction against the on-chain program source
```

**Solana review checklist**:
1. 변환 IDL에서 PDA를 파생·표시하는 도구는 const seed 바이트를 원문과 직접 대조한다(따옴표·이스케이프 부착 = 변환 버그 징후).
2. 관계(has_one) 기반 자동 검증 도구는 에지 방향(선언 계정 vs 지목 계정)을 프로그램 소스와 대조한다.
3. 스키마 버전 변환 산출물은 원본→변환→재변환 round-trip 정합을 샘플 검증하기 전까지 신뢰하지 않는다 — well-formed는 의미 정합이 아니다.
4. 변환기 버전을 아티팩트 무결성의 일부로 핀한다.

**Microstable risk**: NOT ACTIVE — anchor-idl 크레이트 양 록 0매치, convert_idl/IdlSeed/legacy-idl keeper·프로그램 소스 0매치(HEAD 23c0163 동결·창 내 수정 0). LATENT: IDL 변환 도구·제3자 IDL 소비 도입 시 발화. A177(감압 폭탄)과 연쇄 가능 — 압축 아티팩트 전달 → 변환 의미 오염.

**Sources**:
- https://github.com/otter-sec/anchor/commit/48a1575

## Solana-Specific Defense Checklist Update
218. ☐ 스키마 버전 변환(IDL legacy→current 등) 산출물을 신뢰하기 전 (a) round-trip 정합 (b) const seed 원시 바이트·관계 방향의 독립 대조를 수행하고, 변환기 버전을 아티팩트 무결성의 일부로 핀한다

### A45 승계 — lwd-uri-util 악성 크레이트 (RustSec 0483, 2026-11-10T21:46Z)
창 내 신규 악성 크레이트 1종(lwd-uri-util — 일반 utility 네이밍, 보안도구 위장 아님) — 0464~0472 캠페인 연속성 관찰. 양 록 0매치(2026-11-12 실측).

## Durable Nonce Retirement — SIMD-0723 (B77 강화, Anza 제안 2026-11-05 · CoinDesk 2026-11-09)

### Mechanism (블랙 관점 — 퇴출 응답의 공격면)
Solana SIMD-0723(Gabe Rodriguez/Anza): 활성화 후 모든 tx 최근-블록해시 필수, mainnet-beta 2027-05-05 이전 비활성화 불가(≥6개월 이전 창), Anza+Jump(Firedancer) 각 ≥1 엔지니어 서명 필요. Drift $270M(04-2026, 사전서명 tx 9일 잔존 후 실행 — B77)에 대한 프로토콜-층 응답. 대체 평면 = 온체인 서명자 프로그램(Anza Programmatic Signer·Blueshift Vector).

1. **「실패 실행 ≠ 폐기」 승인-수명**: SIMD 본문 자체 경고 「a failed execution can leave an authorization usable, so a failed submission is not a revocation」 — 대체 서명자 프로그램에서 실패한 제출이 승인을 죽이지 않는다. 운영자의 실패 관찰 = 폐기 관찰이 아니다.
2. **퇴출-이전 창**: 에어갭 서명 커스터디언·거래소가 2027-05-05까지 서명 플로우 전면 재구축 강제 — 마감 압박 하 플릿 단위 신규 미감사 코드. 2022 양-경로(블록해시·nonce) 이중 처리로 메인넷 4.5h 정지 전례 = 해당 평면은 이미 정지급 클래스.
3. **B77 관측 코롤러리 일몰**: 「미실행 특권 승인 N시간 초과」 모니터의 관측 원천(온체인 nonce 상태)이 퇴출과 함께 소멸 — 대체 프로그램의 승인 원장이 새 관측 평면(없으면 무관측).
4. **수수료-집중 앵커(D계열)**: durable-nonce tx 트래픽 ~3% / priority fee 30% / 555 계정 = 97.5%(Max Resnick).

**Microstable risk**: NOT ACTIVE(구조적) — keeper·프로그램 `durable|advance_nonce|DurableNonce` 0매치(2026-11-13 실측), 블록해시 = `get_latest_blockhash()` 최근-블록해시 경로(agent_loop.rs:468, 에이전트 선택 시드 파생 전용). LATENT: 에어갭/오프라인 서명·지연-제출 재시간 도입 시 2027-05-05 마이그레이션·☐219 적용.

**Sources**:
- https://www.coindesk.com/tech/2026/11/09/solana-moves-to-scrap-the-transaction-feature-used-in-the-usd270-million-drift-hack

## Solana-Specific Defense Checklist Update
219. ☐ 온체인 서명자 프로그램(Programmatic Signer/Vector류) 도입 시 (i) 폐기-만료-실패 3상태의 승인 수명 명시 (ii) 미사용 특권 승인 N-시간 초과 모니터의 프로그램-원장 기반 재구축 (iii) 실패한 제출의 잔존 승인 명시적 폐기 절차를 컷오버 전에 확정한다 (SIMD-0723, B77)


## Legacy IDL Fetch Provenance Confusion (A179, Anchor #5269, 2026-11-12T15:34Z master 병합·미출시)

### Mechanism
`anchor fetch --tx`/`idl_fetch_historical`가 시그니처 페이지네이션으로 수집한 tx의 **모든 인스트럭션**에서 IDL write 식별자(0x40f4bc78a7e9690a + WRITE variant)만 대조해 청크를 재구성 — 방출 프로그램(`program_id_index`)과 목적지 IdlAccount(`accounts[0]`) 미검증. 공격자는 IDL 계정을 터치하는 tx에 **다른 프로그램 호출 기생 인스트럭션**(식별자 선두 데이터)을 실어, 재구성 산출물에 악성 레이아웃·시드·식별자를 대상 프로그램 귀속 — 하류 클라이언트·하네스·탐색기의 잘못된 PDA 파생·악성 계정 디코딩 유도. 패치 c414468f는 `expected_program_id` + `expected_idl_address`(= create_with_seed(PDA(\[\], pid), "anchor:idl", pid)) 양 결속 추가(Parsed/Raw 전 경로, 회귀 테스트 2건). **패치 미출시**(v0.32.3/v0.31.3/v0.30.4 = 11-03) → 잠복창.

IDL 레인 제3 결함: A177(감압 폭탄 — 자원 소진)·A178(버전 변환 의미 반전)·A159(주소 세탁)와 축 상이 — **재구성 파이프라인의 출처 치환: tx-소속 ≠ emitter provenance**. 일반화: tx 이력·이벤트 로그 기반 아티팩트 재구성 클래스 전체(탐색기·인덱서 백필·포렌식 도구·proof-of-publication 검증기) — 데이터 식별자만으로 인스트럭션을 걸러내는 모든 소비자. 잔여 프로브(미실증): 청크 조립 순서가 시그니처 역순 페이지네이션 의존 — 재구성 산출물 provenance(원본 서명·슬롯) 부재 축.

**Microstable risk**: NOT ACTIVE(구조적) — `extract_chunks|idl_fetch|fetch_idl|IdlFetcher|legacy-idl|--tx` keeper·프로그램 0매치(2026-11-13 실측) · anchor-idl/anchor-cli 양 록 0매치. LATENT: anchor CLI 역사적 fetch·제3자 IDL 수집 도구 도입 시 — A177(TS LATENT)·A178와 동일 발화 조건군, IDL 도구 도입 시 3벡터 동시 평가.

**Sources**:
- https://github.com/coral-xyz/anchor/commit/c414468f (diff 직독 — 회귀 테스트 rejects_write_data_with_wrong_program_or_account 포함)
- https://api.github.com/repos/coral-xyz/anchor/releases (11-03 최종 확인)

## Solana-Specific Defense Checklist Update
220. ☐ tx 이력·이벤트 로그 기반 아티팩트 재구성(IDL/ABI 복원 등) 도구 도입 시 인스트럭션 필터가 데이터 식별자만이 아니라 (emitter program_id, destination account, data) 3중 결속을 검증하고, 재구성 산출물에 원본 서명·슬롯 provenance를 첨부한다 (A179, Anchor #5269)


## Quinn Advisory Wave — B83 패치 플로어 상향 (RUSTSEC-2026-0523/0524 + quinn-udp 0538, advisory-db 등재 2026-11-13T12:24Z·어드바이저리 날짜 09-30)

### Mechanism (블랙 관점)
quinn-proto **0523**: 핸드셰이크 후 peer가 작은 MAX_STREAM_DATA 프레임 1개로 초대형 stream index 지정 → `accept`가 해당 인덱스까지 전 스트림 반환 → `accept_bi` 루프가 2^40+ 스트림 핸들에 노출 → 런타임별 OOM·신규 연결 정지·peer 이탈 후 영구 busy(peer-개시 양방향 스트림 수용단만). **0524**: 공격자가 클라이언트의 첫 Initial만으로 매칭 Retry 패킷 구성 — 접촉 서버 자신 또는 Initial를 관측하는 제3자가 정규 서버보다 선응답해 장문 Retry token으로 panic/메모리 소진(아웃바운드 연결을 만드는 모든 애플리케이션 = 모든 quinn 클라이언트). quinn-udp **0538**: 수신 버퍼보다 큰 데이터그램 수신 시 **QUIC 패킷 인증 이전**에 소켓 구동 태스크 busy-lock(원격 사전인증 CPU DoS) — Linux/Android/FreeBSD/Windows만 타 수신 경로 예외, **macOS는 영향 범위**(Solana 개발·키퍼 호스트 다수가 macOS).

B83(0185 fragment-hole)과의 관계: 전부 **정상-형식 입력으로 프로세스 생존 상태에서 자원/수행성을 소모**시키는 같은 축(valid-shape resource exhaustion) — Solana 전송측(quinn) 잠복 패밀리. Microstable solana/Cargo.lock: **quinn-proto 0.11.13**(0185 <0.11.15 + 0523/0524 <0.11.19 = 3중 취약)·**quinn-udp 0.5.14**(<0.5.16).

**Microstable risk**: NOT ACTIVE(구조적 — 실행 경로) / **LOCK-HIGH(의존성 핀)**. 도달성 LATENT: keeper 소스 = HTTP JSON-RPC `RpcClient`만·QUIC 엔드포인트 구성 0(2026-07-15 검토 승계·2026-11-14 재확인). TpuClient·QUIC/WebSocket 전송 도입 시 즉시 0524(아웃바운드 클라이언트 전제)·0538(macOS 키퍼) 발화 평면 진입.

**Sources**:
- https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/quinn-proto/RUSTSEC-2026-0523.md
- https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/quinn-proto/RUSTSEC-2026-0524.md
- https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/quinn-udp/RUSTSEC-2026-0538.md
- https://github.com/rustsec/advisory-db/commit/4ef2df8

## Solana-Specific Defense Checklist Update
223. ☐ quinn 의존성 승급/CI 게이트 기준을 quinn-proto ≥ 0.11.19·quinn-udp ≥ 0.5.16으로 상향하고(RUSTSEC-2026-0185+0523+0524·0538 동시 해소 — 0538은 macOS 수신 경로 포함), 승급 또는 QUIC/WebSocket 전송(TpuClient 등) 도입 시 keeper의 QUIC 엔드포인트 미구성 가정을 재실증한다 (B83)


## Cetus checked_shlw / Typus update_v2 — B90·A33 패밀리 강화 (퍼플 큐 판정 2026-11-15)

### Mechanism (블랙 관점)
**Cetus (2025-05-22, ~$223M, Sui)**: 플랫폼 표준라이브러리 `checked_shlw` u256 매크로가 워드 경계(시프트 192)에서 오버플로 미판정 — (2^64-1)<<192가 2^256 wrap→0 통과, 유동성 산술 붕괴. B90(ruint checked_shl/checked_shr 계약 위반)과 동일 축: **가드 자체가 버그 — 가드의 존재가 가드의 정확성 검증을 대체**(언어-보장 후광의 블랙-레지스터 축). 서브패싯: VM 번들 stdlib 결함 = SBOM·의존성 스캔·어드바이저리 채널 전부 불가시(공급망 스캔 사각 — ruint는 RustSec로 잡혔지만 checked_shlw는 Certora 재분석까지 무관측)·1차 패치 `>` 경계 반례(n=2^192) 생존 → 동일일 2차 `>=` 종결(☐224 생산 실증).
**Typus (2025-10-15, $3.44M, Sui)**: 오라클 모듈 `update_v2` 무인가 배포 — 모듈이 감사 스코프에 애초에 미포함. A33(선언된 제외)·B45(시간 감쇠 배포 델타)에 이은 제3형태 **미포함(undeclared omission)** — 스코프 문서의 침묵이 공격 로드맵(META-82: 스코프 밖 경로 67.6%·손실가중 94.4%).

### Microstable risk
- Cetus/B90: **NOT ACTIVE(구조적)** — ruint 양 록 0매치·값-경로 시프트 0매치(`exponent >>= 1` :3557 = fixed_point_pow_ppm 지수-제곱 루프 제어)·값 산술 mul_div_floor/checked_(49회)·wrapping_ 0. LATENT: 신규 산술 크레이트(ruint·bigint류)·플랫폼 프리미티브 래핑 도입 시 ☐226 게이트 통과 전까지.
- Typus/A33: **방어됨** — 오라클/키퍼 특권 레인 전수 실측: update_oracle(2-of-3 쿼럼 HI-04 + 가격밴드 + `observed_slot <= slot` :700 + 수동모드 만료)·set_pyth_feed·update_oracle_pyth(PTV2-001/RTV3-A34 쿼럼)·rotate_keeper_set(PTV2-015/022 쿼럼+타임락)·enable_manual_oracle_mode(쿼럼)·devnet_force_reinit(authority signer) — **무인가 특권 함수 0**. LATENT: 신규 모듈(신 담보·오라클 소스·키퍼 기능) 배포 시 스코프 매핑 갱신 없으면 발화(☐227).

**Sources**:
- https://www.certora.com/blog/sui-move-security-language-guarantees-misses (메커니즘 — 퍼플 11-14 직독 승계)
- https://www.certora.com/blog/auditing-smart-contracts-sui (Typus 스코프 갭 — 퍼플 11-14 직독 승계)
- 퍼플 11-14 배치(misskim-skills attack-matrix.md) — 큐 요청 원문

## Solana-Specific Defense Checklist Update
226. ☐ 제3자/플랫폼 산술 프리미티브(외부 산술 크레이트·VM/표준라이브러리 checked·saturating 함수·래핑)를 신규 도입할 때는 워드폭 경계값(시프트량≥비트폭·2^n·2^n±1·타입 최대값±1) 동작의 독립 검증을 통과한 뒤 신뢰한다 — 가드의 존재가 가드의 정확성 검증을 대체하지 않는다 (B90 ← Cetus checked_shlw·ruint)
227. ☐ 배포 아티팩트 전수(프로그램·키퍼·대시보드·운영 스크립트) × 최신 감사 스코프의 매핑 표를 유지하고, 스코프에 포함되지 않은 모듈의 특권 함수를 0으로 유지한다 — 미포함(undeclared omission)은 선언된 제외·시간 감쇠 배포 델타와 동급의 스코프 갭으로 취급한다 (A33/B45 ← Typus update_v2)


## Kava Lend 휴면-시장 지수 인플레이션 / Pool Party 기록-평면 — A68·스코프-델타 패밀리 강화 (창 내 신규 + 퍼플 큐 판정 2026-11-16)

### Mechanism (블랙 관점)
**Kava Lend (2026-11-14~15, ~$3.76M·55.2M KAVA)**: 휴면 BUSD 시장의 **supply interest index ~243,000배 인플레이션** → 가짜 담보로 55.2M KAVA 차입·BNB Chain 매도(Relay $612K 차단·풀 0.19 KAVA 잔존·KAVA -39~47%). A68(dTRINITY 내부 지수 인플레이션→유령 담보→과차입)의 제3 인스턴스·**패밀리 최대 배율**(Edel 78x → 243,000x). 서브패싯: **휴면 시장 = 최저 비용 인플레이션 기질** — 유동성·감시가 소멸해도 회계 인덱스는 생존(도르머시 축의 회계-상태 쌍둥이), 반대 유동성 부재로 인플레이션 저항 0.
**Pool Party (2026-11-13, ~$215K·15풀)**: 스냅샷 컨트랙트가 기록한 **공격자 자신의 위치 수정** → 10 USDC 예치 → 전 풀 인출. 스코프-델타 **제4형태 — 불변식-스코프 밖 기록-평면**: 불변식·감사가 신뢰 입력으로 소비하는 상태 평면의 쓰기 권한 집합에 사용자 경로 포함(선언된 제외 A33·시간 감쇠 B45·미포함 Typus에 이은 속성-축 갭). 쓰기-경로 인가 결함 형태 미공개 → WATCH(RCA 시 재판정)·퍼플 ☐228 승계.

### Microstable risk
- Kava/A68: **NOT ACTIVE(구조적)** — `exchange_rate|liquidity_index|accrue` lib.rs 0매치·이자 지수·차입 시장 부재(고정 4담보 PDA CDP). LATENT: 렌딩/이자 회계·시장 폐지→휴면 전환 도입 시 ☐229 게이트 선행.
- Pool Party: **NOT ACTIVE(구조적)** — lib.rs `snapshot` 0매치·포지션 = 프로그램 소유 PDA·keeper `ProtocolSnapshot` = 온체인 판독의 읽기 전용 유도(oracle.rs:457 `fetch_oracle_snapshot` — ProtocolState+4 CollateralVault RPC 판독)+`validate()` NaN peg/CR 거부(방어 존재). LATENT: 마이그레이션·에어드랍·게이백·오프체인 미러 기록 구조 도입 시 ☐228 게이트.
- Swarm/A82: **NOT ACTIVE(구조적)** — npm·자동업데이트·키스토어 평면 부재(keeper grep 0매치·배포 = 동결 git 트리). BTC 채굴/B15: **NOT ACTIVE(구조적)** — 채굴·플릿 관리 평면 부재.

**Sources**:
- https://bitquery.io/investigations/kava-hack · https://thedefiant.io/news/hacks/kava-lend-exploit-drains-millions-as-kava-falls-47 · The Block/ChainCatcher(zai oneWeek)
- https://x.com/PoolParty_xyz/status/2121307902430359906 (퍼플 11-15 직독 승계)
- https://x.com/BitcoinNewsCom/status/2121926629941284955 · https://cryptobriefing.com/64000-bitcoin-miners-hijacked-ocean-pool
- 퍼플 11-15 배치(misskim-skills attack-matrix.md) — 큐 요청 원문

## Solana-Specific Defense Checklist Update
229. ☐ 담보·시장 구조를 변경하는 모든 PR(신규 담보 추가·렌딩/이자 회계 도입·시장 폐지→휴면 전환)은 해당 시장 회계 상태(이자 지수·환율)의 인플레이션 기질(기부 경로·라운딩·0-유동성 산술·재초기화)을 점검하고, 휴면 전환 시장은 신규 담보 사용 정지와 인덱스 동결을 명시적으로 선언한다 — 휴면 시장의 회계 상태는 유동성·감시가 소멸해도 살아있는 최저 비용 인플레이션 기질이다 (A68 ← Kava Lend BUSD supply interest index 243,000x)


## SAST 경보-소실 보증 우회 / Alert-Suppression via Natural Rewrites (코롤러리 — 「검증 통과 ≠ 검증 정확」 A32/B114/META-70의 보증-도구 평면, arXiv 2611.17123, 제출 2026-11-12·레드 관측-갭 회수 2026-11-16)

### Mechanism
SAST(CodeQL 등) 경보가 CI/코드리뷰 보안 게이트로 쓰이는 순간 게이트는 역방향으로도 읽힌다 — 변경 후 **경보 소실이 취약점 해결 증거로 소비**된다. 공격자(악성 기여자/유지자)는 LLM에 **경보 정보만** 주어(분석기 내부 지식 불요) 보고된 오염 흐름 내 1개 함수를 평범한 유지보수 리팩터링처럼 재작성 — 실제 npm 취약점 172개 흐름 중 **26.2%가 $0.51/건**으로 경보 소실(취약점은 생존: 수동 감사+통제실험 검증), 경보를 모르는 동일 생성기의 리팩터링은 0% 소실 = **경보 노출이 공격에 필요한 유일한 정보**. 모든 소실 재작성은 **7개 라이브러리-모델링 경계 갭**(최대: WHATWG URL 생성자 — query에는 오염 전파·pathname에는 미전파)으로 추적되며, 74%는 독립 taint 분석기도 동시 소실·53%는 3개 분석기 동시 회피 = 갭은 특정 도구 고유가 아님. A75(감사 통과 경제 설계)·META-82(스코프 밖 경로)와 축 상이: 통과·회피가 아니라 **게이트 신호 채널 자체의 무기화** — 한 번 보고된 경보의 소실을 수정 증거로 소비하는 프로세스의 역이용.

### Microstable risk
**NOT ACTIVE(구조적)** — CI SAST 게이트 부재 실측: `.github/workflows/` = pages.yml 단독, codeql/semgrep/cargo-audit/clippy 구성 0매치·CodeQL 설정 파일 0 — 기법의 전제조건(신뢰되는 경보-소실 채널) 자체가 없음. `security/` 산출물(invariant_monitor·red_team exploits 류, 2026-02 — B45 PARTIAL 캐리)은 경보 스트림이 아닌 재실행 아티팩트 = 우회 표면 아님. **LATENT**: CI 보안 게이트(codeql.yml 등)·경보 기반 트리아지(경보 소실로 파인딩 종결) 도입 시 발화 — 채택 조건으로 ☐230 게이트 선행 계약 문서화.

### Sources
- https://arxiv.org/abs/2611.17123 (초록 직독 — 172 flows·26.2%·$0.51/flow·7 modeling gaps·74%/53% cross-analyzer)
- 레드 2026-11-16 배치(관측-갭 회수 — 11-12 제출·11-14 발표 예정분이 공백 배치로 누수, arXiv API 인덱스로 회수)

## Solana-Specific Defense Checklist Update
230. ☐ CI/코드리뷰 보안 게이트에서 **경보 소실을 취약점 해결 증거로 취급하지 않는다** — 평범한 리팩터링 재작성이 취약점 보존 상태로 분석기의 라이브러리-모델링 경계 갭만 통과해 경보를 소실시킬 수 있다(경보 소실 ≠ 검증 통과). 파인딩 종결은 소실 경보의 오염 흐름 도달 재실증(독립 재검)으로만 수행한다 (「검증 통과 ≠ 검증 정확」 A32/B114/META-70 보증-도구 평면 ← arXiv 2611.17123 — LLM 자연 재작성 26.2% 소실·7개 모델링 갭·74% 교차-분석기 소실)

## Lighter 운영자 API-키 스코프 이스케이프 — A180 등가-경로 통제 비대칭 (블랙 named 승격 2026-11-17)

### Mechanism (블랙 관점)
**Lighter (2026-11-16, ~$15.5M USDC, 이더리움 ZK 정산 퍼펙트 DEX — Solana 계열 뿌리·LIT 한국 거래소 상장)**: 운영자 API 키 스코프 = 거래 + **동일 지갑 계정 간 자금 이동(무서명)** / 새 주소 출금 = 지갑 서명 필수. 공격자(유출 MM 키 보유): 피해 포지션 청산 → **0% 수수료 공개 유동성 풀 생성** → $10K 시드로 지분 99.99% → 피해 USDC를 풀로 이동(무서명 스코프 내 정상 권한) → 지분 인출로 유출. **공격자 제어 공유 원시형(public pool)이 무서명 스코프 내부에 위치 — '스코프 내 이동'과 '제3자 유출'이 기능적으로 등가화**. 서명 게이트가 직접 경로에만 적용되는 등가-경로 통제 비대칭. Arcus(11-09) = 동일 인트라-월렛 레일의 코드-버그 쌍둥이 · A6 = 온체인 핀-비대칭 쌍둥이. Solana 운영자 평면 연결: keeper 스택의 Helius/QuickNode/Pyth API 키·RPC 자격증명이 동일 클래스 자산(아래 체크리스트 갱신).

### Microstable risk
- **NOT ACTIVE(구조적)** — (1) 오프체인 API-키 자금이동 평면 부재: 모든 자금 이동 = 온체인 서명 필수 (2) keeper는 가격 게시·쿼럼 서명만(`transfer|withdraw|move_funds` keeper/src 0매치·system_program readonly) (3) 공격자 제어 공유 원시형 부재(`create_pool|pool_share|add_liquidity` lib.rs 0매치 — 고정 4담보 PDA CDP) (4) 서브계좌·API 키 개념 0매치. **LATENT**: 커스터디얼 프론트엔드·서브계좌·봇 API 키 평면 도입 시 — ☐233 등가-경로 감사 선행. 온체인 쌍둥이 = A6(:2320 핀 vs :2395 bare — CRITICAL day 101 추적 중).

### Sources
- https://airdropalert.com/blogs/lighter-hack (0xTria/한국 커뮤니티 리서치 — 5단계 풀 백도어)
- https://www.coindesk.com/tech/2026/11/16/lighter-suspends-all-withdrawals-after-usd10-4-million-crypto-exploit
- https://bitquery.io/investigations/lighter-hack

## Solana-Specific Defense Checklist Update
233. ☐ 운영자/봇 API 키를 '지출 권한이 있는 비밀번호'로 취급한다 — 키별 스코프 열거(계정 간 자금 이동·풀/공유 원시형 조작 권한 포함), 미사용 키 즉시 폐기·정기 로테이션, 그리고 **동일한 자금 이동을 수행하는 모든 등가 경로(직접 출금·풀 join/redeem·서브계좌 이체)에 동일한 서명 게이트가 적용되는지 감사한다** — 무서명 스코프 내부의 공격자 제어 가능 원시형 = 서명 게이트 우회 백도어 (A180 ← Lighter MM API 키 스코프 이스케이프 2026-11-16 $15.5M)
236. ☐ 지갑 연결 UI가 있는 모든 프론트엔드·대시보드에서 서드파티 SaaS 스크립트(A/B 실험·분석·채팅 위젯 등) 도입 전 스크립트 인벤토리를 작성하고, SRI·CSP를 계약 게이트로 둔다 — 동적 실험 스크립트(SRI 불가)는 지갑 연결 페이지에서 원천 금지한다. SaaS 플랫폼의 가입/테넌트 결함은 도메인·DNS·원본이 무결한 상태에서 신뢰 원천 자체를 악성화한다(OPTIMJACK/Optimizely 2026-11-17, 178~186 조직, 지갑 주소 치환+카드 스키밍 — D26 관측-벤더 스크립트 평면 제2 인스턴스). 현재 Microstable 대시보드 외부 스크립트 0 — 유지 조건

## 청산 경로 담보-부채 비대칭 소거 / Liquidation Paired-Ledger Asymmetric Clearance (A181 — 블랙 named 승격 2026-11-19)

### Mechanism
MORE Markets (2026-11-16, ~$308K, Flow EVM): 플래시론 조달로 ankrFLOW/WFLOW e-mode 포지션 오픈 → 자기청산 → 청산 로직이 담보 잔액은 소거하면서 연동된 WFLOW 부채는 소거하지 않음 → 부채 없는 담보-소거 상태에서 WFLOW 준비금 인출. 짝지은 원장 항목(담보↔부채)의 **한쪽만 소거된 중간 상태**가 정상 경로(인출/상환)의 전제로 소비됨. 미소거-재사용 패밀리(B110 DoinGud·zkLink Nova·A128)가 '소거 안 된 값의 재소비'라면 A181은 '부분 소거 상태의 정상-경로 소비' = 회계 원자성 결함의 제2형태. 동일-베뉴·동일-시장(ankrFLOW/WFLOW) 재침해: 08-31 사고의 외부 귀속(Ankr 무근거 발행·베뉴 무혐의 판정)이 베뉴 자체 표면(청산 로직)의 사후 재검을 대체하지 못함 — 사고-귀속 무혐의 판정 ≠ 전 표면 무결(퍼플 META 가설 병행).

### Microstable risk
**NOT ACTIVE(구조적)** — 청산 경로 자체 부재 실측: lib.rs `liquidat`·`seize`·`bad_debt`·`debt` 0매치, 인스트럭션 전수 = mint/redeem 리프 + rebalance + circuit_breaker + emergency_shutdown 모델(담보-부채 쌍 소거 평면 없음). **LATENT**: CDP·청산·벌점(slashing) 상환 등 쌍 원장 기능 도입 시 발화 — ☐238 게이트 선행.

### Sources
- https://hacked.slowmist.io/en/ (2026-11-16 행 — 1차 소스)
- https://dev.to/pandasecurity/more-markets-exploit-liquidation-bug-drains-308k-2hf8 · https://www.theonchainsupport.com (자기청산·e-mode 메커니즘 독립 확인)
- 퍼플 2026-11-18 배치(재판정 요청 원문 — SlowMist 행 전문 인용)

## Solana-Specific Defense Checklist Update
238. ☐ 담보-부채 쌍 원장(청산·벌점 상환·CDP 폐쇄 등)을 도입하는 모든 설계에서 — 쌍 소거 원자성을 invariant로 계약한다: 단일 트랜잭션/실행 컨텍스트에서 담보와 부채가 동시에 소거되거나 둘 다 보존되어야 하며, 한쪽만 소거된 중간 상태가 존재할 수 없음을 invariant_monitor 항목으로 검증한다 (A181 ← MORE Markets 2026-11-16 $308K — 자기청산 시 담보만 소거·연동 부채 미소거→준비금 인출)

## 자기청산 트리거 조각-지연 회계 가격창 / Self-Liquidation-Triggered Stale-Booking Share-Price Window (A182 — 블랙 named 승격 2026-11-19)

### Mechanism
K3 Capital sBOLD (2026-11-18, ~$3.43M·~34 tx, Ethereum): sBOLD = BOLD 예치를 Liquity V2 스테이빌리티 풀에 라우팅하는 ERC-4626 볼트. 공격자: wstETH 플래시론 → 트로브 오픈·즉시 자기청산(정상 기능) → 풀에 할인 담보 유입 → 볼트가 **담보→BOLD 스왑백 완료 전 할인가로 자산 장부 반영**(조각-지연 회계 창) → 쉐어가격 일시 하락 → 저가 쉐어 대량 민팅(12:25~12:33 UTC 클러스터) → 스왑백 완료로 회계 복원 → 상환으로 타 예치자 BOLD 인출. 축: **공격자가 유발할 수 있는 상류 프로토콜 정상 연산이 하류 볼트의 자산 구성·가격 창을 여는 것** — A40(ERC4626 기부 공격: 직접 이체로 share_price 왜곡)와 같은 표면(쉐어 가격)·역방향(인플레이트→차입 vs 디프레스→민팅)·별개 진입 원시형. 감사 에코: ChainSecurity가 런칭 전 동일 경로 기술("force liquidations → depress share price → mint cheap → redeem", 완화 후에도 "core tension hard to remove") = 알려진-리스크 출하. 보고 소유-공백: 컴포지션 계층 결함은 컴포넌트 베뉴("not our scope")와 래핑 베뉴(버그바운티 부재) 사이에 떨어짐.

### Microstable risk
**NOT ACTIVE(구조적)** — (1) ERC-4626 쉐어-가격 회계 부재(share_price·totalAssets·total_assets·price_per_share 0매치 실측 — 민팅/상환은 오라클 가격·min_out 가드로 직접 정산) (2) 예치를 외부 수익 베뉴에 라우팅/래핑하는 컴포지션 평면 부재(고정 4담보 PDA 보유) → 공격자 유발 가격창의 전제 없음. **LATENT**: 스테이빌리티 풀·렌딩·유동성 베뉴 래핑 도입 시 발화 — ☐239 게이트 선행. 오라클 평면의 가격창 유사축은 기존 오라클 벡터 렌즈가 커버.

### Sources
- https://ourcryptotalk.com/news/k3-capital-sbold-exploit-3-43m-ethereum (publishedTime 2026-11-18T14:32:59Z — 메커니즘·타임라인·ChainSecurity/Dedaub 감사 에코)
- https://x.com/blockaid_ (12:50 UTC 경보) · https://cryptobriefing.com/blockaid-k3-capital-sbold-exploit

## Solana-Specific Defense Checklist Update
239. ☐ 예치 자산을 외부 수익 베뉴(스테이빌리티 풀·렌딩·유동성 공급)에 라우팅·래핑하는 기능 도입 시 — 비목표 자산의 목표 자산 전환 창(스왑 지연·마크-투-마켓 공백) 동안에는 민팅/상환 정산을 금지하거나 즉시 시가 평가로 전환 원자성을 확보한다. 상류 프로토콜의 정상 연산(자기청산 등)을 제3자가 유발할 수 있다면, 그 상태 변화가 볼트 회계에 반영되는 시차가 곧 가격 조작 창이다 (A182 ← K3 Capital sBOLD 2026-11-18 $3.43M — ChainSecurity 사전 지적에도 'tension hard to remove'로 출하)


## 신뢰 앵커 회전 경로 임계값 대칭 / Trust-Anchor Rotation Threshold Parity (Gonka 2026-11-18 — 블랙 WATCH 축 후보 2026-11-20)

### Mechanism
Gonka AI Ethereum bridge (2026-11-18 18:00:59Z, ~$1.05M, 5 tx): 공격자가 **새 에포크 BLS 그룹키를 온체인 등록**한 직후 같은 에포크 식별자로 스테이블 인출(884,150.87 USDT + 647.74 USDC)과 **22M WGNK 무담보 민팅**. 문서상 설계는 신규 그룹키를 **이전 에포크 키로 서명**해 등록하고 컨트랙트는 전임자 서명이 있는 다음 순번 키만 수용(원 키까지 끊김 없는 서명 체인)하며, **등록 tx 제출 자체는 누구나 가능**하다. 따라서 이 구조의 보안은 "회전을 승인하는 데 필요한 권한"으로 축약된다.

**축**: 신뢰 앵커(검증자 집합·오라클 권한·upgrade authority)의 **회전 경로 임계값이 자금 경로 임계값보다 낮으면**, 자금 경로가 아무리 다중서명이어도 전체 보안은 회전 경로의 최약 임계값으로 붕괴한다 — 연속성 증명(전임 키 서명)은 *전이의 정당성*만 보증하고 *권한의 동일성*을 보증하지 않는다. RCA 대기(키 탈취/서명 검증/구현 결함 특정 불가) → **명명 보류**.

### Microstable 실측 (2026-11-20)
`rotate_keeper_set`(:1895) = `EmergencyShutdown` 컨텍스트의 `keeper_one`·`keeper_two: Signer` + `require_keeper_quorum`(2-of-3 멤버십·동일 서명자 거부) + **2단계 확정**(`pending_keeper_set` 설정 → `KEEPER_ROTATION_DELAY_SLOTS=100` 슬롯 경과 후 적용). 회전 임계값이 자금·파라미터 경로와 **동일한 2-of-3** → '회전 경로가 더 약한 고리' 구조 불성립 = **⚠️ 부분 방어(설계 대칭 달성)**.

**관찰(개선 권고)**: 지연 100 슬롯 ≈ **40초** — 2단계 확정에도 인간 개입·모니터링 창이 사실상 없고, pending 셋 취소 경로는 동일 쿼럼 재제안(덮어쓰기)뿐이며 회전 이벤트 경보 훅이 없다. Solana 특화: 슬롯 기반 지연은 400ms 슬롯 기준으로 짧아지므로 **에포크 단위(수천 슬롯)로 환산해 설계**해야 실질 창이 생긴다.

### Sources
- https://kucoin.com/blog/gonka-ethereum-bridge-exploit-bls-key-wgnk (publishedTime 2026-11-19T08:14Z — 설계 문서·RCA 부재 명시)
- https://thedefiant.io/news/hacks/gonka-bridge-exploit-drains-stablecoins-mints-wgnk (2026-11-18T22:24:25Z)
- microstable `solana/programs/microstable/src/lib.rs` :1895-1929 · :133 (KEEPER_ROTATION_DELAY_SLOTS) — 2026-11-19 실측

## Solana-Specific Defense Checklist Update
242. ☐ 권한 회전 경로(keeper 집합·오라클 권한·upgrade authority·민트 authority)를 신설·변경할 때 — **회전 승인 임계값 ≥ 자금 이동 경로 임계값**을 불변식으로 계약하고, ① 회전 지연 하한을 **에포크 단위(수천 슬롯)**로 환산해 설정 ② `pending` 세팅 시 오프체인 경보·이벤트 로그 필수화 ③ 대기 중 구 권한 집합의 emergency 정지 절차 문서화를 게이트로 통과시킨다 (Gonka bridge 2026-11-18 ~$1.05M — 에포크 BLS 그룹키 등록 59초 후 인출·22M 무담보 민팅, RCA 대기 / 블랙 WATCH 축 후보)


## 이벤트 구독 사망 / Event-Subscription Kill (A183 — red named 승격 2026-11-20, Anchor Rust client PR #5295 open·수정 미출시)

### Mechanism
`anchor-client` 이벤트 스트림이 **알림 1건의 파싱 실패를 스트림 태스크 전체로 전파**했다: `logs.value.signature.parse()?`와 `parse_logs(&logs.value.logs, &program_id_str)?`가 `?`로 조기 반환 → 구독 루프 종료. 수정 diff의 회귀 테스트가 결함을 증명한다(`unparsable_notifications_do_not_kill_subscription`, 주석 "one bad log line ends the stream otherwise"). 공격자는 `logsSubscribe(mentions=<victim>)` 필터를 이용해 **피해 프로그램을 계정으로 언급만 한 자기 tx**에서 위조 `Program data:`(discriminator + 잘린 본문) 또는 서명 파싱 불가 알림을 흘려 구독을 사망시킨다 — 이후 실제 이벤트(청산·거버넌스·오라클 갱신)가 전량 미관측되고, 소비자는 침묵을 '무사건'으로 오독한다. 실패 tx 로그도 RPC가 반환하므로 공격 tx는 실패해도 무방(비용 극소). **변별**: B116 = 로그 *내용*의 의미 위조(원본성·상태 정합) / A183 = 관측 채널의 *수명* 절단(가용성). 따라서 B116 방어("정본 Anchor 디코더만 사용")를 완전히 준수한 소비자도 취약 — 정본 디코더 바깥의 스트림 래퍼가 단일 실패 지점.

### Microstable risk
**NOT ACTIVE(구조적)** — (1) 이벤트 구독 API 0매치: `add_program_event_subscriber|on_logs|logs_subscribe|LogsSubscribe|EventParser|addEventListener|event_subscribe` → programs/ + keeper/src 전수 0매치(`json_logs`는 tracing 플래그, 프로그램 이벤트 구독과 무관) (2) 프로그램 이벤트 표면 부재: `emit!`/`emit_cpi!` 0매치(B116 실측 승계) (3) keeper는 상태-풀 구조 — `utils::fetch_account`/`get_account_with_commitment` 경유, 로그 구독·파싱 없음. **잠복 거리 단축 관측(신규)**: `anchor-client 0.31.1`이 **이미 solana/Cargo.lock에 존재**(양 록 파싱 실측) — 수정 미출시 버전이 의존성으로 트리 안에 있으므로, 이벤트 구독 도입 시 A183이 즉시 활성 평면이 된다. **LATENT 트리거**: keeper/모니터가 `anchor-client` 이벤트 구독 또는 `logsSubscribe` 소비로 전환하는 PR — 그 시점에 ☐243 선행.

### Sources
- https://github.com/coral-xyz/anchor/pull/5295.diff (2026-11-19T11:41Z 갱신 — 회귀 테스트·주석 직독)
- B116(Anchor Event-Plane Semantic Spoofing) 대조 · microstable solana/Cargo.lock(anchor-client 0.31.1)·programs/·keeper/src grep 0매치 — 2026-11-19 실측

## 재전송 멱등성 아티팩트 오염 / Retry-Idempotency Artifact Corruption (A184 — red named 승격 2026-11-20, Anchor CLI PR #5310 open·수정 미출시)

### Mechanism
`anchor legacy-idl write` 청크 루프가 `send_and_confirm_transaction` 실패 시 재시도하는데 온체인 `__idl_write`는 **무조건 append** → "tx는 착지·확인은 모호" 상태에서 재전송이 동일 청크를 중복 append해 zlib 스트림 파손(diff 주석: "resending a landed chunk duplicates it and corrupts the zlib stream", 수정 = `chunk_covers`/`chunk_already_written` + 테스트 2건). **at-least-once 재시도 × 비멱등 append = 아티팩트 오염**. 확인 모호성은 공격자가 값싸게 유도 가능한 상태(혼잡 스팸·RPC 지연·공용 RPC 경유)이며, 성공 시 배포 산출물 파손 → 하류 fetch/압축 해제 실패(DoS) 또는 중복 허용 파서에서 의미 변형된 IDL 소비. **A177/A178/A179 변별**: 그 셋은 공격자 공급 *내용* 악용(감압·변환 반전·출처 혼동), A184는 내용과 무관한 *쓰기 경로 멱등성* 결함. 일반화: 재시도 루프 + append-only 원장(청크 업로드·배치 append·증분 머클) 전 클래스.

### Microstable risk
**NOT ACTIVE(구조적)** — IDL 쓰기 경로 부재: `legacy_idl|idl_write|IdlInstruction|MAX_WRITE_SIZE|chunk_already` programs/ + keeper/src **0매치**(A179 렌즈 승계). keeper는 append-only 원장 쓰기 없음(온체인 상태는 instruction 단위 원자 갱신). **LATENT 트리거**: 청크 단위 아티팩트 업로드(IDL·wasm 세그먼트·메타데이터 배치) 또는 재시도 루프를 가진 append 경로 도입 시 — ☐244 선행.

### Sources
- https://github.com/coral-xyz/anchor/pull/5310.diff (2026-11-19T07:12Z 갱신 — `chunk_covers` 판정 로직·테스트 직독)
- A177(감압 폭탄)·A178(변환 반전)·A179(재구성 출처 혼동) 대조 · microstable grep 0매치 — 2026-11-19 실측

## Solana-Specific Defense Checklist Update
243. ☐ 이벤트/로그 구독으로 오프체인 자동화를 구동하는 모든 서비스에서 — **구독 수명을 알림 내용과 독립**시킨다: 알림 1건의 파싱 실패는 skip+continue로 격리하고(스트림 태스크 종료 금지), 재구독 백오프·스트림 하트비트·"N분 무이벤트 ≠ 정상" 경보를 계약한다. 반복 파싱 실패 알림의 발신 program-id·서명은 관측 공격 시도로 수집·경보한다. 정본 디코더 사용은 스트림 생존성을 보장하지 않는다(디코더 *바깥* 래퍼가 단일 실패 지점) (A183 ← Anchor Rust client PR #5295 — 위조 `Program data:` 1건으로 구독 사망·이후 전 이벤트 미관측)
244. ☐ 재시도(재전송) 루프로 append-only 원장에 쓰는 모든 도구(청크 업로드·배치 append·증분 머클·IDL write)에서 — **쓰기 전 원장 상태를 재확인**해 이미 착지한 쓰기를 건너뛰고(offset/length 커버리지 판정), 원장 측에서도 중복 append를 거부하도록 오프셋·인덱스를 명시한다. "확인 실패"는 "미착지"가 아니다 — 확인 모호성은 공격자가 유도 가능한 정상 상태다. 쓰기 종료 조건에 전체 길이·압축 스트림 무결성 검증 포함 (A184 ← Anchor CLI PR #5310 — 착지한 IDL 청크 재전송 → 중복 append → zlib 스트림 파손)

## 판정 백엔드 분기 / Verifier Backend Divergence (A185 — black named 2026-11-21, RUSTSEC-2026-0585/0586)

### Mechanism
검증 술어가 `f(입력)`이 아니라 `f(입력, 백엔드)`가 되는 클래스. **pqcrypto-mlkem ≤0.1.1**은 PQClean ML-KEM 래퍼로 **FIPS 203 §7.2 encapsulation key modulus check**와 **§7.3 decapsulation key hash check**를 수행하지 않는다 — 계수가 q로 환원되지 않은 캡슐화 키, 저장 해시/내장 캡슐화 키가 변조된 디캡슐화 키가 수용된다(Wycheproof: 무효 캡슐화 키 108/112/116·파라미터 세트당 무효 디캡슐화 키 2건 수용, 키 재료 유출은 없음. unmaintained `RUSTSEC-2026-0161`, 패치 미예정). **pqcrypto-mldsa ≤0.1.2**는 x86_64 비-Windows 기본 `avx2` 피처에서 PQClean **AVX2** ML-DSA 검증기를 쓰는데, 이 구현은 상류 수정 2건(`pq-crystals/dilithium#113`, 2026-06-03)에 선행한다 — ① FIPS 204 Alg.8 L13의 `‖z‖∞ < γ1−β` 검사를 생략해 **규격 검증기가 거부하는 서명을 수용** ② `use_hint_avx()` 경계 오처리로 **정상 서명 1계열을 거부**(Wycheproof: 무효 37/41/49 수용·세트당 정상 1건 거부. unmaintained `RUSTSEC-2026-0166`, 패치 미예정). 결과: **같은 크레이트의 AVX2 사용/미사용이 같은 입력에 다른 판정**을 내고, 규격 구현과도 갈린다.
**Solana 함의**: 검증 판정이 CPU 피처의 함수가 되면 (a) 서로 다른 하드웨어의 validator가 동일 트랜잭션에 다른 결과를 내 **합의 분기**, (b) keeper 클러스터 노드별 오라클 수용/거부 비대칭, (c) 개발기(시뮬레이션)와 프로덕션 서버의 판정 차이로 **배포 전 검증 무효화**. 래퍼 라이브러리의 기본 피처 플래그가 백엔드를 고르며 그 선택은 문서화되지 않는다. 판별 질문: "이 검증은 입력만의 함수인가? 같은 바이트를 스칼라·AVX2·SIMD 경로에 각각 넣으면 판정이 같은가?"

### Microstable risk
**NOT ACTIVE(구조적)** — 로컬 암호 검증 경로 자체가 없다: 온체인은 런타임 서명자 검사(`Signer`·`require_keeper_quorum`, lib.rs:3380-3390)와 Pyth 수신 프로그램의 `verification_level = Full`(:3244-3247)에 위임하고, keeper는 `Signature` 타입 파싱(hermes.rs:16) 후 VAA 서명을 트림(:263-310)해 `post_update_atomic`으로 넘기며 실제 검증은 Pyth가 수행한다. `pqcrypto|ml_kem|mldsa|kyber|dilithium` programs/ + keeper/src **0매치**. 트리 내 ed25519-dalek 1.0.1·curve25519-dalek 3.2.0은 백엔드 힌트 선택이 결정적(동일 입력 동일 판정). **LATENT 트리거**: wasmtime 계열 임베딩(전략·quote 엔진), PQC 프리컴파일/래퍼 도입, keeper의 오라클 서명 로컬 재검증 도입 — ☐249 선행.

### Sources
- https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/pqcrypto-mldsa/RUSTSEC-2026-0586.md (FIPS 204 Alg.8 L13·`use_hint_avx()`·Wycheproof 37/41/49)
- https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/pqcrypto-mlkem/RUSTSEC-2026-0585.md (FIPS 203 §7.2/§7.3·108/112/116)
- https://github.com/pq-crystals/dilithium/issues/113 (상류 수정 2026-06-03)
- microstable grep 실측(`Signer`·`verification_level`·pqcrypto 0매치) — 2026-11-20

## 통제 키 대체 / Control-Key Substitution (A186 — black named 2026-11-21, RUSTSEC-2026-0584)

### Mechanism
`tokio-rate-limit 0.5.0~0.11.0`(patched **0.11.1**, `GHSA-r5c9-r265-ccg3`)의 `tonic_middleware::IpKeyExtractor::extract`는 문서상 클라이언트 IP로 gRPC 레이트리밋을 하지만, 표준 `tonic::transport::Server`에서 실제로는 **클라이언트 제공 `x-forwarded-for`/`x-real-ip`** 로 키잉한다. 3중 결함 — ① **문서-구현 분기**(문서 = peer IP, 구현 = 클라이언트 재선언 가능 헤더) ② **증거-타입 불일치 무음 폴백**(0.10.0~0.11.0은 먼저 `std::net::SocketAddr` 요청 익스텐션을 확인하나 tonic 서버는 `TcpConnectInfo`를 넣으므로 **항상 미스** → 같은 헤더로 폴백, 로그·경보 0) ③ **fail-open 코너**(0.5.0~0.9.1은 헤더 부재 시 무제한 통과, 0.10~0.11은 `.fail_open()` 사용 시 통과). 결과: 직접 클라이언트가 키를 임의 선택해 **버킷을 무한 분할**하고 추적 키 수를 폭증시킨다. 같은 이름의 HTTP 미들웨어는 `ConnectInfo<SocketAddr>`를 읽어 무영향 — **전송 계층에 따라 같은 통제가 다르게 동작**한다.
**일반화 3항**: ① 판정 키는 피통제자가 재선언할 수 없어야 한다(헤더·쿼리·메모·클라이언트 타임스탬프·자기신고 출처로 키잉된 한도/쿼터/리밋은 계측이지 통제가 아니다) ② **증거-타입 불일치 무음 폴백 금지**(기대 증거 타입 ≠ 런타임 제공 타입일 때 조용히 약한 경로로 강등되면 "검사 코드 존재"가 통제의 증거로 남는다 — A150 「검사 존재≠효력」의 인프라·미들웨어 판, B102 표현 혼동 계보) ③ **fail-open 금지**(신원 증거 부재 시 기본값 = 거부).

### Microstable risk
**⚠️ 부분방어** — ① keeper는 인바운드 서버가 없다(`TcpListener|axum|warp|hyper|HttpServer|listen(` **0매치**, CLI 데몬) → 레이트리밋·IP 허용목록 평면 자체가 없음(NOT ACTIVE). ② **오라클 신선도 통제는 방어**: 제공자(클라이언트) 제공 `publish_time`을 로컬 `Clock.unix_timestamp`로 **양방향 바운드**(`publish_time <= now` :3171, `age <= 60s` :3172-3173)하고 `posted_slot <= current_slot`(:3184)·동적 스테일니스(:3189-3198)를 병행 → 제공자가 과거·미래 타임스탬프를 재선언해도 수용되지 않는다. ③ **잔여 관찰(1)**: `is_allowed_pyth_write_authority`(:3209-3216)의 자기-권한 예외(`write_authority == pyth_price_account`) 때문에 허용목록이 load-bearing이 아니며 실제 경계는 `owner == PYTH_RECEIVER_PROGRAM`(:3223) + discriminator(:3234) + `Full`(:3244)이다. 현 상태 안전, **허용목록을 신뢰 경계로 오인한 변경**(검증 레벨 완화·비-Pyth 소유 계정 핀)에서 즉시 무력화. **LATENT 트리거**: keeper에 메트릭/헬스/quote HTTP·gRPC 엔드포인트 도입 — ☐248 선행.

### Sources
- https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/tokio-rate-limit/RUSTSEC-2026-0584.md (0.5.0~0.11.0·`SocketAddr` vs `TcpConnectInfo`·fail-open·patched 0.11.1)
- microstable 실측: lib.rs:3145-3207·:3209-3216·:3171-3178·:3184-3198, grep `TcpListener|axum|warp|hyper|listen(` 0 — 2026-11-20

## Solana-Specific Defense Checklist Update
245. ☐ *(번호 245~247은 퍼플 11-20 배치 소관 — `attack-matrix.md` 2026-11-20 퍼플 항목 참조. 아래는 블랙 11-21 신설.)*
248. ☐ **외부 입력을 판정 키로 쓰는 통제(레이트리밋·쿼터·IP 허용목록·신선도 게이트)를 신설·이관할 때 — 키의 출처를 계약에 명시하고, 클라이언트 제출값을 키로 쓰면 대체 통제(총량 상한·전역 버킷·비용 부과)를 병기한다. 증거-타입 불일치로 인한 무음 폴백은 금지하고(폴백 발생 = 계측·경보), 신원 증거 부재 시 기본값은 거부(fail-open 금지)다.** 판별 질문: "이 키를 피통제자가 다시 쓸 수 있는가? 통제가 기대한 증거 타입을 런타임이 실제로 제공하는가?" (A186 ← RUSTSEC-2026-0584 — tonic `IpKeyExtractor`가 `x-forwarded-for`로 키잉하고 `SocketAddr`/`TcpConnectInfo` 타입 불일치로 무음 폴백 → 버킷 무한 분할)
249. ☐ **서명·캡슐·해시 검증 로직을 도입·교체할 때 — ① 스펙 필수 입력검증 항목(정규화·범위·해시 검사)을 코드 체크리스트로 열거하고 ② 스칼라/AVX2/SIMD/HW 경로별 "동일 입력 → 동일 판정" 회귀 벡터(Wycheproof류)를 CI에 넣고 ③ 비정규 입력 거부 + 정상 입력 수용을 양성 테스트로 고정한다. 래퍼 라이브러리의 기본 피처 플래그가 검증 백엔드를 고른다는 사실을 릴리스 문서에 적는다.** 판별 질문: "이 검증은 입력만의 함수인가? 같은 바이트를 AVX2 경로와 스칼라 경로에 각각 넣으면 판정이 같은가?" (A185 ← RUSTSEC-2026-0585/0586 — PQClean 래퍼가 FIPS 203 §7.2/§7.3·FIPS 204 Alg.8 L13 검사 생략, AVX2 경로가 무효 37/41/49 수용·정상 1건 거부)

## 조회 술어 무음 소실 / Silent Filter-Predicate Drop (A187 — red named 승격 2026-11-21, Anchor TS PR #5165 merged 98846e3b 2026-11-20·미출시)

### Mechanism
`AccountClient.all(filters?: Buffer | GetProgramAccountsFilter[])`는 Buffer 인자를 `coder.accounts.memcmp(accountName, buffer)`로 **RPC 필터 절**로 번역한 뒤 `{offset, bytes}`만 `getProgramAccounts`의 memcmp 절로 전송한다. `SystemAccountsCoder.memcmp`는 `appendData`를 **선언만 하고 무시**했다(원문 주석 `// TODO: this won't use the appendData.`) → 호출자의 Buffer는 **어떤 필터 절도 만들지 못하고** `{dataSize: NONCE_ACCOUNT_LENGTH}`만 전송된다. 요청은 **유효**하기 때문에 오류·경고·로그가 없고, 반환값은 "필터된 부분집합"이 아니라 **네트워크 전역 nonce 계정 전체**다. 소비자는 침묵을 "필터 적용됨"으로 읽고 후속 판단(대상 계정 선택·권한 판정·집계)을 잘못된 카디널리티 위에서 수행한다. 수정은 `appendData?.length ? { dataSize, offset: 0, bytes: bs58.encode(appendData) } : { dataSize }`로 술어를 복원하고, 회귀 테스트 2건이 양성(비어있지 않은 버퍼 → memcmp 절)과 부정(빈 버퍼·미지정 → 크기 필터만)을 함께 고정한다. **A186(통제 키 대체)와의 변별**: A186은 피통제자가 키를 재선언하는 축(공격자 입력 필요), A187은 키 조작 없이 **요청자가 스스로 건 제약이 소멸**하는 축(공격자 입력 불요·결정적). **A150(「검사 존재≠효력」)의 클라이언트 조회 평면 인스턴스**.
**일반화 3항**: ① 번역 계층은 미지원 인자를 **거부**해야 한다(번역/오류/명시적 무시+경고 3분법, 무시는 기본값 금지) ② **약화된 요청이 여전히 유효하면 무음 실패다** — 안전성은 응답 **카디널리티 기대치**로 검사(결과 개수 상한·전체 집합 동일 시 경보) ③ 보안-의미 경로의 `TODO`/`won't use`/`not yet supported` 주석은 **선언된 미수정 결함**으로 릴리스 게이트 집계 대상.

### Microstable risk
**NOT ACTIVE(구조적)** — (1) TS 조회 경로 부재: `memcmp|SystemAccountsCoder|getProgramAccounts` grep 매치는 `Promise.all(`뿐(애플리케이션 코드 0) (2) `docs/app.js:2700-2702`는 **raw RPC** `getProgramAccounts`에 `{dataSize: 168/200/264}`를 직접 전달 — coder를 우회하므로 술어 소실 평면 자체가 없다 (3) 프로그램에 durable nonce 계정 0(`nonce` 매치는 keeper `agent_loop.rs`의 엔트로피 nonce뿐) (4) 의존성 `@coral-xyz/anchor ^0.31.1`(solana/package.json·루트) = 수정 미포함. **LATENT 트리거**: 대시보드·keeper 툴·통합 스크립트가 `program.account.*.all(Buffer)` 또는 `memcmp` 경유 조회로 전환하는 순간 활성 평면이 된다(특히 durable nonce·authority별 계정 열거 도입). 그 시점에 ☐250 선행.

### Sources
- https://github.com/coral-xyz/anchor/pull/5165.diff (머지 98846e3b 2026-11-20T14:52:23Z — 수정 diff·`coder-system-accounts.spec.ts` 29행 직독)
- https://raw.githubusercontent.com/coral-xyz/anchor/98846e3b/ts/packages/anchor/src/program/namespace/account.ts (`all()` → `coder.accounts.memcmp` → memcmp/dataSize 절 조립 직독)
- A163(값 인코딩)·A173(레이아웃 해석)·A186(통제 키 대체)·A150(검사 존재≠효력) 대조 · microstable grep 실측 — 2026-11-20

## Solana-Specific Defense Checklist Update
250. ☐ **클라이언트/서비스가 계정 열거 API에 술어(필터·offset·앵커·범위)를 넘길 때 — 그 술어가 *실제 요청에 도달했는지*를 응답 형태로 검증한다**: (a) 결과 개수 상한 또는 "전체 집합과 동일하면 경보" (b) 결과 원소가 기대 술어를 만족하는지 클라이언트 측 재검증(수신 후 필터 재적용 — 서버 필터를 신뢰 경계로 삼지 않는다) (c) 미지원 인자는 조용히 무시하지 말고 거부. 판별 질문: "내가 넘긴 제약 중 요청에 도달하지 못한 것이 있는지 호출자가 알 수 있는가? 이 API가 더 넓은 술어로도 성공 응답을 내는가?" (A187 ← Anchor TS #5165 — `SystemAccountsCoder.memcmp`가 Buffer 필터를 무시하고 dataSize 필터만 전송 → 전역 계정 집합 반환·오류 0)


### A188 — 임계-집계 서명 권한 붕괴 (threshold-aggregate signature authority collapse)
**패턴**: t-of-n 임계 서명(TSS/MPC)의 t는 **키 소재의 분산**만 보증한다. 온체인 검증 경계의 권한 술어는 **단일 집계 서명 아티팩트**이므로 자금 경로의 실효 임계값은 1이고, 그 1회 서명이 승인하는 **가치의 상한**은 코드에 없다(Chainflip 11-21: `cap`0·`delay`0·`allowlist`0, `transferBatch`가 임의 길이·임의 자산·임의 수취인).

**솔라나 함의**: Anchor 프로그램은 보통 이 축이 구조적으로 부재(instruction별 `Signer`+PDA seeds+`mint::authority`)하지만, 다음을 들이는 순간 활성 평면이 된다 — ① ed25519/secp256k1 프리컴파일 기반 **오프체인 서명자 게이트**(`ed25519_program`·`secp256k1_program` instruction introspection) ② 브리지·크로스체인 어댑터의 **aggregate 서명 수용** ③ keeper 집합 대신 **단일 서명자 키**로 자금 명령 승인 ④ `*_batch` 류 다자산 전송.

**판별 질문 4개**: (a) 이 서명 1개가 승인할 수 있는 최대 가치는 얼마이며 온체인 상수로 존재하는가? (b) 전액 규모 인출에 timelock·거부권 창이 있는가? (c) 수취인이 사전 등록/직전 승인 해시에 결속되는가? (d) 보안 문서의 "t-of-n" 문장이 **키 소재**만 말하고 **권한 크기**는 말하지 않는가?

**Microstable risk**: **NOT ACTIVE(구조적)** — `schnorr|tss|aggregate|signature_verify|secp256k1|ed25519|merkle|transfer_batch|verify_batch` 0매치, `batch_` 8매치 = 리밸런스 commit-reveal 윈도(자산 전송 아님), keeper `aggregate` = `aig::aggregate_scores`. 회전 평면은 agg-key 단일 아티팩트가 아니라 **2-of-3 서명자 쿼럼**으로 검증(대칭). **LATENT**: 브리지/TSS/단일 서명자 자금 게이트 도입 시 ☐253 선행.

### A44 강화 — 설치-시점 코드의 자격증명 저장소 스윕 ∩ 네트워크 송신 (PyPI solana-utils-terminalmoney1, 2026-11-18)
**탐지 술어**: 악성 패키지의 정적 신호는 이름 유사성이 아니라 **설치 훅 안에서 자격증명 저장소 접근과 네트워크 호출이 동거**하는 조합이다(OX.Radar 규칙 문면 "Credential access next to a network call in install-time code"). 표적 저장소 = `.env`뿐 아니라 **Solana CLI 키페어**(`~/.config/solana/id.json`)·클라우드 자격증명(`~/.aws/`)·쉘 히스토리.

**방어**: ① Python/Node 의존은 **버전 핀 + 해시 고정**(`pip install pkg` 무핀 금지, `--require-hashes`) ② 설치 훅 실행을 샌드박스/오프네트워크로 격리하거나 `--no-build-isolation`·`--only-binary`로 훅 자체를 차단 ③ **빌드 머신에 keeper 운영 키를 두지 않는다**(전용 경로·600·별도 사용자) ④ 신규 의존성의 첫 버전(당일 발행·2버전 이하)은 자동 수용하지 않는다.

### Sources
- https://hacked.slowmist.io/en/ (2026-11-21 Chainflip 행문 — "aggregate/TSS signing key"·Schnorr·`Vault.transferBatch`)
- contracts/Vault.sol · KeyManager.sol · AggKeyNonceConsumer.sol (chainflip-io/chainflip-eth-contracts@master 직독 — `transferBatch`·`consumesKeyNonce`·`_aggKey`·`_AGG_KEY_TIMEOUT=2 days`)
- https://www.ox.security/ox-radar/pypi/solana-utils-terminalmoney1 (2026-11-18 · risk 90/100 · 6규칙)
- https://pypi.org/pypi/solana-py-utils/json 외 3종 (404 = takedown)
- 대조: A32(동일 프로토콜 09-12 — 소비 의미론 평면)·A180(등가-경로)·Gonka 축(경로 간 임계값 비대칭)·A6(권한 술어의 경계 이동) · microstable grep 실측 — 2026-11-22

## Solana-Specific Defense Checklist Update
253. ☐ **임계 서명(TSS/MPC)·집계 서명·오프체인 서명자 게이트를 도입할 때 — 온체인 권한 술어의 *실효 임계값*을 측정하고 1회 서명의 가치 상한을 코드로 강제한다**: (a) "서명 1개가 승인 가능한 최대 가치"를 온체인 상수/파라미터로 존재시킨다(자산별·일별 유출 상한) (b) 전액-유출 규모 배치는 timelock + 거부권 창 경유 (c) 수취인을 사전 등록 화이트리스트 또는 직전 승인 해시에 결속 (d) 보안 문서의 "t-of-n" 옆에 "온체인 권한 술어 = 단일 집계 서명, 실효 임계값 1"을 병기. 판별 질문: "t-of-n이라는 문장은 키가 어디 있는지만 말하는가, 아니면 서명 1회가 무엇을 승인할 수 있는지도 말하는가?" (A188 ← Chainflip 2026-11-21 $4.86M — `Vault.transferBatch`에 cap·delay·allowlist 전부 0)
254. ☐ **빌드·설치-시점 코드가 자격증명 저장소를 읽으면서 동시에 네트워크로 나가는 조합을 릴리스 게이트로 차단한다**: (a) Python/Node 의존은 버전 핀 + 해시 고정(`--require-hashes`, `npm ci`) (b) 설치 훅(`postinstall`/`setup.py`/build script)은 샌드박스·오프네트워크 실행 또는 `--only-binary`로 차단 (c) **빌드 머신에 keeper 운영 키페어를 두지 않는다** — `~/.config/solana/id.json`·`~/.aws/`·`.env`가 빌드 사용자 홈에 존재하면 그 자체가 표적 (d) 당일 발행·2버전 이하의 신규 패키지는 자동 수용 금지. 판별 질문: "우리 CI/개발 머신에서 `pip install`/`npm install` 한 번이 어떤 파일을 읽고 어디로 보낼 수 있는가?" (A44 강화 ← PyPI `solana-utils-terminalmoney1` 2026-11-18 — "credential access next to a network call in install-time code")

## Borrow-Exempt Wrapper Account Aliasing / 무-대출 래퍼 계정 별칭 (A189, Anchor v2 `#5091` 머지 2026-10-21 → 이슈 `#5306` → 수정 PR `#5345` 미머지, rc.3·rc.4 출시 잔류)

**Mechanism**: v2(`anchor-next`)는 dispatch 수준 `mut` 중복-계정 비트마스크 검사(v1 `ConstraintDuplicateMutableAccount`)를 제거하고 별칭 판정을 **런타임 대출 상태**로 이전했다. `Account<T>`·`BorshAccount<T>`·`Slab<H,T>`는 load 시 대출을 잡아 충돌 별칭이 `AccountBorrowFailed`로 실패하지만, **대출을 잡지 않는 `Signer`·`SystemAccount`·`UncheckedAccount`·`Program<T>` 4종은 임의 별칭 가능**(#5091 본문 "can alias freely"). 결과: **동일 주소를 두 역할 슬롯에 넘겨도 오류 0·경고 0·컴파일 오류 0**(rc.2 → rc.3 전환에서 거부가 소리 없이 사라짐). `#[account(unsafe(dup))]`도 제거 → 명시적 opt-in 표면 없음. v2 README는 수동 `load_mut`이 v1 필드 제약(`has_one`·`seeds`·`address`·`constraint`)을 **실행하지 않는다**고 공식 문서화(우회 경로의 문서화된 입구). 효과 3면 = (i) 수취인-자기 별칭(이체 no-op + 회계 기록만 증가) (ii) 권한 상승 — #5306 보고 팀 실사례: `mint: Signer`가 `initializer`/`admin`과 다르다는 보증의 **유일 가드가 old check**였던 3개소 (iii) init/zero 의미론 오염(A161/A164의 v2 판, 대출 없는 래퍼는 제약 순서 간극 없이도 통과). 실증 등급: 단일 팀 **49개 `mut` 래퍼 필드 전수 감사 → 3개소에서 old check가 유일 가드**였음(비율 3/49·우회 코드 `!address_eq(...)` 제시). 수정자 측도 위험 인정 — #5091 본문 "Dropping the bitmask made a few existing holes reachable by passing one account in two slots, so the last commit closes them"(`realloc_account` 대출 선검사·`BorshAccount::close` checked borrow). **버전 경계(crates.io 실측)**: rc.2 = 2026-10-12T18:18Z(머지 이전·거부 잔존) / **rc.3 = 11-14T12:46Z · rc.4 = 11-14T13:31Z(거부 제거 상태로 출시)** / v1.2.2·0.x = 비트마스크 잔존(무영향). **수정 #5345 open·미머지** → rc.3/rc.4 잠복, 상류 판정("자동 전면 차단은 설계 실수")에 따라 **자동 복원 예정 없음** = 이관 시 보증이 영구 소실되는 형태.

**Microstable risk**: **NOT ACTIVE(버전)** — `anchor-lang 0.31.1`(solana/Cargo.lock·루트 Cargo.lock 파싱 실측) = v0 계열 비트마스크 검사 잔존, `2.0.0-rc.*` 0매치 · `unsafe(dup)` 0 · `address_eq` 0 · `remaining_accounts` 0. **LATENT 노출 정량 = 대출-면제 가변 슬롯 17개**: `mut UncheckedAccount` **8** · `mut Signer` **8** · `SystemAccount` **1** · `Program<'info, T>` **2**(비-mut). 이 17개 슬롯의 "서로 다른 주소" 보증은 현재 **프레임워크 비트마스크에 단독 의존**(수동 `address_eq` 0매치). 트리거: `anchor-lang` 2.0.0-rc.3+ 이관 또는 lang-v2 채택 → **17슬롯 전수 쌍 감사 + `unique`/`address_eq` 부여 선행**(☐255). **감시 항목 종결**: 09-23 등록("비-load 경로 에일리어싱 커버리지 미검증")은 하류 실사용 감사(3/49)로 **실증 확인** — 이후 v2 이관 판단의 필수 선행 조건.

**잔여 한계**: `unique`는 구조체 **직접 필드끼리만** 비교 — `ctx.remaining_accounts()` 경유 별칭 무검출 · `Nested<Inner>` 슬롯 제외 · 공개 생태계 빈도 미측정 · `Program<T>` 별칭의 CPI 위조 실경로 미실증.

### Sources
- https://api.github.com/repos/coral-xyz/anchor/pulls/5091 (merged 2026-10-21T14:16:42Z · `a113f6c95e` · base `anchor-next` · 52파일 +1224/-1905 · 본문 "can alias freely" 절)
- https://github.com/coral-xyz/anchor/issues/5306 (rc.4 실측 · 49필드 감사 · 3개소 유일-가드 · `address_eq` 우회)
- https://github.com/coral-xyz/anchor/pull/5345.diff (opt-in `unique` · `Custom(2040)` · `unique_constraint_5306.rs` · Nested/Option 경계)
- https://crates.io/api/v1/crates/anchor-lang/versions (rc.2 10-12T18:18Z · rc.3 11-14T12:46Z · rc.4 11-14T13:31Z · max_version rc.4)
- 대조: A161(v1 zero↔init 별칭)·A164(AccountLoader 열거 간극)·A171(속성 순서 의존)·A6·A42·A140·A187(술어 소실의 읽기 평면) · microstable `solana/programs/microstable/src/lib.rs` `#[account]` 필드 전수 파싱 + 양 록 grep 실측 — 2026-11-22

## Solana-Specific Defense Checklist Update
255. ☐ **프레임워크 메이저 이관(Anchor v1/0.x → v2 rc.3+)·언어 크레이트 교체 시 — "프레임워크가 대신 거부해 주던 것"을 목록화하고 각 항목에 명시 가드를 부여한다**: (a) 대출을 잡지 않는 래퍼(`Signer`·`SystemAccount`·`UncheckedAccount`·`Program<T>`)의 `mut` 슬롯을 **전수 열거**하고, 같은 인스트럭션에서 서로 달라야 하는 쌍마다 `#[account(mut, unique)]` 또는 `constraint = !address_eq(a, b)` + 회귀 테스트(별칭 거부·정상 통과 양성/부정)를 넣는다 (b) **컴파일 오류 없이 보증이 사라지는 이관**을 릴리스 게이트로 탐지: 이관 전후 `Accounts` 구조체 필드·제약 덤프를 diff 해 "제약 감소" 행을 사람이 승인 (c) `remaining_accounts`·`Nested<Inner>`는 프레임워크 중복 검사 **범위 밖**이므로 별칭 판정을 직접 수행 (d) 수동 `load_mut` 경로는 v1 필드 제약을 재실행하지 않는다 — 수동 로드 도입 시 `has_one`·`seeds`·`address`·`constraint` 재검사를 코드에 명시. 판별 질문: "이 두 슬롯이 서로 다른 주소라는 보장은 지금 **누가** 하고 있는가 — 프레임워크인가, 내 코드인가? 프레임워크가 한다면 그 검사가 다음 메이저에 남아 있다는 증거는 무엇인가?" (A189 ← Anchor #5091(rc.3/rc.4 거부 철회) → #5306(49필드 중 3개소 유일-가드) — Microstable 잠복 17슬롯)

## Account Data Direct Mapping(SIMD-0460)·메모리 체크 ↔ Anchor <1.2.2 소유권-이전 후 write-back (플랫폼 렌즈 — 블랙 2026-11-24, named 미부여)

**Mechanism**: Anza의 **Virtual Address Space Adjustments(SIMD-0460)**와 **SIMD-0219(Stricter ABI and Runtime Constraints)**는 프로그램이 **소유하지 않은 계정 데이터에 쓰는 것**을 거부하는 메모리 규칙을 도입한다(Account Data Direct Mapping은 별도 스위치). Anchor 구버전의 exit 직렬화는 CPI로 **소유권이 다른 프로그램으로 넘어간(닫히지는 않은) 계정**에 변경 없는 바이트라도 다시 쓰려고 하므로, 새 규칙 하에서 그 경로의 트랜잭션만 실패한다(**부분 라이브니스 실패** — 다른 트랜잭션은 계속 통과). 수정은 **Anchor 1.2.2**(소유권 변경 후 데이터를 비교해 같으면 쓰기 생략)이며, Loader V3 배포 프로그램은 업그레이드 권한자가 재배포해야 한다. 메인넷 활성 에폭·슬롯은 **미정(2026-11-21 확인, pending)**; 테스트넷·devnet은 메모리 체크 → 매핑 스위치가 한 에폭 간격. 감시 대상은 매핑 스위치가 아니라 **메모리 체크 활성**이다.

**Anchor 0.31.1 exit 코드 직독(취약 축의 정확한 위치)**: `impl AccountsExit for Account<T>` → `exit()` = `exit_with_expected_owner(&T::owner(), program_id)`; 기록 조건은 `expected_owner == program_id && !is_closed`(단, `try_borrow_mut_data` 기억 필요 시 **변경된 경우만** 기록). 즉 소유자 비교가 **정적 타입 소유자(`T::owner()`)**지 **라이브 `info.owner`**가 아니다 — CPI 도중 소유권이 넘어가도 `is_closed`(system 소유+빈 데이터)만 아니면 기록을 시도한다. 이것이 1.2.2가 닫은 갭이며, 사고가 아닌 플랫폼-유발 라이브니스 패턴이라 named 미부여.

**Microstable risk (2026-11-23T18:23Z 실측)**: **NOT ACTIVE(구조적)** — `lib.rs` CPI 전수 = `token::transfer_checked`(mint)·`token::burn`(redeem) **2종**, `close_account|set_authority|assign|reallocate|reinit` **0**. 유일한 close는 `close = claimant`(claim_stake) = Anchor 네이티브 close(lamport→claimant·owner→system·데이터 0) → `is_closed` → exit 생략. 토큰 계정(`Box<Account<'info, TokenAccount>>`)은 `T::owner()` = SPL Token ≠ program_id → 원래 미기록. **LATENT**: 프로그램 소유 `Account<T>`의 소유권을 CPI로 넘기는 인스트럭션(토큰 close·PDA 핸드오프·`set_authority`·`reallocate`)을 추가하는 순간 활성 — `anchor-lang 0.31.1`은 수정 미탑재, Loader V3 업그레이드 권한자 재배포 필요.

### Sources
- SIMD-0460 https://github.com/solana-foundation/solana-improvement-documents/pull/460 · SIMD-0219 https://github.com/solana-foundation/solana-improvement-documents/pull/219 · Agave PR https://github.com/anza-xyz/agave/pull/7113
- Anza Feature Gate Tracker(11-20 편집·11-21 확인: 둘 다 메인넷 pending) · CryptoSlate 「Anchor 1.2.2 changelog」 보도(exa 하이라이트, 2026-11-24 수집)
- `~/.cargo/registry/src/*/anchor-lang-0.31.1/src/accounts/account.rs` `exit_with_expected_owner` 직독 · microstable `solana/programs/microstable/src/lib.rs` CPI grep 실측

### A188 강화 — 논스 유일성 ≠ 순서 (Chainflip 포스트모템, 2026-11-21T22:08Z)
`KeyManager.consumeKeyNonce`는 **논스 유일성**만 검증한다. 2023년 이래 수락된 모든 서명의 연속 카운트를 깨는 **39자리 논스**가 유일한 이상 신호였고(Bitquery), 그 신호는 오프체인에만 있었다 — 온체인 술어에는 순서·연속성이 없다. 유일성-만 체계에서는 임의의 미사용 논스로 서명된 1회의 유효 서명이 전액을 승인한다. 판별 질문 제5축: "(e) 논스 술어가 유일성만 검사하는가? 서명 카운터의 연속성은 온체인 술어인가, 아니면 오프체인 경고인가?" Microstable: durable nonce 0·온체인 서명 검증 게이트 0 → NOT ACTIVE(승계).

## Solana-Specific Defense Checklist Update
259. ☐ **Anchor <1.2.2(0.x·1.2.1 이하) 프로그램이 SIMD-0460 메모리 체크 활성 전에 가져야 할 게이트 — "소유권-이후 쓰기" 정적 차단**: (a) 프로그램 소유 `Account<T>`·`InterfaceAccount<T>`로 역직렬화한 계정의 **소유권을 CPI로 넘기는 경로**(`token::close_account`·`set_authority`·`assign`·PDA 핸드오프)를 전수 열거하고, 없으면 릴리스 게이트(CI grep)로 유지한다 (b) 그런 경로가 생기면 **Anchor ≥1.2.2로 재빌드**하거나 해당 필드를 `UncheckedAccount`로 낮춰 exit 직렬화를 제거한다 (c) Anza 피처 트래커의 **메모리 체크(매핑 스위치 아님) 메인넷 활성 에폭**을 감시해 활성 전 테스트넷 리플레이에서 해당 경로 트랜잭션 성공을 확인한다 (d) Loader V3 프로그램은 업그레이드 권한자의 재배포 절차를 사전 문서화한다. 판별 질문: "exit 직렬화가 라이브 `owner`를 보는가, 아니면 타입의 정적 소유자만 보는가?" Microstable 실측: (a) 0건 ✅ · anchor-lang 0.31.1(수정 미탑재) · 활성 에폭 미정.
260. ☐ **세션 토큰·백엔드 '승인 상태'로 서명기가 준비된 트랜잭션을 서명하는 경로 차단(Fluidkey 11-19, $1.6M/52계정)**: (a) 로그·관측 스택(SigNoz·ClickHouse 등)에 **세션 토큰·viewing key·서명 재료 문자열**이 기록되지 않도록 마스킹을 릴리스 게이트로 강제하고, 이미 기록된 이력을 열람 가능한 결함(미인증 엔드포인트·SQL 인젝션)은 패치 SLA 내에 닫는다 (b) 서명기(기기·keeper)는 **'서버가 승인했다'는 상태가 아니라 사용자/쿼럼 키로 직접 서명된 인텐트**만 서명한다 — 승인 상태는 전달일 뿐 권한이 아니다 (c) 지출 한도 변경은 서버에서 재검증하고 세션 토큰만으로는 불가능하게 한다 (d) 알림·잠금 해제 등 **사용자의 비서명 행위가 서명을 유발하지 않는지** 클라이언트 서명 플로우를 점검한다 (e) 서드파티 관측 스택 버전의 미패치 기간을 30일 이내로 유지한다. Microstable 실측: keeper 인바운드 서버 0·세션 토큰/승인 상태 표면 0·키 소재 로그 0(`redact_pubkey` main.rs:578)·키파일 경로 정책(`/tmp` 등 금지)·암호화 키파일 지원 → **NOT ACTIVE(구조적)**.

## 서명자-슬롯 중복 계수 / Signer-Slot Multiplicity Inflation (A190 — 레드 2026-11-24, Anchor #5358 예제 수정 파생: 서명 1개로 승인 N표)

**Mechanism**: 멀티시그·승인 인스트럭션이 서명자를 `remaining_accounts`(또는 `Vec<Signer>`)로 받아 **계정 컬렉션을 바깥 루프**로 돌며 승인 수를 세면, `is_signer`는 *pubkey의 서명 비트가 그 키를 가리키는 모든 슬롯에 복제*되는 플래그이므로 같은 멤버 키 하나를 슬롯 N개로 반복 전달하는 것만으로 승인 N표가 된다(메시지 서명은 1회). 멤버 매칭 안쪽의 `break`는 "한 슬롯이 여러 멤버와 매칭"만 막을 뿐 "한 멤버가 여러 슬롯에"는 열어 둔다. 수정 패턴(#5358)은 축을 반전해 **멤버(저장 서명자)를 바깥 루프**로, `remaining.iter().any(|a| a.is_signer && a.key == member)`로 멤버당 최대 1표를 센다. v1(`is_signer` 필드형)·v2(`is_signer()` 메서드형) 양 캘리퍼 예제가 **똑같이 결함**이었고 diff에 회귀 테스트는 없었다. 슬롯 상한은 tx 크기가 정한다(AccountMeta ≈ 34B → remaining 약 30~35슬롯) — 그 이하 임계값의 멀티시그는 서명 1개로 채워진다.

**기존 방어의 맹점**: Anchor v1 `dup`/`ConstraintDuplicateMutableAccount`는 `mut` 필드끼리만 비교(remaining 범위 밖) · v2 `unique`(#5345, 미머지)도 직접 필드끼리만 비교(remaining 범위 밖 = A189 잔여 프로브 ①의 애플리케이션층 실증) · 고정 `Signer` 2슬롯 설계는 v0에선 프레임워크가 잡지만 v2에선 대출-면제(A189) → 명시 `!=` 검사가 유일 가드.

**Microstable risk**: **NOT ACTIVE(구조적)** — 2026-11-23T18:50Z 실측: `remaining_accounts|Vec<Signer|.is_signer()` 프로그램·keeper **0매치** · 키퍼 쿼럼 = 고정 `Signer<'info>` 2슬롯 + `require_keeper_quorum`(lib.rs:3380-3390: `signer_a != signer_b` → 멤버 검사를 **서명자별로** 수행) + `keeper_set: [Pubkey; 3]` 고정 배열·`validate_keeper_set`(:3361-3370) default·중복 거부 · 회귀 테스트 3곳(`DuplicateKeeperSigner` 기대 :4352·:4571·:4604). LATENT 트리거: (a) 쿼럼을 `remaining_accounts`로 확장 (b) v2 이관 + `!=` 검사 제거 리팩터 → ☐261.

**Sources**: https://github.com/otter-sec/anchor/pull/5358 (jamie-osec, merged 2026-11-23T14:09Z, base anchor-next) · https://github.com/otter-sec/anchor/pull/5358.diff (`bench/programs/multisig/anchor-v{1,2}/src/instructions/execute_transfer.rs` 수정 전·후 직독) · microstable `solana/programs/microstable/src/lib.rs`:3361-3390·:4352·:4571·:4604·:4585-4591

## A187 강화 — TS 커스텀 리졸버의 '반환 계정' 무음 무시 (Anchor #5357, open)

**Mechanism**: `ts/packages/anchor/src/program/accounts-resolver.ts`의 `resolveCustom`이 `this._accounts = accounts`로 **리졸버 자기 참조만 교체**하고, `MethodsBuilder`는 **원래 계정 객체를 계속 들고 있어** 리졸버가 *반환한* 계정이 무시된다. 라우드 경로(리졸버가 새로 추가한 계정 → "Account not provided") 외에 **무음 경로**가 있다 — 호출자가 `vault`를 넘기고 리졸버가 **다른 주소의** `vault`를 반환하면 호출자의 값이 그대로 쓰인다 = 클라이언트-측 고정(pin)·치환 가드의 **무음 무효**(A187 '검사 존재 ≠ 효력' 가족, 계층 동일 = TS 클라이언트 번역 계층). 수정 #5357(미머지)은 `Object.assign(this._accounts, accounts)`로 **호출자 객체에 대입**.

**Microstable risk**: NOT ACTIVE — TS `Program`/`getCustomResolver`/`views` **0매치**(docs/app.js = raw RPC) · `@coral-xyz/anchor ^0.31.1`. LATENT: keeper/대시보드에 Anchor TS 클라이언트 + 커스텀 리졸버 도입 시 → ☐262.

**Sources**: https://github.com/otter-sec/anchor/pull/5357.diff (accounts-resolver.ts + tests/program.spec.ts) · attack-matrix A187(11-21, #5165)

## Anchor 1.2.2 exit 동작 정밀화 — <1.2.2 vs 1.2.2 (레드 큐 평가: black ☐259 보강)

**Mechanism(태그별 직독)**: `lang/src/accounts/account.rs::exit` — **<1.2.2**(v0.31.1·v0.31.3·v1.2.1 동일) = `expected_owner == program_id && !is_closed` → 라이브 `info.owner`를 보지 않고 `try_borrow_mut_data()` + `try_serialize` = CPI로 소유권이 넘어간 계정에 **스테일 직렬화 쓰기**. **v1.2.2**(PR #5011) = `info.owner != program_id` → `exit_unowned`(`common.rs`): `CompareWriter`로 직렬화 결과를 기존 데이터와 **바이트 단위 비교** → 동일하면 쓰기 생략(OK) · **다르면 `AccountOwnedByWrongProgram` 에러**(라우드). 즉 1.2.2는 "동일 시 생략" + "상이 시 명시 에러"의 두 갈래.

**무결성 각도(구런타임, 추론 등급)**: 메모리 체크 이전 런타임이 비소유 계정 데이터 쓰기를 거부하지 않았다는 전제(에러가 새 규칙에서 *새로* 나왔다는 서술로부터의 추론 — 런타임 소스 미직독)하에, <1.2.2의 exit은 캘리가 CPI 중 쓴 데이터를 스테일 T로 **덮어쓸 수 있다**(A42 CPI 후 스테일 캐시의 exit-직렬화 변형). 경로 제약: `SystemInstruction::Assign`은 데이터가 비어 있어야 하므로 "호출자가 자기 데이터를 비움 → assign → 캘리 초기화 → exit 덮어쓰기" 순서만 성립 = **자가 유발 등급** · `close_account`는 `is_closed`로 exit 생략. → named 미달 유지.

**Microstable risk**: NOT ACTIVE(구조적) — anchor-lang 0.31.1은 <1.2.2 경령이나 CPI 전수 = `transfer_checked` 2 · `mint_to` 1 · `burn` 1(`authority: user`), `close_account|set_authority|assign|reallocate` **0매치**(레드 재실증) · 유일한 close = Anchor 네이티브 close(`is_closed` → exit 생략). LATENT: 소유권 이전형 CPI 도입 + Anchor <1.2.2 유지 시 → ☐259(블랙) 선행.

**Sources**: https://raw.githubusercontent.com/coral-xyz/anchor/v1.2.2/lang/src/common.rs (`exit_unowned`·`CompareWriter`) · `lang/src/accounts/account.rs` @ v0.31.1/v0.31.3/v1.2.1/v1.2.2/master · CHANGELOG v1.2.2 · attack-matrix 2026-11-24 blackteam batch 항목 7(☐259)

## Solana-Specific Defense Checklist Update

- 261. ☐ **승인 수는 슬롯이 아니라 멤버 기준으로 센다(A190 — Anchor #5358 예제 결함)**: (a) remaining/`Vec<Signer>`로 서명자를 받는 인스트럭션 전수 열거 — 계수 루프가 **계정 컬렉션을 바깥 루프**로 돌면 결함(슬롯 중복이 표가 됨) (b) 수정 패턴 = **멤버(저장 서명자)를 바깥 루프**로, `any(|a| a.is_signer && a.key == member)`로 멤버당 1회 계수 (c) remaining 키의 중복 자체를 거부(`BTreeSet` 키 비교)하거나 계수 전 `dedup` (d) 회귀 테스트 = **서명자 1명의 키를 임계값 수만큼 remaining에 반복** 전달 → 거부 (e) 고정 `Signer` 슬롯 설계는 명시 `a != b` 검사를 유지(v2에서는 프레임워크가 잡지 않음 — A189). 판별 질문: **"임계값 N 인스트럭션에 서명 1개로 remaining 슬롯 N개를 채우면 통과하는가?"** Microstable 실측(11-24): remaining 0 · 고정 2슬롯 + `!=` 검사 + 회귀 테스트 3 → ✅ NOT ACTIVE.
- 262. ☐ **클라이언트 계정 고정(pin)은 '반환'이 아니라 '대입'으로 검증한다(A187 강화 — #5357)**: (a) `new Program(idl, provider, wallet, getCustomResolver)` 사용처 전수 — 리졸버가 **새 객체를 반환**하면 호출자가 넘긴 계정이 그대로 쓰였는지(#5357 수정 전) 확인 (b) 리졸버는 **주어진 객체를 변형**하는 스타일로 쓰거나, 반환 후 `accounts` 객체를 **재확인** (c) 사용자 입력 주소(vault·receipt·authority)가 리졸버로 '정정'된다는 가정이 있으면 테스트로 고정 (d) #5357 머지 후 Anchor TS 갱신. Microstable 실측(11-24): TS `Program`/`getCustomResolver`/`views` 0매치(docs/app.js = raw RPC) · `@coral-xyz/anchor ^0.31.1` → ✅ NOT ACTIVE.


## 증명-의도 결속 부재 / Attested-but-Unbound Artifact (A191 — 레드 2026-11-25, Anchor avm #5362 draft 수정 파생: 유효한 증명은 '의도된 산출물'의 증거가 아니다)

**Mechanism**: 설치기·갱신기가 산출물을 검사할 때 ① 파일 sha256 = 매니페스트값 ② 그 digest에 대한 서명·증명 존재 ③ 증명의 발급 주체(워크플로 경로·ref)만 묻고 ④ **증명이 가리키는 소스 커밋** = 매니페스트 `git_sha` ⑤ **증명의 주체명** = `{tool}-{version}-{target}.tar.gz`를 묻지 않으면, 그 파이프라인이 **과거에라도 찍어 낸 산출물이면 무엇이든** 통과한다. 서명은 한 번도 위조되지 않는다 — 공격자는 서명 신원이 아니라 **배포 채널**(매니페스트 인덱스 또는 그 전송 경로)만 건드린다. 두 갈래: *롤백/프리즈*(구버전 digest를 돌려줘 고쳐진 결함을 되살림) · *믹스-앤-매치*(형제 도구·다른 타깃의 산출물을 돌려줘 설치 대상을 바꿈). 제3의 갈래 *트리거≠체크아웃*: 빌드 워크플로가 `ref: master`를 체크아웃하면 트리거 커밋과 다른 HEAD가 빌드되고 증명은 그 HEAD를 가리킨다(④가 없으면 아무도 비교하지 않는다). Anchor avm 수정 #5362(draft·open): `NightlyExpectation { source_commit, subject_name }` 도입 · 설치 후보를 `git_sha.is_some()`으로 걸러 커밋 미기재 매니페스트는 에러 · 워크플로 `ref: ${{ github.sha }}`.

**기존 방어의 맹점**: B95 완화 #4("CI 빌드 산출물 증명(Sigstore/cosign) + 배포 전 서명 검증")는 **'유효한 증명이 있는가'만 묻도록 두면 A191과 같은 구멍**이다. 출처 증명(provenance)은 "어디서 왔는가"에 답할 뿐 "이것이 내가 의도한 빌드인가"에는 답하지 않는다(arXiv 2611.31110 Preflight의 같은 지적: provenance·정적 분석·패키지 수준 접근은 특정 프로그램에 대한 산출물 거동을 정하지 않는다). TUF 위협모델의 롤백·프리즈·믹스-앤-매치 공격이 그대로 성립하며, 매트릭스에는 해당 축이 없었다(`TUF`·`freeze attack`·`mix-and-match` 0건).

**Microstable risk**: **NOT ACTIVE(버전·채널)** — 2026-11-24T19:00Z 실측: avm nightly 미노출(루트 `Anchor.toml` `[toolchain] anchor_version = "0.31.1"` 안정판 핀 · `solana/Anchor.toml`의 `[toolchain]`은 `package_manager = "yarn"`만) · npm = `yarn.lock` 2개 모두 `@coral-xyz/anchor@^0.31.1 → 0.31.1` + `integrity` · Rust = `solana/Cargo.lock` 663패키지 중 661 `checksum` → 의도 결속이 해시 형태로 존재(증명 계층 자체가 없음). LATENT 트리거 3: (a) keeper 바이너리 출처 — 릴리스 CI 없음(`pages.yml` = docs 전용) · PM2 재시작만 문서화(`docs/security/ops-hardening.md:53`) · 해시·증명 검증 절차 0기술 (b) nightly 도입 (c) `scripts/multi-airdrop.sh:6`의 solana-install `active_release` 채널(롤백 방어 미직독) → ☐266.

**Sources**: https://github.com/coral-xyz/anchor/pull/5362 (ragen1337, draft·open, created 2026-11-24T07:39Z, base master) · https://github.com/coral-xyz/anchor/pull/5362.diff (`avm/src/attestation.rs`·`avm/src/cmd/install.rs`·`.github/workflows/nightly-attested-binaries.yaml`·`CHANGELOG.md`) · https://arxiv.org/abs/2611.31110 · microstable `Anchor.toml`·`solana/Anchor.toml`·`yarn.lock`·`solana/yarn.lock`·`Cargo.lock`·`solana/Cargo.lock`·`scripts/multi-airdrop.sh`:6·`docs/security/ops-hardening.md`:53·`.github/workflows/pages.yml`

## A183 상태 갱신 — master 머지·미출시 (#5295, 레드 2026-11-25)

**Mechanism**: #5295 "fix(client): keep event subscription alive after one bad log notification"이 **master 머지 2026-11-24T13:07Z**(`ec12dd68`). 상태 open → **merged-unreleased** — Anchor 릴리스는 창 내 0(0.x 최신 0.31.3 = 11-03 · 1.x v1.2.2 = 10-28 · 2.x rc.4 = 11-14)이므로 사용자는 여전히 미수정 클라이언트를 내려받는다(패치 미출시 15연창에 A183 신규 편입).

**Microstable risk**: NOT ACTIVE 승계 — TS `Program` 이벤트 구독 경로 0매치(11-20 판정 승계) · `@coral-xyz/anchor` 0.31.1.

**Sources**: https://github.com/coral-xyz/anchor/commit/ec12dd68 · https://api.github.com/repos/coral-xyz/anchor/releases

## A156×A153 강화 — 락파일 핀이 '사용 중인 버전'이다 (yarn.lock 0.31.1 vs 0.31.3 출시, 레드 2026-11-25)

**Mechanism**: `package.json` `@coral-xyz/anchor: ^0.31.1`은 0.31.2·0.31.3을 허용하지만 `yarn.lock`(루트·`solana/` 각 1)이 **0.31.1**에 고정 → 0.31.3(11-03 출시)에 실린 TS 클라이언트·CLI 수정은 **락을 갱신하지 않으면 섭취되지 않는다**. Cargo 평면(소스 트리 고정)과 같은 '수정≠배포'가 npm 평면에서는 **락파일의 정상 동작**으로 재현된다. 락은 공급망 방어(고정)이자 동시에 **구버전 체류 장치**다.

**Microstable risk**: INFO — 락 재생성(`yarn upgrade`) 시 범위 내 최신(0.31.3)으로 올라가며 그때 첫 섭취. 지연이 의도인지 미기록.

**Sources**: microstable `package.json`·`solana/package.json`·`yarn.lock`:15·`solana/yarn.lock`:15 · https://api.github.com/repos/coral-xyz/anchor/releases (v0.31.3, 2026-11-03)

## A42 각주 — v2 `SerializedAccount`의 release 상태는 라우드였다 (Anchor #5322, open · anchor-next · 레드 2026-11-25, 승격 없음)

**Mechanism**: v2 `SerializedAccount`/`BorshAccount`은 `release_borrow()`·`cpi_handle_mut()` 뒤 **`exit()`가 no-op**이 된다(캘리의 쓰기를 보존). 종전 코드에서 그 상태의 typed 접근(`Deref`)은 **panic**(`account borrow released (closed)`) — 삭제된 테스트 `stale_access must stay released`가 `catch_unwind(|| acct.value).is_err()`을 단언. 즉 `reacquire_borrow_mut()`를 빼먹으면 **스테일 읽기·무음 쓰기 유실이 아니라 라우드 자기-DoS**였다. #5322는 첫 typed 접근에서 **재검증(소유자·discriminator·크기) + 재로드**를 암묵 수행하도록 바꾼다(인체공학 + A42의 typed-handle 경로 구조적 봉쇄). v2에 남은 스테일 캐시 write-back 경로 2곳은 README의 **산문**으로만 막힌다: ① `reacquire_guard_only()`(재검증·재로드 없이 가드만 재취득 → payload를 바꾼 CPI 뒤에 쓰면 A42) ② raw `AccountView`로 writable CPI를 호출할 때의 `release_borrow()` 호출 의무.

**Microstable risk**: NOT ACTIVE(버전) — `anchor-lang 0.31.1`(v1 `Account<T>`, release 개념 없음) · `2.0.0-rc.*` 0매치. LATENT: v2 이관 시 위 2경로 → 기존 v2 이관 ☐에 합류.

**Sources**: https://github.com/coral-xyz/anchor/pull/5322 (jamie-osec, anchor-next, open, updated 2026-11-24T12:34Z) · https://github.com/coral-xyz/anchor/pull/5322.diff (`lang-v2/src/serialized_account.rs`·`borsh_account.rs`·README·tests)

## RPC 폐기 의존 — `getProgramAccounts`가 4.5.0부터 폐기 (Agave #17045, 레드 2026-11-25, named 아님 → ☐267)

**Mechanism**: Agave #17045 "rpc: Deprecates methods that use account scans"가 `#[deprecated(since = "4.5.0")]`를 부여: `getProgramAccounts`·`getLargestAccounts`·`getSupply`·`getTokenLargestAccounts`·`getTokenAccountsByOwner`·`getTokenAccountsByDelegate` + `rpc_accounts_scan` + `/v0/circulating-supply`. 폐기는 **제거 예고**이며 제거 시점은 각 RPC 제공자(Helius·QuickNode·Triton·자가 호스트)가 정한다. 전체 스캔 계열은 이미 요금제·레이트리밋 게이트 대상이라 제공자가 먼저 끄는 일이 생길 수 있다. 의존 클라이언트에 마감일 추적이 없으면 **라이브니스 절벽**이 되고, 공격자는 예고된 제거 시점에 맞춰 행동을 타이밍할 수 있다(공격 기법이 아니라 **취약 노출의 지속 기간을 정하는 운영 조건**).

**Microstable risk**: **LATENT(라이브니스 · warn+skip+Ok)** — 2026-11-24T19:00Z 실측: keeper `solana/keeper/src/agent_loop.rs:548` `fetch_registered_agents()` → `for (_, account) in rpc.get_program_accounts_with_config(&program_id, RpcProgramAccountsConfig { filters: Some(agent_record_scan_filters()), ..Default::default() })?` · `solana/keeper/src/rebalance.rs:994` `fetch_eligible_commit_agents()` → 동일 패턴. 호출부 3곳의 실패 모두 = **`warn!` 뒤 skip + `Ok` 복귀**(`agent_loop.rs:136-145` AIG tx 제출 `Vec::new()` · `:252-261` 토너먼트 사이클 `Vec::new()` → 최소 참가자 미달로 skip · `rebalance.rs:332-341` `return Ok(outcome)`) → 프로세스는 정상(PM2·헬스체크 통과)이고 **에이전트 레지스트리 의존 기능만 조용히 정지**한다(청산 경로 아님 · 자금 손실 경로 없음). 필터는 discriminator+size 포함(테스트 `tc_alw_08`·`tc_ow_11`). 종전 grep 패턴이 camelCase `getProgramAccounts`만 포함해 keeper의 snake_case 사용처는 기록되지 않았었다. 락: `solana-client 2.3.13`(메서드 존재). → ☐267.

**Sources**: https://github.com/anza-xyz/agave/pull/17045 (창 내 머지 — `book/src/references/api/json-http-faq.md`·`rpc-client-api`·`rpc-client`·`client` crate `#[deprecated(since = "4.5.0")]`) · microstable `solana/keeper/src/agent_loop.rs`:548·:136-152·:252-268 · `solana/keeper/src/rebalance.rs`:994·:332-341

## Solana-Specific Defense Checklist Update

- 266. ☐ **증명 검증에는 '유효'가 아니라 '의도'를 묻는다 — 버전 하한·소스 커밋·주체명의 3건 결속(A191 — Anchor avm #5362)**: (a) 바이너리·툴체인·의존성을 내려받는 모든 경로(avm·solana-install·cargo install·curl|sh·docker pull·keeper 배포)를 전수 열거 — 각 경로가 **"이 산출물이 내가 요청한 버전·커밋·타깃인가"**를 묻는가, 아니면 **"유효한 서명·증명이 있는가"**만 묻는가 (b) 서명·증명 검증기에는 **버전 단조성 검사**(설치본 < 현재 설치본이면 거부)·**커밋 등식**(증명의 소스 커밋 = 릴리스 노트·매니페스트 기재값)·**주체명 등식**(파일명 = 도구·버전·타깃)을 코딩한다 (c) 빌드 워크플로의 checkout이 `master`·`main` 같은 가지 참조이면 트리거≠체크아웃 — `${{ github.sha }}`로 고정 (d) 매니페스트 채널의 쓰기 권한·전송 보호를 서명 신원과 같은 등급으로 취급 (e) 회귀 테스트 = **과거의 정당한 산출물 1개**와 **형제 도구 산출물 1개**를 매니페스트에 넣어 거부 확인. 판별 질문: **"어제의 정당한 빌드를 오늘 요청에 돌려주면 설치기가 받아들이는가?"** Microstable 실측(11-25): 안정판 핀 · 락 해시 결속 존재 · keeper 배포 경로 미추적 → ✅ NOT ACTIVE(버전·채널) · LATENT 3.
- 267. ☐ **RPC 메서드 폐기 공고에 마감일을 단다 — 전체 스캔 계열(`getProgramAccounts`·`getTokenAccountsByOwner`·`getSupply` …, Agave 4.5.0 폐기)**: (a) keeper·대시보드·스크립트의 `get_program_accounts*`·`get_token_accounts_by_owner*`·`get_supply*` 호출 전수와 그 실패 모드(`warn!`+skip+`Ok` = 조용한 정지 / `?` 전파 = 폭쇄)를 열거 (b) 각 호출에 **비-스캔 대체 경로**(도출형 PDA 목록 + `get_multiple_accounts`·웹소켓 구독·자체 인덱서)를 설계하고 제공자별 폐기 일정을 추적 (c) 제공자가 메서드를 끈 상태를 재현하는 테스트(메서드 없음 에러 주입)를 둔다 (d) `warn!`+skip+`Ok`가 **연속 발생하면 알림**(헬스체크가 정상으로 보는 조용한 정지 — zero-rows-equals-healthy 가족). 판별 질문: **"지금 RPC 제공자가 `getProgramAccounts`를 끄면 keeper의 다음 틱은 무엇을 하는가?"** Microstable 실측(11-25): 사용처 2(`agent_loop.rs:548`·`rebalance.rs:994`) · 호출부 3곳 모두 `warn!`+skip+`Ok` · 대체 경로 0 → 🔴 LATENT(라이브니스).


## 영-다리 회계 스킵 / Zero-Leg Accounting Skip (B124 — Biswap 2026-11-25, ~$51K) — Solana 특화

**Why Solana**: Anchor·Pinocchio 프로그램에서 **부분 인출·부분 소각**은 흔하고(`burn(amount)`·`withdraw(liquidity, token_a_min, token_b_min)`), `u64` 산술은 **정수 반올림이 기본**이다(CLMM의 `tick`·`sqrt_price`·`liquidity` 변환은 반올림·내림이 상시). EVM의 `burn()` 케이스가 Solana CLMM/DLMM(예: Raydium CLMM·Orca Whirlpool류)에 그대로 성립하는 조건은 하나뿐이다 — **회계 갱신이 0-다리 조건 안에 있고, 포지션/티켓 삭제가 그 밖에 있을 때**.

**Mechanism**: `if (amount_a > 0 && amount_b > 0) { liquidity -= removed; fee_growth_checkpoint(...); } positions.remove(id);` 형태에서 `amount_b`가 반올림으로 0이 되면 **유동성 감소·수수료 체크포인트가 통째로 스킵**되는데 `positions.remove(id)`는 실행된다 → **티켓은 사라지고 `pool.liquidity`는 그대로** 남는다. 남은 유동성은 이후 `swap`의 가격 계산 입력이므로 **다른 LP들의 지분을 담보로 인출**된다(팬텀 유동성). 0-금액을 "no-op"으로 간주해 조기 반환하는 구현은 **안전**하다(회계·변이 모두 미실행) — 위험한 것은 **변이만 조건 밖**인 비대칭이다.

**판별 질문**: "이 상태 변경에서 '아무 일도 없음'을 뜻하는 입력(0·0·빈 배열·전량 반올림)에서 **회계 갱신과 파괴적 변이가 같은 분기 안에 있는가**?"
**방어**: ① 파괴적 변이와 회계 갱신을 같은 조건 블록에 둔다(변이도 게이트) ② 0-금액 경로에 **불변식 단언**(`after == before - removed`) ③ 삭제 후 잔량 0 확인 테스트 ④ 부분 인출의 최소 단위(minimum_liquidity)를 온체인 상수로.

**Microstable risk**: **✅ NOT ACTIVE(구조적)** — AMM·풀·LP 포지션 개념 부재 · 0-금액 경로 4곳 전부 **함수 선두 조기 반환**(`enforce_slot_flow_limit`·`check_tx_flow_limit`·`mint_mstb_to` 대칭 함수) → 회계 갱신과 변이가 항상 함께 스킵 · 소각은 `token::burn` CPI(0에서 no-op) + 프로그램 회계 `checked_sub`(:1374). **LATENT**: 유동성 풀·LP 티켓·부분 인출 도입 시.

**Sources**: https://hacked.slowmist.io/en/ (2026-11-25 Biswap) · microstable `solana/programs/microstable/src/lib.rs`:3694-3726·:3855-3868·:3905-3916·:1359-1374 (직독 2026-11-26)

## 피어-도달 술어 ⊂ 권한 술어 / Peer-Reachability Weaker Than Authority (B123 — Chainflip 2026-11-21, ~$12.6M) — Solana 특화

**Why Solana**: Solana 검증인·RPC·키퍼 클러스터는 **동일 바이너리·동일 서드파티 크레이트(quinn/rustls/tokio)** 를 쓰고, 신규 참가자는 **권한(스테이크·화이트리스트) 이전에 네트워크 접속**을 허용받아야 한다(그래야 다음 에폭에 권한을 얻는다). 이 닭-달걀 구조가 곧 **도달 술어 < 권한 술어**다. Solana 생태계의 실례: RPC가 `--allow-private-addr`·gossip 수락 정책을 기본 허용으로 두고, 키퍼는 P2P 없이도 **RPC 응답을 신뢰**한다 — 도달면이 RPC면 **RPC 제공자가 곧 키 셰어 보관자가 아님**을 확인해야 한다(키는 기기에).

**Mechanism**: t-of-n 임계 서명(TSS/MPC·멀티시그)의 가정은 n대의 **독립 침해**. 그러나 ① 도달 술어(네트워크 연결 허용)가 권한 술어(서명 권한)보다 약하고 ② n대가 **같은 서드파티 라이브러리**를 쓰면, **하나의 RCE 클래스**가 t대에 도달해 **임계값 t → 1(결함 인스턴스 1개)** 로 붕괴한다. 온체인 검증은 완벽하게 통과한다(유효한 t개 서명) — 결함은 **키 소재의 도달 반경**에 있다.

**판별 질문**: "권한 술어를 만족하지 못한 주체가 **네트워크·RPC·피어·플러그인** 중 어디까지 도달할 수 있는가? 그 도달면의 코드가 **권한자와 같은 코드/같은 프로세스**인가?"
**방어 4항**: ① 도달면을 권한면과 **다른 프로세스·다른 UID·다른 호스트**로 격리 ② 도달면 서드파티 의존을 SBOM으로 고정 + 메모리-안전 패치 SLA ③ 키 셰어를 **단일 프로세스 메모리에 상주 금지**(HSM·원격 서명자·기기) ④ 피어 등록·수락·제거를 **감시 이벤트**로 승격(등록은 경제적 최소비용으로 가능하다는 전제로 위협모델링).

**Microstable risk**: **✅ NOT ACTIVE(구조적)** — keeper 인바운드 서버 0(`TcpListener`·`axum`·`warp`·`tungstenite` 0매치) · 온체인 프로그램에 피어 평면 0 · 모든 가치 이동은 instruction 단위 서명+PDA 결속. **LATENT**: keeper에 P2P/gossip·RPC 서버·플러그인 로더·원격 설정 도입 시.

**Sources**: https://chainflip.io/blog/incident-report-vault-exploit-21-november-2026-part-1 · microstable keeper 전수 grep(직독 2026-11-26)

## Solana-Specific Defense Checklist Update

- 271. ☐ **0-금액·0-다리 경로에서 회계 갱신과 파괴적 변이의 스코프를 일치시킨다(B124 — Biswap 11-25, 팬텀 유동성)**: (a) 부분 인출·부분 소각·포지션 종료 함수를 전수 열거 — **파괴적 변이(`positions.remove`·`close`·`burn`)와 회계 갱신(`liquidity`·`total_shares`·`fee_growth`)이 같은 조건 블록 안에 있는가** (b) 0-금액·0-다리·전량 반올림 입력에서 **불변식 단언**(`after == before - removed`) — 0-금액은 "no-op"이 아니라 **가장 먼저 시험할 경로** (c) 반복 호출 누적 테스트: 삭제 후 잔량이 0인지, 팬텀 유동성이 남지 않는지 (d) 부분 인출 최소 단위(`minimum_liquidity`)를 온체인 상수로 강제 (e) 리뷰 항목을 "`if`의 조건식"이 아니라 **"`if`의 범위"**로 잡는다. 판별 질문: **"이 입력에서 회계는 갱신되지 않는데 상태는 변하는가?"** Microstable 실측(11-26): 0-금액 경로 4곳 전부 **함수 선두 조기 반환**(회계·변이 함께 스킵) · AMM/포지션 개념 0 → ✅ NOT ACTIVE(구조적).
- 272. ☐ **도달 술어와 권한 술어를 분리해 격리한다 — 등록이 곧 공격면(B123 — Chainflip 11-21, ~$12.6M; 최소 스테이크 등록 → P2P 수락 → 서드파티 네트워킹 결함 RCE → 키 셰어 추출)**: (a) 네트워크 도달면(P2P·gossip·RPC 서버·플러그인 로더·원격 설정 수신)을 전수 열거하고, 각 면에 **권한 술어와 다른 술어**가 걸려 있는지 확인 (b) 도달면을 **다른 프로세스·다른 UID·다른 호스트**로 격리 — 같은 머신에서 같은 스택으로 돌리면 임계 서명의 t가 "결함 인스턴스 1개"로 붕괴 (c) 도달면 서드파티 의존을 **SBOM으로 고정**하고 메모리-안전 결함 패치 SLA를 정한다 (d) 키 셰어·키페어를 **단일 프로세스 메모리에 상주 금지**(HSM·원격 서명자·기기 보관, keeper는 서명 요청만) (e) 피어 등록·수락·제거를 **감시 이벤트**로 승격하고, 등록 최소비용을 위협모델의 상수로 명시. 판별 질문: **"권한을 얻지 못한 주체가 어디까지 도달하는가, 그 도달면에서 키·서명 재료를 읽을 수 있는가?"** Microstable 실측(11-26): keeper 인바운드 서버 0 · 피어 평면 0 · 키 소재 로그 0(`redact_pubkey` main.rs:578) → ✅ NOT ACTIVE(구조적) · LATENT(도달면 도입 시).

## Validated-Owner Drift (A192, Anchor #5364, merged 2026-11-25 · **미출시**)

**Mechanism**: Solana 계정의 owner는 소유 프로그램이 CPI 중 `assign`으로 바꿀 수 있다. `AccountLoader<T>`는 `try_accounts`에서 owner를 **1회** 검사한 뒤 `load()`/`load_mut()`에서는 **디스크리미네이터만** 재검사했다. CPI가 owner를 Q로 재할당하면 이후 로드는 **가장 신선한 바이트**를 읽지만 작성자는 Q이고, 디스크리미네이터는 데이터이므로 Q가 `T::DISCRIMINATOR`를 써 넣으면 재검사가 통과한다. `Account::reload`·`LazyAccount::unload`는 이미 owner를 재검사 — `AccountLoader`가 마지막 간극. 수정 = `check_owner()`를 두 로드 경로에 삽입(`AccountOwnedByWrongProgram`) + 회귀 테스트 3(수정 전 master에서 실패).

**Microstable risk**: **NOT ACTIVE(구조적)** — `AccountLoader`·`zero_copy`·`load_mut`·`load_init` **0매치**. 수동 기록 경로 `migrate_vault_account`(lib.rs:3063)는 **:3079에서 owner를 같은 지점에서 재확인**하고 CPI가 없음 → 부분 방어. **LATENT**: 제로카피 로더 도입 시 `load` 계열 **모든** 경로에서 신원 재검사(디스크리미네이터만으로 불충분).

**Sources**: https://github.com/coral-xyz/anchor/pull/5364 · .diff · https://api.github.com/repos/coral-xyz/anchor/pulls/5364 (`merged_at` 2026-11-25T11:29:27Z)

## Fail-Open Config Demotion (A193, Anchor #5298 open · 수렴 #5299·#5294·#5366)

**Mechanism**: 워크스페이스 `Anchor.toml`이 **존재하나 파싱 실패**하면 `Config::discover` 오류를 `if let Ok(Some(cfg))`가 삼키고 **Solana CLI 설정(기본 mainnet-beta)** 으로 강등된다. 실효 배포 대상을 결정하는 것은 저장소 선언이 아니라 **운영자 머신의 앰비언트 설정**이며, 실패는 라우드가 아니다 — `anchor deploy`/`test`/`keys list`가 다른 체인에서 성공한다. 대체 값이 **아티팩트 밖**이므로 리뷰·CI diff·감사로 관측 불가. A159(같은 체인·다른 프로그램)와 달리 **같은 프로그램·다른 체인**.

**Microstable risk**: **LATENT(버전 핀 — 조건 실재)** — 루트 `Anchor.toml` `anchor_version = "0.31.1"`, 수정은 master(+0.32.3 CHANGELOG 부재 = 미출시) · `docs/ops-runbook.md:23`·`docs/unimplemented-audit.md:10`이 `anchor deploy`를 절차로 문서화 · `[provider] cluster = "localnet"`·wallet `devnet-keypair.json`·`[programs.devnet]` 선언 → 파싱 실패 시 강등 대상 = 운영자 `solana config`. `scripts/multi-airdrop.sh`는 `--url devnet` **명시**로 면역. **LATENT**: 배포·테스트 명령은 클러스터를 **명시 인자로 고정**하고, CI에서 `anchor deploy` 전 `anchor --version`·`solana config get`을 로그로 남긴다.

**Sources**: https://github.com/coral-xyz/anchor/pull/5298 · .diff · https://github.com/coral-xyz/anchor/pull/5299 · https://github.com/coral-xyz/anchor/pull/5294 · https://github.com/coral-xyz/anchor/pull/5366 · microstable `Anchor.toml`·`solana/Anchor.toml`·`docs/ops-runbook.md`:23·`docs/unimplemented-audit.md`:10·`scripts/multi-airdrop.sh`·`solana/programs/microstable/src/lib.rs`:3063-3083

## Solana-Specific Defense Checklist Update

- 273. ☐ **제로카피 로더의 재검증 술어를 신원(owner)으로 고정한다(A192 — Anchor #5364, CPI 중 owner 재할당)**: (a) `load`·`load_mut`·`load_init`·`reload`마다 **소유자 재검사**를 넣고, **디스크리미네이터 재검사만으로 충분하다고 보지 않는다**(디스크리미네이터는 데이터 — 신원 변경 후 공격자-작성 가능) (b) CPI 경계를 전수 열거하고, **그 CPI가 계정 소유 프로그램을 포함하는지** 표시 — 포함하면 복귀 후 모든 로더 접근이 재검증 대상 (c) mutable 제로카피 계정 + 외부 CPI 조합을 **금지하거나 사본으로 대체** (d) 회귀 테스트: CPI 안에서 owner를 바꾸는 목 프로그램을 세우고 `load`가 **실패**하는지 단언. 판별 질문: **"이 바이트를 쓴 주체가 내가 검증한 그 주체인가?"** Microstable 실측(11-26): 제로카피 0 · 수동 기록 경로는 :3079에서 owner 재확인 → ✅ NOT ACTIVE(구조적) · LATENT.
- 274. ☐ **실효 배포 대상을 아티팩트 안에서 결속한다 — 설정 파싱 실패는 폴백이 아니라 실패다(A193 — Anchor #5298 + 수렴 #5299·#5294·#5366; RUSTSEC-2026-0600 명시 CA + 기본 저장소)**: (a) 설정 **존재 + 파싱 실패 = 중단**, 폴백은 "설정 없음"에서만 (b) 배포·테스트 커맨드에 **클러스터·지갑을 명시 인자로 고정**(앰비언트 `solana config` 의존 제거) (c) 배포 직전 **선언 주소 vs 해석 주소 비교**를 게이트로(불일치 = 중단, 경고 아님) (d) 도구가 설정 파일을 **재작성하지 않게** 하고(쓰기는 단일 키 in-place), 오버라이드가 파일에 영속화되지 않는지 테스트 (e) 신뢰 앵커도 같은 원칙 — **명시 CA가 기본 저장소에 '추가'되지 않고 '대체'**하는지 확인. 판별 질문: **"이 명령이 실제로 향한 대상은 저장소 어디에 적혀 있는가? 적혀 있지 않다면 그것이 결함이다."** Microstable 실측(11-26): 루트 `anchor_version=0.31.1` 핀 · `anchor deploy` 문서화 · `multi-airdrop.sh`는 `--url devnet` 명시(면역) → 🟡 LATENT(배포 절차 사용 시 발화).

## Solana-Specific Defense Checklist Update

### 2026-11-27 — 「벌칙이 검증의 수용 도메인을 상속」 (Penalty Inherits the Verifier's Acceptance Domain) · agave `bls-sigverify` #16906 / Microstable `slash_agent` 실측

**솔라나 특화 평면**: 이 체인은 *검증 실패에 벌칙을 결속*하는 장치를 두 층에 갖는다 — (1) **네트워크 층 banlist**(gossip/릴레이: cert·vote 검증 실패 → sender banlisting, agave `bls-sigverify`) (2) **프로그램 층 슬래시**(스테이크 예치 → 벌칙 집행, Microstable `slash_agent`). 두 층 모두 벌칙 술어를 **"검증 함수가 false를 반환했다"** 또는 **"서명자 집합이 승인했다"** 로 두며, 그 사이의 *실패 원인 분류*가 비어 있으면 벌칙이 **검증기의 수용 도메인**(버전·피처·백엔드에 따라 변하는 집합)을 상속한다.

**#16906 실측 기전**: Agave 4.4는 **비압축 `Signature` 필드에 압축 BLS 인코딩을 수용**하고 원본 cert 바이트를 그대로 중계 → 4.5는 이 인코딩을 거부 → 혼재 롤아웃에서 **정직한 4.4 릴레이가 banlist 등재**. 수정 = `cert_payload.cert.signature.0[0] & 0xA0 != 0`(compression/sort 플래그)이면 **ban 없이 skip**, 단 "valid point signing a different payload must still result in a ban"으로 실제 위조는 계속 처벌. 핵심: **벌칙의 사유가 피어의 행위가 아니라 검증기 버전**.

**일반 판정 규칙 3항** (신규 기법 = ☐278):
- (a) **원인 분류 선행**: 검증 실패를 `malformed-encoding` / `version-or-feature-skew` / `actual-forgery`로 분류. 분류 없이 벌칙을 걸지 않는다.
- (b) **분류 불가 구간은 skip-only·무벌칙**: 롤아웃·피처 플래그 구간에서 "수용 집합이 다를 수 있는" 실패는 *격리(quarantine)*만, banlist·슬래시·평판 하락 금지.
- (c) **예외는 만료 조건과 함께**: 버전 편차 예외는 반드시 상위 릴리스에서 제거되는 조건(`Remove this exception in 5.0`)을 코드 주석·테스트에 못박고, 예외 목록을 **양성/음성 테스트로 고정**(`invalid_signature_bytes` vs `exempt_indexes` 패턴).

**Microstable 실측 대조 (`slash_agent` lib.rs:574-632)**: 방어 = 2-of-3 쿼럼(:580)·treasury 핀(:585)·100슬롯 쿨다운(:597)·회당 50% 상한(:4153-4155) / 결여 = `reason: [u8;32]` **폐기**(`let _ = reason;` :631)·슬래시를 관측된 실패에 결속하는 require **0**·`emit!` **0** → *프로그램 층 슬래시는 (a)(b) 두 규칙 모두 미적용 상태이며, 벌칙 술어가 "서명자 집합" 그 자체*. 자금은 잠기지 않음(Slashed→자기 deregister→쿨다운 후 잔여 50% 인출 가능) → 잔여 위험은 **귀속·포렌식 평면**.

278. ☐ **검증 실패 → 벌칙(banlist·슬래시·평판) 결속 경로 전수 열거 + 원인 분류 게이트**: (a) 코드에서 `verify`/`require` 실패가 **처벌·영구 상태·평판 하락**으로 이어지는 모든 경로를 열거한다(네트워크 banlist 등재, 스테이크 슬래시, 피어 차단, 티어 강등) (b) 각 경로마다 실패를 `malformed / version-or-feature-skew / actual-forgery`로 분류하는 단계를 넣고, **분류 불가 구간은 skip-only·무벌칙**(격리 후 관측) (c) 벌칙의 **사유를 온체인/로그에 영속**한다 — 인자로 받은 `reason`을 버리지 말고 레코드에 저장 + 이벤트 발행 (d) 벌칙을 *관측된 위반*(미보고 슬롯·점수 하한·브레이커 트립)에 결속하는 `require`를 최소 1개 둔다 — "서명자 집합이 승인했다"만으로 성립하는 벌칙은 오작동·키 탈취 시 무기록 반복 집행이 된다 (e) 버전·피처 편차 예외는 **만료 조건**과 함께 코드·테스트에 명시하고, 예외/정상/위조 3분류 테스트를 회귀 세트에 고정한다. 판별 질문: **"이 피어/에이전트가 처벌받은 이유는 *그것이 한 일*인가, 아니면 *내가 지금 실행 중인 검증기의 수용 집합*인가? 벌칙의 사유는 집행 후에 복원 가능한가?"** (출처: agave #16906 `bls-sigverify/src/bls_cert_sigverify.rs` +9-2 · Microstable `slash_agent` :574-632 실측)

## 면제 술어의 공격자 제어성 (A194, agave `bls-sigverify` #16906 · 커밋 `8c20586c9f`, merged 2026-11-26T08:08:07Z · 5.0에서 예외 제거 예정)

**Mechanism**: Agave 4.4는 비압축 `Signature` 필드 안에 **압축 인코딩(48B)** 을 수용하고 원본 cert 바이트를 중계할 수 있고, 4.5는 이를 거부한다. 혼재 롤아웃에서 4.5 노드는 4.4 릴레이의 cert를 검증 실패로 판정하고 **sender를 banlist에 등재**(정직 릴레이 영구 처벌)했다. 수정 #16906은 `verify_cert` **호출 앞**에 `cert_payload.cert.signature.0[0] & 0xA0 != 0 → continue`(검증 0 · 전달 0 · **밴 0**)를 삽입하고, "Any certificate that fails verification will have its sender banlisted" 문서 주석 2개를 삭제하며, 예외에 코드 주석 만료 조건("Remove this exception in 5.0")을 남긴다. 회귀 테스트 `test_banlist_updates_for_invalid_certificates`는 12케이스로 재작성되어 **면제 7 / 밴 3 / 위조 1**(`i == 6`: "A valid point signing a different payload must still result in a ban")을 고정한다.

**핵심**: 벌칙의 **면제 조건이 수용 집합의 이동(4.4↔4.5)을 흡수하려다 송신자 제공 바이트의 2비트 테스트로 구현**되었다. `0xA0` 마스크이므로 임의 첫 바이트 256개 중 **192개(75%)** 가 면제 클래스이고, 테스트는 플래그 + 비트맵 오류 조합(인덱스 8·9·10)까지 면제됨을 명시한다. 즉 (a) 벌칙 사유가 피어 행위가 아니라 **검증기 버전**이 되고 (b) **면제 자체가 밴 회피 채널**이 된다 — 반복 방출해도 밴리스트가 성장하지 않고, diff에 카운터·로그·메트릭이 없어 **관측도 남지 않는다**(합의 무결성 영향은 0: 면제 cert는 수용되지 않음).

**Microstable risk**: **NOT ACTIVE(구조적)** — `bls|cert_?sig|banlist|ban_` 프로그램·keeper **0매치**(BLS·인증서·피어 밴 평면 부재). 동형 평면은 `slash_agent`(lib.rs:574-632): 벌칙 술어 = keeper 2인 서명, `reason: [u8;32]` :632 폐기, `emit!` 0 → A194 규칙상 *면제도 분류도 없는 벌칙*(0x00 케이스). **LATENT ☐279**.

**Sources**: https://github.com/anza-xyz/agave/commit/8c20586c9f · https://github.com/anza-xyz/agave/commit/8c20586c9f.diff · Microstable `solana/programs/microstable/src/lib.rs`:574-632·:2485 · `solana/keeper/src` 전수 grep

## 홀드 갱신 — ☐259 SIMD-0460 ↔ Anchor write-back: **v2측 수정 착륙** (Anchor #5369, open, created 2026-11-26T16:39:18Z, base `anchor-next`)

**Mechanism**: `lang-v2/src/accounts/borsh_account.rs`에 `BorshAccountWriter` 신설 — `write()`가 `if dst != src` 일 때만 `sol_memcpy`를 수행하고, 주석은 "**The VM rejects even same-byte stores to foreign-owned account data**"라고 근거를 명시한다. `serialized_account.rs`는 `zero_len != 0` 가드 추가(빈 `sol_memset` 회피). PR 본문 1문장: "This use case breaks with SIMD-0460 activation. **The same approach is already in use on v1**". 회귀 테스트는 `foreign_borsh_account_mutation_is_rejected_on_exit` → `writable_foreign_borsh_account_only_rejects_changed_data`로 교체되며 **SIMD-0460 피처(`7VgiehxNxu53KdxgLspGQY8myE6f7UokaWa4jsGcaSz`)를 명시 활성화**해 `value 42→42`(무변경) **성공** / `42→999`(변경) **`ExternalAccountDataModified` 거부**를 2×2(prepare_cpi true/false)로 검증.

**판정(레드)**: 승격 아님 — 실패 모드가 **fail-loud**(런타임 거부)이고 공격자 이득 0, 트리 도달 0(BorshAccount/zero-copy/load_mut 0매치). **음성 실증**: "동등-바이트 write는 통과"는 *쓰기가 발생하지 않기 때문*이며, 변경 바이트는 여전히 거부 → **무결성 우회 아님**. 그러나 ☐259 홀드의 **첫 코드-레벨 증거**(프레임워크측 수정 + 활성화 게이트 테스트)이므로 홀드 상태를 "Anza pending·프레임워크 무증거" → "**v2 수정 착륙(미머지·anchor-next), v1은 기존 채택**"으로 갱신한다. 판별 질문: "이 계정을 *읽기만* 했는데 exit가 쓰기를 시도하는가? 런타임 업그레이드가 그 쓰기의 **합법성 판정 기준(스토어 vs 바이트 동등성)** 을 바꾸는가?"

**Sources**: https://github.com/coral-xyz/anchor/pull/5369 · .diff · https://api.github.com/repos/coral-xyz/anchor/pulls/5369 (created 2026-11-26T16:39:18Z, draft=false, merged=null)

## 홀드 에스컬레이션 — ☐267 keeper RPC 의존: `getProgramAccounts` **agave 5.0 Breaking 제거 확정** (#17068, 2026-11-25T20:10:48Z)

**Mechanism**: 커밋 `0a8d80767` "rpc: Removes rpc_accounts_scan methods"가 `pub mod rpc_accounts_scan` 전체를 삭제하고, `CHANGELOG.md` **`## 5.0.0-Unreleased` → `### RPC` → `#### Breaking`** 에 "The `rpc_accounts_scan` RPC methods have been removed"로 **6개 메서드**(`getProgramAccounts`·`getLargestAccounts`·`getSupply`·`getTokenLargestAccounts`·`getTokenAccountsByOwner`·`getTokenAccountsByDelegate`)를 열거한다. 레드 독립 실측: `raw.githubusercontent.com/anza-xyz/agave/master/rpc/src/rpc.rs`에서 **`getProgramAccounts` 0회** (메서드 등록 자체 소멸). 릴리스 경계: master=5.0.0-Unreleased(edge) · beta=v4.5 · stable=v4.4 → **미출시 단계의 Breaking**.

**Microstable risk**: **LATENT(현행 유지) / 노출 시계 확정** — keeper의 RPC 계정 스캔 사용처는 **정확히 2곳**(`solana/keeper/src/agent_loop.rs:548` · `rebalance.rs:994` `rpc.get_program_accounts_with_config`)이며, 같은 커밋이 제거하는 나머지 5개 메서드는 **트리 0매치**. 두 호출부는 실패 시 `warn!` + skip + `Ok` → 제공자 노드가 5.0으로 올라가면 **method-not-found → zero-rows → "정상"으로 판정되는 무음 정지**(☐267 시나리오 그대로). 자금 손실 경로 0. **에스컬레이션 근거**: 종전 "4.5.0에서 deprecated(`#[deprecated]` #17045)" → 이제 "**5.0에서 제거(Breaking)**" = 폐기에서 삭제로 시계가 좁혀짐. 판별 질문: "내 노드 버전이 아니라 **내가 쓰는 RPC 제공자의** 노드 버전이 내 술어의 존재를 결정하는가? 메서드 부재를 '데이터 없음'과 구분하는 코드가 있는가?"

**Sources**: https://github.com/anza-xyz/agave/commit/0a8d80767 · .diff · https://raw.githubusercontent.com/anza-xyz/agave/master/CHANGELOG.md (## 5.0.0-Unreleased) · https://raw.githubusercontent.com/anza-xyz/agave/master/rpc/src/rpc.rs · microstable `keeper/src/agent_loop.rs`:548 · `keeper/src/rebalance.rs`:994

## Solana-Specific Defense Checklist Update

279. ☐ **"실패 → 벌칙/차단/격리" 경로의 면제 술어가 *분류 결과*인가, *입력 바이트*인가** (A194 ← agave #16906 · Microstable 잠복 0): (a) 벌칙 경로의 모든 조기 `continue`/`return`을 열거하고 술어가 **송신자 제공 데이터**(서명 첫 바이트·버전 필드·비트맵 플래그·자기신고 버전)로 계산되면 위험 표시 — `0xA0` 같은 **마스크 테스트는 임의 바이트의 3/4를 면제**한다 (b) 면제는 (i) 수용 집합의 실증된 확장(대체 인코딩을 실제 파싱·재검증) 또는 (ii) 검증기 자신의 버전/피처 상태로만 결정 (c) 면제 클래스도 **관측**(카운터·이벤트)하고 비율 급증을 경보 — 벌칙의 부재는 관측 없이는 남용이 보이지 않는다 (d) 예외에 **만료 조건**을 코드·테스트에 명시하고 회귀 세트에 3분류(정상/면제/위조)를 고정 — 특히 "유효한 서명이 다른 페이로드에 서명" 케이스는 **반드시 밴**으로 남긴다 (e) 온체인 벌칙이면 사유를 폐기하지 말고 레코드+이벤트에 영속(☐278-b의 (c)(d)와 짝). 판별 질문: **"이 피어가 처벌받지 않은 이유는 *검증을 통과했기 때문*인가, 아니면 *내 코드가 그 필드를 읽지 않기로 했기 때문*인가? 그 필드는 누가 고르는가?"**

## Solana-Specific Defense Checklist Update — 2026-11-28 (업그레이드 권한 = 자금 경로 · 집계 입력 검증)

**U1. 업그레이드 권한은 자금 경로다 (Atoshi 11-27 → B125)**: Solana 프로그램에는 프록시 타임락이 없고 `solana program deploy` 1회로 BPFLoaderUpgradeable의 ProgramData가 새 바이트코드로 교체된다. PDA가 소유한 자금은 **교체된 프로그램이 서명 권한을 그대로 상속**하므로, 업그레이드 권한 1개 = 전 자금 인출 경로(Atoshi의 `upgradeToAndCall` + 전액 이동 단일 tx와 동형). 점검: (a) `solana program show --output json`으로 `upgrade_authority_address` 실측, (b) 배포 후 재검증 훅이 **파일 존재**가 아니라 **온체인 상태 술어**(authority==None 또는 해시 일치)로 결속되어 있는가, (c) 멀티시그/timelock(별도 governance 프로그램) 존재 여부. Microstable: ❌ (devnet `Some`, last deploy slot 445171946).

**U2. 집계 평면 — 수신 시점 검증 (wsts RUSTSEC-2026-0601)**: 서명/커밋먼트를 **수신 즉시** 검증하지 않고 저장하면, 브로드캐스트를 강제하지 않는 전송 경로에서 집계 결과가 정직 참가자 집합과 달라진다. 온체인 쿼럼 카운트 방식(`require_keeper_quorum`·`slash_agent`)은 개별 서명 검증 후 카운트하므로 구조적으로 안전 — 단, 향후 FROST/임계서명·오프체인 집계를 넣을 때는 (a) 커밋먼트 수신 시 검증, (b) 집계 공개키를 서명자 DKG 결과에서 취득, (c) 브로드캐스트 미강제 트랜스포트 금지.

**U3. 로그 레코드는 신뢰 경계 (agave #16909)**: 온체인 유래 문자열을 로그/대시보드에 그대로 쓰면 터미널 이스케이프로 운영자 콘솔을 조작할 수 있다 → 레코드 기록 시 제어문자 이스케이프(`[\x00-\x1f\x7f-\x9f]` 제거 또는 이스케이프) 적용, 렌더 경로(HTML)에서는 기존 `textContent` 원칙 유지.

283. ☐ **업그레이드/구현체 교체 경로 체크(배포 전)**: (1) 업그레이드 권한 보유 주체·키 관리 방식 확인, (2) 교체-인출 원자 결합이 가능한 구조인지(프록시/ProgramData 자기잔고 여부) 확인, (3) 활성화 지연(타임락)·권한 분리·2단계 거버넌스 중 최소 1개 존재 확인, (4) 재검증 훅을 온체인 술어에 결속. **사후 모니터링은 방어로 인정하지 않는다**(개입 창 0).
284. ☐ **조정자/집계 입력 검증 체크**: 조정자·릴레이어·오케스트레이터가 타 참가자의 커밋먼트/셰어/증명을 **수신 시점**에 검증하는가 + 집계 결과를 자기 사본이 아니라 참가자 결과에서 취득하는가 + 브로드캐스트 미강제 트랜스포트를 허용하지 않는가 + 실패한 라운드 후 **재키잉 없이 서명을 계속하지 않는가**.


## 실패 라운드 잔여 입력 — 거부는 롤백이 아니다 (A195, wsts RUSTSEC-2026-0601 · 커밋 `1aa6902f4e8d`, merged 2026-11-26T22:39:46Z · 출시 15.0.1/15.0.2)

**Mechanism**: FROST **조정자**가 수신한 DKG 다항식 커밋먼트를 **수신 시점에 저장**하고 검증은 라운드 종료에야 한다. 라운드가 실패해도 캐시는 남고 이전 라운드의 집계 공개키도 유지된다(수정 주석: "a round that later fails leaves the cache in place: nothing clears it and the previous round's aggregate key persists"). 그 상태로 재키잉 없이 서명을 계속하면 다음 라운드 `aggregator.init`이 `poly[i] for i < threshold`를 길이검사 없이 인덱싱해 **조정자 panic**(DoS). 별도로 집계키를 조정자 자기 사본에서 계산하므로, 브로드캐스트 미강제 트랜스포트에서 조정자에게만 전달된 커밋먼트로 **정직자가 보유하지 않는 그룹키**가 성립한다(C:N·I:H, 키 유출·서명 위조는 없음). 수정 15.0.1은 ① 수신 시 `check_public_shares` 검증(캐시 이전) ② `dkg_end_gathered` 재검증 실패 시 `party_polynomials.clear()` 두 지점을 함께 닫는다 — 즉 결함은 "검증 누락"이 아니라 **거부 경로의 상태 원자성 부재**다. FIRE 경로도 `clear()`가 추가되고, "원래 검증은 있었지만 아무 assert도 없었다"는 이유로 twin 테스트가 붙었다(검사 존재 ≠ 검사 고정, A150 인접).

**모양 vs 공백**: `comms: vec![]`는 삽입 루프 0회로 무해하지만 `comms=[poly: vec![]]`는 유효하다 — **외곽 컨테이너 크기 검사는 내곽 벡터의 공백을 잡지 못한다**.

**Microstable risk**: **NOT ACTIVE(구조적)** — `frost|dkg|polynomial|party_polynomials|aggregate_public_key` 프로그램·keeper **0매치** · `slash_agent`/`require_keeper_quorum`은 개별 서명 검증 후 카운트(집계키 계산 없음) · `wsts|frost|dryoc` 양 록 0매치. **LATENT ☐285**.

**Sources**: https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/wsts/RUSTSEC-2026-0601.md · https://api.github.com/repos/xoloki/wsts/commits/1aa6902f4e8d98460d5a6760a657125670938a48 (+patch: frost.rs +265-5 · fire.rs +84-1) · https://crates.io/api/v1/crates/wsts/versions (15.0.1 11-26T22:47Z · 15.0.2 11-27T01:45Z)

## 기본 구성 무방비 이스케이프 — 완화책이 제외한 문자 = 잔여 벡터 (A196, agave #16909 · 커밋 `d1685ab032`, merged 2026-11-27T14:31:31Z · 출시 채널 0)

**Mechanism**: 레코드가 호출자 바이트를 그대로 써서, 신뢰할 수 없는 입력을 로깅하면 **출력을 읽는 사람의 터미널**을 조작할 수 있다. PR 본문이 명시한다: anstream은 **stderr가 터미널이 아닐 때만** 이스케이프를 제거하고, 그 경우에도 **`\r`·VT·FF는 통과**시킨다. 수정은 `Escaped` 래퍼로 C0+DEL을 `\xNN`으로 바꾸고(테스트: SGR·BEL·DEL·**OSC 52 클립보드 쓰기**·"anstream이 통과시키는 `\r`") `\n`·`\t`만 허용목록으로 남긴다. **그러나 `auto-color`가 default feature이고 이스케이프 코드는 `#[cfg(not(feature = "auto-color"))]`** → 기본 빌드는 종전 경로 그대로(PR 본문 자인: "builds keep the colored default format until they opt out of default features"). 잔여 2종: ① `\n` 허용 → 4칸 들여쓰기된 **위조 레코드 라인**(다중행 로그 위조) ② 기본 빌드에서 `\r` 통과 → **직전 라인 덮어쓰기**. 릴리스 경계: `v4.5.0-rc.0`(11-25T19:04Z)·`v4.4.1`의 `logger/src/lib.rs`에 `Escaped` **부재** → master(5.0 edge) 단독.

**Microstable risk**: **PARTIAL(구조적)** — `keeper/src/utils.rs:295-307 init_tracing(json_logs)`: `.json()`(serde_json 이스케이프 = C0 안전) 또는 **`.compact()`(raw)** 이고 `--json-logs`는 `bool` 플래그(`main.rs:99-100`) → **기본값 false = 무이스케이프 경로가 기본**. 현재 로그 사이트에 온체인 유래 문자열 **0**(정적 리터럴·수치·`Pubkey`·`%err`, 심볼은 하드코드) → 데이터 도달 0 = NOT ACTIVE, 포매터는 **LATENT ☐286**. 록: `env_logger 0.9.3`(←solana-logger) · `anstream 0.6.21`(←clap_builder, 로그 경로 아님).

**Sources**: https://api.github.com/repos/anza-xyz/agave/pulls/16909 · https://github.com/anza-xyz/agave/commit/d1685ab032 · https://raw.githubusercontent.com/anza-xyz/agave/v4.5.0-rc.0/logger/src/lib.rs (`Escaped` 0) · https://raw.githubusercontent.com/anza-xyz/agave/v4.4.1/logger/src/lib.rs (`Escaped` 0) · Microstable `keeper/src/utils.rs`:295-307 · `keeper/src/main.rs`:99-100

## Solana-Specific Defense Checklist Update

285. ☐ **"거부 경로가 저장을 되돌리는가" — 실패 라운드 잔여 입력 체크** (A195 ← wsts RUSTSEC-2026-0601 · Microstable 잠복 0): (a) 수신 데이터를 **검증 전에 저장**하는 경로를 열거하고, 검증을 *나중에* 하더라도 검증 실패 시 **부분 저장분을 비우는지** 확인 — 거부는 롤백이 아니다 (b) 라운드/사이클 실패 후 **재키잉 없이 같은 키로 다음 라운드를 시작하는 경로**가 있으면 위험 표시(잔여 상태가 다음 라운드 인덱싱에 들어간다) (c) 컨테이너 검사는 **외곽 크기(`comms.is_empty()`)가 아니라 원소 형상**(길이·계수 개수·지식증명)으로 (d) 집계/조정 결과는 자기 사본이 아니라 **참가자 결과**에서 취득(뷰 분기 금지) (e) "원래 검증하고 있었다"는 코드에는 **assert/회귀 테스트**를 붙여 리팩터링로 조용히 사라지지 않게. 판별 질문: **"이 입력이 거부되었을 때, 거부되기 전에 이미 저장된 것은 누가 지우는가?"**

286. ☐ **완화책의 기본 구성 도달성 + 허용목록 잔여 체크** (A196 ← agave #16909 · Microstable PARTIAL ☐286): (a) 보안 술어가 `#[cfg(not(feature = "X"))]` 같은 조건 뒤에 있으면서 `X`가 **default feature**가 아닌지 확인 — 기본 빌드에 고친 코드가 없으면 완화는 존재하지 않는다 (b) 이스케이프/정규화의 **허용목록을 열거**하고 각 허용 문자(`\n`·`\t`·`\r`)가 만드는 위조(가짜 레코드 라인·직전 라인 덮어쓰기)를 검토 (c) 온체인 유래 문자열은 **구조화 로그(JSON)** 로만 렌더하고 비구조 포매터는 운영자 편의용으로 한정 (d) 무음 실패(`warn!`+skip+`Ok`) 경로의 유일 신호를 로그에 두지 말고 **메트릭/이벤트로 이중화** — 로그는 덮어쓸 수 있지만 카운터는 지워지지 않는다. 판별 질문: **"내가 켠 완화책이, 내가 기본값으로 빌드한 바이너리에 실제로 들어 있는가? 그 완화책이 통과시키기로 한 문자는 무엇을 할 수 있는가?"**

## Solana-Specific Defense Checklist Update (2026-11-29)

**패턴 — 「권한 핀은 신원을 검사하고, 배포는 행위다」 (B125 온체인 쌍둥이 · keeper 직독 실측)**

Solana의 업그레이드 가능 프로그램은 **programdata 계정**에 바이트를 두고 **upgrade authority**로 교체한다. 방어측 게이트는 거의 항상 **authority의 신원**(== None 인가 / 허용목록에 있나 / 기대 pubkey와 같은가)을 검사하는데, 실제 사고(B125 Atoshi · 11-27)는 **권한 키가 피싱으로 넘어간 뒤 같은 권한으로 구현체를 교체**하는 형태다 → 신원 검사는 전부 통과하고, 코드만 바뀐다.

실측 예(Microstable keeper, 2026-11-29):
- `utils.rs:896-928 verify_upgrade_authority_immutable` — `None`이면 통과, `Some(a)`면 **`allowed_multisig_allowlist` 소속일 때 `warn!` 후 통과**, 그 외 `Err`.
- `utils.rs:1003-1056 enforce_upgrade_authority_pinning` — env `MICROSTABLE_EXPECTED_UPGRADE_AUTHORITY`가 `none`이면 **불변 요구**, pubkey면 **정확 일치 요구**, 미설정이면 `ALLOW_UNPINNED_UPGRADE_AUTHORITY=1` 없을 때 **Err(fail-closed)**.
- 호출 지점 = `main.rs:168-169`(+ 보조 RPC `:178-179`) = **기동 시 1회**, 주기 재검사 없음.
- **부재**: programdata **바이트 해시·배포 슬롯·owner**를 기대값과 비교하는 경로 0(로컬 바이너리 자기해시 `verify_binary_attestation_for_bytes`는 온체인 코드와 무관).

⇒ 권한이 그대로인 채 코드만 교체되는 시나리오에서 실패하는 검사가 **하나도 없다**. 최소 보강: `programdata` 계정의 **바이트 해시(또는 slot)** 를 기대값과 대조하고, `(authority, hash, slot)` 3-튜플을 **매 사이클** 재독해 변화 시 이벤트 발행. 불변성 선언은 `security/program-immutability-proof.txt` 같은 **주장 파일**이 아니라 온체인 재독으로만 성립한다(11-26 B45 · 11-28 #5296 `--final` 오출력 참조).

289. ☐ **업그레이드 게이트가 "무엇이 배포되었나"를 보는가 — 신원 핀 vs 바이트 핀 체크**: (a) 업그레이드 권한 검사를 열거하고 각각이 **신원**(None/허용목록/기대 pubkey)만 보는지, **바이트**(programdata 해시·배포 슬롯·owner)도 보는지 표로 분류 (b) 허용목록 소속 가변 권한을 **경고로 통과**시키는 경로가 있으면 그 경고가 **차단 또는 이벤트**로 승격되는지 확인(로그는 사고 후에 읽히지 않는다) (c) 반복 예산: 소각·수수료·인출의 상한이 **건당**인지 **누적**인지 확인하고, 누적 상한이 없으면 사이클 간 누계를 상태로 계상 (d) 키 자료의 **구조적 퇴화**(공개지수 1·퇴화 곡선·비정규/비압축 인코딩·소차수 점)를 별도 거부 목록으로 두고, 검증 백엔드(라이브러리·버전) 교체 시 재검증 (e) 가드의 **방향 대칭성**: 방어가 걸린 방향(매수/입금/인바운드)과 값이 빠져나가는 방향(매도/출금/아웃바운드)이 같은지 명시. 판별 질문: **"권한이 그대로인 채 코드만 바뀌면 어느 검사가 실패하는가? 내 가드가 막는 방향과 값이 빠져나가는 방향이 같은가?"**

## 시드 컨테이너 프레이밍 발산 — 같은 값, 다른 그릇 (A197, Anchor `codama convert` #5378, open · created 2026-11-28T16:43:30Z · 출시 0(open, master 대상) · 레드 2026-11-29)

**Mechanism**: Anchor PDA 시드가 **인스트럭션 인자**일 때, 온체인 표현은 사용자가 쓴 식(`seeds = [data.as_ref()]`)의 **출력 바이트**이고, 오프체인 표현은 IDL→Codama 변환기가 **타입 노드에서 추론**한다. 변환기 `pda_seed_node_from_anchor`는 "Anchor가 Borsh 프리픽스를 쓰는가"를 타입으로 판정하며 `string`만 언랩했고 **`bytes`(`Vec<u8>`)는 언랩 목록에 없었다** → 변환 IDL은 `u32le(len) ‖ data`로 인코딩하는 클라이언트 코드를 생성, 온체인은 `data.as_ref()`(프리픽스 無). 두 주소는 **둘 다 유효한 pubkey**라 파생 시점에 아무 오류도 나지 않는다.

**왜 프레임이 문제인가**: 값이 같아도 그릇이 다르면 주소가 다르다. `Vec<u8>`의 Borsh 직렬화는 `sizePrefixTypeNode{u32}`를 포함하지만, Rust의 `as_ref()`는 **슬라이스만** 준다. 즉 IDL은 "인자 `data`"라고만 말하고, **그 인자를 어떤 프레임으로 시드에 넣었는지는 말하지 않는다** — 이 정보는 오직 소스텍스트/식에만 있다. 변환 레이어가 그 정보를 타입으로 **복원하려 시도**하는 순간, 복원 규칙은 "작성자가 기억한 컨테이너 목록"이 된다(`string` O · `bytes` X → 이번에 수정 · `Vec<T>`/`[T;N]`/`Option<T>` 미검토).

**실패 모드**: `findProgramAddress` 결과가 **정상 오프커브 주소** → 키 형식·길이·커브 검사를 전부 통과. Anchor `seeds` 제약이 재검증하면 `ConstraintSeeds`로 라우드 실패하지만, `init_if_needed`에서는 **동일 논리 키의 두 번째 계정**이 생성되고(이중 상태·회계 분열), 프로그램이 시드를 재검증하지 않고 전달 계정을 신뢰하는 경로(A6)에서는 그 주소를 **공격자가 선점**할 수 있다.

**Microstable risk**: **NOT ACTIVE(구조적·타입 레벨)** — 시드 속성 **68라인**(고유 패턴 19) 중 instruction-arg 시드는 `b"agent", agent.as_ref()` **5** + `b"v2:agent_escrow", agent.as_ref()` **2** = **7라인, 전부 `agent: Pubkey`**(고정 32B — `Pubkey::as_ref()` = 온체인 시드 그 자체, 프리픽스 없음). 시드 내 `String` **0** / `Vec<u8>` **0** · `codama` 변환 툴체인 **트리 내 0매치** → 컨테이너 프레이밍이 성립할 타입이 없다. **LATENT ☐290**: (a) 시드 타입이 `String`/`bytes`/`Vec<T>`/고정 배열로 확장되는 순간 (b) IDL→Codama/anchor idl convert 경유로 **클라이언트를 생성**하는 순간(현재 clients는 수기) (c) `agent` 같은 arg-seed를 **사용자 입력 라벨**로 일반화하는 순간.

**Sources**: https://github.com/coral-xyz/anchor/pull/5378 · https://patch-diff.githubusercontent.com/raw/coral-xyz/anchor/pull/5378.diff (`cli/src/codama.rs` +42/-1 · `is_borsh_bytes` · test `pda_arg_bytes_seed_unwraps_borsh_prefix`) · https://api.github.com/repos/coral-xyz/anchor/pulls/5378 (draft=false · merged_at=null · created 2026-11-28T16:43:30Z) · codama-idl/codama#1126 (PR 본문 인용: 양측 수정) · microstable `solana/programs/microstable/src/lib.rs`:2446-2527 (`#[instruction(agent: Pubkey …)]` + `seeds = [b"agent", agent.as_ref()]`)

## 출력-결속 커서 적체 — 무출력 입력은 소비되지 않는다 (A198, agave `blockSubscribe` #17137, open · created 2026-11-27T22:38:20Z · 레드 2026-11-29)

**Mechanism**: `blockSubscribe`의 `mentionsAccountOrProgram` 필터는 슬롯에 매치 트랜잭션이 없으면 `filter_block_result_txs` → `Ok(None)`을 반환한다. `notify_block_subscription`은 `last_notified_slot`를 **`Ok(Some(_))` 분기에서만** 전진시켰으므로, **완전 처리된 부정 결과**인 `Ok(None)` 슬롯에 커서가 **주차**된다. 그 슬롯은 불변 블록이므로 다시 읽어도 결과가 같다(= 재시도 가치 0) — 그런데 코드는 이를 "아직 처리 안 됨"과 구별하지 않았다. 이후 모든 통지가 `last_unnotified_slot..slot` 범위를 재구성·`retain`하고(범위 할당은 조상 집합으로 유계가 아님), `retry_block_subscriptions`가 **완료 이벤트마다** 주차 구독을 재구동한다. PR 자체 마이크로벤치: **주차 1일 ~6ms / 1주 ~28ms / 1개월 ~130ms** (유휴 구독 1개당 · 통지 1회당).

**핵심 판별**: 진행 술어가 **"출력이 발생했는가"**에 묶여 있다. 그러면 **무출력 입력은 영원히 소비되지 않고**, 비용은 시간에 비례해 커지며 매 트리거마다 **재지불**된다. 공격자는 트래픽 0으로 두 축을 통제한다 — ① 매치 0을 보장하는 필터 키(임의 pubkey) ② 주차 기간. 통지율은 프로토콜이 대신 올려준다 → **저비용 상시 증폭기**. A195(거부는 롤백이 아니다)의 거울상: 저기는 *실패가 커밋되지 않아* 잔여가 남고, 여기는 *성공(공백)이 커밋되지 않아* 입력이 남는다.

**변별**: A187은 필터 술어가 **사라져** 범위가 넓어지는 결함 — A198은 술어가 **정확히 동작**하고 그 정확한 "없음"이 커서를 세운다. A183은 스트림 **사망**(라우드) — A198은 스트림이 **살아 있으면서** 유휴 구독자 수에 비례해 느려진다. B124(회계 갱신 스킵)와 함께 **"상태기계의 진행 조건"** 평면.

**Microstable risk**: **NOT ACTIVE(구조적)** — keeper에 pub/sub 오브젝트 **0**(`blockSubscribe|logsSubscribe|programSubscribe|accountSubscribe|pubsub` 전건 0) · 진행 워터마크 **0**(`last_notified|last_processed|last_seen|last_slot|last_block` 0; `cursor` 2매치는 가중 추첨·remainder 라운드로빈으로 무관) · 수집은 **폴 기반**(`get_program_accounts_with_config` 매 사이클 → ☐267). **LATENT ☐291**: Geyser plugin/websocket/`logsSubscribe` 기반 모니터링 도입 + `last_*` 워터마크 상태 도입 시 즉시 발화. 잔여 프로브: 유휴 구독 N개 지연 곡선 · 재구동의 중복 통지 여부 · `Err` 분기(결정적 `UnsupportedTransactionVersion`)의 동일 주차(PR이 의도적 범위 밖).

**Sources**: https://github.com/anza-xyz/agave/pull/17137 · https://patch-diff.githubusercontent.com/raw/anza-xyz/agave/pull/17137.diff (`rpc/src/rpc_subscriptions.rs` +95/-2 · test `test_block_subscription_cursor_advances_past_unmatched_slot`) · https://api.github.com/repos/anza-xyz/agave/pulls/17137 (draft=false · created 2026-11-27T22:38:20Z) · microstable `solana/keeper/src/` 전건 grep

## Solana-Specific Defense Checklist Update

290. ☐ **PDA 시드의 "프레임"을 재현하는가 (A197 ← Anchor #5378 · Microstable NOT ACTIVE ☐290)**: (a) 시드로 쓰는 인자마다 **온체인 바이트의 출처**(식: `as_ref()`/`as_bytes()`/직렬화)를 표로 적고, 오프체인 파생기가 **같은 식**을 쓰는지 확인 — 타입에서 추론하게 두지 않는다 (b) 가변 길이 컨테이너(`String`/`bytes`/`Vec<T>`/고정 배열) 시드는 **프리픽스 유무를 회귀 테스트로 고정**(테스트 벡터: 알려진 값 → 주소) (c) IDL 변환·클라이언트 생성 도구를 쓰면 **변환 후 주소 등가성**을 1회 검증(`findProgramAddress` 결과를 프로그램 제약과 대조) (d) `init_if_needed` + arg-seed 조합은 **이중 상태** 가능성을 명시 검토. 판별 질문: **"이 주소는 무엇으로 만들어졌는가 — 값인가, 그 값의 직렬화인가? 내 클라이언트와 프로그램이 같은 그릇을 쓰는 증거는 무엇인가?"**

291. ☐ **진행 술어가 출력 발생인가 입력 소비인가 (A198 ← agave #17137 · Microstable NOT ACTIVE ☐291)**: (a) 커서·워터마크·`last_processed*` 상태를 열거하고 **어느 분기에서 전진하는지** 확인 — `Ok(Some(_))`/성공-건수 기준이면 **부정 결과가 적체**한다 (b) **부정 결과(매치 0·빈 배치·무이벤트)를 종결로 계상**하고, 재시도 로직은 **일시 오류(`Err`)에만** 결속 (c) 적체 비용이 시간에 비례하는지(범위 재구성·재스캔) 측정하고 **상한/압축 정책**을 둔다 (d) 유휴 구독·유휴 워커가 만드는 **상시 증폭면**(공격자 트래픽 0)을 위협모델에 포함. 판별 질문: **"내가 '없음'을 받았을 때 커서는 어디로 가는가? 그 '없음'을 만들어내는 주체가 상대방이라면, 비용은 누가 내는가?"**

292. ☐ **의존성 바닥은 양 록에서 따로 잰다 + advisory의 `affected.functions` 도달성 (레드 2026-11-29 실측 정정)**: (a) 스캐너를 **루트가 아니라 모든 `Cargo.lock`**에 대해 각각 돌리고 결과를 **분리 계상**(루트 261pkg / solana 663pkg — 루트만 보면 `url`·`quinn-udp`를 놓친다) (b) advisory가 `affected.functions`를 지정하면 **그 함수의 우리 트리 호출 지점**을 grep해 도달성을 명시(`Url::origin` 0매치 → LATENT) (c) 플랫폼 조건부 advisory(quinn-udp: Apple without fast-apple-datapath 등)는 **운영 플랫폼 목록과 대조** (d) 버전 비교는 advisory의 `patched` 범위로 — "최신이면 안전"이 아니라 "**필요한 최소 패치**"를 읽는다. 판별 질문: **"내 락파일이 몇 개인가? 그 중 어느 것을 스캐너가 읽는가? 취약 함수는 내 바이너리에 링크됐는가, 호출되는가?"**

## Solana-Specific Defense Checklist Update

**2026-11-30 — 암호 백엔드 조건부 산출(A185 신하위형) · Solana 3줄 적용**
1. **온체인은 구조적 무영향**: BPF 타깃에는 x86 SIMD 백엔드 선택 자체가 없다 → 위험은 **오프체인 검증자·키퍼·릴리스 빌더 툴체인**에만 있다. "온체인 프로그램이 안전하다"가 "클라이언트가 안전하다"를 함의하지 않는다.
2. **`-C target-cpu=native` / `target_feature=+avx512*`는 배포물을 빌드 머신의 CPU 기능에 결합**시킨다 — 같은 커밋이 CI(일반 x86·stable)에서 그린, 운영 호스트에서 다른 산출(서명 수용/거부 또는 유도 키 상이)을 낼 수 있다. 릴리스 파이프라인은 이 플래그를 **명시적으로 금지하거나 고정 target으로만** 빌드해야 한다.
3. **판별 절차(3명령)**: ① `cargo tree -i curve25519-dalek` (경유 경로 확인) ② `grep -rn 'target-cpu|target_feature|curve25519_dalek_backend|avx'` (빌드 스크립트·CI·Dockerfile) ③ **Wycheproof/고정 벡터 회귀를 백엔드별로 1회씩** — 기본 백엔드에서만 통과한 테스트는 출하 바이너리의 증거가 아니다.

295. ☐ **민트/발행 권한의 경제적 등가 심사** — 발행 권한 보유 주소(또는 PDA)에 대해 "발행 상한"만 보지 말고 **민트 직후 자체 풀 매도 시 인출 가능액 = min(발행량, 풀 반대편 자산)** 을 산출해 문서에 남겨라. 페그/플로어 방어 경로가 발행·매수 권한을 요구하면 그 경로를 **인출 경로로 재분류**하고, 트립와이어는 tx 단위가 아니라 **민트 이벤트 단위**(발행량 vs 24h 자체 풀 유입 비율)에 걸어라 (B15 POTS Money 11-29 · ☐295).

## 불변식 정의역의 열거 누락 — 생성 경로는 마지막에 열거되고, 쓰기-시점 가드는 타입을 잰다 (A199, Anchor `#5364` master → `#5379` **draft**, 레드 2026-11-30)

**Mechanism**: 두 겹이다. ① **정의역 = 열거된 호출 지점**: `AccountLoader`의 소유권 불변식은 `check_owner()` 헬퍼로 구현됐고 헬퍼는 **호출된 곳에서만** 작동한다. 2026-11-25 master 머지(#5364)는 `load`·`load_mut`에만 걸었고, **3일 뒤** draft PR #5379가 `load_init`을 추가한다(`load_init_owner_changed_fails` — *"Simulate a CPI in which the owning program reassigns the account"*). 미열거 진입점이 하필 **쓰기 폭 최대**의 경로다: `load_init`은 `try_borrow_mut_data` 후 **discriminator 기록 + 본문 제로화**(master L275-293)까지 수행하고, 접근자 2개는 읽기/본문만 만진다. ② **술어의 주어**: 같은 불변식의 **쓰기-시점** 판정 `Account::exit_with_expected_owner`는 v0.31.1 **L252-265**에서 `if expected_owner == program_id && !is_closed(...)` — `expected_owner`는 **타입이 선언한 owner**(컴파일 상수)이고 `self.info.owner`를 **재독하지 않는다**. 따라서 CPI 중 소유권이 바뀌어도 이 가드는 **관측 불가**(정적 사실만 측정). master L266-284가 `if self.info.owner != program_id { return exit_unowned(...) }`를 삽입해 비로소 **실행 사실**을 읽는다.

**릴리스 경계 실측(3단)**: `check_owner` 태그 grep — **v0.31.1 = 0 · v0.31.3 = 0 · v0.32.3 = 0 · master = 3**(정의1+호출2) ⇒ 출하 태그에는 재검사가 **전무**하고 master도 `load_init` 1개 게이트가 열려 있다(draft). Anchor releases 2026-11-03 불변 = 미출시 **20연창**.

**변별**: A192(결함 자체 — CPI 소유권 재할당) vs **A199(수정의 정의역·술어 주어)** · A164(타입 열거) vs A199(**호출 지점 열거**) · 블랙 11-29 ☐293(대리 속성)의 온체인 판본이며 레드 증분은 *"수정이 계정을 재는 척하며 타입을 쟀다"*.

**등급**: MEDIUM-LOW — 실패는 라우드(`AccountOwnedByWrongProgram`/`ExternalAccountDataModified`), 실증 자금 경로 0. 상향 조건: ① `init_if_needed`의 **사전 존재 계정** 도달 실증 ② `is_closed`(lamports=0) 분기가 쓰기를 건너뛰어 실패 없이 상태 유실 ③ master `exit_unowned`의 "닫힌 계정 채택" 정상 흐름 사례.

**Microstable risk**: **NOT ACTIVE(구조적)** — `AccountLoader|zero_copy|load_init|load_mut|try_from_unchecked` 프로그램·keeper **전건 0매치**(핀 `anchor-lang 0.31.1`, `programs/microstable/Cargo.toml:24`). 잔여 표면 2개는 **바인딩으로 무력**: (a) `init_if_needed` **2곳**(L2296 `user_position` = `seeds=[b"user_position", user.key()]` + `payer = user` · L2421 `agent_escrow` = `seeds=[b"v2:agent_escrow", agent.key()]` + `payer = agent`) — **주소가 서명자 키에서 유도**되므로 사전 존재 계정으로의 치환 불가(가장 강한 결속) (b) 수동 재검사 2곳이 이미 존재(L302·L362 `require_keys_eq!(*ctx.accounts.{protocol_state,circuit_breaker}.owner, *program_id)`) — 레거시 마이그레이션 경로에서 **계정 실소유자**를 직접 측정(주어가 올바름). **LATENT ☐296**: `assign(`/`realloc(` **0** · `CpiContext::new` **4**(전부 토큰 계열) → 지금은 CPI가 소유권을 바꿀 경로가 없다. 발화 조건 = ① reassign 가능한 프로그램(`assign`/`set_authority` 계열)으로의 CPI 도입 ② `Account` 쓰기-시점 owner 재검증을 **0.31.1에 의존**한 채 새 adoption 경로 추가 ③ zero-copy/`AccountLoader` 도입.

**Sources**: https://patch-diff.githubusercontent.com/raw/coral-xyz/anchor/pull/5379.diff · https://api.github.com/repos/coral-xyz/anchor/pulls/5379 (draft=true · created 2026-11-28T21:13:58Z · merged_at=null) · https://raw.githubusercontent.com/coral-xyz/anchor/{v0.31.1,v0.31.3,v0.32.3,master}/lang/src/accounts/account_loader.rs (`check_owner` 0/0/0/3) · …/{v0.31.1,v0.32.3,master}/lang/src/accounts/account.rs (L252-265 vs L266-284) · microstable `solana/programs/microstable/src/lib.rs`:2296·2421·302·362·1182-1187·2364 · `programs/microstable/Cargo.toml`:24

## Solana-Specific Defense Checklist Update

296. ☐ **불변식 수정의 정의역을 "열거된 진입점"으로 닫지 않았는가 (A199 ← Anchor #5364/#5379 · Microstable NOT ACTIVE ☐296)**: (a) 불변식이 **헬퍼 함수**로 구현되면 `grep -n "fn <helper>"` + **모든 호출 지점**을 나열하고, 각 타입의 **전체 진입점**(읽기/쓰기/**생성**)과 대조표를 만들어 **미호출 진입점을 명시**한다 — 생성자(`init`/`load_init`/`initialize`)는 "생성 단계가 이미 세팅했다"는 가정 때문에 항상 마지막에 열거된다 (b) 생성 경로는 **쓰기 폭이 최대**(discriminator/헤더 + 본문 제로화)이므로 미열거 시 피해가 가장 크다 — 회귀 테스트 이름에 **생성 케이스**(`*_init_*`)가 있는지 확인 (c) **쓰기-시점(write-back) 가드의 주어**를 확인: `expected_owner == program_id`(타입 선언 = 정적)인가 `info.owner == program_id`(계정 실소유자 = 실행 사실)인가 — 전자면 CPI 중 소유권 변경을 **관측할 수 없다** (d) 릴리스 판정은 **태그 raw grep**(`check_owner` 등 헬퍼명)으로 — 머지·draft·미출시를 구분해 "고쳐졌다"를 쓰지 않는다. 판별 질문: **"이 검사는 계정을 재는가, 타입을 재는가? 그리고 이 불변식이 필요한 진입점 목록에 '생성'이 들어 있는가?"**


## Solana-Specific Defense Checklist Update

300. ☐ **지급·발행 로직이 외부 제출 기록을 "원본"으로 승격하는 경로 (A200 ← XRPCafe 12-01 · keeper HermesPostedUpdate ⚠️ HERMES-H1 수렴)**: (a) 업로드·제출·프론트엔드에서 쓸 수 있는 모든 레코드(refund/claim/pending)가 권한 있는 지급·발행 코드에 도달하는 경로를 나열하고, 각 경로에서 기록이 **서명된 원본 · 온체인 상태 재유도 · 대상 계정 결속** 중 하나에 묶여 있는지 확인한다 (b) "유효 서명"이 기록의 **대상**(어느 계정·어느 지급에 대한 관측인가)을 재유도하는지 확인 — 서명은 진위만 증명하고 의도는 증명하지 않는다 (c) 하나의 기록이 **복수 자산 경로**(통화 지급 + NFT/토큰 방출)를 여는지 확인 — 지급 코드와 방출 코드가 같은 테이블을 읽으면 기록 위조 1건이 N경로로 확장된다. 판별 질문: **"내 지급 로직이 신뢰하는 원본 중, 사용자가 쓸 수 있는 것은 무엇인가?"**

301. ☐ **비밀 의존 변환의 사후-처리 타이밍 (A201/libcrux-ecdsa 0625 + sad-rsa 0622 · 양 록 0매치 — 예방 게이트)**: (a) 개인키·노이스가 지나는 모든 변환(스칼라 검증 · unblind 후 바이트 변환 · 선행 0바이트 스킵)이 **상수시간**인지, 길이·오프셋·반복 횟수가 비밀의 인코딩에 의존하지 않는지 확인 (b) **블라인딩은 개인키 연산만 덮는다** — unblind 이후의 인코딩·직렬화가 타이밍 채널이면 블라인딩은 무효(sad-rsa 0622) (c) CI의 정상 출력은 배포 바이너리의 타이밍 프로파일과 무관 — cfg/백엔드 선택(A185 교훈)과 함께 측정 축을 문서화한다. 판별 질문: **"이 변환의 실행 시간이 비밀의 함수인가?"**
### 2026-12-06 — 위임-파괴 상태 복제(A204) · 임의-호출+셀프-오더(A205)의 Solana 평면 투영 + 게이트 2(☐309·☐310)

**배치**: 창 12-04T18Z→12-05T18Z + 백필 통합(12-03·12-04·12-05 블랙 미실행 — 관측 96h 일괄). ApeChain $9.87M(원장-런타임 경합)·CHMPSTR NFTStrategy(임의 타깃 + Seaport offerer==caller 합법 경로 + standing conduit 승인)의 Solana 투영.

**A204 투영 — 위임/파생 계정의 폐쇄 경합**: EVM의 SELFDESTRUCT+CREATE2 재배포에 정확히 대응하는 Solana 프리미티브는 없지만, **계정 폐쇄(close)와 하위 원장 갱신의 경합**은 동일한 등급의 결함 평면이다. (a) **파생 수수료/보상 계정의 close**: `close_account` 스타일 경로가 lamport 환급(런타임 잔액 반환)을 프로그램 자체 원장(누적·위임·크레딧) 갱신보다 먼저 확정하면, 소유자가 이미 환급받은 lamport의 **원장 사본**이 남는다 — 재오픈(CPI 기준재평가로 동일 PDA 재생성 가능) 시 이중 지급. (b) **위임-수취 구조**: 보상 위임(수취인 별도 지정)이 있는 프로그램에서 수취인 계정의 폐쇄·대체가 위임 원장 정리와 비동기면, 파괴·재생성된 수취인이 구위임을 상속받는다. (c) **단일 트랜잭션 반복 증폭**: EVM 28회 재진입 ↔ Solana의 `invoke` 재귀·루프 CPI — 계좌 소유권·임대(lamport) 시스템은 트랜잭션 내 공급 변화량을 검증하지 않는다 — 가드는 프로그램 레이어(트랜잭션당 지급 상한·재진입 플래그·원장-원자성 assert) 뿐이다. EVM과 달리 글로벌 공급 자체가 증가하는 인플레이셔널 표면(브릿지 출구 환산)은 프로그램이 백킹을 주장하는 경우(SPL 토큰 mint)에만 성립 — mint 권한·동결 상태가 A204의 출구-환산 축(META-92)과 만나는 지점.

**A205 투영 — PDA 서명과 '호출자=서명자' 합법 경로의 무기화**: Seaport의 offerer==caller 서명-생략에 정확히 대응하는 Solana 구조는 **PDA 서명**이다 — 프로그램이 PDA로 서명한 CPI는 수신 프로그램이 `is_signer`를 참으로 본다(합법·설계된 경로). 결함 평면: (a) 사용자 제어 파라미터가 CPI **타깃 프로그램·계정 집합**을 고를 수 있으면(호출 자유도), 프로그램 자신의 PDA 서명이 **전달 컨트랙트의 standing approval**처럼 작동한다 — 임의 수신 프로그램이 자산-보유 PDA의 권한으로 체결을 수락하는 시장/컨트랙트가 존재하면 CHMPSTR과 동형. (b) 기존 무한 위임 대응물 = **토큰 위임(delegate)·SPL approve**의 상시 위임과 **세션 지갑·캡 트랜잭션**의 장기 승인 — 접촉 가능한 잔액 최소화(유한·만료형 위임)가 A205 방어 2와 동일. (c) 타깃 고정: Anchor 정적 타입 CPI·Program ID assert가 EVM 화이트리스트 CPI에 대응 — 사용자 서명 프런트엔드가 호출 대상을 서버에서 받아 구성하면 keeper/프론트 인접 평면에서 동일 결함이 재현될 수 있다(레드 12-05 5채널 keeper 가드와 정합).

**전역 체크리스트 2항목 신규**:
- **309. ☐ (A204 렌즈)** 보상 위임·파생 계정 close 경로 — lamport 환급(계정 소멸·밸런스 반환)이 프로그램 하위 원장(위임·누적 크레딧) 갱신보다 먼저 확정되는가? 폐쇄 직후 재오픈(CPI rent-환급 우회)에서 원장 사본이 이중 청구로 살아나는가? 단일 트랜잭션 내 close→재생성→claim 반복의 상한이 있는가?
- **310. ☐ (A205 렌즈)** 사용자 제어 파라미터가 CPI 타깃·계정 집합을 고를 수 있는가(임의 타깇 호출)? 프로그램 PDA 서명(= 호출자=서명자 합법 경로)이 자산-보유 계정의 상시 위임·세션 승인과 결합해 임의 수신 프로그램에서 체결을 통과할 수 있는가? 타깃이 정적 assert(Anchor 타입·Program ID)로 고정되어 있는가?

## Result-계약 패닉 — 공용 API가 Err를 약속하며 panic을 내면, 가드는 호출자의 기억 속에만 산다 (A206, Anchor #5392 ← 이슈 #5391, open · created 2026-12-05T07:05:10Z · 출시 0(최신 태그 v0.32.3 = 11-03) · 레드 2026-12-06)
**Mechanism**: `#[account(zero_copy)]` 생성 `try_deserialize_unchecked` — Result 시그니처에 패닉 표면 2개(`&buf[disc.len()..]` 슬라이스 + `pod_read_unaligned` assert). Anchor가 실어 나르는 호출 지점은 전부 길이 선검사(불변식의 **호출자 외주**) — 제3자 직접 호출자는 가드 없이 상속. 수정 = 침전지 내 `.get()?` + `try_pod_read_unaligned` + 경계값 5개(0·disc-1·disc·len-1·len+1) 회귀 테스트, 단 **판별자 무시는 테스트된 기능으로 명시**(`skips_custom_discriminator`) — 수정 후 계약 = 길이 검증·판별자 무검. A192(진입점 누락)의 역위상: 가드가 진입점 전부에 있으나 공용 침전지에 없다.
**Microstable risk**: **NOT ACTIVE(구조적)** — `try_deserialize_unchecked|try_from_unchecked|zero_copy|AccountLoader|pod_read|bytemuck|new_unchecked` 프로그램·keeper 전건 0매치 · keeper 비-테스트 unwrap/expect: 코어 6파일 0 + `config.rs:872`(사전검사 수반) + `utils.rs` 10(뮤텍스 포이즌).
**Sources**: https://patch-diff.githubusercontent.com/raw/coral-xyz/anchor/pull/5392.diff · https://api.github.com/repos/coral-xyz/anchor/issues/5391

## 센티널 충돌 — 미파싱 타깃이 와일드카드 모드로 흡수되면, 오타 하나가 파괴 조치의 범위를 '전부'로 확장한다 (A207, agave #17301 + #17260(제2인스턴스), open · created 2026-12-05T11:07:39Z / 12-02T16:26:27Z(창 내 갱신 12-04T23:00Z) · 레드 2026-12-06)
**Mechanism**: `solana program close <addr>`의 비-엄격 파서 `pubkey_of` 실패 → None — 이 None은 `if matches.is_present("buffers") { None }`의 **합법 와일드카드 모드**와 충돌 → '하나 닫기'가 '권한 일치 버퍼 전부 닫기'로 조용히 확장. 수정 = `.validator(is_valid_pubkey)` + `pubkey_of_signer(...)?` 전파. 제2인스턴스 #17260: accounts-db `load()`의 NotFound/FilteredOut(0-lamport)/Loaded 3상태가 Option의 None으로 접힘 → 3-값 `AccountLoadResult`로 분리. 불변식: **구별되는 상태는 센티널 하나에 접히지 않는다**(에러 상태는 기존 '모두/기본' 센티널과 절대 공유되지 않는다).
**Microstable risk**: **NOT ACTIVE(실측 닫힘)** — 유일 `close = claimant`(lib.rs:2515)은 Signer에 정적 바인딩 · keeper pubkey 파싱 6지점 전건 fail-loud `with_context(...)?`(config.rs:287/292/806 · utils.rs:1025/2084) · `Option<Pubkey>` 0매치. LATENT: 문자열 타깃 → 폴백 세트 확장 관리 도구 도입 시.
**Sources**: https://patch-diff.githubusercontent.com/raw/anza-xyz/agave/pull/17301.diff · https://api.github.com/repos/anza-xyz/agave/pulls/17260

## 오류 경로의 인증된 요청 에코 — 자격증명이 오류 텍스트로 복사되면, 장애 보고서가 키 유출 채널이 된다 (A208, agave #17303, open · created 2026-12-05T11:33:59Z · 출시 0(최신 v4.5.0-rc.1 = 11-27) · 레드 2026-12-06)
**Mechanism**: `#[error(transparent)] Reqwest(#[from] reqwest::Error)` — reqwest Display가 요청 URL 전체를 포함하므로 경로/쿼리/userinfo의 제공자 API 키가 오류 Display/Debug로 로그·티켓에 복사. 수정 = `#[from]` 제거 + custom `From`의 `url_mut()` 세척(스킴·호스트·포트 보존) + Display·Debug 양측 비밀-부재 단언 테스트 2. Keeper 실측: 비-테스트 `error = %err` **38지점**(RPC 경로 6+: agent_loop.rs:139/150/191/255/279/366) — 운영자 공급 `rpc_url`(config.rs:118)이 키-내장 URL이면 전송 실패마다 로그 에코. 수정 미머지 + keeper/Cargo.lock 부재로 핀 불가.
**Microstable risk**: **PARTIAL-LATENT** — 채널(38 Display 사이트) 실재, 비밀(키-내장 URL)은 운영자 구성 조건부. 완화: 오류 로깅 전 URL 스킴·호스트만 남기는 래퍼 또는 키가 URL 밖(헤더)인 엔드포인트 사용.
**Sources**: https://patch-diff.githubusercontent.com/raw/anza-xyz/agave/pull/17303.diff

## Solana-Specific Defense Checklist Update
311. ☐ **Result 시그니처 공용 API의 패닉 경로 대조 (A206 ← Anchor #5392/#5391)**: (a) 라이브러리/모듈의 Result 반환 `pub fn` 중 본문에 `unwrap/expect/직접 슬라이싱`이 있는 것을 분리 열거하고 (b) 각 패닉 지점의 **가드가 침전지 안**에 있는지 호출자 열거로 확인 — 가드가 호출자에만 있으면(A192 역위상) 문서화된 의무로 명시하며 경계값(0·disc-1·disc·len-1·len+1) 직접 호출 테스트를 추가하라. Anchor 커스텀 역직렬화 도입 시 `try_deserialize_unchecked` 직접 호출 금지 + 판별자 무검(수정 후에도) 상기.
312. ☐ **파괴 조치의 타깃-파싱 실패가 센티널 폴백인지 대조 (A207 ← agave #17301/#17260)**: (a) close/sweep/burn/revoke/transfer 계열 CLI·스크립트·엔드포인트에서 타깃 인자 파싱 실패 경로를 추적 — 실패가 `Option::None`·빈 값으로 흡수되고 그 값이 "all/기본/전체" 모드와 공유되면 즉시 early-return(err)로 분리하라 (b) 열거 불가능 입력(파일 경로·base58 오타)을 무효 타깃 테스트 케이스로 포함 (c) API가 NotFound/FilteredOut/Loaded를 구분하지 않으면 enum 분리를 요구하라.
313. ☐ **오류 텍스트의 자격증명 에코 점검 (A208 ← agave #17303)**: (a) 모든 `error = %err`/`{:?}` 로깅·에러 보고 지점에서 err 체인에 URL·헤더·토큰을 문자열화하는 타입(reqwest::Error 등)이 있는지 대조 (b) RPC 엔드포인트 자격증명은 URL(경로/쿼리/userinfo)이 아닌 **별도 헤더/환경 변수**에 두는 운영 규칙 채택 (c) agave #17303 병합·출시 후 solana-client 업그레이드 창을 확보하고 그 전까지 keeper 로그의 열람 범위(집계·티켓 공유)를 키 신뢰 도메인에 한정하라.


## 권한 자기복제 — grantRole은 키 로테이션을 무효화한다: 침해 단위가 키에서 역할로 이동한다 (B125 강화 ← Hegic/Arbitrum, 2026-12-06, ~$1.88M · 블랙 2026-12-07)
**Mechanism**: admin EOA(2022 런치 이후 미회전) 장악 → 자금 함수 직접 호출 없이 `grantRole(DEFAULT_ADMIN_ROLE, attacker_contract)` — 공격자가 **스스로 유효 신원을 발급** → onlyRole 게이트(setBenchmark·replenish·withdraw·payOut) 전부 통과 → USDC.e 1.58M + USDC 300K 인출. 불변식: **자기복제 가능한 권한은 침해 단위가 키가 아니라 역할 자체다** — 키 폐기·회전 후에도 복제 신원이 잔존하므로 치료 = 철회(revoke/renounce)+재발급이며, 게이트는 신원의 계보(발급자)를 검증하지 않으므로 복제 신원은 항상 정상으로 관측된다.
**Microstable risk**: **NOT ACTIVE(구조적)** — `grant_role|set_authority|assign_role|add_signer|grantRole` lib.rs 전건 **0매치**. 인접 경로 2의 방어 실측: ① 에이전트 등록 `register_agent`(lib.rs:434) = 무허가 자기 등록 + 스테이크 에스크로(:446 system transfer — 자기 자금) — 경제 행위자 입장(슬래시 대상)이지 권한 보유자가 아님 ② 키퍼 회전 `rotate_keeper_set`(:1895-1933) = `require_keeper_quorum` 2-of-3 + 타임락(`pending_keeper_activation_slot` — FIX PTV2-015/PTV3-022) + `validate_keeper_set`(default·중복 거부) — 단일 서명자가 세트를 자기 키로 교체 불가. 관측: `slash_agent`의 `let _ = reason;`(:631) + emit! 0 — 슬래시 근거 온체인 미기록(사후 관측성 약점 — 캐리, 권한 남용의 증거 평면).
**Sources**: PeckShield ALERT 최초 보고 12-06T16:18Z · Dune dominance-analysis-3(인출 재구성 2,679B 직독 · grantRole 복제·2022 admin EOA 좌표)

## 분배기 이중 권한 — 하나의 키가 무담보 발행과 기존 자산 스윕을 동시에 연다 (B15 강화 ← Dory/Arbitrum, 2026-12-06, ~$2.31M · 블랙 2026-12-07)
**Mechanism**: 보상 분배기 권한 탈취(침해 전달 경로 미공개) → 12-06T11:36Z(블록 354,043,896) 1,000,000 DORY 무담보 민트 — **총공급 1,033,493의 96.8%**(지배 손실의 주성분이 인출이 아니라 발행) + 10:35Z~ 2,251 주소에서 33,493 DORY 스윕(114 tx, 3.2% — 메커니즘 미공개 · RCA 대기). 불변식: **발행 권한과 이동(스윕·출금) 권한이 하나의 컨텍스트(키·역할)에 공존하면 단일 침해가 두 손실면을 동시에 실현한다** — 분리(별도 키·별도 한도·별도 다중서명)가 없으면 지갑 보호가 mint face에 무방비.
**Microstable risk**: **NOT ACTIVE(구조적 — 민트면 = A6 캐리로 수렴)** — SPL 위임 평면 부재: `delegate|SetAuthority|approve` **0매치**(raw `invoke` 2사이트 전부 System 고정: :446 agent→escrow 스테이크 · :3002 rent 충전 — 타깃 프로그램 정적). 민트면: 유일 권한-보유 비대칭 = **A6**(Deposit :2320 `mint::authority = protocol_state` 핀 vs Redeem :2395 핀 부재 — CRITICAL day 121) · 무담보 발행 구속: MAX_MINT_PER_TX(:63/:1040) · MAX_MINT_PER_SLOT ppm(:61/:192/:343/:2053) · flow-control 슬롯 카운터(:4250-4252) · assert_invariants(:3505). 스윕면: 사용자 ATA는 사용자 서명 없이 이동 불가(burn CPI `authority: user` :1360-1370 — A10 캐리의 양면: LP 싱크 부재는 위험, 프로그램-주도 임의 스윕은 구조적으로 불가).
**Sources**: Blockaid 실시간 경보(12-06T10:35Z·11:36Z · 블록 354,043,896 · 1,000,000/1,033,493 · 2,251 주소/114 tx 인용) · Dune(dominance-analysis-3 계열 재구성)

## 평면-경계 주소 트렁케이션 — 센티널 주소가 다른 평면의 서명 재료로 위조된다 (A129+ed25519 패밀리 강화 ← Hydration 근본원인 GHSA-2w4h-mjq7-6gw7 · 블랙 2026-12-07)
**Mechanism**: Frontier(Substrate↔EVM) `EnsureAddressTruncated`: ① ed25519 검증이 소수차수 공개키를 거부하지 않음(사키 없이 유효 서명 생성) ② Substrate 계정을 **첫 20바이트 일치만으로 EVM 주소로 취급** ③ 0 주소 금지 규칙 부재 → 첫 20바이트가 전부 0인 ed25519 키쌍이 `address(0)`으로 **통과** → renounced(소유권 폐기) 컨트랙트 onlyOwner 통과 + Ownable2Step 소유권 승계 → $115M 무허가 전송(GHSA-2w4h-mjq7-6gw7 발행 · repo 12-03 아카이브). 불변식: **평면-경계 축소(32B→20B)는 센티널 주소의 「아무도 키를 못 갖는다」 가정을 해체한다** — 센티널 안전성은 전체 길이·평면 분리에서 나온다(축소된 축에서 유효 서명 재료가 충돌 가능하면 센티널 = 권한이 된다).
**Microstable risk**: **NOT ACTIVE(구조적+가드 3계층)** — Solana Pubkey = 32바이트 전체 비교(**트렁케이션 평면 부재**) · `Pubkey::default()` = System Program ID(서명 불가 — 「아무도」가 문자 그대로 아무도). `Pubkey::default()` 16 사이트 전수 분류: ① **센티널-거부 가드(실패모드의 역방향)** — :772/:794/:3155 `pyth_price_feed != Pubkey::default()` require · :4585-4591 `validate_keeper_set`이 default+중복 거부(테스트 :4589 실재) ② 미설정 sentinel 초기화 — :186/:337/:1924/:2047 pending_keeper_set · :4248 protocol_state init · :3099/:3108 vault init(oracle/pyth 미설정 → 이후 `update_vault_oracle`가 실값 바인딩, 사용 경로는 ① 가드가 차단) ③ lazy-init 클레임 — :1182 `owner == default` → 청구자 바인딩 + :1186 `require_keys_eq!(owner, user)`(충돌 부재). keeper 서명 평면: Hermes 업데이트는 **Wormhole VAA 게이트**(hermes.rs:190-209 `trim_vaa_signatures`·`parse_guardian_set_index` — 수동 ed25519 검증 아님) — 소수차수 축은 Frontier EVM 래핑 결함(온체인 프로그램 미해당) · LATENT 관측: solana/Cargo.lock에 curve25519-dalek **3.2.0+4.1.3 이중 버전**(wormhole 계열 경유 — verify_strict 사용 여부 미실증, 관측 제한).
**Sources**: https://github.com/advisories/GHSA-2w4h-mjq7-6gw7 · https://github.com/polkadot-evm/frontier (12-03 아카이브 직확인) · cybersixt.io 재귀속 보도(2026-12-06 17:03Z 게시 · 솔루션팀 컨펌 — EnsureAddressTruncated·소수차수·첫 20바이트·Ownable2Step·$115M 인용) · 로컬 keeper/src/hermes.rs(VAA 파이프라인 직판독)

## Solana-Specific Defense Checklist Update
317. ☐ **권한 철회 플레이북 ≠ 키 로테이션 (B125/Hegic 렌즈)**: (a) 관리 키 침해 시나리오 대응 문서가 키 폐기·회전과 별도로 **자기복제 가능한 역할(DEFAULT_ADMIN·MINTER·UPGRADER 등)의 전수 열거 → 철회(revoke/renounce) → 재발급 승인** 순서를 포함하는가 (b) 역할 부여 이벤트(grantRole 계열)의 온체인 감사·알림이 **계보(발급자→수신자)**를 기록하는가 — 없다면 복제 신원은 관측되지 않는다 (c) admin 서명 키의 장수(배치 이후 경과)를 키 위험 지표로 추적하는가.
318. ☐ **이중 권한 컨텍스트 인벤토리 (B15/Dory 렌즈)**: (a) 하나의 키·역할·컨트랙트가 **공급 팽창면(민트·한도 상향·총공급 변경)**과 **기존 자산 이동면(스윕·출금·이체)**을 동시에 소유하는가 — 소유 시 분리(별도 키·별도 한도·별도 다중서명·별도 타임락) (b) 무담보 발행의 상한(회전당/슬롯당/총공급 대비)이 존재하고 침해 시 실현 가능 손실이 유한한가 (c) 스윕·배치 전송 기능의 권한이 **수신자 자산의 소유자 위임(사용자 승인)**에 기반하는가 프로그램 자체 권한에 기반하는가.
319. ☐ **주소-평면 혼동 좌표 (A129/Hydration 렌즈)**: (a) 주소 비교·소유권 검증이 **평면-경계(체인 간 파생·포맷 변환·잘림)를 넘나드는가** — 32B→20B 트렁케이션, 계정명/로컬파트 잘림, 멀티체인 주소 파생 포함 (b) sentinel/시스템 주소(0 주소·SystemProgram·PDA vs 관리자 키)가 **다른 평면의 유효 서명 재료로 위조 가능한가** — 위조 가능하면 sentinel 비교를 권한 게이트에 쓰지 마라 (c) 외부 서명 검증(ed25519 계열)이 **소수차수·비정규 공개키를 거부하는가**(verify_strict 등가) — 완화된 서명-평면 검증은 평면 축소와 동일한 충돌 표면을 만든다.

## Option-Folded Argument Validation — '무효'와 '부재'가 Option 하나에 접히면, 무효 인자는 기본 경로로 조용히 흡수된다 (A209, agave #17114, open 2026-11-26T15:06:55Z·창 내 갱신 12-06T08:23Z·미머지·master 미반영·미출시)
**Mechanism**: agave CLI `resolve_derived_address_program_id`가 `Option<Pubkey>`를 반환 — `pubkey_of` 파싱 실패(무효 program-id)가 None으로 접히고, 그 None은 "인자 부재"와 구별 불가(무효≡부재). 접힘이 호출 지점마다 다른 실패 모드로 구현: ① `create-address-with-seed` = `.unwrap()` 패닉(exit 101) ② `find-pda` = generic "PROGRAM_ID" 에러 ③ **`parse_transfer` = 접힌 None을 `CliCommand::Transfer`에 실어 보내 실행 계층 `Some(seed).zip(None)` → 파생주소 이체의 조용한 일반 이체 강등(자금 = PDA 대신 베이스 지갑)**. 수정 = `Result<Option<Pubkey>, CliError>` + `.transpose()`(무효=Err "Invalid program id"·부재=Ok(None)) + 호출 3지점 `?` 전파 + 테스트 3. 불변식: **운영자 입력의 무효/부재는 타입으로 분리되어야 한다 — Option 하나에 접히면 '기본 경로'가 무효 입력을 흡수해 명령 형태를 강등한다.**
**Microstable risk**: **NOT ACTIVE(구조+실측 닫힘)** — ① CLI 파생주소 표면 전건 0(`derived-address-seed|create-address-with-seed|find-program-derived-address` 트리 0 · keeper CLI 셸아웃 0 · `.zip(` 0) ② keeper 권한-리졸버 `read_upgrade_authority`(utils.rs:933-1001)는 **이미 수정 후 형태**(bincode 디코드 실패 전건 Err; `Ok(None)` = `ProgramData.upgrade_authority_address` 온체인 폐기 사실만) + `enforce_upgrade_authority_pinning`(:1003-1056) env 부재/빈값/무효 pubkey 전부 fail-closed ③ 온체인 PDA 유도 9지점 = 상수 시드+프로그램 ID 고정(운영자 공급 program-id 평면 부재) · lib.rs `unwrap_or(Pubkey::default())` 0 · hermes.rs:99 `target_governance_authority` = dead field. **잔여 관측(비-게이트)**: `derive_selection_seed`(agent_loop.rs:477-498) `protocol_nonce`/`recent_blockhash`의 `.ok().unwrap_or_default()` = RPC/디코드 실패를 시드 입력 0으로 접힘(엔트로피 관측 평면 — 자금 경로·명령 형태 불변). LATENT 트리거: 운영 스크립트의 `solana transfer --derived-address-*` 채택.
**Sources**: https://api.github.com/repos/anza-xyz/agave/pulls/17114 (본문 직독 — zip 폴드·wallet.rs:489 패닉 서술) · https://patch-diff.githubusercontent.com/raw/anza-xyz/agave/pull/17114.diff (4,848B 전문) · https://raw.githubusercontent.com/anza-xyz/agave/master/cli/src/wallet.rs (L393 미머지 재실측) · https://api.github.com/repos/coral-xyz/anchor/pulls/5381 + issues/5363 (A193족 5호) · 로컬 keeper/src/utils.rs:933-1056 · agent_loop.rs:469-498 · 트리 전체 CLI-표면 grep

## Solana-Specific Defense Checklist Update
320. ☐ **무효-대-부재 옵션-접힘 감사 (A209 ← agave #17114)**: (a) 운영자 입력(CLI 인자·env·설정 파일)을 `Option`으로 반환하는 모든 리졸버에서 **무효 값=Err, 부재=Ok(None)**이 타입으로 분리되는가(`Result<Option, E>` — keeper `read_upgrade_authority`를 양성 대조군으로) (b) 접힌 인자가 실행 계층에서 `zip`/폴백/기본 경로로 이어져 **에러 없이 다른 합법 명령 형태로 강등**되는 경로가 있는가 — 자동화 지급 스크립트의 `--derived-address-*`·`--with-*`류 인자 전수 점검 (c) 파생주소가 통제 수단(에스크로·번 주소·록업)이라면 파생 실패가 **조용히 베이스 주소 지급으로 우회**되지 않는가(실패 전파 `?` 또는 사전 `.validator()` 검증).


## Solana-Specific Defense Checklist Update — 2026-12-08 blackteam batch

**Superfluid A210 렌즈 — Microstable 구조 좌표**: Solana/Anchor에는 EVM형 콜백(훅) 평면이 없고, 등록 평면은 `register_agent :434-457`의 스테이크-에스크로 **셀프 등록**(`validate_registration_stake` + system transfer agent→escrow, 운영자 승인 서명자 부재) — 승인-평면 직통 축은 구조적으로 비활성. 보존 창은 `assert_invariants`(:1222) 장부↔볼트 대조로 수렴(A6/A10 캐리 locus와 동일). serde_json 0649/0650의 "값-내용 재파싱 축"은 keeper의 typed 역직렬화(hermes.rs:465 `HermesLatestResponseWire`)에서 경로 미사용 — 단 원격 응답의 **Value-선행 파싱 리팩터링**은 0650(스택 오버플로 DoS)을 즉시 활성화하므로 파싱 타깃 타입이 변경 감시 대상. Anchor #5392(zero-copy 길이 패닉→Err)는 zero_copy 0매치 프로그램에 구조적 비활성 — 수정 미출시(v0.32.3=2026-11-03) 상태이므로 **Anchor 버전 상향 시 changelog 확인 항목**으로만 유지.

323. ☐ **승인-평면 등록 감사(A210/Superfluid)**: 프로토콜의 신뢰 루트 발급(팩토리·앱·프로버·에이전트 등록) 중 **인간 승인만으로 특권이 발급되는 경로**가 있는가 — 있다면 (a) 승인 요청 출처 검증(GitHub 이슈·이메일 등 아웃밴드 채널 요청의 신원 확인) (b) 등록 컴포넌트가 받는 **콜백/훅 특권의 권한 상한**(등록만으로 잔액 이동 가능한가 — 콜백 창 내 **잔액·상태 보존 검증** 존재 여부) (c) 등록 철회 절차의 시간 상한(Superfluid: 승인 11-20→철회 12-04 = **14일 노출** — 철회 SLA)
324. ☐ **JSON 파싱 의존성 버전-경로 이중 감사(serde_json 0649/0650)**: 신뢰 불가 JSON(원격 응답·외부 피드)을 파싱하는 크레이트가 RawValue/Value 특수 경로 어드바이저리 영역 버전(serde_json <1.0.157)에 있는가 — (a) 양 록 버전 실측(Microstable: **1.0.149 → LATENT 노출**) (b) 콜사이트 전수가 typed(`from_str::<T>`)인가 — `Value`/`RawValue`/Map-경유 파싱 0매치 grep 실증 (c) 원격 입력 사이트(hermes.rs:465)는 Value-선행 리팩터링 시 즉시 활성화됨을 변경 감시에 등록 (d) 패치: `cargo update -p serde_json` ≥1.0.157
325. ☐ **사용자 유발 AMM 리저브 조작 경로 감사(A2족/MSTFinance)**: 사용자 도달 가능한 프로토콜 흐름(deposit·redeem·구독·청구)이 **외부 AMM 풀의 잔고·리저브를 당기고 리셋(reset/sync/skim)**하는 권한 연산을 소유하는가 — 소유 시 (a) 운영자 전용·다중서명 분리 (b) 리셋 후 동일 tx 내 스왑 금지 또는 지연 (c) 리저브 리셋 이벤트 감사 트립와이어(Microstable 프로그램: pool/swap/jupiter 0매치 — keeper 리밸런스만 존재, `max_rebalance_slippage_bps` 가드·운영자 트리거)

### 2026-12-08 — 표현-손실 수량 강등(A211)의 Solana 평면 투영 + 게이트 1(☐326)

**A211(agave #15858 — solana-clap-v3-utils `Amount::to_raw_amount` 절단 캐스트)**: Solana CLI 도구체계의 수량 파싱 표준 경로(clap-v3-utils → spl-token CLI·single-pool CLI)가 십진 문자열 → f64 → `as u64` 절단을 수행 — "8.50228288" → 8_502_282_879(1 lamport 미달). **Solana 평면 확장**: (a) 온체인 u64 lamports/원시량 도메인은 무관 — 손실은 클라이언트·운영 파싱 평면에서 발생 (b) Anchor U128/i128 직렬화 경계와 만나는 지점(값→u128 캐스트)에서도 동일 축 적용 (c) keeper 가격·수량 산출 경로의 모든 `f64 … as u64`는 round+범위가드 없이는 A211 인스턴스 — **트리 양성 대조군**: `scale_to_6dp`(keeper/src/price_feed.rs:189-200) = `.round()` + u64::MAX 가드 + 비유한 fail-closed(**#15858 수정형태 선구 구현**) · aig.rs:131 `.round()` · rebalance.rs:715-717 `.round()`.
**레드 큐 인계 처리(A74족 — RustSec 0658 compress-tools)**: 이름-검사 평면(`..` 문자열 검사) vs 심볼릭-해결 평면(링크 추적)의 이중면 — Solana 확장: CI/CD 아티팩트·keeper 업그레이드 번들이 tar/zip 해제를 수행하는 모든 경로에서 '이름이 합법'과 '해결이 무해'는 별개(A74 tar-rs 0067 계보에 zip/libarchive 인스턴스 및 평면-분리 계보 추가).

## Solana-Specific Defense Checklist Update — 2026-12-08 redteam batch

326. ☐ **수량 파싱 표현-손실 강등(A211)**: keeper·운영 스크립트·CLI에 십진 수량 입력(f64 경유)이 도입되는가 — (a) 모든 f64→정수 캐스트에 `.round()`+범위 가드+비유한 fail-closed(`scale_to_6dp` 패턴) 강제 (b) 10^6회 규모 파이프라인(에어드랍·배당·수수료)의 선언-실행 원장 대조(drift 트립와이어) (c) 15-16 유효숫자 초과 수량의 f64 경로 거부(십진-정확 파서 채택) — Microstable 현재: 수량 파싱 f64 표면 0·온체인 u64 raw 도메인·캐스트 86지점 전수 판독 완료(RT-2026-0325-03 폐쇄)

### 2026-12-09 — 부분 수정의 출시 경계 잔존(A213)의 Solana 평면 투영 + 게이트 1(☐333)

**A213(anchor #5405/#5392 — 생성 코드 역직렬화 패닉족의 부분 수정·미출시)**: Solana 평면 확장 — (a) **declare_program!** 매크로(외부 프로그램 IDL로 생성된 클라이언트)의 accounts.rs 역직렬화가 v1.2.2에서 checked 경로 1멤버 가드 부재 실측(짧은 계정 → 패닉 = 인덱서·키퍼 DoS) (b) `#[account]` Borsh/zero_copy의 **unchecked 슬라이스**는 전 태그(v0.31.1·v0.32.3·v1.2.2) 공통 — 직접 `try_deserialize_unchecked` 호출자만 노출(checked는 v0.31.1 기준 guard=2 안전) (c) 수정(#5392 zero_copy 1/5 + #5405 잔여 4)은 master 전용 — **어떤 태그에도 실리지 않음** → Anchor '버전 상향 = 해결' 통념이 이 결함족에선 거짓(master git 핀 아니면 전부 노출) (d) A206(#5392 Result-계약 패닉 축)과 A213(수정-완전성 × 출시-경계 축)의 분리 — 블랙 12-08 ss 각주 「Anchor 버전 상향 시 changelog 확인 항목」에 #5405 병리 추적 추가.

**Microstable 실측(전수)**: declare_program 0매치 · try_deserialize_unchecked 0매치 · 핀 anchor-lang 0.31.1 checked guard=2 · SPACE const 6/6 `8 + N` · keeper `wire::decode_account`(wire.rs:166) = 선검사→Err 전파 = **수정형태 선구 구현** → NOT ACTIVE(5중 비노출).

333. ☐ **Anchor 역직렬화 경계·출시 추적(A213 ← anchor #5405/#5392)**: (a) Anchor 버전 상향·`declare_program!` 도입·직접 `try_deserialize_unchecked` 호출 도입 시 — #5405 병합 및 **태그 출시 여부**를 changelog에서 확인( master-only 수정 = 핀 무효) (b) 커스텀 역직렬화는 `wire::decode_account` 패턴(길이 선검사 → disc 대조 Err → borsh Err → trailing-bytes 경고) 유지 (c) 계정 데이터 길이 경계값(0·7·8·9·disc 직후 잘림) 역직렬화 테스트 추가 (d) 어드바이저리 patched 범위의 소급 변동(sequoia `>=2.5.0`→`>=2.6.0` 사례) — '특정 버전 이상 안전' 스냅샷 기록 시 재확인 조건 명시.


## Solana-Specific Defense Checklist Update — 2026-12-12 redteam batch

### 2026-12-12 — 멀티프루프 캐시(A216)·기능 통합(A217)의 Solana 평면 투영 + A213족 정정(#5321 TS borsh 절단 검사 머지·미출시) + 게이트 2(☐341·☐342)

**A213족 — 태그 핀 무효화 지속(A216·A217과 무관하나 동일 검증 규칙)**: Anchor **#5321 "fix(ts): reject truncated fixed-width borsh values"** 머지(2026-12-09T13:54:41Z, base master — 블랙 12-12 'open' 기록은 merged_at 오독, API 재실측). **미출시**(최신 태그 v0.32.3 = 11-03, 39일 · patch-unreleased 30연착). TS 클라이언트 고정폭 borsh 절단값 기각이 master에만 — `@coral-xyz/anchor` 핀으로는 받을 수 없음.

**A216(멀티프루프 캐시-힛 우회)의 Solana/트리 평면**: 취약 크레이트 `ark-crypto-primitives`(RUSTSEC-2026-0664 · patched 0.5.1/0.6.1) — `solana/Cargo.lock` ark-* 9종은 전부 **solana-bn254 2.2.2(zk syscall 경유)**, ark-crypto-primitives·merkle 0매치. 체크리스트:
- (a) zk 계열 의존(solana-zk-sdk·spl groth16 등)에 ark-crypto-primitives가 **transitive로 재진입**하는지 — `cargo update`/lock 갱신마다 grep(name = "ark-crypto-primitives").
- (b) Merkle 멤버십(에어드랍·화이트리스트·상태루트 커밋) 신설 시 — opening별 독립 검증(Path::verify) 또는 캐시 히트 재비교; **공유 root 캐시가 '같은 노드'가 아니라 '같은 주소'의 증거**임을 리뷰 가이드에 명시.
- (c) zk 증명 검증(verify) 다중-증명 병렬 처리 도입 시 증분 캐시 사운드니스 점검(A114/B114·A216 족).

**A217(기능 통합에 의한 방어 비활성화)의 Solana/트리 평면**: agave #15066(12-09)가 워크스페이스 feature 통합 위험을 명문화 + `--unit-graph` 빌드 게이트(check_no_color)로 대응. 우리 트리:
- (a) `programs/microstable/Cargo.toml` `anchor-lang = { 0.31.1, features = ["init-if-needed"] }` — **normal-dep feature 선언**(워크스페이스 전체에 통합 전파). init-if-needed 재초기화 평면은 기존 벡터(A45족)로 관리 — A217의 새 지점은 이 선언이 **그래프 단위 상태**라는 것(멤버 추가·의존 증가 시 통합 변화 추적 필요).
- (b) keeper(clap·serde·reqwest·tokio·tracing-subscriber) feature는 기능 활성형 — 방어 비활성형 아님.
- (c) 자체 `#[cfg(not(feature = …))]` 방어 0개 — 현재 비활성화 표면 없음. **anchor-lang 자체의 feature-게이트 방어**(예: `no-log`·`no-idl`류)가 통합으로 꺼지는 시나리오는 상위 의존의 features 선언으로 좌우됨 — `cargo tree -f "{f}" -i anchor-lang`로 통합 상태 관측 가능.

**☐267 종결(agave 계정-스캔 RPC 폐기)**: v4.5.0 stable 폐기(deprecated since 4.5.0) 실탑재 + #17348(12-11) 스캔 인자 폐기. keeper 스캔 메서드(getProgramAccounts 등 6종) 전수 0매치 → 5.0 제거 시 파손 없음. 관측만 유지.

**게이트**: **☐341**(Merkle 다중 검증면 신설 시 opening별 독립 검증/캐시 재비교) · **☐342**(의존성 추가 시 not(feature)-게이트 방어 통합 상태 점검 + `--unit-graph`류 빌드 게이트 도입 검토).


### 2026-12-13 — A218(epoch-저장 레이트 vs live 레이트 이중 사본)의 Solana 평면 + 가격 편차 게이트의 leg 대칭

**A218(Hylo, Solana 스테이블 — 2026-12-11 22:16Z, ~$5.19M·Earn Pool 9,863,670 hyUSD 소각)의 Solana 특화 좌표**:
- (a) **LST 레이트의 무거래 왜곡**: SPL Stake Pool의 환율은 `풀 SOL / 유통 LST`이므로 **풀 현금계정에 대한 직접 `system_instruction::transfer`**(mint 0)만으로 레이트가 오른다 — DEX 가격 조작(A3)과 달리 슬리피지·유동성 제약이 없고 비용 = 기부액 전부(대부분 리저브에 잔존 → 다른 LST 보유자에게 귀속 = Hylo의 $1.61M). 공격자는 그 비용(~$1.4M)을 상환 초과지급으로 회수.
- (b) **epoch 캐시**: `Clock::epoch` 경계로 갱신되는 저장 레이트(Solana epoch ≈ 2일)는 슬롯 단위 소비 경로와 **최대 1 epoch의 갭**을 갖는다. 두 사본을 서로 다른 leg(자산-차입 vs 부채-장부)에 공급하면 그 갭 = 공격자의 마진.
- (c) **선손실 풀 자동 결제**: 「지급 > 장부」 차액을 별도 인스트럭션 없이 같은 tx에서 풀 토큰 burn/sweep으로 정산하면 유일한 브레이크는 사후 정지(Hylo 13분 — 공격은 그 전 12초에 완료)뿐이다 — tx 내 소각량 상한·per-slot 흐름 한도·풀 잔고 비율 상한이 없으면 1슬롯에 풀 대부분이 소각된다.
- (d) **수수료는 억제력이 아니다**: Hylo는 공격 11회에서 $2.68M(소각액의 27%)을 수수료로 보유 — 지급이 장부를 초과하는 한 수수료는 공격자와 프로토콜의 쌍대 수익.

**Microstable 트리 실측(day 127)**: LST/환율 자산 0(4 평가 스테이블 USDC·USDT·DAI·USDS — Pyth 직접 USD pubkey 핀 :97-100) · `.balance` 0 · `exchange_rate|xrate` 0 · 선손실 풀 0(`stability|earn_pool|first_loss`) · `rebalance` = 가중치만(:1534-1618·:1608) → A218 본체 ✅ 구조적 부재. 잔여 = **소비 시점 편차 게이트의 leg 비대칭(PT-BLACK-1213-01, MEDIUM)**: mint는 선택 볼트 단일 degraded 거부(:994)+명시적 `validate_spot_vs_twap`(:997) vs redeem `degraded_redeem_vaults < 4`(:1255 — 3/4 허용, 할인 하한 5% :3811-3812) + mint CR 분모 `total_collateral_value`(:3528-3541·:1174-1178)가 **미선택 볼트 가격을 무검증** 소비. LATENT = Pyth 퍼블리셔/키퍼 게시 편차(HERMES-H1·A3 수렴). 관측 정정: 2.5%(:78)는 per-update 클램프가 아니라 소비 시점 게이트(:3588-3594·:3627).

**☐267·agave 비보안 커밋**: #17348(12-11T18:04Z) 계정-스캔 인자 폐기 — 레드 12-12 종결 기흡수(관측만 유지).

**게이트**: **☐347**(환율 기반 가격 담보 승인 계약) · **☐348**(가격 편차 게이트의 leg 대칭).

347. ☐ **환율 기반 가격 담보 승인 계약(A218 — Hylo)**: LST·LRT·이자부 스테이블·공유 리저브 토큰을 담보/예치 자산으로 승인하기 전에 — (a) 자산-차입 leg와 부채-장부 leg가 **같은 레이트 사본·같은 슬롯**을 소비하는지(두 사본 금지 또는 live>cached일 때 cached 채택) (b) 리저브 토큰 잔고 vs 장부 델타(기부·직접 송금)를 감지하는 인벤토리가 있는지(잉여의 귀속처 명시) (c) 선손실 풀 자동 결제에 tx당·슬롯당 소각 상한과 풀 잔고 비율 트립와이어가 있는지 (d) 수수료가 초과지급 마진보다 큰지(아니면 수수료는 쌍대 수익) — 4충 전부 통과 시에만 승인.
348. ☐ **가격 편차 게이트의 leg 대칭(A218 잔여 — PT-BLACK-1213-01)**: 모든 자산 흐름 인스트럭션(mint·redeem·청산·rebalance·파생 지급)이 **동일한 degraded 임계**(선택 볼트뿐 아니라 분모에 들어가는 전 볼트)를 적용하는지 — CR/솔벤시 분모 함수(`total_collateral_value`류)가 편차 상태 가격을 배제하거나 `min(price, twap)`으로 클램프하는지, 완화형 할인(redeem `degraded < 4`·하한 5%)이 degraded 볼트 수에 비례해 스케일되는지 — 인스트럭션×게이트 매트릭스를 테스트로 고정.

## Solana-Specific Defense Checklist Update — 2026-12-13 redteam batch

### 2026-12-13 — 위치 결합의 이름-맹목(A219, Anchor #5418 TS 코더 const 제네릭 길이)의 Solana 평면 투영 + 절단-수용 축의 제2 디코더 확장(#5323) + A193 쌍둥이 분기(#5298 open·#5299 머지) + 게이트 1(☐349)

**A219(위치 결합의 이름-맹목)의 Solana/Anchor 평면**:
- (a) **결함의 존재 범위 = 공개 태그 전체**: `ts/packages/anchor/src/coder/borsh/idl.ts` `resolveArrayLen`의 `genericArgs.find((g) => g.kind === "const")` — **v0.31.1(우리 핀)·v0.31.3·v0.32.3·v1.2.2 전부 1히트**(태그 raw grep 2026-12-12T18:4xZ · master raw도 1히트 = 수정 #5418 미머지). 즉 **`@coral-xyz/anchor`로 IDL 구동 디코딩을 하는 모든 Solana TS 클라이언트가 결함 보유** — 트리거(한 필드에 const 제네릭 길이 2개 이상 = 중첩 배열 `[[u8; N]; M]`)가 있는 타입에서만 발화.
- (b) **Anchor 특화 좌표 — 선언에는 이름이 있고 사용점에는 없다**: IDL `generics`는 **정의 쪽**이 `{kind:"const", name:"N", type:"usize"}`(이름 있음), **사용점**이 `{kind:"const", value:"2"}`(이름 없음). 사용점 목록에서 길이를 풀 때 **위치(선언 순서)** 가 유일한 단서가 되며, #5418 수정조차 `param` 미부착 목록에 **위치 폴백을 유지**한다("Argument lists without names keep the current positional fallback") — "위치 = 이름의 증거" 가정이 수정 후에도 남는 지점. 리뷰 규칙: *IDL 구동 코더의 모든 길이·타입 조회는 `g.name === len.generic`식 **이름 일치**를 써야 하고, 이름 없는 목록은 길이 1일 때만 수용해야 한다.*
- (c) **Rust 쪽은 무관**: `anchor-client`(Rust)·`anchor-lang` 계정 역직렬화는 정적 타입 → 동적 길이 해석 없음. 결함 평면 = **TS/JS 코더 전용**(`BorshCoder`·`coder.accounts`·`coder.types`·`accounts.size`). keeper(`anchor-client 0.31.1` + 수제 borsh `wire.rs:181`·`hermes.rs:499`·`oracle.rs:494`)는 비해당.
- (d) **파생 상실 모드**: `accounts.size()` 과소 보고(7→5) → `getProgramAccounts` `dataSize` 필터 사용 클라이언트에서 **계정 미검색**(무결과 = 정상 오판) + 디코딩은 **성공**하되 배열 뒤 필드가 어긋난 오프셋에서 읽힘(encode만 throw = 디버그 시 라우드, 운영 디코딩은 무음).

**족 갱신 — 절단-수용 축(A126/A203/A213)의 제2 디코더(#5323, open — 창 내 리베이스·리팩터)**: #5321 = `ts/packages/borsh` 고정폭 값 · **#5323** = `ts/packages/anchor/src/program/token-account-layout.ts`(**`buffer-layout` 직접 사용**, borsh 아님)의 `decodeTokenAccount` — `Buffer.slice` 클램프로 **close authority까지 못 미치는 잘린 계정을 수용·다른 주소 보고**(mainnet 실측 1B 부족 → 다른 주소, 32B 부족 → `1111111…` · 165길이 중 32개 무음) + `COption` None 가지의 **예약 32B 미요구 null**. SPL `Pack` LEN=165가 거부하는 바이트를 클라이언트가 수용 = **수용 도메인 비대칭(A203)**. 리뷰 규칙 보강: *역직렬화기 감사는 '어느 라이브러리'가 아니라 **패키지 안의 모든 고정폭 읽기 경로**(borsh·buffer-layout·수제 `slice`)를 열거* — `Buffer.subarray/slice`는 **짧은 입력에서 던지지 않고 클램프**한다는 전제를 명시하고 필드별 `assertReadableBytes`류 선검사를 요구한다(#5323 수정 형태 — 전체 버퍯 검사는 Token-2022 확장 바이트를 깨므로 필드별).

**홀드 — A193의 표면 분할**: **#5299**(deploy 타깃 ≠ Anchor.toml 선언 → 경고) **머지 2026-12-10T17:29:15Z** · **#5298**(깨진 Anchor.toml → Solana CLI 설정 낙관 폴백 = **mainnet 기본값** 방지) **open** → "선언≠실행" 축에서 **경고 쪽만 master**, 자금 경로(클러스터 전환) 쪽은 미머지. Microstable ☐274(`anchor_version = "0.31.1"` 버전 핀 LATENT) 그대로. **#5293**(Anchor.toml 재기입 시 주석·서식 보존 — `toml_edit`, 머지 12-10T16:27:12Z): `anchor config set`의 전체 재기록이 **사람 검토 흔적을 지우는** 변형(A193족 각주). 전부 미출시(태그 v0.32.3 = 11-03, 40일).

**Microstable 트리 실측(day 127)**: const 제네릭 매개변수 0 · 제네릭 struct/enum 21개 = 프로그램 20개 전부 `<'info>` Accounts + keeper `SecondaryRpcRuntime<'a>`(수명 전용) → **A219 NOT ACTIVE(타입-수준)** · 노출 실재 = `@coral-xyz/anchor@^0.31.1`(취약 라인 1히트) + TS 디코딩 호출 `solana/tests/microstable.ts`·`devnet-e2e.ts`·`scripts/devnet-agents.ts`(계정 fetch — 전부 비제네릭 · IDL 소스 = 로컬 빌드 산출물 `anchor.workspace`/`target/idl/microstable.json` → 체인 IDL fetch 0) · `dataSize|memcmp|accounts.size` 0 · `decodeTokenAccount|TOKEN_ACCOUNT_LAYOUT` 0(#5323 미도달) · keeper = anchor-client 정적 타입.

**게이트**: **☐349**(중첩 const 제네릭 타입 도입/TS 패키지 갱신 시 TS 디코딩 Rust 바이트 대조).

349. ☐ **제네릭 결합표의 이름-일치 점검(A219 — Anchor #5418 `resolveArrayLen`)**: (a) `@coral-xyz/anchor` TS 코더로 계정/타입을 디코딩하는 모든 경로(현재 `solana/tests/*.ts`·`scripts/devnet-agents.ts`)에 대해 **const 제네릭 매개변수 2개 이상인 타입**(중첩 배열 `[[T; N]; M]`·복수 길이 필드) 도입 금지 — 수정 PR 머지 + 태그 출시 + 핀 갱신 전까지 (b) 도입 시 **TS 디코딩 결과를 Rust `borsh::to_vec` 고정 바이트와 대조**하는 테스트(encode·decode·`accounts.size()` 3종 — #5418 회귀 테스트 형식) 필수 (c) TS 패키지 버전 갱신 시 `resolveArrayLen`의 이름-일치(`g.param === param`)를 태그 raw grep으로 확인 (d) `getProgramAccounts` `dataSize` 필터에 `accounts.size()`를 쓰는 클라이언트가 생기면 크기 과소보고 = 계정 미검색 모드를 테스트로 고정.

## Solana-Specific Defense Checklist Update — 2026-12-14 blackteam batch

### 2026-12-14 — 실행-취소 시차 자유옵션(A220, GMX Solana 12-05~06)의 Solana 평면 + 배포 도구 평면 갱신(agave #17397 `--buffer` 업그레이드) + 게이트 2(☐352·☐353)

**A220(실행-취소 시차 자유옵션)의 Solana 평면**:
- (a) **왜 Solana 배포에서만 발화했나**: GMX EVM 배포는 마켓 오더가 **만료 전 취소 불가**("no additional mitigation measures were required … on these deployments"), Solana 배포는 **제출(tx A) → keeper 체결(tx B)** 사이에 제출자 취소 인스트럭션이 열려 있었다 → 같은 상품에서 **체인별 오더-라이프사이클 구현 차이**가 결함 유무를 갈람. 크로스체인 배포의 리뷰 규칙: *오더·요청·커밋의 라이프사이클 상태 기계를 **체인별로 나란히 놓고** '취소·수정·만료' 에지가 동일한지 diff* — 한 체인에서 안전하다고 다른 체인에서 안전하지 않다(반대도 성립 — 리밋 오더는 전 체인에서 잠복).
- (b) **Solana 특화 좌표 — 슬롯 지연이 옵션의 만기를 정한다**: 체결이 keeper 트랜잭션에 맡겨지면 제출→체결 간격 = 최소 1슬롯(~400ms)+keeper 지연(JITO 번들·재시도·ACE 혼잡 시 수슬롯). 그 간격이 **짧아도** 공격자가 '관측 후 이탈'할 수 있으면 옵션 가치는 양수이고, **반복 적분**(GMX: 105주소·3일·$833K 총손실)으로 누적된다. 방어는 지연 **축소**(GMX 완화 2번)만으로는 불충분 — 지연을 0으로 못 낮추는 한 취소 에지 제거(완화 1번) 또는 체결가 재평가(체결 시점 오라클·TWAP + 편차 한도)가 근본.
- (c) **커밋-리빌은 취소 에지가 아니라 '다른 행동 리빌' 에지를 막는다**: Microstable `commit_rebalance :1488 → rebalance :1534`는 `COMMIT_REVEAL_DELAY_SLOTS`(:1586-1590)·`pending_rebalance_expiry`(:1591-1594)·해시 결속(:1596-1601)을 갖지만, 이것은 **keeper가 리빌 내용을 바꾸지 못하게** 만드는 장치이지 keeper의 **미리빌(이탈)** 을 막지 않는다 — 미리빌은 만료로 no-op이고 가중치만 갱신(:1608)되므로 옵션 가치가 0일 때만 안전하다. 리뷰 규칙: *커밋-리빌 설계에서 **리빌을 생략할 경우 이득을 보는 주체가 있는가**를 반드시 묻는다 — 있으면 커밋에 **실행 의무(침착·에스크로)** 를 붙여야 한다.*
- (d) **Microstable 실측(day 128)**: `cancel` lib.rs 0 · keeper/src 0 · 2단계 상태 기계 전부 keeper/거버넌스 전용(리밸런스·회전) · 사용자 자금 인스트럭션 3(mint :904·redeem :1208·claim_stake :636) 원자 체결 + redeem `min_out` 2사이트 → **NOT ACTIVE(구조적)**. LATENT 조건 = 주문록·지연 실행·경매 도입.

**배포 도구 평면 갱신(agave #17397, 2026-12-12T23:54Z — B45 족 강화)**: `solana program deploy <FILE> --buffer <ADDR>` 업그레이드 경로가 버퍼 키페어 없이 호출되면 **쓰기 메시지 0건으로 버퍼 기존 내용을 그대로 배포**했다(수정: `build_write_messages`로 **빠진 바이트만 채운 뒤** 업그레이드). 교훈의 일반형: **Solana 업그레이드 가능 프로그램의 '배포 성공'은 `UpgradeableLoaderState::ProgramData.slot`이 바뀌었다는 사실일 뿐, 그 바이트가 무엇인지는 아무도 대조하지 않는다** — CLI도, loader도, 그리고 Microstable 키퍼도(`utils.rs:880-883`이 `slot`을 `..`로 폐기 · ELF 해시 비교 0 — 반면 키퍼 **자기 바이너리**는 `KEEPER_BINARY_SHA256` env+파일 이중 검증 :1955-1999). 권한 게이트(`enforce_upgrade_authority_pinning` :1003-1031)와 **독립적인** `programdata` 바이트 증명(`solana program dump` → ELF 해시 vs 빌드 산출물, 또는 `last_deploy_slot` 변화 시 재증명 강제)이 배포-후 필수 게이트. 사고-미검증 패치 유래 → **레드 큐**(기법 명명은 레드).

**게이트**: **☐352**(비원자 2단계 흐름 설계 계약 — 취소 에지 제거 또는 취소 비용 또는 체결 시점 가격 확정) · **☐353**(사고-후 수정의 체인·오더유형 전수 확장 점검).

352. ☐ **비원자 2단계 흐름의 취소-에지 게이트(A220 — 실행-취소 시차 자유옵션)**: 제출(tx A)과 체결(keeper, tx B)이 분리된 인스트럭션(주문록·지연 실행·경매·리퀘스트-응답)을 도입할 때 (a) 제출자 전용 **취소·수정 인스트럭션을 두지 않는다**(GMX-EVM 기본값 — 만료 전 취소 불가) (b) 불가피하면 취소에 **비용**(수수료·슬리피지·에스크로 몰취)을 부과하고 (c) 체결가를 제출가가 아닌 **체결 시점 오라클·TWAP + 편차 한도**로 확정한다 — 셋 중 최소 1개를 설계 문서에 명시하고, 리뷰에서 '제출자가 관측 가능한 정보 ⊃ 체결자가 관측 가능한 정보'이면서 이탈이 무비용인 에지가 **0개**임을 상태 기계 에지 열거로 증명. 현재 Microstable은 해당 인스트럭션 0(`cancel` 0매치) → 트리거 = 첫 주문/지연 실행 인스트럭션 도입 시.
353. ☐ **사고-후 수정의 체인·오더유형 전수 확장 점검(A220 — GMX EVM 리밋 잠복)**: 한 배포(체인·시장·오더 유형)에서 결함이 확인되면 **동일 상품의 모든 체인·모든 오더 유형**에 같은 축이 잠복하는지를 '다른 체인은 괜찮다'는 가정이 아니라 **상태 기계 에지 diff 열거**로 증명하고, 수정은 확인된 배포만이 아니라 열거된 전체에 동시 적용한다(GMX: Solana 마켓에서 발화 → EVM 리밋에서 'similar potential risks' 발견 → 전 체인 세이프가드). Microstable 트리거 = 2번째 체인 배포 또는 2번째 오더 유형 도입 시.

### 2026-12-14 — 미소비 인자 소스 대체(A221, agave #17397 `--buffer` 업그레이드 — master-only 수정·백포트 0)·치수-센티널 유출(A222, Anchor #5422 TS 크기 오라클 — 전 태그 보유)의 Solana 평면 투영 + agave CLI '접수 플래그 ≠ 실효 동작' 3인 수렴(#17397/#17398/#17399) + A209 정의역 갱신(ALT 서명자 폴드 master 잔존) + 게이트 2(☐354·☐355)

**A221(미소비 인자 소스 대체)의 Solana 평면**:
- (a) **결함의 존재 범위 = 출시 채널 전부**: 수정 마커 `} else if !program_data.is_empty() {` 태그 raw grep(2026-12-13T18:4xZ) — master **1** · v4.5.0 **0** · v4.4.2 **0** · v5.0.0-alpha.2 **0** · 백포트 PR 검색 **0**(`repo:anza-xyz/agave 17397 is:pr` = PR 자체 1건). 이슈 #17396이 **solana-cli 4.3.2에서 재현**했으므로 4.x 전 라인 + 5.0 alpha까지 결함 보유 = **표준 CLI로 업그레이드하는 모든 Solana 운영자**가 노출. 발화 조건 = `solana program deploy <FILE> --buffer <ADDRESS>`(업그레이드 + 버퍼 **주소**) — 초기 배포(`do_process_program_deploy`)와 버퍼 **키페어** 경로는 영향 없음(둘 다 빠진 부분을 씀).
- (b) **Solana 특화 좌표 — 세 가지가 겹쳐야 무음이 성립**: ① **버퍼 = 온체인 영속 페이로드 소스**(트랜잭션 경계를 넘어 살아있어 '이전 시도의 잔재'를 담을 수 있음 — 로컬 파일과 달리 운영자가 내용을 직접 보지 못함) ② **Loader v3 검증기의 검사 도메인 ⊂ ELF**(이슈 원문 "The mismatch is silent when they are in parts the verifier doesn't check, such as constant data") — 검증 통과가 바이트 동일성을 의미하지 않음(A32족) ③ **CLI 성공 출력 = 시그니처 + exit 0**(착지 증명이지 페이로드 증명이 아님). 셋 중 하나만 어려도 라우드했을 결함이 전부 참이어서 **exit 0 오-바이트 배포**가 된다. 리뷰 규칙: *배포 도구의 성공 출력은 `program dump` + 바이트 대조로 승격되기 전까지 '착지'로만 읽는다 — Loader 검증 통과는 동일성 증명이 아니다.*
- (c) **형제 경로 비대칭의 구체 형태**: `do_process_program_upgrade`는 쓰기 메시지를 **버퍼 서명자** 유무로, `do_process_program_deploy`는 **버퍼 주소** 유무로 키한다("Writes are signed by the buffer authority, so the buffer's keypair isn't needed once the buffer exists") — 같은 불변식('배포 전 버퍼 = 파일')의 키가 형제 경로마다 다르다(퍼플 WATCH ☐275 좌표). 수정 = 업그레이드 경로가 초기 배포와 같은 키(주소)로 전환 + 버퍼 부재 시 `Buffer account not created yet, must provide a key pair`. **의도 반전 잔존**: "when the buffer holds a different program: the file is now written over it" — '버퍼 그대로'를 의도하던 사용자는 이제 파일을 받는다(도움말 갱신 미확인).
- (d) **agave CLI '접수 플래그 ≠ 실효 동작' 수렴(24h·저자 3인)**: #17397(파일 무시 → 버퍼 설치) · #17398(`--fee-payer`가 마지막 tx에서 무시 → `config.signers[0]` — `--final` 실패 시 **업그레이드 가능 상태 잔존**) · #17399(`--rpc-send-transaction-tpu-peer` 단독 → `Fanout { send: 0, connect: 1 }` 수락-후-비전달). + #16638(11-02 open·미관측이던 저자-기억 목록 4항: ALT 서명자 폴드·deploy `--final`·Trezor 와일드카드·`--from` 이중 소비) — #17398은 **1/4만 수리**. 패턴: *각 플래그의 핸들러가 다른 플래그의 기여를 0으로 가정한다 — 조합 행렬의 미설계 셀이 '선언 ≠ 실효'로 발화한다.*
- (e) **Microstable 트리 실측(day 128)**: `program deploy|write-buffer|--buffer|program upgrade|anchor upgrade` 유효 매치 **0**(실재 = `anchor deploy` 문서 2곳[`docs/ops-runbook.md:23` 환경별 승인 정책 · devnet 체크리스트] + 무관 키퍼 로그 1줄) → **버퍼-재개 절차 부재 = NOT ACTIVE(구조적)**. LATENT 3조건: `anchor deploy` 재시도가 `--buffer` 경로에 도달 · 출시 채널 전부 미수정 · 배포-후 바이트 증명 부재(블랙 PART B 12-14 PT-ARCH-1129-01 — `verify_program_deployed`가 ProgramData `slot` 폐기·ELF 해시 0 = 키퍼 기동 게이트가 A221의 무음을 잡지 못함).

**A222(치수-센티널 유출)의 Solana 평면**:
- (a) **존재 범위 = 공개 태그 전부**: `ts/packages/anchor/src/coder/borsh/idl.ts` `case "bytes": return 1;` — **v0.31.1(우리 핀)·v0.31.3·v0.32.3·v1.2.2·master 전부 1히트**. 발화 조건 = `bytes`/`string`/`vec` 필드 ≥1인 계정 타입의 `coder.accounts.size()` / `program.account.x.size` / `createInstruction()` / 그 값을 쓰는 `getProgramAccounts` `dataSize` 필터(편향 −3B × 가변길이 필드 수). 실배포 실측(Raydium LaunchLab `PlatformConfig`): 941 vs 944 → **0계정 vs 9,681계정**.
- (b) **Anchor 특화 좌표 — Rust와 TS가 같은 Borsh 사실에 대해 불일치**: Rust `InitSpace` derive(`lang/derive/space/src/lib.rs` `len_from_type`의 String/Vec 가지)는 이미 **4**를 쓴다 — 즉 `#[derive(InitSpace)]`로 `space = 8 + T::INIT_SPACE`를 계산한 **온체인 할당은 정확**하고, TS 코더의 `size()`만 틀리다 → 체인은 정상·클라이언트 발견 경로만 오염(A219 (c)와 같은 '체인 정상·클라이언트 오염' 구도). 라운드트립-불가시(encode(decode(x)) == x) → **왕복 테스트는 이 클래스를 잡지 못한다**; `size()` 단언이 유일한 포착 경로(#5422 회귀 테스트 형식).
- (c) **Rust 키퍼로 일반화 — '크기 오라클 ≠ 할당 공간 ≠ 인코딩 길이'의 3원 불일치 가능성**: Solana 계정 데이터 길이는 **init 시 할당 space**(`#[account(init, space = T::SPACE)]`)이지 borsh 인코딩 길이가 아니다 → 키퍼가 `RpcFilterType::DataSize(상수)`로 스캔하면 그 상수는 **(i) 인코딩 길이도 아니고 (ii) 프로그램의 SPACE 상수도 아니며 (iii) 손으로 베낀 제3의 사본**일 수 있다. 세 값이 오늘 일치하는지가 아니라 **세 값이 서로 결속돼 있는지**(crate import 또는 단언 테스트)가 감사 질문이다. 리뷰 규칙: *`DataSize` 필터 상수는 프로그램 crate의 `SPACE`에서 import하거나 `assert_eq!(CONST, 8 + T::INIT_SPACE)`류 테스트로 결속하고, '필터가 상수를 싣는가' 테스트는 그 상위 검증의 대체가 아니다.*
- (d) **Microstable 트리 실측(day 128) — 렌즈가 찾은 실존 표면(전 레인 선행 기록 0)**: 키퍼 유일의 DataSize-필터 발견 `agent_record_scan_filters()` = memcmp 판별자 + `RpcFilterType::DataSize(AGENT_RECORD_ACCOUNT_DATA_SIZE)`(`rebalance.rs:1019-1027`→:997 · `agent_loop.rs`→:551/:590). 상수 `8 + 160` **두 파일 각각 하드코딩**(`rebalance.rs:36`·`agent_loop.rs:35`) · keeper `Cargo.toml`에 프로그램 crate 의존 **0**(`borsh = "1.5"`만) · `AgentRecord::SPACE` 참조 **0** → 프로그램 `AgentRecord::SPACE = 8 + 160`(lib.rs:2715 → `space =` lib.rs:2414)의 **미결속 수동 사본**. 오늘 **일치(168=168)** → NOT ACTIVE · 인코딩 실측 **108B**(`AgentRecord` lib.rs:2697-2712: Pubkey 32 + 8B 정수 10 + u8 1 + `AgentRole`/`AgentStatus` 4-변형 enum 2B) vs SPACE 168 = **60B 여유**(필드 추가만으로는 SPACE 불변 → 드리프트 트리거 = SPACE 변경 또는 `migrate_vault_account`[lib.rs:3063]류 이전) · 결속 테스트 **0**(`size_of::<AgentRecord>|try_to_vec|borsh::to_vec`×상수 0 · 키퍼 테스트 :1546/:1052는 '필터가 상수를 싣는가'만) · 소비자: `Ok(agents) => agents`로 빈 벡터 검사 **0**(`agent_loop.rs:136-145`·`:252-261`·`rebalance.rs:332-341` — `warn!`는 `Err` 가지 전용) → 드리프트 시 **무경고 정지**(하류 로그 레벨 info/debug 추정·미실증). TS 측: `createInstruction|\.size\(|dataSize|memcmp` 앱 코드 **0**(번들 `safe-buffer` 내부만) → TS 트리거 NOT ACTIVE, 취약 라인은 핀 v0.31.1에 실장.
- (e) **A187과의 카디널리티 대칭**: #5165(A187) = 필터 술어 소실 → **과다** 반환(전역 nonce 계정) · #5422(A222) = dataSize 과소 → **과소** 반환(0행). 둘 다 '요청은 유효·오류 0·소비자는 침묵을 정상으로 읽음' — `getProgramAccounts` 소비자 감사는 **기대 카디널리티 하한**(예: 등록 에이전트 ≥1)을 상수로 두고 0행을 경고해야 한다.

**족 갱신 — B45/A193/A202 ← agave #17398**(open · U-GOD · created 2026-12-13T11:25:26Z · +94/−3): `--fee-payer` + `--final`의 마지막 tx(upgrade authority 제거)가 `process_set_authority`의 하드코딩 `config.signers[0]`으로 지불 → 디폴트 서명자 잔고 부족 시 "the program is left on chain but still upgradeable"(배포 착지·최종화 실패 = **부분 완성 의도**; 명령은 Err = 라우드). #5296(블랙 11-25 B45 강화 — `--final` 권한 이전)과 **같은 종말 상태의 제2 인스턴스**. 회귀 테스트 `test_cli_program_deploy_final_with_fee_payer` master(`baa14fc92c`) 실패. 수정 = `fee_payer_signer_index` 전달(`set-buffer-authority`·`set-upgrade-authority`는 옵션 자체가 없어 index 0 유지). #16638 잔여 3항(ALT·Trezor·`--from`) 미수리. **#17399**(open · 0xKyungmin · created 12-13T13:11:46Z) = `--rpc-send-transaction-tpu-peer` 단독 시 `leader_forward_count 0`이 `leader_send_fanout`에 그대로 전달 → `Fanout { send: 0, connect: 1 }` → "accepts `sendTransaction` but never sends the transaction anywhere"(v2.3부터·`--rpc-send-transaction-also-leader` 시엔 피어가 리더 정족수를 잠식) — **RPC 제공자 측 설정-조합 결함** = ☐267(키퍼 RPC 제공자 의존 시계)에 '제공자 STS 팬아웃 설정' 의존 추가 각주 · 공격자 능력 증분 0 → 기각. **#17395**(open · aelmanaa · created 12-12T20:18:09Z 창 내) = `simulate_transaction_unchecked`의 `log_messages_bytes_limit: None` → 시뮬레이션·preflight 로그 10KB 절단(노드 플래그 무시) · 고한도 노드에선 "much larger response and is much slower" → 설정-충실도·가용성 각주(시뮬레이션 ≠ 착지 로그 — 12-02 preflight 메모 족) · 기각.

**홀드 — A209 정의역(ALT 서명자 폴드)**: master `cli/src/address_lookup_table.rs` raw grep — `if let Ok((x_signer, Some(x_pubkey))) = signer_of(matches, "payer"|"authority"|"role", wallet_manager) {…} else { default_signer… }` **6지점 이상**(payer ×2·authority ×4 표시분) → `Err`·`Ok((_, None))`·미지정 전부 디폴트 서명자로 흡수(#16638 ① "an invalid explicit signer should produce an error; treating both cases alike … when it is also the table authority, authorize a table operation the operator did not intend"). #17114(A209 수정) diff 파일 = `cli/src/cli.rs`·`cli/src/wallet.rs` → **ALT 서브커맨드 미수리**. A207 #17301 open·창 내 갱신 12-13T09:41Z · A208 #17303 open·창 내 갱신 12-13T09:21Z → 등급·게이트 불변.

**게이트**: **☐354**(배포 재개 경로의 소스-결속 + 배포-후 바이트 증명) · **☐355**(발견 필터 크기 오라클의 결속 + 0행 경고).

354. ☐ **배포 재개 경로의 소스-결속과 배포-후 바이트 증명(A221 — agave #17397/#17396, master-only 수정·백포트 0)**: (a) `anchor deploy`·`solana program deploy` 절차에서 **`--buffer <주소>` + 파일 인자 조합을 금지**하거나, 재개가 필요하면 **버퍼 키페어 경로**(`--buffer <키페어>`)만 사용한다 — 백포트가 확인된 solana-cli(≥ 수정 태그)를 쓸 때까지 (b) 모든 업그레이드 후 **`program dump` + 감사 대상 `.so`와 `cmp`**(또는 programdata ELF 해시 대조)를 runbook 필수 단계로 두고 — Loader 검증 통과는 바이트 동일성의 증명이 아니다(검증기 미검사 도메인 = 상수 데이터) (c) 키퍼 `verify_program_deployed`(`utils.rs:822-894`)가 ProgramData `slot`을 `..`로 폐기하지 않도록 **대상-프로그램 해시/슬롯 증명**을 추가(블랙 PART B PT-ARCH-1129-01 지시와 동일 게이트 — 자기-증명[`KEEPER_BINARY_SHA256`]과 대상-증명의 비대칭 폐쇄) (d) 트리거 = 버퍼 기반 배포 절차 도입 시(현재 0).
355. ☐ **발견 필터 크기 오라클의 결속과 0행 경고(A222 — Anchor #5422 + keeper `AGENT_RECORD_ACCOUNT_DATA_SIZE`)**: (a) `rebalance.rs:36`·`agent_loop.rs:35`의 `8 + 160`을 **단일 정의로 통합**하고 프로그램 crate의 `AgentRecord::SPACE`(lib.rs:2715)를 import하거나, import가 불가하면 `assert_eq!(AGENT_RECORD_ACCOUNT_DATA_SIZE, 8 + AgentRecord::INIT_SPACE 또는 SPACE)`형 **결속 테스트**를 keeper 테스트에 추가 — '필터가 상수를 싣는가'(:1546/:1052) 테스트는 그 대체가 아니다 (b) `get_program_accounts` 스캔 소비자 3곳(AIG 제출·토너먼트·리밸런스 커밋)에 **기대 카디널리티 하한 경고**(예: 등록 에이전트 0행이 `Err`가 아닌 `Ok(vec![])`로 도착하면 `warn!`)를 추가 — 현재 `warn!`는 `Err` 가지 전용 (c) 프로그램 계정 구조에 `Vec`/`String` 필드 도입 시 또는 `SPACE` 상수 변경 시 (a)의 결속이 먼저 깨지는지 테스트로 확인 (d) TS 클라이언트에서 `program.account.x.size`/`createInstruction`/`dataSize` 사용이 생기면 수정 #5422 머지 + 태그 출시 + 핀 갱신 전까지 금지.

## Solana-Specific Defense Checklist Update

**2026-12-15 blackteam — A223(Aquarius/Ultra Stellar 부호 변환 × 상대 토큰 no-op 성공) + RUSTSEC-2026-0673(검증 실패가 유효값을 에러에 싣는다) + RUSTSEC-2026-0674(경로 검사→재개방 TOCTOU)의 Solana/키퍼 이식 패턴**:
- **A223의 Solana 변형**: Anchor/SPL에서 부호 평면은 `as i64` 캐스트·`i64::from`·부호형 오더 파라미터에서만 열린다(SPL Token 전송은 전부 u64·checked). Microstable 실측 = 캐스트 3곳 전부 `.min(SCALE as u128) as u64`(클램프-후 축소)·`max_*` 5개 전부 u64·`wrapping_*` 0 → 부호 평면 **구조적 부재**. 상대 토큰의 실패-의미 편차는 **Token-2022 전송 훅**(훅이 전송을 조용히 no-op 처리하고 성공을 보고할 수 있는 평면) 도입 시에만 열린다 — 현재 레거시 SPL 핀 `#[account(address = token::ID)]` ×2(:2331·:2401)으로 봉쇄. 설계 축 = **「최대치를 받아 선징수하고 차액 환급」** 오더 유형(Stellar exact-out·EVM permit2 한도·Solana의 `max_*` 기반 청구)은 풀 측 상한 클램프 + 환급액 `checked_sub` + 엄격 양수 요구가 없으면 ① 과대치 거부 누락 ② 부호형 변환 ③ 상대 토큰 no-op 성공의 3단 결합이 재현된다.
- **0673의 키퍼 이식**: 서명·HMAC·해시 비교 실패 경로의 `Err`/`warn!`/`Debug`/`Display`가 **기대값 또는 유도값**을 싣으면 거부 응답이 **수용 값의 오라클**이 된다(5분 신선도 창 내 재생). 키퍼 실측 = 비테스트 코드에서 `{}` + `expected|actual|computed|got|want` 동반 사이트 0 · `format!` 에 `hash|secret|hmac|nonce|seed|to_bytes` 0 · `verify_keypair_integrity` 실패 메시지는 pubkey만(utils.rs:710) — `observed`(:707)·`expected`(:704) digest 미출력. 방어는 **현재 성립**하지만 시험으로 결속돼 있지 않다(회귀 시 무경고).
- **0674의 키퍼 이식**: 「경로로 검사 → 경로로 재개방」은 심링크 스왑에 노출된다. 키퍼 unix 경로 = `open_keypair_file`이 **`O_NOFOLLOW | O_CLOEXEC`로 원자 개방**(utils.rs:376)하고 **열린 fd 기준** `file.metadata()`(:396)로 검사한 뒤 **같은 핸들**에서 읽음(:442-447) → TOCTOU 구조적 봉쇄. 단 `symlink_metadata → File::open` 순차 패턴이 **`#[cfg(not(unix))]` 폴백**(:381-393)에 그대로 남아 있다(비-unix 빌드 LATENT). 잔여 갭 = 무결성 핀이 **로드된 바이트** 기준(:673-685)이라 **로드 전 파일 교체**는 통과 — 2026-11-28 MEDIUM 캐리 수렴.

357. ☐ **검증-실패 경로 산출물 결속(에러/로그/Debug에 유효값·유도값 미포함 — RUSTSEC-2026-0673 slack-morphism `generated_hash` 누출 대응)**: (a) keeper의 서명·해시·HMAC·PBKDF2 비교 함수 전수(`verify_keypair_integrity` :698-717 · `enforce_upgrade_authority_pinning` :1003-1056 · Hermes 가격 서명 검증 경로)에 대해 **실패 가지의 `Err` 문자열·`warn!`·`error!` 인자가 `{}`에 싣는 식별자를 열거**하고 `expected|actual|computed|got|want|digest|hash|signature|hmac` 중 **비공개 유도값**이 하나라도 들어가면 테스트 실패하는 **정적 게이트**(grep 테스트 — 현재 0매치를 '0'으로 동결) (b) 공개값(pubkey·slot·주소)은 허용하되 **비밀 파생값**(키 해시·HMAC·nonce·seed·`kp.to_bytes()` 유도 diglet)은 **원천 금지 목록**으로 분리 (c) 에러 타입에 `#[derive(Debug)]`된 구조체가 **비교 대상 필드를 들고 있는지** 전수(`SlackEventWrongSignatureError::generated_hash`형 공개 필드 패턴 — 키퍼 에러 타입 정의 grep `pub .*: (Vec<u8>|[u8; 32]|String)` ) (d) 트리거 = 에러 타입에 비교-대상 필드 추가 시 · 새 검증 함수 추가 시 · 로그 레벨 상향 시 — (a)의 정적 게이트가 그 시점에 먼저 깨지는지 확인.
358. ☐ **선징수-후환급·부호형 변환·토큰-의미 패리티 결속(A223 Aquarius/Ultra Stellar 대응)**: (a) `as i64|as i32|as i128|i64::from|try_into()` 캐스트 전수를 **클램프-후 축소 형태**(`.min(MAX as u128) as u64`)만 허용하는 테스트로 동결(현재 3곳 :3585·:3775·:3801 — 4번째 캐스트가 다른 형태로 들어오면 실패) (b) `max_*`/`min_*` 오더 파라미터 전수(`max_price` :908·`max_slippage_bps` :1537·`min_out_amount` redeem :1208·프로토콜 파라미터 :2652-2653)의 타입을 **u64 단일 테스트로 결속**(부호형 변경 시 실패) (c) 「최대치를 받아 선징수하고 차액 환급」 오더 유형(플래시론 상환·限도 기반 청구·Token-2022 전송 훅·`remaining_accounts` 경유 토큰 전송)을 도입할 경우 **설계 계약**: ① max는 **풀 측 상한으로 클램프** ② 환급액 = `checked_sub` + `require!(> 0)` ③ **토큰-의미 패리티 시험**(표준 SPL Token이 거부하는 입력[음수·과대·0]에 대해 래퍼·훅·커스텀 토큰도 반드시 `Err` — no-op 성공 금지) (d) Token-2022 또는 전송 훅 도입 시 `#[account(address = token::ID)]` ×2(:2331·:2401)의 **대체 핀**과 (c)③을 먼저 통과한 뒤 활성화 — 현재 상태 = LATENT(구조적 NOT ACTIVE).

## Solana-Specific Defense Checklist Update

**2026-12-16 blackteam — A225(실패 수신 메시지의 부속 전달 단계 생존) + A226(대손 WriteOff = AMM 리저브 변경 → 자기청산 스팟 점프) + A153(NiftyConnect 메이커 서명 부재) + agave #17406(tlv-account-resolution 힙 고갈)의 Solana/키퍼 이식 패턴**:
- **A225의 Solana 변형**: 온체인은 CPI 원자성(실패 CPI → tx 전체 환원)이 「실패한 단계 + 부속 지급」 패턴을 구조적으로 봉쇄한다 — 단, 그 보장은 **`invoke`/`invoke_signed`에만** 성립하고, **Result를 폐기하는 러스트 코드(`let _ = expr?`류·`.ok();`)나 오프체인 다중-릴레이 단계(키퍼)에는 성립하지 않는다**. Microstable 실측 = lib.rs `let _ =` **1곳**(:632 `reason` — 비-Result) → Result 폐기 **0** · raw `invoke` 2곳(:446·:3002) 전부 정적 `system_instruction::transfer` · `invoke_signed` 0 · 크로스체인 메시지 평면 0 → **구조적 ✅**. 키퍼 = `utils.rs:670 let _ = key_usage_policy_state().set(policy)`(**`OnceLock::set` Err = 이미 초기화됨 → 정책 갱신이 조용히 버려짐**, 자금 경로 아님 — 「실패한 설정·계속 진행」의 온건한 동형) · `let _ = register_secondary_rpc_success()` 6곳 = **bool 폐기**(비-Result) · `oracle.rs:530-532` = 소비하지 않는 Hermes 필드 3개의 명시적 마커(HERMES-H1 — 소비 결속 밖 필드의 공식 목록). 유휴-오퍼레이터 인계 축 = Microstable의 회전 경로(`rotate_keeper_set` :1895-1924 — 쿼럼 2-of-3+100슬롯 지연, 회전 임계값 = 파라미터 임계값)에는 약한 링크 **0**.
- **A226의 Solana 변형**: Anchor/SPL에서 「회계 기록 = 가격 상태」는 **리저브 기반 AMM 오라클· lending 풀·공급 기반 환율(share price = deposits/supply)**에서 열린다. Microstable 실측 = AMM/렌딩 부재 · `write_off|bad_debt|socializ` 0 · `AgentRole::Liquidator`는 열거 라벨(:2684·:4290) · 슬래시는 **lamports 평면**(:617-623)만 접촉 → 토큰 원장 분자(`total_deposits`·`total_supply`·`usd_balance`) **비접촉** → **구조적 ✅**. 단 **환율 상태 쓰기는 존재**한다(mint :1201/:1192 · redeem :1470/:1465 · init :178/:1127-1151 · :3106·:3895) — 그 쓰기가 수수료 원장 갇힘으로 **환율을 단방향 ratchet**하는 A212가 Microstable의 「회계 쓰기 = 환율 상태」 인스턴스(⚠️ 부분방어·경제 HIGH 캐리). **가격 분자 쓰기 사이트 전수 = `total_supply` 3 · `usd_balance` 2 · `total_deposits` 6**(:4044/:4086은 `== 0` 읽기).
- **A153·#17406 각주**: 토큰 승인 평면(`approve|delegate|set_authority`) **0** → NiftyConnect형 잔존 승인 공격 평면 부재(✅). `spl-tlv-account-resolution` 핀 **0.9.0/0.10.0**(<0.11.4 — 0.11.1의 「메타 1개마다 벡터 재구축」 결함 계열 이전 버전이나 수정 0.11.4 미만) · 전송 훅 사용 0 → **LATENT(LOW)** — Token-2022/전송 훅 도입 시 ☐358(d) 선행조건에 `cargo update -p spl-tlv-account-resolution ≥0.11.4` 추가.
362. ☐ **실패 단계의 부속 효과 원자성 결속(A225 대응)**: (a) lib.rs **`let _ =` 사이트 전수를 테스트로 동결**(현재 **1곳** = :632 `reason`, 비-Result) + **Result를 돌려주는 식의 폐기를 금지**하는 정적 게이트(`let _ = .*\?;`·`let _ = .*\.ok\(\);`·`let Ok\(` 뒤 지급 단계 — 현재 lib.rs 0매치를 '0'으로 동결) (b) raw `invoke` 사이트 **2곳**(:446·:3002)이 전부 정적 타깃(`system_instruction::transfer`)임을 결속 + **3번째 사이트 추가 시 실패** (c) 키퍼 다중 단계 전송(`send_instructions` 호출 11곳 — agent_loop.rs:171/346 · hermes.rs:217 · main.rs:801 · monitor.rs:287 · oracle.rs:347/762 · rebalance.rs:264/419/478/798 · watchdog.rs:231)의 **`?`/`match` 전파 전수**를 테스트로 동결(`.ok();`·`unwrap_or_default()`로 삼키는 사이트 0 유지 — 현재 `send_instructions` 라인에 0매치) (d) `set_key_usage_policy`(utils.rs:669-671)가 **`Result`를 돌려주고** 호출자가 `Err`(이미 초기화됨)를 로그/에스컬레이션하도록 변경 — 현재 `let _ = …set(policy)`는 정책 갱신을 조용히 버림(**LOW — 본 배치 신규**) (e) 트리거 = CPI 추가·`let _ =` 추가·멀티-릴레이(주/보조 RPC 동시 전송) 도입·정책 재적재 로직 추가 시.
363. ☐ **회계 기록 ≠ 가격 상태 결속(A226 대응)**: (a) 가격 분자 필드의 **쓰기 사이트 전수를 테스트로 동결** — `total_supply` **3**(:178·:1201·:1470) · `usd_balance` **2**(:1192·:1465) · `total_deposits` **6**(:1127·:1135·:1143·:1151·:3106·:3895) — 새 쓰기 사이트는 설계 계약 검토 후에만 허용 (b) **벌칙·상각·대손 경로가 가격 분자를 쓰지 않음**을 결속 — `slash_agent`(:574-632)는 lamports 평면(:617-623)만 · `write_off|bad_debt|socializ` 0 유지 · 청산/상각 엔진 도입 시 **별도 bad-debt 계정**(리저브 비기록) 설계 계약 (c) **A212 수정과 동일 커밋 처리**: redeem 구간(:1208-1480) **CR 상한** 또는 mint 분모 `max(cr_target, live_CR)` + **수수료 누적기 분리**(redeem fee가 `deposits/supply` 비율을 바꾸지 않게) — 현재 redeem 구간 CR 상한 grep **0** (d) 트리거 = redeem 수수료 정책 변경·`total_supply`/`deposits` 쓰기 추가·벌칙 자금 원장 전환(lamports→토큰) 시.
### 2026-12-16 — 비회수 얼로케이터에서의 제곱 상주(A227, solana-program/libraries #199 — 수정 0.11.2 출시[2026-08-26] · agave #17406 번들 갱신 master-only·태그 0/4)·전제 위임에 의한 다층 방어 제거(A228, agave #17256 — 2026-12-14T20:57Z 머지 · **제거가 master 전용·태그 4/4는 아직 락 보유**)의 Solana 평면 투영 + SPL 레인 저장소 위치 정정(`solana-labs/solana-program-library` archived → `solana-program/{libraries,token-2022,token}`) + Anchor #5426 encode 측 절단(A219/A222족) + solana-sdk #1120 CPI 플래그 패딩 **전제 검증(참)** + 게이트 2(☐364·☐365)

**A227(비회수 얼로케이터에서의 제곱 상주)의 Solana 평면**:
- (a) **존재 범위 = `<0.11.2` 전부(우리 핀 포함)**: 태그 소스 raw grep — `tlv-account-resolution-v0.9.0`(solana-labs) `state.rs` **:240-258** `check_account_infos` · **:331-353** `add_to_cpi_instruction` 모두 **루프 내부**에서 `account_infos.iter().map(…).collect::<Vec<_>>()`(전체 계정 수에 비례) → `tlv-account-resolution@v0.11.1`(solana-program/libraries) **:228-242**·**:319-336** 동일 → 0.9.0·0.10.0·0.11.1 **전부 취약 루프 보유**. 수정 #199(merged 2026-08-26T12:42Z)이 루프 밖 1회 구축으로 옮기고 주석으로 원인을 적었다: *"rebuilding it for every meta makes cumulative heap usage quadratic under the never-freeing SBF bump allocator"*. crates.io: **0.11.2 = 08-26T12:58Z(머지 16분 뒤)** = 수정 하한 · 0.11.4(09-17)는 Token-2022 `program@v11.1.0`(09-23)의 핀이고 `program@v11.0.0`(05-08) 락은 **0.11.1**(태그 락 실측). **블랙 12-16 서술 정정**: 「0.9.0/0.10.0 = 결함 계열 이전 버전」이 아니라 **결함 보유 버전** · 「선형 재할당」이 아니라 **항목당 전체 재구축 = 제곱**(32메타 호스트 계수 얼로케이터 75,864B → 수정 후 13,368B).
- (b) **Solana 특화 좌표 — 세 가지가 겹쳐야 '본문 전 고갈'이 성립**: ① **SBF 범프 얼로케이터는 해제를 회수하지 않는다**(`Vec`의 이전 버퍼가 호출 끝까지 상주 — 호스트의 `realloc`·`drop` 직관이 그대로 옮겨지면 시간복잡도 O(n²)가 **상주 메모리** O(n²)로 된다) ② **힙은 고정 32KB**(`.heap_size` 선언으로만 확장 — 프로그램이 명시하지 않으면 전체 예산) ③ **항목 수는 온체인 계정(ExtraAccountMetaList)이 결정** — 훅 권한의 구성이 곧 예산 소모량. 셋이 겹쳐 메타 **20여 개**만으로 `memory allocation failed, out of memory`가 **invoke depth 2 = 훅 프로그램 본문 실행 전**에 발생(agave 이슈 #17405 재현: 번들 10.0.0 실패 · devnet 클론 11.1.0 성공). 리뷰 규칙: *온체인 루프 안에서 컬렉션을 다시 만드는 코드는 시간이 아니라 **누적 할당 바이트**로 계량하고, 회귀 테스트는 계수 얼로케이터(libraries `tests/allocation.rs`)로 가둔다 — 호스트 `cargo test` 통과는 온체인 힙 예산의 증거가 아니다.*
- (c) **같은 경로의 CU 쌍둥이**: PDA 메타 유도가 범프 시도당 1,500CU(libraries #212가 12-15T15:02Z에 `derive_program_address`로 절감 — Token-2022 `success_transfer` 22,080→20,296CU) → **항목 수 n이 힙 예산과 CU 예산을 동시에 소모**한다. 힙만 고치면 CU 고갈이 남고(#212), 둘 다 고쳐도 메타 수 상한(33B 리터럴 상한·#214 문서화)이라는 **제3의 한계**가 있다 — '예산별로 따로 놓인 상한' 목록이 감사 산출물.
- (d) **번들-지연 경로 = 「CI 그린 ≠ 배포 바이너리」의 로컬 변형(A185족)**: `solana-test-validator` 번들 Token-2022가 v4.2.2~v4.5.0 **세 릴리스 라인** 동안 10.0.0(2025-11-05)에 머물고 메인넷·devnet은 11.1.0 → 개발자의 통합 테스트 환경과 메인넷이 **다른 프로그램 바이너리**를 쓴다. 번들 갱신 #17406(merged 2026-12-15T12:45Z)의 마커 `add_spl_program_to_fetch token-2022 11.1.0`(`fetch-spl.sh`) — master **1** · **v4.5.0·v4.4.2·v5.0.0-alpha.2·v4.5.0-rc.1 전부 0**(각 `10.0.0` 1) · 백포트 PR **0**(`repo:anza-xyz/agave 17406 is:pr` = 자기 자신 1건) · 테스트 계획 3항 미체크 → **현행 릴리스 채널 전부에서 재현 가능한 상태가 지속**된다.
- (e) **Microstable 트리 실측(day 130)**: 프로그램 `transfer_hook|TransferHook|extra_account|ExtraAccountMeta|tlv_account|TlvState` **0** · `heap_size|HEAP_SIZE|alloc_error|memory allocation` **0** · 할당 사이트 **4곳**(`Vec::with_capacity(4)` 고정 권한 목록 lib.rs:838-839 · `format!` :3354·:4229)·for 루프 **7곳**(:1564·:3315·:3495·:3530·:3792·:3962·:4286) 전부 고정/열거 반복 → **루프-내 재구축 0** · 키퍼 32파일 = 호스트 얼로케이터(비회수 전제 비적용) → **NOT ACTIVE(구조적)**. **핀 보유(양 록 tomllib 1패스 261/663)**: `spl-tlv-account-resolution` root **0.9.0** · solana **0.9.0 + 0.10.0**(anchor-spl 0.31.1 → spl-token-2022 6.0.0/8.0.1) — 전부 취약 루프 보유 버전이나 **도달 경로 0**(전송 훅 미사용 · 프로그램이 resolver의 해석 함수를 호출하지 않음).
- (f) **관측맹점(SPL 레인 저장소 위치)**: `solana-labs/solana-program-library` = **`archived: true` · pushed 2025-03-11** — 레드·블랙 레인이 이 저장소의 「커밋 0」을 'SPL 무풍'으로 기록해 온 반면, 실제 수정(#199 · 08-26)과 12-15 머지 3건(#212·#213·#214)은 **`solana-program/libraries`**(pushed 12-15T17:15Z)에서 일어났다. Token 프로그램도 `solana-program/token-2022`(pushed 12-15T00:19Z)·`solana-program/token`(12-15T15:04Z)로 이동. → **레인 정정**: SPL 레인 관측 대상을 위 3개 저장소로 교체하고 `solana-labs/` 결과는 '아카이브 저장소(구조적 무풍)'로 표기.

**A228(전제 위임에 의한 다층 방어 제거)의 Solana 평면**:
- (a) **존재 범위 = master 전용, 방향 반전**: 태그 raw grep — `runtime/src/bank.rs` `lock_accounts(` master **0** ↔ v4.5.0·v4.4.2·v5.0.0-alpha.2·v4.5.0-rc.1 **각 5** · `core/src/banking_stage/consumer.rs` `lock_accounts|unlock_accounts` master **0** ↔ 태그 **각 2** · `accounts-db/src/account_locks.rs` `pub struct AccountLocks` 태그 **각 1**(master 조회 404 — 후속 삭제 추정) · master `CHANGELOG.md:80` `## 5.0.0-Unreleased → ### Validator → #### Changes` *"Banking stage no longer takes bank account locks when executing transactions as leader."* · v4.5.0 변경로그 **0히트**. 즉 **제거는 아직 어느 릴리스에도 없다** — 지금까지의 「머지 ≠ 출시 = 잠복창」 감시와 반대로 **다음 릴리스가 최후 방어선을 벗기는 쪽**이다(출시 감시의 부호가 반전).
- (b) **Solana 특화 좌표 — '중복'의 근거가 다른 층의 불변식**: PR #17256(merged 2026-12-14T20:57Z · +130/−1,336) 본문 — *"our schedulers already guarantee that batches sent to different workers don't conflict. External scheduler implementations also have to meet the same requirement to be considered proper implementations."* 삭제 = `transaction_batch.rs` −163 · `accounts.rs` −631 · `account_locks.rs` −135 · 벤치 `bench_lock_accounts.rs` −120 · `bank/tests.rs` +45/−110 — 즉 **락(집행) + 락을 검증하던 테스트(검증)가 함께 사라지고**, 남은 테스트는 *"the consumer no longer locks txs"*(부재 단언), 유일한 실증은 *"ran validator with this change under load of conflicting txs"*(수동). 보장의 정의역은 이제 ① agave 통합 스케줄러 구현 ② **외부 스케줄러 구현 전부**인데 ②에 대한 요구는 **산문 계약**뿐이다(런타임 검사 0).
- (c) **공격자 관점 PoC(잔여 프로브와 분리)**: 계약-경계 공격 — 전제를 지키지 않는 스케줄러 구현(커스텀 `Scheduler` 트레이트 구현·MEV 통합 클라이언트)이 서로 다른 워커에 같은 계정을 쓰는 배치를 보내면 소비자는 **더 이상 직렬화하지 않는다** → 배치 내 병행 쓰기 → 은행 상태 불일치(컨센서스 영향). **트리거 미실증**: 비기본 스케줄러 구현의 실재·전제 준수 미확인 · 통합 스케줄러의 충돌 판정 기준(해석 전 키 vs 실행 중 변하는 쓰기 집합) 미확인 · replay 경로(`blockstore_processor.rs` −16) 동등성 미확인. 상위 규칙: *다층 방어에서 한 층을 '중복'으로 제거할 때 남는 층의 보장이 코드가 아니라 계약으로만 전재되면 방어의 개수는 1이 아니라 0이다 — 제거 PR은 **삭제된 검증 테스트의 수**와 **보장 계약의 집행 지점**을 함께 명시해야 한다.*
- (d) **Microstable 트리 실측(day 130)**: 검증자 런타임(은행 단계 소비자) 평면 — 프로그램·키퍼에 대응 없음 → **NOT ACTIVE(구조적)**. 노출 시계 = RPC 제공자/자체 노드의 agave 버전과 스케줄러 구성(☐267·☐354와 같은 시계) — 5.0.0 계열 채택 시 비기본 스케줄러 사용 여부가 유일한 점검 항목.

**족 갱신 — A219/A222 ← Anchor #5426**(draft · created 2026-12-15T16:51Z · +128/−2 · `Fixes #5425`): 구조체 **마지막 필드가 빈 struct**이면 TS 코더 인코딩이 **조용히 절단** — `(amount: u64, opts: Empty)` = **판별자 8바이트만**(`amount` 소실 → 온체인 `InstructionDidNotDeserialize` = 라우드) · 계정 `size()` 과소("Expected: 16, Received: 8") · `borsh.struct([])` 오프셋 5 → **−5**. 원인 = `buffer-layout` 1.2.2 `Structure#encode`의 `lastOffset` **절대 0 센티널**(빈 struct가 오프셋 n에서 `−n` → 부모 길이 n만큼 감소 → `encodeLayout`이 그 길이로 slice). **A222(센티널 초기화)·A219(절단 수용)의 encode 측 좌표** — decode는 정상. 승격 아님: 라이브러리는 무음이지만 **시스템 수준 전부 라우드**(원격 유발 0 — 형태는 IDL 작성자 결정). 탐지기 = 랜덤 IDL 속성-기반 왕복 하네스(#5418/#5422와 같은 계열). 트리: `pub struct X;|{}` **0** · `PhantomData|()` 꼬리필드 0 · `target/idl` 미빌드 · TS 테스트 3파일이 `@coral-xyz/anchor` 0.31.1 + `buffer-layout@^1.2.0/^1.2.2`(yarn.lock) = **취약 라이브러리 실장·트리거 타입 0**.

**검증 각주 — solana-sdk #1120 `CpiAccount` 플래그 패딩(open · 창 내 갱신)**: `AccountView → CpiAccount` 변환에서 `is_signer/is_writable/executable`을 0으로 쓰는 PR의 전제 *"They are not used by the runtime"*를 agave master `program-runtime/src/cpi.rs`로 직독 — `stable::AccountInfo`(:131-144)가 `_is_signer`·`_is_writable`·`_executable`로 명명(런타임 읽기 **0**) · 권한 해석은 `instruction_account.is_writable()`(:1086)·`callee_account.is_executable()`(:1034 — TransactionContext) → **전제 참**. 「선언 ≠ 실효」(A209/A221) 족에서 **선언 플래그가 쓰기-반환 전용**인 정당한 설계 사례 — 반대로 이 렌즈로 '선언 플래그가 실효 권한이다'라고 가정한 코드가 있으면 그것이 결함이다.

## Solana-Specific Defense Checklist Update

**2026-12-16 redteam — A227(비회수 얼로케이터에서의 제곱 상주) + A228(전제 위임에의 다층 방어 제거)의 Solana/키퍼 이식 패턴**:
- **A227의 Solana 변형**: 온체인 루프 안의 **컬렉션 재구축**은 호스트에서는 피크 O(n)·SBF에서는 **상주 O(n²)**(범프 얼로케이터 비회수) — 발화점은 항상 **본문 실행 전 해석 단계**(CPI 깊이 +1)라 대상 프로그램의 로그·방어·계측이 전부 비어 있다. Microstable 실측 = 전송 훅·TLV **0** · 할당 사이트 4곳(고정 크기)·for 7곳(고정/열거) → **루프-내 재구축 0**(✅). LATENT 조건: Token-2022 전송 훅 도입 · resolver 크레이트 직접 호출 · `Vec`/`String` 기반 가변 길이 처리 도입. 현재 핀 `spl-tlv-account-resolution` **0.9.0/0.10.0** = 취약 루프 보유(블랙 '결함 계열 이전' 정정).
- **A228의 Solana 변형**: 검증자 런타임의 **다층 방어 제거**는 프로그램에 직접 닿지 않지만 키퍼가 의존하는 **RPC 노드의 버전·스케줄러 구성**이라는 시계로 도달한다(☐267 RPC 제거·☐354 배포 채널과 같은 '노출 시계 = 제공자의 노드 버전' 축). Microstable 실측 = 대응 표면 0(✅ 구조적).
- **SPL 레인 저장소 정정**: `solana-labs/solana-program-library`는 **archived** — 이후 SPL 패치 감시는 `solana-program/libraries`·`solana-program/token-2022`·`solana-program/token`.
364. ☐ **온체인 누적-할당 상주 결속(A227 대응)**: (a) 프로그램 crate의 **루프 내 컬렉션 생성**을 금지하는 정적 게이트(clippy `vec_init_then_push`·`needless_collect`류 + 커스텀 grep `for … { … (Vec::|\.collect\(|\.to_vec\(|vec!\[|format!\()`) — 현재 lib.rs 할당 사이트 **4곳**(:838-839 고정 `with_capacity(4)` · :3354·:4229 `format!`)·for **7곳**을 '0 루프-내 재구축'으로 동결 (b) Token-2022 전송 훅·TLV 해석 도입 시 `spl-tlv-account-resolution` **≥0.11.2**(블랙 ☐358(d)의 ≥0.11.4 보수값 유지 가능) **선행 조건** + libraries `tests/allocation.rs`류 **계수 얼로케이터 회귀 테스트**를 우리 트리에 이식 (c) 의존성 추가·갱신 시 `solana-program/{libraries,token-2022,token}` 저장소를 **비-아카이브 소스**로 조회(`solana-labs/` 결과는 '아카이브'로 표기).
365. ☐ **'중복' 방어 제거의 계약-집행 결속(A228 대응)**: (a) 키퍼가 신뢰하는 각 외부 보장(RPC 노드의 원자성·`processed`/`confirmed` 커밋먼트 의미·스케줄러 비충돌 전제)에 대해 **그 보장이 코드(런타임 검사)인지 산문(제공자 계약)인지**를 표로 열거 — 산문이면 키퍼 측 재검증(사후 상태 재조회·잔고 기대값 단언)을 대응 항목으로 명시 (b) agave **5.0.0 계열 태그** 컷 시 A228 「제거 출시」를 반영해 노출 시계 갱신 + RPC 제공자 노드의 **스케줄러 구성**(기본/외부 구현) 확인 — 비기본 구현이면 제거 전 버전 고정 또는 제공자 교체 검토.

### 2026-12-17 blackteam — Solana-specific pattern: 「읽기 전용 인스트럭션 + 이벤트 오서리티 = inner-instruction 이벤트 위조 가젯」(CVE-2026-84996 · B116/A183 족) + 「베어러 권한은 이미 공표되어 있다」(A229 솔라나 번역)

- **패턴 1 — Anchor CPI 이벤트 클라이언트의 식별자 미검사(실증 = `@across-protocol/sdk` ≥4.2.0 <4.4.13 · SVM SpokePool `DLv3NggMiSaef97YCkew5xKUHDh13tVGZ7tydt3ZeAru` · CVE 레코드 12-16 발행 · 착취 관측 0 · 저장소 비공개로 diff 미확인)**: `emit_cpi!`의 진짜 자기 호출은 **데이터 = 8바이트 Anchor CPI 이벤트 식별자 `e445a52e51cb9a1d` + Borsh 페이로드**, 계정 = `__event_authority` PDA 단독. Across의 `SvmCpiEventsClient.processEventFromTx`는 **식별자 없이** 「대상 프로그램으로 향함 + 유일 계정 = 이벤트 오서리티」만으로 inner instruction을 이벤트로 디코딩 → 공격자는 **래퍼 프로그램**을 배포해 대상 프로그램의 **읽기 전용 `GetUnsafeDepositId` 인스트럭션에 CPI**(이벤트 오서리티를 유일 계정으로)하고 **인자 뒤에 작성한 페이로드를 덧붙임** → 클라이언트 검사를 통과한 **팬텀 `FundsDeposited`/`FilledRelay`**(에스크로 0). 성립 3술어 = (a) 대상 프로그램에 **누구나 호출 가능**한 인스트럭션 (b) 그 인스트럭션이 **이벤트 오서리티 PDA를 유일 계정으로 받아들임**(읽기 전용이면 서명·writable 불필요) (c) 인스트럭션 데이터 **꼬리를 검증하지 않음**(Anchor 디스패치는 8바이트 식별자+인자만 Borsh 디코딩 — 여분 바이트를 거부하지 않는 한 성립) → **대상 프로그램 1개가 '이벤트처럼 보이는 inner instruction'의 무한 공급원**이 된다. **클라이언트측 필수 결속 4겹**: ① **8바이트 식별자 일치**(이벤트별 `sha256("event:<AccountName>")` 앞 8바이트 — `e445a52e51cb9a1d`는 Anchor CPI 이벤트 **태그**로서 진짜 `emit_cpi!` 데이터는 정확히 8바이트) ② 프로그램 id + 이벤트 오서리티 주소 쌍 ③ **데이터 길이 == 8**(자기 호출 프레임) ④ 소유 인스트럭션 프레임 = **대상 프로그램이 자기 자신을 호출**(caller program id == callee program id) — 래퍼 경유 CPI는 caller ≠ callee. Anchor TS **#5413**(블랙 12-12 관측)의 「자기 프로그램 inner 명령 + `EVENT_IX_TAG_LE`만 유지」가 이 4겹을 기본 제공 — **자체 파서를 쓰면 이 검사를 다시 구현해야 한다**. **공시 지연 각주**: 수정 4.4.13 = **2026-07-17** 발행(npm 실측) · CVE 레코드 = 12-16 → **5개월**.
  - **Solana context**: 이벤트 평면은 읽기 전용 로그가 아니라 **오프체인 keeper·인덱서·릴레이어·정산 조정자의 조건문**이다(B116). 온체인 `emit!`/`emit_cpi!`의 무결성(로그 직접 기록 불가)과 **오프체인 소비자의 '무엇을 이벤트로 받아들일지' 판정**은 별개 평면 — 후자의 결함은 전자의 암호학적 보장으로 보호되지 않는다.
  - **Microstable applicability(2026-12-17 재실측)**: **NOT ACTIVE(구조적)** — (1) 프로그램 이벤트 표면 부재: lib.rs `emit!`/`emit_cpi!` **0** (2) 키퍼 이벤트·inner-instruction 소비 API **0**: `add_program_event_subscriber|on_logs|logs_subscribe|LogsSubscribe|EventParser|addEventListener|event_subscribe|inner_instructions|innerInstructions` → keeper/src 33파일 전수 **실매치 0**(`json_logs` 4히트 = tracing 출력 포맷 플래그) (3) keeper는 상태-풀(`utils::fetch_account`/`get_account_with_commitment`) · 전 소비가 계정 데이터+owner program 결속 경유. **잠복 거리 승계**: `anchor-client 0.31.1`이 **solana/Cargo.lock에 존재**(root lock에는 없음 — 양 록 비대칭 유지) → 이벤트 구독 도입 시 A183·본 패턴이 동시 활성화.
- **패턴 2 — 「베어러 권한은 유출 즉시 공표된다」(A229 솔라나 번역)**: EIP-7702는 침해된 EOA 키를 **누구나 호출 가능한 코드**로 위임시켜 권한을 비독점화한다(PoolTogether Pod 12-15 — +1h52m 카피캣 3인·+2h19m 제4자 소유권 탈취). Solana에는 EOA 위임 프리미티브가 없고 **키쌍 자체가 네이티브 베어러 서명자**다 → **A229의 ②단계(공표)가 기본 상태** = 유출된 키퍼 키는 처음부터 '누구나'(그 키를 가진 자) 쓸 수 있는 공개 권한. 설계적 함의 3개: (a) 사고 대응의 **「키 회수」는 존재하지 않는다 — 온체인 권한 교체(`rotate_keeper_set`)+지연+알림만이 폐쇄다** (b) 쿼럼 2-of-3은 **유출 1개로는 비독점화가 안 되는** 유일한 완충(2개 유출 시 A229와 동등) (c) 다중서명·타임록이 EOA를 대체하는 EVM 권고의 솔라나 등가 = **쿼럼 + 회전 지연 + 업그레이드 권한 핀**(이미 존재 — PT-1214-01의 「대상-증명 부재」만 잔존).
  - **Microstable applicability**: ✅ NOT ACTIVE(구조적) — 쿼럼 :1895-1924 2-of-3 · `KEEPER_ROTATION_DELAY_SLOTS=100` :133 · 업그레이드 권한 게이트 main.rs:168-169/178-179 → utils.rs:896·:1003 · 키퍼 로컬 키 핀 utils.rs:673-685 · 승인 잔존 레일(`approve|delegate|SetAuthority`) **0**. 잔존 = B15 캐리 + B45(devnet 업그레이드 권한 `Some`).

370. ☐ **비독점 권한 전제 대응 결속(A229 대응)**: (a) **키퍼 키 유출 시나리오 문서**에 「유출 = 공표」 전제 명시 — 대응 항목은 **키 삭제가 아니라 온체인 회전(`rotate_keeper_set`)+활성 슬롯 대기+알림**, 오프체인 키 폐기는 보조 수단으로만 기재 (b) **2-of-3 쿼럼의 열거형 테스트** — 키퍼 키 1개 유출(공격자 서명 1 + 정직 1 = 거부)·2개 유출(= 통과 → A229 등가) 경계를 단언하고, **2개 유출 탐지 트리거**(비-정상 조합 서명 관측)를 와치독에 결속 (c) **「구 배포」관리자 재무**: devnet·이전 프로그램 id·이전 키퍼 세트의 업그레이드 권한·소유 계정을 표로 열거해 `Some`이면 B45 수정 목록에 포함(renounce 또는 핀) (d) 배선 증거 = `main.rs:168-169/178-179` → `utils.rs:896`·`:1003` 호출 사이트를 테스트로 동결.
371. ☐ **inner-instruction 이벤트 소비 4겹 결속(CVE-2026-84996 대응 — B116/A183 확장)**: (a) 키퍼·대시보드·스크립트에 **이벤트/로그/inner-instruction 소비 경로가 생기는 순간** 의무: ① 이벤트별 8바이트 Anchor 식별자 일치 ② (프로그램 id, `__event_authority`) 쌍 ③ **데이터 길이 == 8**(자기 호출 태그) ④ **caller == callee 프로그램**(래퍼 경유 CPI 거부) — Anchor TS `EventParser.parseCpiEvents`(#5413) **또는 동등 검사를 재구현한 자체 파서**만 허용, 「프로그램+오서리티 계정만 보고 디코딩」하는 파서 금지 (b) **정적 게이트**: keeper/src에서 `innerInstructions|inner_instructions|parseCpiEvents|EventParser|addEventListener` 신규 도입 시 리뷰 강제(현재 실매치 **0** — 동결값) (c) **이벤트는 힌트·행동은 상태-풀** 원칙 유지(이벤트 기반 권한 행동 금지 — B116 방어 1) (d) `anchor-client 0.31.1`(solana/Cargo.lock) 사용처 변화(이벤트 구독 추가)를 감시 항목으로 등록.

## Solana-Specific Defense Checklist Update

### 2026-12-17 — 경로-술어의 인증-술어 치환(A230, CVE-2026-84996 — `@across-protocol/sdk` 수정 4.4.13 = 2026-07-17 게시·CVE 레코드 12-16·착취 관측 0)·스페큘레이티브 고속 경로의 전제 공백(A231, sbpf #358·#372·#378 — 2026-12-15T16:20Z 머지 → 12-16T16:46Z 전량 수정 · main 전용·태그 0·agave 핀 0)·타깃 ABI 의존 와이어 레이아웃(A232, Anchor v2 #5429 이슈·#5430 수정 open — rc.4는 호스트 컴파일 거부[라우드]·무음 분기는 미출시)의 Solana 평면 투영 + agave v4.5.1 패치 릴리스 실측(A196·A221 미포함 · 엔트리-바이트 예산 = 리더 측 정책) + 게이트 3(☐372·☐373·☐374)

**A230(경로-술어의 인증-술어 치환)의 Solana 평면**:
- (a) **존재 범위 = `emit_cpi!` 소비자 전체(자체 파서 한정)**: Anchor TS `EventParser.parseCpiEvents`(#5413 — v2 `anchor-next`·open)는 「자기 프로그램 inner 명령 + `EVENT_IX_TAG_LE`만 유지」를 기본 제공 = 올바른 기본값 · 자체 파서(Across `SvmCpiEventsClient`)는 그 검사를 다시 구현해야 했고 **봉투 검사(프로그램 id + 오서리티 계정)만으로 대체**했다(4.4.12 취약 라인 주석 「assumed header」). 태그 상수는 LE 바이트열 `e4 45 a5 2e 51 cb 9a 1d`(러스트 `anchor-lang` `EVENT_IX_TAG_LE`) — 재구현 시 다이제스트 순서를 그대로 쓰면 진짜 이벤트 전부 거부(라우드).
- (b) **Solana 특화 좌표 — 가젯은 표적 프로그램의 '친절'에서 나온다**: 읽기-전용 뷰 인스트럭션은 ① 계정 목록을 느슨하게 수용(오서리티 PDA 단독 — 서명·writable 불요) ② Borsh 인자 뒤 바이트를 검사하지 않는다(앞부분만 디코딩) → **뷰 인스트럭션 = 임의 꼬리 페이로드 운반체**. 방어는 표적이 아니라 **소비자**에 있다(내용 태그 + caller==callee 자기 호출 프레임 + 거부 계측).
- (c) **Microstable 트리 실측(day 131)**: 이벤트·inner-instruction·로그 구독 소비 **0**(전 대소문어 렌즈 6표면 = 전부 `json_logs` 트레이싱 플래그 — `on_log` 부분 문자열 오탐) · 프로그램 `emit!/emit_cpi!` **0** · 키퍼 = 상태-풀(`utils::fetch_account`) · `anchor-client 0.31.1` solana 록 존재(Rust 측 CPI 이벤트 파서 공식 API 부재 — 자체 구현 시 ☐372 트리거).

**A231(스페큘레이티브 고속 경로의 전제 공백)의 Solana 평면**:
- (a) **존재 범위 = `main` 한정 24h25m47s**: sbpf 태그 최신 v0.31.0(12-14T16:04:31Z)은 #358 이전 → 결함 0 · v0.32.0 미컷(draft #379 = 수정 머지 22분 뒤) · agave 핀 v4.5.1 `=0.27.0`/master `^0.31.0` → **결함을 소비한 검증자 릴리스 0** — 단 agave가 `jit` 피처를 상시 활성(`programs/bpf_loader/Cargo.toml:46`·`svm/Cargo.toml:145`·`not(target_os = "windows")`·`x86_64`)하므로 **다음 sbpf 범프가 내려오는 날** 모든 x86_64 검증자가 이 고속 경로 위에서 프로그램을 실행한다.
- (b) **Solana 특화 좌표 — 게스트 주소 → 호스트 포인터 번역의 검사는 기계어에 있다**: VM 주소 상위 32비트 = 영역 인덱스 `u` → `MemoryRegion`(40B) 배열 오프셋 = `u * 40` → `vm_addr ≤ addr < vm_addr + len` 검사 후 `host_addr` 변환. 수정 전 코드는 `S32 imul`(래핑) → `S64 cmp`(우회) → **게스트 1개의 로드/스토어 주소로 `MemoryRegion`을 필드-시프트된 오프셋에서 읽음**(8·16·…·192 = 40의 격자 → 진짜 영역들의 필드를 서로 섞은 위조 영역 또는 배열 끝 너머). 인터프리터·구 JIT은 영향 0 → **같은 프로그램이 백엔드마다 다르게 실패**(A185 「판정 백엔드 분기」의 메모리-안전 변형 · OtterSec 「JIT/비JIT 합의 분기」[B101]과 같은 축).
- (c) **9일 내 2번째 인스턴스(수렴)**: #334(12-02 — parrot JIT 예산 검사 slow-path 전용 → #342 revert) · #358(12-15) → #372·#378 → **고속 경로는 '전제'를 코드로 쓰지 않으면 산문에만 존재한다**.
- (d) **Microstable 트리 실측(day 131)**: `solana-sbpf|sbpf|JIT` **0** · 양 록 sbpf 0(root 261 / solana 663 — `agave-feature-set` 1만) · 스케일-도메인 렌즈(표현식 단위 ±3행): lib.rs 비교-내-승법 **0**(4행 창 표면 5 = 주석·상수 4 + `:3467 start = i * 8` → `[u8; 32]` 인덱싱 = Rust 런타임 바운드 체크[라우드]) · keeper = `rebalance.rs:971 … saturating_mul(1_000)`(포화 — 랩 없음)·`optimizer.rs:1221`·`utils.rs:759`(역참조 오탐)·`tournament.rs:176/180`(f64 비교 — 랩 개념 없음).

**A232(타깃 ABI 의존 와이어 레이아웃)의 Solana 평면**:
- (a) **존재 범위 = anchor-next(v2) `Slab<H, T>` 꼬리 — 미출시 라인**: crates.io `anchor-lang` 최신 **2.0.0-rc.4(2026-11-14T13:31:32Z)** 게시본 `src/accounts/slab.rs` = `ITEMS_OFFSET` 「`LEN_OFFSET + 4`, rounded up to `align_of::<T>()`」(L224-228) + const 단언 `!HAS_TAIL || align_of::<T>() <= 8`(L259) **미게이트** → 호스트(x86_64·aarch64)에서 `u128` 꼬리 타입은 **컴파일 거부**(라우드) · **#5416**(12-11T21:09:34Z · `#[cfg(target_os = "solana")]` · 미출시)이 단언을 끈 뒤 호스트 빌드가 통과 → **같은 소스가 타깃마다 다른 계정 레이아웃**(SBF 8바이트 정렬 vs 호스트 16) · 수정 #5430(`TAIL_ALIGN = min(align_of::<T>(), 8)`·런타임 정렬 검증·비정렬 바이트 연산 — 재현 테스트 `slab_padding_repro` 10/10·`miri_slab_alignment` 5/5) **open**.
- (b) **Solana 특화 좌표 — 계정 데이터는 8바이트 정렬, 러스트 타입은 타깃 정렬**: `[u8; N]` 계정 데이터 위에 `&T`를 얹는 제로-카피는 ① 형식이 `repr(C)`·`align_of`의 함수 ② 호스트 빌드의 `align_of`가 SBF와 다르다(`u128`/`i128` = 16 vs 8) → 호스트 테스트·Rust 클라이언트·키퍼는 **체인과 다른 오프셋**을 읽고(또는 저정렬 참조 = UB) 검증한다. 쌍둥이: agave #17401(`AccountInfo`↔SDK 레이아웃 단언을 64비트 호스트로만 게이트 — wasm32 = 32B) = **'차이가 나는 타깃에서 단언만 끈다'**.
- (c) **Microstable 트리 실측(day 131)**: `zero_copy|ZeroCopy` **0** · `bytemuck` 0 · `repr(C)|repr(packed)` 0 · `align_of` 0 · `AccountLoader` 0 · `Pod|PodU128` 0 · `transmute` 0 · `size_of::<` 0 · **계정 구조체 u128/i128 필드 0**(`u128` 32회·`i128` 2회 = 산술 중간값[lib.rs:3267-3313 Pyth 스케일 등] · keeper 63/4회) → 전 계정 직렬화 = **borsh(타깃-무관)**.

372. ☐ **inner-instruction 이벤트 소비의 내용-태그 결속(A230 대응 — 블랙 ☐371의 4겹과 상호 참조)**: (a) 키퍼·대시보드·스크립트에 이벤트/로그/inner-instruction 소비 경로가 생기는 순간 **의무 결속 테스트 3종** — ① 위조 프레임(래퍼 경유 CPI·오서리티 단독 계정·꼬리 페이로드)이 거부되는가 ② 태그 상수가 **리틀엔디언 바이트열**(`e4 45 a5 2e 51 cb 9a 1d`)임을 바이트 단위로 고정(다이제스트 순서 오탐 방지) ③ 거부가 **카운터·로그로 계측**되는가(수정의 `continue` 침묵 재현 금지) (b) 정적 게이트: keeper/src에서 `innerInstructions|inner_instructions|parseCpiEvents|decodeEvent|__event_authority|addEventListener` **실매치 발생 시** 리뷰 강제(현재 실매치 0 — `json_logs`는 트레이싱 플래그) (c) 뷰 인스트럭션 설계 규칙: 프로그램에 읽기-전용 인스트럭션을 추가할 때 **인자 길이 정확 매칭**(뒤 바이트 거부) 또는 **오서리티 PDA 단독 계정 수용 금지** — Microstable이 이벤트를 발행하지 않아도 남의 소비자를 위한 가젯이 되지 않도록.
373. ☐ **스케일-후-검사·고속-경로 전제 결속(A231 대응)**: (a) 색인 스케일링 전수(`i * N`·`idx * size` → 슬라이스/배열 인덱싱)를 **'원시 인덱스를 먼저 비교' 형태**로 동결 — 현재 lib.rs 1곳(`:3467 i * 8` → `[u8; 32]`, 런타임 바운드 체크로 라우드)을 **예외 목록에 등록**하고 새 사이트는 `checked_mul` 또는 선-비교 형태 강제 (b) **성능 최적화 PR의 전제 목록화** — '추측·스페큘레이티브·고속 경로' 키워드가 든 PR은 ① 전제(입력 형상·산술 성질) ② 진입점 검증 ③ 폴백이 실제로 도달하는 경계값 테스트 를 본문에 명시하게 하는 PR 템플릿 항목 (c) **RPC 노드 버전 시계**: agave의 sbpf 범프(`^0.31.0` → 다음) 채택 릴리스에서 `#358·#372·#378` 포함 여부를 태그 raw grep(`src/jit.rs`의 `aligned_memory_regions` S32 비교가 `imul` **앞에** 오는지)으로 확인하는 절차를 ☐267·☐365와 같은 시계에 추가.
374. ☐ **타깃-ABI 독립 와이어 형식 결속(A232 대응)**: (a) 계정·인자 직렬화는 **borsh만** 허용 — `#[zero_copy]`·`#[repr(C)]`·`bytemuck`·`Pod`·`AccountLoader` 도입 시 (i) `align_of`·`size_of` 산술이 호스트·SBF에서 같은 값을 주는지 **교차-타깃 결속 테스트**(호스트 `cargo test`와 SBF 타깃 빌드의 레이아웃 상수 대조) (ii) 16바이트 정렬 타입(`u128`·`i128`)은 `PodU128`류 래퍼 또는 `[u8; 16]` 사용 (b) `cfg(target_os|target_arch|target_pointer_width)`로 게이트되는 **단언·검사**가 생기면 그것이 지키던 불변식을 게이트된 타깃에서 어떻게 보장하는지를 PR 본문에 명시(현재 트리 `cfg(target_os|cfg(feature` **0** — 12-13 실측 승계) (c) Anchor v2 승격(`anchor-next`/`2.x`) 시 **#5416 포함 + #5430 미포함** RC는 채택 금지 목록에 명시.

## Solana-Specific Defense Checklist Update (2026-12-19 — A234 휴면-표면 정산-잔여 이관 루프)

**사고**: Drift Protocol V1(Solana) 12-16 심야~12-17, ~$540,258 USDC → 162 USDC. 2022 셧다운된 V1 프로그램이
온체인에 계속 라이브(Solana 프로그램은 배포 후 비활성화 스위치가 없다 — 「업그레이드 권한 철회」는 교체·파괴를 막을
뿐 실행을 못 막는다). 셧다운 후에도 누구나 계정 생성 가능 → 환불 정산(settle/claim)이 잔고를 클리어하지 않아 잔여
잔고가 이관 가능 상태로 남음 → 생성→입금→정산→청구 ~54k 루프로 잔여 축적 인출(플래시 아님 — 느린 루프형, 12-16
심야 개시 관측). 퍼플 WATCH 「잔여 집적」(☐369)의 4번째 멤버이자 named A234의 Solana 패턴화.

**코드-레벨 메커니즘(3단)**:
1. **휴면 생존**: 프로그램 배포 = 무기한 실행 가능. 셧다운은 운영 중단일 뿐 프로그램 자체는 권한만 유효하면 언제든
   호출 가능 — 「안 쓰는 프로그램」은 공격 표면이 아니라 「잊은 잔고의 보관소」.
2. **정산-잔여 생존**: settle/claim 수학이 수취액을 0으로 클리어하지 않음(잔여 = 반올림·부분 정산·수수료 잔달) —
   잔여가 그대로 계정 잔고로 남아 이관 가능.
3. **무허가 재생성**: 셧다운 후 계정 생성이 permissionless → 잔여 표면을 루프(~54k)로 재생·인출.

**Microstable 대입 렌즈(PART B)**: redeem/burn/claim 계열이 잔고 클리어를 강제하는가(burn은 전액 소각 — ✅),
폐기/취소된 볼트·계정의 잔여가 이관 가능 상태로 남는가, keeper가 폐기 표면을 재생성할 수 있는가.
Solana 특화 함의: 프로그램 셧다운 시 (a) 잔여 잔고를 사전 정산·소각하거나 (b) 계정 생성 게이트를 남기고 (c)
「죽은 프로그램」 목록을 모니터링 대상에서 제거하지 말 것 — 잔여는 회전(어드바이저리 교체) 때 선택된다(☐369).

377. ☐ 휴면/폐기 표면 잔여 이관: 정산·클레임·인출 계열 인스트럭션이 「잔고 클리어」(전액 소각/전액 지급/이관 금지)를
      강제하는가 + 셧다운·비활성화 이후 계정 생성이 무허가로 남는가 + 죽은 표면의 잔여가 회전 시점에 선택 가능한가.

## Unattended Worker Death by Allocator-Budget-Exceeding Input (A235, agave issue #17441 + #17487 + #17508[블랙 12-19 레드 큐 인계] · issue 2026-12-15T08:20:59Z · #17487 merged 12-16T21:44:28Z · #17508 merged 12-18T17:11:26Z · stable 백포트 #17558 open · master 수정 착지)

**Mechanism(3단)**:
1. **섭취-시점 미강제**: 외부 스케줄러가 프로토콜-합법 배치(≤64 txs)를 보내면 validate_message가 수용하고, check_worker가 응답 영역을 **나중에** 할당한다(64×96B=6,144B). 할당은 사용-시점에 일어나므로 섭취 시점에는 예산 초과가 보이지 않는다.
2. **할당자-버전 종속 예산**: rts-alloc 5.1.0의 최대 크기 클래스 = 4,096B → 할당 None → `ExternalCheckWorkerError::AllocationFailure` → run() 전파 → 스레드가 로그 1줄 남기고 **종료 — 재시작 0 · 스케줄러 통지 0 · 배치 무응답**. master(rts-alloc 6.0, 8,192B)에서는 같은 입력이 정상 — **같은 프로토콜-합법 입력이 채널에 따라 치명/양성**. #17508 확장: tx당 resolved ALT pubkeys 255×32=8,160B도 같은 평면(4.5에서만 초과).
3. **무감독 사망의 누적**: 43~64 tx 배치를 몇 번만 보내면 체크 워커가 전부 소진(42×96=4,032가 최대 동작 배치) — 밸리데이터는 살아 있지만 외부-스케줄러 파이프라인은 조용히 죽는다(가용성·무 크래시).

**공격 시나리오(PoC)**: `--enable-scheduler-bindings` 밸리데이터에 43~64 tx 체크 배치를 3~4회 전송 → 전 체크 워커 사망 · 확장: resolved 주소 128~255개 v0 tx → master 기반 검증자 착륙·4.5 기반 검증자 할당 실패(롤아웃 혼합 플릿에서 착륙-비대칭).

**Microstable risk**: keeper 폴-기반(뱅킹-스테이지·외부 스케줄러·ALT 해석·rts_alloc 전부 0 — 11패턴 grep 실측) → NOT ACTIVE. 위험은 (a) 키퍼가 배치-워커/스레드-풀을 채택하고 (b) rts-alloc류 크기-클래스 할당자를 채택하고 (c) 워커의 할당-실패 경로가 재시작·통지 없이 exit할 때 활성.

**수렴(quirk 16)**: 72h 내 5멤버(이슈 1 + PR 3 + draft 1)가 같은 불변식 「할당 예산은 섭취-시점에 강제」 — #17561이 자원-회계 축(allocated bytes 미페이싱·미우선순위)까지 확장.

**생산 도달성**: jito-solana #1629가 BAM 배치·레거시 번들·TPU·투표 스케줄링을 외부 프로세스로 이동(공개 검색 좌표) → 취약 평면은 가설이 아니라 배치된 스택.

**Sources**: agave issue #17441(실패 모드 산문 본문 직독) · pulls/{17487,17508}(patch-diff diff 직독) · pulls/{17488 draft,17558 backport,17561 open} · commits(637c39d8 #17476 · c945db68 #17508) · modu 검색(jito-solana #1629)

## Seed-Path Truncation at Method-Call Boundary (A236, Anchor #5448 · open 2026-12-18T16:04:22Z · lang/syn/src/idl/accounts.rs +119/-5 · 회귀 테스트 동반)

**Mechanism**: `SeedPath::new`가 `()`를 포함한 첫 경로 성분에서 멈춘다 — `base.load()?.base_data_key.as_ref()` 시드가 IDL에 **계정 주소**(`path: "base"`)로 기록. TS accounts-resolver 같은 IDL-구동 PDA 유도 클라이언트는 **프로그램이 검사하는 주소와 다른 주소**를 계산한다(온체인 seeds 검사 = `base.base_data_key` — 본문: "compute a different address than the one the program checks. The on-chain seeds check is not affected."). 절단 술어는 `.key()`(시드=주소)에서 우연히 정확하지만 `.load()?.필드`(시드=필드 값)에서는 틀리다 — 온체인에는 보이지 않고 IDL-구동 도구에서만 발현하는 주소 분열.

**공격 시나리오**: IDL로 PDA를 유도하는 통합(계정 리졸버·생성 클라이언트)에서 프로그램-체크 PDA ≠ 클라이언트 PDA — 클라이언트는 프로그램이 통제하는 PDA가 아닌 주소로 서명·전송 → 통합이 조용히 잘못된 주소에 쓰거나 실패. 두 층이 서로 다른 주소를 '정준 PDA'로 삼는 분열 자체가 공격 표면.

**Microstable risk**: 시드 68곳 중 `.load()?` 형태 **0**(정적 프리픽스·`X.key().as_ref()`[절단=주소=정확]·Pubkey 인자 `as_ref()`) · TS 3파일 직접 `findProgramAddressSync`(7/7/8) → NOT ACTIVE. 위험은 IDL-구동 계정 리졸버(codama/client-gen) 채택 + AccountLoader 필드 시드 도입 시. 핀 0.31.1은 절단 동작 보유(수정 open).

**족(A164→A197→A219→#5448)**: 전부 IDL 변환층의 '기억된 경계 휴리스틱' — 타입 열거 갭 → 컨테이너 크기-접두사 → const-제네릭 이름 맹목 → 메서드-호출 경계 절단. 각각 변환층의 다른 위치, 같은 축(IDL ≠ 온체인 유발).

**Sources**: pulls/5448(body + files patch 직독) · 회귀 테스트 `Can resolve seeds from zero-copy account fields`

## Solana-Specific Defense Checklist Update (2026-12-19 — A235 할당-예산 섭취 강제 + A236 시드-경로 결속)

**A235 배움**: 나중에 할당할 영역의 크기는 섭취 시점에 계산 가능하다 — "일단 받고 나중에 할당 실패"는 프로토콜-합법 입력으로 도달 가능한 가용성 결함이다. 할당자의 최대 크기 클래스는 **릴리스 채널마다 다르므로** 같은 입력의 유효성이 채널의 함수다. 워커 스레드의 죽음은 크래시가 아니며, 재시작·통지가 없으면 조용한 파이프라인 사망이다.

**A236 배움**: IDL의 시드 경로는 온체인 검사와 **별도의 구현**이다 — 변환층의 경계 휴리스틱(첫 `()` 성분에서 정지)이 틀리면 클라이언트가 다른 주소를 유도한다. 시드가 `.key()`면 우연히 맞고 `.load()?.필드`면 틀린다.

378. ☐ 배치-워커 할당-예산 결속(A235 대응): 키퍼·데몬이 배치-워커/스레드-풀을 채택하는 순간 — ① 배치 수용 전 `(배치 수 × 응답 레코드 크기)`이 대상 할당자 최대 크기 클래스 이하임을 **섭취-시점** 검증(사용-시점 할당 실패 도달 금지) ② 워커의 어떤 Err 경로도 `exit`하지 않고 재시작·상위 통지가 강제되는지 결속 테스트(무감독 스레드 사망 금지) ③ 할당-바이트가 페이싱·우선순위 자원에 포함되는지(#17561 축).
379. ☐ IDL-시드 경로 결속(A236 대응): IDL-구동 PDA 유도(계정 리졸버·생성 클라이언트)를 채택하는 순간 — ① 시드 표현식이 `.key()`/`.as_ref()`(주소)만 사용하는지 전수 목록화(`.load()?` 시드 도입 금지 또는 결합 테스트) ② TS 리졸버가 유도한 PDA == 온체인 seeds 검사 주소 결합 테스트(#5448의 `Can resolve seeds from zero-copy account fields` 회귀 테스트 패턴) ③ 0.31.1 핀은 절단 동작 보유 — IDL 리졸버 채택 시 A197/A219/A236 3개 동시 평가.


## Solana-Specific Defense Checklist Update

### 2026-12-20 — Gala Solana 레그: 상한-인지형 무한 민트 + 킬스위치 동일-키 (A237)

Gala의 Solana 브리지가 침해된 민트 권한으로 **184.4B GALA를 프린트했다 — decimals 8 SPL 토큰의 u64 최대치 (2^64−1)/10^8 = 184.47B 직전까지**. 공격자는 상한을 인지하고 그 직전에서 멈췄다(산술 오버플로로 민트가 실패하지 않도록). 같은 키가 Ethereum 브리지의 일시정지 상태도 해제했다 — 정지 장치(pause)가 침해 권한과 동일하면 킬스위치는 공격자에게도 열려 있다.

**How to apply:** (1) 프로그램이 민트 권한을 보유한 SPL 민트는 `mint_authority` 침해 시 최대 발행량이 (2^64−1)/10^decimals임을 문서화하고, 자체 토큰에는 supply cap을 프로그램 상수로 강제한다. (2) 일시정지/회로차단기의 해제(recover/unpause) 권한은 트리거 권한과 다른 쿼럼·타임락으로 분리한다. (3) 공급 급등은 침해의 1차 신호 — 오프체인 모니터에 상한-근접 민트 경보를 둔다.

381. ☐ (A237 — Gala 12-18) 킬스위치 해제 권한이 운영/자금 권한과 동일 키·동일 쿼럼에 묶여 있으면 정지 장치가 공격자에게도 열려 있다 — 복구 경로 권한 분리 + 복구 타임락 확인. SPL 민트 authority 침해 시 최대 발행 = (2^64−1)/10^decimals — 민트 상한·decimals 프로그램 고정 + 상한-근접 민트 경보.
## One-Sided Bound Inheritance at the Consumption Layer (A241, anza-xyz/sbpf #381 + #382 · open 2026-12-18T19:21:40Z / 19:37:33Z · 동일 저자 16분 버스트 · 수정 미머지 = 전 채널[master+tags] 결함 보유 · agave 소비 0 실측)

**Mechanism(공통 불변식 + 2기작)**: 경계 술어의 두 에지 중 소비자 자신의 실행 경로가 필요로 하는 에지만 검사하고, 반대 에지는 생산자(ELF 로더/검증기)의 보증으로 간주한다. 생산자를 우회하는 섭취 경로(함수-레지스트리 텍스트-바이트 · 미검증 프로그램)에서 미검사 에지가 공격 표면이 된다.
- **#381**: ELF-로더는 `e_entry ∈ .text`를 검사한다(v0.32.0 elf.rs L884-887) — 텍스트-바이트 생성자는 동일 보증을 **비상속** → OOB 엔트리포인트(수정 테스트의 `usize::MAX`)가 엔진으로 유입: **인터프리터 = 깨끗한 `ExecutionOverrun` · JIT/Parrot = OOB 패닉**. 같은 입력, 엔진별 실패-모드 분기 — 패닉 엔진에서 임베더 호스트 프로세스가 사망한다. 수정: 섭취-시점 재검증 + 빈-텍스트 기본 엔트리포인트 보존.
- **#382**: Parrot 인터프리터의 분기 목표 계산(`RINSN + signext(offset)*8`)은 **상한 overrun 검사만** 존재(하한 0) → 검증기의 `JumpOutOfCode` 보증을 상속하지 않는 미검증 프로그램의 역방향 점프 = **텍스트-이전 임의 메모리 실행** → `UnsupportedInstruction`/segfault/예산 소진 · JIT `last_pc`는 부호 없는 나눗셈으로 선행 주소를 거대 pc로 포장. 수정: 하한 검사 + island `SigExecutionOverrun`(3→4엔트리) + 부호 있는 나눗셈.
- **진단 보조**: 같은 입력에서 한 엔진은 깨끗한 에러를 내고 다른 엔진은 패닉이면, 결손은 소비-계층 술어가 아니라 **섭취-계층 상속**에 있다 — 엔진별 실패-모드 분기는 결손 위치 표시기다.

**공격 시나리오(PoC)**: sbpf 임베더(시뮬레이터·퍼저·테스트 하네스)에서 레지스트리 엔트리포인트 = 텍스트 크기 또는 `usize::MAX`로 `new_from_text_bytes` → JIT/Parrot 패닉으로 하네스 전체 사망(배치 퍼징 중단) · 임베더가 검증기를 우회하고 미검증 바이트코드를 실행하면 역방향 점프로 **호스트 메모리 접근** — 도구 평면의 메모리-안전 결손. 검증자 온체인 평면은 ELF-로더 검사·검증기가 보호(본문 진술 + agave 소비 0 실측).

**Microstable risk**: NOT ACTIVE(구조적 — 10렌즈 전부 0매치/33파일 실측). 위험은 키퍼/테스트 스택이 sbpf 임베더(로컬 시뮬레이터·바이트코드 도구)를 채택할 때 — 현재 트리는 RPC 폴 + Anchor 프로그램으로 실행 엔진 표면 0. **변별**: A231(영역-형상 전제 미검증) vs A241(경계 에지 단층 검사 — 생산자 보증 비상속) · A235(할당자 버전이 가용성 술어에 진입) vs A241(소비 엔진이 실패 모드를 결정).

**Sources**: pulls/381·382(body+patch-diff diff 직독) · raw sbpf v0.32.0/src/elf.rs(L53·L884-887)·master/src/codegen/x64/insn.rs(L696-735) · agave v4.5.1+master from_text_bytes 전수 스캔(0)

## First-Match Return Attribution (A242, Anchor #5451 · open 2026-12-18T16:47:56Z · **12-19 창 내 생성·당시 미판정 → 관측-갭 회수[quirk 32]** · 핀 0.31.1·v0.32.3·v1.2.2·master 전부 취약 라인 보유 · A230 족 쌍둥이)

**Mechanism**: TS `.view()`가 시뮬레이션 로그에서 `Program return: <programId>` **접두어 첫 매치**를 반환값으로 채택 — 어느 상위 호출에 귀속되는지 식별 없음. 동일 프로그램의 사전 인스트럭션이 반환 로그를 선출하면 뷰가 **그 값**을 무음으로 반환한다(저자 실증: 같은 프로그램 3호출이 1·2·3을 반환하면 중간 `.view()`가 1을 반환) — **fail-wrong**. 수정(`findViewReturn`)은 depth-0 상위 호출 중 동일 프로그램 사전-호출 수를 건너뛰고 뷰 자신의 호출에서 판독 + CPI 깊이 추적 — **귀속의 호출-식별 결손**이 결함의 정체.

**공격 시나리오(PoC)**: tx = [동일 프로그램 pre-ix(반환 X) + view 대상(반환 Y)] → `.view()` = X → 오프체인 의사결정(키핑·오라클·UI)이 X를 Y로 수용. `preInstructions`를 외부 입력으로 조립하는 통합에서는 선두 호출의 반환값을 공격자가 심을 수 있다.

**Microstable risk**: NOT ACTIVE(구조적 — TS/JS 15파일 `.view(` 0 · keeper `Program return` 0). **핀 0.31.1이 취약 라인 보유**(raw 실측: `startsWith(returnPrefix)` 1히트) — TS 클라이언트가 `.view()` + 동일 프로그램 preInstructions를 채택하면 활성. A183(이벤트 구독)과 함께 TS 클라이언트 표면 감시 항목. **변별**: A230(CPI 이벤트 — 행선지를 내용 증명으로) vs A242(반환 로그 — **순서[선두]**를 귀속으로): 같은 족 「시뮬레이션 출력 파서의 호출-식별 결손」, 좌표가 다름(이벤트 vs 리턴).

**Sources**: pulls/5451(body+diff) · raw anchor {v0.31.1, v0.32.3, v1.2.2, master}/ts/packages/anchor/src/program/namespace/views.ts grep(first-match 1·fixed 0 ×4)

## Solana-Specific Defense Checklist Update

### 2026-12-20 — redteam: 소비-계층 단-에지 경계(A241) + 반환-로그 선두-매치 귀속(A242)

**How to apply:** (1) VM/인터프리터를 임베드하는 도구는 엔트리포인트·분기 목표 등 **모든 경계 에지를 섭취-시점에 재검증**한다 — 생산자(로더/검증기) 보증을 소비 계층이 상속했다고 가정하지 않는다. 같은 입력에 엔진별로 에러/패닉이 갈리면 섭취 계층 결손을 의심한다. (2) 시뮬레이션 출력(이벤트·반환 로그)을 파싱하는 클라이언트는 **프로그램-ID 접두어만으로 귀속하지 않는다** — 상위 호출 계수·CPI 깊이로 자기 호출의 출력만 판독한다. (3) 실패-모드 분기(한 엔진은 에러, 다른 엔진은 패닉)는 진단 신호로 기록한다 — 술어 결손의 위치를 표시한다.

382. ☐ (A241 — sbpf #381/#382) 트리가 sbpf 임베더(시뮬레이터·퍼저·VM 호스트)를 채택하면 섭취-시점 엔트리포인트·분기 하한 재검증 유무를 감사한다 — 수정 미머지로 전 채널 결함 보유(임베더 평면) · agave 소비 0 실측(2026-12-20).
383. ☐ (A242 — Anchor #5451) TS 클라이언트가 `.view()`를 채택하고 동일 프로그램 preInstructions를 조합하면 반환-로그 귀속의 호출-식별 유무를 감사한다 — 핀 0.31.1 취약 라인 보유(수정 open 2026-12-18).


## Solana-Specific Defense Checklist Update

### 2026-12-21 — blackteam: 배포-키 상시 권한 잔존(PG2 강화) + 오프체인 가격 서명자 서버 침해(Lavarage RCA 확정)

**How to apply:** (1) 배포·초기화에 쓴 키는 배포 완료 시점에 **스코프를 실측해 폐기/회수한다** — 배포 키가 라이브 자금 경로(LP 인출·민트·업그레이드)에 남아 있으면 그 키의 유출 = 그 경로의 전량 유출(PG2: 배포 키로 LP 전량 인출, 렌딩 풀 무영향 — 권한 스코프의 실측이 공격 범위의 실측). (2) 오프체인 서명자(가격·정산·attestation)의 키는 서명 전용 격리 호스트로 둔다 — 운영 서버의 내부 도구 취약점이 서명 키 침투 경로가 되면 온체인 검증 논리는 정상 작동해도 신뢰 앵커가 깨진다(Lavarage: 컨트랙트 "operated as designed" — 위조 가격 수용, 온체인 결함 아님). (3) 단일 서명자 가격 수용 경로에는 제2 가격원·편차 회로차단기를 붙인다 — 위조 가격이 "범위 내"로 위장하면 범위 게이트만으로는 못 막는다.

**Microstable 실측(2렌즈, 2026-12-21)**: ①PG2 렌즈 — TRUSTED_INITIALIZER 6히트(:149 `initialize` 1회성 초기화 · prod에서 초기화 이후 자금 경로 0 — A240 재봉인 캐리 수렴 · devnet_force_reinit :2010은 #[cfg(devnet-admin)] 이중 컴파일) → **✅(구조적)** · 프로그램 업그레이드 권한은 keeper 기동 게이트(verify_upgrade_authority_immutable :896 · enforce_upgrade_authority_pinning :1003)와 PT-BLACK-1214-01(자기-증명/대상-증명 비대칭)이 감시 중. ②Lavarage 렌즈 — lib.rs ed25519/secp256k1/verify_signature/sig_verify/check_sig **전부 0매치** → 오프체인 시그 기반 데이터 수용 경로 부재, 가격 권한 = 키퍼 tx Signer 2-of-3 쿼럼 + 범위 게이트 + validate_spot_vs_twap → **✅(구조적)** — 단 키퍼 키 2개 동시 유출 시 쿼럼 자체가 통과(A229 잔존 2의 등가 — 감시 유지).

385. ☐ (Lavarage 12-14 RCA — 12-19 공식 발행) 오프체인 서명 기반 데이터(가격·정산·attestation)를 수용하는 경로가 있으면 ①서명자 키의 보관 격리(운영 서버 상주 여부) ②제2 가격원·편차 회로차단기 유무를 감사한다 — Microstable: 오프체인 시그 검증 0매치·키퍼 2-of-3 쿼럼으로 ✅(구조적, 2026-12-21 실측).
## Torn Seed Composition via Concurrent Same-Account Reads (A243, Anchor #5455 + issue #5454 · open 2026-12-20T06:17:27Z · **창 내 생성** · 수정 미머지 = 핀 0.31.1 포함 취약 기전 보유)

**Mechanism**: TS 계정 리졸버가 하나의 PDA 시드 배열을 `Promise.all(seeds.map(toBuffer))`로 병렬 해석하는데, 시드가 같은 계정의 서로 다른 필드를 읽으면 `AccountStore`가 in-flight 로드를 캐시하지 않아(`_cache.has` 개별 검사·인라인 await) 동일 주소 `getAccountInfo` ×2가 발사된다. 두 응답이 서로 다른 스냅샷이면 PDA가 **단일 시점에 존재한 적 없는 필드 조합**(x=첫 응답·y=둘째 응답)에서 유도되고, 유도 주소는 어느 응답과도 매치되지 않는 제3 상태 — 에러 0(fail-wrong). 수정은 pending `Promise`를 주소 키로 선-캐시(in-flight dedup) + 실패/부재 시 소거. 온체인 단일 트랜잭션의 계정 읽기는 원자적이라 클라이언트 리졸버 평면 결함(시드가 계정-필드 참조일 때만 성립).
**Microstable risk**: **NOT ACTIVE(구조적)** — resolver 플로우 미사용(`resolvePda|accounts-resolver|.pubkeys()` 0매치), TS 시드 5지점 전부 상수, keeper 동시 fetch 0(`join!` 계열 0매치), devnet-e2e `Promise.all`은 전부 이종 주소 병렬. **LATENT**: (a) accounts-resolver 다중-필드 시드를 쓰는 TS 도구/프론트 채택 — 핀 0.31.1이 취약 기전(`:322 Promise.all` + 비중복 store) 보유, (b) keeper가 tokio::join!로 동일 계정 다중 필드 동시 읽기 도입.
**Sources**: coral-xyz/anchor #5455(diff: accounts-resolver.ts + tests/accounts-resolver.spec.ts +59 회귀) · issues/5454(재현: Base{x,y}, (10,3)/(20,5) → (10,5)) · raw v0.31.1 accounts-resolver.ts(:322/:560).

## Solana-Specific Defense Checklist Update (2026-12-21 — A243 찢어진 조합 + PQ 진입 좌표)

386. ☐ (LATENT) TS 리졸버 다중-필드 시드 채택 감시 — 동일 계정 병렬 읽기의 스냅샷-혼합 PDA(핀 0.31.1 기전 보유 실측). 채택 시: 단일-스냅샷 보증(in-flight dedup) 회귀 테스트 요구 + keeper tokio::join! 동시 다중 필드 읽기 도입 감시.
## Solana-Specific Defense Checklist Update

**2026-12-22 blackteam — 쿼럼 퇴화(A244)·공유 업그레이드 실패 도메인(A9/DexFi) 게이트 2**

- **A244 렌즈 — 「배치된 카디널리티」를 코드가 아니라 배치 상태에서 실측**: Solana 프로그램의 서명자 전수(`Signer<'info>` 계정 열거 → 인스트럭션×쿼럼 매트릭스)만으로는 불충분 — (a) **허용목록(OR)과 임계값(AND)을 분리**해 세고(12-22 실측: `allowed_authorities` 5멤버 OR vs keeper 2-of-3 AND), (b) **PDA가 아닌 하드코딩 EDA 상수의 역할 수**를 센다(`TRUSTED_INITIALIZER` 5역할 — 초기화·마이그레이션·Pyth 쓰기 허용목록·트레서리·devnet), (c) devnet 호환 절(`write_authority == price account itself` :3250)이 cfg 게이트 밖에 있는지 확인. Microstable: 인스트럭션 평면 ✅ / 허용목록·트레서리 평면 ⚠️ LATENT(PT-BLACK-1222-01). TAC 실증: 1그룹·1 voter 배치가 「여러 참여자」 설계 전제를 무효화 — 브리지·오라클·키퍼 회전·회로차단기 복구 모두 같은 술어로 재측정 대상.
- **A9/DexFi 렌즈 — 공유 구현 = 상관 실패 도메인**: EVM 비콘 프록시의 Solana 등가물은 없지만 「1회 서명 → 전 사용자 계정」 구조는 upgrade authority 단일 키 + 기동 1회 게이트로 동형. **업그레이드/배포 tx 자체가 알림 트리거**여야 한다(정당 호출은 코드 가드가 못 막음 — DexFi +25분). 「임계값은 정당하게 충족됐다」는 A9의 새 독해(권한 획득 ≠ 권한 사용).

388. ☐ **배치 카디널리티 실측 게이트(A244)** — 각 자금/가격 경로에 대해 (1) 목록 카디널리티(허용 키 수) (2) 게이트 카디널리티(필요 서명 수) (3) 목록↔게이트 결합 방식(OR/AND) (4) 하드코딩 EDA 상수의 역할 수를 표로 작성 — `Microstable: keeper 3/2/AND/TRUSTED_INITIALIZER 5역할` · `Pyth write-authority 5/—/OR/—` — 목록>게이트이면서 OR 결합이면 LATENT로 등재하고 무허가 경로 리팩터링 시 임계값 검사로 전환 조건을 명시.
389. ☐ **공유 업그레이드 실패 도메인 게이트(A9)** — 구현 공유 계층(비콘·프록시 구현·프로그램 단일 배포)과 권한 평면(업그레이드 권한 수·멀티시그 임계값)을 분리 기록 — 감시는 **업그레이드/배포 tx 이벤트**를 1차 트리거로(코드 레벨 가드는 정당 호출을 못 막음) — 키퍼 기동 1회 게이트를 주기 재검사로 승격(PT-ARCH-1129-01·PT-BLACK-1214-01 연결).

### 2026-12-22 — redteam: 일정-인지 변환의 미래-항목 상실(A247 — solana-sdk #1136 · vote-interface 11.0.0 2026-12-21T13:40Z · 게시본 결함 0)

- **Mechanism**: `VoteStateV5::from_v4` 사전 = `authorized_voters.iter().rev().find(|(&epoch,_)| epoch <= clock.epoch)` — SIMD-0701 「the last entry is the one with the highest epoch」와 상반 · V4의 에포크-예약 권한 맵에서 **미래 예약을 버려 현재 voter가 무기한 잔존**(회전 취소) · 테스트 `from_v4_preserves_vote_account_state`가 「future voters are dropped」를 단언 → 수정이 `&voters[1]`→`&voters[3]`으로 반전(손실을 고정한 테스트 = 발산 고착) · 도입 #1113(12-20T10:20Z) → 수정 #1136(12-21T12:45Z) = master 전용 26h · `vote-interface@v10.0.0` raw `pub fn from_v4` 0 / `v11.0.0` 1.
- **Microstable risk**: NOT ACTIVE(구조적·cfg) — 핀 vote-interface 2.2.6(V5 부재) · 동형 경로 = `devnet_force_reinit`(lib.rs:2010, `#[cfg(feature = "devnet-admin")]`)가 `keeper_set = new` 즉시 기록 + `pending_keeper_set`/`pending_keeper_activation_slot` 0화(:2047-2048) = 대기 중 회전 타임락(`rotate_keeper_set` :1910-1921) 우회 · 가드 TRUSTED_INITIALIZER(블랙 PT-BLACK-1222-01 역할 3 — 권한 신규 아님, 「예약-회전 취소」 패싯 신규) · 메인넷 cfg 제외.
- **How to apply:** (1) 버전/레이아웃 변환 루틴을 감사할 때 「현재 유효 값」 선택이 `<= now` 필터면 **저장소의 미래-예약 항목(에포크·슬롯·블록 높이)이 변환 후에도 살아있는지**를 전수한다 — 사양의 선택 규칙(`last` vs `last ≤ now`)을 코드·테스트와 대조한다. (2) 회귀 테스트가 「X는 버려진다」형 단언을 담으면 그것이 사양인지 구현 아티팩트인지 확인한다. (3) 재초기화·재구성 경로(re-init·migration)가 예약 상태(pending set·activation slot)를 0화하는지 열거하고, 그 경로의 서명자·cfg 게이트를 기록한다.

392. ☐ (A247 — solana-sdk #1136) 예약-상태(pending authority/set + activation slot/epoch)를 0화하는 모든 재초기화·변환·마이그레이션 경로를 전수하고 (`devnet_force_reinit` cfg `devnet-admin` 게이트 확인 포함) 변환 로직 도입 시 `<= now` 필터와 사양 선택 규칙(`last`) 대조 — vote-interface 11.0.0 핀 상승 또는 keeper-rotation 모델 변경(에포크→단일) 시 재평가.

### 2026-12-23 — blackteam: 자발적 권한-포기 불변 레거시 표면(A153 강화 — sTONks Virtual LP v1 · TON 2026-12-21) + 예치 레그 fail-open→0 평가(A2+A3 강화 — Bancor LM · Ethereum 2026-12-22)

- **Mechanism (sTONks)**: 레거시 Virtual LP v1 Jetton 컨트랙트가 **호출자 제공 전송 수량을 지불액과 대조하지 않아**(샘플 1 TON → 13.7M TONSKI → 매도 324.6 TON) LP 볼트에서 초과 인출 · 컨트랙트는 **소유권 포기 + 불변**(「have renounced ownership and are immutable, so the vulnerability cannot be fixed through an upgrade」) → 07:37Z 첫 드레인 ~ 10:19Z 공식 확인 약 2h40m 드레인 지속·차단 불가 · TON 자산-발행자 전송 훅 거부목록 층 부재 → 남은 액추에이터 = **화이트햇 바운티 협상**(10% · 54,440 + 905 TON 반환 = 55,345.90 TON · 역산 추출 ~60,489 TON) · v2·Seed LP는 다른 코드(수정판)지만 v1 풀 유동성은 **라이브**(구매 tx 실패 중에도 잔존) → 마이그레이션 = 사후 유일한 정리.
- **Mechanism (Bancor LM)**: `deposit()` → `ExchangePortal` → **1inch `getExpectedReturn`**(live Uniswap V2 잔고 스팟 견적)을 보유 총액 평가로 사용 · TWAP 0 · 편차 한도 0 · stale 검사 0 · **가격 요청 실패 시 0을 반환하는 에러 핸들러** → 첫 예치 0.12 ETH→1.61 쉐어 vs 두 번째 0.002 ETH→**2.44M 쉐어(~99.99% · ETH당 ~9,000만 배)** → ~9.29 ETH 인출(자산 ~80%) · 이벤트 로그: 플래시 19,794.56 WETH 유입 2건은 **인출 2회를 둘러싸고**(예치가 아님) 즉시 반환 · 개장-종장 사이 리저브 업데이트 0 → **예치 레그 ≈0 평가(실패→0) · 인출 레그 부풀린 평가(플래시)** = 두 레그가 서로 다른 수단으로 공격.
- **Microstable risk (PART B 12-23 실측)**: (1) mint 수량 = 프로그램 산정 `floor(gross×SCALE/cr_target)`(lib.rs:1025-1027) + `min_out` 하한 → **사용자 제공 수량 경로 0** ✅ NOT ACTIVE(구조적) (2) **가격 평가를 분모로 하는 쉐어/주식 발행 경로 0**(mint 정적 `cr_target` · redeem `deposits/supply` :1378-1401) ✅ — 잔여 = 가격 읽기 실패 시 기본값 경로 전수(`unwrap_or*`·`.ok()`·`unwrap_or_default`) 결과는 findings 12-23 표 (3) **불변 선호 동형 ⚠️**: keeper `enforce_upgrade_authority_pinning`(utils.rs:1003-1056)가 `MICROSTABLE_EXPECTED_UPGRADE_AUTHORITY=none` = **불변 요구**를 최선 상태로 취급하면서 **대상 바이트 증명 0**(`verify_program_deployed` :880-883 `..`로 slot 폐기 · ELF 해시 0 — PT-BLACK-1214-01 MEDIUM 캐리) = 「포기-불변을 신뢰 신호로 쓰는」 sTONks 와 동형 · 불변 선호는 **동결된 바이트가 검증된 경우에만** 방어. (4) 폐기-라우터 잔존 승인(Gate Web3) 축 = Solana에 ERC-20 승인 평면 없음(`delegate|Approve|revoke` 0매치 캐리) ✅ 구조적.
- **How to apply:** (1) 「업그레이드 권한 None·소유권 포기」를 보안 속성으로 셀 때 **동결되는 바이트의 증명**(해시·슬롯·감사 대상 아티팩트 일치)이 전제인지 먼저 확인 — 증명 없는 불변 선호는 패치 경로만 제거한다(sTONks: 「权限放弃 ≠ 安全」). (2) 구버전(v1)이 라이브 유동성을 가진 채 신버전(v2)과 공존하면 「수정판 배포 ≠ 구판 정리」 — 잔존 유동성 상한·마이그레이션 완료를 decommission 조건에 넣는다(META-68 · A234). (3) 오라클·견적·가격 읽기의 **모든 실패 분기의 반환값**을 전수 — `0`·`None→기본가`·`last_price` 폴백이 「실패 시 예치 멈춤」 대신 「평가액 0 → 쉐어 무한 발행」으로 이어지는지(Bancor LM: 9,000만 배 비율 = 영-평가 서명). (4) 예치-인출 **양 레그의 평가 소스**를 분리 기록 — 공격자는 두 레그를 서로 다른 수단(실패→0 vs 플래시 부풀리기)으로 때리므로 레그별 게이트가 필요하다(A212 · PT-BLACK-1213-01 연결). (5) vendored 의존성은 **자기-보고 버전을 믿지 않고 소스 해시**로 upstream 커밋 대조(RUSTSEC-2026-0709).

394. ☐ **가격-실패 기본값 경로 게이트(Bancor LM)** — 가격·견적·오라클 읽기의 모든 실패 분기(`unwrap_or*`·`.ok()`·`unwrap_or_default`·`Option→last`·`Err→continue`)를 전수해 각 분기의 **반환값**(0·None·last·Err)과 그 값이 **분모**(쉐어/주식 발행·환율·CR 계산)로 소비되는지 표로 작성 — 분모로 소비되는 0·기본값은 ❌, `Err` 전파·명시 가드만 ✅ — `Microstable: mint 분모 cr_target(파라미터 · 0 → checked 연산 Err) · redeem 분모 deposits/supply(원장 · 공급 0 가드) · 가격 읽기 = keeper 2-of-3 제출 + 범위/TWAP 게이트` — 가격 평가 기반 발행 경로 신설·헬퍼 팬아웃(SynFutures 17+) 도입 시 재평가.
395. ☐ **불변-선호 증명 전제 게이트(sTONks / A153-4)** — 업그레이드 권한 `None`·소유권 포기를 「요구 상태」로 쓰는 모든 게이트(keeper env `MICROSTABLE_EXPECTED_UPGRADE_AUTHORITY=none` 등)에 대해 (1) 동결 바이트 증명(ELF/programdata 해시·slot) 존재 여부 (2) 아티팩트-감사 대응(감사된 바이트 == 배포된 바이트) (3) 레거시 배포 잔존 유동성 0 (4) 불변 상태에서의 유일한 액추에이터 목록(거부목록·마이그레이션·협상·회로차단기)을 기록 — 증명 없는 불변 선호는 ⚠️ LATENT로 등재하고 PT-BLACK-1214-01과 결합 — programdata slot/ELF 해시 실측 도입 또는 운영자가 `none`으로 전환 시 재평가.

## 2026-12-23 — redteam: 상대-제어 전이에 묶인 재시도 예산(A248 — agave #17647 · open 2026-12-22T17:45:56Z · merged 0 · solana-tpu-client-next 4.5.1/4.5.2/5.0.0-alpha.2 전 게시본 보유)

- **Mechanism**: `ConnectionState::Active(Connection)`에는 재접속 수가 없고 `Retry(usize)`에만 존재 · `handle_connection_closed` 폴스루 가지(`_ => Retry(1)`)·`send_transaction` 오류 가지가 **`Retry(1)` 하드코딩** → QUIC 핸드셰이크를 **완료한 뒤** tx 성공 전에 닫는 피어에 대해 `num_reconnects`가 영원히 1 → `num_reconnects > max_reconnect_attempts` **도달 불가**(PR 본문 「never triggered」 · Closes #17368) · 수정 = `Active { connection, num_reconnects }` 동반 + 양 가지 `Retry(num_reconnects.saturating_add(1))` + 성공 전송 후에만 0 리셋 · 단위 테스트 `handle_connection_closed_increments_reconnect_count`. 공격 = **accept-then-close 가젯**(상대가 끊지 않고 *완료* → 예산 무료 리셋 → 무한 재접속 + 무음 정지). A198(출력 발생에 묶인 진행 = 멈춤)의 동형 이극 · B83(quinn 패닉 재접속 폭풍 = 자원 표적·상대가 끊어야 함)과 표적 차이. 출시 경계: 4.5.2가 PR 생성 **10h24m 전** 발행(창 내) = 수정 전 게시본에 신규 버전이 더해짐.
- **Microstable risk**: NOT ACTIVE(구조적) — 폴 기반 `solana-client 2.3.0` · tpu/QUIC 클라이언트 의존 0 · 영속 연결 상태 기계 0 · 양성 대조군 2: `retry_with_backoff` utils.rs:1544-1575 = **호출자 소유 루프 인덱스**(`for attempt in 1..=max_attempts` — 클로저 `Err`만 전진·피어 리셋 불가 · 소진 경로 테스트 st_7_2) · `confirm_signature_with_window` :1865-1872 = **절대 데드라인**(`checked_add(window)` + `TX_CONFIRM_WINDOW_MAX_SECS` 60 상한) · 2차 RPC 「한 번」 = 상한 내 창 연장(:1740-1757) + `assess_tx_confirmation_outcome`이 상한에서 Err 전환(무음 아님). LATENT ☐396.
- **How to apply:** (1) 재시도·재접속·확인 예산의 **카운터 소유자**를 찾는다 — 루프 인덱스/절대 데드라인(✅ 호출자 소유) vs 연결·세션 상태에 동반되는 카운터(⚠ 상대-제어 전이 노출). (2) 상태 기계의 모든 `X → Retry(n)` 전이를 열거해 `n`이 **어디서 오는지** 확인 — 리터럴 `Retry(1)`·`retries = 0`·`counter.clear()`가 **확립-후-종료·부분 응답·keepalive 실패** 가지에 있으면 그 전이는 상대가 공짜로 누를 수 있는 리셋 버튼이다. (3) 「최대 N회」 항복 술어가 **어느 실패 등급에서만 도달 가능한지**를 테스트로 고정한다(연결 실패만 되는지 vs 확립-후 실패도 되는지). (4) 항복이 도달 불가능하면 실패가 **보고되지 않는다** — 무음 정지(☐267 족)로 관측되므로 「활성」 상태는 liveness의 증거가 아니다.

396. ☐ (A248 — agave #17647) **재시도 예산 소유자 게이트** — keeper의 재시도·확인 예산 전수(`retry_with_backoff` 루프 인덱스 utils.rs:1558 · `confirm_signature_with_window` 절대 데드라인 :1870-1872 · 2차 RPC 창 연장 상한 :1740-1757 · `backoff_millis_for_attempt` 시프트 62 상한 :1540)에 대해 (1) 카운터가 호출자 소유인지 상대-제어 전이에서 리셋되는 상태인지 (2) `CROSS_RPC_MAX_ATTEMPTS`·`TX_CONFIRM_WINDOW_MAX_SECS`가 실제로 도달 가능한지(소진 경로 테스트 존재 — st_7_2 ✓ · 확인-창 소진 테스트는 다음 실행 열거) (3) 영속 연결(QUIC/WebSocket/구독·`tpu-client`) 도입 시 `Active → Retry(n)` 전이의 `n` 출처를 표로 작성 — `solana-tpu-client`/`solana-quic-client` 의존 추가 또는 연결-풀·스트림 상태 기계 도입 시 재평가(현재 의존 0 = LATENT).

## 2026-12-24 — blackteam: 오라클 폴백-상시-경로(A249 — TLD Save Vault · Arbitrum · 2026-12-22 06:22:41Z · ERC-4626 쉐어 회계 × Uniswap V3 observation 카디널리티)

- **Mechanism**: 30분 TWAP을 `observe()`로 산출하는 전략 컨트랙트에서 **호출 revert 시 `slot0()` 스팟으로 조용히 대체**하는 catch 가지가 존재 · 풀의 가용 observation 이력(≈1,557초)이 설정 창(1,800초)보다 **짧아 `observe([1800,0])`가 정상 상태에서도 `OLD` revert** → 폴백이 예외가 아니라 **상시 경로** · 공격자는 소스를 조작할 필요 없이 쉐어 발행(저평가 예치)과 인출 평가(부분 회복 후) 양측에 같은 폴백을 사용 · 틱 8 → 107,687 → 37,410 → 8 · 2tx 44분 간격 · $130,361 → $2.56.
- **Solana 번역**: Solana에는 V3 observation 카드가 없지만 **동형 구조는 있다** — 온체인 TWAP(오라클 어카운트의 누적/슬롯 이력)가 「이력 부족·관측 창 미충족·소스 revert」에서 폴백을 스팟·직전가·`max(1)`로 전환하는 모든 경로. 실패의 **의미론**(Err vs 조용한 값)과 실패의 **도달성**(상시 vs 예외)을 나눠 판정한다.
- **Microstable risk**: ✅ NOT ACTIVE(구조적) + **LOW 권고** — `canonical_twap_price` :3543-3547은 `twap_price == 0`이면 `spot_price.max(1)` 폴백(Err 아님)이지만 **도달 불가**: `vault.twap_price = next_twap.max(1)` :3141 저장 하한 · `TWAP_ALPHA_PPM = 250_000` **const** :77(α∈[0.25,1] :3566) · 초기 상태는 `vault.price == 0` :3625과 동시 → `effective_price > 0` :1019가 mint 차단 · TWAP = keeper EWMA(온체인 풀 observation 의존 0 · 최소 이력 전제 없음). 결정적 차이: TLD Save의 폴백은 **호출 시점 소스 실패**에서 열리고 Microstable의 폴백은 **저장값 0**에서만 열리며 저장값은 하한 1. 잔여: 하한 1이 리팩터링으로 제거되면 A249 형태가 즉시 열림 → 폴백을 `Err(OracleTwapUnavailable)`로 전환 권고(현재 도달 불가 → 비용 0). 키퍼 측 가격 실패 기본값 0(12-23 실측 캐리 — `price_feed.rs:134` 결석체 · `state_hmac_key` fail-closed).
- **How to apply:** (1) 오라클/가격 소스마다 **실패 경로를 전수 열거**하고 「실패 시 무엇을 반환하는가」(Err ✅ / 스팟·0·직전가·기본값 ⚠)를 기록한다. (2) 폴백이 존재하면 **상시 도달 가능한가**를 소스 전제(카디널리티·관측 창·이력 길이·최소 슬롯)로 판정 — 사건 직전의 역사적 RPC로 「정상 상태에서도 revert하는가」를 확인하는 것이 TLD Save named의 결정적 증거였다. (3) 쉐어 발행·인출 양측이 **같은 오라클 유효성**에 결속되어 있는지 확인 — 한쪽만 폴백이면 왕복 차익이 열린다(A212 비-역변환과 직교축). (4) 「유출 키 vs 검사 결여」는 **이벤트 로그가 동일**(Saros `RescueToken` 25회) — 권한 검사 코드를 읽기 전에는 named하지 않는다.

398. ☐ **오라클 폴백 도달성 장부(A249)** — 모든 오라클·가격 소스의 실패 경로(observe revert · 이력 부족 · 소스 타임아웃 · 역직렬화 실패)를 열거하고 각 경로의 ① 반환 의미론(Err vs 조용한 값) ② **상시 도달 가능성**(소스 쪽 전제: observation 카디널리티 ≥ 설정 창 · 최소 이력 길이 · 최소 관측 수) ③ 예치/인출 양측 결속 여부를 기록. 폴백이 조용한 값이면 ⚠, 상시 도달 가능하면 ❌. Microstable 실측: 폴백 1곳(:3543-3547) · 저장 하한 1(:3141) · 상시 도달 불가 → ✅(구조적) — 하한 1 제거 리팩터링 시 즉시 ❌.

399. ☐ **특권-구출 인스트럭션 전수 + 관측-동등 판정 규칙(Saros)** — (a) `rescue|sweep|withdraw_*|recover_*|close_*` 인스트럭션 인벤토리를 작성하고 각각 권한(쿼럼)·타임락·`emit!` 유무를 기록(Microstable 실측: `rescue|withdraw_token|sweep` **0** · `close_account` 0 → ✅ 구조적 — 신규 추가 시 2-of-3+타임락+이벤트 필수). (b) 특권 인출 사고에서 **「어드민 키 유출」과 「권한 검사 결여」는 로그가 동일**하므로(Blockaid도 Saros도 구분 못 함) 권한 검사 코드/프로그램 diff를 읽기 전 named 금지 → WATCH[A6/B15 포크].

## 2026-12-24 — redteam: 절단-경계 다중바이트 독(A250 — solana-sdk #1140 · program-log · open 2026-12-23T01:40:53Z · solana-program-log 1.2.1 게시본 보유)

- **Mechanism**: 고정-버퍼 로그 포매터 `Logger<const BUFFER>`(기본 200)가 문자열을 **바이트 수**로 절단(인자 없는 경로 `min(size, self.len())` → `self.as_ptr()`에서 바이트 복사 logger.rs:500-507 · `TruncateEnd/Start(n)`은 `max_length − 3`바이트 복사 또는 `self.len() − length`에서 **시작** :520-541)하고 포화 시 **마지막 바이트를 `'@'`로 덮음**(:60-67·:71-78) → 절단점이 다중바이트 문자 내부에 떨어지면 무효 UTF-8 → 온체인 `sol_log_`의 런타임 구현(agave `syscalls/src/logging.rs:25-28` `translate_string_and_do(…)?`)이 **Err** → `ProgramFailedToComplete`. 절단점은 버퍼 크기·앞선 필드 길이·포맷의 **결정적 함수** → 공격자가 저장·인자 문자열 길이로 고른다. 호스트 싱크는 `from_utf8_lossy`(logger.rs:119-123) = **`cargo test` 맹목**. 작성자 재현(마스터·Mollusk 0.18.1·SBF): 「invalid utf-8 sequence of 1 bytes from index 198」.
- **Microstable risk**: ✅ NOT ACTIVE(구조적 + 버전) — 프로그램 로그 매크로 라인 **1**(lib.rs:2091 상수 문자열 · 비기본 `devnet-admin`) · 계정 `String|Vec<u8>` 필드 **0** · 핀 `solana-program 2.3.0` = `solana_msg::{msg, sol_log}`(`src/log.rs:37`) → `solana-msg 2.2.1` `format!`(절단 0) · `solana-program-log` 양 록 0 · 키퍼 `eprintln!` 1곳은 호스트. LATENT ☐400.
- **How to apply:** (1) 로그 포맷터마다 「문자열을 **무엇의 단위**로 자르는가」(바이트 ⚠ / 문자 경로 ✅)와 「버퍼가 **가득 찰 때 마지막 바이트**를 무엇으로 덮는가」를 읽는다 — `'…'`·`'@'` 마커가 문자의 일부 바이트만 덮으면 같은 결함이다. (2) 싱크의 **거부 극성**을 확인한다 — 온체인 syscall이 `&str`을 요구하면 무효 UTF-8은 「줄어든 로그」가 아니라 「실패한 인스트럭션」이다(완화 장치의 fail-closed-to-abort). (3) **호스트/온체인 싱크 불일치**를 테스트 설계에 반영 — 호스트가 lossy이면 단위 테스트는 결함을 볼 수 없으므로 SBF 타깃(Mollusk/program-test) 경계값 케이스가 필요하다. (4) 절단점이 **입력 길이의 함수**라면 「사용자-제어 문자열을 로그하는 인스트럭션」과 「**저장된** 문자열을 로그하는 제3자의 인스트럭션」을 분리해 후자(저장-가독)를 우선 열거한다. (5) 문자 경로 절단(`is_char_boundary`·`write_truncated`) 도입 여부는 **태그 raw grep**으로 확인 — PR 본문만으로 「수정됨」이라 쓰지 않는다.

400. ☐ **로그 절단-경계 다중바이트 게이트(A250)** — (a) 프로그램이 `solana-program ≥3.x`/`solana-program-log`(`log!`·`Logger`)로 이동하거나 로그 매크로 라인이 상수 문자열 외의 값(계정 필드·인자·URL·메타데이터)을 포함하는 순간 전수 재평가(Microstable 실측: 로그 라인 1 · 상수 · `String` 계정 필드 0 → ✅ 구조적). (b) 로그 문자열이 사용자-제어 가능하면 ① 버퍼 크기 ② 다중바이트 경계 케이스의 **SBF 타깃** 회귀 테스트 ③ 저장-가독 경로(제3자의 인스트럭션이 저장 문자열을 로그하는가) 열거 — 호스트 단위 테스트는 싱크가 lossy이면 증거가 아니다. (c) 의존성 범프 시 `solana-program-log` 게시 버전의 `logger.rs`에서 `is_char_boundary` 존재를 직독(#1140 머지 전 게시본 1.2.1 = 0).

## 2026-12-24 — redteam: ☐267 재개(12-12 종결 철회) — agave **v5.0.0-beta.0** 계정-스캔 RPC 제거 **출시** × keeper `get_program_accounts_with_config` 호출부 2

- **Mechanism**: agave #17068이 5.0 Breaking으로 제거한 계정-스캔 RPC군(`getProgramAccounts` 외 5)가 **v5.0.0-beta.0 태그에서 실제 제거**(`rpc/src/rpc.rs` `getProgramAccounts` **0** vs v4.5.2 **10** · 태그 커밋 `d6d7e8d86` 12-23T03:06:44Z · 게시 03:12:18Z). 12-12 「☐267 종결」의 근거 「keeper 스캔 메서드 전수 0매치」는 **camelCase 전용 grep 오탐**(quirk 14·35) — 실측은 `solana/keeper/src/agent_loop.rs:548`·`rebalance.rs:994` `rpc.get_program_accounts_with_config(…)`(JSON-RPC `getProgramAccounts` · Memcmp+DataSize 필터 · 함수 레벨 `?`) **2호출부** = 11-25/11-27 레드 기록과 일치. 소비자 3경로(AIG tx 제출·토너먼트·리밸런스 커밋)는 `warn!` + skip + `Ok` → 메서드 부재(-32601) 시 **0행 = 「등록 에이전트 0」으로 조용히 정지**.
- **Microstable risk**: ⚠ **LATENT(liveness)** — 트리 결함 아님 · 노출 시계 = **RPC 제공자 노드의 agave 버전**(자체 노드 포함) · 트리거 아티팩트가 「Unreleased」에서 **게시 beta**로 이동 · 롤아웃(2차 매체·미확인): 테스트넷 12-28 · 메인넷 채택 2027-01-25. 대체 경로(`getMultipleAccounts`·인덱서·구독) **0** · 자금 손실 경로 0(11-25 판정 승계) → CRITICAL/HIGH 아님.
- **How to apply:** (1) 「폐기 ≠ 삭제 ≠ 출시」를 구분해 **태그 raw grep**으로 삭제 출시를 확정한다(releases API만으로 판정 금지 — quirk 39). (2) 렌즈 grep은 **camelCase와 snake_case를 함께**(`getProgramAccounts|get_program_accounts`) — 12-12 종결은 이 규칙 위반으로 생긴 오종결이며 종결 문구를 그대로 승계하지 않는다. (3) 「메서드 부재」와 「데이터 없음」을 구분하는 코드가 호출부에 있는지 확인 — `?` 뒤 소비자가 빈 벡터를 정상 취급하면 무음 정지. (4) 메인넷 채택 전 조치 = RPC 제공자 버전 실태 조사 + 예정된 PDA 목록 기반 `getMultipleAccounts` 전환 또는 인덱서 의존 설계 + 0행 스캔 경고(☐355 결합).

## Solana-Specific Defense Checklist Update
### 2026-12-26 blackteam — A251(검증-후 실행-대상 치환)·A244(Juris 진입 금액 비-결속)·A233(Onyx 상속 결함)의 Solana 번역
- **A251 Solana 번역**: 인라인 어셈블리 메모리 평면은 부재(`asm!`/`solana_program::program_asm` 0)지만 **같은 기본 가정**(「검사 통과 = 실행 바이트의 증명」)의 Solana판 3경로 — (a) CPI 직전 **계정 주소 재바인딩**(`AccountInfo`를 `to_account_info()`로 복제한 뒤 원본 계정이 다른 주소로 교체되어도 검증은 복제본에 걸었는지 — 검증 객체와 `invoke` 인자가 **같은 바이트**인지) (b) `UncheckedAccount`로 받은 **프로그램 ID를 CPI 타깃**으로 사용(사용자 제공 program → `require_keys_eq!(program.key(), token::ID)` 같은 타깃 고정 없이는 호출 대상 자체가 사용자 입력) (c) 수동 직렬화 버퍼의 `offset` 산술(`copy_from_slice`는 바운드 패닉이지만 raw 포인터·`set_len`·`from_raw_parts`류는 아님 — 상한·하한 **양방향** 체크 없는 오프셋은 버퍼 길이·capacity 경계를 넘어 북키핑 구조를 덮는다). 레거시 프로그램 ID에 남은 Token `delegate`/`approve` 잔존 = A153 승수의 Solana 등가물(라우터 교체 시 구 프로그램 위임 청소).
- **A244 Solana 번역**: 입장(bridge/라우터/스테이크 입금) 금액은 **지갑 서명 값이 아니라 프로그램이 잔액 델타로 실측**해야 한다 — 「1 lamport in → N out」 단위 테스트가 없으면 메시지·명시 금액이 입금을 대체한다.
- **A233 Solana 번역**: 포크/상속 컴포넌트(토큰 프로그램·오라클 클라이언트·Pyth·Wormhole)는 상류 결함→수정 커밋→**전파 여부**를 장부로 들고 있어야 한다(상류가 수정되어도 내 핀이 옛 버전이면 「부모 수정 미전파」가 아니라 「내 핀 미갱신」 — 같은 결함, 다른 소유자).
402. ☐ **검증-후 치환 감사(A251)** — 외부 호출/서명 검증/소유권 검사 전수에서 「검증된 객체 == 실행에 사용된 객체」가 **단일 결속**(같은 참조·같은 바이트)인지 · 사용자 제어 오프셋·길이·인덱스는 상한·하한 양방향 바운드 · `UncheckedAccount` 프로그램 ID의 CPI 사용 시 타깃 고정 · 레거시 라우터/프로그램 잔존 승인(allowance/`delegate`) 인벤토리 + 만료 정책.
403. ☐ **진입 금액 결속 테스트(A244/A251 하위)** — 모든 입장 경로에 「1 base unit in → N out」 단위 테스트 · 입금 금액 = 잔액 델타 실측 · 명시 금액 ≠ 실측 시 거부(fail-closed) · 브리지 메시지 금액 ↔ 오리진 입금 대조.
404. ☐ **상속 코드 패치 전파 장부(A233 하위)** — fork/상속 컴포넌트별 상류 결함·수정 커밋·내 핀 버전·전파 상태(전파/미전파/상류 미수정) · 상류 수정 0이면 자체 패치 소유자 지정.


## 2026-12-26 — redteam: 원인-폴딩 단절의 교체-세대 연쇄 종료(A252 — agave #17687 · banking_stage · open 2026-12-25T03:09:05Z · v4.5.2·v5.0.0-beta.0 게시본 보유)

- **Mechanism**: `BankingStage`는 종료 토큰 `banking_shutdown_signal`(`CancellationToken`)을 **스테이지당 1회** 생성(v4.5.2 `core/src/banking_stage.rs:379`)해 모든 스케줄러 세대에 클론으로 건넨다. 런타임 사이클(`cycle_threads` :453-468)은 `worker_exit_signal.store(true)` → join → `store(false)` → `spawn_scheduler(args)`. 스케줄러 스레드의 `run()`이 `Err(SchedulerError::DisconnectedRecvChannel(_))`를 돌려주면 **무조건** `info!("Upstream disconnected, shutting down banking"); shutdown_signal.cancel()`(:617-624). 그런데 그 오류 값의 **원인은 둘**이다 — (a) 상류가 죽음(외부) (b) 우리가 보낸 퇴장 신호로 컨슈머 워커들이 먼저 나가 송신자가 소멸함(**자초**). 컨슈머가 `solBnkTxSched`보다 먼저 퇴장하면 (b)가 (a)로 오분류되고, 취소된 토큰을 **새로 spawn된 교체 스케줄러도 보고** 있어 같이 종료 → 「validator keeps running but produces empty blocks until it is restarted」. `:620-623` 주석의 설계 의도(새 spawn 전에 cancel)가 자초 사례에서는 후속 세대를 죽이는 순서를 보장한다. 회귀 테스트 300회 교체 ×20 = 수정 전 19실패/후 0. 수정 = `worker_exit_signal` 설정 시 cancel 생략(면제 술어 — A194 렌즈: 주어가 자기 상태 `AtomicBool`).
- **Microstable risk**: ✅ NOT ACTIVE(구조적) — keeper `tokio::select!` 2곳(main.rs:291·:348 — tick/ctrl_c/sigterm 단일 태스크) · `mpsc|oneshot|broadcast|JoinHandle|spawn|abort|CancellationToken|AtomicBool` 0(비테스트) · 종료 원인 = OS 신호 단일 · 양성 대조군 = `consecutive_failed_cycles` 카운터+셀프힐 백오프(main.rs:313-329). 잔여 각주: `_ = sigterm.recv()`의 `Option<()>` 폴드(None도 「received SIGTERM」) — 실질 도달 불가. LATENT ☐405.
- **How to apply:** (1) 채널·스트림 종결을 뜻하는 오류 변형(`Disconnected*`·`RecvError`·`None`)을 받는 모든 암에서 「이 채널을 닫은 주체가 누구인가」를 묻는다 — **원인이 ≥2이면 하나의 값으로 접지 말고** 분기에 필요한 상태(자기 exit 플래그·세대 번호)를 그 자리에서 읽는다. (2) 종료·취소 토큰은 **인스턴스 세대당 신규 생성**한다 — 공유 토큰의 `cancel()`은 「이 세대 끝」이 아니라 「이 토큰을 보는 모든 세대 끝」이다. (3) 「실패 → 종료」 코드의 주석에 적힌 **전제**(여기선 상류 단절)를 사례 (a)·(b)에 각각 대입해 어느 사례에서 순서가 뒤집히는지 쓴다. (4) 「살아 있으나 출력 0」(빈 블록·빈 사이클)은 프로세스 생존 감시로는 잡히지 않는다 — 출력 카운터를 별도로 둔다. (5) 수정 PR이 **면제 술어**를 더하면 그 주어가 송신자 제공 바이트가 아닌지(A194)와 면제 클래스가 관측되는지를 확인한다.

## 2026-12-26 — redteam: Drop-위임 플러시의 오류 소멸(A253 — solana-sdk #1144 · file-download · open 2026-12-25T07:42:55Z · 게시본 3.1.1~3.1.4 보유 · agave 록 3.1.4)

- **Mechanism**: `download_file_with_headers`(게시본 3.1.4 타르볼 `src/lib.rs`)는 `std::io::copy(reader, &mut BufWriter::with_capacity(8_000_000, &mut file))`(:233-235) 뒤 **flush 없이** `std::fs::rename(temp, dest)`(:252). `io::copy`는 바이트가 버퍼에 들어간 시점에 완료되고 마지막 `write`는 `BufWriter`의 `Drop`에서 일어나는데 Drop의 오류 채널은 없다 → 디스크 포화 등 마지막 쓰기 실패 시 **`Ok(())` + 목적지에 빈/절단 파일**(작성자 재현: 6,000,000B → 5MB 볼륨). 8MB 미만 다운로드는 이 한 번이 유일한 쓰기. 도입 = #481(merged 2026-01-22T09:30:17Z · 3.1.0은 `BufWriter` 0) → 게시본 3.1.1·3.1.2·3.1.3(yanked)·3.1.4. 소비자 = agave `Cargo.lock` v4.5.2·v5.0.0-beta.0·master **3.1.4**(스냅샷·제네시스). 다운스트림은 역직렬화 실패로 라우드(#17691이 패닉→Err 전환 중) — 결함은 **라이브러리 계약**(성공 보고 ↔ 아티팩트 완성 비결속).
- **Microstable risk**: ✅ NOT ACTIVE(구조적 + 양성 대조군) — keeper `BufWriter` 0 · `fs::write(tmp)+fs::rename` 3경로(`rebalance.rs:1180/1188`·`optimizer.rs:812/813`·config.rs:204)는 `write_all` 오류를 `?`로 반환 · `solana-file-download` 양 록 0. 잔여 각주: `sync_all|sync_data` 0 → rename 전 fsync 부재 = 크래시 일관성(다른 축). LATENT ☐406.
- **How to apply:** (1) 「임시 파일 → rename」 패턴마다 **rename 직전 줄**을 읽어 `flush()`(버퍼 래퍼)와 `sync_all()`(내구성)이 있는지 확인 — `io::copy`의 `Ok`는 버퍼 경계까지만 증명한다. (2) `BufWriter`/`LineWriter`/`Sink`류가 **scope 끝에서 drop**되는 모든 지점을 열거하고 drop 전 명시적 flush를 요구한다(레이크 점검표준 항목). (3) 성공 반환 전 **기대 바이트 수 ↔ 실측 파일 길이** 대조를 넣는다 — 소비자(역직렬화)가 라우드라고 해서 생산자의 `Ok`가 정당해지지 않는다. (4) 게시 경계는 **타르볼 직독**(3.1.0 대 3.1.4)과 agave `Cargo.lock`으로 잡는다 — PR 본문의 「#481에서 버퍼 추가」는 도입 커밋일 뿐.

## Solana-Specific Defense Checklist Update
### 2026-12-26 redteam — A252(원인-폴딩 단절의 세대 연쇄 종료)·A253(Drop-위임 플러시 오류 소멸)의 Solana 번역
- **A252 Solana 번역**: 검증기·리더 스케줄러·뱅킹 스테이지 같은 「스레드/채널 기반 런타임 교체」 구조에서 채널 종결 오류(`DisconnectedRecvChannel`·`DisconnectedSendChannel`)는 **원인이 아니라 증상**이다 — 소비자가 그것을 「상류 단절」로 번역하는 순간 자발적 종료가 외부 장애로 위장되고, 공유 취소 토큰이 **교체 세대까지** 끊는다. 온체인 프로그램(단일 인스트럭션)에는 이 평면이 없고, 키퍼·클라이언트·밸리데이터 운영 평면의 렌즈다.
- **A253 Solana 번역**: `solana-file-download`(스냅샷·제네시스), `solana-ledger-tool`, 설치 프로그램 등 **대용량 다운로드 → rename** 경로와 키퍼의 상태 파일 저장(`OptimizerCheckpoint` 등)이 같은 패턴族 — 버퍼 래퍼의 Drop은 오류를 삼키고 rename은 무조건 커밋한다.
405. ☐ **원인-분류 종료 설계 게이트(A252)** — 키퍼에 워커 태스크·채널·재시작 사이클을 도입하는 순간 (a) 채널 종결 원인을 「상류 단절 vs 자발적 퇴장」으로 분기(단일 오류 값에 ≥2 원인 금지) (b) 종료 토큰은 세대별 신규 생성(공유 토큰 재사용 금지) (c) `recv()`·`recv_err()`의 `Option/Result` 폴드 명시 분기(현재 `_ = sigterm.recv()` 1곳 — 실질 도달 불가) (d) 「살아 있으나 출력 0」 탐지(빈 사이클 카운터) · agave #17687 머지 시 v4.5.x 백포트 여부 + 태그 raw grep.
406. ☐ **쓰기-완료 결속 게이트(A253)** — 키퍼가 `BufWriter`·`io::copy`·대용량 다운로드 경로를 도입하는 순간 `flush()`(+ `sync_all`) **후** `rename` · 실패 시 temp 정리 · `Ok` 반환 전 기대 길이 ↔ 실측 대조 · 현행 `fs::write(tmp)+rename` 3경로의 `sync_all` 부재는 크래시-일관성 각주로 유지 · #1144 머지 시 crates.io `solana-file-download` 신버전 타르볼 `.flush()` grep(게시 경계 확정).

## Solana-Specific Defense Checklist Update

### 2026-12-27 — A254(바운드-무검증 쓰기 오프셋 → 권한 필드 덮어쓰기) · A255(중첩-프레임 공유 지급) — Solana 번역 + 게이트 ☐408/☐409

- **A254 Solana 번역**: EVM의 「인라인 asm `mstore` + 호출자 오프셋」에 해당하는 Solana 프리미티브 = (a) `#[account(zero_copy)]`/`bytemuck::from_bytes` + 수동 오프셋 산술 (b) `AccountInfo.data_mut()[offset..].copy_from_slice` (c) `unsafe` 포인터 캐스팅. EVM의 `TransientState.payer`에 해당하는 「프레임 내 권한 필드」는 Solana에서 **`Signer`(런타임 검증)** — 프로그램이 메모리로 덮어쓸 수 없다. Microstable 실측: (a)(b)(c) **전부 0** · `copy_from_slice` 3곳은 고정-타깃·고정-길이(:3028 Anchor 판별자 `data[..8]` · :3357 `[u8;8]←digest[..8]` · :3471 `weights_bytes[start..start+8]`, `start = i*8` from `[u64;4].enumerate()` → 최대 24+8=32=배열 크기, **호출자-공급 오프셋 0**). 판정 ✅ NOT ACTIVE(구조적). **LATENT 활성화 조건**: 계정 데이터에 호출자-공급 오프셋 `copy_from_slice`/`zero_copy`/`unsafe` 포인터가 도입되는 순간 — 인접 필드가 `authority`·`keeper_*`·`weights`·`cr_target`인지 즉시 점검.
- **A255 Solana 번역**: 「잔액-델타 지급 검증 × 중첩 재진입」이 성립하려면 (a) 잔액 스냅샷 기반 검증 존재 (b) 토큰 전송 중 콜백(재진입 입구) 존재 — 둘 다 필요. Microstable: `balance_before`·`snapshot`·`.amount`·`accessor::amount` **0** (지급 = SPL `transfer_checked` 2곳 — 같은 `amount` 변수가 크레딧과 전송 양쪽에 사용[12-26 A244 실측] · `mint_to` 1 · `burn` 1 · raw `invoke` 0) · Token-2022 `transfer_hook`/`spl_token_2022` **0** (SPL Token = 콜백 없음) → ✅ NOT ACTIVE(구조적). **LATENT 활성화 조건**: Token-2022 전송 훅 도입(☐358(d) 확장) **또는** 지급 검증을 잔액 델타로 리팩터링하는 순간 — 중첩 프레임(훅→CPI→같은 인스트럭션)이 스냅샷을 공유하게 된다.
- **관측 정정(11-30 PART B 서술)**: `assert_invariants`(lib.rs:3505-3526)는 「장부↔vault 대조」가 아니라 **파라미터 불변식 검사**(`validate_weight_sum` · `cr_target > 0` · `max_mint/max_redeem_per_slot_ppm ≤ SCALE` · `weights[i] ≤ weight_cap`) — vault SPL 잔액 판독 0. 「A6 경로에서 `assert_invariants`는 장부↔vault만 대조하므로 통과」는 「A6 경로가 파라미터 불변식을 건드리지 않아 통과」로 읽어야 한다(A6 판정·좌표 불변 — :2320 핀 vs :2395 베어 재실측).

408. ☐ **쓰기-오프셋 출처 게이트(A254)** — 프로그램·키퍼에 `copy_from_slice`·`zero_copy`·`unsafe` 포인터 산술·`from_raw_parts`를 도입하는 순간 (a) 각 쓰기 사이트의 **오프셋 출처**를 「컴파일-타임 상수 / 루프-인덱스 유도[상한=컨테이너 크기] / 호출자-공급」 3분류로 기록 (b) 호출자-공급이면 **바운드 검사를 쓰기 직전**(같은 문장)에 배치하고 상한·하한 **양쪽** 검사(하한 전용 = A251 · 무검증 = A254) (c) 쓰기 타깃의 **인접 필드**가 `authority`·`keeper_*`·`weights`·`cr_target`이면 ❌로 승격 · 현행 3사이트(:3028·:3357·:3471) 전부 고정-타깃·고정-길이 = ✅ · keeper `unsafe` 4곳(config.rs:927·optimizer.rs:837·rebalance.rs:1268·utils.rs:637)는 `libc::geteuid()` 읽기 전용(비메모리).

409. ☐ **지급-검증 중첩-프레임 게이트(A255)** — (a) 지급 검증을 「잔액 델타」(`balance_after − balance_before ≥ price`)로 구현하는 순간 **중첩 프레임 수를 세는 재진입 가드**(비재진입 플래그·CPI 깊이 검사·지급-논스)를 같은 PR에서 도입 — 스냅샷은 프레임마다 옳게 찍혀도 **1회 실지급이 N프레임에 각각 귀속**된다(SlowMist Boss Token: 49프레임 · 스냅샷 2,491.46 ZCHF 공유 · 순지급 1,694.30 ZCHF) (b) 지급 토큰 화이트리스트에 **콜백 토큰**(ERC-777 · 비표준 `transferFrom` 훅 · Token-2022 `transfer_hook`)이 들어오는 순간 ❌ — 「ERC-20 = 콜백 없음」은 전제가 아니라 가정 (c) 현행 Microstable = 잔액-델타 검증 0 · `transfer_checked` 2 · 훅 0 = ✅(구조적) · 훅 도입 시 ☐358(d)와 합산.

## 2026-12-27 — redteam: 치환-수용 디코드(A256 — Anchor #5468 · `ts/packages/borsh/src/index.ts` `str()` · open 2026-12-26T08:22:22Z · v0.31.1·0.32.3·1.2.2·master 전 태그 보유) · 시뮬레이션-실행 싱크 결합(A257 — agave #17693 · `runtime/src/bank.rs` · open 2026-12-25T19:24:51Z · v4.5.2·v5.0.0-beta.0·master 전 채널 보유 · 이슈 #17692 메인넷 4.5.1 재현)

- **Mechanism (A256)**: `@anchor-lang/borsh` `str()` = `WrappedLayout(vecU8(), (data) => data.toString("utf-8"), (s) => Buffer.from(s, "utf-8"))` — Node `Buffer.toString("utf8")`는 무효 시퀀스를 **U+FFFD(�)로 치환해 문자열을 반환**(`[0xff]`·`[0xc3]`·`[0xed,0xa0,0x80]` 전부 통과). Rust `borsh` `String` 디코드는 같은 입력을 거부(`InvalidUtf8String`) → **TS 클라이언트가 수용하는 집합 ⊋ Rust 프로그램의 집합**(작성자: 「the client and the program could disagree on whether the data was valid」). 치환은 **비단사**(서로 다른 무효 시퀀스 → 같은 `�` 문자열 = 클라이언트 측 동등성·중복제거·허용목록이 원문을 구별 불가)이고 **비멱등**(decode→encode = `EF BF BD` ≠ 원문 → 재인코딩해 돌려보내는 값이 읽은 값과 다름). 수정 = `new TextDecoder("utf-8", { fatal: true })` → `Invalid UTF-8` throw(#5468 · 회귀 테스트 `coder-malformed-lengths.spec.ts` 3입력 · 수정-전 실패 확인). 태그 raw: `toString("utf-8")` v0.31.1·v0.32.3·v1.2.2·master 각 1 · `fatal: true` 0.
- **Microstable risk (A256)**: ✅ NOT ACTIVE(구조적) — lib.rs `String` 필드 **0** · `#[event]`/`emit!`/`emit_cpi!` **0** · `msg!` 1곳 상수(:2091) · 키퍼 `from_utf8_lossy|from_utf8_unchecked|to_str(|String::from_utf8` **0**(serde_json·borsh 엄격) · TS `@coral-xyz/borsh 0.31.1` 핀(양 yarn.lock)은 취약 `str()`을 **보유**하지만 String 디코드 경로가 없음 · `addEventListener|parseLog` 0. **LATENT**: 계정·인자·이벤트에 `String` 필드가 들어오는 순간 TS 테스트/도구와 Rust 프로그램·키퍼의 유효성 판정이 갈라진다.
- **How to apply (A256):** (1) 디코더 감사는 「거부하느냐」가 아니라 **「무엇을 돌려주느냐」** — `from_utf8_lossy`·`toString("utf-8")`·`TextDecoder`(non-fatal)·`String::from_utf8_lossy`는 **수용-변환 경로**로 분류하고, 그 출력이 키(비교·중복제거·허용목록·서명 대상)로 쓰이는지 추적한다. (2) 두 구현(TS/Rust)이 같은 바이트를 읽는 모든 경로에 **교차-구현 디코드 테스트**(무효 UTF-8·경계 시퀀스·서로게이트)를 둔다 — 한쪽만 거부하면 분기. (3) Node의 `Buffer.toString("utf8")`는 문서화된 치환 동작 — 「문자열이 나왔으니 유효」는 거짓 전제.
- **Mechanism (A257)**: `Bank::simulate_transaction_unchecked`(`enable_log_recording: true`) → **실행과 동일한** `load_and_execute_transactions` → `collect_logs` → 뱅크 `TransactionLogCollector` → `rpc_subscriptions::get_transaction_logs` → `logsSubscribe`. 수집기에 **기원(시뮬레이션/실행) 기록 0**. `simulateTransaction`의 `sigVerify=false` **기본** → 서명 검증 없이 헤더의 서명자 플래그를 신뢰 → 임의 선언 서명자(System Program 포함)+랜덤 서명 tx가 `err: null`로 통지. CHANGELOG: 「`logsSubscribe` no longer notifies subscribers of logs produced by `simulateTransaction` and by `sendTransaction` preflight」. 메인넷 `api.mainnet-beta.solana.com`(4.5.1) 12-25 재현 — 3커밋먼트 전부 수신(`finalized` 포함) · 수수료 0 · 체인 기록 0. **서명-상태 검사 우회**: 「a valid signature can be placed on an unrelated message」 — 다른 실제 tx의 유효 서명을 얹으면 `getSignatureStatuses`가 finalized를 반환 → 완화 = `getTransaction` 응답의 로그만 사용. 수정 = `LogCollection{Enabled,Disabled}` 파라미터 · 시뮬레이션 경로 `Disabled` · 회귀 테스트 `test_simulation_logs_are_not_collected`. 태그 raw(`runtime/src/bank.rs`): `LogCollection` v4.5.2·v5.0.0-beta.0·master 0 · `simulate_transaction_unchecked → load_and_execute_transactions` 전부 True.
- **Microstable risk (A257)**: ✅ NOT ACTIVE(구조적) — 키퍼 `logs_subscribe|logsSubscribe|LogsFilter|program_subscribe|account_subscribe|pubsub|wss|websocket` **0**(`subscribe` 1히트 = `tracing_subscriber` 로깅 utils.rs:30) · `simulate` 0 · 확인은 `confirm_signature_with_window` 4호출부(utils.rs:1698/1718/1753/1790 · 정의 :1865) = **자기가 구성·제출한 서명**의 상태 폴링 → 차용-서명 주입 불가 · agave 록 도달 = `agave-feature-set`만(노드 바이너리 비내장 · 노출 시계 = RPC 제공자 노드 버전[☐267 좌표]). **LATENT**: 지연시간 개선을 위해 `logsSubscribe`/`programSubscribe`를 **공유 RPC**에 도입하는 순간.
- **How to apply (A257):** (1) `logsSubscribe`·`onLogs` 알림은 **「누군가 그 노드에 그 트랜잭션을 시뮬레이션했다」**로 등급 내리기 — 실행 증명이 아니다. (2) 로그 기반 크레딧·알림은 (a) `getTransaction(sig)` 응답의 로그만 사용하거나 (b) 자기 노드(≥ 수정 버전)에서만 구독 — `getSignatureStatuses`만으로는 **차용 서명**을 못 걸러낸다. (3) 수정(`LogCollection`)은 **파라미터 선택** — 새 실행 경로가 `Disabled`를 기억해야 한다(A194 렌즈). (4) `sigVerify=false` 기본은 미수리 제2축 — 서명자 플래그가 서명 검증을 대체하는 시뮬레이션은 「서명자 선언 = 서명」으로 읽힌다.
- **A219 족 각주(#1719 token-2022 · #1145 solana-sdk)**: (a) token-2022 JS/JS-legacy `getExtraAccountMetas`가 명령별 discriminator로 구분된 리스트 중 **Execute를 찾지 않고 첫 리스트를 읽음** → 「the clients add the wrong accounts to the transfer」(온체인 헬퍼는 Execute 조회 = 클라이언트/온체인 분기) · 수정 = 판별자 순회 · **Execute 부재 시 `return firstOffset` = 수정-전 동작 보존**(레거시 호환 · A194 렌즈 각주) · 양 클라이언트 테스트 fail-on-main. (b) `StakeHistory::get` = `latest_epoch − epoch` 인덱스로 찾은 항목의 `epoch` **미대조** → 공백 이력에서 다른 에폭 항목 반환 · `stake#81`까지 이진 탐색 = **회귀** · 작성자 「Clusters do not skip epochs」 → 클러스터 도달 0 · 수정 = `item.epoch == epoch` 대조 + `#[cold] search`. Microstable: 훅 평면 0 · `stake_history|StakeHistory|stake::` 0 · 록 `solana-stake-interface 1.2.1`(간접 · 호출 0) · `stake-history` 크레이트 0 · TS `@solana/spl-token` import = `tests/devnet-e2e.ts:11`(테스트 헬퍼).
- **Sources**: Anchor #5468 body+files(`ts/packages/borsh/src/index.ts` · `coder-malformed-lengths.spec.ts`) · raw `coral-xyz/anchor/{v0.31.1,v0.32.3,v1.2.2,v2.0.0-rc.4,master}/ts/packages/borsh/src/index.ts` · agave #17693 body+files(`runtime/src/bank.rs`·tests.rs·CHANGELOG.md) · issue #17692 body · raw `anza-xyz/agave/{v4.5.2,v5.0.0-beta.0,master}/runtime/src/bank.rs` · token-2022 #1719 body+files · solana-sdk #1145 body+files · raw `anza-xyz/solana-sdk/master/stake-history/src/lib.rs` · microstable 로컬 grep(lib.rs · keeper/src 32파일 · TS 5파일 · yarn.lock ×2 · 양 록 tomllib) · 4파일 중복 grep(`sigVerify`·`치환-수용|Substituting|비단사`·`logsSubscribe`·`from_utf8_lossy|lossy` 0/0/6·5·2·4/3·3·2·1).

## Solana-Specific Defense Checklist Update

### 2026-12-27 — A256(치환-수용 디코드) · A257(시뮬레이션-실행 싱크 결합) — Solana 번역 + 게이트 ☐410/☐411

- **A256 Solana 번역**: EVM/TS 공통의 「lossy 디코드 = 무음 치환」이 Solana에서 도달하는 3경로 = (a) Anchor TS 클라이언트(`@coral-xyz/anchor` → `@anchor-lang/borsh` `str()`)가 **계정·인자·이벤트의 `String`** 을 디코드 (b) 온체인 `solana-program` 로그/리턴 데이터를 **클라이언트가 `from_utf8_lossy`/`toString`로 읽는** 도구(키퍼·인덱서·익스플로러) (c) 크로스-프로그램 PDA를 비-소유 프로그램이 lenient 하게 쓰는 경우. Rust 쪽(`borsh`·`serde_json`)은 엄격 → **분기는 항상 TS/도구 쪽이 관대**. Microstable 실측: (a) `String` 필드 0·이벤트 0(디코드 경로 부재 — 핀 0.31.1은 취약 라인 보유) (b) 키퍼 lossy 함수 0 (c) 해당 경로 0 → ✅ NOT ACTIVE(구조적). **LATENT 활성화 조건**: `String` 계정 필드·`emit!` 이벤트의 `String`·`String` 인자가 도입되는 순간 TS 테스트(`tests/microstable.ts`·`devnet-e2e.ts`)와 Rust 키퍼의 유효성이 갈라진다.
- **A257 Solana 번역**: Solana의 「시뮬레이션 = 읽기 전용 미리보기」라는 통념이 깨지는 지점 = **시뮬레이션이 실행과 같은 `Bank` 경로를 쓰고 같은 수집기에 쓴다** · `sigVerify=false` 기본으로 **서명 없이 서명자를 선언** 가능 · `logsSubscribe`는 `processed`~`finalized` 전 커밋먼트에서 통지. 공격자의 비용 = RPC 호출 1회(수수료 0). 소비자 방어 = `getTransaction` 로그 직독(서명-상태만으로는 **차용 서명** 우회) · 자기 노드. Microstable 실측: 키퍼 구독 0·시뮬레이트 0·서명-상태 폴링(자기 서명) → ✅ NOT ACTIVE(구조적). **LATENT 활성화 조건**: 공유 RPC에 `logsSubscribe`/`programSubscribe` 도입(지연시간 최적화의 자연스러운 다음 단계).
- **A219 족(#1719·#1145) 번역 각주**: 「조회 키(판별자·에폭)가 주어져도 **저장된 키와 대조하지 않고** 계산/첫 슬롯을 채택」하는 축의 Solana 인스턴스 2 — token-2022 JS 클라이언트(Execute 리스트) · solana-sdk `StakeHistory::get`(에폭). 수정의 공통형 = **반환 항목의 키를 대조**(`discriminator.equals(EXECUTE)` · `item.epoch == epoch`) — Microstable 대입 불요(표면 0).

410. ☐ **디코드-정체성 게이트(A256)** — 계정·인자·이벤트에 `String`(또는 임의 바이트→문자열) 필드를 도입하는 순간 (a) **교차-구현 디코드 테스트**(TS `BorshCoder` vs Rust `borsh` · 입력 = `[0xff]`·`[0xc3]`·서로게이트·경계 멀티바이트)로 **양쪽 모두 거부**를 확인 — 한쪽만 거부하면 ❌ (b) TS 쪽 `@coral-xyz/borsh` 버전의 `str()`이 `fatal: true`인지 raw grep(#5468 미머지 = 전 버전 취약) · 미머지면 앱-측에서 `U+FFFD` 포함 문자열을 **거부**(치환 문자열은 원문이 아니다) (c) 디코드된 문자열이 **키**(비교·중복제거·허용목록·서명 대상)로 쓰이는지 전수 — 비단사 치환은 두 원문을 같은 키로 접는다 (d) 키퍼/도구에 `from_utf8_lossy`·`to_str`·non-fatal `TextDecoder` 도입 시 ❌(현행 0).
411. ☐ **로그-구독 기원 검증 게이트(A257)** — 키퍼·도구에 `logsSubscribe`·`programSubscribe`·`onLogs`를 도입하는 순간 (a) 알림 서명을 `getTransaction`으로 **직접 조회해 그 응답의 로그만** 사용 — `getSignatureStatuses` 단독은 **차용 서명**(다른 실제 tx의 유효 서명을 시뮬레이션 메시지에 얹음)으로 우회됨 (b) 구독 노드 버전 확인(agave v4.5.2·v5.0.0-beta.0·master = `LogCollection` 0 = 결함 보유 · #17693 백포트/게시 시까지) — 공유 RPC면 제공자 노드 실태 포함 (c) `sigVerify=false` 기본(미수리) 하에서 「서명자 선언」은 서명 검증이 아님 — 시뮬레이션 결과를 **어떤 결정의 입력으로도** 쓰지 않음(현행 `simulate` 0) (d) preflight 로그 이중 통지(preflight + 실행) 중복계수 방지 — 동일 서명의 로그 알림 2회를 1회로 접기(서명+슬롯 키).
