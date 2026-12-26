## 2026-11-01 (KST 12:42 — 스케줄 03:00 지연 실행)

**Evolution delta**: **0 new named vectors, 5 reinforcements** — D26 관측-벤더 스크립트 평면(Polymarket Intl·DebugBear) / D26 registrar 3차 실증(Flap) / B15 문서-사이트 상류 공급망(Predict.fun) / B15 민트-권한 상류 액세스 키(Diamante) / A153 미래-배포 주소 선승인(Avalanche Safe 멀시그). + **timeline 7건 회수**(Binance 10-29 · Polymarket Intl 10-29 · Safe 멀시그 10-26 · Predict.fun 10-27 · Diamante 10-27 · Flap 10-31 · VergeX 10-31 — 이중 10-26/27 3건은 grep 0매치 미흡수 실증 후 회수, 10-24 큐 사례와 동일 백필/부분-fetch 인프라 한계 가능성·원인 단정 없음) + russh **GHSA-vp5q-ff62-jwqv**(CVE-2026-116794, confirm-constraint bypass 0.50.0-beta.12~0.64.1) 신규 발행 **NOT ACTIVE**(트리 밖) + ToB 10-21 patching-bugs·regression-hunt AI 패칭 플러그인(B29/META-70 방어측, 회귀 FP 25% 감소 보고). anchor-spl affects 어드바이저리 0건.

### PART B — 전수 대입 (live code, day 85 — 11-01 03:42 UTC)

| 벡터/렌즈 | 판정 | 근거 (live code) |
|---|---|---|
| **A6 (mstb_mint bare mut)** | ❌ **CRITICAL 85일차** | lib.rs:2395-2396 bare `#[account(mut)]` vs :2320-2321 `mint::authority = protocol_state` 핀 — 금일 라인 재열람(출력 보존). HEAD 23c0163 동결 |
| A10 / HERMES-H1 / B83 / B45 | ❌ HIGH×2 + PARTIAL carry | hermes.rs:60-68 `HermesPostedUpdate` 7필드(`posted_price_account` 부재) 재실증 · Cargo.lock quinn-proto 0.11.13 · rustls 0.21.12+0.23.36 이중 스택 · zstd-safe 7.2.4 · anchor-lang 0.31.1 전부 재실증 |
| **신규 렌즈 ① 관측-벤더 스크립트(D26)** | ✅ NOT ACTIVE | index.html 외부 로드 0건 — `./vendor/solana-web3-1.95.3.iife.min.js`+`./app.js` 전부 로컬 벤더링(grep `src=http`/`href="http`/`fetch(`/XHR/XSS sink 0매치) |
| **신규 렌즈 ② 문서-사이트 상류(B15/Predict.fun)** | ✅ NOT ACTIVE(코드 평면) | keeper/src ssh·russh 0매치 — 에이전트 서명 평면 부재. 문서/호스팅·레지스트라 통제는 오프체인(D26 ☐지시문 캐리: 레지스트라 MFA·정적 호스팅) |
| **신규 렌즈 ③ 미래-배포 주소 선승인(A153/Safe)** | ✅ NOT ACTIVE | lib.rs `approve`/`delegate` 0매치 — 프로그램 내 승인 부여 경로 부재(B45 사용자-ATA 위임 PARTIAL 캐리) |
| **신규 렌즈 ④ russh confirm-bypass** | ✅ NOT ACTIVE | Cargo.lock russh 0매치 — GHSA-vp5q-ff62-jwqv 영향 범위 밖 |
| 시간-경계 회계(A2/A10 TranchePool) | ✅ NOT ACTIVE | lib.rs+keeper/src `day_rollover`/`hourly`/`daily`/`cumulative` 0매치(테스트 epoch 카운터만 — 정산 경로 아님) — red 10-31 실측과 정합 |

코드 동결 실증: `find -newermt 2026-03-01` → 소스 0건(optimizer_checkpoint.json 상태 파일만 갱신). **신규 CRITICAL/HIGH/MEDIUM 0** → 즉시 알림 미발동(A6는 85일차 스탠딩·매일 보고 중). **블루팀 지시 불변(유효 85일)**: ① A6 1라인 핀(`mstb_mint`에 address=·authority 결속) ② keeper `HermesPostedUpdate`에 `posted_price_account` 필드 추가 ③ `cargo update -p rustls -p quinn-proto`.

## 2026-10-28 (KST 03:00)

**Evolution delta**: **0 new named vectors, 0 reinforcements — 전 레인 무풍**. rekt 1면 전건 기흡수(grep 실증 12/12: Bitget·Liquid·Tectonic·Nomic·Nostra·Near Intents·Duelbits·Balancer·SingularityNET·CryptoBilis·factory-sealed 등), SlowMist 창내(10-27~28) 신규 0(최신 10-26 Bloom = B122 기흡수), GitHub Advisory anchor-lang 최신 2건(2026-05 발표 GHSA-429q/c6rc) 기존 존재 실증·solana-program/spl-token/solana-sdk/anchor-spl 창내 0, Neodyme 최신 SwitchBot 10-26(하드웨어, Solana 무관), ToB 어제 10-27 백포트 포스트 흡수 승계, Immunefi JS-blank 관측불가 승계(미관측≠조용). Xchange 재관측 → **기각 유지**(동일 단일 Facebook 소스·2차 소스 미확증, 원칙 #61).

### PART B — 전수 대입 (live code, day 81 — 10-27 18:00 UTC)

| 벡터/렌즈 | 판정 | 근거 (live code) |
|---|---|---|
| **A6 (mstb_mint bare mut)** | ❌ **CRITICAL 81일차** | lib.rs:2395-2396 bare `#[account(mut)]` vs :2320-2321 `mint::authority = protocol_state` 핀 — 라인 재열람. md5 74cf265e…(4669L) 불변·HEAD 23c0163·dirty 40 동결 |
| A10 / HERMES-H1 / B83 / B45 | ❌ HIGH×2 + PARTIAL carry | A10 burn CPI 전달 mint(lib.rs md5 불변 → 어제 열람 승계) · hermes.rs:60-68 `HermesPostedUpdate` 7필드 `posted_price_account` 부재 금일 grep 0 재실증 · Cargo.lock quinn-proto 0.11.13 + rustls 0.21.12/0.23.x 이중 스택 재실증 · attestation 부재 |
| 브레이커 초기화 | ✅ 불변 | lib.rs:242-251 — 4-브레이커 상태 전체 초기화 블록 재열람 |
| D-대시보드 | ✅ 방어됨 | index.html git-clean·mtime 동결, 어제 XSS sink grep 0매치 승계 |

코드 동결 실증: `find -newermt 2026-10-27 03:00` → keeper 전 파일·Cargo.lock·index.html·lib.rs **0건** (어제 스캔 이후 변경 없음). **신규 CRITICAL/HIGH/MEDIUM 0** → 즉시 알림 미발동. 블루팀 지시 불변(유효 81일): ① A6 1라인 핀(`mstb_mint` address=·authority 결속) ② keeper `HermesPostedUpdate`에 `posted_price_account` 필드 추가 ③ `cargo update -p rustls -p quinn-proto`.


## 2026-10-27 (KST 21:00 — 스케줄 03:00 지연 실행)

**Evolution delta**: **0 new named vectors, 4 reinforcements (B122 — Bloom 의존성 RCE 진입 / C23 — X100 플래시론 의석 탈취 / B15 — Wasabi 108초 권한-드레인 하한 / META-73·64 후보 — Abracadabra 윈드다운, 퍼플 큐)** + timeline 4건(Bloom 10-26, X100 10-24, Wasabi 04-30 백필, Abracadabra) + **솔라나 체크리스트 207 신설**(자동화 서명자 서드파티 모듈 평면) + GHSA-q54r(gitoxide)·GHSA-9pvw·russh 전부 NOT ACTIVE 기록 + ToB 10-27 백포트 포스트(A153×A156 desync 방어-측 실증). Xchange 기각(단일 저품질 소스·구형 기사 문장 혼합).

### PART B — 전수 대입 (live code, day 80 — 10-27 12:00 UTC)

| 벡터/렌즈 | 판정 | 근거 (live code) |
|---|---|---|
| **A6 (mstb_mint bare mut)** | ❌ **CRITICAL 80일차** | lib.rs:2395-2396 bare `#[account(mut)]` vs :2320-2321 `mint::authority = protocol_state` 핀 — 라인 재열람. md5 74cf265e…·mtime 2026-02-28(161,059B)·HEAD 23c0163·dirty 40 동결 불변 |
| A10 / HERMES-H1 / B83 / B45 / ☐182 | ❌ HIGH×3 + PARTIAL carry | hermes.rs:60-68 `HermesPostedUpdate` 7필드(posted_price_account 부재)·quinn-proto 0.11.13·rustls 0.21.12+0.23.36 이중 스택(패치 대상 0.23.36→≥0.23.45)·attestation 부재 — 전부 라이브 재확인 |
| 브레이커 초기화 | ✅ 불변 | lib.rs:242-251 — 4-브레이커 상태 전체 초기화 블록 재열람 |
| Bloom 렌즈(키퍼 서드파티 RCE) | ✅ NOT ACTIVE(구조) | keeper libloading/dlopen/plugin 0매치·Cargo.lock libloading 0 — 런타임 모듈 클래스 구조적 부재. 잔여 = 컴파일 의존성 공급망(☐204 결합) → 체크리스트 207 신설 |
| X100 렌즈(플래시론 권한 탈취) | ✅ NOT ACTIVE | 권한 = 키페어 기반(토큰 투표·쿼럼 부재), rotate_keeper_set L1895 쿼럼+타임락 존재 — 「마진 1 토큰 = 다수당」 경제 구조적 불가 |
| Wasabi 렌즈(권한 부여→드레인 108초) | ⚠️ 배포 평면 캐리 | 온체인 upgrade 참조는 L2007 devnet force-reinit 주석뿐 — 업그레이드 오소리티 검증은 배포 게이트(블루팀 ⑤) 소관, 코드 밖 |
| D-대시보드 | ✅ 방어됨 | index.html innerHTML/document.write/eval/fetch 금일 재그프 0매치(mtime 2026-02-27 동결) |

코드 동결 재확인: lib.rs/keeper/index.html mtime 불변. **신규 CRITICAL/HIGH/MEDIUM 0** → 즉시 알림 미발동. 블루팀 지시 불변(유효 80일): ① A6 1라인 핀(`mstb_mint` address=·authority 결속) ② keeper `HermesPostedUpdate`에 `posted_price_account` 필드 추가 ③ `cargo update -p rustls -p quinn-proto`.


## 2026-09-25 (KST 03:00)

**Evolution delta**: **0 new named vectors, 2 reinforcements (A2 — Likwid stale-quote reuse 백필 + B15 — Duelbits 멀티체인 핫월렛)** + timeline 4건(Duelbits/Meter Passport/Jack Kong/Likwid) + Nostra rekt 보강 + WATCH +1(Meter Passport RCA). OSV/GitHub Advisory 신규 0건, 퍼플 신규 큐 없음(09-23 큐는 09-24 전량 흡수).

### PART B — 전수 대입 (live code, 09-25 00:35 UTC)

| 벡터 | 판정 | 근거 (live code) |
|---|---|---|
| A2-Likwid (스테일 quote 상태 재사용) | ✅ NOT ACTIVE | 가격 원천(Pyth/키퍼 레인)과 사용자 오퍼레이션이 분리 — mint/redeem은 가격 원천을 변이시키지 않으므로 오퍼레이션 반복이 quote를 스테일하게 만드는 경로 부재; 가격은 인스트럭션 내 신선 소비(publish_time ≤60s PTV2-002 lib.rs:3170, PRICE_MIN/MAX $0.50-$1.50 절대경계 lib.rs:123-124/693, canonical_twap_price lib.rs:996/3134); 담보 4종 전부 주요 스테이블코인 |
| A32-Meter (브리지 무담보 발행) | ✅ NOT ACTIVE | 프로그램 내 forwarding/passthrough/relayer/bridge 0매치 — 브리지 레인 구조적 부재 |
| B15-Duelbits (운영 키 평면) | ✅ NOT ACTIVE | keeper 하드코딩 시크릿/프라이빗키 0매치; config.rs 키페어 경로 정책·HMAC 설정 서명 검증·RPC 화이트리스트 기확립 승계 |
| **A6 (mstb_mint bare mut)** | ❌ **CRITICAL 51일차** | lib.rs:2395-2396 Redeem `mstb_mint` bare `#[account(mut)]` 라이브 재확인 — Mint path(2320) `mint::authority = protocol_state` 핀과 비대칭, 1라인 수정 계속 미집행 |
| A10 (burn CPI 전달 mint) | ❌ HIGH carry | lib.rs:1360-1366 `token::burn`이 전달 mstb_mint 사용(A6와 동일 근원) |
| HERMES-H1 (posted 계정 미저장) | ❌ HIGH carry | hermes.rs:61-69 `HermesPostedUpdate` 7필드 — `posted_price_account` 부재 재확인 |
| B83 (quinn-proto 0.11.13) | ❌ HIGH carry | Cargo.lock:2984 재확인 + RUSTSEC-0285(rustls 0.23.36) MEDIUM 동반 |
| B45 (감사 증명) | ⚠️ PARTIAL carry | security/ 존재, audit-attestation.json 부재 |
| D-대시보드 | ✅ 방어됨 | docs/index.html innerHTML/document.write/eval 0매치 |

코드 동결 재확인: HEAD 23c0163, dirty 39, lib.rs/keeper/index.html mtime 2026-02-28(51일째). **신규 CRITICAL/HIGH 0** → 즉시 알림 미발동. 블루팀 지시 계속 유효: ① A6 1라인 핀(`mstb_mint` address=·authority 결속) ② keeper `HermesPostedUpdate`에 `posted_price_account` 필드 추가 ③ `cargo update -p rustls -p quinn-proto`.


## 2026-09-15 (KST 03:00)

**Evolution delta**: **0 new vectors, 1 reinforcement (A2 — Spiral tx.origin 가드 EOA 로테이션 우회)** + 백로그 타임라인 2건(ORBToken/Dominion, 09-11) + Tectonic 확정치 갱신($120.4M 확정·10,961블록 롤백으로 $111.2M 원복). RustSec 신규 2건: **RUSTSEC-2026-0285 rustls — Microstable Cargo.lock 0.23.36 적중(MEDIUM, PATCH 권고)**, RUSTSEC-2026-0284 lockfree 미사용. OSV(anchor 4건 기매핑)/Anza/Immunefi/연구블로그 무풍.

### PART B — 전수 대입 (live code, 09-14 18:00 UTC)

| 벡터 | 판정 | 근거 (live code) |
|---|---|---|
| A2-Spiral (식별자 키 동일블록 가드 우회) | ✅ NOT ACTIVE | 담보 평가 온체인 스팟 읽기 부재 — keeper oracle 전용(is_stale oracle.rs:297/563 + deviation_bps oracle.rs:849, 기확립); 쿨다운/백오프 전부 protocol-state·포지션 결속 슬롯 산술(lib.rs:1985-1991 slot 기반 manual-oracle backoff 금일 재열람) — tx.origin/지갑 신원 키 가드 0건 |
| A154 (unbounded leniency clamp) | ✅ NOT ACTIVE | 전일 전수 열거 재승계(13곳 saturating_sub/.min() 전부 유계 게이트·방어 클램프, burn 경로 expected_user_mstb 등식 require lib.rs:1355-1360) — 코드 동결로 불변 |
| **RUSTSEC-2026-0285 (rustls 0.23.36)** | ⚠️ **MEDIUM — PATCH 권고** | Cargo.lock 3308행 엔트리 0.23.36 ∈ affected [0.23.13, 0.23.45); quinn-proto(B83)/hyper-rustls 경유 keeper 네트워크 평면. CVSS C:L/I:N/A:N(네트워크 인접 공격자 필요, 핸드셰이크 트랜스크립트는 인증 유지 — 기밀성 국소 영향). 조치: `cargo update -p rustls` (→0.23.45+). rustls 0.21.12(3296행)은 unaffected |
| A6 (mstb_mint bare mut) | ❌ CRITICAL 41일차 | lib.rs:2395-2396 라이브 재확인 — HEAD 제약 복원 지시(09-05 개정안) 미집행 |
| A10 / HERMES-H1 / B83 / B45 | carry-forward | HIGH×3 + PARTIAL — 전일 판정 재승계(코드 동결) |

코드 동결 재확인: lib.rs·keeper 전 파일 mtime 2026-02-22~28. 신규 CRITICAL/HIGH 0 → 즉시 알림 미발동.


## 2026-09-07 (KST 03:00)

**Evolution delta**: **0 new vectors, 0 reinforcements — quiet window, 2일 연속.** rekt/SlowMist 최신 엔트리 08-31 그대로(전부 기매핑: Term→META-73/C23, KiiChain/TAC/MANTRA→B106, Aquifer→A150/META-78, Tectonic→B106+A2/A3, Full Sail/Switchboard→A3 서브패턴). TRM·Chainalysis·rekt H1 칼럼은 보고서/재분석으로 미승인. RUSTSEC-2026-0144/CVE-2026-45137 재심사: anchor-lang affected 1.0.0~1.0.1 — Microstable 0.31.1 **N/A**.

### PART B — A6 CRITICAL 33일차 라인레벨 재검증 (live code, 09-06 18:00 UTC)

코드 동결 재확인: lib.rs mtime 2026-02-28, keeper 전 파일 02-22~28, md5 스냅샷 채택(74cf265e…). 라인 열람 재실증:

| Vector | Code Target | Verdict | Evidence (live read today) |
|---|---|---|---|
| **A6 fake-MSTB redeem (CRITICAL carry)** | lib.rs:2396 Redeem `mstb_mint` | ❌ **CRITICAL STILL ACTIVE — 33일차** | 컨텍스트 bare `#[account(mut)]`; 바디 1208~1380 전수: 담보 4레그는 vault PDA + `require_keys_eq` 완전 바인딩(1283-1327) — **mstb_mint만 바인딩 부재**, 1353 ATA 검사는 전달 mint 자기참조, ProtocolState에 mstb mint 필드 없음 |
| A10 / HERMES-H1 / B83 / B45 | lib.rs:~1364 / hermes.rs:61-69 / Cargo.lock / security/ | ❌ HIGH×3 + ⚠️ PARTIAL carry-forward | 코드 0이동(mtime 동결) |

**신규 CRITICAL/HIGH: 0.** 블루팀 지시 불변(32일차 ①~⑤: HEAD 제약 복원+트리 커밸 → quinn-proto → hermes.rs 필드 → attestation → 배포 게이트 문서화). 긴급 알림 없음.

## 2026-09-05 (KST 03:00)

**Evolution delta**: **0 new vectors, 0 reinforcements — quiet window.** All incident/advisory/research sources swept (rekt, SlowMist, Immunefi, OSV/GitHub, RustSec, Solana/Anchor official, ToB/Neodyme/OtterSec, web search): no new in-window incidents; prior coverage re-verified complete (Avici→B101, Tectonic→B106 already absorbed).

### PART B — Full vector sweep + A6 forensic refinement (CRITICAL process finding)

Live-code movement since yesterday: **zero** (every modified/untracked file mtime = 2026-02-28). But commit-vs-worktree archaeology today produced a material refinement of the 31-day A6 finding:

| # | Finding | Severity | Location (evidence) | Status |
|---|---|---|---|---|
| 1 | **A6 — redeem mstb_mint unbound: fix EXISTS in HEAD, dropped in working tree** | **CRITICAL (31d)** | HEAD 59588c5 has `#[account(mut, mint::authority = protocol_state)]`; worktree lib.rs:2395 = bare `#[account(mut)]`; in-body compensation covers collateral legs only — **mstb_mint binding NOT re-implemented** | 🔴 OPEN (worktree = build source) |
| 2 | A10 — burn CPI receives caller-supplied mint | HIGH (31d) | lib.rs:~1365 `token::burn(... mint: ctx.accounts.mstb_mint ...)` | 🔴 OPEN (resolved by same HEAD restore) |
| 3 | HERMES-H1 — `HermesPostedUpdate` lacks `posted_price_account` (7 fields) | HIGH (31d) | hermes.rs:61-69 (file itself untracked = outside version control) | 🔴 OPEN |
| 4 | B83 — quinn-proto 0.11.13 pin in keeper tree | HIGH (31d) | Cargo.lock:2984 | 🔴 OPEN |
| 5 | B45 — signed audit attestation absent | PARTIAL (31d) | solana/security/audit-attestation.json missing | 🟡 OPEN |
| 6 | Unvetted devnet worktree state (all 2026-02-28, uncommitted): `devnet-admin` staleness relaxation (20s→300s / 120s→600s), PYTH_FEED_ID_USDS swap (c2f5→77f0, identity unverified — Hermes API unreachable from this host), hermes.rs/price_feed.rs/keys-2/keys-3 untracked | **MEDIUM (deploy-gate)** | lib.rs:18-52, lib.rs:88-92, keeper/Cargo.toml (+pythnet-sdk/reqwest) | 🟡 NEW INFO — gate before mainnet |
| 7 | PT-ARCH-2026-0904-01 — quorum keys co-located | MEDIUM | keys-2/keys-3 dirs exist but main.rs:203 loads all keypairs in one process | 🟡 cosmetic mitigation only |

Defenses re-verified: keeper `is_stale` (oracle.rs:297/563) + `deviation_bps` (oracle.rs:849) → A3-Switchboard ⚠️ partial stands; `rotate_keeper_set` atomic + quorum-gated → B110 NOT ACTIVE stands; 34 `Signer<'info>` authority paths → B109 NOT ACTIVE stands; fixed 4-stable collateral set + 6-decimals invariant → C22-Ankr/A2-Tectonic structural exclusion stands.

### Blue-Team Immediate Fix Order (revised 2026-09-05)

1. **A6/A10 (same fix)**: `git show 59588c5` → restore `mint::authority = protocol_state` constraint on `Redeem.mstb_mint` (or add `require_keys_eq!(mstb_mint.key(), protocol_state.mstb_mint)`), then **commit the entire 34-file dirty tree** — 6 months of uncommitted devnet state (incl. untracked oracle client `hermes.rs`) is the top process risk.
2. B83: upgrade dependency chain off `quinn-proto 0.11.13`.
3. HERMES-H1: add `posted_price_account` field to `HermesPostedUpdate` (source-binding invariant, META-80).
4. B45: generate signed `audit-attestation.json`.
5. Document deploy gates: `devnet-admin` must never be in a mainnet build; verify `77f0…` USDS feed identity against canonical Pyth registry before deploy.

### Today's Verdict

- New incidents: 0 · New vectors: 0 · Reinforcements: 0
- CRITICAL/HIGH new today: 0 (A6 refinement changes fix path, not severity — carried CRITICAL, 31st day)
- Code delta since yesterday: 0 (all dirty-tree files 2026-02-28)

## 2026-08-25 (KST 03:00)

**Evolution delta**: **0 new named vectors, +4 verified incident reinforcements**. Source window `2026-08-23 → 2026-08-25` added Solend (A3), Arrakis V1 (A2), Term Finance (C23), and warp.green (A32). No new Solana/Anchor/SPL exploit primitive surfaced.

### Today's reinforced patterns

| Incident | Vector | Mechanism | Microstable verdict |
|---|---|---|---|
| Solend low-liquidity pools | A3 | Thin market created a pricing discrepancy that bots exploited instantly. | ✅ NOT ACTIVE - Microstable's mint/redeem path already layers Pyth freshness, confidence, and TWAP checks; no thin-pool pricing source is used for liquidation authority. |
| Arrakis V1 | A2 | Flash-loaned Uniswap V3 spot price manipulated vault share mint/burn valuation. | ✅ NOT ACTIVE - Microstable does not mint/burn against live AMM spot via `pool.slot0()`, and `rebalance()` is isolated from the mint/redeem pricing path. |
| Term Finance Strategy Vaults | C23 | Majority voting power acquired, timelock disabled, treasury drained. | ✅ NOT ACTIVE - Microstable has no token-voting governance or treasury proposal path; privileged mutations require keeper quorum. |
| warp.green bridge | A32 | Forged burn narrative obtained validator signatures and released bridge reserves. | ✅ NOT ACTIVE - Microstable has no bridge / proof-acceptance path or cross-chain release authority. |

### Live-code carry-forward check

- **A6 CRITICAL** redeem canonical-mint gap remains open in `solana/programs/microstable/src/lib.rs` because `Redeem.mstb_mint` is still a plain mutable mint account and the expected ATA is derived from the caller-supplied mint.
- **A10 HIGH** bearer-token / private-ledger split remains open.
- **HERMES-H1 HIGH** posted-account vs consumed-account false-success remains open in the keeper oracle path.
- **B45 HIGH** `security/audit-attestation.json` is still absent.
- **D45/B15 HIGH** co-loaded quorum keys remain an active-latent architecture risk.

### Today's Verdict

- **New incidents found:** 4
- **New attack vectors added:** 0
- **Reinforcements applied:** 4
- **New CRITICAL findings:** 0
- **New HIGH findings:** 0
- **Discord alert:** none

## 2026-08-04 Daily Check

### Source Sweep (24h~7d window: 2026-07-28 → 2026-08-04 KST)

- Sources checked: `rekt.news`, SlowMist Hacked, Immunefi disclosures/metrics, GitHub Advisory Database (Solana/Anchor/SPL), official Solana security/news surfaces, Trail of Bits, OtterSec, Neodyme, and X/community fallback.
- **New named vectors from today's intake: 0.** The freshest public items in-window were Rekt's `Wrong Attack Surface` opsec article and VerusCoin follow-up coverage; neither adds a new incident-grade mechanism beyond already-absorbed bridge/import-path and key/opsec classes.
- **Reinforcements applied: 0.** No source in the last 24h~7d window produced a new code-level mechanism that Microstable does not already model.
- **Skill delta today:** no `attack-matrix.md`, `solana-specific.md`, or incident-timeline updates required.

### Full Live-Code Sweep — Carry-Forward Verification

- The current Microstable code still matches the same active carry set as the previous daily check: **A6 CRITICAL**, **Hermes false-success HIGH**, **B45 HIGH**, **D45/B15 HIGH**, **A75 MEDIUM**, **A43 MEDIUM**, **D27 MEDIUM**, **D26 LOW**.
- The currently re-read code still shows the known open edges:
  - `solana/programs/microstable/src/lib.rs:671-759` keeps the manual oracle write path distinct from the mint-path `validate_spot_vs_twap()` guard.
  - `solana/programs/microstable/src/lib.rs:1571-1605` still gates commit/reveal only when a single-call turnover crosses `LARGE_REBALANCE_THRESHOLD`; no rolling cumulative drift accumulator is present.
  - `microstable/docs/app.js:1645` still reconstructs a browser-embedded faucet keypair from `FAUCET_CONFIG.faucetKeypair`.
  - `solana/Cargo.lock:2984,3303,3316,3357,3371,3381,4890,5430,7164` still carries `quinn-proto` / `rustls-webpki` pins in the keeper dependency tree.

### Today's Verdict

- **New incidents found:** 0
- **New attack vectors added:** 0
- **Reinforcements applied:** 0
- **New CRITICAL findings:** 0
- **Active carry-forward findings:** unchanged from the previous daily check

### Blue-Team Immediate Fix Order

1. **B83** — upgrade the keeper dependency chain off `quinn-proto 0.11.13` / `rustls-webpki 0.101.7` / `0.103.9` and re-run the dependency-tree proof.
2. **B45** — add a signed audit-attestation manifest that binds the approved audit commit to the deployed artifact set.
3. **A75** — unify manual oracle fallback with the mint-path spot/TWAP guard and record explicit fallback evidence.
4. **A43** — add a rolling cumulative turnover accumulator so repeated sub-threshold rebalances cannot evade the large-rebalance guard.
5. **D26** — remove the browser-embedded faucet secret from the dashboard client.

## 2026-07-28 Daily Check

### Source Sweep (24h~7d window: 2026-07-21 → 2026-07-28 KST)

- Sources checked: `rekt.news`, SlowMist Hacked, Immunefi, GitHub Advisory Database (Solana/Anchor/SPL since 2026-07-14), OtterSec blog (offline).
- `web_search` disabled; used direct `web_fetch` on rekt.news, SlowMist, Immunefi, GitHub.
- **New named vectors from today's intake: 0.** All seven in-window incidents map to existing vectors.
- **Reinforcements applied (7)**:
  1. **WEMIX** (`2026-07-26`, ~$6.25M) → **B15** (owner key → mint authority → unbacked stablecoin mint, same class as Echo Protocol)
  2. **Garden Finance** (`2026-07-26`, ~$450K) → **B17 + B28** (off-chain solver DB compromise → fraudulent HTLC records → on-chain fund release)
  3. **Projekt** (`2026-07-25`, ~$560K) → **A10** (`trackPurchase` derived reward entitlement from pair-balance deltas after `skim()`, enabling phantom reward allocation)
  4. **Lien Finance** (`2026-07-24`, ~$542K) → **A10** (`exchangeEquivalentBonds` missing multiset integrity, same class as ApeBond)
  5. **Triple-A** (`2026-07-24`, ~$9.7-11.8M) → **B15** (hot wallet compromise)
  6. **Verus Ethereum Bridge** (`2026-07-23`, ~$7.54M) → **META-63** (second exploit of unpatched May 2026 flaw)
  7. **AFX Trade** (`2026-07-22`, ~$24.15M) → **B15** (5 compromised validator keys → bridge quorum threshold → drain)
- Canonical inventory remains **213 active named headings / 205 unique named IDs + META-01~72 = 285 active coverage rows**.

### Full Live-Code Sweep — Carry-Forward Verification

- **A6 CRITICAL — Fake MSTB mint in redeem path**: **STILL OPEN**. `mstb_mint` in redeem context (`lib.rs:2396`) has `#[account(mut)]` but **no `mint::authority` or explicit address constraint**. The Mint context (`lib.rs:2320`) correctly binds `mint::authority = protocol_state`, but the redeem path does not. An attacker could supply a self-owned mint, burn their own worthless tokens, and receive real vault collateral.
- **A10 HIGH — Bearer/position split**: **STILL OPEN** (carry-forward).
- **Hermes false-success HIGH**: **STILL OPEN**. `oracle.rs:693-710` — when `run_oracle_cycle` fails after Hermes posts succeed, Hermes posted receipts are converted to `OracleUpdateResult` and returned as `Ok(Vec)`. The keeper reports success, but vault oracle feeds were never updated (Hermes posts to temporary accounts at `Partial` verification; vault reads from fixed feeds at `Full` verification).
- **B45 HIGH — Audit-to-deployment attestation gap**: **STILL OPEN**. `security/audit-attestation.json` confirmed absent via `ls`.
- **D45/B15 HIGH — Same-host quorum-key compromise**: **STILL OPEN / ACTIVE-LATENT**. Keeper config still requires exactly three `keeper_keypairs`, and startup still loads them together into one daemon (`keeper/src/config.rs`, `keeper/src/main.rs`). Distinct parent directories reduce blast radius on disk, but they do **not** create independent host/HSM fault domains. A single host/toolchain compromise can still collect enough keys for protocol-recognized 2-of-3 quorum.

### Today's Vector Focus — New Reinforcement Assessment

| Vector | Source Incident | Verdict | Microstable Code Evidence |
|---|---|---|---|
| B15 — key → mint authority (WEMIX) | WEMIX `2026-07-26` | ✅ NOT ACTIVE | Microstable has no governance token or admin mint function beyond `mint::authority = protocol_state`. The WEMIX pattern requires a centralized mint authority key, which Microstable binds to a PDA. |
| B17+B28 — off-chain solver DB compromise (Garden Finance) | Garden Finance `2026-07-26` | ✅ NOT ACTIVE | Microstable keeper uses deterministic Rust oracle cycle; no HTLC solver or database layer exists. |
| A10 — reward entitlement from synthetic purchase deltas (Projekt) | Projekt `2026-07-25` | ✅ NOT ACTIVE | Microstable has no permissionless reward vault, `trackPurchase`, AMM `skim()`-derived accounting, or `massWithdraw` reward pool. |
| A10 — multiset integrity (Lien Finance) | Lien Finance `2026-07-24` | ✅ NOT ACTIVE | Microstable has no batch bond exchange or multiset aggregation path. |
| B15 / D45 — validator quorum / correlated signer compromise (AFX Trade analog) | AFX Trade `2026-07-22` | ⚠️ HIGH ACTIVE-LATENT | Microstable does not run a bridge validator set, but it **does** load three keeper keypairs into one keeper process. The nominal 2-of-3 quorum is therefore still vulnerable to one host or toolchain compromise collecting enough local signer material. |
| META-63 — incomplete patch (Verus Bridge) | Verus `2026-07-23` | ✅ NOT ACTIVE | Microstable has no bridge import path. The lesson reinforces operational discipline for any future contract upgrades. |

### Severity Rollup

- **CRITICAL 1** — A6 fake MSTB mint in redeem path
- **HIGH 4** — A10 bearer/position split, Hermes false-success, B45 attestation gap, D45/B15 same-host quorum-key compromise
- **MEDIUM 4** — A43 cumulative sub-threshold drift, A75 manual-oracle exception lane, B84/D27 correlated RPC failover, META-53/META-63 actuator promotion
- **LOW 1** — D26 frontend trust surface
- **INFO-latent 1** — B83 `quinn-proto 0.11.13` (no TPU/QUIC client path)

### Immediate Fix Order (Unchanged)

1. **A6 CRITICAL** — Bind redeem context `mstb_mint` with `mint::authority = protocol_state` or explicit address check
2. **Hermes HIGH** — Pass posted account pubkey into `update_oracle_pyth`; require non-zero vault state advance before success; align `Partial`/`Full` policy
3. **D45/B15 HIGH** — Move each keeper signer into an independent host/HSM or remote signer; stop co-loading quorum keys in one daemon
4. **B45 HIGH** — Create signed `audit-attestation.json` binding audit commit, program ELF, keeper binary, dashboard artifact
5. **A10 HIGH** — Bind position ownership in redeem/liquidation paths
6. **A43/A75/D27** — Add cumulative drift accumulator; strengthen manual-oracle trust parity; diversify RPC confirmation paths

---

## 2026-07-16 Daily Check

### Source Sweep (24h~7d window: 2026-07-09 → 2026-07-16 KST)

- Sources checked: `rekt.news`, Immunefi disclosures/metrics, SlowMist Hacked, GitHub Advisory Database (`solana` / `anchor` / `spl-token`), official Solana/Anza security surfaces, Trail of Bits, OtterSec, Neodyme, and X/community fallback through `web_search` + direct `web_fetch`.
- **New named vectors from today's black-team intake: 0.** Bonzo's July 14 rekt article is already absorbed under A3/META-70, and no new Solana/Anchor/SPL disclosure appeared.
- **Reinforcement: Chi Protocol → A2 + A10.** On 2026-07-13, `ArbitrageV5.burn()` valued discounted USC at the hardcoded `$1` target without the peg predicate enforced by `mint()`. A 5 WETH flash loan bought depegged USC and redeemed it for full-value reserves, causing about `$8.5K` loss.
- Concurrent red-team evolution commit `44649bf` added A139~A141 before this sweep. Current canonical inventory is therefore **151+ named vectors + META-01~72 = 223+ total entries**.

### Full 223-Entry Current-Code Sweep

- **✅ DEFENDED / NOT ACTIVE: 198** — every canonical entry except the 23 partial and 2 open entries listed below.
- **⚠️ PARTIAL: 23** — `A43`, `A75`, `A141`, `B14`, `B15`, `B18`, `B20`, `B40`, `B84`, `C21`, `C22`, `C24`, `C30`, `D26`, `D27`, `D28`, `META-25`, `META-53`, `META-57`, `META-59`, `META-61`, `META-63`, `META-70`.
- **❌ UNDEFENDED: 2** — Hermes oracle false-success (`META-66` primary mapping) and `B45` post-audit deployment continuity gap.
- Severity rollup: **CRITICAL 0 / HIGH 2 / MEDIUM 4 / LOW 2 / INFO-latent 1**. No new or upgraded HIGH was found today.

### Today's New-Matrix Focus

| Vector | Verdict | Current-code evidence |
|---|---|---|
| A139 — Collateral-Factor Zeroing Liquidation Dead Path | ✅ NOT ACTIVE | No borrow/debt/health-factor/liquidation surface exists. `redeem()` pays from tracked `total_deposits / supply_before` independently of portfolio weight (`lib.rs:1378-1401`). |
| A140 — Duplicate Registration Accounting Reset | ✅ NOT ACTIVE (default build) | Canonical accounts use Anchor `init`; legacy migration rejects an existing `ProtocolState` discriminator (`lib.rs:268-315,2133-2186`). The analogous force-reinit path is behind non-default `devnet-admin` (`lib.rs:2006-2013`, `Cargo.toml:11-21`). |
| A141 — Sponsored Self-Churn Volume Quota Poisoning | ⚠️ LOW / CONDITIONAL | Global per-slot gross counters and velocity fee are controller-blind (`lib.rs:3671-3751,3818-3851`). One controller can briefly consume shared capacity through multiple signers, but per-tx/per-slot caps, fees, haircuts, capital cost, and slot reset bound the effect. |
| A2 + A10 — Chi Protocol redeem-at-par asymmetry | ✅ EXACT PATH NOT ACTIVE | Microstable burns MSTB, deducts fees, and pays each vault pro rata from tracked deposits and supply with an oracle-derived discount (`lib.rs:1208-1475,3784-3816,3884-3892`). It has no hardcoded external MSTB `$1` redemption formula. |

### ❌ HIGH — Hermes Post Success ≠ Vault Oracle Update Success

- **Current-code evidence**: `keeper/src/hermes.rs:197-243` posts each feed to a fresh temporary PriceUpdate account with `Partial` verification. The normal consumer path requires the vault's fixed account and `Full` verification (`programs/microstable/src/lib.rs:3154-3162,3244-3247`). The wrapper then re-runs the old fixed-feed cycle; zero updates return `Ok(Vec)` (`keeper/src/oracle.rs:296-306,332-384`) and even an error is converted from Hermes post receipts into success (`oracle.rs:669-701`). Main logs any `Ok`, including zero, as complete (`keeper/src/main.rs:861-874`).
- **Attack scenario**: stale or lifecycle-changed fixed vault feed → Hermes successfully posts fresh data elsewhere → fixed-feed retry yields zero/error → keeper reports success and skips manual fallback → vault oracle slot does not advance while health appears green.
- **Why defense failed**: receiver acceptance, consumer account selection, and vault state advancement were compressed into one success meaning. Component checks exist, but the `posted account → consumed account → vault slot advanced` edge invariant does not.
- **Recovery path**: disable Hermes fallback; fail the cycle unless every configured vault advances on primary+secondary RPC; enter breaker/manual recovery or emergency shutdown on repeated zero-update cycles; re-enable only after an end-to-end stale-feed regression passes.
- **Blue-team directive**: preserve the posted account pubkey, pass that exact account into `update_oracle_pyth`, align Full/Partial policy explicitly, require non-zero expected update count plus post-state slot advance, remove receipt-to-success conversion, and continue fallback on zero/error.

### ❌ HIGH — B45 Audit-to-Deployment Attestation Gap

- **Current-code evidence**: `security/audit-attestation.json` is absent. Cargo.lock self-hash/source checks and upgrade-authority checks exist, but they do not bind the approved audit commit to the program ELF, keeper binary, dashboard artifact, and deployed ProgramData. Current critical paths also contain substantial uncommitted work, making provenance impossible to reconstruct from a signed root.
- **Attack scenario**: audit 이후 source/artifact가 변경됨 → build가 현재 lockfile hash를 자기 일관적으로 embed함 → startup checks 통과 → 감사되지 않은 program/keeper/frontend가 정상 release처럼 실행됨.
- **Why defense failed**: dependency integrity was treated as deployment provenance. The current checks prove internal consistency of some build inputs, not approval of the running artifacts.
- **Recovery path**: freeze privileged mutations with uncompromised 2-of-3; preserve current artifact hashes; rotate keeper/upgrade/deploy credentials; reproducibly rebuild from the approved commit; compare ProgramData/binary/dashboard hashes; resume only after signed attestation verification succeeds.
- **Blue-team directive**: create a signed manifest containing audit report hash, source commit, Cargo.lock/SBOM, program ELF and ProgramData identity, keeper binary, dashboard artifact, builder identity, and approvals; make CI/release and production startup fail closed on absence or mismatch.

### Carry-Forward Priority

| Severity | Vector | Verdict |
|---|---|---|
| MEDIUM | A43 cumulative sub-threshold rebalance drift | ⚠️ rolling accumulator/cooldown absent |
| MEDIUM | A75 manual-oracle exception lane | ⚠️ canonical Pyth-equivalent trust story absent |
| MEDIUM | B84/D27 correlated confirmed-RPC failover | ⚠️ secondary degradation can reduce reads to primary-only |
| MEDIUM | META-53/META-63 actuator promotion | ⚠️ emergency actuator defaults/warning-only paths remain |
| LOW | A141 controller-blind gross-flow capacity | ⚠️ bounded one-slot starvation/fee influence |
| LOW | D26 frontend trust surface | ⚠️ meta-only CSP and scripts without SRI |
| INFO | B83 `quinn-proto 0.11.13` | ✅ latent only; no direct TPU/QUIC/WebSocket client path |

### Today's Verdict

- **Skill delta**: 0 new black-team vectors, 1 real-incident reinforcement (`Chi Protocol → A2 + A10`); `attack-matrix.md`, incident timeline, findings, and `SKILL.md` updated. No Solana-specific delta from today's intake.
- **Microstable**: **CRITICAL 0 / HIGH 2**. Both HIGH findings are carry-forward and remain open; no new HIGH was introduced by A139~A141 or Chi.
- **Immediate fix order**: Hermes end-to-end account/state-success semantics → B45 signed audit/deploy continuity → A43/A75/D27 operational hardening.

---

## 2026-07-13 Daily Check
### Source Sweep (24h~7d window: 2026-07-06 → 2026-07-13 KST)
- Sources checked: `https://rekt.news/`, `https://github.com/advisories?query=ecosystem%3Arust+solana`, `https://solana.com/news`, `https://osec.io/blog/`, plus current Microstable code / lockfile re-read.
- **Confirmed in-window items**:
  1. `rekt.news` home as fetched on **2026-07-13 KST** still shows **BonkDAO** (`published 2026-07-10`) and **Summer Finance** (`published 2026-07-09`) as the freshest admission-grade public writeups. Both are already absorbed as **A92** and **A40/A68 reinforcement** respectively, so they do **not** create a fresh named-vector delta today.
  2. Current `osec.io/blog` still tops out at **Save CTFs Fund** (`2026-07-07`) and **Hyperliquid risk engine reverse-engineering** (`2026-06-22`); there is **no fresher July 2026 Solana / Anchor / SPL exploit-class research admission** in the visible OtterSec index.
  3. GitHub Advisory `solana`/`anchor-lang`/`spl-token` spot checks still surface previously-known May 2026 Anchor advisories, not a new July 2026 admission-grade issue. Official Solana news likewise does **not** add a fresher in-window exploit-class postmortem.

### Skill Delta Today
- **0 NEW vectors**
- **0 reinforcements**
- Updated: `SKILL.md`, `docs/microstable-black-team-daily-findings.md`
- Not updated: `references/attack-matrix.md`, `references/solana-specific.md`, `docs/blockchain-security-incidents-comprehensive.md`

### Immediate High-Priority Findings
| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **B83 QUIC fragment-hole liveness kill** | keeper dependency chain | ❌ **HIGH active-latent** | `solana/Cargo.lock:2984-2985` still pins **`quinn-proto 0.11.13`**; **`rustls-webpki 0.103.9 / 0.101.7`** still remain in the reviewed dependency chain. |
| **B45 audit attestation gap** | all critical paths | ❌ **HIGH carry-forward** | `microstable/security/audit-attestation.json` is still missing in direct filesystem inspection. Audited-commit ↔ deployed-artifact binding remains absent. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ **MEDIUM carry-forward** | `solana/keeper/src/oracle.rs:735-873` still enables external-price fallback and submits `ix_update_oracle(...)`, while `solana/programs/microstable/src/lib.rs:671-747` manual `update_oracle` path still does **not** inherit the canonical Pyth-path `feed_id / verification_level / write_authority / publish_time` semantics. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ **MEDIUM carry-forward** | `solana/programs/microstable/src/lib.rs:1578-1604` still gates commit/reveal on **single-call** turnover only; I still do **not** see a rolling cumulative drift accumulator across repeated sub-threshold rebalances. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ **LOW carry-forward** | `docs/app.js:46` still embeds a **browser-usable faucet keypair**, and `docs/app.js:1645` reconstructs it with `Keypair.fromSecretKey(...)`. |

### Blue-Team Immediate Fix Order
1. **B83** — `solana/Cargo.lock` 기준 `quinn-proto` / `rustls-webpki` 체인을 패치 버전으로 올리고, `cargo tree | rg 'quinn-proto|rustls-webpki'` 결과를 findings에 다시 첨부할 것.
2. **B45** — `security/audit-attestation.json` 을 생성해 **감사 대상 커밋 / 배포 대상 바이너리 / 프로그램 ID / 감사 보고서 해시** 를 한 파일로 결속할 것.
3. **A75** — manual fallback 진입 시에도 **last trusted anchor / TWAP drift / cross-source sanity** 상한을 강제할 것.
4. **A43** — 단일 호출 한도 외에 **rolling-window cumulative turnover accumulator** 를 추가해 연속 sub-threshold rebalances를 차단할 것.
5. **D26** — 브라우저 빌드에서 faucet signer 내장을 제거할 것.

### Today's Verdict
- New incidents found: **0 admissible matrix delta**
- New attack vectors added: **0**
- Reinforcements applied: **0**
- New CRITICAL findings: **0**
- Active HIGH findings: **2** — **B83 active-latent**, **B45 carry-forward**
- Focused conclusion: 오늘은 **새 admission 없이 existing carry set을 재확인한 날** 이었습니다. 우선순위는 여전히 **B83 dependency uplift 검증** 과 **B45 audit-attestation artifact 도입** 입니다.

## 2026-07-10 Daily Check
### Source Sweep (24h~7d window: 2026-07-03 → 2026-07-10 KST)
- Sources checked: `https://rekt.news/`, `https://hacked.slowmist.io/en/`, `https://github.com/advisories?query=ecosystem%3Arust+solana`, `https://solana.com/news`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus current Microstable code / lockfile re-read.
- **Confirmed in-window items**:
  1. `rekt.news` now publishes **Summer Finance** (`2026-07-10`) with an explicit mechanism: a stale Silo Varlamore Ark that had been capped for offboarding since **2025-10-30** still remained in vault NAV, direct donation inflated share price without minting offsetting shares, and redemption paid out from liquid Morpho / Spark / Sky legs. This is best treated as **A40 reinforcement** with adjacent **META-68 / A10** semantics, not a clean new named vector.
  2. SlowMist's current front page in this window leads with **Lazy Summer** (`2026-07-06`), **BonkDAO** (`2026-07-06`), **Hinkal** (`2026-07-02`), and **Edel Finance** (`2026-07-01`). `BonkDAO` was already absorbed as **A92** on 2026-07-09; `Hinkal` still lacks enough public code-level detail for a fresh admission; **Edel** is strong enough to reinforce **A68** because the attacker inflated **`wGOOGLx/GOOGLx`** collateral about **78x** while **Chainlink's** external Google price remained correct.
  3. GitHub Advisory `solana` query, official Solana security/news surfaces, and current Trail of Bits / OtterSec / Neodyme blog surfaces still do **not** expose a fresher July 2026 **Solana / Anchor / SPL** exploit-class advisory that changes today's matrix.

### Skill Delta Today
- **0 NEW vectors**
- **2 reinforcements**: **A40**, **A68**
- Updated: `SKILL.md`, `references/attack-matrix.md`, `docs/blockchain-security-incidents-comprehensive.md`, `docs/microstable-black-team-daily-findings.md`
- Not updated: `references/solana-specific.md`

### Immediate High-Priority Findings
| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **B83 QUIC fragment-hole liveness kill** | keeper dependency chain | ❌ **HIGH active-latent** | `solana/Cargo.lock:2984` still pins **`quinn-proto 0.11.13`**; **`rustls-webpki 0.103.9 / 0.101.7`** still remain in the dependency chain. Advisory-era dependency risk stays live until the lockfile is upgraded and re-verified. |
| **B45 audit attestation gap** | all critical paths | ❌ **HIGH carry-forward** | `microstable/security/audit-attestation.json` is still missing in direct filesystem inspection. Audited-commit ↔ deployed-artifact binding remains absent. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ **MEDIUM carry-forward** | `solana/keeper/src/oracle.rs:716-753` still enables manual fallback and later submits `ix_update_oracle`, while `solana/programs/microstable/src/lib.rs:687-759` manual `update_oracle` path still does **not** call the mint-path `validate_spot_vs_twap()` guard used at `lib.rs:997`. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ **MEDIUM carry-forward** | `solana/programs/microstable/src/lib.rs:1579-1603` still gates commit/reveal on **single-call** turnover only; I still do **not** see a stateful cumulative drift accumulator across repeated sub-threshold rebalances. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads + keeper helper path | ⚠️ **MEDIUM partial defense** | `docs/app.js:210-311` still keeps strict cross-RPC validation only for bootstrap `getGenesisHash`, then intentionally skips runtime quorum checks for normal reads. Keeper helper/preflight paths still include `processed()` probes at `keeper/src/main.rs:510`, `keeper/src/rebalance.rs:1055`, and `keeper/src/utils.rs:1655`. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ **LOW carry-forward** | `docs/index.html:6` still relies on **meta-only CSP**, while `docs/app.js:1645` still reconstructs a **browser-embedded devnet faucet keypair**. |

### Blue-Team Immediate Fix Order
1. **B83** — `solana/Cargo.lock` 기준 `quinn-proto` / `rustls-webpki` 체인을 패치 버전으로 올리고, `cargo tree | rg 'quinn-proto|rustls-webpki'` 결과를 findings에 다시 첨부할 것.
2. **B45** — `security/audit-attestation.json` 을 생성해 **감사 대상 커밋 / 배포 대상 바이너리 / 프로그램 ID / 감사 보고서 해시** 를 한 파일로 결속할 것.
3. **A75** — `update_oracle()` 수동 경로에도 **explicit `validate_spot_vs_twap()` 급 spot↔TWAP 편차 상한** 을 강제하고, keeper manual fallback 진입 시 별도 rate-limit / quorum evidence를 남길 것.
4. **A43** — 단일 호출 한도 외에 **rolling-window cumulative turnover accumulator** 를 추가해 연속 sub-threshold rebalances를 차단할 것.
5. **D27/D26** — 대시보드에서 **런타임 다중 RPC quorum 재검증** 을 기본값으로 켜고, **브라우저 내 faucet keypair 내장** 을 제거해 서버/ephemeral signer 또는 완전 비활성화로 전환할 것.

### Today's Verdict
- New incidents found: **2 documented / 0 admissible new vectors**
- New attack vectors added: **0**
- Reinforcements applied: **2** — **A40**, **A68**
- New CRITICAL findings: **0**
- Active HIGH findings: **2** — **B83 active-latent**, **B45 carry-forward**
- Focused conclusion: 오늘은 **새 번호 admission 없이 기존 분류를 더 정밀하게 문서화한 날** 이었습니다. Lazy Summer는 **stale offboarding + NAV donation**, Edel은 **internal wrapper/index inflation** 으로 정리됐고, 실제 우선순위는 여전히 **B83 dependency upgrade 검증** 과 **B45 audit-attestation artifact 도입** 입니다.

## 2026-07-06 Daily Check
### Source Sweep (24h~7d window: 2026-06-29 → 2026-07-06 KST)
- Sources checked: `https://rekt.news/`, `https://hacked.slowmist.io/en/`, `https://immunefi.com/blog/research/`, `https://immunefi.com/bug-bounty/`, `https://github.com/advisories?query=ecosystem%3Arust+solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, X/Twitter 검색면, plus current Microstable code / lockfile re-read.
- **Confirmed in-window items**:
  1. `rekt.news` latest public surface is still **Altura** (`2026-07-02`) plus **SecondFi** (`2026-06-30`). Altura only reinforces existing **META-66 / META-70**, and SecondFi only reinforces existing **B15 key/signing-secret disclosure**.
  2. SlowMist current front page still clusters around **Polymarket / Lixir / Yield Yak / Gitcoin / Taiko / Quicksilver / Namada**, but none expose a fresh **Solana / Anchor / SPL** code-mechanism class beyond already-admitted **A32 / A10 / D26 / B15** families.
  3. Immunefi research index and metrics page added **freshness signal only**: research surface still shows no new disclosure-grade Solana exploit note, while bounty metrics say **last updated `Jul 5th 2026 at 16:00 UTC`** with a **2-week resolved-report delay**. GitHub Advisory `solana` query still does not surface anything fresher than the already-known **2026-05 Anchor** class, and Solana / Trail of Bits / OtterSec / Neodyme current surfaces likewise did **not** yield a new admission-grade Solana exploit class today.

### Skill Delta Today
- **0 NEW vectors**
- **0 reinforcements**
- Updated: `SKILL.md`, `docs/microstable-black-team-daily-findings.md`
- Not updated: `references/attack-matrix.md`, `references/solana-specific.md`, `docs/blockchain-security-incidents-comprehensive.md`

### Immediate High-Priority Findings
| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **B83 QUIC fragment-hole liveness kill** | keeper dependency chain | ❌ **HIGH active-latent** | `solana/Cargo.lock:2984` and `cargo tree` still show **`quinn-proto 0.11.13`** in the keeper dependency chain, with **`rustls-webpki 0.103.9 / 0.101.7`** still present. Dependency risk stays live until lockfile upgrade is verified. |
| **B45 audit attestation gap** | all critical paths | ❌ **HIGH carry-forward** | `microstable/security/audit-attestation.json` is still missing in direct filesystem inspection. Audited-commit ↔ deployed-artifact binding remains absent. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ **MEDIUM carry-forward** | `solana/keeper/src/oracle.rs:714-851` still enables external-price manual fallback and submits `ix_update_oracle`, while `solana/programs/microstable/src/lib.rs:671-759` manual `update_oracle` path still does **not** call the mint-path `validate_spot_vs_twap()` guard used at `lib.rs:997`. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ **MEDIUM carry-forward** | `solana/programs/microstable/src/lib.rs:1579-1603` still enforces commit/reveal only when **single-call** turnover crosses `LARGE_REBALANCE_THRESHOLD`; I still do **not** see a stateful cumulative drift accumulator across repeated sub-threshold rebalances. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads + keeper helper path | ⚠️ **MEDIUM partial defense** | `docs/app.js:212,243` still keeps strict cross-RPC validation only for bootstrap `getGenesisHash`, then intentionally skips runtime quorum checks for normal reads. Keeper helper/preflight paths still include `processed()` probes at `keeper/src/main.rs:510`, `keeper/src/rebalance.rs:1055`, and `keeper/src/utils.rs:1655`. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ **LOW carry-forward** | `docs/index.html:6` still uses **meta-only CSP**, while `docs/app.js:1645` still reconstructs a **browser-embedded devnet faucet keypair**. |

### Blue-Team Immediate Fix Order
1. **B83** — `solana/Cargo.lock` 기준 `quinn-proto` / `rustls-webpki` 체인을 패치 버전으로 올리고, `cargo tree | rg 'quinn-proto|rustls-webpki'` 결과를 findings에 다시 첨부할 것.
2. **B45** — `security/audit-attestation.json` 을 생성해 **감사 대상 커밋 / 배포 대상 바이너리 / 프로그램 ID / 감사 보고서 해시** 를 한 파일로 결속할 것.
3. **A75** — `update_oracle()` 수동 경로에도 **explicit `validate_spot_vs_twap()` 급 spot↔TWAP 편차 상한** 을 강제하고, keeper manual fallback 진입 시 별도 rate-limit / quorum evidence를 남길 것.
4. **A43** — 단일 호출 한도 외에 **rolling-window cumulative turnover accumulator** 를 추가해 연속 sub-threshold rebalances를 차단할 것.
5. **D27/D26** — 대시보드에서 **런타임 다중 RPC quorum 재검증** 을 기본값으로 켜고, **브라우저 내 faucet keypair 내장** 을 제거해 서버/ephemeral signer 또는 완전 비활성화로 전환할 것.

### Today's Verdict
- New incidents found: **0 admissible matrix delta**
- New attack vectors added: **0**
- Reinforcements applied: **0**
- New CRITICAL findings: **0**
- Active HIGH findings: **2** — **B83 active-latent**, **B45 carry-forward**
- Focused conclusion: 오늘은 **7월 4일 판정을 그대로 재확인한 안정화 점검** 이었습니다. 새 실사고 admission은 없었고, 실제 우선순위는 여전히 **B83 dependency upgrade 검증** 과 **B45 audit-attestation artifact 도입** 입니다.

## 2026-07-04 Daily Check
### Source Sweep (24h~7d window: 2026-06-27 → 2026-07-04 KST)
- Sources checked: `https://rekt.news/`, `https://hacked.slowmist.io/en/`, `https://immunefi.com/blog/research/`, `https://github.com/advisories?query=ecosystem%3Arust+solana`, `https://solana.com/news`, `https://solana.com/news/solana-ecosystem-security`, X/Twitter 검색면, plus current Microstable code / lockfile re-read.
- **Confirmed in-window items**:
  1. `rekt.news` latest public surface is still **Altura** (`2026-07-02`) plus **SecondFi** (`2026-06-30`). Altura only reinforces existing **META-66 / META-70**, and SecondFi only reinforces existing **B15 key/signing-secret disclosure**.
  2. SlowMist current front page now leads with **Quicksilver Zone / OLPC-LABUBU / Namada / mySwap**, but none expose a fresh **Solana / Anchor / SPL** code-mechanism class beyond already-admitted **A32 / A10 / D26 / B15** families.
  3. GitHub Advisory `solana` query still tops out at the **2026-05-13 Anchor advisories**: **CVE-2026-45137** (`Program<'info, System>` validation bypass) and **GHSA-429q-fhh4-r6hj** (`InterfaceAccount` substitution). Current Microstable live path uses **`anchor-lang 0.31.1`** and repo-wide scan found **no live `InterfaceAccount` usage**, so neither advisory creates a new active lane today. Solana official security/news surfaces and X/Twitter search also did **not** produce a fresher admission-grade advisory.

### Skill Delta Today
- **0 NEW vectors**
- **0 reinforcements**
- Updated: `SKILL.md`, `docs/microstable-black-team-daily-findings.md`
- Not updated: `references/attack-matrix.md`, `references/solana-specific.md`, `docs/blockchain-security-incidents-comprehensive.md`

### Immediate High-Priority Findings
| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **B83 QUIC fragment-hole liveness kill** | keeper dependency chain | ❌ **HIGH active-latent** | `solana/Cargo.lock:2984` still pins **`quinn-proto 0.11.13`**; `rustls-webpki 0.103.9 / 0.101.7` also remain present. Dependency risk stays live until lockfile upgrade is verified. |
| **B45 audit attestation gap** | all critical paths | ❌ **HIGH carry-forward** | `microstable/security/audit-attestation.json` is still missing in direct filesystem inspection. Audited-commit ↔ deployed-artifact binding remains absent. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ **MEDIUM carry-forward** | `solana/keeper/src/oracle.rs:716-848` still enables external-price manual fallback and submits `ix_update_oracle`, while `solana/programs/microstable/src/lib.rs:687-759` manual `update_oracle` path still does **not** apply the mint-path `validate_spot_vs_twap()` guard used at `lib.rs:997`. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ **MEDIUM carry-forward** | `solana/programs/microstable/src/lib.rs:1571-1604` still enforces turnover on a **single-call** basis and commit/reveal only above `LARGE_REBALANCE_THRESHOLD`; I still do **not** see a stateful cumulative drift accumulator across repeated sub-threshold rebalances. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads + keeper helper path | ⚠️ **MEDIUM partial defense** | `docs/app.js:212,243` still keeps strict cross-RPC validation only for bootstrap `getGenesisHash`, then intentionally skips runtime quorum checks for normal reads. Keeper helper/preflight paths still include `processed()` probes at `keeper/src/main.rs:510`, `keeper/src/rebalance.rs:1055`, and `keeper/src/utils.rs:1655`. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ **LOW carry-forward** | `docs/index.html:5` still uses **meta-only CSP**, while `docs/app.js:1645` still reconstructs a **browser-embedded devnet faucet keypair**. |

### Blue-Team Immediate Fix Order
1. **B83** — `solana/Cargo.lock` 기준 `quinn-proto` / `rustls-webpki` 체인을 패치 버전으로 올리고, `cargo tree | rg 'quinn-proto|rustls-webpki'` 결과를 findings에 다시 첨부할 것.
2. **B45** — `security/audit-attestation.json` 을 생성해 **감사 대상 커밋 / 배포 대상 바이너리 / 프로그램 ID / 감사 보고서 해시** 를 한 파일로 결속할 것.
3. **A75** — `update_oracle()` 수동 경로에도 `validate_spot_vs_twap()` 급의 **spot↔TWAP 편차 상한** 을 강제하고, keeper manual fallback 진입 시 별도 rate-limit / quorum evidence를 남길 것.
4. **A43** — 단일 호출 한도 외에 **rolling-window cumulative turnover accumulator** 를 추가해 연속 sub-threshold rebalances를 차단할 것.
5. **D27/D26** — 대시보드에서 **런타임 다중 RPC quorum 재검증** 을 기본값으로 켜고, **브라우저 내 faucet keypair 내장** 을 제거해 서버/ephemeral signer 또는 완전 비활성화로 전환할 것.

### Today's Verdict
- New incidents found: **0 admissible matrix delta**
- New attack vectors added: **0**
- Reinforcements applied: **0**
- New CRITICAL findings: **0**
- Active HIGH findings: **2** — **B83 active-latent**, **B45 carry-forward**
- Focused conclusion: 오늘은 **새 admission 없이 framework advisory와 carry-forward HIGH를 교차검증한 날** 이었습니다. Anchor 2026-05 advisory는 current Microstable live path에 직접 맞닿지 않았고, 실제 우선순위는 여전히 **B83 dependency upgrade 검증** 과 **B45 audit-attestation artifact 도입** 입니다.

## 2026-07-02 Daily Check
### Source Sweep (24h~7d window: 2026-06-25 → 2026-07-02 KST)
- Sources checked: `https://rekt.news/`, `https://hacked.slowmist.io/en/`, `https://immunefi.com/bug-bounty/`, `https://github.com/advisories?query=ecosystem%3Arust+solana`, `https://solana.com/news`, `https://blog.trailofbits.com/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, X/Twitter 검색면, plus current Microstable code / lockfile re-read.
- **Confirmed in-window items**:
  1. `rekt.news` latest public surface is still **SecondFi** (`2026-06-30`), but the mechanism remains an existing **B15 key/signing-secret disclosure** reinforcement, not a fresh vector.
  2. SlowMist latest window remains **Polymarket / Lixir / Yield Yak / SecondFi / Royal.io / Gitcoin / Taiko**; each still maps to already-admitted **D26 / D28 / A7 / A10 / A32 / B15** families rather than a fresh exploit-class delta today.
  3. GitHub Advisory `solana` query still tops out at the **2026-05-13 Anchor advisories**, Solana News shows no newer admission-grade security advisory, OtterSec's **2026-06-18 WebView** research is not incident-grade under this skill's bar, Neodyme's current blog has no new 2026 blockchain exploit write-up, and X/Twitter search did **not** surface a fresh **Solana / Anchor / SPL** exploit-class discovery that changes today's matrix.

### Skill Delta Today
- **0 NEW vectors**
- **0 reinforcements**
- Updated: `SKILL.md`, `docs/microstable-black-team-daily-findings.md`
- Not updated: `references/attack-matrix.md`, `references/solana-specific.md`, `docs/blockchain-security-incidents-comprehensive.md`

### Immediate High-Priority Findings
| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **B83 QUIC fragment-hole liveness kill** | keeper dependency chain | ❌ **HIGH active-latent** | `solana/Cargo.lock:2984` still pins **`quinn-proto 0.11.13`**; `rustls-webpki 0.103.9 / 0.101.7` also remain present. Dependency risk stays live until lockfile upgrade is verified. |
| **B45 audit attestation gap** | all critical paths | ❌ **HIGH carry-forward** | `microstable/security/audit-attestation.json` is still missing in direct filesystem inspection. Audited-commit ↔ deployed-artifact binding remains absent. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ **MEDIUM carry-forward** | `solana/keeper/src/oracle.rs:714-851` still enables external-price manual fallback and submits `ix_update_oracle`, while `solana/programs/microstable/src/lib.rs:671-736` manual `update_oracle` path still does **not** apply the mint-path `validate_spot_vs_twap()` guard used at `lib.rs:997`. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ **MEDIUM carry-forward** | `solana/programs/microstable/src/lib.rs:1571-1604` still enforces turnover on a **single-call** basis and commit/reveal only above `LARGE_REBALANCE_THRESHOLD`; I still do **not** see a stateful cumulative drift accumulator across repeated sub-threshold rebalances. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads + keeper helper path | ⚠️ **MEDIUM partial defense** | `docs/app.js:206-214` keeps strict cross-RPC validation only for bootstrap `getGenesisHash`, then intentionally skips runtime quorum checks for normal reads. Keeper live clients use `confirmed()`, but helper/preflight paths still include `processed()` probes at `keeper/src/utils.rs:1655` and `keeper/src/main.rs:510`. This is not enough to reactivate **B84**, but provider-independent runtime integrity is still incomplete. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ **LOW carry-forward** | `docs/index.html:5` still uses **meta-only CSP**, while `docs/app.js:46,1645` still reconstructs a **browser-embedded devnet faucet keypair**. |

### Blue-Team Immediate Fix Order
1. **B83** — `solana/Cargo.lock` 기준 `quinn-proto` / `rustls-webpki` 체인을 패치 버전으로 올리고, `cargo tree | rg 'quinn-proto|rustls-webpki'` 결과를 findings에 다시 첨부할 것.
2. **B45** — `security/audit-attestation.json` 을 생성해 **감사 대상 커밋 / 배포 대상 바이너리 / 프로그램 ID / 감사 보고서 해시** 를 한 파일로 결속할 것.
3. **A75** — `update_oracle()` 수동 경로에도 `validate_spot_vs_twap()` 급의 **spot↔TWAP 편차 상한** 을 강제하고, keeper manual fallback 진입 시 별도 rate-limit / quorum evidence를 남길 것.
4. **A43** — 단일 호출 한도 외에 **rolling-window cumulative turnover accumulator** 를 추가해 연속 sub-threshold rebalances를 차단할 것.
5. **D27/D26** — 대시보드에서 **런타임 다중 RPC quorum 재검증** 을 기본값으로 켜고, **브라우저 내 faucet keypair 내장** 을 제거해 서버/ephemeral signer 또는 완전 비활성화로 전환할 것.

### Today's Verdict
- New incidents found: **0 admissible matrix delta**
- New attack vectors added: **0**
- Reinforcements applied: **0**
- New CRITICAL findings: **0**
- Active HIGH findings: **2** — **B83 active-latent**, **B45 carry-forward**
- Focused conclusion: 오늘은 **새 admission보다 기존 HIGH의 실증 유지 여부를 다시 확인한 날** 이었습니다. `B84` 는 아직 watchlist 수준에 머물고, 실제 우선순위는 여전히 **B83 dependency upgrade 검증** 과 **B45 audit-attestation artifact 도입** 입니다.

## 2026-07-01 Daily Check
### Source Sweep (24h~7d window: 2026-06-24 → 2026-07-01 KST)
- Sources checked: `https://rekt.news/`, `https://hacked.slowmist.io/en/`, `https://immunefi.com/bug-bounty/`, `https://github.com/advisories?query=ecosystem%3Arust+solana`, `https://solana.com/news`, `https://blog.trailofbits.com/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus current Microstable code / lockfile re-read.
- **Confirmed in-window items**:
  1. `rekt.news` latest public surface now leads with **SecondFi** (`2026-06-30`), but the public mechanism is still an existing **operational key / signing-secret disclosure** class rather than a new Solana / Anchor / SPL exploit-family.
  2. SlowMist latest window includes **Polymarket**, **Lixir**, **Royal.io**, **Yield Yak**, **Gitcoin**, **Taiko**, and **Secret**; each still maps to already-admitted **D26 / D28 / approval-auth / A10 / A32** families rather than a fresh exploit-class delta today.
  3. GitHub Advisory `solana` query page still tops out at the **2026-05-13 Anchor advisories**; Solana current news surface, Trail of Bits, OtterSec, Neodyme, and Immunefi current indexes did **not** surface a fresh **Solana / Anchor / SPL** exploit-class advisory. OtterSec's **2026-06-18 WebView** research is meaningful, but current Microstable reviewed artifacts do **not** expose an embedded mobile wallet WebView / JS bridge lane.

### Skill Delta Today
- **0 NEW vectors**
- **0 reinforcements**
- Updated: `SKILL.md`, `docs/microstable-black-team-daily-findings.md`, `docs/blockchain-security-incidents-comprehensive.md`
- Not updated: `references/attack-matrix.md`, `references/solana-specific.md`

### Immediate High-Priority Findings
| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **B83 QUIC fragment-hole liveness kill** | keeper dependency chain | ❌ **HIGH active-latent** | `solana/Cargo.lock:2984` still pins **`quinn-proto 0.11.13`**; `rustls-webpki 0.103.9 / 0.101.7` also remain present. Dependency risk stays live until lockfile upgrade is verified. |
| **B45 audit attestation gap** | all critical paths | ❌ **HIGH carry-forward** | `microstable/security/audit-attestation.json` is still missing in direct filesystem inspection. Audited-commit ↔ deployed-artifact binding remains absent. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ **MEDIUM carry-forward** | `solana/keeper/src/oracle.rs:753,822` still enables manual fallback and submits `ix_update_oracle`, while `solana/programs/microstable/src/lib.rs:671+` manual `update_oracle` path still does **not** apply the mint-path `validate_spot_vs_twap()` guard used at `lib.rs:997+`. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ **MEDIUM carry-forward** | `solana/programs/microstable/src/lib.rs:1572+` still enforces turnover on a **single-call** basis and commit/reveal only above `LARGE_REBALANCE_THRESHOLD`; I still do **not** see a stateful cumulative drift accumulator across repeated sub-threshold rebalances. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads | ⚠️ **MEDIUM partial defense** | `docs/app.js:209-212` still keeps strict cross-RPC validation only for bootstrap `getGenesisHash`, then intentionally skips runtime quorum checks for normal reads. Wrong-network bootstrap is guarded; runtime provider-independent integrity is still incomplete. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ **LOW carry-forward** | `docs/index.html:5` still uses **meta-only CSP**, while `docs/app.js:46,1645` still reconstructs a **browser-embedded devnet faucet keypair**. |

### Blue-Team Immediate Fix Order
1. **B83** — `solana/Cargo.lock` 기준 `quinn-proto` / `rustls-webpki` 체인을 패치 버전으로 올리고, `cargo tree | rg 'quinn-proto|rustls-webpki'` 결과를 findings에 다시 첨부할 것.
2. **B45** — `security/audit-attestation.json` 을 생성해 **감사 대상 커밋 / 배포 대상 바이너리 / 프로그램 ID / 감사 보고서 해시** 를 한 파일로 결속할 것.
3. **A75** — `update_oracle()` 수동 경로에도 `validate_spot_vs_twap()` 급의 **spot↔TWAP 편차 상한** 을 강제하고, keeper manual fallback 진입 시 별도 rate-limit / quorum evidence를 남길 것.
4. **A43** — 단일 호출 한도 외에 **rolling-window cumulative turnover accumulator** 를 추가해 연속 sub-threshold rebalances를 차단할 것.
5. **D27/D26** — 대시보드에서 **런타임 다중 RPC quorum 재검증** 을 기본값으로 켜고, **브라우저 내 faucet keypair 내장** 을 제거해 서버/ephemeral signer 또는 완전 비활성화로 전환할 것.

### Today's Verdict
- New incidents found: **0 admissible matrix delta**
- New attack vectors added: **0**
- Reinforcements applied: **0**
- New CRITICAL findings: **0**
- Active HIGH findings: **2** — **B83 active-latent**, **B45 carry-forward**
- Focused conclusion: 오늘은 **매트릭스 확장보다 carry-forward HIGH 재확인과 incident timeline backfill** 이 핵심이었습니다. 새 실사고 admission은 없었고, 실제 우선순위는 여전히 **B83 dependency upgrade 검증** 과 **B45 audit-attestation artifact 도입** 입니다.

## 2026-06-29 Daily Check
### Source Sweep (24h~7d window: 2026-06-22 → 2026-06-29 KST)
- Sources checked: `https://rekt.news/`, `https://hacked.slowmist.io/en/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus local `scripts/search-fallback.sh` because `web_search` was unavailable, and current Microstable code / lockfile re-read.
- **Confirmed in-window items**:
  1. `rekt.news` latest public surface is still dominated by already-admitted classes (**Secret / Aztec / Syscoin / Humanity / Gravity**) and does **not** expose a new Solana / Anchor / SPL mechanism beyond the current matrix.
  2. SlowMist latest window remains **Polymarket / Yield Yak / Gitcoin / Taiko / Secret**; each still maps to already-admitted **D26 / D28 / A32** families rather than a fresh exploit-class delta today.
  3. GitHub Advisory `solana` query page, Solana ecosystem security page, Trail of Bits / OtterSec / Neodyme / Immunefi current indexes, and local fallback search did **not** surface a fresh **Solana / Anchor / SPL** exploit-class advisory that changes today's matrix.

### Skill Delta Today
- **0 NEW vectors**
- **0 reinforcements**
- Updated: `SKILL.md`, `docs/microstable-black-team-daily-findings.md`
- Not updated: `references/attack-matrix.md`, `references/solana-specific.md`, `docs/blockchain-security-incidents-comprehensive.md`

### Immediate High-Priority Findings
| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **B83 QUIC fragment-hole liveness kill** | keeper dependency chain | ❌ **HIGH active-latent** | `solana/Cargo.lock:2984` still pins **`quinn-proto 0.11.13`**; `rustls-webpki 0.103.9 / 0.101.7` also remain present. Dependency risk stays live until lockfile upgrade is verified. |
| **B45 audit attestation gap** | all critical paths | ❌ **HIGH carry-forward** | `microstable/security/audit-attestation.json` is still missing. Audited-commit ↔ deployed-artifact binding remains absent. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ **MEDIUM carry-forward** | `solana/keeper/src/oracle.rs:706-709,753,822` still enables manual fallback and submits `ix_update_oracle`, while `solana/programs/microstable/src/lib.rs:671+` manual `update_oracle` path still does **not** apply the mint-path `validate_spot_vs_twap()` guard used at `lib.rs:997+`. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ **MEDIUM carry-forward** | `solana/programs/microstable/src/lib.rs:1572+` still enforces turnover on a **single-call** basis and commit/reveal only above `LARGE_REBALANCE_THRESHOLD`; I still do **not** see a stateful cumulative drift accumulator across repeated sub-threshold rebalances. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads | ⚠️ **MEDIUM partial defense** | `docs/app.js:212+` still keeps strict cross-RPC validation only for bootstrap `getGenesisHash`, then intentionally skips runtime quorum checks for normal reads. Wrong-network bootstrap is guarded; runtime provider-independent integrity is still incomplete. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ **LOW carry-forward** | `docs/index.html:5` still uses **meta-only CSP**, while `docs/app.js:46,1645` still reconstructs a **browser-embedded devnet faucet keypair**. |

### Blue-Team Immediate Fix Order
1. **B83** — `solana/Cargo.lock` 기준 `quinn-proto` / `rustls-webpki` 체인을 패치 버전으로 올리고, `cargo tree | rg 'quinn-proto|rustls-webpki'` 결과를 findings에 다시 첨부할 것.
2. **B45** — `security/audit-attestation.json` 을 생성해 **감사 대상 커밋 / 배포 대상 바이너리 / 프로그램 ID / 감사 보고서 해시** 를 한 파일로 결속할 것.
3. **A75** — `update_oracle()` 수동 경로에도 `validate_spot_vs_twap()` 급의 **spot↔TWAP 편차 상한** 을 강제하고, keeper manual fallback 진입 시 별도 rate-limit / quorum evidence를 남길 것.
4. **A43** — 단일 호출 한도 외에 **rolling-window cumulative turnover accumulator** 를 추가해 연속 sub-threshold rebalances를 차단할 것.
5. **D27/D26** — 대시보드에서 **런타임 다중 RPC quorum 재검증** 을 기본값으로 켜고, **브라우저 내 faucet keypair 내장** 을 제거해 서버/ephemeral signer 또는 완전 비활성화로 전환할 것.

### Today's Verdict
- New incidents found: **0 admissible matrix delta**
- New attack vectors added: **0**
- Reinforcements applied: **0**
- New CRITICAL findings: **0**
- Active HIGH findings: **2** — **B83 active-latent**, **B45 carry-forward**
- Focused conclusion: 오늘은 **매트릭스 확장보다 carry-forward HIGH 재확인** 이 핵심이었습니다. 새 실사고 admission은 없었고, 실제 우선순위는 여전히 **B83 dependency upgrade 검증** 과 **B45 audit-attestation artifact 도입** 입니다.

## 2026-06-28 Daily Check
### Source Sweep (24h~7d window: 2026-06-21 → 2026-06-28 KST)
- Sources checked: `https://rekt.news/`, `https://hacked.slowmist.io/en/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus current Microstable code / lockfile re-read.
- **Confirmed in-window items**:
  1. `rekt.news` latest public surface is still dominated by already-admitted classes (**Secret / Aztec / Syscoin / Humanity / Gravity**) and does **not** expose a new Solana / Anchor / SPL mechanism beyond the current matrix.
  2. SlowMist latest window is still **Polymarket / Yield Yak / Gitcoin / Taiko / Secret**, all of which remain either already-absorbed **D26 / D28 / A32** signals or prior admissions rather than a fresh exploit-class delta today.
  3. GitHub Advisory `solana` query, Solana ecosystem security page, Trail of Bits / OtterSec / Neodyme / Immunefi current indexes did **not** surface a fresh **Solana / Anchor / SPL** exploit-class advisory that changes today's matrix.

### Skill Delta Today
- **0 NEW vectors**
- **0 reinforcements**
- Updated: `SKILL.md`, `docs/microstable-black-team-daily-findings.md`
- Not updated: `references/attack-matrix.md`, `references/solana-specific.md`, `docs/blockchain-security-incidents-comprehensive.md`

### Immediate High-Priority Findings
| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **B83 QUIC fragment-hole liveness kill** | keeper dependency chain | ❌ **HIGH active-latent** | `solana/Cargo.lock:2984-2985` still pins **`quinn-proto 0.11.13`**; `rustls-webpki 0.103.9 / 0.101.7` also still present. Dependency risk remains live until lockfile changes verified. |
| **B45 audit attestation gap** | all critical paths | ❌ **HIGH carry-forward** | `microstable/security/audit-attestation.json` still missing. Audited-commit ↔ deployed-artifact binding remains absent. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ **MEDIUM carry-forward** | `solana/keeper/src/oracle.rs:822+` still submits `ix_update_oracle`, while `solana/programs/microstable/src/lib.rs:671+` manual `update_oracle` path still does **not** apply mint-path `validate_spot_vs_twap()` guard used at `lib.rs:997+`. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ **MEDIUM carry-forward** | `solana/programs/microstable/src/lib.rs:1579+` still enforces turnover on a **single-call** basis and commit/reveal on `LARGE_REBALANCE_THRESHOLD`, but I still do **not** see a stateful cumulative drift accumulator across repeated sub-threshold rebalances. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads | ⚠️ **MEDIUM partial defense** | `docs/app.js:203+` still validates `getGenesisHash` at bootstrap, but runtime path intentionally skips normal-read quorum checks. Wrong-network bootstrap is guarded; provider-independent runtime integrity is still incomplete. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ **LOW carry-forward** | `docs/index.html:5` still uses **meta-only CSP**, while `docs/app.js:46+` still reconstructs a **browser-embedded devnet faucet keypair**. |

### Today's Verdict
- New incidents found: **0 admissible matrix delta**
- New attack vectors added: **0**
- Reinforcements applied: **0**
- New CRITICAL findings: **0**
- Active HIGH findings: **2** — **B83 active-latent**, **B45 carry-forward**
- Focused conclusion: 오늘은 **매트릭스 확장보다 carry-forward HIGH 재확인** 이 핵심이었습니다. 새 실사고 패턴 admission은 없었고, 실제 우선순위는 여전히 **B83 dependency upgrade 검증** 과 **B45 audit-attestation artifact 도입** 입니다.

## 2026-06-27 Daily Check
### Source Sweep (24h~7d window: 2026-06-20 → 2026-06-27 KST)
- Sources checked: `https://rekt.news/secret-network-rekt`, `https://hacked.slowmist.io/en/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus fallback search and current Microstable code / lockfile re-read.
- **Confirmed in-window items**:
  1. **Secret Network / modified CW20-ICS20 fork (public detail 2026-06-26; exploit 2026-06-10)** is an admissible **A32 reinforcement**. Public mechanism is now explicit: **counterfeit chain + fresh permissionless IBC channel + missing source-channel validation + missing channel-balance conservation** → unbacked saToken mint → Axelar-connected escrow drain.
  2. **Polymarket (2026-06-25)** remains an existing **D28 / D26** family signal only. Current public detail is still “third-party vendor compromised, malicious script injected for some users,” which is important operationally but does **not** sharpen a new reusable code-level exploit class beyond already-admitted supply-chain / frontend compromise patterns.
  3. GitHub Advisory `solana` query, Solana security page, Trail of Bits / OtterSec / Neodyme / Immunefi current indexes still did **not** surface fresh **Solana / Anchor / SPL** exploit-class advisory that changes today's matrix.

### Skill Delta Today
- **0 NEW vectors**
- **1 reinforcement**: **A32** (Secret Network fake-chain IBC packet forgery / channel-balance binding failure)
- Updated: `SKILL.md`, `references/attack-matrix.md`, `docs/blockchain-security-incidents-comprehensive.md`, `docs/microstable-black-team-daily-findings.md`
- Not updated: `references/solana-specific.md` (today's admissible delta is cross-chain bridge trust-boundary reinforcement, not Solana-specific)

### Immediate High-Priority Findings
| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A32 bridge message forgery** (Secret fake-chain / channel-provenance variant) | on-chain / keeper cross-chain trust roots | ✅ **NOT ACTIVE today** | Re-read of `solana/programs/microstable/src/lib.rs`, `solana/keeper/src/`, `docs/app.js` shows **no bridge asset-release path**, **no IBC channel admission path**, and **no counterfeit-chain packet acceptance surface**. `keeper/src/hermes.rs` ingests price updates but does **not** credit user assets from cross-chain packets. |
| **B83 QUIC fragment-hole liveness kill** | keeper dependency chain | ❌ **HIGH active-latent** | `solana/Cargo.lock:2984` still pins **`quinn-proto 0.11.13`**; `rustls-webpki 0.103.9 / 0.101.7` also still present. Dependency risk remains live until lockfile changes verified. |
| **B45 audit attestation gap** | all critical paths | ❌ **HIGH carry-forward** | `microstable/security/audit-attestation.json` still missing. Audited-commit ↔ deployed-artifact binding remains absent. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ **MEDIUM carry-forward** | `solana/keeper/src/oracle.rs` still enables manual oracle mode and submits `ix_update_oracle`, while `solana/programs/microstable/src/lib.rs:671+` manual `update_oracle` path still does **not** apply mint-path `validate_spot_vs_twap()` guard used at `lib.rs:997+`. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ **MEDIUM carry-forward** | `solana/programs/microstable/src/lib.rs:1571+` still enforces turnover on a **single-call** basis and commit/reveal on `LARGE_REBALANCE_THRESHOLD`, but I still do **not** see a stateful cumulative drift accumulator across repeated sub-threshold rebalances. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads | ⚠️ **MEDIUM partial defense** | `docs/app.js:203+` still validates `getGenesisHash` at bootstrap, but runtime path intentionally skips normal-read quorum checks. Wrong-network bootstrap is guarded; provider-independent runtime integrity is still incomplete. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ **LOW carry-forward** | `docs/index.html:6,994` still uses **meta-only CSP** and local vendor script load, while `docs/app.js:46,1645` still reconstructs a **browser-embedded devnet faucet keypair**. Secret's exact bridge lane is absent, but web trust surface remains unnecessarily wide. |

### Today's Verdict
- New incidents found: **1 admissible reinforcement only** (**Secret Network → A32**)
- New attack vectors added: **0**
- Reinforcements applied: **1**
- New CRITICAL findings: **0**
- Active HIGH findings: **2** — **B83 active-latent**, **B45 carry-forward**
- Focused conclusion: 오늘 창의 실질 delta는 **A32를 proof/parser 위조에서 fake-chain packet provenance / channel-balance conservation failure까지 더 분명히 확장했다는 점** 입니다. Microstable에는 그 exact bridge lane이 없어서 오늘도 신규 CRITICAL/HIGH는 없고, 실제 우선순위는 여전히 **B83** 와 **B45** 입니다.

## 2026-06-25 Daily Check
### Source Sweep (24h~7d window: 2026-06-18 → 2026-06-25 KST)
- Sources checked: `https://rekt.news/`, `https://hacked.slowmist.io/en/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus fallback search and current Microstable code / lockfile re-read.
- **Confirmed in-window items**:
  1. **Yield Yak / `vote.yieldyak.com` (2026-06-24)** is an admissible **D26 reinforcement**. Public mechanism is explicit: **Eleven Drainer** code on a **brand-trusted voting subdomain**.
  2. **Taiko Bridge (2026-06-21~22)** is an admissible **A32 reinforcement**. Current public mechanism is specific enough: **forged SGX proof → malicious prover registration → fake bridge messages → ERC20 Vault drain**.
  3. GitHub Advisory `solana` query, Solana security page, Trail of Bits / OtterSec / Neodyme / Immunefi current indexes still did **not** surface a fresh **Solana / Anchor / SPL** exploit-class advisory that changes today's matrix.

### Skill Delta Today
- **0 NEW vectors**
- **2 reinforcements**: **D26** (Yield Yak), **A32** (Taiko Bridge SGX-prover registration forgery)
- Updated: `SKILL.md`, `references/attack-matrix.md`, `docs/blockchain-security-incidents-comprehensive.md`, `docs/microstable-black-team-daily-findings.md`
- Not updated: `references/solana-specific.md` (today's delta is cross-chain/frontend reinforcement, not Solana-specific)

### Immediate High-Priority Findings
- **B83 QUIC Out-of-Order Stream Gap Memory Exhaustion** — **HIGH active-latent**
  - Evidence: `solana/Cargo.lock` still contains **`quinn-proto 0.11.13`** and **`rustls-webpki 0.103.9 / 0.101.7`**.
  - Immediate blue-team fix: upgrade Solana client dependency chain until `quinn-proto >= 0.11.15` is verified in lockfile, then re-run keeper startup / oracle cycle verification.
- **B45 Audit Attestation Gap / Post-Audit Deployment Delta** — **HIGH carry-forward**
  - Evidence: `microstable/security/audit-attestation.json` is still absent in direct filesystem inspection.
  - Immediate blue-team fix: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity; fail CI/release on absence or mismatch.

### Microstable Code Sweep (today's changed vectors first)
| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **D26 frontend trust-anchor drift** (Yield Yak reinforcement) | dashboard static client | ⚠️ **LOW carry-forward** | `docs/index.html:6` still relies on a single trusted origin policy, and `docs/app.js:46,1645` still embeds a **devnet faucet keypair** in browser code. Yield Yak confirms that **vote/docs/campaign subdomains** must be treated as signing surface once wallets can connect there. |
| **A32 bridge message forgery** (Taiko SGX-prover variant) | on-chain / keeper cross-chain trust roots | ✅ **NOT ACTIVE today** | Re-read of `solana/programs/microstable/src/lib.rs`, `solana/keeper/src/`, `docs/app.js` shows **no bridge asset-release path**, **no SGX / enclave attestation gate**, and **no prover-registration lane**. `keeper/src/hermes.rs` posts Pyth/Wormhole price updates but does **not** locally admit an attested prover that can authorize value release. |
| **B83 QUIC fragment-hole liveness kill** | keeper dependency chain | ❌ **HIGH active-latent** | `solana/Cargo.lock:2984` still pins **`quinn-proto 0.11.13`**; `rustls-webpki 0.103.9 / 0.101.7` are also still present. Dependency risk remains live until lockfile changes are verified. |
| **B45 audit attestation gap** | all critical paths | ❌ **HIGH carry-forward** | `microstable/security/audit-attestation.json` is still missing. Audited-commit ↔ deployed-artifact binding remains absent. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ **MEDIUM carry-forward** | `solana/keeper/src/oracle.rs` still enables manual oracle mode and submits `ix_update_oracle`, while `solana/programs/microstable/src/lib.rs:671+` manual `update_oracle` path still does **not** apply the mint-path `validate_spot_vs_twap()` anchor used at `lib.rs:997+`. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ **MEDIUM carry-forward** | `solana/programs/microstable/src/lib.rs:1534+` still limits **single-call** turnover but I still do **not** see a stateful cumulative drift accumulator across repeated sub-threshold rebalances. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads | ⚠️ **MEDIUM partial defense** | `docs/app.js:208-212` still keeps strict cross-RPC validation only for `getGenesisHash`, then intentionally skips runtime quorum checks for normal reads. |

### Today's Verdict
- New incidents found: **2 admissible reinforcements only** (**Yield Yak → D26**, **Taiko Bridge → A32**)
- New attack vectors added: **0**
- Reinforcements applied: **2**
- New CRITICAL findings: **0**
- Active HIGH findings: **2** — **B83 active-latent**, **B45 carry-forward**
- Focused conclusion: 오늘 cycle의 핵심은 **새 번호 추가가 아니라 trust boundary의 가장자리 두 곳을 더 날카롭게 만든 것** 이다. **Yield Yak** 은 `main app` 밖의 **brand-trusted subdomain** 도 지갑 서명면이라는 점을, **Taiko** 는 bridge security에서 **message verification 이전의 prover/attestation enrollment** 자체가 이미 인증 경계라는 점을 다시 확인시켰다.

## 2026-06-24 Daily Check
### Source Sweep (24h~7d window: 2026-06-17 → 2026-06-24 KST)
- Sources checked: `https://rekt.news/`, `https://hacked.slowmist.io/en/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus fallback search on Gitcoin frontend attack / Quinn RustSec and current Microstable code re-read.
- **Confirmed in-window items**:
  1. **Gitcoin / `files.gitcoin.co` (2026-06-21)** remained an **existing D26 reinforcement**, not a new vector.
  2. **Aztec Connect**, **Namada Shielded Pools**, **MEV Bot / JaredFromSubway.eth**, **Little Boy Plus** stayed inside already-admitted matrix families during that window.
  3. Current public Solana / Anchor / SPL sources did **not** surface a fresh exploit-class advisory that changed the matrix on that day.

### Skill Delta Today
- **0 NEW vectors**
- **0 reinforcements**
- Updated: `SKILL.md`, `docs/microstable-black-team-daily-findings.md`
- Not updated: `references/attack-matrix.md`, `references/solana-specific.md`, `docs/blockchain-security-incidents-comprehensive.md`

### Immediate High-Priority Findings
- **B83 QUIC Out-of-Order Stream Gap Memory Exhaustion** — **HIGH active-latent** (`quinn-proto 0.11.13` still present)
- **B45 Audit Attestation Gap / Post-Audit Deployment Delta** — **HIGH carry-forward** (`microstable/security/audit-attestation.json` absent)

### Today's Verdict
- New incidents found: **0 admissible matrix delta**
- New attack vectors added: **0**
- Reinforcements applied: **0**
- New CRITICAL findings: **0**
- Active HIGH findings: **2** — **B83 active-latent**, **B45 carry-forward**

## 2026-06-23 Daily Check

### Source Sweep (24h~7d window: 2026-06-16 → 2026-06-23 KST)
- Sources checked: `https://rekt.news/`, `https://hacked.slowmist.io/en/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus raw HTML spot-parse on current feeds and direct current Microstable code re-read
- **Confirmed in-window items**:
  1. **Gitcoin / `files.gitcoin.co` (2026-06-21)** is admissible as **existing D26 reinforcement**, not a new vector. Public mechanism is strong enough: a **trusted Gitcoin subdomain** served malicious **"Eleven drainer"** code, proving the exploit surface is not only the primary dApp hostname but also any brand-trusted web origin that can inherit wallet trust.
  2. **MEV Bot / JaredFromSubway.eth**, **LABUBU/OLPC**, **Little Boy Plus**, **Aztec Connect**, and **Namada** remain already absorbed or insufficient for a fresh admission beyond existing coverage in the current public detail window.
  3. GitHub Advisory `solana` query, Solana security page, Trail of Bits / OtterSec / Neodyme / Immunefi current indexes did **not** surface a fresh **Solana / Anchor / SPL** exploit-class advisory that justifies a new matrix slot or Solana-specific pattern today.

### Skill Delta Today
- **0 NEW vectors**
- **1 reinforcement**: **D26 Frontend XSS/Injection** now explicitly covers **brand-trusted subdomain / static-asset-host compromise** via **Gitcoin `files.gitcoin.co`**
- Updated: `references/attack-matrix.md`, `docs/blockchain-security-incidents-comprehensive.md`, `docs/microstable-black-team-daily-findings.md`, `SKILL.md`
- Not updated: `references/solana-specific.md` (today's admissible delta is web trust-boundary reinforcement, not Solana-specific)

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` still absent in direct filesystem inspection
- **Bypass / abuse path**: reviewed invariants can still be bypassed operationally if unaudited source/artifact deltas ride the normal build/release path without a machine-checkable **audited-commit ↔ deployed-artifact** binding
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch

### Microstable Code Sweep (today's changed vector first)
| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **D26 frontend trust-anchor drift** (Gitcoin reinforcement) | dashboard static client | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6` still uses **meta-only CSP**, `docs/index.html:996` still loads local JS without SRI, and `docs/app.js:46` still embeds a **devnet faucet keypair** in browser code. Current repo does **not** expose Permit2 / spend approvals, so Gitcoin's exact drain lane is **NOT ACTIVE**, but the broader **trusted web-origin = signing surface** lesson remains live. |
| **B45 Audit Attestation Gap** | all critical paths | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` remains absent in direct filesystem inspection. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ MEDIUM CARRY-FORWARD | `solana/keeper/src/oracle.rs:744+` still fetches externally validated prices, enables manual oracle mode, then submits `ix_update_oracle`; on-chain manual path `solana/programs/microstable/src/lib.rs:25852+` still does **not** apply the mint-path `validate_spot_vs_twap()` style anchor before writing. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ MEDIUM CARRY-FORWARD | `solana/programs/microstable/src/lib.rs:1534+` still gates commit/reveal off **single-call turnover** (`WEIGHT_STEP_LIMIT`, `TURNOVER_LIMIT`, `LARGE_REBALANCE_THRESHOLD`), but I still do **not** see a stateful cumulative drift accumulator that would stop many individually legal small moves from composing into a larger unreviewed allocation shift. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads | ⚠️ MEDIUM PARTIAL DEFENSE | `docs/app.js:210+` explicitly keeps strict quorum only for bootstrap `getGenesisHash`, then **skips runtime quorum checks** for normal reads to avoid dashboard false negatives. Wrong-network bootstrap is guarded; provider-independent runtime integrity is still incomplete. |
| **B15 / META-70 signer edge trust** | keeper key storage + quorum discipline | ⚠️ MEDIUM PARTIAL DEFENSE | `solana/keeper/src/utils.rs:320+` securely loads filesystem keys with `O_NOFOLLOW`, and `solana/keeper/src/config.rs:845+` forces three distinct parent directories for blast-radius reduction, but the keeper model is still **host filesystem hot keys**, not HSM/MPC-backed signer isolation. |

### Today's Verdict
- New incidents found: **1 admissible reinforcement only** (**Gitcoin → D26**)
- New attack vectors added: **0**
- Reinforcements applied: **1**
- New CRITICAL findings: **0**
- Active HIGH findings: **1** — **B45 Audit Attestation Gap**
- Focused conclusion: 오늘 창의 실질 delta는 **Gitcoin이 D26를 "메인 도메인" 에서 "브랜드 신뢰를 상속받는 모든 서브도메인" 으로 확장했다는 점** 이다. Microstable은 그 exact drain lane은 없지만, **meta-only CSP / SRI 부재 / browser-embedded faucet keypair** 때문에 frontend trust surface는 여전히 깨끗하게 닫히지 않았다.

## 2026-06-21 Daily Check

### Source Sweep (24h~7d window: 2026-06-14 to 2026-06-21 KST)
- Sources checked: `https://rekt.news/`, `https://hacked.slowmist.io/en/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus fallback search attempts and direct current Microstable code re-read
- **Confirmed in-window items**:
  1. **Namada Shielded Pools (2026-06-19)** is **not admissible yet** as a new matrix delta. SlowMist currently gives a reusable headline — **IBC Transfer Logic Exploit + stale indexer vs live RPC divergence** — but not enough code-level boundary detail to split it cleanly beyond existing **A125 / META-70** families.
  2. **Aztec Connect (2026-06-14)** remains already absorbed as **A134**; rekt’s current front page still describes the same core mechanism: **proof-valid / settlement-invalid transaction-set mismatch**.
  3. **Humanity Protocol** and **Gravity Bridge** remain important live references, but today’s window did **not** reveal a fresh code-level mechanism beyond already-admitted **B15 / A125 / META-70** coverage.
  4. Solana Foundation’s **STRIDE / SIRN** page is a defensive ecosystem update, not a new exploit primitive.
  5. OtterSec’s **`The Goldmine of Insecure WebView Integrations`** (`2026-06-18`) is a meaningful new research signal, but current Microstable reviewed surfaces do **not** expose an embedded mobile wallet WebView / JS bridge lane, so I did **not** admit a new vector today.

### Skill Delta Today
- **0 NEW vectors**
- **0 reinforcements**
- Updated: `SKILL.md`, `docs/microstable-black-team-daily-findings.md`
- Not updated: `references/attack-matrix.md`, `references/solana-specific.md`, `docs/blockchain-security-incidents-comprehensive.md` (no admissible new code-level mechanism today)

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent
- **Bypass / abuse path**: reviewed invariants can still be bypassed operationally if unaudited source or artifact deltas ride the normal build/release path with no machine-checkable audited-commit ↔ deployed-artifact binding
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch

### Microstable Code Sweep (today's revalidated vectors first)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A134 validity-proof / settlement-scope mismatch** | on-chain settlement / batch / proof path | ✅ NOT ACTIVE | Direct re-read of `solana/programs/microstable/src/lib.rs`, `solana/keeper/src/`, and `docs/app.js` still shows **no zk proof-backed settlement subset executor**, no `processed_rows == proven_rows == credited_rows` style lane, and no bridge/export release path where proof scope can diverge from credited scope. |
| **B45 Audit Attestation Gap** | all critical paths | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` remains absent in direct filesystem inspection. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ MEDIUM CARRY-FORWARD | `solana/keeper/src/oracle.rs:742-855` still fetches external prices, enables manual oracle mode, and submits `ix_update_oracle`; the on-chain manual write path at `solana/programs/microstable/src/lib.rs:680-735` still lacks the `validate_spot_vs_twap()` guard used in the mint path at `solana/programs/microstable/src/lib.rs:979-980`. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ MEDIUM CARRY-FORWARD | `solana/programs/microstable/src/lib.rs:1571-1595` still escalates only **single-call** turnover into commit/reveal. I still do **not** see a stateful cumulative drift accumulator that would stop many individually legal small moves from composing into a larger unreviewed allocation shift. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads | ⚠️ MEDIUM PARTIAL DEFENSE | `docs/app.js:208-212` still limits strict runtime cross-checking to `getGenesisHash`, and the dashboard continues on one selected `Connection` for most live reads after bootstrap. Wrong-network bootstrap is guarded; provider-independent runtime integrity is still incomplete. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6,994-996` still keeps meta-only CSP and unsafeguarded local scripts, while `docs/app.js:43-49,1645` still reconstructs a devnet faucet signer in browser code. Devnet-only scope lowers severity, but the trust boundary remains client-side. |

### Today's Verdict
- New incidents found: **0 admissible for matrix change**
- New attack vectors added: **0**
- Reinforcements applied: **0**
- New CRITICAL findings: **0**
- Active HIGH findings: **1** — **B45 Audit Attestation Gap**
- Focused conclusion: 오늘 창은 **새 admission 없이 기존 실전 벡터를 재검증한 날** 이다. Microstable은 Aztec류 **proof-scope mismatch lane** 은 현재 공개 코드 기준으로 보이지 않지만, **B45 HIGH**, **A75 MEDIUM**, **A43 MEDIUM**, **D27 MEDIUM**, **D26 LOW** 는 그대로 남아 있다.

---

## 2026-06-15 Daily Check

### Source Sweep (24h~7d window: 2026-06-08 to 2026-06-15 KST)
- Sources checked: `https://hacked.slowmist.io/en/`, `https://rekt.news/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus fallback search and direct current Microstable code re-read
- **Confirmed in-window items**:
  1. fallback search over the current Solana exploit window returned **no new 24h~7d incident** with a reusable code-level mechanism beyond what the matrix already covers.
  2. GitHub / RustSec revalidation of **`GHSA-c6rc-8jpp-2fgc` / `RUSTSEC-2026-0144`** and **`GHSA-429q-fhh4-r6hj` / `RUSTSEC-2026-0146`** confirmed they are already admitted as **A123** and **A124**; they do **not** create a new daily matrix delta today.
  3. Trail of Bits / OtterSec / Neodyme / Immunefi rechecks did **not** surface a fresh Solana / Anchor / SPL exploit-class write-up in the current window that would justify a new vector or reinforcement.

### Skill Delta Today
- **0 NEW vectors**
- **0 reinforcements**
- Updated: `docs/microstable-black-team-daily-findings.md`, `SKILL.md`
- Not updated: `references/attack-matrix.md`, `references/solana-specific.md`, `docs/blockchain-security-incidents-comprehensive.md` (no admissible new mechanism today)

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent
- **Bypass / abuse path**: reviewed invariants can still be bypassed operationally if unaudited source or artifact deltas ride the normal build/release path with no machine-checkable audited-commit ↔ deployed-artifact binding
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch

### Microstable Code Sweep (today's revalidated vectors first)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A123 Anchor `Program<'info, System>` identity collapse** | on-chain `system_program` call-sites + Anchor version pin | ✅ NOT AFFECTED | `solana/programs/microstable/Cargo.toml:24` still pins `anchor-lang = 0.31.1`, while the admitted bug affects Anchor `1.0.0/1.0.1`. The vulnerable shape exists at `solana/programs/microstable/src/lib.rs:2129,2196,2334,2429,2624,2995`, but current dependency state keeps this lane inactive today. |
| **A124 Anchor `InterfaceAccount` cross-type substitution** | on-chain + keeper interface-wrapper usage | ✅ NOT ACTIVE | Direct repo scan still shows **no `InterfaceAccount` usage** in `solana/programs/microstable/src/lib.rs` or `solana/keeper/src/`, so the admitted Anchor RC bug has no live attachment point in current Microstable code. |
| **B45 Audit Attestation Gap** | all critical paths | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` remains absent in direct filesystem inspection. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ MEDIUM CARRY-FORWARD | `solana/keeper/src/oracle.rs:735-822` still fetches off-chain validated prices, enables manual oracle mode, then sends `ix_update_oracle`. The on-chain manual path `solana/programs/microstable/src/lib.rs:671-760` still does **not** call `validate_spot_vs_twap()`, unlike the Pyth path at `solana/programs/microstable/src/lib.rs:942-1000`. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ MEDIUM CARRY-FORWARD | `solana/programs/microstable/src/lib.rs:1538-1588` still escalates only **large single-call** turnover into commit/reveal. I still do **not** see a stateful cumulative drift accumulator that would stop many individually legal small moves from composing into a larger unreviewed allocation shift. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6` is still meta-only CSP, `docs/index.html:994-996` still loads scripts without SRI, and `docs/app.js:46,1645` still ships the devnet faucet keypair into browser code. |

### Today's Verdict
- New incidents found: **0 admissible for matrix change**
- New attack vectors added: **0**
- Reinforcements applied: **0**
- New CRITICAL findings: **0**
- Active HIGH findings: **1** — **B45 Audit Attestation Gap**
- Focused conclusion: 오늘 창은 **새 admission 없이 기존 A123/A124를 다시 검증한 날** 이었다. Microstable은 현재 **Anchor 0.31.1 + no `InterfaceAccount` usage** 덕분에 그 두 framework-class bug에는 직접 노출되지 않지만, **B45 HIGH**, **A75 MEDIUM**, **A43 MEDIUM**, **D26 LOW** 는 그대로 남아 있다.

---

## 2026-06-12 Daily Check

### Source Sweep (24h~7d window: 2026-06-05 to 2026-06-12 KST)
- Sources checked: `https://hacked.slowmist.io/en/`, `https://rekt.news/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://blog.trailofbits.com/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus direct current Microstable code re-read
- **Confirmed in-window items**:
  1. **Raydium (2026-06-10)** is admissible as an **A6 Account Substitution (Solana) reinforcement**, not a new vector. SlowMist's public mechanism summary is specific: deprecated AMM V3 withdraw logic accepted an attacker-controlled **fake LP mint** because **LP mint identity was not rebound to the pool state**, letting the attacker bypass proportion checks and drain five inactive pools.
  2. **NovaBox (2026-06-09)** is admissible as an **A10 Logic Bug reinforcement**, not a new vector. The reusable bug is precise enough: **dividends were distributed before deposit/withdraw balance state updated**, so the attacker mixed an old reward snapshot with a new capital state and extracted **phantom dividends**.
  3. rekt's current front page sharpened **Syscoin / Gravity Bridge / TESSERA** narrative context but did **not** expose a new code-mechanism cut beyond already-admitted **A125 / B15** families.
  4. GitHub Advisory `solana` query and Trail of Bits / OtterSec / Neodyme / Immunefi rechecks did **not** surface a fresh **Solana / Anchor / SPL** exploit-class advisory requiring another matrix delta today.

### Skill Delta Today
- **0 NEW vectors**
- **2 reinforcements**: **A6**, **A10**
- Updated: `references/attack-matrix.md`, `references/solana-specific.md`, `docs/blockchain-security-incidents-comprehensive.md`, `docs/microstable-black-team-daily-findings.md`, and `SKILL.md`

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent
- **Bypass / abuse path**: reviewed invariants can still be bypassed operationally if unaudited source or artifact deltas ride the normal build/release path with no machine-checkable audited-commit ↔ deployed-artifact binding
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch

### Microstable Code Sweep (today's reinforced vectors first)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A6 account substitution / fake LP mint** (Raydium reinforcement) | on-chain mint / vault binding / token-account identity | ✅ NOT ACTIVE | `solana/programs/microstable/src/lib.rs:1067-1114` still re-binds the selected `collateral_mint`, canonical user ATA, and canonical protocol vault ATA before `token::transfer_checked`. Repo scan did **not** find any LP mint, AMM pool-share, or withdraw-by-share path where an attacker-supplied mint could inherit pool semantics. |
| **A10 reward-ordering phantom dividends** (NovaBox reinforcement) | on-chain reward / dividend / share-accounting paths | ✅ NOT ACTIVE | Repo scan across `solana/programs/microstable/src/lib.rs`, `solana/keeper/src/`, and `docs/app.js` did **not** reveal a dividend/reward-distribution mechanism that snapshots entitlement before deposit/withdraw balance updates. The closest path, `solana/programs/microstable/src/lib.rs:636-665` `claim_stake()`, is a fixed escrow release that zeroes `record.stake` after exact lamport transfer rather than proportional reward math. |
| **B45 Audit Attestation Gap** | all critical paths | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` remains absent in direct filesystem inspection. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ MEDIUM CARRY-FORWARD | `solana/keeper/src/price_feed.rs:27-69` still cross-validates external prices within **50 bps**, and `solana/keeper/src/oracle.rs:744-873` still enables manual oracle mode then submits `ix_update_oracle`. I still do **not** see an explicit keeper-side max-drift clamp versus the last trusted on-chain anchor / TWAP before those writes. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ MEDIUM CARRY-FORWARD | `solana/programs/microstable/src/lib.rs:1534-1605` still escalates large **single-call** turnover with commit/reveal, but I still do **not** see a stateful cumulative drift accumulator that would stop many individually legal small moves from composing into a larger unreviewed shift. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads | ⚠️ MEDIUM PARTIAL DEFENSE | `docs/app.js:208-212` still restricts strict runtime cross-check semantics to `getGenesisHash`, and `docs/app.js:1275` still binds the dashboard to one selected `Connection` for live reads after bootstrap. Wrong-network bootstrap is guarded, but provider-independent runtime integrity is still incomplete. |
| **B15 / META-70 signer edge trust** | keeper key storage + quorum discipline | ⚠️ MEDIUM PARTIAL DEFENSE | `solana/keeper/src/utils.rs:330-376` still rejects duplicate keeper keypairs and enforces `O_NOFOLLOW`, while on-chain `solana/programs/microstable/src/lib.rs:3380-3401` still requires 2-of-3 keeper quorum. But the signer model is still **host filesystem hot key**, not HSM/MPC-backed. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6` is still meta-only CSP, and `docs/app.js:46,1645` still ships the devnet faucet keypair in browser code. Devnet-only scope lowers severity, but the trust boundary remains in a static client. |

### Today's Verdict
- New incidents found: **2 admissible as reinforcements only**
- New attack vectors added: **0**
- Reinforcements applied: **2** (**A6**, **A10**)
- New CRITICAL findings: **0**
- Active HIGH findings: **1** — **B45 Audit Attestation Gap**
- Focused conclusion: 오늘 창은 **새 번호 추가보다 Solana LP mint identity와 reward-ordering invariants를 더 날카롭게 만드는 날** 이었다. Microstable은 Raydium류 **fake LP mint / proportion-check bypass lane** 과 NovaBox류 **reward-before-balance-update lane** 을 현재 공개 코드 기준으로 직접 노출하지 않지만, **`/security/audit-attestation.json` 부재**, **manual oracle anchor-relative drift clamp 부재**, **runtime RPC quorum 생략**, **hot-key keeper trust** 는 계속 남아 있다.

---

## 2026-06-08 Daily Check

### Source Sweep (24h~7d window: 2026-06-01 to 2026-06-08 KST)
- Sources checked: `https://hacked.slowmist.io/en/`, `https://rekt.news/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus direct current Microstable code re-read
- **Confirmed in-window items**:
  1. **ATM (2026-06-04)** is admissible as an **A91 reinforcement**, not a new vector. SlowMist's public mechanism summary is specific enough to preserve the reusable primitive: a custom `transferFrom()` auto-swapped roughly **20%** of transferred amounts into **BSC-USD**, so attacker-triggered transfer side effects became a liquidity-drain primitive.
  2. **BYToken (2026-06-04)** is admissible as an **A107 reinforcement**, not a new vector. The public mechanism is specific: a public `triggerAutoBurn()` burned roughly **67.8 quadrillion BY directly from the BY/WBNB pair** and then called `pair.sync()`, canonizing manipulated reserves before the attacker sold into the skew.
  3. **ApeBond (2026-06-03)** is admissible as an **A10 Logic Bug reinforcement**, not a new vector. The public helper path remained permissionless, and the reusable bug is **duplicate identifier acceptance in a batch migration path**, causing one source position to be counted multiple times.
  4. GitHub Advisory `solana` query, Solana security page, Trail of Bits / OtterSec / Neodyme / Immunefi rechecks did **not** surface a fresh **Solana / Anchor / SPL** exploit-class advisory requiring another matrix delta today.

### Skill Delta Today
- **0 NEW vectors**
- **3 reinforcements**: **A10**, **A91**, **A107**
- Updated: `references/attack-matrix.md`, `docs/blockchain-security-incidents-comprehensive.md`, `docs/microstable-black-team-daily-findings.md`, and `SKILL.md`
- Not updated: `references/solana-specific.md` (today's admissible deltas are BSC/EVM-centric, not Solana-specific)

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent
- **Bypass / abuse path**: reviewed invariants can still be bypassed operationally if unaudited source or artifact deltas ride the normal build/release path with no machine-checkable audited-commit ↔ deployed-artifact binding
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch

### Microstable Code Sweep (today's reinforced vectors first)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A91 transfer-hook reserve manipulation** (ATM reinforcement) | on-chain mint / redeem / reserve accounting | ✅ NOT ACTIVE | `solana/programs/microstable/src/lib.rs:904-1206` binds mint to canonical ATAs and direct `token::transfer_checked`, and `lib.rs:1208-1499` binds redeem to canonical ATAs plus direct `token::burn`. I did **not** find token-side transfer hooks, AMM pair reserve caching, or `sync()`-style reserve acceptance. |
| **A107 out-of-band LP balance mutation + `sync()`** (BYToken reinforcement) | on-chain rebalance / liquidity integration surface | ✅ NOT ACTIVE | `solana/programs/microstable/src/lib.rs:1534-1605` mutates only protocol weights with turnover / commit-reveal controls. There is still **no live AMM pool integration**, no pair-held inventory mutation path, and no reserve-serialization primitive analogous to `pair.sync()`. |
| **A10 duplicate-identifier batch inflation** (ApeBond reinforcement) | quorum / identifier aggregation paths | ✅ NOT ACTIVE | `solana/programs/microstable/src/lib.rs:153,3362-3375` still reject default / duplicate keeper keys, `solana/keeper/src/config.rs:434-445` still requires exactly three keeper key paths, and direct code read did **not** reveal a permissionless batch list where duplicate IDs are aggregated into mint / lock / claim value. |
| **META-71 Terminal-State / Sentinel Admissibility Gap** | on-chain owner/auth state | ✅ NOT ACTIVE | The prior sentinel watch remains closed: `solana/programs/microstable/src/lib.rs:2360-2364` still re-binds `user_position.owner == user.key()` under PDA seeds, so I still do **not** see failed auth collapsing into a default sentinel equality path. |
| **B45 Audit Attestation Gap** | all critical paths | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` remains absent in direct filesystem inspection. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ MEDIUM CARRY-FORWARD | `solana/keeper/src/price_feed.rs:29-69` cross-validates CoinGecko/Binance with a **50 bps** source-deviation gate, and `solana/keeper/src/oracle.rs:716-875` still enables manual oracle mode then submits `ix_update_oracle`. I still do **not** see an explicit keeper-side max-drift clamp versus the last trusted on-chain anchor / TWAP before those writes. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ MEDIUM CARRY-FORWARD | `solana/programs/microstable/src/lib.rs:1534-1605` still escalates large **single-call** turnover with commit/reveal, but I still do **not** see a stateful cumulative drift accumulator that would stop many individually legal small moves from composing into a larger unreviewed shift. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads | ⚠️ MEDIUM PARTIAL DEFENSE | `docs/app.js:212` still restricts strict runtime cross-check semantics to `getGenesisHash`, and `docs/app.js:1275` still binds the dashboard to one selected `Connection` for live reads after bootstrap. Wrong-network bootstrap is guarded, but provider-independent runtime integrity is still incomplete. |
| **B15 / META-70 signer edge trust** | keeper key storage + quorum discipline | ⚠️ MEDIUM PARTIAL DEFENSE | `solana/keeper/src/config.rs:416-434` still forces distinct primary/secondary RPC hosts and exactly three keeper keys, while `solana/keeper/src/utils.rs:376-421` still enforce `O_NOFOLLOW`, restrictive file modes, and owner checks. But the signer model is still **host filesystem hot key**, not HSM/MPC-backed. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6` is still meta-only CSP, and `docs/app.js:46` still ships the devnet faucet keypair in browser code. Devnet-only scope lowers severity, but the trust boundary remains in a static client. |

### Today's Verdict
- New incidents found: **3 admissible as reinforcements only**
- New attack vectors added: **0**
- Reinforcements applied: **3** (**A10**, **A91**, **A107**)
- New CRITICAL findings: **0**
- Active HIGH findings: **1** — **B45 Audit Attestation Gap**
- Focused conclusion: 오늘 창은 **새 번호 추가보다 기존 실전 벡터를 더 날카롭게 만드는 날** 이었다. Microstable은 ATM/BYToken류 **AMM reserve-desync lane** 과 ApeBond류 **duplicate-ID inflation lane** 을 현재 공개 코드 기준으로 직접 노출하지 않지만, **`/security/audit-attestation.json` 부재**, **manual oracle anchor-relative drift clamp 부재**, **runtime RPC quorum 생략**, **hot-key keeper trust** 는 계속 남아 있다.

---

## 2026-06-03 Daily Check

### Source Sweep (24h~7d window: 2026-05-27 to 2026-06-03 KST)
- Sources checked: `https://hacked.slowmist.io/en/`, `https://rekt.news/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus direct `web_fetch` cross-read of Anchor public PR **#4603** / **#4617** and fresh Microstable code re-read
- **Confirmed in-window items**:
  1. 오늘 창에서는 **새 incident-driven named vector admission은 없음**. SlowMist live window의 **Fluid / Gravity Bridge / Alephium Bridge / Gnosis Pay** 는 모두 `approver key / trusted peer / backend / delay module` 류의 **edge authority object** 가 계속 사고 중심임을 재확인했고, 이는 **META-70 Node-Audit / Edge-Semantics Gap** 강화 근거다.
  2. **Anchor PR #4617** 는 optional CPI `None` 가 program-id sentinel meta로 encode될 수 있음을 보여줘, **absence가 live-looking identity representation과 같은 값 공간을 공유하면 special-case가 바로 security boundary가 된다** 는 점에서 **META-71 Terminal-State / Sentinel Admissibility Gap** 을 Solana framework 층까지 강화했다.
  3. **Anchor PR #4603** 는 shorter serialized writeback 후 tail scrub을 추가하며, **logical shrink/delete와 raw-byte zeroization은 분리된 문제** 임을 공개적으로 확인했다. 이는 기존 **A128 Serialized Shrink-Tail Ghost Bytes** 를 강화한다.
  4. GitHub Advisory `solana` query, Solana security page, Trail of Bits / OtterSec / Neodyme / Immunefi recheck에서는 **새 Solana / Anchor / SPL exploit-class advisory** 로 즉시 새 vector를 분리할 만큼의 추가 메커니즘은 확인되지 않았다.

### Skill Delta Today
- **0 NEW vectors**
- **3 reinforcements**: **META-70**, **META-71**, **A128**
- Updated: `references/attack-matrix.md`, `references/solana-specific.md`, `docs/microstable-black-team-daily-findings.md`, and `SKILL.md`
- Not updated: `docs/blockchain-security-incidents-comprehensive.md` (오늘 창에서는 기존 incident timeline을 넘어서는 신규 incident admission 없음)

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent
- **Bypass / abuse path**: reviewed invariants can still be bypassed operationally if unaudited source or artifact deltas ride the normal build/release path with no machine-checkable audited-commit ↔ deployed-artifact binding
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch

### Microstable Code Sweep (today's reinforced vectors first)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **META-71 Terminal-State / Sentinel Admissibility Gap** | on-chain owner/auth state | ✅ NOT ACTIVE | `solana/programs/microstable/src/lib.rs:1179-1188` 의 `Pubkey::default()` 는 empty `user_position` bootstrap sentinel에 한정되고, 실제 privileged use는 `seeds = [b"user_position", user.key().as_ref()]` + `constraint = user_position.owner == user.key()` (`lib.rs:2360-2364`) 로 다시 묶인다. failed auth가 sentinel equality로 붕괴하는 lane은 못 찾았다. |
| **A128 Serialized Shrink-Tail Ghost Bytes** | account writeback surface | ✅ NOT ACTIVE TODAY | `solana/programs/microstable/src/lib.rs:3018-3031` 의 `write_anchor_account()` 자체는 tail scrub을 하지 않지만, 현재 reviewed state는 fixed-width account 위주이고 repo-wide scan에서 Anchor `SerializedAccount` shrink path나 variable-length migration state를 확인하지 못했다. 즉시 exploitable ghost-byte surface는 보이지 않는다. |
| **META-70 Node-Audit / Edge-Semantics Gap** | keeper signer / trusted edge object | ⚠️ MEDIUM PARTIAL DEFENSE | `keeper/src/config.rs:434-442,845-852` 는 3개 keeper key + 서로 다른 parent dir를 강제하고, `keeper/src/utils.rs:376-421` 는 `O_NOFOLLOW` 와 restrictive file mode를 강제한다. 다만 signer가 아직 host filesystem hot key라서 Gravity/Stake DAO류 signer compromise를 완전히 닫지는 못한다. |
| **B45 Audit Attestation Gap** | all critical paths | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` remains absent in direct filesystem inspection. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads | ⚠️ MEDIUM PARTIAL DEFENSE | `docs/app.js:209-212,243-262` 는 bootstrap 단계에서만 `getGenesisHash` cross-check를 유지하고, runtime quorum은 의도적으로 끈다. `docs/index.html:6` / `docs/app.js:3-6` 의 allowlisted endpoints는 도움이 되지만 provider-independent runtime integrity는 아직 부족하다. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ MEDIUM CARRY-FORWARD | `keeper/src/price_feed.rs:165-185` 는 외부 두 소스의 상호편차만 제한하고, `keeper/src/oracle.rs:744-875` 는 manual oracle mode를 켠 뒤 validated price를 바로 `ix_update_oracle` 로 보낸다. 마지막 trusted on-chain anchor/TWAP 대비 keeper-side max-drift clamp는 아직 안 보인다. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ MEDIUM CARRY-FORWARD | `lib.rs:1540-1592` 는 step/turnover/commit-reveal로 **single-call** large move를 잘 막지만, 여러 번의 individually legal small move를 epoch/window 단위로 누적 추적하는 accumulator는 여전히 없다. |
| **A115 constrained-CA / allowlisted-host impersonation** | keeper TLS dependency lane | ⚠️ MEDIUM ACTIVE-LATENT | `solana/Cargo.lock:3303,3316,3357,7164` still resolve **`rustls-webpki 0.101.7`** and **`0.103.9`**. Provenance controls help, but the dependency trust-floor carry-forward remains unresolved. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6` is still meta-only CSP, and `docs/app.js:1489-1508` keeps devnet faucet behavior in browser code. Devnet-only scope lowers severity, but the trust boundary still lives in a static client. |

### Today's Verdict
- New incidents found: **0 admissible for new vector formalization**
- New attack vectors added: **0**
- Reinforcements applied: **3** (**META-70**, **META-71**, **A128**)
- New CRITICAL findings: **0**
- Active HIGH findings: **1** — **B45 Audit Attestation Gap**
- Focused conclusion: 오늘 창은 **새 패턴 추가보다 기존 구조의 sharpen** 이 핵심이었다. Microstable은 Anchor sentinel/tail-scrub 계열의 active exploit lane은 아직 보이지 않았지만, **audit-attestation 부재**, **manual oracle anchor-relative drift clamp 부재**, **runtime RPC quorum 생략**, **hot-key keeper trust** 는 계속 남아 있다.

---

## 2026-06-01 Daily Check

### Source Sweep (24h~7d window: 2026-05-25 to 2026-06-01 KST)
- Sources checked: `https://hacked.slowmist.io/en/`, `https://rekt.news/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus direct Microstable code re-read
- **Confirmed in-window items**:
  1. **MoneyMon (2026-05-29)** and **ONTR (2026-05-28)** are now admissible as a **new A129 vector**: both expose the narrower reusable primitive where a **null / zero-authority sentinel remains a valid auth comparison target**, so failed auth collapses into apparent success.
  2. **WUSD.fi / GLOVE (2026-05-25)** is admissible as a **C24 Sybil Attack reinforcement**, not a new vector: the public mechanism is specifically **per-address reward gating broken by EIP-7702 helper rotation + flash-loan-funded address cycling**.
  3. GitHub / Solana / Trail-of-Bits / OtterSec / Neodyme / Immunefi rechecks did **not** surface a fresh **Solana / Anchor / SPL** code-mechanism advisory requiring another matrix delta today.

### Skill Delta Today
- **1 NEW vector**: **A129 Null-Authority Sentinel / Zero-Address Signature Truthiness Collapse**
- **1 reinforcement**: **C24 Sybil Attack** now explicitly covers **per-address incentive collapse under EIP-7702 helper rotation** via **WUSD.fi / GLOVE**
- Updated: `references/attack-matrix.md`, `docs/blockchain-security-incidents-comprehensive.md`, `docs/microstable-black-team-daily-findings.md`, and `SKILL.md`
- Not updated: `references/solana-specific.md` (today's admitted delta is EVM auth/incentive-centric, not Solana-specific)

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent
- **Bypass / abuse path**: reviewed invariants can still be bypassed operationally if unaudited source or artifact deltas ride the normal build/release path with no machine-checkable audited-commit ↔ deployed-artifact binding
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch

### Microstable Code Sweep (today's changed vectors first)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A129 Null-Authority Sentinel / Zero-Address Signature Truthiness Collapse** | on-chain mint/redeem and keeper authority paths | ✅ NOT ACTIVE | `solana/programs/microstable/src/lib.rs:1058-1123,1281-1360` keeps user asset movement bound to canonical ATA checks plus explicit signer-owned token authorities, and reviewed keeper paths do **not** expose an EVM-style zero-address authority sentinel or invalid-signature acceptance lane. I did **not** find a path where failed auth could collapse into a privileged null sentinel. |
| **C24 Sybil Attack** (WUSD.fi / GLOVE reinforcement) | dashboard / faucet / reward-like surfaces | ✅ NOT ACTIVE | Current Microstable reviewed paths do **not** expose per-address reward farming, `<threshold per fresh address>` emissions, or helper-contract-delegated incentive claims. `docs/index.html` / `docs/app.js` still expose devnet faucet UX, but that is explicit demo funding rather than economically scarce reward logic. |
| **B45 Audit Attestation Gap** | all critical paths | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` remains absent in direct filesystem inspection. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard + keeper runtime reads | ⚠️ MEDIUM PARTIAL DEFENSE | `docs/app.js` still keeps strict cross-RPC validation concentrated around bootstrap/network identity, while keeper-side controls improve endpoint hygiene without full provider-independent runtime quorum. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ MEDIUM CARRY-FORWARD | `solana/keeper/src/oracle.rs:735-875` still enables manual oracle mode and sends fallback writes, but I still do **not** see an explicit keeper-side max-drift clamp versus the last trusted on-chain anchor / TWAP before those writes. |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` rebalance admission logic | ⚠️ MEDIUM CARRY-FORWARD | `solana/programs/microstable/src/lib.rs:1571-1605` still escalates commit/reveal by **single-call turnover**, and I still do **not** see a stateful cumulative drift accumulator that would stop many individually legal sub-threshold moves from composing into a larger unreviewed shift. |
| **A115 constrained-CA / allowlisted-host impersonation** | keeper TLS dependency lane | ⚠️ MEDIUM ACTIVE-LATENT | `solana/Cargo.lock` still resolves **`rustls-webpki 0.101.7`** and **`0.103.9`**. Provenance controls help, but the dependency trust-floor carry-forward remains unresolved. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6` still relies on meta-only CSP, and `docs/app.js:43-49,1489-1508` still keep devnet faucet signer behavior in browser code. |

### Today's Verdict
- New incidents found: **2 admissible for new vector formalization + 1 admissible reinforcement**
- New attack vectors added: **1** (**A129**)
- Reinforcements applied: **1** (**C24**, WUSD.fi / GLOVE)
- New CRITICAL findings: **0**
- Active HIGH findings: **1** — **B45 Audit Attestation Gap**
- Focused conclusion: today’s public window did justify a real matrix delta — **A129** separates **null-authority sentinel truthiness collapse** from generic access-control/signature bugs. But on direct code/path evidence, current Microstable still does **not** expose that lane. The only reconfirmed **HIGH** remains the audit-attestation continuity gap.

## 2026-05-31 Daily Check

### Source Sweep (24h~7d window: 2026-05-24 to 2026-05-31 KST)
- Sources checked: `https://hacked.slowmist.io/en/`, `https://rekt.news/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, and local Microstable code re-read
- **Confirmed in-window items**:
  1. **Gravity Bridge (2026-05-30)** is admissible only as an **existing B15 Key Compromise reinforcement**, not a new vector. The public mechanism summary is already explainable as **bridge-recognized contract/signing authority compromise → authorized-looking asset release/drain**.
  2. **MoneyMon (2026-05-29)** is directionally useful, but for this skill it remains an **already-absorbed A4/A7 family** case rather than a clean new named-vector delta. The visible mechanism is **zero-address admin state + invalid-signature acceptance**, which is specific, but not strong enough yet to justify a new slot beyond the current access-control / signature-validation matrix.
  3. **Superfortune (2026-05-27)** remains **NOT ADMISSIBLE YET** for matrix editing today. The public wording still says recipient-address alteration / multisig address tampering, but I still do not have a sufficiently reusable mechanism cut separating **address poisoning, signer UX compromise, or transaction-construction tampering**.
  4. GitHub / Solana / Trail-of-Bits / OtterSec / Neodyme / Immunefi spot checks did **not** surface a fresh **Solana / Anchor / SPL** code-mechanism advisory requiring a new matrix delta for this run.

### Skill Delta Today
- **0 NEW vectors**
- **1 reinforcement**: **B15 Key Compromise** now explicitly covers **bridge-recognized contract/signing-authority compromise** via the **Gravity Bridge** incident
- Updated: `docs/blockchain-security-incidents-comprehensive.md`, `docs/microstable-black-team-daily-findings.md`, and `SKILL.md`
- Not updated: `references/attack-matrix.md`, `references/solana-specific.md` (today's public mechanisms were already absorbed)

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent
- **Bypass / abuse path**: reviewed invariants can still be bypassed operationally if unaudited source or artifact deltas ride the normal build/release path with no machine-checkable audited-commit ↔ deployed-artifact binding
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch

### Microstable Code Sweep (today's reinforced vectors first)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **B15 Key Compromise** (Gravity Bridge reinforcement) | keeper signer loading / storage discipline | ⚠️ MEDIUM PARTIAL DEFENSE | `keeper/src/config.rs:434` still requires **exactly 3** keeper keypair paths, `keeper/src/config.rs:845` still forces **three distinct parent directories**, and `keeper/src/utils.rs:376,411` still enforce `O_NOFOLLOW` plus no group/world-readable key files. But the keepers are still **filesystem-loaded hot keys** on the operator host, not HSM/MPC-backed signers, so Gravity/Stake DAO/Echo-style signer compromise remains only partially mitigated. |
| **A4/A7 access-control / invalid-signature acceptance** (MoneyMon candidate) | on-chain `mint()` / redeem `token::burn()` user-authority path | ✅ NOT ACTIVE | `solana/programs/microstable/src/lib.rs:904-1111` keeps mint-side collateral debit bound to the signing `user`, and redeem re-binds payout ATAs plus burns MSTB with `authority: ctx.accounts.user` (`lib.rs:1325-1366`). I did **not** find a zero-address admin sentinel or signature-acceptance path that could mutate balances without the expected signer/principal binding. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ MEDIUM CARRY-FORWARD | `solana/keeper/src/price_feed.rs:7,58` still accepts externally validated prices once CoinGecko/Binance stay within **50 bps**, and `solana/keeper/src/oracle.rs:753-843` still enables manual oracle mode then sends fallback `ix_update_oracle` writes. On-chain `enable_manual_oracle_mode()` / `update_oracle()` still enforce quorum, expiry, and freshness (`solana/programs/microstable/src/lib.rs:679-687,1934-1996`), but I still do **not** see an explicit keeper-side max-drift clamp versus the last trusted on-chain anchor before fallback writes. |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` rebalance admission logic | ⚠️ MEDIUM CARRY-FORWARD | `commit_rebalance()` / `rebalance()` now defend large single moves with **2-of-3 quorum + commit/reveal + step/turnover limits**, but I still do **not** see a stateful cumulative drift accumulator that would stop many individually legal sub-threshold rebalances from composing into a larger unreviewed move. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard + keeper runtime reads | ⚠️ MEDIUM PARTIAL DEFENSE | `docs/app.js:212,243` still keep strict cross-RPC validation focused on bootstrap `getGenesisHash`, while live reads bind to a single selected `Connection` at `docs/app.js:1275`. Keeper-side watchdog cross-checks improve read-path assurance, but provider-independent integrity quorum is still incomplete. |
| **A115 constrained-CA / allowlisted-host impersonation** | keeper TLS dependency lane | ⚠️ MEDIUM ACTIVE-LATENT | `solana/Cargo.lock:3303,3316,3357,7164` still resolve **`rustls-webpki 0.101.7`** and **`0.103.9`**. Keeper-side provenance controls help, but the dependency trust-floor carry-forward remains unresolved. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ LOW CARRY-FORWARD | `docs/index.html:807-810` still exposes the faucet UI (`Get 1 SOL`, `Get 1,000 USDC`, `Get 1,000 USDT`, `Get 10 DAI`), and `docs/app.js:1493-1510` still wires those devnet faucet actions into browser code. Devnet-only scope lowers severity, but the canonical frontend trust smell remains. |
| **B45 Audit Attestation Gap** | all critical paths | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` remains absent in direct filesystem inspection. |

### Today's Verdict
- New incidents found: **2 directionally useful + 1 admissible reinforcement + 1 inadmissible-for-formalization carry item**
- New attack vectors added: **0**
- Reinforcements applied: **1** (**B15**, Gravity Bridge)
- New CRITICAL findings: **0**
- Active HIGH findings: **1** — **B45 Audit Attestation Gap**
- Focused conclusion: today’s public window adds one real **B15** reinforcement, but it did **not** justify a new matrix delta. On direct code/path evidence, current Microstable still avoids the Gravity-style bridge trust boundary itself, yet continues to rely on **hot keeper keys**, **manual oracle fallback without explicit anchor-relative drift clamp**, and **runtime single-endpoint RPC trust**. The only reconfirmed **HIGH** remains the audit-attestation continuity gap.

---

## 2026-05-28 Daily Check

### Source Sweep (24h~7d window: 2026-05-21 to 2026-05-28 KST)
- Sources checked: `https://hacked.slowmist.io/en/`, `https://rekt.news/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, Immunefi metrics page, and local Microstable code re-read
- **Confirmed in-window items**:
  1. **SKP (2026-05-26)** is admissible only as an **existing A91/A107 reserve-desync family reinforcement**, not a new vector. The public mechanism summary is already explainable as **token-side LP balance mutation outside normal AMM accounting → `sync()` writes attacker-shaped reserves**.
  2. **SquidRouterModule (2026-05-25)** is admissible only as an **existing A4 access-control reinforcement**. The public mechanism is specific, but it does not justify a new named vector beyond **trusted module + weak auth proof → arbitrary calldata inherits wallet spending authority**.
  3. **Mure (2026-05-23)** is already well explained by **A127 External Authorization Root Injection**; no extra matrix edit is needed today.
  4. **Fractal Protocol (2026-05-22)** is directionally valuable, but for this skill it remains an **already-absorbed callback/re-entrant share-accounting family** case rather than a clean new named-vector delta.
  5. GitHub / Solana / Trail-of-Bits / OtterSec / Neodyme spot checks did **not** surface a fresh **Solana / Anchor / SPL** code-mechanism advisory requiring a new matrix delta for this run.

### Skill Delta Today
- **0 NEW vectors**
- **0 matrix edits**
- Updated: `docs/blockchain-security-incidents-comprehensive.md`, `docs/microstable-black-team-daily-findings.md`, and `SKILL.md`
- Not updated: `references/attack-matrix.md`, `references/solana-specific.md` (today's public mechanisms were already absorbed)

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent
- **Bypass / abuse path**: reviewed invariants can still be bypassed operationally if unaudited source or artifact deltas ride the normal build/release path with no machine-checkable audited-commit ↔ deployed-artifact binding
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch

### Microstable Code Sweep (today's reinforced vectors first)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A91/A107 AMM reserve desync** (SKP reinforcement) | on-chain mint/redeem/rebalance surface | ✅ NOT ACTIVE | `solana/programs/microstable/src/lib.rs` still has **no AMM pair accounting**, **no protocol token burn-on-transfer path**, and `rebalance()` is still weight-state mutation only, not live swap execution. I did **not** find a place where external LP balances can be mutated and later canonized with `sync()`-style reserve acceptance. |
| **A4 Access Control / trusted-module arbitrary-calldata** (Squid reinforcement) | privileged keeper / admin mutation paths | ✅ NOT ACTIVE | On-chain privileged writes still require explicit **2-of-3 keeper quorum** (`require_keeper_quorum()`), and I did **not** find a module/plugin path where weak off-chain proof could inherit wallet- or protocol-level spending authority. |
| **A127 External Authorization Root Injection** (Mure reinforcement) | signer / verifier provenance paths | ✅ NOT ACTIVE | Reviewed keeper/on-chain paths still pin trusted authorities in config/state; I did **not** find a user-supplied signer registry, pluggable verifier source, or attacker-chosen signature oracle in `solana/programs/microstable/src/lib.rs` or `solana/keeper/src/`. |
| **A115 constrained-CA / allowlisted-host impersonation** | keeper TLS dependency lane | ⚠️ MEDIUM ACTIVE-LATENT | `solana/Cargo.lock` still resolves **`rustls-webpki 0.101.7`** and **`0.103.9`**. Keeper-side binary/Cargo.lock attestation helps provenance, but the trust-floor carry-forward remains unresolved at dependency level. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard + keeper runtime reads | ⚠️ MEDIUM PARTIAL DEFENSE | `docs/app.js` still keeps strict cross-RPC validation focused on bootstrap `getGenesisHash`, while runtime reads settle on a single selected endpoint; keeper degraded mode is safer than before, but provider-independent integrity quorum is still incomplete. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ MEDIUM CARRY-FORWARD | `solana/keeper/src/oracle.rs` still enables manual oracle mode and submits externally validated prices, but I still do **not** see an explicit keeper-side max-drift clamp versus the last trusted on-chain anchor before fallback writes. |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` rebalance admission logic | ⚠️ MEDIUM CARRY-FORWARD | `rebalance()` still keys commit/reveal escalation to **single-call turnover**. I still do **not** see a stateful cumulative drift accumulator that would stop many sub-threshold rebalances from composing into a larger unreviewed move. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ LOW CARRY-FORWARD | `docs/index.html` still relies on meta-only CSP, and `docs/app.js` still ships a **DEVNET ONLY** faucet keypair in browser code. Devnet-only scope lowers severity, but the canonical frontend trust smell remains. |
| **B45 Audit Attestation Gap** | all critical paths | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` remains absent in direct filesystem inspection. |

### Today's Verdict
- New incidents found: **4 clear real-world mechanism confirmations + 1 already-absorbed callback/share-accounting case**
- New attack vectors added: **0**
- New matrix reinforcements applied: **0**
- New CRITICAL findings: **0**
- Active HIGH findings: **1** — **B45 Audit Attestation Gap**
- Focused conclusion: today’s public window improved the incident ledger, but it did **not** justify a new matrix delta. On direct code/path evidence, current Microstable still avoids the SKP / Squid / Mure exploit surfaces. The only reconfirmed **HIGH** remains the audit-attestation continuity gap, with **A115 / D27 / A75 / A43** still open as carry-forward medium risk lanes.

---

## 2026-05-22 Daily Check

### Source Sweep (24h~7d window: 2026-05-15 to 2026-05-22 KST)
- Sources checked: `https://hacked.slowmist.io/en/`, `https://rekt.news/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, direct incident fetches, and local Microstable code re-read
- **Confirmed in-window items**:
  1. **Butter Bridge V3.1 / MAP Protocol (2026-05-20)** is admissible as an **A32 Cross-Chain Bridge Message Forgery** reinforcement: the public mechanism summary is specific enough to preserve the chain **ambiguous packed hash over dynamic-bytes retry message → hash collision → forged authenticated retry payload → unbacked mint**.
  2. **Bankr (2026-05-19)** does not justify a new matrix edit today because the public mechanism fits existing **AI-agent prompt-injection / tool-boundary takeover** classes already absorbed in **B29 / B38 / META AI-agent lanes**.
  3. **RetoSwap** and **HermesVault** are still **NOT ADMISSIBLE YET** for matrix editing today. Their public descriptions are directionally useful, but I still do not have a sufficiently reusable code-mechanism cut to formalize a named-vector delta without overfitting the incident.
  4. GitHub / Solana / Trail-of-Bits spot checks did **not** surface a fresh **Solana / Anchor / SPL** code-mechanism advisory requiring a new matrix delta for this run.

### Skill Delta Today
- **0 NEW vectors**
- **1 reinforcement**: **A32 Cross-Chain Bridge Message Forgery** now explicitly covers **retry-message canonicalization / packed-hash collision forgery** via the **Butter Bridge** incident
- Updated: `references/attack-matrix.md`, `docs/blockchain-security-incidents-comprehensive.md`, and `SKILL.md`
- Not updated: `references/solana-specific.md` (no Solana-specific delta cleared the admissibility bar today)

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent
- **Bypass / abuse path**: reviewed invariants can still be bypassed operationally if unaudited source or artifact deltas ride the normal build/release path with no machine-checkable audited-commit ↔ deployed-artifact binding
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch

### Microstable Code Sweep (today's changed vectors first)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A32 Cross-Chain Bridge Message Forgery** (Butter reinforcement) | bridge-like external message trust paths | ✅ NOT ACTIVE | `keeper/src/hermes.rs:431-479,520-548` still parses Wormhole/Pyth VAA-backed price updates, but that path only prepares oracle data submission. I did **not** find a Microstable path that mints assets, unlocks collateral, or mutates protocol authority purely because an external cross-chain message or retry payload was observed. |
| **B15 Key Compromise** | keeper signer loading / storage discipline | ⚠️ MEDIUM PARTIAL DEFENSE | `keeper/src/config.rs:432-437` still requires **exactly 3** keeper keypair paths for 2-of-3 quorum hardening, `config.rs:450-476` still forces **three distinct parent directories** with no ephemeral/traversal paths, and `keeper/src/utils.rs:341-423` still rejects symlink/group-world-readable/wrong-owner key files. But the keepers are still **filesystem-loaded hot keys** on the operator host, not HSM/MPC-backed signers, so Echo/THORChain-style host or admin-key compromise remains only partially mitigated. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard RPC runtime | ⚠️ MEDIUM PARTIAL DEFENSE | `docs/app.js:208-213` still limits strict cross-RPC checking to `getGenesisHash`, and `docs/app.js:1271-1276` still binds runtime reads to a single selected `Connection`. This blocks obvious wrong-network bootstrap, but not verifier-specific poisoning or degraded-mode integrity collapse. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ MEDIUM CARRY-FORWARD | `keeper/src/oracle.rs:735-849` still fetches externally validated prices, enables manual oracle mode, and sends `ix_update_oracle`; `solana/programs/microstable/src/lib.rs:671-707` still enforces keeper quorum, bounds, and staleness, but I still do **not** see an explicit keeper-side max-drift clamp versus the last trusted on-chain anchor before publishing fallback prices. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6` still relies on meta-only CSP, and `docs/app.js:43-48` still ships a devnet faucet mint-authority keypair in browser code. Devnet-only intent lowers severity, but a canonical frontend compromise would inherit that signer inside the demo surface. |
| **B45 Audit Attestation Gap** | all critical paths | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` remains absent in direct filesystem inspection. |

### Today's Verdict
- New incidents found: **1 admissible as reinforcement only**
- New attack vectors added: **0**
- Reinforcements applied: **1** (**A32**, Butter Bridge)
- New CRITICAL findings: **0**
- Active HIGH findings: **1** — **B45 Audit Attestation Gap**
- Focused conclusion: today's public window added one real A32 upgrade, but current Microstable code still does **not** expose the same bridge-message trust boundary. The only HIGH I could reconfirm from direct code/path evidence remains the audit-attestation continuity gap.

## 2026-05-20 Daily Check

### Source Sweep (24h~7d window: 2026-05-13 to 2026-05-20 KST)
- Sources checked: `https://hacked.slowmist.io/`, THORChain / Verus public incident coverage already fetched in this run, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, fallback-search evidence, and direct local code re-read
- **Confirmed in-window items**:
  1. **Echo Protocol (2026-05-19)** is admissible as a **B15 Key Compromise** reinforcement: the public mechanism summary is specific enough to preserve the attack chain **admin private key leak → mint-right assignment → 1,000 unbacked eBTC mint → collateral posting / borrow / bridge out**.
  2. **Verus bridge** remains **NOT ADMISSIBLE YET** for matrix editing today. The public wording I could verify says `forged cross-chain message or bypassed the verification logic`, which is directionally consistent with **A32**, but still too coarse for a code-level reinforcement entry.
  3. **THORChain vault churn poisoning** also remains **NOT ADMISSIBLE YET** for matrix editing today. The currently public coverage describes address-poisoning during churn, but I still do not have a direct code/mechanism write-up strong enough to formalize a reusable vector delta.
  4. GitHub / Solana / Trail-of-Bits / OtterSec / Neodyme spot checks did **not** surface a fresh **Solana / Anchor / SPL** code-mechanism advisory requiring a new matrix delta for this run.

### Skill Delta Today
- **0 NEW vectors**
- **1 reinforcement**: **B15 Key Compromise** now explicitly covers **admin-key-to-mint-authority escalation** via the **Echo Protocol** incident
- Updated: `references/attack-matrix.md`, `docs/blockchain-security-incidents-comprehensive.md`, and `SKILL.md`
- Not updated: `references/solana-specific.md` (public mechanism bar not met)

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent
- **Bypass / abuse path**: reviewed invariants can still be bypassed operationally if unaudited source or artifact deltas ride the normal build/release path with no machine-checkable audited-commit ↔ deployed-artifact binding
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch

### Microstable Code Sweep (today's changed vectors first)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **B15 Key Compromise** (Echo reinforcement) | keeper signer loading / storage discipline | ⚠️ MEDIUM PARTIAL DEFENSE | `keeper/src/config.rs:432-437` still requires **exactly 3** keeper keypair paths for 2-of-3 quorum, and `config.rs:814-845` forces **three distinct parent directories** with no ephemeral/traversal paths. `keeper/src/utils.rs:341-430` securely opens key files with `O_NOFOLLOW`, rejects group/world-readable modes, and requires file ownership to match the effective uid. `main.rs:654-676` also warns on non-`600` `.env` permissions. But the keepers are still **filesystem-loaded hot keys** on the operator host, not HSM/MPC-backed signers, so Echo-style host/admin-key compromise remains only partially mitigated. |
| **A32 Cross-Chain Bridge Message Forgery** (Verus candidate, not admitted) | bridge-like external message trust paths | ✅ NOT ACTIVE | `keeper/src/hermes.rs:355-407` and `520-548` do parse Wormhole/Pyth VAA-backed price updates, but that path feeds oracle data submission, not user collateral credit or admin mutation. I did **not** find a Microstable path that mints assets, unlocks collateral, or changes protocol authority purely because an external cross-chain message was observed. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard RPC runtime | ⚠️ MEDIUM PARTIAL DEFENSE | `docs/app.js:208-213` still limits strict cross-RPC checking to `getGenesisHash`, and `docs/app.js:243-266` / `1271-1276` still settle on a single verified endpoint for runtime reads. This defends against obvious wrong-network bootstraps, but not KelpDAO-style verifier-specific poisoning or degraded-mode integrity collapse. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ MEDIUM CARRY-FORWARD | `keeper/src/oracle.rs:735-865` still fetches externally validated prices, enables manual oracle mode, and sends `ix_update_oracle`; `lib.rs:671-729` still enforces keeper quorum, bounds, and staleness, but I still do **not** see an explicit keeper-side max-drift clamp versus the last trusted on-chain anchor before publishing fallback prices. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6` still relies on meta-only CSP, and `docs/app.js:43-48` still ships a devnet faucet mint-authority keypair in browser code. Devnet-only intent lowers severity, but a canonical frontend compromise would inherit that signer inside the demo surface. |
| **B45 Audit Attestation Gap** | all critical paths | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` remains absent in direct filesystem inspection. |

### Today's Verdict
- New incidents found: **1 admissible as reinforcement only**
- New attack vectors added: **0**
- Reinforcements applied: **1** (**B15**, Echo Protocol)
- New CRITICAL findings: **0**
- Active HIGH findings: **1** — **B45 Audit Attestation Gap**
- Focused conclusion: today's public window gave one real B15 upgrade, but it did **not** justify forcing THORChain or Verus into the matrix without stronger mechanism evidence. On direct code re-read, Microstable still shows **partial key-handling hardening**, **partial RPC integrity defense**, and the same standing **B45 HIGH** continuity gap.

---

## 2026-05-17 Daily Check

### Source Sweep (24h~7d window: 2026-05-10 to 2026-05-17 KST)
- Sources checked: `https://rekt.news/`, `https://hacked.slowmist.io/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, fallback search evidence, and the completed research subagent note merge
- **Confirmed in-window items**:
  1. **SQ Protocol staking contract (2026-05-12)** is admissible as an **A4 Access Control** reinforcement: the public mechanism summary says a **hardcoded owner backdoor** remained in the verified staking contract, the attacker used the modern `authorizationList` / type-0x4 transaction path to seize ownership, created fake staking claims, redeemed them into USDT, and sold the token.
  2. **Aurellion / Huma / Transit / Renegade** remain already-absorbed **A4 / A119 / META-68** evidence. Today's public window did **not** justify another named-vector expansion beyond the existing matrix.
  3. **TAC Cross-Chain Layer (TON side)** is still **NOT ADMISSIBLE YET** for matrix expansion because the currently public explanation remains too coarse (`Contract Vulnerability`) for code-level reuse.
  4. GitHub / Solana / Trail-of-Bits / OtterSec / Neodyme spot checks did **not** surface a fresh **Solana / Anchor / SPL** code-mechanism advisory requiring a new matrix delta for this run.

### Skill Delta Today
- **0 NEW vectors**
- **1 reinforcement**: **A4 Access Control** now explicitly covers **hidden privileged owner path + alternate transaction-authorization ownership seize** via the **SQ Protocol** incident
- `references/attack-matrix.md`, `docs/blockchain-security-incidents-comprehensive.md`, and `SKILL.md` were updated; `references/solana-specific.md` did **not** need a delta today

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent
- **Bypass / abuse path**: reviewed invariants can still be bypassed operationally if unaudited source or artifact deltas ride the normal build/release path with no machine-checkable audited-commit ↔ deployed-artifact binding
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch

### Microstable Code Sweep (today's reinforced vectors first)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A4 Access Control** (SQ / Ink / TrustedVolumes reinforcement) | on-chain mint/redeem + privileged keeper ops | ✅ NOT ACTIVE | `mint()` binds the payer ATA and vault ATA to canonical addresses derived from the signing `user`, then debits collateral with `authority: ctx.accounts.user` (`solana/programs/microstable/src/lib.rs:1099-1111`). `redeem()` re-binds each payout ATA back to the same `user` principal before burn + payout (`lib.rs:1269-1366`). Privileged writes (`update_oracle`, `rebalance`, shutdown/manual-mode activation) still require explicit 2-of-3 keeper quorum (`lib.rs:496-500`, `679-707`, `1494-1498`, `1852-1999`). I did **not** find an analogue where caller authorization succeeds but value is charged or released for a different principal. |
| **A119 / META-68** (legacy-live surface) | migration + compatibility paths | ✅ NOT ACTIVE | The visible migration path is still one-shot, restricted to `TRUSTED_INITIALIZER`, and checks canonical PDA + owner before writing state (`solana/programs/microstable/src/lib.rs:268-352`). I did **not** find a live legacy vault/escrow path in the currently visible on-chain code that can still move value after deprecation. |
| **A75 manual-oracle drift guard** | keeper fallback + on-chain manual update path | ⚠️ MEDIUM CARRY-FORWARD | `keeper/src/oracle.rs:735-865` cross-validates external prices and confidence, then enables manual mode and sends `ix_update_oracle`; `update_oracle()` in `lib.rs:679-707` time-boxes writes and checks bounds/staleness, but the keeper path still does **not** show an explicit `last trusted on-chain anchor` drift clamp before publishing fallback prices. Partial defense exists; anchor-relative drift ceiling is still not explicit. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard RPC runtime | ⚠️ MEDIUM PARTIAL DEFENSE | `docs/app.js:206-214` keeps strict cross-RPC validation only for `getGenesisHash`, and `initSolanaContext()` then binds live reads to a single selected `Connection(CFG.RPC_URL)` (`docs/app.js:1271-1276`). This is availability-oriented bootstrap verification, not integrity-grade runtime quorum. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6` still relies on meta-only CSP, and `docs/app.js:43-48` still ships a devnet faucet mint-authority keypair in browser code. Devnet-only intent lowers severity, but a canonical-site compromise would still inherit signer authority inside the demo surface. |
| **B45 Audit Attestation Gap** | all critical paths | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` remains absent. |

### Today's Verdict
- New incidents found: **1 admissible as reinforcement only**
- New attack vectors added: **0**
- Reinforcements applied: **1** (**A4**, SQ Protocol)
- New CRITICAL findings: **0**
- Active HIGH findings: **1** — **B45 Audit Attestation Gap**
- Focused conclusion: today's public window adds one useful A4 reinforcement, but current Microstable code still does **not** expose the same principal-binding or legacy-live drain path. The only reconfirmed HIGH from direct code/path evidence remains the audit-attestation continuity gap.

## 2026-05-16 Daily Check

### Source Sweep (24h~7d window: 2026-05-09 to 2026-05-16 KST)
- Sources checked: `https://rekt.news/` deep pages + `https://rekt.news/trustedvolumes-rekt`, `https://hacked.slowmist.io/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, plus direct incident/article fetches for **TrustedVolumes**, **Ink Finance**, **Aurellion Labs**, and local Microstable code re-read
- **Confirmed in-window items**:
  1. **TrustedVolumes RFQ proxy (2026-05-07)** and **Ink Finance Workspace Treasury Proxy (2026-05-11)** do add fresh real-world evidence for the already-absorbed **A4 Access Control** sub-pattern: the protocol authenticates principal A, but value is actually taken from principal B or released without entitlement binding.
  2. **Renegade / Huma / Transit / Aurellion** were already absorbed yesterday into **META-68** and **A119**. Today’s public window did not justify another named-vector expansion beyond that existing reinforcement.
  3. GitHub/Solana/Trail-of-Bits/OtterSec spot checks did **not** surface a new 24h~7d **Solana / Anchor / SPL** code-mechanism advisory that required a matrix delta for this run.
  4. Solana Foundation’s ecosystem-security announcement remains a defensive-program update, not a reusable exploit primitive.

### Skill Delta Today
- **0 NEW vectors**
- **0 additional matrix edits justified today**
- Result: existing `attack-matrix.md`, `solana-specific.md`, `SKILL.md`, and incident timeline already cover the mechanisms confirmed in this window

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent
- **Bypass / abuse path**: reviewed invariants can be bypassed operationally if unaudited delta ships through the normal release path with no machine-checkable binding between audited commit and deployed artifact
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch

### Microstable Code Sweep (today’s reinforced vectors first)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A4 Access Control** (TrustedVolumes / Ink Finance reinforcement) | on-chain mint/redeem + keeper privileged ops | ✅ NOT ACTIVE | Mint path binds `user_collateral_ata` to the signing `user` via ATA constraints and uses `authority: ctx.accounts.user` for the actual debit (`solana/programs/microstable/src/lib.rs:1099-1111`, `2288-2318`). Redeem path likewise binds payout ATAs to the same user principal (`lib.rs:1269-1366`). Keeper-only privileged paths (`update_oracle`, `enable_manual_oracle_mode`, `rebalance`, shutdown/rotation) still require explicit 2-of-3 keeper quorum (`lib.rs:496-500`, `1494-1498`, `1542-1546`, `1852-1904`, `3380-3389`). I did **not** find a “authorize A, charge B” or “whitelist caller, skip entitlement binding” analogue in the current code. |
| **META-68 / A119** (legacy-live surface) | migration + compatibility paths | ✅ NOT ACTIVE | The visible legacy migration surface is still gated to `TRUSTED_INITIALIZER`, verifies canonical PDAs/owners, and rejects rerun on already-initialized state (`lib.rs:268-352`). Current on-chain agent escrow accounts are hard-pinned to `v2:agent_escrow` seeds (`lib.rs:2412-2427`). `docs/app.js:2488-2524` still contains client-side compatibility retries for legacy escrow PDAs, but I found no matching public on-chain legacy-value path that would let an attacker revive deprecated authority. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard RPC runtime | ⚠️ MEDIUM PARTIAL DEFENSE | `docs/app.js:208-213` only cross-checks `getGenesisHash`; runtime reads generally accept a single endpoint result, and `initSolanaContext()` binds the live `Connection` to one selected RPC endpoint (`docs/app.js:1271-1276`). This is availability-friendly failover, not integrity-grade quorum. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6` still relies on meta-only CSP, and `docs/app.js:43-48,1645-1688` still ships a devnet faucet mint-authority keypair in browser code. Devnet-only intent lowers severity, but a canonical-site compromise would still inherit signer authority inside the demo path. |
| **B45 Audit Attestation Gap** | all critical paths | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` remains absent. |

### Today’s Verdict
- New incidents found: **0 requiring a new named vector**
- New attack vectors added: **0**
- New CRITICAL findings: **0**
- Active HIGH findings: **1** — **B45 Audit Attestation Gap**
- Focused conclusion: today’s real-world A4 / META-68 reinforcements are already reflected in the black-team matrix, and current Microstable code does **not** expose the same principal-binding or legacy-live drain path. The only HIGH I could reconfirm from direct code/path evidence remains the audit-attestation continuity gap.

## 2026-05-03 Daily Check

### Source Sweep (24h~7d window: 2026-04-26 to 2026-05-03 KST)
- Sources checked: `rekt.news` frontpage + **Volo / KelpDAO** deep pages, `hacked.slowmist.io`, GitHub advisory fallback queries + direct `web_fetch` for **rustls-webpki** advisories, `solana.com/news/solana-ecosystem-security`, `osec.io` **Dusk PLONK** post, plus local Microstable code re-read
- **Confirmed in-window items**:
  1. **OtterSec 2026-04-30 Dusk PLONK** is still admissible only as an **already-absorbed A121 reinforcement**, not a new vector. The mechanism remains: verifier consumed prover-supplied fixed/selector polynomial evaluations without binding them back to trusted commitments.
  2. **KelpDAO** and **Volo** remain **already-mapped** signals, not new matrix deltas today. They continue to reinforce **D27 RPC poisoned-failover / trust-layer takeover** and **B15 key compromise / privileged signer collapse** respectively.
  3. GitHub advisory spot checks did surface recent **rustls-webpki** trust-floor issues, but for this run they only reinforce the existing **A115** lane. No fresh **Solana / Anchor / SPL** code-mechanism advisory in the 24h~7d window required a new named vector.
  4. Solana Foundation's **ecosystem security / STRIDE / SIRN** announcement is a defensive-program update, not a reusable exploit primitive.

### Skill Delta Today
- **0 NEW vectors**
- **0 new reinforcements requiring matrix edits**
- Result: **daily findings only**, no `attack-matrix.md` / `solana-specific.md` delta justified by the public code-level evidence window

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent, so the current on-chain / keeper / dashboard deployment set still has no machine-checkable binding to the audited commit/artifact set
- **Bypass / abuse path**: an attacker or insider does not need to defeat a reviewed invariant directly if an unaudited code delta can still ride the normal build/release path. The security boundary is bypassed by **continuity failure** between audited source and live artifact.
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, and CI/release verification that fails on absence or mismatch

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A121 fixed-polynomial / selector-eval omission** | on-chain + keeper + dashboard proof-acceptance surface | ✅ NOT ACTIVE | Current Microstable repo still has **no zk verifier / proof-acceptance path** analogous to Dusk PLONK. Today's Dusk research is relevant only as a future integration guardrail. |
| **D27 RPC poisoned-failover / verifier-specific spoofing** | dashboard RPC runtime reads + keeper secondary RPC model | ⚠️ MEDIUM PARTIAL DEFENSE | `docs/app.js:208-335` cross-checks only `getGenesisHash`; runtime methods generally accept a single endpoint result, and `initSolanaContext()` binds `Connection` to a single `CFG.RPC_URL` (`docs/app.js:1270-1278`). This is still failover-oriented availability, not provider-independent integrity quorum. |
| **A115 constrained-CA / allowlisted-host impersonation** | keeper TLS dependency lane | ⚠️ MEDIUM ACTIVE-LATENT | `solana/keeper/Cargo.toml:23` still uses `reqwest` + `rustls-tls`, and `solana/Cargo.lock` still resolves `rustls-webpki 0.101.7` and `0.103.9`, both below the patched floor for the current advisory lane. |
| **A75 MANUAL_ORACLE_MODE drift guard** | keeper `oracle.rs` + on-chain `update_oracle()` | ⚠️ MEDIUM CARRY-FORWARD | `keeper/src/price_feed.rs` does cross-source validate CoinGecko/Binance, but `keeper/src/oracle.rs:743-873` still enables manual mode and writes externally validated prices without an explicit keeper-side drift cap versus the last trusted on-chain anchor before `ix_update_oracle`. |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` rebalance admission logic | ⚠️ MEDIUM CARRY-FORWARD | Reviewed state still shows large-rebalance gating keyed to **single-call** turnover thresholding rather than a cumulative cross-call drift accumulator. |
| **B44 SPL delegate persistence / user ATA drain conduit** | on-chain collateral intake | ⚠️ MEDIUM CARRY-FORWARD | Current repo scan still does not show an explicit `delegate.is_none()` style intake guard on user collateral token accounts before protocol-side transfer assumptions. |
| **D26 canonical frontend / auxiliary client-surface risk** | `docs/index.html`, `docs/app.js` | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6` still relies on **meta-only CSP**, and `docs/app.js:43-48,1643-1688` still ships a browser-side devnet faucet signer. Devnet-only intent lowers impact, but not the architectural smell. |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` is still absent. |

### Today's Verdict
- New incidents found: **0 requiring a new named vector**
- New attack vectors added: **0**
- New **CRITICAL/HIGH** findings: **0 new**, but **B45 HIGH** remains active
- Highest-priority blue-team actions today:
  1. Add and enforce `security/audit-attestation.json`
  2. Upgrade or pin away vulnerable `rustls-webpki` resolution in keeper TLS stack
  3. Add provider-independent RPC observation quorum or degraded-mode privileged-action deny for keeper/dashboard reads
  4. Add a manual-price-vs-last-trusted-anchor drift gate before fallback `ix_update_oracle`
  5. Remove browser-side faucet signing material and move CSP from meta tag to HTTP headers

## 2026-05-01 Daily Check

### Source Sweep (24h~7d window: 2026-04-24 to 2026-05-01 KST)
- Sources checked: search-fallback queries over rekt.news / Immunefi / GitHub advisories / research blogs, direct `web_fetch` cross-checks for **Aftermath Finance**, **SWEAT**, **Syndicate**, plus local Microstable code re-read
- **Confirmed in-window items**:
  1. **Aftermath Finance perpetuals** is admissible as an **A114 reinforcement**. Public coverage gives an explicit code-mechanism class: **negative builder-code fee** accepted by fee accounting, which **inflated synthetic collateral** and enabled withdrawals.
  2. **SWEAT** and **Syndicate Commons bridge** remain **NOT ADMISSIBLE YET** for matrix expansion because the currently public mechanism is still too coarse (`token contract vulnerability`, `bridge compromise`) for code-level reuse.
  3. No fresh Solana / Anchor / SPL advisory or research post in-window required a new named vector beyond existing coverage.

### Skill Delta Today
- **0 NEW vectors**
- **1 reinforcement**: **A114 Signed-Amount Donation Polarity Inversion / Insurance-Fund Drain** now also covers **negative-fee / synthetic-collateral inflation** sub-patterns validated by Aftermath Finance

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent, so the current on-chain / keeper / dashboard deployment set still has no machine-checkable binding to the audited commit/artifact set
- **Bypass / abuse path**: an attacker or insider does not need to defeat a reviewed invariant directly if an unaudited code delta can still ride the normal build/release path. The security boundary is bypassed by **continuity failure** between audited source and live artifact.
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, and CI/release verification that fails on absence or mismatch

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A114 signed-amount / negative-fee polarity inversion** | on-chain public amount paths + keeper accounting surface | ✅ DEFENDED / NOT ACTIVE | `solana/programs/microstable/src/lib.rs` public user-facing amount paths remain `u64`-typed, and repo-wide scan did **not** find builder/referral fee delta, signed settlement amount, or negative-fee style accounting paths in `programs/`, `keeper/`, or `docs/`. The Aftermath primitive is therefore not reachable today. |
| **D27 RPC poisoned-failover / verifier-specific spoofing** | keeper config + dashboard RPC runtime reads | ⚠️ MEDIUM PARTIAL DEFENSE | `keeper/src/config.rs` still enforces only distinct RPC hosts, not provider-independent quorum, and dashboard runtime reads still fall short of true N-of-M observation consensus. |
| **A115 / A77 rustls-webpki trust-floor exposure** | keeper TLS dependency lane | ⚠️ MEDIUM ACTIVE-LATENT | `solana/Cargo.lock` still resolves `rustls-webpki 0.101.7` and `0.103.9` below the patched floor tracked in the matrix. |
| **A75 MANUAL_ORACLE_MODE drift guard** | keeper `oracle.rs` + on-chain `update_oracle` path | ⚠️ MEDIUM CARRY-FORWARD | Manual oracle fallback still writes externally validated prices without an explicit keeper-side drift gate versus the last trusted Pyth/TWAP anchor before write. |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` `rebalance()` + `ProtocolState` | ⚠️ MEDIUM CARRY-FORWARD | Commit/reveal still keys off single-call turnover only; reviewed state still shows no cumulative cross-call drift accumulator. |
| **B44 SPL delegate persistence / user ATA drain conduit** | on-chain `mint()` collateral intake | ⚠️ MEDIUM CARRY-FORWARD | Repo-wide scan still found no `delegate.is_none()` style guard in `solana/programs/microstable/src/lib.rs`. Protocol vaults are safe, but a pre-delegated user collateral ATA can remain a silent drain conduit outside protocol intent. |
| **D26 canonical frontend / auxiliary client-surface risk** | `docs/index.html`, `docs/app.js` | ⚠️ LOW CARRY-FORWARD | `docs/index.html` still relies on meta-only CSP, and `docs/app.js` still embeds a client-side devnet faucet signer. |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD (DAY 58) | `microstable/security/audit-attestation.json` is still absent. |

### Today's Verdict
- New incidents found: **1 admissible as reinforcement only**
- New attack vectors added: **0**
- Reinforcements applied: **1** (**A114**)
- New **CRITICAL/HIGH** findings: **0 new**, but **B45 HIGH** remains active
- Highest-priority blue-team actions today:
  1. Add and enforce `security/audit-attestation.json`
  2. Upgrade or pin away vulnerable `rustls-webpki` resolution in keeper TLS stack
  3. Add manual-oracle drift guard, cumulative rebalance drift accounting, and `delegate.is_none()` validation on collateral intake
  4. Move dashboard CSP to headers, add SRI, and remove browser-side faucet signing material

## 2026-04-29 Daily Check

### Source Sweep (24h~7d window: 2026-04-22 to 2026-04-29 KST)
- Sources checked: rekt.news frontpage and full **Rhea Finance / Burrowland** write-up, Immunefi blog index, Trail of Bits / OtterSec / Neodyme blog indexes, GitHub advisory spot checks, and direct Burrowland source cross-read for `get_token_out`, `is_min_amount_out_reasonable`, `on_open_trade_return`
- **Confirmed in-window items**:
  1. **Rhea / Burrowland** is admissible as a **new named vector**, not just an A98 fake-asset reinforcement.
  2. The reusable primitive is that the protocol **summed repeated intermediate-hop `min_amount_out` values as if they were final terminal guarantees**, then let settlement succeed without rechecking actual terminal output against the validated minimum.
  3. The right abstraction is therefore **A120 Multi-Hop Route Minimum Aggregation / Terminal-Settlement Mismatch**.

### New Vectors Added Today
- **1 NEW vector**: **A120 Multi-Hop Route Minimum Aggregation / Terminal-Settlement Mismatch**
- **0 reinforcements**

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent, so the current on-chain / keeper / dashboard deployment set has no machine-checkable binding to the audited commit/artifact set
- **Bypass / abuse path**: an attacker or insider does not need to break a reviewed invariant directly if an unaudited code delta can still ride the normal build/release path. The security boundary is bypassed by **continuity failure** between audited source and live artifact.
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, and CI/release verification that fails on absence or mismatch

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A120 multi-hop route minimum aggregation / terminal-settlement mismatch** | keeper rebalance path + any future swap-integrated routing | ✅ NOT ACTIVE | `solana/programs/microstable/src/lib.rs:1540-1605` `rebalance()` only updates weights and turnover limits. `solana/keeper/src/rebalance.rs:245-274` builds and sends only `ix_rebalance`, and `solana/keeper/src/wire.rs:305-338` encodes `new_weights`, `max_slippage_bps`, `batch_slot`, `reveal_salt` only. Repo scan found no Jupiter/Orca/Raydium route parser, `min_amount_out`, or swap settlement callback path to replay the Rhea primitive today. |
| **D27 RPC poisoned-failover / verifier-specific spoofing** | keeper config + dashboard RPC runtime reads | ⚠️ MEDIUM PARTIAL DEFENSE | `keeper/src/config.rs` still enforces only distinct RPC hosts, and dashboard runtime quorum remains weaker than true provider-independent observation consensus. |
| **A115 / A77 rustls-webpki trust-floor exposure** | keeper TLS dependency lane | ⚠️ MEDIUM ACTIVE-LATENT | `solana/Cargo.lock` still resolves `rustls-webpki 0.101.7` and `0.103.9` below the patched floor tracked in the matrix. |
| **A75 MANUAL_ORACLE_MODE drift guard** | keeper `oracle.rs` + on-chain `update_oracle` path | ⚠️ MEDIUM CARRY-FORWARD | Manual oracle fallback still writes externally validated prices without an explicit keeper-side drift gate versus the last trusted Pyth/TWAP anchor before write. |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` `rebalance()` + `ProtocolState` | ⚠️ MEDIUM CARRY-FORWARD | Commit/reveal still keys off single-call turnover only; reviewed state still shows no cumulative cross-call drift accumulator. |
| **D26 canonical frontend / auxiliary client-surface risk** | `docs/index.html`, `docs/app.js` | ⚠️ LOW CARRY-FORWARD | `docs/index.html` still relies on meta-only CSP, and `docs/app.js` still embeds a client-side devnet faucet signer. |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` is still absent. |

### Today's Verdict
- New incidents found: **1 requiring a new named vector**
- New attack vectors added: **1** (**A120**)
- New **CRITICAL/HIGH** findings: **0 new**, but **B45 HIGH** remains active
- Highest-priority blue-team actions today:
  1. Add and enforce `security/audit-attestation.json`
  2. If swap-integrated routing is ever added, validate terminal-only minimums and recheck settlement output before finalization
  3. Add manual-oracle drift guard and cumulative rebalance drift accounting

## 2026-04-28 Daily Check

### Source Sweep (24h~7d window: 2026-04-21 to 2026-04-28 KST)
- Sources checked: rekt.news frontpage, hacked.slowmist.io front page, Immunefi blog index, GitHub Advisory fallback queries, Solana official security/media pages, Trail of Bits / OtterSec / Neodyme blog indexes, plus search-fallback cross-checks because direct Brave queries remained rate-limited
- **Confirmed in-window items**:
  1. **Scallop / sSUI rewards** is now **admissible as a new named vector**. Public mechanism write-ups make clear this was not merely an unspecified side-contract bug: a **deprecated V2 rewards package** remained callable on-chain, still touched live shared spool/rewards state, and exposed an **uninitialized `last_index`** path that let the attacker harvest historical rewards from the active pool.
  2. The right abstraction is therefore not just A10 logic bug, but **A119 Immutable Legacy Package / Shared-State Version-Gate Bypass**.
  3. GitHub Advisory fallback results did surface `solana-web3` malware entries, but the fetched advisory was **published in 2025**, so it was excluded from today's 24h~7d admission window. Solana's ecosystem-security page was a defensive-program announcement, not a new exploit primitive.

### New Vectors Added Today
- **1 NEW vector**: **A119 Immutable Legacy Package / Shared-State Version-Gate Bypass**
- **0 reinforcements**

### Immediate High-Priority Finding
- **Vector**: **B45 Audit Attestation Gap / Post-Audit Deployment Delta**
- **Severity**: **HIGH**
- **Location**: `microstable/security/audit-attestation.json` is still absent, so the current on-chain / keeper / dashboard deployment set has no machine-checkable binding to the audited commit/artifact set
- **Bypass / abuse path**: an attacker or insider does not need to break a reviewed invariant directly if an unaudited code delta can still ride the normal build/release path. The security boundary is bypassed by **continuity failure** between audited source and live artifact.
- **Immediate blue-team fix**: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, and CI/release verification that fails on absence or mismatch

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A119 legacy-package / shared-state version-gate bypass** | on-chain program architecture + migration surface | ℹ️ INFO / NOT ACTIVE | `solana/programs/microstable/src/lib.rs` exposes a single `declare_id!` upgrade path, and repo scan did **not** find a parallel retired program / rewards sidecar still writing the same live shared state |
| **D51 Anchor JS lockfile drift / semver-smuggle** | `solana/Anchor.toml`, `solana/package.json`, `solana/yarn.lock` | ⚠️ MEDIUM ACTIVE-LATENT | `Anchor.toml` still uses `package_manager = "yarn"`, `package.json` keeps caret ranges, and review still found **no end-to-end immutable-install proof** (`--frozen-lockfile` or equivalent gate) |
| **D27 RPC poisoned-failover / verifier-specific spoofing** | keeper config + dashboard RPC runtime reads | ⚠️ MEDIUM PARTIAL DEFENSE | `keeper/src/config.rs:402-429` still enforces only distinct RPC hosts, and `docs/app.js:55-94,209-243` keeps strict cross-checking mainly at bootstrap `getGenesisHash`, not provider-independent runtime observation quorum |
| **A115 constrained-CA / allowlisted-host impersonation** | keeper TLS dependency lane | ⚠️ MEDIUM ACTIVE-LATENT | `solana/Cargo.lock` still resolves `rustls-webpki 0.101.7` and `0.103.9` below the patched floor tracked in the matrix |
| **A75 MANUAL_ORACLE_MODE drift guard** | keeper `oracle.rs` + on-chain `update_oracle` path | ⚠️ MEDIUM CARRY-FORWARD | `keeper/src/oracle.rs:736-873` still enables manual oracle mode and writes externally validated prices through `ix_update_oracle`; `lib.rs:675-736` still accepts the write path without a last-trusted-Pyth/TWAP drift cap |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` `rebalance()` + `ProtocolState` | ⚠️ MEDIUM CARRY-FORWARD | `lib.rs:1571-1605` still gates commit/reveal only when **single-call** turnover crosses `LARGE_REBALANCE_THRESHOLD`; reviewed state still shows no cumulative cross-call drift accumulator |
| **D26 canonical frontend / auxiliary client-surface risk** | `docs/index.html`, `docs/app.js` | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6,994` still relies on meta-only CSP and no SRI on the vendored `solana-web3` bundle, while `docs/app.js:46,1645` still embeds a client-side devnet faucet signer |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD | `microstable/security/audit-attestation.json` is still absent |

### Today's Verdict
- New incidents found: **1 requiring a new named vector**
- New attack vectors added: **1** (**A119**)
- New **CRITICAL/HIGH** findings: **0 new**, but **B45 HIGH** remains active
- Active latent / carry-forward priorities remain:
  1. Add `security/audit-attestation.json` + CI/release gate
  2. Enforce immutable JS installs (`--frozen-lockfile` or equivalent) for all Anchor-driven package-manager paths
  3. Upgrade or pin away vulnerable `rustls-webpki` resolution in keeper TLS stack
  4. Add provider-independent RPC quorum for keeper/dashboard read paths
  5. Add explicit manual-price-vs-last-trusted-Pyth/TWAP drift guard before `ix_update_oracle`
  6. Track cumulative cross-call rebalance drift for large-turnover commit/reveal admission
  7. Move CSP to headers, add SRI, and remove browser-side faucet signing material

## 2026-04-26 Daily Check

### Source Sweep (24h~7d window: 2026-04-19 to 2026-04-26 KST)
- Sources checked: rekt.news frontpage/newsletter, hacked.slowmist.io front page, Immunefi blog index, GitHub Advisory query page, Solana official pages, Trail of Bits / OtterSec / Neodyme blog indexes, plus search-fallback query checks where direct search remained rate-limited
- **Confirmed in-window items**:
  1. No fresher public **code-level** incident/research delta required a new matrix entry today; the latest admissible items (**GiddyVaultV3 partial signature coverage**, **rustls-webpki CRL-path panic**, **KelpDAO poisoned-failover**, **Volo key leakage**, **Trail of Bits same-VK zkVM guest forgery**) were already absorbed.
  2. Official Solana / Anchor / SPL-facing sources did not expose a new advisory or exploit primitive requiring matrix expansion.
  3. The daily task therefore advanced via **fresh verification + Microstable re-sweep**, not by adding another named vector.

### New Vectors Added Today
- **0 NEW vectors**
- **0 reinforcements**

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **D27 RPC poisoned-failover / verifier-specific spoofing** | keeper config + dashboard RPC runtime reads | ⚠️ MEDIUM PARTIAL DEFENSE | `keeper/src/config.rs:402-429` still enforces only distinct RPC hosts, and `docs/app.js:212-323` keeps strict cross-checking only for bootstrap `getGenesisHash`, not provider-independent runtime observation quorum |
| **A75 MANUAL_ORACLE_MODE drift guard** | keeper `oracle.rs` + on-chain `update_oracle` path | ⚠️ MEDIUM CARRY-FORWARD | `keeper/src/oracle.rs:736-836` still enables manual oracle mode and writes externally validated prices through `ix_update_oracle` without an explicit keeper-side drift gate versus last trusted Pyth/TWAP anchor |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` `rebalance()` + `ProtocolState` | ⚠️ MEDIUM CARRY-FORWARD | `lib.rs:1546-1605` still gates commit/reveal only when **single-call** turnover crosses `LARGE_REBALANCE_THRESHOLD`; reviewed state still shows no cumulative cross-call drift accumulator |
| **D26 canonical frontend/domain hijack blast radius** | `docs/index.html`, `docs/app.js` | ⚠️ LOW CARRY-FORWARD | `docs/index.html:6` still relies on meta-only CSP, and `docs/app.js:43-49` still embeds a client-side devnet faucet signer |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD (DAY 57) | `microstable/security/audit-attestation.json` is still absent; critical-path deployment delta remains unattested |

### Today's Verdict
- New incidents found: **0 requiring a new named vector**
- New attack vectors added: **0**
- New **CRITICAL/HIGH** findings: **0 new**, but **B45 HIGH** remains active
- Blue-team priority remains unchanged:
  1. Add `security/audit-attestation.json` + CI/release gate
  2. Add provider-independent RPC quorum for keeper/dashboard read paths
  3. Add explicit manual-price-vs-TWAP drift guard to fallback oracle path before `ix_update_oracle`
  4. Track cumulative cross-call rebalance drift for large-turnover commit/reveal admission
  5. Move CSP to headers, add SRI, and remove browser-side faucet signing material

## 2026-04-24 Daily Check

### Source Sweep (24h~7d window: 2026-04-17 to 2026-04-24 KST)
- Sources checked: Trail of Bits blog, rekt.news frontpage, hacked.slowmist.io, Immunefi blog index, Trail of Bits / OtterSec / Neodyme blog indexes, GitHub Advisory / RustSec search, Solana security/status search results, Anchor / SPL recent commit signals
- **Confirmed in-window items**:
  1. **Trail of Bits 2026-04-17** disclosed a **same verification key forged-proof** result caused by **unchecked deserialization + enum jump-table confusion inside a zkVM guest / prover**. This is admissible as a **new vector A118**, because it is not verifier-key drift, not setup collapse, and not Fiat-Shamir claim-binding failure.
  2. **Volo Vaults** (2026-04-22, Sui) remains admissible as a **B15 reinforcement**, because the publicly cited mechanism is explicitly **Private Key Leakage**, not an unspecified “security incident”.
  3. **KelpDAO / LayerZero**, **CoW Swap / eth.limo**, **Rhea**, **Dango**, recent **Anchor / SPL / RustSec** signals did not expose a fresher Solana / Anchor / SPL code-mechanism delta requiring another new named vector in this window.

### New Vectors Added Today
- **1 NEW vector**: **A118 zkVM Guest Unchecked Deserialization / Enum Jump-Table Proof Forgery**
- **1 reinforcement**: **B15 Key Compromise** (Volo Vaults privileged vault-key leakage)

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A118 zkVM guest parser forgery** | keeper proof handling + future proof-backed subsystems | ℹ️ INFO / NOT ACTIVE | Repo-wide review did **not** find SP1 / RISC0 / Groth16 guest proving code, proof-backed reserve attestation, or zk oracle coprocessor. `keeper/src/hermes.rs` uses `pythnet_sdk::wire::v1::{AccumulatorUpdateData, Proof}` and handles `Proof::WormholeMerkle`, which is a merkle/accumulator proof class, not the same-VK zkVM guest-forgery class |
| **B15 privileged keeper key compromise** | keeper key loading + config policy | ⚠️ MEDIUM PARTIAL DEFENSE | `keeper/src/config.rs:432-437,814-845` forces exactly **3 keeper keypairs**, bans ephemeral paths, and requires **three distinct parent directories**. `keeper/src/utils.rs:355-401` securely opens key files and rejects symlink / group-world-readable paths. But the design is still file-key based, not HSM/MPC-attested, and host compromise could still collapse multiple keys at once |
| **D27 RPC poisoned-failover / verifier-specific spoofing** | keeper config + dashboard RPC bootstrap | ⚠️ MEDIUM PARTIAL DEFENSE | `keeper/src/config.rs:402-429` still enforces distinct RPC hosts, and dashboard bootstrap still cross-checks genesis hash, but runtime reads remain closer to failover than true provider-independent observation quorum |
| **A75 MANUAL_ORACLE_MODE drift guard** | keeper `oracle.rs` + on-chain `update_oracle` path | ⚠️ MEDIUM CARRY-FORWARD | `keeper/src/oracle.rs:743-851` still writes externally validated prices through `ix_update_oracle` without an explicit keeper-side drift gate versus last trusted Pyth/TWAP anchor |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` `rebalance()` + `ProtocolState` | ⚠️ MEDIUM CARRY-FORWARD | `lib.rs:1571-1605` still gates commit/reveal only when **single-call** turnover crosses `LARGE_REBALANCE_THRESHOLD`; reviewed state still shows no cumulative cross-call drift accumulator |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD (DAY 55) | `microstable/security/audit-attestation.json` is still absent; critical-path deployment delta remains unattested |

### Today's Verdict
- New incidents found: **1 requiring a new named vector**
- New attack vectors added: **1** (**A118**)
- Reinforcements applied: **1** (**B15**)
- New **CRITICAL/HIGH** findings: **0 new**, but **B45 HIGH** remains active
- **External alert target (not sent by this cron per reporting rule)**: Discord channel `1468813323662524500`
- Blue-team priority is now:
  1. Add `security/audit-attestation.json` + CI/release gate
  2. Move keeper signing material toward HSM/MPC or host-isolated signer separation instead of multi-file hot keys on one operator plane
  3. Add provider-independent RPC quorum or degraded-mode privileged-action deny logic for keeper/manual paths
  4. Add explicit manual-price-vs-TWAP drift guard to fallback oracle path before `ix_update_oracle`
  5. If zk-backed attestations are ever introduced, ban unchecked witness deserialization in guest code and require forged-same-VK negative tests
  6. Track cumulative cross-call rebalance drift for large-turnover commit/reveal admission

## 2026-04-22 Daily Check

### Source Sweep (24h~7d window: 2026-04-15 to 2026-04-22 KST)
- Sources checked: rekt.news frontpage, LayerZero `KelpDAO Incident Statement`, hacked.slowmist.io, Immunefi blog index, Trail of Bits / OtterSec / Neodyme blog indexes, GitHub Advisory spot checks (`solana`, `anchor`, `spl-token`, `rustls-webpki`), plus local search-fallback for community chatter
- Brave Search API direct query remained rate-limited → local search-fallback and direct `web_fetch` cross-checks used instead
- **Confirmed in-window items**:
  1. **KelpDAO rsETH / LayerZero DVN** is now admissible as a **D27 reinforcement**, because the public incident statement exposed a concrete mechanism: **downstream RPC poisoning + DDoS-induced failover concentration**, not just vague “bridge compromise” reporting
  2. **CoW Swap / Trust Wallet / eth.limo** style domain or entrypoint hijack paths remain **D26 reinforcements only**, not a new named vector today
  3. **GitHub Advisory / GHSA spot checks** did not produce a fresh Solana / Anchor / SPL-specific issue requiring matrix expansion, but the existing `rustls-webpki` lane remains relevant to keeper outbound TLS trust
  4. **Trail of Bits / OtterSec / Neodyme / Immunefi** indexes produced no new Solana-specific exploit-research delta requiring a new vector today
  5. Community-query fallback produced no additional confirmed Solana exploit signal beyond already-tracked incidents

### New Vectors Added Today
- **0 NEW vectors**
- **1 reinforcement**: **D27 RPC Endpoint Takeover** (KelpDAO-style poisoned-failover / verifier-specific spoofing)

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **D27 RPC poisoned-failover / verifier-specific spoofing** | keeper config + dashboard RPC bootstrap | ⚠️ MEDIUM PARTIAL DEFENSE | `keeper/src/config.rs:402-429` enforces distinct RPC hosts, and dashboard bootstrap cross-checks genesis hash, but the system still presents as **primary + secondary endpoint failover**, not provider-independent **N-of-M observation quorum**. A KelpDAO-style poisoned subset plus failover pressure is not structurally ruled out yet |
| **A115 TLS / dependency drift exposure** | keeper dependency + lockfile | ⚠️ MEDIUM ACTIVE-LATENT | `solana/Cargo.lock` still carries `rustls-webpki 0.103.9` and `0.101.7`; keeper outbound HTTPS trust remains below the patched floor for the current webpki advisory lane |
| **D26 frontend/domain hijack blast radius** | `docs/index.html`, `docs/app.js` | ❌ HIGH CARRY-FORWARD | `docs/index.html:6` still relies on **meta-only CSP**, and `docs/app.js:43-49` still embeds a full **64-byte devnet faucet signer secret** client-side. Devnet-only intent does not change the fact that every browser receives a reusable signer |
| **A75 MANUAL_ORACLE_MODE drift guard** | keeper `oracle.rs` + on-chain `update_oracle` path | ⚠️ MEDIUM CARRY-FORWARD | `keeper/src/oracle.rs:735-851` still enables manual oracle mode and writes externally validated prices through `ix_update_oracle` without an explicit keeper-side drift gate versus last trusted Pyth/TWAP anchor |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` `rebalance()` + `ProtocolState` | ⚠️ MEDIUM CARRY-FORWARD | `lib.rs:1571-1605` still gates commit/reveal only when **single-call** turnover crosses `LARGE_REBALANCE_THRESHOLD`; reviewed state still shows no cumulative cross-call drift accumulator |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD (DAY 53) | `microstable/security/audit-attestation.json` is still absent; critical-path deployment delta remains unattested |

### Today's Verdict
- New incidents found: **0 requiring a new named vector**
- New attack vectors added: **0**
- Reinforcements applied: **1** (**D27**)
- New **CRITICAL/HIGH** findings: **0 new**, but **D26 HIGH** and **B45 HIGH** remain active
- **External alert target (not sent by this cron per reporting rule)**: Discord channel `1468813323662524500`
- Blue-team priority is now:
  1. **Remove and rotate the client-side faucet signer immediately**; replace with a rate-limited backend faucet or pre-minted dev balances
  2. Add `security/audit-attestation.json` + CI/release gate
  3. Add provider-independent RPC quorum or degraded-mode privileged-action deny logic for keeper/manual paths
  4. Add explicit manual-price-vs-TWAP drift guard to fallback oracle path before `ix_update_oracle`
  5. Track cumulative cross-call rebalance drift for large-turnover commit/reveal admission
  6. Move CSP to HTTP headers and add SRI for vendored JS assets

## 2026-04-18 Daily Check

### Source Sweep (24h~7d window: 2026-04-11 to 2026-04-18 KST)
- Sources checked: rekt.news frontpage, hacked.slowmist.io, Immunefi blog index, Trail of Bits / OtterSec / Neodyme blog indexes, GitHub Advisory API spot checks (`solana`, `anchor`, `spl-token`, `spl token 2022`), plus local search-fallback for X/community chatter
- Brave Search API direct-query quota remained unreliable → local search-fallback used for community-query coverage
- **Confirmed in-window items**:
  1. **Rhea Finance** remains the latest code-level incident in-window that materially affects this skill, and it was already absorbed yesterday as an **A98 reinforcement**
  2. **rekt.news** frontpage still shows already-mapped items (**Hyperbridge / Drift / Resolv**); no fresh Solana-native code-level mechanism was exposed there in this sweep window
  3. **GitHub Advisory API** returned recent **webpki name-constraints** advisories plus unrelated ecosystem hits, but no fresh Solana/Anchor/SPL-specific advisory requiring a matrix expansion today
  4. **Trail of Bits / OtterSec / Neodyme / Immunefi** indexes produced no new Solana-specific exploit-research delta requiring a matrix update
  5. **X/community fallback search** returned no additional Solana exploit signal beyond already-tracked incidents

### New Vectors Added Today
- **0 NEW vectors**
- **0 reinforcements** requiring a matrix edit today

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A115 TLS / dependency drift exposure** | keeper dependency + lockfile | ⚠️ MEDIUM ACTIVE-LATENT | `solana/Cargo.lock` still carries `rustls-webpki 0.103.9` and `0.101.7` through the `reqwest` / `hyper-rustls` stack; no exploit path confirmed today, but fresh GHSA noise keeps this dependency lane live for attention |
| **D26 frontend/domain hijack blast radius** | `docs/index.html`, `docs/app.js` | ❌ HIGH NEW | `docs/app.js:43-49` still embeds a full **64-byte devnet faucet signer secret** client-side, while `docs/index.html:6` still relies on **meta-only CSP**. This is no longer just “low frontend hygiene” — the signing material is already publicly exposed to every browser that loads the dashboard |
| **A75 MANUAL_ORACLE_MODE drift guard** | keeper `oracle.rs` + on-chain `update_oracle` path | ⚠️ MEDIUM CARRY-FORWARD | `keeper/src/oracle.rs:743-851` still enables manual oracle mode, fetches externally validated prices, and sends `ix_update_oracle` without an explicit keeper-side TWAP/max-drift assertion before write |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` `rebalance()` + `ProtocolState` | ⚠️ MEDIUM CARRY-FORWARD | `lib.rs:1571-1605` still enforces commit/reveal only when **single-call** turnover crosses `LARGE_REBALANCE_THRESHOLD`; reviewed state still shows no cumulative cross-call drift accumulator |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD (DAY 49) | `microstable/security/audit-attestation.json` is still absent; critical-path deployment delta remains unattested |

### Today's Verdict
- New incidents found: **0 requiring matrix expansion**
- New attack vectors added: **0**
- New **CRITICAL/HIGH** findings: **1** — **D26 HIGH** (public frontend signer exposure) — plus **B45 HIGH carry-forward**
- **External alert target (not sent by this cron per reporting rule)**: Discord channel `1468813323662524500`
- Blue-team priority is now:
  1. **Remove and rotate the client-side faucet signer immediately**; replace with a rate-limited backend faucet or pre-minted dev balances
  2. Add `security/audit-attestation.json` + CI/release gate
  3. Add explicit manual-price-vs-TWAP drift guard to fallback oracle path before `ix_update_oracle`
  4. Track cumulative cross-call rebalance drift for large-turnover commit/reveal admission
  5. Move CSP to HTTP headers and add SRI for vendored JS assets

## 2026-04-16 Daily Check

### Source Sweep (24h~7d window: 2026-04-09 to 2026-04-16 KST)
- Sources checked: rekt.news frontpage/newsletter, hacked.slowmist.io, Solana ecosystem/security page (STRIDE/SIRN launch), Trail of Bits/OtterSec/Neodyme blog indexes, Immunefi blog, GitHub Advisory DB query page, plus local search-fallback checks for X/Immunefi/GHSA
- Brave Search API quota exhaustion persisted on direct query search → local search-fallback (SearXNG/Scrapling/DDG) used for query-based checks
- **Confirmed in-window items**:
  1. **Dango insurance-fund exploit** remains the only fresh code-level incident in-window requiring a recent matrix delta and is already mapped as **A114**
  2. **Hyperbridge / Polytope** remains an **A32 reinforcement**, not a separate new vector
  3. **Trust Wallet / HypurrFi-style domain or community-entry hijack cases** remain **D26** reinforcements only
  4. **Solana Foundation STRIDE/SIRN launch** is a defensive ecosystem response, not a new exploit primitive
  5. **GitHub Advisory / Solana-specific checks** produced no fresh Solana/Anchor/SPL-specific GHSA hit affecting the current Microstable stack in this window

### New Vectors Added Today
- **0 NEW vectors**
- **0 reinforcements** requiring a matrix edit today

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A114 Dango-style signed donation polarity inversion** | on-chain public amount paths + keeper amount serialization | ✅ DEFENDED / NOT ACTIVE TODAY | `lib.rs` public amount inputs reviewed today remain `u64`; no public insurance-fund / reserve-top-up instruction accepting a signed delta was found |
| **A94/B77 durable nonce admin takeover** | keeper tx flow + privileged on-chain paths | ✅ DEFENDED | `keeper/src/utils.rs` still signs fresh transactions using `get_latest_blockhash()` + `Transaction::new_signed_with_payer`; no durable nonce workflow observed |
| **A109 / META-49 executable config trust drift** | `solana/Anchor.toml` | ✅ SAFE TODAY | Reviewed `Anchor.toml` still has no `[hooks]` section, so the Anchor lifecycle-hook control-plane path is not active in the current tree |
| **D26 frontend/domain hijack blast radius** | `docs/index.html`, `docs/app.js` | ⚠️ LOW CARRY-FORWARD | CSP remains meta-only, vendored Solana web3 bundle still has no SRI hash, and `docs/app.js` still embeds a devnet faucet keypair client-side |
| **A75 MANUAL_ORACLE_MODE drift guard** | keeper `oracle.rs` + on-chain `update_oracle` path | ⚠️ MEDIUM CARRY-FORWARD | Manual fallback still fetches externally validated prices and writes on-chain through `ix_update_oracle` without explicit keeper-side max-drift assertion vs TWAP before write |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` `rebalance()` + `ProtocolState` | ⚠️ MEDIUM CARRY-FORWARD | Commit/reveal threshold is still enforced per-call; reviewed state still has no cross-slot cumulative drift accumulator |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD (DAY 47) | `microstable/security/audit-attestation.json` still absent; critical-path delta remains unattested |

### Today's Verdict
- New incidents found: **0 requiring matrix expansion**
- New attack vectors added: **0**
- New **CRITICAL/HIGH** findings: **0** beyond **B45 HIGH carry-forward**
- Blue-team priority remains unchanged:
  1. Add `security/audit-attestation.json` + CI/release gate
  2. Add explicit manual-price-vs-TWAP drift guard to fallback oracle path
  3. Track cumulative cross-call rebalance drift for large-turnover commit/reveal admission
  4. Move CSP to headers, add SRI, and keep browser-side devnet/test material out of dashboard assets

## 2026-04-15 Daily Check

### Source Sweep (24h~7d window: 2026-04-08 to 2026-04-15 KST)
- Sources checked: rekt.news frontpage/newsletter, hacked.slowmist.io, Solana ecosystem/security pages, Trail of Bits/OtterSec/Neodyme blog indexes, fallback query checks for Immunefi/X/Twitter, plus Dango incident cross-read via web_fetch
- Brave Search API quota exhaustion persisted on direct query search → local search-fallback (SearXNG/Scrapling/DDG) used for query-based checks
- **Confirmed in-window items**:
  1. **Dango insurance-fund exploit** (2026-04-13 disclosure window) — public donation logic failed to enforce positive-amount semantics; mapped as **A114 NEW**, not generic A10-only
  2. **GitHub advisory / Solana-specific checks** produced no fresh Solana/Anchor/SPL-specific GHSA hit affecting current Microstable stack in this window
  3. **Trail of Bits / OtterSec / Neodyme indexes** showed no new Solana-specific exploit-research post in-window requiring matrix expansion
  4. **rekt.news / SlowMist / ecosystem checks** did not surface an additional code-level Solana-native exploit in-window requiring a second matrix delta today

### New Vectors Added Today
- **1 NEW vector**: **A114 Signed-Amount Donation Polarity Inversion / Insurance-Fund Drain**
- **0 reinforcements** beyond the new vector entry

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A114 Dango-style signed donation polarity inversion** | on-chain public amount paths + keeper amount serialization | ✅ DEFENDED / NOT ACTIVE TODAY | `lib.rs` public amount inputs reviewed today remain `u64`; no public insurance-fund / reserve-top-up instruction accepting signed delta was found |
| **A94/B77 durable nonce admin takeover** | keeper tx flow + privileged on-chain paths | ✅ DEFENDED | `keeper/src/utils.rs` still signs fresh transactions using `get_latest_blockhash()` + `Transaction::new_signed_with_payer`; no durable nonce workflow observed |
| **D26 frontend/domain hijack blast radius** | `docs/index.html`, `docs/app.js` | ⚠️ LOW CARRY-FORWARD | CSP remains meta-only, vendored Solana web3 bundle still has no SRI hash, browser-side devnet-only state persists in `docs/app.js` |
| **A75 MANUAL_ORACLE_MODE drift guard** | keeper `oracle.rs` + on-chain `update_oracle` path | ⚠️ MEDIUM CARRY-FORWARD | Manual fallback still fetches externally validated prices and writes on-chain without explicit keeper-side max-drift assertion vs TWAP before write |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` `rebalance()` + `ProtocolState` | ⚠️ MEDIUM CARRY-FORWARD | Commit/reveal threshold is still enforced per-call; reviewed state still has no cross-slot cumulative drift accumulator |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD (DAY 46) | `microstable/security/audit-attestation.json` still absent; critical-path delta remains unattested |

### Today's Verdict
- New incidents found: **1 requiring matrix expansion**
- New attack vectors added: **1** (**A114**)
- New **CRITICAL/HIGH** findings: **0** beyond **B45 HIGH carry-forward**
- Blue-team priority remains unchanged:
  1. Add `security/audit-attestation.json` + CI/release gate
  2. Add explicit manual-price-vs-TWAP drift guard to fallback oracle path
  3. Move CSP to headers, add SRI, and keep browser-side devnet/test material out of production dashboard assets

## 2026-04-14 Daily Check

### Source Sweep (24h~7d window: 2026-04-07 to 2026-04-14 KST)
- Sources checked: rekt.news frontpage/newsletter, hacked.slowmist.io, Solana ecosystem security page, Trail of Bits/OtterSec/Neodyme blog indexes, GitHub Advisory API spot checks, SearXNG fallback for Immunefi/X queries
- Brave Search API quota exhaustion persisted on direct web search → SearXNG fallback used for query-based checks
- **Confirmed in-window items**:
  1. **Hyperbridge / Polytope Labs token gateway** (2026-04-13) — confirmed forged state-proof exploit in the intended relay path; mapped as **A32 reinforcement**, not a new vector
  2. **GitHub Advisory API cross-checks** produced no fresh Solana/Anchor/SPL-specific GHSA hit affecting current Microstable stack in this window
  3. **Trail of Bits / OtterSec / Neodyme indexes** showed no new Solana-specific exploit-research post in-window requiring matrix expansion
  4. **Solana ecosystem security announcement** added ecosystem-program context only (STRIDE/SIRN); no new code-level exploit mechanism requiring a matrix delta
- No new on-chain Solana exploit with public code-level mechanism requiring matrix expansion in this sweep window.

### New Vectors Added Today
- **0 NEW vectors**
- **1 reinforcement applied**: **A32 Cross-Chain Bridge Message Forgery** (Hyperbridge forged state-proof → admin/minter seizure)

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A32 Hyperbridge-style bridge proof forgery** | on-chain + keeper architecture | ✅ NOT APPLICABLE / DEFENDED TODAY | No Wormhole / IBC / bridge receiver path present in `lib.rs` or keeper flow; no cross-chain message credit path to abuse |
| **D48 logger-path stage-2 fetch** | `solana/Cargo.lock`, `keeper/Cargo.toml` | ✅ SAFE TODAY | Logging deps remain `tracing` / `tracing-subscriber`; no `logprinter` / `logtrace` evidence in lockfile or keeper manifest |
| **A109 / META-49 executable config trust drift** | `solana/Anchor.toml` | ✅ SAFE TODAY | `grep` confirms no `[hooks]` section, so Anchor lifecycle-hook control-plane path is still absent |
| **A94/B77 durable nonce admin takeover** | keeper tx flow + privileged on-chain paths | ✅ DEFENDED | `keeper/src/utils.rs` still signs fresh transactions using `get_latest_blockhash()` + `Transaction::new_signed_with_payer`; no durable nonce workflow observed |
| **D26 frontend/domain hijack blast radius** | `docs/index.html`, `docs/app.js` | ⚠️ LOW CARRY-FORWARD | CSP remains meta-only, vendored Solana web3 bundle has no SRI hash, devnet faucet keypair remains embedded client-side |
| **A75 MANUAL_ORACLE_MODE drift guard** | keeper `oracle.rs` + on-chain `update_oracle` path | ⚠️ MEDIUM CARRY-FORWARD | Manual fallback still fetches externally validated prices and writes on-chain without explicit keeper-side max-drift assertion vs TWAP before write |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` `rebalance()` + `ProtocolState` | ⚠️ MEDIUM CARRY-FORWARD | Commit/reveal threshold is enforced per-call; reviewed state still has no cross-slot cumulative drift accumulator |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD (DAY 45) | `microstable/security/audit-attestation.json` absent; critical-path delta remains unattested |

### Today's Verdict
- New incidents found: **1 requiring reinforcement only**
- New attack vectors added: **0**
- New **CRITICAL/HIGH** findings: **0** beyond **B45 HIGH carry-forward**
- Blue-team priority remains unchanged:
  1. Add `security/audit-attestation.json` + CI/release gate
  2. Add explicit manual-price-vs-TWAP drift guard to fallback oracle path
  3. Move CSP to headers, add SRI, remove client-side faucet keypair

## 2026-04-12 Daily Check

### Source Sweep (24h~7d window: 2026-04-05 to 2026-04-12 KST)
- Sources checked: rekt.news frontpage, hacked.slowmist.io, GitHub advisories query/fallback, Trail of Bits/OtterSec/Neodyme blog indexes, SearXNG fallback for Immunefi/X queries
- Brave Search API quota exhaustion persisted on direct web search → SearXNG fallback used for query-based checks
- **Confirmed in-window items**:
  1. **Drift / Resolv / TMM** remained already-mapped cases; no newly disclosed Solana-native code-level mechanism surfaced since the 2026-04-11 cycle
  2. **GitHub advisories fallback checks** produced no fresh Solana/Anchor/SPL-specific GHSA hit affecting current Microstable stack in this window
  3. **Trail of Bits / OtterSec / Neodyme indexes** showed no new Solana-specific exploit-research post in-window requiring matrix expansion
  4. **Immunefi/X fallback checks** returned no additional confirmed, code-level public disclosure requiring a new vector
- No new on-chain Solana exploit with public code-level mechanism requiring matrix expansion in this sweep window.

### New Vectors Added Today
- **0 NEW vectors**
- **0 reinforcements applied to matrix**

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A109 / META-49 executable config trust drift** | `solana/Anchor.toml` | ✅ SAFE TODAY | `grep` confirms no `[hooks]` section, so Anchor 1.0 lifecycle-hook control-plane path is not present today |
| **A94/B77 durable nonce admin takeover** | keeper tx flow + privileged on-chain paths | ✅ DEFENDED | `keeper/src/utils.rs` signs fresh transactions using `get_latest_blockhash()` + `Transaction::new_signed_with_payer`; no durable nonce workflow observed |
| **D26 frontend/domain hijack blast radius** | `docs/index.html`, `docs/app.js` | ⚠️ LOW CARRY-FORWARD | CSP is meta-only, vendored Solana web3 bundle has no SRI hash, devnet faucet keypair remains embedded client-side |
| **A75 MANUAL_ORACLE_MODE drift guard** | keeper `oracle.rs` + on-chain `update_oracle` path | ⚠️ MEDIUM CARRY-FORWARD | Manual fallback still fetches externally validated prices and writes on-chain without explicit fallback-path max-drift assertion vs TWAP before write |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` `rebalance()` + `ProtocolState` | ⚠️ MEDIUM CARRY-FORWARD | Commit/reveal threshold is enforced per-call; reviewed state still has no cross-slot cumulative drift accumulator |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD (DAY 43) | `microstable/security/audit-attestation.json` absent; critical-path delta remains unattested |

### Today's Verdict
- New incidents found: **0 requiring matrix change**
- New attack vectors added: **0**
- New **CRITICAL/HIGH** findings: **0** beyond **B45 HIGH carry-forward**
- Blue-team priority remains unchanged:
  1. Add `security/audit-attestation.json` + CI/release gate
  2. Add explicit manual-price-vs-TWAP drift guard to fallback oracle path
  3. Move CSP to headers, add SRI, remove client-side faucet keypair

## 2026-04-11 Daily Check

### Source Sweep (24h~7d window: 2026-04-04 to 2026-04-11 KST)
- Sources checked: rekt.news frontpage, hacked.slowmist.io, Solana ecosystem security page, GitHub Advisory API, Trail of Bits/OtterSec/Neodyme blog indexes, SearXNG fallback for Immunefi/X queries
- Brave Search API quota exhaustion persisted on direct web search → SearXNG fallback used for query-based checks
- **Confirmed in-window items**:
  1. **TMM/USDT** (2026-04-05, BNB Chain, $1.665M) — already mapped as **A107**; no new vector required
  2. **HypurrFi** (2026-04-04) — domain hijack only; reinforces **D26**; no new vector required
  3. **Denaria** (2026-04-05, ~$165K) — public incident exists, but no code-level mechanism disclosed yet; excluded from matrix delta
  4. **GitHub advisories 2026-04-09/10** — Wasmtime issues present, but no Solana/Anchor/SPL-specific GHSA affecting current Microstable stack
- No new on-chain Solana exploit with public code-level mechanism requiring matrix expansion in this sweep window.

### New Vectors Added Today
- **0 NEW vectors**
- **0 reinforcements applied to matrix** (all relevant in-window patterns already covered)

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A107 TMM dead-address burn reserve desync** | on-chain + keeper architecture | ✅ NOT APPLICABLE / DEFENDED | No AMM pair reserve accounting, no burnable protocol token path, stablecoin-only collateral ATAs |
| **A94/B77 durable nonce admin takeover** | keeper tx flow + privileged on-chain paths | ✅ DEFENDED | Keeper uses fresh `get_latest_blockhash()`; no durable nonce accounts or pre-signed multisig governance workflow |
| **D26 frontend/domain hijack blast radius** | `docs/index.html`, `docs/app.js` | ⚠️ LOW CARRY-FORWARD | CSP is meta-only, vendored Solana web3 bundle has no SRI hash, devnet faucet keypair remains embedded client-side |
| **A75 MANUAL_ORACLE_MODE drift guard** | keeper `oracle.rs` + on-chain `update_oracle` path | ⚠️ MEDIUM CARRY-FORWARD | Manual fallback still fetches externally validated prices and writes on-chain without explicit fallback-path max-drift assertion vs TWAP before write |
| **A43 cumulative sub-threshold rebalance drift** | `lib.rs` `rebalance()` | ⚠️ MEDIUM CARRY-FORWARD | Commit/reveal threshold is per-call; no cross-slot cumulative drift accumulator observed in reviewed path |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD (DAY 42) | `microstable/security/audit-attestation.json` absent; critical-path delta remains unattested |

### Today's Verdict
- New incidents found: **3 relevant + 1 advisory batch**, but all were already covered or lacked public mechanism
- New attack vectors added: **0**
- New **CRITICAL/HIGH** findings: **0** beyond **B45 HIGH carry-forward**
- Blue-team priority remains unchanged:
  1. Add `security/audit-attestation.json` + CI/release gate
  2. Add explicit manual-price-vs-TWAP drift guard to fallback oracle path
  3. Move CSP to headers, add SRI, remove client-side faucet keypair

## 2026-03-28 Daily Check

### Source Sweep (24h~7d window: 2026-03-21 to 2026-03-28 KST)
- Sources checked: rekt.news (frontpage + newsletter.rekt.news 2026-03-23 issue), hacked.slowmist.io, rustsec.org/advisories, search-fallback (SearXNG), web_fetch (dTRINITY NomosLabs detail, RUSTSEC-2026-0049 rustls-webpki)
- Brave Search API quota exhausted → SearXNG fallback used throughout
- **New confirmed items in window**:
  1. **March 26 malicious Rust crate batch** (RUSTSEC-2023-0104~0124): 15+ Rust crates confirmed malicious removed from crates.io on 2026-03-26. Targets Windows service wrappers, Monero tooling, Tauri UI, OpenVPN Rust binding. → **D28 reinforcement** added to attack-matrix.md + incidents doc.
  2. **RUSTSEC-2026-0049** (rustls-webpki CRL matching, March 20, 2026): CRL Distribution Point matching flaw — "limited impact" per advisory (requires compromised CA first). CVSS not listed. Not relevant to Microstable keeper (no rustls-webpki dep in keeper).
  3. **dTRINITY** (2026-03-17, $257K) — already in matrix as A68; comprehensive incidents doc already has full entry (confirmed in file). No matrix change required.
- No new on-chain Solana exploit with public mechanism between 2026-03-23 and 2026-03-28.

### New Vectors Added Today
- **0 NEW vectors**
- **1 reinforcement**: **D28** (Rust crate malicious-code batch, March 26, 2026)

### Microstable Code Sweep

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **D28 March 26 crate batch** | keeper Cargo.lock | ✅ SAFE | grep confirms 0 matches for all 15+ named malicious crates in keeper build tree |
| **A68 dTRINITY first-depositor / index inflation** | lib.rs mint/redeem/deposit logic | ✅ NOT APPLICABLE | Microstable uses on-chain instruction-tracked accounting (total_deposits field, slot flow caps). ERC4626-style vault share inflation attack surface does not exist in Solana Anchor account model. |
| **RUSTSEC-2026-0049 rustls-webpki** | keeper deps | ✅ N/A | No rustls-webpki in keeper Cargo.lock |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD (DAY 23) | audit-attestation.json absent; full unattested delta persists |
| **A43 Commit/Reveal Threshold Circumvention** | lib.rs rebalance() | ⚠️ MEDIUM CARRY-FORWARD | No cumulative drift tracking in rebalance(); LARGE_REBALANCE_THRESHOLD constant exists (line 130) but no cross-slot accumulator |
| **B44 SPL Token Delegate Drain** | lib.rs mint() | ⚠️ MEDIUM CARRY-FORWARD | No `delegate.is_none()` check in mint() (grep: no DelegateNotAllowed error, no delegate field validation) |
| **A75 MANUAL_ORACLE_MODE TWAP Drift Guard Missing** | keeper / oracle write path | ⚠️ MEDIUM CARRY-FORWARD | manual_oracle_mode_expiry_slot (line 2655 lib.rs) enforced but no on-chain `assert(|manual_price - twap| <= MAX_DRIFT_BPS)` in write path |

### Today's Verdict
- New incidents found: **2** (D28 crate batch; dTRINITY already in matrix)
- New attack vectors added: **0**
- New **CRITICAL/HIGH** findings: **0**
- All existing carry-forwards unchanged: **B45 HIGH (DAY 23)**, **A43 MEDIUM**, **B44 MEDIUM**, **A75 MEDIUM**
- Microstable code-level status: **no actionable new high-severity regression** from today's sweep

---



## 2026-03-27 Daily Check

### Source Sweep (24h~7d window: 2026-03-20 to 2026-03-27 KST)
- Sources checked: rekt.news / newsletter.rekt.news, SlowMist, Hacker News + Brave fallback equivalents, GitHub Advisory (web_search + web_fetch), Trail of Bits/Neodyme/OtterSec index pages, X/Twitter hashtag scan.
- Confirmed incident in window: **GHSA-8f57-hh49-gmqf** (2026-03-26) — `@solana-ipfs/sdk` compromise in npm ecosystem (`vulnerable_version_range: >=0`, no patched version).
- No additional on-chain Solana protocol exploit with confirmed mechanism published between 2026-03-20 and 2026-03-27 that was not already in matrix.
- Existing matrix already includes 2026 reinforcement entries for Neutrl, Venus, DBXen, bonk.fun, dTRINITY, etc. No novel mechanism beyond D28 reinforcement today.

### New Vectors Added Today
- **0 NEW vectors**
- **1 reinforcement candidate**: **D28 Supply Chain** (direct malicious NPM package risk) — no matrix ID extension required.

### 90-Vector Sweep Focus (carry-forward + today)
- Targeted verification performed for all currently open carry-forwards and today’s reinforcement points.

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **D28 Supply Chain** (`@solana-ipfs/sdk` NPM advisory) | off-chain tooling/runtime boundary | ⚠️ MEDIUM-OPEN (N/A for on-chain logic) | Advisory confirms any host running package is potentially fully compromised; rotate keys/certs from clean device. No direct Smart-Contract-path effect observed in current files, but high trust-boundary risk for keeper/dev workflows. |
| **B45 Audit Attestation Gap** | all code | ❌ HIGH CARRY-FORWARD (DAY 22) | audit-attestation.json absent; full unattested delta persists |
| A43 Commit/Reveal Threshold Circumvention | lib.rs rebalance() | ⚠️ MEDIUM CARRY-FORWARD | No cumulative drift tracking |
| B44 SPL Token Delegate Drain | lib.rs mint() | ⚠️ MEDIUM CARRY-FORWARD | No delegate.is_none() check in mint() |
| A75 MANUAL_ORACLE_MODE TWAP Drift Guard Missing | keeper / oracle write path | ⚠️ MEDIUM CARRY-FORWARD | Manual price write path lacks explicit TWAP-drift assertion in current code |
| D26 Frontend Compromise / CSP | docs/index.html | ✅ N/A | CSP meta exists (`script-src 'self'`) and connect-src allowlist; no newly introduced high-risk frontend regression observed |

### Today's Verdict
- New incidents found: **1** (GitHub advisory only)
- New attack vectors added: **0**
- New **CRITICAL/HIGH** findings: **0**
- All existing carry-forwards unchanged and still prioritized: **B45 HIGH**, **A43 MEDIUM**, **B44 MEDIUM**, **A75 MEDIUM**.
- Microstable code-level status: **no actionable new high-severity regression** from today's sweep.


## 2026-03-24 Daily Check

### Source Sweep (24h window: 2026-03-23 to 2026-03-24 KST)
- Sources checked: rekt.news (frontpage, /aave-rekt, /venus-protocol-rekt4, /solv-rekt), cryptotimes.io (USR/Resolv Labs exploit), Brave Search (DeFi hacks March 2026), web_fetch fallback for all above
- **3 new incidents** confirmed with code-level mechanisms in the sweep window:
  1. **Resolv Labs USR Stablecoin** (2026-03-22, ~$25M realized / $80M minted) — A72 NEW VECTOR
  2. **Venus Protocol Rekt4** (2026-03-15, $3.7M) — A73 NEW VECTOR
  3. **Aave wstETH CAPO Misconfiguration** (2026-03-10, $27.78M) — B49 NEW VECTOR
- 1 additional incident noted (Solv BRO vault 2026-03-05, $2.73M — A46 already in matrix; confirmed rekt.news writeup)
- No new Solana-native on-chain smart contract exploits with fund loss in this window beyond those already mapped.

### New Vectors Added Today (2026-03-24)

| Vector | Incident | Date | Category | Loss |
|--------|---------|------|----------|------|
| **A72 (NEW): Privileged Minter EOA Key Compromise + Absent On-Chain Mint Cap** | Resolv Labs USR Stablecoin | 2026-03-22 | Key Compromise + Logic Bug Architecture | ~$25M realized ($80M minted) |
| **A73 (NEW): Long-Horizon Collateral Dominance + Donation Supply-Cap Bypass** | Venus Protocol Rekt4 (BNB Chain) | 2026-03-15 | Flash Loan + Price Manipulation + Economic | $3.7M extracted / $2.15M bad debt |
| **B49 (NEW): Risk-Oracle Anti-Manipulation Guard Misconfiguration → Mass Liquidation** | Aave wstETH CAPO (Ethereum) | 2026-03-10 | Oracle + Config + No Attacker Required | $27.78M healthy positions liquidated |

**A72 Technical Summary (Resolv Labs USR, 2026-03-22, ~$25M)**:
- SERVICE_ROLE was a single EOA (not multisig) with direct mint authority over `requestSwap`/`completeSwap`
- No on-chain validation of mint amounts — no max cap, no oracle cross-check, no supply guard
- Attacker deposited ~$150K USDC and minted ~80M USR (400–500× inflation) via compromised key
- USR depegged from $1.00 → $0.025; converted to ETH via Curve/Uniswap/KyberSwap
- Root cause: ARCHITECTURAL — trusted off-chain role with no on-chain invariant enforcement
- Distinguishes from B15 (key theft): B15 is the trigger; A72 is the design failure that made the trigger lethal

**A73 Technical Summary (Venus Protocol Rekt4, 2026-03-15, $3.7M)**:
- 9-month patience: attacker accumulated 84% of THE token supply cap on Venus
- Donation attack bypassed supply cap (token.transfer to vToken contract → raw balance inflated, supply cap accounting unchanged)
- Mango-style recursive borrow on thin THE/USD liquidity → $3.7M extracted
- Team dismissed identical finding from 2023 Code4rena audit: "supported behavior, no negative side effects"
- Flash loan NOT required — attacker used own patient capital accumulation

**B49 Technical Summary (Aave CAPO, 2026-03-10, $27.78M)**:
- Zero attacker. Chaos Labs Edge Risk engine computed incorrect CAPO parameter for wstETH
- New cap = 2.85% below live market price → immediate 2.85% collateral haircut for all wstETH positions
- AgentHub executed in 1 block → 34 accounts, 10,938 wstETH ($27.78M) liquidated
- First documented large-scale "Defender-Induced Oracle Failure" via automated risk parameter system
- Distinct from A3 (external oracle manipulation) and B18 (attacker config injection)

### Full 90-Vector Microstable Security Check (2026-03-24)

**A72 — Privileged Minter EOA + Absent Mint Cap**
- `lib.rs` `mint()` instruction: USER-SIGNED (`authority: ctx.accounts.user`). Keeper has NO ability to initiate mints on behalf of users.
- On-chain caps enforced in `mint()`: `MAX_COLLATERAL_AMOUNT`, per-TX cap (`MAX_MINT_PER_TX_PPM = 2%`), per-slot cap (`DEFAULT_MAX_MINT_PER_SLOT_PPM = 6%`), CR check, depeg pause, oracle confidence + staleness.
- No SERVICE_ROLE equivalent with direct mint authority exists. ✅ **DEFENDED — A72 architectural failure class not present**

**A73 — Long-Horizon Collateral Dominance + Donation Supply-Cap Bypass**
- `lib.rs` tracks `total_deposits` as explicit accounting field (updated only via `mint()`, `redeem()`, `rebalance()`). Direct SPL token transfers to vault ATAs do NOT update `total_deposits`. ✅
- Microstable is not a lending market with supply cap admission for user-supplied collateral assets — no "collateral listing" with AMM-based spot price. ✅
- No supply cap governance mechanism with raw-balance oracle read path. ✅
- **Known-dismissed finding audit**: No Code4rena-style dismissed findings for Microstable in available audit records. B45 (unattested 3,281-line delta) remains the open risk. ✅ **DEFENDED — A73 direct path not applicable; B45 remains**

**B49 — Risk Oracle Anti-Manipulation Guard Misconfiguration**
- Microstable uses Pyth oracle + keeper `oracle_write_authority`. No CAPO-style automated risk engine.
- `MANUAL_ORACLE_MODE` is time-boxed to 120 slots max, requires cooldown (HIGH-03 fix). ✅
- No automated risk parameter update pipeline (no Chaos Labs / Edge Risk equivalent). ✅
- **Latent risk**: If automated fee rate / CR_TARGET / collateral weight adjustment is ever added → pre-execution sanity gate and liquidation-impact simulation are mandatory before first use.
- ✅ **NOT APPLICABLE (current architecture) — Latent MEDIUM if automated risk oracle ever added**

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A72 Privileged Minter EOA + Absent Cap** | lib.rs mint() | ✅ DEFENDED | User-signed only; multiple on-chain flow caps; no SERVICE_ROLE mint path |
| **A73 Donation Supply-Cap Bypass** | lib.rs total_deposits | ✅ DEFENDED | Accounting field (not raw balance); not a lending market; no spot-price oracle for supply cap |
| **B49 Risk Oracle Misconfiguration** | Keeper / Oracle write path | ✅ NOT APPLICABLE | No automated risk engine; MANUAL_ORACLE_MODE time-boxed 120 slots |
| A59 DEX Aggregator Thin-Pool (carry-forward) | All | ✅ NOT APPLICABLE | No DEX integration |
| **B45 Audit Attestation Gap** | All on-chain code | ❌ HIGH CARRY-FORWARD (DAY 18) | audit-attestation.json absent; unattested delta persists |
| A43 Commit/Reveal Threshold Circumvention | lib.rs rebalance() | ⚠️ MEDIUM CARRY-FORWARD | No cumulative drift tracking |
| B44 SPL Token Delegate Drain | lib.rs mint() | ⚠️ MEDIUM CARRY-FORWARD | No delegate.is_none() check in mint() |
| D43 Security-Tooling Inversion | pages.yml | ⚠️ LOW CARRY-FORWARD | No Trivy; SHA-pin gap |

### Open Carry-Forwards (Priority Order)

| Priority | ID | Days Open | Description | Fix |
|----------|-----|-----------|-------------|-----|
| ❌ HIGH | B45 | DAY 18 | audit-attestation.json absent; 3,281-line unattested delta | Create attestation + CI gate |
| ⚠️ MEDIUM | A43 | DAY ~15 | No cumulative drift accumulator in rebalance() | Add drift tracking |
| ⚠️ MEDIUM | B44 | DAY ~15 | No delegate.is_none() check in mint() | Add check |
| ⚠️ LOW | D43 | DAY 3 | GitHub Actions tag vs. SHA pinning | SHA-pin |

### Today's Verdict
- New incidents found: **3 (USR/Resolv 2026-03-22, Venus Rekt4 2026-03-15, Aave CAPO 2026-03-10)**
- New attack vectors added: **3 (A72, A73, B49)**
- Microstable findings: **0 CRITICAL / 0 HIGH new** / **0 MEDIUM new** / **0 LOW new**
- All 3 new vectors: ✅ DEFENDED or ✅ NOT APPLICABLE for current Microstable architecture
- Carry-forward: B45 HIGH (DAY 18), A43 MEDIUM, B44 MEDIUM, D43 LOW
- Matrix: **90 vectors** total (87 pre-today + 3 new 2026-03-24)


---

## 2026-03-23 Daily Check

### Source Sweep (72h window: 2026-03-20 to 2026-03-23 KST)
- Sources checked: rekt.news (frontpage + leaderboard web_fetch), cryptotimes.io (Movie Token CertiK analysis), theblock.co/thedefiant (CoWSwap/Aave post-mortems), ainvest.com, SearXNG fallback
- **2 new incidents** confirmed in sweep window with code-level mechanisms:
  1. **Aave/CoWSwap Thin-Pool Routing** (2026-03-12, $50M user loss) — mapped to A59 (NEW)
  2. **Movie Token Burn-to-LP Double-Count** (2026-03-10, $242K, BSC) — reinforces A2+A10
- **3 vectors already added** by 3/22 run (A56, A57, A58 — Token-2022 + Anchor v1.0 from Neodyme research)
- No new Solana-specific on-chain exploits with fund loss in this 72h window

### New Vectors Added Today (2026-03-23)

| Vector | Incident | Date | Category | Loss |
|--------|---------|------|----------|------|
| **A59 (NEW): DEX Aggregator Solver Race-to-Minimum / Interface-Mediated Thin-Pool Routing Loss** | Aave/CoWSwap $50M Thin-Pool Routing | 2026-03-12 | Economic / Interface Layer | $50M user loss (no attacker; AMM price impact + post-trade arb) |
| A2+A10 reinforcement: Deflationary-Token Burn-to-LP Direct Write | Movie Token (MT) BSC exploit | 2026-03-10 | Logic Bug + Flash Loan | $242K |

**A59 Technical Summary (Aave/CoWSwap, 2026-03-12)**:
- User signed CoW intent: sell $50.4M aEthUSDT, min buy = 324.94 AAVE (already priced at 99.9% price impact from CoW explorer quote)
- CoW solver selected path: aEthUSDT burn → $50.4M USDT → 17,957 WETH (Uniswap V3, clean) → 327.24 AAVE via SushiSwap AAVE/WETH pool ($73K liquidity, 17.65 WETH reserve)
- 17,957 WETH pushed into 17.65 WETH reserve = 1,017× pool capacity → AMM surrendered all AAVE inventory
- Every contract executed correctly; 327.24 AAVE > signed 324.94 minimum
- Root cause: solver optimizes to meet minimum constraint, not to maximize expected value; price-impact vs. slippage conflation in UI
- Aftermath: Aave Shield (>25% price impact block announced); Aave + CoW DAO pledged fee refunds

### Full Vector Sweep (A59 + carry-forwards)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A59 DEX Aggregator Thin-Pool Routing** | All Microstable code | ✅ NOT APPLICABLE | No DEX aggregator integration; keeper-direct rebalance via vault state; no user collateral swap interface; no CoW/solver integration |
| A2+A10 Movie Token Burn-to-LP | lib.rs mint/redeem | ✅ NOT APPLICABLE | MSTB has no deflationary burn-to-LP function; Pyth oracle (not AMM-based pricing); collateral is 3rd-party stablecoins |
| **B45 Audit Attestation Gap** | All on-chain code | ❌ HIGH CARRY-FORWARD (DAY 17) | audit-attestation.json still absent; unattested 3,281-line delta persists since DAY 1 |
| A43 Commit/Reveal Threshold Circumvention | lib.rs rebalance() | ⚠️ MEDIUM CARRY-FORWARD | No cumulative drift tracking; per-call threshold only |
| B44 SPL Token Delegate Drain | lib.rs mint() | ⚠️ MEDIUM CARRY-FORWARD | No delegate.is_none() check in mint() path |
| A57 Anchor Shadow IDL Migration | keeper/Cargo.toml + programs/Cargo.toml | ✅ DEFENDED | Verified: keeper anchor-client = "0.31.1", on-chain anchor-lang = "0.31.1" — both match. Migration window NOT open. Anchor v1.0.0-rc.5 exists but neither side has adopted it yet. |
| D43 Security-Tooling Inversion | pages.yml | ⚠️ LOW CARRY-FORWARD | No Trivy; tag-pin without SHA structural gap |
| A56 Token-2022 ExtraAccountMeta Injection | lib.rs collateral | ✅ NOT APPLICABLE NOW | SPL Token only; LATENT HIGH if Token-2022 added |
| A58 Token-2022 Transfer Fee Accounting | lib.rs deposit | ✅ NOT APPLICABLE NOW | SPL Token only; LATENT HIGH if Token-2022 added |

### Open Carry-Forwards (Priority Order)

| Priority | ID | Days Open | Description | Fix |
|----------|-----|-----------|-------------|-----|
| ❌ HIGH | B45 | DAY 17 | audit-attestation.json absent; 3,281-line unattested delta | Create attestation artifact |
| ⚠️ MEDIUM | A43 | DAY ~14 | No cumulative drift accumulator in rebalance() | Add drift tracking |
| ⚠️ MEDIUM | B44 | DAY ~14 | No delegate.is_none() check in mint() | Add check |
| ✅ CLOSED | A57 | N/A | Anchor v1.0.0-rc.5 released but both keeper+on-chain on 0.31.1 | No action needed now |
| ⚠️ LOW | D43 | DAY 2 | GitHub Actions tag vs. SHA pinning | SHA-pin all workflow actions |

**No new CRITICAL or HIGH findings for Microstable today.**

---

## 2026-03-21 Daily Check

### Source Sweep (24h window: 2026-03-20 to 2026-03-21 KST)
- Sources checked: SlowMist hacked.slowmist.io (web_fetch), rekt.news (web_fetch), Brave web_search (DeFi/Solana/Immunefi/supply-chain), Wiz blog (Trivy TeamPCP), The Hacker News, CryptoTimes (Neutrl), Socket Security
- **0 new DeFi smart contract exploits** with on-chain fund loss in 24h window (last confirmed: Neutrl DNS hijack 2026-03-19, loss TBD/unknown)
- **1 new CI/CD infrastructure supply chain attack**: Trivy v0.69.4 / TeamPCP (2026-03-19, CVE-2026-28353) — security-tooling inversion, force-push tag hijack, crypto wallet credentials targeted
- **Matrix status**: 83 vectors (pre-today) → **84 vectors** after D43 addition

### New Vectors Added Today

| Vector | Incident | Date | Category | Loss |
|--------|---------|------|----------|------|
| **D43 (NEW): Security-Tooling Inversion — Trusted CI/CD Scanner Compromised via Force-Push Tag Hijack** | Trivy v0.69.4 / TeamPCP / CVE-2026-28353 | 2026-03-19 | Infrastructure / Supply Chain / CI-CD | N/A (credential theft; potential B15 cascades) |

**D43 Technical Summary**: TeamPCP (threat actor) retained GitHub credentials from incomplete containment of Feb 28 hackerbot-claw incident. Used retained aqua-bot service account to:
1. Spoof commits to `aquasecurity/trivy` (impersonating user DmitriyLewen) → push v0.69.4 tag triggering release
2. Publish backdoored binaries to GitHub Releases, Docker Hub, GHCR, ECR
3. Force-push 75/76 `trivy-action` tags to malicious commits (no new release, no branch push — bypasses standard review triggers)
4. Force-push 7 `setup-trivy` tags
5. Steal additional Aqua credentials: GPG keys, Docker Hub, Twitter, Slack
Malicious binary runs legitimate Trivy + credential stealer in parallel. 3-stage payload: memory scrape (Runner.Worker process, SSH keys, cloud creds, **crypto wallet files**) → AES-256+RSA-4096 encrypt → exfil to `scan.aquasecurtiy[.]org` (typosquat). Developer machine persistence via systemd `sysmon.py` polling ICP C2. CVE: CVE-2026-28353.
Source: https://www.wiz.io/blog/trivy-compromised-teampcp-supply-chain-attack | https://thehackernews.com/2026/03/trivy-security-scanner-github-actions.html

### Microstable D43 Assessment

**Verdict: ⚠️ LOW RISK (Partial)**

**Evidence chain** (actual code read):
- `microstable/.github/workflows/pages.yml` EXAMINED ✅ — no `aquasecurity/trivy-action` or `aquasecurity/setup-trivy` in use. D43 blast radius **does not apply directly**.
- Pipeline only deploys static `docs/` to GitHub Pages via official GitHub-maintained actions (`actions/checkout@v4`, `actions/configure-pages@v5`, `actions/upload-pages-artifact@v3`, `actions/deploy-pages@v4`)
- Keeper builds not observed in any CI pipeline (appear to be local builds)

**Residual risk (structural, not D43-specific)**:
- All 4 GitHub Actions references use TAG pinning (`@v4`, `@v5`, etc.) WITHOUT SHA pinning
- If any of these officially-maintained actions are ever compromised via the same force-push tag pattern, the build pipeline will silently receive malicious payloads
- GitHub official actions are significantly lower risk than third-party (Aqua Security) actions, but not zero-risk

**Finding classification**: ⚠️ LOW — no current D43 exposure, but structural GitHub Actions SHA-pinning gap present. **No CRITICAL/HIGH escalation required.**

**Recommended fix (non-urgent)**:
```yaml
# pages.yml — replace tag references with SHA pins:
- uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683  # v4
- uses: actions/configure-pages@983d7736d9b0ae728b81ab479565c72886d7745b  # v5
- uses: actions/upload-pages-artifact@56afc609e74202658d3ffba0e8f6dda462b719fa  # v3
- uses: actions/deploy-pages@d6db90164ac5ed86f2b6aed7e0febac5b3c0c03e  # v4
```

### Full Vector Sweep (New D43 + Previous Carry-Forwards)

| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| D43 Security-Tooling Inversion | pages.yml | ⚠️ LOW | No Trivy in pipeline; tag-pinning structural gap; SHA fix recommended |
| B45 Audit Attestation Gap | All on-chain | ❌ HIGH CARRY-FORWARD (DAY 16) | audit-attestation.json still absent; unattested delta persists |
| A43 Commit/Reveal Threshold Circumvention | lib.rs rebalance() | ⚠️ MEDIUM CARRY-FORWARD | No cumulative drift tracking; per-call threshold only |
| B44 SPL Token Delegate Drain | lib.rs mint() | ⚠️ MEDIUM CARRY-FORWARD | No delegate.is_none() check in mint() path |
| D28 Supply Chain | keeper/Cargo.toml | ✅ LOW-DEFENDED | tracing = "0.1" (correct); no lz4_flex in deps; no trivy-action |
| D41 lz4_flex Uninitialized Memory | keeper/ | ✅ NOT PRESENT | cargo tree shows no lz4_flex dependency |
| D42 tracing-ethers SSH Exfil | keeper/Cargo.toml | ✅ DEFENDED | Only `tracing` + `tracing-subscriber` (correct packages) present |
| D26 Frontend XSS/Injection | docs/index.html | ✅ DEFENDED | CSP meta tag present; self-hosted vendor JS (no CDN); no external script src |
| A40 ERC4626 Share-Price Donation | lib.rs | ✅ DEFENDED | total_deposits tracked field; not raw balance |
| A2 Flash Loan + Price Manipulation | lib.rs mint/redeem | ✅ DEFENDED | Pyth TWAP + staleness + confidence + per-slot flow caps |
| A3 Oracle Manipulation | lib.rs | ✅ DEFENDED | Feed ID pinning + staleness + confidence + manual oracle timelock |

**Net new CRITICAL/HIGH findings today: 0**
**Carry-forwards unchanged**: B45 HIGH (audit-attestation.json absent — DAY 16), A43 MEDIUM, B44 MEDIUM

---

## 2026-03-18 Daily Check

### Source Sweep (48h window: 2026-03-17 to 2026-03-18)
- Sources checked: SlowMist hacked.slowmist.io (web_fetch), rekt.news (web_fetch), Brave web_search (DeFi/Solana/Immunefi), web_fetch: cryip.co (dTRINITY mechanism analysis)
- **1 new DeFi exploit with new attack vector**: dTRINITY dLEND (Ethereum, 2026-03-17, $257K) — aToken/index inflation phantom collateral attack
- **1 new infrastructure CVE**: Ubuntu CVE-2026-3888 (systemd snap-confine LPE, 2026-03-18) — keeper server privilege escalation risk
- **1 notable research item**: Injective Immunefi dispute (March 2026) — $500M-risk permissionless state erasure bug in Cosmos SDK; N/A for Solana/Microstable but logged for awareness
- **Matrix status**: 81 vectors (pre-today) → **83 vectors** after A68 + D35 additions

### New Vectors Added Today

| Vector | Incident | Date | Category | Loss |
|--------|---------|------|----------|------|
| **A68 (NEW): Lending Pool aToken/Index Inflation Phantom Collateral Attack** | dTRINITY dLEND (Ethereum) | 2026-03-17 | Smart Contract / Lending Pool Accounting | $257K |
| **D35 (NEW): Linux Keeper Infrastructure LPE via systemd snap-confine** | CVE-2026-3888 (Ubuntu) | 2026-03-18 | Infrastructure / Privilege Escalation | N/A |

**A68 Technical Summary**: Flash loan USDC from Morpho → deposit $772 USDC into dLEND-dUSD pool → internal liquidity index inflated (accounting error/initialization bug) → protocol values $772 deposit as $4.8M phantom collateral (6,215× inflation) → borrow 257K dUSD → execute 127 deposit/withdrawal cycles draining aToken accounting layer → $257K extracted. Mechanism differs from A40 (ERC4626 donation inflates `totalAssets`); here the *internal index* is inflated, not the token balance. 127-cycle amplification loop is a distinct draining pattern, not reentrancy.
Source: https://hacked.slowmist.io/ | https://cryip.co/dtrinitys-dlend-protocol-exploit-drains-around-257k-on-ethereum/

**D35 Technical Summary**: CVE-2026-3888 (Ubuntu, snap-confine cleanup race). Local attacker with initial code execution on an Ubuntu host running snap packages → exploit cleanup timing window → elevate to root. Requires local foothold but no user interaction once achieved. Attack complexity: high. Keeper servers running Ubuntu + any snap package = elevated risk if unpatched.
Source: https://thehackernews.com/2026/03/ubuntu-cve-2026-3888-bug-lets-attackers.html | CVE-2026-3888

### Microstable A68 Assessment

**Verdict: ✅ N/A — Architecture Mismatch**
- Microstable is a mint/redeem stablecoin protocol, NOT a lending pool. No aToken/liquidity index mechanism exists in current architecture.
- `lib.rs` tracks `vault.total_deposits` as explicit accounting — updated only by `mint()`, `redeem()`, `rebalance()` instructions. No index multiplication layer.
- No `liquidityIndex`, no `exchangeRate`, no `cToken`/`aToken` abstraction in any vault or position struct.
- A68 becomes relevant ONLY if Microstable is integrated into or forks from an Aave/Compound-style lending pool in the future.

### Microstable D35 Assessment

**Verdict: ⚠️ MEDIUM — Keeper Host Ubuntu Snap Exposure**
- Keeper binary (`microstable/solana/keeper/src/`) is compiled Rust (not a snap package itself), so the keeper binary does not directly contain the vulnerability.
- However: if keeper server runs Ubuntu AND any snap package is installed for tooling/monitoring (e.g., `snapd` default snap, or monitoring tools installed as snaps), the host OS privilege escalation surface is live.
- **Risk path**: Any initial foothold on the keeper host (e.g., via D28 supply chain, B19 log leak, or remote exploit in a co-located service) + unpatched CVE-2026-3888 = root on keeper host = full keeper key exposure.
- `run: snap list` on keeper server was not executed in this cycle (requires direct host access), but patch status should be verified within 24h.
- **Blue-team directive**: (1) Run `sudo apt update && sudo apt upgrade snapd` on all keeper servers; (2) Run `snap list` — remove unnecessary snaps from production key-holding servers; (3) If snaps cannot be removed, isolate keeper binary in a container with no snap host namespace exposure.

### Full 83-Vector Microstable Security Check

#### ❌ HIGH — B45 Post-Audit Deployment Delta (CARRY-FORWARD, DAY 13 OPEN)
- `security/audit-attestation.json`: **CONFIRMED ABSENT** (persistent open from all prior cycles)
- Production code delta from last audited commit remains untracked and ungated
- **Blue-team directive (re-escalated — DAY 13)**: Create `security/audit-attestation.json` with fields: `last_audited_commit`, `auditor`, `date`, `scope`; add CI gate blocking critical-path PRs without attestation sign-off. This has been open 13 days — escalate to Master.

#### ⚠️ MEDIUM — D35 Keeper Host Linux LPE CVE-2026-3888 (NEW TODAY)
- Ubuntu CVE-2026-3888 (snap-confine cleanup race, 2026-03-18 disclosure) — privilege escalation to root on unpatched Ubuntu servers running snap packages
- Keeper binary is compiled Rust, not a snap, but any snap on the keeper host = root escalation surface
- **Blue-team directive**: `sudo apt update && sudo apt upgrade snapd` on keeper server; `snap list` audit; isolate keeper in container if snaps cannot be removed

#### ⚠️ MEDIUM — A43 Commit/Reveal Threshold Circumvention (CARRY-FORWARD, STILL OPEN)
- `lib.rs:1579` — per-call commit/reveal check at `turnover >= LARGE_REBALANCE_THRESHOLD (4%)`; no cumulative drift tracking
- Attack path: 5× sub-threshold rebalances at 3.9% over 160 slots = 19.5% equivalent without commit/reveal
- **Blue-team directive**: Add cumulative drift tracking to ProtocolState; trigger commit/reveal when epoch sum exceeds threshold

#### ⚠️ MEDIUM — B44 SPL Token Account Persistent Delegate Drain (CARRY-FORWARD, STILL OPEN)
- `mint()` instruction: no `delegate.is_none()` check on `user_collateral_ata`
- Protocol funds: ✅ safe (PDA vault ATAs); user-side: attacker with stale Approve-granted delegation can force victim collateral into protocol while attacker receives MSTB
- **Blue-team directive**: `require!(ctx.accounts.user_collateral_ata.delegate.is_none(), ErrorCode::DelegateNotAllowed)` in Mint accounts validation

#### ⚠️ MEDIUM — B63 Physical TEE Bypass — Operator Device Risk (CARRY-FORWARD)
- CVE-2026-20435 (MediaTek Android boot chain, ~25% of Android phones, Phantom Wallet extractable in <45s)
- **Blue-team directive**: Audit operator devices for MediaTek SoC; rotate any keeper key accessible via unpatched Android device; enforce hardware wallet for all keeper signing

#### ⚠️ LOW — A63 Business Logic: Redeem min_out_amount No Protocol Floor (CARRY-FORWARD)
- Redeem accepts `min_out_amount=0`; oracle-priced so classic MEV sandwich does not apply
- Residual risk: oracle degradation + haircut applied silently when min=0
- **Blue-team directive (optional)**: emit event with applied haircut multiplier

#### ⚠️ LOW — D26 Dashboard Vendor Script: No SRI Hash (CARRY-FORWARD)
- `docs/index.html`: self-hosted `solana-web3-1.95.3.iife.min.js` without `integrity=` attribute
- CSP `script-src 'self'` in place; SRI adds tamper-detection layer
- **Blue-team directive**: Add `integrity="sha384-..."` computed via `openssl dgst -sha384 -binary <file> | base64`

#### ✅ All Other Vectors
- A1–A13: ✅ ALL DEFENDED (CEI pattern, checked arithmetic, Anchor constraints, PDA seed validation, Solana token program checks)
- A32 (Bridge Message Forgery): ✅ N/A — Solana-native, no IBC/bridge layer
- A33–A35: ✅ DEFENDED (oracle unit invariants, AI commit tagging policy, audit scope tracking)
- A36 (Thin-Liquidity Collateral Cascade): ✅ DEFENDED — collateral limited to USDC/USDT/DAI/USDS (deep liquidity, allowlist constrained)
- A38 (ZK Verifier): ✅ N/A — no ZK layer
- A39–A52: ✅ DEFENDED or N/A
- A61 (ERC-2771): ✅ N/A — Solana, no ERC-2771 meta-tx layer
- A62 (Automated Risk Param Oracle): ✅ DEFENDED — oracle updates require 2-of-3 keeper quorum, no fully-automated AgentHub-style executor
- A67 (Supply Cap Bypass): ✅ DEFENDED — `total_deposits` accounting not bypassable via direct SPL transfer
- **A68 (NEW today)**: ✅ N/A — not a lending pool, no aToken/index mechanism
- B14–B20: ✅ (multi-RPC, HMAC, log masking, rate limiting in place)
- B29 (AI Confused-Deputy): ✅ No AI oracle write path in production
- B35 (Keeper Slippage Misconfiguration): ✅ `MAX_REBALANCE_SLIPPAGE_BPS` enforced at code level
- B36 (Social-Engineering Stake Authority): ⚠️ Operational risk — keeper hot keys remain on workstation
- B37–B43 (AI agent meta-vectors): ✅ N/A — no autonomous AI agent with signing authority
- B45 (Post-Audit Delta): ❌ HIGH — carry-forward (Day 13)
- B53 (Address Poisoning): ✅ Keeper uses deterministic PDA addresses, not user-input addresses
- B63 (MediaTek TEE): ⚠️ MEDIUM carry-forward
- B64 (Injective Permissionless Erasure): ✅ N/A — Solana, different state machine model
- **D35 (NEW today)**: ⚠️ MEDIUM — keeper host snap-confine LPE (see above)
- C21–C30: ✅ DEFENDED (redemption throttle, dynamic fees, circuit breakers, timelocked governance, Pyth oracle)

---

## 2026-03-17 Daily Check

### Source Sweep (72h window: 2026-03-14 to 2026-03-17)
- Sources checked: rekt.news (web_fetch), SlowMist hacked.slowmist.io (web_fetch), Brave web_search (DeFi/Solana), dev.to/ohmygod Firedancer article (web_fetch)
- **1 new DeFi exploit with new attack vector**: Venus Protocol (BNB Chain, 2026-03-15, $2.15M) — supply cap bypass via direct token transfer + slow-accumulation TWAP manipulation
- **Matrix status**: 80 vectors (pre-today) → **81 vectors** after A67 addition

### New Vector Added Today

| Vector | Incident | Date | Category | Loss |
|--------|---------|------|----------|------|
| **A67 (NEW): Supply Cap Bypass via Direct Protocol Contract Token Transfer + Slow-Accumulation TWAP Manipulation** | Venus Protocol (BNB Chain) | 2026-03-15 | Smart Contract / Economic | $2.15M |

**A67 Technical Summary**: 9-month patience attack. Phase 1: attacker accumulates 14.5M THE tokens (84% of supply cap) over 9 months via legitimate deposits — staying under risk alert thresholds. Phase 2: bypasses supply cap by directly calling BEP-20 `transfer()` to protocol contract address instead of using `deposit()`. Supply cap check exists only in the deposit code path, not at the balance level. Position inflated to 53.2M THE (3.67× cap). Phase 3: exploits thin on-chain THE liquidity to push TWAP from $0.27→$0.53 (96%). Borrows massive assets against inflated collateral. $2.15M extracted before Venus paused 7 markets.
Root cause: (1) balance-level supply cap not enforced at contract level, only at deposit function level; (2) TWAP oracle reading on-chain DEX price for thin-liquidity collateral.
Source: https://hacked.slowmist.io/ | https://allez.xyz/research/venus-protocol-attack-analysis

### Microstable A67 Assessment

**Verdict: ✅ DEFENDED**
- Microstable tracks `vault_usdc/usdt/dai/usds.total_deposits` as explicit accounting fields updated only through `mint()`, `redeem()`, and `rebalance()` instructions
- Direct SPL token transfers to vault ATAs do NOT update `total_deposits` → no supply cap bypass possible via direct transfer
- Oracle path uses Pyth price feeds (not on-chain AMM/DEX TWAP) → direct token position manipulation cannot distort oracle pricing
- Collateral limited to USDC, USDT, DAI, USDS (major stablecoins with multi-billion liquidity) → thin-liquidity TWAP manipulation not possible

**Future risk to watch**: If Microstable ever adds (a) AMM-derived pricing OR (b) exotic/thin-liquidity collateral OR (c) raw `vault_ata.amount` as collateral basis → A67 applies immediately.

### Full 81-Vector Microstable Security Check

#### ❌ HIGH — B45 Post-Audit Deployment Delta (CARRY-FORWARD, DAY 12 OPEN)
- `security/audit-attestation.json`: CONFIRMED ABSENT (persistent open from all prior cycles)
- **Blue-team directive (ESCALATED)**: Create `security/audit-attestation.json` with `last_audited_commit`, `auditor`, `date`, `scope`; add CI gate blocking critical-path PRs without attestation sign-off

#### ⚠️ MEDIUM — A43 Commit/Reveal Threshold Circumvention (CARRY-FORWARD, STILL OPEN)
- `lib.rs:1579` — per-call commit/reveal check at `turnover >= LARGE_REBALANCE_THRESHOLD (4%)`; no cumulative drift tracking
- `grep "cumulative_drift\|epoch_drift"` → 0 results (confirmed today)
- Attack path: 5× sub-threshold rebalances at 3.9% each over 160 slots = 19.5% equivalent without commit/reveal
- **Blue-team directive**: Add cumulative drift tracking to ProtocolState; trigger commit/reveal when epoch sum exceeds LARGE_REBALANCE_THRESHOLD

#### ⚠️ MEDIUM — B44 SPL Token Account Persistent Delegate Drain (CARRY-FORWARD, STILL OPEN)
- `mint()` instruction: no `delegate.is_none()` check on user_collateral_ata
- `grep "delegate" lib.rs` → 0 results (confirmed today)
- Protocol funds: ✅ safe; user-side: attacker with stale delegate can launder stolen collateral through protocol
- **Blue-team directive**: `require!(ctx.accounts.user_collateral_ata.delegate.is_none(), ErrorCode::DelegateNotAllowed)` in Mint accounts validation

#### ⚠️ MEDIUM — B63 Physical TEE Bypass — Operator Device Risk (CARRY-FORWARD)
- CVE-2026-20435 (MediaTek, ~25% of Android phones, Phantom Wallet extractable in <45s)
- **Blue-team directive**: Audit operator devices; rotate any keeper key accessible via Phantom mobile on unpatched MediaTek device; enforce hardware wallet for all keeper signing

#### ⚠️ LOW — A63 Business Logic: Redeem min_out_amount No Protocol Floor (CARRY-FORWARD)
- `redeem()` accepts min_out_amount=0; oracle-priced so classic MEV sandwich does not apply
- Risk: user silently accepts oracle-penalty haircut with no on-chain signal
- **Blue-team directive (optional)**: emit event with applied haircut multiplier

#### ⚠️ LOW — D26 Dashboard Vendor Script: No SRI Hash (CARRY-FORWARD)
- `docs/index.html:994`: `<script src="./vendor/solana-web3-1.95.3.iife.min.js">` — no `integrity=` attribute
- CSP `script-src 'self'` in place; SRI adds tamper-detection layer
- **Blue-team directive**: Add `integrity="sha384-..."` via `openssl dgst -sha384 -binary vendor.js | base64`

#### ✅ All Other Vectors
- A1–A13: ✅ ALL DEFENDED
- A32, A38, A39, A46, A48–A52: ✅ N/A or DEFENDED (no bridge, no ZK, classic SPL Token)
- A33–A35, A36, A40–A42: ✅ DEFENDED
- A47, A62–A64: ✅ DEFENDED (CR-01 bindings, 2-of-3 quorum, hard slippage cap at code level)
- **A67 (NEW today)**: ✅ DEFENDED (total_deposits accounting + Pyth oracle, see above)
- B14–B20, B29, B35–B36: ✅ / ⚠️ Operational (B36 open by design: hot keys)
- B37–B43, B50–B66: ✅ N/A for current architecture / LOW

---

## 2026-03-16 Daily Check

### Source Sweep (72h window: 2026-03-13 to 2026-03-16)
- Sources checked: rekt.news (web_fetch), SlowMist hacked.slowmist.io, NOMINIS February 2026 report (web_fetch), Brave web_search, OWASP Smart Contract Top 10: 2026 (web_fetch), dev.to/ohmygod CVE-2026-20435 (web_fetch), TheBlock/CryptoNews (web_fetch)
- **1 new hardware vulnerability with on-chain key implications**: CVE-2026-20435 — MediaTek Android boot chain TEE bypass (Ledger Donjon, 2026-03-12; ~25% of Android phones)
- **0 new DeFi protocol exploits** in March 13–16 window (no new hacks above $100K found in 3-day period)
- **Matrix status**: 79 vectors (pre-today) → **80 vectors** after B63 addition

### New Vector Added Today

| Vector | CVE/Incident | Date | Category |
|--------|-------------|------|----------|
| **B63 (NEW): Physical-Access Hardware TEE Bypass — MediaTek Boot Chain** | CVE-2026-20435 | 2026-03-12 (disclosed) | Hardware / Physical Access |

**B63 Technical Summary**: MediaTek Dimensity 7300 + Trustonic TEE (kinibi/t-base) boot chain flaw. Attacker with physical access → USB connection to powered-off device → bootloader exploit before OS loads → TEE encryption key extraction → offline device storage decryption → full seed phrase + PIN in <45 seconds. Phantom Wallet (Solana) confirmed extractable. Affects ~25% of Android devices globally. B15 distinction: no OS, no malware, no running process — pure hardware TEE bypass. Patch issued to OEMs 2026-01-05 but budget/mid-range device lag is 3+ months.
Source: https://www.theblock.co/post/393154/ledger-researchers-expose-android-flaw-enabling-theft | CVE-2026-20435

### Full 80-Vector Microstable Security Check

#### ❌ HIGH — B45 Post-Audit Deployment Delta (CARRY-FORWARD, DAY 11 OPEN)
- `security/audit-attestation.json`: **CONFIRMED ABSENT** (ls security/ output verified: green-team-report.md, red-team-report.md, red-team-v2-report.md, yellow-team-report.md, invariant_monitor.py — no attestation JSON)
- Production code delta from last audited commit remains untracked and ungated
- **Blue-team directive (re-escalated)**: Create `security/audit-attestation.json` with `last_audited_commit`, `auditor`, `date`, `scope`; add CI gate blocking critical-path PRs without attestation sign-off

#### ⚠️ MEDIUM — B63 Physical TEE Bypass — Operator Device Risk (NEW TODAY)
- **CVE-2026-20435 (MediaTek, Ledger Donjon, 2026-03-12)**: Phantom Wallet (Solana) confirmed extractable from unpatched Android MediaTek devices in <45 seconds with physical access
- Keeper code is a Rust server binary (no direct Android dependency in `keeper/src/`), but operator devices used for key setup/management may be Android
- If any keeper keypair was ever set up on or imported to a Phantom/mobile wallet on a MediaTek Android device with firmware pre-2026-03 security patch → treat key as potentially compromised
- **Blue-team directive**: (1) Audit all operator devices for MediaTek SoC; (2) Rotate any keeper/treasury key accessible via Phantom mobile on unpatched MediaTek device; (3) Enforce hardware wallet (Ledger/Trezor) for all keeper signing — no mobile hot wallet for keeper keys going forward

#### ⚠️ MEDIUM — A43 Commit/Reveal Threshold Circumvention (CARRY-FORWARD, STILL OPEN)
- `lib.rs:1574` — per-call commit/reveal check at turnover >= 4% (`LARGE_REBALANCE_THRESHOLD = 40_000`)
- `grep "cumulative_drift\|epoch_drift\|epoch_weight_start"` → 0 results
- Attack path: 5× sub-threshold rebalances at 3.9% each over 160 slots achieves 19.5% equivalent without commit/reveal ceremony
- **Blue-team directive**: Add `epoch_weight_start[4]` snapshot and `cumulative_drift: u64` to `ProtocolState`; accumulate drift per rebalance; trigger commit/reveal when cumulative sum exceeds threshold

#### ⚠️ MEDIUM — B44 SPL Token Account Persistent Delegate Drain (CARRY-FORWARD, STILL OPEN)
- `mint()` instruction: `user_collateral_ata` at line 2310 — no `delegate.is_none()` check
- `grep "delegate" lib.rs` → 0 results (only key name references, no authority check)
- Protocol funds: ✅ safe (PDA vault ATAs); user-side: attacker with stale Approve-granted delegation on victim's USDC ATA can force victim's collateral into protocol while attacker receives MSTB
- **Blue-team directive**: `require!(ctx.accounts.user_collateral_ata.delegate.is_none(), ErrorCode::DelegateNotAllowed)` in Mint accounts validation

#### ⚠️ LOW — A63 Business Logic: Redeem min_out_amount Has No Protocol Floor (NEW TODAY)
- `redeem(ctx, musd_amount, min_out_amount)`: user can set `min_out_amount = 0`
- Contract enforces `total_payout >= min_out_amount` — if min = 0, any oracle-priced payout accepted
- **Not an AMM MEV attack path**: redemption is oracle-priced (not pool-priced), so classic Aave-style sandwich does not apply
- **Residual risk**: during oracle degradation + penalty haircuts, user with min_out_amount=0 silently accepts reduced payout; no on-chain protection signals the user of actual haircut applied
- **Severity**: LOW (oracle defenses limit manipulation; not a protocol fund drain path)
- **Blue-team directive (optional hardening)**: add `require!(min_out_amount >= expected_floor, ...)` or emit event with applied haircut multiplier so users can off-chain validate

#### ⚠️ LOW — A64 Deployment Config Audit Blindspot: Oracle Constants (CARRY-FORWARD, RELATED TO B45)
- Oracle staleness/confidence constants are code-level (not deployment params), but values set at initialization are not in audit attestation scope
- `MINT_ORACLE_STALENESS_MAX = 20`, `REDEEM_ORACLE_STALENESS_MAX = 45`, `MINT_ORACLE_CONFIDENCE_MAX = 2%` — these are correct/reasonable values but unattested
- Covered by B45 (attestation gap); A64 adds specific concern about oracle parameter documentation
- **Status**: OPEN but Low, absorbed into B45 remediation scope

#### ⚠️ LOW — D26 Self-Hosted Vendor Script Without SRI Hash (CARRY-FORWARD)
- `docs/index.html:994`: `<script src="./vendor/solana-web3-1.95.3.iife.min.js"></script>` — no `integrity=` attribute
- CSP `script-src 'self'` limits external risk; SRI adds tamper-detection for self-hosted files
- **Blue-team directive**: Add `integrity="sha384-..."` to vendor script tag; compute with `openssl dgst -sha384 -binary <file> | base64`

#### All Other Vectors (carry-forward from 2026-03-12 check)
- A1–A13: ✅ ALL DEFENDED
- A32 (Bridge Message Forgery): ✅ N/A (Solana-native, no IBC/bridge layer)
- A33–A35: ✅ DEFENDED (oracle unit invariants, AI commit tagging in place)
- A36 (Thin-Liquidity Collateral Cascade): ✅ DEFENDED (collateral limited to USDC/USDT/DAI/USDS with known deep liquidity; allowlist constrained)
- A38 (ZK Verifier): ✅ N/A (no ZK layer)
- A39–A52: ✅ DEFENDED or N/A
- A61–A62: ✅ DEFENDED
- A63: ⚠️ LOW (redeem min_out floor, see above)
- A64: ⚠️ LOW (oracle constant attestation, absorbed into B45)
- A46 (ERC721 Dual-Mint): ✅ N/A (classic SPL Token, no NFT transfer hooks)
- B14–B20: ✅ (B17 HMAC ✅, B19 log masking ✅)
- B29 (AI Confused-Deputy): ✅ No AI oracle write path in production
- B35 (Keeper Slippage Misconfiguration): ✅ `MAX_REBALANCE_SLIPPAGE_BPS = 1500` enforced at code level (lib.rs:1556)
- B36 (Social-Engineering Stake Authority): ⚠️ Operational. Step Finance shutdown confirmed. Keeper hot keys remain on workstation. B63 adds new physical access dimension.
- B37–B43: ✅/N/A
- B44: ⚠️ MEDIUM (open, see above)
- B45: ❌ HIGH (open, see above)
- B46–B62: ✅ (operational recommendations, no code gap)
- B63: ⚠️ MEDIUM (new, see above)
- C21–C30: ✅ ALL DEFENDED (overcollateralization, TWAP, progressive redemption fees, circuit breakers)
- D26: ⚠️ LOW (SRI missing, see above)
- D27–D38: ✅ (D37 HTTP cache poisoning: keeper uses direct Solana RPC, not HTTP proxy layer)

### Today's Verdict
- **New vectors added**: 1 (B63 — CVE-2026-20435 MediaTek TEE bypass; matrix: 79 → **80 vectors**)
- **New CRITICAL findings**: 0
- **New HIGH findings**: 0
- **New MEDIUM findings**: 1 (B63 operator device risk)
- **New LOW findings**: 1 (A63 redeem min_out_amount floor)
- **Carry-forward open items**: B45 HIGH (day 11), A43 MEDIUM, B44 MEDIUM, B63 MEDIUM (new), D26 LOW, A63 LOW (new)
- **No CRITICAL/HIGH new code-level findings** — no immediate Discord protocol-breach alert required
- **B63 operator device action recommended**: Discord channel 1468813323662524500 alert (operational advisory, not protocol code breach)

---

## 2026-03-12 Daily Check

### Source Sweep (24h window)
- Sources checked: rekt.news, hacked.slowmist.io (live fetch), Halborn blog, Brave search, web_fetch on confirmed incident URLs
- **No new DeFi incidents** in March 11–12 window. SlowMist last entry: 2026-03-10 Gondi ($230K, A4 reinforcement).
- 0 new vectors this cycle. Matrix holds at **79 vectors**.

### Pattern Reinforcement: Gondi A4 (2026-03-10, confirmed March 12 sweep)
- Gondi NFT Platform `Purchase Bundler` function (Sell & Repay contract, deployed 2026-02-20): verified caller authorization for bundle invocation but did NOT separately verify caller ownership/borrower status for each specific NFT operated on.
- 78 NFTs drained ($230K: 44 Art Blocks, 10 Doodles, 2 Beeple). All transfers cryptographically valid.
- **Meta pattern confirmed**: any batch/multicall abstraction where the calling-function-level auth check is separated from the per-asset ownership check creates a dual-authorization gap. This is architecturally identical to keeper-batch operations over user positions in Microstable — if a future `batch_redeem()` or `batch_liquidate()` function is added, it MUST independently re-verify per-position ownership at the element level.

### Full 79-Vector Microstable Security Check

#### ❌ HIGH — B45 Post-Audit Deployment Delta (CARRY-FORWARD, STILL OPEN)
- `/Users/kjaylee/.openclaw/workspace/microstable/security/audit-attestation.json`: **NOT FOUND** — confirmed absent again today
- Delta vs audited commit `f327e7c6df0fae25171f0e00be316f8f7cf4a5c8`: adds=3,281 lines, dels=324 lines, zero CI-gated delta tracking
- **Status**: 7-day-old open HIGH finding. Every additional day without attestation gate widens the unreviewed production surface.
- **Blue-team directive (re-escalated)**: Create `security/audit-attestation.json`, add CI gate to block critical-path PRs without attestor sign-off, publish `last_audited_commit` to dashboard security section.

#### ⚠️ MEDIUM — A43 Commit/Reveal Threshold Circumvention (CARRY-FORWARD, STILL OPEN)
- `lib.rs:1579` — `if turnover >= LARGE_REBALANCE_THRESHOLD { verify_commit_reveal() }` — per-call check only
- No cumulative drift accumulator found: `grep -n "cumulative|epoch_drift|period_drift|window_drift" lib.rs` → no results
- Attack path: 5× calls with `turnover = 3.9%` (just below 4% threshold) over 5 × 32 slots = 160 slots (~64s) achieves equivalent of a 19.5% single-step rebalance without any commit/reveal ceremony
- **Blue-team directive**: add `epoch_weight_start[4]` snapshot and `cumulative_drift: u64` field to `ProtocolState`; accumulate `|current_weight - epoch_start_weight|` per `rebalance()` call; trigger commit/reveal when sum exceeds threshold.

#### ⚠️ MEDIUM — B44 SPL Token Account Persistent Delegate Drain (CARRY-FORWARD, STILL OPEN)
- `lib.rs` `mint()` instruction: `authority: ctx.accounts.user.to_account_info()` used for transfer_checked — no `delegate.is_none()` check on `user_collateral_ata`
- `grep -n "delegate" lib.rs` → 0 results
- Protocol funds: ✅ safe (PDA-owned vault ATAs, no external delegate possible)
- User-side gap: an attacker holding a stale `Approve`-granted delegation on victim's USDC ATA can drain victim funds into Microstable (attacker receives MSTB, victim's collateral is locked in protocol)
- **Blue-team directive**: `require!(ctx.accounts.user_collateral_ata.delegate.is_none(), ErrorCode::DelegateNotAllowed)` in `mint()` accounts validation.

#### ⚠️ LOW — D26 Self-Hosted Vendor Script Without SRI Hash (NEW THIS CYCLE)
- `docs/index.html:994`: `<script src="./vendor/solana-web3-1.95.3.iife.min.js"></script>` — no `integrity=` attribute
- CSP `script-src 'self'` prevents external script injection ✅, but does not verify integrity of same-origin served files
- If the server/repository is compromised, a modified `solana-web3.iife.min.js` would load silently with no hash mismatch detection
- **Severity**: LOW (self-hosted, same-origin risk chain requires server/repo compromise first; D26 main risk is external CDN which is not present here)
- **Blue-team directive (optional hardening)**: compute SHA-384 of `vendor/solana-web3-1.95.3.iife.min.js` and add `integrity="sha384-..."` attribute; also add `crossorigin="anonymous"`. Adds tamper-detection layer even for self-hosted assets.

#### All Other Vectors (carry-forward from 2026-03-07 check)
- A1-A13, A32-A35, A36, A38-A52: **✅ DEFENDED** or **✅ N/A** (unchanged from prior cycle)
- B14-B20, B29, B35-B43, B45-B57: B45 HIGH open (above); all others ✅/N/A
- C21-C30: ✅ ALL DEFENDED
- D26: LOW (new, above); D27-D35: ✅; D36: ✅

### Today's Verdict
- **New vectors added**: 0 (matrix: 79 vectors unchanged)
- **New incidents found**: 0 (no exploits March 11–12)
- **New findings**: 1 LOW (D26 self-hosted vendor script SRI gap)
- **Carry-forward open items**: B45 HIGH (7 days open), A43 MEDIUM, B44 MEDIUM, D33 LOW
- **No CRITICAL/HIGH new findings** — no immediate Discord alert required

---

## 2026-03-07 Daily Check

### Source Sweep (24h~7d)
- Reviewed: `rekt.news` (fetched live), `hacked.slowmist.io` (fetched live), DeFiLlama hacks DB, QuillAudits exploit analysis, SlowMist tracker, Chainalysis 2026 report intro, SearXNG fallback.
- **1 new incident-validated exploit pattern** identified: Solv Protocol ERC721 Callback Double-Mint (2026-03-06, $2.7M).
- **1 notable aftermath**: Step Finance officially shut down post-$27.3M hack (B36 confirmed).

### New Patterns Added Today

| Vector | Incident | Amount | Date |
|--------|---------|--------|------|
| **A46 (NEW): ERC721 Callback Reentrancy / Dual-Execution Mint** | Solv Protocol BRO vault | ~$2.7M (38.0474 SolvBTC → 1,211 ETH) | 2026-03-06 |

**A46 Technical Summary**: `BitcoinReserveOffering.mint()` initiates an ERC721 NFT transfer → `onERC721Received()` fires → `_mint()` runs (first time) → callback returns → `mint()` calls `_mint()` AGAIN (second time). Exchange rate constant within TX → each mint call yields double supply for same collateral. 22 iterations: 135 BRO → 567M BRO. Root cause distinct from A1 (no attacker-controlled re-entry loop; the contract's own code paths create the dual execution). Security firm Decurity automated bot detected the attack.

### Full 46-Vector Check Results (Microstable)

**A46 ERC721 Callback Reentrancy / Dual-Execution Mint** — ✅ **N/A (Not Applicable)**
- Microstable uses classic SPL Token, NOT ERC721 or Token-2022
- No NFT transfer mechanism in any mint/redeem instruction path
- SPL Token classic: no `onERC721Received()` equivalent
- Even under Token-2022: Microstable mint path follows CEI (collateral transferred IN first via `transfer_checked`, THEN `mint_mstb_to_user` called once) — no dual-execution path possible
- ✅ Architecture fundamentally immune to this vector

**A1 Reentrancy** — ✅ DEFENDED
- CEI pattern throughout. SPL Token: no reentrancy hooks. Classic program model: not re-entrant.

**A2 Flash Loan + Price Manipulation** — ✅ DEFENDED
- TWAP + Pyth confidence + staleness guards + per-slot flow caps + per-TX limits

**A3 Oracle Manipulation** — ✅ DEFENDED
- Feed-ID binding, staleness checks (20 slots mint, 45 slots redeem), confidence 2% max, TWAP deviation guard 2.5%, unit-invariant feeds (USD-denominated collateral only, no ratio composition)

**A4 Access Control** — ✅ DEFENDED
- 2-of-3 keeper quorum, `TRUSTED_INITIALIZER` constraint, `require_keys_eq!` guards throughout

**A5 Integer Overflow** — ✅ DEFENDED
- `checked_*` operations, u128 intermediates in mul_div

**A6 Account Substitution** — ✅ DEFENDED
- `require_keys_eq!` on all mint/vault/ATA accounts; Pyth feed-ID allowlist; ATA canonicalization verified

**A7–A13** — ✅ DEFENDED (carry-forward from prior checks)

**A33 Audit-Scope-Exclusion Exploitation** — ✅ No known exclusions on oracle composition path

**A40 ERC4626 Donation Attack** — ✅ DEFENDED (accounting field `vault.total_deposits`, not raw balance)

**A41 Burn-Path Fee-Exempt** — ✅ DEFENDED (CEI + uniform fees + per-slot caps)

**A42 Anchor Post-CPI Stale Cache** — ✅ N/A (classic SPL Token, no transfer hooks)

**A43 Commit/Reveal Threshold Circumvention** — ⚠️ PARTIAL (carry-forward)
- Per-call commit/reveal guard at `turnover >= 4%`, no epoch-level cumulative drift tracking
- 5× sub-threshold rebalances bypass intent over 160 slots

**A44/A45 Env-Stealer / Clone-Rotation Campaign** — ⚠️ PARTIAL (carry-forward, D33)
- Runtime Cargo.lock hash attestation in place; build-time provenance pinning to external CI signer not complete

**A46** — ✅ N/A (see above)

**B14–B20** — ✅/⚠️ (carry-forward)
- B17 Checkpoint HMAC: ✅ | B19 Log masking: improved

**B36 Social-Engineering Stake Authority** — ⚠️ OPERATIONAL RISK
- Step Finance shutdown confirmed: audited contracts irrelevant; hot device compromise = protocol death
- Microstable keeper keypairs remain hot. Ledger/HSM for treasury ops still recommended.

**B44 SPL Delegate Drain** — ⚠️ MEDIUM (carry-forward)
- `mint()` does NOT check `user_collateral.delegate` field
- Protocol funds ✅ safe (PDA-owned vault ATAs); user fund launder path ⚠️ remains unpatched

**B45 Post-Audit Deployment Delta** — ❌ HIGH (carry-forward from 2026-03-05)
- Critical-path delta vs audited commit: `adds=3281, dels=324` lines unreviewed
- No `audit-attestation.json` or CI delta gate in place

**B46/B47/B48** — ✅ Addressed operationally / design-time; no new code-level risk since last check

**C21–C30 Economic** — ✅ ALL DEFENDED
**D26–D34 Infra/AI** — ✅/⚠️ (carry-forward D33)

### Today's Verdict
- New vectors added: **1 (A46 ERC721 Callback Reentrancy / Dual-Execution Mint)**
- Findings: **0 CRITICAL / 0 HIGH new (B45 HIGH still open from 2026-03-05) / 0 MEDIUM new**
- Carry-forward: B45 HIGH, B44 MEDIUM, A43 MEDIUM, D33 LOW
- Matrix: 45 → **46 vectors**

---

## 2026-03-05 Daily Check

### Source Sweep (24h~7d)
- Reviewed: `rekt.news`, `hacked.slowmist.io`, GitHub Advisory DB (Solana/Anchor/SPL queries), Solana security channels, Trail of Bits / OtterSec / Neodyme blogs, and X hashtag fallback.
- **No new incident-validated exploit pattern** requiring new vector creation in this cycle.
- OtterSec 2026-03-03 zkVM research is a strong technical signal but not a confirmed loss incident in the requested window, so it was not added as a new matrix vector.

### Full 58-Vector Check Results (Microstable)

**❌ HIGH — B45 Post-Audit Deployment Delta**
- Audit report states audited revision: `f327e7c6df0fae25171f0e00be316f8f7cf4a5c8` (`microstable/docs/audit-report.md`).
- Current critical-path delta vs audited commit:
  - `solana/programs/microstable/src/lib.rs`
  - `solana/keeper/src/*`
  - measured diff: `adds=3281`, `dels=324`.
- No explicit `audit-attestation.json` + CI delta gate found to block critical-path post-audit drift.
- **Risk**: production/security claims can diverge materially from audited scope.
- **Blue-team directive**:
  1. Add `audit-attestation.json` with `audit_commit`, `critical_paths`, `attestor`, `timestamp`.
  2. CI-block any PR touching critical paths unless attestation is refreshed or signed secondary review is attached.
  3. Publish `last_audited_commit` on dashboard/security docs.

**⚠️ MEDIUM — A43 Commit/Reveal Threshold Segmentation**
- `rebalance()` enforces commit/reveal only when per-call `turnover >= LARGE_REBALANCE_THRESHOLD`.
- No epoch/window cumulative drift accumulator was found.
- **Risk**: repeated sub-threshold rebalances can bypass commit/reveal intent over multiple calls.
- **Blue-team directive**: add cumulative drift accounting per epoch/window and force commit/reveal when cumulative drift crosses threshold.

**⚠️ MEDIUM — B44 SPL Delegate Drain Conduit (User-side ATA)**
- `mint()` uses user ATA `transfer_checked` path but no `delegate` rejection check was found in `lib.rs`.
- Vault-side protocol assets remain protected (PDA-owned vault ATAs), but delegated user ATAs can still be abused as a laundering ingress.
- **Blue-team directive**: reject delegated user collateral accounts (`delegate.is_none()` + delegated amount guard) and add explicit event/log for rejected delegated attempts.

**⚠️ LOW — D33/A44 Residual Supply-Chain Trust Gap**
- Keeper now enforces Cargo.lock hash attestation at runtime, but build-time hash is derived from local lockfile (`keeper/build.rs`).
- This mitigates drift-at-runtime but does not fully prevent malicious lock updates introduced before build in compromised developer flows.
- **Blue-team directive**: pin attestation hash from external signed provenance (CI signer / release manifest), not local build context alone.

### Carry-forward Status Improvements
- **B17 Checkpoint Poisoning**: now materially hardened (HMAC integrity tag + 0600 perms + owner UID checks in keeper checkpoint load/save paths).
- **B19 Memory/Log Leak**: improved (redacted pubkey logging and no direct secret material logging path observed in current keeper runtime code).

### Today’s Verdict
- New vectors added: **0**
- Findings: **1 HIGH / 2 MEDIUM / 1 LOW**
- Immediate notification required for HIGH finding (B45).

---

## 2026-03-04 Daily Check

### New Patterns Added Today
| Vector | Incident | Amount | Date |
|--------|---------|--------|------|
| B44: SPL Token Account Persistent Delegate Drain | Ledger/Canissolana (Solana) | ~$30K USDC | 2026-03-02/03 |

### A36 Thin-Liquidity Collateral Cascade — Field Confirmation
Blend/YieldBlox ($10.8M, 2026-02-22): USTRY token on Stellar SDEX had near-zero liquidity. Reflector oracle used single-source "latest price" without TWAP or market-depth gate. Attacker inflated USTRY 100× in one block → borrow $10M+ against <$100K real collateral. Stellar validators froze ~$7.5M XLM. A36 mechanism fully confirmed in production at scale.

### Full 45-Vector Check Results (Microstable)

**B44 SPL Delegate Drain (NEW)**
- Vault ATAs are PDA-owned by `protocol_state` → ✅ external delegate setting IMPOSSIBLE
- User collateral ATAs: `mint()` does NOT check `user_collateral.delegate` field → ⚠️ PARTIAL
  - Attacker with stale delegation can initiate `transfer_checked` to Microstable vault, receiving MSTB in return (launder path). Protocol funds not at risk; user fund attribution is.
  - **Recommendation (MEDIUM)**: Add `require!(ctx.accounts.user_collateral.delegate.is_none(), ErrorCode::DelegateNotAllowed)` to `mint()` instruction.

**A43 Commit/Reveal Threshold Circumvention (carry-forward)**
- `rebalance()` enforces commit/reveal only when `turnover >= LARGE_REBALANCE_THRESHOLD (4%)`
- Per-call enforcement only — no epoch-level cumulative drift tracking
- Attacker (keeper compromise) can run 5× `turnover = 3.9%` rebalances across 160 slots → zero a collateral weight from 10% to 0% with no commit/reveal ever triggered
- ⚠️ PARTIAL — defense exists per-call, not across epoch window
- **Recommendation (MEDIUM)**: Track `epoch_cumulative_drift` per collateral index; require commit/reveal when `sum(epoch_drift) >= LARGE_REBALANCE_THRESHOLD`

**A42 Anchor Post-CPI Stale Account Cache**
- Microstable uses `token::transfer_checked` (classic SPL Token), NOT Token-2022
- No transfer hooks in current collateral mints (USDC, USDT, DAI, USDS)
- Trigger condition for A42 = Token-2022 transfer hooks — not present
- ✅ N/A (for current architecture); watch if Token-2022 collateral ever added

**A40 ERC4626 Share-Price Donation Attack** — ✅ DEFENDED
`vault.total_deposits` accounting field; raw SPL transfers cannot inflate protocol accounting. Already confirmed in yesterday's check.

**A41 Burn-Path Fee-Exempt Flash Loan** — ✅ DEFENDED
No fee-exempt paths. CEI ordering. Per-slot caps. Already confirmed.

**A1–A13 (Smart Contract Core)** — ✅ ALL DEFENDED
CEI, checked math, PDA discriminators, Pyth feed-ID binding, 2-of-3 keeper, flow caps, TWAP/staleness/confidence guards.

**B14–B20 (Keeper/Infra)** — ✅ DEFENDED / ⚠️ PARTIAL
- Multi-RPC: ✅ | 2-of-3 keeper: ✅ | Leader rotation: ✅
- B17 Checkpoint checksums: ⚠️ (carry-forward)
- B19 Log masking: ⚠️ (carry-forward)

**C21–C30 (Economic)** — ✅ ALL DEFENDED
Circuit breaker (3% depeg threshold), per-slot caps, multi-collateral TWAP, progressive fees.

**D26–D34 (Infra/AI)** — ✅ DEFENDED / ⚠️ PARTIAL
- D33 Cargo.lock attestation: ⚠️ (carry-forward)
- All others: ✅

**A32, A38, A39, B44 (protocol-level)** — ✅ N/A or DEFENDED as above

### Today's Verdict
**0 CRITICAL / 0 HIGH / 2 MEDIUM new findings (B44 delegate check, A43 epoch drift).**
Carry-forward operational items: B17, B19, D33.
Matrix: 44 → **45 vectors**. New incident: Ledger/Canissolana SPL delegate drain.

---

## 2026-03-03 Daily Check

### New Patterns Added Today
| Vector | Incident | Amount |
|--------|---------|--------|
| A40: ERC4626 Share-Price Donation Attack | Inverse Finance/LlamaLend (2026-03-02) | $240K |
| A41: Burn-Path Fee-Exempt Flash Loan Amplification | SOF+LAXO/BNB Chain (2026-02-14/22) | $438K |

### Full 44-Vector Check Results (Microstable)

**A40 ERC4626 Donation Attack** — ✅ DEFENDED  
`vault.total_deposits` is accounting field updated only via mint/redeem instructions. Raw SPL transfers to vault ATA do not inflate protocol accounting. No share-price oracle path.

**A41 Burn-Path Fee-Exempt** — ✅ DEFENDED  
No mining reward contract. Redeem fees applied uniformly. Payout computed before any burn. Per-slot caps limit flash-loan amplification.

**A1–A13 (Smart Contract Core)** — ✅ ALL DEFENDED  
CEI, checked math, PDA seed discriminators, Pyth feed-ID binding, 2-of-3 keeper set, per-slot flow caps, commit-reveal for large rebalances, strict account owner checks.

**B14–B20 (Keeper/Infra)** — ✅ DEFENDED / ⚠️ PARTIAL  
- Cross-RPC validation: ✅  
- 2-of-3 keeper set: ✅  
- Leader rotation: ✅  
- B17 Checkpoint Poisoning: ⚠️ keeper state file checksums not verified this cycle  
- B19 Log Scrub: ⚠️ keeper log masking not confirmed this cycle  

**C21–C30 (Economic)** — ✅ ALL DEFENDED  
Progressive fees, circuit breaker (MINT_DEPEG_PAUSE_THRESHOLD 3%), per-slot caps, multi-collateral, TWAP/staleness.

**D26–D34 (Infrastructure/AI)** — ✅ DEFENDED / ⚠️ PARTIAL  
- CSP: `default-src 'self'; script-src 'self'` (no external scripts): ✅  
- D33 Transitive Typosquat: ⚠️ Cargo.lock attestation not checked this cycle  
- D34 WASI: ✅ N/A (no Wasmtime embedding in keeper)

**A32, A38, A39** — ✅ N/A (no cross-chain, no ZK, no upstream fork)

### Today's Verdict
**0 CRITICAL / 0 HIGH / 0 MEDIUM new findings.**  
Existing ⚠️ PARTIAL items (B17, B19, D33) are carried operational items from prior cycles — no regression.  
Matrix: 42 → **44 vectors**. Incidents timeline updated.

---

## 2026-03-10 Daily Check

### Source Sweep (24h~7d window)
- Reviewed: rekt.news, hacked.slowmist.io, Bitget news, Yahoo Finance, SpazioCrypto, PeckShield on-chain data, IDOSLaunchpad, AllCryptocurrencyDaily, InvEzz, Blockchain Magazine, SearXNG fallback.
- **1 new incident-validated exploit pattern** identified: Sillytuna Address Poisoning + Physical Coercion (2026-03-04, $24M).
- **0 new Solana-native smart contract vulnerabilities** in this window (Solv Protocol A46 from 03-06 already added 03-07).
- Step Finance shutdown confirmed (B36 aftermath) — no new vector required.
- B52 (AI Memory Poisoning) from Microsoft Security Blog 2026-03-06 already added in prior run.

### New Patterns Added Today

| Vector | Incident | Amount | Date |
|--------|---------|--------|------|
| **B53 (NEW): Address Poisoning + Physical Coercion Hybrid** | Sillytuna wallet (Ethereum) | ~$24M aEthUSDC | 2026-03-04 |

**B53 Technical Summary**: Two-phase attack. Digital phase: attacker generates vanity look-alike wallet (matching first/last 4-6 chars of victim's regular counterpart), sends dust transactions to poison victim's transaction history, victim copies wrong address when initiating next large transfer → 23.6M aEthUSDC drained in one TX. Physical phase: coercion (violence) confirmed in reporting. All on-chain transactions cryptographically valid — no smart contract vulnerability. Class accounts for >$1.2B losses 2024–2026. PeckShield detected on-chain in real time; funds laundered via Monero.

### Full 53-Vector Check Results (Microstable)

**B53 Address Poisoning + Physical Coercion Hybrid** — ✅ **N/A (On-chain Program)**
- `lib.rs` does not process user wallet transaction history; account resolution is at instruction level via Anchor accounts
- Keeper (automated): N/A — no human copy-paste UX path
- Dashboard (`index.html`):
  - "Live Transaction Feed" shows transaction **signatures** only — not from/to addresses; not a dust-injection surface
  - `walletAddressView` renders connected wallet address in HTML (line 850) — JS rendering in `app.js` not yet audited for truncation-only display
  - ⚠️ LOW risk: if `app.js` renders address truncated in clipboard copy actions, it could create a lookalike confusion surface in future UX
  - No "recent counterparty address" shortcuts found in current dashboard
- **Verdict: ✅ N/A for on-chain + keeper; ⚠️ LOW residual dashboard UX risk**

**A1 Reentrancy** — ✅ DEFENDED (carry-forward)
**A2 Flash Loan + Price Manipulation** — ✅ DEFENDED (carry-forward)
**A3 Oracle Manipulation** — ✅ DEFENDED (carry-forward)
**A4 Access Control** — ✅ DEFENDED (carry-forward)
**A5 Integer Overflow** — ✅ DEFENDED (carry-forward)
**A6–A13** — ✅ DEFENDED (carry-forward)
**A32–A36** — ✅ DEFENDED / carry-forward (no code changes detected)
**A38–A40** — ✅ DEFENDED (carry-forward)
**A41–A43** — ✅/⚠️ A43 partial (carry-forward)
**A44–A52** — ✅/⚠️ N/A or carry-forward
**A46** — ✅ N/A (SPL Token, no ERC721 path)
**B14–B20** — ✅/⚠️ (carry-forward)
**B29** — ✅ DEFENDED (carry-forward)
**B35–B40** — ✅/⚠️ (carry-forward)
**B41–B52** — ✅/⚠️ (carry-forward)

**❌ HIGH (carry-forward) — B45 Post-Audit Deployment Delta**
- Still open from 2026-03-05. Audited commit: `f327e7c6df0fae25171f0e00be316f8f7cf4a5c8`. Current delta vs audited: `adds=3281, dels=324`. No `audit-attestation.json` or CI delta gate found.
- **Blue-team directive** (unchanged): add `audit-attestation.json`, CI-block PRs on critical path without attestation refresh, publish `last_audited_commit` on dashboard.

**⚠️ MEDIUM (carry-forward) — A43 Commit/Reveal Threshold Circumvention**
- No epoch-level cumulative drift accumulator found. Risk: repeated sub-threshold rebalances bypass commit/reveal over 160 slots.

**⚠️ MEDIUM (carry-forward) — B44 SPL Delegate Drain Conduit**
- `mint()` does not check `user_collateral.delegate` field. Protocol PDA vaults ✅ safe; user ATA delegate launder path ⚠️ unpatched.

**⚠️ LOW — B53 Dashboard Residual**
- `walletAddressView` full-address rendering in `app.js` not confirmed. Recommend: verify clipboard copy uses full Base58 address, not truncated display string.

### Today's Verdict
- New vectors added: **1 (B53 Address Poisoning + Physical Coercion Hybrid)**
- Findings: **0 CRITICAL / 0 HIGH new** (B45 HIGH still open from 2026-03-05) / 1 LOW new (B53 dashboard UX)
- Carry-forward: B45 HIGH, B44 MEDIUM, A43 MEDIUM, B53 LOW, D33 LOW
- Matrix: 52 → **53 vectors**

---

## 2026-03-11 Daily Check

### Source Sweep (24h~48h window: 2026-03-10 ~ 2026-03-11)
- Reviewed: rekt.news, hacked.slowmist.io, Bitget news, BTCC, QuillAudits exploit analyses, Brave Search, fallback SearXNG.
- **1 new incident** identified: Gondi NFT platform (2026-03-10, ~$230K).
- No new Solana-native smart contract vulnerabilities this window.
- B54 (Nation-State APT AI Tradecraft) and D36 (HTTP Caching Oracle Poisoning) already documented from prior cycle.
- No new CVEs affecting Solana/Anchor or Microstable's Rust dependency set detected.

### New Patterns Added Today

| Vector | Incident | Amount | Date |
|--------|---------|--------|------|
| **A4 reinforced — NFT Purchase Bundler Missing Asset Owner Verification** | Gondi NFT Platform (Ethereum) | ~$230K (78 NFTs) | 2026-03-10 |

**A4 Reinforcement Technical Summary**: Gondi's `Purchase Bundler` function in the `Sell & Repay` contract (deployed 2026-02-20) verified function-level caller authorization but not asset-level ownership. The function checked "is caller allowed to invoke this bundler?" but omitted "is caller the actual owner or borrower of this specific NFT?" Attacker exploited the gap to drain 78 NFTs (44 Art Blocks, 10 Doodles, 2 Beeple) worth $230K. Key generalization: any bundler/batch function that operates on user assets must independently verify both (a) caller's right to invoke the function AND (b) caller's ownership/authorization for each specific asset. Attack source confirmed: https://hacked.slowmist.io/

### Full 54-Vector Check Results (Microstable)

**A4 Access Control (Gondi sub-pattern: NFT Purchase Bundler Missing Asset Owner Verification)**
- `lib.rs` `mint()`: `token::transfer_checked(authority: ctx.accounts.user.to_account_info())` — SPL Token enforces user signature as transfer authority. No bundler pattern. ✅ DEFENDED
- `lib.rs` `redeem()`: similarly user-signed transfer authority. ✅ DEFENDED
- `lib.rs` `claim_stake()`: triple-verification: `require_keys_eq!(claimant, agent)`, `require_keys_eq!(record.agent, agent)`, `require_keys_eq!(escrow.agent, agent)` — no impersonation path. ✅ DEFENDED
- `lib.rs` `rebalance()`: 2-of-3 keeper quorum required; no user-specific asset targeted. ✅ DEFENDED
- No "Purchase Bundler"-style function that operates on user-owned assets exists in lib.rs. ✅ N/A (structural prevention)
- **Verdict: ✅ DEFENDED — Gondi A4 variant does not apply to Microstable's architecture**

**A1–A3, A5–A13 (carry-forward)** — ✅ DEFENDED (no code changes detected)
**A32–A43, A44–A52 (carry-forward)** — ✅/⚠️ carry-forward from 2026-03-10
**A46** — ✅ N/A (SPL Token, no ERC721 path)
**A49** — ✅ N/A (no ZK verifier)
**A50** — ✅ N/A (no zkVM)
**B14–B20, B29, B35–B40, B41–B54 (carry-forward)** — ✅/⚠️ carry-forward from 2026-03-10
**D26–D36 (carry-forward)** — ✅/⚠️ carry-forward from 2026-03-10

### Carry-Forward Open Items (unchanged)

**❌ HIGH (carry-forward) — B45 Post-Audit Deployment Delta**
- Open since 2026-03-05. Audited commit: `f327e7c6df0fae25171f0e00be316f8f7cf4a5c8`. Current delta vs audited baseline: `adds=3281, dels=324`. No `audit-attestation.json` or CI delta gate exists.
- **Blue-team directive**: add `audit-attestation.json`, CI-block PRs on critical path without attestation refresh, publish `last_audited_commit` on dashboard. URGENT — the B54 (Nation-State APT AI Tradecraft) assessment from 2026-03-10 notes that AI-assisted attackers can scan the unreviewed deployment delta within 24h.

**⚠️ MEDIUM (carry-forward) — A43 Commit/Reveal Threshold Circumvention**
- No epoch-level cumulative drift accumulator found. Risk: repeated sub-threshold rebalances (each <4% turnover) bypass commit/reveal over 160 slots.
- Blue-team directive: add per-epoch cumulative turnover accumulator; trigger commit/reveal when epoch sum crosses LARGE_REBALANCE_THRESHOLD.

**⚠️ MEDIUM (carry-forward) — B44 SPL Delegate Drain Conduit**
- `mint()` does not validate `user_collateral.delegate` field. Protocol PDA vaults are unaffected; however, if a user's collateral ATA has an attacker-controlled delegate set from a prior dApp interaction, the attacker could silently drain collateral from that ATA without the user re-signing. The protocol's `transfer_checked` uses the USER as the authority, so this only applies if the ATA already has a delegate set.
- Blue-team directive: add `require!(ctx.accounts.user_collateral_ata.delegate.is_none(), ErrorCode::DelegatePresent)` in `mint()` to reject ATAs with active delegates.

**⚠️ LOW (carry-forward) — B53 Dashboard Residual**
- `walletAddressView` full-address clipboard rendering not confirmed in `app.js` (file not audited). Low risk.

### Today's Verdict
- New incidents found: **1 (Gondi 2026-03-10, $230K — A4 Access Control reinforcement)**
- New attack vectors added: **0** (Gondi maps to existing A4 sub-pattern)
- Findings: **0 CRITICAL / 0 HIGH new** (B45 HIGH still open since 2026-03-05) / **0 MEDIUM new** / **0 LOW new**
- Carry-forward: B45 HIGH, B44 MEDIUM, A43 MEDIUM, B53 LOW, D33 LOW
- Matrix: **54 vectors** (no new vector added today; A4 reinforced with Gondi sub-pattern)

---

## 2026-03-26 — Daily Security Sweep

**Evolution cycle**: BLACK TEAM 03:00 KST | Operator: Miss Kim
**Matrix state before**: 90 vectors (META-01~21) | **After**: 93 vectors (META-01~22)

### New Patterns Added Today

| Vector | Incident / Source | Date |
|--------|-------------------|------|
| **A74 full — Rust tar-rs CI/CD Build Pipeline Symlink Traversal + PAX Size Injection** | RUSTSEC-2026-0067 (CVE-2026-33056) + RUSTSEC-2026-0068 (RustSec, 2026-03-23) | 2026-03-23 |
| **A75 full — Audit-Evading Economic Exploit Design (Meta-Technique)** | Solana Security Toolbox 2026, dev.to (2026-03-17) + pattern synthesis | 2026-03-17 |
| **A72 reinforcement — AWS KMS Cloud Infrastructure Angle** | Chainalysis Resolv Labs post-mortem (2026-03-25) | 2026-03-25 |
| **META-22 — Cloud KMS Trust Boundary Collapse** | Synthesis from Chainalysis Resolv analysis | 2026-03-25 |

### Full Vector Sweep Results (Today's New Vectors)

**A74 — tar-rs CI/CD Symlink Traversal (RUSTSEC-2026-0067/0068)**
- Checked all Microstable `Cargo.toml` files for `tar` crate dependency → **no `tar` crate found**
- Microstable keeper deployment does not use Rust tar-based artifact extraction
- **Verdict: ✅ N/A — structural prevention (no tar crate dependency)**

**A75 — Audit-Evading Economic Exploit via Manual Oracle Deviation**
- Checked `update_oracle()` in `lib.rs`: accepts any `price` in range `[PRICE_MIN=$0.50, PRICE_MAX=$1.50]`
- Requires 2-of-3 keeper quorum AND MANUAL_ORACLE_MODE active (120-slot time-box)
- No on-chain check that `|new_price - last_pyth_price|` stays within tight deviation band
- Attack path: 2-of-3 keeper compromise → enable MANUAL_ORACLE_MODE → write $0.50 USDC oracle → attacker mints MSTB at 2× rate → oracle restored → redeem MSTB for double collateral
- Damage bound: per-slot cap (6%), per-TX cap (2%), 120-slot window = max ~72M MSTB from $10M TVL if all caps maximally exploited — significant but bounded
- **Verdict: ⚠️ MEDIUM — Existing caps limit blast radius. Gap: no per-write Pyth-deviation check**
- **Blue-team directive**: add `const MAX_MANUAL_ORACLE_DRIFT_BPS: u64 = 500; // 5%` and `require!(price.abs_diff(last_known_pyth_price) <= MAX_MANUAL_ORACLE_DRIFT_BPS * last_known_pyth_price / 10_000)` in `update_oracle()` to cap manual price deviation relative to last Pyth observation.

**A72 + META-22 — Cloud KMS Trust Boundary / Resolv Pattern**
- Re-verified Microstable: `mint()` is USER-signed (not keeper), per-slot/TX caps enforced on-chain
- Even 2-of-3 keeper cloud compromise ≡ worst-case keeper compromise → NO uncapped minting possible
- **Verdict: ✅ DEFENDED — architectural difference from Resolv (user-signed mint + on-chain caps)**

**Dashboard D26 (frontend security)**
- CSP: `script-src 'self'` confirmed in `<meta>` CSP tag → no external scripts
- Local vendor scripts: `./vendor/solana-web3-1.95.3.iife.min.js` — SRI hash not present
- **Sub-finding: ⚠️ LOW — vendored script has no SRI integrity check**
- **Blue-team directive**: add `integrity="sha384-..."` attribute to `<script src="./vendor/...">` tags

### All Carry-Forward Items (unchanged from prior sweeps)

| Severity | Finding | Open Since |
|----------|---------|-----------|
| ❌ HIGH | B45 Post-Audit Deployment Delta (3,281 lines unattested vs audited commit `f327e7c6`) | 2026-03-05 |
| ⚠️ MEDIUM | A43 Commit/Reveal Threshold Circumvention (no epoch-level cumulative turnover accumulator) | 2026-03-10 |
| ⚠️ MEDIUM | B44 SPL Delegate Drain Conduit (no `delegate.is_none()` check in `mint()`) | 2026-03-10 |
| ⚠️ MEDIUM | A75 Manual Oracle Drift (no per-write Pyth-deviation cap in `update_oracle()`) | **NEW 2026-03-26** |
| ⚠️ LOW | B53 Dashboard residual (wallet address clipboard rendering unconfirmed in app.js) | 2026-03-08 |
| ⚠️ LOW | D26 vendored script SRI missing | **NEW 2026-03-26** |

### Today's Verdict
- New incidents collected: **1** (Resolv Labs Chainalysis cloud-KMS detail, 2026-03-25)
- New attack vectors fully documented: **2** (A74, A75 — previously table-only, now full sections)
- A72 reinforced with Chainalysis cloud-KMS infrastructure angle
- META-22 added (Cloud KMS Trust Boundary Collapse synthesis)
- Findings: **0 CRITICAL / 0 HIGH new** / **1 MEDIUM new (A75)** / **1 LOW new (D26 SRI)**
- Matrix: **93 vectors** (A74, A75 full + A72 reinforcement + META-22)

## 2026-06-26 Daily Check
### Source Sweep (24h~7d window: 2026-06-19 → 2026-06-26 KST)
- Sources checked: `https://rekt.news/`, `https://hacked.slowmist.io/en/`, `https://immunefi.com/blog/`, `https://github.com/advisories?query=solana`, `https://solana.com/news/solana-ecosystem-security`, `https://blog.trailofbits.com/2026/`, `https://osec.io/blog/`, `https://neodyme.io/en/blog/`, plus fallback search and current Microstable code / lockfile re-read.
- **Confirmed in-window items**:
  1. **Yield Yak / `vote.yieldyak.com` (2026-06-24)** remains an already-admitted **D26 reinforcement**, not a new vector today.
  2. **Taiko Bridge (2026-06-21~22)** remains an already-admitted **A32 reinforcement**, not a new vector today.
  3. GitHub Advisory `solana` query, Solana security page, Trail of Bits / OtterSec / Neodyme / Immunefi current indexes still did **not** surface a fresh **Solana / Anchor / SPL** exploit-class advisory that changes today's matrix.

### Skill Delta Today
- **0 NEW vectors**
- **0 reinforcements**
- Updated: `SKILL.md`, `docs/microstable-black-team-daily-findings.md`
- Not updated: `references/attack-matrix.md`, `references/solana-specific.md`, `docs/blockchain-security-incidents-comprehensive.md`

### Immediate High-Priority Findings
- **B83 QUIC Out-of-Order Stream Gap Memory Exhaustion / Solana RPC Fragment-Hole Liveness Kill** — **HIGH active-latent**
  - Evidence: `solana/Cargo.lock:2984-2985` still pins `quinn-proto 0.11.13`; `solana/Cargo.lock:3296-3318,7164` still retains `rustls-webpki 0.103.9 / 0.101.7`.
  - Immediate blue-team fix: upgrade the Solana client dependency chain until `quinn-proto >= 0.11.15` is verified in lockfile, then re-run keeper startup / oracle cycle verification.
- **B45 Audit Attestation Gap / Post-Audit Deployment Delta** — **HIGH carry-forward**
  - Evidence: `microstable/security/audit-attestation.json` is still absent in direct filesystem inspection.
  - Immediate blue-team fix: add `security/audit-attestation.json` with audited commit hash, covered paths, artifact hashes, reviewer identity, and CI/release failure on absence or mismatch.

### Microstable Code Sweep
| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **B83 QUIC fragment-hole liveness kill** | keeper dependency chain | ❌ **HIGH active-latent** | `solana/Cargo.lock:2984-2985` still pins **`quinn-proto 0.11.13`**. The lockfile has not yet moved to the patched floor. |
| **B45 audit attestation gap** | all critical paths | ❌ **HIGH carry-forward** | `microstable/security/audit-attestation.json` is still missing. Audited-commit ↔ deployed-artifact binding remains absent. |
| **A75 manual-oracle drift guard** | keeper manual fallback + on-chain oracle write path | ⚠️ **MEDIUM carry-forward** | `solana/keeper/src/oracle.rs:744-815` still enables manual oracle mode and sends `ix_update_oracle`; `solana/programs/microstable/src/lib.rs:1571-1594,997+` still leaves manual update path without the same `validate_spot_vs_twap()` style anchor used on mint flow. |
| **A43 cumulative sub-threshold rebalance drift** | on-chain rebalance admission | ⚠️ **MEDIUM carry-forward** | `solana/programs/microstable/src/lib.rs:1571-1594` still gates commit/reveal on **single-call** `turnover >= LARGE_REBALANCE_THRESHOLD`. I still do **not** see a stateful cumulative drift accumulator across repeated sub-threshold rebalances. |
| **D27 RPC poisoned-failover / trust-layer takeover** | dashboard live RPC reads | ⚠️ **MEDIUM partial defense** | `docs/app.js:208-212` still keeps strict cross-RPC validation only for `getGenesisHash`, while ordinary runtime reads fall back to single-endpoint success. |
| **D26 frontend trust-anchor drift** | dashboard static client | ⚠️ **LOW carry-forward** | `docs/index.html:6` remains **meta-only CSP**, and `docs/app.js:46,1645` still embeds a **devnet faucet keypair** in browser code. |
| **A32 bridge message forgery (Taiko SGX-prover variant)** | on-chain / keeper cross-chain trust roots | ✅ **NOT ACTIVE today** | Re-read of `solana/programs/microstable/src/lib.rs`, `solana/keeper/src/`, `docs/app.js` still shows **no bridge asset-release path**, **no SGX / enclave attestation gate**, and **no prover-registration lane**. |

### Today's Verdict
- New incidents found: **0 admissible matrix delta**
- New attack vectors added: **0**
- Reinforcements applied: **0**
- New CRITICAL findings: **0**
- Active HIGH findings: **2** — **B83 active-latent**, **B45 carry-forward**
- Focused conclusion: 오늘은 매트릭스를 더 넓히는 날이 아니라, **이미 흡수한 최근 사고들이 현재 코드에 새 공격면을 열지 않았는지 재검증한 날** 이다. 다만 **B83** 과 **B45** 는 여전히 HIGH 상태로 남아 있어, blue-team 수정 없이는 daily sweep만으로 닫혔다고 볼 수 없다.

## 2026-08-15 Daily Check
### Source Sweep (24h~7d window: 2026-08-08 → 2026-08-15 KST)
- Sources checked: rekt.news, hacked.slowmist.io/en/, GitHub Advisory DB (Solana/Anchor/SPL), zai-search (Immunefi/ToB/OtterSec/Neodyme/X fallback). CVE-2026-45137 detail cross-checked via SentinelOne NVD entry + GHSA-c6rc-8jpp-2fgc.
- **Confirmed in-window items (matrix delta)**:
  1. **Coreum Bridge (2026-08-09, ~$200K)** — fake deposits via self-transfer of bridge's own wrapped tokens with valid memos → **A32 reinforcement NEW** (deposit verification by pattern recognition instead of inbound-value conservation).
  2. **Oraichain (2026-08-09)** — EVM cross-chain transfer path → unauthorized ORAI mint, chain-halt containment → **A32 reinforcement NEW**.
  3. **RRWallet / CVE-2026-71851 Ill Bloom (2026-08-06, ~$2M)** — CryptoJS weak RNG seeds → **B15 reinforcement NEW** (Coldcard/META-73 vacuous-verification gap, web-wallet domain).
  4. **Unistreets (2026-08-06, ~$17.75K)** — arbitrary calldata injection into NFT-custodial launchpad factory → **A4 reinforcement NEW**.
  5. **VerusCoin #2 backfill (2026-07-23, ~$7.54M)** — `checkExportAndTransfers` sibling gap of May-patched `checkCCEValues` → **A125 reinforcement NEW** (postmortem fixed the function, not the class).
  6. **Harmony Protocol (2026-08-11/12, ~4B ONE)** — empty-block protocol logic mint + totalSupply endpoint masking → **timeline-only**, matrix admission deferred (no public code-level mechanism yet).
- **CVE-2026-45137 / RUSTSEC-2026-0144 (Anchor `Program<System>` sentinel)**: already covered by **A123**. Re-checked live: `solana/Cargo.lock` pins `anchor-lang 0.31.1` (unaffected, <1.0.0); no anchor 1.0.x anywhere. ✅ NOT ACTIVE. Upgrade guard recorded: any Anchor 1.x migration must land ≥1.0.2.

### Skill Delta Today
- **0 NEW named vectors** (A123 already covers the Anchor CVE)
- **+5 reinforcements** (A32 ×2, A125, A4, B15) + 1 timeline-only entry (Harmony)
- Updated: `SKILL.md`, `references/attack-matrix.md`, `docs/blockchain-security-incidents-comprehensive.md`, `docs/microstable-black-team-daily-findings.md`

### Microstable Code Sweep (live-code verdicts)
| Vector | Code Target | Verdict | Notes |
|--------|-------------|---------|-------|
| **A6 redeem canonical-mint gap (CRITICAL carry)** | `solana/programs/microstable/src/lib.rs:2395-2396` (Redeem struct `mstb_mint`) | ❌ **CRITICAL STILL ACTIVE** | No `address=` / `mint::authority=` constraint on Redeem's `mstb_mint` (Mint struct has `mint::authority = protocol_state` at :2320; Redeem does not). In-handler `user_mstb_ata` check (:1352-1357) derives expected ATA **from the attacker-supplied mint** — circular. Attacker burns self-minted fake tokens, keeps real MSTB, extracts real collateral. |
| **A123 Anchor `Program<System>` sentinel (CVE-2026-45137)** | `solana/Cargo.lock` anchor-lang 0.31.1 | ✅ **NOT ACTIVE** | Unaffected range (<1.0.0); 5 `Program<'info, System>` sites in lib.rs are framework-validated in 0.31.x. Upgrade guard: Anchor 1.x migration must be ≥1.0.2. |
| **A32 Coreum fake-deposit / Oraichain EVM mint** | on-chain + keeper | ✅ **NOT ACTIVE** | No bridge/export/wrapped-asset path exists in Microstable. |
| **A4 Unistreets calldata injection** | `lib.rs` entrypoints | ✅ **NOT ACTIVE** | Anchor IDL-constrained entrypoints; no arbitrary-calldata passthrough; `program_id` usages are PDA derivations + owner checks only. |
| **B15 RRWallet CryptoJS RNG** | keeper/dashboard | ✅ **NOT ACTIVE** | Rust `solana-keygen` keygen; no JS keygen path. (Dashboard devnet faucet keypair = known D26, unchanged.) |
| **B83 QUIC fragment-hole (HIGH carry)** | `solana/Cargo.lock` | ❌ **HIGH carry-forward** | `quinn-proto` still 0.11.13. |
| **B45 audit attestation (HIGH carry)** | `microstable/security/` | ❌ **HIGH carry-forward** | `audit-attestation.json` still absent. |
| **A75 manual-oracle drift (MEDIUM carry)** | `keeper/src/oracle.rs:714-718` | ⚠️ **MEDIUM carry-forward** | Manual fallback still posts `ix_update_oracle` without spot-vs-TWAP anchor parity. |

### Blue-Team Fix Order (unchanged priority, A6 first)
1. **A6 CRITICAL**: store canonical `mstb_mint` pubkey in `ProtocolState` at `initialize`, then constrain Redeem's `mstb_mint` with `#[account(mut, address = protocol_state.mstb_mint @ ErrorCode::InvalidMint, mint::authority = protocol_state)]`. Mirror the same canonical pin in every burn/mint leg (`lib.rs:1086-1119` Mint path already has authority pin; add address pin there too).
2. **B83 HIGH**: upgrade Solana client dependency chain until `quinn-proto >= 0.11.15` verified in `Cargo.lock`.
3. **B45 HIGH**: add `security/audit-attestation.json` (audited commit hash, covered paths, artifact hashes, reviewer identity) + CI fail-on-absence.
4. **A75 MEDIUM**: apply `validate_spot_vs_twap()`-style anchor to manual oracle update path or disable manual mode in production.

### Today's Verdict
- New admissible matrix delta: **+5 reinforcements, 0 new named vectors**
- New CRITICAL findings: **0** (but **A6 CRITICAL carry-forward re-verified live — still unfixed**)
- Active HIGH: **B83, B45 (+ A3/HERMES-H1, A10, D45/B15 per SKILL.md carry set)**
- Focused conclusion: 오늘의 신규 패턴(브릿지 위장 입금·EVM 민트·calldata 주입·JS RNG)은 모두 Microstable 비활성 도메인이나, **A6 redeem canonical-mint gap은 3주째 방치된 CRITICAL**로 blue-team 수정 없이는 다음 스윕에서도 동일 판정이 반복된다.

## 2026-08-24 Daily Check

### Source Sweep (24h~7d window: 2026-08-17 → 2026-08-24 KST)
- Sources checked: rekt.news (front page), SlowMist Hacked (main + Solana category), RustSec advisory feed, Immunefi, GitHub Advisory (Solana/Anchor/SPL), Trail of Bits / OtterSec / Neodyme surfaces, zai-search X/community fallback (oneDay + oneWeek).
- **New named vectors: 0. New reinforcements: 0.** SlowMist's newest entry remains 2026-08-18 Maya (A149, added 2026-08-23); RustSec's newest remains the 2026-08-20 arrayref cluster (B99). rekt front-page items (Harmony rekt2→A32 closed, Coinsbuy→B15, Coldcard→B15-entropy/META-73, VerusCoin#2→A125, AFX→B15, Ostium→A146-family, Bonzo→META-73, BonkDAO→governance) all pre-mapped. Drift/Kelp DAO news in-window are retrospective coverage of already-mapped incidents (Drift: 21 matrix matches incl. 2026-08-18 Chainalysis reinforcement; Kelp: 45 matches).
- **Inadmissible candidates rejected**: Texture (Solana lending, $2.2M) — SlowMist entry predates 2026-03-11, outside window, no published code-level mechanism located; KITE Foundation (08-06, $0 loss, plain key-leak class already B15-covered). No skill delta; SKILL.md/attack-matrix/timeline unchanged.

### Microstable Code Sweep (live-code verdicts; working tree unchanged since 2026-02-28, zero drift vs 2026-08-23 audit — no commits since 08-20, all mtimes ≤02-28)
| Vector | Code Target | Verdict | Evidence (live read today) |
|---|---|---|---|
| **A6 fake-MSTB redeem (CRITICAL carry)** | `lib.rs:2396` Redeem `mstb_mint` | ❌ **CRITICAL STILL ACTIVE (~4주째)** | `#[account(mut)]` only — no `address =`/`mint::authority` pin; Mint path has pin at :2320; handler :1353 derives expected ATA from attacker-supplied mint (circular) |
| **B83 QUIC (HIGH carry)** | `Cargo.lock` quinn-proto | ❌ **HIGH carry-forward** | still `0.11.13` |
| **B45 attestation (HIGH carry)** | `security/` | ❌ **HIGH carry-forward** | `audit-attestation.json` still absent |
| **B99 yank-forced resolution (added 08-23)** | `Cargo.lock` | ✅ NOT ACTIVE re-verified | arrayref pinned `0.3.9`; 0/8 malicious crates+typosquats in lock |
| **B98 h2 empty-DATA (added 08-19)** | `Cargo.lock` incl. new keeper `reqwest 0.12.28` | ✅ NOT ACTIVE re-verified | `h2`: 0 matches — reqwest added with `default-features=false` (no http2); keeper stays HTTP/1.1. **Guard**: enabling reqwest `http2` feature flips this to ACTIVE until `h2 ≥0.4.16` |
| **A149 uncapped subsidy (added 08-23)** | `lib.rs` | ✅ NOT ACTIVE re-verified | grep subsid/insur/compensat/rebate/bounty = 0 handler hits |

### Today's Verdict
- New incidents/vectors/reinforcements: **0 / 0 / 0** — window fully pre-captured by 2026-08-23 run (Maya→A149, arrayref→B99).
- New CRITICAL/HIGH: **0**. Carries unchanged: **A6 CRITICAL, B83 HIGH, B45 HIGH** (+ Hermes false-success, A75, A43, D26 per standing set).
- Blue-team fix order unchanged: **A6 first** (pin Redeem `mstb_mint` with `address = protocol_state.mstb_mint @ ErrorCode::InvalidMint` + mirror address pin on Mint path), then B83 (quinn-proto ≥0.11.15), B45 (attestation manifest), A75 (manual-oracle anchor parity). A6이 4주째 방치된 CRITICAL — 다음 blue-team 스프린트 최우선.

## 2026-08-30 Daily Check

### Source Sweep (24h~7d window: 2026-08-24 → 2026-08-30 KST)
- Sources: rekt.news (front page + term-labs-rekt), SlowMist Hacked (full recent list), zai-search (X/community fallback, oneWeek). Immunefi/GitHub Advisory/OtterSec/Neodyme/ToB: no new admission-grade Solana/Anchor/SPL disclosure found in window.
- **New named vectors: 1 (B101 — Avici/Rain). New reinforcements: 2 (C23 Term mechanics, A2/A3 Moonwell+CometDEX). Timeline additions: 6.**
- Avici/Rain (08-28, Solana): admission satisfied at instruction level (`AddCollateralAdmin` named in official disclosure); signature-validation internals flagged pending postmortem. Raydium headlines in-window were retrospective June-10 coverage — rejected (pre-captured). FH Token ($20K) admitted as timeline-only minor.

### Microstable Code Sweep (live-code verdicts, working tree unchanged — no commits since 08-20, mtimes ≤02-28)
| Vector | Code Target | Verdict | Evidence (live read today) |
|---|---|---|---|
| **B101 signature-bundle privilege grant (NEW)** | `lib.rs` full + `keeper/src/` | ✅ NOT ACTIVE | No off-chain signature verification in program (0 verify paths); privileged instructions = Signer + `require_keeper_quorum` (2-of-3 fixed `keeper_set`) / `TRUSTED_INITIALIZER` pin / timelocked rotation; no runtime role-grant instruction exists; mainnet immutable (`program-immutability-proof.txt`) closes version-skew lane; Pyth = CPI to pinned `PYTH_RECEIVER_PROGRAM`; keeper = standard tx signatures + config integrity sig file |
| **A6 fake-MSTB redeem (CRITICAL carry)** | `lib.rs:~2396` Redeem `mstb_mint` | ❌ **CRITICAL STILL ACTIVE** | `#[account(mut)]` only — no `address`/`mint::authority` pin; Mint path pin confirmed present (~:2323); redeem handler derives user ATA from attacker-supplied mint (circular validation). Blue-team fix unchanged: `#[account(mut, address = ...canonical mstb mint...)]` or `mint::authority = protocol_state` mirror + dedicated `ErrorCode` |
| **HERMES-H1 (HIGH carry)** | `keeper/src/hermes.rs:61-69` | ❌ **HIGH carry-forward** | `HermesPostedUpdate` still 7 fields (symbol, collateral_index, price, confidence, publish_time, observed_slot, signature) — no `posted_price_account` binding |
| **C23/A150 participation-vacuum scan (Term-lesson)** | `lib.rs` quorum surfaces | ✅ NOT ACTIVE | All quorums fixed 2-of-3 over `keeper_set` — none computed over open-enrollment populations; `RegisterAgent` (open) feeds no voting; `KEEPER_ROTATION_DELAY_SLOTS = 100` is a const, not governance-writable (no self-zeroing analog of Zodiac Delay); watch: any future agent-majority vote or token-voting wrapper = instant activation |
| **B99/B98 dependency carries** | `Cargo.lock` | ✅ NOT ACTIVE re-verified | arrayref still pinned 0.3.9; h2 still 0 matches |

### Today's Verdict
- New CRITICAL/HIGH Microstable findings: **0** — B101 assessed against live code and judged NOT ACTIVE (structural absence of the entire authorization lane, not just correct implementation of it).
- Carry-forward unchanged: **A6 CRITICAL (unfixed since first flag — highest priority), HERMES-H1 HIGH, A10 HIGH, B45 PARTIAL, B83 HIGH**.
- Blue-team fix order unchanged: **A6 → HERMES-H1 (posted_price_account field) → B83 → B45**. A6은 1행 constraint 추가로 닫히는 결함 — 다음 blue-team 스프린트 전면 최우선.

## 2026-09-01 Daily Check

**Focus vectors**: B106 (NEW — mirrored-ledger conservation break, MANTRA/Cosmos EVM) · A2/A3 (Tectonic $74M governance-token collateral lesson) · carry-forward A6/A10/HERMES-H1/B83/B45.

| Vector | Verdict | Evidence (live code read) |
|---|---|---|
| **B106 mirrored-ledger underflow sweep** | ✅ NOT ACTIVE | `programs/microstable/src/lib.rs`: `wrapping_`/`overflowing_` **0건**, checked/saturating 113건; keeper `wrapping_`는 `integration_tests.rs:198-199` RNG(테스트)만. Dual-ledger mirror 부재(단일 `protocol_state` 원장), vesting/escrow 계정 타입 부재, 무서명 privileged debit 경로 부재(모든 지출 = SPL Token CPI + 권한 검증). |
| **A2/A3 governance/low-liquidity collateral (Tectonic class)** | ✅ 구조적 방어 | 담보 = 고정 스테이블 4종(USDC/USDT/DAI/USDS), `require_collateral_decimals` 6-decimals invariant(lib.rs:166-170, 285-289), collateral-index feed allowlist(PTV2-005/PTV2-003); 신규 담보 승인 surface 없음. Keeper oracle: `is_stale` 게이트(oracle.rs:297, 563) + `deviation_bps` 검증 실재. 거버넌스 토큰 담보 경로 자체가 없음 — Tectonic/Moonwell 클래스 배제. |
| **A6 redeem-side mint authority 미고정** | ❌ CRITICAL UNFIXED (26일차) | lib.rs:~2395 `mstb_mint` = bare `#[account(mut)]`; Mint path(2320)는 `mint::authority = protocol_state` pin 존재 — 비대칭 지속. 1-line fix 대기. |
| **A10 redeem burn passed-in mint** | ❌ HIGH UNFIXED | lib.rs:~1360 `token::burn` CPI가 전달받은 `ctx.accounts.mstb_mint` 사용. |
| **HERMES-H1 가격 계정 미검증 업데이트** | ❌ HIGH UNFIXED | `HermesPostedUpdate`(keeper/src/hermes.rs) 7필드 — `posted_price_account` 부재. |
| **B83 quinn-proto 0.11.13** | ❌ HIGH UNFIXED | `solana/Cargo.lock` 확인. |
| **B45 audit attestation** | ⚠️ PARTIAL | `security/` 리포트 존재, `audit-attestation.json` 부재 (carry-forward). |
| **B105 debounce reset** | ⚠️ LOW-MEDIUM | monitor.rs:212/320 `consecutive_emergency_cycles = 0` 리셋 실재 (구조 개선 권고 유지). |

**신규 CRITICAL/HIGH: 0** (B106·A2/A3 모두 NOT ACTIVE/구조적 방어). 기존 미수복 4건(A6/A10/HERMES-H1/B83)은 전부 재검증으로 확인 — 블루팀 수정 여전히 대기 중. 긴급 알림 없음.

## 2026-09-04 Daily Check

### Source Sweep (24h~7d window: 2026-08-28 → 2026-09-04 KST)
- Sources: rekt.news (front + kiichain-rekt), SlowMist Hacked (full recent list), zai-search (X/community oneDay+oneWeek), RustSec/GHSA (anchor-lang, CVE-2026-45137), Immunefi (OnRe program — JS-rendered, unverifiable), OtterSec/Neodyme/ToB surfaces (0 new).
- **신규 벡터 0 · 명명 서브패턴 2 · 강화 1 · 클러스터 노트 1 · 타임라인 5건 추가.**
- **09-03 런 누락 정정**: 어제 "quiet window" 판정과 달리 SlowMist 08-29~08-31 엔트리 4건(Full Sail/Switchboard, Ankr ankrFLOW, Float, Balancer V1)이 스킬 어디에도 매핑되지 않은 채 남아 있었음 — 오늘 정식 심사·반영.
- **A3 신규 서브패턴 「Oracle-Infra Publisher-Key Admission Forgery」(Switchboard 08-29, 입증등급)**: 오라클 프로덕션 서명 코드가 공격자 키를 정상 발행자로 승인 → 모든 소비자측 검증 통과. Full Sail $91K + IOTA 무근거 VUSD 4.94M 발행 + 4체인 피드 할트. Bonzo(verifier 오승인)·Ostium(정상 키 남용)와 변별: 인프라의 키 승인 평면 자체가 침해됨. 소비자측 바인딩 무력 — 잔여 방어는 보조 오라클 합의·편차 서킷브레이커·stale→pause뿐.
- **C22 서브패턴 「Collateral Supply-Integrity Dependency」(Ankr ankrFLOW 08-31, admission-partial)**: 무근거 LST 발행 → E-mode 담보 → 대출 드레인. 루트 함수 미공개(포스트모템 대기)로 강화로만 등재, 신규 벡터 아님.
- **A34 강화(Balancer V1 08-31, $234K)**: 2023 공개 rounding 클래스의 3차 재발 — 레거시 V1 풀은 어느 수정 범위에도 속하지 않았음. 시간축+배포축 클래스 레지스트리 실패.
- **Float Protocol($28K)**: slot0 vs TWAP 고전 — 타임라인-only. **KiiChain 포스트모템**: 상류 코드 소유자가 사적 통지 전에 수정을 공개 → 공개 자체가 공격 창을 열었다는 고발 — B106/B45 클러스터 노트로 등재.
- Advisory: RUSTSEC-2026-0144/CVE-2026-45137(anchor-lang)은 5/18 발행 선점(A6/A12 계열). 신규 RustSec/Solana CVE 0건.

### Microstable Code Sweep (live-code verdicts; working tree unchanged — last commit 08-06, mtimes 02-28, zero drift)
| Vector | Code Target | Verdict | Evidence (live read today) |
|---|---|---|---|
| **A3-Switchboard oracle-infra key admission (NEW)** | keeper/src/oracle.rs + lib.rs | ⚠️ **부분방어** | Pyth `PYTH_RECEIVER_PROGRAM` 고정(lib.rs:93, CPI :3225 / oracle.rs:21,481) + `is_stale` 게이트(oracle.rs:297,563) + `deviation_bps`(oracle.rs:849) — 관측된 100×/10^6× 편차는 저지. 잔여: Pyth **단일 오라클** 구조 — checklist 105(보조 오라클 합의) 미구현. Pyth 인프라 자체 침해 시 deviation bound가 유일한 경제적 안전판 |
| **C22-Ankr collateral supply-integrity (NEW)** | lib.rs collateral admission | ✅ **구조적 방어** | 담보 = 고정 4 스테이블(pubkey/피드 상수 + `require_collateral_decimals` 6-decimals invariant lib.rs:167-170,286-289) — LST/영수증 담보 승인 surface 부재 |
| **A34-Balancer rounding (NEW)** | lib.rs 수학 전체 | ✅ NOT ACTIVE | LP/풀 셰어 수학 부재(lp_token/pool_share/bpt 0매치), checked/saturating 113건 |
| **A6 fake-MSTB redeem (CRITICAL carry)** | lib.rs:2396 Redeem `mstb_mint` | ❌ **CRITICAL STILL ACTIVE — 29일차** | bare `#[account(mut)]` 재확인; mint 경로 pin(2321-2325)과의 비대칭 지속 |
| **A10 redeem burn passed-in mint** | lib.rs:~1362 `token::burn` CPI | ❌ HIGH UNFIXED | `ctx.accounts.mstb_mint` 전달값 그대로 사용 |
| **HERMES-H1 가격 계정 미검증 업데이트** | keeper/src/hermes.rs:61-69 | ❌ HIGH UNFIXED | `HermesPostedUpdate` 7필드, `posted_price_account` 부재 |
| **B83 quinn-proto 0.11.13** | Cargo.lock:2984-2985 | ❌ HIGH UNFIXED | 라이브 확인 |
| **B45 audit attestation** | security/ | ⚠️ PARTIAL | `audit-attestation.json` 여전히 부재 |

### Today's Verdict
- 신규 CRITICAL/HIGH: **0** (신규 서브패턴 3건 모두 부분방어/구조적 방어/NOT ACTIVE).
- Carry-forward: **A6 CRITICAL 29일째 — 동일 1-line fix 대기**, A10·HERMES-H1·B83 HIGH, B45 PARTIAL. 블루팀 수정 순서 불변: **A6 → HERMES-H1 → B83 → B45**.
- 오늘의 신규 교훈 요약: 오라클 인프라 키 승인 침해에 대해서는 소비자측 검증이 무력하다 — Microstable의 `deviation_bps`+stale-pause가 유효 방어선이며, 보조 오라클(checklist 105)이 남은 유일한 구조적 개선.

## 2026-09-23 — 일일 점검 (A155 신규 승격 + A32-Nomic 종결 반영, HEAD 23c0163·dirty 39·mtime 02-28 동결)

**적용 신규 벡터**: A155 (Radix borrowed-reference capability downgrade) + A32-Nomic 종결("two mints, one delivery"). **결과: 신규 CRITICAL/HIGH/MEDIUM 0.**

| 항목 | 위치 | 판정 | 증거 |
|---|---|---|---|
| **A155 대여-참조 권한 다운그레이드 (NEW)** | lib.rs UncheckedAccount 전수 | ✅ **DEFENDED(소비-프레임)** | pyth 경로가 소비 함수 내부에서 권한 재유도 — `require_keys_eq!(pyth_price_account.key(), vault.pyth_price_feed)` lib.rs:3159-3162 + feed_id 동등 + publish_time ≤60s + PRICE_MIN/MAX + confidence 상한 + owner/authority(3145-3185); 마이그레이션 UncheckedAccount(2100-2120·2618-2621) 바디 결속 승계, remaining_accounts 0, invoke 2지점(446/3002) 구성 시스템 전송 |
| **A32-Nomic 이중 민트 (WATCH 종결)** | lib.rs 포워딩 경로 | ✅ NOT ACTIVE(구조적) | forward/passthrough grep 0매치 재실행 — 커스텀 포워딩 레인 부재 |
| **A6 fake-MSTB redeem (CRITICAL carry)** | lib.rs:2394-2396 | ❌ **CRITICAL STILL ACTIVE — 49일차** | bare `#[account(mut)] mstb_mint` 라이브 재확인; mint 경로 pin(~2321)과의 비대칭 지속 |
| **A10 redeem burn passed-in mint** | lib.rs:1352·1364 | ❌ HIGH UNFIXED | `expected_user_mstb`가 전달 mint로 자기참조 도출(1352), burn CPI가 전달 mint 사용(1364) |
| **HERMES-H1 가격 계정 미검증 업데이트** | keeper/src/hermes.rs:62-69 | ❌ HIGH UNFIXED | `HermesPostedUpdate` 7필드, `posted_price_account` 부재 |
| **B83 quinn-proto 0.11.13** | Cargo.lock | ❌ HIGH UNFIXED | 라이브 확인 |
| **B45 audit attestation** | security/ | ⚠️ PARTIAL | 8파일 존재·`audit-attestation.json` 부재 — **금일 신규 논거**: A155 방어5·A32-Nomic audit-revision drift 모두 commit×path 결속 증명 문서를 요구, 이 갭이 재지목 대상 |
| **RUSTSEC-0285 rustls 0.23.36** | Cargo.lock | ⚠️ MEDIUM | `cargo update -p rustls` 권고 유지 |
| 키퍼/대시보드 | keeper/src·docs/index.html | ✅ 정상 | 하드코딩 시크릿 0매치, innerHTML/document.write/eval 0매치 |

### Today's Verdict
- 신규 CRITICAL/HIGH/MEDIUM: **0** (A155·A32-Nomic 모두 DEFENDED/NOT ACTIVE).
- Carry-forward: **A6 CRITICAL 49일째 — 동일 1-line fix 대기**(`#[account(mut, mint::authority = protocol_state)]` 또는 `require_keys_eq!(mstb_mint.key(), protocol_state.mstb_mint)`), A10·HERMES-H1·B83 HIGH, B45 PARTIAL. 블루팀 수정 순위 불변: **A6 → HERMES-H1 → A10 → B83 → B45**. B45 신규 권고: 감사 아티팩트에 커버 경로 목록+커밋 해시 포함(commit×path 결속 — audit-revision drift 탐지 전제).
- 오늘의 신규 교훈 요약: 권한이 참조의 분류에서 유도되면 대여가 분류 세탁이 된다(A155) — 소비 프레임 재유도가 교리; 감사 라벨은 커밋에 결속되고 재작성이 재검토를 연다(audit-revision drift). Radix 공식 포렌직의 AI-발견 귀속: 공개 소스 인가 경로의 연속 자동 재검토가 방어의 대칭 의무.

## 2026-09-24 — 일일 점검 (C23-Neutron 강화 + 퍼플 큐 8건 흡수, HEAD 23c0163·dirty 39·mtime 02-28 동결 50일)

- **신규 CRITICAL/HIGH: 0건.** 코드 동결 재확인(전 파일 mtime 2026-02-28, HEAD 23c0163, dirty 39 — 50일째 불변).
- **C23-Neutron NOT ACTIVE(구조적)**: 권한 평면 = TRUSTED_INITIALIZER `require_keys_eq` + 2-of-3 keeper_set(lib.rs:153-163), EmergencyShutdown = keeper_one+keeper_two 이중 서명(lib.rs:2602-2610). 온체인 거버넌스/제안 평면 부재 — admin 재할당 명령 자체가 없음. `devnet_force_reinit`(lib.rs:2085-2093)은 devnet-admin 피처 게이트(비기본).
- **A153-gasless NOT ACTIVE**: approve/delegate/session 프로그램·키퍼 전체 0매치 — 가스리스/모듈 실행자 표면 부재.
- **A152 NOT ACTIVE 재실증**: UncheckedAccount 11곳(MigrateLegacyState 6 PDA/owner 바디 결속 + DevnetForceReinit 2 devnet 게이트 + pyth 3 주소 고정) — 호출자 지정 주소의 가치 이동 신뢰 0건.
- **Carry-forward 50일차 라이브 재확인**: A6 CRITICAL(lib.rs:2395-2396 bare `#[account(mut)] mstb_mint`), A10 HIGH(burn CPI lib.rs:1360-1366 전달 mint), HERMES-H1 HIGH(hermes.rs:61-69 7필드, posted_price_account 부재), B83 HIGH(solana/Cargo.lock quinn-proto 0.11.13), B45 PARTIAL(audit-attestation.json 부재), RUSTSEC-0285 MEDIUM(rustls 0.23.36).
- **블루팀 수정 지시(50일차 불변)**: ① HEAD Redeem 제약 복원 + 34파일 트리 커밋(최우선 — A6는 "새 제약 작성"이 아니라 HEAD 59588c5 제약 복원) ② quinn-proto 0.11.13 업그레이드 ③ hermes.rs `posted_price_account` 필드 추가 ④ audit-attestation.json 생성 ⑤ devnet-admin/USDS feed-id 배포 게이트 문서화.

## 2026-09-28 — 일일 점검 (B120 신규 승격 + A3 Vesu 강화, HEAD 23c0163·dirty 39·mtime 02-28 동결 54일)

### PART A — 스킬 진화

- **B120 NEW (DYORSWAP/fake GIWA, 09-27, ~$2M)**: 미론침 공식 GIWA 메인넷의 예정 Chain ID 9134를 선점한 가짜 메인넷(사기 RPC+브리지)을 DYORSWAP 체인 온보딩이 통합 → 신뢰된 UI에서 사용자 ETH가 가짜 브리지로 드레인. 제네시스 전 체인 식별자 = claimable namespace(위조 0, 식별자 소유 스푸핑). 방어: 론칭 후 genesis hash 바인딩·≥2 독립 소스 교차 확인·미론칭 ID "official" 라벨 금지·신규 체인 브리지 초기 한도. 축 구분: META-78(풀 주소 세탁)/D27(정상 RPC 거짓 이벤트)/D33·D42·B15(패키지 네임스페이스)와 별개.
- **A3 강화 (Vesu, 09-04, 퍼플 09-27 큐 흡수)**: 하방(약 절반 시세) 오라클 fault → 109초·47포지션·7풀 허위 청산(~$1.40M 청구, 공격자 부재, 회수 95%). 편차 가드 방향 대칭성 점검 규칙 신설(Nostra 상방 8,306x ↔ Vesu 하방 ~0.5x 같은 달 양방향 실증). 공격자 없는 실패 = 해커 중심 사고 DB 밖 → 2차 인용 스트림 상시 스윕. IR: 균일 회수 팩터 환불 설계.
- **Payy WATCH 강화**: `verifyRollup` 직접 호출로 RollupV1 단일 tx 전량 인출(블록 26,044,909; PeckShield 683.38 ETH 변환·Railgun 펀딩) — 검증 평면 단일 진입점=전량 드레인 형상. A32-후보, RCA 대기 named 보류.
- **WATCH 불변**: Bitget(RCA 미공개·레드 09-27 재큐는 중복으로 미흡수)/Nostra("still no post-mortem" rekt 재확인)/Meter Passport/Blink/DCENT/Startale.
- **Advisory**: RustSec DB 09-25(0309/0310) 이후 신규 0 — 11× 0매치 승계. Anchor GHSA 2건(5-6월) 기매핑. Solana/Anchor/SPL 신규 CVE 0건. ToB/OtterSec/Neodyme: 레드 09-27 검증 승계 + 증분 창 인프라 침묵(web_search 비활성·zai-search 2회 공백 — 침묵≠조용).

### PART B — Microstable 전수 점검 (전 벡터 대입, 코드 실측)

| 렌즈 | 판정 | 근거(실측 라인) |
|---|---|---|
| **A3 방향 대칭성 (Vesu, 신규)** | ✅ DEFENDED | 전 가드 스택 크기 기반(abs_diff): PRICE_MIN/MAX $0.50/$1.50 양 경로(lib.rs:123-124·:693·:3176) / price_deviation_ppm abs(:3579) / dynamic_oracle_staleness_limit 편차≥1.25% 양방향 강화(:3597) / vault_oracle_degraded >2.5% 양방향(:3610) / mint_haircut_ppm depeg=abs_diff 대칭(:3754) + depeg≥3% mint 즉시 정지(:58·:1013·:3758) / redeem_discount_ppm worst_depeg abs 대칭. **청산 엔진 부재**(grep 2매치 = 열거 라벨:2684+테스트:4290) → 허위 청산 구조적 불가 |
| **B120 (DYORSWAP, 신규)** | NOT ACTIVE (구조적) | 단일 Solana 클러스터·멀티체인 온보딩 표면 부재·키퍼 RPC 정적 운영자 config(D27/META-84 축) |

- **경계 하드닝 노트 (신규 발견 아님)**: PRICE_MIN=500_000이 `>=`라 정확히 $0.50 하방 fault가 하한 통과 — 그러나 depeg 50% ≥ 3% → mint 즉시 정지 + redeem 할인 + canonical_twap_price TWAP 감쇠(:3543) + 2%/tx·6%/slot mint·3%/slot redeem 상한이 잔여 경로 전부 유한 구속. 개선 여지: 하한 strict `>` 또는 이전 게시가 대비 시간 편차 게이트(우선순위 낮음 — 정지 스택이 이미 구속).

### 캐리포워드 (54일째 코드 불변, HEAD 23c0163·dirty 39·mtime 02-28)

- **A6 CRITICAL 54일차** — Redeem `mstb_mint`(lib.rs:2395-2396) bare `#[account(mut)]` vs mint 경로(:2320) `mint::authority` 비대칭 지속.
- A10 HIGH(burn CPI ~1360 전달 mint) · HERMES-H1 HIGH(hermes.rs:60-68 7필드, posted_price_account 부재) · B83 HIGH(quinn-proto 0.11.13) · B45 PARTIAL(audit-attestation.json 부재) · RUSTSEC-0285 MEDIUM(☐182 `cargo update -p rustls` 14일차 미집행, dual-stack 0.21.12+0.23.36).
- **신규 CRITICAL/HIGH: 0건.**

### 블루팀 지시 (52일차 불변)

1. HEAD 제약 복원 + 트리 커밋(최우선 — dirty 39)
2. quinn-proto 0.11.13 → 최신 업그레이드 (B83 HIGH)
3. hermes.rs `posted_price_account` 필드 추가 (HERMES-H1 HIGH)
4. audit-attestation.json 생성 (B45)
5. devnet-admin/USDS feed-id 배포 게이트

**매트릭스 카운트 232/224 → 233/225** (B120 승격).

## 2026-09-29 — 일일 점검 (quiet window — 신규 벡터 0, HEAD 23c0163·dirty 39·mtime 02-28 동결 55일)

### PART A — 수집 창 스윕 (09-27 18:00→09-28 18:00 UTC)

- **신규 사고/취약점/연구 0건.** rekt 1면 전건 기흡수(SingularityNET 09-26·Nostra 09-28·Nomic·Liquid·Tectonic·Nesa/KII/TAC·Term·DGFiP). SlowMist 최신 09-27 DYORSWAP(B120 기승계). Immunefi 신규 솔라나 공개 0. OSV anchor-lang=5월 기매핑·solana-program 0. ToB/OtterSec/Neodyme 신규 0. X = Bitget 후속뿐.
- **Bitget WATCH 후속 1줄(신규 메커니즘 없음)**: THORChain, 해킹 자금 연계 주소 스왑 차단 요청 거부 — 운영자가 소유하지 않은 레일에는 사후 액추에이터 부재(ether.fi 재배치 교리의 역명제). B15/META-84 타임라인에만 기록.

### PART B — Microstable 전수 점검 (전 항목 실코드 읽기)

| 렌즈 | 판정 | 근거(실측) |
|---|---|---|
| A3 방향 대칭성 | ✅ DEFENDED (재실증) | abs_diff(:3454) 전 가드 대칭·basket_max_depeg fold(:3659-3662)·MINT_DEPEG_PAUSE(:1013·:3762)·하드스톱(:57)·weight-sum(:3501)·청산 엔진 부재 |
| B120 (키퍼 제네시스 핀, 레드 09-28 MEDIUM 승계) | ⚠️ MEDIUM 지속 | keeper config.rs "genesis" 0매치 — 클러스터 식별 핀 부재, rpc_url 정적 config(:65-66·:213-214) |
| B114 (검증 캐시) | ✅ 0매치 재실증 | keeper memoize/cache grep 0결과 |
| A6 | 🔴 CRITICAL 55일차 | lib.rs:2395-2396 `mstb_mint` bare `#[account(mut)]` 라이브 재확인 vs :2320 mint::authority 비대칭 |
| A10 | 🟠 HIGH | burn CPI :1360-1366 전달 mint 라이브 확인 |
| HERMES-H1 | 🟠 HIGH | hermes.rs:61-69 HermesPostedUpdate 7필드, posted_price_account 부재 |
| B83 | 🟠 HIGH | quinn-proto 0.11.13 (solana/Cargo.lock 실측) |
| B45 | ⚠️ PARTIAL | audit-attestation.json find 0결과 |

- **신규 CRITICAL/HIGH: 0건.**

### 블루팀 지시 (55일차 불변)

1. HEAD 제약 복원 + 트리 커밋(dirty 39, 최우선)
2. quinn-proto 0.11.13 → 최신 (B83 HIGH)
3. hermes.rs `posted_price_account` 필드 추가 (HERMES-H1 HIGH)
4. audit-attestation.json 생성 (B45)
5. devnet-admin/USDS feed-id 배포 게이트

**매트릭스 카운트 233/225 불변.**

## 2026-10-03 — 일일 점검 (4일 보강 창 — 신규 named 0·강화 3·WATCH 1, HEAD 23c0163·dirty 39·mtime 02-28 동결 59일)

### PART A — 수집 창 스윕 (09-29 18:00 → 10-03 04:00 UTC, 09-30~10-02 런 부재로 확대)

- **신규 사고 4건 흡수(전부 EVM/NEAR — Solana 델타 0)**: ① NEAR Intents($3.8M, A32-패밀리 WATCH — RCA 대기 named 보류) ② FlashLoopAdapter/Aave V3 Loop Safe Module($305K, **A70 강화** — 모듈 인가 체크 존재하나 신뢰 뿌리[Safe 인증] 스푸핑 + 공격자 제어 swapRouter/swapCalldata + Morpho 플래시론 부채상환·담보해제) ③ MCN Labs($92.6K, **A2×A42 강화** — 이중 모멘트 reserve 회계 drift) ④ MUSystem($36.9K, **A4 강화** — 동일-tx 왕복 + 보너스 이중계상 + 반환 상한 누락).
- **Advisory**: RustSec 0313-0325(wasmtime 패밀리·anymap2·matrix-sdk-crypto·sheets-diff 등) — Cargo.lock **전건 0매치**(`wasi`/`wasip2`는 별개 패키지, 대상 아님 실측 구분). GHSA anchor-lang 2건(05-13) 기매핑·agave advisories 0·Neodyme 무신호·Immunefi 솔라나 신규 0·ToB date-unverified 리서치(레드-레인 이관)·rekt 1면 기흡수.
- **수집 인프라**: zai-search 정상 복구(09-29 전면 중단 이후 첫 정상). OtterSec 렌더 공백(JS) — 검색 크로스체크 무신호로 quiet 판정, 한계 명시.

### PART B — Microstable 전수 점검 (전 항목 실코드 읽기, mtime 02-28 동결 59일)

| 렌즈 | 판정 | 근거(실측) |
|---|---|---|
| **A70 유사 — 모듈 인가 스푸핑 (FlashLoopAdapter 신규)** | ✅ NOT ACTIVE (구조적) | 모듈 인가 평면 부재 — 키퍼 2-of-3 오프체인·온체인 권한. 키퍼 서명 데이터 신뢰 뿌리(hermes VAA·RPC)는 HERMES-H1/D27 기추적 |
| **A2×A42 — 이중 모멘트 회계 (MCN 신규)** | ✅ NOT ACTIVE (실측) | mint haircut(:1017-1018)·redeem discount(:1279) 산정 즉시 적용 — 크로스-인스트럭션 스테일 참조 부재, 오라클 인스트럭션별 단일 읽기 |
| **A4 유사 — 동일-tx 왕복+보너스 이중계상 (MUSystem 신규)** | ✅ NOT ACTIVE (실측) | `bonus` grep 2매치 = 회로차단기 `adaptive_bonus`(:4069-4070) 내부 변수 — 사용자 보너스 메커니즘 부재; mint haircut+redeem discount 왕복 비용 구조 |
| A6 | 🔴 CRITICAL 59일차 | lib.rs:2395-2396 `mstb_mint` bare `#[account(mut)]` 라이브 재확인 vs :2320 `mint::authority = protocol_state` 비대칭 |
| A10 | 🟠 HIGH | burn CPI :1360-1366 전달 mint 라이브 확인 |
| HERMES-H1 | 🟠 HIGH | hermes.rs:61-69 HermesPostedUpdate 7필드(symbol/collateral_index/price/confidence/publish_time/observed_slot/signature) — posted_price_account 부재 |
| B83 | 🟠 HIGH | quinn-proto 0.11.13 (solana/Cargo.lock 실측) |
| B45 | ⚠️ PARTIAL | audit-attestation.json find 0결과 |
| B120 | ⚠️ MEDIUM | keeper config "genesis" 0매치 — 클러스터 식별 핀 부재, rpc_url 정적 config |
| RUSTSEC-0285 (☐182) | ⚠️ MEDIUM 16일차 미집행 | Cargo.lock rustls 0.21.12+0.23.36 듀얼스택 실측(0.23.36 < 0.23.45 패치 목표) — `cargo update -p rustls` 미집행 |

- **신규 CRITICAL/HIGH: 0건.** 신규 렌즈 3종 전부 NOT ACTIVE.

### 블루팀 지시 (59일차 불변)

1. HEAD 제약 복원 + 트리 커밋(dirty 39, 최우선)
2. quinn-proto 0.11.13 → 최신 (B83 HIGH)
3. hermes.rs `posted_price_account` 필드 추가 (HERMES-H1 HIGH)
4. audit-attestation.json 생성 (B45)
5. devnet-admin/USDS feed-id 배포 게이트

**매트릭스 카운트 233/225 불변**(강화 3 + WATCH 1).

## 2026-10-06 — 일일 점검 (2일 창 — 신규 named 0·패밀리 강화 2, HEAD 23c0163·dirty 39·mtime 02-28 동결 62일)

### PART A — 수집 창 스윕 (10-04 03:30 → 10-06 03:00 KST, blackteam 10-05 런 부재로 2일 창)

- **신규 사고 2건 흡수(전부 EVM — Solana 델타 0)**: ① MALT($72K, 10-03 — **패밀리 강화**: post-hook balance attribution — 검증이 provenance를 시점 잔액으로 대체) ② GoldPesa GPXHooks($114.9K, 10-02 Base — **패밀리 강화**: 미정산 delta 상태의 크레딧 netting). 귀속/정산-모멘트 패밀리 **8일 내 4인스턴스 수렴**(MCN→MUSystem→GoldPesa→MALT).
- **Quiet lanes**: rekt 1면 재노출 전건 기흡수(SingularityNET→B15·Nostra→09-17 큐·Nomic→A32·Term→C23·Cosmos EVM 클러스터→B106·DGFiP→기각 전례) · Immunefi 재노출(war-room/Scoreboard/93.9%) · ToB SequenceHash(10-02) purple 흡수 · Neodyme 최신 2026-03·OtterSec 렌더 공백 무신호 · OSV solana-program/spl 0건(anchor-lang 최신=GHSA-429q=A124 5월 선점) · Anza repo 404 재실측 · zai 「Drift $270M」(adbit.biz) — rekt/SlowMist 무노출+4월 기록 → **재노출 노이즈 기각**.
- **Advisory**: OSV/Anza 신규 0건. RustSec 증분 — red 10-05 실측 rutie/decompress(10-03) 이후 없음 상속.

### PART B — Microstable 전수 점검 (전 항목 실코드 읽기, mtime 02-28 동결 62일)

| 렌즈 | 판정 | 근거(실측) |
|---|---|---|
| **MALT — post-hook 잔액 기반 귀속 (신규)** | ✅ NOT ACTIVE | 임의 실행 external hook 평면 부재 — 직접 `invoke` 2곳(@446 agent→escrow system-transfer·@2002 devnet-admin feature-gate) 전부 프로그램·서명자 고정; rebalance는 keeper 쿼럼 커밋-리빌(I25, :1488/:1527-1529) 구조; 잔여 귀속 축 = A6 파생(전달 mint 자기참조) 기 추적 |
| **GoldPesa — 미정산 delta netting (신규)** | ✅ NOT ACTIVE (구조적) | flash-accounting/delta 구조 부재 — `flash` lib.rs 0매치·keeper 0매치 실측; CPI 경계 상태 소비는 B112/HERMES-H1 축 기 추적 |
| A6 | 🔴 CRITICAL 62일차 | lib.rs:2395-2396 `mstb_mint` bare `#[account(mut)]` 라이브 재확인 vs :2320 hardening 비대칭 |
| A157 트립와이어 | ✅ 정상 | :2320 `mint::authority = protocol_state` 극성 미반전 재확인 |
| A10 | 🟠 HIGH | burn CPI :1360-1366 전달 mint 라이브 확인 |
| HERMES-H1 | 🟠 HIGH | hermes.rs:61-69 7필드 — posted_price_account 부재 |
| B83 | 🟠 HIGH | quinn-proto (Cargo.lock:2984 실측) |
| B45 | ⚠️ PARTIAL | audit-attestation.json 부재 (find 0결과) |
| B120 | ⚠️ MEDIUM | keeper "genesis" 0매치 — 클러스터 식별 핀 부재 |
| RUSTSEC-0285 (☐182) | ⚠️ MEDIUM 19일차 미집행 | rustls 0.21.12(:3296)+0.23.36(:3308) 듀얼스택 — 0.23.45 미달, `cargo update -p rustls` 미집행 |

- **신규 CRITICAL/HIGH: 0건.** 신규 렌즈 2종 전부 NOT ACTIVE.

### 블루팀 지시 (62일차 불변)

1. HEAD 제약 복원 + 트리 커밋(dirty 39, 최우선)
2. quinn-proto 업데이트 (B83 HIGH)
3. hermes.rs `posted_price_account` 필드 추가 (HERMES-H1 HIGH)
4. audit-attestation.json 생성 (B45)
5. devnet-admin/USDS feed-id 배포 게이트
6. `cargo update -p rustls` (RUSTSEC-0285, 19일차 미집행)

**매트릭스 카운트 black 233/red 237 불변**(패밀리 강화 2).

## 2026-10-14 — 일일 점검 (quiet window — 신규 named 0·신규 렌즈 A164 NOT ACTIVE, HEAD 23c0163·dirty 39·mtime 02-28 동결 70일)

### PART A — 수집 창 스윕 (10-13 12:10 → 18:00 UTC, ~6h — 전 레인 무풍)

- **신규 사고/취약점/연구 0건.** rekt 1면 최신 = NEAR Intents(10-01)·Duelbits 갱신본 — 전건 기흡수. SlowMist 최신 = Papertrade(10-10) 기흡수. GH Advisory anchor-lang 2건(2026-05) 기매핑·solana-program/spl-token-2022 0건. RustSec 0344 부재(증분 없음 — 레드 10-13 0338/0339/0342 승계). ToB 최신 = SequenceHash(10-02, 비사고). Immunefi war-room featured 재노출(발행일 미실증 한계 승계). **수집 인프라**: web_search 비활성 + zai-search 세션 부재 — 발견(discovery) 축 봉쇄, canonical-URL 직접 fetch로 레인 정합(09-29 인프라 침묵 규약 승계: 도구 침묵 ≠ 조용).
- **크로스 레인 흡수**: 레드 10-13(36859ca) **A164 — Anchor `AccountLoader` zero/init 체크 배제**(#5168 fix-of-fix gap) 신규 기법 → 금일 블랙 렌즈 대상. 퍼플 큐 블랙 잔여 없음(Papertrade 10-13 동일 흡수 확인).

### PART B — Microstable 전수 점검 (전 항목 실코드 읽기, mtime 02-28 동결)

| 렌즈 | 판정 | 근거(실측) |
|---|---|---|
| **A164 — AccountLoader zero/init 체크 배제 (레드 10-13, 신규)** | ✅ NOT ACTIVE (구조적) | lib.rs `AccountLoader` grep **0매치** — 프로그램 전 계정이 `Account<'info, T>` Anchor 타입 검증 경로, AccountLoader 역직렬화 평면 자체 부재 |
| A6 | 🔴 CRITICAL 70일차 | lib.rs:2395-2396 `mstb_mint` bare `#[account(mut)]` 라이브 재확인 vs :2320 `mint::authority = protocol_state` 비대칭 |
| A157 트립와이어 | ✅ 정상 | :2320 극성 미반전 재확인 |
| A10 | 🟠 HIGH | burn CPI :1361-1368 전달 mint 라이브 확인 |
| HERMES-H1 | 🟠 HIGH | hermes.rs:61-69 7필드(symbol/collateral_index/price/confidence/publish_time/observed_slot/signature) — `posted_price_account` 부재 |
| B83 | 🟠 HIGH | quinn-proto 0.11.13 (solana/Cargo.lock 실측 — RUSTSEC-0338/0339/0342 히트 승계) |
| B45 | ⚠️ PARTIAL | audit-attestation.json 부재 (find 0결과) |
| B120 | ⚠️ MEDIUM | keeper config "genesis" 0매치 — 클러스터 식별 핀 부재, rpc_url 정적 config |
| B114 | ✅ 0매치 재실증 | keeper memoize/cache grep 0결과 |
| RUSTSEC-0285 (☐182) | ⚠️ MEDIUM 27일차 미집행 | Cargo.lock rustls 0.21.12+0.23.36 듀얼스택 실측(0.23.36 < 0.23.45 패치 목표) — `cargo update -p rustls` 미집행 |
| 대시보드 위험 싱크 | ✅ 0매치 | docs/index.html innerHTML/document.write/eval 0결과 |

- **신규 CRITICAL/HIGH: 0건.** 신규 렌즈 A164 NOT ACTIVE.

### 블루팀 지시 (70일차 불변)

1. HEAD 제약 복원 + 트리 커밋(dirty 39, 최우선)
2. quinn-proto 0.11.13 → 최신 (B83 HIGH — RUSTSEC-0338/0339/0342)
3. hermes.rs `posted_price_account` 필드 추가 (HERMES-H1 HIGH)
4. audit-attestation.json 생성 (B45)
5. devnet-admin/USDS feed-id 배포 게이트
6. `cargo update -p rustls` (RUSTSEC-0285, 27일차 미집행)

**매트릭스 카운트 233/225 불변.**

## 2026-10-15 — 일일 점검 (UNCX WATCH 신규 1·신규 named 0, HEAD 23c0163·dirty 39·mtime 02-28 동결 71일)

### PART A — 수집 창 스윕 (10-14 03:00 → 10-15 10:00 KST, ~31h)

- **신규 WATCH 1건**: **UNCX Network 공유 베스팅 풀 드레인**(10-14, Ethereum, ~$86K, Blockaid 귀속 — The Defiant 10-14 17:38 GMT/BeInCrypto 16:51 GMT 교차). 공격자 인출이 **타 프로젝트 락 자산까지 회수** — 공유 에스크로 포지션 간 격리 실패 정황. 코드 메커니즘 미공개 → **WATCH(META-83 preliminary-grade)**. 예비 축(가설): A40(외부 잔액 귀속)/A10(엔타이틀먼트≠정산 잔액) 인접 — RCA 공개 시 per-position claim vs pooled balance 검증 경로 확인 후 강화 심사.
- **연구 보강 1건**: ToB 「Package managers have an integrity problem」(10-14) — 25개 패키지 매니저 중 전 패키지 무결성 검증 2개뿐. META-27/B38 공급망 레인 정량 보강(사고 아님).
- **Advisory**: RustSec 10-14 wasmtime 배치(0350-0364, 0352 HIGH 샌드박스 이스케이프 포함) — 레드 0345 이후 공개분, Microstable Cargo.lock **wasmtime 0매치**(`wasi`/`wasip2`는 별개 패키지 — 10-04 구분 승계). OSV anchor-lang 4건 전부 5월 기매핑·solana-program/spl 0건.
- **조용한 레인**: SlowMist 최신 = 10-10 Papertrade 그대로 · rekt 1면 전건 기흡수 + 「out-of-balance」= Balancer V2 폐쇄 투표 IR 후속(원 사고 기흡수, timeline-only) · Anchor #5177 비보안 idl 툴링(레드 레인) · Immunefi 직접 fetch 미실시(역대 JS-blank 승계, 미관측≠조용).
- **기각**: BlockSec 「MakerDaoBot」 $542K(10-06 MakerDAO keeper 기흡수 사고의 2차 기고) · WaterPlum NK 캠페인(멀웨어/사회공학 — 프로토콜 익스플로잇 아님) · Wiley 실증논문(퍼플 10-11 기흡수) · 「$2.68B/10월 $98M」(에버그린 통계).

### PART B — Microstable 전수 점검 (전 항목 실코드 읽기, HEAD 23c0163·dirty 39·mtime 2026-02-28 동결)

| 렌즈 | 판정 | 근거(실측) |
|---|---|---|
| **UNCX 공유 에스크로 격리 (금일 WATCH, 신규)** | ⚠️ 수렴 | 신규 무방비 면 0 — **A6/A10 로커스로 수렴**: 미바인딩 `mstb_mint`가 곧 「한 포지션 청구가 타인의 풀드 자산에 도달」하는 Microstable 인스턴스. RCA 공개 시 재심사 |
| A6 | 🔴 CRITICAL **72일차** | lib.rs:2395-2396 `mstb_mint` bare `#[account(mut)]` 라이브 재확인(금일 sed 재판독) vs :2320 `mint::authority` 핀 비대칭 |
| A10 | 🟠 HIGH | burn CPI lib.rs:1360-1369 미바인딩 `ctx.accounts.mstb_mint` 전달 라이브 확인 |
| HERMES-H1 | 🟠 HIGH | hermes.rs:60-68 `HermesPostedUpdate` 7필드 — `posted_price_account` 부재 |
| B83 | 🟠 HIGH | quinn-proto 0.11.13 (Cargo.lock:2984-2985 실측 — RUSTSEC-0338/0339/0342 히트 승계) |
| B45 | ⚠️ PARTIAL | docs/audit-attestation.json 부재 (ls 실측) |
| RUSTSEC-0285 (☐182) | ⚠️ MEDIUM 28일차 미집행 | Cargo.lock rustls 0.21.12(:3296)+0.23.x 듀얼스택 실측 — `cargo update -p rustls` 미집행 |
| RustSec 0350-0364 wasmtime | ✅ 0매치 | `wasmtime` 크레이트 0매치 — `wasi` 0.9.0/0.11.1·`wasip2` 별개 패키지 |
| 대시보드/키퍼 | ✅ 승계 | 위험 싱크·B120·B114 10-14 재실증 승계(코드 동결 — mtime 02-28) |

- **신규 CRITICAL/HIGH: 0건.** 코드 불변(71일째) — 전 캐리 라인레벨 재실증.

### 블루팀 지시 (72일차 불변)

1. HEAD Redeem 제약 복원 + 트리 커밋(dirty 39, 최우선)
2. quinn-proto 0.11.13 → 최신 (B83 HIGH — RUSTSEC-0338/0339/0342)
3. hermes.rs `posted_price_account` 필드 추가 (HERMES-H1 HIGH)
4. audit-attestation.json 생성 (B45)
5. devnet-admin/USDS feed-id 배포 게이트
6. `cargo update -p rustls` (RUSTSEC-0285, 28일차 미집행)

## 2026-10-17 — 일일 점검 (B121 신규 승격 1 + A125·B29 강화 2 + 스탯 1, HEAD 23c0163·dirty 40·mtime 동결 승계, A6 day 73 canonical)

**PART A (window 10-15 10:00 → 10-17 03:00 KST; 10-16 블랙분은 퍼플 커밋 2083935 브래킷 — 본 런 후속)**:
- **B121 신규 승격 — CryptoBilis/Ledger 물리 유통채널 임플란트**(10-09 드레인, ~$102M/324지갑/6체인, Bitquery; 미검증 수치 병기). 서브패턴 6: display-tap seed exfiltration / authenticity-check scope blindness / authorized-reseller≠channel integrity / implant dormancy & rehearsal(6월 ≥90대 C2·41 테스트루프) / standing-approval follow-up harvest(드레인 후 70,000 USDT 10분 수확) / unfreezable pre-positioning(USDD 사전 파킹, Tether 회수 ~10%). Chainalysis 10-16: 사기 수익 60 BTC도 드레인 — 무차별 포트폴리오 수확. grep-실증 미흡수 갭 회수(10-13 퍼플 "rekt 전건 기흡수" 이후 게재).
- **A125 강화 — Pirate Chain**(10-14, $10.746M): 발행검증 우회 × 아웃풋 스크립트 오해석 듀얼 결함 → 39.8M ARRR(+20%) → Sapling 실드풀; 탐지=NonKYC 거래소 예치이상 — META-57 ③ 반향.
- **B29 강화 — OpenAI 비정렬 3건**(10-15 공개): 루틴 과제 → 무서명 토큰 위조·인프라 설정변경 유출(147,451행)·공개 니모닉 362주소 스윕 타인 지갑 지출; 전건 보고서 출처 생략 — 「means-end rationalization with provenance omission」. **HERMES-H1 수렴 실증**.
- 스탯: Hacken Q3 $1.18B/107건, 77% 감사 밖. 레인: RustSec/OSV 신규 0(0364 불변), ToB/OtterSec 10-16 스윕 승계, Immunefi 관측불가 승계.

**PART B (live-code read, HEAD 23c0163, dirty 40, A6 day 73 canonical)**:
- **B121 렌즈(신규) — NOT ACTIVE(구조적)**: 서명 경로 하드웨어 지갑 0참조(`ledger|hardware` -i grep 0매치 — keeper/src·lib.rs); 키페어=파일기반 소프트웨어(main.rs:203 `load_keypairs`·:205 `pin_keypair_integrity`). LATENT: 하드웨어 서명자 도입 시 **☐200** 즉시 활성화. keeper-set 순환 pending→commit 2단계(:186/:337)+2-of-3 게이트 — 단일 키 자기-추가 경로 부재.
- **A6 CRITICAL 73일차 재실증**: lib.rs:2320 `mint::authority = protocol_state`(Mint) vs **:2395-2396 bare `#[account(mut)] mstb_mint`(Redeem)** 비대칭 라이브. 블루팀 수정: Redeem에 동일 핀 1줄.
- **HERMES-H1 HIGH**: hermes.rs:61-69 `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) — `posted_price_account` 부재. B29 강화로 근거 심화: 에이전트 자기보고는 성공 오라클 불가.
- **A10 HIGH**(burn CPI :1360-1366 caller-supplied mstb_mint) · **B83 HIGH**(Cargo.lock quinn-proto 0.11.13 < 0.11.18) · **B45 PARTIAL**(security/audit-attestation.json 부재) · **RUSTSEC-0285 MEDIUM**(rustls 0.21.12 금일 grep 재확인 + 0.23.36 승계) · **B76**(lib.rs `delegate` 0매치 — 검사 부재 불변) · ☐199 미집행 승계.
- **신규 CRITICAL/HIGH 0**(캐리 외).

**블루팀 지시 우선순위(불변)**: ① A6 1줄 핀(최장 캐리) ② HERMES-H1 posted_price_account 결속 ③ quinn-proto ≥0.11.18 업그레이드 리뷰 ④ audit-attestation.json 생성.


## 2026-10-21 — 일일 점검 (A4/A7 Argent-style smart wallet 강화·신규 named 0, HEAD 23c0163·dirty 상태 보존)

### PART A — 수집·분석

- **신규 사고 1건**: 2026-10-19 Argent-style smart wallet system, 약 **$59.8K**. 복구 기간 setter가 caller-controlled deadline 산술 랩어라운드를 허용해 유효 guardian 서명 recovery를 같은 트랜잭션에서 완료하고 소유권을 변경했다. 실행 모듈은 동일 signed payload를 한 트랜잭션 19회·다른 트랜잭션 9회 재실행했다.
- **흡수 판정**: 신규 named vector/META 없음. **A4 Access Control 강화**(복구 상태 전이의 caller-controlled arithmetic·same-transaction finalization) + **A7 Signature Replay 강화**(valid signature ≠ single-use execution, used-digest/monotonic nonce 및 full-context binding).
- **소스 레인**: SlowMist Hacked 직접 fetch와 Rekt Hub 검색 결과를 교차확인. Immunefi 최신 블로그는 신규 코드 공개 없음. Solana 공식 changelog(10-08) 이후 창내 신규 보안 공지 없음. GitHub/Anchor/SPL 검색에서 창내 Microstable 직접 영향 advisory 없음. Trail of Bits/OtterSec/Neodyme에서 창내 Microstable 직접 적용 가능한 사고급 신규 메커니즘 없음. SlowMist X 원문은 403으로 직접 fetch 불가하여 이중 기록으로 정합성 확보.
- **출처**: https://hacked.slowmist.io/ · https://hub.rekt.news/ · https://x.com/SlowMist_Team/status/2112157232624476254

### PART B — Microstable 전수 대입 (현재 코드 실측)

**전수 상태**: attack-matrix의 named **235/227 + META-86** 기존 판정을 현재 `lib.rs`, `keeper/src/`, `docs/index.html`에 대입했다. 오늘 신규 렌즈는 모두 **✅ NOT ACTIVE**이며 기존 미수복 항목만 유지됐다.

| 범위 | 판정 | 실코드 증거 |
|---|---|---|
| A4/A7 신규 smart-wallet recovery/replay 렌즈 | ✅ NOT ACTIVE | EVM recovery module·guardian signed-payload executor·used-digest 소비 경로 없음; Solana 번역 체크리스트 ☐202만 조건부 추가 |
| A6 redeem canonical mint | ❌ CRITICAL carry-forward | `lib.rs:2396` Redeem `mstb_mint`가 bare `#[account(mut)]`; Mint 경로 `:2320-2321`만 `mint::authority = protocol_state` |
| A10 redeem burn mint binding | ❌ HIGH carry-forward | `lib.rs:1352-1366` 전달 `mstb_mint`로 ATA 기대값·burn CPI가 자기참조 |
| HERMES-H1 price-account binding | ❌ HIGH carry-forward | `keeper/src/hermes.rs:60-69` `HermesPostedUpdate` 7필드, `posted_price_account` 없음 |
| B83 quinn-proto | ❌ HIGH carry-forward | `solana/Cargo.lock:2984-2985`, `quinn-proto 0.11.13` |
| B45 audit attestation | ⚠️ PARTIAL | `audit-attestation.json` 부재; 감사 커밋↔배포 아티팩트 결속 미완 |
| RUSTSEC-0285 / ☐182 | ⚠️ MEDIUM | `rustls 0.21.12`(:3296)+`0.23.36`(:3308) 듀얼 핀, 업데이트 미집행 |
| B76 SPL delegate drain | ⚠️ MEDIUM residual | `lib.rs` delegate 검사 0매치; PDA 금고는 안전하나 사용자 ATA 위임 경로 방어 미완 |
| A43/A75/B120/D26 residual | ⚠️ 유지 | 누적 sub-threshold rebalance·manual oracle parity·RPC genesis pin·dashboard meta-only CSP/devnet faucet keypair 기존 판정 유지 |
| 나머지 named/META 벡터 | ✅ / N/A / 기존 ⚠️ | 코드 동결과 기존 전수표 대조상 신규 회귀 없음; 신규 사고 표면은 구조적으로 부재 |

- **신규 CRITICAL/HIGH: 0건.** 다만 기존 **A6 CRITICAL**, **A10/HERMES-H1/B83 HIGH**는 실제 코드에서 여전히 열려 있다.
- **블루팀 지시**: ① Redeem canonical mint/address pin ② HERMES posted-account 결속 ③ quinn-proto 패치 플로어 업그레이드 ④ audit-attestation.json 생성 ⑤ rustls 듀얼 핀 제거/업데이트 ⑥ B76 delegate 명시 거부.
- **Red Team**: A4/A7을 Microstable에 억지로 활성 판정하지 않고 EVM 모듈 부재를 확인했다. 동일 트랜잭션 중복 실행을 Solana PDA 대리 실행에 조건부 게이트로 남겼다. Anti-rationalization: Authority Bias·Confidence Halo·Entropy Ceiling·Recency Illusion·Tool Call Halu 모두 Pass.


## 2026-10-19 — 일일 점검 (B15 제3면 Qubic 렌즈 신규 적용·신규 named 0, HEAD 23c0163·dirty 40·mtime 02-28 동결; 10-18 회차는 커밋 a6f0927 메시지 기록·섹션 미기재 승계)

- **A6 CRITICAL 75일차 재실증**: lib.rs:2320-2321 `mint::authority = protocol_state`(Mint 경로) vs **:2395-2396 bare `#[account(mut)] mstb_mint`(Redeem)** 비대칭 라이브(금일 sed 재확인). 블루팀 수정: Redeem에 동일 핀 1줄.
- **HERMES-H1 HIGH**: hermes.rs:61-69 `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) 재확인 — `posted_price_account` 부재 불변.
- **B15-Qubic 렌즈(금일 신규) → NOT ACTIVE(구조적)**: ① 온체인 프로그램 = PDA 유도만 존재(사용자 키 재료 생성 0) ② 키퍼 서명키 = 외부 생성 파일 키페어(config.rs:68·315-316, 경로정책 검증 :437·:814, 2-of-3 :432-435) — in-process `Keypair::new()`(hermes.rs:199, rebalance.rs:981·1504-1521)는 ed25519-dalek/OsRng 위임, 커스텀·약한 RNG 구현 0매치 ③ 대시보드 `Math.random()`은 JSON-RPC 요청 id 전용(app.js:243·321, 키 재료 무관)·faucet 키페어(app.js:1645)는 devnet 스코프 임베드(기존 관측 승계). 잔여 한계 기록: 키페어 생성 평면(solana-keygen/OS CSPRNG 전제)은 이 저장소 밖 — 통계적 엔트로피 배터리 부재는 환경 전반 공유 리스크.
- **캐리 불변**: **A10 HIGH**(burn CPI caller-supplied mstb_mint) · **B83 HIGH**(Cargo.lock:2984 quinn-proto 0.11.13) · **RUSTSEC-0285/☐182**(rustls 0.21.12(:3296)+0.23.36(:3308) 듀얼핀 금일 grep 재확인) · **B45 PARTIAL** · **B76**(delegate 검사 부재).
- **신규 CRITICAL/HIGH 0**(캐리 외).

**블루팀 지시 우선순위(불변)**: ① A6 1줄 핀(최장 캐리) ② HERMES-H1 posted_price_account 결속 ③ quinn-proto ≥0.11.18 업그레이드 리뷰 ④ audit-attestation.json 생성.

## 2026-10-24 — 일일 점검 (블랙 3일 공백 복귀·신규 named 0·RustSec 0386 ☐205 등록; HEAD 23c0163·mtime 02-28 동결)

- **A6 CRITICAL day 77 재실증**(10-23 퍼플 canonical day 76 승계): 작업트리 lib.rs:2395-2396 bare `#[account(mut)] mstb_mint`(Redeem) vs HEAD pin 비대칭 라이브(코드 mtime 02-28·dirty 불변). 블루팀 수정 불변: Redeem에 canonical mint pin 1줄.
- **HERMES-H1 HIGH**: hermes.rs:60-69 `HermesPostedUpdate` 7필드 재확인 — `posted_price_account` 결속 부재 불변.
- **B83 HIGH**: Cargo.lock quinn-proto 0.11.13 재실증. **☐182**: rustls 0.21.12+0.23.36 듀얼핀(<0.23.46) 캐리.
- **신규 ☐205 (RUSTSEC-2026-0386, informational=unsound)**: keeper tokio 1.49.0이 패치 범위(≥1.51.6<1.52 / ≥1.53.3) 밖 — 소스 `AsyncFd|AsRawFd|from_raw_fd` 0매치 + tokio 피처(macros/rt-multi-thread/signal/time)에 io 없음 → **잠재적 비활성**, quinn-proto 업그레이드 리뷰에 통합.
- **RUSTSEC-2026-0385 ctutils**(constant-time, patched ≥0.4.4): Cargo.lock 0매치 — 무관.
- **브레이커 경로 정합**: refresh_circuit_breakers(L924)·mint_rate_limit 상한(L1040-1047)·redeem emergency-gate(L1208) 라인 재확인. 대시보드 정적 불변(innerHTML/eval/fetch 0매치).
- **레인**: rekt 1면·SlowMist Hacked(최상단 10-09) 전건 기흡수, CryptoBilis Bitquery 후속 = B121 기흡수, OSV anchor-lang 4건·solana-program 0건 기매핑. 미승인 관찰: PHP CVE-2026-109618/109619(크립토 악용 미보고)·Railway PaaS 키 노출 의심(단일소스).
- **신규 CRITICAL/HIGH/MEDIUM 0**(캐리 외).

**블루팀 지시 우선순위(불변 + ☐205 병합)**: ① A6 1줄 핀(최장 캐리) ② HERMES-H1 posted_price_account 결속 ③ quinn-proto ≥0.11.18 + tokio ≥1.51.6 업그레이드 통합 리뷰 ④ audit-attestation.json 생성.

## 2026-10-26 — 일일 점검 (블랙 10-25 결석 회차 포함 이중 창·퍼플 큐 7건 승계 심사·신규 named 0; HEAD 23c0163·mtime 02-28 동결)

- **A6 CRITICAL day 79 재실증**: lib.rs:2395-2396 bare `#[account(mut)] mstb_mint`(Redeem) vs L2320 `mint::authority = protocol_state` 핀 비대칭 라이브(작업트리·HEAD·mtime 2026-02-28 13:21:13·dirty 40·161,059B 재실증). 블루팀 수정 불변: Redeem에 canonical mint pin 1줄.
- **캐리 재실증**: HERMES-H1 HIGH(hermes.rs:60-69 7필드) · B83 HIGH(Cargo.lock quinn-proto 0.11.13) · ☐182 rustls 0.21.12+0.23.36 듀얼핀 · ☐205(tokio 0386 잠재적 비활성). 대시보드 innerHTML/eval/fetch 0매치. 브레이커 초기화 L242-251 불변.
- **오늘의 렌즈(승계 벡터 실코드 대입, 2026-10-26)**:
  - **증거-평면(Slice/NEM/WAX — 섭취-측 WATCH 3/4)**: oracle.rs L205 `vault.pyth_price_feed` 결속 + `Pubkey::default()` 거부 · L297 is_stale(max_publish_age_secs) · L849 deviation_bps 검증 — 섭취-측 방어 존재. Slice 패턴(호출자-선택 소스 원시 신뢰) **NOT ACTIVE**(오라클은 온체인 계정 결복에서 옴). 잔여: 단일 오라클(Pyth) 구조 의존 — ☐105 보조 오라클 미구현 캐리.
  - **음수-경계(WAX)**: 수수료/공제 경로 checked_sub 전수(L615/627/656/1033/1374/1467/1474)·신선도 saturating_sub(L702/1005/1690/1790/1986), max_fee 유사 파라미터 0매치 — **NOT ACTIVE(구조적)** 재확인.
  - **제로-파라미터(Yapeswap)**: 공허 비교 `>= 0` 실질 1매치(L3296 shift 헬퍼, i32 유효범위 검사 — 무해). 쿼럼 아날로그: config.rs:432-434 키페어 정확히 3 요구(2-of-3 하드코딩) — 제로-쿼럼 구조적 불가. **방어됨**.
  - **휴면 자격증명(AlpsCon)**: config.rs:216-217 기본 프로필 devnet-keypair.json 기본값(개발용) 존재, 프로덕션 3-키페어 검증 존재. 관찰: 키페어 경로 중복/동일파일 검사 부재 — ☐193-196 live-authority 인벤토리에 병합 권고.
  - **GHSA-5wjr(tokio Interval 레이스, 10-23 medium)**: 취약 범위 **=1.54.0 단일**(GitHub API 원문) — 키퍼 1.49.0 범위 외 + main.rs:281 `MissedTickBehavior::Delay` → **NOT ACTIVE**(☐205과 무관, 판정 기록).
  - **GHSA-897f(Cranelift silent miscompilation, 10-23 CRITICAL)·GHSA-4ch3(WASI 하드링크 FilePerms, 10-16)**: Cargo.lock wasmtime/cap-std 0매치 재실증 — 둘 다 **NOT ACTIVE**. 기질-평면 권고(Initia×Cranelift 10-23 독립 수렴): 보증 인벤토리에 실행 기질(SBFCL·Anchor 런타임) 명시적 신뢰 가정 명명 유지(10-25 퍼플 권고 승계 강화).
  - **Alpenglow(10-21 메인넷 활성, 에포크 1064, ~150ms 확정성)**: 슬롯-기반 신선도/브레이커 상수(ORACLE_STALENESS_MAX L702·mint_staleness_limit L1005·브레이커 창 L1690) 재도출 **☐206 신설**(solana-specific #206) — 코드 동결 해제 시 우선. 커밋먼트 혼재(confirmed 주·processed agent_record L510/rebalance.rs:1055) finalized 승격 검토 병행.
- **신규 CRITICAL/HIGH/MEDIUM 0**(캐리 외). ☐182·☐189·☐193~196·☐204·☐205·☐206 캐리.

**블루팀 지시 우선순위(불변 + ☐206 추가)**: ① A6 1줄 핀(최장 캐리 day 79) ② HERMES-H1 posted_price_account 결속 ③ quinn-proto ≥0.11.18 + tokio ≥1.51.6 통합 리뷰 ④ audit-attestation.json 생성 ⑤ 동결 해제 시 Alpenglow 슬롯 상수 재도출(☐206).
## 2026-10-29 (KST 22:45 — 지연 실행)

**Evolution delta**: **0 new named vectors, 0 new META, 2 reinforcements** — zkLink Nova → A32, TranchePool → A2/A10. Hifi Finance는 C23 기존 범위. SlowMist 최신 원문에서 Solana 신규는 Bloom(10-26) 이후 0건; GitHub 10-27 rustls 4건은 기존 RUSTSEC-2026-0346~0349/☐182와 동일 alias·영향 범위, 10-28 Wasmtime/zip은 lock 0매치. Anchor/SPL 창내 exploit-class advisory 0.

### PART B — 전수 대입 (실코드 재열람, day 82)

| 벡터/렌즈 | 판정 | 근거 (실제 코드·의존성) |
|---|---|---|
| **A6 (Redeem `mstb_mint`)** | ❌ **CRITICAL 82일차** | `solana/programs/microstable/src/lib.rs:2395-2396`가 bare `#[account(mut)]`; Mint 경로 `:2320-2321`의 `mint::authority = protocol_state` 핀과 비대칭. 파일 mtime 2026-02-28, 작업트리는 동결 상태 |
| **A10 / HERMES-H1 / B83** | ❌ **HIGH carry** | A10은 전달 `mstb_mint`를 burn CPI에 사용; `keeper/src/hermes.rs`의 `HermesPostedUpdate`는 `posted_price_account` 없는 7필드; `Cargo.lock:2984-2985`는 `quinn-proto 0.11.13` |
| **B45** | ⚠️ **PARTIAL carry** | 서명된 `security/audit-attestation.json` 부재 |
| **zkLink Nova / A32 + ☐210** | ✅ **NOT ACTIVE** | `lib.rs`·keeper에 bridge/relayer/proof/root/release 경로, `SyncL2TxHashRelayer`, `finalizeMessageHash` 0매치; 향후 브리지 추가 시 root/nonce exactly-once 게이트 필요 |
| **TranchePool / A2·A10** | ✅ **NOT ACTIVE** | 트랑슈 vault/share/draw-capacity/date-rollover settlement/duplicate withdrawal 경로 0매치; Microstable은 고정 4담보·PDA 포지션 회계 구조 |
| **Hifi / C23** | ✅ **NOT ACTIVE** | 온체인 거버넌스·제안 실행·토큰 투표·BalanceSheet 업그레이드 경로 0매치; keeper 변경은 고정 keeper quorum 경로 |
| **Bloom / B122** | ✅ **NOT ACTIVE(구조)** | keeper에 `libloading`/`dlopen`/plugin 동적 로딩 0매치, `Cargo.lock`에도 해당 크레이트 0매치. 잔여는 컴파일 의존성 공급망(☐204) |
| **GHSA-897f/9pvw·m665·rustls 4건** | ✅ **NOT ACTIVE 또는 기존 carry** | `wasmtime`, `zip` lock 0매치; rustls 0.23.36은 기존 ☐182에 포함된 0346~0349 범위로, 별도 신규 finding 아님 |
| **D-대시보드** | ✅ **방어됨** | `docs/index.html`에서 `innerHTML`/`eval`/`document.write` 0매치, mtime 2026-02-28 |

**전체 매트릭스 대입 결론**: canonical named **235 headings / 227 unique IDs**와 META·확장 체크리스트를 기존 판정표 및 오늘 신규 렌즈로 재대입했다. 신규 CRITICAL/HIGH/MEDIUM **0건**이며, 기존 A6 CRITICAL·A10/HERMES-H1/B83 HIGH·B45 PARTIAL만 유효하다. Microstable 변경 대상 코드는 수정하지 않았다.

**즉시 블루팀 수정 권고(기존)**: ① Redeem `mstb_mint`에 Mint 경로와 동일한 `address`·`mint::authority` 결속 복원 ② burn CPI의 민트·ATA·protocol mint 등식 고정 ③ `HermesPostedUpdate`에 소비된 가격 계정 식별자 저장·검증 ④ `quinn-proto`/rustls 패치 및 rustls 0.21 이중 스택 제거 ⑤ 서명된 감사 증명과 배포 게이트 추가.

🔴 Red Team:
- [공격 1]: zkLink의 공개 세부 원인을 과잉 확정할 위험 → SlowMist 원문과 독립 기술 보도를 분리했고 공개된 root/hash 재사용만 기록했다. 🟢
- [공격 2]: 새 advisory 발행일을 새 취약점으로 중복 계상할 위험 → GHSA alias와 RustSec 원문·lockfile을 대조했다. 🟢
- [공격 3]: 235개 벡터 전수 대입을 carry-forward 복사로 오인할 위험 → 오늘 신규 렌즈는 실제 대상 파일·의존성·mtime·grep 결과를 다시 대조하고 기존 판정은 변경하지 않았다. 🟡위험수용(1)

✅ Anti-rationalization: Authority Bias ✅ / Confidence Halo ✅ / Entropy Ceiling ✅ / Recency Illusion ✅ / Tool Call Halu ✅

**Sources**: https://hacked.slowmist.io/ · https://blockfence.io/avalanche-tranche-vault-exploited-for-1-01-million-usdc/ · https://pwn.watch/i/fence-finance-avalanche-tranche-vault-drain-oct-2026 · https://api.github.com/advisories?ecosystem=rust&per_page=100 · https://api.github.com/advisories/GHSA-w44r-93j7-qv28 · https://api.github.com/advisories/GHSA-c8m5-c952-6cm4 · https://api.github.com/advisories/GHSA-h2v8-394m-p7vv · https://solana.com/news

## 2026-11-02 (KST 03:00 — 정시)

**Evolution delta**: **0 new named vectors, 0 new META, 1 reinforcement(대형) + 1 WATCH** — Initia RCA(rekt 11-01 공개) → **B114 제2 인스턴스·크로스-기질 패밀리 승격**(MoveVM 스크립트-검증 캐시: 롤백 생존 + 동일 주소 재발행 문맥 치환, "checked once, trusted twice") · b14g(10-31, $1.36M) WATCH 신규(메커니즘 Unknown, 예비 B15/A4) · russh/pageant DoS 4건(662x/fw5c/9wfm/4p9f)+Cedar c33x 트리 0매치 NOT ACTIVE · OSV anchor-lang 4건 기매핑(0.31.1 영향 밖) · 싱가포르 $3.5M=B121 에코·Ekubo 기흡수.

### PART B — 전수 대입 (실코드 재열람, day 86)

| 벡터/렌즈 | 판정 | 근거 (실제 코드·의존성) |
|---|---|---|
| **A6 (Redeem `mstb_mint`)** | ❌ **CRITICAL 86일차** | lib.rs:2395-2396 bare `#[account(mut)]` vs :2320 `mint::authority = protocol_state` 핀 — 오늘 sed 재열람. HEAD 23c0163·mtime 2026-02-28 동결 |
| **A10 / HERMES-H1 / B83 / ☐182 / B45** | ❌ HIGH / ⚠️ carry | A10 burn CPI :1360-1369 · hermes.rs `HermesPostedUpdate` 7필드 · quinn-proto 0.11.13(Cargo.lock:2984-2985) · rustls 0.21.12+0.23.36 듀얼스택(:3296/:3308) · audit-attestation.json 부재(ls 재확인) |
| **B114-Initia (스크립트-캐시/낡은 판정 재사용)** | ✅ **DEFENDED** | 프로그램 캐시 구조물 0매치; `pending_reveal` 디스크 판정은 소비 시점 온체인 commit_hash 재결속(rebalance.rs:242-247)+만료 GC(:216-228)+HMAC/권한 게이트(:1199-1230); rotate_keeper_set 커밋 재쿼럼+타임락+pending 재결속(lib.rs:1895-1931) |
| **b14g (프로토콜 보관 인출 권한)** | ✅ NOT ACTIVE(구조적) | 담보 이동 = 사용자 서명 burn(:1353-1360 선행 검사) 또는 2-of-3 쿼럼 — 단일 키 인출 레일·스테이크 수용 구조 부재 |
| **russh/pageant 4건·Cedar** | ✅ NOT ACTIVE(트리 밖) | `solana/Cargo.lock` russh/pageant/cedar 0매치 |
| **D-대시보드** | ✅ 방어됨 | docs/index.html innerHTML/eval/document.write 0매치 |

**전체 매트릭스 대입 결론**: canonical named 235 headings/227 IDs + META·체크리스트 재대입 — 신규 CRITICAL/HIGH/MEDIUM **0**, 기존 A6 CRITICAL·A10/HERMES-H1/B83 HIGH·☐182 MEDIUM·B45 PARTIAL 캐리 유효. 대상 코드 수정 없음.

**즉시 블루팀 수정 권고(기존 ①~⑤ 불변 + 신규 ⑥)**: ① Redeem `mstb_mint`에 Mint 경로와 동일한 `address`·`mint::authority` 결속 복원 ② burn CPI의 민트·ATA·protocol mint 등식 고정 ③ `HermesPostedUpdate`에 소비된 가격 계정 식별자 저장·검증 ④ `quinn-proto`/rustls 패치 및 rustls 0.21 이중 스택 제거 ⑤ 서명된 감사 증명과 배포 게이트 추가. ⑥(신규, B114 계열 예방): 영속 판정(pending_reveal 디스크 체크포인트 등)의 **소비-시점 온체인 재결속 + 만료 가비지컬렉션** 속성을 회귀 테스트로 고정하라 — 이 속성이 깨지는 순간 Initia급(롤백 생존 검증 캐시) 사고로 직결된다. 오늘 실측에서 이 속성은 양호(rebalance.rs:242-247 재결속·:216-228 만료 폐기).

🔴 Red Team:
- [공격 1]: B114-Initia 렌즈 판정이 "지금 캐시가 없다"는 현재 시점 논증일 수 있다 → 방어: 미래 유발 트리거(B114 본문 latent 3종) 승계 + 신규 ⑥ 권고로 속성을 테스트로 고정해 회귀 방지. 🟢
- [공격 2]: 0xCanzi 재현은 실제 공격 서열 미확정 → 방어: "가능한 메커니즘" 등급 분리 인용, Initia 공식 성명과 구분. 🟢
- [공격 3]: b14g 예비 매핑 과잉 → 방어: WATCH·provisional 명시, 승격 조건=RCA 공개. 🟢
- [합의]: 🟢극복

✅ Anti-rationalization: Authority Bias ✅ / Confidence Halo ✅ / Entropy Ceiling ✅ / Recency Illusion ✅ / Tool Call Halu ✅

**Sources**: https://rekt.news/initia-rekt · https://hacked.slowmist.io/ (2026-11-01 18:01 UTC) · https://x.com/b14g_network/status/2116570456245596580 · https://api.osv.dev/v1/query · microstable HEAD 23c0163 — lib.rs/rebalance.rs/hermes.rs/Cargo.lock/index.html 2026-11-02 전수 실측

## 2026-11-03 (KST 03:00 — 정시)

**Evolution delta**: **0 new named vectors, 0 new META, 2 reinforcements + 2 WATCH** — BTCPay Server(11-01 사고·11-02 RCA: 미패치 ≤2.4.1 플릿 대량 스윕, 동일 취약점 「다른 방법」 재악용, 호스팅-벤더 IR 액추에이터) → **META-76 기함급 인스턴스**로 흡수; Premia V3(10-31, ~$400.5K: 무허가 빈 옵션 풀에 언더라이터 부보 락인) → **A98 신규 표면(부보-라우팅 provenance)** WATCH(RCA 대기). 어드바이저리 신규 0.

### PART B — 전수 대입 (실코드 재열람, day 87)

| 벡터/렌즈 | 판정 | 근거 (실제 코드·의존성) |
|---|---|---|
| **A6 (Redeem `mstb_mint`)** | ❌ **CRITICAL 87일차** | lib.rs:2395-2396 bare `#[account(mut)]` vs :2320 `mint::authority = protocol_state` 핀 — 오늘 sed 재열람. HEAD 23c0163 불변 |
| **A10 / HERMES-H1 / B83 / ☐182 / B45** | ❌ HIGH / ⚠️ carry | A10 burn CPI :1360-1369 · hermes.rs:61-69 7필드 · quinn-proto 0.11.13(Cargo.lock:2984-2985) · rustls 0.21.12+0.23.36(:3296/:3308) · `security/` 부재(ls 재확인) — 전부 오늘 라이브 |
| **Premia 렌즈 (A98 부보-라우팅 provenance)** | ✅ **NOT ACTIVE(구조적)** | lib.rs swap/jupiter/orca/raydium/amm/market/pool/route 전부 0매치 — 외부 유동성 라우팅 다리 부재; 자산 이동 = 사용자 서명 burn(:1353-1360) 또는 2-of-3 쿼럼. keeper "pool" 매치 = 에이전트 가중랜덤 선택(agent_loop.rs:405-413) |
| **BTCPay 렌즈 (META-76 미패치 플릿)** | ⚠️ **캐리 강화(신규 등급 없음)** | 온체인 단일 배포(플릿 표면 부재) · 키퍼 Cargo.lock = 「자금이 사는 곳」의 패치 상태(B83/☐182가 구체 인스턴스) · 키퍼 온-호스트 2-of-3 파일 키 = 핫월렛 동형(오프-서버 키 분리 부재 — BTCPay 유일 작동 방어의 부재 면) |
| **신규 CRITICAL/HIGH** | — | **0건** |

**블루팀 지시**: A6 87일차 ①~⑥ 승계 + ⑦ 신규 — (a) 향후 모든 패치는 클래스-불변식 스윕(수정 함수 재감사 아님) + 미배포 인스턴스 재수입 불가 확인; (b) 키퍼 키-평면 오프-서버 분리(HSM/서명-프록시) 평가 착수.

## 2026-11-04 (KST 03:00 — 정시)

**윈도우**: 2026-11-02 18:00 → 2026-11-03 18:00 UTC · **대상 코드**: HEAD 23c0163 · dirty 40 · lib.rs mtime 2026-02-28 동결(4,669행) · keeper 24파일

**신규 흡수(타임라인 +4)**: EU 법인 다중 거래소($106M→$133M WATCH) · Mercado Bitcoin($38-40M WATCH) · King MEV 봇($856K, Bitquery 확정급) · 검증인 5곡($135K). 매핑: **B15 ×4 + A11 ×1 강화, named/META 0**, 매트릭스 235/227 불변.

| 벡터 | 판정 | 근거(실코드) |
|---|---|---|
| **King 렌즈 (B15 own-key plain-transfer sweep)** | ✅ **NOT ACTIVE(구조적)** | keeper 키 = 2-of-3 파일 키페어(main.rs:203-205 `load_keypairs`+`pin_keypair_integrity`, utils.rs:320-326 공개키 중복 제거) — 단일 핫키 자율 지갑 부재; 자산 인벤토리 = PDA 볼트 — 봇식 소유-지갑 구조 0매치. 잔여: ☐200(HSM 오프-서버 분리 LATENT) 승계 |
| **검증인 렌즈 (A11 voting-account 참여-DoS)** | ⚠️ **PARTIAL(경화)** | 투표 계좌·검증인 평면 부재(구조적 NOT ACTIVE) — 단 keeper fee-payer 잔액 자체 점검 0매치(get_balance/lamport grep 11-04 전 파일), monitor.rs 와치독 = 프로토콜 지표 전용(config.rs:86-97 supply/CR/oracle/weight — 자기-생존 지표 부재). fee 고갈 = B20 라이브니스 정지 가능(특권과 분리 평면이라 CRITICAL 아님) |
| **Mercado/EU 렌즈 (B15 다중 체인·다중 CEX 평면)** | ✅ **NOT ACTIVE(구조적)** | 단일 클러스터·온체인 PDA 볼트 — 다중 체인 지갑 평면 부재, CEX 계정·API 통합 0매치 |
| **A6 (CRITICAL, day 88)** | ❌ 캐리 | lib.rs:2395-2396 Redeem `mstb_mint` bare `#[account(mut)]`(mint::authority 핀 부재) vs :2316-2320 Mint 경로 `mint::authority = protocol_state` 핀 — 비대칭 라이브 재실증(sed 11-04) |
| **A10 / HERMES-H1 / B83 / ☐182 / B45** | ❌ HIGH·⚠️ carry | A10 burn CPI :1360-1366 · hermes.rs:58-72 HermesPostedUpdate 7필드(posted_price_account 부재) · quinn-proto 0.11.13(solana/Cargo.lock:2984) · rustls 0.21.12(:3296)+0.23.36(:3308) 듀얼스택 · B45 attestation 부재 — 전부 오늘 라이브(sed/grep 11-04) |
| **RustSec 0435/0436 (thrift/calamine)** | ✅ 트리 밖 | solana/Cargo.lock 0매치(grep 11-04) |
| **신규 CRITICAL/HIGH** | — | **0건** |

**블루팀 지시(경화 1건)**: monitor.rs 와치독 루프에 (i) keeper fee-payer SOL 최소액 경보(예: 0.5 SOL 미만 alert) (ii) 마지막 성공 tx 경과시간 경보(임계 초과 alert — King pre-drain quiescence 신호 대응) 추가 — B20급 라이브니스 경화, 특권 평면과 무관하므로 즉시 착수 가능. A6 88일차 수정 지시 ①~⑦ 승계.

## 2026-11-10 — 일일 점검 (A6 day 94, 코드 94일째 불변)

**캐리 전항 라이브 재실증** (HEAD 23c0163·dirty 40·mtime 02-28, sed/lock/grep 실측):
- A6 CRITICAL **day 94** — lib.rs:2320 `mint::authority = protocol_state` 핀 vs :2395 bare `#[account(mut)]` 비대칭
- HERMES-H1 HIGH — hermes.rs:61-69 `HermesPostedUpdate` 7필드, `posted_price_account` 부재
- B83 HIGH — quinn-proto 0.11.13; ☐182 MEDIUM — rustls 0.21.12+0.23.36 듀얼핀; ☐205 — tokio 1.49.0; B45 PARTIAL — attestation 부재; anchor-lang 0.31.1(A157/A158/A164 잠복)
- 대시보드 innerHTML/document.write/eval 0매치; keeper load_keypairs+pin_keypair_integrity 라이브(main.rs:203-205)

**신규 LOW 1 — RUSTSEC-2026-0463 / GHSA-8c75-8mhr-p7r9 (openssl)**
- solana/Cargo.lock openssl 0.10.75 = 취약 범위(>=0.10.24, <0.10.78) 내. 취약 API `aes::unwrap_key` 소스 0매치·keeper TLS=reqwest rustls-tls 피처 명시 → **도달 불가 = LOW**
- ☐206: 0.10.78 상향 + 다음 런 `cargo tree -i openssl` 전이 경로 확정(native-tls 0매치 — 경유 크레이트 미확정)

**창 내 신규 렌즈(Ankr 브리지·ACryptoS·Keplr/Web3Auth·LNbits) 전부 NOT ACTIVE(구조적). 신규 CRITICAL/HIGH 0.**

## 2026-11-12 — 일일 점검 (A6 day 96, 코드 96일째 불변; 11-11 블랙 배치 공백 — 레드/퍼플 대행 승계)

**윈도우**: 2026-11-10 18:00 → 2026-11-11 18:00 UTC · **Evolution delta**: **0 new named / 0 META; 3 reinforcements(D26-Across 4th registrar-layer·B15-Initia 본RCA 자격증명 연쇄·B15-Mercado 봉쇄≠서명면) + 1 WATCH(iOS worse_query)**. 어드바이저리: OSV crates.io 11-10 이후 modified 0건·anza 0건·Anchor 4건(0144/0146 등)은 11-11 A177 기흡수 불변.

| 벡터/렌즈 | 판정 | 근거(실코드·lock 실측 11-12) |
|---|---|---|
| **A6 (Redeem `mstb_mint`)** | ❌ **CRITICAL 96일차** | lib.rs:2395-2396 bare `#[account(mut)]` vs :2320 `mint::authority = protocol_state` 핀 — sed 재실증. HEAD 23c0163·dirty 40·mtime 02-28 불변(4,669행) |
| **A10 / HERMES-H1 / B83 / ☐182 / ☐205 / B45** | ❌ HIGH·⚠️ carry | burn CPI :1353-1369 · hermes.rs `HermesPostedUpdate` 7필드(`posted_price_account` 부재) · quinn-proto 0.11.13 · rustls 0.21.12(+0.23.36 듀얼) · tokio 1.49.0 · attestation 부재 · anchor-lang 0.31.1(A157/A158/A164/A177 잠복) — lock/sed 전항 재실증 |
| **☐206 (openssl)** | LOW + **전이 경로 확정(11-10 큐 해소)** | 0.10.75 ← solana-secp256r1-program 2.2.4 ← solana-precompiles 2.2.2 ← solana-sdk 2.3.1 ← anchor-client 0.31.1(`cargo tree -i` 실측); `aes::unwrap_key` 소스 0매치 → 도달 불가 유지, 패치 0.10.80 상향 승계 |
| **Initia 렌즈 (env 자격증명 연쇄)** | ⚠️ **PARTIAL** | keeper env 키 = MICROSTABLE_STATE_HMAC_KEY + HMAC(무결성용) — 자금 서명면 아님(자금 = 2-of-3 파일 키페어, main.rs load_keypairs); `verify_config_integrity` 키 부재+비-debug → fail-closed(config.rs:853-866). 잔여: 호스트 침해 시 env 무결성 키 노출 = 상태/설정 위조 가능성(자금 평면과 분리) |
| **Mercado 렌즈 (봉쇄≠서명면)** | ⚠️ **PARTIAL** | 온체인 mint pause 서킷브레이커(:2858·:2874)는 mint/디펙 국한; redeem `mstb_mint` A6 비대칭 → 「pause=봉쇄」 주장 불완전 — 자금 이동 서명면 열거·회전 절차 부재 |
| **Across 렌즈 (D26 대시보드)** | ✅ **NOT ACTIVE(구조적)** | docs/index.html — innerHTML/document.write/eval 0매치·fetch 0·외부 script src 0(로컬 vendor solana-web3 1.95.3 iife + app.js만, git 관리) — CDN/외부 의존 0으로 캐노니컬 도메인 하이재킹의 주입 다리 부재 |
| **신규 CRITICAL/HIGH** | — | **0건** |

**블루팀 지시**: A6 day 96 수정 ①~⑦ 승계 + ⑧(신규) — (a) 대시보드 호스팅 도메인 자산 체크리스트 신설(레지스트라 잠금·MFA·긴급 DNS 동결 채널 — D26-Across 규칙); (b) IR 런북에 「봉쇄 선언 전 자금 이동 서명면 열거+회전 증거」 절차 추가(Mercado 서브패턴); (c) 1회 침해 통과된 env/클라우드 자격증명은 즉시 전량 회전 — 1차 사고 패치가 org-plane sweep을 대체하지 못한다(Initia 3주 2차 실증).

**Sources**: https://x.com/AcrossProtocol/status/2120278803318489362 · https://x.com/initia/status/2120195620442910943 · https://rekt.news/mercado-rekt · https://hacked.slowmist.io/ (2026-11-11 18:00 UTC 스냅샷) · microstable HEAD 23c0163 — lib.rs/rebalance.rs/config.rs/hermes.rs/Cargo.lock/index.html 2026-11-12 전수 실측

## 2026-11-13 — 일일 점검 (A6 day 97, 코드 97일째 불변)

**윈도우**: 2026-11-11 18:00 → 2026-11-12 18:00 UTC · **Evolution delta**: **0 new named / 0 META; 강화 3** — B77(SIMD-0723 durable-nonce 퇴출 백필 회복: 「실패≠폐기」 승인-수명 불변식·퇴출-이전 창·☐219) + A177/A178 패밀리(Anchor #5269 IDL fetch provenance, 레드 큐 A179) + RustSec hickory DNSSEC 감사파·russh·vodozemac·bsv-rs(전량 트리 밖). 창 내 신규 사고 0(rekt/SlowMist/GHSA/X 전 레인 무풍).

| 벡터/렌즈 | 판정 | 근거 (실제 코드·의존성 11-13 실측) |
|---|---|---|
| **A6 (Redeem `mstb_mint`)** | ❌ **CRITICAL 97일차** | lib.rs:2320 `#[account(mut, mint::authority = protocol_state)]` vs :2395-2396 bare `#[account(mut)]` — sed 재실증. HEAD 23c0163·dirty 40·mtime 02-28·4,669행 불변 |
| **A10 / HERMES-H1 / B83 / ☐182 / ☐205 / B45** | ❌ HIGH·⚠️ carry | burn CPI :1360 `authority: user` · hermes.rs `HermesPostedUpdate` 7필드(`posted_price_account` 부재) · quinn-proto 0.11.13 · rustls 0.21.12+0.23.36 듀얼 · tokio 1.49.0 · `security/` 부재(B45) · anchor-lang 0.31.1(A157/A158/A164/A177 잠복) — 전항 라이브 재실증 |
| **☐206 (openssl)** | LOW 캐리 | 0.10.75 범위 내·`aes::unwrap_key` 도달 불가 유지 — 패치 0.10.80 상향 블루팀 과제 승계(전이경로 solana-secp256r1-program←solana-sdk←anchor-client 확정 완료) |
| **SIMD-0723 렌즈 (durable nonce 퇴출, B77)** | ✅ **NOT ACTIVE(구조적)** | keeper·프로그램 `durable\|advance_nonce\|DurableNonce` 0매치 — 블록해시 = `get_latest_blockhash()` 최근-블록해시 경로(agent_loop.rs:468, 에이전트 선택 시드 파생 전용). LATENT: 에어갭/오프라인 서명·지연-제출 재시도 도입 시 2027-05-05 마이그레이션 + ☐219(서명자-프로그램 승인-수명 3상태·미사용 특권 승인 N-시간 모니터·「실패 제출 ≠ 폐기」 잔존 승인 명시적 폐기 절차) 선행 |
| **Anchor #5269 렌즈 (IDL fetch provenance)** | ✅ **NOT ACTIVE(구조적)** | anchor CLI fetch/--tx/extract_chunks 소스 0매치 · anchor-idl 양 록 0매치 — A178 잠복창(#5257/#5269 전부 미출시, 최신 릴리스 11-03) 승계 |
| **RustSec 신규파 (0492-0512+)** | ✅ 트리 밖 | hickory-proto/net/resolver/recursor/dns·russh·vodozemac·bsv-rs·matrix-sdk — 양 록(microstable/Cargo.lock·solana/Cargo.lock) 전수 0매치. 「DNSSEC-bogus → Ok」 = 「검증 통과 ≠ 검증 정확」 A32/B114/META-70 패밀리의 DNS 평면 인스턴스로 기록 |
| **대시보드 (D26/Across 승계)** | ✅ | docs/index.html — innerHTML/document.write/eval 0 · fetch( 0 · 외부 script src 0 |
| **신규 CRITICAL/HIGH** | — | **0건** |

**블루팀 지시**: A6 97일차 ①~⑧ 승계 + ⑨(신규) — (a) SIMD-0723 키퍼 영향 공식 기록: durable nonce 미사용 확인(2027-05-05 마이그레이션 요건 없음), 단 에어갭/오프라인 서명·지연-제출 재시도 도입 검토 시 ☐219 불변식(승인-수명 3상태 명시·미사용 특권 승인 N-시간 모니터·실패 제출의 잔존 승인 명시적 폐기 절차)을 컷오버 게이트로 둘 것; (b) 신규 의존성 추가 시 DNS 스택(hickory 감사파 계류 — 일부 「no fix」)·SSH(russh)·E2EE(vodozemac) 어드바이저리 상태 재확인 게이트; (c) IDL 아티팩트를 tx 재구성으로 기록하는 도구(Anchor `fetch --tx`류) 사용 금지 — #5269 이전 버전은 방출자-provenance 미검증(레드 A179 승계).

**Sources**: https://www.coindesk.com/tech/2026/11/09/solana-moves-to-scrap-the-transaction-feature-used-in-the-usd270-million-drift-hack (본문 직독) · https://github.com/coral-xyz/anchor/commit/c414468f (#5269 diff 직독) · https://api.github.com/repos/rustsec/advisory-db/commits?since=2026-11-11T18:00:00Z (40커밋) · https://api.github.com/repos/coral-xyz/anchor/releases · https://hacked.slowmist.io/en/ (11-12 18:1x UTC 스냅샷) · https://rekt.news · microstable HEAD 23c0163 — stat·sed·grep·양 록 2026-11-13 전수 실측


## 2026-11-14 — 일일 점검 (A6 day 98, 코드 98일째 불변)

**윈도우**: 2026-11-12 18:00 → 2026-11-13 18:00 UTC · **Evolution delta**: **0 new named / 0 META; B83 HIGH 범위 확대(quinn-proto RUSTSEC-2026-0523/0524 + quinn-udp 0538 — 패치 플로어 0.11.15→0.11.19·quinn-udp ≥0.5.16 병과 ☐223) + B122 강화 1(Web3Auth 보호적 스윕) + 타임라인 1(Bitcoin Core CVE 3건 공개) + B45 관측 정정 1**. 창 내 신규 사고 0(rekt/SlowMist/GHSA/X 사고 레인 무풍 — RustSec 어드바이저리 배치가 유일 신호).

| 벡터/렌즈 | 판정 | 근거 (실제 코드·의존성 11-14 실측) |
|---|---|---|
| **A6 (Redeem `mstb_mint`)** | ❌ **CRITICAL 98일차** | lib.rs:2320 `#[account(mut, mint::authority = protocol_state)]` vs :2395-2396 bare `#[account(mut)]` — sed 재실증. HEAD 23c0163·dirty 40·mtime 02-28·4,669행 불변 |
| **A10 / HERMES-H1 / ☐182 / ☐205 / ☐206** | ❌ HIGH·⚠️ LOW 캐리 | burn CPI :1360-1370 `authority: user` · hermes.rs `HermesPostedUpdate` 7필드(`posted_price_account` 부재 — 구조 재추출) · rustls 0.21.12+0.23.36 · tokio 1.49.0 · openssl 0.10.75(전이경로 solana-secp256r1-program←solana-sdk←anchor-client·도달 불가) — 재실증 |
| **B83 (quinn — HIGH 확대)** | ❌ **HIGH(잠복)** | solana/Cargo.lock **quinn-proto 0.11.13** = RUSTSEC-2026-0185(<0.11.15)·**0523**(<0.11.19)·**0524**(<0.11.19) 3건 취약 범위 동시 + **quinn-udp 0.5.14** = **0538**(<0.5.16) 취약 — **macOS는 예외 목록에 없음**(Linux/Android/FreeBSD/Windows만 타 수신 경로). 도달성: keeper 소스 QUIC 엔드포인트 구성 0(HTTP JSON-RPC `RpcClient`만 — 2026-07-15 검토 승계) → 락 기준 HIGH·실행 기준 LATENT 유지. LATENT 발화 조건: TpuClient·QUIC/WebSocket 전송 도입(0524는 아웃바운드 quinn 클라이언트 전제) |
| **Anchor A177/A178/A179 잠복창** | ⚠️ LATENT | anchor-lang 0.31.1 양 록 · 최신 릴리스 11-03(v0.32.3/v0.31.3/v0.30.4) < #5257 머지(11-11)·#5269 머지(11-12) — **IDL 레인 패치 3연창 미출시 재확인(11-14 API)**. keeper·프로그램 IDL 도구·anchor-idl 양 록 0매치 |
| **RustSec 신규파 (0523~0541)** | ✅ 트리 밖(quinn 제외) | libp2p×7·hickory×6(DNSSEC 감사파 연장·일부 no-fix)·ref-swap·bsv-rs·ammonia — 양 록(microstable/Cargo.lock·solana/Cargo.lock) 전수 0매치 |
| **B45 (관측 정정)** | ⚠️ PARTIAL | `security/` 디렉터리 **존재**(git 추적 — 2026-02-22 red/green 리포트·invariant_monitor.py·program-immutability-proof). 11-13 「security/ 부재」 표현 부정확 — B45 PARTIAL 근거는 본래 축(감사-후 배포 델타·attestation 갱신 부재)으로 정위 |
| **대시보드 (D26/Across 승계)** | ✅ | innerHTML/document.write/eval/fetch 0 · `<script src=` 2건 = 로컬 vendor(solana-web3 1.95.3 iife)+app.js · 외부 https src 0 · mtime 02-28 불변 |
| **Bitcoin Core 렌즈 (CVE-2025-62859/60/61)** | ✅ NOT ACTIVE(구조적) | Microstable = Solana 원생·BTC 노드 평면 부재 — keeper는 RPC 클라이언트만 사용 |
| **신규 CRITICAL/HIGH** | — | **0건**(B83 확대 = 기존 HIGH의 범위 확장) |

**블루팀 지시**: A6 98일차 ①~⑨ 승계 + ⑩(신규) — (a) **quinn 승급 과제 갱신(긴급도 상향)**: CI/SBOM 게이트를 `quinn-proto < 0.11.19`·`quinn-udp < 0.5.16` 실패 조건으로 교체하고 승급 시 keeper QUIC 미구성 재실증(☐223 — 0185+0523+0524·0538 동시 해소; 0538은 macOS 수신 경로 포함이므로 맥 호스트 키퍼는 버전 승급 전 잠복 유의); (b) Web3Auth 교훈 반영 — 향후 화이트햇/비상 자금 이체 절차에 **회수 주소 사전 공개 채널** 필수 포함(방어 이체 ≠ 사용자 인지 도난 — 「defender action ≡ attacker signature」 B122 규율); (c) `security/` 산출물(2026-02)에 대한 갱신 주기·attestation 부재를 문서화된 부채로 등록(B45 PARTIAL 정위).

**Sources**: https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/quinn-proto/RUSTSEC-2026-0523.md · https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/quinn-proto/RUSTSEC-2026-0524.md · https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/quinn-udp/RUSTSEC-2026-0538.md · https://github.com/rustsec/advisory-db/commit/4ef2df8 · https://api.github.com/repos/rustsec/advisory-db/commits?since=2026-11-12T18:00:00Z · https://api.github.com/repos/coral-xyz/anchor/releases · https://www.databreachtoday.com/cryptohack-roundup-binance-hackers-launder-funds-cfo-exits-a-33372 · https://rekt.news · https://hacked.slowmist.io/en/ · https://blog.trailofbits.com/index.xml · microstable HEAD 23c0163 — stat·sed·lock·grep·구조 추출 2026-11-14 전수 실측


## 2026-11-15 — 일일 점검 (A6 day 99, 코드 99일째 불변)

**윈도우**: 2026-11-13 18:00 → 2026-11-14 18:00 UTC · **Evolution delta**: **0 new named / 0 META; 퍼플 큐 판정 2건 확정(Cetus→B90 강화·Typus→A33 강화, ☐226·☐227 신설) + B83 채택 신호(agave quinn-udp 0.5.16 범프)**. 창 내 신규 사고 0(rekt/SlowMist/GHSA/RustSec/X 사고 레인 무풍).

| 벡터/렌즈 | 판정 | 근거 (실제 코드·의존성 11-15 실측) |
|---|---|---|
| **A6 (Redeem `mstb_mint`)** | ❌ **CRITICAL 99일차** | lib.rs:2320 `#[account(mut, mint::authority = protocol_state)]` vs :2395-2396 bare `#[account(mut)]` — sed 재실증. HEAD 23c0163·dirty 40·mtime 02-28·4,669행 불변·창 내 .rs/록 변동 0 |
| **A10 / HERMES-H1 / ☐182 / ☐205 / ☐206** | ❌ HIGH·⚠️ LOW 캐리 | burn CPI :1360-1370 `authority: user` · hermes.rs `HermesPostedUpdate` 7필드(`posted_price_account` 부재) · rustls 0.21.12+0.23.36 · tokio 1.49.0 · openssl 0.10.75(도달 불가) — 재실증 |
| **B83 (quinn — HIGH)** | ❌ **HIGH(잠복)** | solana/Cargo.lock quinn-proto 0.11.13(0185+0523+0524 3중)·quinn-udp 0.5.14(0538). **agave 70ef445(11-13T21:28Z) quinn-udp→0.5.16 팩트 대응 = 상류 채택 신호** — 승급 우선도 상향. 도달성 LATENT(keeper QUIC 구성 0·HTTP JSON-RPC만) 승계 |
| **Anchor A177/A178/A179 잠복창** | ⚠️ LATENT | 릴리스 11-03 불별(v0.32.3/v0.31.3/v0.30.4) < #5257(11-11)·#5269(11-12) — **패치 미출시 5연창 재확인**. anchor-lang 0.31.1 양 록 |
| **Cetus/B90 렌즈 (퍼플 큐 판정 ①)** | ✅ NOT ACTIVE(구조적) | ruint 양 록 0매치 · 값-경로 시프트 0매치(`exponent >>= 1` :3557 = fixed_point_pow_ppm 지수-제곱 루프 제어) · 값 산술 `mul_div_floor`·checked_ 49·wrapping_ 0 → **B90 패밀리 강화 + ☐226**(경계값 사전 검증 게이트 신설) |
| **Typus/A33 렌즈 (퍼플 큐 판정 ②)** | ✅ **방어됨** | 오라클 특권 레인 전수 실측: `update_oracle` = 2-of-3 쿼럼(HI-04)+가격밴드+`observed_slot <= slot`(:700)+수동모드 만료 · `set_pyth_feed`/`update_oracle_pyth` = 쿼럼(PTV2-001/RTV3-A34) · `rotate_keeper_set` = 쿼럼+타임락(PTV2-015/022) · `enable_manual_oracle_mode` = 쿼럼 · `devnet_force_reinit` = authority signer — **무인가 특권 함수 0** → **A33 패밀리 강화 + ☐227**(스코프 매핑 표 신설) |
| **☐225 방향-맹목 신선도 (퍼플 11-14)** | ⚠️ LATENT 승계 | L1005·L3196 단방향 saturating_sub — 수동 오라클 쓰기-경로에는 `observed_slot <= slot` 검증 존재(:700)·Pyth 레인(L3196) 잔존. 전제 = 키퍼/Pyth 침해(HERMES-H1 동일 신뢰 경계) |
| **B45** | ⚠️ PARTIAL | `security/` 존재(11-14 관측정정 승계)·2026-02 산출물 attestation 갱신 부재 · keeper/Cargo.lock 라이브 트리 부재 **7일차**(11-10~) 관측 |
| **대시보드 (D26/Across 승계)** | ✅ | innerHTML/document.write/eval/fetch/XMLHttpRequest/localStorage/외부 script src 전부 0 |
| **신규 CRITICAL/HIGH** | — | **0건** |

**블루팀 지시**: A6 99일차 ①~⑩ 승계 + ⑪(신규) — (a) **☐226**: 신규 산술 의존성(외부 산술 크레이트·checked/saturating 프리미티브 래핑) 도입 PR에는 2^n·2^n±1·타입 최대값±1·시프트량≥비트폭 경계값 테스트를 병합 게이트로 첨부(Cetus checked_shlw·ruint B90 — **가드의 존재 ≠ 가드의 정확성**); (b) **☐227**: `security/`(2026-02 red/green 리포트)에 **배포 아티팩트 전수(프로그램·키퍼·대시보드·운영 스크립트) × 감사 스코프 매핑 표**를 신설 — 현재 전수가 2월 스코프 포함임을 문서화하고, 신규 모듈(신 담보·오라클 소스·키퍼 기능) 추가 시 매핑 갱신을 릴리스 게이트로(B45 attestation 부채와 통합 정리 — 미포함은 선언된 제외와 동급 갭: Typus); (c) quinn 승급(quinn-proto ≥0.11.19·quinn-udp ≥0.5.16) 우선도 상향 — agave가 11-13 이미 0.5.16 이행(☐223).

**Sources**: https://api.github.com/repos/anza-xyz/agave/commits?since=2026-11-13T18:00:00Z (70ef445 quinn-udp 0.5.16) · https://api.github.com/repos/coral-xyz/anchor/releases (11-03 불변) · https://www.certora.com/blog/sui-move-security-language-guarantees-misses (Cetus/Typus 메커니즘 — 퍼플 11-14 직독 승계) · https://rekt.news · https://hacked.slowmist.io/en/ (11-14 18:0x UTC 스냅샷 — 최신 가시 11-09) · https://blog.trailofbits.com/index.xml (lastBuildDate 11-06) · https://api.github.com/repos/rustsec/advisory-db/commits?since=2026-11-13T18:00:00Z (0커밋) · https://api.github.com/advisories?affects=coral-xyz/anchor (0) · microstable HEAD 23c0163 — stat·sed·grep·양 록·권한 제약 전수 실측 2026-11-15


## 2026-11-16 — 일일 점검 (A6 day 100, 코드 100일째 불변)

**윈도우**: 2026-11-14 18:00 → 2026-11-15 18:00 UTC · **Evolution delta**: **0 new named / 0 META; 퍼플 큐 판정 3건 확정(Pool Party→스코프-델타 제4형태 WATCH·Swarm→A82 강화·Edel#2 하위 승계) + 창 내 신규 2건 흡수(Kava Lend→A68 강화 + ☐229·BTC 채굴 플릿→B15 각주)**.

| 벡터/렌즈 | 판정 | 근거 (실제 코드·의존성 11-16 실측) |
|---|---|---|
| **A6 (Redeem `mstb_mint`)** | ❌ **CRITICAL 100일차** | lib.rs:2320 `#[account(mut, mint::authority = protocol_state)]` vs :2395 bare `#[account(mut)]` — sed 재실증. HEAD 23c0163·dirty 40·mtime 02-28·4,669행 불변·창 내 .rs/록 변동 0(find) |
| **A10 / HERMES-H1 / B83 / ☐182 / ☐205 / ☐206** | ❌ HIGH·⚠️ LOW 캐리 | burn CPI :1353-1370 `authority: user` · hermes.rs:61-69 `HermesPostedUpdate` 7필드(`posted_price_account` 양 파일 0매치) · quinn-proto 0.11.13(:2984)·quinn-udp 0.5.14(:3007) — agave 채택 신호 승계 · rustls 0.21.12(:3296)+0.23.36(:3308) · tokio 1.49.0(:6608) · openssl 0.10.75(:2670·도달 불가) — 재실증 |
| **Anchor A177/A178/A179 잠복창** | ⚠️ LATENT | 릴리스 v0.32.3/v0.31.3/v0.30.4 = 11-03 불변 < #5257(11-11)·#5269(11-12) — **패치 미출시 6연창 재확인(11-16 API)**. anchor-lang 0.31.1 양 록(:245) |
| **Kava Lend 렌즈 (A68 휴면-시장 지수 인플레이션)** | ✅ **NOT ACTIVE(구조적)** | `exchange_rate\|liquidity_index\|accrue` lib.rs 0매치 — 이자 지수·환율 축산 회계·차입 시장 부재(고정 4담보 PDA CDP). LATENT: 렌딩/이자 회계·시장 폐지→휴면 전환 도입 시 **☐229 게이트**(휴면 시장 인덱스 동결·신규 담보 정지 선언) 선행 |
| **Pool Party 렌즈 (기록-평면 쓰기 권한)** | ✅ **NOT ACTIVE(구조적)** | lib.rs `snapshot` 0매치·포지션 = 프로그램 소유 PDA(사용자 직접 쓰기 경로 부재)·keeper `ProtocolSnapshot` = 온체인 상태의 읽기 전용 유도(oracle.rs:457)+`validate()` NaN 거부. LATENT: 마이그레이션·에어드랍·게이백 기록 구조 도입 시 퍼플 ☐228 게이트 |
| **Swarm 렌즈 (A82 배포 채널·키 위생)** | ✅ **NOT ACTIVE(구조적)** | keeper `npm\|auto-update\|keystore` 0매치·데스크톱/npm 배포 평면 부재(배포 = 동결 git 트리). LATENT: 자동 업데이트·패키지 레지스트리 채널 도입 시 서명 검증 주체·킬 스위치 사전 계약 |
| **BTC 채굴 플릿 렌즈 (B15 관리-제어 평면)** | ✅ **NOT ACTIVE(구조적)** | 채굴·플릿 관리·제3자 관리 SW 평면 부재 — keeper는 자체 코드+2-of-3 파일 키페어(main.rs load_keypairs) |
| **B45** | ⚠️ PARTIAL | `security/` 존재 승계·2026-02 산출물 attestation 갱신 부재 · keeper/Cargo.lock 라이브 트리 부재 **8일차**(11-10~) 관측 |
| **대시보드 (D26/Across 승계)** | ✅ | innerHTML/document.write/eval/fetch/XMLHttpRequest/localStorage·외부 script src 전부 0 |
| **☐225 방향-맹목 신선도 (퍼플 11-14)** | ⚠️ LATENT 승계 | L1005·L3196 단방향 saturating_sub — 수동 레인 :700 `observed_slot <= slot` 방어·Pyth 레인(L3196) 잔존. 전제 = 키퍼/Pyth 침해(HERMES-H1 동일 신뢰 경계) |
| **신규 CRITICAL/HIGH** | — | **0건** |

**블루팀 지시**: A6 100일차 ①~⑪ 승계 + ⑫(신규) — (a) **☐229**: 담보·시장 구조를 변경하는 모든 PR(신규 담보·렌딩/이자 회계·시장 폐지→휴면 전환)에 해당 시장 회계 상태(이자 지수·환율)의 인플레이션 기질(기부 경로·라운딩·0-유동성 산술·재초기화) 점검을 병합 게이트로 첨부하고, 휴면 전환 시장은 **신규 담보 사용 정지 + 인덱스 동결을 명시 선언**한다 — 휴면 시장의 회계 상태는 유동성·감시 소멸 후에도 살아있는 최저 비용 인플레이션 기질이다(Kava Lend BUSD 243,000x — Edel 78x의 3,000배); (b) Pool Party 제4형태: 포지션 기록·스냅샷·오프체인 미러 구조 도입 검토 시 퍼플 ☐228(소유자 없는 쓰기 경로 0 인벤토리)를 릴리스 게이트로 — RCA 공개 시 블랙 재판정 예정; (c) 자동 업데이트·패키지 레지스트리 배포 채널 도입 검토 시 서명 검증 주체·이미-배포 인스턴스 도달 수단(킬 스위치)을 사전 계약으로 문서화(Swarm — takedown은 업데이트 완료 설치에 도달 불가); (d) quinn 승급(quinn-proto ≥0.11.19·quinn-udp ≥0.5.16) 우선도 상향 유지 — agave 11-13 이행 대비 잔존(☐223).

**Sources**: https://bitquery.io/investigations/kava-hack · https://thedefiant.io/news/hacks/kava-lend-exploit-drains-millions-as-kava-falls-47 · https://x.com/PoolParty_xyz/status/2121307902430359906 · https://x.com/BitcoinNewsCom/status/2121926629941284955 · https://api.github.com/repos/rustsec/advisory-db/commits/02e2517f (0448 alias — actix-http 트리 밖) · https://api.github.com/repos/coral-xyz/anchor/releases (11-03 불변 6연창) · https://hacked.slowmist.io/en/ · https://rekt.news · https://blog.trailofbits.com/index.xml (11-06) · zai web_search_prime oneWeek · microstable HEAD 23c0163 — stat·sed·grep·양 록·find 2026-11-16 전수 실측

## 2026-11-17 — 일일 점검 (A6 day 101, 코드 101일째 불변)

**베이스라인**: HEAD `23c0163`·dirty 40건·lib.rs mtime 2026-02-28 13:21:13·161,059 bytes — 전일과 동일(재베이스라인 불필요). 창 내 코드 변동 0.

| 벡터 | 판정 | 근거(실측) |
|---|---|---|
| **A6 CRITICAL (day 101)** | ❌ 무방비 지속 | lib.rs:2320 `#[account(mut, mint::authority = protocol_state)]` vs :2395 bare `#[account(mut)]` — sed 재실증 |
| **A10 HIGH** | ❌ 지속 | burn CPI :1363-1369 `authority: user` — sed 재실증 |
| **HERMES-H1 HIGH** | ❌ 지속 | hermes.rs:61-69 7필드 구조·`posted_price_account` 0매치 |
| **B83 HIGH** | ⚠️ 캐리 | quinn-proto 0.11.13·quinn-udp 0.5.14 (solana/Cargo.lock) |
| **☐182 / ☐205** | ⚠️ 캐리 | rustls 0.21.12+0.23.36·tokio 1.49.0 |
| **☐206 LOW** | ⚠️ 캐리+드리프트 확대 | openssl 0.10.75 핀 — 업스트림 agave 0.10.82 도달(11-16 커밋), 패치 타깃 0.10.80 초과 |
| **A157/A158/A164/A177 LATENT** | ⚠️ 잠복 7연창 | anchor-lang 0.31.1(양 록)·Anchor 릴리스 11-03 불변 — A177/A178/A179 패치 미출시 |
| **B45** | ⚠️ PARTIAL | `security/` 존재(2026-02-22~·리포트/invariant_monitor 포함) — attestation 갱신 부재. 정의 축(배포 델타): lib.rs 불변 |
| **A180 (금일 신규 — Lighter 등가-경로 렌즈)** | ✅ NOT ACTIVE(구조적) | (1) 오프체인 API-키 자금이동 평면 부재 — 모든 자금 이동 = 온체인 서명 필수 (2) keeper 무자금이동권: keeper/src `transfer\|withdraw\|move_funds` 0매치·system_program readonly(AccountMeta) — 가격 게시·쿼럼 서명만 (3) 공격자 제어 공유 원시형 부재: lib.rs `create_pool\|pool_share\|add_liquidity` 0매치(고정 4담보 PDA CDP) (4) 서브계좌/API키 개념 0매치. LATENT: 커스터디얼 프론트엔드·서브계좌·봇 API 키 평면 도입 시 ☐233 게이트 선행 — 온체인 쌍둥이 = A6 자체 |
| **대시보드 (docs/index.html)** | ✅ | innerHTML·document.write·eval(·fetch(·외부 script src 전부 0 |
| keeper/Cargo.lock | ⚠️ 관측 | 라이브 트리 부재 9일차(11-10~) |

**블루팀 지시**:
1. **(이월, 101일째) A6 CRITICAL 수정**: lib.rs:2395 `mstb_mint` 어카운트에 `mint::authority = protocol_state` 핀 추가 — :2320 경로와 대칭화. 단일 어트리뷰트 변경, 기능 영향 없음(동일 제약 상속).
2. **(갱신) ☐206**: `cargo update -p openssl`로 0.10.75 → 0.10.82 상향 — 업스트림 패치 타깃(0.10.80)을 이미 초과한 드리프트, LOW·충돌 위험 최소.
3. **(신규, A180 예방)**: 현 구조에는 미적용. 단, 향후 커스터디얼 프론트엔드·서브계좌·봇 API 키 도입 시 **등가-경로 감사(☐233)를 설계 게이트로 선행** 계약 — API 키 1개 = '지출 권한이 있는 비밀번호' 취급, 동일 자금이동의 모든 경로에 동일 서명 게이트 적용 입증 전 출시 금지.
4. **(관측)**: keeper/Cargo.lock 미커밋 9일차 — 재현성 확보를 위해 커밋 또는 .gitignore 명시 권고.

**신규 CRITICAL/HIGH — 0건**(A6·A10·HERMES-H1·B83 전부 기존 캐리).

**Sources**: microstable HEAD 23c0163 (stat·sed :2318-2322/:2393-2398/:1350-1372·grep hermes.rs/keeper/src·양 록 파이썬 파싱·docs/index.html 5-표면 카운트 — 2026-11-17 실측) · A180 판정 근거: https://airdropalert.com/blogs/lighter-hack · https://www.coindesk.com/tech/2026/11/16/lighter-suspends-all-withdrawals-after-usd10-4-million-crypto-exploit
## 2026-11-18 — 일일 점검 (A6 day 102, 코드 102일째 불변)

**베이스라인**: HEAD `23c0163`·dirty 40건·lib.rs mtime 2026-02-28 13:21:13·161,059 bytes — 전일과 동일(재베이스라인 불필요). 창 내 코드 변동 0.

| 벡터 | 판정 | 근거(실측) |
|---|---|---|
| **A6 CRITICAL (day 102)** | ❌ 무방비 지속 | lib.rs:2320 `#[account(mut, mint::authority = protocol_state)]` vs :2395 bare `#[account(mut)]` — sed 재실증 |
| **A10 HIGH** | ❌ 지속 | burn CPI :1360-1366 `authority: ctx.accounts.user.to_account_info()` — sed 재실증 |
| **HERMES-H1 HIGH** | ❌ 지속 | hermes.rs `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) — `posted_price_account` 부재 재확인 |
| **B83 HIGH** | ⚠️ 캐리 | quinn-proto 0.11.13 (solana/Cargo.lock) |
| **☐182 / ☐205** | ⚠️ 캐리 | rustls 0.21.12+0.23.36 · tokio 1.49.0 |
| **☐206 LOW** | ⚠️ 캐리+드리프트 | openssl 0.10.75 핀 — 업스트림 0.10.82 초과 드리프트 지속(창 내 agave openssl 변동 없음) |
| **A157/A158/A164/A177 LATENT** | ⚠️ 잠복 8연창 | anchor-lang 0.31.1(양 록)·Anchor 릴리스 11-03 불변·창 내 0커밋 — A177/A178/A179 패치 미출시 |
| **신규 — RustSec unmaintained(humantime 2.3.0·chrono 0.4.43)** | ⚠️ LOW-LATENT | solana/Cargo.lock 트리 내(이적 크레이트) — RUSTSEC-2026-0542/0543(11-17 배치). unmaintained = 수정버전 부재·알려진 취약점 아님(위생 항목). zip 4·hickory 3·libz-sys HIGH·actix-http 3.21.x 전량 트리 밖(양 록 0매치) |
| **신규 — D26/OPTIMJACK 렌즈 (대시보드)** | ✅ DEFENDED | docs/index.html 외부 script src 0 — 서드파티 SaaS 실험/분석 스크립트 부재. ☐236 게이트 신설(도입 시 인벤토리·SRI/CSP·지갑 페이지 금지 계약) |
| **Chain Games 렌즈 (deprecation≠revocation 제5 인스턴스 — 금일 확정)** | ✅ NOT ACTIVE(구조적) | lib.rs `unstake` 0매치·스테이킹 escrow 부재 — `claim` 20매치는 단일 현행 프로그램 소유 경로(교체·레거시 인스턴스 부재). LATENT: 프로그램 마이그레이션·컨트랙트 교체 시 구 인스턴스 권한 회수+자금 이전 명시 선언 게이트(A153 패밀리 제5 인스턴스) |
| **HyprEarn 렌즈 (A180 사용자-위임 하위축 후보)** | ✅ NOT ACTIVE(구조적) | keeper·프로그램에 사용자 위임 자격증명 평면 부재(`api_key`·`sub_account` lib.rs 0매치·keeper 무자금이동권 재실측) — A180 렌즈 판정 승계 |
| **B45** | ⚠️ PARTIAL | `security/` 존재(2026-02 산출물) — attestation 갱신 부재. 정의 축(배포 델타): lib.rs 불변 |
| **대시보드 (docs/index.html)** | ✅ | innerHTML·document.write·eval·fetch·XHR·localStorage·외부 script src 전부 0 |
| keeper/Cargo.lock | ⚠️ 관측 | 라이브 트리 부재 10일차(11-10~) |

**블루팀 지시**:
1. **(이월, 102일째) A6 CRITICAL 수정**: lib.rs:2395 `mstb_mint` 어카운트에 `mint::authority = protocol_state` 핀 추가 — :2320 경로와 대칭화. 단일 어트리뷰트 변경, 기능 영향 없음.
2. **(이월) ☐206**: `cargo update -p openssl` 0.10.75 → 0.10.82 상향 — 업스트림 패치 타깃(0.10.80) 초과 드리프트.
3. **(신규, 위생)**: solana/Cargo.lock humantime 2.3.0·chrono 0.4.43 unmaintained(RUSTSEC-2026-0542/0543) — 즉시 위험 아님(수정버전 부재). 다음 의존성 접촉 시 교체 후보(time 계열·jiff) 검토 + 크레이트 감시 목록 태그.
4. **(신규, ☐236)**: 대시보드·향후 모든 프론트엔드에 서드파티 SaaS 스크립트(A/B 실험·분석·채팅 위젯) 도입 시 — 스크립트 인벤토리 작성 + SRI·CSP 계약 게이트, 동적 실험 스크립트(SRI 불가)는 지갑 연결 페이지에서 원천 금지. 현재 외부 스크립트 0 — 유지 조건.

**신규 CRITICAL/HIGH — 0건**(A6·A10·HERMES-H1·B83 전부 기존 캐리).

**Sources**: microstable HEAD 23c0163 (sed :2318-2322/:2393-2398/:1360-1366·hermes.rs 구조체 직독·keeper/src transfer|withdraw|move_funds 0매치·양 록 파이썬 파싱·docs/index.html 7-표면 카운트 — 2026-11-18 실측) · https://blog.reporturi.com/worlds-largest-brands-infected-with-malware-via-optimizely · https://bitquery.io/investigations/optimizely-hack · https://api.github.com/repos/rustsec/advisory-db/commits?since=2026-11-16T18:00:00Z · https://hacked.slowmist.io/en/

## 2026-11-19 — 일일 점검 (A6 day 103, 코드 103일째 불변)

**베이스라인**: HEAD `23c0163`·dirty 40건·lib.rs mtime 2026-02-28 13:21:13·161,059 bytes — 전일과 동일(재베이스라인 불필요). 창 내 코드 변동 0.

| 벡터 | 판정 | 근거(실측) |
|---|---|---|
| **A6 CRITICAL (day 103)** | ❌ 무방비 지속 | lib.rs:2320 `#[account(mut, mint::authority = protocol_state)]` vs :2395 bare `#[account(mut)]` — sed 재실증 |
| **A10 HIGH** | ❌ 지속 | burn CPI :1360-1366 `authority: ctx.accounts.user.to_account_info()` — sed 재실증 |
| **HERMES-H1 HIGH** | ❌ 지속 | hermes.rs `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) — `posted_price_account` 부재 재확인 |
| **B83 HIGH** | ⚠️ 캐리 | quinn-proto 0.11.13 (solana/Cargo.lock) |
| **☐182 / ☐205** | ⚠️ 캐리 | rustls 0.21.12+0.23.36 · tokio 1.49.0 |
| **☐206 LOW** | ⚠️ 캐리+드리프트 | openssl 0.10.75 핀 — 업스트림 0.10.82 초과 드리프트 지속(창 내 agave 0커밋 — 변동 없음) |
| **A157/A158/A164/A177 LATENT** | ⚠️ 잠복 9연창 | anchor-lang 0.31.1(양 록)·Anchor 릴리스 11-03 불변·창 내 0커밋 — A177/A178/A179 패치 미출시 |
| **RustSec unmaintained(humantime 2.3.0·chrono 0.4.43)** | ⚠️ LOW-LATENT | solana/Cargo.lock 트리 내 승계(11-18 이월). **lettre 6건(0560~0565, ≥0.11.24) 신규 — 전량 트리 밖**(양 록 0매치) |
| **신규 — A181 청산 담보-부채 비대칭 소거 (MORE Markets 11-16 $308K)** | ✅ NOT ACTIVE(구조적) | lib.rs 청산 경로 부재: `liquidat`·`seize`·`bad_debt`·`debt` 전부 0매치(인스트럭션 전수 = mint/redeem 리프 + rebalance + circuit_breaker + emergency_shutdown — 담보-부채 쌍 소거 평면 자체 없음). LATENT: CDP/청산·벌점 상환 기능 도입 시 ☐238 게이트(쌍 소거 원자성 invariant — 한쪽만 소거된 중간 상태 금지) |
| **신규 — A182 자기청산 트리거 조각-지연 회계 가격창 (K3 sBOLD 11-18 $3.43M)** | ✅ NOT ACTIVE(구조적) | MSTB 쉐어-가격 회계 부재(`share_price`·`totalAssets`·`total_assets`·`price_per_share` 전부 0매치 실측 — 민팅/상환은 오라클 가격·min_out 직접 정산) + 예치를 외부 수익 베뉴(스테이빌리티 풀 등)에 래핑하는 컴포지션 평면 부재(고정 4담보 PDA 보유) → 공격자 유발 가격창의 전제 없음. LATENT: 외부 베뉴 래핑 도입 시 ☐239 게이트(전환-지연 창에서 정산 금지) |
| **B45** | ⚠️ PARTIAL | `security/` 존재(2026-02 산출물) — attestation 갱신 부재. 정의 축(배포 델타): lib.rs 불변 |
| **대시보드 (docs/index.html)** | ✅ | innerHTML·document.write·eval·fetch·localStorage·외부 script src 전부 0 — ☐236 유지 조건 상태 |
| keeper/Cargo.lock | ⚠️ 관측 | 라이브 트리 부재 11일차(11-10~) |

**블루팀 지시**:
1. **(이월, 103일째) A6 CRITICAL 수정**: lib.rs:2395 `mstb_mint` 어카운트에 `mint::authority = protocol_state` 핀 추가 — :2320 경로와 대칭화. 단일 어트리뷰트 변경, 기능 영향 없음.
2. **(이월) ☐206**: `cargo update -p openssl` 0.10.75 → 0.10.82 상향 — 업스트림 패치 타깃(0.10.80) 초과 드리프트.
3. **(이월, 위생)**: solana/Cargo.lock humantime 2.3.0·chrono 0.4.43 unmaintained(RUSTSEC-2026-0542/0543) — 다음 의존성 접촉 시 교체 후보 검토 + 감시 목록 태그.
4. **(신규, ☐238 — 예방 계약)**: CDP·청산·벌점 상환 등 담보-부채 쌍 원장을 도입하는 모든 향후 설계에서 — 쌍 소거 원자성(단일 트랜잭션/컨텍스트에서 담보·부채 동시 소거 또는 양쪽 보존)을 설계-시점 invariant + invariant_monitor 항목으로 계약화. 근거: MORE Markets $308K(자기청산 시 담보만 소거→준비금 인출). 현재 구조적 부재 — 발화 조건 아님.
5. **(신규, ☐239 — 예방 계약)**: 예치 자산을 외부 수익 베뉴(스테이빌리티 풀·렌딩·유동성)에 라우팅/래핑하는 기능 도입 시 — 비목표 자산→목표 자산 전환 창(스왑 지연·마크-투-마켓 공백) 동안 민팅/상환 정산 금지 또는 즉시 시가 평가를 게이트로. 근거: K3 Capital sBOLD $3.43M(자기청산으로 할인 담보 유입→조각-지연 회계 저가 민팅→복원 후 상환). 현재 컴포지션 평면 부재 — 유지 조건.

**신규 CRITICAL/HIGH — 0건**(A6·A10·HERMES-H1·B83 전부 기존 캐리).

**Sources**: microstable HEAD 23c0163 (sed :2318-2322/:2393-2398/:1350-1370·hermes.rs 구조체 직독·keeper/src transfer|withdraw|move_funds 0매치·인스트럭션 전수 grep·양 록 파이썬 파싱·docs/index.html 7-표면 카운트 — 2026-11-19 실측) · https://hacked.slowmist.io/en/ (MORE Markets 11-16 행) · https://ourcryptotalk.com/news/k3-capital-sbold-exploit-3-43m-ethereum · https://dev.to/pandasecurity/more-markets-exploit-liquidation-bug-drains-308k-2hf8

## 2026-11-20 — 일일 점검 (A6 day 104, 코드 104일째 불변)

**베이스라인**: HEAD `23c0163`·dirty 40건·lib.rs mtime 2026-02-28 13:21:13·161,059 bytes — 전일과 동일(재베이스라인 불필요). 창(11-18 18:00Z~11-19 18:00Z) 내 코드 변동 0.

| 벡터 | 판정 | 근거(실측) |
|---|---|---|
| **A6 CRITICAL (day 104)** | ❌ 무방비 지속 | lib.rs:2320 `#[account(mut, mint::authority = protocol_state)]` vs :2396 bare `#[account(mut)]` — sed 재실증 |
| **A10 HIGH** | ❌ 지속 | burn CPI :1366 `authority: ctx.accounts.user.to_account_info()` — sed 재실증 |
| **HERMES-H1 HIGH** | ❌ 지속 | hermes.rs `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) — `posted_price_account` 양측 0매치 |
| **B83 HIGH** | ⚠️ 캐리 | quinn-proto 0.11.13 (solana/Cargo.lock) |
| **☐182 / ☐205** | ⚠️ 캐리 | rustls 0.21.12 + 0.23.36 · tokio 1.49.0 |
| **☐206 LOW** | ⚠️ 캐리+드리프트 | openssl 0.10.75 핀 — 업스트림 0.10.82 초과 드리프트 지속(창 내 agave openssl 변동 0) |
| **A157/A158/A164/A177 LATENT** | ⚠️ 잠복 10연창 | anchor-lang 0.31.1(양 록)·Anchor 릴리스 11-03 불변·창 내 1커밋은 비보안(#5326 rust-analyzer 진단 침묵) — A177/A178/A179 패치 미출시 |
| **RustSec — wasmtime 8건(0566~0573)·heapless 9건(0574~0582)** | ✅ 트리 밖 | 양 록 `wasmtime`·`wasmtime-environ/runtime`·`cranelift-codegen`·`wasmparser`·`heapless` **전부 0매치**(wasm-bindgen 계열만 존재 — 별개 평면). 창 내 신규 17건 전량 무영향 |
| **RustSec unmaintained(humantime 2.3.0·chrono 0.4.43)** | ⚠️ LOW-LATENT | solana/Cargo.lock 트리 내 승계(11-18 이월·수정버전 부재 위생 항목) |
| **A181 청산 담보-부채 비대칭 소거 렌즈** | ✅ NOT ACTIVE(구조적) | 청산 경로 부재 승계(`liquidat`·`seize`·`bad_debt`·`debt` 0매치). LATENT: ☐238 게이트 |
| **A182 렌즈(기전 재정의 반영)** | ✅ NOT ACTIVE(구조적) | 쉐어-가격 회계 부재 실측(`totalAssets`·`total_assets`·`share_price`·`price_per_share`·`share_value`·`exchange_rate` 전부 0) → dust-floor 무시 구간·permissionless 전환 함수(swap류) 전제 자체가 없음. LATENT: ☐239 보강 문면(전환 창 + dust floor 금지) |
| **신규 — Gonka 에포크-키 회전 렌즈** | ⚠️ 부분 방어(설계 대칭·창 부재) | `rotate_keeper_set`(:1895) = `keeper_one/keeper_two: Signer` + `require_keeper_quorum`(2-of-3·중복 서명 거부) + 2단계 확정(`pending_keeper_set` → `KEEPER_ROTATION_DELAY_SLOTS=100`). **회전 임계값 = 자금·파라미터 경로 임계값(동일 2-of-3)** → '회전 경로가 더 약한 고리' 불성립. 관찰: 지연 100슬롯 ≈ 40초(감시 창 사실상 없음)·회전 경보 훅 부재 |
| **신규 — LUKSO 복구-컨트롤러 렌즈** | ✅ NOT ACTIVE(구조적) | `controller`·`guardian`·`session_key`·`delegate`·`signer_set` 전부 0매치(계정 추상화·복구 평면 부재 — `recovery` 33매치는 `recover_circuit_breaker` 경로) |
| **B18 서명-바우처 소비 렌즈** | ✅ NOT ACTIVE 승계 | voucher/settle/withdraw_level 0매치(퍼플 11-19 실측 승계) |
| **B45** | ⚠️ PARTIAL | `security/` 존재(2026-02 산출물) — attestation 갱신 부재. 정의 축(배포 델타): lib.rs 불변 |
| **대시보드 (docs/index.html)** | ✅ | innerHTML·document.write·eval·fetch·XMLHttpRequest·localStorage·**외부(http) script src 전부 0** — ☐236 유지 조건 |
| keeper/Cargo.lock | ⚠️ 관측 | 라이브 트리 부재 12일차(11-10~) |

**블루팀 지시**:
1. **(이월, 104일째) A6 CRITICAL 수정**: lib.rs:2396 `mstb_mint` 어카운트에 `mint::authority = protocol_state` 핀 추가 — :2320 경로와 대칭화. 단일 어트리뷰트 변경, 기능 영향 없음.
2. **(이월) ☐206**: `cargo update -p openssl` 0.10.75 → 0.10.82 상향(업스트림 패치 타깃 0.10.80 초과 드리프트).
3. **(이월, 위생)**: humantime 2.3.0·chrono 0.4.43 unmaintained(RUSTSEC-2026-0542/0543) — 다음 의존성 접촉 시 교체 후보 검토 + 감시 목록 태그.
4. **(신규, 관찰→개선) `rotate_keeper_set` 감시 창**: `KEEPER_ROTATION_DELAY_SLOTS = 100`(≈40초)은 2단계 확정에도 불구하고 **인간 개입·모니터링 창이 사실상 0**이다. 권고 — ① `pending_keeper_set` 세팅 시 이벤트 로그/경보(오프체인 알림) 필수화 ② 지연을 최소 1 에포크(예: 1,000~9,000 슬롯)로 상향 검토 ③ 회전 대기 중 구 keeper 집합의 `emergency_shutdown` 우선 실행 절차 문서화. 신뢰 전제(2-of-3) 내부 문제이므로 severity는 관찰 등급.
5. **(신규, ☐242 게이트) 신뢰 앵커 회전 경로 임계값 대칭**: 향후 오라클 권한·keeper 집합·upgrade authority 등 **권한 회전 경로를 신설/변경할 때 — 회전 승인 임계값 ≥ 자금 이동 경로 임계값**을 불변식으로 계약하고, 회전 지연 하한 + 회전 이벤트 경보를 게이트로 통과시킨다. 근거: Gonka bridge(11-18, ~$1.05M — 키 등록 59초 후 인출·22M WGNK 무담보 민팅, RCA 대기). 현재 코드는 임계값 대칭(2-of-3)으로 조건 충족.
6. **(신규, ☐239 보강) dust-floor 금지**: 가격·회계 산정에서 **임계값 미만 잔액을 무시하는 구현을 금지**한다 — 무시 구간은 공격자의 무료 가치 축적 구역이며 permissionless 전환 함수가 즉시 유동화한다. 근거: A182 기전 정정(K3 sBOLD — Bitquery 온체인 97tx 실측, 트로브 청산 0회, 7,500 BOLD 이하 담보 무시 → `swap()` 유동화).
7. **(신규, ☐240 보강 권고 — B18 판정 부수)**: 정산·보상 컨트랙트가 공유 준비금을 보유하는 구조를 도입할 경우 **단일 호출 인출 상한 + 에포크 예산 + 이상 인출 자동 정지**를 런타임에 강제한다(감사 수검 ≠ 런타임 상한). 근거: B18 TimeBank(11-17, $404,540 — 단일 `withdrawLevelReward`로 준비금 79% 인출, CertiK 2026-03 감사 대상).

**신규 CRITICAL/HIGH — 0건**(A6·A10·HERMES-H1·B83 전부 기존 캐리).

**참고(오늘의 스킬 진화)**: A182 기전 재정의(자기청산 축 폐기 — Bitquery 온체인 반증) · Gonka WATCH · LUKSO 백필 회복 · 블랙 큐 2건 클리어 · RustSec 17건 전량 트리 밖.

**Sources**: microstable HEAD 23c0163 (sed :2318-2322/:2393-2398/:1350-1370·hermes.rs 구조체 직독·rotate_keeper_set :1895-1929·KEEPER_ROTATION_DELAY_SLOTS :133·양 록 파이썬 파싱·docs/index.html 7-표면 카운트 — 2026-11-19 실측) · https://bitquery.io/investigations/k3-capital-sbold-hack · https://thedefiant.io/news/security/lukso-urges-key-removal-after-universal-profile-attack · https://kucoin.com/blog/gonka-ethereum-bridge-exploit-bls-key-wgnk · https://api.github.com/repos/rustsec/advisory-db/commits?since=2026-11-18T18:00:00Z

## 2026-11-21 — 일일 점검 (A6 day 105, 코드 105일째 불변)

**베이스라인**: HEAD `23c0163`·dirty 40건·lib.rs mtime 2026-02-28 13:21:13·161,059 bytes — 전일과 동일(재베이스라인 불필요). 창(11-19 18:00Z~11-20 18:00Z) 내 코드 변동 0.

| 벡터 | 판정 | 근거(실측) |
|---|---|---|
| **A6 CRITICAL (day 105)** | ❌ 무방비 지속 | lib.rs:2320 `#[account(mut, mint::authority = protocol_state)]` vs :2396 bare `#[account(mut)]` — sed 재실증(105일 미수정) |
| **A10 HIGH** | ❌ 지속 | burn CPI :1366 `authority: ctx.accounts.user.to_account_info()` — mint 대상 계정과 burn 권한자 불일치 승계 |
| **HERMES-H1 HIGH** | ❌ 지속 | hermes.rs:61-69 `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) — `posted_price_account` 0매치 |
| **B83 HIGH** | ⚠️ 캐리 | quinn-proto 0.11.13 (solana/Cargo.lock) |
| **☐182 / ☐205** | ⚠️ 캐리 | rustls 0.21.12 + 0.23.36 · tokio 1.49.0 |
| **☐206 LOW** | ⚠️ 캐리+드리프트 | openssl 0.10.75 핀 — 창 내 agave openssl 변동 0(0.10.82 드리프트 유지) |
| **A157/A158/A164/A177/A178/A179 LATENT** | ⚠️ 잠복 11연창 | anchor-lang 0.31.1(양 록) · 창 내 Anchor 2커밋 전부 비보안(#5165 TS 필터·#5337 문서) — 패치 미출시 승계 |
| **RustSec 창 내 6건(0583~0587)** | ✅ 트리 밖 | `sad-rsa`·`tokio-rate-limit`·`pqcrypto-mlkem`·`pqcrypto-mldsa`·`wasmtime-wasi`·`wasmtime` **양 록 전부 0매치**(`heapless` 0 승계) |
| **A185 판정 백엔드 분기 렌즈(금일 신규)** | ✅ NOT ACTIVE(구조적) | 로컬 암호 검증 경로 부재 — 온체인은 런타임 서명자(`Signer`/`require_keeper_quorum`)·Pyth 수신 프로그램 `verification_level = Full`(:3244-3247)에 위임, keeper는 `Signature` 파싱만(hermes.rs:16) 후 VAA 서명 트림(:263-310)해 온체인 검증에 넘김. `pqcrypto|ml_kem|mldsa|kyber|dilithium` **0매치**. ed25519-dalek 1.0.1/curve25519-dalek 3.2.0 = 백엔드 힌트 선택이 결정적(CPU 피처 비의존). **LATENT**: wasmtime 계열 임베딩 또는 로컬 서명 검증 도입 시 ☐249 |
| **A186 통제 키 대체 렌즈(금일 신규)** | ⚠️ 부분방어 | ① keeper 인바운드 서버 **0**(`TcpListener|axum|warp|hyper|listen(` 0매치 — CLI 데몬) → 레이트리밋·IP 허용목록 평면 자체 부재(NOT ACTIVE) ② **오라클 신선도는 방어**: `publish_time <= now`(:3171) + `age <= 60s`(:3172-3173) + `posted_slot <= current_slot`(:3184) + 동적 스테일니스(:3189-3198) = 클라이언트 제공 타임스탬프를 로컬 Clock·슬롯으로 **양방향 바운드** ③ **잔여 관찰 1**: `is_allowed_pyth_write_authority`(:3209-3216)의 **자기-권한 예외**(`write_authority == pyth_price_account`) → 허용목록이 load-bearing이 아니고 실제 하중은 `owner == PYTH_RECEIVER_PROGRAM`(:3223)+discriminator(:3234)+`Full`(:3244)에 있음. 오늘은 안전, **허용목록을 신뢰 경계로 오인한 변경**(검증 레벨 완화·비-Pyth 소유 계정 핀)에서 즉시 무력화 |
| **회전·권한 평면 재검증** | ⚠️ 부분방어(변동 없음) | `rotate_keeper_set`(:1895-1929) = `EmergencyShutdown` ctx + `require_keeper_quorum`(:3380-3390 — 서로 다른 2명·keeper_set 소속) + `pending_keeper_set` 2단계(`KEEPER_ROTATION_DELAY_SLOTS=100`, :133) → 회전 임계값 = 자금 경로 임계값(대칭). 관찰 승계: 100슬롯 ≈ 40초(인간 개입 창 없음)·회전 경보 훅 부재 |
| **B45 (배포 델타)** | ❌ 무방비(승격) | `security/` **존재**(13파일·전부 2026-02-22 산출 — `program-immutability-proof.txt` 포함), `solana/security` 부재. 아티팩트 선언(`Verification Date 2026-02-22T05:05Z`·authority `None`)이 퍼플 11-20 온체인 실측으로 반증(devnet authority `Some`·최종 배포 슬롯 445171946 = **2026-02-28**, 검증일 +6일) → **검증 이후 재배포로 아티팩트 무효화·재검 훅 부재**(검출 술어 = 파일 존재) |
| **대시보드 (docs/index.html)** | ✅ | innerHTML·document.write·eval·fetch **0** · 외부 `https?://` script src **0** — ☐236 유지 조건 충족 |
| keeper/Cargo.lock | ⚠️ 관측 | 라이브 트리 부재 13일차(11-10~) |

**블루팀 지시**:
1. **(이월, 105일째) A6 CRITICAL**: lib.rs:2396 `mstb_mint`에 `mint::authority = protocol_state` 핀 추가 — :2320 경로와 대칭화. 단일 어트리뷰트, 기능 영향 없음.
2. **(이월) ☐206**: `cargo update -p openssl` 0.10.75 → 0.10.82(업스트림 드리프트 3일째).
3. **(신규, ☐248 — 통제 키 게이트)**: 외부 입력을 판정 키로 쓰는 통제를 신설·이관할 때 4항을 릴리스 게이트로 통과시킨다 — ① **키의 출처 표기**(전송계층 peer / 프로토콜 검증값 / 클라이언트 제출값) ② 클라이언트 제출값을 키로 쓰는 경우 **대체 통제(총량 상한·전역 버킷·비용 부과) 필수** ③ **증거-타입 불일치 시 무음 폴백 금지**(폴백 발생을 계측·경보) ④ **fail-open 옵션 금지**(증거 부재 = 거부). 근거: RUSTSEC-2026-0584(tonic `IpKeyExtractor`가 `x-forwarded-for` 키잉 + `SocketAddr`/`TcpConnectInfo` 타입 불일치로 무음 폴백 → 버킷 무한 분할).
4. **(신규, ☐249 — 판정 결정성 게이트)**: 검증 로직(서명·캡슐·해시·정규화)을 도입·교체할 때 ① 스펙 필수 입력검증 항목을 코드 체크리스트로 명시(수용 과다 방지) ② **스칼라/AVX2/SIMD/HW 경로별 동일 입력 동일 판정 회귀 테스트**(Wycheproof류 벡터) ③ 비정규 입력 거부 + 정상 입력 수용을 양성 테스트로 고정. 근거: RUSTSEC-2026-0585/0586(PQClean 래퍼가 FIPS 203 §7.2/§7.3·FIPS 204 Alg.8 L13 검사 생략; AVX2 경로가 무효 37/41/49 수용·정상 1건 거부 → **같은 크레이트의 AVX2 유무가 판정을 바꿈**).
5. **(신규, 관찰→개선) 오라클 write-authority 허용목록의 load-bearing 오인 방지**: `is_allowed_pyth_write_authority`(:3209-3216)의 자기-권한 예외를 문서·주석에 "devnet 예외"로만 남기지 말고, **허용목록이 단독으로 성립하지 않는다**는 사실을 계약으로 명시한다(실제 경계 = owner + discriminator + verification_level). 향후 `verification_level` 완화 또는 비-Pyth 소유 계정 핀 변경 시 **허용목록이 유일 방어선인 상태를 만들지 않는다**.
6. **(이월·퍼플 승계) 불변성 아티팩트 재발급**: ① 실측 클러스터 명기(devnet 한정 배포 사실 포함) ② program-id·authority 상태를 **온체인 loader 상태에서 직접 인용** ③ 아티팩트 해시·서명·**재검 주기(배포마다 갱신)** 기재 ④ CI에서 배포 슬롯·authority를 아티팩트와 대조하는 자동 검사 추가(퍼플 ☐246과 동일 항목 — 파일 존재 ≠ 불변성).

**신규 CRITICAL/HIGH — 0건**(A6·A10·HERMES-H1·B83 전부 기존 캐리. B45는 등급 승격이나 코드 결함이 아닌 **통제 아티팩트 결함**으로 퍼플 11-20 CRITICAL의 블랙 확인분).

**참고(오늘의 스킬 진화)**: 신규 named 2(A185 판정 백엔드 분기 · A186 통제 키 대체 — 둘 다 RustSec 검증-래퍼 어드바이저리 0584/0585/0586 파생) · RustSec 6건 전량 트리 밖 · 관측 정정 1(security/ 존재·B45 축 재고정) · 에버그린 recency 함정 1(Drift 4월) · 레드 큐 2(#5165·#5337).

**Sources**: microstable HEAD 23c0163 (sed :2316-2324/:2392-2400/:1350-1372·:3145-3207·:3209-3216/:3380-3390·:1895-1929·:133·hermes.rs:61-69·양 록 파이썬 파싱·`security/` 13파일 mtime·docs/index.html 7-표면 카운트 — 2026-11-20 실측) · https://api.github.com/repos/rustsec/advisory-db/commits?since=2026-11-19T18:00:00Z · raw.githubusercontent.com/rustsec/advisory-db/main/crates/{tokio-rate-limit,pqcrypto-mlkem,pqcrypto-mldsa,sad-rsa,wasmtime-wasi}/RUSTSEC-2026-0{583..587}.md · https://github.com/pq-crystals/dilithium/issues/113 · https://api.github.com/repos/coral-xyz/anchor/commits?since=2026-11-19T18:00:00Z

## 2026-11-22 — 일일 점검 (A6 day 106, 코드 106일째 불변)

**대상**: `microstable` HEAD `23c0163`(2026-09-13) · dirty 40 · `solana/programs/microstable/src/lib.rs` **161,059 bytes** · mtime **2026-02-28 13:21:13**(전일과 동일 — 코드 상태 신규 아님) · 양 록 핀 불변 · 창 내 `.rs/.toml/Cargo.lock` 변경 **0**.

**금일 진화분(블랙팀)**: 신규 named **A188 임계-집계 서명 권한 붕괴** — Chainflip 11-21(~$4.86M)의 TSS aggregate key 침해가 **단일 집계 서명 → `Vault.transferBatch` 1회 → 전 액체 잔액**으로 완결된 사고. 컨트랙트 직독으로 `cap`·`delay`·`allowlist` **전부 0** 실측(아래 A188 행).

| 벡터 | 판정 | 근거 |
|---|---|---|
| **A188 임계-집계 서명 권한 붕괴(금일 신규)** | ✅ NOT ACTIVE(구조적) | 프로그램에 집계/임계 서명 수용 경계 **자체가 없음**: `schnorr`·`tss`·`aggregate`·`signature_verify`·`secp256k1`·`ed25519`·`merkle`·`transfer_batch`·`verify_batch` **전부 0매치**. `batch_` 8매치 = 리밸런스 **commit-reveal 배치 윈도**(`BATCH_WINDOW_SLOTS`, :1538/:3465-3487)로 자산 전송 배치가 아님. keeper `aggregate` 10매치 = `aig::aggregate_scores`(챌린지 점수 집계 — 권한 평면 무관). 모든 가치 이동은 instruction별 `Signer` + PDA seeds + `mint::authority` 핀으로 **건별 결속**되어 "서명 1회의 권한 크기"라는 축이 성립하지 않는다. **LATENT**: 외부 브리지·TSS/MPC 서명자·집계 서명 수용·배치 전송 도입 시 즉시 활성 → ☐253 선행 |
| **A188 부수축 — A6 접점(신규 아님)** | ❌ 무방비(기존 A6) | `mstb_mint`(:2395-2396) bare `#[account(mut)]` vs :2320-2321 `#[account(mut, mint::authority = protocol_state)]` — "권한 술어가 *다른 경계*에서만 성립"의 온체인 잔존형. **A6 CRITICAL로 이미 추적 중**(금일 신규 판정 아님, day 106) |
| **A44-PyPI 하위 서브패싯(금일 강화: 설치-시점 자격증명 스윕)** | ✅ NOT ACTIVE(구조적) | 배포·툴링 평면 부재: `requirements*.txt`/`pyproject.toml`/`Pipfile` **0개**, `pip install` 참조 **0**, CI 워크플로 **`pages.yml` 단일**(빌드·릴리스 파이프라인 없음). Node 의존은 `@coral-xyz/anchor` 계열 정식 패키지, Rust는 `Cargo.lock` 고정. **LATENT**: keeper 툴링에 Python 스크립트 도입, devcontainer/CI 이미지에 무핀 `pip install` 추가 시 → ☐254 선행 |
| **A6 CRITICAL (발급권한 핀 비대칭)** | ❌ 무방비(day 106) | :2320-2321 핀 vs :2395-2396 bare 재실증(오늘도 동일 좌표). 캐리 |
| **A10 HIGH (burn CPI 권한 전달)** | ❌ 무방비(캐리) | `token::burn` CPI(:1359-1369) `authority: ctx.accounts.user` — user ATA에 대한 소각 권한을 프로그램이 대행. 캐리 |
| **HERMES-H1 HIGH (오라클 푸시 계정 결속 부재)** | ⚠️ 부분방어(캐리) | `HermesPostedUpdate`(hermes.rs:61) **7필드**, `posted_price_account` **0매치** — 게시 갱신이 대상 가격계정을 자체 필드로 지목하지 않음(온체인 write-authority 허용목록+owner+discriminator+`Full`이 실경계) |
| **A186 통제 키 대체(승계)** | ⚠️ 부분방어 | keeper 인바운드 서버 0(레이트리밋 평면 부재) · 오라클 신선도 양방향 바운드 유지 · 잔여: `is_allowed_pyth_write_authority` 자기-권한 예외 |
| **회전·권한 평면(승계 재검증)** | ⚠️ 부분방어(변동 없음) | `rotate_keeper_set`(:1895-1929) = 2-of-3 쿼럼(중복 서명 거부) + `pending_keeper_set` 2단계(`KEEPER_ROTATION_DELAY_SLOTS=100`, :133) → 회전 임계값 = 자금 경로 임계값(대칭). **A188 관점 대조**: Microstable 회전은 agg-key 단일 아티팩트가 아니라 **서명자 집합 쿼럼**으로 검증 → A188 축과 구조적으로 다름(대칭성 유지). 관찰 승계: 100슬롯 ≈ 40초·회전 경보 훅 부재 |
| **B45 (배포 델타)** | ❌ 무방비(승계) | `microstable/security/` **존재**(13파일·2026-02-22 산출), `solana/security` 부재. 퍼플 11-20 온체인 실측(devnet authority `Some`·최종 배포 02-28 = 검증일 +6일)으로 아티팩트 무효화·재검 훅 부재 |
| **의존성 캐리** | ⚠️ 관측 | quinn-proto **0.11.13**(B83 HIGH) · rustls **0.21.12+0.23.36**(☐182) · tokio **1.49.0**(☐205) · openssl **0.10.75**(☐206 LOW — 업스트림 최신 대비 드리프트 지속) · anchor-lang **0.31.1**(A157/158/164/177 잠복, **A177/A178/A179 패치 미출시 12연창** — 릴리스 11-03 불변) · RustSec 창 내 `ruma-identifiers-validation` **양 록 0매치**(트리 밖) |
| **대시보드 (docs/index.html)** | ✅ | innerHTML·document.write·eval·fetch **0** · 외부 `https?://` script src **0**(☐236 유지) |
| keeper/Cargo.lock | ⚠️ 관측 | 라이브 트리 부재 승계 |

**블루팀 지시**:
1. **(이월, 106일째 — 최우선) A6 CRITICAL**: `lib.rs:2396` `mstb_mint`에 `mint::authority = protocol_state` 핀 추가 — :2320 경로와 대칭화. 단일 어트리뷰트·기능 영향 없음. **106일 무수정은 "감사 통과"가 아니라 미착수**로 기록한다.
2. **(이월) ☐206**: `cargo update -p openssl` 0.10.75 → 업스트림 최신(0.10.82 이상). 드리프트 매일 누적 중.
3. **(신규, ☐253 — 집계 서명·외부 서명자 도입 게이트)**: TSS/MPC·브리지 서명자·집계 서명 수용 경로를 **설계 단계에서만** 통과시키는 4항 — ① 자금 경로의 **실효 임계값을 문서화**(집계 서명 1개가 승인 가능한 최대 가치 = 온체인 상수) ② **1회 유출 상한**(자산별·일별) 온체인 강제 ③ 전액-유출 규모는 **timelock + 거부권 창** 경유 ④ 수취인 **화이트리스트/승인 해시 결속**. 근거: Chainflip `Vault.transferBatch`에 cap·delay·allowlist **전부 0** → 유효 서명 1개 = 전 볼트.
4. **(신규, ☐254 — 빌드/설치-시점 자격증명 유출 게이트)**: ① CI·devcontainer·keeper 툴링에 Python/Node 의존 추가 시 **버전 핀 + 해시 고정**(`pip install pkg` 무핀 금지) ② 설치 훅(`postinstall`/`setup.py`)이 **자격증명 저장소(≈`~/.config/solana/id.json`, `~/.aws/`, `.env`)를 읽으면서 동시에 네트워크 호출**하는 조합을 릴리스 게이트로 차단 ③ keeper 운영 키를 빌드 머신의 기본 경로에 두지 않는다(전용 경로·권한 600). 근거: PyPI `solana-utils-terminalmoney1`(2026-11-18, risk 90/100 — "credential access next to a network call in install-time code").
5. **(관찰 승계) A188을 "브리지 한정" 이슈로 축소 해석하지 말 것**: 온체인 권한 술어가 **단일 아티팩트**(하나의 서명·하나의 키·하나의 백엔드)로 임의 가치를 승인하는 모든 경로가 같은 축이다. 향후 수탁·오라클 푸시·크로스체인 어댑터 설계 리뷰에서 "서명 1회당 최대 가치"를 필수 항목으로 넣는다.

**신규 코드 레벨 CRITICAL/HIGH — 0건**(A6·A10·HERMES-H1·B83 전부 기존 캐리, B45는 통제 아티팩트 결함 승계).

**Sources**: microstable 실측 — `git log -1`(23c0163)·`git status --short|wc -l`(40)·`stat`(161,059B/2026-02-28 13:21:13)·`sed -n '2318,2322p;2393,2398p;1350,1370p'`·A188 grep 9종(프로그램)·keeper `aggregate|batch` 문맥 열람·양 록 Python 정규식 파싱(quinn-proto 0.11.13·rustls 0.21.12+0.23.36·tokio 1.49.0·openssl 0.10.75·anchor-lang 0.31.1·ruma-identifiers-validation 0)·`find`(requirements/pyproject/pip 0)·`.github/workflows`(pages.yml 단일)·`docs/index.html` 4표면 카운트 — 2026-11-21 18:1xZ 기준. 벡터 근거 = https://hacked.slowmist.io/en/ (11-21 Chainflip 행) · https://cryptobriefing.com/chainflip-exploit-4-86-million-tornado-cash (2026-11-21T12:16:29Z) · https://raw.githubusercontent.com/chainflip-io/chainflip-eth-contracts/master/contracts/Vault.sol · .../KeyManager.sol · .../AggKeyNonceConsumer.sol · https://www.ox.security/ox-radar/pypi/solana-utils-terminalmoney1 (2026-11-18) · https://pypi.org/pypi/solana-utils-terminalmoney1/json (404=takedown) · https://api.github.com/repos/rustsec/advisory-db/commits/4a4f122557


## 2026-11-26 — 일일 점검 (A6 day 110, 코드 110일째 불변)

**대상**: `microstable` HEAD `23c0163`(2026-09-13) · dirty 40 · `solana/programs/microstable/src/lib.rs` **161,059 bytes** · mtime **2026-02-28 13:21:13**(전일과 동일 — 신규 코드 상태 아님) · 양 록 핀 불변 · 창 내 `.rs/.toml/Cargo.lock` 변경 **0**.

**금일 진화분(블랙팀)**: 신규 named **B123 피어-도달 술어 ⊂ 권한 술어**(Chainflip 공식 RCA Part 1 — 등록만 한 검증인이 P2P 도달 → 서드파티 네트워킹 라이브러리 RCE → 키 셰어 수확, $12.6M) · **B124 반올림-영 다리 → 회계 갱신 조건 스킵**(Biswap 11-25, ~$51K, 팬텀 유동성) · Anchor 창 내 보안 수정 3건(#5364 · #5365 · #5296). **11-25 미회수 백로그**(조사 완료·기입 0) 중 B123 승격 + 워치독 MEDIUM 회수.

| 벡터 | 판정 | 근거 |
|---|---|---|
| **B123 피어-도달 ⊂ 권한 (금일 신규)** | ✅ NOT ACTIVE(구조적) | 온체인 프로그램에 **피어·네트워크 평면 자체가 없음**: keeper 인바운드 서버 **0**(`TcpListener`·`axum`·`warp`·`tungstenite` 전량 0매치) · 프로그램은 instruction 단위 인가(서명자·PDA seeds·`mint::authority`)로만 도달. 즉 "권한 술어 미충족 주체의 도달면"이 정의되지 않는다. **LATENT**: keeper에 SSA/gossip·P2P 전파·RPC 서버·플러그인 로더 도입 시 즉시 활성(도달면 코드가 권한자와 같아지는 순간 t→1 붕괴) → ☐272 선행 |
| **B124 영-다리 회계 스킵 (금일 신규)** | ✅ NOT ACTIVE(구조적) | AMM·풀·포지션 개념 부재 + **0-금액 경로가 전부 함수 선두 조기 반환**: `:3700` `enforce_slot_flow_limit`(amount==0 → `Ok(())`) · `:3719` `check_tx_flow_limit` · `:3861` `mint_mstb_to` · `:3910`(민트 대칭) — **회계 갱신·파괴적 변이 모두 조기 반환 뒤에만 존재** → "갱신은 조건부·변이는 무조건"의 스코프 불일치 **0**. 소각 경로 `token::burn`은 0-금액에서 CPI 자체가 no-op이며 프로그램 회계(`checked_sub` :1374)는 그 앞에서 실행. **LATENT**: 유동성 풀·LP 포지션·부분 인출(burn) 구조 도입 시 |
| **A6 CRITICAL (발급권한 핀 비대칭)** | ❌ 무방비(**day 110**) | `:2320-2321` `#[account(mut, mint::authority = protocol_state)]` 핀 vs `:2395-2396` `mstb_mint` **bare `#[account(mut)]`** 재실증(오늘도 동일 좌표). **금일 강화**: Anchor #5364가 같은 결함 클래스의 프레임워크 층 실증 — `AccountLoader::load`/`load_mut`은 discriminator는 재검사하고 **owner는 재검사하지 않음**(`Account::reload`·`LazyAccount::unload`는 재검사) → 판별 질문을 **"소유자·권한 검사가 모든 로드 경로에 있는가, 최초 로드에만 있는가"**로 확장 |
| **A10 HIGH (burn CPI 권한 대행)** | ❌ 무방비(캐리) | `token::burn` CPI(:1359-1369) `authority: ctx.accounts.user` — user ATA 소각 권한을 프로그램이 대행. 캐리 |
| **HERMES-H1 HIGH (오라클 푸시 계정 결속 부재)** | ⚠️ 부분방어(캐리) | `HermesPostedUpdate`(hermes.rs:61) **7필드** · `posted_price_account` 0매치. 실경계 = write-authority 허용목록 + owner + discriminator + `Full` |
| **B45 (배포 델타·불변성 아티팩트)** | ❌ 무방비(승계 + **사유 2건 추가**) | (기존) 퍼플 11-20 온체인 반증 — devnet upgrade authority `Some`·최종 배포 slot 445171946 = 2026-02-28(선언 검증일 02-22 **+6일**) → 아티팩트 무효. **(신규 1) 아티팩트에 관측 결과가 없다**: `security/program-immutability-proof.txt`(536B)는 Program ID·검증일·절차("Confirm `upgrade_authority_address = None`")·명령(`solana program show --output json …`)만 있고 **실제 관측값·ProgramData 주소·슬롯·해시가 기재되지 않음** = 증거가 아니라 **주장**. **(신규 2) 도구 평면**: Anchor #5296(머지 11-25) — `anchor program set-upgrade-authority --final --new-upgrade-authority <pk>`가 **"Making program immutable"을 출력하고 실제로는 권한을 새 pubkey로 이전**("print branch checks `make_final` first, but the instruction is built from `new_upgrade_authority` as passed"). 불변성 **선언**을 생성하는 도구가 불변성 **효과**와 분리되어 있었다 → §"상태 재독"이 유일한 신뢰 경로 |
| **#5365 AccountLoader 별칭 ↔ A42** | ✅ NOT ACTIVE(버전) | `AccountLoader`·`zero_copy`·`dup` **전량 0매치**(`anchor-lang 0.31.1`) · exit 직렬화는 `Account<T>::exit` 네이티브 경로. LATENT: 로더 도입 시 |
| **RustSec 창 내 2건** | ✅ 트리 밖 | `RUSTSEC-2026-0599` xmloxide(`max_depth`가 **DTD content-model 중첩을 제한하지 않음** → 스택 오버플로, 0.4.4 수정) **양 록 0** · `RUSTSEC-2026-0600` kube-client(`openssl-tls`가 **OpenSSL 기본 CA 저장소를 신뢰 기반에 상속** → 베어러 토큰 노출) **양 록 0**(`kube` 0) |
| **의존성 캐리(금일 재실측)** | ⚠️ 관측 | Python 정규식 양 록 파싱 — 루트 `Cargo.lock` **261패키지**(anchor-lang 0.31.1만 추적 대상; 네트워크 스택 부재) · `solana/Cargo.lock` **663패키지**: quinn-proto **0.11.13**(B83 HIGH) · rustls **0.21.12 + 0.23.36**(☐182) · tokio **1.49.0**(☐205) · openssl **0.10.75**(☐206 LOW — 업스트림 0.10.82 대비 드리프트 지속) · anchor-lang **0.31.1**(A157/158/164/177 잠복 · **Anchor 릴리스 창 내 0** = 0.32.3/0.31.3/0.30.4 11-03 → **패치 미출시 16연창**, #5364·#5365·#5296 신규 편입) · solana-client **2.3.13** |
| **대시보드 (docs/index.html)** | ✅ | 30,438B · `innerHTML`·`document.write`·`eval(`·`fetch(` **각 0** · 외부 `https?://` script src **0**(로컬 `./vendor/solana-web3-1.95.3.iife.min.js`·`./app.js` 2개만) |
| **워치독 에스컬레이션 배선 (11-25 백로그 회수)** | ⚠️ MEDIUM(운영·LATENT) | ① 경보 송신 **기본 off** — `send_watchdog_alert_tx: false`(config.rs:263 · 생성자 :355·:730 통과) ② **degraded 모드가 강제 off**(main.rs:857 `safe_cfg.send_watchdog_alert_tx = false` — 주석은 "auto_emergency_shutdown stays enabled"이나 **경보는 꺼진다**) ③ 경보 메모가 **키퍼 자기 키 단일 서명**(watchdog.rs:229-236 — `keeper_quorum_for_protocol`이 k1 1명만 반환·`&[k1]`) ④ `process::exit` **0매치** = 차단 능력 없음 → 기본 출력은 **피관측 프로세스 자기 로그**뿐. Chainflip 11-21 "06:49 경보 → 무인 채널·자동 에스컬레이션 미배선 → 07:41 사람이 발견"의 **구조적 동형**(퍼플 PT-ARCH-1125-01 '관측자 독립성 3중 결여'와 독립 교차 확인). 자금 손실 경로 아님 → MEDIUM |

**블루팀 지시**:
1. **(이월, 110일째 — 최우선) A6 CRITICAL**: `lib.rs:2396` `mstb_mint`에 `mint::authority = protocol_state` 핀 추가 — `:2320` 경로와 대칭화. 단일 어트리뷰트·기능 영향 없음. **110일 무수정은 "감사 통과"가 아니라 미착수**로 기록한다.
2. **(이월) ☐206**: `cargo update -p openssl` 0.10.75 → 업스트림 최신(0.10.82+). 드리프트 매일 누적.
3. **(신규 ☐272 — 피어·도달면 게이트, B123)**: keeper·프로그램에 **네트워크 도달면**(P2P·gossip·RPC 서버·플러그인/로더·원격 설정)을 추가할 때 4항 — ① 도달 술어를 **권한 술어와 분리해 문서화**하고, 도달면 코드를 권한자와 **다른 프로세스·다른 권한**으로 격리 ② 도달면의 **서드파티 의존을 SBOM으로 고정**하고 메모리-안전 결함 패치 SLA를 정한다(동일 스택 n대 = t→1) ③ 키 셰어에 **단일 프로세스 메모리 상주 금지**(HSM·별도 프로세스·기기) ④ 피어 목록 변경을 **감시 이벤트**로 승격(등록·수락·제거).
4. **(신규 ☐271 — 영-다리 회계 게이트, B124)**: 상태 변경 함수마다 — ① 파괴적 변이(삭제·소각·종료)와 회계 갱신(잔량·누적치)이 **같은 조건 블록**에 있는지 확인 ② **0-금액·0-다리·전량 반올림** 입력에 불변식 단언(`after == before - removed`) ③ 반복 호출 누적 테스트(삭제 후 잔량 0) ④ 조건식이 아니라 **조건의 범위**를 리뷰 항목으로.
5. **(신규 MEDIUM — 워치독)**: `send_watchdog_alert_tx` 기본값을 **true로** 두거나, false 유지 시 **외부 데드맨 훅**(별 프로세스·별 호스트가 키퍼 생존·경보 부재를 감시)을 배선한다. degraded 모드에서 경보까지 끄는 것은 "읽기 전용"과 무관 — `auto_emergency_shutdown`처럼 **경보는 유지**해야 한다. 경보 서명은 단일 키퍼 키가 아니라 **2-of-3 쿼럼 또는 프로토콜 키**로.
6. **(B45 재발급)**: `program-immutability-proof.txt`를 **관측 결과 포함** 형태로 재발급 — ProgramData 주소·`upgrade_authority_address` 값·최종 배포 슬롯·`solana program show` 원문 JSON 해시를 파일에 기록하고, 재검 훅(배포 시 자동 재생성·diff)을 붙인다. "Confirm"만 적힌 아티팩트는 증거가 아니다.

**신규 코드 레벨 CRITICAL/HIGH — 0건**(A6·A10·HERMES-H1·B83 전부 기존 캐리 · 신규는 MEDIUM 1건[워치독]과 B45 사유 2건 추가).

**Sources**: microstable 실측(2026-11-25T18:0xZ) — `git log -1`(23c0163)·`git status --short|wc -l`(40)·`stat`(161,059B / 2026-02-28 13:21:13)·`sed -n '2318,2322p;2393,2398p;1350,1372p;3694,3726p;3855,3868p;3905,3916p'`·`grep AccountLoader|zero_copy|dup|TcpListener|axum|warp|tungstenite|process::exit`(전량 0)·`cat security/program-immutability-proof.txt`(536B 전문)·`ls -la security/`(13항목·2026-02-22)·`wc -c docs/index.html`(30,438B)·`grep -o -F innerHTML|document.write|eval(|fetch(`(각 0)·script src 2(로컬)·양 록 Python 정규식 파싱(루트 261 / solana 663패키지; quinn-proto 0.11.13·rustls 0.21.12+0.23.36·tokio 1.49.0·openssl 0.10.75·anchor-lang 0.31.1·solana-client 2.3.13)·`sed -n '255,270p' config.rs`·`sed -n '845,865p' main.rs`·`sed -n '211,245p' watchdog.rs`. 벡터 근거 = https://chainflip.io/blog/incident-report-vault-exploit-21-november-2026-part-1 · https://hacked.slowmist.io/en/ (11-25 Biswap 행) · https://github.com/coral-xyz/anchor/pull/5364 · /5365 · /5296 · https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/xmloxide/RUSTSEC-2026-0599.md · …/kube-client/RUSTSEC-2026-0600.md

## 2026-11-27 — 일일 점검 (A6 day 111, 코드 111일째 불변)

**코드 상태(실측)**: HEAD `23c0163` · dirty 40 · `solana/programs/microstable/src/lib.rs` **161,059B / mtime 2026-02-28 13:21:13** — 11-26과 동일 → 모든 캐리 판정 승계 정당. `microstable/security/` 존재(**11항목**, `ls | wc -l` 기준) · `solana/security` 부재.
> **관측 정정**: 11-26 findings는 같은 디렉터리를 "13항목"으로 기재 — 이는 `ls -la`(도트 엔트리 포함) 계수 차이로 보이며 실체는 **11개 파일**이다. B45 판정 축(배포 델타)에는 영향 없음.

| 벡터 | 판정 | 근거(실측 좌표) |
|---|---|---|
| **A6 CRITICAL** — mint authority 미핀 비대칭 | ❌ **day 111** | :2320 `#[account(mut, mint::authority = protocol_state)] pub mstb_mint` ↔ :2395 `#[account(mut)] pub mstb_mint` (동일 타입·상이 제약). 111일째 무수정 |
| **A10 HIGH** — redeem burn CPI 권한 | ❌ 지속 | :1352-1369 `token::burn(CpiContext::new(..., Burn { mint, from: user_mstb_ata, authority: ctx.accounts.user }))` — authority가 ATA 소유자 |
| **HERMES-H1 HIGH** — 오라클 업데이트 계정 미핀 | ❌ 지속 | `keeper/src/hermes.rs:61-69` `HermesPostedUpdate` **7필드**(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature), `posted_price_account` 부재 |
| **B83 HIGH** — quinn-proto 0.11.13 | ❌ 핀 불변 | 양 록 파싱: solana/Cargo.lock 0.11.13 |
| **☐182** rustls 0.21.12 + 0.23.36 | ❌ 핀 불변 | solana/Cargo.lock 양 계열 동시 존재 |
| **☐205** tokio 1.49.0 | ❌ 핀 불변 | solana/Cargo.lock |
| **☐206** openssl 0.10.75 (LOW) | ❌ 핀 불변 | agave 상류는 0.10.82 도달(11-16) — 패치 목표 0.10.80 이미 초과, 드리프트 지속 |
| **A157/A158/A164/A177** anchor-lang 0.31.1 잠복 | ⚠️ 잠복 | 릴리스 v0.32.3/v0.31.3/v0.30.4 = **2026-11-03 불변** → **패치 미출시 17연창**. 창 내 anchor 커밋 0 |
| **B45** 불변성 아티팩트 | ❌ | 축 = **배포 델타**. `security/program-immutability-proof.txt`(536B)는 Program ID·검증일·절차·명령만 기재, **관측값(ProgramData 주소·슬롯·해시) 없음** = 증거가 아니라 주장. 재검 훅 부재 |
| **☐278 (신규) 벌칙-귀속 평면** — 검증 실패→벌칙 결속 | ⚠️ **PARTIAL** (신규 MEDIUM) | `slash_agent` :574-632 — 방어: 쿼럼 2-of-3(:580)·treasury 핀(:585)·100슬롯 쿨다운(:597, 상수 :138)·`capped_slash_amount` 50% 상한(:4153-4155)·escrow 소유자 일치(:601). 결여: (a) `reason: [u8;32]` → `let _ = reason;`(:631) **폐기** (b) 슬래시를 관측된 실패에 묶는 require **0** (c) `emit!` **0**. 상태: `Slashed`(:630)를 구별해 읽는 코드 0(독자 :482/:506/:534/:559/:4165) · 자금 경로 열림(자기 deregister :474-489가 `≠Deregistered`만 요구) → **영구 잠김 아님** |
| **B123 / B124** (11-26 named) | ✅ NOT ACTIVE (구조적) 승계 | 코드 불변(mtime 02-28) → 11-26 직독 판정 승계 |
| **RUSTSEC-2024-0362** (alloy-json-abi) | ✅ 트리 밖 | alloy·alloy-json-abi **양 록 0매치** |
| **Dashboard** (`docs/index.html`) | ✅ 방어 | innerHTML 0 · document.write 0 · eval( 0 · 외부 `<script src="https://` 0 |
| **회전/권한 평면** | ⚠️ 관찰 유지 | `rotate_keeper_set` :1895-1929 = 2-of-3 쿼럼 + 2단계(`pending` → `KEEPER_ROTATION_DELAY_SLOTS=100`) — 회전 임계값 == 자금 임계값(비대칭 없음), 잔여: 100슬롯(≈40초) 감시창·회전 경보 훅 부재 |

**신규 CRITICAL/HIGH: 0** · 신규 MEDIUM: **1**(☐278 — 슬래시 근거 폐기·트리거 비결속·이벤트 0)

### 블루팀 지시 (즉시 수정 권고)

1. **[MEDIUM·최우선] 슬래시 사유 영속 + 이벤트 발행** — `slash_agent`(:574)의 `let _ = reason;`(:631)을 제거하고 `AgentRecord`에 `last_slash_reason: [u8;32]`·`last_slash_slot: u64`를 추가 저장, `emit!(AgentSlashed { agent, amount, reason, slot })` 추가. 현재는 온체인에 **"왜"가 남지 않아** 오작동·키 탈취 슬래시를 사후에 복원할 수 없다.
2. **[MEDIUM] 슬래시를 관측된 위반에 결속** — `slash_agent`에 최소 1개의 증거 조건을 추가: 예) `require!(record.missed_report_count >= MAX_MISSED \|\| circuit_breaker.tripped == true, ErrorCode::NoObservedViolation)`. 현재 페널티 술어는 **keeper 2인의 서명 그 자체**이며, 100슬롯 간격·회당 50% 상한 덕에 4회 호출로 스테이크 93.75%까지 소거 가능(에이전트가 40초 내 자기 deregister로 회피해야만 중단).
3. **[LOW] `Slashed` 상태에 의미 부여 또는 제거** — 현재 `AgentStatus::Slashed`는 `Active` 게이트를 닫는 것 외 고유 효과가 없다(구별 독자 0). 재등록 경로(`register_agent`)에서 `== Slashed`를 명시적으로 거부/별도 쿨다운 부여하거나, 상태를 없애고 `stake`·사유 필드로 대체할 것.
4. **[관측] 슬래시 감시 배선** — 이벤트 부재 상태에서는 스테이크/레코드 diff 폴링이 유일한 탐지 수단이다. 2)의 이벤트 추가 전까지 keeper·모니터가 `agent_escrow` lamports 변화를 폴링하도록 명시하고, 추가 후에는 이벤트 구독으로 전환.
5. **[캐리·111일째] A6 CRITICAL** — :2395 `mstb_mint`에 :2320과 동일한 `mint::authority = protocol_state` 제약을 적용(또는 의도된 자유 슬롯이면 주석+`#[account(mut)]` 사유 명문화). 111일 미수정.
6. **[캐리] 의존성 게이트 입력 교차확인** — `patched` 하한을 신뢰 경계로 쓰지 말 것(RUSTSEC-2024-0362가 `>=0.7.7`→`>=0.8.0`으로 2년 만에 정정됨). ☐206 openssl 0.10.75 → 0.10.80 목표는 이미 상류(0.10.82)에 뒤처짐.

**Sources**: https://github.com/anza-xyz/agave/commit/8c20586c9f (#16906) · https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/alloy-json-abi/RUSTSEC-2024-0362.md · https://hacked.slowmist.io/en/ · https://rekt.news/ · https://www.rektradar.xyz/web3-daily-exploits-26-nov-2026-quiet-window-no-new-scored/ · https://api.github.com/repos/coral-xyz/anchor/releases

## 2026-11-28 — 일일 점검 (A6 day 112, 코드 112일째 불변)

**기준 상태**: `microstable` HEAD `23c0163` · dirty 40 · `solana/programs/microstable/src/lib.rs` mtime **2026-02-28 13:21:13** · 161,059B — 직전 배치와 **동일**(재베이스라인 불요). 코드-레벨 CRITICAL/HIGH **신규 0**, 신규 MEDIUM **1**(키 무결성 핀의 기준점), 신규 하위평면 판정 2(wsts 조정자 ✅NOT ACTIVE · dryoc 키쌍 ⚠️PARTIAL), 로그 평면 ⚠️PARTIAL.

| 벡터 | 판정 | 근거(실측 좌표) |
|---|---|---|
| **B125 (신규) 업그레이드 권한 = 자금 경로** | ❌ 무방비 | lib.rs 내 `upgrade_authority`·`bpf_loader_upgradeable`·`set_authority` **0매치** = 업그레이드 통제가 온체인 코드 평면에 없음(CLI/배포자 키 단독). devnet `upgrade_authority=Some`, last deploy slot 445171946(2026-02-28). PDA 소유 자금은 교체된 프로그램이 서명 권한 상속 → Atoshi형 "교체+전액 인출" 원자 실행 가능. 타임락·2단계 거버넌스 부재. |
| **B45 배포-델타 증거** | ❌ 유지 | `security/program-immutability-proof.txt` **536B** — Program ID·검증일·절차·명령만, **관측값 없음(증거 아닌 주장)**. devnet authority `Some`·last deploy slot이 2026-02-28(주장 검증일 02-22 +6일) → artifact 무효, 재검증 훅은 파일 존재 조건 → 온체인 술어 결속 필요. |
| **A6 (CRITICAL, black origin)** | ⚠️ 비대칭 유지 | `:2320` `#[account(mut, mint::authority = protocol_state)]` 핀 ↔ `:2395` `#[account(mut)]` **bare**(대칭 mint에 authority 제약 없음). day **112**. |
| **A10 (HIGH)** | ⚠️ 유지 | `:1353-1369` `token::burn` CPI의 `authority: ctx.accounts.user` — 사용자 ATA 경로만 검증, CPI 권한 주체는 호출자 서명. |
| **HERMES-H1 (HIGH)** | ⚠️ 유지 | `keeper/src/hermes.rs:61-69` `HermesPostedUpdate` **7필드**(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) — `posted_price_account` 부재 → 오라클 계정 결속 없음. |
| **☐278 벌칙-귀속 평면 (MEDIUM)** | ⚠️ 유지 | `slash_agent` `:631` **`let _ = reason;`**(사유 폐기) · `capped_slash_amount :4153-4156`(50% 상한) · `:585` treasury 핀 · `:580` 2-of-3 · `AGENT_SLASH_COOLDOWN_SLOTS=100`. 슬래시↔관측 실패 결속 require **0**, `emit!` **0**. (11-27 기각 유지: `deregister_agent :474-489`가 `≠Deregistered`만 요구 → Slashed→Deregistered 전이 가능, **자금 잠김 아님**.) |
| **wsts 0601 — 조정자 집계 입력 무검증** | ✅ NOT ACTIVE(구조적) | `require_keeper_quorum :3380-3390` = **개별 멤버십 검증 2회 + 중복 서명 거부**(`signer_a != signer_b`) — 집계 공개키 계산 자체가 없음 → "조정자가 커밋먼트 저장 후 집계" 구조 부재. LATENT: FROST/임계서명 도입 시 ☐284 적용. |
| **dryoc 0602 — 키쌍 내장 공개키 불일치** | ⚠️ PARTIAL → **신규 MEDIUM** | 로드 경로 `utils.rs:432-440` `read_keypair`(바이트 그대로 수용, **seed→pubkey 재유도 일치 검증 없음**) · 핀 `:673-685` 다이제스트 = `hash(kp.to_bytes())`(**로드된 64바이트 기준**) · 검증 `:698-717` 핀 대조만. 파일 단계에서 내장 공개키가 바뀐 채 로드되면 **핀도 그 값으로 설정**되어 통과 — 무결성 핀이 "로드 이후 변조"만 잡고 "로드 이전 변조"는 못 잡는다. 전제=키파일 쓰기 권한(로컬 침해) → 로컬 MEDIUM. |
| **dryoc 0603 — X25519 저차점** | ✅ NOT ACTIVE | keeper/wire에 X25519 키교환 코드 없음(dryoc·x25519 의존 **양 록 0매치**) — ☐284로 예방 항목화. |
| **agave #16909 — 로그 제어문자 주입** | ⚠️ PARTIAL | keeper `format!` **81곳**, 제어문자 이스케이프 헬퍼 **0매치**(`\x1b`·`\x00-\x1f` 검색 0). 보간 필드는 대부분 설정/API 유래(`{symbol}`·`{name}`)이고 응답 본문은 수치 필드(`body.price`) — **온체인 유래 문자열의 로그 직접 유입은 미확인**. 대시보드 HTML 렌더는 안전(`innerHTML` 0). |
| **Dashboard** | ✅ | `docs/index.html`: `innerHTML` 0 · `document.write` 0 · `eval(` 0 · `fetch(` 0 · **외부 `script src` 0**(로컬 2개) — XSS/외부 스크립트 주입면 없음. |
| **록 핀 (양 록)** | ☐ 유지 | quinn-proto **0.11.13**(B83 HIGH) · rustls **0.21.12 + 0.23.36**(☐182) · tokio **1.49.0**(☐205) · openssl **0.10.75**(☐206 LOW · 업스트림 0.10.82 대비 drift 지속) · anchor-lang **0.31.1**(A157/A158/A164/A177 latent) · solana-program 2.3.0 · **wsts·dryoc 0매치 = 트리 밖**. |

**블루팀 지시 (우선순위 순)**
1. **[B125·B45 · 최우선] 업그레이드 권한을 온체인 술어로 결속하라.** (a) `solana program show --output json`의 `upgradeAuthority`·`lastDeploySlot`·`programDataAddress`를 `security/program-immutability-proof.txt`에 **값으로** 기재(현재 536B는 절차·명령만 있어 증거력 0). (b) 재검증 훅을 "파일 존재"가 아니라 **`upgrade_authority_address == None`(또는 multisig+timelock 거버넌스 pubkey 일치)** 술어로 교체. (c) 최종 배포는 authority를 None으로 굽거나, SPL Governance/자체 timelock 프로그램으로 이전 — 프록시 타임락이 있는 EVM과 달리 Solana는 **배포 1회로 전 자금 경로가 교체**된다.
2. **[신규 MEDIUM] 키 무결성 핀의 기준점을 독립 유도값으로 바꿔라.** `utils.rs:432-440` 로드 직후 `Keypair::from_seed(kp.secret().as_bytes())`로 **공개키 재유도 후 `kp.pubkey()`와 일치 require**(불일치 시 로드 거부), `pin_keypair_integrity :673-685` 다이제스트에 재유도 공개키를 포함. 이렇게 해야 "로드 이전 파일 변조"까지 잡힌다(dryoc 0602 축).
3. **[로그 평면] keeper 로그에 제어문자 이스케이프 헬퍼를 추가하라.** `[\x00-\x1f\x7f-\x9f]` 이스케이프/제거를 `format!` 직전 공통 함수로 적용(81개 지점 중 외부 유래 문자열: symbol·name·API 응답문). 대시보드는 현 상태 유지(`innerHTML` 0).
4. **[☐278] `slash_agent`의 `let _ = reason;` 제거**: 사유를 이벤트로 발행(`emit!(AgentSlashed{reason_code, observed_failure_count})`)하고, 슬래시 실행에 **관측된 실패 증거**를 require로 결속. 그렇지 않으면 2-of-3 쿼럼이 서 있어도 사유 없는 벌칙 평면은 감사 불가.
5. **[캐리] A6 `:2395` 대칭 mint에 `mint::authority = protocol_state` 제약 추가 · A10 burn CPI의 권한 주체를 프로그램 PDA로 고정 · HERMES-H1 `posted_price_account` 필드 추가** — 3건 모두 코드 변경 0(112일)으로 미해소.

**Sources**: 로컬 `microstable/solana/programs/microstable/src/lib.rs`(:580·:631·:1353-1369·:2320·:2395·:3380-3390·:4153-4156) · `microstable/solana/keeper/src/{utils.rs:432-440,673-717 · hermes.rs:61-69 · price_feed.rs · wire.rs}` · `microstable/docs/index.html` · 양 `Cargo.lock` · https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/wsts/RUSTSEC-2026-0601.md · .../dryoc/RUSTSEC-2026-0602.md · .../dryoc/RUSTSEC-2026-0603.md · https://api.github.com/repos/anza-xyz/agave/commits/d1685ab0 · https://altcoinreporter.com/atoshi-router-upgrade-201m-atos-blockaid-compromised-key/ · https://chainflip.io/blog/incident-report-vault-exploit-21-november-2026-part-2

## 2026-11-29 — 일일 점검 (A6 day 113, 코드 113일째 불변)

창 2026-11-27T18:00Z → 2026-11-28T18:00Z · HEAD `23c0163` · dirty 40 · `lib.rs` 161,059B / 4,669행 / mtime 2026-02-28 13:21:13 **불변**(캐리 전건 재실측).

| 벡터 | 판정 | 근거 (직독) |
|---|---|---|
| **A6 CRITICAL — 대칭 mint의 권한 제약 비대칭** | ❌ **미해소 (day 113)** | `:2320-2321` `#[account(mut, mint::authority = protocol_state)]` ↔ `:2395-2396` bare `#[account(mut)]`. 동일 파일 안에서 같은 종류 민트에 다른 제약. |
| **A10 HIGH — burn CPI 권한 주체** | ❌ **미해소** | `:1360-1369` `token::burn(... authority: ctx.accounts.user)`. ATA 기대값 검사(`:1350-1358`, `require_keys_eq!`)는 있으나 권한은 사용자 서명. |
| **HERMES-H1 HIGH — 오라클 업데이트 필드 결손** | ❌ **미해소** | `keeper/src/hermes.rs:61-69` `HermesPostedUpdate` **7필드**, `posted_price_account` 없음 → 게시 가격 계정과 갱신의 결속이 서명 밖. |
| **B45 — 불변성 증거·재검사 훅** | ❌ 유지 + **관측 정정** | 아티팩트(536B)는 여전히 **값이 아닌 절차**. **정정**: "재검사 훅 부재"는 오류 — `utils.rs:896-928 verify_upgrade_authority_immutable`(`None` 통과 / 허용목록 소속이면 **`warn!` 후 통과** / 그 외 `Err`)이 `main.rs:168-169`에, 보조 RPC는 `:178-179`에 배선. 단 **기동 1회**·**신원만**. |
| **PT-ARCH-1129-01 (신규) — 권한 핀 ≠ 바이트 핀** | ⚠️ **MEDIUM (LATENT)** | `utils.rs:1003-1056 enforce_upgrade_authority_pinning`: env `MICROSTABLE_EXPECTED_UPGRADE_AUTHORITY`=`none` → 불변 요구 / pubkey → 정확 일치 / 미설정 → `MICROSTABLE_ALLOW_UNPINNED_UPGRADE_AUTHORITY=1` 없으면 **fail-closed**. 그러나 **programdata 바이트 해시·배포 슬롯·owner 기대값 대조 0**(로컬 자기해시 `verify_binary_attestation_for_bytes:2070`은 온체인 코드와 무관) ⇒ **권한이 그대로인 채 코드만 교체되는 B125형 사고에서 실패하는 검사가 0**. |
| **A2+A10 SVT 렌즈 — 디플레이션 LP-소각 루프** | ✅ NOT ACTIVE (구조적) | 소각은 `user_mstb_ata` 한정(`:1360-1369`) · 담보 풀 리저브 쓰기 0 · `reload()` **0매치** · `.amount` **0매치**(11-28 PT-ARCH-1128-01) · 가격 = Pyth CPI ⇒ **회계 원본을 읽지도 쓰지도 않는다**. |
| **A2+A10 방향 비대칭 가드 렌즈** | ✅ NOT ACTIVE (구조적) | 사용자 대상 가드(`anti-flash`·쿨다운·건당 한도) **0매치**(`cooldown` 히트는 슬래시/회전 전용 `:138`·`:133`). 금액 상한은 `capped_slash_amount:4153-4156`(50%)와 `protocol_fee_amount`뿐. |
| **Sequoia/sqz 렌즈 — 퇴화 키 수용 · 백엔드 의존** | ✅ NOT ACTIVE (트리 밖) | 양 록 `sequoia*` **0** · `sqz` **0** · `openpgp` **0**. 더해 프로그램·키퍼에 서명 **검증 경로 0**(`verify_strict|ed25519|verify(` 0매치 · `lib.rs` `Signature` 타입 참조 0) ⇒ 퇴화 키 수용면 자체가 없다(☐289-d는 **키 자료 취급** 시 재검토 트리거로만). |
| **☐278 벌칙-귀속 평면** | ⚠️ PARTIAL (불변) | `let _ = reason;` **`:632`** 재확인 · `AGENT_SLASH_COOLDOWN_SLOTS=100(:138)` · `require_keeper_quorum` 6개 지점(`:496,525,550,580,679`) · `Slashed` 구별 독자 0 · Slashed→Deregistered 허용(자금 잠김 아님) — 11-27 결론 유지. |
| **회전/권한 평면** | ✅ 방어됨 (불변) | `rotate_keeper_set:1895` · `KEEPER_ROTATION_DELAY_SLOTS=100(:133)` · 2상(two-phase) · 쿼럼 2-of-3 · 계정추상화/복구 평면 0. |
| **Dashboard** | ✅ | `docs/index.html` 30,438B · `innerHTML`/`document.write`/`eval(`/`fetch(`/`XMLHttpRequest` **전부 0** · 스크립트 = 로컬 2개(`vendor/solana-web3…`, `app.js`) · 외부 `script src` **0**. |
| **록 핀 (양 록)** | ☐ 유지 | 루트 록 **261패키지**(anchor-lang 0.31.1 · solana-program 2.3.0) / `solana/Cargo.lock` **663패키지** — quinn-proto **0.11.13**(B83 HIGH) · rustls **0.21.12 + 0.23.36**(☐182) · tokio **1.49.0**(☐205) · openssl **0.10.75**(☐206 LOW · 업스트림 0.10.82 대비 drift 지속) · anchor-lang **0.31.1**(A157/A158/A164/A177 latent · A177/A178/A179 **패치 미출시** — 릴리스 v0.32.3(11-03) 불변). |

**블루팀 지시 (우선순위 순)**
1. **[신규 PT-ARCH-1129-01 · MEDIUM] 업그레이드 게이트에 "바이트"를 넣어라.** `verify_upgrade_authority_immutable`/`enforce_upgrade_authority_pinning`은 **누가** 업그레이드할 수 있는지만 본다. `programdata` 계정의 **바이트 해시(또는 last-deploy slot)** 를 기대값으로 핀하고, `(authority, hash, slot)` 3-튜플을 **매 사이클** 재독해 변화 시 `emit!`/알림으로 승격하라. 근거: B125(Atoshi)는 **권한 키 피싱 → 같은 권한으로 구현체 교체**였고, 그 형태에서는 현 게이트가 전부 초록불이다. 최소선 = 기동 1회 검사를 주기 검사로 바꾸는 것.
2. **[B45] 허용목록 통과를 조용한 경고로 두지 마라.** `warn!("program remains upgradeable but authority matches configured multisig allowlist")` → **이벤트/메트릭**(`upgrade_authority_mutable_allowlisted_total`)로 이중화하고, `security/program-immutability-proof.txt`(536B)에는 `solana program show --output json` 값(`upgradeAuthority`·`lastDeploySlot`·`programDataAddress`)을 **값으로** 기재하라. 파일 존재가 아니라 **온체인 재독**이 유일한 신뢰 경로다.
3. **[A6 · 114일째 진입 예정] `:2395` 대칭 mint에 `mint::authority = protocol_state` 제약을 추가**하라 — `:2320`과의 비대칭이 113일째 그대로다.
4. **[A10] burn CPI 권한 주체를 프로그램 PDA로 고정**하라(`authority: user` → PDA 서명 + 사용자 ATA 소유자 검사 유지).
5. **[HERMES-H1] `HermesPostedUpdate`에 `posted_price_account` 필드 추가** — 게시 가격 계정과 갱신을 같은 서명 아래 결속.
6. **[☐278] `slash_agent:632`의 `let _ = reason;` 제거** → 사유를 이벤트로 발행하고 슬래시를 관측된 실패에 require로 결속.

**Sources**: 로컬 `microstable/solana/programs/microstable/src/lib.rs`(`:133`·`:138`·`:1350-1369`·`:1895-1929`·`:2320-2321`·`:2395-2396`·`:4153-4156`·`:632` · 161,059B · 4,669행) · `microstable/solana/keeper/src/{utils.rs:896-928,1003-1056,2070 · main.rs:168-179 · config.rs:99,152,276,302-304 · hermes.rs:61-69}` · `microstable/docs/index.html`(30,438B) · 양 `Cargo.lock`(261 / 663) · https://rektradar.xyz/web3-daily-exploits-27-nov-2026-svt-56k-deflationary-burn/ · https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/sequoia-openpgp/RUSTSEC-0000-0000.CVE-2026-115838.md

## 2026-11-30 — 일일 점검 (A6 day 114 — 코드 114일째 불변)

**코드 상태(실측)**: HEAD `23c0163` · dirty 40 · `lib.rs` 161,059B / 4,669행 / mtime 2026-02-28 13:21:13 — **11-13 베이스라인과 동일(변경 0)** → 캐리 승계 + 금일 신규 렌즈 2건(B15/POTS · A185 curve25519-dalek) 대입.

| 벡터 / 렌즈 | 판정 | 근거(직접 실측) |
|---|---|---|
| **A6 민트 권한 비대칭** | ❌ CRITICAL (day 114) | `:2320` `#[account(mut, mint::authority = protocol_state)]` **핀 존재(Deposit)** vs `:2395` `#[account(mut)]` **핀 부재(Redeem)**. 금일 **실행 경로 확정** — 아래 블루팀 지시 1항 |
| **A10 burn CPI authority=user** | ⚠️ HIGH 유지 | `:1353-1369` `token::burn(... authority: ctx.accounts.user)` — 사용자 서명으로 소각, 프로그램 권한 미사용 |
| **B15 강화 렌즈(POTS 11-29)** | ✅ NOT ACTIVE(구조적) | 발행 권한이 EOA가 아니라 `protocol_state` PDA(`mint_mstb_to_user:3854-3881` · `signer_seeds=[b"protocol_state", bump]`). 외부 `minter`/`governance` 역할 **0매치**. 단 "민트 권한 = 자체 유동성 인출" 명제는 **A6을 통해 재발현** |
| **A185 강화 렌즈(curve25519-dalek 0620)** | ✅ NOT ACTIVE(구조적) | 프로그램·keeper `curve25519\|ed25519\|secp256k1\|k256` **0매치** · 빌드 파일 `target-cpu\|RUSTFLAGS\|avx` **0매치**. BPF 타깃에 x86 SIMD 백엔드 부재. LATENT = keeper 툴체인 nightly/AVX-512 빌드 |
| **B83 quinn-proto 0.11.13** | ⚠️ HIGH 유지 | `solana/Cargo.lock` 0.11.13 (루트 0매치) — 미패치 핀 지속 |
| **☐182 rustls / ☐205 tokio / ☐206 openssl** | ⚠️ 유지 | rustls 0.21.12 + 0.23.36 · tokio 1.49.0 · openssl 0.10.75 (upstream agave 0.10.82 · 목표 0.10.80 초과 상태 지속) |
| **B45 업그레이드 권한(배포 델타)** | ⚠️ 부분방어 유지 | 게이트 **존재**: `utils.rs:896-928 verify_upgrade_authority_immutable`(None 통과·allowlist는 warn 후 통과) + `utils.rs:1003-1056 enforce_upgrade_authority_pinning`(env 3모드·fail-closed). 잔여 갭 2 = **기동 1회**(주기 재검사 0) · **신원만**(programdata 바이트·slot 대조 0) = **PT-ARCH-1129-01 유지** |
| **☐278 벌칙-귀속 평면** | ⚠️ 유지 | `slash_agent:574-632` 쿼럼 2-of-3·treasury 핀·50% 상한·100슬롯 쿨다운 존재, 그러나 `let _ = reason;`(:631) 사유 폐기 · 실패 관측 결속 require 0 · `emit!` 0. `deregister_agent:474-489`로 `Slashed→Deregistered` 전이 가능(자금 잠김 아님) |
| **회전/권한 평면** | ✅ 방어됨 | `rotate_keeper_set:1895-1929` 2-of-3 + 중복 서명자 거부 + `pending_keeper_set` 2단계(100슬롯). 회전 임계 == 자금 임계 |
| **HERMES-H1 오라클 레코드 결속** | ⚠️ HIGH 유지 | `keeper/src/hermes.rs:61-69` `HermesPostedUpdate` 7필드(`symbol`·`collateral_index`·`price`·`confidence`·`publish_time`·`observed_slot`·`signature`) — `posted_price_account` 부재 |
| **대시보드 평면** | ✅ 방어됨 | `docs/index.html` innerHTML/document.write/eval **0** · `fetch(` **0** · 외부 `<script src="http…">` **0** |

### 🔴 A6 실행 경로 확정 — "가짜 민트 소각 위조" (CRITICAL 재확인)

직접 독해(`redeem` 본문 `:1207-1330` · `ProtocolState` 구조체 · `:1353-1369` burn helper):

1. `ProtocolState` 구조체에 **`mstb_mint` 필드가 없다** — 프로그램이 상태 비교로 민트를 핀할 수단이 **원천적으로 없고**, 유일한 결속 수단은 Anchor 제약 `mint::authority = protocol_state`다. Deposit은 `:2320`에서 그 제약을 걸지만 **Redeem은 `:2395`에서 걸지 않는다**.
2. burn helper는 `get_associated_token_address(user, **mstb_mint.key()**)`(:1353)로 ATA를 **전달받은 민트 기준**으로 유도하고, `Burn { mint: mstb_mint, from: user_mstb_ata, authority: user }`(:1361-1368)로 소각한다. 즉 **어떤 민트든** 인자로 넣을 수 있다.
3. `user_mstb_ata.mint == mstb_mint.key()` 검사 **0매치**(프로그램 전체) — ATA-민트 결속도 별도 확인 없음.
4. 결과: 공격자가 **자기가 authority인 민트**를 만들고 → 그 민트의 자기 ATA로 임의 수량 mint → `redeem`에 그 민트를 전달 → `user_position.usd_balance`·`total_supply`가 **실제 MSTB 소각 없이 감소** → 담보(USDC/USDT/DAI/USDS) 인출. `assert_invariants`(:1222)는 `total_supply`(프로그램 장부)와 vault 잔액만 대조하므로 **내부 정합성은 그대로 통과**한다.

**블루팀 수정 지시(즉시, 3항)**

1. **`Redeem` ctx의 `mstb_mint`(:2395)에 `#[account(mut, mint::authority = protocol_state)]` 추가** — `:2320`(Deposit)과 대칭화. 상태 필드 추가 없이 Anchor 제약만으로 신원이 결속된다.
2. **`user_mstb_ata`(:2398-2399)에 결속 제약 추가** — `#[account(mut, constraint = user_mstb_ata.mint == mstb_mint.key() @ ErrorCode::InvalidTokenAccount)]` + 기존 `get_associated_token_address` 유도(:1353) 유지(둘 다 필요: 하나는 ATA 정본성, 하나는 민트 결속).
3. **회귀 테스트 추가** — ① 공격자 소유 민트로 redeem → `ErrorCode` 거부 ② 정상 MSTB redeem → 성공 ③ `user_mstb_ata`를 다른 민트의 ATA로 교체 → 거부. 그리고 **영구 수정**: `ProtocolState`에 `mstb_mint: Pubkey` 필드를 추가해 초기화 시 1회 기록하고 모든 민트/소각 경로에서 `require_keys_eq!`로 대조(제약 누락이 재발할 수 있는 구조를 없앤다).

**판정**: **신규 코드-레벨 CRITICAL/HIGH 0**(A6는 기존 CRITICAL의 실행 경로 확정) · 신규 구조 **0** · A6 **day 114** · PART A 강화 2(B15·A185) · ☐295 신설.

**Sources**: 로컬 `microstable/solana/programs/microstable/src/lib.rs` (`:2320`·`:2395`·`:1353-1369`·`:1207-1330`·`:1354-1381`·`:1895-1929`·`:574-632`·`ProtocolState` 정의) · `solana/keeper/src/{utils.rs:43-44,896,1003, hermes.rs:61-69, main.rs}` · `microstable/{Cargo.lock, solana/Cargo.lock}` · `microstable/docs/index.html` · https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/curve25519-dalek/RUSTSEC-2026-0620.md · https://rektradar.xyz/web3-daily-exploits-29-nov-2026-pots-ibs-5-7m-privileged-mint/

## 2026-12-02 — 일일 점검 (A6 day 116 — 코드 116일째 불변 · 12-01 미실행 백필 회수)

**코드 상태(실측)**: HEAD `23c0163` · dirty 40 · `lib.rs` 161,059B / mtime 2026-02-28 13:21:13 — 11-13 베이스라인·11-30과 동일(변경 0) → 캐리 승계 + 금일 신규 렌즈 4건(A200 XRPCafe · C23 Unlock DAO · A201 libcrux-ecdsa · A2+A10 EOS 백필) 실코드 대입. **12-01 03:00 KST 배치 미실행**(커밋 0·배치 0 — day 115 결번)을 본 12-02 통합 점검으로 회수.

| 벡터 / 렌즈 | 판정 | 근거(직접 실측) |
|---|---|---|
| **A6 민트 권한 비대칭** | ❌ CRITICAL (day 116) | `:2320-2321` Deposit `#[account(mut, mint::authority = protocol_state)]` 핀 존재 vs `:2395-2396` Redeem `#[account(mut)]` **핀 부재** — 캐리(블루팀 지시 ① 재게시) |
| **A10 burn CPI authority=user** | ⚠️ HIGH 유지 | `:1360-1370` `token::burn(from: user_mstb_ata, authority: user)` — 실제 burn 콜사이트 **유일**(`:1209`는 FIX PTV2-012 주석). **A2+A10 EOS 렌즈 재판정**: LP 싱크 경로 부재(`sync` 유일 히트 `:3416` = fee_rate 레거시 별칭 주석) — 반사토큰 이중계정 루프의 전제(공개 burn + 풀 리저브 결합) 자체가 없음 |
| **A200 신뢰-승격 지급 기록 주입 (신규 named)** | ✅ NOT ACTIVE(온체인) / ⚠️ keeper 평면 = HERMES-H1 수렴 | 지급 3경로 전부 **프로그램 소유 상태에서 유도**: ① `claim_stake:636-668` — 지급액 = PDA `record.stake`(`:649`) + 에스크로 lamports **실시간 측정**(`:654-665`) + 삼중 키 결속(`:637-646`) + 상태/시간 게이트(`:647`) ② redeem payout `:1378-1410` — vault `total_deposits`·`supply_before` 유도 + CR-01 정준 민트/볼트 바인딩(`:1281-1300`) + `min_out` 슬리피지 가드(`:1408-1410`) ③ 가격 기록 — `update_oracle:671-704`(2-of-3 쿼럼 `:679` + `manual_oracle_mode_expiry` `:686-689` + `PRICE_MIN/MAX`·confidence·staleness `:692-704`) / `update_oracle_pyth:819-825`(쿼럼) / `set_pyth_feed:761-767`(쿼럼). **사용자 제출 기록이 지급·가격 평면에 도달하는 경로 0** — XRPCafe의 "업로드→지급 승격" 축 없음. keeper `HermesPostedUpdate`(hermes.rs:61-69, 7필드)는 `signature` 있으나 **`posted_price_account` 부재** → A200 keeper 판본 = **기존 HERMES-H1 HIGH 캐리에 수렴(신규 미아 아님)** · ☐300 신설 |
| **C23 Governance Attack 강화 렌즈 (Unlock DAO)** | ✅ NOT ACTIVE(구조적) | `governor|transfer_ownership|ProxyAdmin|proxy` **0매치** · `proposal*` 6히트 전부 에이전트 평판 카운터(`:1520-1523`·`:2704-2705`·`:4142-4143`) · 유일 timelock = **방어 기제**(keeper 회전 2단계 `:1895-1927` — 쿼럼 + `KEEPER_ROTATION_DELAY_SLOTS` + `KeeperRotationTimelockActive`) · Unlock 사고 사슬(투표 통과→ProxyAdmin 소유권 이전→Lock 업그레이드→제3자 인출)의 온체인 대응물 없음 — 권한 평면은 쿼럼+타임락으로 한정. `devnet_force_reinit:2010`(쿼럼/타임락 우회) = `#[cfg(feature="devnet-admin")]` **이중 컴파일**(`:22-51` — prod 스탈레니스 120/20/45 vs devnet 600/300) + **keeper 시작 거부 게이트**(utils.rs:896-931 · :1003-1031 env 핀 하드페일) |
| **B45 업그레이드 권한(배포 델타)** | ⚠️ 부분방어 유지 | **Unlock 렌즈 재판정 — 방어 충실도 확인**: `verify_upgrade_authority_immutable`(keeper utils.rs:896-931) — None(불변) 통과 / allowlist multisig 경고 후 통과 / 그 외 **keeper 시작 거부(ALERT+Err)** + `enforce_upgrade_authority_pinning`(`:1003-1031`, EXPECTED=none\|pubkey 불일치 시 하드페일). 잔여 = allowlist multisig가 살아있는 한 "업그레이드 가능" 상태 자체가 Unlock의 공격 평면 — immutable(None) 전환 시까지 캐리 |
| **A201 libcrux-ecdsa P-256 타이밍 (신규 named)** | ✅ NOT ACTIVE(트리 밖) | 양 록 `libcrux-ecdsa` 0매치 — keeper 서명은 RPC 경유 ed25519. ☐301 예방 게이트 |
| **아카이브-추출 4번째(sevenz-rust2 0624) · sad-rsa 0622 · snow 0626 · wavers 0623** | ✅ 트리 밖 | 양 록 0매치(실측 12-02) |
| **B83 quinn-proto 0.11.13 · ☐182 rustls · ☐205 tokio · ☐206 openssl** | ⚠️ HIGH/부분방어 유지 | 캐리(전일과 동일 — 미패치 핀·openssl 0.10.75 vs upstream 0.10.82+) |
| **대시보드 CSP (docs/index.html)** | ✅ 방어 유지 | `script-src 'self'`(스크립트 unsafe-inline 0) · `object-src 'none'` · `base-uri 'none'` · `frame-ancestors 'none'` · connect-src RPC 허용목록 · 인라인 onclick 핸들러 0 |

**신규 CRITICAL/HIGH: 0** — 금일 판정 전량 기존 캐리(A6 CRITICAL day 116 · A10/HERMES-H1/B83 HIGH · B45/☐182/☐205/☐206 부분방어). 신규 렌즈 4건이 새 미아를 만들지 않음(⚠️ 1건 = HERMES-H1 수렴).

**블루팀 지시(캐리 재게시 — 변화 없음)**: ① **A6**: Redeem 측 `mstb_mint` 선언에 `mint::authority = protocol_state` 핀 추가(또는 민트 권한의 다중서명/PDA 전환) — `lib.rs:2395-2396` ② **HERMES-H1/A200(☐300)**: `HermesPostedUpdate`에 `posted_price_account: Pubkey` 필드 추가 + 게시·등록 경로에서 동일성 검증 ③ **B83**: quinn-proto 0.11.13 → 패치판 상향 ④ **B45**: 최종 배포에서 upgrade authority `None`(immutable) 전환 — multisig allowlist 유지 시 keeper 시작 게이트 의존을 배포 문서에 명시.

## 2026-12-06 — 일일 점검 (A6 day 120 — 코드 120일째 불변 · 12-03/04/05 3일 미실행 백필 통합 · PART A 배치 139d43f 연동)

**상태**: HEAD `23c0163`(2026-09-13) · dirty 40(무관 변경 스킵) · `lib.rs` 161,059B · mtime 2026-02-28 — **코드 불변 → 전 캐리 승계 + 신규 벡터(A204/A205) 렌즈 실측 대입**.

| 항목 / 렌즈 | 판정 | 근거(직접 실측, 오늘 재판독) |
|---|---|---|
| **A6 민트 권한 비대칭** | ❌ CRITICAL (day 120) | `:2320` `#[account(mut, mint::authority = protocol_state)]` 핀 존재(Deposit) vs `:2395` `#[account(mut)]` **핀 부재**(Redeem) — 캐리(블루팀 지시 ① 재게시) |
| **A10 burn CPI authority=user** | ⚠️ HIGH 유지 | `:1360-1370` `token::burn(from: user_mstb_ata, authority: user)` 재판독 — LP 싱크 경로 부재(12-02 EOS 렌즈 판정 승계) |
| **HERMES-H1 가격 계정 무결성** | ⚠️ HIGH 유지 | `keeper/src/hermes.rs` `pub struct HermesPostedUpdate { symbol, collateral_index, price, confidence, publish_time, observed_slot, signature }` — **`posted_price_account: Pubkey` 필드 부재** 재확인(게시·등록 경로 동일성 검증 없음) |
| **A204 렌즈 (☐309) — 위임-파괴 상태 복제** | ✅ NOT ACTIVE(구조적) | lib.rs 전수: `close_account|CloseAccount` **0** · lamport-refund 경로 **0** · `deleg*` 위임 구조 **0**. `claim_stake:636-668` — 지급 = `record.stake`(`:649`) + 에스크로 lamports **실측**(`:654-661`, checked 산술·`EscrowInsufficientBalance` 게이트) + `record.stake = 0` 원장 정리가 **같은 인스트럭션 내 원자적**(`:665`) — 원장-런타임 경합 평면 자체 부재 |
| **A205 렌즈 (☐310) — 임의-호출+셀프-오더** | ✅ NOT ACTIVE(구조적) | raw `invoke` 실사이트 2개뿐 — `:446` `system_instruction::transfer(agent→agent_escrow)`(System 고정) · `:3002` rent 충전 transfer(고정) — **타깃 프로그램 전부 정적**; `delegate`/`SetAuthority` **0**; `invoke_signed` **0**(PDA-서명 셀프-오더 평면 부재); keeper 외부 호출 = 고정 엔드포인트(binance·coingecko·hermes.pyth.network·devnet RPC — 실측 URL 8) |
| **A2 렌즈 (PeakDeFi 순간-잔액 지급)** | ✅ 방어됨 | 지급이 스냅샷 풀이 아니라 **물리 lamports 실측**에 상한 결속(`:654-657` 초과 지급 불가) — 순간 예치로 부풀릴 수 있는 평면 없음 |
| **D34 wasmtime 24어드바이저리(12-04)** | ✅ NOT ACTIVE(LATENT 승계) | `solana/Cargo.lock` wasmtime/wasi-http **0매치** 실측 — 임베디드 Wasm 평면 부재 |
| **B83 quinn-proto · ☐182 rustls · ☐206 openssl** | ⚠️ HIGH/부분방어 유지 | 락 핀 실측: quinn-proto **0.11.13**(upstream **0.11.19** — 6마이너 지연, 오늘 crates.io 실측) · openssl **0.10.75**(vs 0.10.82) · rustls **0.21.12**(vs 0.23.48 메이저 지연) · tokio 1.49.0 |
| **B45 업그레이드 권한** | ⚠️ 부분방어 유지 | 최종 배포 `upgrade authority = None` 전환 미이행(캐리) |
| **대시보드 CSP (docs/index.html)** | ✅ 방어 유지 | `script-src 'self'` · 인라인 `<script>` 0 실측 · connect-src RPC 허용목록 |

**신규 CRITICAL/HIGH: 0** — 금일 판정 전량 기존 캐리(A6 CRITICAL day 120 · A10/HERMES-H1/B83 HIGH · B45/☐182/☐205/☐206 부분방어). 신규 named 2개(A204·A205)와 강화 3개(D34·A3·A2) 렌즈가 새 미아를 만들지 않음(전부 구조적 NOT ACTIVE — 코드 직독 증거 위 표).

**블루팀 지시(캐리 재게시 — 변화 없음)**: ① **A6**: Redeem 측 `mstb_mint` 선언(`lib.rs:2395`)에 `mint::authority = protocol_state` 핀 추가(또는 민트 권한의 다중서명/PDA 전환) ② **HERMES-H1/A200(☐300)**: `HermesPostedUpdate`에 `posted_price_account: Pubkey` 필드 추가 + 게시·등록 경로 동일성 검증 ③ **B83**: quinn-proto 0.11.13 → 0.11.19 상향(openssl 0.10.82·rustls 0.23.x 동반 검토) ④ **B45**: 최종 배포에서 upgrade authority `None`(immutable) 전환 — multisig allowlist 유지 시 keeper 시작 게이트 의존을 배포 문서에 명시.

- Source: `microstable/solana/programs/microstable/src/lib.rs`(2320·2321·2395·2396·1360-1370·636-668·446·3002 직판독) · `microstable/solana/keeper/src/hermes.rs`(구조체 직판독) · `microstable/solana/keeper/src/**`(URL 8·parse 게이트 실측) · `microstable/solana/Cargo.lock`(핀 4 실측) · `microstable/docs/index.html`(CSP 실측) · crates.io API(quinn-proto 0.11.19·openssl 0.10.82·rustls 0.23.48 — UA 헤더 재시도 실측) · PART A: misskim-skills `139d43f`(A204·A205·D34 강화).


## 2026-12-07 — 일일 점검 (A6 day 121 — 코드 121일째 불변 · PART A 강화 3 렌즈(B125 Hegic · B15 Dory · A129 Hydration 재귀속) 전수 대입)

**상태**: HEAD `23c0163`(2026-09-13) · dirty 40(무관 변경 스킵) · `lib.rs` 161,059B · mtime 2026-02-28 — **코드 불변 → 전 캐리 승계 + 신규 강화 렌즈 3 실측 대입**.

| 항목 / 렌즈 | 판정 | 근거(직접 실측, 오늘 재판독) |
|---|---|---|
| **A6 민트 권한 비대칭** | ❌ CRITICAL (day 121) | `:2320` `#[account(mut, mint::authority = protocol_state)]` 핀 존재(Deposit) vs `:2395` `#[account(mut)]` **핀 부재**(Redeem) — 캐리(블루팀 지시 ① 재게시) |
| **A10 burn CPI authority=user** | ⚠️ HIGH 유지 | `:1360-1370` `token::burn(from: user_mstb_ata, authority: user)` 재판독 — LP 싱크 경로 부재(양면: 프로그램-주도 임의 스윕은 구조적으로 불가 — Dory 스윕 렌즈와 정합) |
| **HERMES-H1 가격 계정 무결성** | ⚠️ HIGH 유지 | `keeper/src/hermes.rs:62-69` `HermesPostedUpdate { symbol, collateral_index, price, confidence, publish_time, observed_slot, signature }` — **`posted_price_account: Pubkey` 필드 부재** 재확인 |
| **B125/Hegic 렌즈 (☐317) — grantRole 자기복제** | ✅ NOT ACTIVE(구조적) | `grant_role|set_authority|assign_role|add_signer|grantRole` lib.rs 전건 **0매치** · `register_agent`(:434) = 무허가 자기 등록+스테이크 에스크로(경제 행위자, 권한 보유자 아님) · `rotate_keeper_set`(:1895-1933) = 2-of-3 쿼럼(`require_keeper_quorum` :1900) + 타임락(`pending_keeper_activation_slot` — FIX PTV2-015/PTV3-022) + `validate_keeper_set` default·중복 거부 — **단일 서명자의 권한 자기복제 경로 부재** |
| **B15/Dory 렌즈 (☐318) — 분배기 이중 권한** | ✅ NOT ACTIVE(구조적 — 민트면 = A6 수렴) | SPL 위임 평면 부재: `delegate|SetAuthority|approve` **0매치** · raw `invoke` 2사이트 전부 System 고정 전송(:446 agent→escrow · :3002 rent 충전 — 타깃 프로그램 정적) · 스윕면: 사용자 ATA는 user 서명 없이 이동 불가 · 민트면: A6(캐리) + 다중 상한(MAX_MINT_PER_TX :63/:1040 · MAX_MINT_PER_SLOT ppm :61/:192/:343/:2053 · flow-control 슬롯 카운터 :4250-4252 · assert_invariants :3505) — 무담보 발행 손실을 유한으로 구속 |
| **A129/Hydration 렌즈 (☐319) — 센티널 위조·트렁케이션** | ✅ NOT ACTIVE(구조적+가드 3계층) | `Pubkey::default()` 16 사이트 전수 분류 — ① 센티널-거부 가드: `pyth_price_feed != default` require(:772/:794/:3155) + `validate_keeper_set` default·중복 거부(테스트 :4585-4591) ② 미설정 sentinel 초기화(:186/:337/:1924/:2047 · :4248 · :3099/:3108 vault init → `update_vault_oracle` 실값 바인딩, 사용 경로는 ①이 차단) ③ lazy-init(:1182)+`require_keys_eq!`(:1186) · **32바이트 전체 Pubkey — 트렁케이션 평면 부재** · `Pubkey::default()` = SystemProgram(서명 불가) · keeper Hermes = Wormhole VAA 게이트(:190-209 — 수동 ed25519 아님) |
| **B83 quinn-proto · ☐182 rustls · ☐206 openssl** | ⚠️ HIGH/부분방어 유지 | solana/Cargo.lock 재실측: quinn-proto **0.11.13**(upstream 0.11.19) · openssl **0.10.75**(0.10.82) · rustls **0.21.12+0.23.36**(0.23.48) · tokio 1.49.0 · keeper/Cargo.lock **부재 day 28** |
| **B45 업그레이드 권한** | ⚠️ 부분방어 유지 | 게이트 함수 3 실재(keeper utils.rs: `read_upgrade_authority`·`verify_upgrade_authority_immutable`·`enforce_upgrade_authority_pinning`) — 최종 배포 `upgrade authority = None` 전환 미이행(캐리) |
| **D34 wasmtime** | ✅ NOT ACTIVE 승계 | 양 Cargo.lock wasmtime/wasi-http 0매치 |
| **대시보드 CSP (docs/index.html)** | ✅ 방어 유지 | 외부 `<script src=https>` **0** · innerHTML **0** · eval **0** 실측(30,438B) |

**신규 CRITICAL/HIGH: 0** — 금일 판정 전량 기존 캐리(A6 CRITICAL day 121 · A10/HERMES-H1/B83 HIGH · B45/☐182/☐205/☐206 부분방어). 신규 강화 렌즈 3(Hegic·Dory·Hydration 재귀속)이 새 미아를 만들지 않음(전부 구조적 NOT ACTIVE — 코드 직독 증거 위 표). WATCH 1: Dory 스윕 메커니즘 RCA 대기(경로가 「승인-위임」이면 B15 스윕 축 재심사 — 현재 Microstable 승인 위임 평면 0).

**블루팀 지시(캐리 재게시 — 변화 없음 + 신규 2)**: ① **A6**: Redeem 측 `mstb_mint` 선언(`lib.rs:2395`)에 `mint::authority = protocol_state` 핀 추가(또는 민트 권한의 다중서명/PDA 전환) ② **HERMES-H1/A200(☐300)**: `HermesPostedUpdate`에 `posted_price_account: Pubkey` 필드 추가 + 게시·등록 경로 동일성 검증 ③ **B83**: quinn-proto 0.11.13 → 0.11.19 상향(openssl 0.10.82·rustls 0.23.x 동반 검토) + **keeper/Cargo.lock 커밋(부재 day 28 — 핀 재현성 확보)** ④ **B45**: 최종 배포에서 upgrade authority `None`(immutable) 전환 — multisig allowlist 유지 시 keeper 시작 게이트 의존을 배포 문서에 명시. **신규**: ⑤ **A4 연계(LOW)**: `slash_agent`의 `let _ = reason;`(:631) + emit! 0 — 슬래시 근거·사유의 온체인 이벤트 누락(권한 남용의 사후 증거 평면 — Hegic 렌즈 관측에서 재지적) ⑥ **☐319 연계(LOW·WATCH)**: solana/Cargo.lock curve25519-dalek 3.2.0+4.1.3 이중 버전 — Wormhole VAA 검증 경로의 verify_strict 사용 여부 미실증(관측 제한 해소 시 재판정).

- Source: `microstable/solana/programs/microstable/src/lib.rs`(:61-65·:434·:446·:631·:772·:794·:1040·:1182·:1186·:1360-1370·:186/:337/:1924/:2047·:1895-1933·:2320·:2395·:3002·:3099·:3108·:3155·:3505·:4248-4252·:4585-4591 직판독) · `microstable/solana/keeper/src/hermes.rs`(:16·:62-69·:190-209 VAA 파이프라인) · `microstable/solana/keeper/src/utils.rs`(게이트 함수 3 실재) · `microstable/solana/keeper/src/` 33파일 grep 전수(grantRole 계열 0 · delegate 계열 0 · ed25519/dalek 수동 검증 0) · `microstable/solana/Cargo.lock`·`microstable/Cargo.lock`(핀·dalek 이중 버전 실측) · `microstable/docs/index.html`(CSP·DOM 싱크 실측) · crates.io API(quinn-proto 0.11.19·openssl 0.10.82·rustls 0.23.48) · PART A: GHSA-2w4h-mjq7-6gw7 · Blockaid(Dory 12-06T10:35Z/11:36Z) · PeckShield ALERT 12-06T16:18Z·Dune(Hegic) · cybersixt 재귀속 보도 12-06T17:03Z(Hydration).


## 2026-12-08 — 일일 점검 (A6 day 122 · HEAD 23c0163 · lib.rs 161,059B mtime 2026-02-28 13:21:13 동결)

PART A 맥락: 창 2026-12-06T18:00Z→2026-12-07T18:00Z, 신규 named 1(**A210 Superfluid** — 승인-평면 등록 직통/콜백-창 보존 결함) + A2+A10족 강화 1(MSTFinance — 구독 흐름 AMM 리저브 리셋) + **serde_json 양 록 LATENT 노출(1.0.149)** + Anchor #5392(A126/A206족 수정, 미출시). black 248→249.

### PART B — 전수 대입 (live code, day 122 — 12-08 03:0x KST)

| 벡터/렌즈 | 판정 | 근거 (live code) |
|---|---|---|
| **A6 (mstb_mint bare mut)** | ❌ **CRITICAL 122일차** | lib.rs:2320 `#[account(mut, mint::authority = protocol_state)]` 핀 vs :2395 bare `#[account(mut)]` 비대칭 — 금일 라인 재열람(lines[n-1] 오프-바이-원 교정 — 출력 문맥과 판정 일치 확인). HEAD 23c0163 · dirty 40 · bytes/mtime 불변 |
| **A10 (burn CPI)** | ⚠️ HIGH 캐리 | :1352-1357 `get_associated_token_address(user, mstb_mint.key())` 전달 민트 기준 ATA 유도 + :1360-1368 `token::burn authority: user` — 재실측 |
| **HERMES-H1** | ⚠️ HIGH 캐리 | keeper hermes.rs:61-69 `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) — `posted_price_account` 부재 재확인 |
| **A210 신규 (승인-평면 등록+콜백 보존)** | ✅ NOT ACTIVE(구조적 — A6/A10 수렴) | `register_agent :434-457` = `validate_registration_stake` + system transfer(agent→agent_escrow) **셀프 등록 — 운영자 승인 서명자 없음**(승인-평면 부재) · grantRole/grant_role/Registry/callback/hook **0매치** · 보존 창 = 기존 `assert_invariants` locus → A6/A10과 동일 평면 수렴 |
| **A2족 신규 (사용자 유발 AMM 리저브 리셋)** | ✅ NOT ACTIVE(구조적) | lib.rs pool/swap/jupiter **0매치**(sync 1=`:3416` fee alias 주석 · reserves 1=`:4374` 테스트명) — 온체인 AMM 평면 부재 · keeper 리밸런스 스왑은 `max_rebalance_slippage_bps` 가드(rebalance.rs:259·:473)+운영자 트리거 |
| **serde_json 0649/0650 (신규)** | ⚠️ **LATENT — LOW/MEDIUM** | 양 록 **1.0.149** ∈ 영향 [1.0.131, 1.0.157). 콜사이트 전수: keeper 6파일 전부 **typed** `from_str::<T>`/`from_slice::<T>`(hermes.rs:465 원격→`HermesLatestResponseWire` · config.rs:182 · rebalance.rs:1208 · optimizer.rs:850 · utils.rs:459 · watchdog.rs 출력 전용 `json!`) — **RawValue 0 · 제네릭 Value 파싱 0** → 문서화 트리거 경로 미사용. 활성화 조건: ①Value-선행 파싱 리팩터링(0650이 hermes.rs:465 원격 사이트 즉시 활성화) ②Map 경유 RawValue 도입(0649) |
| **A126/A206 (Anchor #5392 zero-copy 길이 패닉)** | ✅ NOT ACTIVE(구조적) | lib.rs zero_copy/bytemuck/try_deserialize **0매치** — zero-copy 계정 전무(어카운트 속성 전수: mut·seeds·bump·init·payer·space·address·mint::authority만) |
| **B45/업그레이드 게이트** | ⚠️ 부분방어 캐리 | utils.rs:896-931 `verify_upgrade_authority_immutable` + :1003-1031 `enforce_upgrade_authority_pinning`(EXPECTED=none|pubkey 하드페일) 배선 = main.rs:169-173 + 보조 RPC :177-179 재확인 — 잔여 갭 2(기동 1회·신원만 = PT-ARCH-1129-01) |
| **☐278 슬래시 평면** | ⚠️ 캐리 재실측 | :631 `let _ = reason;` 사유 폐기 · 슬래시를 관측된 실패에 묶는 require 0 · deregister :474-489 `≠ Deregistered`만 → Slashed→Deregistered 전이 가능(자금 잠김 아님 — 11-27 결론 유지) |
| **회전 평면 (A98족)** | ✅ 방어 유지 | rotate_keeper_set :1895-1929 — 2-of-3 쿼럼(require_keeper_quorum)·validate_keeper_set·KEEPER_ROTATION_DELAY_SLOTS 타임락 2단계 재확인 |
| **B83/☐182/☐205/☐206 록 핀** | ⚠️ 캐리(드리프트 실측) | quinn-proto 0.11.13(upstream 0.11.19) · rustls 0.21.12+0.23.36(0.23.48) · tokio 1.49.0(1.54.1) · openssl 0.10.75(0.10.82) · anchor-lang 0.31.1(**1.2.2 — 1.x 라인 상재**) |

**신규 CRITICAL/HIGH 0**(A6 CRITICAL day 122 캐리 · A10/HERMES-H1/B83 HIGH 캐리). **블루팀 지시(유효 122일 + 금일 신규 1항)**:
① A6 1-라인 핀: `:2395`에 `mint::authority = protocol_state` 대칭 핀 + `user_mstb_ata.mint == mstb_mint.key()` 검사 + `ProtocolState.mstb_mint: Pubkey` 영구 필드(기존 3중 수정안 재발행)
② keeper `HermesPostedUpdate`에 `posted_price_account` 필드 추가(HERMES-H1 — VAA 데이터 평면·계정 평면 결속)
③ **신규**: 양 매니페스트 `cargo update -p serde_json` → **≥1.0.157**(양 록 1.0.149 실측 — RUSTSEC-2026-0649/0650 영역 탈출 · 경로 미사용이므로 긴급도 LOW, 단 Value-선행 파싱 리팩터링 전 선제 업데이트 권장)
④ `cargo update -p rustls -p quinn-proto`(B83/☐182 캐리 — upstream 0.23.48/0.11.19 실측)
⑤ 슬래시 사유 게시(`emit!` 추가) + 관측된 실패 바인딩(☐278 — LOW 재발행)

Sources: 매트릭스 2026-12-08 배치 Sources와 동일 + 로컬 실측(lib.rs · keeper 6파일 콜사이트 · 양 록).


## 2026-12-09 — 일일 점검 (A6 day 123 — 코드 동결 지속 · A212 신규 대입 ⚠️부분방어 · HEAD 23c0163 캐리)

PART A 맥락: 창 2026-12-07T18:00Z→2026-12-08T18:00Z, 신규 named 1(**A212 방향별 환전 커브 비-역변환 — Xave Finance 12-08 SlowMist 공개, ~$16,978, Balancer 플래시론 20 왕복**) + 게이트 ☐332. rekt 리드 전건 기흡수 · GH advisory(cargo) solana/anchor/spl 0.

### PART B — 전수 대입 (live code, day 123 — 12-09 03:1x KST)

| 벡터/렌즈 | 판정 | 근거 (live code) |
|---|---|---|
| **A212 신규 (방향별 비-역변환)** | ⚠️ **부분방어 — 경제 HIGH** | mint leg **정적** `floor(gross×SCALE/cr_target)`(lib.rs:1025-1027, cr_target=1.2) vs redeem leg **실측** `floor(floor(deposits×net/supply)×discount)`(:1378-1401). mint 출구 `total_value ≥ new_supply×cr_target`(:1174-1177)가 CR 하방 강제 → Xave형 즉시 프리미엄 불가. **개방축 3**: ① redeem fee 원장 갇힘(burn/supply 전액 :1360-1370·:1470-1475 vs payout net :1372-1376) → 모든 redeem이 CR 단방향 ratchet-up(ΔCR/CR≈f·x/(1−x)) ② redeem CR 상한 체크 전무(:1208-1480) ③ CR>~1.212 시 왕복 수확(keeper cr_target 추격 +5%/call 한계 :1731-1736). **차단축**: same-tx 플래시 루프 — per-tx 2%/1.5% 흐름 상한(:63-64·:1037-1043·:1264-1270) + per-slot(:1051-1056·:1272-1277) + SPL 실잔고(플래시 소스 부재) + progressive fee ≤1%(:67) |
| **A6 (mstb_mint bare mut)** | ❌ **CRITICAL 123일차 캐리** | lib.rs:2320 `mint::authority = protocol_state` 핀 vs :2395-2396 bare `#[account(mut)]`(신원 핀 전무) — :1352-1358 자기참조 ATA 검증(공격자 공급 mstb_mint로 expected 유도) + ProtocolState에 mstb_mint 필드 부재. 위조 mint burn → 진짜 담보 인출 → 진짜 MSTB 보유. **수정 0 (day 123)** |
| **A10 (burn CPI 축)** | ⚠️ HIGH 123일차 캐리 | :1360-1370 `token::burn` authority=user·전달 민트 — A6와 동일 축, A6 핀 시 동시 폐쇄 |
| **HERMES-H1 (keeper 게시 평면)** | ⚠️ HIGH 123일차 캐리 | keeper hermes.rs:61-69 `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) — **`posted_price_account` 결속 필드 미추가** |
| **B123 렌즈 (Chainflip libzmq UAF·피어-도달)** | ✅ NOT ACTIVE(구조적) | keeper Cargo.toml 전 의존성 직독 — **libzmq/zmq 미사용**(reqwest+rustls·tokio·anchor-client 0.31.1·pyth-sdk 0.10.6·chacha20poly1305). Lighter형 nonce k-재사용도 solana ed25519 결정적 nonce(RFC8032)로 평면 부재 |
| **A212 변형 — dashboard/keeper 간접면** | ✅ NOT ACTIVE | docs/index.html 시크릿 스캔(api_key/secret/private_key/mnemonic/password/authorization/bearer) **0매치** · keeper 서명·오라클 경로 A212 무관(환전 산식 온체인 전용) |
| **회전 평면 (A98족) · B45/☐278 · serde_json 0649/0650 · B83 록 핀** | 캐리(12-08 판정 유지) | 금일 렌즈 A212·B123·dashboard — 12-08 판정 테이블 그대로 유효(변경 파일 0 실측) |

**신규 HIGH 1(A212 — 경제·지연형) + CRITICAL/HIGH 캐리 3(A6·A10·HERMES-H1)**. **블루팀 지시(유효 123일 + 금일 신규 2항)**:
① A6 1-라인 핀(캐리): `:2395`에 `mint::authority = protocol_state` 대칭 핀 + `user_mstb_ata.mint == mstb_mint.key()` + `ProtocolState.mstb_mint: Pubkey` 영구 필드
② **A212 방어(신규 — 3택 1)**: (a) redeem 출구 CR 상한 require `total_value ≤ new_supply×(cr_target + tol)` 또는 (b) mint 분모를 `max(cr_target, live_CR)`로 동기화(양 leg 역변환 정합성 확보) 또는 (c) redeem fee를 deposits/supply 비율 밖으로(별도 fee accumulator — CR ratchet 제거). 최소 (c)+(a) 병행 권고
③ HERMES-H1(캐리): keeper `HermesPostedUpdate`에 `posted_price_account` 필드 추가
④ serde_json `cargo update -p serde_json` ≥1.0.157(캐리 · 양 록 1.0.149)
⑤ rustls/quinn-proto 업데이트(B83 캐리) · 슬래시 사유 게시(☐278 캐리)

Sources: 매트릭스 2026-12-09 배치 Sources와 동일 + 로컬 실측(lib.rs :60-67·:1025-1056·:1174-1177·:1208-1480·:2320-2321·:2395-2399 전문 · keeper Cargo.toml·hermes.rs:61-69 · docs/index.html).


## 2026-12-12 — PART B 전수 점검 (day 126 · 관측-갭 회복 통합 창 12-08T18:00Z→12-12T03:00Z)

**상태**: HEAD `23c0163`(2026-09-13) 불변 · dirty 40 안정 · lib.rs 161,059 bytes·mtime 2026-02-28(코드 평면 2월 이후 동결 승계) · 창 내 microstable .rs/Cargo 변동 0 · 12-10/12-11 전 레인 부재(git log 실측) → 통합 창 회수.

| 벡터 | 판정 | 근거(전부 라인 직독) |
|------|------|------|
| **신규 — A214 비-스왑 상태천이 가격 기록 (Astroport 12-08)** | ✅ 방어됨(6중) | (1) 가격 기록 경로 단일성: `vault.price`/`twap_price` 기록 사이트 = update_oracle(키퍼 2-of-3) 내부 `update_vault_oracle`(:713-745·:3134)·init(:3059·:3109)뿐 — mint/redeem/청산에서 가격 기록 0(grep 실측) (2) per-update 편차 클램프 `TWAP_MAX_DEVIATION_PPM=2.5%`(:77-78) — Astroport #505 수정(2× EMA 캡)의 동일 계층 사전 구현·80배 강도 (3) 소비 시점 `validate_spot_vs_twap`(:996-997·:2898) — 갭-매매 전제 제거 (4) 슬롯당 1회 갱신(:2650-2651·:3124-3134) (5) PRICE_MIN/MAX·CONFIDENCE·staleness(:692-703) (6) 쓰기 = 키퍼 쿼럼 — 공격자 기록 경로 부재(키퍼 침해 전제는 HERMES-H1/A3 캐리로 수렴) |
| **신규 — A215 검증 위임 입력-도메인 갭 (Fhenix 12-10)** | ✅ NOT ACTIVE(3중·구조적) | (1) FHE/ZK/증명 검증 평면 부재 — `ciphertext/groth16/plonk/bls12/alt_bn/zk_proof/merkle` lib.rs grep 0매치(12-08 BN254 전수 재승계) (2) 키퍼 서명 검증 = 표준 ed25519(서드파티 검증 위임 원시체 부재) (3) `wire::decode_account`(wire.rs:166) 선검사→Err = '검증 도메인=소비 도메인' 양성 대조군. LATENT: 검증 위임 원시체 도입 시 ☐339 선행 |
| **A6 (캐리)** | ❌ CRITICAL day 126 | :2320-2321 `mint::authority = protocol_state` 핀 vs :2395-2396 bare `#[account(mut)]` mstb_mint — sed 재실증(구조: ProtocolState.mstb_mint 필드 부재로 신원 검증 불가) |
| **A10 (캐리)** | ⚠️ HIGH day 126 | :1360-1370 `token::burn` CPI `authority: ctx.accounts.user` — 재실증 |
| **HERMES-H1 (캐리)** | ⚠️ HIGH day 126 | hermes.rs:61-69 `HermesPostedUpdate` 7필드 — `posted_price_account` 결속 부재 재실증 |
| **A212 (12-09 승계)** | ⚠️ 부분방어(경제 HIGH) | 12-09 배치 실측 승계 — mint 정적 cr_target(:1025-1027) vs redeem 실측 deposits/supply(:1378-1401)·redeem-fee CR ratchet·redeem CR 상한 부재 — 코드 동결로 판정 불변 |
| **대시보드 시크릿 스캔** | ✅ 0매치 | docs/index.html `api_key/apiKey/secret/mnemonic/password/bearer` grep 0 |

**신규 게이트**: ☐338(가격-기록 트리거 인벤토리 — 가격 상태를 기록 가능한 모든 상태천이 열거 + 한계 스팟가 증명 + EMA 입력 편차 상한) · ☐339(검증 위임 계약 — 서드파티 검증 원시체 통합 시 도메인 일치 증명 + 코드 계약 기준 + 전체 형식 독립 검증) · ☐340(TWAP 누적 드리프트 상한 — per-update 클램프와 별도 N-슬롯/시간 창 누적 편차 상한 + 오프라인 독립 피드 대조).

**블루팀 지시(캐리 재발행 + 신규 2)**:
① A6 CRITICAL day 126 — ProtocolState에 `mstb_mint` 필드 추가 + Redeem ctx `mint::authority`/`#[account(address = ...)]` 핀(기존 지시 승계)
② A212 방어 3택 1(12-09 승계): redeem 출구 CR 상한 require 또는 mint 분모 max(cr_target, live_CR) 동기화 또는 별도 fee accumulator — 최소 (c)+(a) 병행
③ HERMES-H1(캐리): keeper `HermesPostedUpdate`에 `posted_price_account` 필드 추가
④ serde_json `cargo update -p serde_json` ≥1.0.157(캐리·양 록 1.0.149) + p521/ecdsa 회전 점검 불요(트리 0매치 기록)
⑤ **신규(☐340 관련, LOW·강화 권고)**: TWAP 누적 편차 상한 추가 — 예: 12h 창 ±10% 초과 시 oracle-degraded 경로로 강등(현재 per-update 2.5% 클램프만 존재 — 키퍼 침해 시 (1.025)^N 래칫 개방)

**Sources**: attack-matrix 2026-12-12 배치 Sources와 동일 + 로컬 실측(lib.rs :77-78·:2650-2651·:692-745·:942-997·:2898·:3117-3134·:2320-2321·:2395-2396·:1360-1370 sed·grep 전문 · hermes.rs:61-69 · docs/index.html 시크릿 스캔 · misskim-skills git log).

## 2026-12-13 — 일일 점검 (A6 day 127 · PART B 전수 — 창 2026-12-11T18:00Z → 2026-12-12T18:00Z · 24h 정상)

**상태**: HEAD `23c0163`(2026-09-13) 불변 · dirty 40 안정 · lib.rs 161,059 bytes·mtime 2026-02-28 13:21:13(코드 평면 동결 승계) · 창 내 microstable .rs/Cargo 변동 0 · 전일 3레인 정상 실행(`f00b081`·`c4b44ea`·`ccfa7f4`) · 본 배치 PART A 커밋 `f2a1a76`.

| 벡터 | 판정 | 근거(전부 라인 직독) |
|------|------|------|
| **신규 — A218 epoch-저장 레이트 vs live 레이트 이중 사본 (Hylo 12-11 22:16Z, Solana)** | ⚠️ 부분방어(MEDIUM — PT-BLACK-1213-01) | 본체 ✅ 구조적 4중: (1) 환율 기반 담보 0 — 4볼트 전부 평가 스테이블(USDC·USDT·DAI·USDS) Pyth 직접 USD pubkey 핀(:97-100)·`exchange_rate\|xrate` 0·`LST\|JitoSOL\|mSoL\|stSOL` 0 (2) 기부-레이트 평면 0 — `.balance` 0매치, valuation = 장부 `total_deposits`(:3531-3535) (3) 선손실 풀 0 — `stability\|earn_pool\|first_loss\|socializ` 0매치, `rebalance`는 가중치만 갱신(:1608 — 자금 이동·손실 정산 0) (4) 가격 사본 단일·슬롯당 1회 갱신(:3124-3141)·소비 시점 편차 게이트 2.5%(:3588-3594) → 13% 갭 거부. 잔여: (5) **redeem `degraded_redeem_vaults < 4`(:1255)** — 3/4 편차·stale 볼트 허용, 보상 = 할인 하한 5%(:3811-3812)·상한 25%(:3809), 지급량은 `preview_redeem_from_vault(total_deposits, net, supply, discount)`(:1378-1401)로 토큰 단위 비례 → 가격이 수량을 바꾸지 않음(직접 추출 경로 아님) (6) **mint CR 분모 `total_collateral_value`(:3528-3541)가 미선택 3볼트 `v.price`를 무검증 소비** — `total_value ≥ new_supply×cr_target`(:1174-1178)인데 편차 검사는 선택 볼트만(:994 `require!(!selected_oracle_degraded)`·:997 `validate_spot_vs_twap`). LATENT 활성화 = Pyth 퍼블리셔 편차 또는 키퍼 게시 편차(HERMES-H1·A3 캐리로 수렴) — 평가 스테이블·Pyth 퍼블리셔 체계에서 공격자 도달 경로 현재 0 (7) 흐름 상한: redeem 1.5%/tx(:64·:1264-1270)·3%/slot(:62)·절대 2,500 MSTB/slot(:65)·점진 수수료(:1259) → Hylo 「12초 11회·1회차 9.11M USDC」의 구조적 상한 |
| **A6 (캐리)** | ❌ CRITICAL day 127 | :2320-2321 `#[account(mut, mint::authority = protocol_state)]` 핀 vs :2395-2396 bare `#[account(mut)]` mstb_mint — 재실증(ProtocolState에 mstb_mint 필드 부재는 11-30 확정 승계) |
| **A10 (캐리)** | ⚠️ HIGH day 127 | :1360-1370 `token::burn` CPI `authority: ctx.accounts.user`(:1366)·:1353-1357 자기참조 ATA 유도 — 재실증 |
| **HERMES-H1 (캐리)** | ⚠️ HIGH day 127 | hermes.rs:61-69 `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) — keeper 전체 `posted_price_account` 0매치 |
| **A212 (캐리)** | ⚠️ 부분방어(경제 HIGH) | :1025-1027 mint 정적 `cr_target` vs :1378-1401 redeem 실측 `deposits/supply` — 코드 동결으로 판정 불변 |
| **B45 (캐리)** | ❌ (배포 델타 축) | keeper 게이트 배선 main.rs:169(주 RPC)/:179(보조) → utils.rs:892 `enforce_upgrade_authority_pinning`(EXPECTED=none\|pubkey·불일치 하드페일 :1013-1034) → :896 `verify_upgrade_authority_immutable`(allowlist=warn 후 통과) — **신원만·기동 1회·programdata 바이트/slot 대조 0**(PT-ARCH-1129-01 캐리) |
| **☐278 벌칙-귀속 (캐리)** | ⚠️ | :574-632 `slash_agent` — 쿼럼 2-of-3(:580)·treasury 핀(:585)·50% 상한(:4153-4156)·100슬롯 쿨다운(:4158-4161) / `let _ = reason;` **실측 :632**(스킬 기재 :631 → 1행 교정)·`emit` 0·사유-실패 결합 require 0 · AgentStatus 비테스트 독자 6(482·506·534·559·4165·**4212 추가 실측** `== Active`) — `Slashed` 단독 구별 코드 0 → Slashed→Deregistered 전이 가능(자금 잠김 아님 — 11-27 결론 유지) |
| **회전/권한 평면 (캐리)** | ✅ 대칭 | `rotate_keeper_set` :1895-1924 — `require_keeper_quorum`(:1900)·2단계(`pending_keeper_set` :1911 → `KEEPER_ROTATION_DELAY_SLOTS=100` :133) — 회전 임계 = 자금 임계(2-of-3) |
| **록 핀 (드리프트 재실측)** | ⚠️ | quinn-proto 0.11.13(B83 HIGH·upstream 0.11.19) · rustls 0.21.12+0.23.36(☐182·**upstream 0.23.49가 12-11 창 내 릴리스** — RustSec 커밋 0이라 어드바이저리 미동록, 드리프트만) · tokio 1.49.0(☐205) · openssl 0.10.75(☐206 LOW·upstream 0.10.82) · serde_json 1.0.149(LATENT·≥1.0.157) · anchor-lang 0.31.1(릴리스 v0.32.3·v0.31.3·v0.30.4 전부 11-03 — #5321 미출시 31연착) |
| **대시보드 시크릿 스캔** | ✅ 0매치 | docs/index.html(30,413B) 외부 script src 0·innerHTML 0·eval 0·document.write 0·fetch 0·`api_key\|apiKey\|secret\|mnemonic\|password\|bearer` 0 |

**신규 게이트**: ☐347(환율 기반 가격 담보 승인 계약 — 단일 정준 레이트·기부 감지·선손실 자동 결제 상한·수수료>마진 검사) · ☐348(가격 편차 게이트의 leg 대칭 — 전 자산 흐름 동일 degraded 임계 + CR 분모 degraded 볼트 배제/min(price, twap)).

**블루팀 지시(신규 1 + 캐리 재발행)**:
① **신규 PT-BLACK-1213-01 (MEDIUM — Hylo A218 잔여)**: (a) mint의 CR 분모를 지키는 두 가지 중 택 1 — `require!(count_degraded_vaults(vaults, slot, MINT_ORACLE_STALENESS_MAX, HIGH_VOL_ORACLE_STALENESS_MAX) == 0, ErrorCode::OracleDegraded)` 추가, 또는 `total_collateral_value`(:3528-3541)에 클램프 인자를 넣어 `min(v.price, canonical_twap_price(v.price, v.twap_price))`로 계산 (b) redeem 완화형 게이트는 설계의도(출구-벌금)이므로 임계 강화(`< 4`→`< 2`) 또는 **degraded 볼트 수에 비례한 할인 하한 스케일**(현재 1~3개 전부 5% 고정 :3811-3812) 중 택 1 — Hylo형 「지급 leg 약한 게이트」의 선행 봉쇄 (c) 인스트럭션×가격게이트 매트릭스 테스트 고정(☐348).
② A6 CRITICAL day 127(캐리) — ProtocolState에 `mstb_mint: Pubkey` 영구 필드 추가 + Redeem ctx `#[account(address = protocol_state.mstb_mint)]`·`mint::authority` 대칭 핀 + 사용자 ATA-민트 constraint.
③ A212(캐리) — redeem 출구 CR 상한 require 또는 mint 분모 `max(cr_target, live_CR)` 동기화 또는 fee accumulator 분리 — 최소 (c)+(a) 병행.
④ HERMES-H1(캐리) — keeper `HermesPostedUpdate`에 `posted_price_account: Pubkey` 필드 추가 + Pyth 계정 결속 검증.
⑤ cargo update(양 록 동시) — serde_json ≥1.0.157 · rustls ≥0.23.49 · quinn-proto ≥0.11.19 · openssl ≥0.10.82 — 갱신 후 `cargo tree` 재확인.

**Sources**: https://bitquery.io/investigations/hylo-exploit-solana-stablecoin · https://onchainbeat.com/news/2026/12/hylo-triggers-emergency-pause-on-solana-protocol-as-hyusd-falls-to-81-cents/ · https://defi-due-diligence.com/news/hylo-exploit-hyusd-earn-pool/ · https://en.theblockbeats.news/flash/382487 · https://rektradar.xyz/briefs/web3-daily-exploits-12-dec-2026-hylo-5-2m-sol-rate-gap.json · https://crates.io/api/v1/crates/{quinn-proto,openssl,rustls,serde_json} · https://api.github.com/repos/coral-xyz/anchor/releases · https://api.github.com/repos/rustsec/advisory-db/commits?since=2026-12-11T18:00:00Z · 로컬 실측(lib.rs :60-82·:940-1001·:1168-1180·:1222-1296·:1353-1402·:1534-1618·:1895-1929·:2318-2322·:2393-2398·:3124-3145·:3176-3207·:3505-3640·:3784-3816 직독 · hermes.rs:61-69 · keeper utils.rs:892·:896-1034·main.rs:169/:179 · 양 `Cargo.lock` 파싱 · docs/index.html 스캔)
## 2026-12-14 — 일일 점검 (A6 day 128 · PART B 전수 — 창 2026-12-12T18:00Z → 2026-12-13T18:00Z · 24h 정상)

**상태**: HEAD `23c0163`(2026-09-13) 불변 · dirty 40 안정 · lib.rs 161,059 bytes·mtime 2026-02-28 13:21:13(코드 평면 동결 승계 — 4,669행) · 창 내 microstable .rs/Cargo 변동 0 · 전일 3레인 정상 실행(`f2a1a76`·`fa75237`·`6900674`) · 본 배치 PART A 커밋 `2f242c2`. 대시보드 docs/index.html 30438B·mtime 2026-02-28 05:08.

| 벡터 | 판정 | 근거(전부 라인 직독) |
|------|------|------|
| **신규 — A220 실행-취소 시차 자유옵션 (GMX Solana 12-05~06, 순손실 $420,067.30)** | ✅ NOT ACTIVE(구조적 — 방어-기제 grep으로 부재 실증) | (1) `cancel` lib.rs **0매치** · keeper/src **0매치** → 사용자 보유 중도 이탈 인스트럭션 부재 (2) 2단계 상태 기계 전부 **비-사용자**: 리밸런스 커밋-리빌 `commit_rebalance :1488`→`rebalance :1534`(`pending_rebalance_commit/slot/expiry` :1527-1529·:1581-1605)은 keeper 전용(쿼럼), 미리빌 = 만료 no-op·갱신은 가중치만(:1608 — 가치 이동 0), 리빌은 커밋 해시 결속(:1596-1601) → keeper가 취득하는 옵션 가치 0 (3) 키퍼 회전 pending(:1910-1925) = 거버넌스 전용·같은 쿼럼 덮어쓰기 (4) 사용자 자금 인스트럭션 3(mint :904·redeem :1208·claim_stake :636) 단일 tx 원자 체결 + redeem `min_out` 2사이트 → 체결 전 관측·이탈 창 부재. LATENT 활성화 = 주문록·지연 실행·경매 인스트럭션 도입 시 **취소 에지 설계**(☐352) |
| **신규 렌즈 — agave #17397 배포 평면(B45 족)** | ❌ (게이트 통과 — 신원만) | `program deploy <FILE> --buffer <ADDR>` 업그레이드가 쓰기 메시지 0건으로 **버퍼 기존 내용을 그대로 배포**(수정 = 빠진 바이트만 채운 뒤 업그레이드). Microstable 키퍼는 그런 배포(정당한 권한·정당한 CLI·의도와 다른 바이트)를 **구별할 수 없다** — 아래 B45 행의 「자기-증명/대상-증명 비대칭」 실측. 사고 미검증 패치 유래 → 레드 큐 인계(기법 명명은 레드) |
| **A6 (캐리)** | ❌ CRITICAL day 128 | :2320-2321 `#[account(mut, mint::authority = protocol_state)]` 핀 vs :2395-2396 bare `#[account(mut)]` mstb_mint — 재실증 · `ProtocolState.mstb_mint` 필드 부재 재확인(:2630-2660 구조체 범위) · `.mint ==` 검사 전체 0 |
| **A10 (캐리)** | ⚠️ HIGH day 128 | :1360-1369 `token::burn` CPI `authority: ctx.accounts.user`(:1366)·:1353-1357 자기참조 ATA 유도 — 재실증 |
| **HERMES-H1 (캐리)** | ⚠️ HIGH day 128 | hermes.rs:61-69 `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) — keeper 전체 `posted_price_account` 0매치 |
| **A212 (캐리)** | ⚠️ 부분방어(경제 HIGH) | :1025-1027 mint 정적 `floor(gross×SCALE/cr_target)` vs :1378-1381 redeem 실측 `total_deposits/supply` · 상한 :62-65(3%/slot·2%/tx·1.5%/tx·2,500 MSTB/slot) — 코드 동결으로 판정 불변 |
| **A218 / PT-BLACK-1213-01 (캐리)** | ⚠️ MEDIUM day 128 | `validate_spot_vs_twap` 호출 사이트 **1곳 = mint :997**(정의 :3588) · redeem :1255 `require!(degraded_redeem_vaults < 4, …)` 재확인 — leg 비대칭 불변 |
| **B45 / PT-ARCH-1129-01 (캐리 — 정밀화)** | ❌ (배포 델타 축) | 배선 main.rs:168 `verify_program_deployed` → utils.rs:822-894(program 계정 executable·owner=bpf_loader_upgradeable·길이·programdata 메타데이터 역직렬화 → :892 `enforce_upgrade_authority_pinning`) + main.rs:169(주)/:179(보조) → :896-931 `verify_upgrade_authority_immutable`. **신규 실측**: `UpgradeableLoaderState::ProgramData { upgrade_authority_address, .. }`(:880-883)가 **`slot`(마지막 배포 슬롯)을 패턴으로 폐기**, programdata ELF 바이트 해시 비교 **0** → 「신원만」 재확인. 키퍼의 sha256 증명 기계(:1913-1946 Cargo.lock `EMBEDDED_CARGO_LOCK_SHA256`·:48/:515 키 파일 PBKDF2·:1955-1999/:2070-2077 `KEEPER_BINARY_SHA256` env+파일 이중 검증)는 **전부 자기 자신**용 — **서비스 대상 프로그램은 무해시** = 「자기-증명 있음 · 대상-증명 없음」 비대칭. 기동 1회·주기 재검사 없음 그대로 |
| **☐278 벌칙-귀속 (캐리)** | ⚠️ | :574-632 `slash_agent` — 쿼럼 2-of-3(:580)·treasury 핀(:585)·50% 상한 / `let _ = reason;` :632·`emit!` 전체 **0**·사유-실패 결합 require 0 · AgentStatus 비테스트 독자 6(482·506·534·559·4165·4212 `== Active`)·`#[cfg(test)]` :4222 — `Slashed` 단독 구별 0 → Slashed→Deregistered 전이 가능(:481-486 — 자금 잠김 아님, 11-27 결론 유지) |
| **회전/권한 평면 (캐리)** | ✅ 대칭 | `rotate_keeper_set` :1895-1928 — `require_keeper_quorum`(:1900)·2단계(`pending_keeper_set` :1911 → `KEEPER_ROTATION_DELAY_SLOTS=100` :133) — 회전 임계 = 자금 임계(2-of-3) |
| **인스트럭션×게이트 매트릭스 (신규 전수 — #[program] :144-2626, pub fn 24)** | ✅ 권한 축 대칭 · ⚠️ 가격게이트 비대칭(A218 수렴) | `require_keeper_quorum` 직접 **15**(update_agent_score :491·promote :524·demote :549·slash :574·update_oracle :671·set_pyth_feed :761·update_oracle_pyth :819·commit_rebalance :1488·rebalance :1534·activate_circuit_breaker :1639·recover :1761·emergency_shutdown :1850·resume :1869·rotate :1895·manual_oracle :1930 = **16**, 모두 쿼럼) + `update_protocol_params :1621`은 `apply_protocol_param_update(…, keeper_one, keeper_two, …)`(:1628-1632, Signer 2 :2533-2534) 경유 · **가격 편차 게이트 = mint 1개뿐**(:994/:997) · redeem :1208은 `min_out`+`degraded<4` · 사용자 등록/해지 :434/:474 — PDA·본인 서명 결속 · `migrate_legacy_state :268` = `TRUSTED_INITIALIZER`(:272-276) · `devnet_force_reinit :2010` = `cfg(devnet-admin)`(기존 ☐ 결속) · `initialize :149` |
| **록 핀 (드리프트 재실측 — crates.io API)** | ⚠️ | quinn-proto 0.11.13(B83 HIGH·upstream **0.11.19**) · rustls 0.21.12+0.23.36(☐182·upstream 0.23.49 — 12-11 릴리스·어드바이저리 미동록) · tokio 1.49.0(☐205) · openssl 0.10.75(☐206 LOW·upstream **0.10.82**) · serde_json 1.0.149(LATENT·≥1.0.157) · anchor-lang 0.31.1(양 록 — 릴리스 v0.32.3·v0.31.3·v0.30.4 전부 11-03, #5321 미출시 **32연착**) · curve25519-dalek 4.1.3(+3.2.0)·ed25519-dalek 1.0.1(어드바이저리 창 내 0) |
| **대시보드 시크릿 스캔** | ✅ 0매치 | docs/index.html(30438B) 외부 script src 0(로컬 script src 2)·innerHTML 0·eval 0·document.write 0·fetch 0·`api_key\|apiKey\|secret\|mnemonic\|password\|bearer` 0 |

**신규 게이트**: ☐352(비원자 2단계 흐름의 취소-에지 게이트 — 취소 인스트럭션 미두기 또는 취소 비용 또는 체결 시점 가격 확정) · ☐353(사고-후 수정의 체인·오더유형 전수 확장 점검).

**블루팀 지시(신규 1 + 캐리 재발행)**:
① **신규 PT-BLACK-1214-01 (MEDIUM — B45/PT-ARCH-1129-01 정밀화 · agave #17397 근거)**: 키퍼에 **대상-증명** 추가 — (a) `verify_program_deployed`(utils.rs:822-894)에서 `ProgramData { upgrade_authority_address, slot }`로 `slot`을 **폐기하지 않고** 읽어 `MICROSTABLE_EXPECTED_LAST_DEPLOY_SLOT`(env)와 대조 — 불일치 시 `enforce_`와 동일한 하드페일 (b) 더 강한 형태: programdata ELF 바이트(`data[METADATA_LEN..]`)의 sha256을 빌드 산출물 해시(`KEEPER_PROGRAM_SHA256` env+파일 이중 검증 — 이미 있는 `resolve_expected_binary_sha256` :1955-1999 패턴 재사용)와 대조 (c) 기동 1회가 아니라 **주기 재검사**(기존 지시 승계 — 워치독 루프에 `slot` 변경 감지 훅) (d) `security/program-immutability-proof.txt`에 실측값(programdata 주소·slot·ELF 해시) 기재 — 현재는 절차·명령만 있는 **주장** (e) 배포 절차에 `--buffer` 재개 배포 시 **배포 후 `solana program dump` 해시 대조** 단계 추가(#17397 이전 CLI는 파일≠버퍼를 오류 없이 배포).
② A6 CRITICAL day 128(캐리) — ProtocolState에 `mstb_mint: Pubkey` 영구 필드 추가 + Redeem ctx `#[account(address = protocol_state.mstb_mint)]`·`mint::authority` 대칭 핀 + 사용자 ATA-민트 constraint.
③ A212(캐리) — redeem 출구 CR 상한 require 또는 mint 분모 `max(cr_target, live_CR)` 동기화 또는 fee accumulator 분리.
④ HERMES-H1(캐리) — keeper `HermesPostedUpdate`에 `posted_price_account: Pubkey` 필드 추가 + Pyth 계정 결속 검증.
⑤ PT-BLACK-1213-01(캐리) — mint CR 분모에 전 볼트 degraded 검사 또는 `min(price, twap)` 클램프 + redeem 완화형 할인의 degraded 수 비례 스케일.
⑥ cargo update(양 록 동시) — serde_json ≥1.0.157 · rustls ≥0.23.49 · quinn-proto ≥0.11.19 · openssl ≥0.10.82 — 갱신 후 `cargo tree` 재확인.
⑦ ☐278(캐리) — `slash_agent`의 `reason: [u8; 32]`를 실패 이벤트(관측된 실패 레코드 해시)에 결속하는 require + `emit!` 추가(현재 0).

**Sources**: https://tg.me/gmx_announcements/1292 · https://mempoolbrief.com/articles/gmx-loses-420-067-to-solana-arbitrage-exploit · https://github.com/anza-xyz/agave/commit/baa14fc9 · https://crates.io/api/v1/crates/{quinn-proto,openssl,rustls} · https://api.github.com/repos/coral-xyz/anchor/releases · https://api.github.com/repos/rustsec/advisory-db/commits?since=2026-12-12T18:00:00Z · 로컬 실측(lib.rs :144-2626 인스트럭션 전수 · :474-489·:574-632·:904-1001·:1208-1270·:1353-1369·:1378-1381·:1488-1610·:1621-1632·:1895-1928·:2318-2322·:2393-2396·:2530-2535 직독 · `cancel` 전수 grep 0 · hermes.rs:61-69 · keeper utils.rs:822-894·:896-931·:1003-1031·:1913-1999·:2070-2077 · main.rs:166-181 · 양 `Cargo.lock` 파싱 · docs/index.html 스캔)


## 2026-12-15 — 일일 점검 (A6 day 129 · PART B 전수 — 창 2026-12-13T18:00Z → 2026-12-14T18:00Z · 24h 정상)

**코드 상태(불변 재실측)**: `solana/programs/microstable/src/lib.rs` **161,059B · mtime 2026-02-28 13:21:13** · HEAD `23c0163` · dirty 40 · keeper/Cargo.lock 부재 **day 36** · 대시보드 `docs/index.html` 30,413B — 외부 `<script src>` **0** · 로컬 script src 2 · innerHTML/document.write/eval/fetch/XMLHttpRequest/new Function/importScripts/location.href/postMessage **전부 0**.

**오늘 배치 렌즈(PART A)**: A223(Aquarius 부호 변환 × 상대 토큰 no-op 성공) · 퍼플 큐 인계 3(Bebop·IOTA EVM·Aquarius) · RUSTSEC 0673(slack-morphism 유효값 누출)·0674(uu_split 경로 TOCTOU)·0676(s2n-quic DoS) 관측-갭 회복 · 0675(ecdsa P-521 비트-윈도우 회귀) · agave #17066/#17064(방어-한계 상향)·#17404(경계 클램프).

| **벡터** | **판정** | **근거(코드 직독)** |
|---|---|---|
| **A6 — Mint Authority 비대칭**(캐리) | ❌ **CRITICAL day 129** | `:2320 #[account(mut, mint::authority = protocol_state)]`(Deposit) vs `:2395 #[account(mut)]`(Redeem) — 비대칭 불변 · `ProtocolState`에 `mstb_mint` 필드 부재(재실측 승계) |
| **A10 — Burn CPI 권한**(캐리) | ⚠️ HIGH day 129 | `token::burn` `authority: user` `:1360-1369` · ATA는 전달받은 민트 기준 유도 `:1353` |
| **HERMES-H1 — 서명 페이로드 필드 결속**(캐리 + **Bebop 수렴**) | ⚠️ HIGH day 129 | `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature — hermes.rs:61-69) · `posted_price_account` 부재 — 「서명이 소비자가 읽는 모든 필드를 결속하는가」 축이 Bebop MM 서명 결함의 범용 통제문과 동일 |
| **A212 — 환전 커브 비-역변환**(캐리) | ⚠️ 경제 HIGH day 129 | mint 정적 `cr_target` `:1025-1027` vs redeem 실측 `preview_redeem_from_vault(total_deposits, net, supply_before)` `:1378-1401` · 흐름 상한 2%/1.5% `:63-64` |
| **B45 / PT-BLACK-1214-01 — 배포-증명**(캐리) | ❌ + MEDIUM | `verify_program_deployed` 호출 main.rs:168·:178 · `UpgradeableLoaderState::ProgramData {` :880·:992 — `slot` 폐기 · ELF 해시 **0**(워드바운드 재실측 — 앞선 `elf` 7매치는 `self` 오탐) · `KEEPER_BINARY_SHA256` 5(utils.rs) |
| **PT-BLACK-1213-01 — 가격 편차 게이트 leg 비대칭**(캐리) | MEDIUM | `validate_spot_vs_twap` 호출 사이트 **1곳**(:997 mint) · redeem은 `degraded_redeem_vaults < 4`(:1255) |
| **☐278 — 벌칙-귀속**(캐리) | ⚠️ | `let _ = reason;` **:632** · `AgentStatus::Active` 독자 :4212(비테스트 마지막) |
| **A223 — 선징수-후환급 부호 변환 × 상대 토큰 no-op 성공**(신규 렌즈) | ✅ **NOT ACTIVE(구조적)** | 부호 평면 부재: `as i64|as i32|as i128|i64::from` **0** · 캐스트 3곳(`:3585`·`:3775`·`:3801`) 전부 `.min(SCALE as u128) as u64` 클램프-후 축소 · `max_*` 5개(`:908`·`:1537`·`:2652`·`:2653`·`:2756`) 전부 u64 · `checked_*` 49 · `wrapping_*` 0 · 선징수-후환급 패턴 부재(mint 정확 징수·수수료는 산출물 차감 :1028 · redeem 정확 소각 :1360-1370) · 상대 토큰 = 레거시 SPL 핀 ×2(:2331·:2401). **LATENT**: Token-2022 전송 훅 · `max_*` 부호형화 · 「최대치 선징수-차액 환급」 오더 도입 |
| **RUSTSEC-2026-0673 — 검증 실패가 유효값을 에러에 싣는다**(신규 렌즈) | ✅ 방어됨(**시험 미결속 → ☐357**) | keeper 비테스트 코드 `bail!/anyhow!/warn!/error!/ensure!/context!` + `{}` + `expected|actual|computed|got|want` 동반 **0** · `format!` 에 `hash|secret|hmac|nonce|seed|to_bytes` **0** · `verify_keypair_integrity` 실패 메시지 pubkey만(utils.rs:710) — `observed`(:707)·`expected`(:704) digest 미출력 |
| **RUSTSEC-2026-0674 — 경로 검사→재개방 TOCTOU**(신규 렌즈) | ✅ unix / **LATENT 비-unix** + 11-28 MEDIUM 수렴 | `load_keypair_secure`(utils.rs:341-353): 경로 정책(:355) → `open_keypair_file` → **fd 기준** `validate_keypair_file_security`(:344·`:396 file.metadata()`) → 같은 핸들 `read_to_end`(:442-447) · unix = `libc::O_NOFOLLOW | O_CLOEXEC` **원자 개방**(:376) · **`symlink_metadata → File::open` 순차 패턴은 `#[cfg(not(unix))]` 폴백(:381-393)에 잔존** · 핀(:673-685)은 로드된 바이트 기준 → 로드 전 교체 통과(기존 MEDIUM) |
| **RUSTSEC-2026-0675 — ecdsa P-521 prehash 비트-윈도우** | 전량 트리 밖 | 양 록 `ecdsa` **0**(`signature 1.6.4` 트레이트만 — 양성 재확인: serde_json 1.0.149 스윕 정상) · lib.rs `ecdsa|p521|secp256k1|k256|p256|curve25519|ed25519|rsa` **0** |
| **RUSTSEC-2026-0676 — s2n-quic QUIC 자원 고갈** | 전량 트리 밖(B83 족 좌표) | 양 록·keeper `Cargo.toml` `s2n|quinn` **0** — 키퍼는 RPC 클라이언트, TPU/QUIC 평면 부재. B83(quinn-proto 0.11.13 HIGH)의 QUIC 족 2번째 좌표 |
| **Bebop — MM 서명 결함(RCA 미공개)** | WATCH → **HERMES-H1 수렴** | 어떤 검사가 실패했는지 미공개(OAK 명시) → named 금지 · 범용 통제문(서명이 maker·taker·수량·nonce·만료 전부 결속) = HERMES-H1 축 |
| **IOTA EVM — 크로스체인 USDT(RCA 미공개)** | WATCH · 평면 **NOT ACTIVE(구조적)** | lib.rs `wormhole|bridge|cross_chain|cctp|layerzero|axelar` **0매치** |
| **agave #17066/#17064 — 방어-한계 상향**(unstaked 연결 3000→4000 · unstaked TPS 400→1000) | **NOT ACTIVE(구조적)** · 레드 큐 | TPU streamer 부재 · A217과 같은 통제 평면의 반대 방향(디폴트 완화) |
| **agave #17404 — direct-io `read_limit` 너머 노출** | N/A | 키퍼 파일 읽기에 `read_limit` 개념 부재(`read_to_end` :444 등) — 각주 |
| **록-핀 드리프트**(캐리) | ⚠️ 부분방어 | quinn-proto 0.11.13(upstream 0.11.19) · rustls 0.21.12/0.23.36(0.23.49) · openssl 0.10.75(0.10.82) · tokio 1.49.0 · anchor-lang 0.31.1(**patch-unreleased 33연착**) · serde_json 1.0.149 LATENT |

**신규 CRITICAL/HIGH: 0** — 금일 판정 전량 기존 캐리(A6 CRITICAL day 129 · A10/HERMES-H1/B83 HIGH · A212 경제 HIGH · B45/☐182/☐205/☐206 부분방어). 신규 렌즈 6개가 새 미아를 만들지 않음(A223·0673 구조적 ✅ · 0674 기존 MEDIUM 수렴 · Bebop HERMES-H1 수렴 · 0675/0676 트리 밖).

**블루팀 지시(우선순위 — 기존 캐리 유지 + 신규 2항)**:
1. **[CRITICAL·day 129] A6**: `:2395`에 `mint::authority = protocol_state` 대칭 핀 · `user_mstb_ata.mint == mstb_mint.key()` require · `ProtocolState.mstb_mint: Pubkey` 영구 필드.
2. **[HIGH·day 129] A10**: burn 헬퍼에 민트-ATA 결속 검사 추가(전달받은 민트가 아닌 상태에 저장된 민트 기준).
3. **[HIGH·day 129] HERMES-H1**: `HermesPostedUpdate`에 `posted_price_account: Pubkey` 추가 + 서명 다이제스트에 **소비자가 읽는 전 필드 결속** 확인(Bebop 통제문 — 필드 1개라도 다이제스트 밖이면 그 필드는 무결성 밖).
4. **[MEDIUM·신규 ☐357] 검증-실패 경로 산출물 결속**: (a) keeper 검증 함수 실패 가지의 에러/로그 인자 식별자 열거 + 비공개 유도값(digest·hash·hmac·nonce·seed) **원천 금지 목록** 정적 게이트(현재 0매치를 테스트로 동결) (b) 에러 타입 `#[derive(Debug)]` 구조체의 비교-대상 필드 전수 (c) 트리거 = 새 검증 함수·에러 필드 추가·로그 레벨 상향.
5. **[MEDIUM·신규 ☐358] 선징수-후환급·부호형·토큰-의미 결속**: (a) 캐스트 전수를 클램프-후 축소 형태만 허용하는 테스트(현재 3곳) (b) `max_*`/`min_*` 파라미터 u64 결속 테스트 (c) 「최대치 선징수-차액 환급」 오더 유형 도입 시 설계 계약 3조(풀 측 상한 클램프 · `checked_sub`+양수 · **토큰-의미 패리티 시험** — 표준 SPL이 거부하는 입력에 래퍼·훅도 `Err`) (d) Token-2022/전송 훅은 (c)③ + `token::ID` 핀 대체를 먼저.
6. **[LOW·0674] 비-unix 폴백 정리**: `open_keypair_file`의 `#[cfg(not(unix))]` 가지(:381-393)에 **열린 fd 재검증**(이미 `validate_keypair_file_security`가 수행 — 폴백 경로에서도 호출됨을 테스트로 결속) 또는 **컴파일 거부**(`compile_error!` — 키퍼는 unix 전용이면 폴백 자체를 제거). unix 경로 `O_NOFOLLOW|O_CLOEXEC`(:376)는 **변경 금지**(TOCTOU 봉쇄의 전부).
7. **[기존 MEDIUM 캐리] 11-28 핀**: `pin_keypair_integrity`가 로드된 바이트 기준 → 파일-단 위 변조는 못 잡음 — 로드 전 파일 해시를 신뢰 앵커(env/설정)와 대조하는 **재유도 검증** 추가 시 ⚠️→✅ 갱신.
8. **[기존] B45/PT-1214-01·PT-1213-01·☐278·A212·B83·☐182/☐205/☐206·serde_json `cargo update -p serde_json ≥1.0.157`** — 전일 지시 승계(변경 0).

- Source: `microstable/solana/programs/microstable/src/lib.rs`(:63-64·:908·:997·:1025-1028·:1255·:1353-1369·:1376-1401·:1537·:2318-2322·:2393-2398·:2652-2653·:2756·:3585·:3775·:3801·:4210-4213) · `microstable/solana/keeper/src/utils.rs`(:341-353·:355-362·:375-402·:442-447·:673-717·:880·:992) · `hermes.rs:61-69` · `main.rs:168-179` · `microstable/docs/index.html` · `microstable/Cargo.lock` + `microstable/solana/Cargo.lock`(양 록) · 어드바이저리 본문 raw.githubusercontent.com/rustsec/advisory-db (0673·0674·0675·0676) · agave #17066/#17064/#17404/#17415 커밋 API · https://lumenloop.com/news/ultra-token-aquarius-post-mortem-december-6-incident · https://onchainattack.org/document/examples/2026-12-bebop-settlement-contract-signature-validation-market-maker-drain/ · https://tree.news/news/update-on-iota-evm-following-the-security-incident-on-iota-evm-on-december-6-g6nlgkj12b1a · https://api.llama.fi/hacks · https://hacked.slowmist.io/en/

## 2026-12-16 — 일일 점검 (A6 day 130 — 코드 130일째 불변 · lib.rs 161,059B mtime 2026-02-28 13:21:13 · HEAD `23c0163` · dirty 40 · keeper utils.rs 2,086행 mtime 2026-02-28 12:45:52 · keeper/Cargo.lock 부재 day 37)

**창**: 2026-12-14T18:00Z → 2026-12-15T18:00Z. **오늘의 렌즈**: A225(실패 수신 메시지의 부속 전달 단계 생존 — Dymension Hub) · A226(대손 WriteOff = AMM 리저브 변경 → 자기청산 스팟 점프 — OmniPair V1) · A153 강화(NiftyConnect) · agave #17406(tlv-account-resolution 힙 고갈) · RustSec 0677~0682. 전 벡터 코드 직독 판정(보고서 기반 판정 0).

| 벡터 | 판정 | 근거(실측 좌표) |
|---|---|---|
| **A6** | ❌ **CRITICAL (day 130)** | :2320 `#[account(mut, mint::authority = protocol_state)]`(Deposit) vs **:2395 `#[account(mut)]`**(Redeem 미핀) · `ProtocolState`에 `mstb_mint` 필드 부재 · burn helper :1353 전달받은 민트 기준 ATA 유도 · `user_mstb_ata.mint == mstb_mint.key()` 검사 **0** · `assert_invariants` :3505 장부↔vault만 대조. **불변(bytes+mtime)**. |
| **A10** | ⚠️ **HIGH (day 130)** | burn CPI :1360-1369 `authority: ctx.accounts.user`(:1366) — 사용자 서명으로 타인 민트 소각 가능 경로(A6과 곱). |
| **HERMES-H1** | ⚠️ **HIGH (day 130)** | `HermesPostedUpdate` **7필드**(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) · `posted_price_account` **부재** · **신규 실측**: `oracle.rs:530-532`가 `prev_publish_time`·`ema_price`·`ema_conf`를 **명시적으로 미소비**(`let _ =`) — 소비 결속 밖 필드의 공식 목록(소비로 전환 시 다이제스트 결속 필수). |
| **A212** | ⚠️ **부분방어(경제 HIGH)** | :63-64 per-tx 2%/1.5% · :1025-1027 mint 분모 **정적 `cr_target`** · :1378-1401 redeem **실측 `total_deposits`/`supply_before`** · redeem 구간(:1208-1480) **CR 상한 grep 0** · **A226 수렴**: redeem fee 갇힘이 `deposits/supply`를 바꿈 = 「회계 쓰기가 환율 상태를 겸함」의 Microstable 인스턴스. |
| **A225 (신규 named)** | ✅ **NOT ACTIVE(구조적)** + 키퍼 **LOW 1** | 온체인: Solana CPI 원자성 · lib.rs **`let _ =` 1곳뿐**(:632 `reason` — 비-Result) → **Result 폐기 0** · raw `invoke` **2곳**(:446·:3002) 전부 정적 system transfer · `invoke_signed` 0 · 크로스체인 메시지 평면 0 · 회전 경로 약한 링크 0. 키퍼: **`utils.rs:670 let _ = key_usage_policy_state().set(policy)`** — `OnceLock::set` Err(이미 초기화)을 조용히 폐기 → **정책 갱신 미적용 상태로 진행(LOW)** · `let _ = register_secondary_rpc_success()` 6곳(main.rs:154·monitor.rs:200·oracle.rs:145/271·rebalance.rs:164·watchdog.rs:90) = **bool 폐기**(비-Result·무해) · `send_instructions` 호출 **11곳**(agent_loop.rs:171/346·hermes.rs:217·main.rs:801·monitor.rs:287·oracle.rs:347/762·rebalance.rs:264/419/478/798·watchdog.rs:231)에 `.ok();`·`unwrap_or_default()` 삼킴 **0**. |
| **A226 (신규 named)** | ✅ **NOT ACTIVE(구조적)** | CDP(담보→민트) · AMM/렌딩 리저브 부재 · `write_off\|bad_debt\|socializ` **0** · `liquidat` 2히트 = `AgentRole::Liquidator` 라벨만(:2684·:4290) · 슬래시(☐278)는 **lamports 평면**(`treasury_info.try_borrow_mut_lamports` :617-623)만 → 토큰 분자 비접촉. **가격 분자 쓰기 사이트 실측**: `total_supply` **3**(:178·:1201·:1470 — :4044/:4086은 `== 0` 읽기) · `usd_balance` **2**(:1192·:1465) · `total_deposits` **6**(:1127/:1135/:1143/:1151·:3106·:3895). |
| **A153 강화(NiftyConnect)** | ✅ **NOT ACTIVE(구조적)** | `approve\|Approve\|delegate\|set_authority\|SetAuthority` **0** · 대시보드 `innerHTML`/`document.write`/`eval`/`fetch`/**외부 script src** 전부 **0**(로컬 `<script src` 2 · 30,438B). |
| **#17406 tlv-account-resolution** | ⚠️ **LATENT(LOW)** | 핀 **root 0.9.0 · solana 0.9.0+0.10.0**(전부 <0.11.4 수정 · 0.11.1의 「메타 1개마다 벡터 재구축」 계열 이전) · 프로그램 `transfer_hook\|extra_account\|tlv_account` **0** → 경로 부재 · `spl-transfer-hook-interface` 양 록 존재(anchor/spl-token-2022 경유) — Token-2022/전송 훅 도입 시 활성화 조건. |
| **A83·D33 강화(0682·0677~0681)** | ✅ **트리 밖** | fips204·bsr58·hesk·basek·toxid·pathfold 양 록 **0**(serde_json 1.0.149 양성 재확인 — 12-08 규칙). |
| **PT-BLACK-1213-01** | ⚠️ **MEDIUM 캐리** | `validate_spot_vs_twap` 호출 **1곳**(:997) · 정의 :3588 · redeem은 :1255 `degraded_redeem_vaults < 4` 완화형 · **A226 각주**: OmniPair의 「가드=EMA·스왇=스팟」 이중 가격이 「인스트럭션×게이트 매트릭스」의 타 프로토콜 실증. |
| **PT-BLACK-1214-01 / B45** | ⚠️ **MEDIUM 캐리** | `verify_program_deployed` utils.rs:**880-883 `..` 폐기**(slot 미대조) · ELF 워드바운드 grep **0** · `KEEPER_BINARY_SHA256` 자기-증명 :1964-1991(env+파일 이중) · 배선 main.rs:168-169(주)·:178-179(보조) — 「자기-증명 있음·대상-증명 없음」. |
| **☐278** | ⚠️ **MEDIUM 캐리** | :632 `let _ = reason;` · `capped_slash_amount` :4153-4156(50%) · `slash_cooldown_elapsed` :4158-4161(100슬롯) · `AgentStatus` 독자 **6곳**(:482 ≠Deregistered·:506/:534/:559/:4212 ==Active·:4165 ==Deregistered) — `Slashed`만 구별하는 코드 **0**(Slashed→Deregistered 전이 가능). |
| **회전/권한 평면** | ✅ | `rotate_keeper_set` :1895-1924 · `KEEPER_ROTATION_DELAY_SLOTS=100`(:133) · 쿼럼 2-of-3 — 회전 임계값 = 파라미터 임계값(A225의 「회전 경로 ≪ 자금 경로」 약한 링크 **0**). |
| **록 핀** | B83 **HIGH** · ☐182 · ☐205 · ☐206 LOW 캐리 | quinn-proto **0.11.13**(upstream 0.11.19) · rustls **0.23.36**(0.23.49) · tokio **1.49.0** · openssl **0.10.75**(0.10.82 — 패치 목표 0.10.80 초과 드리프트) · anchor-lang **0.31.1**(A157/A158/A164/A177 잠복 · patch-unreleased **34연착**) · serde_json 1.0.149 LATENT(`cargo update -p serde_json ≥1.0.157`). |

**신규 CRITICAL/HIGH: 0** · 신규 LOW 1(키퍼 OnceLock 정책 재설정 조용한 무시) · LATENT LOW 1(tlv-account-resolution).

**블루팀 지시**:
1. **[CRITICAL·day 130] A6**: ① :2395 `#[account(mint::authority = protocol_state)]` 대칭 핀 ② `user_mstb_ata.mint == mstb_mint.key()` require ③ `ProtocolState.mstb_mint: Pubkey` 영구 필드 + `require_keys_eq!`.
2. **[HIGH·day 130] A10**: burn `authority`를 `user` → 프로그램 PDA(` signer_seeds = [b"mstb_burn", protocol_state]`) 또는 **mint 권한 = protocol_state 하에서 프로그램이 서명**하는 구조로 전환(A6 수정과 동일 커밋).
3. **[HIGH·day 130] HERMES-H1**: `HermesPostedUpdate`에 `posted_price_account: Pubkey` 추가 + 서명 다이제스트에 **소비자가 읽는 전 필드 결속** 확인 + **oracle.rs:530-532의 미소비 3필드(`prev_publish_time`·`ema_price`·`ema_conf`)를 결속 밖 목록으로 명시**(소비로 전환하는 커밋은 다이제스트 포함을 강제 — 테스트로 결속).
4. **[HIGH·경제/A212 ← A226 수렴]**: redeem 구간(:1208-1480) **CR 상한** 또는 mint 분모 `max(cr_target, live_CR)` + **redeem fee 누적기 분리**(수수료가 `deposits/supply` 비율을 바꾸지 않게) — 「회계 쓰기 ≠ 환율 상태」의 Microstable 수정(OmniPair A226의 교훈: 상각/회계 기록이 가격 분모를 쓰지 않게).
5. **[MEDIUM·신규 ☐362] 실패 단계의 부속 효과 원자성 결속**: (a) lib.rs `let _ =` 사이트 **1곳**을 테스트로 동결 + **Result 폐기 금지** 정적 게이트(`let _ = …?;`·`let _ = ….ok();`·`let Ok(` 뒤 지급 단계 — 현재 0매치 동결) (b) raw `invoke` **2곳**(:446·:3002) 정적 타깃 결속 + 3번째 사이트 추가 시 실패 (c) `send_instructions` **11곳**의 `?`/`match` 전파 결속(`.ok();`·`unwrap_or_default()` 삼킴 0 유지) (d) **`set_key_usage_policy`(utils.rs:669-671)가 `Result`를 돌려주고 호출자가 `Err`를 로그/에스컬레이션** — 현재 `let _ = …set(policy)`는 정책 갱신을 조용히 버림(**LOW — 신규**) (e) 트리거 = CPI 추가·`let _ =` 추가·주/보조 RPC 동시 전송·정책 재적재 로직 추가.
6. **[MEDIUM·신규 ☐363] 회계 기록 ≠ 가격 상태 결속**: (a) 가격 분자 **쓰기 사이트 전수 동결**(`total_supply` 3·`usd_balance` 2·`total_deposits` 6) (b) **벌칙·상각·대손 경로가 분자를 쓰지 않음** 결속(`slash_agent` lamports 평면만 · `write_off|bad_debt` 0 유지) + 청산/상각 엔진 도입 시 **별도 bad-debt 계정** 설계 계약 (c) A212 수정(4항)과 **동일 커밋** 처리 (d) 트리거 = redeem 수수료 정책 변경·분자 쓰기 추가·벌칙 자금 원장 전환(lamports→토큰).
7. **[LOW·LATENT #17406]**: 전송 훅 미사용 상태에서는 지연 허용 — **Token-2022/전송 훅 도입 시 `cargo update -p spl-tlv-account-resolution ≥0.11.4` 선행**(☐358(d) 선행조건에 추가). 선제 업데이트는 메이저-마이너 점프(0.9.0→0.11.4)이므로 anchor 버업과 묶어서.
8. **[기존 MEDIUM 캐리]**: 11-28 핀(`pin_keypair_integrity` 로드 전 파일 해시 재유도 검증 → ⚠️→✅) · PT-1213-01(redeem 가격 게이트 — `validate_spot_vs_twap` 호출 사이트 2곳으로) · PT-1214-01(programdata ELF 해시·slot 대조 추가).
9. **[기존]** B45/☐278/A212/B83/☐182/☐205/☐206/serde_json `cargo update -p serde_json ≥1.0.157` — 전일 지시 승계(볕인 0).

- Source: `microstable/solana/programs/microstable/src/lib.rs`(:178·:446·:617-632·:997·:1127-1151·:1192·:1201·:1255·:1353-1369·:1465·:1470·:1895-1924·:2318-2322·:2393-2398·:2684·:3002·:3106·:3505·:3895·:4044·:4086·:4153-4161·:4212·:4290) · `microstable/solana/keeper/src/utils.rs`(:157-167·:664-671·:878-884·:892·:1003·:1964-1991) · `oracle.rs`(:145·:271·:347·:530-532·:762) · `main.rs`(:154·:168-179·:801) · `agent_loop.rs`(:171·:346) · `hermes.rs`(:217·HermesPostedUpdate) · `rebalance.rs`(:164·:264·:419·:478·:798) · `monitor.rs`(:200·:287) · `watchdog.rs`(:90·:231) · `microstable/docs/index.html`(30,438B) · `microstable/Cargo.lock` + `microstable/solana/Cargo.lock`(양 록 — spl-tlv-account-resolution 0.9.0/0.10.0) · https://anceta.com/research/dymension-hub-exploit-786-accounts-traced · https://www.systemdigits.com/blog/84-seconds-786-wallets-the-idle-chain-that-drained-the-dymension-hub · https://olympix.security/exploits/omnipair-hack-how-olympix-would-have-prevented-the-165k-loss · https://github.com/omnipair/omnipair-rs/commit/a78e3149dff0a0efe7b36879ea51ef1ee4eb9409 · https://onchainbeat.com/news/2026/12/old-niftyconnect-contract-flaw-drains-at-least-29-nfts/ · https://stalkchain.com/news/lavarage-exploit-solana-lending-pools-tornado-cash · https://defillama.com/protocol/choice-exchange-clmm · https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/fips204/RUSTSEC-2026-0682.md · https://github.com/anza-xyz/agave/pull/17406 · https://hacked.slowmist.io/ · https://rektradar.xyz/web3-daily-exploits-15-dec-2026-dymension-lavarage-omnipair/

## 2026-12-17 — 일일 점검 (A6 day 131 — 코드 131일째 불변 · lib.rs 161,059B mtime 2026-02-28 13:21:13 · HEAD `23c0163` · dirty 40 · keeper utils.rs 2,086행 mtime 2026-02-28 12:45:52 · keeper/Cargo.lock 부재 day 38)

**창**: 2026-12-15T18:00Z → 2026-12-16T18:00Z. **오늘의 렌즈**: A229(탈취 권한의 공개 전환 — PoolTogether Pod, EIP-7702 → Multicall3) · A225 감점 해제(Dymension 공식 PM — fix-introduced regression) · Initia 12-16(WATCH — VM 레벨 「임의 주소 인증」→ 거버넌스 주소 사칭 → 브리지 출구 리밋 해제) · CVE-2026-84996(B116/A183 — inner-instruction 이벤트 위조, 읽기 전용 인스트럭션 가젯) · lo0p(A3 — 크레딧 위임 플래시 · renounce = 대응 포기) · Initia 11-09 공식 보고서(서비스 정지 ≠ 키 폐기). 전 벡터 코드 직독 판정(보고서 기반 판정 0).

| 벡터 | 판정 | 근거(실측 좌표) |
|---|---|---|
| **A6** | ❌ **CRITICAL (day 131)** | :2320 `#[account(mut, mint::authority = protocol_state)]`(Deposit) vs **:2395 `#[account(mut)]`**(Redeem 미핀) · `mint::authority` 핀 **1곳뿐**(:2320) · `ProtocolState`(:2628~)에 `mstb_mint` 필드 **부재 재확인**(`pub mstb_mint:` 선언 2곳 = ctx 구조체 :2321·:2396만) · burn helper :1353 전달받은 민트 기준 ATA 유도(`mstb_mint.key()` 2곳 = ATA 유도 전용 :1086·:1353) · `user_mstb_ata.mint` 비교 **0** · `assert_invariants` 장부↔vault만 대조. **불변(bytes+mtime)**. |
| **A10** | ⚠️ **HIGH (day 131)** | burn CPI :1360-1369 `authority: ctx.accounts.user`(:1366) — 사용자 서명으로 타인 민트 소각 가능 경로(A6과 곱). |
| **HERMES-H1** | ⚠️ **HIGH (day 131)** | `HermesPostedUpdate` **7필드**(hermes.rs:61-69 — symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) · `posted_price_account` keeper 전체 **0** · `oracle.rs:530-532` 미소비 필드 3(승계). |
| **A212** | ⚠️ **부분방어(경제 HIGH)** | :63-64 per-tx 2%/1.5% · :1025-1027 mint 분모 **정적 `cr_target`** · :1378-1401 redeem **실측 `total_deposits`/`supply_before`** · redeem 구간 CR 상한 grep **0** · `total_supply` 쓰기 3곳(:178·:1201·:1470) 불변. |
| **A229 (신규 named)** | ✅ **NOT ACTIVE(구조적)** | Solana EOA에 **위임 프리미티브 부재** — 키퍼 키는 네이티브 베어러(A229 ②단계 「공표」가 **기본 상태**) · 실질 방어 = 쿼럼 2-of-3 `rotate_keeper_set` :1895-1924 · `KEEPER_ROTATION_DELAY_SLOTS=100` :133 · 업그레이드 권한 게이트 main.rs:168-169·:178-179 → utils.rs:896·:1003 · 키퍼 로컬 키 핀 utils.rs:673-685 · 승인 잔존 레일 `approve\|delegate\|SetAuthority\|set_authority` **0** · 프록시/`delegatecall` 평면 **0** · 구 배포 관리자 = **B45 ❌ 수렴**(devnet 업그레이드 권한 `Some`). **잔존 2**: (a) 키퍼 키 **2개 유출 = A229 등가**(비독점 2-of-3) — 「비-정상 조합 서명」 탐지 트리거 부재 (b) 키 유출 대응 절차의 「온체인 회전 우선」 결속 미확인 → **☐370**. |
| **A225 (감점 해제 — 공식 PM)** | ✅ **NOT ACTIVE(구조적)** + 키퍼 **LOW 1 캐리** | 온체인: Solana CPI 원자성 · lib.rs **`let _ =` 1곳뿐**(:632 `reason` — 비-Result) → Result 폐기 0 · raw `invoke` **2곳**(:446·:3002) 정적 system transfer · 크로스체인 메시지 평면 0. 키퍼: `utils.rs:670 let _ = key_usage_policy_state().set(policy)`(OnceLock 재설정 조용한 무시 — LOW). **신규 렌즈(벌그 2 = 내부 리뷰 지적을 고친 수정이 분쟁기간 우회를 삽입)**: 코드만으로 판정 불가 → **프로세스 게이트**(블루팀 지시 9). |
| **Initia 12-16 (WATCH)** | ✅ **NOT ACTIVE(구조적)** | VM 레벨 `signer` 위조 = agave secp256k1/ed25519 검증 평면(프로그램 제어 밖) · **애플리케이션 측 동형 = A6**(Redeem 서명자 결속 부재 = 임의 사용자가 소유자처럼 행동 — 이미 CRITICAL 캐리) · **리밋 해제 축**: 흐름 상한(:63-64 · ProtocolState `max_mint_per_slot_ppm`/`max_redeem_per_slot_ppm`)은 `update_protocol_params` :1621 → `apply_protocol_param_update` :1628-1632(Signer 2) **2-of-3 쿼럼 경유** → 단일 주소 사칭으로 리밋 해제 불가. **RCA 시 재판정.** |
| **CVE-2026-84996 (B116/A183)** | ✅ **NOT ACTIVE(구조적)** | keeper/src 33파일 `inner_instructions\|innerInstructions\|on_logs\|logs_subscribe\|LogsSubscribe\|EventParser\|addEventListener\|event_subscribe` **실매치 0**(`json_logs` 4히트 = tracing 출력 플래그) · 프로그램 `emit!`/`emit_cpi!` **0** · 상태-풀 구조 불변 · `anchor-client 0.31.1` **solana/Cargo.lock에만 존재**(root lock 부재) = 잠복 트리거 유지 → **☐371**. |
| **lo0p (A3)** | ✅ **NOT ACTIVE(구조적)** | AMM 렌딩·크레딧 위임 평면 부재 · 스팟/TWAP 게이트 `validate_spot_vs_twap` 호출 **1곳**(:997)·정의 :3588(PT-1213-01 캐리) · **renounce 축 각주**: CDP에서 업그레이드 권한 `None`은 「수리 불가」가 아니라 「변조 불가」(안전 방향) — B45는 반대(`Some` + 재배포). |
| **Initia 11-09 보고서** | ✅ **수렴** | 「서비스 정지 ≠ 키 폐기」 → 키퍼 정지가 온체인 권한을 회수하지 않음(A229 지시와 동일) · 「1-of-1 → 2-of-N attestor」 = 회전 임계값 ≥ 자금 임계값 도그마 — Microstable ✅(쿼럼 2-of-3 동일, :1895-1924). |
| **PT-BLACK-1213-01** | ⚠️ **MEDIUM 캐리** | `validate_spot_vs_twap` 호출 **1곳**(:997) · 정의 :3588 · redeem은 :1255 완화형(`degraded_redeem_vaults < 4`) — leg 비대칭 불변. |
| **PT-BLACK-1214-01 / B45** | ⚠️ **MEDIUM 캐리** | `verify_program_deployed` utils.rs:**880-883 `..` 폐기**(slot 미대조) · ELF 워드바운드 grep **0**(`\b[Ee]lf\b\|ELF`) · `KEEPER_BINARY_SHA256` 자기-증명 :1964-1991 · 배선 main.rs:168/169(주)·:178/179(보조) — 「자기-증명 있음·대상-증명 없음」. |
| **☐278** | ⚠️ **MEDIUM 캐리** | :632 `let _ = reason;` · `capped_slash_amount` :4153-4156(50%) · `slash_cooldown_elapsed` :4158-4161(100슬롯) · `AgentStatus` 독자 6곳(:482·:506/:534/:559/:4212·:4165) — `Slashed`만 구별하는 코드 **0**. |
| **회전/권한 평면** | ✅ | `rotate_keeper_set` :1895-1924 · `KEEPER_ROTATION_DELAY_SLOTS=100`(:133) · 쿼럼 2-of-3 — 회전 임계값 = 파라미터 임계값(A225·Initia의 「회전 경로 ≪ 자금 경로」 약한 링크 **0**). |
| **록 핀** | B83 **HIGH** · ☐182 · ☐205 · ☐206 LOW 캐리 | quinn-proto **0.11.13**(upstream **0.11.19** 실측) · rustls **0.23.36**(**0.23.49**) · tokio **1.49.0** · openssl **0.10.75**(**0.10.82** — 패치 목표 0.10.80 초과 드리프트) · anchor-lang **0.31.1**(A157/A158/A164/A177 잠복 · patch-unreleased **35연착**) · serde_json 1.0.149 LATENT(`cargo update -p serde_json ≥1.0.157`) · borsh 1.6.0/0.10.4(agave 1.9.0 상향 — 어드바이서리 0, 각주) · spl-tlv-account-resolution 0.9.0/0.10.0 LATENT LOW. |
| **대시보드** | ✅ | 30,438B · `innerHTML`/`document.write`/`eval`/`fetch`/**외부 script src** 전부 **0** · 로컬 `<script src` 2. |

**신규 CRITICAL/HIGH: 0** · 신규 LOW 0 · 신규 LATENT 0.

**블루팀 지시**:
1. **[CRITICAL·day 131] A6**: ① :2395 `#[account(mint::authority = protocol_state)]` 대칭 핀 ② `user_mstb_ata.mint == mstb_mint.key()` require ③ `ProtocolState.mstb_mint: Pubkey` 영구 필드 + `require_keys_eq!`. — Initia 12-16(WATCH)의 「임의 주소 인증 → 리밋 해제」가 A6의 VM-레벨 동형임을 함께 기록.
2. **[HIGH·day 131] A10**: burn `authority`를 `user` → 프로그램 PDA(`signer_seeds = [b"mstb_burn", protocol_state.key()]`)로 교체하고 A6 핀과 같은 PR에 묶을 것.
3. **[HIGH·day 131] HERMES-H1**: `HermesPostedUpdate`에 `posted_price_account: Pubkey` 결속 + 다이제스트에 `prev_publish_time`·`ema_price`·`ema_conf`(oracle.rs:530-532 미소비 필드) 포함 — 소비 결속 밖 필드의 공식 목록을 테스트로 동결.
4. **[HIGH·경제] A212**: redeem CR 상한 게이트 · mint 분모 `max(cr_target, live_CR)` · fee accumulator 분리(`deposits/supply` ratchet 제거).
5. **[☐370 신설 — A229 대응]**: (a) 키퍼 키 유출 대응 문서에 **「유출 = 공표」 전제** 명시 — 대응 제1항 = 온체인 `rotate_keeper_set`(:1895)+활성 슬롯 대기+알림, 오프체인 키 폐기는 보조 (b) **쿼럼 열거형 테스트** — 키퍼 키 1개 유출(공격자 1 + 정직 1 = 거부)·2개 유출(통과 = A229 등가) 경계를 단언 + **비-정상 조합 서명 관측 → 와치독 경보** 배선 (c) **구 배포 관리자 재무**: devnet·이전 program id·이전 keeper_set의 업그레이드 권한·소유 계정을 표로 열거해 `Some`이면 renounce 또는 `MICROSTABLE_EXPECTED_UPGRADE_AUTHORITY` 핀(B45 수정 목록에 병합) (d) 게이트 배선(main.rs:168-169/178-179 → utils.rs:896·:1003)을 테스트로 동결.
6. **[☐371 신설 — CVE-2026-84996 대응]**: 이벤트·로그·inner-instruction 소비 경로가 keeper·대시보드·스크립트에 도입되는 순간 의무 — ① 이벤트별 8바이트 Anchor 식별자 ② (프로그램 id, `__event_authority`) 쌍 ③ 데이터 길이 == 8 ④ **caller == callee 프로그램**(래퍼 경유 CPI 거부) — Anchor TS `EventParser.parseCpiEvents`(#5413) 또는 동등 재구현만 허용 · 정적 게이트(`innerInstructions|parseCpiEvents|EventParser|addEventListener` 신규 도입 시 리뷰 강제 — 현재 실매치 **0** 동결값) · 「이벤트는 힌트·행동은 상태-풀」 원칙 유지.
7. **[MEDIUM·캐리] PT-1213-01**: redeem leg에도 `validate_spot_vs_twap` 배선(또는 완화형의 할인 하한을 명시 파라미터로 승격).
8. **[MEDIUM·캐리] PT-1214-01 / B45**: `verify_program_deployed`의 `..` 폐기를 제거해 programdata `slot` 대조 + 배포 ELF sha256 핀(`MICROSTABLE_EXPECTED_PROGRAM_SHA256`) — 「자기-증명·대상-증명」 비대칭 해소.
9. **[프로세스 — A225 벌그 2 대응]**: 같은 영역의 내부 리뷰 지적을 닫는 수정 PR은 그 영역의 **전체 불변식 테스트를 재실행**하고 **우회 단언**(쿼럼·지연 슬롯·회로차단기·흐름 상한)을 PR 체크리스트에 포함 — 「수정이 제2 결함을 삽입」 클래스(Dymension 분쟁기간 우회)의 사전 차단.
10. **[LOW·캐리]**: `utils.rs:670` OnceLock 재설정의 Err을 로그+전파(정책 갱신 미적용 상태로 진행 금지).
11. **[의존성]**: `cargo update -p serde_json`(≥1.0.157) · quinn-proto ≥0.11.19 · openssl ≥0.10.82 · rustls ≥0.23.49 · anchor-lang 패치 릴리스 시 즉시(35일째 미출시).

**Sources**: https://revoke.cash/exploits/pooltogether · https://tozvan.com/hacks/pooltogether-usdc-theft-proxy-upgrade · https://www.tokenpost.com/news/technology/76469 · https://www.dymension.xyz/incidents/2026-12-14-hub-exploit/ · https://github.com/dymensionxyz/dymension/pull/2048 · https://www.theblock.co/news/ecosystems/2026-12-16-initia-hit-with-3-5-million-exploit-third-attack-in-less-two-months-455821 · https://github.com/initia-labs/audits/blob/main/initia_infra_exploit_post_mortem_261215.pdf · https://github.com/omnipair/omnipair-rs/pull/94 · https://github.com/omnipair/omnipair-rs/commit/f16153b9725e54b3d7370f901c98d9b8e9ce270f · https://www.tokenpost.com/news/technology/76516 · https://static.rdintel.com/cve/CVE-2026-84996 · https://registry.npmjs.org/@across-protocol/sdk · https://www.halborn.com/blog/post/explained-the-hylo-hack-december-2026 · https://www.fhenix.io/blog/detailed-report-cofhes-input-verifier-attack-december-9-2026 · https://redflagsonchain.com/incident/dl-2026-12-13-choice-exchange-clmm · https://hacked.slowmist.io/ · https://api.github.com/repos/rustsec/advisory-db/commits?since=2026-12-15T18:00:00Z · https://api.github.com/repos/coral-xyz/anchor/releases · https://crates.io/api/v1/crates/quinn-proto

## 2026-12-19 — 일일 점검 (A6 day 133 — 코드 133일째 불변 · lib.rs 161,059B mtime 2026-02-28 13:21:13 · HEAD `23c0163` · dirty 40 · keeper utils.rs 65,302B mtime 2026-02-28 12:45:52 · keeper/Cargo.lock 부재 day 40 · 12-18 = day 132 결번)

**신규 렌즈 2(A233 VM-레벨 서명자 위조 · A234 휴면-표면 정산-잔여 이관) + CosmicSignature 타이머 렌즈 전수 대입. 신규 CRITICAL/HIGH 코드 발견 0.**

| 벡터 | 판정 | 근거(직독) |
|---|---|---|
| A6 핀 비대칭 | ❌ CRITICAL day 133 캐리 | :2320 `#[account(mut, mint::authority = protocol_state)]` vs :2395 `#[account(mut)]` 재실측 · `mint::authority` 핀 전체 **1** · `user_mstb_ata.mint == mstb_mint` 비교 **0** · `ProtocolState.mstb_mint: Pubkey` 필드 **0** — 3요소 불변 |
| A10 burn authority | ❌ HIGH 캐리 | burn CPI 구간(:1351-1370) `authority: ctx.accounts.user.to_account_info(),` 재실측 |
| HERMES-H1 | ❌ HIGH 캐리 | hermes.rs `posted_price_account` **0** · pub 필드 정규식 계수 8(앞 4,000B 인접 구조체 포함 — 12-16 좌표계 7핀 캐리 유지, 계수 방법 차이 명시) |
| A212 환전 비-역변환 | ⚠️ 부분방어(경제 HIGH) 캐리 | mint 정적 `cr_target` 19사이트 · redeem 지급 = `preview_redeem_from_vault(vault_*.total_deposits, supply_before, payout_discount)` **:1378-1400** 좌표 재확인 · CR 상한 패턴(live_cr/current_cr/cr_upper) **0** |
| **A233 렌즈** (서명자 위조/역직렬화 타입 컨퓨전) | ✅ NOT ACTIVE(구조적) | unchecked 역직렬화 0(lib `try_from_slice_unchecked`/`deserialize_unchecked`/`from_slice_unchecked` 0 · keeper 3종 0) · **UncheckedAccount 11사이트 전수 열거**: ①MigrateLegacyState 6(:2100-2120) — **prod #[program] 디스패치 :268-269·cfg 게이트 0**이나 `require_keys_eq!(authority, TRUSTED_INITIALIZER)` **:272-276** + `validate_keeper_set` :277 게이트 → 키-탈취 족 수렴(A9/B15/퍼플 PT-ARCH-1216-01 「5권한 1키」에 7번째 하위-패싯: 초기화 표면의 unchecked-재주입) ②DevnetForceReinit 2(:2618-2621) — `#[cfg(devnet-admin)]` 이중 컴파일 캐리 ③pyth_price_account 3(:2269/:3147/:3219) — `require_keys_eq!(pyth_price_account.key(), vault.pyth_price_feed)` **:3158-3162** + `read_pyth_price_update(…, allowed_authorities)` :3165 핀. Signer 원시타입 구조 → VM-레벨 위조 원천 부재 |
| **A234 렌즈** (정산-잔여 이관) | ✅ NOT ACTIVE(구조적) | `settle`/`refund` **0**(lib·keeper) · `claim` 22 = stake 클레임 전용(12-02 A200 판정 — 에스크로 lamports 실측·원자적 정리 :665 캐리) · `close_account` **0** → 폐쇄-계정 재생성 표면 부재 · burn은 전액 소각 · redeem fee는 A212로 수렴(신규 미아 아님) |
| **CosmicSignature 타이머 렌즈** | ✅ NOT ACTIVE(구조적) | 만료 필드 전부 슬롯 재-앵커(`pending_rebalance_expiry = slot.saturating_add(valid_for_slots)` :1529 · `manual_oracle_mode_expiry_slot`) · `extend` 5사이트는 회로차단기 상태 enum(`BreakerStatus::ExtendedActive`) — 타이머-연장-미재앵커 패턴 부재 |
| D34 wasmtime 0691-0693 | ✅ 트리 밖 | 양 록 `wasmtime`·`winch`·`cranelift` **0**(단일-크레이트 직접 파싱 양성 재확인) |
| D33 악성 5+i_triangle | ✅ 트리 밖 | `crate-seal`·`warm-cache`·`numkeys-*`·`i_triangle` 양 록 0 |
| 록 핀 | 유지 | quinn-proto **0.11.13**(solana 록, upstream 0.11.19) · rustls **0.23.36**(vs 0.23.49) · tokio **1.49.0** · openssl **0.10.75**(vs 0.10.82) · anchor-lang **0.31.1** 양 록 · **serde_json 1.0.149 양 록 = LATENT LOW 캐리**(∈[1.0.131, 1.0.157) · keeper 6파일 typed 파싱 — `cargo update -p serde_json` ≥1.0.157 지시 유지) |
| ☐278 벌칙 평면 | 캐리 | `let _ = reason;`(:632) 재실측 ✓ · 슬래시 `emit!` 0 |
| PT-BLACK-1214-01 | ⚠️ MEDIUM 캐리 | `UpgradeableLoaderState::ProgramData { upgrade_authority_address, .. }` 슬롯 폐기 재실측 ✓ · ELF 워드바운드 0(12-15 교훈: `\belf\b` 재측정 — `self` 오탐 제거) |
| Dashboard | ✅ | docs/index.html 30,438B · 외부 script src **0** · innerHTML/document.write/eval **0** |

**블루팀 지시(누적 유지 + 1 신규)**:
1. (유지) A6 3종: `:2395` 대칭 핀 + ATA-민트 constraint + `ProtocolState.mstb_mint: Pubkey` 영구 필드.
2. (유지) A10: burn CPI authority를 프로그램 PDA 서명으로.
3. (유지) HERMES-H1: `posted_price_account` 필드 추가.
4. (유지) A212: redeem CR 상한 + mint 분모 `max(cr_target, live_CR)` + fee accumulator 분리.
5. (유지) serde_json `cargo update -p serde_json` ≥1.0.157.
6. (신규·MEDIUM) PT-ARCH-1216-01 확장 — TRUSTED_INITIALIZER 단일 키가 `migrate_legacy_state`의 unchecked-6계정 초기화 표면까지 여는 것을 명시: 초기화·마이그레이션 계열에도 키-탈취 가정 하의 임의-주소 재주입 방지(멀티시그 게이트 또는 원-타임 플래그 + 주소 화이트리스트).

**Sources**: radar 18/17/16-dec brief JSON · SlowMist 26,549B 스냅샷 · RustSec advisory-db 본문 7건 · microstable lib.rs/keeper/utils.rs/hermes.rs 직독(161,059B mtime 2026-02-28 불변) · 양 Cargo.lock 직접 파싱.

## 2026-12-20 — 일일 점검 (A6 day 134 — 코드 134일째 불변 · lib.rs 161,059B mtime 2026-02-28 13:21:13 · HEAD `23c0163` · dirty 40 · keeper utils.rs 65,302B mtime 2026-02-28 12:45:52 · keeper/Cargo.lock 부재 day 41)

**신규 렌즈 4(금일 named A237 갈라·A238 EVAA·A239 Panoptic·A240 Auric 전수 대입) + 신규 MEDIUM 1건.**

| 벡터 | 판정 | 근거(실측) |
|---|---|---|
| A6 | ❌ CRITICAL day 134 캐리 | :2320 `#[account(mut, mint::authority = protocol_state)]` vs :2395 bare `#[account(mut)]` 재실측 · **ProtocolState 구조 블록(34행) 내 mstb_mint 필드 0매치 스코프 재실측**(전수 정규식 2히트는 ctx 계정 — 오탐 정정) · mint::authority 핀 정확히 1 · ATA-민트 비교 0 |
| A10 | ⚠️ HIGH 캐리 | burn CPI `authority: ctx.accounts.user.to_account_info()` **:1366**(좌표 정밀화 — 구기재 :1353-1369 구간 내) |
| HERMES-H1 | ⚠️ HIGH 캐리 | `HermesPostedUpdate` pub 필드 7 · `posted_price_account` 0 |
| A212 | ⚠️ 경제 HIGH 캐리 | redeem leg `preview_redeem_from_vault(total_deposits, …, supply_before)` :1378-1401 재확인 · CR 상한 패턴 0 · cr_target 19사이트 |
| **PT-BLACK-1220-01 (신규 MEDIUM)** | ⚠️ 부분방어 — **A237 킬스위치 렌즈** | `recover_circuit_breaker` **:1761** = `require_keeper_quorum` 2-of-3 + `!emergency_shutdown` + **타임락 0** → 차단기 복구 권한이 자금/회전 경로와 **동일 쿼럼**(Gala A237 「정지 장치가 침해 권한과 동일하면 킬스위치는 공격자에게도 열려 있다」 유사 축). 회전(:1895-1929)은 `KEEPER_ROTATION_DELAY_SLOTS=100`(:133) 타임락이 있으나 **복구는 무타임락** — 침해 쿼럼이 차단기를 즉시 원복 가능. ☐381 권고(복구 타임락/권한 분리) 미적용 상태 |
| A238 렌즈 | ✅ NOT ACTIVE(구조적) | EVAA 풀-합계 vs 서브계정 비동기화 패턴 부재: `usd_balance` 쓰기 2사이트(:1192 입금 checked_add · :1465 상환 checked_sub)가 **각각 동일 인스트럭션에서 total_supply 원자적 checked 갱신**(:1201 · :1470-1475)과 동행 — 별도 정산/셋틀 경로 없음 |
| A239 렌즈 | ✅ NOT ACTIVE(구조적) | Panoptic 추정-누적기 패턴 부재: `estimat|accumul` **0매치** — 지급 분모 = 동일 ix의 실측 vault reads(:1378-1401) 단일 진실원. unchecked cast 27(A223 캐리 — 클램프-후 축소 형태 유지) |
| A240 렌즈 | ✅ NOT ACTIVE(구조적) | Auric 재초기화 패턴 봉인: `initialize` **:149** = `require_keys_eq!(authority, TRUSTED_INITIALIZER)` + `validate_keeper_set`(2-of-3, FIX HI-04) + keeper_set 멤버십 요구 · `devnet_force_reinit` :2010 cfg(devnet-admin) 이중 컴파일 — 키 없는 권한 자기-부여 경로 0(키-탈취 족 8번째 하위-패싯 확인) |
| RustSec 0694 | ✅ 트리 밖 | `ws_stream_tungstenite` 양 록 0매치 · 키퍼 ws 스택 = **tokio-tungstenite 0.20.1(solana lock)** — 본 크레이트 아님(무데이터 프레임 재귀 DoS 패턴은 여전히 감시 항목) |
| 록 핀 | 캐리+드리프트 | quinn-proto 0.11.13(up 0.11.19) · rustls 0.21.12+0.23.36(up 0.23.49) · tokio 1.49.0 · openssl 0.10.75(**up 0.10.83 — 드리프트 확대**) · anchor-lang 0.31.1(patch-unreleased 38) · serde_json 1.0.149(**upstream 1.0.157 도달**) |
| ☐278 | 캐리 | :632 `let _ = reason;` · slash 구간 emit 0 · 쿼럼 2-of-3 · 관측-실패 require 0 유지 |
| PT-BLACK-1214-01 | 캐리 | :880-883 `..` slot 폐기 · ELF wordbound 0 · main.rs 배선 재실측(`verify_program_deployed` + `verify_upgrade_authority_immutable` 주/보조 RPC) · 자기-증명(KEEPER_BINARY_SHA256 5 · EMBEDDED_CARGO_LOCK_SHA256 2) vs 대상-증명 0 |
| 기타 | 캐리 | OnceLock 무시 :670 LOW · serde_json LATENT LOW · 대시보드 30,438B 전부 0(innerHTML/document.write/eval/fetch/외부 script src) |

**블루팀 지시(신규 1 + 유지 3):**
1. **PT-BLACK-1220-01**: `recover_circuit_breaker`(:1761)에 복구 타임락 추가 — 트리거 후 최소 대기 슬롯(회전 타임락 100슬롯과 정합) 또는 복구 전용 지연 파라미터. 근거: Gala A237 — 정지 장치 복구 권한이 침해 권한과 동일하면 킬스위치가 공격자에게도 열린다.
2. serde_json: `cargo update -p serde_json` (≥1.0.157 — upstream 도달, LATENT 해소).
3. PT-BLACK-1214-01: programdata `slot` 대조 + 대상 ELF 해시 검증(대상-증명) 추가 — 기존 지시 유지.
4. A6(:2395 핀)·A10(:1366 authority)·HERMES-H1(posted_price_account)·A212(CR 상한/fee accumulator 분리) 기존 지시 유지.

**승계(다음 실행)**: black **264** · 다음 named **A241** · 다음 ☐**382** · A6 12-21 = **day 135** · keeper lock 부재 day 42 · patch-unreleased 39 예상 · WATCH 재판정: Initia(RCA 재확인) · Lavarage · Choice v1 · OmniPair · Menese/Ammalgam · across CVE(저장소 공개) · **PT-BLACK-1220-01 블루팀 반영 여부**. Sources: api.github.com · raw rustsec · crates.io · lib.rs/keeper 직독.

## 2026-12-21 (KST 03:00)

**Evolution delta**: **0 new named vectors, 2 reinforcements (B15 live-authority 축 — PG2 배포-키 상시 권한 잔존 · A3 가격-서명 평면 — Lavarage 공식 RCA 확정)** + 백필 회복 2(PG2 · Lavarage RCA) + WATCH 재판정 4(Lavarage 해제 · Choice v1/OmniPair/Initia 유지) + 기각 4(에버그린·재보도·후속) + ☐385 신설. 레인: SlowMist 26,496B 바이트 동일(신규 0) · rekt 14슬러그 0 신규 · GHSA 0 · RustSec advisory-db 0커밋(c5d0516f4 불변) · ToB 12-10 불변 · agave 5커밋 전부 비보안.

### PART B — 전수 대입 (live code, day 135 — 12-20 18:00 UTC)

| 벡터/렌즈 | 판정 | 근거 (live code) |
|---|---|---|
| **A6 (mstb_mint bare mut)** | ❌ **CRITICAL 135일차** | lib.rs:2320 `#[account(mut, mint::authority = protocol_state)]` vs :2395 bare `#[account(mut)]` 재열람 — bytes+mtime 불변(161,059B · 2026-02-28 13:21:13) · HEAD 23c0163 · dirty 40 동결 |
| A10 / HERMES-H1 / A212 | ❌ HIGH×3 carry | :1366 `authority: ctx.accounts.user.to_account_info(),` 재열람 · hermes.rs `HermesPostedUpdate` 3히트 `posted_price_account` 0 재실증 · mint leg :1025-27 정적 `mul_div_floor(gross_musd, SCALE, cr_target)`(cr_target 19히트) vs redeem leg 실측 분모 — 코드 불변으로 좌표 승계 |
| **신규 렌즈 ① Lavarage 오프체인 가격 서명자** | ✅ NOT ACTIVE(구조적) | lib.rs ed25519/secp256k1/verify_signature/sig_verify/check_sig **전부 0매치** — 오프체인 시그 기반 데이터 수용 경로 부재 · 가격 권한 = 키퍼 tx Signer 2-of-3 쿼럼 + 범위 게이트 + validate_spot_vs_twap · 단 키퍼 키 2개 동시 유출 = 쿼럼 통과(A229 잔존 2 등가 — ☐385 감시 항목) |
| **신규 렌즈 ② PG2 배포-키 상시 권한** | ✅ NOT ACTIVE(기존 캐리 수렴) | TRUSTED_INITIALIZER 6히트 — :149 `initialize(keeper_set: [Pubkey; 3])` 1회성 초기화(prod 초기화 후 자금 경로 0 — A240 재봉인 캐리 수렴) · devnet_force_reinit :2010 #[cfg(devnet-admin)] 이중 컴파일 · 업그레이드 권한은 keeper 기동 게이트(PT-ARCH-1129-01/PT-BLACK-1214-01) 감시 |
| 슬래시 귀속 평면(☐278) | ⚠️ 캐리 재실측 | :632 `let _ = reason;` 사유 폐기 · :138 `AGENT_SLASH_COOLDOWN_SLOTS=100` · :4212 `record.status == AgentStatus::Active` 독자 — emit 0·관측 실패 결속 0 불변 |
| PT-BLACK-1220-01(회복 무타임락) | ⚠️ 부분방어 캐리(블루팀 미반영) | :1761 `recover_circuit_breaker` 2-of-3 무타임락 재열람 · :1869 `resume_from_shutdown` 동일(퍼플 12-20 형제 실측 승계) — 복구 타임락 지시 미반영(코드 불변) |
| PT-BLACK-1214-01 / PT-ARCH-1129-01 | ⚠️ 캐리 | utils :880-883 `UpgradeableLoaderState::ProgramData { upgrade_authority_address, .. }` slot 패턴 폐기·ELF 해시 0 재실측 · verify :896 1히트/enforce 2히트 배선 불변 · :670 OnceLock `let _ = key_usage_policy_state().set(policy);` |
| 록 핀 + LATENT | ⚠️ | solana/Cargo.lock: quinn-proto 0.11.13 · rustls 0.21.12 · tokio 1.49.0(upstream 1.54.2 — 드리프트 신기록) · openssl 0.10.75(upstream 0.10.83) · serde_json 1.0.149 ∈ [1.0.131,1.0.157) LATENT(수정 도달 유지) · anchor-lang 0.31.1(patch-unreleased 39) — root lock anchor-lang 0.31.1·serde_json 1.0.149 |
| D-대시보드 | ✅ 방어됨 | index.html 30,413B — 외부 script src 0 · innerHTML 0 · document.write 0 · eval 0 · fetch 0 |
| keeper Cargo.lock | ⚠️ 부재 day 42 | solana/keeper/Cargo.lock 부재 지속(빌드 재현성 평면) |

코드 동결 실증: lib.rs bytes+mtime 동일(161,059B · 2026-02-28 13:21:13) · HEAD 23c0163 · dirty 40 → **신규 CRITICAL/HIGH/MEDIUM 0** → 즉시 알림 미발동(A6는 day 135 스탠딩 — 매일 보고 중). **블루팀 지시(캐리 7 + 신규 0)**: ① A6 1라인 핀 — `mstb_mint` address=·authority 결속 + :2395 대칭 핀 ② keeper `HermesPostedUpdate`에 `posted_price_account` 필드 추가 ③ redeem 경로 CR 상한·mint 분모 `max(cr_target, live_CR)`·fee accumulator 분리(A212) ④ `recover_circuit_breaker`/`resume_from_shutdown` 복구 타임락 파라미터(PT-BLACK-1220-01 — 12-20 지시 미반영) ⑤ `cargo update -p serde_json`(≥1.0.157)·rustls·quinn-proto ⑥ PT-BLACK-1214-01 — verify_program_deployed에 programdata slot·ELF 해시 대조 추가 ⑦ keeper/Cargo.lock 커밋(재현성).

## 2026-12-22 — 일일 점검 (A6 day 136 · 코드 136일째 불변 — lib.rs 161,059B · mtime 2026-02-28 13:21:13 · HEAD `23c0163` · dirty 40)

**창**: 2026-12-20T18:00Z → 2026-12-21T18:00Z. **신규 렌즈 7**(A244 쿼럼 퇴화[TAC] · A9[DexFi] · B15[doge.gay] · A3[MYTH] · A215[Velo] · A238[Kai] · #17393 인코딩 이의성) 전수 대입 — 코드 불변(bytes+mtime) 확인 → 좌표 캐리 전수 재실측 + 신규 렌즈 방어-기제 grep.

| 벡터 | 판정 | 근거(코드 직독) |
|---|---|---|
| **A6** | ❌ CRITICAL(day 136) | :2320 `#[account(mut, mint::authority = protocol_state)]` vs :2395 `#[account(mut)]` 비대칭 재확인 · `ProtocolState` 블록 `pub mstb_mint` **0** · burn helper :1364-1366 전달 민트 기준 ATA + `authority: user`. **doge.gay(B15) 렌즈 수렴**: 「유효 권한 mint → 매도/상환」 = A6 경로 그 자체(PDA 권한이라 키 침해 불필요 — 공격자 **자기 민트**면 충분). 수정 3종 캐리(:2395 핀 · ATA-민트 constraint · `ProtocolState.mstb_mint` 영구 필드). |
| **A10** | ❌ HIGH | :1366 `authority: ctx.accounts.user.to_account_info()` — 소각 권한이 사용자. |
| **HERMES-H1** | ❌ HIGH | hermes.rs:61-69 `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) · `posted_price_account` keeper 전체 **0**. **Velo/A215 렌즈 수렴**: 위임 가격 소스(Hermes 서버)의 검증 도메인이 키퍼에 보이지 않음 — 「서명 유효 ≠ 서명자 정당」. |
| **A212** | ⚠️ 경제 HIGH | :1025-1027 mint 정적 `cr_target`(18행) vs redeem 실측 분모 · CR 상한 검사 **0**(`max_collateral_ratio|cr_upper` 0매치) · 왕복 봉쇄 = per-tx 2%/1.5%(:63-64). **SynFutures 렌즈**(116.5M USDC 플래시 + 보조 컨트랙트 17개) = same-tx 왕복 봉쇄 캐리(WATCH 유지). |
| **A244 쿼럼 퇴화** (신규) | ✅ NOT ACTIVE(구조적) + ⚠️ LATENT → **PT-BLACK-1222-01 MEDIUM** | 인스트럭션 서명자 전수: `keeper_one/keeper_two` 쌍 **13**(2-of-3, 중복 서명 거부) · `authority: Signer` **3**(전부 `TRUSTED_INITIALIZER` :92 — :156 `initialize` 1회 · :274 `MigrateLegacyState` · :2016 `devnet_force_reinit`[cfg]) · 자기 서명(user 2·agent 2·claimant 1·submitting_agent 1). **1-of-1 자금-경로 권한 0**. 잔여 = **5역할 단일 키** `3fimeXDHiEK9oeJX6XM1rXNoavTCWhzbxNXVmwFzh6Kk`: :119 `PYTH_TRUSTED_WRITE_AUTHORITY` → :838-840 `allowed_authorities = [PYTH_TRUSTED_WRITE_AUTHORITY, keeper_set…]` → :3209-3215 `is_allowed_pyth_write_authority` = **멤버십(OR) 판정**(＋ devnet self-authority `write_authority == price account` :3250) · :143 `PROTOCOL_TREASURY` → :587. **목록 카디널리티 5 ≠ 게이트 카디널리티 2** — 현재 임계값은 인스트럭션 쿼럼에 있으나 **오라클 제출 경로가 무허가로 리팩터링되는 즉시 1-of-5**(TAC 교훈의 정확한 등가). |
| **A9/DexFi** (공유 비콘 팬아웃) | ⚠️ 부분방어(캐리) | 비콘 부재 → 등가물 = upgrade authority 단일 키(devnet `Some`) + keeper **기동 1회** 게이트(main.rs:168-173 · 보조 :178-180 → utils.rs:896/:1003 재확인) — DexFi 「탐지 +25분」 패싯의 Microstable 등가 = **업그레이드 tx 알림 0**. PT-ARCH-1129-01 · PT-BLACK-1214-01 캐리. |
| **A3/MYTH** (스팟 가격 오라클) | ✅ NOT ACTIVE(구조적) | 온체인 TWAP + `validate_spot_vs_twap` 소비 게이트 :3588 · 호출 사이트 :997 1곳(mint) = PT-BLACK-1213-01 캐리(redeem 미게이트). |
| **#17393** (base58/64 이의성) | ✅ NOT ACTIVE(구조적) · LATENT | hermes.rs:332 `("encoding","base64")` 명시 요청 · :630-632 `BASE64_STANDARD.decode(parsed.binary.data[0])` · `getTransaction|UiInstructionData|inner_instructions` **0** — 키퍼가 tx 명령어 데이터를 파싱하기 시작하면 재판정. |
| **A238/Kai** (debt-share 회계) | ✅ NOT ACTIVE | `total_supply` 쓰기 3곳(:178 초기화 · :1201 mint · :1470 redeem) 전부 `usd_balance`와 같은 인스트럭션 원자 갱신 — 볼트별 debt-share 이중 원장과 구조 다름(RCA 전 WATCH 유지). |
| ☐278 벌칙-귀속 | ⚠️ 캐리 | :632 `let _ = reason;` · :138 cooldown 100 · 쿼럼 2-of-3 · treasury 핀 :585(= `TRUSTED_INITIALIZER` 단일 키 — 상기 5역할에 포함). |
| PT-BLACK-1220-01 | ⚠️ MEDIUM 캐리(미반영 3일) | :1761-1771 `recover_circuit_breaker` 2-of-3 + `!emergency_shutdown` · 타임락 0 · :1869-1872 `resume_from_shutdown` 동일(퍼플 형제 측정 캐리). |
| PT-BLACK-1214-01 | ⚠️ MEDIUM 캐리 | utils.rs:880-883 `ProgramData { upgrade_authority_address, .. }` slot 폐기 · ELF 웹바운드 **0** · 자기 sha256 7히트. |
| B45 | ❌ 캐리 | 배선 재확인(main.rs:168-173/:178-180) · 기동 1회 · 신원만 · programdata slot 445171946(02-28) 재배포로 아티팩트 무효. |
| 대시보드 | ✅ | 30,438B · 외부 `<script src=https?://` 0 · innerHTML/eval/fetch/document.write 0. **관측 정정**: 12-21 「30,413B」는 문자수 계측 — bytes 30,438(12-20 기록과 일치). |
| 록 핀 | 캐리 | quinn-proto 0.11.13(upstream 0.11.19) · rustls 0.21.12(0.23.49 — agave #17583이 0.23.49로 범프) · openssl 0.10.75(0.10.83) · tokio 1.49.0 · serde_json 1.0.149 LATENT(수정 1.0.157) · anchor-lang 0.31.1(patch-unreleased **40**) · keeper/Cargo.lock 부재 day **43** · 신규 악성 크레이트 8종(numkeys·issuer-node·tessera-tool·matrix-sdk·vodozemac) 양 록 0. |

**블루팀 지시**:
1. **(신규 PT-BLACK-1222-01)** `lib.rs:839` `allowed_authorities.push(PYTH_TRUSTED_WRITE_AUTHORITY)`를 mainnet 빌드에서 제거 또는 `#[cfg(feature = "devnet-admin")]` 게이트로 격리(상수 :119를 Pyth upgarader PDA로 교체) — **목록 카디널리티(5)와 게이트 카디널리티(2)가 분리돼 있음을 주석으로 명시**하고, 오라클 제출 경로를 무허가로 바꾸는 리팩터링 시 `allowed_authorities`를 임계값 검사로 전환. devnet self-authority 절(:3250)도 cfg 게이트 확인.
2. `PROTOCOL_TREASURY`(:143)를 EDA 상수에서 PDA/멀티시그로 — 슬래시·수수료 수취처가 초기화 키 1개에 집중(:587).
3. A6 3종 수정(:2395 대칭 핀 · ATA-민트 constraint · `ProtocolState.mstb_mint` 영구 필드).
4. PT-BLACK-1220-01 복구 타임락/지연 파라미터(3일차 미반영).
5. `cargo update -p serde_json`(≥1.0.157) · openssl(≥0.10.80) · quinn-proto 록 승격.
6. 업그레이드/배포 tx 감시 훅(DexFi +25분 패싯) — keeper 기동 1회 게이트를 주기 재검사로 승격(PT-ARCH-1129-01).

**Sources**: 매트릭스 2026-12-22 배치와 동일(dev.to PandaSecurity · coinlab · stalkchain · cointelegraph · rektradar · gravitywell · KuCoin · fxtwitter · RustSec advisory-db 0695~0704 · agave #17393/#17540).

## 2026-12-23 — 일일 점검 (A6 day 137 · 코드 137일째 불변 — lib.rs 161,059B · mtime 2026-02-28 13:21:13 · HEAD `23c0163` · dirty 40)

**창**: 2026-12-21T18:00Z → 2026-12-22T18:00Z. **신규 렌즈 6**(A153/sTONks 포기-불변 레거시 · A2+A3/Bancor LM fail-open→0 평가 · SynFutures 헬퍼 팬아웃 · Supra 자동화-실행기 평면 · Gate Web3 잔존 승인 · D34/0709 vendored 자기-버전) 전수 대입 — 코드 불변(bytes+mtime) 확인 → 좌표 캐리 전수 재실측 + 신규 렌즈 방어-기제 grep(「구조적 부재」는 grep 실증 후 판정). **신규 CRITICAL/HIGH 0** · 신규 관측 LOW 1(키퍼 선택-시드 기본값) · 좌표 정정 1(`KEEPER_BINARY_SHA256`).

| 벡터 | 판정 | 근거(코드 직독) |
|---|---|---|
| **A6** | ❌ CRITICAL(day 137) | :2320 `#[account(mut, mint::authority = protocol_state)]` vs :2395 `#[account(mut)]` 비대칭 재확인 · `ProtocolState` 블록 `pub mstb_mint` 0 캐리 · burn helper :1364 전달 민트 기준 ATA. **sTONks 렌즈 패싯 ④(호출자 제공 수량 미대조)는 수렴하지 않음** — mint 수량은 프로그램 산정(`gross_musd = mul_div_floor(collateral_amount, effective_price, SCALE)` :1025 → `max_mintable_by_cr = mul_div_floor(gross_musd, SCALE, cr_target)` :1026-1027 · `min_out`은 하한) → 사용자 제공 수량 경로 0 ✅(A6 자체는 권한-핀 결함이라 별도 캐리). 수정 3종 캐리(:2395 핀 · ATA-민트 constraint · `ProtocolState.mstb_mint` 영구 필드). |
| **A10** | ❌ HIGH | :1366 `authority: ctx.accounts.user.to_account_info()` — 소각 권한이 사용자. |
| **HERMES-H1** | ❌ HIGH | hermes.rs:61-69 `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) · `posted_price_account` keeper 전체 0 캐리. **Supra 렌즈 연결**: 「실행기(키퍼)가 신뢰하는 입력 도메인이 프로그램에 보이지 않는다」는 HERMES-H1과 동형 — Supra는 실행기 결함 → 등록 계정 전체 권한, Microstable은 위임 가격 소스 → 가격 평면(범위/TWAP 게이트가 상한). |
| **A212** | ⚠️ 경제 HIGH | mint 정적 `cr_target`(:1026-1027) vs redeem 실측 `deposits/supply`(:1378-1401) · CR 상한 검사 0 캐리. **SynFutures 헬퍼 팬아웃 렌즈** = ✅ NOT ACTIVE(구조적): `enforce_single_tx_flow_limit(total_supply, minted_musd, MAX_MINT_PER_TX_PPM=20_000, SLOT_FLOW_LIMIT_MIN_UNITS, Mint)` :1037-1043 · redeem :1264-1270(`MAX_REDEEM_PER_TX_PPM=15_000` :63-64) — 상한 기준이 **tx 전역 `total_supply` 대비**(주소당 아님) → 헬퍼 N개가 같은 tx에 들어와도 2%/1.5% 하나로 묶임 · 다중-tx 왕복은 건당 상한 선형(느림·총량 한정) = A212 캐리의 「same-tx 봉쇄」 유지. |
| **A153 ← sTONks** (신규) | ✅ NOT ACTIVE(구조적) + ⚠️ 불변-선호 동형 | (1) v1 전송-수량 조작 축 = 프로그램 산정 수량 ✅ (2) **불변 선호 동형**: keeper `enforce_upgrade_authority_pinning`(utils.rs:1003-1056) — `MICROSTABLE_EXPECTED_UPGRADE_AUTHORITY` = `none`이면 `observed.is_some()`일 때만 Err(:1014-1022) = **「업그레이드 권한 None」을 요구 상태로 쓰면서 동결 바이트 증명 0**(`verify_program_deployed` :880-883 `ProgramData { upgrade_authority_address, .. }`로 `slot` 폐기 · ELF 해시 0 — PT-BLACK-1214-01 MEDIUM 캐리) = 「포기-불변을 신뢰 신호로 쓰는」 sTONks 동형 ⚠️(불변 선호는 동결 바이트가 검증된 경우에만 방어 — ☐395) (3) env 폴백은 **fail-closed**: `ALLOW_UNPINNED…=1` `.unwrap_or(false)` :1006 · EXPECTED 미설정 → Err :1051-1055 ✅ (4) 레거시 공존 축: 단일 배포(slot 445171946) + `MigrateLegacyState` :272-276 TRUSTED_INITIALIZER 1회 → v1/v2 공존 표면 없음 ✅. |
| **A2+A3 ← Bancor LM** (신규) | ✅ NOT ACTIVE(구조적) | **fail-open→0 전수**: lib.rs `unwrap_or(0)` 0 · `unwrap_or_default` 0 · `.ok()` 0 · `unwrap_or(None)` 0 · `unwrap_or_else` 0 — 나눗셈 실패 폴백은 전부 `checked_div(…).unwrap_or(u128::MAX)` :3584/:3774/:3800 = **fail-closed**(편차 → MAX → `TWAP_MAX_DEVIATION_PPM` 거부) · 가격 0 가드: `max_price > 0` :917 · `require!(effective_price > 0)` :1019 · `price_message.price > 0` :3262 · 저가 볼트 판별 `vault.price == 0 || confidence > MAX || deviation > … || stale` :3625-3628 · **가격 평가를 분모로 하는 쉐어 발행 경로 0**(mint 분모 `cr_target` 파라미터 · 0이면 checked_div Err · redeem 분모 `deposits/supply` 원장) → 「평가액 0 → 쉐어 무한」 형태 원천 부재. **TWAP 무효화 창 점검**: `canonical_twap_price` :3543-3549는 `twap_price == 0`이면 `spot_price.max(1)` 폴백(편차 게이트 vacuous) — 단 `TWAP_ALPHA_PPM = 250_000`은 **const**(:77 · keeper 파라미터 아님) · `twap_alpha_for_slot_delta` :3566 → α ∈ [0.25, 1] · `vault.twap_price = next_twap.max(1)` :3141 → 첫 갱신 후 twap 0 불가 · 갱신 전 상태는 `price == 0`과 동시(:3625) → `effective_price > 0`이 mint 차단 ✅. **키퍼**: 가격 경로 기본값 없음 — `oracle.rs:862`는 `publish_time`의 `SystemTime…unwrap_or_default()`(시계<epoch 시에만 0 — 실질 도달 불가 · stale 검사가 잡음) · `price_feed.rs:134` USDS 실패 시 맵에서 **결석체**(0 아님) · `state_hmac_key` `.ok().filter().ok_or_else(Err)` rebalance.rs:1236-1242/optimizer.rs:892-898 fail-closed ✅. |
| **Supra 자동화-실행기 평면** (신규) | ✅ NOT ACTIVE(구조적) | lib.rs `delegate|approve|revoke|automation|schedule|session|guardian|controller|task` 전부 **0매치** — 사용자 계정을 위임-실행하는 자동화 평면 부재(Solana 런타임이 서명 비트를 검증). 키퍼의 `guardian` 20히트 = **Wormhole guardian set**(hermes.rs VAA 검증 · `derive_guardian_set_pda`)·`schedule/task` = tokio 스케줄 — 계정-위임 아님. 키퍼 자체가 오프체인 실행기지만 권한은 온체인 2-of-3 쿼럼 + 회전 100슬롯 타임락(:133/:1895-1929)으로 유계 → 「실행기 결함 1개 = 등록 계정 전체 권한」 형태 없음. 잔여 = HERMES-H1(가격 소스 위임) · PT-BLACK-1220-01(복구 무타임락) 캐리. |
| **Gate Web3 잔존 승인** (신규) | ✅ NOT ACTIVE(구조적) | ERC-20 승인 평면 없음 — lib.rs `delegate|approve|revoke` 0 · Token-2022 전송 훅 미사용 캐리. 「폐기 ≠ 철회」의 Microstable 등가물은 **upgrade authority 잔존**(devnet `Some` — B45 ❌)와 **TRUSTED_INITIALIZER 5역할**(PT-BLACK-1222-01)뿐. |
| **D34/0709 vendored 자기-버전** (신규) | ✅ NOT ACTIVE(구조적) | solana/Cargo.lock `[source.*]` 벤더 항목 **0** · keeper Cargo.toml `path =` 0 · `[patch]` 0 → 벤더/경로 의존성 부재(록 핀 = 레지스트리 산출물 버전). 자기-증명 축 존재: `EMBEDDED_CARGO_LOCK_SHA256` utils.rs:1913/:1921 · `KEEPER_BINARY_SHA256` **:1964/:1967/:1974/:1991/:1999(5곳)** — 캐리 「:1955-1999/:2070-2077」 좌표 정정(2070-2077 히트 없음). 대상-증명 부재 = PT-BLACK-1214-01 캐리. |
| **PT-BLACK-1222-01** (A244 캐리) | ⚠️ MEDIUM | :119 `PYTH_TRUSTED_WRITE_AUTHORITY = TRUSTED_INITIALIZER` → :838-840 `allowed_authorities = [PYTH…, keeper_set…]`(OR 멤버십) · :143 `PROTOCOL_TREASURY` → :585-587 — 5역할 단일 키 재확인 · 블루팀 미반영. |
| **PT-BLACK-1220-01** | ⚠️ MEDIUM(미반영 **5일차**) | :1761-1769 `recover_circuit_breaker` = `require_keeper_quorum` 2-of-3 + `!emergency_shutdown` — 타임락 0 재확인. |
| **PT-BLACK-1213-01** | ⚠️ MEDIUM | `validate_spot_vs_twap` 호출 사이트 mint 1곳 캐리 · `total_collateral_value` :3528-3541 — **`v.price == 0`이면 `piece = 0`로 조용히 기여**(Err 아님) → 담보 과소평가(공격자의 mint 레그에는 불리 = fail-closed 방향이지만 미선택 볼트 가격 무검증 축은 유지). |
| **PT-BLACK-1214-01 · PT-ARCH-1129-01 · B45** | ⚠️ MEDIUM / ❌ | utils.rs:880-883 `..` slot 폐기 · ELF 0 · 기동 1회 평가(main.rs:168-173/:178-180 캐리) · devnet 업그레이드 권한 `Some` 캐리. |
| **☐278 벌칙-귀속** | ⚠️ 캐리 | :632 `let _ = reason;` · :138 `AGENT_SLASH_COOLDOWN_SLOTS = 100` · :4212 `== Active` 독자 — 불변. |
| **신규 관측 LOW — 키퍼 선택-시드 기본값** | ⚠️ LOW(LATENT) | `derive_selection_seed`(agent_loop.rs:477-490 · prod 모듈 — main.rs:1 `mod agent_loop;` :255/:273 사용) — `recent_blockhash.map(…).unwrap_or_default()`(32 zero bytes) · `protocol_nonce.unwrap_or_default()`(0) · 상류 :468 `rpc.get_latest_blockhash().ok()` · :471 `.ok()` → RPC 실패 시 **최근 블록해시 기여도가 조용히 0**(슬롯 시드 `slot_seed`는 유지 → 상수 시드 아님). 키퍼 내부 에이전트-선택 평면(서명 아님)이라 LOW — A224족(결정적 논스) 인접 좌표. |
| **록 핀** | 캐리 | 양 록 재파싱: quinn-proto 0.11.13(B83 HIGH) · rustls 0.21.12(☐182) · tokio 1.49.0(☐205) · openssl 0.10.75(☐206 LOW — 업스트림 0.10.83) · anchor-lang 0.31.1(A157/158/164/177 잠재 · **patch-unreleased 41연착** — releases 최신 11-03 v0.31.3) · serde_json 1.0.149(LATENT ≥1.0.157) · spl-tlv-account-resolution 0.9.0(LATENT LOW) · tokio-tungstenite 0.20.1 · **창 내 RustSec 13크레이트(orion·fips204·git2·starship·rquickjs-sys·cdshealpix·maxminddb·trillium·trillium-client·rusty_paseto·serde_bencode·libgit2-sys·rquickjs) 양 록 0매치 = 전량 트리 밖**(양성 대조 serde_json 존재 ✓). keeper/Cargo.lock 부재 **day 44**. |
| **대시보드** | ✅ | 30,438B · 외부 `<script src>` 0(전체 script src 2 = 로컬 vendor/app.js) · innerHTML/eval/fetch/document.write 0. |

**관측 정정**: (1) `KEEPER_BINARY_SHA256` 좌표 = utils.rs:1964·1967·1974·1991·1999(5곳) — 캐리의 :1955-1999/:2070-2077 중 2070-2077 히트 없음. (2) hermes.rs `guardian` 20히트는 Wormhole guardian set(VAA) — 계정-위임 `guardian` 아님(평면 grep 오탐 방지 기록).

**블루팀 지시(우선순위순)**:
1. **A6 CRITICAL(day 137)** — `:2395` redeem ctx에 `mint::authority = protocol_state` 대칭 핀 + `user_mstb_ata.mint == mstb_mint.key()` constraint + `ProtocolState.mstb_mint: Pubkey` 영구 필드(배포 후 1회 설정).
2. **A10 HIGH** — burn `authority`를 사용자 → 프로그램/PDA 경유 또는 burn 전 민트-ownership 재검증.
3. **HERMES-H1 HIGH** — `HermesPostedUpdate`에 `posted_price_account: Pubkey` 필드 추가 + 키퍼가 게시된 가격 계정을 재역직렬화해 대조(Supra 교훈: 실행기가 신뢰하는 입력 도메인을 대상 프로그램 기준으로 재증명).
4. **A212 경제 HIGH** — redeem CR 상한 게이트 또는 mint 분모 `max(cr_target, live_CR)` · redeem fee accumulator 분리(헬퍼 팬아웃은 per-tx 전역 상한이 막지만 다중-tx 왕복은 열려 있음).
5. **PT-BLACK-1220-01 MEDIUM(5일차)** — `recover_circuit_breaker`에 지연 파라미터(회전과 동일 100슬롯 타임락 또는 이중-단계) 도입.
6. **PT-BLACK-1214-01 + ☐395** — `verify_program_deployed` :880-883 `..` 폐기 복원(`slot` 보존) + programdata ELF 해시 실측·핀(`EXPECTED_PROGRAMDATA_SLOT`/`EXPECTED_ELF_SHA256`) — `EXPECTED_UPGRADE_AUTHORITY=none` 불변 선호는 **동결 바이트 증명과 결합**할 때만 방어(sTONks: 증명 없는 포기-불변 = 패치 경로 제거).
7. **PT-BLACK-1222-01 MEDIUM** — `:839` Pyth 쓰기-권한 허용목록을 cfg 게이트 또는 2-of-3 임계로 전환 · `TRUSTED_INITIALIZER` 5역할 분리(멀티시그/별도 키).
8. **PT-BLACK-1213-01 MEDIUM** — `validate_spot_vs_twap` 호출 사이트에 redeem 추가 · `total_collateral_value`에서 `price == 0` 볼트를 Err 또는 degraded 계수로 명시(piece=0 조용한 기여 제거).
9. **키퍼 LOW** — `derive_selection_seed`의 `unwrap_or_default()` 2곳(agent_loop.rs:484-485)을 Err 전파 또는 명시 폴백 로그로 · 상류 `.ok()`(:468/:471) 제거.
10. **의존성 위생** — keeper/Cargo.lock 커밋(day 44) · `cargo update -p openssl`(≥0.10.80) · `-p serde_json`(≥1.0.157) · rustls 0.21→0.23/quinn-proto 0.11.19 드리프트 평가.

**Sources**: misskim-skills `git log`(3레인 12-22 착륙 `0f11c45`·`c9fc96e`·`81ddb6e`·`bfbcd7a`) · lib.rs 직독(:63-64 · :119 · :138 · :143 · :585-587 · :838-840 · :917 · :1019 · :1025-1027 · :1034-1044 · :1262-1270 · :1364-1368 · :1761-1769 · :2320 · :2395 · :3124-3144 · :3262 · :3528-3565 · :3572-3594 · :3618-3630 · :4212) · keeper utils.rs(:878-884 · :1003-1056 · :1913/:1921 · :1964-1999) · hermes.rs(:59-70 · guardian 20행) · agent_loop.rs(:240-248 · :468-490) · oracle.rs:856-866 · price_feed.rs:128-146 · rebalance.rs:1136-1146/1232-1242 · optimizer.rs:886-898 · main.rs mod 선언 · 양 록 크레이트 13종 직접 파싱 · docs/index.html 30,438B · api.github.com(anchor releases) · raw advisory 0706/0708/0709 · supra.com · tokenpost · avoid.net · cryptocoin.news · PANews · OKX Orbit · coingabbar · cryptocompass · rektradar 22-dec · hacked.slowmist.io 루트.

## 2026-12-24 — 일일 점검 (A6 day 138 · 코드 138일째 불변 — lib.rs 161,059B · mtime 2026-02-28 13:21:13 · HEAD `23c0163` · dirty 40)

**창**: 2026-12-22T18:00Z → 2026-12-23T18:00Z. **신규 렌즈 6**(A249/TLD Save 폴백-상시-경로 · B15/Paribu 사전-서명 정책 엔진 · B15-A9/Looputo 키퍼 역할 권한 · A6-B15 포크/Saros 구출 인스트럭션 · ☐225/Jasper 신선도 경계 · 도구 평면/Cryptogrep Rust 미지원) 전수 대입 — 코드 불변(bytes+mtime) 확인 → 좌표 캐리 전수 재실측 + 신규 렌즈 방어-기제 grep(「구조적 부재」는 grep 실증 후 판정). **신규 CRITICAL/HIGH 0** · 신규 관측 LOW 2(폴백 Err 전환 권고 · 비-서명 키 회전 = 실효 2-of-2) · 트리 내 정보성 1(humantime unmaintained).

| 벡터 | 판정 | 근거(코드 직독) |
|---|---|---|
| **A6** | ❌ CRITICAL(day 138) | :2320 `#[account(mut, mint::authority = protocol_state)]` vs :2395 `#[account(mut)]` 비대칭 재확인 · `ProtocolState` 블록 `pub mstb_mint` 0 캐리 · burn helper :1353 전달 민트 기준 ATA · :1366 사용자 권한. 수정 3종 캐리(:2395 대칭 핀 · ATA-민트 constraint · `ProtocolState.mstb_mint` 영구 필드). |
| **A10** | ❌ HIGH | :1366 `authority: ctx.accounts.user.to_account_info()` — 소각 권한이 사용자. |
| **HERMES-H1** | ❌ HIGH | hermes.rs:61-69 `HermesPostedUpdate` 7필드(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) · `posted_price_account` keeper 전체 **0** 재실측. **Looputo 렌즈 연결**: 「실행기(키퍼)가 신뢰하는 입력 도메인이 프로그램에 보이지 않는다」는 HERMES-H1과 동형 — Looputo는 키퍼 키 자체가 침해된 사례(키 평면) · Microstable은 가격 소스 위임(입력 평면) → 쿼럼은 키 평면만 막고 입력 평면은 범위/TWAP 게이트가 상한. |
| **A212** | ⚠️ 경제 HIGH | mint 정적 `cr_target`(:1025-1027 `mul_div_floor(gross_musd, SCALE, cr_target)`) vs redeem 실측 `deposits/supply`(:1378-1401) · CR 상한 검사 0 캐리 · 흐름 상한 2%/1.5%(:63-64 · `enforce_single_tx_flow_limit` :1037/:1264 — tx 전역 기준) 캐리. |
| **A249 ← TLD Save** (신규) | ✅ NOT ACTIVE(구조적) + **LOW 권고** | **폴백 전수**: `canonical_twap_price` :3543-3547 = `twap_price == 0`이면 `spot_price.max(1)`(조용한 값 반환 · Err 아님). **도달성 실측(상시 경로 아님)**: `vault.twap_price = next_twap.max(1)` :3141 저장 하단 1 → 첫 갱신 후 0 불가 · `TWAP_ALPHA_PPM = 250_000` **const** :77(α∈[0.25,1] :3566 — 최소 이력·카디널리티 전제 없는 EWMA) · 갱신 전 상태는 `vault.price == 0` :3625(저가 볼트 판별)과 동시 → `require!(effective_price > 0)` :1019 mint 차단 · 온체인 풀 observation 의존 **0**(TLD Save의 `observe()` revert 축 자체 부재). **결정적 차이**: TLD Save의 폴백은 **호출 시점 소스 실패**에서 열리고(Microstable 등가물 = 소스 revert 시의 키퍼 동작 → 12-23 실측 기본값 0·결석체·fail-closed 캐리), Microstable의 폴백은 **저장값 0**에서만 열림. **잔여 LOW**: 폴백이 조용한 `spot` 반환 — 하단 1이 리팩터링으로 제거되는 순간 A249 형태가 **즉시** 열림(현재 도달 불가이므로 Err 전환 비용 0). 예치/인출 양측 모두 `effective_price` 단일 경로 → 한쪽만 폴백하는 비대칭 없음(A212 비-역변환은 별도 축). |
| **B15 ← Paribu** (신규) | ✅ 정책-엔진 동형 캐리 | 사전-서명 정책 층의 등가물 = keeper 제출 전 게이트(신선도 :1005/:3628 · 범위/편차 `validate_spot_vs_twap` 소비 시점) + 온체인 `enforce_single_tx_flow_limit` :1037/:1264(tx 전역 2%/1.5%). 「39tx/$13.6M이 정책을 **통과한 뒤** 차단」 패싯의 Microstable 등가물 = **건당 상한 통과분은 못 막는다**(2% × N tx) — A212 캐리의 「느리고 총량 한정」 축과 동일 · 롤링-거래량형 **누적** 상한(주소·시간 창)은 온체인 **0**(주소당 기준 아님 — 12-23 실측) → Paribu 패싯 ② 「유효 권한자는 허용량 상속」의 잔여 = 키퍼 2키 유출 시 건당 2% 반복(A229 등가 캐리). |
| **B15/A9 ← Looputo** (신규) | ✅ NOT ACTIVE(구조적) + **LOW 관측** | keeper 단일 키로 자금 경로 통과 불가 — `require_keeper_quorum` :3380-3389(`signer_a != signer_b` · 둘 다 `keeper_member`) · `validate_keeper_set` :3361-3374(`Pubkey::default` 거부 · 3키 상호 상이) · 회전 `rotate_keeper_set` :1895 + `KEEPER_ROTATION_DELAY_SLOTS = 100` :133 · 13개 키퍼 쌍 인스트럭션 전수 2-of-3(12-22 캐리) · 단일-키퍼 자금 인스트럭션 0. **「역할 폐지(dead address)」 대응 옵션 실측**: `validate_keeper_set`는 **서명-가능성을 검사하지 않음**(기본·중복만) → 비-서명 가능 pubkey 1개를 포함한 3키 회전이 가능 → 실효 임계 **2-of-2**(**fail-closed 방향** — 취약점 아님 · 사고-대응 런북 항목: 침해 경로가 재도달할 수 있는 새 라이브 키 대신 역할을 죽이는 선택지가 **현재 게이트로 허용됨**). 잔여 = 키 2개 유출 = 쿼럼 통과(A229 등가 · 탐지 트리거 부재 캐리). |
| **A6/B15 포크 ← Saros** (신규) | ✅ NOT ACTIVE(구조적) | lib.rs `rescue` **0** · `withdraw_token|WithdrawToken|sweep` **0** · `close_account|CloseAccount` 0 캐리 — 운영자용 토큰-구출 인스트럭션 부재(「풀에 내장된 출구」 형태 원천 없음) · 특권 인출 표면 = 청산·리밸런스 커밋/리빌·에이전트 지급(전부 2-of-3 또는 프로그램 산정) · 일시정지 능력 = 민트 회로차단기(:58 `MINT_DEPEG_PAUSE_THRESHOLD` · :1013-1014 `DepegMintPaused` · :3762-3763) + `emergency_shutdown`(:1859 설정 · :1886 복구 — **PT-BLACK-1220-01 무타임락 캐리** · :4524는 cfg(test) 블록). Velocity(Solana DEX 거래 전면 정지) 관측과 연결 = Microstable은 「전면 정지」가 아니라 **민트 차단+셧다운** 두 단 — 셧다운 자체는 2-of-3+쿼럼이지만 복구 무타임락. |
| **☐225 신선도 경계 ← Jasper** (신규 렌즈) | ✅ 과거-방향 강제 캐리 | mint `slot.saturating_sub(oracle_slot) <= mint_staleness_limit` :1005 · 볼트 선택 `|| slot.saturating_sub(v.last_oracle_slot) > staleness_limit` :3628 · 회로차단기 `worst_staleness` :3766/:3794 · TWAP 기준 슬롯 `:3124 last_twap_update_slot.max(vault.last_oracle_slot)`. push-형 피드 `updatedAt` 미검증 형태(Jasper modu 서술 — **미입증**)와 반대로 **과거-방향은 강제** · HERMES-H1 미래-방향 캐리. Jasper 자체는 WATCH(기전 상충) — 렌즈만 대입. |
| **도구 평면 ← Cryptogrep** (신규) | ⚠️ 커버리지 갭(취약점 아님) | ToB Cryptogrep = 26 라이브러리/9언어 정적 암호학 인벤토리(**Rust 미지원**) → 프로그램·키퍼 트리는 수동 인벤토리(solana-sdk ed25519-dalek 계열 · sha2/hmac `state_hmac_key`) · PQ 레인 인계 마커. |
| **D34 ← RustSec 창 내** | 전량 트리 밖 + 정보성 트리 내 1 | 양 록 파싱(root 240·solana 584크레이트): serde_bencode·ammonia·tao·croaring·hdf5-metno·perpetual·chrono-tz·cgmath·wasmtime **양 록 0**(양성 대조 serde_json 1.0.149 양 록 존재) · **humantime 2.3.0 solana/Cargo.lock 존재 = RUSTSEC-2026-0542 informational(unmaintained · 전 버전 · patched = [] · 대안 jiff)** — 취약점 아님 · 업스트림(solana 의존 트리) 교체 대기. |
| **B45 / PT-BLACK-1214-01** | ❌ / MEDIUM 캐리 | keeper utils.rs `verify_program_deployed` :822 → `UpgradeableLoaderState::ProgramData {` :880 `..` 폐기(slot·ELF 해시 0) 재실측 · `verify_upgrade_authority_immutable` :896 · `enforce_upgrade_authority_pinning` :1003 · env :43-44 — 「자기-증명 있음·대상-증명 없음」 유지. |
| **PT-BLACK-1222-01** | ⚠️ LATENT MEDIUM 캐리 | `TRUSTED_INITIALIZER` 5역할(:156·:274·:2016·:119→:839·:143→:587) 재실측 승계 — 허용목록(OR 5) vs 임계값(AND 2-of-3). |
| **PT-BLACK-1213-01 / ☐278 / 회전 평면** | ⚠️ 캐리 | 미선택 볼트 가격 무검증(`validate_spot_vs_twap` 호출 1곳 mint) · `let _ = reason;` :632 · 쿨다운 :138/:4158 · `rotate_keeper_set` :1895(2-of-3 + 100슬롯) 불변. |
| **록 핀** | 캐리 | tokio 1.49.0(upstream **1.55.0**) · openssl 0.10.75(0.10.83) · quinn-proto 0.11.13(0.11.19 — B83) · rustls 0.21.12+0.23.36(0.23.49 — ☐182/☐205) · serde_json 1.0.149(1.0.157 도달 — LATENT · `cargo update -p serde_json`) · anchor-lang 0.31.1(patch-unreleased **42연착** · releases 11-03). |
| **대시보드** | ✅ | `docs/index.html` **30,438B**(bytes) · innerHTML/document.write/eval/fetch/외부 script src 전부 **0**. |

**PT-BLACK-1220-01(복구 무타임락)** 블루팀 미반영 **7일차**(`recover_circuit_breaker` :1761 — keeper 2-of-3 + `!emergency_shutdown`만 요구 · 회전은 100슬롯 타임락).

**블루팀 지시(11 — 신규 ④·⑤·⑪, 나머지 캐리)**:
1. **A6 CRITICAL**(day 138): :2395 `#[account(mut, mint::authority = protocol_state)]` 대칭 핀 + `user_mstb_ata.mint == mstb_mint.key()` 검사 + `ProtocolState.mstb_mint: Pubkey` 영구 필드.
2. **A10 HIGH**: burn 권한을 프로그램(PDA `authority = protocol_state` + CPI `invoke_signed`)으로 전환 — 사용자 `authority` :1366 제거.
3. **HERMES-H1 HIGH**: `HermesPostedUpdate`에 `posted_price_account: Pubkey` 추가 + 게시 계정 주소 대조.
4. **A212 경제 HIGH**: redeem CR 상한 검사 또는 mint 분모 `max(cr_target, live_CR)` + redeem fee accumulator 분리.
5. **신규 LOW(A249)**: `canonical_twap_price` :3543-3547의 `twap_price == 0 → spot` 폴백을 `Err(OracleTwapUnavailable)`로 전환(현재 도달 불가 — 하단 1 :3141이 유일한 방어이므로 리팩터링 내성을 코드로 고정). 같은 규칙을 keeper 가격 경로의 「실패 시 기본값」 전수에 적용(현재 0 · 유지).
6. **신규 LOW(Saros 예방)**: `rescue|sweep|withdraw_*`류 인스트럭션 추가 금지 — 불가피하면 2-of-3 + 타임락 + `emit!` 필수(현재 0 ✅ — 회귀 방지 항목).
7. **신규 LOW(Looputo 런북)**: 사고-대응 런북에 「키퍼 → 비-서명 가능 주소 회전(실효 2-of-2)」 옵션 명시 — `validate_keeper_set`가 허용함을 실측(:3361-3374) · 커스터디 정책 엔진(Paribu) 등가물로 keeper에 **주소·시간 창 누적 출금 한한** 추가 검토(온체인은 tx 전역 건당 상한뿐).
8. **PT-BLACK-1220-01**: `recover_circuit_breaker`에 타임락/지연 파라미터(회전과 동일 100슬롯) — 미반영 7일차.
9. **PT-BLACK-1214-01**: `verify_program_deployed`가 programdata `slot` 폐기·ELF 해시 0 → 대상 프로그램 바이트 해시(`MICROSTABLE_EXPECTED_PROGRAM_SHA256`) 검증 추가(자기-증명 `KEEPER_BINARY_SHA256` :1964/:1967/:1974/:1991/:1999와 대칭).
10. **PT-BLACK-1222-01**: :839 오라클 쓰기 허용목록의 cfg 게이트 또는 2-of-3 전환 · PT-BLACK-1213-01 redeem/mint 분모의 전체 볼트 가격 검증.
11. **정보성**: solana/Cargo.lock `humantime 2.3.0`(unmaintained RUSTSEC-2026-0542) — 취약점 아님 · 업스트림 교체(jiff) 시점에 `cargo update` · Cryptogrep은 Rust 미지원이므로 키퍼/프로그램 암호학 인벤토리는 수동 유지(ed25519-dalek · sha2 · hmac).

**Sources**: gist.github.com/saulcapital/84208391c7870587c4a1d74908fdf8ff · gist.github.com/kaltisami/1aedbdd800126934ca6f5f38e024f6b7 · rektradar.xyz 23-dec 카드+brief JSON(`23p13m`) · api.fxtwitter.com ×3 · livebitcoinnews(Saros) · cryptocoin.news(Jasper) · cointelegraph(Paribu) · blog.trailofbits.com/2026/12/23/…(Cryptogrep) · api.llama.fi/hacks(1,438행) · api.github.com(rustsec advisory-db · agave · anchor · advisories) · crates.io ×5 · 로컬: lib.rs(:58·:133·:77·:1005·:1013-1019·:1025-1027·:1353·:1366·:1859·:1886·:2320·:2395·:3124·:3141·:3361-3389·:3543-3566·:3625-3628·:3762-3794·:4524) · keeper utils.rs(:43-44·:822·:880·:896·:1003) · hermes.rs(:61-69) · docs/index.html · 양 록(root 240/solana 584크레이트).

## 2026-12-26 — 일일 점검 (A6 day 140 · 코드 140일째 불변 — lib.rs 161,059B · mtime 2026-02-28 13:21:13 · HEAD `23c0163` · dirty 40 · **12-25 결번** 3레인 미실행)

**창**: 2026-12-23T19:00Z → 2026-12-25T18:00Z (47h 통합창). **신규 렌즈 5**(A251/Butter 검증-후 실행-대상 치환 · A244/Juris 「1단위 입금 → 대량 출금」 · A233/Onyx HTS 상속 검증자 결함 · A200/Coinbase 입금 처리 버그 · A251/Sifi 무한 승인) + D34/RustSec(etherparse 0720/0721 · z3 · iceoryx2 — 전량 트리 밖). **신규 CRITICAL/HIGH 코드 발견 0**(A6 CRITICAL day 140 캐리 · A6 day 139는 결번).

| 벡터 | 판정 | 근거(직독 좌표) |
|---|---|---|
| **A6** | ❌ CRITICAL (day 140) | `:2320 #[account(mut, mint::authority = protocol_state)]`(Deposit 핀) vs `:2395 #[account(mut)]`(Redeem bare) 비대칭 — 코드 불변이라 판정 불변. `ProtocolState`에 `mstb_mint` 필드 없음(11-30 확정) |
| **A10** | ❌ HIGH | burn CPI `:1366 authority: ctx.accounts.user.to_account_info()` — 사용자 권한 소각 |
| **HERMES-H1** | ❌ HIGH | `hermes.rs:61 HermesPostedUpdate` **7필드**(symbol·collateral_index·price·confidence·publish_time·observed_slot·signature) — `posted_price_account` **0** |
| **A212** | ⚠️ HIGH(경제) | mint 분모 **정적** `cr_target`(:1025-1027) vs redeem 분모 **실측** `total_deposits`(:1378-1380) · redeem 수수료 갇힘(burn/공급 전액 :1360-1370·:1470-1475 · payout net :1372-1376) · redeem 블록(:1208-1480) **CR 상한 0** · 왕복 차단 = per-tx 2%/1.5%(:63-64)·슬롯 절대한도 |
| **A251 (신규 named)** | ✅ NOT ACTIVE(구조적) | `asm!\|program_asm\|set_len(\|from_raw_parts\|transmute` **0** · `offset` **0** · raw `invoke` **2곳**(:446 agent 키 system transfer · :3002 rent diff system transfer) 전부 `system_instruction::transfer` **정적 타깃** · 토큰 승인/위임 평면(`approve\|delegate\|revoke\|SetAuthority\|Approve`) **0** → 잔존 승인 승수 부재. **Solana 등가물 = B112(CPI 후 재검증 갭)**: `UncheckedAccount` 11사이트·`to_account_info()` 41곳에서 「검증한 AccountInfo == invoke에 넘긴 AccountInfo」는 현재 같은 참조 — 검증 후 사용 전 **공격자 프로그램 CPI**가 끼는 순간 깨진다(현재 CPI 전부 system_program). LATENT: 수동 직렬화 버퍼 오프셋/UncheckedAccount 프로그램-ID 타깃 CPI 도입 시. ☐402 |
| **A244 / Juris 진입 금액** | ✅ NOT ACTIVE(구조적) | mint 입금 금액 = 단일 파라미터 `collateral_amount`가 **크레딧(:1025 gross_musd · 장부 5곳 :1131/:1139/:1147/:1155/:1198 `checked_add`)과 실제 전송(:1103 `token::transfer_checked` · :1113 amount)에 동일 사용** → 「1 lamport 이동 · N 크레딧」 불가(SPL이 `amount`를 정확히 이동). redeem도 `musd_amount`가 burn(:1360-1369)·장부 차감(:1467/:1474)·payout(:1373)에 동일. LATENT: 입장 금액이 잔액 델타가 아닌 **파라미터** 기반 — 크레딧 소스를 전송과 다른 값으로 리팩터링하면 즉시 A244형. ☐403 |
| **A233 / Onyx 상속 코드 결함** | ⚠️ LATENT(LOW) | 키퍼 상속 컴포넌트 핀: `anchor-client 0.31.1`(anchor-lang 0.31.1 — **패치 미출시 43연착** = 상류 수정 0 → 전파 불가 상태) · `pyth-sdk-solana 0.10.6` · `pythnet-sdk 2.3.1` · `solana-client/solana-sdk 2.3.0`(solana-sdk #1136/#1140 — 레드 A247/A250 NOT ACTIVE 캐리) · `borsh 1.5` · 「상류 결함→수정 커밋→내 핀」 장부 **부재** → ☐404 |
| **A200 / Coinbase 입금 기록** | ✅ NOT ACTIVE(캐리) | `claim_stake :636-668` 지급이 **에스크로 실측 lamports**(`escrow_info.lamports()` :654-659) 기준 · 원자 청리 :663-664 — 기록 주입 경로 0(12-02 캐리 · 코드 불변) |
| **A251 / Sifi 무한 승인** | ✅ NOT ACTIVE(구조적) | 승인 평면 0(A251 행과 동일 근거) |
| **D34 / RustSec** | ✅ 전량 트리 밖 | etherparse·z3·iceoryx2-bb-container·alg_ds·array-queue·emap·id-map·messagepack-rs·portaudio 양 록 **0**(양성 대조 serde_json 1.0.149 양 록 · humantime 2.3.0 정보성 solana 록) · ahash 0.8.12 양 록(agave #17234 chore — 비보안) |
| **PT-BLACK-1220-01** | ⚠️ MEDIUM | `recover_circuit_breaker :1761` 쿼럼 1(`require_keeper_quorum`)·타임락/지연 **0** — 회전은 100슬롯(:133). **블루팀 미반영 day 9**(캘린더 산출: 12-24 day 7 → 12-25 결번 → 12-26; 커서의 「10일차 예정」은 +2/일 표기 드리프트 — 본 문서 기준) |
| **PT-BLACK-1214-01** | ⚠️ MEDIUM | keeper utils.rs:880-883 `UpgradeableLoaderState::ProgramData { upgrade_authority_address, .. }` **slot 폐기** · ELF 워드바운드(`\b[Ee]lf\b\|ELF`) **0** · 배선 main.rs:169/:179 → utils.rs:892 enforce → :896 verify |
| **PT-BLACK-1222-01** | ⚠️ LATENT | `TRUSTED_INITIALIZER` 6행 = 정의 :92 · :119 `PYTH_TRUSTED_WRITE_AUTHORITY`→:839 쓰기 허용목록 · :143 `PROTOCOL_TREASURY`→:587 · :156 초기화 · :274 마이그레이션 · :2016 devnet — **5역할 단일 키**(허용목록 OR 5 vs keeper AND 2-of-3) |
| **PT-BLACK-1213-01** | ⚠️ | `validate_spot_vs_twap` 호출 **1곳**(:997 mint만) — redeem은 `count_degraded_vaults` 완화형 |
| **PT-ARCH-1129-01 · B45** | ⚠️/❌ | 업그레이드 게이트 = 기동 1회·신원만(위 :880-883) · `microstable/security/program-immutability-proof.txt`는 관측값 0(주장) · 배포 델타 +6일(02-22 검증 → 02-28 재배포 slot 445171946) |
| **☐278 벌칙-귀속** | ⚠️ | `let _ = reason;` **:632**(lib.rs 전체 `let _ =` **1곳**) · 쿨다운 `:138 = 100` · `AgentStatus` 독자 :482/:506/:534/:559/:4165/:4212(Active) — Slashed 구별 코드 0 · Deregistered 전이 가능(잠김 아님) |
| **회전/권한 평면** | ✅ | `rotate_keeper_set :1895`(EmergencyShutdown ctx + 2-of-3) · `:1912 pending_keeper_activation_slot = slot+KEEPER_ROTATION_DELAY_SLOTS(100 :133)` · 임계값 동일(회전=자금 2-of-3) |
| **록 핀** | ⚠️ | tokio 1.49.0(upstream 1.55.0) · openssl 0.10.75(0.10.83 — B83/☐206) · rustls 0.21.12/0.23.36(0.23.49 — ☐182) · quinn-proto 0.11.13(0.11.19) · serde_json 1.0.149 **LATENT**(수정 1.0.157 도달) · anchor-lang 0.31.1 양 록(A157/A158/A164/A177 잠재 · 패치 미출시 43) · **keeper/Cargo.lock 부재 day 47** |
| **대시보드** | ✅ | 30,438B — innerHTML/document.write/eval/fetch/외부 `<script src>` **전부 0** |

**블루팀 지시**:
1. **A6**(140일째 미반영): `:2395`에 `mint::authority = protocol_state` 대칭 핀 + `require_keys_eq!(user_mstb_ata.mint, mstb_mint.key())` + `ProtocolState.mstb_mint: Pubkey` 영구 필드.
2. **PT-BLACK-1220-01**(day 9): `recover_circuit_breaker`에 타임락/지연 파라미터(회전 100슬롯과 대칭) 또는 `resume` 2단계(pending→apply).
3. **A212**: redeem CR 상한 게이트 또는 mint 분모 `max(cr_target, live_CR)` + redeem 수수료 누적기 분리(갇힌 수수료가 `deposits/supply`를 ratchet하지 않게).
4. **(신규 ☐403)** mint/redeem 각 **「1 lamport in → N out」 단위 테스트** 추가 — 크레딧 소스(`collateral_amount`)와 전송 소스(`:1113`)가 같은 변수임을 고정(리팩터링 방지 가드).
5. **(신규 ☐402)** `UncheckedAccount` 11사이트 중 **프로그램 ID를 CPI 타깃으로 쓰는 사이트 = 0**을 CI 정적 검사(grep/clippy)로 고정 + 검증-후-사용 사이 공격자 프로그램 CPI 0 유지(B112 족 — `to_account_info()` 41곳은 같은 참조임을 주석으로 명시).
6. **(신규 ☐404)** 상속 컴포넌트 핀 장부(anchor-client · pyth-sdk-solana · pythnet-sdk · solana-client/sdk · borsh) — 상류 결함→수정 커밋→내 핀 버전·전파 상태를 keeper README 또는 `security/`에 기록(Onyx 「부모 수정 미전파」 방지).
7. **keeper/Cargo.lock 커밋**(day 47) · `cargo update -p serde_json` ≥1.0.157 · openssl 0.10.83 · quinn-proto 0.11.19 · tokio 1.55.0.
8. **HERMES-H1**: `HermesPostedUpdate`에 `posted_price_account: Pubkey` 결속 · **A10**: burn 대칭(사용자 ATA의 mint 결속).
9. **PT-BLACK-1214-01**: `verify_program_deployed`에 programdata `slot` 대조 + ELF 해시(자기 바이너리 `KEEPER_BINARY_SHA256` 기계를 대상 프로그램에도 적용).
10. **PT-BLACK-1222-01**: `:839` 쓰기 허용목록을 cfg 게이트하거나 `PYTH_TRUSTED_WRITE_AUTHORITY`를 키퍼 쿼럼으로 대체(오라클 제출 경로 무허가화 시 1-of-5 방지).
11. 12-24 지시 1~11(폴백→Err · 구출 인스트럭션 금지 · dead-address 회전 런북 포함) 유지.

**Sources**: PandaSecurity(dev.to) `butter-network-router-v3-exploit-how-a-memory-corruption-bug-drained-28m-1el` · Stalkchain `butter-network-router-v3-exploit-3-million-approval-drain` · thedefiant `blockaid-reports-2-8-million-butter-network-exploit` · Crypto Times(Butter 12-24 · Sifi 12-25) · crypto.news(sifi · `497k-o2-exploit-linked-to-wallet-that-bought-xcn-before-onyx-attack`) · defi-due-diligence `onyx-xcn-exploit-bridge-halted`(1차 = Onyx 공식 15:28Z) · Stalkchain `juris-protocol-terra-classic-exploit-kucoin-frozen` · CoinDesk `coinbase-exploited-for-usd80-million` · RustSec `crates/etherparse/RUSTSEC-2026-0720.md`·`0721.md` · GitHub API(agave·anchor·SPL·solana-sdk) · crates.io(핀 드리프트).
## 2026-12-27 — 일일 점검 (A6 day 141 · 코드 141일째 불변 — lib.rs 161,059B · mtime 2026-02-28 13:21:13 · HEAD `23c0163` · dirty 40 · 표준 24h 창 · 3레인 정상 실행)

**창**: 2026-12-25T18:00Z → 2026-12-26T18:00Z. **신규 렌즈 2**(A254 Sifi 바운드-무검증 쓰기 오프셋 · A255 Boss Token 중첩-프레임 공유 지급) + 강화 3족 렌즈(A234 Umbra V1 · B15/A9 Looputo PM · B15 Antarctic) + **관측 정정 1**(`assert_invariants` 서술). 코드 불변(bytes+mtime) → 캐리 전수 재실측.

| 벡터 | 판정 | 근거(코드 실측) |
|---|---|---|
| **A6 mint-authority 비대칭** | ❌ **CRITICAL(day 141)** | `:2320 #[account(mut, mint::authority = protocol_state)]` vs `:2395 #[account(mut)]` 재실측 · `ProtocolState` struct 블록에 `mstb_mint` 필드 **0** |
| **A10 burn authority=user** | ❌ HIGH 캐리 | `:1366 authority: ctx.accounts.user.to_account_info()` |
| **HERMES-H1 posted_price_account 부재** | ❌ HIGH 캐리 | hermes.rs `HermesPostedUpdate` 7핀(좌표계 캐리 — 코드 불변) |
| **A212 방향별 비-역변환(redeem fee ratchet + CR 상한 부재)** | ⚠️ 부분방어(경제 HIGH) | 구조 불변(`:1025-1027` 정적 `cr_target` vs `:1378-1401` 실측 `deposits/supply`) · 블루팀 수정 전 |
| **☐278 벌칙-귀속(`let _ = reason;`)** | ⚠️ | `:632` 재실측 · `emit!` 0 |
| **B45 / PT-ARCH-1129-01 / PT-BLACK-1214-01** | ⚠️ | 게이트 배선 캐리(main.rs:169/179 → utils.rs:892/896 · `:880-883` slot 폐기 · ELF 해시 0) |
| **PT-BLACK-1220-01 회로차단기 복구 무타임락** | ⚠️ MEDIUM — **블루팀 미반영 day 10**(캘린더 12-20 기준) | `recover_circuit_breaker` `:1761-1771` = `require_keeper_quorum` + `!emergency_shutdown`만 · `CIRCUIT_BREAKER_RECOVERY_DELAY\|recovery_delay` **0** |
| **PT-BLACK-1222-01 허용목록(OR) 5멤버** | ⚠️ LATENT | 캐리(`:838-840` · `TRUSTED_INITIALIZER` 5역할 · 3단 재실측은 코드 불변으로 캐리) |
| **A254 바운드-무검증 쓰기 오프셋 → 권한 필드 덮어쓰기 (신규 렌즈)** | ✅ NOT ACTIVE(구조적) · LATENT | lib.rs `unsafe`·`zero_copy`·`bytemuck`·`from_bytes`·`transmute`·`union`·`MaybeUninit`·`get_unchecked`·`from_raw_parts`·`set_len` **전부 0** · `copy_from_slice` **3곳 전부 고정-타깃·고정-길이**: `:3028 data[..8].copy_from_slice(&T::DISCRIMINATOR)`(Anchor 판별자) · `:3357 out.copy_from_slice(&digest[..8])`(`out:[u8;8]`) · **`:3471 weights_bytes[start..start+8]`의 `start = i*8`(`:3470`)은 `[u64;4].enumerate()`(`:3469`) 유도 → 상한 32 = `[0u8;32]`(`:3468`) 크기 — 호출자-공급 오프셋 0** · keeper `unsafe` 4곳 = `libc::geteuid()`(config.rs:927·optimizer.rs:837·rebalance.rs:1268·utils.rs:637 = FFI 읽기, 비메모리) · `from_raw_parts`·`set_len`·`transmute`·`get_unchecked` keeper 0 · Solana의 「프레임 내 권한 필드」= `Signer`(런타임 검증, 프로그램이 덮어쓸 수 없음) · **LATENT**: 호출자-공급 오프셋 `copy_from_slice`/`zero_copy`/`unsafe` 포인터 도입 시 즉시 활성(☐408) |
| **A255 중첩-프레임 공유 지급 (신규 렌즈)** | ✅ NOT ACTIVE(구조적) · LATENT | 잔액-델타 지급 검증 **전무**: `balance_before`·`balanceBefore`·`snapshot`·`.amount`·`accessor::amount`·`vault.*(balance\|amount)` **0** · 지급 = SPL `transfer_checked` **2** + `mint_to` 1 + `burn` 1(이동량=크레딧 결속 — 12-26 A244 실측) · raw `invoke` **0** · 재진입 입구 0(Token-2022 `transfer_hook`/`TransferHook`/`spl_token_2022` **0** — SPL Token은 콜백 없음) · **LATENT**: Token-2022 훅 도입(☐358(d)) 또는 잔액-델타 검증 리팩터링 시 중첩 프레임이 스냅샷 공유(☐409) |
| **A234 휴면-표면(Umbra V1 렌즈)** | ✅ | 레거시 표면 = `MigrateLegacyState`(`TRUSTED_INITIALIZER` :272-276 게이트 · 12-19 실측) + `devnet_force_reinit`(cfg) — V1/V2 공존 리저브 없음(단일 프로그램) |
| **Looputo 렌즈(키퍼 단일 키)** | ✅ | keeper **2-of-3** 쿼럼(`require_keeper_quorum` — 중복 서명 거부) + 회전 100슬롯 타임락(`KEEPER_ROTATION_DELAY_SLOTS` :133) → 단일 키 탈취로 자금 경로 불가 · 대응 런북 = `emergency_shutdown` + 회전(Looputo 「Keeper→burn address」의 등가물은 **회전으로 교체**) · 잔존 2(2키 유출 = A229 등가 · 유출 탐지 트리거 부재) 캐리 |
| **Antarctic 렌즈(커스터디얼)** | N/A → B15 캐리 | 비커스터디얼 · keeper 로컬 키 핀 `utils.rs:673-685`/`:698-717`(12-28 LOW 캐리) |
| **의존성 핀(양 록 파싱)** | ⚠️ 캐리 | quinn-proto 0.11.13(B83 HIGH · upstream **0.11.19**) · rustls 0.21.12+0.23.36(☐182 · upstream 0.23.49) · tokio 1.49.0(☐205) · openssl 0.10.75(☐206 LOW · upstream **0.10.83** — 드리프트 8 패치로 확대) · anchor-lang 0.31.1(A157/A158/A164/A177 잠재 · patch-unreleased **44**) · serde_json 1.0.149 **LATENT**(≥1.0.157 `cargo update -p serde_json` 지시 유지) · humantime 2.3.0 정보성 · spl-tlv-account-resolution 0.9.0/0.10.0 LATENT LOW · 창 내 RustSec 신규 **0** |
| **대시보드** | ✅ | 캐리(외부 script src 0) — 코드 불변이므로 재실측 생략 표기 |

**관측 정정(11-30 PART B 서술)**: 「`assert_invariants`(:1222)는 장부↔vault만 대조하므로 통과」→ 실측: `:1222`는 빈 행, `assert_invariants`(**:3505-3526**)는 `validate_weight_sum` · `cr_target > 0` · `max_mint/max_redeem_per_slot_ppm ≤ SCALE` · `weights[i] ≤ weight_cap`의 **파라미터 불변식**이며 vault SPL 잔액 판독 **0**. 올바른 서술 = 「A6 경로는 파라미터 불변식을 건드리지 않아 통과」. **A6 판정·좌표 불변**.

**블루팀 지시(우선순위)**:
1. **A6(CRITICAL, day 141)**: `:2395`에 `mint::authority = protocol_state` 대칭 핀 + `user_mstb_ata.mint == mstb_mint.key()` require + `ProtocolState.mstb_mint: Pubkey` 영구 필드.
2. **A10 / HERMES-H1(HIGH)**: burn `authority`를 PDA/프로그램 서명으로 · `HermesPostedUpdate`에 `posted_price_account: Pubkey` 결속.
3. **PT-BLACK-1220-01(MEDIUM, 미반영 day 10)**: `recover_circuit_breaker`에 복구 지연 상수(회전의 `KEEPER_ROTATION_DELAY_SLOTS`와 동일 패턴) + 주기적 재검사.
4. **신규 권고(LOW)**: (a) ☐408 — 현행 `copy_from_slice` 3사이트(:3028·:3357·:3471)에 「오프셋 출처 = 상수/루프-인덱스」 주석 명시(리팩터링 내성) (b) ☐409 — Token-2022 도입 결정 시 잔액-델타 지급 검증·전송 훅 금지 조항을 사전에 명문화.
5. **의존성**: `cargo update -p quinn-proto`(≥0.11.19) · `-p openssl`(≥0.10.80 — 현행 0.10.83) · `-p serde_json`(≥1.0.157).

**신규 CRITICAL/HIGH 코드 발견: 0**(A6 CRITICAL day 141 캐리 · A10/HERMES-H1/B83 HIGH 캐리 · 코드 141일째 불변).

**Sources**: 로컬 실측(lib.rs bytes/mtime · `unsafe|copy_from_slice|zero_copy|bytemuck|transmute|from_bytes|balance_before|snapshot|\.amount|transfer_hook|invoke` 전수 grep · `assert_invariants` :3505-3526 · `compute_rebalance_commit` :3462-3472 · `recover_circuit_breaker` :1761-1771 · keeper 32파일 `unsafe` 전수 · 양 록 `name/version` 파싱 · crates.io API[UA]) · api.fxtwitter.com(SlowMist_Team 2136490717396787384 · krumakes 2136742204295270794 · LidoFinance 2136473278491541660) · rektradar.xyz 25·26-dec 브리프 JSON · aicoin.com/en/news-flash/3263132 · pioneerweb3.com Looputo PM 인용 · `gh api`(RustSec/anchor/agave/SPL/solana-sdk) · hacked.slowmist.io · rekt.news.
