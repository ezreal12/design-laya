# 한국어 실무 활용 사례 Raw Research

**Date**: 2026-09-23
**범위**: 한국어 보도, 한국 개발자 커뮤니티, 한국 기업 파일럿, 한국어 성능 데이터, 한국 오픈소스 프로젝트

---

## Executive Summary

한국어 채택 증거는 압도적으로 **관찰/분석/재구현 중심**이며 **엔터프라이즈 프로덕션이 아님**. 한국 AI 생태계의 반응:

1. **광범위한 기술 보도** (AI타임스, ZDNet Korea, IT조선, 토큰포스트, 디지털투데이, asiae.co.kr)
2. **활발한 오픈소스 재구현** (PyTorchKR 커뮤니티: kev, Jev 생태계 해체)
3. **전략적 위치 정** (한국형 KASI 온디바이스 결정 모델, 한국어 judge 작업)
4. **여러 한국 분석가에 의해 문서화된 한국어 한계**
5. **검증된 한국 엔터프라이즈 프로덕션 0건** (Toss/Kakao/Naver/Coupang/Baemin/Danggeun 공개 Jev 채택 없음)

---

## Tier 1: 한국 기술 보도 (검증된 뉴스 매체)

### 1. AI타임스 — 공식 한국 AI 산업 뉴스
- **URL**: <https://www.aitimes.com/news/articleView.html?idxno=215416>
- **제목 (KR)**: "환각·타입 오류 없다"...오픈AI 출신, 의사결정 특화 AI '제브' 선보여
- **저자**: 박찬 기자
- **게시**: 2026-09-17
- **Korean verbatim**: "'챗GPT'와 인간 피드백 기반 강화학습(RLHF) 개발에 참여했던 오픈AI 출신 디오고 알메이다는 15일(현지시간) 2년간 개발한 새로운 AI 모델 '제브(Jev)'를 공개했다… 핵심은 기존 RLHF나 RLVR(정답 기반 보상 강화학습) 방식 대신 '보정된 의사결정 강화학습(RLCD, Reinforcement Learning for Calibrated Decisions)'라는 새로운 기법을 도입했다는 점이다."
- **English note**: 한국 AI 무역 출판물, 출시 + RLCD 방법론 확인. 한국 엔터프라이즈 파일럿 보고되지 않음.

### 2. ZDNet Korea — 주류 기술 뉴스
- **URL**: <https://zdnet.co.kr/view/?no=20260921143955>
- **제목 (KR)**: 답변 대신 선택하는 AI '제브' 돌풍…개발자들이 주목한 이유
- **게시**: 2026-09-21
- **Korean verbatim**: "알메이다 타입세이프 AI 최고경영자(CEO)가 엑스(X·옛 트위터)에 올린 제브 소개 게시물은 이날 기준 3800만회가 넘는 조회수를 기록했다. 개발자 플랫폼 기업 버셀은 18일(현지시간) 제브 출시 24시간 만에 유료 사용팀의 약 13%가 이를 사용했다며 자사 AI 게이트웨이 역사상 가장 빠르게 채택된 모델이라고 발표했다."
- **English note**: Vercel 채택 속도 (24시간 내 유료 팀의 13%) 및 $40M 시드 자금 보고. X 게시물 38M 조회 확인. 한국 엔터프라이즈 채택 없음.

### 3. ZDNet Korea — 한국 AI 전략가 칼럼 (중요)
- **URL**: <https://zdnet.co.kr/view/?no=20260920215302>
- **제목 (KR)**: [안광섭 AI 진테제] Jev, 역사상 가장 빠르게 사용량이 증가한 유료 모델
- **저자**: 안광섭 (세종대 겸임교수, INLEVEL9 전략 컨설턴트; 전 넥슨/한화생명/카카오브레인)
- **게시**: 2026-09-20
- **Korean verbatim**: "필자는 KASI(Kernel Action Schema Intelligence)라는 온디바이스 AI 프로젝트를 진행하고 있다. 소스 코드는 깃허브에 Apache 2.0 라이선스로 공개했다. 현재, 연구와 개인 목적에는 무료로 제공하고 기업, 기관에게는 유료로 공급하고 있다… KASI도 하는 일은 하나다. 한국어 요청과 JSON 도구 스키마를 받아 다섯 가지 구조화된 행동 중 하나로 바꾼다."
- **English note**: **가장 구체적인 한국 AI 노력** — Jev의 "출력 공간 닫기" 설계에서 영감을 받은 한국어 온디바이스 결정 모델, 그러나 엣지 디바이스용 (Arduino/Raspberry Pi), 한국어, 네트워크 불필요. Apache 2.0. 저자는 한국 학술/컨설턴트 (전 카카오브레인, 전 넥슨, 전 한화생명).
- **출처**: ZDNet Korea (안광섭 칼럼)

