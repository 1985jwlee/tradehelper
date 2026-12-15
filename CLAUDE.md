# tradehelper — 색인

> 이 파일은 **색인**이다. 저장소가 무엇인지만 말하고, 사실의 본문은 `docs/domains/` 에 있다. 파이프라인 규약은 `~/.claude/` 의 전역 설정이 정본이라 여기에 옮기지 않는다.

**tradehelper** 는 투자 판단을 돕는 프로그램이다. 하는 일은 셋이고, 향후 하나가 더 붙을 수 있다.

1. **Pine Script → TypeScript 엔진** — TradingView 파인스크립트의 지표·전략을 TypeScript 로 구현한다.
2. **Electrobun 데스크톱 클라이언트** — TypeScript 로 작성하고 엔진을 불러 쓴다.
3. **투자 아이디어·데이터 문서화** — 코드가 아닌 리서치 자산을 문서로 쌓는다.
4. **(향후·확정 아님) 자동 매매 기반 백엔드 서버** — TradingView 웹훅 또는 서드파티 API 로 신호·시세를 받는 서버. 필요해지면 만든다.

## 도메인 문서 (`docs/domains/`)

| 문서 | 담는 것 | 언제 읽는가 |
|---|---|---|
| `overview.md` | 목적·범위·용어·비목표, 스택 판정 | **전원 (필수)** |
| `pine-engine.md` | 파인스크립트 → TS 구현 계약 (의미론·검증·골든 벡터) | 엔진 코드를 건드릴 때 |
| `client.md` | Electrobun 클라이언트 구조·프로세스 경계 | 클라이언트 코드를 건드릴 때 |
| `krx-public-data.md` | 한국 시세(공공데이터포털 금융위원회 API): 서비스·응답 필드·한도·이용허락·측정한 한계 | 한국주식 데이터를 다루거나 어댑터를 쓸 때 |
| `backend.md` | 백엔드 서버 구상 (웹훅·서드파티 API 입력, 자동 매매 안전 원칙) | 서버 코드를 건드리거나 외부 신호·API 를 다룰 때 |
| `research/INDEX.md` | 투자 아이디어·데이터 문서의 목차와 작성 규칙 | 리서치 문서를 쓰거나 찾을 때 |

## 폴더 (계획 — 아직 코드는 없다)

| 경로 | 내용 | 종류 |
|---|---|---|
| `packages/engine/` | 파인스크립트 구현체 (UI·Electrobun 의존 없음) | 제품 코드 |
| `apps/client/` | Electrobun 앱 (main 프로세스 + 뷰) | 제품 코드 |
| `apps/server/` | 백엔드 서버 (**향후·미착수**) | 제품 코드 |
| `docs/domains/` | 제품에 대한 사실 | 제품 문서 |
| `docs/domains/research/` | 투자 아이디어·데이터 문서 | 제품 문서 |

폴더는 만들 때 이 표를 함께 고친다. 표에 없는 폴더가 생기면 색인이 낡은 것이다.

## 검증

- 검증 매니페스트 `docs/domains/verification.json` 은 **아직 없다** — 빌드·테스트 진입점이 생기면 `errand-scout` 으로 만들고 사람이 한 번 읽고 커밋한다. 없으면 러너가 `확인 안 함` 을 적고 끝낸다.
- 엔진의 기준 검증은 **TradingView 가 낸 값과의 대조(골든 벡터)** 다. 자세한 건 `pine-engine.md`.

## 이 저장소의 경계

- 이 파일·`.claude/**`·`.pipeline-dev/` 는 도구 쪽이고, `docs/domains/` 와 코드는 제품 쪽이다 (KB 기록 대상 판정에 쓰인다).
- `graphify-out/`·`.serena/` 는 gitignore 대상이다.
