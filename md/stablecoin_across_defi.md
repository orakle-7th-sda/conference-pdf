# Stablecoins Across DeFi — A Category-by-Category Breakdown

**Author:** KAIST Blockchain Research Society Orakle — 7th ODA Team

**기준 시점:** 2026년 3월 | **참고:** defi_ecosystem_taxonomy_2026.md

---

> **Disclaimer**
>
> 본 문서는 정보 제공 목적으로만 작성되었으며, 투자 권유 또는 금융 자문이 아닙니다. 스테이블코인 및 DeFi 프로토콜에 대한 참여는 디페그 리스크, 스마트 컨트랙트 취약점, 유동성 리스크, 규제 불확실성 등 상당한 위험을 수반합니다. 어떠한 결정도 독립적인 조사와 전문가 상담을 거쳐 본인의 판단 하에 이루어져야 합니다.
>
> **데이터 정확성:** 본 문서의 수치 및 프로토콜 현황은 특정 시점의 추정값이며 실시간으로 변동됩니다. 최신 데이터는 [DefiLlama](https://defillama.com) 등 온체인 데이터 플랫폼에서 직접 확인하십시오.
>
> **외부 링크 주의:** 본 문서의 링크는 작성 시점 기준으로 검증되었으나, 이후 도메인 변경·만료·사이트 탈취(domain hijacking) 등이 발생할 수 있습니다. 링크 접속 전 URL을 반드시 확인하고, 지갑 연결이나 자산 입력 시 공식 소셜 채널 및 온체인 컨트랙트 주소를 교차 검증하십시오. 피싱 사이트에 각별히 주의하십시오.

---

스테이블코인은 단순히 "발행"되는 것이 아니라, DeFi 전 범주에 걸쳐 **원자재(raw material)** 처럼 흐른다. 아래는 19개 DeFi 범주 기준으로, 스테이블코인이 각 범주에서 어떤 형태로 존재하는지 정리한 것이다.

---

## 요약 한눈에 보기

| 범주              | 스테이블코인 역할         | 존재 형태                                   |
| ----------------- | ------------------------- | ------------------------------------------- |
| 스테이블코인/CDP  | **발행처**                | DAI, USDS, GHO, crvUSD, USDe, BOLD          |
| RWA               | **발행처 + 담보**         | USD0, USDY (T-bill 수익형)                  |
| 렌딩              | **예치 자산 + 차입 자산** | USDC, USDT, DAI 예치/대출                   |
| DEX/AMM           | **유동성 풀 구성 자산**   | USDC/ETH 풀, 3pool(DAI+USDC+USDT)           |
| 일드 어그리게이터 | **전략 실행 자산**        | USDC 볼트, USDe 파밍                        |
| 큐레이터          | **볼트 기준 자산**        | USDC/USDT 볼트 큐레이션                     |
| 고정수익/Pendle   | **수익 분리 대상**        | PT-USDC, YT-USDe                            |
| 퍼페츄얼 DEX      | **마진/결제 통화**        | USDC 증거금, USDT 정산                      |
| 브릿지            | **이동 자산**             | USDC(CCTP), USDT 크로스체인                 |
| DEX 어그리게이터  | **라우팅 경유 자산**      | 스왑 시 중간 경유                           |
| 인텐트 프로토콜   | **정산 통화**             | 인텐트 결과물로 수령                        |
| 리퀴드 스테이킹   | **간접 연관**             | stETH 담보로 스테이블 차입                  |
| 리스테이킹        | **간접 연관**             | Symbiotic은 USDC도 리스테이킹 자산으로 허용 |
| BTCfi             | **페어 자산**             | WBTC/USDC AMM, 렌딩 차입                    |
| 예측 시장         | **베팅 통화**             | USDC로 포지션 진입                          |
| 보험              | **보험료/보상 통화**      | USDC로 보험료 납부, 보상 수령               |
| 오라클            | **가격 피드 대상**        | USDC/USD, DAI/USD 피드 제공                 |
| DAO 거버넌스      | **재무 보유 자산**        | DAO Treasury에 USDC/DAI 보유                |

---

## 1. 스테이블코인 발행처 (CDP / 합성 달러)

스테이블코인이 **태어나는** 곳.

### CDP 방식 (담보 → 스테이블 민팅)

```
사용자가 ETH/wstETH/wBTC 등을 담보로 잠금
→ 프로토콜이 스테이블코인을 새로 발행
→ 사용자가 갚으면 담보 환급 + 스테이블 소각
```

| 프로토콜                                | 발행 스테이블코인 | 주요 담보              |
| --------------------------------------- | ----------------- | ---------------------- |
| **[Sky (MakerDAO)](https://sky.money)** | DAI, USDS         | ETH, wstETH, wBTC, RWA |
| **[Aave](https://aave.com)**            | GHO               | Aave 예치 자산 전체    |
| **[Curve](https://curve.fi)**           | crvUSD            | wstETH, wBTC, WETH     |
| **[Liquity v2](https://liquity.org)**   | BOLD              | ETH, stETH, rETH       |
| **[Frax](https://frax.finance)**        | FRAX              | USDC + 알고리즘        |

### 법정화폐 담보 방식 (Fiat-backed)

```
발행사가 실제 달러를 은행에 보유
→ 1:1로 스테이블코인 발행
→ 중앙화되어 있지만 가장 널리 쓰임
```

| 프로토콜                                                         | 발행 스테이블코인 | 특징                                                               |
| ---------------------------------------------------------------- | ----------------- | ------------------------------------------------------------------ |
| **[Circle](https://circle.com)**                                 | USDC              | 미국 규제 준수; 30개 체인 네이티브; DeFi 기축 통화                 |
| **[Tether](https://tether.to)**                                  | USDT              | 최대 시총 (~$130B+); 주로 CEX 연계; DeFi에서도 광범위 사용         |
| **[World Liberty Financial](https://worldlibertyfinancial.com)** | USD1              | 트럼프 가족 프로젝트; 2025년 급성장 TVL $2B+; BNB Chain + 이더리움 |

### 합성 달러 방식 (델타 중립)

```
ETH 현물 매수 + ETH 퍼프 숏 = 가격 중립 포지션
→ 이 포지션을 담보로 USDe 발행
→ 퍼딩비(funding rate)가 sUSDe 수익이 됨
```

| 프로토콜                                     | 발행 스테이블코인 | 메커니즘                                        |
| -------------------------------------------- | ----------------- | ----------------------------------------------- |
| **[Ethena](https://ethena.fi)**              | USDe / sUSDe      | ETH·BTC 델타 중립                               |
| **[Synthetix](https://synthetix.io)**        | sUSD              | SNX 담보 + 합성 자산 발행; 퍼프 DEX 담보로 활용 |
| **[Usual Protocol](https://usual.money)**    | USD0              | T-bill RWA 담보                                 |
| **[f(x) Protocol](https://fx.aladdin.club)** | fxUSD             | ETH 구조화 분리                                 |

---

## 2. RWA — 수익형 스테이블코인

국채 수익을 온체인으로 가져와 스테이블코인처럼 동작하는 자산.
전통적 스테이블코인(USDC)과 달리 **이자가 붙는다**는 게 핵심 차이.

```
T-bill 수익 (~4–5%) → 온체인 토큰화
→ OUSG(Ondo), USDY(Ondo), BUIDL(BlackRock), STBT(Matrixdock)
→ DeFi에서 담보 또는 수익 자산으로 활용
```

| 토큰  | 발행처                                   | 수익 출처 | DeFi 활용        |
| ----- | ---------------------------------------- | --------- | ---------------- |
| USDY  | **[Ondo](https://ondo.finance)**         | 미국 국채 | Morpho 담보, AMM |
| OUSG  | **[Ondo](https://ondo.finance)**         | 미국 국채 | 기관 보유        |
| BUIDL | **[BlackRock](https://securitize.io)**   | 국채+레포 | Sky RWA 담보     |
| USD0  | **[Usual](https://usual.money)**         | T-bill    | Curve 풀, Pendle |
| STBT  | **[Matrixdock](https://matrixdock.com)** | 단기 국채 | Morpho 담보      |

> **핵심**: 이 토큰들은 "스테이블코인처럼 쓰이지만 수익이 나는" 자산 — RWA와 스테이블코인의 경계에 위치

---

## 3. 렌딩 — 가장 많은 스테이블코인이 흐르는 곳

스테이블코인이 **예치 자산**이자 **차입 자산**으로 동시에 존재.

### 예치 측 (공급)

```
USDC 보유자 → Aave에 예치 → 이자 수익 (공급 APY)
              Morpho 볼트에 예치 → 큐레이터가 운용
```

### 차입 측 (수요)

```
wstETH 담보 예치 → USDC 차입 → DeFi에 활용
BTC 담보 예치 → DAI 차입 → 레버리지 또는 운용
```

### 왜 스테이블코인 수요가 많은가?

- 레버리지 롱: ETH 담보 → USDC 차입 → ETH 재매수
- 유동성 확보: 자산 매도 없이 운영자금 확보
- 수익 farming: 차입한 스테이블로 고수익 전략 실행

| 프로토콜                                    | 주요 스테이블 시장     | 특징                      |
| ------------------------------------------- | ---------------------- | ------------------------- |
| **[Aave v3](https://aave.com)**             | USDC, USDT, DAI, GHO   | 가장 깊은 스테이블 유동성 |
| **[Morpho](https://morpho.org)**            | USDC, USDT (볼트 단위) | 큐레이터가 리스크 관리    |
| **[Spark](https://spark.fi)**               | DAI, USDS              | Sky 생태계 연동           |
| **[Compound v3](https://compound.finance)** | USDC (단일 차입 자산)  | cUSDCv3 모델              |

---

## 4. DEX / AMM — 스테이블코인이 풀을 구성

스테이블코인이 **유동성 풀의 한쪽 또는 양쪽**을 구성.

### 스테이블-스테이블 풀 (Curve 특화)

```
DAI + USDC + USDT = 3pool (Curve)
→ StableSwap 알고리즘으로 슬리피지 최소화
→ 스테이블코인 간 대규모 교환 가능
```

주요 Curve 스테이블 풀:

- **3pool**: DAI + USDC + USDT (DeFi의 핵심 유동성 허브)
- **FRAX/USDC**: Frax 스테이블 풀
- **crvUSD/USDC**: Curve 자체 스테이블 풀
- **USDe/USDC**: Ethena 스테이블 풀

### 스테이블-변동성 풀 (Uniswap 등)

```
ETH/USDC 풀 → 가격 발견 + 유동성 제공
wBTC/USDT 풀
```

### ve(3,3) DEX (Aerodrome, Velodrome)

```
스테이블 풀에 유동성 제공 → 거버넌스 투표 → 추가 인센티브 획득
→ USDC/USDT 풀이 핵심 수익 풀 중 하나
```

---

## 5. 일드 어그리게이터 — 스테이블코인을 굴리는 곳

스테이블코인을 예치하면 **자동으로 최적 전략 실행**.

### [Yearn Finance](https://yearn.fi)

```
USDC 예치 → Yearn이 자동으로:
  → Aave에 예치 (기본 이자)
  → Curve 3pool LP (수수료 + CRV 보상)
  → Convex에 스테이킹 (추가 CVX 보상)
  → 복리 재투자
```

### [Convex Finance](https://convexfinance.com)

```
DAI/USDC/USDT → Curve 3pool LP 토큰 → Convex 스테이킹
→ veCRV 파워로 CRV 방출 부스트 + CVX 보상
```

### [Sommelier Finance](https://sommelier.finance)

```
USDC → 오프체인 전략가가 설계한 복합 전략 실행
(Aave 렌딩 + Curve LP + 헤징 조합)
```

---

## 6. 큐레이터 / 리스크 큐레이터 — 스테이블 볼트 운용

큐레이터가 운용하는 볼트의 **상당수가 스테이블코인 볼트**.

```
사용자 → USDC를 Morpho 볼트에 예치
큐레이터(Steakhouse, Gauntlet 등)가:
  → 어떤 마켓에 USDC를 빌려줄지 결정
  → 담보 종류별 비중 설정 (stETH 담보 vs wBTC 담보 등)
  → 리스크 한도 내에서 최적 배분
```

주요 스테이블 볼트 예시:

- **[Steakhouse](https://steakhouse.financial) USDC**: 스테이블 담보 80–90%, 보수적
- **[Gauntlet](https://gauntlet.network) USDC Core**: 시뮬레이션 기반 최적화
- **[Hyperithm](https://hyperithm.com) USDC Degen**: 고수익 추구 (~$16.2M TVL)
- **[Hyperithm](https://hyperithm.com) USDT**: 테더 기반 볼트

---

## 7. 고정수익 / [Pendle](https://pendle.finance) — 스테이블 수익을 분리

스테이블코인의 **미래 이자 흐름을 토큰으로 분리**해 거래.

```
USDC를 Aave에 예치하면 aUSDC(이자 누적) 획득
→ Pendle에서 aUSDC를 PT-USDC + YT-USDC로 분리

PT-USDC: 만기에 USDC 원금 수령 (고정 수익, 할인 매입)
YT-USDC: 만기까지 모든 Aave 이자를 수령 (변동 수익 투기)
```

주요 Pendle 스테이블 마켓:

- **PT/YT-USDC** (Aave 이자 분리)
- **PT/YT-USDe** (Ethena 펀딩비 분리) ← 가장 인기 있는 마켓
- **PT/YT-USD0** (Usual RWA 수익 분리)
- **PT/YT-USDY** (Ondo 국채 수익 분리)

> **활용 사례**:
>
> - 고정 수익 원하는 기관: PT-USDe 매입 → 만기에 USDe 확정 수령
> - 수익률 상승에 베팅: YT-USDe 매입 → 펀딩비 오르면 큰 수익

---

## 8. 퍼페츄얼 DEX — 증거금 + 정산 통화

스테이블코인이 **마진(증거금)** 과 **손익 정산** 통화로 사용.

```
Hyperliquid: USDC로 증거금 납부 → ETH 퍼프 포지션 개설
→ 수익/손실이 USDC로 정산
→ 펀딩비도 USDC로 수수
```

| 프로토콜                                   | 증거금 통화    | 정산 방식                                         |
| ------------------------------------------ | -------------- | ------------------------------------------------- |
| **[Hyperliquid](https://hyperliquid.xyz)** | USDC           | USDC 정산                                         |
| **[dYdX v4](https://dydx.exchange)**       | USDC           | USDC 정산                                         |
| **[GMX v2](https://gmx.io)**               | USDC, ETH, BTC | 다중 자산 정산                                    |
| **[Drift](https://drift.trade)**           | USDC           | USDC 정산                                         |
| **[Synthetix](https://synthetix.io)**      | sUSD           | SNX 담보 발행; Kwenta 등 프론트엔드의 퍼프 증거금 |

> Ethena의 USDe 수익 원천이 바로 여기서 나옴:
> ETH 현물 매수 + 퍼프 DEX에서 ETH 숏 → 펀딩비 수취 → sUSDe 수익

---

## 9. 브릿지 — 스테이블코인 이동 경로

스테이블코인이 **체인 간 이동**하는 핵심 자산.

### [Circle CCTP](https://www.circle.com/cross-chain-transfer-protocol) (USDC 전용)

```
이더리움의 USDC → burn
→ Solana/Arbitrum/Base에서 mint
→ 합성 자산 없이 네이티브 USDC 이동
→ 2025년 Q3 $31B 처리
```

### [Stargate](https://stargate.finance) (범용)

```
이더리움 USDC → Stargate 통합 유동성 풀
→ Arbitrum USDC로 즉시 출금
→ 합성 토큰 없이 통합 풀에서 처리
```

**왜 스테이블코인이 브릿지에서 중요한가?**

- 브릿지 거래량의 대다수가 스테이블코인
- 변동성 자산보다 페그 유지가 쉬워 유동성 관리 단순
- 크로스체인 DeFi 활동의 기축 통화 역할

---

## 10. 예측 시장 — 베팅 통화

```
[Polymarket](https://polymarket.com): USDC로 예측 포지션 진입
→ "이더리움이 $5,000 돌파할까?" → YES 500 USDC
→ 맞으면 USDC로 수령
```

스테이블코인이 없으면 예측 시장이 동작하기 어려움:

- 변동성 자산으로 베팅하면 자산 가격 변동과 예측 결과가 뒤섞임
- USDC 기반으로 명확한 손익 계산 가능

---

## 11. 보험 — 보험료 + 보상 통화

```
[Nexus Mutual](https://nexusmutual.io): USDC/DAI로 보험료 납부
→ 스마트컨트랙트 해킹 발생 시 USDC로 보상 수령
```

---

## 12. 리스테이킹 — 일부 허용

일반적으로 ETH·LST 기반이지만, **[Symbiotic](https://symbiotic.fi)은 USDC도 리스테이킹 자산으로 허용**.

```
Symbiotic: USDC 예치 → AVS 보안 담보로 제공
→ AVS 보상 수취
→ 단, 스테이블코인 슬래싱 조건 = 고정 달러 가치 손실
```

---

## Stablecoin Flow Diagram

```
[Issuance]
CDP (Sky, Aave, Curve, Liquity)
RWA (Ondo, Usual, BlackRock)
Synthetic (Ethena)
    │
    ▼
[Transfer]
Bridge (CCTP, Stargate) ────────────────────────────────┐
    │                                                    │
    ▼                                                    ▼
[Deployment]                                      [Other Chains]
Lending (Aave, Morpho)                             Same cycle
  ├── Curator Vaults (Steakhouse, Gauntlet)
  └── Interest yield
DEX (Curve 3pool, Uniswap USDC/ETH)
  └── Trading fees
Perp DEX (Hyperliquid USDC margin)
  └── Funding rate → Ethena sUSDe yield
Yield Aggregators (Yearn, Convex)
  └── Compounded strategy returns
Pendle (PT/YT-USDe, PT/YT-USDC)
  └── Fixed / variable yield separation
    │
    ▼
[Burn / Redemption]
CDP repayment → stablecoin burned
RWA redemption → off-chain asset returned
```

---

## 스테이블코인 종류별 DeFi 침투도

| 스테이블코인 | 발행 방식                               | 주요 활용처                                                            |
| ------------ | --------------------------------------- | ---------------------------------------------------------------------- |
| **USDC**     | 법정화폐 담보 (Circle)                  | 렌딩, DEX, 퍼프 마진, 브릿지, 큐레이터 볼트                            |
| **USDT**     | 법정화폐 담보 (Tether)                  | DEX, 렌딩, 브릿지 (주로 CEX 연계)                                      |
| **DAI**      | CDP (Sky/MakerDAO)                      | Curve 3pool, 렌딩, 브릿지                                              |
| **USDS**     | CDP (Sky)                               | Sky Savings Rate, Spark 렌딩                                           |
| **USDe**     | 델타 중립 (Ethena)                      | Pendle, Curve, Aave 담보                                               |
| **sUSDe**    | USDe 스테이킹                           | Pendle YT, Morpho 담보                                                 |
| **GHO**      | CDP (Aave)                              | Aave 생태계, Curve                                                     |
| **crvUSD**   | CDP (Curve)                             | Curve 풀, Pendle                                                       |
| **BOLD**     | CDP (Liquity v2)                        | 새로운 DeFi 통합 확장 중                                               |
| **USDY**     | RWA (Ondo)                              | Morpho 담보, AMM                                                       |
| **USD0**     | RWA (Usual)                             | Curve, Pendle                                                          |
| **USD1**     | 법정화폐 담보 (World Liberty Financial) | BNB Chain + 이더리움; TVL $2B+; 트럼프 가족 프로젝트; Curve, 렌딩 통합 |
| **sUSD**     | 합성 (Synthetix)                        | Synthetix 퍼프 DEX(Kwenta 등) 담보, Curve                              |

---

_최종 업데이트: 2026년 3월 / 참고: defi_ecosystem_taxonomy_2026.md_