### 4. IT조선 — Liner Evangelist 의견 (정책 중심)
- **URL**: <https://it.chosun.com/news/articleView.html?idxno=2023092170636>
- **제목 (KR)**: 말하지 않는 AI Jev, 서술형 시험을 OMR로 바꾸다 [이승현의 AI 네이티브]
- **저자**: 이승현 (전 디지털플랫폼정부위원회 인공지능플랫폼혁신국장, 현 한양대 겸임교수)
- **게시**: 2026-09-21
- **Korean verbatim**: "한국의 숙제. Jev와 같은 모델이 한국에 도입될때 어떤 부분들을 고민해야 할까. 먼저, 한국어 판단 평가 데이터다. '취소까지는 생각 없는데요'와 '이러면 취소해야겠는데요'를 가르는 것은 생략과 완곡, 어미의 뉘앙스다… 둘째, 국산 모델 전략의 시야를 넓혀야 한다. 거대 범용 모델의 최고점 경쟁 바깥에, 한국어 민원·금융·의료의 판단에 특화한 작고 빠른 모델이라는 해볼 만한 영역이 열렸다."
- **English note**: 한국 전 공공 AI 관료, Jev를 **한국 정책 기회**로 프레이밍 (한국어 분류 모델, 공공 조달 표준). 한국 특화 공공 부문 프레이밍.

### 5. 토큰포스트 — 한국 암호화폐/AI 무역 보도
- **URL**: <https://www.tokenpost.kr/news/ai/410536>
- **제목 (KR)**: 제브, 텍스트 대신 확률 반환…자동화 판단 모델 공개
- **게시**: 2026-09-18
- **Korean verbatim**: "TypeSafe AI가 텍스트 대신 확률과 구조화된 판단을 반환하는 인공지능(AI) 모델 제브(Jev)를 공개했다. 이메일 분류와 요청 라우팅, 위험 판정처럼 소프트웨어가 결과를 직접 처리해야 하는 자동화 작업을 겨냥한 모델이다… 가격은 입력 100만 토큰당 0.042달러(약 58원)다."
- **English note**: 한국 암호화폐+AI 무역 출판물. 한국 독자를 위한 USD/KRW 환율 적용하여 백만 입력 토큰당 ~58원 확인.

### 6. 토큰포스트 — 거래 봇 채택 앵글
- **URL**: <https://www.tokenpost.kr/news/ai/412700>
- **제목 (KR)**: 제브 확산, 거래 봇·온체인 도구는 실험 단계
- **게시**: 2026-09-23
- **Korean verbatim**: "제브(Jev)를 활용한 가상자산 거래 봇과 온체인 분석 도구가 공개 일주일 만에 잇따라 등장했다. 다만 대표 사례 대부분은 실험이나 모의거래 단계이며, 제브를 내세운 JEV 개념 토큰은 공식 발행 여부와 운영 주체를 별도로 확인해야 한다."
- **English note**: TypeSafe AI의 승인 없이 Jev의 이름을 사용하는 **무승인 "JEV" 개념 토큰**에 대한 한국어 경고 (JevBall, Just Jev, OpenJEV, Jevpay, Jevons). 거래 봇 실험 인용: jev-trader (기본적으로 페이퍼 트레이딩), Hyperliquid BTC/ETH/SOL 도구, Kraken 데이터 데모.

### 7. 디지털투데이 — TechCrunch 와이어 픽업
- **URL**: <https://www.digitaltoday.co.kr/news/articleView.html?idxno=701883>
- **제목 (KR)**: 개발자 세계서 챗GPT 공동 개발자가 내놓은 새 AI 모델 주목
- **저자**: 황치규 기자
- **게시**: 2026-09-19
- **Korean verbatim**: "출력 토큰은 무료이고 입력 토큰은 100만개가 아니라 10억개 단위로 과금한다는게 회사 측 설명이다… 현재까지 수요는 긍정적이다. 수요가 몰리면서 타입세이프 AI는 한때 API를 통한 서비스 제공이 어려울 정도였다고 밝혔다."
- **English note**: 한국 TechCrunch 보고 와이어 픽업. 가격 단위 (10억 토큰당), API 과부하 노트.

### 8. asiae.co.kr — 비즈니스 뉴스
- **URL**: <https://www.asiae.co.kr/article/science/2026092209351373253>
- **제목 (KR)**: 글 한 줄 못 써도 개발자들이 열광하는 AI '제브'…"193배 빠르고 444배 저렴"
- **저자**: 이은서 기자
- **게시**: 2026-09-22
- **Korean verbatim**: "문장을 만들지 않는 만큼 답변 생성에 드는 비용이 낮다. 제브의 정가는 입력 100만 토큰당 0.042달러이며, 출력에는 별도 비용이 없다. 응답 시간은 약 70~500밀리초(ms)다."
- **English note**: 비용 메트릭에 초점을 맞춘 한국 비즈니스 보도.

