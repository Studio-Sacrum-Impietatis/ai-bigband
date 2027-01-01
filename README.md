# ai-bigband

AI 에이전트 여러 개와 AI 플랫폼 두 곳 이상을 한 사람이 동시에 굴리는 작업 방식을 정리한 문서 묶음이다. 1인 인디 게임 스튜디오 Studio Sacrum Impietatis가 2026년 11~12월에 실제로 쓰면서 고친 규칙을 바탕으로 했다.

이 레포는 [little-jotjotsaw-base](https://github.com/VinylStage/little-jotjotsaw-base)에서 나왔다. 그 레포의 로컬 모델 위임과 무인 실행 기록(2026년 7~9월)은 `docs/14`와 `docs/15`로 옮겼고, 앞으로는 이 레포만 고친다.

## 이름과 역할 이름

빅밴드는 여러 섹션이 한 편곡을 보고 동시에 연주하고, 밴드리더가 순서와 큐를 정한다. 이 레포의 구조가 그와 비슷해서 이름으로 썼다. 비유는 아래 역할 이름까지만 쓴다. 본문은 실제 도구 이름과 파일 형식으로 적는다.

| 빅밴드 | 이 레포에서 가리키는 것 | 자세히 |
|---|---|---|
| 밴드리더 | 사람(운영자). 방향, 비용, 승인을 정한다 | `docs/01` |
| 리드 연주자 | 코디네이터 세션. 작업을 스레드에 나누고 기록을 모은다 | `docs/03` |
| 섹션 | 작업 스레드. 한 스레드가 한 작업을 맡는다 | `docs/03` |
| 객원 연주자 | 보조 모델(다른 회사 모델). 조사, 문구 검수, 화면 판정, 반대 검토 | `docs/02`, `docs/07`, `docs/11` |
| 연습실 | 로컬 모델. 비용 없는 시험 호출 | `docs/02` |
| 편곡(악보) | 규칙과 메모리 | `docs/05` |
| 공연 일지 | 작업 기록(이슈, 스레드 로그, 상태 파일) | `docs/04` |

다루는 것:

| 주제 | 문서 |
|---|---|
| 이 방식의 원칙 8가지 | [docs/01-principles.md](docs/01-principles.md) |
| 플랫폼별 역할: 리드 에이전트, 보조 모델, 로컬 모델 | [docs/02-roles-and-platforms.md](docs/02-roles-and-platforms.md) |
| 코디네이터 1개 + 작업 스레드 여러 개 | [docs/03-orchestration.md](docs/03-orchestration.md) |
| 하루 사이클과 작업 기록 | [docs/04-daily-cycle-and-records.md](docs/04-daily-cycle-and-records.md) |
| 메모리와 규칙 관리 | [docs/05-memory-and-rules.md](docs/05-memory-and-rules.md) |
| 프로젝트 자료 분리 | [docs/06-scope-separation.md](docs/06-scope-separation.md) |
| 다른 모델에게 검수와 조사 맡기기 | [docs/07-cross-model-review.md](docs/07-cross-model-review.md) |
| 봇 플레이 + AI 화면 판정 | [docs/08-ai-playtest.md](docs/08-ai-playtest.md) |
| 보내면 안 되는 자료, AI 표기, 공개 레포 위생 | [docs/09-safety-and-attribution.md](docs/09-safety-and-attribution.md) |
| 실제로 겪은 함정 | [docs/10-pitfalls.md](docs/10-pitfalls.md) |
| 여러 모델이 한 안건을 같이 보는 협의 | [docs/11-multi-model-council.md](docs/11-multi-model-council.md) |
| 작업 흐름을 표준과 견주고 그림을 규칙과 묶기 | [docs/12-process-flows.md](docs/12-process-flows.md) |
| 규칙을 스킬로 옮기기 [시범] | [docs/13-rules-to-skills.md](docs/13-rules-to-skills.md) |
| 로컬 모델에 코딩을 맡긴 기록 | [docs/14-local-coding-delegation.md](docs/14-local-coding-delegation.md) |
| 사람이 없는 동안 돌릴 때 | [docs/15-unattended-runs.md](docs/15-unattended-runs.md) |
| 근거 자료와 신뢰도 | [docs/references.md](docs/references.md) |

## 누구를 위한 문서인가

- Claude Code나 claude.ai 프로젝트로 여러 작업을 나란히 돌리는데, 세션이 바뀌거나 압축되면 맥락이 사라지는 사람
- 두 번째 AI(Gemini 등)를 검수나 조사에 붙이고 싶은데 어디까지 맡길지 기준이 없는 사람
- 규칙이 쌓일수록 에이전트가 오히려 규칙을 빼먹는 현상을 겪는 사람

## 읽는 순서

1. `01-principles.md`로 전체 그림을 본다.
2. 지금 겪는 문제에 맞는 문서로 간다. 맥락 유실이면 `04`와 `05`, 두 번째 모델 도입이면 `02`와 `07`, 모델 셋의 의견을 모아 결정하려면 `11`, 규칙과 절차가 늘어 감당이 안 되면 `12`와 `13`, 로컬 모델에 코드를 맡기려면 `14`, 밤새 돌리려면 `15`.
3. 적용할 때는 `templates/`의 양식을 복사해 고친다.

## 표기

| 표기 | 뜻 |
|---|---|
| [운영] | 실제로 쓰고 있는 규칙. 괄호 안 날짜는 정한 날 |
| [시범] | 쓰고 있지만 판정 전인 규칙 |
| [제안] | 조사로 나온 안. 아직 쓰지 않음 |
| [확인] [중간] [미확인] | 근거의 신뢰도. `docs/references.md` 첫머리 참고 |

수치는 우리 환경에서 잰 값이다. 기간과 조건을 같이 적었다. 다른 환경에서는 다시 재야 한다.

## Claude Code 플러그인으로 쓰기

`skills/`의 스킬 3개를 Claude Code 플러그인으로 설치할 수 있다.

| 스킬 | 언제 |
|---|---|
| `second-model-delegation` | 작업 일부를 다른 모델에 넘길지 정하고, 넘긴 답을 검증할 때 |
| `work-records` | 세션이 끊겨도 이어받을 수 있게 상태 파일과 작업 로그를 남길 때 |
| `rule-hygiene` | 새 규칙을 적거나, 규칙을 바꾸거나 폐지할 때 |

```
/plugin marketplace add Studio-Sacrum-Impietatis/ai-bigband
/plugin install ai-bigband@ai-bigband
```

스킬은 모델이 스스로 골라야 실행된다. 꼭 지켜야 하는 규칙은 스킬에만 두지 말고 레포 `CLAUDE.md`에도 짧게 둔다. 이유는 `docs/05-memory-and-rules.md`.

## English summary

ai-bigband is a field-tested playbook for running several AI agents and two or more AI platforms in parallel as a solo developer: a lead agent (Claude) that owns code, git and decisions, a second model (Gemini via Antigravity CLI) for review, research and visual QA under a locked-down permission policy (direct automated calls stopped on 2026-12-24; since 2026-12-29 it is reached only through issues, see `docs/07`), a third model (GPT via Codex CLI, on trial) as a read-only critic, and local models for test calls. It covers coordinator and thread orchestration, a daily reporting cycle, zero-loss work records, project scope separation, a file-queue council where three models review one agenda and a human decides, and how to keep rules and memory from rotting as they grow. Documents are written in Korean. Numbers are our own measurements with dates and conditions attached.

## 질문, 제안, 적용 사례

[Discussions](https://github.com/Studio-Sacrum-Impietatis/ai-bigband/discussions)에 올린다. Issues는 문서의 사실 오류와 깨진 링크용이다.

| 카테고리 | 올리는 것 | 양식 |
|---|---|---|
| Q&A | 문서, 양식, 스킬을 적용하다 생긴 질문 | 있음 |
| Ideas | 규칙, 문서, 양식, 스킬 제안. 직접 써 본 정도를 [운영] [시범] [제안] 기준으로 적는다 | 있음 |
| Show and tell | 자기 환경에 적용한 결과. 수치는 기간과 조건을 같이 | 있음 |
| General | 그 밖의 이야기 | 없음 |
| Announcements | 판 올림, 연재와 강의 소식. 운영자만 쓴다 | 없음 |
| Polls | 투표 | 없음 |

비밀값, 개인정보, 회사 내부 자료, 로컬 경로는 올리지 않는다. 양식마다 확인 칸이 있다.

## 레포 구조

`ARCHITECTURE.md`에 폴더별 역할을 적었다. 앞으로 할 일은 `ROADMAP.md`, 공개 전 점검 결과는 `IMPLEMENTATION_AUDIT.md`. 매주 금요일 점검해 고치고, 바뀐 내용은 `CHANGELOG.md`에 적는다.

## 라이선스

| 대상 | 라이선스 | 파일 |
|---|---|---|
| 문서(`docs/`, 이 README 등 산문) | CC BY 4.0. 출처(ai-bigband, Studio Sacrum Impietatis)를 밝히면 인용, 수정, 재배포 가능 | `LICENSE` |
| 스킬, 양식, 설정(`skills/`, `templates/`, `.claude-plugin/`, `.claude/`) | MIT | `LICENSE-CODE` |
