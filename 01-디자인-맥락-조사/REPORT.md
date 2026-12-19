# "Laya"와 "Jev" 디자인 도구 조사 — 종합 보고서

**조사 일자**: 2026-09-23
**조사 범위**: AI/디자인 영역에서 "Laya"와 "Jev"라는 명칭의 존재 여부, Figma/웹디자인 활용 흔적, 오픈소스 프로젝트
**조사 방법**: 6개 병렬 서브에이전트 (librarian) — 영문/한글 웹, GitHub, Figma Community, 디자인 도구 랜드스케이프
**백업 파일**:
- `raw/laya-raw-findings.md` (19개 출처)
- `raw/jev-raw-findings.md` (14개 출처)

---

## 핵심 결론 (TL;DR)

| 이름 | 실제 정체 | 디자인 도구인가? |
|---|---|---|
| **Jev** | TypeSafe AI의 "System One" 의사결정 모델 (2026-09-15 출시) | ❌ 아니오 — **결정/라우팅 AI 모델**. 단, Vercel Labs의 `json-render`를 통해 generative UI에서 컴포넌트 선택에 활용됨 |
| **Laya** | 명확한 단일 정체성 없음 — 최소 6개의 서로 다른 제품이 같은 이름 사용 | ❌ 아니오 — 어느 것도 **스탠드얼론 디자인 AI 도구**가 아님 |

**두 이름 모두 LLM이 아닌 새로운 카테고리 AI — "typed-decision models" (타입화된 의사결정 모델)** — 의 일원이며, 이들이 디자인 영역에서 자주 보이는 이유는 **Vercel Labs의 json-render 통합** 때문이지, 두 모델 자체가 디자인 도구이기 때문이 아닙니다.

---

## 1. Jev — 진짜 새 AI 모델 (2026-09-15 출시)

### 정체성
- **TypeSafe AI** (샌프란시스코, 2024 설립)
- **창업자**: Diogo Almeida — OpenAI 출신, ChatGPT의 RLHF 공동 발명자
- **자금**: DCVC 주도 $40M 시드 라운드
- **이름 유래**: 19세기 영국 경제학자 William Stanley Jevons (Jevons paradox)

### 작동 방식
- **카테고리**: System One 결정 모델 (Kahneman의 System 1 사고 모델 차용)
- **출력**: 텍스트 ❌ / 타입화된 결정(Choice, Score, Noul) ✅ + 보정된 확률
- **아키텍처**: Transformer 기반, 합성 데이터로만 학습, RLCD (Reinforcement Learning for Calibrated Decisions) 방식
- **가중치/논문**: TypeSafe가 공식 공개하지 않음 (외부에서는 오픈 LLM 위에 구축됐을 가능성 추정)

