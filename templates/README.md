# 양식

복사해서 `<...>`를 실제 값으로 바꿔 쓴다.

| 파일 | 어디에 |
|---|---|
| `PROJECT_INSTRUCTIONS.md` | claude.ai 프로젝트 지침란. 모든 스레드가 시작 때 읽는 정본 |
| `CLAUDE.md` | 작업 레포 루트. 레포를 열면 자동으로 실린다 |
| `.claude/settings.json` | 작업 레포. Claude Code가 커밋과 PR에 AI 표기를 넣지 않게 한다. 설정 설명은 아래 |
| `thread-status.md` | 공유 폴더 `worklog/threads/<슬러그>.md` |
| `thread-log.md` | 공유 폴더 `worklog/log/<슬러그>.md` |
| `rule-article.md` | 규칙 레포의 조문 파일 `rules/articles/NN-이름.md` |
| `delegation-request.md` | 보조 모델에 넘기는 요청 파일 |
| `council-brief.md` | 여러 모델 협의에 올리는 요청서 `00-brief.md` (`docs/11`) |
| `DECISIONS.md` | 관리 레포 `docs/DECISIONS.md` |

## `.claude/settings.json` 설정

| 키 | 값 | 뜻 |
|---|---|---|
| `attribution.commit` | `""` | 커밋 메시지에 붙는 표기 문구를 비운다 |
| `attribution.pr` | `""` | PR 본문에 붙는 표기 문구를 비운다 |
| `includeCoAuthoredBy` | `false` | 옛 버전용. 공동 작성자 줄을 끈다 |

설정 파일에는 주석을 넣지 않고 설명은 이 표에 둔다. 하네스가 따로 표기를 지시하는 환경에서는 이 설정만으로 부족하다. `CLAUDE.md`의 금지 규칙과 push 전 grep 검사를 같이 쓴다.