### 9. 더퍼블릭 — 한국 산업 무역
- **URL**: <https://www.thepublic.kr/news/articleView.html?idxno=319704>
- **제목 (KR)**: "말하는 AI 넘어 판단하는 AI"…오픈AI 출신 '제브' 실리콘밸리 주목
- **저자**: 안은혜 기자
- **게시**: 2026-09-22
- **Korean verbatim**: "타입세이프AI가 같은 27개 판단 작업을 제브와 오픈AI 모델에 각각 처리하게 한 자체 실험을 진행한 결과 제브는 0.114초 만에 0.000081달러의 비용으로 작업을 끝냈다. 오픈AI 모델은 8.566초가 걸렸고 비용은 0.01388달러였다. 약 75배 빠르고 비용은 170분의 1 수준이다."
- **English note**: 한국 산업 무역 보도, TypeSafe 추가 벤치마크 공개.

### 10. 미디어원 — 한국 전문 미디어
- **URL**: <https://media1.or.kr/2026/09/silent-ai-jev-system-one-decision-model/>
- **제목 (KR)**: 말하지 않는 AI 제브… 챗GPT와 다른 판단 전문 모델
- **저자**: 만재 이
- **게시**: 2026-09-22
- **Korean verbatim**: "시험으로 비유하면 챗GPT나 클로드는 서술형 답안지를 길고 유려하게 채우는 데 강한 학생이다. 제브는 OMR 카드에서 가장 가능성이 높은 답을 빠르게 찾아내는 객관식 전문 선수에 가깝다… 다만 이 숫자는 타입세이프가 선정한 특정 System One 업무 환경에서 나온 자체 평가 결과다. 모든 업무에서 언제나 193배 빠르고 444배 저렴하다는 의미로 받아들여서는 안 된다."
- **English note**: TypeSafe 자체 벤치마크 수치에 비판적 프레이밍을 적용한 한국 미디어 매체.

## Tier 2: AI매터스 (한국 AI 전문 출판)

### 11. AI매터스 — 출시 보도
- **URL**: <https://aimatters.co.kr/news-report/52114/>
- **제목 (KR)**: 타입세이프, 문장 대신 '답과 확신도'만 출력하는 모델 Jev 공개…"환각이 원천 불가능"
- **게시**: 2026-09-16
- **Korean verbatim**: "출력 형식과 가능한 값을 미리 정의하기 때문에 형식 오류가 발생하지 않으며, 회사는 환각률과 형식 오류율을 0%로 표기했다. 다만 환각률 0%는 실측이 아니라 형식이 보장된다는 구조적 근거에서 산출한 값이라고 회사가 직접 설명했다."
- **English note**: 한국 AI 전문 출판물, "0% 환각"이 실측이 아닌 구조적이라는 TypeSafe 자체 면책 조항 플래그.

### 12. AI매터스 — 채택 과대 광고 분석
- **URL**: <https://aimatters.co.kr/news-report/52669/>
- **제목 (KR)**: Jev 열풍, 원인은 무엇일까?
- **게시**: 2026-09-21
- **Korean verbatim**: "우선 버셀과 클라우드플레어, 랭체인, 랭퓨즈가 사흘 안에 Jev를 자사 서비스에 통합했다. 버셀은 자사 AI 게이트웨이 역사상 가장 빠른 채택이라고 밝히며, 공개 24시간 안에 유료 팀의 13%가 Jev를 사용했다고 할 정도다… 실 사례로 브리오 AI 최고기술책임자 니킬 무둘카르는 업무 메일 분류 작업에서 Jev와 제미나이를 비교했다. 정확도는 제미나이가 조금 높았지만 비용은 10~20배 차이가 났다."
- **English note**: 채택 메트릭 (Briio AI CTO: 이메일 분류에서 Gemini 대비 10-20× 비용 절감). 수요 급증으로 인한 API 중단 노트.

### 13. AI매터스 — 실용 사용 가이드
- **URL**: <https://aimatters.co.kr/ai-tool/52674/>
- **제목 (KR)**: [AI 활용팁] 그래서 Jev는 어떻게 쓰는 건데?
- **게시**: 2026-09-21
- **Korean verbatim**: "Jev는 영어로 주로 학습했고 정확도도 영어에서 가장 높다. 한국어를 포함한 다른 언어도 처리하지만 같은 수준은 아니다. 실제로 쓸 문서로 먼저 시험해 보고 확신도를 기준으로 분기하라고 공식 문서는 안내한다."
- **English note**: 한국 실용 가이드, **한국어 성능이 영어보다 낮음**을 명시적으로 노트 (TypeSafe 공식 문서 기준).

