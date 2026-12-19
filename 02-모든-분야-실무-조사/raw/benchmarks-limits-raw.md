# Jev & Laya — 벤치마크 / 한계 / 비평 Raw Research

**Date**: 2026-09-23
**범위**: 벤더 주장 vs 독립 벤치마크, 실패 모드, 한계, CJK 성능, 우선권 분쟁

---

## Part 1 — Jev (TypeSafe AI)

### 1.1 벤더 헤드라인 수치 (TypeSafe 자체)

| 메트릭 | 벤더 주장 | 출처 |
|---|---|---|
| 최고 속도 이점 | **193.6× 빠름** (프론티어 LLM 대비) | TypeSafe 워크플로우 평가 |
| 최고 비용 이점 | **444.6× 저렴** | TypeSafe 워크플로우 평가 |
| 헤드라인 범위 | 20-200× 빠름, 40-400× 저렴 | TypeSafe 랜딩 페이지 |
| Latency | 70-500 ms E2E (평균 ~100-150 ms, best 70 ms) | TypeSafe 출시 포스트 |
| 프론티어 베이스라인 latency | 3-329초 ("System One" 작업용) | TypeSafe 출시 포스트 |
| 가격 | $0.042 / 1M 입력 토큰; **출력 토큰 무료** | typesafe.ai |
| 컨텍스트 윈도우 | ~32K 토큰 (state + questions 합; 요청당 최대 ~64K) | systemonemodels.org |
| 선택지 | pick-one당 최대 255 옵션 | TypeSafe |

**TypeSafe 출시 포스트 verbatim**: *"This is where the claims of 193.6× faster, 444.6× cheaper on our home page comes from, and **we expect that these are on the higher end of real world gains**."* — 벤더 자체도 이것들을 천장 수치로 플래그

### 1.2 벤더 정확도 (TypeSafe 워크플로우 평가, 2026-09-15)

| 모델 | 정확도 | Latency | 비용/case |
|---|---|---|---|
| **Jev 1.13.0** | **67.8%** | 0.4 s | $0.0004 |
| GPT-5.6 Terra | 67.9% | 10.1 s | $0.0304 |
| Claude Opus 5 | 73.1% | 38 s | $0.1761 |
| GPT-5.6 Sol | **74.1%** | 34.3 s | $0.2152 |
| Claude Sonnet 5 | 67.8% | 78.1 s | n/a |
| DeepSeek V4 Flash | 76.8% | 34.6 s | $0.0029 |

**TypeSafe 자체 문서 verbatim**:
> "We use the average of GPT-6 Astra and Fable 5.1 as the reference answer, which biases answers towards OpenAI and Anthropic's models. We likely underestimate the relative performance of our model and DeepSeek's models."

67.8% 점수는 **두 프론티어 LLM과의 일치도**, 독립 ground truth 대비 정확도 아님. 벤더 자체 정확도 컬럼에서 7개 중 **4위**.

### 1.3 독립 벤치마크 — 속도/비용 (where 193×/445× claim **does NOT** hold)

모든 독립 테스트는 Jev가 프론티어 LLM보다 빠르고 저렴함을 확인하지만, **규모는 벤더 주장보다 극적으로 작음**:

| 출처 | 날짜 | 비교 | 측정 결과 | 벤더 주장 대비 |
|---|---|---|---|---|
| **WotAI** (Alex Kim) | 2026-09-18 | 16 모델, 150 패시지 | Jev 455 ms p50 — Claude Haiku 4.5보다 1.4× 빠름, Sonnet 5보다 3.7× 빠름 | "I did not find the workload where that [193×] appears" |
| **AY Automate** (791 결정) | 2026-09-19 | vs GPT-5.4 nano, Gemini 3.5 Flash-Lite, Haiku 4.5, GPT-5.6 Terra | Jev 중앙값 **0.33 s** — 베이스라인 대비 2.0-3.6× 빠름; 의사결정당 4.7-49× 저렴 | "193.6× and 444.6× figures did not show up" |
| **DataSci Ocean** (Hong-Wei Wu) | 2026-09-22 | 모든 제3자 테스트 메타 분석 | 독립 테스트는 **5×-25×** 착지, 193× 아님 | "the magnitude that's been dressed up" |
| **Aman Kumar** (16,000 호출) | 2026-09-18 | vs gpt-5.4-mini / gpt-5.6-luna | Jev 중앙값 0.8-0.9 s vs LLM 1.4-5.0 s; **5-56× 저렴** (444× 아님) | n/a |
| **Karmactive** / TrueStandard | 2026-09-22 | 단일 결정: 1.7× 빠름; 다단계 워크플로우: ~100× | "100× is for a specific multi-step branching workload rather than a typical call" |

