# design-laya

> Laya(Jev 계열 오픈소스 결정 모델)를 활용한 디자이너/기획자 생산성 도구 연구 프로젝트

Last updated: 2026-12-20

**Status**: 조사 + 아이디어 분석 단계 (구현 미착수)
**License**: Research documentation only — model weights/libraries는 Apache 2.0 등 원 라이선스 따름

---

## 프로젝트 개요

Laya와 Jev는 둘 다 LLM이 아닌 **"타입화된 의사결정 모델(Typed-Decision Model)"** 입니다. 이 저장소는 다음을 문서로 정리한 연구 기록입니다.

1. **Laya/Jev가 무엇인지 조사** (디자인 맥락 + 모든 분야 실무 활용)
2. **디자이너/기획자에게 어떤 도구로 활용할 수 있는지 분석** (7가지 아이디어)
3. **가장 유망한 아이디어 선정** — **컴포넌트 선택기** (미리 만들어진 UI 컴포넌트 중 선택)
4. **실현 가능성과 위험성을 정직하게 분석**

## 주요 내용

### 핵심 발견 (3줄 요약)

1. **Jev/Laya는 LLM이 아님** — "텍스트 생성 ❌, 결정만 함" (Choice/Score/Noul)
2. **Jev는 폐쇄형 (API)**, **Laya는 오픈소스 (Apache 2.0)** — 파인튜닝 가능 여부로 결정
3. **디자인 도구로 활용 시**: **컴포넌트 선택기**가 가장 유망 (코드 생성 ❌, 미리 작성된 컴포넌트 선택 ✅)

### Laya vs Jev 핵심 차이

| 항목 | Jev (TypeSafe AI) | Laya (Convai Innovations) |
|---|---|---|
| 출시 | 2026-09-15 | 2026-09-18 |
| 라이선스 | 폐쇄 API | **Apache 2.0** |
| 가격 | $0.042/1M 입력 토큰 | **$0** (자체 호스팅) |
| 가중치 | 미공개 | 공개 (Hugging Face) |
| 최대 선택지 | **255개** | **20개 이하** 권장 |
| 파인튜닝 | ❌ | **✅** (Kaggle 노트북 무료) |
| 한국어 | 미공개 벤치마크 | MASSIVE intent 0.490 |
| Latency | 236-276 ms | **32.8 ms** (T4) |

### 분야별 실무 활용 사례 (조사에서 발견)

| 분야 | 가장 강한 증거 |
|---|---|
| **고객지원** | eesel **93% triage 정확도** (n=284), Vercel 자체 사용 |
| **개발자 도구** | git-jev (80ms p50), LangChain ModelRouterMiddleware, 8+ MCP 서버 |
| **핀테크** | ActionBox 라이브 환불 데모, **검증된 핀테크 프로덕션 0건** |
| **헬스케어** | 약국 통제물질 (1,080 라운드 **0 오답**), 약물 발견 검증 |
| **한국** | **검증된 엔터프라이즈 프로덕션 0건**, 2개 오픈소스 (kev, KASI) |

### 최종 아이디어: 컴포넌트 선택기

| ❌ 이러지 않음 | ✅ 이렇게 함 |
|---|---|
| Laya가 코드 생성 | Laya가 **미리 만들어진 컴포넌트** 선택 |
| 새 HTML/CSS 작성 | **파일로 저장된 컴포넌트** 선택 |
| "자동 생성기" | **컴포넌트 조립/배치 추천 도구** |

작동 흐름:

```
[1단계: 데이터셋 구축]
유명 웹 디자인 N개 → LLM 섹션별 분석 → 미리 작성된 컴포넌트 매핑
↓
[2단계: Laya 파인튜닝]
"섹션 설명" → "컴포넌트 ID 선택" 학습
↓
[3단계: 추론]
새 요구사항 → LLM 섹션 분석 → Laya 컴포넌트 선택 → Python 조립
```

컴포넌트 권장 구성 (12개 예시):

| 거친 단위 | 변형 |
|---|---|
| Hero | Hero_Modern, Hero_Bold, Hero_Minimal |
| Features | Features_Grid, Features_List |
| Testimonials | Testimonials_Carousel, Testimonials_Grid |
| Pricing | Pricing_Simple, Pricing_Table |
| CTA | CTA_Banner, CTA_Inline |
| Footer | Footer_Standard, Footer_Mega |

진행 전 확인 체크리스트:

1. ☐ **컴포넌트 후보 20개를 미리 정의할 수 있는가?** (가장 중요)
2. ☐ **유명 웹 디자인 50개에서 학습 데이터를 추출할 의향이?**
3. ☐ **디자이너가 매번 검증할 의향이?**
4. ☐ **연간 유지보수 시간을 투입할 수 있는가?**

주요 위험 4가지:

1. **디자인 다양성 파괴** (가장 큰 위험 — 평균 회귀)
2. **LLM 섹션 분석 병목** (시간·비용의 95% 차지)
3. **데이터셋 구축 비용** (25-50시간 라벨링 작업)
4. **디자인 트렌드 변화** (분기별 재학습 필요)