### 14. CIO Korea — 엔터프라이즈 IT 리더 분석
- **URL**: <https://www.cio.com/article/4224899/>
- **제목 (KR)**: 비용·속도 잡았지만 '결정 이유'는 설명 못 한다···IT 리더가 살펴볼 제브의 한계
- **저자**: Anirban Ghoshal (Senior Writer), 한국 CIO 청중 위해 번역
- **게시**: 2026-09-22
- **Korean verbatim**: "IT 리더의 예산에 여유를 만들어 더 큰 규모의 마이크로 서비스를 더 많은 곳에서 활용할 수 있게 할 것이라고 분석했다… 월터는 기업이 자체 데이터를 기반으로 모델의 정확도와 캘리브레이션을 검증해야 한다고 지적했다. 시간이 지나면서 데이터가 변화할 때 모델 성능이 어떻게 달라지는지도 확인해야 한다."
- **English note**: 한국 엔터프라이즈 IT 출판물 — **프로덕션 준비 우려**에 초점 (캘리브레이션 드리프트, audit 추적, 단일 지역 호스팅, 벤더 종속).

## Tier 3: 한국 오픈소스 / 개발자 커뮤니티

### 15. PyTorchKR — 한국 PyTorch 커뮤니티 (kev 재구현)
- **URL**: <https://discuss.pytorch.kr/t/kev-jev-qwen-lora/11963>
- **제목 (KR)**: kev: 비공개 모델 Jev를 Qwen과 LoRA로 재현해 맥북에서 학습하고 실행하는 결정 모델
- **저자**: 9bow (박정환)
- **게시**: 2026-09-20
- **Korean verbatim**: "kev가 재현 대상으로 삼은 Jev는 TypeSafe AI가 얼리 액세스로 제공하는 유료 호스팅 모델이라 가중치가 공개되어 있지 않습니다. kev는 Archer Hume이 Jev's Architecture Unmasked에서 공개 API를 탐측해 복원한 아키텍처를 따라 구현했고, TypeSafe의 System One API 계약까지 맞춰 두어 공식 파이썬 SDK인 `typesafe-sdk`의 `base_url` 만 바꾸면 로컬 kev 서버를 그대로 호출할 수 있습니다… 한국어 사용자에게는 언어 문제도 있습니다. 네 체크포인트의 Hugging Face 카드는 모두 `language: en` 으로 표기되어 있고 학습에 쓴 공개 데이터셋도 전부 영어이므로, 한국어 입력에서의 동작은 측정된 적이 없습니다."
- **English note**: **PyTorchKR에 게시된 최초의 한국 오픈소스 Jev 복제본**. 명시적 노트: **영어 전용 학습, 한국어 성능 측정되지 않음**. 구현: 박정환 (9bow).
- **출처**: PyTorchKR (discuss.pytorch.kr)

### 16. PyTorchKR — 리더보드/비평
- **URL**: <https://discuss.pytorch.kr/t/jev-13/11968>
- **제목 (KR)**: JEV 에코시스템 해부 — 답변 검증기 13종을 한 시험지에 세우면 무엇이 보이는가?
- **저자**: hakoma
- **게시**: 2026-09-20
- **Korean verbatim**: "TypeSafe AI가 Jev를 내놓으면서 «System One 모델»이라는 이름이 붙었다. 텍스트를 생성하지 않고 참·거짓·선택·점수 같은 유형화된 판정만 돌려주는 모델이다. 생성 토큰이 0개이므로 같은 일을 프런티어 LLM에게 시키는 것보다 수십에서 수천 배 싸다… 공개돼 있으나 그대로는 실행되지 않는 구현 4건도 표에 남아 있다."
- **English note**: Jev 생태계 vs 13 검증기 시스템에 대한 한국 커뮤니티 해체 (Laya-Typed-Decisions AUC 0.5144, Laya-Multilingual 0.4796 포함).

### 17. PyTorchKR — 최초 한국적 Jev 소개 (장문)
- **URL**: <https://discuss.pytorch.kr/t/jev-system-one-feat-typesafe-ai/11935>
- **제목 (KR)**: Jev, 토큰 대신 확률적 결정을 내놓는 새로운 형태의 System One 모델 (feat. TypeSafe AI)
- **저자**: 9bow (박정환)
- **게시**: 2026-09-16
- **Korean verbatim**: "모델 이름 Jev는 윌리엄 스탠리 제번스(William Stanley Jevons)에서 따왔습니다. 증기기관의 효율이 오히려 석탄 수요를 늘렸다는 제번스의 역설(Jevons paradox) 처럼, 지능의 비용이 한 자릿수 낮아질 때마다 그만큼 더 많은 활용 사례가 열릴 것이라는 기대를 담은 이름이다."
- **English note**: **한국 개발자 커뮤니티에서 Jev에 대한 최초 comprehensive 한국어 심층 분석**. 저자 박정환 (9bow)은 Jev와 Laya를 모두 다루는 핵심 한국 목소리.
- **출처**: PyTorchKR