**AY Automate verbatim** (<https://www.ayautomate.com/blog/jev-vs-llm-benchmark>, 2026-09-21):
> "On 8-way routing Jev was behind GPT-5.4 nano (p = 0.013) and behind GPT-5.6 Terra (p = 0.022), and not distinguishable from Flash-Lite or Haiku. In plain terms, Jev behaved like a good small model, not like a frontier model."

### 1.4 독립 벤치마크 — 정확도 (where Jev **loses** or **ties**)

| 테스트 | 날짜 | 결과 | 판정 |
|---|---|---|---|
| **WotAI** (16 모델, 150 패시지) | 2026-09-18 | Jev 66.0% — Claude Haiku 4.5와 동률; Claude Sonnet 5 (71.3%), GPT-5.6 Terra (70%), DeepSeek V4 Flash (69.3%), GLM-5.3-flash (74%) 아래 | Jev는 sub-second 등급 중 가장 보정된 것이지 전체가 아님 |
| **AY Automate** | 2026-09-19 | 77-way 라우팅: Jev 78.8%, GPT-5.6 Terra 84.0% (**Terra 5점 앞서, p=0.029**) | 어려운 태스크에서 프론티어가 Jev 이김 |
| **Aman Kumar** | 2026-09-18 | Banking77 (77 옵션): Jev 76.0%, GPT-5.4-mini 78.7%, GPT-5.6-luna **81.7%** — LLM이 Jev 이김 | 큰 라벨 태스크에서 Jev 패배 |
| **Aman Kumar** (프로덕션 필터) | 2026-09-18 | "이 인바운드 이메일이 작업인가": Jev 87.4% (자신 시 96%); 전체 에이전트 96% | 어려운 이메일 태스크에서 에이전트가 여전히 승 |
| **TrueStandard** (108 클레임) | 2026-09-18 | Jev 96.3% vs Gemini 3.1 Flash-Lite 94.4% vs Claude Haiku 4.5 93.5% | 가장 어려운 적대적 등급에서 Jev 앞 (91.7% vs 83.3% / 80.6%) |
| **Quicqdev** (8 고전 ML 데이터셋) | 2026-09-20 | IMDb: Jev 96.3% logistic regression 88.4% 이김; Banking77: Jev 78.9% logistic regression 89.4%에게 패 | Jev zero-shot 일부는 이김, **tabular + high카디널리티에서 패배** |
| **JevBench** (PhishNChips 2,000 이메일) | 2026-09-17 | Jev jev-1.13.0 **62.6%**, Claude Haiku 4.5 81.3% — Jev 18.7점 패배 | 피싱 탐지에서 직접 패배 |
| **JevBench** (Banking77 208) | 2026-09-18 | Jev 83.2%, GPT-5.6 Terra 87.5%, **BGE-small + logreg 93.3%** | 사전 등록 판정: **AMBIGUOUS** |
| **JevBench v1.2.2** (composite) | 2026-09-19 | Jev 1.13.0 = **75.3**, GPT-5.6 Luna (low) 66.0, Laya 70.1, SemIf (Qwen3.5-4B) 74.6 | Luna가 hard 등급에서 승 (94.5% vs Jev 74.1%) 그러나 Jev가 비용에서 승 |
| **OpenJev** (10,000 질문, 34 출처) | 2026-09 | Jev 호스팅 85.4%, OpenJev (오픈 재구현) 84.0%, Nimble 9B 75.7% | 오픈 재구현이 호스팅과 1.4점 이내 |
| **Every / Dan Shipper** (12 합성 패시지) | 2026-09-15 | Jev 7개 중 6개 식별된 결함 잡음; Claude Fable 5.1이 7/7 잡음 | 정확도에서 Fable 승; Jev는 속도 (25×) 비용 (580×)에서 승 |

### 1.5 "환각 없음" 주장 — 좁지만 진짜

**좁은 진실**: Jev는 선언된 스키마 밖의 값을 반환할 수 없음. 타입 적합이 구조적으로 보장됨.

**오독**: 0% "환각" 막대가 TypeSafe의 출시 차트에 LLM의 경험적 스키마 오류율 옆에 표시되지만, TypeSafe 자체 각주는 다음을 읽음:

> "Our number is not empirical. Schema matching is guaranteed, thus we can confidently add 0% into the plots."

— <https://typesafe.ai/blog/introducing-system-one-models-and-jev> (2026-09-15)

**항상 유효한 옵션을 반환하는 모델**은 **매번 잘못된 옵션을 반환**할 수 있고 여전히 이 메트릭에서 0%를 기록할 수 있음.

**독립 출처로 검증됨**:
- <https://learnjev.com/concepts/cannot-hallucinate> — 종합 해체
- <https://jevaiguide.com/faq/can-jev-hallucinate/>
- <https://www.versely.studio/blog/jev-zero-hallucinations-means-out-of-schema> (2026-09-22)

### 1.6 Calibration 주장 — 독립 증거가 **분할됨**

**벤더 위치**: Calibration이 Jev의 핵심 차별점; RLCD는 인식론적으로 정직한 확률을 위해 최적화

**TypeSafe가 게시한 것**: ECE, Brier 점수, reliability diagram **없음**. Diogo Almeida는 이것을 정책으로 변호 ("Lies, Damned Lies, and Benchmarks")

**독립 측정**:

| 연구 | 날짜 | 결과 |
|---|---|---|
| **AbdelStark/jev-benchmarks** (사전 등록) | 2026-09-19 | CLINC150에서 보정 (ECE 0.0204); **Banking77에서는 보정 안됨** (ECE 0.0936, 체계적으로 과신) |
| TrueStandard (108 클레임) | 2026-09-18 | ECE: Jev 0.066, Gemini 3.1 Flash-Lite 0.061, Claude Haiku 4.5 0.067 — **3자 동률** |
| JevBench v1.2.2 | 2026-09-19 | Jev ECE **0.027**; DeepSeek V4.1 Flash 0.009 (최고); Luna 0.016 |
| Reticle (out-of-distribution) | 2026-09-19 | ECE 0.107 vs 0.024 노이즈 플로어; 2,000개 중 1,051개 확률이 정확히 0.00; 알 수 없는 태스크에서 모델이 평균 0.74 확률로 44.7% 정확도 선택 |
| WotAI | 2026-09-18 | Jev ECE 0.121; Claude Sonnet 5 ECE **0.062** (Sonnet이 calibration에서 승) |

**판정**: Calibration은 **데이터 세트 의존적**, 모델의 속성이 아님. 깨끗하고, 저카디널리티 태스크에서 유지; 많은 클래스 태스크에서 저하. 한 데이터 세트에서 튜닝된 임계값은 전이되지 않음

- 출처: <https://learnjev.com/concepts/calibration>
- 출처: <https://reticle.sh/blog/what-jev-cannot-do> (2026-09-19, 약 $0.06에 재현 가능)

### 1.7 문서화된 실패 모드 (TypeSafe 자체 "Jaggedness" 페이지 + 독립 테스트)

**TypeSafe 자체 약점 목록** (Jev 1.13 한계, 여러 출처에서 의역):
- 안정적으로 셀 수 없
- 수학 못함 (산술)
- 날짜 비교 못함
- 다단계 / 간접 추론 못함
- 긴 state (>32K 하드 제한)에서 "context rot" 겪음
- 지시를 너무 문자 그대로 해석
- 길고 잡음 많은 state에서 정확도 잃음
- 한 호출의 질문은 **서彼此의 답을 볼 수 없음** (병렬, 체인 아님)
- 네이티브 abstention 없음 — 명시적 옵션으로 `other` 또는 `unknown` 추가해야 함
- 확률 "confidence"는 분포에서 계산됨; 독립 신호 아님
- 한 호출에서 `noul` 질문과 그 부정문이 합쳐 **1.19**가 되는 확률 반환 가능 — 논리적 일관성 보장 안됨

- 출처: <https://docs.typesafe.ai/> — jaggedness 페이지
- 출처: <https://www.reticle.sh/blog/what-jev-cannot-do> (2026-09-19) — 완전 기술 해체

**독립 검증된 실패 모드**:
- Aitejiu 블랙박스 평가: KO R@1 48.9% vs EN 61.5%; RouterBench 중국어 하위집합 14.6% vs 영어 57.7% (<https://dev.to/aitejiu/benchmarking-jev>, 2026-09-21)
- Retriever AI: 에이전트가 Jev에게 "메시지 작성기에서 무엇을 할까" 질문 → Jev가 0.95 확률로 Send 선택; **브라우저는 효과 없음 보고**. 0.95가 행동이 작동했다는 보장 아님
- LLM-as-judge 비교: Jev zero-shot 스킬 라우팅이 파인튜닝된 R3 (이중 언어 reranker, 77.1%)와 경쟁력, 86.9-89.3% Hit@1
- 2,000 이메일 피싱 벤치의 "재상적" 결과: Jev 62.6% vs Claude Haiku 4.5 81.3% (McNemar p < 0.0001)

### 1.8 아키텍처는 미스터리

**TypeSafe가 공개하지 않은 것** (2026-09-21 기준):
- 파라미터 수
- 베이스 아키텍처 (transformer? encoder? diffusion? mixture?)
- 학습 데이터
- RLCD reward 함수 — **proper scoring rule (Brier, log loss) 명명되지 않음**
- 논문, ablation, reliability curve 없음
- 가중치 미공개 (폐쇄 API만)

— 출처: <https://systemonemodels.org/guides/jev-architecture/> (2026-09-18)
— 출처: <https://learnjev.com/concepts/rlcd>
— TypeSafe CEO (CompleteSkeptic) on HN: *"architecture is close to the chest for now, but we have talked about writing a paper"*

**커뮤니티 추측** (합의 없음):
- 분류 헤드가 있는 인코더 transformer (BERT/DeBERTa 스타일)
- 제한된/diffusion-같은 결정 모델 (@scaling01 on X, per Latent Space)
- 작은 LLM에 대한 one-pass 옵션 스코어링 (OpenJev uses Qwen-3.5-4B)
- 재현: [openjev/openjev](https://huggingface.co/openjev/openjev), [OpenJev/OpenJev](https://github.com/OpenJev/OpenJev), [ev-jev-on-a-laptop](https://huggingface.co/jev-agent) — 모두 다른 베이스 모델에서 API 표면 재창조; RLCD 재현 없음

### 1.9 Hacker News / Twitter / 커뮤니티 반응

**상위 회의론 댓글** (<https://news.ycombinator.com/item?id=49765348>, 49767192, 49802161 — 2026-09-19-22):

> "I had used versions of bert to achieve the same functionality years ago. But to me it seems like they were able to trick the VCs with 'can't hallucinate' etc." — HN commenter

> "The promise of Jev is FRONTIER INTELLIGENCE, not the intelligence of a pre-chatGPT era model." — defender

> "I haven't had a chance to plug in Jev yet... but if it has the general intelligence claimed in the press release, then Laya is in no way comparable for my use case, and whatever TypeSafe has done is a substantial innovation over the Laya paper." — HN commenter (우선권 분쟁)

> "Jev can output drastically different probabilities if you simply reorder the list of choices." — HN, late Sept

> "I'm having a really hard time wrapping my head around why Jev is getting so much hype. It feels manufactured to me." — HN

**우선권 분쟁** (2026-09-19): Nandakishor Mukkunnoth (Convai/Laya 저자)가 [dev.to 포스트](https://dev.to/nandakishor_m_6cc0adfde9f/i-built-non-autoregressive-decision-models-a-year-ago-then-a-frontier-lab-called-it-a-18me)를 작성, 2025년 3월 arXiv에서 RLCD를 예상한 시퀀스 변환 궤적 논문을 공개했다고 주장. TypeSafe 창업자 Diogo Almeida가 HN에서 Jev를 "basically a zero-shot classifier"라고 응답 — Almeida는 이것을 **부정하지 않았지만** 나중에 거리를 둠

- 독립 분석: <https://www.rlresearch.ai/blog/laya-vs-jev/> (2026-09-20)
- Hacker News 스레드: <https://news.ycombinator.com/item?id=49765348>

### 1.10 Latent Space 팟캐스트 — Diogo Almeida 심층 (2026-09-21)

출처: <https://www.latent.space/p/jev> (2시간 20분, 9월 21일)

주요 인용 (verbatim):
- *"If the whole company of TypeSafe disappears, like, maybe it'll take, like, a year or two for people to, like, truly catch up."* (Almeida, on moat)
- *"I don't believe in benchmarking... we are principled. We're gonna stand by our guns. That rewards bad actors."* (calibration 표 미게시 이유)
- *"A trillion tokens a day is a lot. So surpassing that is awesome."* (traction, 출시 1주)
- *"Bitris lesson North Star... RLCD is this new task... not jargon. Just like DPO and all its descendants also do RLHF, despite not using the algorithm in that paper."* (RLCD 용어 변호)
- *"We have lightning in a bottle, and yet it is not useful."* (Almeida, LLM 능력과 자동화 사이 격차)

TypeSafe는 $40M (DCVC 주도) 유치; 출시 비디오 ~40M 조회 (GPTGPT-4o 출시시보다 많음, 6 Astra의 137M보다 적음)

### 1.11 Jev 사용 시기 vs 사용하지 말 시기

**Jev 사용 시기**:
- ✅ 짧은 입력, 명확한 라벨 (Enron 스패: 98.7%, SST-2 감정: 95.7%)
- ✅ 신뢰도 임계값 처리 가능한 대규모 yes/no 게이트
- ✅ 코드에서 로직을 조합하는 다중 질문 병렬 분류
- ✅ 프론티어 모델과 캐스케이드 (Jev ≥0.80 → GPT-5.6 Terra 폴백이 Terra 단독 비용의 26-28%로 90% 정확도 도달)
- ✅ 에이전트의 프로덕션 라우팅 (Terra보다 49× 저렴, 2.0-3.6× 빠름)
- ✅ 타입 적합이 중요한 핫 결정 지점 (도구 호출, 스키마 검증)

**Jev 사용하지 말 시기**:
- ❌ 긴 문서 읽기 (2,000 이메일 피싱 벤치에서 Jev 62.6% vs Haiku 81.3%)
- ❌ 수학, 세기, 날짜 비교 필요한 모든 것
- ❌ 한 호출에서 여러 질문에 걸친 다단계 추론
- ❌ CJK / 저자원 언어 (중국어 하위집합 14.6% R@1 vs 영어 57.7%)
- ❌ 32K 토큰 초과 state — 하드 실패 경계
- ❌ 사람 검토 없는 고위험 결정 (0.95 신뢰도가 행동이 작동했음을 확립하지 않음)
- ❌ 자체 레 라이트 데이터 ≥200건으로 보정할 수 없는 모든 것
- ❌ 산문 출력이 필요한 모든 것 (이름, 요약, 답장, 코드)

---

## Part 2 — Laya (Convai Innovations)

### 2.1 Laya 자체 한계 (Convai 자체 문서)

Laya README 및 `BENCHMARKS.md` verbatim:

1. **Zero-shot은 chance에 가까움**: `laya` 0.362 / `laya-multilingual` 0.342 on typed-decisions 벤치마크 — 0.318 random 및 0.461 majority-class 베이스라인에 반대. 0.766은 **벤치마크 자체 학습 split에 파인튜닝된 체크포인트**에서 나옴
2. **선택 질문이 ~20 옵션 초과시 저하**: Banking77 (77 라벨) → 0.425 (vs Jev 0.870). 고정된 `head_max_len` 예산 (192 EN / 256 다국어 토큰)이 77 옵션에서 라벨당 ~3-4 토큰 남김
3. **과신으로 출하**: 원시 ECE 0.466 (EN) / 0.314 (다국어). (질문 유형, 옵션 수)별 온도 재피팅은 0.081 / 0.106으로 이동 — 그러나 자체 데이터에서 해야 함
4. **영어 체크포인트은 라틴 문자 외부에서 위험**: 크메르 0.000 정확도 **0.952 신뢰도에서**. 히브리어 0.060 / 아르메니아어 0.050 / 벵골어 0.080 — 모두 0.89-0.96 신뢰도로 보고. 평균 신뢰도가 0.885 아래로 떨어지 없음. **신뢰도 게이팅이 이것을 잡을 수 없음** — Router를 사용해야 함
5. **서수 `score`는 가장 약한 프리미티브**: SST-5 0.372
6. **영어 전용 루트 체크포인트**: 영어 외부에는 `laya-multilingual` 사용해야 함

— 출처: <https://huggingface.co/convaiinnovations/laya/blob/main/README.md> (2026-09-23)

### 2.2 Laya 독립 벤치마크 — 속도 검증

**저자 측정** Tesla T4에서:

| 질문/호출 | `laya` (EN) | `laya-multilingual` |
|---|---|---|
| 1 | 39.5 ms | **32.8 ms** |
| 10 | 158.6 ms (15.9 ms/q) | **72.3 ms** (7.2 ms/q) |
| 50 | 771 ms | **337 ms** (6.8 ms/q) |

103–332 질문/초 배치. — 출처: <https://huggingface.co/convaiinnovations/laya>

**교차 검증**:
- **esel AI 리뷰** (<https://www.eesel.ai/blog/laya-ai-review>, 2026-09-22): *"32.8ms p50 per routed question, roughly 7.8× faster than Jev's 236-276ms"*
- **Jev News** (<https://jevainews.com/news/laya-open-weights/>, 2026-09-20)
- **AbdelStark** 및 **nibzard** GitHub 리포는 Laya README에 원본 Jev p50 측정 (236-276 ms)으로 인용됨

### 2.3 Laya 독립 벤치마크 — 정확도 (혼합)

| 출처 | 날짜 | 결과 | 판정 |
|---|---|---|---|
| **esel AI** | 2026-09-22 | 파인튜닝 정확도 A (0.766 vs Jev 0.727); **zero-shot은 D** (~0.362); 고카디널리티 태스크 C | "impressive and genuinely oversold at the same time" |
| **AI Weekly** (Alexis Dufresne) | 2026-09-19 | "다국어 변형의 MASSIVE Intent 51 언어 macro 평균은 0.227, 따라서 100개 이상 언어 커버리지는 reach를 사고, 정확도를 사는 게 아님" | Reach ≠ 정확도 |
| **Anthus** (<https://anth.us/blog/jev-vs-laya/>, 2026-09-21) | 독립 재테스트, 600 항목 | Laya 0.722 zero-shot (Convai temp 피팅 후), **Jev 0.768 zero-shot**; Brier: Jev 0.093, Laya 0.089 | Jev가 out-of-box에서 여전히 약간 더 좋음 |
| **Anth.us**: 파인튜닝 | 2026-09-21 | 파인튜닝 Laya: 140 라벨에서 0.896 정확도 | "redoes calibration afterwards" 필요 |
| **Anth.us**: 파인튜닝 부작용 | 2026-09-21 | "other" 질문 답의 42%가 엔진 파인튜닝 후 이동 | "every other score on that scorecard needs validating again" |
| **Hugging Face discussion #7** | 2026-09-22 | 중국어 음성 명령: Jev 20/20 (100%), 15-라인 regex 19/20 (95%), **Laya 10/20 (50%)** | 중국어에서 Laya가 regex보다 못함 |
| HF discussion #7 (같은) | 2026-09-22 | criteria/scenario 설명 추가가 **Laya 출력을 평탄화**: 중립 문장 평점 0.04 평범 → 1.00 전체 문서; "今天的天气很好" ("좋은 날씨") → 0.17 "이것은 중국어인가"에서 | Laya가 임베딩/유사성 매처처럼 동작 |
| **JevBench v1.2.2** | 2026-09-19 | Laya **70.1** vs Jev 75.3 (Intelligence / Calibration / Speed / Cost 복합, 기하 평균) | Jev가 여전히 전체적으로 앞 |
| **LargitData** | 2026-09-20 | Laya 322M: 다중 턴 RAG 라우팅에서 all-four-decisions-correct 0.0% | "파인튜닝 안된 기본 모델은 단지 latency가 매력적이라서 프로덕션에 들어가선 안됨" |

### 2.4 Laya CJK / 다국어 데이터 (가장 강한 CJK 증거)

**Laya 저자의 MASSIVE 51-언어 스윕** (20 옵션, random = 0.050):
- `laya` 영어 체크포인트 macro 정확도: **0.227** macro, ECE **0.733**; 23/51 언어가 3× random 클리어링
- `laya-multilingual` macro 정확도: **0.366**, ECE 0.387; 45/51 언어가 3× random 클리어링

**비라틴 스크립트에서 "자신 있게 틀림" 트랩** (Laya 저자가 보고한 영어 체크포인트):

| 언어 | 정확도 | 평균 신뢰도 |
|---|---|---|
| **크메르** | **0.000** | **0.952** |
| 아르메니아어 | 0.050 (random) | 0.885 |
| 히브리어 | 0.060 | 0.964 |
| 벵골어 | 0.080 | 0.945 |
| 힌디 | 0.100 | 0.941 |

**다국어 체크포인트가 이것을 상당히 끌어올림**:
| 언어 | EN 전용 → 다국어 |
|---|---|
| 아랍어 | 0.110 → 0.400 |
| 벵골어 | 0.080 → 0.290 |
| 힌디 | 0.100 → 0.387 |
| **한국어** | **0.110 → 0.490** |
| 터키어 | 0.140 → 0.437 |
| 아제르바이잔어 | 0.100 → 0.300 |

— 출처: <https://laya.convaiinnovations.com/> 및 <https://huggingface.co/convaiinnovations/laya-multilingual>

**독립 CJK 검증**:
- Aitejiu (Jev 평가, 2026-09-21): "비영어 태스크: KO R@1 48.9% vs EN 61.5% — 영어 우선 학습. CJE 태스크는 전용 검증 필요"
- Awesome-Jev 한국 벤치마크 (2026-09-17, 100-질문 샘플): "benchmarks and evals"에서 0.84 점수
- Laya 커뮤니티 (HF discussion #7, 2026-09-22): **Laya가 "I love this product, amazing"에 대해 "is this positive?"에서 0.06 점수**; **"is this Chinese?"에서 "今天天气很好"에 대해 0.17**
- 80aj.com 중국 고객 서비스 테스트 (2026-09-20): Jev가 5개 언어 (CN/EN/DE/FR/ES)를 804-900 ms에서 성공적으로 라우팅 — 언어당 5개 샘플, 벤치마크 아님
- marketdx 23-언어 테스트: 정중↔비속어 같은 의미 0.89, 다른 주제 0.20 — Jev가 23개 언어 (CN/JA/KO 포함)에서 비속어를 잘 처리함을 확인, 그러나 **대만 호키엔이 가장 약함** (저자원 방언)
- 한국어 MASSIVE 인텐트 (라우팅): Laya **0.451** vs 0.050 random (vs EN 전용 Laya 0.306, vs Jev 측정 안됨)

### 2.5 Laya 실패 모드 (커뮤니티 검증)

1. **Frozen-engine 실수** (Anth.us): "온도는 arm별로 한 번 피팅되며, 약 140 라벨 중 약 93개에서 학습된 모델의 out-of-fold 예측에 피팅된 다음, 모두 140에 학습된 세 가지 다른 최종 모델에 적용됩니다. **Laya의 자체 출하 보정에 stacked되지 않았습니다**." 단일 GPU에서의 보정 재현성: 동일 시드에 대해 ±0.05에서 ±0.12 ECE
2. **신뢰도 보정이 out-of-box에서 brittl**e: 온도 재피팅 필수; 원시 로짓은 체계적으로 과신
3. **Truncation은 silent** (Anth.us): Laya가 과도하게 긴 입력을 오류 없이 truncate하고 일부에 대해 계산된 답을 반환. 호출자에게 반환된 오류 없음
4. **많은 옵션 질문이 붕괴** (Anth.us): "Convai의 카드는 모든 옵션이 공유하는 고정 토큰 예산 (영어 모델에서 192 토큰)으로 Banking77 결과를 라벨에 귀속시키며, 77 라벨에 3-4 토큰씩 남깁니다. 이 그들이 설명이고 그들의 수치입니다. 우리의 어댑터는 20개 이상 옵션의 선택 질문을 거부합니다"
5. **중국어에서 임베딩 매처 행동** (HF discussion): "how should intensity be adjusted" (중국어 컨텍스트)에 대해 26개 문장 모두 1.90-2.32 (변화 없음) 점수. "too fast"와 "nice weather today"에 대한 동일한 응답
6. **웹 페이지 README / quickstart가 평범한 입력보다 더 나쁜 결과 야기**: 구조화된 state / 시나리오 설명 / 기준이 모두 **출력을 0.6-1.0 범위로 평탄화**하며 식별력 없음

### 2.6 Laya 사용 시기 vs 사용하지 말 시기

**Laya 사용 시기**:
- ✅ 자체 호스팅 / 에어갭 배포 (Apache 2.0, $0 비용)
- ✅ 고처리량 배치 분류 (단일 T4에서 103-332 q/초)
- ✅ Latency-중요 파이프라인 (<40 ms p50)
- ✅ Laya가 잘 커버하는 언어 (한국어 0.49 다국어, 터키어 0.44, 아랍어 0.40)
- ✅ **파인튜닝할 foundation** (typed-decisions에서 0.766, FT 후 — teacher ceiling 이김)
- ✅ 유지하는 BERT-class 파인튜닝 대체 (한 베이스, 도메인별 파인튜닝)
- ✅ 데이터를 데이터에를 온프레미스에 보관해야 할 때 (HIPAA/GDPR)

**Laya 사용하지 말 시기**:
- ❌ Zero-shot (기본 0.36 — random)
- ❌ `head_max_len`을 올리지 않는 한 20개 이상 옵션의 고카디널리티 라벨 공간
- ❌ 서수 점수 (SST-5 0.372)
- ❌ 자체 데이터에서 온도 재피팅 없는 중요한 결정
- ❌ 비라틴 스크립트 — **`laya-multilingual`을 통해 라우트하고 다국어 정확도 페널티를 수용하지 않는 한**
- ❌ 긴 문서 (루트 체크포인트에서 >512 토큰; silent truncation)
- ❌ 추론 필요한 모든 것 (CoT, 체인, 자기 설명 없음)
- ❌ 광범위한 자체 데이터 파인튜닝 없이 프로덕션 "필터 또는 교체" 태스크

---

## Part 3 — 직접 비교 판정

### 3.1 속도/비용: Laya가 원시 수치에서 승리
- Laya는 단일 T4 GPU에서 Jev보다 **6-8× 빠름**
- Laya는 **무료** ($0 자체 호스팅) vs Jev $0.042/1M 토큰
- Laya Apache2.0 vs Jev 폐쇄 가중치

### 3.2 정확도: 분할 결정
- **Laya 자체 typed-decisions 벤치마크에서 (파인튜닝 후)**: Laya 0.766 vs Jev 0.727 (+3.9점, 0.735 teacher ceiling 능가)
- **Jev 자체 게시 수치에서**: Jev 67.8% 4개 워크플로우에 걸쳐
- **Banking77 (77 라벨)에서**: Jev 0.870 vs Laya 0.425 (Jev 44.5점 승)
- **독립 다중 태스크 벤치마크 (Anth.us 600 항목)에서**: Jev 0.768 zero-shot vs Laya 0.722 (temp 피팅 후) — Jev zero-shot 승
- **JevBench v1.2.2 복합**: Jev 75.3 vs Laya 70.1

### 3.3 보정: Laya가 **온도 피팅 후** 승리
- 원시 ECE: Jev 0.246, Laya 0.466 (out-of-box에서 Laya 더 나쁨)
- 자체 데이터에서 temp 피팅 후: Jev ~0.121-0.151, Laya 0.081 (Laya 더 좋음)
- **둘 다 보정 안된 채로 출하**; 둘 다 자체 데이터에서 온도 피팅 필요

### 3.4 CJK / 다국어: Laya 다국어 체크포인트가 reach에서 승리 (45/51 vs Jev 측정 안됨)
- Laya 한국어 (라우팅된 다국어): 0.49
- Jev (Aitejiu 평가): KO R@1 48.9% (라우팅)
- 어느 쪽도 CJK에서 강하지 않음 — 둘 다 영어 우선

### 3.5 아키텍처 / 투명성: Laya 승리
- Laya: 오픈 가중치, 게시된 아키텍처, 게시된 온도 피팅, Apache 2.0
- Jev: 폐쇄 API, 미공개 파라미터 수, 미공개 아키텍처, 미공개 RLCD

### 3.6 벤더 신뢰 / 재현성
- Jev: $40M DCVC, 창업자는 전 OpenAI RLHF 저자, 40M 출시 조회, 그러나 **논문 없음, reliability curve 없음, 보정 수 없음, 아키텍처 공개 없음**
- Laya: 1인 Convai Innovations, 모더트 자금, 그러나 **완전 재현 가능**: 가중치가 HuggingFace에, GitHub 리포, Colab의 research.ipynb, 1.4점 이내의 독립 재현

---

## Part 4 — 사용 시기 / 사용하지 말 시기 (결합)

### 두 모델 모두 사용 시기
- 라우팅 결정 (인텐트, 부서, 우선순위)
- 가드레일 (프롬프트 인젝션 탐지 — 둘 다 여기서 우수)
- 이메일 분류, 티켓 분류
- Evals용 분류기-as-judge (LangChain의 좁은 테스트: 5 날씨 에이전트 추적 × 100 실행, Jev가 $0.00035/judgment로 매번 사람 기준과 일치)
- 프론티어 모델과 캐스케이드 (Jev 0.80 신뢰도에서 → 프론티어 폴백이 프론티어 단독 비용의 26%에서)
- 도구 관련성 탐지
- 스키마 검증된 구조화 출력 (LLM의 문법 제약 디코딩 대체)

### 두 모델 모두 사용하지 말 시기
- 텍스트 생성 (이름, 요약, 답장, 코드)
- 수학, 세기, 날짜 비교
- 한 호출에서 여러 질문에 걸친 다단계 추론
- 긴 문서 읽기 (>2,000 토큰)
- 라우팅 + 파인튜닝 없는 프로덕션 정확도의 CJK
- Chain-of-thought 설명 필요한 모든 것
- 모델의 "0.95 신뢰도"가 "행동이 작동했다"와 같아야 하는 고위험 결정
- 먼저 자체 레 라이트 데이터 ≥200건에서 보정할 수 없는 모든 것

### 사전 비행 체크리스트
1. 자체 태스크의 레 라이트 예제 ≥200건 보유
2. 자체 데이터에서 ECE / reliability diagram 계산
3. held-out split에서 온도 피팅
4. 모델이 abstention 가능 확인 (명시적 옵션으로 `other` 또는 `unknown` 추가)
5. 신뢰도 임계값 연결 (예: 자동 수락 ≥0.90, ≤0.70 프론티어 폴백, 그 사이 사람 검토)
6. 모든 호출을 state, 질문, 답, 확률로 로그 — 사후 audit용
7. 모델 버전 핀 (Jev `jev-latest`가 오늘 조용히 `jev-1.13.0`으로 해결됨)
8. 고신뢰도 오답에 대한 손실 허용치 결정

---

## 종합 한 단락 요약

**Jev**는 대규모 짧은 입력 분류에 유용한 실제 제품 (프론티어 LLM보다 2-4× 빠르고 5-50× 저렴, 실제 수치는 12개 독립 테스트에서 유지), 그러나 **193×/445× 공개 벤치마크는 벤더 피크 수치**이며 어떤 독립 테스트도 재현하지 못함. 모델의 실제 ground truth 대비 정확도는 일반적으로 작은 chat 모델과 비슷. 보정은 **데이터 세트 의존적** (CLINC150에서 ECE 0.02로 작동, Banking77에서 ECE 0.09로 실패). "0% 환각"은 구조적 스키마 보장이지 정확성 주장이 아님. RLCD 학습 방법은 **전혀 문서화되지 않음** (논문 없음, ablation 없음, reward 함수 미공개). **Laya**는 충실한 오픈소스 형제, **단일 GPU에서 6-8× 빠르고** 무료, 그러나 헤드라인 0.766 typed-decisions 정확도는 **파인튜닝된 체크포인트** — 기본 모델은 0.362 (random에 가까움), 영어 체크포인트는 크메르에서 0.000으로 붕괴하면서 0.952 자신감 유지, 고카디널리티 질문 (>20 옵션)에서 Jev에게 44점 패배. 어느 쪽 모델도 텍스트 생성, 수학, 세기, 다단계 추론, 32K 토큰 이상 무엇도 못하며, **어느 쪽도 프론티어 LLM을 대체하지 않음** — 그들은 결정 계층이며, 자체 태스크의 레 라이트 예제 ≥200건, 자체 데이터에서 온도 피팅, 명시적 abstention 옵션 추가가 있을 때만 유용. 자체 레 라이트 데이터 없고 잠재 고객 데이터의 옵션 세트가 청결할 때 Jev; 자체 호스팅 가능하고, 파인튜닝하고, 다국어 커버리지 또는 에어갭 배포가 필요할 때 Laya; 0.95 신뢰도에서 잘못 답이 회복 불가능한 모든 것에 어느 쪽도 사용하지 말 것.

## 주요 인용 출처 (종합)

**Jev 벤더 + 출시**:
- <https://typesafe.ai/blog/introducing-system-one-models-and-jev>
- <https://typesafe.ai/manifesto>
- <https://docs.typesafe.ai/>

**Jev 보도**:
- Tom's Hardware: <https://www.tomshardware.com/tech-industry/artificial-intelligence/typesafe-ais-jev-offers-an-alternative-to-llms-makes-193x-faster-and-445x-cheaper>
- Latent Space 팟캐스트: <https://www.latent.space/p/jev>
- Latent Space AINews: <https://www.latent.space/p/ainews-jev-a-system-one-model-that>

**Jev 독립 벤치마크**:
- WotAI: <https://wotai.co/blog/typesafe-jev-vs-claude-haiku-tested>
- AY Automate: <https://www.ayautomate.com/blog/jev-vs-llm-benchmark>
- Aman Kumar: <https://amankumar.ai/blogs/jev-measured>
- DataSci Ocean: <https://datasciocean.com/en/ai-concept/jev-overview/>
- TrueStandard: <https://truestandard.ai/blog/jev-accuracy-tested>
- Aitejiu: <https://dev.to/aitejiu/benchmarking-jev>
- LargitData: <https://www.largitdata.com/en/blog/jev-system-one-model-open-source-benchmark/>
- OpenJev: <https://huggingface.co/openjev/openjev>
- JevBench v1.2.2: <https://benchmarkheaven.com/jev-models/v1>
- Quicqdev: <https://quicqdev.github.io/Jev-vs-ML/>
- MrJev / AbdelStark 리뷰: <https://mrjev.com/projects/abdelstark-jev-benchmarks/>
- Jev Agent 벤치마크: <https://jev-agent.com/benchmarks>

**Jev 비평 / 한계**:
- Reticle: <https://www.reticle.sh/blog/what-jev-cannot-do>
- SystemOneModels: <https://systemonemodels.org/guides/jev-architecture/>
- LearnJev 환각 없음: <https://learnjev.com/concepts/cannot-hallucinate>
- LearnJev 보정: <https://learnjev.com/concepts/calibration>
- LearnJev RLCD: <https://learnjev.com/concepts/rlcd>
- Jev NovCog Prior Art: <https://jev.novcog.us.com/prior-art>
- Jev NovCog Evals: <https://jev.novcog.us.com/the-evals>
- agenccy 0% 환각: <https://agenccy.ai/news/jevs-0-percent-hallucination-sits-beside-a-678-percent-accuracy-score/>
- Versely 0 환각: <https://www.versely.studio/blog/jev-zero-hallucinations-means-out-of-schema>
- Maximem 의사결정 이음새: <https://www.maximem.ai/blog/how-to-use-jev-in-your-ai-agent-a-map-of-decision-seams>
- KevinYouu 기술 해체: <https://www.kevnu.com/en/posts/typesafe-jev-technical-deconstruction-non-autoregressive-decision-primitives-rlcd-and-local-open-source-implementation>

**Jev 학술 / RLCD 맥락**:
- Tao et al. — Rewarding Doubt (arXiv 2503.02623): <https://arxiv.org/html/2503.02623v2>
- Stangel et al. — RLCR (arXiv 2507.16806): <https://arxiv.org/html/2507.16806v2>
- Tan et al. — 보상 함수 효과 (arXiv 2607.04332): <https://arxiv.org/pdf/2607.04332>
- ACL Anthology 2026: <https://aclanthology.org/2026.findings-acl.610/>
- anthonym21/eve-rlcd Qwen3-0.6B-RLCD: <https://huggingface.co/anthonym21/qwen3-0.6b-rlcd-decision>

**Laya 벤더 + 논문**:
- <https://laya.convaiinnovations.com/>
- <https://huggingface.co/convaiinnovations/laya>
- <https://huggingface.co/convaiinnovations/laya-multilingual>
- <https://huggingface.co/convaiinnovations/laya-typed-decisions>
- <https://pypi.org/project/laya/0.3.7/>
- <https://github.com/NandhaKishorM/laya>
- 우선권 주장 (dev.to): <https://dev.to/nandakishor_m_6cc0adfde9f/i-built-non-autoregressive-decision-models-a-year-ago-then-a-frontier-lab-called-it-a-18me>

**Laya 독립 벤치마크**:
- eesel AI 리뷰: <https://www.eesel.ai/blog/laya-ai-review>
- Anth.us Jev vs Laya: <https://anth.us/blog/jev-vs-laya/>
- rlresearch.ai 분석: <https://www.rlresearch.ai/blog/laya-vs-jev/>
- Jev News Laya Open Weights: <https://jevainews.com/news/laya-open-weights/>
- AI Weekly Convai ships Laya: <https://aiweekly.co/alerts/convai-ships-laya-a-421m-modernbert-decision-model-apache-20>
- HF discussion #7: <https://huggingface.co/convaiinnovations/laya/discussions/7>
- kaimaia 포루투갈/스페인 파인튜닝: <https://huggingface.co/kaimaia/laya-pt-es-typed>

**Hacker News**:
- <https://news.ycombinator.com/item?id=49745752>
- <https://news.ycombinator.com/item?id=49765348>
- <https://news.ycombinator.com/item?id=49767192>
- <https://news.ycombinator.com/item?id=49770857>
- <https://news.ycombinator.com/item?id=49800574>
- <https://news.ycombinator.com/item?id=49802161>