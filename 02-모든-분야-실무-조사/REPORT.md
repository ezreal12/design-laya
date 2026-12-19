# Jev & Laya — 모든 분야 실무 활용 종합 보고서

**조사 일자**: 2026-09-23
**조사 범위**: Laya (오픈소스 결정 모델) 및 Jev (TypeSafe AI 폐쇄 모델)의 모든 분야 실무 활용 사례
**조사 방법**: 8개 병렬 서브에이전트 (librarian) — 고객지원, 개발자 도구, 핀테크, 헬스케어, MCP 통합, Laya 비교, 벤치마크/한계, 한국어 사례
**백업 파일**:
- `raw/jev-fields-raw.md` (5 분야 — 고객지원/개발자/핀테크/헬스케어/MCP)
- `raw/laya-oss-raw.md` (오픈소스 사용 사례 + 비교)
- `raw/benchmarks-limits-raw.md` (벤치마크 + 비평 + 한계)
- `raw/korean-cases-raw.md` (한국어 실무 사례 30건)

---

## 핵심 결론 (TL;DR)

| 항목 | Jev (TypeSafe AI) | Laya (Convai Innovations) |
|---|---|---|
| 카테고리 | System One 결정 모델 | System 1 결정 모델 (오픈소스) |
| 출시 | 2026-09-15 | 2026-09-18 |
| 라이선스 | 폐쇄 API | Apache 2.0 |
| 가격 | $0.042 / 1M 입력 토큰 | $0 (자체 호스팅) |
| 가중치 | 미공개 | 공개 (Hugging Face) |
| 아키텍처 | 미공개 (변환기 + RLCD 추정) | ModernBERT-large (395M) + 결정 헤드 (421M 합계) |
| Latency | 70-500 ms (평균 ~150 ms) | **32.8 ms p50** (T4, 1 질문) |
| 컨텍스트 | ~32K-64K 토큰 | 512 (EN) / 1024 (다국어) |
| 언어 | 영어 중심, 다국어 미공개 벤치마크 | **100+ 언어, 다국어 체크포인트 322M** |
| 채택 | Vercel, Cloudflare, OpenRouter, LangChain, Pydantic AI | 자체 호스팅, Apache 2.0 |
| 한국어 | 측정 안됨, 영어 학습 | **한국어 MASSIVE intent 0.490** (다국어) |

---

## 1. 분야별 실무 활용 사례

### 1.1 고객지원 (Customer Support)

#### 이름 있는 프로덕션 고객

| 회사 | 사용 사례 | 출처 | 핵심 메트릭 |
|---|---|---|---|
| **Vercel** (CEO 자체 확인) | 자사 평가/분류 | <https://vercel.com/changelog/typesafe-ai-jev-now-available-on-ai-gateway> | 18× p95 빠름, 출시 24시간 내 유료 팀의 13% 채택 |
| **Nym** (Ian T. Butler) | 7개 안전 분류기 교체 (Gemini 3.1 Flash Lite 대체) | <https://usenym.com/technical-blog/rebuilding-our-agent-with-jev> | 4.1-5.7× latency 단축, 36% 생성 비용 절감, 43% LLM 호출 감소 |
| **eesel** 파일럿 (익명 컨슈머 굿즈 브랜드) | 헬프데스크 triage | <https://www.eesel.ai/blog/typesafe-jev-review> | **93% triage 정확도, 100% 스팸 (0 오탐), n=284 chats** |
| **elvex** | 2,000 expense reports | <https://www.elvex.com/blog/early-experimentation-using-jev-to-rethink-harness-ux> | 21초 / $0.05, **75% 비용 절감**, 38% 잘못된 제안 감소 |
| **Browserbase** (Kyle Jeong) | 브라우저 사용 에이전트 | <https://www.clixlogix.com/jev-ai-decision-model-guide-building-ai-agents/>> | |

#### TypeSafe 자체 워크플로우 벤치마크

| Workflow | Agreement | Cost/case | Time/case |
|---|---|---|---|
| Security incidents | 61.7% | $0.0001 | 0.3 s |
| Agent-trace observability | 71.6% | $0.0003 | 0.5 s |
| Invoice processing | 61.8% | $0.0011 | 0.5 s |
| **Customer service** | **76.0%** | **$0.0001** | **0.4 s** |

#### 사용 사례 카테고리 (문서화됨)

