# 근거 자료

신뢰도 표기:

| 표기 | 뜻 |
|---|---|
| [확인] | 원문을 열어 문구를 확인 |
| [중간] | 공식 문서 검색 요약이나 2차 자료로만 확인 |
| [미확인] | 주장만 있고 원문 확인 못 함 |

열람일은 2026-12-07 ~ 2026-12-28. 개인, 제3자 자료의 수치는 그 작성자의 측정으로만 본다.

## 공식 문서

| 출처 | 쓴 곳 | 신뢰도 |
|---|---|---|
| Claude Code memory: https://code.claude.com/docs/en/memory | `05` 200줄 권고, 규칙은 참고 맥락. `02` `CLAUDE.md`와 `AGENTS.md`가 같이 있을 때(2026-12-22 확인) | [확인] |
| Claude Code hooks: https://code.claude.com/docs/en/hooks-guide | `05` 압축 뒤 재주입 | [확인] |
| Claude Code skills: https://code.claude.com/docs/en/skills | `05` 스킬 로드 방식 | [확인] |
| Anthropic, Effective context engineering for AI agents (2025-09-29): https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents | `05` | [확인] |
| Anthropic, Effective harnesses for long-running agents (2025-11-26): https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents | `04` 진행 파일 | [확인] |
| OpenAI, Harness engineering (2026-02-11): https://openai.com/index/harness-engineering/ | `05` 100줄 지도 | [확인] |
| Antigravity 추가 약관: https://antigravity.google/terms | `07` `09` | [확인], 2026-12-16 다시 열람 |
| Antigravity FAQ: https://antigravity.google/docs/faq/ | `07` 다른 하네스에서 도구로 호출 허용 | [확인], 2026-12-16 열람 |
| Antigravity CLI 헤드리스: https://antigravity.google/docs/cli/headless/ | `07` | [확인] |
| Antigravity CLI 권한: https://antigravity.google/docs/cli/permissions | `07` `08` | [확인] |
| Antigravity 요금제와 모델: https://antigravity.google/docs/plans , https://antigravity.google/docs/models | `02` | [확인] |
| GitHub spec-kit: https://github.com/github/spec-kit | `05` 헌법 파일 | [확인] |
| Claude Code channels: https://code.claude.com/docs/en/channels , https://code.claude.com/docs/en/channels-reference | `11` 채팅 채널, 허용 목록, 권한 확인 전달, 연구 미리보기 | [확인], 2026-12-22 |
| Codex 승인과 보안: https://learn.chatgpt.com/docs/agent-approvals-security | `02` `07` 읽기 전용 샌드박스, 승인 정책, 샌드박스 시험 명령 | [확인], 2026-12-22 |
| openai/codex-plugin-cc: https://github.com/openai/codex-plugin-cc | `02` Claude Code용 공식 플러그인. 무료 플랜 포함. 우리는 아직 쓰지 않음 | [확인], 2026-12-22 README |
| LanguageTool: https://languagetool.org | `07` 번역 검수에서 함께 돌려 본 문법 검사 도구(6.6, 로컬 실행) | [확인], 2026-12-28 직접 실행 |
| Claude Code skills: https://code.claude.com/docs/en/skills | `13` 압축 뒤 스킬이 다시 실리는 범위 | [확인], 2027-01-01 |
| Claude 프로젝트: https://code.claude.com/docs/en/claude-projects | `13` 클라우드 스레드는 레포 설정의 훅을 실행하지 않음 | [확인], 2027-01-01 |
| ISO 9001 소개: https://committee.iso.org/standard/88464.html | `12` 프로세스 접근. 표준 본문은 읽지 않음 | [중간], 2026-12-30 공개 자료만 |
| BPMN(ISO/IEC 19510): https://www.omg.org/spec/BPMN/ISO/19510/PDF | `12` 흐름도 기호 | [확인], 2026-12-30 |
| C4 모델: https://c4model.com/faq | `12` 층을 나눠 확대하는 방식 | [확인], 2026-12-30 |
| AGENTS.md: https://agents.md | `02` 모델 구분 없는 지침 파일 | [확인], 2026-12-22 |

## 연구

