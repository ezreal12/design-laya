# Laya — 오픈소스 결정 모델 Raw Research

**Date**: 2026-09-23
**범위**: 오픈소스 사용 사례, 자체 호스팅, Jev vs Laya 비교, 저자 이력

---

## 1. 모델 개요

| 항목 | 값 | 출처 |
|---|---|---|
| 제작 | Convai Innovations (CEO: Nandakishor M) | <https://laya.convaiinnovations.com/> |
| 라이선스 | Apache 2.0 | <https://huggingface.co/convaiinnovations/laya> |
| 초기 출시 | 2026-09-18 (영어 + 타입화 결정), 2026-09-19 (다국어) | <https://systemonemodels.org/models/laya/> |
| 패밀리 | HF hub 단일 리포 3 체크포인트 | <https://huggingface.co/convaiinnovations/laya> |
| 아키텍처 | ModernBERT-large (395M) + 커스텀 결정 헤드 (2 트랜스포머 레이어 + 옵션-마커 스코어러 + act/escalate 헤드) = 421M 합계; 다국어는 mmBERT-base (322M) | <https://huggingface.co/convaiinnovations/laya> |
| 질문 프리미티브 | `choice` (라벨), `score` (서수), `noul` (보정된 P(true)) | <https://pypi.org/project/laya/0.3.5/> |
| 학습 | RLCD (Reinforcement Learning for Calibrated Decisions), strictly proper scoring rules (log + spherical + ranked probability score) | <https://huggingface.co/convaiinnovations/laya-typed-decisions> |

## 2. 프로덕션 / 파일럿 배포 (문서화된 것)

