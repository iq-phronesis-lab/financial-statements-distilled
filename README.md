<div align="center">

# 🧾 Financial Statements Distilled

**"계정과목을 아는 것과, 세 표를 교차 심문해 기업의 진짜 상태를 재구성하는 것은 다르다"**

<br/>

> *"재무제표를 읽을 줄 아는 것과, 세 표의 연결 구조로 기업의 진짜 상태를 재구성하고 거짓말을 잡아내는 것은 다르다"*

왜 세 장인지, 발생주의가 어떻게 이익과 현금을 분리하는지(흑자도산의 원리),
하나의 거래가 세 표를 어떻게 관통하는지, 분식이 어디에 흔적을 남기는지,
ROE를 듀폰으로 분해하면 사업의 체질이 어떻게 드러나는지 —
**메커니즘과 깨지는 경계까지** 해부해 기업을 심문하는 렌즈를 손에 쥐여줍니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-phronesis--lab-181717?style=flat-square&logo=github)](https://github.com/phronesis-lab)
[![Series](https://img.shields.io/badge/Phronesis-재무제표-D4AF37?style=flat-square&logo=compass&logoColor=white)](https://github.com/phronesis-lab)
[![Docs](https://img.shields.io/badge/Docs-35개-C9A227?style=flat-square)](./README.md)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![Data](https://img.shields.io/badge/Source-DART_전자공시-B8860B?style=flat-square&logo=readthedocs&logoColor=white)](https://dart.fss.or.kr)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

재무제표 입문서는 넘쳐납니다. 하지만 대부분은 **"계정과목을 설명"** 하는 데서 멈춥니다.
용어는 외워지는데 정작 "이 기업이 멀쩡한가"는 판단하지 못합니다.

이 레포는 암기가 아니라 **세 표의 연결**과 **거짓말이 남기는 흔적**을 숫자와 한 몸으로 다룹니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "이익은 손익계산서를 보면 된다" | 이익은 *의견*이고 현금은 *사실*이다 — 발생주의가 둘을 분리하는 메커니즘과, 그 틈에서 흑자도산이 자라는 조건을 추적한다 |
| "현금흐름표도 중요하다" | 매출 100·이익 +20인 회사가 *현금 −80으로 무너지는* 경로를 분기별 시뮬레이션으로 재현, "이익이 언제 현금이 되나"로 질문을 바꾼다 |
| "재무제표는 서로 연결된다" | 감가상각·재고·차입 *하나하나가 3표를 여행하는 경로*를 분개 수준으로 추적, 가정에서 세 표를 동시에 짓는 3-statement 모델을 직접 구축 |
| "분식회계를 조심하라" | 매출 부풀리기·비용 자본화·현금흐름 분류 조작을 *실제 사건의 분개 수준*으로 해부(WorldCom 비용 자본화 — 약 38억 달러로 시작해 조사에서 확대, 대우조선해양) |
| "ROE가 높으면 좋다" | ROE = 마진×회전×레버리지 — *같은 15%가 명품·마트·은행에서 전혀 다른 체질*임을 듀폰으로 분해, "어느 항을 만지는가"부터 묻는다 |
| "EBITDA를 보라" | EBITDA의 효용(자본구조 중립)과 위험(자본지출 무시 — *"이빨 요정 이익"*)을 함께, 지표가 거짓말하는 경계를 명시 |
| 계정과목 카탈로그 | 깊게 다룬 35개 + 미니 원장 시뮬레이션 + **반례 데이터베이스**(적신호가 정상인 조건) + **풀 해부 워크스루**(실제 공시 1개를 3표 연결→분식 점검→듀폰까지) |

> **이 레포의 존재 이유**: 손익계산서 한 장은 *주장*이다. 이 레포는 *세 표의 교차 검증*과, 이익과 현금이 갈라질 때의 *증거 우선순위 규칙*을 다룬다.

> **함께 보면 좋은 레포**: [unit-economics-distilled](https://github.com/phronesis-lab) — 회계는 과거를, 단위경제는 구조를 본다. 병행하면 Chapter 4·7이 깊어집니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Language](https://img.shields.io/badge/🧾_Ch1-재무제표라는_언어-D4AF37?style=for-the-badge)](./financial-statements-language/01-why-three-statements.md)
[![Income](https://img.shields.io/badge/🧾_Ch2-손익계산서-C9A227?style=for-the-badge)](./income-statement/01-revenue-recognition.md)
[![Balance](https://img.shields.io/badge/🧾_Ch3-재무상태표-B8860B?style=for-the-badge)](./balance-sheet/01-accounting-identity.md)
[![CashFlow](https://img.shields.io/badge/🧾_Ch4-현금흐름표-CD853F?style=for-the-badge)](./cash-flow-statement/01-profitable-insolvency.md)
[![Linking](https://img.shields.io/badge/🧾_Ch5-세_표의_연결-DAA520?style=for-the-badge)](./connecting-statements/01-one-transaction-three-statements.md)
[![Fraud](https://img.shields.io/badge/🧾_Ch6-분식의_흔적-8B7500?style=for-the-badge)](./accounting-fraud/01-fraud-motives.md)
[![Ratios](https://img.shields.io/badge/🧾_Ch7-비율과_실전-BDB76B?style=for-the-badge)](./ratio-analysis-in-practice/01-dupont.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🧾 Chapter 1: 재무제표라는 언어

> **핵심 질문:** 왜 세 장이어야 하며, 발생주의는 어디서부터 모든 것을 갈라놓는가?

<details>
<summary><b>세 장의 이유, 복식부기, 발생주의 vs 현금주의, 회계는 의견까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 왜 세 장인가](./financial-statements-language/01-why-three-statements.md) | 상태(BS)·성과(IS)·현금(CF), 한 장으로 안 되는 이유 — 각 표가 *대답하는 질문이 다르다* |
| [02. 복식부기](./financial-statements-language/02-double-entry.md) | 모든 거래는 두 번 기록된다, 차변/대변을 5분 만에 — *항등식이 절대 깨지지 않는* 구조 |
| [03. 발생주의 vs 현금주의](./financial-statements-language/03-accrual-vs-cash.md) | 수익·비용의 인식 시점 분리, **이 분리가 모든 것의 시작** — 이익과 현금 사이에 생기는 "추정의 다리" |
| [04. 회계는 의견이다](./financial-statements-language/04-accounting-is-opinion.md) | 추정(내용연수·대손·충당금)과 선택(재고법)의 영역 지도 — *어디까지가 사실이고 어디부터 판단인가* |

</details>

<br/>

### 🧾 Chapter 2: 손익계산서

> **핵심 질문:** "이익이 났다"는 문장은 어느 층위의 이익이며, 어디서 조작되는가?

<details>
<summary><b>매출 인식, 비용 분류, 이익의 층위, 감가상각, EBITDA까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 매출 인식](./income-statement/01-revenue-recognition.md) | 언제 매출인가(이행 의무 기준), *가장 조작이 많은 한 줄* — 밀어내기가 시작되는 자리 |
| [02. 비용의 분류](./income-statement/02-cost-classification.md) | 매출원가 vs 판관비, 고정 vs 변동 — 단위경제 공헌이익의 *회계 측 대응* |
| [03. 이익의 층위](./income-statement/03-profit-layers.md) | 매출총이익→영업이익→순이익, *층마다 묻는 질문이 다르다* |
| [04. 감가상각](./income-statement/04-depreciation.md) | 현금 안 나가는 비용의 의미, 투자의 *시간 배분 장치* — 추정이 이익을 만지는 곳 |
| [05. EBITDA](./income-statement/05-ebitda.md) | 효용(자본구조 중립 비교)과 위험(자본지출 무시 — *"이빨 요정 이익"*) |

</details>

<br/>

### 🧾 Chapter 3: 재무상태표

> **핵심 질문:** 자산이라고 적힌 것은 정말 자산인가, 그리고 이 회사는 살아남는가?

<details>
<summary><b>항등식, 자산의 질, 부채의 구조, 자본의 구성, 운전자본까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 항등식](./balance-sheet/01-accounting-identity.md) | 자산 = 부채 + 자본, *등호가 절대 깨지지 않는 이유*와 그 함의 |
| [02. 자산의 질](./balance-sheet/02-asset-quality.md) | 유동성·실재성 스펙트럼 — *무형자산·영업권은 자산인가* |
| [03. 부채의 구조](./balance-sheet/03-liability-structure.md) | 이자부 vs 영업부채, *만기 구조가 말하는 생존 가능성* |
| [04. 자본의 구성](./balance-sheet/04-equity-composition.md) | 납입자본과 이익잉여금 — *잉여금이 말하는 기업의 역사* |
| [05. 운전자본](./balance-sheet/05-working-capital.md) | 매출채권+재고−매입채무, *성장이 현금을 빨아들이는 메커니즘* |

</details>

<br/>

### 🧾 Chapter 4: 현금흐름표

> **핵심 질문:** 흑자인데 왜 돈이 없는가 — 이익과 현금은 어디서 갈라지는가?

<details>
<summary><b>흑자도산, 세 활동, 간접법, FCF, 현금전환주기까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 흑자도산의 원리](./cash-flow-statement/01-profitable-insolvency.md) | 이익≠현금의 분해, *어디서 갈라지나* — **이 레포의 척추** |
| [02. 세 활동](./cash-flow-statement/02-three-activities.md) | 영업·투자·재무 흐름의 *8가지 부호 조합*이 말하는 기업 유형 분류 |
| [03. 간접법 해부](./cash-flow-statement/03-indirect-method.md) | 순이익에서 영업현금흐름으로 가는 *조정 항목 하나씩* |
| [04. FCF (잉여현금흐름)](./cash-flow-statement/04-free-cash-flow.md) | 정의 경합(무엇을 빼나), *valuation의 입력값 제조* |
| [05. 현금전환주기](./cash-flow-statement/05-cash-conversion-cycle.md) | CCC = 재고일수+채권일수−채무일수, *음수 CCC 기업의 마법* |

</details>

<br/>

### 🧾 Chapter 5: 세 표의 연결

> **핵심 질문:** 하나의 거래는 세 표를 어떻게 관통하며, 나는 그것을 직접 지을 수 있는가?

<details>
<summary><b>한 거래의 관통, 감가상각·재고·차입의 여행, 3-statement 모델까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 한 거래의 3표 관통](./connecting-statements/01-one-transaction-three-statements.md) | 외상 매출 한 건이 *IS·BS·CF를 지나는 경로* 추적 |
| [02. 감가상각의 여행](./connecting-statements/02-depreciation-journey.md) | IS 비용→CF 가산→BS 자산 감소, *세 표 동시 추적* |
| [03. 재고의 여행](./connecting-statements/03-inventory-journey.md) | 매입→재고(BS)→원가(IS)→현금(CF), *재고 증가의 양면* |
| [04. 차입의 여행](./connecting-statements/04-debt-journey.md) | 원금(CF재무·BS)과 이자(IS·CF영업)의 *분리* |
| [05. 3-Statement 모델 구축](./connecting-statements/05-three-statement-model.md) | 가정에서 세 표를 동시에 짓는 통합 실습 — *BS가 안 맞으면 어딘가 틀렸다는 자기검증* (valuation 예습) |

</details>

<br/>

### 🧾 Chapter 6: 분식의 흔적

> **핵심 질문:** 거짓말은 어디에 흔적을 남기며, 나는 그것을 몇 년 전부터 잡을 수 있는가?

<details>
<summary><b>동기 지도, 매출 부풀리기, 비용 숨기기, 현금흐름 조작, 적신호, 한국 사례까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 분식의 동기 지도](./accounting-fraud/01-fraud-motives.md) | 상장 유지·성과급·대출 약정·세금 — *동기가 수법을 정한다* (incentive 예고편) |
| [02. 매출 부풀리기](./accounting-fraud/02-inflating-revenue.md) | 밀어내기·채널 스터핑·총액/순액 — *수법별 분개와 흔적* |
| [03. 비용 숨기기](./accounting-fraud/03-hiding-costs.md) | 자본화 남용(*WorldCom — 약 38억 달러로 시작*), 빅배스·충당금 쿠션 |
| [04. 현금흐름도 꾸민다](./accounting-fraud/04-cooking-cash-flow.md) | 영업/투자 분류 조작·팩토링·매입채무 늘리기 — *현금도 안전하지 않다* |
| [05. 적신호 체크리스트](./accounting-fraud/05-red-flag-checklist.md) | 이익-영업현금 괴리, *매출채권/재고 증가율 > 매출 증가율* |
| [06. 한국 사례 해부](./accounting-fraud/06-korea-cases.md) | 대우조선해양 등 *실제 사건을 공시 데이터로 역추적* |

</details>

<br/>

### 🧾 Chapter 7: 비율 분석과 실전

> **핵심 질문:** 같은 ROE 두 기업의 체질은 어떻게 다르며, 비율은 언제 거짓말하는가?

<details>
<summary><b>듀폰 분해, 안정성·유동성, 효율 비율, 비율의 함정, 종합 해부까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 듀폰 분해](./ratio-analysis-in-practice/01-dupont.md) | ROE = 순이익률 × 자산회전율 × 레버리지, *같은 ROE 다른 체질* |
| [02. 안정성·유동성 비율](./ratio-analysis-in-practice/02-stability-liquidity.md) | 부채비율·이자보상배율·유동비율 — *생존의 숫자들* |
| [03. 효율 비율](./ratio-analysis-in-practice/03-efficiency-ratios.md) | 회전율 패밀리, *자산이 일하는 속도* |
| [04. 비율의 함정](./ratio-analysis-in-practice/04-ratio-traps.md) | 업종 차이·시점(기말 vs 평균)·*분모 조작* (statistics 직결) |
| [05. 종합](./ratio-analysis-in-practice/05-synthesis.md) | DART 실제 공시 1개 기업을 *3표 연결→분식 점검→듀폰까지 풀 해부* |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "흑자인데 왜 돈이 없지"를 끝내고 싶은 창업가 (2주)</b></summary>

<br/>

**Week 1 — 이익과 현금이 갈라지는 곳**
```
Ch1-03  발생주의 vs 현금주의   (모든 분리의 시작)
Ch4-01  흑자도산의 원리
Ch3-05  운전자본
Ch4-05  현금전환주기
```

**Week 2 — 세 표를 잇고 현금을 본다**
```
Ch4-04  FCF (잉여현금흐름)
Ch5-01  한 거래의 3표 관통
Ch5-05  3-Statement 모델 구축
Ch7-05  종합 — 실제 공시 풀 해부
```

</details>

<details>
<summary><b>🔵 재무제표를 체계적으로 익히고 싶은 사람 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 재무제표라는 언어
Week 2  Chapter 2 전체 — 손익계산서
Week 3  Chapter 3 전체 — 재무상태표
Week 4  Chapter 4 전체 — 현금흐름표
Week 5  Chapter 5 전체 — 세 표의 연결
Week 6  Chapter 6 전체 — 분식의 흔적
Week 7  Chapter 7 전체 — 비율 분석과 실전
```

</details>

<details>
<summary><b>🔴 "이 공시에 거짓말이 있나"를 판별하고 싶은 투자자 (집중 코스)</b></summary>

<br/>

```
심문 경로 (DART 실공시를 손으로 펴놓고 진행)

Step 1  Ch1-03  발생주의 vs 현금주의 — 추정의 다리부터
Step 2  Ch4-01  흑자도산의 원리 — 이익-현금 괴리 읽기
Step 3  Ch6-01  분식의 동기 지도 — 동기가 수법을 정한다
Step 4  Ch6-05  적신호 체크리스트 — 무엇을 먼저 보나
Step 5  Ch6-02  매출 부풀리기 — 채권 증가율 > 매출 증가율
Step 6  Ch6-04  현금흐름도 꾸민다 — 분류 조작 잡기
Step 7  Ch7-01  듀폰 분해 — 체질 비교로 교차 검증
Step 8  Ch6-06  한국 사례 해부 — 대우조선해양 역추적

각 문서의 "📜 사례"와 "🔨 반례" 섹션에서 적신호가 진짜였던/정상이었던 실제 기록을 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식 (phronesis 표준)

모든 문서는 동일한 10개 섹션으로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서가 바꾸려는 *결정* |
| 🌍 **어디서 마주치나** | 사업·일상에서 이 원리가 작동하는 장면 |
| 🔍 **통념** | 흔한 오해, 그 오해가 *비싼 이유* |
| ⚙️ **메커니즘** | 왜 그렇게 작동하는가 — *미니 분개·3표 추적표(숫자 예제 필수)* |
| 📜 **사례** | DART 실제 공시와 분식 사건 기록 |
| 🔨 **반례** | *깨지는 조건* — "적신호가 정상인 경우" (이 레포의 심장) |
| 🧬 **횡단 연결** | 다른 레이어(L1~L4)에서 반복되는 같은 구조 |
| ⚖️ **트레이드오프** | 이 원리를 적용하는 비용 |
| 🧭 **판단 규칙** | Principle → Boundary → Rule |
| 🤔 **다음 질문** | 미해결 질문, 다음 문서 연결 |

> 이 레포에서 **⚙️ 메커니즘은 반드시 미니 분개로** 갑니다. 추상 설명 금지 — 숫자 3~4개짜리 거래로 3표 변화를 직접 보입니다. 그리고 **🔨 반례가 가장 중요합니다.** 회계 레포의 실패 양식은 "모든 적신호를 분식으로 의심"이므로, 모든 적신호에 *그것이 정상인 조건*(고성장 기업의 운전자본 증가 등)을 최소 1개 명시합니다.

### 🔨 반례 데이터베이스 (맛보기)

각 챕터에서 *적신호가 진짜 분식이었던* 사례와 *정상이었던* 사례를 같은 비중으로 가져옵니다.

| 챕터 | 분식이었던 / 정상이었던 실제 사례 |
|------|----------------------------------|
| 1. 재무제표라는 언어 | 추정 남용(GE 연금 가정·충당금 쿠션) · 보수적 추정이 오히려 신뢰를 만든 버크셔 |
| 2. 손익계산서 | EBITDA 변형 지표·내용연수 조작 · 자본집약 산업의 정당한 EBITDA 비교 |
| 3. 재무상태표 | 영업권 과대계상 후 손상 폭탄 · 무형자산이 진짜 가치였던 SaaS |
| 4. 현금흐름표 | 흑자도산(운전자본 폭주) · 고성장기 음(−) 영업현금이 정상이었던 코호트 |
| 5. 세 표의 연결 | 재고 자본화로 원가 숨김 · 선매입이 합리적 헤지였던 원자재 기업 |
| 6. 분식의 흔적 | WorldCom·Luckin·Satyam·Enron·Carillion·Wirecard·Hertz·대우조선해양 · 채권 급증이 정상이던 B2B 성장기 (Beneish M-Score 활용) |
| 7. 비율과 실전 | 분모 조작(평균 대신 기말) ROE 부풀리기·두산 착시 · 쿠팡 음수 운전자본/저유동비율이 정상인 업종 |

---

## 🔬 검증 프로토콜

> 미니 원장 시뮬레이션 + 3-statement 모델 구축 + DART 실공시 해부. 핵심은 **"세 표를 코드로 동시에 짓고, 항등식과 반례로 경계를 친다"** 입니다.
>
> 각 문서의 코드는 `pip install pandas numpy` 환경(또는 스프레드시트)에서 문서 위에서부터 순서대로 실행됩니다(뒤 블록은 앞 블록의 변수를 이어 씁니다).

```python
# 환경: Python 3 + pandas (또는 스프레드시트), DART 전자공시

# 1) 미니 회사 원장 시뮬레이션  ── 이 레포의 척추
#    거래 10건(외상매출·재고매입·차입·감가상각·급여)을 분개
#    → 3표 자동 생성 → 항등식(자산=부채+자본)을 매 거래마다 검증
#    → "하나의 분개가 세 표를 어떻게 움직이나"를 코드로 보인다

# 2) 흑자도산 시뮬레이션
#    매출 급성장 + 외상 비중 80% + 재고 선매입 시나리오
#    → 분기별 순이익(흑자 지속) vs 현금잔고(고갈) 경로 출력
#    → 도산 시점에도 IS는 멀쩡함을 확인

# 3) 3-Statement 모델 구축
#    매출 성장률·마진·CapEx·운전자본 가정 → 3개년 세 표 생성
#    → BS가 안 맞으면 어딘가 틀렸다는 자기검증을 도구로 활용

# 4) 분식 역추적 (반례 데이터베이스)
#    공개 분식 사건 1건(예: 대우조선해양): 사건 전 3~5년 공시 수집
#    → 적신호 체크리스트 소급 적용 → 몇 년 전부터 잡혔는지 채점

# 5) 듀폰 분해 비교
#    같은 업종 3사 + 다른 업종 2사 ROE 분해(DART 데이터)
#    → 같은 ROE의 다른 체질(고마진 저회전 vs 저마진 고회전) 시각화

# 6) 현금전환주기 계산
#    커머스·제조·SaaS 실기업의 CCC 산출 → 음수 CCC 발견
```

---

## 🧠 핵심 분석 대상

```
발생주의의 분리 (회계의 존재 이유이자 분식의 틈):
  현금주의 │ 돈 받을 때 매출, 돈 낼 때 비용     (단순, 그러나 왜곡)
  발생주의 │ 의무 이행 시 매출, 대응 시점에 비용 (정확, 그러나 추정 개입)
  → 이익과 현금 사이에 "추정의 다리"가 생긴다
  → 그 다리 위에서 분식이 일어나고, 그 다리를 현금흐름표가 검증한다

흑자도산의 해부:
  손익계산서 │ 매출 100 − 비용 80 = 이익 +20   (흑자!)
  현실       │ 매출채권 70 (외상) + 재고 선매입 30
  현금흐름   │ 유입 30 − 유출 110 = −80         (고갈!)
  → 성장할수록 운전자본이 현금을 빨아들인다
  → 질문을 바꿔라: "이익이 나나?" → "이익이 언제 현금이 되나?"

듀폰 분해 (같은 ROE, 다른 체질):
  ROE = 순이익률 × 자산회전율 × 재무레버리지
  명품 │ 20% × 0.5 × 1.5 = 15%   (마진으로 번다)
  마트 │  2% × 5.0 × 1.5 = 15%   (회전으로 번다)
  은행 │  1% × 1.0 × 15  = 15%   (레버리지로 번다)
  → 같은 15%지만 리스크·경쟁 압력·금리 민감도가 전혀 다르다
  → ROE 개선 제안은 셋 중 어느 항을 만지는지부터 물어라

판단 규칙 예시 (Principle → Boundary → Rule):
  Principle : 이익은 주장이고 현금은 증거다 — 둘이 갈라지면 증거를 따른다
  Boundary  : 의도적 선투자 국면(성장 자금이 운전자본·CapEx로 가는)에선
              괴리가 전략의 결과일 수 있다 — 이때는 코호트·단위경제로 교차 검증
  Rule      : 어떤 기업이든 순이익과 영업현금흐름을 5년 나란히 놓는 것부터
              시작한다. 괴리가 커지는 추세면 매출채권·재고·자본화 내역을
              주석까지 내려가 심문하고, 설명이 안 되면 투자·거래를 보류한다
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  personal-finance-distilled   → 개인 대차대조표로 예습한 복식 구조 (권장, 필수 아님)

🤝 시너지
  unit-economics-distilled     → 회계는 과거, 단위경제는 구조 — 분업 관계
  statistics-literacy-distilled → 비율의 분모 함정, 평균 vs 분포

🧬 수렴 (이 레포는 가치평가·기업 분석의 원료 창고)
  valuation-distilled          → FCF가 DCF의 입력 — 이 레포 없이 가치평가는 모래성
  corporate-rise-fall-distilled → L4 — 몰락 기업의 재무제표 사전 신호
  incentive-design-distilled   → L3 — 분식은 KPI 인센티브의 회계 버전
```

---

## 🙏 Reference

- *Financial Statements* — Thomas Ittelson (3표 연결의 표준 입문)
- *Financial Shenanigans* — Howard Schilit (분식 수법 카탈로그의 고전)
- *Quality of Earnings* — Thornton O'Glove (이익의 질 심문)
- *Warren Buffett and the Interpretation of Financial Statements* — Mary Buffett & David Clark
- DART 전자공시시스템 — 실데이터 원천
- 금융감독원 회계감리 지적사례집 — 한국 분식 사례 원전

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with 🧾 by [Phronesis Lab](https://github.com/phronesis-lab)

<br/>

**"재무제표를 읽을 줄 아는 것과, 세 표를 교차 심문해 거짓말을 잡아내는 것은 다르다"**

</div>
