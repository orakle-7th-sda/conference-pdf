# DeFi Ecosystem Taxonomy 2026

**Author:** KAIST Blockchain Research Society Orakle — 7th ODA Team

**분류 기준:** TVL(총 예치 자산) 비율 순 | **기준 시점:** 2026년 3월

**전체 DeFi TVL:** $94–140B |

**이더리움 점유율:** ~68% | **스테이블코인 시총:** $300B+

**데이터 출처:** DefiLlama, DL News, Cryptopolitan, Morpho Docs, Chorus One, 각 프로토콜 공식 문서

---

> **Disclaimer**
>
> 본 문서는 정보 제공 목적으로만 작성되었으며, 투자 권유 또는 금융 자문이 아닙니다. DeFi 프로토콜에 대한 참여는 스마트 컨트랙트 취약점, 유동성 리스크, 시장 변동성, 규제 불확실성 등 상당한 위험을 수반합니다. 어떠한 결정도 독립적인 조사와 전문가 상담을 거쳐 본인의 판단 하에 이루어져야 합니다.
>
> **데이터 정확성:** 본 문서의 TVL 수치, 시장 점유율, 거래량 등 모든 수치는 특정 시점의 추정값이며 실시간으로 변동됩니다. 최신 데이터는 [DefiLlama](https://defillama.com) 등 온체인 데이터 플랫폼에서 직접 확인하십시오.
>
> **외부 링크 주의:** 본 문서의 링크는 작성 시점 기준으로 검증되었으나, 이후 도메인 변경·만료·사이트 탈취(domain hijacking) 등이 발생할 수 있습니다. 링크 접속 전 URL을 반드시 확인하고, 지갑 연결이나 자산 입력 시 공식 소셜 채널 및 온체인 컨트랙트 주소를 교차 검증하십시오. 피싱 사이트에 각별히 주의하십시오.

---

## 범주 순위 요약 (TVL 기준)

| 순위 | 범주                       | TVL(대략)         | 대표 프로젝트                     |
| ---- | -------------------------- | ----------------- | --------------------------------- |
| 1    | 리퀴드 스테이킹            | $27–86B           | Lido, Rocket Pool, Jito           |
| 2    | 렌딩 / 차입                | $20–39B           | Aave, Morpho, Spark               |
| 3    | 리스테이킹                 | $18–26B           | EigenLayer, Symbiotic, Karak      |
| 4    | RWA (실물자산 토큰화)      | $17B+             | Ondo, BlackRock BUIDL, Centrifuge |
| 5    | 브릿지 / 크로스체인        | $8–15B            | Stargate, Wormhole, Across        |
| 6    | BTCfi                      | ~$8.6B            | WBTC, Babylon, Lombard            |
| 7    | DEX / AMM                  | $8–12B            | Uniswap v4, Curve, Aerodrome      |
| 8    | 스테이블코인 / CDP         | $8–10B            | Sky/MakerDAO, Ethena, Liquity v2  |
| 9    | 일드 어그리게이터          | $5–8B             | Yearn v3, Convex, Pendle          |
| 10   | 큐레이터 / 리스크 큐레이터 | ~$5.9B            | Steakhouse, Gauntlet, MEV Capital |
| 11   | 퍼페츄얼 / 파생상품 DEX    | $3–5B             | Hyperliquid, dYdX, GMX            |
| 12   | DEX 어그리게이터           | (거래량 기반)     | 1inch, Jupiter, CoW Protocol      |
| 13   | 고정수익 / 일드 토큰화     | 급성장 중         | Pendle, Spectra                   |
| 14   | 인텐트 기반 프로토콜       | 아키텍처 레이어   | CoW, UniswapX, Across             |
| 15   | 오라클                     | $100B+ 보호       | Chainlink, Pyth, Redstone         |
| 16   | 예측 시장                  | ~$40B 연간 거래량 | Polymarket                        |
| 17   | 보험 / 리스크 보호         | 초기 단계         | Nexus Mutual, Sherlock            |

---

## 1. 리퀴드 스테이킹 (Liquid Staking)

**TVL 비율: ~27–32% — DeFi 최대 단일 범주**

ETH 등을 스테이킹하고 전송 가능한 LST(Liquid Staking Token)를 수취하는 구조. LST를 타 DeFi 프로토콜에 재활용함으로써 스테이킹 기회비용을 해소한다.

| 프로토콜                                                   | 토큰             | 설명                                                                                |
| ---------------------------------------------------------- | ---------------- | ----------------------------------------------------------------------------------- |
| **[Lido](https://lido.fi)**                                | stETH / wstETH   | 압도적 1위. 전체 스테이킹 ETH의 ~28–29%. TVL $27B+. Aave·Curve·Uniswap에 깊이 통합. |
| **[Rocket Pool](https://rocketpool.net)**                  | rETH             | 탈중앙화 노드 운영자 네트워크. 최소 8 ETH로 노드 운영 가능. 시장 점유율 ~2.8%.      |
| **[Frax Finance](https://frax.finance)**                   | frxETH / sfrxETH | 이중 토큰 모델: frxETH(Curve 유동성 공급), sfrxETH(스테이킹 보상 수취).             |
| **[StakeWise](https://stakewise.io)**                      | osETH            | 비수탁 스테이킹. 볼트 아키텍처.                                                     |
| **[Marinade Finance](https://marinade.finance)**           | mSOL             | 솔라나 1위 LST.                                                                     |
| **[Jito](https://jito.network)**                           | jitoSOL          | MEV 부스트 솔라나 스테이킹. MEV 수익을 스테이커에게 분배.                           |
| **[Binance staked ETH](https://www.binance.com/en/wbeth)** | WBETH            | CEX 발행 LST. 광범위한 DeFi 활용.                                                   |

> **규제 동향:** 2025년 8월 SEC, 일부 LST 토큰은 증권이 아님을 명확화 → 기관 채택 가속.

---

## 2. 렌딩 / 차입 (Lending / Borrowing)

**TVL 비율: ~20–22% — 가장 빠르게 성장하는 섹터**

담보를 예치하고 다른 자산을 차입하는 구조. DeFi 자본 효율의 근간이다. 2025년 말 기준 온체인 DeFi 렌딩이 전체 암호화폐 담보 대출 시장($73.6B)의 약 2/3를 차지한다.

| 프로토콜                                       | 설명                                                                                                                                 |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **[Aave v3](https://aave.com)**                | 최대 렌딩 프로토콜. TVL \$27–38B. 멀티체인(이더리움·폴리곤·아비트럼·베이스 등). 2026년 초 누적 대출 $1T 돌파. GHO 스테이블코인 발행. |
| **[Morpho](https://morpho.org)**               | 모듈식 렌딩 프리미티브(Morpho Blue) + 큐레이터 관리 볼트(MetaMorpho). TVL ~$8–10B. V2는 시장 주도 이자율 도입.                       |
| **[Spark / Sky](https://spark.fi)**            | MakerDAO(Sky) 인프라 기반 렌딩. $1B RWA 할당. DAI/USDS와 토큰화 국채 통합.                                                           |
| **[Compound v3](https://compound.finance)**    | 알고리즘 이자율 모델 선구자. 단일 담보 아키텍처. 이더리움·L2에서 운영 중.                                                            |
| **[Euler v2](https://euler.finance)**          | $197M 익스플로잇 후 재런칭. Morpho와 유사한 격리된 볼트 아키텍처.                                                                    |
| **[Venus](https://venus.io)**                  | BNB 체인 최대 렌딩. BNB·스테이블코인·주요 자산 지원.                                                                                 |
| **[Radiant Capital](https://radiant.capital)** | LayerZero 기반 크로스체인 렌딩(아비트럼·BNB 체인).                                                                                   |
| **[Silo Finance](https://silo.finance)**       | 자산별 사일로 격리 설계. 풀 간 리스크 전파 차단.                                                                                     |
| **[Maple Finance](https://maple.finance)**     | 기관 무담보·과담보 대출 마켓플레이스.                                                                                                |

---

## 3. 리스테이킹 (Restaking)

**TVL 비율: ~10–15% — 2024–2026 DeFi의 핵심 신규 범주**

이미 스테이킹된 ETH(또는 LST)를 추가로 AVS(Actively Validated Services)에 담보로 제공해 추가 수익을 획득하는 구조.AVS 예시: 오라클 네트워크, 브릿지, 시퀀서, 미들웨어.

### 리스테이킹 프로토콜

| 프로토콜                                 | 설명                                                                                                                                 |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **[EigenLayer](https://eigenlayer.xyz)** | 리스테이킹 프리미티브 선구자. TVL ~$13–18B. 리스테이킹 시장의 ~68–85% 점유. 수십 개의 AVS 호스팅. "검증 가능한 클라우드"로 포지셔닝. |
| **[Symbiotic](https://symbiotic.fi)**    | 완전 퍼미션리스 리스테이킹. 자산 불문(ERC-20, USDC, wBTC 등). Lido 지원. TVL ~$1B.                                                   |
| **[Karak](https://karak.network)**       | 멀티체인 "범용 리스테이킹 레이어". 기관 타깃.                                                                                        |
| **[Babylon](https://babylonlabs.io)**    | 비트코인 네이티브 스테이킹. 래핑·브릿지 없이 BTC로 PoS 체인에 경제적 보안 제공.                                                      |

### 리퀴드 리스테이킹 토큰 (LRT)

리스테이킹 포지션을 토큰화해 DeFi에서 재활용 가능한 서브 카테고리.

| 프로토콜                                | 토큰         | 설명                                                          |
| --------------------------------------- | ------------ | ------------------------------------------------------------- |
| **[EtherFi](https://ether.fi)**         | eETH / weETH | 최대 LRT. EigenLayer 네이티브 통합. "캐시" 제품 및 DeFi 통합. |
| **[Renzo](https://renzoprotocol.com)**  | ezETH        | EigenLayer 자동 리스테이킹. 다수 AVS 분산.                    |
| **[Puffer Finance](https://puffer.fi)** | pufETH       | SGX 하드웨어 기반 안티슬래싱 리퀴드 리스테이킹.               |
| **[Kelp DAO](https://kelpdao.xyz)**     | rsETH        | 멀티-AVS 리퀴드 리스테이킹 어그리게이터.                      |

---

## 4. RWA (실물자산 토큰화, Real World Assets)

**TVL 비율: ~12–15% — 2025년 12월 DEX 추월, 5위 등극; 최고 성장 섹터**

국채·채권·부동산·사모신용·주식 등 오프체인 자산을 온체인 수익 토큰으로 발행. RWA 시장(스테이블코인 제외) 2025년 10월 기준 ~$35B 돌파.

| 프로토콜                                                          | 설명                                                                                                                                        |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **[Ondo Finance](https://ondo.finance)**                          | 단기 미국채(OUSG)·머니마켓펀드(USDY) 토큰화. 2025년 9월 미국 주식·ETF 100개 이상 온체인(Ondo Global Markets) 확장. 기관 DeFi 주요 플레이어. |
| **[Sky / MakerDAO](https://sky.money)**                           | DAI/USDS 발행자. 대규모 RWA 담보 보유. BlackRock BUIDL·Superstate·Centrifuge에 $1B 배분(Spark 경유).                                        |
| **[BlackRock BUIDL](https://securitize.io)**                      | 블랙록 토큰화 머니마켓펀드. Securitize 발행. 미 국채·레포 담보. 1년 내 AUM $2B 돌파. 기관 RWA 대표 상품.                                    |
| **[Franklin Templeton FOBXX](https://www.franklintempleton.com)** | 토큰화 머니마켓펀드. Stellar·Polygon 지원. 최초 기관 온체인 펀드 중 하나.                                                                   |
| **[Centrifuge](https://centrifuge.io)**                           | 무역채권·모기지·인보이스 등 실물 신용자산 NFT 토큰화. Sky $1B RWA 프로그램 선정.                                                            |
| **[Superstate](https://superstate.co)**                           | 토큰화 단기 국채 펀드. Sky $1B RWA 프로그램 선정.                                                                                           |
| **[Maple Finance (Syrup)](https://maple.finance)**                | 온체인 기관 신용/렌딩 마켓.                                                                                                                 |
| **[Goldfinch](https://goldfinch.finance)**                        | 신흥국 실물 사업 무담보 대출.                                                                                                               |
| **[Matrixdock / STBT](https://matrixdock.com)**                   | Matrixport의 단기 국채 토큰. DeFi 담보로 광범위하게 활용.                                                                                   |
| **[OpenEden](https://openeden.com)**                              | 토큰화 T-Bill 볼트. TBILL 토큰. 기관 집중.                                                                                                  |

---

## 5. DEX / AMM (탈중앙화 거래소)

**TVL 비율: ~8–12% / 거래량 기준 1위 ($11.4T+ 2025년 누적)**

AMM 및 오더북 DEX를 통한 퍼미션리스·비수탁 토큰 스왑.

| 프로토콜                                          | 설명                                                                                                                                                        |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[Uniswap v4](https://uniswap.org)**             | 최대 DEX. 2025년 초 런칭. "Hooks"(프로그래머블 콜백) 도입으로 지정가 주문·동적 수수료·커스텀 오라클 가능. 싱글턴 설계로 가스 절감. TVL ~$4.5–6.8B.          |
| **[Curve Finance](https://curve.fi)**             | 스테이블코인·LST 등 상관 자산 특화. StableSwap 불변량으로 슬리피지 최소화. TVL ~$2.1B. crvUSD 스테이블코인 런칭. 2025년 말 이더리움 DEX 수수료의 ~44% 차지. |
| **[Balancer v3](https://balancer.fi)**            | 임의 가중치 멀티토큰 풀 AMM. CLMM 제품(reCLAMMs, Gyro CLPs) 개발 중.                                                                                        |
| **[Aerodrome](https://aerodrome.finance)**        | Base(코인베이스 L2) 1위 DEX. ve(3,3) 토크노믹스.                                                                                                            |
| **[Velodrome](https://velodrome.finance)**        | Optimism 지배적 DEX. ve(3,3) 모델로 유동성 인센티브·거버넌스 정렬.                                                                                          |
| **[PancakeSwap v4](https://pancakeswap.finance)** | BNB 체인 최대 DEX. 이더리움·아비트럼에도 배포. v4 훅 지원.                                                                                                  |
| **[Raydium](https://raydium.io)**                 | 솔라나 핵심 AMM. CLOB-AMM 하이브리드. OpenBook 오더북에 유동성 공급.                                                                                        |
| **[Orca](https://orca.so)**                       | 솔라나 CLMM AMM. "Whirlpools" 아키텍처.                                                                                                                     |
| **[Trader Joe](https://traderjoexyz.com)**        | 아발란체·아비트럼·BNB 멀티체인. "Liquidity Book" CLMM.                                                                                                      |

---

## 6. 스테이블코인 발행 / CDP

**TVL 비율: ~8–10% / 스테이블코인 시총: $300B+**

담보를 잠그고 과담보 스테이블코인을 민팅하는 CDP(Collateralized Debt Position) 프로토콜.

| 프로토콜                                     | 스테이블코인 | 설명                                                                                                         |
| -------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------ |
| **[Sky (MakerDAO)](https://sky.money)**      | DAI / USDS   | 최초 CDP. TVL $5–8B. 2025년 Sky Protocol로 리브랜딩. USDS는 Sky Savings Rate(온체인 수익) 탑재.              |
| **[Aave](https://aave.com)**                 | GHO          | Aave 담보 기반 민팅. stkAAVE 보유자 우대 이자율.                                                             |
| **[Curve Finance](https://curve.fi)**        | crvUSD       | LLAMMA(연속 재밸런싱 AMM 청산) 메커니즘. 경성 청산 대신 점진적 재밸런싱. 2025년 10월 연쇄 청산 시 내성 입증. |
| **[Liquity v2](https://liquity.org)**        | BOLD         | 2024년 런칭. 멀티담보 CDP(ETH, stETH, rETH). 사용자 설정 이자율. 이뮤터블·거버넌스 최소화.                   |
| **[Frax Finance](https://frax.finance)**     | FRAX         | 하이브리드 분할-알고리즘 스테이블코인. 완전 담보 모델로 진화 중.                                             |
| **[Ethena](https://ethena.fi)**              | USDe         | ETH 퍼페츄얼 숏 델타 중립 포지션 기반 "합성 달러". sUSDe는 펀딩비 수익 수취.                                 |
| **[Usual Protocol](https://usual.money)**    | USD0         | RWA 담보 스테이블코인. 국채 수익을 거버넌스 토큰 홀더에 분배.                                                |
| **[f(x) Protocol](https://fx.aladdin.club)** | fxUSD        | 동일 담보에서 안정 토큰 + 레버리지 토큰을 동시에 발행하는 구조.                                              |

---

## 7. 일드 어그리게이터 / 볼트 (Yield Aggregators)

**TVL 비율: ~5–8%**

복잡한 DeFi 전략을 단일 예치로 접근 가능하게 하며 자동 복리 및 수익 최적화를 수행한다.

| 프로토콜                                           | 설명                                                                                                                                                         |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **[Yearn Finance v3](https://yearn.fi)**           | 일드 어그리게이터 카테고리 선구자. v3 볼트는 모듈식 전략·리스크 레이블·APY 기록 데이터 제공.                                                                 |
| **[Convex Finance](https://convexfinance.com)**    | veCRV 투표권 집약으로 Curve LP 보상 부스트. CRV 직접 락업 없이 최대 CRV 방출 확보.                                                                           |
| **[Pendle Finance](https://pendle.finance)**       | 일드 토큰화 프로토콜. PT(원금 토큰, 고정 수익) / YT(수익 토큰, 변동 수익 노출)로 분할. 2025년 TVL 240% 성장. stETH·USDe·USDC·RWA 수익의 고정/변동 시장 운영. |
| **[Beefy Finance](https://beefy.com)**             | 30개+ 체인 지원 멀티체인 자동 복리 볼트 어그리게이터.                                                                                                        |
| **[Harvest Finance](https://harvest.finance)**     | 투명한 볼트 구조. 일드 파밍 전략 집중.                                                                                                                       |
| **[Sommelier Finance](https://sommelier.finance)** | 코스모스 기반 사이드체인으로 통신하는 오프체인 "전략가" 운영 자동화 볼트.                                                                                    |

---

## 8. 큐레이터 / 리스크 큐레이터 (Curators / Risk Curators)

**운용 자산(AUM): ~$5.9B (2026년 2월 기준) — DeFi의 신규 전문 직능 범주**

큐레이터는 Morpho Blue, Euler v2, Silo 등 모듈식 렌딩 프리미티브 위에서 렌딩 볼트를 설계·배포·운용하는 전문 주체다. 2024–2025년 기관급 리스크 관리가 DeFi에 정착하면서 독자적 범주로 부상했다.

### 큐레이터의 역할

- 특정 리스크/수익 프로파일을 가진 볼트 설계 (예: "스테이블코인 전용", "LST 담보", "블루칩 자산")
- 볼트가 할당할 격리 마켓 선택 및 마켓별 공급 한도 설정
- 담보 파라미터 및 익스포저 한도 설정
- 알로케이터 임명(Morpho v2): 큐레이터가 정의한 리스크 프레임워크 내에서 자본 배분 실행
- 모든 주요 액션에 타임락 적용 → 예치자에게 이탈 시간 보장

### Morpho 아키텍처의 두 역할

```
[큐레이터 (Curator)]              [알로케이터 (Allocator)]
  - 리스크 경계 설정                - 리스크 한도 내 자본 배분 실행
  - 허용 담보 종류 결정              - 실시간 마켓 간 자금 이동
  - 마켓별 최대 익스포저 설정         - 수익 최적화 실행
  = 정책 레이어                     = 실행 레이어
```

### 주요 리스크 큐레이터

| 큐레이터                                                 | AUM       | 프로파일                                                                                                                                                                         |
| -------------------------------------------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[Steakhouse Financial](https://steakhouse.financial)** | ~$1.53B   | 최대 큐레이터. 스테이블코인 담보 80–90%. 가장 보수적이고 일관된 리스크 프로파일.                                                                                                 |
| **[Gauntlet](https://gauntlet.network)**                 | ~$1.29B   | 시뮬레이션 기반 리스크 모델링 펌. 총 $1.41B 운용(Morpho·Drift·Symbiotic·Aera 포함). 과거 변동성 자산 55–80%. Aave 파트너십 후 Morpho 공식 큐레이터 합류.                         |
| **[MEV Capital](https://mevcapital.com)**                | 상당 규모 | 수익 집중 큐레이터. 고위험/고수익 전략 성향.                                                                                                                                     |
| **[Block Analitica](https://blockanalitica.com)**        | 상당 규모 | 점진적 리스크 완화: 변동성 자산 60–70% → 40–50%(2025년 중반).                                                                                                                    |
| **[Re7 Capital (R7)](https://re7.capital)**              | 상당 규모 | 변동성 자산 55–80%. 고베타 신용 프로파일.                                                                                                                                        |
| **[B Protocol](https://bprotocol.org)**                  | 중간 규모 | 청산 백스탑 및 리스크 인식 볼트 설계 집중.                                                                                                                                       |
| **[K3 Capital](https://k3.capital)**                     | 중간 규모 | 부티크 큐레이터. 정량적 리스크 접근.                                                                                                                                             |
| **[Hyperithm](https://hyperithm.com)**                   | ~$42.5M   | 한국·일본 기반 기관 자산운용사. Morpho에서 13개+ 볼트 큐레이션(이더리움·아비트럼·Monad·HyperEVM). mHYPER 토큰화 전략 상품 발행. Samsung Next·Coinbase Ventures·Hashed 투자 유치. |

> **2025 리스크 큐레이터 위기:** 일부 큐레이터가 볼트에 유동성이 낮은 담보를 승인, 해당 담보 유동성 소진 시 렌딩 풀 손실 발생. 큐레이터 실사의 중요성이 부각되며 업계 전반의 큐레이터 책임 기준 논의가 촉발되었다.

---

## 9. BTCfi (비트코인 DeFi)

**TVL: ~$8.6B (2025년 중반) — 2024년 1월 \$304M 대비 ~28배 성장**

비트코인을 EVM 체인에 래핑하거나, 비트코인 네이티브 금융 애플리케이션을 구축하는 프로토콜.

| 프로토콜 / 자산                                | 설명                                                                                                 |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **[WBTC](https://wbtc.network)**               | 가장 오래되고 광범위한 래핑 BTC. 1:1 수탁형. BitGo 발행. Aave·Compound·Curve·Uniswap에 통합.         |
| **[cbBTC](https://coinbase.com/cbbtc)**        | 코인베이스 수탁 래핑 BTC. 런칭 후 빠른 시장 점유율 확보.                                             |
| **[tBTC](https://threshold.network)**          | Threshold Network의 비수탁 BTC 래퍼. 51/100 탈중앙화 임계 서명자 모델.                               |
| **[Lombard Finance](https://lombard.finance)** | LBTC: 수익형 래핑 BTC + Babylon을 통한 리스테이킹 참여.                                              |
| **[Babylon](https://babylonlabs.io)**          | 비트코인 스테이킹 프로토콜. BTC가 브릿지 없이 PoS 체인 보안 제공. 비트코인 리스테이킹 생태계의 기반. |
| **[Stacks](https://stacks.co)**                | BTC 최종성을 가진 스마트 컨트랙트 활성화 비트코인 L2. sBTC(1:1 BTC 연동 자산).                       |
| **[Rootstock (RSK)](https://rootstock.io)**    | 비트코인 머지-마이닝 EVM 사이드체인. rBTC로 DeFi.                                                    |

---

## 10. 퍼페츄얼 / 파생상품 DEX (Perps / Derivatives)

**TVL 비율: ~3–5% / 주간 거래량: \$179B+ / 2025년 누적: $12T+**

온체인 퍼페츄얼 선물 및 옵션. 2025년 암호화폐 파생상품 시장의 26% 점유.

| 프로토콜                                    | 설명                                                                                                                                                     |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[Hyperliquid](https://hyperliquid.xyz)**  | 퍼프 DEX 지배자. 2025년 시장 점유율 44–80%(피크 80%, 연말 ~44% 안정). 전용 L1(HyperEVM). CLOB 설계. 미결 약정 $5.6B. 누적 거래량 $3.98T. 가스 무료 거래. |
| **[dYdX v4](https://dydx.exchange)**        | 2024년 코스모스 기반 자체 체인 이전. TVL ~$1B. 일 거래량 $2.8B. CLOB 아키텍처.                                                                           |
| **[GMX v2](https://gmx.io)**                | 아비트럼·아발란체 풀 기반 퍼프 DEX. GLP LP가 트레이더 반대 포지션. v2에서 격리된 합성 마켓 도입.                                                         |
| **[Synthetix v3](https://synthetix.io)**    | 퍼페츄얼·옵션을 위한 유동성 레이어. Kwenta·Polynomial 등 프론트엔드 지원. 모듈식 아키텍처.                                                               |
| **[Drift Protocol](https://drift.trade)**   | 솔라나 퍼프 DEX. DLOB(탈중앙화 지정가 주문장) + AMM 하이브리드.                                                                                          |
| **[Lighter](https://lighter.xyz)**          | 신흥 CLOB 퍼프 DEX. 2025년 말 ~15–20% 거래량 점유.                                                                                                       |
| **[Lyra Finance v2](https://lyra.finance)** | 옵션·구조화 상품 프로토콜. 크로스체인.                                                                                                                   |
| **[Dopex (STRYKE)](https://stryke.xyz)**    | 아비트럼 옵션 볼트 및 옵션 유동성 프로토콜.                                                                                                              |

---

## 11. 브릿지 / 크로스체인 인프라 (Bridges)

**TVL 비율: ~5–8% (브릿지된 TVL)**

블록체인 간 자산·메시지 전송. 인텐트 기반 크로스체인 라우팅과 점점 융합되는 추세.

| 프로토콜                                                                | 설명                                                                                                                                   |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **[Stargate](https://stargate.finance)**                                | 가장 유동성 높은 크로스체인 브릿지. TVL $345M. 월 거래량 ~$4B. 40개+ 체인 지원. 통합 유동성 풀(합성 자산 없음). LayerZero 메시징 기반. |
| **[Wormhole](https://wormhole.com)**                                    | 30개+ 체인 지원 범용 메시지 패싱. Mint-and-burn 브릿지. 광범위한 생태계 통합.                                                          |
| **[LayerZero](https://layerzero.network)**                              | 옴니체인 메시징 프로토콜. Stargate 지원. 수백 개 프로토콜에서 활용.                                                                    |
| **[Across Protocol](https://across.to)**                                | 인텐트 기반 브릿지. 옵티미스틱 검증. 릴레이어가 빠른 체결 후 canonical 브릿지에서 환급받는 구조.                                       |
| **[Hop Protocol](https://hop.exchange)**                                | EVM L2 간 AMM 기반 브릿지. "hTokens" 중간 자산 사용.                                                                                   |
| **[Circle CCTP](https://www.circle.com/cross-chain-transfer-protocol)** | 네이티브 burn-and-mint USDC 크로스체인 전송. 2025년 Q3 $31B 처리(전년 대비 740% 증가). USDC 현재 30개 체인 네이티브 지원.              |

---

## 12. DEX 어그리게이터

**거래량 기반 레이어 (TVL 없음) — 1inch 이더리움 누적 거래량 $500B+**

여러 DEX에 걸쳐 최적 실행 가격으로 주문을 라우팅한다.

| 프로토콜                                      | 설명                                                                                                                             |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **[1inch](https://1inch.io)**                 | 지배적 EVM 어그리게이터. 2025년 Q2 EVM DEX 거래량의 ~59%. 분기 거래량 $28.6B. Pathfinder 알고리즘.                               |
| **[Jupiter](https://jup.ag)**                 | 솔라나 지배적 어그리게이터. TVL $2.4B. 일 평균 거래량 $3.75B. 퍼프 DEX도 운영.                                                   |
| **[ParaSwap](https://paraswap.io)**           | 기관급 어그리게이터. 분기 $12B+ 거래량. MEV 보호. 기관 선호.                                                                     |
| **[CoW Protocol / CoW Swap](https://cow.fi)** | 배치 경매 + CoW(Coincidence of Wants) — 반대 주문 P2P 매칭 후 DEX 라우팅. 2025년 월 거래량 ATH $9B. DEX 어그리게이션 34.3% 점유. |
| **[Odos](https://odos.xyz)**                  | 멀티체인 그래프 기반 고도화 라우팅 어그리게이터.                                                                                 |

---

## 13. 인텐트 기반 프로토콜 (Intent-Based Protocols)

**DEX·브릿지·주문 실행에 걸친 신흥 아키텍처 범주**

사용자가 원하는 결과(인텐트)만 선언하면 경쟁적인 "솔버" 네트워크가 최적으로 체결한다. MEV 보호, 가스 추상화, 크로스체인 실행을 제공한다.

| 프로토콜                                    | 설명                                                                                                             |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **[CoW Protocol](https://cow.fi)**          | 원조 인텐트 기반 DEX. 배치 경매로 여러 주문 동시 체결. 구조적 MEV 보호.                                          |
| **[UniswapX](https://uniswap.org)**         | Uniswap의 인텐트 기반 라우팅 레이어. 더치 경매 오프체인 서명, 온체인 실행. 2025년 7월 가스 무료 스왑 런칭.       |
| **[1inch Fusion](https://1inch.io)**        | 1inch의 인텐트 기반 모드. 더치 경매 + MEV 보호. 솔버가 가스 무료 실행 제공.                                      |
| **[Across Protocol](https://across.to)**    | 인텐트 기반 크로스체인 브릿지. 릴레이어가 즉시 체결 후 canonical 브릿지에서 환급.                                |
| **[Anoma](https://anoma.net)**              | 인텐트를 1급 기본 요소로 설계한 기반 레이어 블록체인. 복잡한 다자간 인텐트 매칭. 크로스체인 인텐트 컴포저빌리티. |
| **[Essential](https://essential.builders)** | EVM 체인에 인텐트 호환성을 부여하는 미들웨어 레이어.                                                             |

---

## 14. 모듈식 DeFi / 공유 보안 인프라

**2024–2026 DeFi를 지탱하는 구조적·아키텍처 범주**

실행·리스크·유동성·거버넌스 레이어를 조합 가능한 프리미티브로 분리해 재조합하는 설계 철학.

| 프로토콜                                    | 설명                                                                                          |
| ------------------------------------------- | --------------------------------------------------------------------------------------------- |
| **[EigenLayer](https://eigenlayer.xyz)**    | 핵심 모듈식 보안 레이어. AVS가 자체 검증자 세트 없이 리스테이킹된 ETH에서 경제적 보안 임대.   |
| **[Morpho Blue](https://morpho.org)**       | 모듈식 렌딩의 표본. 최소·이뮤터블 기반 레이어(프리미티브). 큐레이터가 그 위에 제품 경험 구축. |
| **[Euler v2](https://euler.finance)**       | EVC(이더리움 볼트 커넥터) 기반 모듈식 볼트 렌딩. 볼트 간 퍼미션리스 상호작용.                 |
| **[Balancer v3](https://balancer.fi)**      | 플러그인 훅·커스텀 풀 로직을 가진 모듈식 AMM. "서비스형 AMM" 모델.                            |
| **[Uniswap v4 Hooks](https://uniswap.org)** | 풀 생명주기 핵심 지점(스왑 전후, 유동성 변경 전후)에 커스텀 로직 추가 가능.                   |

---

## 15. 오라클 (Oracles)

**DeFi $100B+ 보호하는 핵심 인프라**

온체인 스마트 컨트랙트에 실세계 가격 데이터 및 외부 정보를 제공한다.

| 프로토콜                                            | 설명                                                                                                                               |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **[Chainlink](https://chain.link)**                 | 업계 표준 오라클. 67%+ 시장 점유. 푸시 모델 가격 피드. CCIP 크로스체인 메시징. Data Streams(저지연). ZK 증명 오라클 통합 계획.     |
| **[Pyth Network](https://pyth.network)**            | 솔라나 기반 풀 모델 오라클 선구자. 밀리초~초 단위 업데이트. 450개+ 가격 피드. Hyperliquid 및 솔라나 DeFi 대부분 활용.              |
| **[Redstone](https://redstone.finance)**            | 2025년 가장 빠르게 성장하는 오라클. 110개+ 체인 지원 모듈식 설계. LST·LRT·BTCfi·RWA 가격 피드 특화. $10B+ TVL 보호, 가격 오류 0건. |
| **[API3](https://api3.org)**                        | 퍼스트파티 오라클 모델. 데이터 제공자가 직접 Airnode 비콘 운영. DAO 거버넌스.                                                      |
| **[Chronicle Protocol](https://chroniclelabs.org)** | MakerDAO 팀 개발. Sky 생태계 지원. Schnorr 서명 기반 효율적 검증.                                                                  |
| **[UMA](https://uma.xyz)**                          | 임의 온체인 데이터 검증용 옵티미스틱 오라클. 예측 시장·크로스체인 브릿지에서 활용.                                                 |

---

## 16. 고정수익 / 일드 토큰화 (Fixed Income / Yield Tokenization)

**일드 어그리게이터 + RWA의 교차점에 있는 서브 범주**

| 프로토콜                                           | 설명                                                                                                                                                                  |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[Pendle Finance](https://pendle.finance)**       | 지배적 일드 토큰화 프로토콜. 수익 자산을 PT(원금, 고정 수익) / YT(수익, 변동 수익 투기)로 분할. 2025년 TVL 240% 성장. stETH·USDe·USDC·RWA 수익의 고정/변동 시장 운영. |
| **[Spectra](https://spectra.finance)** (구 APWine) | 유사한 PT/YT 분할 모델. 기관 고정수익 타깃.                                                                                                                           |
| **[Sense Protocol](https://sense.finance)**        | 일드 분리 기반 고정 이자율 렌딩.                                                                                                                                      |

---

## 17. 예측 시장 (Prediction Markets)

**2025년 거래량 $40B 전망**

| 프로토콜                                    | 설명                                                                                                 |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **[Polymarket](https://polymarket.com)**    | 지배적 예측 시장. 수십억 달러 거래량. Polygon 기반. 선거·암호화폐 가격·매크로 이벤트 등 다양한 마켓. |
| **[Azuro](https://azuro.org)**              | 스포츠 예측 중심 플랫폼.                                                                             |
| **[Limitless](https://limitless.exchange)** | Uniswap v4 훅 활용 DeFi 네이티브 예측 마켓.                                                          |

---

## 18. 보험 / 리스크 보호 (Insurance)

**전체 TVL 대비 초기 단계이나 성장 중**

| 프로토콜                                   | 설명                                                                                                                    |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| **[Nexus Mutual](https://nexusmutual.io)** | 지배적 DeFi 보험. 스마트 컨트랙트 버그·오라클 장애·거래소 해킹 보상. YoY 340% 성장. 뮤추얼 모델(회원 투표로 청구 결정). |
| **[Sherlock](https://sherlock.xyz)**       | 스마트 컨트랙트 감사 + 보험. 감사자가 자본을 리스크에 노출 → 인센티브 정렬.                                             |
| **[InsurAce](https://insurace.io)**        | 멀티체인 보험. 스마트 컨트랙트 리스크·스테이블코인 디페그·CEX 리스크 보장.                                              |
| **[Cork Protocol](https://cork.tech)**     | 디페그 보호 전문 DeFi 보험 프리미티브.                                                                                  |

---

## 19. DAO 툴링 / 거버넌스 인프라

| 프로토콜                               | 설명                                                               |
| -------------------------------------- | ------------------------------------------------------------------ |
| **[Snapshot](https://snapshot.org)**   | 오프체인 가스 무료 거버넌스 투표. 사실상 모든 주요 DeFi DAO 활용.  |
| **[Tally](https://tally.xyz)**         | 온체인 거버넌스 어그리게이터 및 대리인 관리 플랫폼.                |
| **[Aragon](https://aragon.org)**       | DAO 생성·관리 프레임워크.                                          |
| **[Gnosis Safe](https://safe.global)** | 멀티시그 스마트 컨트랙트 지갑. DAO·프로토콜의 표준 자산 관리 도구. |

---

## Ecosystem Layer Map

```
Base Infrastructure
├── Oracles          (Chainlink, Pyth, Redstone)
├── Bridges          (Stargate, Wormhole, Across)
└── Shared Security  (EigenLayer, Symbiotic)
         │
         ▼
Staking Layer
├── Liquid Staking   (Lido, Rocket Pool)
└── Restaking        (EigenLayer, LRT)
         │
         ▼
Asset Layer
├── RWA              (Ondo, BlackRock BUIDL)
├── Stablecoin / CDP (Sky, Ethena)
└── BTCfi            (WBTC, Babylon)
         │
         ▼
Market Layer
├── DEX / AMM        (Uniswap v4, Curve)
├── Lending          (Aave, Morpho)
│       └── Curators (Steakhouse, Gauntlet)
├── Perpetuals       (Hyperliquid, GMX)
└── Fixed Income     (Pendle)
         │
         ▼
Optimization Layer
├── Yield Aggregators  (Yearn, Convex)
├── DEX Aggregators    (1inch, Jupiter)
└── Intent Protocols   (CoW, UniswapX)
         │
         ▼
Risk Management
├── Insurance        (Nexus Mutual)
└── DAO Governance   (Snapshot, Gnosis Safe)
```

---

_최종 업데이트: 2026년 3월 / 데이터 출처: DefiLlama, DL News, Cryptopolitan, Morpho Docs, Chorus One, 각 프로토콜 공식 문서_