**저자 발표 엔터프라이즈 워크플로우** (<https://laya.convaiinnovations.com/>):

| 워크플로우 | 보고 정확도 | 보고 ECE |
|---|---|---|
| 이메일 스팸 필터링 (Enron) | 0.993 | 0.013 |
| 피싱 탐지 | 0.980 | 0.012 |
| LLM 가드레일 / 탈옥 (held-out ToxicChat) | 0.755–0.762 (50% selective coverage 시 0.931) | — |
| RAG 패지 관련성 | 0.657 | — |
| 지원 티켓 큐 라우팅 (10-way) | 0.522 | — |
| 인텐트 & 고객 라우팅 (HF 카드) | 0.991 | 0.009 |
| 중재 & 콘텐츠 안전 (HF 카드) | 0.967 | 0.061 |
| 추론 / 사실 검증 (HF 카드) | 0.883 | 0.054 |
| 이메일 분류 & 피싱 (HF 카드) | 0.732 | 0.017 |

**제3자 파일럿 / 프로덕션 보고:**

- **Anthus / Anth.us** (<https://anth.us/blog/jev-vs-laya/>, 2026-09-21): 140-라벨 동일 태스크 테스트 인적 피드백. 결과: "On that test Jev came out ahead, 87% accuracy to Laya's 80%." Laya fine-tuned: 0.896 accuracy at 140 labels. 결정: 피드백 레이어 + 두 엔진 중 하나 선택
- **Astgl / James Cruce** (<https://astgl.com/p/local-laya-vs-hosted-jev-typed-decisions>, 2026-09-22): Mac Studio M3 Ultra 256 GB unified memory. `convaiinnovations/laya-typed-decisions`로 모델 라우팅용 deterministic router 교체. held-out replay: deterministic 33/40 (82.5%) → Laya 37/40 (92.5%). Latency p95: 143 ms cold, busy 467 ms (300 ms timeout 초과)
- **eesel AI** (<https://www.eesel.ai/blog/laya-ai-review>): 지원 자동화 컨텍스트 사용. confidence-gating이 프로덕션 가치 있음을 강조
- **System One Models** (<https://systemonemodels.org/models/laya/>): Python eval/guardrails 라이브러리 통합 사양 — "Jev-style decision models instead of an LLM judge"

⚠️ **주의**: 공개된, 이름 있는 제3자 상업용 Laya 프로덕션 배포는 식별되지 않음. 모든 프로덕션 주장은 Convai 자체 발표 또는 소규모/중규모 데이터셋에 대한 독립 테스트. TypeSafe Master Customer Agreement section 2.3(f)가 Jev 벤치마크 공개 금지 (출처: <https://jevainews.com/news/laya-open-weights/>)

## 3. Jev vs Laya 직접 비교

### 저자 발표 (Convai) — Jev 수치는 제3자 출처 인용

| 벤치마크 / 메트릭 | TypeSafe Jev 1.13.0 | Laya (routed) | 출처 |
|---|---|---|---|
| typed-decisions (2,000 decisions) | 0.727 | **0.766** | <https://huggingface.co/convaiinnovations/laya> |
| AG News (4 labels) | 0.910 | **0.950** | 같은 곳 |
| DAIR Emotion (6 labels) | 0.480 (Brier 0.846) | **0.595** | 같은 곳 |
| Banking77 (72 vs 77 labels) | **0.870** | 0.425 | 같은 곳 |
| ECE (낮을수록 좋음) | 0.246 | **0.081** (temperature 보정 후) | 같은 곳 |
| p50 latency, 1 질문 | 236–276 ms | **32.8 ms** (T4) | 같은 곳 |
| 사용 가능 언어 (>3× random) | 공개 벤치마크 없음 | 45/51 | 같은 곳 |
| 비용 / 1M 토큰 | $0.042 | **$0.00** 자체 호스팅 | 같은 곳 |
| 가중치 | 폐쇄 API | Apache 2.0 | 같은 곳 |

**저자 주의** (<https://huggingface.co/convaiinnovations/laya/commit/b16fcf72795ff6027e3392f3986d5965186a16f9>): "Jev figures are third-party published, **never measured here** (no TypeSafe API access); sample sizes and prompts differ"

### 독립 벤치마크

| 벤치마커 | 테스트 설정 | Jev | Laya | 출처 |
|---|---|---|---|---|
| **Luni** (RTX 5090) | Phishing (2,000 emails) | 0.626 acc | raw 0.505, Platt-cal 0.611 | <https://huggingface.co/datasets/Luni/laya-jev-benchmark> |
| Luni | typed-decisions 400 cases | 0.727 (published) | fine-tuned **0.767**, base 0.360 | 같은 곳 |
| Luni | Cold load | — | 14.9 s | 같은 곳 |
| **Anth.us** (140-label) | Held-out 600 | 0.870 | 0.802 (base), 0.896 (fine-tuned) | <https://anth.us/blog/jev-vs-laya/> |
| **JevBench v1.3.0** (52 systems) | 534 decisions | rank #1, score 74.4, 0.65 s | rank #33, score 54.4, 0.79 s raw / 1.72 s adjusted | <https://thejevai.com/jev-vs-laya> |
| JevBench | Hard-tier accuracy | 74.1% | 34.1% | 같은 곳 |
| JevBench | Intelligence subscore | 85.7% | 45.8% | 같은 곳 |
| JevBench | Calibration subscore | 82.7% | 62.5% | 같은 곳 |
| JevBench v1.2.2 | Mixed decision suite | Jev 75.3 | Laya 70.1 | <https://jevainews.com/news/laya-open-weights/> |

### Latency 별도 측정

| 출처 | 하드웨어 | Laya | Jev | 판정 |
|---|---|---|---|---|
| Convai (Tesla T4, fp16) | T4 | 32.8 ms p50 (1q) / 72.3 ms (10q 배치) / 156 ms (10q) / 721 ms (50q) | 236–276 ms (인용) / ~1500 ms serial | Laya 7.8× 빠름 |
| Luni (RTX 5090, fp16) | 5090 | 10.7 ms (1q) / 42.6 ms (10q) / 246 ms (50q) | 239 ms | Laya 22× 빠름 |
| Luni | 5090 | Cold 14.9 s | — | 둘 다 cold에서 느림 |
| Anth.us (M1 Max, busy) | M1 Max | 18 ms (1q) / 75–82 ms (8q) / 102–106 ms (12q) | — | Laya ~8 ms per added question |
| JevBench (CPU) | CPU | 193–464 ms / 0.79 s raw | 0.65 s median | CPU only에서 Jev 승 |
| Astgl (M3 Ultra, busy) | M3 Ultra | 143 ms p95 cold / 467 ms p95 busy | — | p95 300 ms timeout 초과 |

## 4. 자체 호스팅 패턴

### PyPI (정식 설치)
- 패키지: [`laya`](https://pypi.org/project/laya/) — 작성자: Convai Innovations, Apache-2.0, Python ≥3.10
- 출시 이후 출시된 버전: 0.1.0 (2026-09-18), 0.1.2, ..., 0.3.5, 0.3.7
- 0.3.7 하이라이트: 10× 빠른 로딩 (22 s → 2 s on CPU, 비트 동일 답), 비영어 라틴 라우팅 개선, **Jev 호환 HTTP 서버** (`pip install "laya[serve]"` + `laya-serve`가 `POST /v1/systemone` 지원, 따라서 TypeSafe 클라이언트가 baseUrl 변경만으로 작동), Router preload 기본값, hooks, 엣지 케이스 처리
- 동반 패키지: [`laya-cli` v0.2.1](https://pypi.org/project/laya-cli/) — 사람용 Rich 테이블 출력, AI 에이전트용 JSON; resident 데몬 모드 (`laya-cli serve`)는 모델 상주 유지로 10–35s `laya.load()` 반복 호출 스킵
- `docs/docker.md`에 Docker 빠른 시작

### Hugging Face
- 허브: [convaiinnovations/laya](https://huggingface.co/convaiinnovations/laya) — 3 서브폴더 모두 번들; `allow_patterns`로 요청된 서브폴더만 다운로드 (~808 MB 영어, ~647 MB 다국어)
- 서브 체크포인트: `convaiinnovations/laya-typed-decisions`, `convaiinnovations/laya-multilingual`
- 데모 Space: [convaiinnovations/laya-demo](https://huggingface.co/spaces/convaiinnovations/laya-demo) — ZeroGPU Gradio

### 모바일 / 엣지 (커뮤니티)
- **LiteRT (Android)** — [litert-community/laya-LiteRT](https://huggingface.co/litert-community/laya-LiteRT): `.tflite` 그래프로 변환 (영어 + 다국어), per-static-window. 라이선스: laya + 영어 ModernBERT-large는 Apache-2.0; mmBERT-base는 MIT. mlboydaisuke가 변환. 게시자 fp32 출력 대비 3e-5 이내 확률 검증
- **ONNX / Node.js / TypeScript** — [receptron/laya-onnx](https://huggingface.co/receptron/laya-onnx): `@receptron/laya`용 ModernBERT-large + Laya 결정 헤드의 ONNX export; 가중치는 Apache-2.0 유지; export 코드는 [github.com/receptron/laya](https://github.com/receptron/laya)에서 MIT
- **Apple Silicon / MLX** — [laya-ai.com](https://laya-ai.com/) 및 [eesel 리뷰](https://www.eesel.ai/blog/laya-ai-review)에서 언급된 커뮤니티 프로젝트; 공식 아님

### 파인튜닝
- **Kaggle 2×T4 노트북**: `laya_finetune_typed_decisions_2xT4_kaggle.ipynb` — 무료 GPU에서 약 4시간에 커스텀 System 1 모델 학습
- 0.3.7 수정: held-out slice에 calibration 피팅 (학습 아님) per #186
- 파인튜닝 노트북 + RL + 정적 목표

### Ollama / vLLM / llama.cpp / TGI 비고
- 공식 Ollama Modelfile, vLLM config, llama.cpp GGUF, Hugging Face TGI config는 검색에서 발견되지 않음. 자체 호스팅은 현재 **laya SDK / Hugging Face Transformers / ONNX Runtime / LiteRT / 커뮤니티 MLX**로 한정. 직접 llama.cpp/vLLM 지원은 아직 출판되지 않은 GGUF/ONNX 변환 작업 필요. PyPI 0.3.7 릴리스는 Jev 호환 HTTP 서버 (`laya-serve`, `POST /v1/systemone`)를 추가 — TypeSafe 호스팅 엔드포인트의 가장 쉬운 드롭인 대체

## 5. GitHub 포크 / Laya 사용 프로젝트

| 프로젝트 | URL | 설명 |
|---|---|---|
| 메인 리포 | <https://github.com/NandhaKishorM/laya> | SDK, Router, 재현 가능 벤치마크, Docker 빠른 시작. Apache-2.0. ~18,991 stars / 1,617 forks / 110 open issues |
| ONNX/Node SDK | <https://github.com/receptron/laya> | ONNX export 코드 (MIT); 가중치는 Apache-2.0 유지 |
| LiteRT 변환 | litert-community/laya-LiteRT (HF) | Android용 static-window TFLite |
| 브라우저 런타임 (커뮤니티) | cklxx/laya-browser | air-gapped 브라우저 스택용 커뮤니티 Jev 호환 헤드 |
| CLI 데몬 | laya-cli v0.2.1 (PyPI) | 선택적 resident 데몬을 갖춘 Rich/JSON CLI |
| Eval 라이브러리 | systemonemodels.org (Python lib "Kev or Laya locally on a Mac" 사용) | Jev via TypeSafe/Vercel 또는 로컬 Laya 호출하는 에이전트 추적 eval/guardrails 라이브러리 |
| 분류기 파이프라인 | pexels-cli → laya-cli | laya-cli의 원래 사용 사례: 82 후보 스트림 → 점수 + 필터 |

⚠️ **주의**: HF 다운로드/좋아요 메트릭은 직접 추출되지 않음 (HF 모델 카드 페이지는 모델 크기 "0.4B params" 표시하지만 다운로드 카운트 없음). PyPI 통계도 가져오지 않음. GitHub 리포의 stars/forks는 2026-09-21 기준 ~7.9 k / 667 (<https://jevmodel.org/what-is-laya/> 스냅샷)에서 가장 최근 GitHub 리포 메타데이터 스냅샷에서 ~18,991 / 1,617까지 — 바이럴 출시의 전형적 급성장

## 6. 저자 이력 (Nandakishor M)

| 일자 | 작업 | 출처 |
|---|---|---|
| 이전 리포 (148–4 ★ 범위) | NandhaKishorM/Deep-Virtual-Try-On (148 ★), AI-Quadruped-Robot-For-Agriculture (19 ★), labelReader (14 ★), election (9 ★), nadicode (4 ★), quantum_reflection (4 ★) | <https://github.com/NandhaKishorM> |
| **2025-03-30** | arXiv:2503.23303 — **SalesRLAgent: A Reinforcement Learning Approach for Real-Time Sales Conversion Prediction and Optimization** (단일 저자: M Nandakishor, Deepmost Innovations, [email-redacted]). PPO + Azure OpenAI 임베딩 + 메타학습. 96.7% 정확도, 85 ms 추론 vs 3,450 ms GPT-4. <https://arxiv.org/abs/2503.23303> / <https://huggingface.co/papers/2503.23303> | arXiv abstract |
| 2025-03-30 | HF 오픈 가중치 `DeepMostInnovations/sales-conversion-model-reinf-learning`; 오픈 데이터셋 `saas-sales-conversations`; PyPI 패키지; r/LocalLLaMA 포스트 | <https://huggingface.co/DeepMostInnovations/sales-conversion-model-reinf-learning> |
| 2025-05-24 | LinkedIn 발표 "Sales Conversion Prediction From Conversations" 1052-dim state vector, PPO, 200K GPU timesteps, 85 ms 추론 | <https://www.linkedin.com/posts/nandakishorpilicode_sales-conversion-prediction-from-conversations-activity-7332093478606200834-3KX0> |
| **2025-09-23** | arXiv:2510.01237 — **Confidence-Aware Routing for Large Language Model Reliability Enhancement: A Multi-Signal Approach to Pre-Generation Hallucination Mitigation** (단일 저자: Nandakishor M). 3 신호: 시맨틱 alignment, 내부 수렴, 학습된 신뢰도 → 4-way 라우팅 (local / RAG / larger / human). F1 0.61 → 0.82, 환각 탐지 0.42 → 0.74, 40% 비용 감소. **주의**: 학습 목표는 *지도 학습*, RL 아님 — 저자의 회고적 프레이밍이 RL 결정 프레임워크로 만드는데, <https://www.rlresearch.ai/blog/laya-vs-jev/> 리뷰가 불일치로 플래그. <https://arxiv.org/abs/2510.01237> | arXiv abstract |
| 2026-09-15 | TypeSafe AI가 **Jev** 출시 (공동 창업자: Diogo Almeida, ChatGPT 공동 발명자). $0.042/1M tokens, ~150 ms latency, 오픈 가중치/논문 없음 | <https://pithwire.com/en/articles/i-built-non-autoregressive-decision-models-with-rl-a-year-ag/> |
| 2026-09-18 | **Laya v0.1.0** 공개 (HF, PyPI, GH); 영어 + 타입화 결정 체크포인트 | <https://pypi.org/project/laya/> |
| 2026-09-18 | Dev.to "I Built Non-Autoregressive Decision Models a Year Ago" 포스트, 우선권 주장 선언 | <https://dev.to/nandakishor_m_6cc0adfde9f/i-built-non-autoregressive-decision-models-a-year-ago-then-a-frontier-lab-called-it-a-18me> |
| 2026-09-19 | laya-multilingual (322M) 출시; laya.convaiinnovations.com 발표 | <https://laya.convaiinnovations.com/> |
| 2026-09-19 | Hacker News 스레드 (<https://news.ycombinator.com/item?id=49765348>) + 다수 기술 보도 (AI Weekly, TechAIWire, eesel AI, GadgetPilipinas 등) | |
| 2026-09-19–22 | 3개 독립 벤치마크 공개: Luni, Anth.us, JevBench v1.2.2/v1.3.0 | 위 링크 |

## 7. 오픈소스 vs 독점 결정 모델 채택 매트릭스

| 차원 | Laya (Convai Innovations, Apache 2.0) | Jev (TypeSafe AI, 폐쇄) |
|---|---|---|
| 가중치 | HF에서 Apache 2.0 safetensors | 폐쇄 API만 |
| 배포 | 자체 호스팅 (GPU/CPU/MPS/엣지) | 호스팅 TypeSafe API, 64k ctx, 파인튜닝 불가 |
| 학습 데이터 | 실제 인간 주석, TD(λ=1.0) | 공개 안 됨 |
| 아키텍처 | ModernBERT-large 인코더 + 커스텀 결정 헤드 (421M) | 미공개; RLCD (proper scoring rule reward)로 역엔지니어링 |
| Latency | 32.8 ms p50 (T4, 단일) / 7.2 ms/q 배치 / 156 ms (10q) | 150–276 ms 인용; 0.65 s 중앙값 (JevBench) |
| 비용 | 자체 호스팅 $0 | $0.042/1M tokens |
| 언어 | 100+ (45/51 3× random 이상); 다국어 체크포인트 322M mmBERT-base | 공개 안 됨 |
| 컨텍스트 | 512 (en) / 1024 기본 / 최대 8192 (다국어) | 요청당 64k |
| Calibration (베) | 0.081 (temperature 후) | 0.246 인용 (typed-decisions에서 0.144) |
| Zero-shot 타입화 결정 | 0.362 (chance에 가까움) | 0.727 |
| 파인튜닝 타입화 결정 | **0.766** (0.735 teacher ceiling 능가) | 0.727 |
| Banking77 (고카디널리티) | 0.425 (77 labels, 기본 head budget) | **0.870** (72 labels) |
| Hard-tier (JevBench v1.3.0, CPU) | 34.1% | **74.1%** |
| 독립 벤치마크 (JevBench) | rank #33, score 54.4 | rank #1, score 74.4 |
| 파인튜닝 | 가능 (Kaggle 2×T4 노트북 + 커스텀 데이터) | 고객 파인튜닝 불가 (TypeSafe 정책) |
| 에어갭 / 온프레미스 | 가능 (HIPAA/GDPR 준수) | 불가 (egress 필요) |
| 다국어 라우팅 내장 | 예 (Unicode 스크립트 감지, <1 ms) | 공개 벤치마크 없음 |
| 성숙도 | 0.3.7 (출시 5일 후, ~10× 빠른 로딩, v0.3.7의 Jev 호환 HTTP 서버) | 1.13.0 (출시 시점에 3일 선배) |
| GitHub stars (피크 검색 스냅샷) | ~19 k / 1.6 k forks / 110 issues | n/a (폐쇄) |
| 저자 arXiv 이력 | 2 이전 논문 (2025-03, 2025-09) + laya 엔지니어링 | 공개 기술 논문 없음 |
| 해킹 가능 / 검사 가능 | 예 (가중치, RL 학습 스크립트 on `research` branch, Kaggle 노트북) | 아니오 |

## 8. 실용 권장 (증거 기반)

- **Laya 선택 시기**: Apache-2.0 가중치 on disk, 에어갭 추론, 즉시 사용 가능한 다국어 라우팅, 상용 GPU에서 50ms 미만 latency, 파인튜닝 제어, 배치 비용 절감이 필요할 때
- **Jev 선택 시기**: 레이블 없이 즉시 zero-shot 결정, 매우 큰 옵션 세트 (>20, 최대 255), 64k 토큰 긴 문서, GPU 운영 없는 관리형 엔드포인트, 또는 게시된 zero-shot 수치를 기본 체크포인트 + 파인튜닝보다 신뢰할 때
- **하이브리드** (Astgl 권장, <https://astgl.com/p/local-laya-vs-hosted-jev-typed-decisions>): Laya 온프레미스 저렴 분기; Laya 신뢰도가 낮거나 옵션 세트가 클 때 Jev 또는 더 큰 LLM. `confidence ≥ 0.85` 신뢰도 게이팅이 프로덕션 패턴
- **하지 말 것**: 0.766을 zero-shot으로 취급하지. — 그건 fine-tuned `laya-typed-decisions` 체크포인트만. 기본 체크포인트는 typed-decisions 세트에서 chance에 가까움
- **기대하지 말 것**: Ollama/vLLM/llama.cpp/TGI 지원 아직 — 자체 호스팅 경로는 `laya` SDK + Transformers + ONNX Runtime + 커뮤니티 LiteRT/MLX, 또는 새 `laya-serve` Jev 호환 HTTP 엔드포인트

## 9. 출처 노트

저자 발표 비교는 일방적: "Jev figures are third-party published, **never measured here**" (<https://huggingface.co/convaiinnovations/laya/commit/b16fcf72795ff6027e3392f3986d5965186a16f9>). 가장 신뢰할 수 있는 독립 직접 비교 ([Luni](https://huggingface.co/datasets/Luni/laya-jev-benchmark), [Anth.us](https://anth.us/blog/jev-vs-laya/), [JevBench v1.3.0](https://thejevai.com/jev-vs-laya))는 일반적으로 광범위한 태스크에서 Jev가 앞서고 자체 워크플로우 세트에서 Laya가 경쟁력 있음을 보여줌; Laya는 latency, 비용, 언어 커버리지, 소유권에서 승리; Jev는 zero-shot, 긴 컨텍스트, 고카디널리티, 큰 결정 폭에서 승리. TypeSafe는 기술 논문을 공개하지 않았고 우선권 주장에 응답하지 않음 (<https://tonybai.com/2026/09/20/jev-laya-non-autoregressive-decision-model-priority-dispute/>).