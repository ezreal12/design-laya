# Jev — 분야별 실무 활용 사례 (Raw Research)

**Date**: 2026-09-23
**범위**: 고객지원, 개발자 도구, 핀테크/규제, 헬스케어, MCP 통합
**Method**: 8개 병렬 서브에이전트 (librarian) 웹 리서치

---

## 1. 고객지원 분야

### 1.1 이름 있는 프로덕션 고객

#### Vercel (CEO 자체 확인, 프로덕션)
- **URL**: <https://vercel.com/changelog/typesafe-ai-jev-now-available-on-ai-gateway>
- **Date**: 2026-09-16
- **Verbatim**: "Jev is up to 18x faster (p95) and more... It's coming to @vercel AI Gateway and likely new default." — Guillermo Rauch, X
- eesel review 확인: "Vercel's CEO reported it in production... Jev is the fastest-adopted model in AI Gateway history."
- **Stack**: Vercel AI Gateway (`typesafe-ai/jev`). 자사 평가/분류 용도.

#### Nym — 컨슈머 에이전트 안전 분류기 (프로덕션)
- **URL**: <https://usenym.com/technical-blog/rebuilding-our-agent-with-jev>
- **Date**: 2026-09-20 (Ian T. Butler)
- **Verbatim**: "The seven text-based reviewers we replaced were previously running on Gemini 3.1 Flash Lite... Our spending limits and credential and purchase authorization checks are still enforced in code, the replacement is the classifier that feeds those checks. Jev is one such parallelizable model and in our case we experienced a 4.1–5.7× speedup in median reviewer latency by switching to it."
- **수치**: 17-태스크 벤치마크: 4.0% 더 빠름, 생성 모델 비용 36% 감소 (Jev 비용 포함 시 약 15% 총 절감). 41 vs 72 LLM 호출 (43% 감소), 100% 태스크 완수. 5-태스크 쇼핑 벤치: 17.1% 시간 감소.

#### eesel — 컨슈머 굿즈 브랜드 파일럿 (익명)
- **URL**: <https://www.eesel.ai/blog/typesafe-jev-review>
- **Date**: 2026-09-21 (Rama Adi Nugraha, Katelin Teen 검토)
- **Verbatim**: "We saw exactly that split in a trial I helped run for a consumer-goods brand, across 284 chats and a 100-ticket cross-validation. The typed decisions were excellent, **93% triage accuracy and 100% spam detection with zero false positives**. The drafted replies still carried a **7% factual-error rate**, and only 12% were clean enough to send as-is."
- **수치**: 93% 분류 정확도, 100% 스팸 (0 오탐), 7% 사실 오류율 (생성 초안), 12% 즉시 발송 가능. n=284 chats + 100 tickets
- **Stack**: eesel AI 헬프데스크 (Zendesk/Freshdesk/Gorgias/Front/Help Scout/HubSpot 통합)

#### Browserbase — Kyle Jeong (브라우저 사용 에이전트 도구)
- **URL**: <https://www.clixlogix.com/jev-ai-decision-model-guide-building-ai-agents/>
- **Verbatim**: "Kyle Jeong at Browserbase is another of the developers LangChain profiles, running Jev to power browser use agents at a fraction of the previous per decision cost."

#### elvex — 모델 무관 harness UX (알파 단계)
- **URL**: <https://www.elvex.com/blog/early-experimentation-using-jev-to-rethink-harness-ux>
- **Date**: 2026-09-18
- **Verbatim**: "2,000 expense reports in 21 seconds... Total time spent by Jev was about 21 seconds, and the cost was about five cents. In testing on real personal usage data with manual labeling before and after, this approach **cut cost by about 75 percent** compared to the existing LLM extraction pipeline, with about 38 percent fewer mis suggested updates."

#### Clixlogix 자체 셰도 테스트
- **URL**: <https://www.clixlogix.com/jev-ai-decision-model-guide-building-ai-agents/>
- **Verbatim**: "Clixlogix is running a two week shadow test across a support ticket routing pipeline and a forum moderation pipeline this quarter. Results... will be published here as an update. Expected date is October 2026."

### 1.2 TypeSafe 자체 워크플로우 평가 (4개)
- **URL**: <https://mchromiak.github.io/articles/2026/Sep/17/Jev-Typed-Decisions-for-Enterprise-AI/>
- **Verbatim**: "TypeSafe publishes four workflow evaluations: security incidents, agent-trace observability, invoice processing, and customer service."

| Workflow | Agreement | Cost/case | Time/case |
|---|---|---|---|
| Security incidents | 61.7% | $0.0001 | 0.3 s |
| Agent-trace observability | 71.6% | $0.0003 | 0.5 s |
| Invoice processing | 61.8% | $0.0011 | 0.5 s |
| **Customer service** | **76.0%** | **$0.0001** | **0.4 s** |

**Jev 평균**: 67.8% 일치, $0.0004/case, 0.4 s/case
**GPT-5.6 Terra**: 67.9%, $0.0304, 10.1 s
**GPT-5.6 Sol**: 74.1%, 23.3 s

### 1.3 사용 사례 카테고리