---

## 사용법 / 실행 방법

- 이 저장소는 **조사·분석 문서만 포함**하며 실행 가능한 코드, 빌드, 설치 절차가 없습니다.
- 저장소를 clone한 뒤 아래 순서로 Markdown 문서를 읽으면 됩니다.

```bash
git clone https://github.com/ezreal12/design-laya.git
cd design-laya
```

읽는 순서 제안:

1. `01-디자인-맥락-조사/REPORT.md`
2. `02-모든-분야-실무-조사/REPORT.md`
3. `03-디자이너-도구-아이디어/DESIGNER-TOOLS-IDEAS.md`

---

## 저장소 구조

```
design-laya/
├── README.md                          (이 파일)
├── .gitignore
├── 01-디자인-맥락-조사/                # 첫 번째 조사: 디자인 영역 활용 흔적
│   ├── REPORT.md                        (246줄 종합)
│   └── raw/
│       ├── jev-raw-findings.md          (Jev 디자인 맥락 출처 19개)
│       └── laya-raw-findings.md         (Laya 디자인 맥락 출처 14개)
├── 02-모든-분야-실무-조사/              # 두 번째 조사: 분야별 실무 활용
│   ├── REPORT.md                        (554줄 종합)
│   └── raw/
│       ├── jev-fields-raw.md            (고객지원/개발자/핀테크/헬스케어/MCP)
│       ├── laya-oss-raw.md              (오픈소스 사용 사례 + 비교)
│       ├── benchmarks-limits-raw.md     (벤치마크 + 비평 + 한계)
│       └── korean-cases-raw.md          (한국어 사례 30건)
└── 03-디자이너-도구-아이디어/           # 아이디어 분석
    └── DESIGNER-TOOLS-IDEAS.md          (7가지 도구 + 컴포넌트 선택기 분석)
```

### 상세 문서

| 문서 | 내용 | 줄 수 |
|---|---|---|
| `01-디자인-맥락-조사/REPORT.md` | 디자인 맥락 종합 | 246 |
| `02-모든-분야-실무-조사/REPORT.md` | 모든 분야 실무 활용 종합 | 554 |
| `03-디자이너-도구-아이디어/DESIGNER-TOOLS-IDEAS.md` | 7가지 도구 + 컴포넌트 선택기 | 328 |

**총 URL 출처**: 200+ (모든 raw 파일에 명시)

---

## PC 사양 가이드 (조사 기반)

### 추론 사양

| 용도 | RAM | GPU | 성능 |
|---|---|---|---|
| **최소** | 8GB | 없음 (CPU) | 200-500 ms/q |
| **권장 (개발)** | 16GB | M1 / GTX 1660 | 50-80 ms/q |
| **프로덕션** | 32GB | **T4 / RTX 4090** | **32-40 ms/q** |

### 파인튜닝 사양

| 용도 | VRAM | GPU | 비용 |
|---|---|---|---|
| **최소** | 8GB | RTX 3070 / T4 | $0-10 |
| **권장 (무료)** | **32GB (2×T4)** | **Kaggle 노트북** | **$0** |
| **프로덕션** | 24GB+ | RTX 4090 / A100 | 종량제 |

---

## 주요 출처 (요약)

### 공식 출처
- TypeSafe AI: <https://typesafe.ai/blog/introducing-system-one-models-and-jev>
- Convai Innovations: <https://laya.convaiinnovations.com/>
- Hugging Face: <https://huggingface.co/convaiinnovations/laya>

### 벤치마크 / 검증
- Tom's Hardware: 193×/445× 벤더 주장 분석
- WotAI, AY Automate, Aman Kumar: 독립 벤치마크
- Anth.us, JevBench: Laya vs Jev 직접 비교

### 실무 사례
- eesel: <https://www.eesel.ai/blog/typesafe-jev-review>
- Nym: <https://usenym.com/technical-blog/rebuilding-our-agent-with-jev>
- ActionBox: <https://actionbox.cloud/blog/typesafe-jev-human-review/>
- Vercel json-render: <https://json-render.dev/docs/jev>

### 한국
- ZDNet Korea, AI타임스, 토큰포스트, IT조선 (10+ 매체)
- PyTorchKR (kev 프로젝트): <https://discuss.pytorch.kr/t/kev-jev-qwen-lora/11963>

---

## 요구사항 / 주의사항

- 별도의 런타임, 패키지, 빌드 요구사항은 없습니다. Markdown 뷰어만 있으면 읽을 수 있습니다.
- 본 프로젝트는 **조사 + 분석 단계**이며 실제 구현 코드는 포함되어 있지 않습니다.
- 벤더(Jev) 주장 (193×/445×)은 실제 측정 (5-25×)과 큰 차이가 있어 주의가 필요합니다.
- 디자인·코드는 원 작성자의 라이선스를 따릅니다.
- 본 문서는 연구/학습 목적으로 작성되었습니다.
- 조사 방법: 14개 병렬 서브에이전트 (librarian) 웹 리서치, 총 2 세션.