| 출처 | 쓴 곳 | 신뢰도 |
|---|---|---|
| IFScale (2025-07): https://arxiv.org/abs/2507.11538 | `05` | [확인] |
| Chroma, Context Rot (2025-07): https://www.trychroma.com/research/context-rot | `05` | [확인] |
| Evaluating AGENTS.md (2026): https://arxiv.org/abs/2602.11988 | `05` | [확인] |
| On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents (2026-01): arXiv 2601.20404 | `05` 반대 방향 결과(파일 품질에 따라 갈림) | [확인] |
| VideoGameBench (2025): https://arxiv.org/abs/2505.18134 | `08` 범용 모델 화면 기반 플레이 최고 0.48% | [확인], 원 조사(2026-12-14) 기준 |
| VideoGameQA-Bench (NeurIPS 2025): https://arxiv.org/abs/2505.15952 | `08` 이미지 결함 탐지 최대 82.8%, 영상 78.1% | [확인], 원 조사 기준 |
| VideoGlitchBench (2026-04): https://arxiv.org/abs/2604.07818 | `08` 자유 서술 결함 찾기 F1 약 21~26% | [확인], 원 조사 기준 |
| TITAN (2025-09): https://arxiv.org/abs/2509.22170 | `08` 게임 상태를 구조화해 넘기는 쪽이 성과가 좋음 | [중간] |
| Anthropic, Project Vend: Phase two (2025-12-18): https://www.anthropic.com/research/project-vend-2 | `07` 같은 모델 감독이 승인 쪽으로 기움(약 8배) | [확인], 2026-12-18 원문 문장 확인 |

## 실무 사례

| 출처 | 쓴 곳 | 신뢰도 |
|---|---|---|
| Vercel, AGENTS.md outperforms skills in our agent evals (2026-01-27): https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals | `05` | [확인], 업체 자체 평가 |
| Scott Spence, skill activation evals (2026-02-08): https://scottspence.com/posts/measuring-claude-code-skill-activation-with-sandboxed-evals | `13` 스킬이 불린 비율, 요청 22개를 두 번 | [확인], 2027-01-01 원문 표 확인, 개인 평가 |
| HumanLayer, Writing a good CLAUDE.md (2025-11-25): https://www.humanlayer.dev/blog/writing-a-good-claude-md | `05` | [확인] |
| claude-code 이슈 #43733: https://github.com/anthropics/claude-code/issues/43733 | `05` 압축 복구 한계 | [확인] |
| Guney-Tepeli/gemini-delegation-for-claude-code: https://github.com/Guney-Tepeli/gemini-delegation-for-claude-code | `02` 위임 토큰 절감, 작은 일은 손해 | [확인] |
| yuting0624/antigravity-for-claude-code: https://github.com/yuting0624/antigravity-for-claude-code | `02` 큰 작업 혼합 방식 절감, 결과 검증 | [확인] |
| 3 Claude Code sessions in parallel for 8 hours: https://dev.to/kenimo49/i-ran-3-claude-code-sessions-in-parallel-for-8-hours-they-overwrote-each-others-context-twice-4bba | `04` 잠금 없는 공유 파일 | [확인] |
| Session handoff pattern: https://sahaavi.github.io/agentic-playbook/reference/patterns/session-handoff.html | `04` 고정 항목 인계 | [확인] |
| ruler: https://github.com/intellectronica/ruler , rulesync: https://github.com/dyoshikawa/rulesync | `05` 단일 원본에서 생성 | [확인] |
| Beads: https://github.com/steveyegge/beads | `05` 세션 간 작업 기억 | [확인] |
| llm-council: https://github.com/karpathy/llm-council | `11` 독립 의견, 익명 교차 평가, 의장 종합 | [확인], 2026-12-22 README |
| review-council: https://github.com/WiktorStarczewski/review-council | `07` "Agreement is not proof" | [확인], 2026-12-18 README 확인 |

## 이 묶음의 실측

`14`와 `15`의 수치는 2026년 7~9월에 다른 구성(로컬 Ollama와 코딩 도구, 로컬 세션 여럿)에서 잰 기록을 little-jotjotsaw-base에서 옮긴 것이다. 다시 재지 않았다.

`02` `03` `04` `05` `07` `08` `09` `11` `12` `13`의 수치는 2026-12-07 ~ 2027-01-01 한 사람 환경(Windows PC, 맥북, claude.ai 프로젝트)에서 잰 값이다. 표본이 작다. 표마다 날짜와 조건을 적었다.