#### 티켓 라우팅
- **URL**: <https://www.jev-agent.com/use-cases/support-ticket-triage>
- **Verbatim**: "Ticket triage is high volume, latency-sensitive and boring: every inbound message needs a queue, a priority and sometimes a language tag."
- **작동 예시**: 5-옵션 Choice (billing/technical/account/sales/spam) + Score 심각도 (4-단계) + Noul 이탈위험 — 단일 Jev 호출
- **임계값**: `answers["queue"].confidence >= 0.85` 자동 라우팅, 그 외 수동 검토
- **측정 latency**: 514.9 ms 중앙값 (샘플: "Charged twice for September"). 이탈위험 noul=0.99

#### 긴급도 분류
- **URL**: <https://developers.cloudflare.com/ai/models/typesafe/jev/>
- **Verbatim**: 예시 state `"Help! My payouts have been failing for 3 days."` → `is_urgent` noul=0.95, `department` choice="billing" (0.8), `frustration` score=1.04/2 (0.94)
- **Cloudflare 모델 ID**: `typesafe/jev`

#### 환불 감지
- **URL**: <https://developers.cloudflare.com/ai/models/typesafe/jev/>
- **Verbatim**: 예시 `"Duplicate charge"` + 주문 A-104 ($49 이중 청구) → `refund_requested` noul=0.99, `policy_supports_refund` noul=0.98
- **ActionBox 실 테스트**: <https://actionbox.cloud/blog/typesafe-jev-human-review/>
  - $49 이중 청구 → 자동 (1.00 / dup 0.97)
  - $499 완료 + $499 대기 → 사람 검토 (0.94 / dup 0.02)
  - $2,500 이중 청구 → 사람 검토 (1.00 / dup 0.95, 정책상)

#### 에스컬레이션 로직
- **URL**: <https://www.maximem.ai/blog/how-to-use-jev-in-your-ai-agent-a-map-of-decision-seams>
- **Verbatim**: "Support agents mostly work until they hit something they should not have tried... One call returns the intent, the frustration level on a described ladder, whether the retrieved policy actually covers this case, and whether the customer asked for a human outright. Then confidence routes, with thresholds scaled to consequence rather than set globally."

#### 인텐트 분류 (뱅킹, 77-클래스)
- **URL**: <https://www.worldprogramming.org/posts/a-new-kind-of-model-for-ai-decision-making-wepuso>
- **Verbatim**: "77 different intent classes... Jev 79.0%, GPT-5.6 Terra 83.9%, GPT-5.6 Luna 86.2%... Jev is almost 2× faster... what's really impressive is how well calibrated the confidence scores are."
- **Caveat**: 7-클래스로 줄이면 Jev 동급

#### 챗봇 의사결정 (에이전트 라우팅)
- **URL**: <https://www.refix.ai/news/jev-for-ai-agents/>
- **Verbatim**: "Jev fits agent steps with a known answer set, such as model, tool, or skill routing."
- **예시 라우팅**: Choice picks between `accountLookup`, `supportModel`, `policyModel`, `human`

#### 감정 분류
- **URL**: <https://opentweet.io/jev/sentiment-analysis>
- **Verbatim**: 5-단계 루브릭 (Hostile/Negative/Neutral/Positive/Enthusiastic). 샘플 반환: score=2.968, confidence=0.714
- **비용**: 4개 Score 1회 요청 = 순차 호출 대비 12.2× 저렴, 10.0× 빠름

#### VoC / 서베이 분석
- **URL**: <https://ziplyne.agency/blog/ai-that-doesnt-talk-typesafe-jev-guide> (Isaac Horowitz, 2026-09-16)
- **Verbatim**: "Review analysis at scale... One Choice per review across `price / shipping / quality / customer_service / other`, one Score for severity..."

#### 스팸/어뷰즈 (고객지원 인접)
- **URL**: <https://amankumar.ai/blogs/jev-measured> (Aman Kumar, 2026-09-18)
- **Verbatim**: "A 19,500-email spam run got 98.3% zero-shot, level with a logistic regression trained on 15,000 of those emails... on Enron, 90% of items sit at 0.9 or above with 99.6% accuracy"

#### 리스크/사기 점수
- **URL**: <https://developers.cloudflare.com/ai/models/typesafe/jev/>
- Cloudflare 문서에 "Account risk assessment — Score account risk and determine whether escalation is needed"

### 1.4 통합 패턴

| 통합 경로 | 출처 | 비고 |
|---|---|---|
| TypeSafe 직접 API (`POST /v1/systemone`) | <https://www.jevtypesafeai.com/how-to-use> | Bearer token, $0.042/M 입력 |
| Python SDK (`typesafe-sdk`) | <https://jevaiguide.com/guides/python/> | |
| TypeScript/JavaScript SDK | <https://www.refix.ai/news/jev-quickstart-typescript/> | Node 20+ |
| Rust crate (`typesafe-jev`) | <https://docs.rs/typesafe-jev/latest/typesafe_jev/> | |
| Vercel AI Gateway (`typesafe-ai/jev`) | <https://vercel.com/changelog/typesafe-ai-jev-now-available-on-ai-gateway> | ZDR 옵션 |
| Cloudflare Workers AI (`typesafe/jev`) | <https://developers.cloudflare.com/ai/models/typesafe/jev/> | `env.AI.run` 바인딩 |
| OpenRouter (`typesafe/jev-1.13`) | <https://www.requesty.ai/blog/typesafe-jev-explained> | 20-40ms 게이트웨이 홉 |
| LangChain (`langchain-typesafe`) | <https://www.langchain.com/blog/building-a-harness-with-jev> | `TypeSafeClassifier.invoke()` |
| TanStack AI | <https://vercel.com/i/jev-integrations> | `@tanstack/ai-typesafe` |
| eve framework | <https://vercel.com/changelog/ai-gateway-now-supports-typesafe-clients-and-http-api-for-jev> | |
| Pydantic AI | <https://pydantic.dev/docs/ai/models/typesafe/> | |
| jev-pandas | <https://pypi.org/project/jev-pandas/> | DataFrame 배치 분류 |