### 18. OKKY — 한국 개발자 포럼
- **URL**: <https://cdn.okky.kr/spaces/it-news/1564335>
- **제목 (KR)**: Jev의 오픈소스 버전, Laya
- **게시**: 2026-09-20
- **Korean verbatim**: "Laya는 텍스트를 생성하지 않고 구조화된 결정을 내리는 오픈소스 System 1 모델 제품군임… Devanagari, CJK Han, Cyrillic, Arabic, Hebrew, Tamil, Thai 등 22개 문자 체계를 검사함… 공개 benchmark에서는 routed Laya가 Jev보다 낮은 latency와 더 나은 calibration을 보였다고 보고함."
- **English note**: **한국 개발자 포럼에서 Laya를 다룬 것** — "Jev의 오픈소스 버전". CJK Han 스크립트 라우팅 지원 노트.
- **출처**: OKKY (okky.kr — 주요 한국 개발자 커뮤니티)

### 19. 영삼넷 — 한국 엔지니어링 블로그 (실용 가이드)
- **URL**: <https://youngsam.net/notes/jev-system-one-model-practical-guide-ideas-and-patterns>
- **제목 (KR)**: Jev 실전 가이드 — 글을 쓰지 않는 AI, 시스템 원 모델로 만들 수 있는 것 12가지
- **게시**: 2026-09-21
- **Korean verbatim**: "비영어 성능 — 공개 벤치마크가 없고, 회사도 영어와 다를 수 있다고 밝혔다. 한국어 워크로드라면 직접 측정이 필수다… 한국어 서비스라면 가장 먼저 할 일은 자체 데이터 200~500건으로 골든 세트를 만들어 정확도와 신뢰도 보정 곡선을 재는 것이다. 신뢰도 0.9 구간의 실제 정확도가 0.9 근처가 아니면, 임계값 기반 자동화 자체가 성립하지 않는다."
- **English note**: **한국 엔지니어링 블로그 실용 가이드**, 프로덕션 사용 전에 **200-500 한국어 golden-set 샘플** 권장. 12가지 사용 사례 패턴 제안.
- **출처**: 영삼넷 (youngsam.net)

### 20. BLUEBUG'S BLOG — 비판적 심층 분석
- **URL**: <https://k82022603.github.io/posts/jev(typesafe-ai)-%EC%99%84%EC%A0%84-%ED%95%B4%EC%84%A4>
- **제목 (KR)**: Jev(TypeSafe AI) 완전 해설: 무엇이고, 왜 화제이며, 어떤 함정이 있는가
- **게시**: 2026-09-19
- **Korean verbatim**: "흥미롭게도 이 비판이 나온 뒤, 원래 아이디어를 다른 방식으로 구현하려던 한 오픈소스 프로젝트(`jev-harness`)의 관리자는 실제로 테오의 비판에 맞춰 문서를 수정해… Jev는 정해진 state와 questions 안에서만 판단하기 때문에, state에 담기지 않은 정보는 처음부터 존재하지 않는 것과 마찬가지로 취급됩니다."
- **English note**: 한국 개인 블로그 비판 분석 — akwiki.org 저자의 개인 파이프라인 (Jev로 AI 관련 메시지를 필터링하는 카카오톡 → 기사 파이프라인)을 다루며, Jev의 한국어 분류 실패를 문서화.
- **출처**: BLUEBUG'S BLOG (k82022603.github.io)

### 21. BLUEBUG'S BLOG — Judge/Jury 사용 사례
- **URL**: <https://k82022603.github.io/posts/jev%EB%A5%BC-%EC%8B%AC%EC%82%AC%EC%9C%84%EC%9B%90(judge)%EC%9C%BC%EB%A1%9C-%EC%93%B0%EB%8B%A4%EB%A9%B4>
- **제목 (KR)**: Jev를 "심사위원(Judge)"으로 쓴다면: 에이전트 평가와 RL 검증에서의 활용
- **게시**: 2026-09-21
- **Korean verbatim**: "전체 실험 비용을 기준으로 보면 Jev는 Claude Sonnet 4.6 대비 약 83분의 1 수준의 비용으로 같은 채점 작업을 마쳤다… 결국 이번 두 자료가 보여주는 것은, Jev가 '심사위원'이라는 좁은 역할에 한정될 때는 매우 강력한 도구가 될 수 있다는 구체적인 근거이지, 그 판단 기준을 설계하고 검증하는 책임까지 자동으로 사라진다는 뜻은 아니라는 점이다."
- **English note**: LangChain의 Jev judge 실험에 관한 후속 한국 블로그 포스트.
- **출처**: BLUEBUG'S BLOG