1. **티켓 라우팅**: 5-옵션 Choice + Score 심각도 + Noul 이탈위험 — 단일 호출 (<https://www.jev-agent.com/use-cases/support-ticket-triage>)
2. **긴급도 분류**: `"Help! My payouts have been failing for 3 days"` → `is_urgent` noul=0.95
3. **환불 감지**: `refund_requested` noul=0.99, `policy_supports_refund` noul=0.98
4. **에스컬레이션 로직**: 의도 + 좌절 + 정책 커버 + 사람 요청 — 신뢰도 임계값은 결과가 아닌 결과의 결과에 비례 (<https://www.maximem.ai/blog/how-to-use-jev-in-your-ai-agent-a-map-of-decision-seams>)
5. **인텐트 분류 (77 클래스 뱅킹)**: 79.0% (vs Terra 83.9%, Luna 86.2%) — 7-클래스로 줄이면 동급
6. **챗봇 의사결정**: 4-way Choice (accountLookup/supportModel/policyModel/human)
7. **감정 분류**: 5-단계 Score (Hostile/Negative/Neutral/Positive/Enthusiastic)
8. **VoC / 서베이 분석**: Choice 카테고리 + Score 심각도
9. **스팸/어뷰즈**: **Enron 19,500 이메일 98.3% zero-shot**, 99.6% @ 신뢰도 0.9+
10. **리스크/사기 점수**: Account risk Score + escalate Noul

#### 부정 발견
- **Stripe, Shopify, Zendesk, Intercom, Drift → 자체 발표 0건**
- TypeSafe "공개된 프로덕션 고객 없음" (<https://mlllm.io/articles/3236-typesafe-ai-exits-stealth-with-jev-...>)

---

### 1.2 개발자 도구 (Developer Tooling)

#### CI / Pre-commit 게이트
- **git-jev** (<https://crates.io/crates/git-jev>): Rust 정적 바이너리, 80ms p50 latency, 비밀/프롬프트 인젝션/파괴적 명령 탐지
- **pi-jev** (<https://pi.dev/packages/pi-jev>): Pi 코딩 에이전트 서브에이전트 gate 파라미터, 확률 ≥0.70 통과

#### 코드 리뷰
- **Jev Review** (<https://mrjev.com/projects/devagrawal09-jev-review>): Dev Agrawal의 Git diff/코드베이스 검토. **Jev만 사용, LLM 호출 없음**
- **DRS** (<https://stacktoheap.com/blog/2026/09/18/jev-doesnt-write-review-comments/>, 2026-09-18): 19 엔지니어링 차원, 1-10 Score, 잠재적 약점 선택
- **Patrick Desjardins** (<https://patrickdesjardins.com/blog/typesafe-ai-jev-running-370-text-rules-under-2-seconds>, 2026-09-17): **370 규칙 / 11 파일 유형 / 2초 미만**, VS Code/Cursor 확장

#### 에이전트 오케스트레이션 / 라우팅
- **Claude Code, Codex, Cursor** 모두 기본 classifier에 Jev 사용 가능 (<https://learnjev.com/tutorials/agent-harness>)
- **LangChain `TypeSafeClassifier`** (<https://blog.redlinesoft.net/posts/building-a-harness-with-jev/>, 2026-09-20): `ModelRouterMiddleware`, `AutoModeMiddleware`
- **Pi 코딩 에이전트**: `@riposta/pi-jev` 도구 라우팅, `/jev agents <task>` 오케스트레이션
- **Jev Router**: Claude 코드/Codex turns를 모델 등급 간 라우팅 (<https://autojev.ai/jev-ecosystem>)

#### 프롬프트 인젝션 / 환각 감지
- **backnotprop.com** (<https://backnotprop.com/blog/jev-guardrails/>, 2026-09-20): 7,803 레이블 메시지 + 296 대화
  - **AUC 0.937** (curated benchmark) vs PIGuard 0.929 vs Meta Prompt Guard 2 0.870
  - 211ms 라운드트립, $0.000027/메시지
- **tanh.xyz** (<https://tanh.xyz/research-notes/jev-prompt-manipulation>, 2026-09-22): 24 합성 텍스트, 14,495 호출. strict 정책으로 56 공격 호출에서 0 잘못된 변경

#### 가드레일 / 도구 호출 게이팅 (PreToolUse)
- **jev-axi** (<https://shiftynick/jev-axi>): 44 레이블 호출, 44/44 결정 일치
- **jev-guard** (<https://leepokai/jev-guard>): Claude Code/Codex/Cursor/Gemini CLI/Pi/OpenCode 자동화
- **jevshield** (<https://pypi.org/project/jevshield>): 100ms 미만 듀얼 검증 매트릭스
- **agent-autoguard** (<https://pypi.org/project/agent-autoguard>): 6 하네스 어댑터, 5개 질문 419ms
- **jevguard-middleware** (<https://pypi.org/project/jevguard-middleware>): 5 체크포인트 (LangGraph/LangChain/OpenAI Agents/CrewAI/AutoGen)

#### MCP 서버 (8종+)
| 이름 | 도구 수 | 플랫폼 | URL |
|---|---|---|---|
| **`typesafe-mcp`** v0.5.2 | 9 read-only | Codex/Claude/Cursor/VS Code | <https://pypi.org/project/typesafe-mcp/> |
| **`jev-mcp-server`** v0.2.3 | 6, EN/중문 | Claude Code/Codex/OpenCode/pi | <https://pypi.org/project/jev-mcp-server/> |
| **`AutoJev`** (호주) | 6 presets | Claude Code/Codex/Cursor | <https://autojev.ai/mcp> |
| **`jev-agent-mcp`** | 5 | Claude Code/OpenCode | <https://glama.ai/mcp/servers/thedv91/jev-mcp/tree> |
| **`jev-mcp`** (Brainwires) | 6 + hooks | Claude Code plugin | <https://glama.ai/mcp/servers/Brainwires/jev-mcp> |
| **`jev-mcp`** (burnigtm) | 6 | Cursor/Codex/Claude Code/Amp | <https://glama.ai/mcp/servers/burnigtm/jev-mcp> |
| **`jev-eval-mcp`** (BYK) | 3 (임계값 스윕) | Claude Code/OpenCode | <https://glama.ai/mcp/servers/BYK/jev-mcp> |
| **`jev-antigravity-mcp`** | 4 | Antigravity 2.0/Claude Code/Cursor | <https://glama.ai/mcp/servers/altregubov/jev-antigravity-mcp/tree> |

#### Cursor 플러그인
- **cursor-jev** (<https://glama.ai/mcp/servers/mywwave/cursor-jev/tree>): hooks at Task/Write/Read/prompt/shell/ready, **~100ms per judgment**

#### 정적 분석기 (Jev 자체 가드레일 SAST)
- **jevg** (<https://pypi.org/project/jevg>): 7 규칙 (JG001-JG007), 예: "Jev guardrail이 설정된 신뢰도 임계값 없이 액션을 게이팅"

---

### 1.3 핀테크 / 규제

#### 헤드라인 — 공개된 핀테크 고객 0건

> "No public customer list yet ... prototype, measure on your own data" (ZipLyne 2026-09-16)
> "Your product still needs human review for high-stakes outcomes: payments, medical, legal" (KuCoin 2026-09-21)

#### 사기 탐지
- **ActionBox 라이브 데모** (<https://actionbox.cloud/blog/typesafe-jev-human-review/>, 2026-09-15): 실제 API 테스트
  - $49 이중 청구 → 자동 (1.00)
  - $499 완료 + $499 대기 → 사람 검토 (정책 결정)
  - $2,500 이중 청구 → 사람 검토 (1.00, 정책 결정)
  - **4-layer 패턴**: 기계 판단 → 애플리케이션 정책 → 사람 권한 → 부수효과

#### 거래 라우팅
- **Stripe webhook 데모** (<https://dev.to/czmilo/what-is-jev-the-2026-complete-guide-to-typesafes-system-one-model-200x-faster-400x-cheaper-ai-451h>): `"Stripe webhook has been failing for 3 days"` → Choice (billing/technical/account)

#### 제재 스크리닝 (인접 맥락)
- **Fed FEDS 2025-09** (<https://www.federalreserve.gov/econres/feds/can-llms-improve-sanctions-screening-in-the-financial-system-evidence-from-a-fuzzy-matching-assessment.htm>): LLMs 92% false positive 감소, 11% 탐지 증가. **4 자릿수 느림**. **cascade 아키텍처 제안** — Jev가 정확히 들어갈 자리

#### 적용 규제 프레임워크

| 규제 | URL | 적용 |
|---|---|---|
| EU AI Act Annex III | <https://artificialintelligenceact.ai/high-high-level-summary/> | 신용평가 = 고위험 (Art. 9-15, 17, 26 의무) |
| US Treasury AI 보고서 | <https://home.treasury.gov/system/files/136/Artificial-Intelligence-in-Financial-Services.pdf> | 설명가능성 의무 |
| CFPB Circular 2022-03 | <https://www.consumerfinance.gov/compliance/circulars/circular-2022-03-adverse-action-notification-requirements-in-connection-with-credit-decisions-based-on-complex-algorithms/> | "specific and accurate reasons" 필수 |
| BIS FSI Paper 24 | <https://www.bis.org/publications/fsi-paper-24-managing-explanations-how-regulators-can-address-ai-explainability> | 설명 관리 |
| Fed FEDS 2025-09 | <https://www.federalreserve.gov/econres/feds/can-llms-improve-sanctions-screening-in-the-financial-system-evidence-from-a-fuzzy-matching-assessment.htm> | cascade 아키텍처 |
| BSI AICRIV Finanz | <https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/KI/AI-Finance_Test-Criteria.pdf> | 23 기준 |

#### 인접 OSS (Jev 미사용, 아키텍처 참조)
- <https://github.com/saralabiswal/agentic-regulated-decisioning> — L0-L9 플랫폼, `explanation` + `confidence` + `evidence` 필드 강제
- <https://github.com/SebAustin/fsi-compliance-agent>
- <https://github.com/shahidh68/langgraph-loan-triage>
- <https://github.com/rojabugade/Loan-Decision-System>

#### Jev 핀테크 적용 매트릭스

| 사용 사례 | Jev 기술 적합 | 프로덕션 증거 | 규제 준비도 |
|---|---|---|---|
| 실시간 사기 탐지 | 강함 | 없음 | 높음 (명적 없음) |
| 거래 라우팅 | 강함 | 없음 | 낮음 |
| KYC 문서 분류 | 강함 | 없음 | 중간 |
| AML 알림 점수화 | 강함 | 없음 | 높음 |
| 신용 대출 심사 | 약함 (산술) | 없음 | 매우 높음 |
| 제재 스크리닝 | 강함 | 없음 | 중간 |
| 결제 라우팅 | 강함 | 없음 | 중간 |
| 분쟁/환불 | 강함 | 라이브 데모 (합성) | 높음 |

---

### 1.4 헬스케어

#### 헤드라인
> JAMA, NEJM AI, STAT News, Healthcare IT News 보도 0건
> 이름 있는 헬스케어 고객 0건

#### 가장 강한 증거

**약국 통제물질 게이트** (<https://youtu.be/C_l8FI1oddE>, TypeSafe AI 공식 비디오)
- 아키텍처: 5-에이전트 합의 커널 + TLA+ 스펙 + 비동기 API 계약 + Rust + Jev 오라클
- **결과**: 1,080 golden rounds, 3 chaos level, 40 seeds — **zero wrong verdicts** (true rate <0.25% @ 95% CI)
- 실패 사례: 페니실린 아나필락시스 + 아목시실린 → Jev 0.54 확률로 사람 에스컬레이션 (정확)
- 성공 사례: 이소트레티노인 + 늦은 생리, 테스트 없음 → Jev "pregnancy is not ruled out" 115/120번; 사람 라벨 "escalate"

**약물 발견 검증 게이트** (<https://wpnews.pro/news/testing-jev-as-a-validation-gate-for-drug-discovery-agents>, 2026-09-19)
- 95% 임계값에서 18개 supported 중 17개 승인, 42개 unsupported 중 42개 모두 차단
- **Caveat**: "Jev could not detect molecular-structure or property errors"

**HIPAA 호환 인프라** (<https://vercel.com/changelog/typesafe-ai-jev-now-available-on-ai-gateway>, 2026-09-16)
- Zero Data Retention + No Training per-request 활성화 가능

**클레임 처리 (청구 심사)** (<https://www.onext.es/en/insights/jev-typesafe-the-model-that-decides-use-cases/>)
- 3-way: pay / deny / person
- "Jev doesn't compare quantities or dates reliably: Jev judges the cover and the arithmetic happens in code"

#### 분야별 매트릭스

| 분야 | 증거 강도 | 출처 |
|---|---|---|
| 환자 분류 (intake urgency) | 패턴만 | ZipLyne |
| 증상 분류 | 패턴만 | ZipLyne |
| 의료 기록 라우팅 | 패턴만 | ZipLyne |
| 임상 의사결정 지원 | 아키텍처만 | TypeSafe |
| 사전 인가 라우팅 | 패턴 (pay/deny/person) | Onext |
| 클레임 처리 | 벤치마크 (61.8%) | TypeSafe 자체 |
| HIPAA | ZDR 인프라 | Vercel |
| 의료 코딩 (CPT/ICD) | 약함 (Jev) | Onext |
| 방사선학 | 0 | (없음) |
| EHR 통합 (Epic/Cerner) | 0 | (없음) |
| 제약 | 라이브 데모 (합성) | TypeSafe 비디오 |
| FDA | Jev = 의료기기 아님 | FDA |

---

## 2. MCP / 에이전트 통합 생태계

### 2.1 Jev 호스팅 추론 게이트웨이 (9개)

| 호스트 | 모델 ID | 엔드포인트 |
|---|---|---|
| **TypeSafe** (공식) | `jev-latest`, `jev-1.13.0` | `POST https://api.typesafe.ai/v1/systemone` |
| **Vercel AI Gateway** | `typesafe-ai/jev` | `https://ai-gateway.vercel.sh/typesafe/v1/systemone` |
| **Cloudflare Workers AI** | `typesafe/jev` | `env.AI.run('typesafe/jev', ...)` |
| **OpenRouter** (beta) | `~typesafe/jev-latest` | `https://openrouter.ai/api/alpha/decisions` |
| **Venice** (beta) | `jev-latest` | `https://api.venice.ai/api/v1/decisions` |
| **OpenCode Zen** | `opencode/jev-latest` | `https://opencode.ai/zen/v1/systemone` |
| **Netlify AI Gateway** | 패스스루 | Netlify Functions |
| **LiteLLM proxy** | `jev-latest` | `<LITELLM_PROXY>/typesafe/v1/systemone` |
| **NanoGPT** | `nano-gpt/typesafe/jev-latest` | OpenAI 호환 |

### 2.2 프레임워크 SDK

| 프레임워크 | 패키지 |
|---|---|
| LangChain (Python) | `langchain-typesafe` (alpha 0.0.1a2) |
| Pydantic AI | `pydantic-ai[typesafe]` |
| TanStack AI | `@tanstack/ai-typesafe` |
| AI SDK 7 (Vercel) | `@ai-sdk/typesafe-ai` + `experimental_evaluate` |
| OpenAI-style Python | `jev-lite` v0.0.1 |
| LiteLLM | v1.103.0-rc+ |
| Composio | `@composio/typesafe` |
| Kedi | `kedi-typesafe` |
| TypeSafe CLI | `typesafeai-cli` v0.3.2 |

### 2.3 Laya 공식 표면

| 표면 | URL |
|---|---|
| 랜딩 | <https://laya.convaiinnovations.com/> |
| GitHub | <https://github.com/NandhaKishorM/laya> |
| PyPI | `pip install laya` |
| Hugging Face | <https://huggingface.co/convaiinnovations/laya> |
| 다국어 체크포인트 | <https://huggingface.co/convaiinnovations/laya-multilingual> |
| 타입화 결정 체크포인트 | <https://huggingface.co/convaiinnovations/laya-typed-decisions> |
| 라이브 데모 | <https://huggingface.co/spaces/convaiinnovations/laya-demo> |
| Kaggle 파인튜닝 노트북 | `laya_finetune_typed_decisions_2xT4_kaggle.ipynb` |

### 2.4 Laya MCP 서버

- **laya-mcp** (<https://pypi.org/project/laya-mcp/>): stdio Node, 10 도구, 로컬 FastAPI 사이드카
- 5-하네스 설치: `laya-mcp install` (Claude Code, OpenCode, Codex, Cursor, pi)

### 2.5 Laya Jev-호환 로컬 서버 (TypeSafe SDK 호환)

| 서버 | 백엔드 | 비고 |
|---|---|---|
| `laya-serve` v0.1.1 | Laya Python | `POST /v1/systemone` Jev 호환 |
| `jev-compatible-server` v0.1.0 | llama.cpp/GGUF or HF Transformers | 다 모델 호환 |
| `edgejev` v0.2.1 | ONNX (CPU only) | 15.6ms/q (int8) |
| `laya-mnn` v0.1.0 | MNN (Alibaba) | Apple Silicon CPU ~1.3s |

### 2.6 핵심 통합 패턴
1. **Jev vs Laya 도구 호출 표면은 의도적으로 동일** — `noul`/`choice`/`score`, 보정 확률. `laya-serve`가 Jev-형 API 노출하여 모든 TypeSafe SDK가 baseURL 스왑만으로 작동
2. **인증**: 모두 `TYPESAFE_API_KEY` (Jev) 또는 로컬 파일/`localhost:8787` (Laya)
3. **공식 Cursor 확장 또는 Windsurf 플러그인 없음** — 모두 MCP 또는 baseURL 스왑
4. **CometAPI** 명시적으로 Jev 아직 미게재
5. **Hugging Face**: Laya는 있음, Jev (TypeSafe)는 **없음**

### 2.7 10분 내 사용법
- **Jev**: <https://console.typesafe.ai> 가입 → `TYPESAFE_API_KEY` 발급 → `claude mcp add jev --env TYPESAFE_API_KEY=… -- npx -y jev-agent-mcp`
- **Laya**: `pip install laya-mcp[mcp] && laya-mcp serve` + `laya-mcp install` — API 키 0개, 자체 GPU/CPU

---

## 3. Jev vs Laya — 직접 비교

### 3.1 채택 매트릭스

| 차원 | Jev (TypeSafe AI, 폐쇄) | Laya (Convai Innovations, Apache 2.0) |
|---|---|---|
| 가중치 | 폐쇄 API | HF Apache 2.0 safetensors |
| 배포 | 호스팅 TypeSafe API, 64k ctx | 자체 호스팅 (GPU/CPU/MPS/엣지) |
| 학습 데이터 | 공개 안 됨 | 실제 인간 주석 |
| 아키텍처 | 미공개 | ModernBERT-large (395M) + 결정 헤드 (421M) |
| Latency (단일 q) | 236-276 ms | **32.8 ms** (T4) |
| 비용 | $0.042/1M 토큰 | **$0 자체 호스팅** |
| 컨텍스트 | 64k | 512 (en) / 1024+ (다국어) |
| Calibration (베 ECE) | 0.246 | **0.081** (온도 후) |
| Zero-shot 타입화 결정 | **0.727** | 0.362 (random에 가까움) |
| 파인튜닝 타입화 결정 | 0.727 (불가) | **0.766** (능가) |
| Banking77 (77 라벨) | **0.870** | 0.425 |
| Hard-tier (JevBench v1.3.0) | **74.1%** | 34.1% |
| 다국어 | 미공개 벤치마크 | **45/51 언어** |
| 한국어 (MASSIVE intent) | 미측정 | **0.490** |
| 파인튜닝 가능 | 아니오 (정책) | 예 (Kaggle 2×T4 노트북) |
| 에어갭 / 온프레미스 | 불가 (egress) | 가능 (HIPAA/GDPR) |
| GitHub stars | n/a (폐쇄) | ~19k / 1.6k forks |

### 3.2 벤더 헤드라인 vs 독립 검증

| 주장 | 벤더 | 독립 검증 |
|---|---|---|
| **Jev 193× 빠름 / 444× 저렴** | TypeSafe | **5-25×** (DataSci Ocean, AY Automate, WotAI, Aman Kumar) |
| **Jev 0% 환각** | TypeSafe | **구조적 스키마 보장**이지 정확성 아님 (versely.studio, agenccy.ai) |
| **Jev 보정됨** | TypeSafe | **데이터 세트 의존적**: CLINC150 ECE 0.02 통과, Banking77 ECE 0.09 실패 |
| **Laya Apache 2.0 421M** | Convai | 확인됨 (~19k stars) |
| **Laya 7.8× 빠름** | Convai | 확인됨 (eesel, Luni, Astgl, Jev News) |
| **Laya 0.766 typed-decisions** | Convai | **파인튜닝된 체크포인트만**, base 0.362 |

### 3.3 CJK 성능 데이터

| 메트릭 | Jev | Laya |
|---|---|---|
| 영어 우선 학습 | 예 | 예 |
| 한국어 (MASSIVE intent, routed multilingual) | 미측정 | **0.490** |
| 영어 체크포인트 → 다국어 (한국어) | n/a | **0.110 → 0.490** |
| 영어 (MASSIVE intent, routed) | 미측정 | 0.78 |
| CJE 라우팅 (Aitejiu) | KO R@1 48.9% | n/a |
| 중국어 (HF discussion #7) | 20/20 (100%) | 10/20 (50%) — regex보다 못함 |
| 영어 체크포인트 한국어 confidence | n/a | **0.941** (정확도 0.110) — 자신 있게 틀림 |
| 한국어 MASSIVE intent (라우팅) | n/a | 0.451 |

### 3.4 우선권 분쟁
- Nandakishor Mukkunnoth (Laya 저자) 2026-09-18 [dev.to 포스트](https://dev.to/nandakishor_m_6cc0adfde9f/i-built-non-autoregressive-decision-models-a-year-ago-then-a-frontier-lab-called-it-a-18me): 2025-03 arXiv:2503.23303 시퀀스 변환 궤적 논문이 Jev의 RLCD를 예상했다고 주장
- TypeSafe Almeida HN 응답: Jev는 "basically a zero-shot classifier" (부정하지 않았으나 나중에 거리를 둠)
- 독립 분석: <https://www.rlresearch.ai/blog/laya-vs-jev/>
- HN 스레드: <https://news.ycombinator.com/item?id=49765348>

---

## 4. 한국 실무 활용 사례 (30+ 출처)

### 4.1 주요 한국 보도 (10+ 매체)

| 매체 | 제목 | 날짜 | URL |
|---|---|---|---|
| **AI타임스** | "환각·타입 오류 없다"...오픈AI 출신, 의사결정 특화 AI '제브' | 2026-09-17 | <https://www.aitimes.com/news/articleView.html?idxno=215416> |
| **ZDNet Korea** | 답변 대신 선택하는 AI '제브' 돌풍 | 2026-09-21 | <https://zdnet.co.kr/view/?no=20260921143955> |
| **ZDNet Korea** (안광섭 칼럼) | Jev, 역사상 가장 빠르게 사용량이 증가한 유료 모델 | 2026-09-20 | <https://zdnet.co.kr/view/?no=20260920215302> |
| **IT조선** (이승현 칼럼) | 말하지 않는 AI Jev, 서술형 시험을 OMR로 바꾸다 | 2026-09-21 | <https://it.chosun.com/news/articleView.html?idxno=2023092170636> |
| **토큰포스트** | 제브, 텍스트 대신 확률 반환 | 2026-09-18 | <https://www.tokenpost.kr/news/ai/410536> |
| **토큰포스트** | 제브 확산, 거래 봇·온체인 도구는 실험 단계 | 2026-09-23 | <https://www.tokenpost.kr/news/ai/412700> |
| **디지털투데이** | 개발자 세계서 챗GPT 공동 개발자가 내놓은 새 AI 모델 주목 | 2026-09-19 | <https://www.digitaltoday.co.kr/news/articleView.html?idxno=701883> |
| **asiae.co.kr** | 글 한 줄 못 써도 개발자들이 열광하는 AI '제브' | 2026-09-22 | <https://www.asiae.co.kr/article/science/2026092209351373253> |
| **더퍼블릭** | "말하는 AI 넘어 판단하는 AI" | 2026-09-22 | <https://www.thepublic.kr/news/articleView.html?idxno=319704> |
| **미디어원** | 말하지 않는 AI 제브… 챗GPT와 다른 판단 전문 모델 | 2026-09-22 | <https://media1.or.kr/2026/09/silent-ai-jev-system-one-decision-model/> |

### 4.2 한국 AI 전문 매체

- **AI매터스**: 출시 보도, 채택 과대 광고 분석, 실용 가이드, 한국어 성능 명시 경고
  - <https://aimatters.co.kr/news-report/52114/>, <https://aimatters.co.kr/news-report/52669/>, <https://aimatters.co.kr/ai-tool/52674/>
- **CIO Korea**: 비용·속도 잡았지만 '결정 이유'는 설명 못 한다 — 프로덕션 준비 우려
  - <https://www.cio.com/article/4224899/>

### 4.3 한국 오픈소스 커뮤니티

| 플랫폼 | 활동 |
|---|---|
| **PyTorchKR** | 3개 장문 포스트: kev 재구현 (박정환), 리더보드/비평, 최초 소개 |
| **OKKY** | Laya 발표 스레드 |
| **PyTorchKR** | **kev 재구현**: Jev 가중치 없이 Qwen + LoRA로 결정 모델, baseURL 스왑으로 TypeSafe SDK 호환. **한국어 학습 안됨 명시** |

### 4.4 한국 엔지니어링 블로그

| 출처 | 핵심 | URL |
|---|---|---|
| **영삼넷** (2026-09-21) | 12 사용 사례, **200-500 한국어 golden-set 샘플 권장** | <https://youngsam.net/notes/jev-system-one-model-practical-guide-ideas-and-patterns> |
| **BLUEBUG'S BLOG** (2026-09-19) | 비판 분석, Jev 한국어 분류 실패 기록 | <https://k82022603.github.io/posts/jev(typesafe-ai)-완전-해설> |
| **BLUEBUG'S BLOG** (2026-09-21) | Jev as Judge: Claude Sonnet 4.6 대비 83분의 1 비용 | <https://k82022603.github.io/posts/jev를-심사위원(judge)으로-쓴다면> |
| **Digital Garden (takjakim)** (2026-09-20) | Choice/Score/Noul → 한국 대학 민원 분류 매핑 | <https://takjakim.kr/ai/chatbot-to-judgment-api-jev/> |
| **BroadChain** (2026-09-21) | 500개 이상 Jev 오픈소스 프로젝트 문서화 | <https://broadchain.info/ko/articles/pifub1> |
| **Maily** (2026-09-23) | Forbes $200M 가치 평가 확인 | <https://maily.so/dividedbyzero/posts/l1zq1wdnr5x> |
| **리틀캔들** (2026-09-19) | Vercel 엔지니어 5-18× 속도 보고 | <https://littlecandle.co.kr/board/AI/231> |
| **Promppy** (2026-09-16, 2026-09-19) | Near Here 5.7×/98%/12pp, LangChain judge | <https://www.promppy.com/item/1717252>, <https://www.promppy.com/item/1800763> |
| **뉴스벨** (2026-09-22) | LangChain judge 500/500 완벽 일치 | <https://www.newsbell.co.kr/media/article/1779553/> |
| **PithWire** (2026-09-20) | Laya 출시 한국어 요약 | <https://pithwire.com/ko/articles/i-built-non-autoregressive-decision-models-with-rl-a-year-ag/> |

### 4.5 한국 오픈소스 파생 프로젝트

- **KASI (Kernel Action Schema Intelligence)** — 안광섭
  - Jev 설계 영감 받은 온디바이스 결정 모델
  - 한국어 + JSON 도구 스키마 → 5개 구조화 행동
  - Arduino/Raspberry Pi 타겟, 네트워크 불필요
  - Apache 2.0
- **kev** — 9bow (박정환)
  - Qwen + LoRA 기반 Jev 재구현
  - 맥북에서 학습/실행 가능
  - TypeSafe SDK `base_url` 변경만으로 호환
  - **한국어 학습 데이터 미사용, 한국어 성능 측정되지 않음**

### 4.6 한국 정책 / 전략 목소리

| 이름 | 직함 | 입장 |
|---|---|---|
| **이승현** | 전 디지털플랫폼정부위원회 인공지능플랫폼혁신국장, 현 한양대 겸임교수 | 한국어 판단 평가 데이터 필요, 국산 모델 전략 확장 |
| **안광섭** | 세종대 겸임교수, INLEVEL9 컨설턴트 (전 넥슨/한화생명/카카오브레인) | KASI 개발, 한국어 공공 부문 결정 모델 기회 |

### 4.7 한국 엔터프라이즈 파일럿

| 회사 | Jev/Laya 공개 채택 |
|---|---|
| 네이버 | ❌ 없음 |
| 카카오 | ❌ 없음 |
| 토스 | ❌ 없음 |
| 쿠팡 | ❌ 없음 |
| 배달의민족 | ❌ 없음 |
| 당근 | ❌ 없음 |
| 카카오브레인 | ❌ 없음 |

### 4.8 한국어 성능 데이터
- Laya 다국어: 한국어 MASSIVE intent 0.490, 영어 0.78
- Laya 영어 체크포인트: 한국어 0.110 신뢰도 0.941 (자신 있게 틀림)
- Jev: 한국어 벤치마크 없음, 한국어 워크로드 자체 측정 권장
- 한 한국 개발자: Jev 한국어 분류 실패 (카카오톡 메시지)

### 4.9 무승인 한국 "JEV" 토큰 경고
토큰포스트 (2026-09-23): "제브를 내세운 JEV 개념 토큰은 공식 발행 여부와 운영 주체를 별도로 확인해야 한다"
- JevBall, Just Jev, OpenJEV, Jevpay, Jevons
- TypeSafe AI 미승인

---

## 5. 벤치마크 / 한계 / 비평

### 5.1 벤더 주장 vs 독립 검증

| 메트릭 | Jev 벤더 | Jev 독립 검증 |
|---|---|---|
| 최고 속도 이점 | 193.6× | **5-25×** (벤더 자체도 천장으로 플래그) |
| 최고 비용 이점 | 444.6× | **5-50×** |
| 정확도 (워크플로우 4개) | 67.8% | 확인 (단 **두 LLM과의 일치도**) |
| 환각 없음 | 0% | **구조적 스키마 보장**이지 정확성 아님 |
| 보정됨 | calibration 다룸 | **데이터세트 의존적** (CLINC150 통과, Banking77 실패) |

### 5.2 알려진 실패 모드 (TypeSafe 자체)
- 수학 / 세기 / 날짜 비교 불가
- 긴 state (>32K) "context rot"
- 한 호출의 질문은 서로 답을 볼 수 없음
- 네이티브 abstention 없음
- `noul`과 그 부정이 합쳐 1.19 확률 반환 가능 — 논리 일관성 없음

### 5.3 Laya 자체 한계 (Convai)
- Zero-shot 0.362 (random 0.318에 가까움)
- 고카디널리티 (>20 옵션) 저하 — Banking77 0.425
- 영어 체크포인트가 비라틴 스크립트에서 자신 있게 틀림 (크메르 0.000 @ 0.952)
- 서수 Score 가장 약함 (SST-5 0.372)

### 5.4 둘 다 사용하지 말 시기
- 텍스트 생성 (이름, 요약, 답장, 코드)
- 수학 / 세기 / 날짜 비교
- 다단계 추론 (한 호출 내)
- 긴 문서 (>2,000 토큰)
- CJK 프로덕션 정확도 (라우팅 + 파인튜닝 없이)
- Chain-of-thought 설명 필요
- 0.95 신뢰도가 "행동 작동"을 의미해야 하는 고위험 결정
- ≥200 자체 레 라이트 예제 없이

### 5.5 둘 다 사용 시기
- 라우팅 결정 (인텐트, 부서, 우선순위)
- 가드레일 (프롬프트 인젝션 — 둘 다 우수)
- 이메일 / 티켓 분류
- 분류기-as-judge for evals
- 프론티어 모델 캐스케이드
- 도구 관련성 탐지
- 스키마 검증 구조화 출력

### 5.6 사전 비행 체크리스트
1. 자체 태스크의 레 라이트 예제 ≥200건
2. 자체 데이터에서 ECE / reliability diagram 계산
3. held-out split에서 온도 피팅
4. 모델 abstention 가능 확인 (명시적 옵션 추가)
5. 신뢰도 임계값 연결 (≥0.90 자동 / ≤0.70 폴백 / 사이 사람 검토)
6. 모든 호출을 state + 질문 + 답 + 확률로 로그
7. 모델 버전 핀 (`jev-latest`는 조용히 `jev-1.13.0` 해결)
8. 고신뢰도 오답 손실 허용치 결정

---

## 6. Latent Space 팟캐스트 — Diogo Almeida (TypeSafe CEO) 심층 (2026-09-21)

출처: <https://www.latent.space/p/jev>

- *"If the whole company of TypeSafe disappears, like, maybe it'll take, like, a year or two for people to, like, truly catch up."* (moat)
- *"I don't believe in benchmarking... we are principled."* (calibration 표 미게시 이유)
- *"A trillion tokens a day is a lot. So surpassing that is awesome."* (출시 1주 traction)
- *"Bitris lesson North Star... RLCD is this new task."* (RLCD 용어 변호)
- *"We have lightning in a bottle, and yet it is not useful."* (LLM 능력과 자동화 사이 격차)

TypeSafe: $40M DCVC 주도, 출시 비디오 ~40M 조회 (GPT-4o 출시보다 많음, 6 Astra 137M보다 적음)

---

## 7. RLCD 학술 맥락

| 출처 | 핵심 발견 |
|---|---|
| **Tao et al. — Rewarding Doubt** (arXiv 2503.02623) | proper-scoring-rule RL, RLCD의 전구 기술 |
| **Stangel et al. — RLCR** (arXiv 2507.16806) | Brier-score reward, RLCR이 HotpotQA에서 보정 0.37 → 0.03 개선 |
| **Tan et al. — 보상 함수 효과** (arXiv 2607.04332) | 보상 체계가 hackable하지 않을 때 confidence reward hacking |
| **ACL Anthology 2026** | Calibration-Aware RL |
| **anthonym21/eve-rlcd Qwen3-0.6B-RLCD** | 독립 RLCD 재현: 0.808 acc, ECE 0.023, 500 steps, bandit feedback. RLVR 대비 암은 ECE 0.216으로 붕괴 |

---

## 8. 우선권 분쟁

- **2026-09-18**: Nandakishor Mukkunnoth [dev.to 포스트](https://dev.to/nandakishor_m_6cc0adfde9f/i-built-non-autoregressive-decision-models-a-year-ago-then-a-frontier-lab-called-it-a-18me)
  - 2025-03 arXiv:2503.23303 시퀀스 변환 궤적 논문이 Jev의 RLCD를 예상
- **2026-09-21**: TypeSafe Almeida HN 응답: Jev는 "basically a zero-shot classifier"
- 독립 분석: <https://www.rlresearch.ai/blog/laya-vs-jev/>
- HN 스레드: <https://news.ycombinator.com/item?id=49765348>
- TypeSafe는 우선권 주장에 응답하지 않음 (<https://tonybai.com/2026/09/20/jev-laya-non-autoregressive-decision-model-priority-dispute/>)

---

## 9. 최종 한 단락 요약

**Jev**는 대규모 짧은 입력 구조적에서 실제로 유용한 제품이지만, **193×/445× 공개 벤치마크는 벤더 피크 수치**이며 어떤 독립 테스트도 재현하지 못했습니다 (실제 측정: 2-4× 빠름, 5-50× 저렴). 모델의 ground truth 대비 정확도는 작은 chat 모델과 비슷합니다. 보정은 **데이터세트 의존적**. "0% 환각"은 구조적 스키마 보장이지 정확성 주장이 아닙니다. RLCD 학습 방법은 **전혀 문서화되지 않았습니다** (논문, ablation, reward 함수 미공개).

**Laya**는 충실한 오픈소스 형제로 **단일 GPU에서 6-8× 빠르고 무료**이지만, 헤드라인 0.766 typed-decisions 정확도는 **파인튜닝된 체크포인트**입니다 — 기본 모델은 0.362 (random에 가까움), 영어 체크포인트는 크메르에서 0.000으로 붕괴하면서 0.952 자신감을 유지합니다. 100+ 언어 지원을 통해 한국어 MASSIVE intent 0.490을 달성하지만, 영어 우선 학습은 변하지 않습니다.

둘 다 **프론티어 LLM을 대체하지 않습니다** — 그들은 결정 계층이며, 자체 태스크의 레 라이트 예제 ≥200건, 자체 데이터에서 온도 피팅, 명시적 abstention 옵션 추가가 있을 때만 유용합니다.

- 자체 호스팅 가능, 파인튜닝 의향, 다국어 커버리지 또는 에어갭 배포 필요 → **Laya**
- 빠른 zero-shot, 큰 옵션 세트, 64k 컨텍스트, GPU 운영 회피 → **Jev**
- 0.95 신뢰도가 작동 보장이어야 하는 모든 것 → **둘 다 안됨**

---

## 10. 1차 출처 백업

모든 인용과 URL은 다음 백업 파일에 원문과 함께 보존됨:

- `raw/jev-fields-raw.md` (480줄) — 고객지원, 개발자, 핀테크, 헬스케어, MCP
- `raw/laya-oss-raw.md` (181줄) — 오픈소스 사용 사례 + 비교
- `raw/benchmarks-limits-raw.md` (463줄) — 벤치마크 + 비평 + 한계
- `raw/korean-cases-raw.md` (324줄) — 한국어 사례 30건

각 항목에 출처 URL, 발췌(excerpt), 관련성 분류, 검증 일자, 벤더 vs 독립 비교가 기록되어 있습니다.