### 1.5 Hacker News 토론
- <https://news.ycombinator.com/item?id=49765348> — "I built non-autoregressive decision models with RL a year ago..." (450+ 댓글 by Sept 17)
- <https://news.ycombinator.com/item?id=49784706> — "Jev-Leftpad" 풍자 패키지
- <https://news.ycombinator.com/item?id=49767192> — 두 번째 출시 반응 스레드

### 1.6 부정 발견 / 검증
- "Jev Stripe" / "Jev Shopify" / "Jev Zendesk" / "Jev Intercom" → 고객지원 플랫폼 자체 발표는 0건
- 직접 TypeSafe 고객명 공개 → "TypeSafe AI has no disclosed production clients or revenue" (<https://mlllm.io/articles/3236-typesafe-ai-exits-stealth-with-jev-a-system-one-model-that-is-not-an-llm-and-that-is-the-point/>)

### 1.7 정량 메트릭 종합

| 메트릭 | 값 | 출처 |
|---|---|---|
| 고객서비스 워크플로우 일치도 | 76.0% | TypeSafe 자체 평가 |
| 77-클래스 뱅킹 인텐트 정확도 | 79.0% | WPS |
| Enron 스팸 zero-shot | 98.3% | Aman Kumar |
| 컨슈머 굿즈 분류 시험 | 93% / 100% 스팸 / 0 FP | eesel |
| Nym 7-분류기 교체 | 4.1-5.7× latency | Nym |
| Vercel CEO 프로덕션 | 18× p95 | eesel 리뷰 |
| elvex 2,000 expense | 21s / $0.05 | elvex |
| 중앙값 latency | 70-500ms (벤더) | TypeSafe |
| 의사결정당 비용 | ~$0.0004 | TypeSafe 평가 |
| 13-질문 병렬 | 12.2× 저렴, 10.0× 빠름 | OpenTweet |
| 17-태스크 Nym | 4.0% 빠름, 36% 생성 비용 절감 | Nym |

---

## 2. 개발자 도구 분야

### 2.1 CI / Pre-commit 게이트
- **URL**: <https://crates.io/crates/git-jev>
- **Verbatim**: "Sub-second Git pre-commit & pre-push semantic reflex gate powered by TypeSafe AI's Jev… ~80ms p50 latency… evaluates staged diffs with calibrated probabilities for unredacted secrets, prompt-injection attacks, and destructive commands"
- **Stack**: Rust 정적 바이너리, `POST https://api.typesafe.ai/v1/systemone`, git hook 설치

- **URL**: <https://pi.dev/packages/pi-jev>
- **Verbatim**: "Post-Run Gate Check… Fast binary for subagent `gate` parameters… Exits `0` if probability ≥0.70, `1` if rejected."

### 2.2 코드 리뷰
- **URL**: <https://mrjev.com/projects/devagrawal09-jev-review>
- **Verbatim**: "Jev Review, by Dev Agrawal, reviews a Git diff or a whole codebase using only Jev. It doesn't call a generative model at all."

- **URL**: <https://stacktoheap.com/blog/2026/09/18/jev-doesnt-write-review-comments/> (2026-09-18)
- **Verbatim**: "DRS now has three modes: `agent`, `jev`, `combined`. DRS asks about 19 engineering dimensions."

- **URL**: <https://patrickdesjardins.com/blog/typesafe-ai-jev-running-370-text-rules-under-2-seconds> (2026-09-17)
- **Verbatim**: "Jev Realtime Code Check watches your local Git changes and checks them against your own coding rules… 370 example rules across 11 file types"

### 2.3 에이전트 오케스트레이션 / 라우팅
- **URL**: <https://learnjev.com/tutorials/agent-harness>
- **Verbatim**: "Claude Code, Codex and Cursor all ship a classifier that decides whether a tool call is safe to run without asking you. Those classifiers have lived inside closed harnesses. A model that costs $0.042 per million tokens and answers in under a second makes that pattern available to anyone's agent."

- **URL**: <https://blog.redlinesoft.net/posts/building-a-harness-with-jev/> (2026-09-20)
- **Verbatim**: "LangChain's provider-agnostic model interface is a natural fit… `TypeSafeClassifier`… `ModelRouterMiddleware` lets Jev grade task complexity… `AutoModeMiddleware` uses Jev to check tool calls for risky outcomes"

- **URL**: <https://gargpratyush/jev-router> — "Routes fresh Claude Code and OpenAI Codex turns across model tiers while preserving the host CLI's native tools, sessions and permissions."

### 2.4 프롬프트 인젝션 / 환각 감지
- **URL**: <https://backnotprop.com/blog/jev-guardrails/> (2026-09-20, "7,803 labeled messages and 296 conversations")
- **Verbatim**: "Jev… wins the curated benchmark outright and wins the newest attack set by a wide margin… costs a 211 ms round trip and $0.000027 a message against 86 ms on hardware you already own"
- **Result**: AUC 0.937 across curated benchmark, vs PIGuard 0.929, Meta Prompt Guard 2 0.870

- **URL**: <https://tanh.xyz/research-notes/jev-prompt-manipulation> (2026-09-22, "24 synthetic texts, 5 model configurations, 14,495 recorded calls")
- **Verbatim**: "Every answer matched the schema I defined… but… I found inputs that made Jev let a scam through or block a valid receipt."

### 2.5 가드레일 / 도구 호출 게이팅
- **URL**: <https://shiftynick/jev-axi> (2026-09-20, "44 labeled tool calls — 24 of which must be blocked or escalated")
- **Verbatim**: "44 of 44 decided as labeled"

- **URL**: <https://leepokai/jev-guard>
- **Verbatim**: "Auto mode for Claude Code, Codex, Cursor, Gemini CLI, Pi, and OpenCode: risk-scores each tool call as deny, ask, or allow"

- **URL**: <https://pypi.org/project/jevshield> v0.1.1
- **Verbatim**: "Sub-100ms, non-autoregressive runtime security gate for AI Agents powered by Jev… Dual-Validation Matrix"

- **URL**: <https://pypi.org/project/agent-autoguard> v0.3.0
- **Verbatim**: "A real-time tool-call firewall for AI agents, built on TypeSafe's Jev… 5 questions in one request, in 419ms… adapters for Claude Code, Cursor, Codex, Gemini, Windsurf, Copilot CLI"

- **URL**: <https://pypi.org/project/jevguard-middleware> v0.1.0
- **Verbatim**: "Five checkpoints across the agent loop, including indirect injection in tool output and RAG… Every decision is `allow · flag · redact · escalate · block`."

### 2.6 스킬 / 도구 선택
- **URL**: <https://learnjev.com/tutorials/agent-harness>
- **Verbatim**: "Their skill-suggestion cookbook ranks all 182 skills in Nous Research's Hermes catalogue in a single request"

### 2.7 MCP 서버
- **URL**: <https://glama.ai/mcp/servers/FrancoisChastel/jev-code>
- **Verbatim**: "`jev_classify`, `jev_check`, `jev_score`, `jev_rank`, `jev_ask`. Same names, same JSON, in every harness… `skills/jev/SKILL.md` tells the agent when a task needs a classifier"

- **URL**: <https://autojev.ai/>
- **Verbatim**: "Hosted Jev MCP server at `https://autojev.ai/mcp`… exports six tools: `autojev_route_model`, `autojev_guard_tool_call`, `autojev_route_task`, `autojev_check_research`, `autojev_review_completion`, `autojev_decide`"

### 2.8 Cursor 플러그인
- **URL**: <https://glama.ai/mcp/servers/mywwave/cursor-jev/tree>
- **Verbatim**: "Route Cursor subagents with TypeSafe Jev… hooks: Task / Write / Read / prompt / shell / ready… MCP tools: `jev_auth`, `jev_route`, `jev_judge`, `jev_ask`… ~100ms per judgment."

### 2.9 공식 게이트웨이
- **Vercel**: <https://vercel.com/changelog/typesafe-ai-jev-now-available-on-ai-gateway>
- **Vercel 가격 가이드**: <https://vercel.com/kb/guide/typesafe-jev-and-ai-sdk> (2026-09-19)
- **Cloudflare**: <https://developers.cloudflare.com/ai/models/typesafe/jev/>
- **OpenRouter**: <https://openrouter.ai/docs/guides/community/jev>

### 2.10 정적 분석기 (Jev 자체 가드레일 SAST)
- **URL**: <https://pypi.org/project/jevg> v0.3.0
- **Verbatim**: "Static auditor for code that uses Jev / TypeSafe System One models as a security guardrail… seven rules (JG001–JG007)"

---

## 3. 핀테크 / 규제 분야

### 3.0 헤드라인 — 공개된 핀테크 고객 없음
- "No public customer list yet ... prototype, measure on your own data" (ZipLyne 2026-09-16, <https://ziplyne.agency/blog/ai-that-doesnt-talk-typesafe-jev-guide>)
- "Your product still needs human review for high-stakes outcomes: payments, medical, legal" (KuCoin 2026-09-21)
- **독립 벤치마크**: 5× to 8.6× 게인 (벤더 193×/445× 아님) — Near Here, Good Start Labs, Every

### 3.1 사기 탐지 (Fraud Detection)
- **URL**: <https://ziplyne.agency/blog/ai-that-doesnt-talk-typesafe-jev-guide> (2026-09-16)
- **Verbatim**: "Real-time fraud signals at checkout. 150ms is fast enough to sit inline. Score the transaction narrative, the shipping/m billing mismatch story, the account-age pattern."

- **URL**: <https://actionbox.cloud/blog/typesafe-jev-human-review/> (실제 API 테스트, 2026-09-15)
- **Verbatim**: $49→자동, $2,500→사람 검토 (정책 결정). 4개 Jev 질문 (정책 / 중복 / 사기 / 영향)

### 3.2 거래 라우팅
- **URL**: <https://dev.to/czmilo/what-is-jev-the-2026-complete-guide-to-typesafes-system-one-model-200x-faster-400x-cheaper-ai-451h> (Cloudflare Workers 데모)
- **Verbatim**: "Stripe webhook has been failing for 3 days" → `is_urgent` Noul, `department` Choice (billing/technical/account), `refund_warranted` Noul

- **URL**: <https://www.flangchain.com/blog/building-a-harness-with-jev> — LangChain 모델 라우터
- **Verbatim**: "`ModelRouterMiddleware` with Jev picking between `fast`/`powerful` models"

### 3.3 KYC 문서 분류
- **URL**: <https://ziplyne.agency/blog/ai-that-doesnt-talk-typesafe-jev-guide>
- **Verbatim**: "Document classification in onboarding. Is this upload a passport, a utility bill, a bank statement, or a blurry photo of a desk?"

**인접 맥락 (Jev 아님)**:
- McKinsey agentic KYC/AML: <https://www.mckinsey.com/capabilities/risk-and-resilience/our-insights/how-agentic-ai-can-change-the-way-banks-fight-financial-crime>
- IBM Think: <https://www.ibm.com/think/insights/agentic-ai-is-rewriting-kyc-aml-banking>
- BSI AICRIV Finanz: <https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/KI/AI-Finance_Test-Criteria.pdf>
- kyc-screener OSS (Gemini 사용, Jev 미사용): <https://github.com/singhsudhir/kyc-screener>

### 3.4 AML 알림 / 제재 스크리닝
- **URL (Fed 작업 논문)**: <https://www.federalreserve.gov/econres/feds/can-llms-improve-sanctions-screening-in-the-financial-system-evidence-from-a-fuzzy-matching-assessment.htm> (2025-09)
- **Verbatim**: LLMs는 거짓 양성 92% 감소, 탐지 11% 증가, 그러나 fuzzy 매칭보다 4 자릿수 느림. **cascade 아키텍처 제안** — Jev가 정확히 들어갈 자리

- **Treasury 보고서**: <https://home.treasury.gov/system/files/136/Artificial-Intelligence-in-Financial-Services.pdf> (2024-12-06)
- **Verbatim**: "explainability ... is implicit in provisions relating to governance, model development, documentation, validation, deployment, monitoring"

- **CFPB Circular 2022-03**: 채권자는 "specific and accurate reasons" 제공 못하면 AI/블랙박스 모델 사용 금지

### 3.5 신용 대출 심사 (Credit Underwriting)
- **URL**: <https://www.flangchain.com/blog/building-a-harness-with-jev>
- **Verbatim**: "Jev is weak on arithmetic... credit decisioning requires exact arithmetic on DTI, LTV, payment history"
- **규제 강도**: EU AI Act Annex III 명시 고위험, CFPB Reg B 적용

### 3.6 결제 라우팅
- **URL**: <https://jevlist.ai/projects/jev-trader>
- **Verbatim**: Calls Jev on MON-USDC order book for buy/sell classification. README warning: "The model has only buy/sell choices and no uncertainty-based abstention"

### 3.7 분쟁 / 환불 분류 (가장 강한 증거)
- **URL**: <https://actionbox.cloud/blog/typesafe-jev-human-review/> (실제 API 테스트)
- 4-layer 패턴: 기계 판단 → 애플리케이션 정책 → 사람 권한 → 부수효과
- "Policy determines whether it may act. ActionBox records what an authorized person decides"

### 3.8 적용 규제 프레임워크

| 기관 | 문서 | URL | 적용 |
|---|---|---|---|
| EU AI Act | Annex III 고위험 | <https://artificialintelligenceact.eu/high-level-summary/> | 신용평가, 필수 금융서비스 접근 = 고위험 |
| US Treasury | AI in Financial Services | <https://home.treasury.gov/system/files/136/Artificial-Intelligence-in-Financial-Services.pdf> | 2024-12 |
| BIS FSI Paper 24 | 설명 관리 | <https://www.bis.org/publications/fsi-paper-24-managing-explanations-how-regulators-can-address-ai-explainability> | 2025-09-08 |
| Fed FEDS 2025-09 | 제재 스크리닝 fuzzy 매칭 | <https://www.federalreserve.gov/econres/feds/can-llms-improve-sanctions-screening-in-the-financial-system-evidence-from-a-fuzzy-matching-assessment.htm> | cascade 아키텍처 |
| CFPB Circular 2022-03 | 불이익 통지 | <https://www.consumerfinance.gov/compliance/circulars/circular-2022-03-adverse-action-notification-requirements-in-connection-with-credit-decisions-based-on-complex-algorithms/> | AI/블랙박스 사용 제한 |

### 3.9 규제 준수 인접 OSS (Jev 미사용)
- <https://github.com/saralabiswal/agentic-regulated-decisioning> — L0-L9 플랫폼, `explanation` + `confidence` + `evidence` 필드 강제
- <https://github.com/SebAustin/fsi-compliance-agent>
- <https://github.com/shahidh68/langgraph-loan-triage>
- <https://github.com/rojabugade/Loan-Decision-System>

### 3.10 Jev 핀테크 적용 매트릭스

| 사용 사례 | Jev 기술 적합 | 프로덕션 증거 | 규제 준비도 | 참조 구현 |
|---|---|---|---|---|
| 실시간 사기 탐지 (체크아웃) | 강함 | 없음 | 높음 (명시적 Annex III 없음) | AIAGENTSKit, LangChain |
| 거래 라우팅 | 강함 | 없음 | 낮음 | Vercel, Cloudflare Workers |
| KYC 문서 분류 | 강함 | 없음 | 중간 | ZipLyne, WPS |
| AML 알림 점수화 | 강함 | 없음 | 높음 | Sardine, Unit21 |
| 신용 대출 심사 | 약함 (산술) | 없음 | 매우 높음 | Loan-Decision-System |
| 제재 스크리닝 | 강함 | 없음 | 중간 | agentic-kyb-pipeline |
| 결제 라우팅 | 강함 | 없음 | 중간 | Stripe webhook 데모 |
| 분쟁 / 차지백 | 강함 | 라이브 데모 (합성) | 높음 | **ActionBox** |

---

## 4. 헬스케어 분야

### 4.1 기본 위치 — "지원 분류"가 표준 헬스케어 인접 예시
- **URL**: <https://typesafe.ai/blog/introducing-system-one-models-and-jev> (2026-09-15)
- **Verbatim**: TypeSafe 자체 워크플로우 4개 중 "customer service" 포함

### 4.2 약국 사용 사례 (가장 구체적 헬스케어 배치)
- **URL**: <https://youtu.be/C_l8FI1oddE> (TypeSafe AI 공식 비디오)
- **Verbatim**: "Ask Jev whether oxycodone is a controlled substance. You don't get a paragraph. You get 0.98."
- **아키텍처**: 5-에이전트 합의 커널 → TLA+ 스펙 → 비동기 API 계약 → Rust + Jev 오라클
- **결과**: "1,080 golden rounds. Three chaos levels. 40 seeds each. **Zero wrong verdicts**" (true rate <0.25% at 95% CI)
- **실패 사례**: 페니실린 아나필락시스 + 아목시실린 처방 → Jev 0.54 확률로 사람에게 에스컬레이션 (정확)
- **성공 사례**: 이소트레티노인 + 늦은 생리, 테스트 없음 → Jev "pregnancy is not ruled out" 115/120번; 사람 라벨 "escalate"

### 4.3 약물 발견 검증 게이트
- **URL**: <https://wpnews.pro/news/testing-jev-as-a-validation-gate-for-drug-discovery-agents> (2026-09-19)
- **Verbatim**: 95% 임계값에서 18개 supported 주장 중 17개 승인, 42개 unsupported 중 42개 모두 차단
- **Caveat**: "Jev could not detect molecular-structure or property errors"

### 4.4 HIPAA 호환 인프라
- **URL**: <https://vercel.com/changelog/typesafe-ai-jev-now-available-on-ai-gateway> (2026-09-16)
- **Verbatim**: "Jev supports **Zero Data Retention** and **No Training**, enabled per request."

### 4.5 클레임 처리 (청구 심사)
- **URL**: <https://www.onext.es/en/insights/jev-typesafe-the-model-that-decides-use-cases/> (2026-09-19)
- **Verbatim**: "Atomic questions about the file — does the cover apply?, is documentation missing?, is there anything that warrants review? — combined in code into three outcomes: **pay, deny or person**."

### 4.6 인접 맥락 (Jev 미사용 헬스케어 AI)
- **FDA 임상 AI 가이드**: <https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-software-medical-device>
- **HIPAA + FDA + EU AI Act**: <https://www.the-algo.com/insights/hipaa-ai-clinical-decision-support>
- **의료 룰 엔진 (28-study 리뷰)**: <https://pmc.ncbi.nlm.nih.gov/articles/PMC12482788/> — 30% 당뇨 관리, 30% 약물 부작용 감소
- **AITE 원격 진료 분류**: <https://pmc.ncbi.nlm.nih.gov/articles/PMC8075483/>
- **Epic MyChart + Infermedica**: <https://doi.org/10.5430/063.v10n1p41>

### 4.7 핵심 분야 매트릭스

| 분야 | 발견 | 인용 |
|---|---|---|
| 환자 분류 | "Intake urgency triage. Route to the right queue" | ZipLyne |
| 증상 분류 | "Classify an intake form's urgency" | ZipLyne |
| 의료 기록 라우팅 | "Which of 40 document types is this scan?" | ZipLyne |
| 임상 의사결정 지원 | "score, judge, detect jailbreaks" | TypeSafe |
| 사전 인가 라우팅 | "pay / deny / person" 3-way 게이트 | Onext |
| 클레임 처리 | TypeSafe 자체 벤치마크 인보이스 (61.8% 일치) | TypeSafe |
| HIPAA | ZDR + No Training 요청별 활성화 | Vercel |
| 의료 코딩 (CPT/ICD) | "Jev doesn't compare quantities or dates reliably" | Onext |
| 방사선학 | 증거 없음 (부정 발견) | (없음) |
| EHR 통합 (Epic/Cerner) | 직접 발표 없음 | (없음) |
| 제약 | 약국 통제물질 게이트 (5-에이전트 합의) | TypeSafe 비디오 |
| FDA | Jev 자체는 의료기기 아님 (확률만 반환) | FDA |

### 4.8 핵심 주의사항
1. JAMA / NEJM AI / STAT News / Healthcare IT News 보도 0건
2. 이름 있는 헬스케어 고객 0건 공개
3. 벤더 벤치마크는 자가 보고
4. HIPAA audit 추적 위험 (VentureBeat 2026-09-21)
5. 프롬프트 인젝션 민감도 — 의료 기록이 적대적 텍스트 포함 가능

---

## 5. MCP / 에이전트 통합 생태계

### 5.1 Jev MCP 서버 (8종+)
| 이름 | 표면 | 플랫폼 | URL |
|---|---|---|---|
| **`typesafe-mcp`** v0.5.2 | stdio, 9 read-only 도구 (`route`, `review`, `classify`, `score`, `check`, `verify`, `gate`, `evaluate`, `health`) | Codex, Claude, Cursor, VS Code | <https://pypi.org/project/typesafe-mcp/> |
| **`jev-mcp-server`** v0.2.3 | stdio Python, 6 도구, EN/중문 | Claude Code, Codex, OpenCode, pi | <https://pypi.org/project/jev-mcp-server/> |
| **`AutoJev`** | Streamable HTTP, Bearer, 6 도구 | Claude Code, Codex, Cursor | `https://autojev.ai/mcp` |
| **`jev-agent-mcp`** | stdio npm, 5 도구 | Claude Code, OpenCode | <https://glama.ai/mcp/servers/thedv91/jev-mcp/tree> |
| **`jev-mcp`** (Brainwires) | stdio TS, 6 도구 + Claude Code 플러그인 | Claude Code | <https://glama.ai/mcp/servers/Brainwires/jev-mcp> |
| **`jev-mcp`** (burnigtm) | stdio, 6 도구 | Cursor, Codex, Claude Code, Amp | <https://glama.ai/mcp/servers/burnigtm/jev-mcp> |
| **`jev-eval-mcp`** (BYK) | stdio, eval-first | Claude Code, OpenCode | <https://glama.ai/mcp/servers/BYK/jev-mcp> |
| **`jev-antigravity-mcp`** | stdio, Python, 4 도구 | Antigravity 2.0, Claude Code, Cursor | <https://glama.ai/mcp/servers/altregubov/jev-antigravity-mcp/tree> |
| **`jev-mcp`** (rajasekharponakala) | stdio FastMCP, 5 도구 | OpenCode | <https://glama.ai/mcp/servers/rajasekharponakala/jev-mcp/tree> |

### 5.2 AutoJev Skills
- Umbrella `autojev` + 5 focused skills (route-model, route-task, guard-tool-call, check-research, review-completion)
- <https://autojev.ai/jev-skills>, <https://autojev.ai/jev-mcp>

### 5.3 호스팅 추론 게이트웨이 (Jev)

| 호스트 | 모델 ID | 엔드포인트 | 출처 |
|---|---|---|---|
| **TypeSafe** (공식) | `jev-latest`, `jev-1.13.0`, `jev-preview` | `POST https://api.typesafe.ai/v1/systemone` | <https://docs.typesafe.ai/api> |
| **Vercel AI Gateway** | `typesafe-ai/jev` | `https://ai-gateway.vercel.sh/typesafe/v1/systemone` | <https://vercel.com/ai-gateway/models/jev> |
| **Cloudflare Workers AI** | `typesafe/jev` | `env.AI.run('typesafe/jev', ...)` | <https://developers.cloudflare.com/ai-gateway/> |
| **OpenRouter** (beta) | `~typesafe/jev-latest`, `typesafe/jev-1.13` | `POST https://openrouter.ai/api/alpha/decisions` | <https://openrouter.ai/~typesafe/jev-latest> |
| **Venice** (beta) | `jev-latest` | `POST https://api.venice.ai/api/v1/decisions` | <https://venice.ai/lp/jev> |
| **OpenCode Zen** | `opencode/jev-latest`, `opencode/jev-1.13` | `POST https://opencode.ai/zen/v1/systemone` | <https://opencode.ai/docs/zen/> |
| **Netlify AI Gateway** | 패스스루 | Netlify Functions | <https://www.netlify.com/changelog/typesafe-jev-ai-gateway/> |
| **LiteLLM proxy** | `jev-latest` | `<LITELLM_PROXY_BASE_URL>/typesafe/v1/systemone` | <https://docs.litellm.ai/blog/typesafe_jev> |
| **NanoGPT** | `nano-gpt/typesafe/jev-latest` | OpenAI 호환 | <https://models.dev/models/typesafe/jev-latest/> |

### 5.4 프레임워크 SDK (Jev)
| 프레임워크 | 패키지 | 출처 |
|---|---|---|
| **LangChain (Python)** | `langchain-typesafe` (alpha 0.0.1a2) | <https://pypi.org/project/langchain-typesafe> |
| **Pydantic AI** | `pydantic-ai[typesafe]` | <https://pydantic.dev/docs/ai/models/typesafe/> |
| **TanStack AI** | `@tanstack/ai-typesafe` | <https://tanstack.com/ai/latest/docs/adapters/typesafe> |
| **AI SDK 7 (Vercel)** | `@ai-sdk/typesafe-ai` + `experimental_evaluate` | <https://ai-sdk.dev/providers/ai-sdk-providers/typesafe-ai> |
| **OpenAI-style Python** | `jev-lite` v0.0.1 | <https://pypi.org/project/jev-lite/> |
| **LiteLLM** | v1.103.0-rc+ | <https://docs.litellm.ai/blog/typesafe_jev> |
| **Composio** | `@composio/typesafe` | <https://www.pkgstats.com/pkg:@composio/typesafe> |
| **Kedi** | `kedi-typesafe` | <https://pypi.org/project/kedi-typesafe/0.1.0/> |
| **TypeSafe CLI** | `typesafeai-cli` v0.3.2 | <https://pypi.org/project/typesafeai-cli/> |

### 5.5 커뮤니티 레지스트리 / 디렉토리
- **Made with Jev**: <https://madewithjev.com/> — 239 빌드, 8 카테고리
- **JevMade**: <https://jevmade.com/>
- **Jev Manual 통합 허브**: <https://jevmanual.com/integrations/openrouter/>
- **Jev News**: <https://jevainews.com/access/>
- **Jev AI 생태계 인덱스**: <https://www.jevtypesafeai.com/ecosystem>
- **systemonemodels.org**: <https://systemonemodels.org/>
- **Models.dev 카탈로그**: <https://models.dev/models/typesafe/jev-latest/>
- **Skills 레지스트리 (커뮤니티)**: <https://skills.aihubmix.com/>

### 5.6 Laya 공식 표면

| 표면 | URL | 비고 |
|---|---|---|
| 랜딩 | <https://laya.convaiinnovations.com/> | 3 체크포인트 허브 |
| GitHub | <https://github.com/NandhaKishorM/laya> | SDK, Router, 벤치마크 하네스 |
| PyPI | `pip install laya` | 핵심 Python SDK |
| Hugging Face | <https://huggingface.co/convaiinnovations/laya> | 3 체크포인트 단일 리포 |
| 다국어 체크포인트 | <https://huggingface.co/convaiinnovations/laya-multilingual> | mmBERT-base, 322M, 100+ 언어 |
| 타입화 결정 체크포인트 | <https://huggingface.co/convaiinnovations/laya-typed-decisions> | fine-tuned (0.766 vs Jev 0.727) |
| 라이브 데모 | <https://huggingface.co/spaces/convaiinnovations/laya-demo> | 8 워크플로우, ZeroGPU |
| Kaggle 파인튜닝 노트북 | `laya_finetune_typed_decisions_2xT4_kaggle.ipynb` | 무료 GPU에서 ~4시간 |

### 5.7 Laya MCP 서버
- **laya-mcp** (andragon3110): stdio Node, 10 도구, 로컬 FastAPI 사이드카
  - <https://pypi.org/project/laya-mcp/>
  - <https://glama.ai/mcp/servers/andragon3110/laya-mcp/tree>
  - 5-하네스 설치: `laya-mcp install` (Claude Code, OpenCode, Codex, Cursor, pi)

### 5.8 Laya Jev-호환 로컬 서버 (TypeSafe SDK 호환)

| 서버 | 백엔드 | 비고 |
|---|---|---|
| **`laya-serve`** v0.1.1 | Laya Python | `POST /v1/systemone` Jev 호환 | <https://pypi.org/project/laya-serve/> |
| **`jev-compatible-server`** v0.1.0 | llama.cpp/GGUF or HF Transformers | `POST /v1/systemone` | <https://pypi.org/project/jev-compatible-server/0.1.0/> |
| **`edgejev`** v0.2.1 | ONNX (CPU only) | 15.6 ms/q (int8) | <https://pypi.org/project/edgejev/> |
| **`laya-mnn`** v0.1.0 | MNN (Alibaba) — CPU, no PyTorch | Apple Silicon CPU ~1.3s | <https://pypi.org/project/laya-mnn/> |

### 5.9 핵심 통합 패턴
1. **Jev vs Laya 도구 호출 표면은 의도적으로 동일** — `noul`/`choice`/`score`, 보정 확률. `laya-serve`가 Jev-형 API 노출하여 모든 TypeSafe SDK, `kedi-typesafe`, `laya-mcp`, `edgejev`, Pydantic AI, LangChain이 baseURL 스왑만으로 작동
2. **결정 모델 MCP 서버 3가지 형태**:
   - 충실한 모든 프리미티브 서버 (typesafe-mcp, jev-mcp-server)
   - 워크플로우 형상 서버 (jev-mcp by burnigtm: 6 도구)
   - Eval-first 측정 서버 (jev-eval-mcp)
3. **인증**: 모두 `TYPESAFE_API_KEY` (Jev) 또는 로컬 파일/`localhost:8787` (Laya)
4. **공식 Cursor 확장 또는 Windsurf 플러그인 없음** — 모두 MCP 또는 baseURL 스왑
5. **CometAPI** 명시적으로 Jev 아직 미게재
6. **Hugging Face**: Laya는 있음, Jev (TypeSafe)는 **없음** — TypeSafe의 HF org는 무관한 Step-5 라인만 호스트

### 5.10 10분 내 사용법
- **Jev**: <https://console.typesafe.ai> 가입 → `TYPESAFE_API_KEY` 발급 → `claude mcp add jev --env TYPESAFE_API_KEY=… -- npx -y jev-agent-mcp` 또는 `uvx jev-mcp-server install claude-code` 또는 `pip install langchain-typesafe`
- **Laya**: `pip install laya-mcp[mcp] && laya-mcp serve` + `laya-mcp install` — API 키 0개, 자체 GPU/CPU에서 실행