### 22. Digital Garden (takjakim) — 전략적 시각
- **URL**: <https://takjakim.kr/ai/chatbot-to-judgment-api-jev/>
- **제목 (KR)**: 챗봇 다음은 판단 API다: Jev가 보여주는 AI 사용법의 변화
- **게시**: 2026-09-20
- **Korean verbatim**: "Jev가 제공하는 기본 판단 형태는 세 가지다. 첫째, Choice. 정해진 옵션 중 하나를 고른다… 둘째, Score. 루브릭에 따라 점수를 매긴다… 셋째, Noul. yes/no 판단을 0과 1 사이 확률로 돌려준다… 대학 민원 triage를 생각해보자. 학생이 문의를 남긴다. 챕봇은 답변을 쓰려고 할 것이다. 하지만 실제 운영에서 먼저 필요한 것은 답변이 아닐 수 있다."
- **English note**: Jev의 세 가지 프리미티브 (Choice/Score/Noul)를 **한국 대학 학생 민원 분류**에 매핑하는 한국 개인 블로그.
- **출처**: Digital Garden (takjakim.kr)

### 23. Maily (Divided by Zero) — 서술적 한국어 설명
- **URL**: <https://maily.so/dividedbyzero/posts/l1zq1wdnr5x>
- **제목 (KR)**: 쓰지않는 AI? 그래서 Jev가 뭔데?
- **저자**: Divided by Zero
- **게시**: 2026-09-23
- **Korean verbatim**: "9월 15일 샌프란시스코 스타트업 타입세이프 AI(TypeSafe AI)가 2년간의 스텔스를 끝내고 첫 모델 제브(Jev)를 공개했습니다. 딥테크 전문 VC인 DCVC가 이끈 4,000만 달러 시드 라운드도 함께 발표했죠. 포브스는 기업가치를 2억 달러 수준으로 보도했습니다."
- **English note**: 한국 뉴스레터 (구독형 뉴스레터). Forbes $200M 가치 평가 보고 확인.
- **출처**: Maily (maily.so)

### 24. BroadChain — 한국 이중 언어 기술 보도
- **URL**: <https://broadchain.info/ko/articles/pifub1>
- **제목 (KR)**: Jev: 텍스트를 버리고 전 세계 개발자들을 사로잡은 '시스템 원' AI 모델
- **게시**: 2026-09-21
- **Korean verbatim**: "출시된 지 며칠 만에 전 세계 개발자들이 이 모델을 둘러싼 거의 500개의 오픈소스 프로젝트를 만드는 데 에너지를 쏟아부었다… 개발자 Tamara Tran은 다른 접근을 택해 Claude Code의 컨텍스트를 압축하는 Jev 플러그인을 작성했다… Droidrun 팀은 mobile-jev라는 스마트폰 조작 에이전트를 만들었다… GitHub에서는 pg-jev, duckdb-jev 같은 프로젝트가 빠르게 등장했다."
- **English note**: 며칠 만에 500개 이상의 오픈소스 Jev 프로젝트를 문서화한 한국 이중 언어 기술 보도.
- **출처**: BroadChain.info (broadchain.info/ko/)

### 25. 리틀캔들 — 한국 AI 커뮤니티
- **URL**: <https://littlecandle.co.kr/board/AI/231>
- **제목 (KR)**: ChatGPT 개발자 출신, 'Jev' 모델 공개…LLM 대신 '결정 확률'로 자동화 혁신 예고
- **게시**: 2026-09-19
- **Korean verbatim**: "실제로 Vercel의 엔지니어는 OpenAI의 ChatGPT Luna 5.6 대신 Jev를 사용했을 때, 안전성 검사 분류 작업에서 5배에서 18배까지 빠른 속도와 높은 정확도를 확인했다고 전했습니다."
- **English note**: Vercel 엔지니어가 보고한 속도 향상 (안전 분류 작업 5-18×)을 재생산한 한국 AI 커뮤니티 게시판.
- **출처**: 리틀캔들 (littlecandle.co.kr)

### 26. Promppy — 한국 AI 튜토리얼 집계
- **URL**: <https://www.promppy.com/item/1717252>
- **제목 (KR)**: LLM 의사결정 프레임워크 'Jev' 벤치마크: 속도 5.7배 및 비용 98% 개선
- **게시**: 2026-09-16
- **Korean verbatim**: "Jev 프레임워크의 실제 성능 검증 데이터. LLM 기반 워크플로우의 비용 최적화 및 속도 개선 전략을 세울 때 참고할 만한 수치… Near Here got early access to TypeSafe Jev, so we tested it for local event validation… Jev delivered up to 5.7× faster responses, 98% lower cost and 12 percentage points higher accuracy."
- **English note**: Near Here의 Jev 벤치마크 (5.7× / 98% 비용 / +12pp 정확도)를 참조하는 한국 튜토리얼 집계기.
- **출처**: Promppy (promppy.com)