### 가격 / 성능
- **가격**: $0.042 / 백만 입력 토큰, 출력 무료
- **지연**: 70-500ms / 호출
- **주장**: 기존 LLM 대비 193배 빠르고 445배 저렴 (Tom's Hardware)
- **Vercel 발표**: "역사상 가장 빠르게 사용량이 증가한 유료 모델" (GPT-5.6 제품군 대비 2배, DeepSeek V4.1 Flash 대비 4배, Fable 5.1 대비 6배)

### 디자인 도구와의 연결 (실제 흔적)
이 부분이 사용자가 "Jev = 디자인 도구"로 인식하게 된 직접 원인입니다:

1. **Vercel json-render 통합** (2026-09-18, v0.21.0)
   - URL: <https://json-render.dev/docs/jev>
   - 작동 원리: 개발자가 디자인 시스템 카탈로그(컴포넌트 이름, props, state, action 바인딩)를 제공 → Jev가 어떤 컴포넌트를 어떤 순서로 배치할지 결정
   - 성능 비교: 동일 train-ticket UI에서 JSON-L 모드 3.21초 vs Jev 0.88초
   - **개발자 인용**: "An LLM creates. Jev chooses."

2. **Figma 음성 제어 데모** (2026-09-18, 커뮤니티)
   - URL: <https://hermes-ai.net/jev/case/2100845388655960112/>
   - Mikegee의 실험: Jev + json-render + 로컬 transcription 모델로 음성 → Figma UI 생성
   - 라운드트립 200-300ms, 총 비용 $0.01
   - **중요**: Figma Community에 정식 Jev 플러그인은 존재하지 않음. 해킹/데모 수준

3. **한국어 커버리지** (15+ 기사)
   - 가장 디자인 관련성 높은 것: <https://www.hosu-news.com/news/articleView.html?idxno=115346>
   - 제목: "차세대 앱, 고정 인터페이스 벗어날까? Jev, 실시간 UI 재구성 능력 선보여"
   - Vercel json-render 통합 다룸

### 1차 출처 (Primary Sources)
- TypeSafe 공식 블로그: <https://typesafe.ai/blog/introducing-system-one-models-and-jev>
- TypeSafe 한국어 개발자 문서: <https://jevai.dev/ko/>
- Wikipedia: <https://en.wikipedia.org/wiki/Jev_(AI_model)>
- Latent.Space 팟캐스트 (창업자 인터뷰): <https://www.latent.space/p/jev>
- TechCrunch: <https://techcrunch.com/2026/09/18/a-new-kind-of-ai-model-from-a-chatgpt-inventor-is-thrilling-developers/>

### 호스팅 / 통합
- AutoJev (MCP 래퍼): <https://autojev.ai/>
- Venice AI (API): <https://venice.ai/lp/jev>
- 도메인: jev.ai ($44,995에 TypeSafe 구매)
- 커뮤니티 레지스트리: <https://jevmade.com/>

---

## 2. Laya — 명확한 단일 정체성 없음

"Laya"는 단일 제품이 아니라 **최소 6개의 서로 다른 제품**이 같은 이름을 사용합니다. 그 중 어느 것도 스탠드얼론 디자인 AI 도구가 아닙니다.

### 2-1. 사용자 혼동 가능성 (확률순)

| 순위 | 정체 | 확률 | 이유 |
|---|---|---|---|
| 1 | **Laiya.ai** (영국 London 웹사이트 블루프린트 AI) | **높음** | 철자 1글자 차이, 동일 산업(웹디자인), 동일 4글자 어근 |
| 2 | **Layera** (Figma 플러그인, 이미지 → 편집 가능 레터) | **높음** | 철자 2글자 차이, Figma 정확 컨텍스트 |
| 3 | **LayaIdea** (LayaAir/Layabox 엔진 내 AI 디자인 도구) | **중상** | LayaAir는 100만+ 개발자 규모. LayaIdea는 엔진 IDE 내 AI 에셋 생성 도구 (실제 존재) |
| 4 | **dMaya** (Vibe 디자인 플랫폼) | **중하** | 음성 혼동 (Maya / Laya). "Describe → UI 생성" |
| 5 | **Laya (Convai Innovations)** 2026-09-18 출시 | **낮음** | 오픈소스 결정 모델. 디자인 도구 아님 |
| 6 | Laya (그 외 5개 제품: growlaya, sooqna, taglayer, laya.work, aayushch/laya) | **낮음** | 실재하지만 디자인 카테고리 아님 |

### 2-2. LayaIdea — 가장 실재하는 "Laya 디자인 도구" 후보

LayaAir/Layabox는 중국 2D/3D H5 게임 엔진으로, **2023년 11월 v3.1부터 AIGC 기능 통합**을 시작했습니다:

- **Layabox 공식**: <https://layabox.com/?language=en>
- **LayaAir 엔진**: <https://layaair.layabox.com/>
- **LayaIdea 문서** (AI 기능): <https://layaair.com/3.4/doc/basics/developmentEnvironment/LayaIdea/readme.html>
- **LayaAir GitHub**: <https://github.com/layabox/LayaAir>
- **공식 인용**: "LayaAir engine actively embraces AI and has built-in AIGC framework, providing AI creation generation, AI control IDE, AI customer service and other products."

LayaIdea는 LayaAir IDE 내에서 **2D 이미지 및 3D 모델을 AI로 생성**하는 게임 에셋 도구입니다. **스탠드얼론 디자인 도구는 아니지만**, 사용자가 "Laya 디자인 도구"라는 인상으로 접했을 가능성이 가장 높은 실제 후보입니다.

### 2-3. Laiya.ai — 사용자 혼동 가능성 1순위

- **URL**: <https://laiya.ai/>
- **LinkedIn**: <https://linkedin.com/company/laiya>
- **케이스 스터디**: <https://makeitclear.com/work/enhancing-online-strategy-for-small-business-success-with-laiya-ai/>
- **설립**: 2023, London HQ
- **인용**: "Use AI to build a website blueprint... Answer three simple questions, and Laiya's AI will create a custom plan for success."
- **케이스 스터디**: "Make it Clear and Bluefuse collaborated to develop Laiya, an AI-powered tool designed to simplify and enhance the web design process."

철자 "Laiya"와 "Laya"는 1글자 차이, 동일 발음, 동일 산업(웹디자인), 동일 4글자 어근 — 사용자 혼동 가능성 가장 높음.

### 2-4. Layera — Figma 플러그인

- **URL**: <https://www.figma.com/community/plugin/1675074682403740910/layera-ai-image-to-editable-layers>
- **Plugin ID**: 1675074682403740910
- **인용**: "Layera – AI Image to Editable Layers. AI-powered tools you can run right on canvas."

"Layera"와 "Laya"는 2글자 차이(era 추가). 정확한 Figma 컨텍스트에서 사용자 혼동 가능성 높음.

### 2-5. Laya (Convai Innovations) — 오픈소스 결정 모델

Laya의 가장 "AI"다운 후보이지만 디자인 도구는 아님:

- **Hugging Face**: <https://huggingface.co/convaiinnovations/laya>
- **PyPI**: <https://pypi.org/project/laya/>
- **비교 글 (dev.to)**: <https://dev.to/techaiwire/laya-is-a-421m-open-weights-answer-to-jev-4n97>
- **Jev vs Laya**: <https://dev.to/jamilxt/jev-vs-laya-the-same-ai-idea-one-closed-and-one-open-3c6e>
- **리뷰 (eesel.ai)**: <https://www.eesel.ai/blog/laya-ai-review>
- **인용**: "Laya is an open-source, non-autoregressive System 1 decision model: give it a state (text, email, ticket, or JSON document) and typed questions, and it returns typed answers with mathematically calibrated probabilities and confidence scores. It never generates text, eliminating parsing errors and hallucinations. Backbone: ModernBERT-large (395M, fully fine-tuned, bidirectional), plus a decision head... 421M parameters total."
- **출시**: 2026-09-18, Apache 2.0
- **성능**: 33-38ms p50 지연
- **용도**: 티켓 라우팅, 스팸/피싱 분류, 프롬프트 인젝션 분류, 긴급도 분류

흥미롭게도 Convai Innovations 창업자 Nandakishor Mukkunnoth는 2025년 3월 arXiv:2503.23303 (확률 예측 RL 논문)을 먼저 출판했고, 2026년 9월 TypeSafe AI가 "획기적 발견"으로 Jev를 발표한 직후 오픈소스 Laya를 공개했습니다. **Laya는 Jev의 오픈 가중치 대응 모델로 포지셔닝됩니다**.

### 2-6. 그 외 5개 "Laya" 제품

| 제품 | URL | 카테고리 |
|---|---|---|
| **LAYA AI 마케팅 에이전시** (캐나다) | <https://growlaya.com/> | 브랜드/마케팅 서비스 |
| **Sooqna Laya** (인테리어 어시스턴트) | <https://sooqna.co/pages/laya-ai-interior-designer> | 인테리어 쇼핑 |
| **Taglayer Laya** (퍼스널라이제이션) | <https://www.taglayer.com/products/laya> | 마케팅 자동화 |
| **Laya.work** (프로젝트 관리) | <https://www.laya.work/> | PM 도구 ("for designers" 서브 기능 포함) |
| **aayushch/laya** (노티피케이션 허브) | <https://github.com/aayushch/laya> | 생산성 AI |

---

## 3. Jev와 Laya의 진짜 공통점 — 동일 AI 카테고리

Jev와 Laya가 동시에 조명된 진짜 이유는 둘 다 **"typed-decision model"** 이라는 새로운 AI 카테고리에 속하기 때문입니다:

| 항목 | Jev | Laya |
|---|---|---|
| 카테고리 | System One 결정 모델 | System 1 결정 모델 (오픈) |
| 라이선스 | 폐쇄 (API only) | 오픈 (Apache 2.0) |
| 출시 | 2026-09-15 | 2026-09-18 (Jev 대응) |
| 아키텍처 | Transformer (내부 비공개) | ModernBERT-large (395M) + decision head, 421M |
| 학습 | 합성 데이터 + RLCD | RL 기반 |
| 출력 | Choice / Score / Noul + 확률 | 타입화된 답변 + 보정된 확률 |
| 용도 | 티켓 분류, 라우팅, 가드레일 | 스팸/피싱 분류, 프롬프트 인젝션 감지 |
| 가격 | $0.042/M 입력 토큰 | 무료 (자체 호스팅) |
| 지연 | 70-500ms | 33-38ms |

---

## 4. 디자인 영역에서의 실제 흔적

### Figma Community
- **"Laya"**: 플러그인 ❌ / Community **file** 1개 존재 (<https://www.figma.com/community/file/1634259151478350078/laya>, 5 사용자)
- **"Jev"**: 플러그인 ❌ / 음성 제어 데모만 존재 (<https://hermes-ai.net/jev/case/2100845388655960112/>)
- **"Laymage"** (근접 매치): <https://www.figma.com/community/plugin/1623281861916243504/laymage-organize-elements>
- **"Layera"** (근접 매치, AI 이미지 → 레터): <https://www.figma.com/community/plugin/1675074682403740910/layera-ai-image-to-editable-layers>

### 웹디자인 영역
- **Jev × json-render** (Vercel Labs): 가장 직접적인 디자인 도구 통합 (<https://json-render.dev/docs/jev>)
- **Laiya.ai**: 웹사이트 블루프린트 AI (철자 1글자 차이)
- **dMaya**: Vibe 디자인 플랫폼 (음성 혼동 후보)

### GitHub 오픈소스
- **Laya 관련**: `layabox/LayaAir` (H5 게임 엔진), `aayushch/laya` (노티피케이션 허브), `learn315/layaTree` (Laya 디버그 Chrome 확장)
- **Jev 관련**: 모두 무관 — `cyber-jev/cyberjev-portfolio-site`, `jevajs/Jeva` (FiveM 튜토리얼) 등
- 디자인 도구 카테고리에 해당하는 **단일 GitHub 레포지토리도 없음**

---

## 5. 사용자 명확화 권장 질문

사용자가 다음 중 어떤 맥락에서 "Laya"/"Jev"를 접했는지 파악하면 정확한 안내가 가능합니다:

1. **Figma 플러그인 맥락인가?** → **Layera** (Laya 혼동) 또는 커뮤니티 음성 데모 (Jev)
2. **웹사이트/랜딩페이지 생성기 맥락인가?** → **Laiya.ai** (Laya 혼동)
3. **게임/3D 엔진 맥락인가?** → **LayaAir/Layabox + LayaIdea** (Laya 혼동)
4. **2026년 9월 AI 뉴스 기사 맥락인가?** → **Jev** (TypeSafe AI) + **Laya** (Convai Innovations) — 둘 다 결정 모델
5. **마케팅/생산성 브랜드 맥락인가?** → Laya (growlaya, taglayer, sooqna, laya.work, aayushch/laya) 중 하나

---

## 6. 디자인 AI 랜드스케이프 참조 (2026)

조사 시점 기준, 실제 사용되는 주요 AI 디자인 도구 카테고리:

- **이미지 생성**: Midjourney, Adobe Firefly, OpenAI GPT Image, Ideogram, Recraft (네이티브 SVG), Stable Diffusion, FLUX, Leonardo, Lummi
- **UI/UX 생성기**: Figma Make, Google Stitch (구 Galileo), Uizard, Subframe, Magic Patterns
- **AI 웹디자인**: Framer, Webflow AI, Wix Harmony, Squarespace Blueprint, Relume
- **브랜드/로고**: Looka, Brandmark, Tailor Brands, LogoAI, LOGO.com, Namecheap, Canva
- **Figma 플러그인**: Figma Make, Magician, Builder.io, Recraft, Magic Patterns, Khroma, Spline
- **디자인→코드**: Vercel v0, Lovable, Bolt.new, Builder.io, Anima, Locofy, TeleportHQ, Polymet, Cursor

---

## 7. 0건 검색 결과 (투명성 기록)

아래 쿼리는 모두 0건이었습니다 — 결과 부재 자체가 "디자인 도구로 존재하지 않는다"는 강한 증거입니다:

| 쿼리 | 결과 |
|---|---|
| `site:github.com "laya" design Figma` | 0 |
| `site:github.com "jev" design Figma` | 0 |
| `site:github.com "laya-ai" OR "layaai"` (디자인 맥락) | 0 |
| `site:github.com "jev-ai" OR "jevai"` | 0 |
| `"Laya AI 디자인"` (한글) | 0 |
| `"Laya AI 피그마"` (한글) | 0 |
| `"Laya AI 웹디자인"` (한글) | 0 |
| `"Jev AI 디자인"` (한글) | 0 (호수뉴스 UI 구성 기사 1건 외) |
| `"Jev AI 피그마"` (한글) | 0 |
| `"Jev AI 웹디자인"` (한글) | 0 |
| `site:figma.com community plugin Laya` | 0 |
| `site:figma.com community plugin Jev` | 0 |
| `https://www.figma.com/api/community_plugins/search?query=laya` | HTTP 404 (공개 API 아님) |
| `https://www.figma.com/api/community_plugins/search?query=jev` | HTTP 404 (공개 API 아님) |
| `site:brunch.co.kr "AI 디자인" (Laya/Jev)` | 0 |
| `site:tistory.com "AI 디자인 도구" (Laya/Jev)` | 0 |

---

## 8. 1차 출처 백업 위치

모든 인용과 URL은 다음 파일에 원문과 함께 보존됨:
- `research/laya-jev-design/raw/laya-raw-findings.md` (19개 출처)
- `research/laya-jev-design/raw/jev-raw-findings.md` (14개 출처)

각 항목에 출처 URL, 발췌(excerpt), 관련성 분류, 검증 일자가 기록되어 있습니다.