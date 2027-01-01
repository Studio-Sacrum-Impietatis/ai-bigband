# ARCHITECTURE

이 레포는 코드가 아니라 문서, 양식, Claude Code 플러그인으로 이루어진다.

## 폴더

| 경로 | 내용 | 독자 |
|---|---|---|
| `README.md` | 소개, 역할 이름 표, 문서 목록, 설치 방법 | 처음 온 사람 |
| `docs/01`~`15` | 방법론 본문. 번호 순서가 읽는 순서 | 적용하려는 사람 |
| `docs/references.md` | 근거 자료, 주소, 신뢰도 | 검증하려는 사람 |
| `templates/` | 복사해서 쓰는 양식. 프로젝트 지침, `CLAUDE.md`, 상태 파일, 로그, 규칙 조문, 위임 요청, 협의 요청서, 결정 기록, 설정 파일 | 적용하는 사람 |
| `skills/<name>/SKILL.md` | Claude Code 스킬 3개. 문서의 실행 순서만 담고 근거는 `docs/`를 가리킨다 | 에이전트 |
| `.claude-plugin/` | 플러그인 정의(`plugin.json`)와 마켓플레이스 정의(`marketplace.json`) | Claude Code |
| `.claude/settings.json` | 이 레포에서 작업하는 에이전트의 AI 표기 끄기 | 에이전트 |
| `CLAUDE.md` | 이 레포를 고치는 에이전트의 규칙(공개 레포 위생, 표기 금지) | 에이전트 |
| `ROADMAP.md` | 남은 일과 순서 | 운영자 |
| `CHANGELOG.md` | 금요일 점검마다 바뀐 내용 | 다시 읽는 사람 |
| `IMPLEMENTATION_AUDIT.md` | 공개 전 점검 항목과 결과 | 운영자, 검토자 |
| `LICENSE`, `LICENSE-CODE` | 문서 CC BY 4.0, 스킬과 양식과 설정 MIT | 모두 |
| `.github/DISCUSSION_TEMPLATE/` | Discussions 카테고리 양식(`q-a`, `ideas`, `show-and-tell`). 파일 이름이 카테고리 슬러그와 같아야 한다 | 질문하거나 제안하는 사람 |
| `.github/ISSUE_TEMPLATE/config.yml` | 이슈 만들기 화면에서 질문, 제안, 적용 사례를 Discussions로 안내 | 질문하거나 제안하는 사람 |
| `.github/FUNDING.yml` | 레포 상단 Sponsor 버튼. 운영자 GitHub Sponsors 계정 하나만 연결 | 후원하려는 사람 |

## 문서 사이 관계

```mermaid
flowchart TD
  P["01 원칙"] --> R["02 역할과 플랫폼"]
  P --> O["03 오케스트레이션"]
  O --> D["04 하루 사이클과 기록"]
  O --> M["05 메모리와 규칙"]
  M --> S["06 자료 분리"]
  R --> X["07 교차 검수"]
  X --> T["08 AI 플레이테스트"]
  X --> A["09 안전과 표기"]
  X --> K["11 여러 모델 협의"]
  D --> K
  K --> F
  D --> F["10 함정"]
  M --> F
  M --> G["12 작업 흐름도"]
  M --> L["13 규칙을 스킬로"]
  R --> C["14 로컬 모델에 코딩"]
  O --> U["15 무인 실행"]
```

스킬과 문서의 대응:

| 스킬 | 근거 문서 | 쓰는 양식 |
|---|---|---|
| `second-model-delegation` | `02`, `07`, `09` | `templates/delegation-request.md` |
| `work-records` | `04` | `templates/thread-log.md`, `templates/thread-status.md` |
| `rule-hygiene` | `05`, `06` | `templates/rule-article.md` |

## 표기 규칙

- 규칙 상태: [운영] [시범] [제안]
- 근거 신뢰도: [확인] [중간] [미확인]
- 수치 옆에는 측정 날짜와 조건을 적는다.