### 27. Promppy — LangChain 테스트 참조
- **URL**: <https://www.promppy.com/item/1800763>
- **제목 (KR)**: LangChain, 'Jev' 모델의 에이전트 평가 활용 가능성 테스트 결과 공개
- **게시**: 2026-09-19
- **Korean verbatim**: "LangChain은 에이전트 평가를 위한 새로운 접근 방식으로 'System One' 모델의 가능성을 확인하고자 Jev를 LLM 심사위원(LLM judges)과 비교 테스트했다."
- **English note**: LangChain의 Jev-as-judge 실험을 요약하는 한국 튜토리얼 집계기.
- **출처**: Promppy

### 28. 뉴스벨 — 한국 기술 뉴스
- **URL**: <https://www.newsbell.co.kr/media/article/1779553/>
- **제목 (KR)**: [Tech Insight] 대화 보단 판단하고 결정하는 AI 모델 '제브'에 놀라운 이유
- **게시**: 2026-09-22
- **Korean verbatim**: "AI 애플리케이션 개발 프레임워크 업체 랭체인 소속 다니엘 셰이(Daniel Shea)와 션 로시(Seán Roche)가 제브를 분석한 글을 공개했다… 결과는 분명했다. 필자들에 따르면 정확도에서 제브는 500번 판단 모두 사람 기준과 일치했다. 테라는 99.8%, 루나는 96.4%, 클로드는 80%에 그쳤다."
- **English note**: LangChain의 judge 실험을 다루는 한국 기술 뉴스 (Jev 500/500 완벽 일치 vs Claude 80%).
- **출처**: 뉴스벨 (newsbell.co.kr)

## Tier 4: Laya 특정 한국 보도

### 29. PithWire — 한국 AI 보도 (Laya 출시)
- **URL**: <https://pithwire.com/ko/articles/i-built-non-autoregressive-decision-models-with-rl-a-year-ag/>
- **제목 (KR)**: 비자기회귀 결정 모델 Laya 공개、33ms で推論
- **게시**: 2026-09-20
- **Korean verbatim**: "ConvAI Innovations 창업자 Nandakishor Mukkunnoth가 2025년 3월, arXiv(arXiv:2503.23303)에 PPO 기반 비자기회귀 결정 모델을 공개했다… Laya가 대상으로 하는 용도는 티켓 라우팅, 스팸·피싱 판별, 프롬프트 인젝션 감지, 긴급도 분류 등이다."
- **English note**: Laya 출시에 대한 한국 보도 (한국어 요약, 한국어-일본어 혼합 헤더). 한국어로 사용 사례 나열.
- **출처**: PithWire 한국판 (pithwire.com/ko/)

### 30. Hugging Face — 한국어 점수 공개
- **URL**: <https://huggingface.co/convaiinnovations/laya-multilingual>
- **언어별 벤치마크 (한국어 사양)**: "Korean 0.110 → 0.490" (영어 체크포인트 → 다국어 체크포인트 라우팅 on MASSIVE intent Korean)
- **Korean verbatim (공개 문서에서)**: "Per-language, this checkpoint turns near-random into usable: … Korean 0.110 → 0.490, Turkish 0.140 → 0.437."
- **English note**: **Laya의 다국어 벤치마크가 한국어를 0.490 정확도로 명시적으로 나열** (vs 0.110 영어 전용 모델). 한국어는 지원되지만 "사용 가능, 강하지 않음" 수준.
- **출처**: Hugging Face — convaiinnovations/laya-multilingual

## Tier 5: 한국 Hacker News / 포럼 동등물 (부재 문서화)

