# Jev — Raw Research Findings

**Date**: 2026-09-23
**Research target**: "Jev" as an AI-like design/web/Figma tool (NOT an LLM)
**Status**: **Real product** (TypeSafe AI's "System One" decision model, launched 2026-09-15). NOT a design tool, but connected to design via Vercel's `json-render`.

---

## 1. Jev (TypeSafe AI) — Primary source / official launch

- **Official blog**: <https://typesafe.ai/blog/introducing-system-one-models-and-jev>
- **Author**: Diogo Almeida (ex-OpenAI, co-inventor of RLHF for ChatGPT)
- **Founded**: TypeSafe AI, San Francisco, 2024
- **Funding**: $40M seed led by DCVC
- **Launch date**: 2026-09-15 (early access)
- **Excerpt**: "After two years in stealth… I am beyond excited to announce that today, TypeSafe AI is releasing our first System One Model… Our first public model is Jev, available today in early access. Jev achieves similar levels of intelligence on System One tasks compared to existing LLMs, while being two orders of magnitude faster and more efficient. While Jev gives up string generation, it's optimized for structured outputs and can't hallucinate."
- **Architecture**: Transformer-based, trained on synthetic data via "Reinforcement Learning for Calibrated Decisions" (RLCD). TypeSafe has NOT published exact architecture, weights, or technical paper.
- **Naming etymology**: After 19th-century English economist William Stanley Jevons (Jevons paradox).
- **Pricing**: $0.042 / million input tokens, output free
- **Latency**: 70–500 ms per call
- **Interface primitives**: `choice`, `score`, `noul` (yes/no probability)

## 2. Wikipedia — Canonical reference entry

- **URL**: <https://en.wikipedia.org/wiki/Jev_(AI_model)>
- **Excerpt**: "Jev is a proprietary artificial intelligence model developed by TypeSafe AI, a San Francisco–based company founded in 2024. It was released in limited early access on 15 September 2026… TypeSafe has not published Jev's exact architecture, weights, or a technical paper. The company describes the model as transformer-based and trained exclusively on synthetic data. The method of training is Reinforcement Learning for Calibrated Decisions (RLCD)."

## 3. Mainstream tech press coverage

- **TechCrunch (2026-09-18)**: <https://techcrunch.com/2026/09/18/a-new-kind-of-ai-model-from-a-chatgpt-inventor-is-thrilling-developers/>
- **Excerpt**: "ChatGPT broke Diogo Almeida's heart… Two years ago, Almeida left OpenAI to start TypeSafe AI… This week, the company released a new transformer-based model, Jev, that is not a large language model (LLM). It doesn't output text, but instead produces probabilities, or what the company calls 'calibrated decisions.'"
- **Tom's Hardware (2026-09-21)**: <https://www.tomshardware.com/tech-industry/artificial-intelligence/typesafe-ais-jev-offers-an-alternative-to-llms-that-claims-to-be-193x-faster-and-445x-cheaper-system-one-type-model-is-bespoke-for-probabilistic-decision-making>
- **Excerpt**: "Last week saw the debut of TypeSafe AI's Jev, its first 'System One' model. Rather than chatting with users like conventional LLMs, it's strictly designed for statement evaluation and decision-making, for programming purposes."
- **Latent.Space podcast (2026-09-21)**: <https://www.latent.space/p/jev>
- **Excerpt**: "In a launch video now viewed ~40M times… Diogo introduced Jev and it immediately took over the AI timeline… Diogo [says] Jev is named after Jevons Paradox… We will always, like, care so much about data. To me, model capabilities means data."

## 4. Official TypeSafe explainer

- **URL**: <https://www.jevtypesafeai.com/what-is-jev>
- **Excerpt**: "Jev is the first System One model from TypeSafe AI. Instead of writing text like a chatbot, it reads your program's state and returns a typed, calibrated decision — a choice, a score, or a yes/no probability… System One is the fast, intuitive judgment… The model is named for Kahneman-style fast thinking; the technology is named for Jevons."

## 5. Hosting surfaces / integrations

- **AutoJev (MCP wrapper)**: <https://autojev.ai/>
- **Excerpt**: "Jev is TypeSafe AI's System One model for typed decisions inside software."
- **Venice AI host**: <https://venice.ai/lp/jev>
- **Excerpt**: "A System One decision model on Venice. Send shared context and ask one or many yes/no, choice, or scoring questions. Jev returns probabilities and confidence your application can act on, without generating prose or repairing JSON."
- **Domain (jev.ai)**: <https://domainseek.ai/news/jev-ai-sold-for-44995>
- **Excerpt**: "The short .ai domain JEV.ai has sold for $44,995 via Atom.com, as reported on September 15, 2026."
- **JevMade community registry**: <https://jevmade.com/>
- **Excerpt**: "Jev is the first System One model — it doesn't write text, it decides…"
- **Jev Engineering explainer (2026-09-19)**: <https://madewithjev.com/what-is-jev-engineering>
- **Excerpt**: "Jev Engineering is a way to build AI agents: an LLM writes, Jev decides, and code acts."

## 6. **REAL design tool connection — Vercel json-render + Jev**

- **Vercel json-render docs**: <https://json-render.dev/docs/jev>
- **Excerpt**: "Jev is a decision model from TypeSafe AI. It chooses among discrete options instead of writing free-form text. json-render turns those choices into a normal flat `Spec`, which your existing renderer, component registry, and action handlers can use… Your app supplies atomic element candidates: component names, concrete props, state bindings, and allowed action bindings. Jev selects which to include, their order, and their placement. The platform controls the available capabilities and design system. The composer never executes actions."
- **Press (2026-09-20)**: <https://theterminal.space/software/vercel-json-render-jev-integration>
- **Excerpt**: "Version 0.21.0 of the generative-UI framework adds a TanStack Start renderer and an experimental composition mode built on Jev… json-render is what Vercel calls a 'generative UI' framework… the Jev option specifically carries an 'unreleased' label."
- **Performance metric**: default JSONL mode 3.21s vs Jev 0.88s on same train-ticket interface
- **Chris Tate demo**: <https://jevable.com/project/2101022101750571357>
- **Excerpt**: "New experiment: json-render + jev. The future Generative UI is instant. Your components, your actions, your design system. Rendered in milliseconds."
- **Date**: 2026-09-18

## 7. **REAL Figma connection — voice control demo**

- **Mikegee demo (2026-09-18)**: <https://hermes-ai.net/jev/case/2100845388655960112/>
- **Excerpt**: "Controlling Figma with voice using Jev from @typesafeai. Total cost from first line of code to recording this video: $0.01."
- **Origin thread**: "Designing at the speed of voice… Speaking the layout into existence with Jev, @shadcn and a local transcription model."
- **Round trip**: 200–300 ms
- **Note**: NO first-party Figma plugin named "Jev". This is a community hack using Jev + json-render + transcription to drive Figma-like UIs.

## 8. Generative UI / Design System framing

- **Substack (2026-09-21)**: <https://johnrodrigues.substack.com/p/what-is-jev-how-its-changing-generative>
- **Excerpt**: "A new AI model called Jev is gaining attention for making fast, structured decisions. Here's what it means for generative UI and why AI-ready design systems matter more than ever… 'An LLM creates. Jev chooses.'"
- **This is most likely source of user's "Jev in design/web/Figma" context.**

## 9. Korean-language coverage (extensive)

- **호수뉴스 (Korean)**: <https://www.hosu-news.com/news/articleView.html?idxno=115346>
- **Korean title**: "차세대 앱, 고정 인터페이스 벗어날까? Jev, 실시간 UI 재구성 능력 선보여"
- **Excerpt**: "Jev는 AI가 실시간으로 애플리케이션 인터페이스를 구성하도록 돕는 기술로, 차세대 앱 개발의 새로운 가능성을 열어가고 있다. 기존 애플리케이션들이 고정된 인터페이스를 가졌던 것과 달리, Jev는 컴포넌트의 순서와 배치를 동적으로 결정하여 사용자가 필요로 하는 화면을 실시간으로 재구성하는 방식을 채택한다."
- **Note**: Most design-relevant Korean article (covers Jev's UI composition demo via json-render)
- **AI타임스 (Korean)**: <https://www.aitimes.com/news/articleView.html?idxno=215416>
- **Korean title**: "'환각·타입 오류 없다'...오픈AI 출신, 의사결정 특화 AI '제브' 선보여"
- **Excerpt**: "타입세이프 AI(TypeSafe AI)는 2년간의 비공개 개발과 기술적 난제를 거쳐 첫 번째 '시스템 원(System One) 모델' 제브를 선보였다. 시스템 원 모델은 자연어 생성 자체보다 소프트웨어 자동화에 필요한 빠르고 구조화된 의사결정에 초점을 맞춘 새로운 유형의 프론티어 AI 모델이다."
- **ZDNet Korea**: <https://zdnet.co.kr/view/?no=20260920215302>
- **Korean title**: "[안광섭 AI 진테제] Jev, 역사상 가장 빠르게 사용량이 증가한 유료 모델"
- **Excerpt**: "버셀(Vercel)은 Jev가 역사상 가장 빠르게 사용량이 증가한 '유료'모델이라고 공식 발표했다. 이는 GPT-5.6 제품군의 2배, DeepSeek V4.1 Flash 4배, Fable 5.1의 6배가 넘는 수치이다."
- **개발세발 (tistory)**: <https://3onk.tistory.com/entry/typesafe-ai-jev-ai-gateway-sep2026>
- **AI매터스**: <https://aimatters.co.kr/ai-tool/52674/>
- **nextplatform.net**: <https://nextplatform.net/jev-ai-return-decisions-not-verbal-responses/>
- **Ofox.ai**: <https://ofox.ai/ko/blog/jev-ai-guide-pricing-use-cases/>
- **CometAPI**: <https://www.cometapi.com/ko/models/typesafe-ai/jev/>
- **Stork.AI**: <https://www.stork.ai/blog/ko/meet-jev-the-ai-that-thinks-fast>
- **Jev AI 공식 (Korean)**: <https://jevai.dev/ko/>
- **newland435.tistory**: <https://newland435.tistory.com/205>
- **memoryhub.tistory**: <https://memoryhub.tistory.com/entry/TypeSafe-Jev-모델이란-글-대신-결정을-내놓는-System-One-AI>

## 10. Possible confusion source — Vev (vev.design)

- **URL**: <https://www.vev.design/>
- **Excerpt**: "Vev is the AI-powered visual editor for enterprise teams. Build and publish interactive content that drives real engagement, not just impressions… Describe what you need and Vev AI generates a fully editable, on-brand layout instantly."
- **HQ**: Oslo, Norway
- **Note**: Real, established no-code CMS visual editor. Completely unrelated to Jev — different founders, tech, customer base. Spelling proximity (Vev ↔ Jev) is the only connection.

## 11. GitHub repos with "jev" — all unrelated

- **cyber-jev/cyberjev-portfolio-site**: <https://github.com/cyber-jev/cyberjev-portfolio-site>
- **jevajs/Jeva** (FiveM tutorials, 221★): <https://github.com/jevajs/Jeva>
- **jev1234/* (personal AI mirrors)**: <https://github.com/jev1234>
- **jev-on/* (personal learning)**: <https://github.com/jev-on>
- **jeveinzhai/* (personal repos)**: <https://github.com/jeveinzhai>

## 12. Figma Community — zero plugin presence

- **Search**: `site:figma.com community plugin Jev` → 0 plugin matches
- **Figma API**: `https://www.figma.com/api/community_plugins/search?query=jev` → HTTP 404 (not publicly accessible)
- **Conclusion**: No first-party Figma plugin named "Jev" exists

## 13. Other disambiguation noise

- **Jev Designs (D&B listing)**: <https://b.assets.dandb.com/businessdirectory/jevdesigns-huntington-ny-10895168.html>
- **Note**: Wallcovering retail business in Huntington, NY since 1988. Not AI.
- **Jev Mendez (LinkedIn)**: <https://www.linkedin.com/jevmendez>
- **Note**: Product Designer at Ki Insurance. Person, not tool.

## 14. Zero-result searches documented

| Query | Result |
|---|---|
| `site:github.com "jev" design Figma` | 0 — only cyber-jev portfolio + jevajs FiveM tutorials |
| `site:github.com "jev-ai" OR "jevai"` | 0 results |
| `site:github.com jev plugin figma` | 0 results |
| `"Jev AI 피그마"` (Korean) | 0 results |
| `"Jev AI 웹디자인"` (Korean) | 0 results |
| `"AI 디자인 도구 Jev"` (Korean) | 0 results |
| `site:figma.com community plugin Jev` | 0 plugin matches |
| `https://www.figma.com/api/community_plugins/search?query=jev` | HTTP 404 |