| 플랫폼 | 상태 | 노트 |
|---|---|---|
| **OKKY (okky.kr)** | ✅ 다룸 | Laya 발표 스레드 (Tier 3, #18) |
| **PyTorchKR (discuss.pytorch.kr)** | ✅ 활성 | 3개 장문 포스트 (kev, 리더보드, 최초 소개) |
| **브런치 (brunch.co.kr)** | ❌ 보도 없음 | 검색됨, Jev/Laya 포스트 없음 |
| **디지털타임스 / 전자신문** | ❌ 보도 없음 | 주요 보도는 ZDNet Korea / AI타임스를 통해 |
| **KIPOST** | ❌ 보도 없음 | 현재 검색에 인덱싱되지 않음 |
| **GeekNews Korea** | ❌ 보도 없음 | 인덱싱되지 않음 |
| **디시인사이드 AI갤러리** | ❌ 보도 없음 | 검색 가능한 한국어 말뭉치에 인덱싱되지 않음 |
| **보안뉴스 (boannews.com)** | ❌ 보도 없음 | 현재 결과에 없음 |
| **블로터 (bloter.net)** | ❌ 보도 없음 | 현재 결과에 없음 |

## Tier 6: 한국 엔터프라이즈 파일럿 — 검증 상태

| 회사 | Jev/Laya 공개 채택 | 상태 |
|---|---|---|
| **네이버 (Naver)** | ❌ 없음 | Naver가 카카오톡에서 OpenAI와 ChatGPT 파트너십 확인 (별개) — Jev 없음 |
| **카카오 (Kakao)** | ❌ 없음 | 카카오 + OpenAI 통합; Jev 없음 |
| **토스 (Toss)** | ❌ 없음 | Toss + Circle stablecoin MOU (별개); Jev 없음 |
| **쿠팡 (Coupang)** | ❌ 없음 | 보도 없음 |
| **배달의민족 (Baemin/우아한형제들)** | ❌ 없음 | 보도 없음 |
| **당근 (Danggeun/Karrot)** | ❌ 없음 | 보도 없음 |
| **카카오브레인 (Kakao Brain)** | ❌ 없음 | 보도 없음; 전 카카오브레인 직원 (안광섭) 한 명이 Jev에 대해 공개적으로 의견을 표명 |

## Tier 7: 한국 컨퍼런스 발표 / 엔터프라이즈 발표

- **컨퍼런스 발표**: ❌ 한국 AI 컨퍼런스 발표 0건 (한국 AI 컨퍼런스 2026 보도 인덱싱되지 않음)
- **엔터프라이즈 파일럿 발표**: ❌ 검증된 한국 엔터프라이즈 파일럿 0건 발표
- **한국 국내 스타트업 Jev/Laya 구축**: 1개 확인 → **KASI (Kernel Action Schema Intelligence)** by 안광섭 (Apache 2.0, Jev 설계에서 영감을 받은 온디바이스 한국어 결정 모델, 네트워크 불필요 엣지 추론)
- **한국 오픈소스 재구현**: 1개 확인 → **kev** by 9bow (박정환), PyTorchKR의 Jev 복제본

## 요약 표

| 출처 유형 | 한국 보도 | 상태 |
|---|---|---|
| 주요 한국 기술 보도 (AI타임스, ZDNet Korea, IT조선, 토큰포스트, 디지털투데이, asiae, 더퍼블릭, 미디어원) | ✅ 광범위 | 출시 + 분석 모두 다룸 |
| 한국 AI 전문 보도 (AI매터스, CIO Korea) | ✅ 광범위 | 모두 다룸 |
| 한국 오픈소스 커뮤니티 (PyTorchKR, OKKY) | ✅ 활성 | 4개 이상 장문 포스트, kev 복제본 |
| 한국 엔지니어링 블로그 (영삼넷, BLUEBUG, takjakim, BroadChain 등) | ✅ 다수 | 8개 이상 상세 포스트 |
| 한국 개발자 튜토리얼 (Promppy, Maily) | ✅ 예 | 집계기 보도 |
| 한국 정책/정부 목소리 (이승현) | ✅ 예 | 공공 부문 프레이밍 |
| 한국 엔터프라이즈 파일럿 | ❌ 0건 검증 | 없음 |
| 한국 HN 동등물 (디시, 브런치, 블로터, KIPOST) | ❌ 인덱싱되지 않음 | 검색 결과 없음 |
| 한국 AI 컨퍼런스 발표 | ❌ 없음 | 컨퍼런스 발표 인덱싱되지 않음 |
| 한국어 성능 벤치마크 데이터 | ⚠️ 제한 | Laya 보고 0.490 한국어; Jev 한국어 벤치마크 없음 |
| 한국 오픈소스 재구현 | ✅ 1개 (kev) | 박정환 / PyTorchKR |
| 한국 영감 온디바이스 프로젝트 | ✅ 1개 (KASI) | 안광섭 / ZDNet Korea 칼럼 |

## 핵심 한국 특정 발견 (영어)

1. **2026-09-23 기준 어느 모델도 검증된 한국 엔터프라이즈 프로덕션 채택 없음**.
2. **한국 보도는 모든 주요 한국 기술 매체에서 보편적** (10개 이상 매체).
3. **한국 오픈소스 커뮤니티는 활성** — 1 Jev 복제본 (kev) + 4개 장문 기술 포스트 on PyTorchKR.
4. **한국어 한계가 명시적으로 문서화됨** — Laya 다국어 체크포인트 (한국어 MASSIVE intent 0.490)와 Jev (한국어 벤치마크 없음, 영어 학습) 모두 한국어가 지원되지만 최적화되지 않음.
5. **한국 정부/전 학술 목소리가 Jev를 한국어 공공 부문 분류 전략적 기회로 프레이임** (이승현, 안광섭).
6. **한국 암호화폐 시장에서 무승인 "JEV" 토큰**이 토큰포스트에서 TypeSafe 미승인 프로젝트로 플래그.
7. **한국 오픈소스 파생 프로젝트 1개 (KASI)**가 Jev 설계를 명시적으로 모델링했으나 한국어 + 온디바이스 용도.
8. **한국 내부 한국 벤치마크 시도 문서화** — BLUEBUG의 블로그가 카카오톡 메시지에 대한 Jev의 한국어 분류 실패를 기록.