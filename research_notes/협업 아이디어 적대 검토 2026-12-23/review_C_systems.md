# 검토 C — 시스템 설계와 자작 대 도입

> 대상: `/tmp/claude-0/s/455215274821/scratchpad/collab_review/idea.md` (전제 P, 제안 D, 기본안 1~4)
> 검토일: 2026-12-23 (UTC). 읽기 전용으로 수행했다. 도구는 하나도 실행하지 않았고 문서, 변경 기록, API 스키마 파일만 읽었다.
> 관점: 이런 시스템을 어떻게 만드는가, 이미 무엇이 있는가. 이 저장소 규칙과의 정합, 연구 문헌은 다른 검토자의 몫이라 다루지 않는다.
> 표기: **[V]** 내가 1차 자료(클론 안의 파일)에서 직접 읽음. **[S]** 검색 요약이거나 남이 읽고 적은 노트. **[U]** 확인하지 못함. "추론:"으로 시작하는 문장은 자료에 없는 내 판단이다.
> 근거 키(A1, B2 …)는 부록 A에 경로와 버전으로 풀어 적었다. AI-DLC는 태그 `v2.12.0`의 파일을 `git show v2.12.0:<경로>`로 읽었다.

## 1. 비교표

### 1.1 네 가지 요구에 대한 비교

| 시스템(버전) | 작업 단위 기록의 위치와 작성 주체 | 병렬 작업자와 통합 | 사람용 요약 | 보드·롤업 | 근거 |
|---|---|---|---|---|---|
| **llm_workflow 현행** (HEAD f730339, 2026-12-12) | 작업 트리의 Markdown. 작업마다 `docs/work/<작업-ID>/plan.md`, `work-log.md`. 저장소 관통 싱글턴 `docs/status.md`, `docs/test-register.md`, `docs/decisions.md`. 에이전트가 산문으로 쓰고 `lint_worklog.py`가 형식과 분량을 검사한다. 자동화 훅은 Claude Code(PowerShell)에만 있고 Codex에는 진입 규칙과 프롬프트만 있다. | 규정 없음. 병렬 방안 P-01~P-08은 "보류, 적용 0건". 이 저장소 이력에 merge 커밋은 0건이다. | 작업 기록의 완료 보고와 `인계` 절(산문). | `docs/status.md`가 진행 중 작업만 한 표로 보인다(완료 행은 지운다). `render.py`가 트리를 만든다. 기간별 묶음은 없다. | L1 L2 L4 L7 L8 [V] |
| **AWS AI-DLC** v2.12.0 (2026-12-09) | Unit 산출물은 작업 트리 `aidlc/spaces/<space>/intents/<YYMMDD>-<label>/construction/<unit>/`(에이전트 작성: `code-generation-plan.md`, `code-summary.md`, `source-manifest.json`). 진행 상태 `aidlc-state.md`는 엔진이 덮어쓴다. 감사 기록 `audit/<host>-<clone>.md`는 엔진의 도구와 훅만 쓴다("Never write the audit shard yourself"). 여럿이 만드는 작업의 계획과 Unit 기록은 git ref `refs/aidlc/plans/<id8>`, `refs/aidlc/claims/<id8>/<unit>`에 둔다. | 혼자일 때: swarm. Unit마다 worktree와 하위 에이전트를 띄우고, referee(`aidlc-swarm.ts`)가 Unit마다 프로젝트 검사 명령을 다시 돌린 뒤에만 병합하며 기록 병합은 직렬로 한다. 여럿일 때: `aidlc unit take`로 Unit을 가져가 자기 워크스페이스와 자기 규칙으로 만들고 Unit 이름의 브랜치로 push한다. 병합은 저장소의 평소 방식("AI-DLC never opens a pull request"). lead 쪽은 모든 Unit이 들어온 뒤 Build and Test를 한 번 돌린다. 점유는 ref에 compare-and-swap 커밋(먼저 가져간 쪽이 이긴다). 죽은 작업자는 자동 회수하지 않는다: 24시간 ref 변화가 없으면 doctor가 anomaly로 알리고 release는 사람이 정한다. | Unit checkpoint 질문("Verified with `<full command>` (exit 0)"와 열린 finding, **Approve** / **Request Changes**). 에이전트가 쓴 `code-summary.md`. `/aidlc-replay`(세션 서사), `/aidlc-outcomes-pack`(`OUTCOMES.md`). | `/aidlc team-board`, `/aidlc --status`. Unit당 한 줄(누가 가져갔나, building since, pushed, n of m merged, waiting for). 기록에서 그때그때 파생한다("never authoritative", 보기만 하면 "records nothing"). 작업 간 보고와 기간별 보고는 읽은 범위에 없다. | A1 A2 A3 A4 A6 A7 A11 A13 A14 A18 [V] |
| **AWS sample-collaborative-ai-dlc** 2.5.1 (HEAD 2026-12-11) | 실행 상태는 DynamoDB("the source of truth for orchestration, recovery, and scheduling"). 산출물 관계는 Neptune 그래프("a re-derivable index — documents stay the source of truth"). 코드와 문서는 intent 브랜치. 에이전트는 stdio MCP 도구로만 쓰고, 출처와 모델 표시는 서버가 찍는다. git은 엔진이 소유한다("the agent never runs git and never holds credentials"). 커밋에 `AIDLC-Stage`, `AIDLC-Unit`, `AIDLC-Execution` trailer가 붙는다. | Unit마다 lane, 브랜치, 별도 런타임 세션. 엔진이 의존 순서대로 직렬 `--no-ff` 병합을 하거나 Unit별 draft PR을 연다. 배정은 엔진이 하므로 점유 경쟁이 없다. 낡은 작업자가 새 실행을 덮어쓰지 못하게 실행·stage attempt 소유권을 검사한다. | workbench의 산출물과 gate, 단계 리뷰, 마지막 PR. | 웹 UI(pipeline bar, lane board, timeline, 그래프), 단계·intent·space별 토큰과 비용. 일·주·월 보고는 읽은 범위에 없다. | W1 W2 W3 W4 W5 [V] |
| **Beads** (HEAD 3a6b78c, 2026-12-11) | 저장소 안의 Dolt 데이터베이스(`.beads/`). 원격 동기화는 `refs/dolt/data`. git 브랜치의 커밋이 아니다. 에이전트는 `bd` CLI를 부르고 CLI가 기록과 이력을 남긴다. 이슈별 감사 이력, `bd provenance`(이슈와 git SHA·PR·transcript의 연결, append-only). | `bd update --claim`(원자적). 점유에 lease TTL이 붙고 `bd heartbeat`로 늘린다. `bd reclaim`이 만료된 점유를 ready로 되돌린다(supervisor가 타이머로 실행). `bd merge-slot`으로 충돌 해결을 한 번에 하나로 묶는다. 코드 통합 자체는 다루지 않는다. 동시 쓰기는 Dolt cell-level merge, hash ID, 작성자가 여럿이면 server mode. | `bd show`(상세와 이력), 닫을 때 사유. 오래된 닫힌 이슈는 compaction으로 요약한다. | `bd ready`, `bd list`, `bd status`, `bd epic status`, `bd stale`. 전부 `--json`. 문서에 커뮤니티 웹·터미널 칸반이 여럿 실려 있다. events journal로 외부 대시보드가 따라올 수 있다(기본은 꺼짐). 기간 보고는 내장에 없다(읽은 범위). | B1 B2 B3 B4 B5 B6 B8 [V] |
| **Claude Code** (CHANGELOG 2.1.346, HEAD 2026-12-12) | 세션 transcript(사용자 홈 `~/.claude/projects`, 하네스가 기록), subagent transcript, 팀 task list(`~/.claude/tasks/`, 에이전트가 Task 도구로 갱신), OpenTelemetry(요청별 비용, `agent_id`). 저장소 안에는 아무것도 남기지 않는다. `cleanupPeriodDays`가 오래된 것을 지운다. 커밋 attribution 문구는 모델에게 주는 안내문으로 전달된다. | subagent `isolation: "worktree"`, `/batch`, workflows(실행 journal에서 재개), agent teams(실험 기능, 공유 task list와 lead. 세부 동작은 [S]). 통합은 lead나 사용자가 하고 전용 병합기는 없다. 팀 task 점유는 파일 잠금 [S]. 재개하면 task list가 비던 문제, 팀 inbox 메시지 유실 같은 수정 이력이 있다. | 하위 에이전트의 마지막 답이 lead로 돌아온다. PR. | `claude agents`(세션 목록과 상태), `/workflows`. 작업 단위 롤업과 기간 롤업은 없다. | C1 C2 C4 C5 C6 C7 C9 [V], N1 §5 [S] |
| **OpenSpec** 2.4.0 (HEAD 2026-12-12) | 작업 트리 `openspec/changes/<change-id>/`(proposal, delta spec, `tasks.md`), 또는 계획 전용 저장소(store). 에이전트가 skill 지시에 따라 쓰고 CLI는 validate와 archive만 한다. "OpenSpec never commits, pushes, or pulls". | change 폴더와 브랜치로 나눈다("One change, one owner"). 2.4.0의 `checkout: dedicated`가 worktree마다 store checkout을 따로 준다. 통합은 git과 PR에 맡기고, 충돌은 archive 때 `specs/`에서 난다. 점유와 사망 처리는 없다. | change 폴더 자체. PR에서 proposal, delta, 코드 순으로 읽으라고 안내한다. | `openspec view`(터미널 대시보드: draft·active·completed 수, task 진행률), `openspec list`와 `status`의 `--json`. 끝난 change는 `changes/archive/YYYY-MM-DD-<name>/`로 옮긴다. | O1 O2 O3 O4 [V] |
| **BMAD** v7.2.1 (2026-12-06) | 작업 트리 `tickets/tickets.toml`, `story-<slug>.md`, `story-<slug>-plan.md`. 에이전트가 쓰고 `tickets.py`(3,967줄)가 읽어 JSON으로 답한다. 상태는 `tickets.py mark`로 적는다. 외부 추적기(GitHub Issues, Jira, Linear, Notion, Trello)는 게시 대상이고, 쓴 뒤마다 `tickets.py mirror`로 맞춘다. 문서는 repo store를 "the default and best tested"라고 적는다. | 배정되지 않은 ready 티켓을 병렬로 시작할 수 있다는 안내가 전부다. 통합 규정은 읽은 범위에 없다. 점유는 assignee, 사망 처리는 없다. | plan 파일의 상태(`built` 다음의 `done`은 사람이나 오케스트레이터가 표시), epic retrospective 파일. | `tickets.py status`, `next`(ready_to_start, in_progress, blocked, program 단위 롤업), `tickets.py trace`. | M1 M2 M3 M4 [V] |
| **Spec Kit** 1.5.0 (2026-12-09) | 작업 트리 `tasks.md`의 체크박스(에이전트가 `[X]`로 표시). workflow 엔진을 쓰면 `.specify/workflows/runs/<run_id>/state.json`, `log.jsonl`을 엔진이 기록한다. | `[P]` 표시뿐이다. 실행과 통합은 에이전트 재량. 점유는 없다. | 코어에 없다. | 코어에 없다. `taskstoissues`는 1.3.0에서 코어에서 빠져 opt-in `github` 확장이 됐다(GitHub remote와 GitHub MCP 서버가 필요). 커뮤니티 카탈로그에 Jira·Linear·GitHub Projects 미러와 병렬 스케줄러가 여럿 있으나 설명만 확인했다. | K1 K2 K3 K4 K5 [V] |
| **Gitea** v28.4.0 (2026-11-15), main은 29.0-dev | 서버 DB의 issue, comment, timeline, pull request. 사람이나 토큰을 가진 호출자가 쓰고, 시각·작성자·commit 참조는 서버가 찍는다. | assignee, issue dependencies, PR과 브랜치 보호. issue 본문 수정에 `content_version` 낙관적 잠금. lease와 heartbeat는 없다. 통합은 PR merge(merge queue는 main에만 있고 출시 전). | PR 설명과 issue timeline(쓴 쪽이 책임진다). | Projects(칸반 열. API는 v28.0.0에 이미 있다), milestone(open·closed 수), time tracking, issue 목록과 time 목록의 `since`·`before` 필터, Actions. 보고서 생성기는 없다. | G1 G2 G3 G4 G7 [V] |
| **Backlog.md** 2.0.5 (클론 밖, 직접 읽음) | 작업 트리 `backlog/`에 task마다 Markdown 1파일(YAML frontmatter). `backlog` CLI가 쓰고 상태 변화는 `workflow_history`에 도구가 찍는다("No entry names who ran the command"). | 브랜치와 linked worktree(커밋 안 된 파일 포함)를 가로질러 읽는다. 점유는 assignee와 `--take-over` 확인. "Independent clones cannot guarantee exclusive ownership before they exchange changes." 필드별 `field_updated_at`으로 병합한다. | `--final-summary`("PR-ready completion notes"). | 로컬 웹 UI 칸반(`backlog browser`), 터미널 보드, `statistics --json`, milestone 진행률, 정적 HTML export. 서버와 계정이 없다. | X1 [V] |
| **Gas Town** (HEAD c781c12, 2026-12-17. README만 읽음) | Beads ledger, git worktree 기반 hooks, `.events.jsonl`. | Mayor(조정자 세션)가 convoy로 bead를 polecat(작업자)에게 배정한다. Refinery(merge queue. 검증 게이트, bisecting)가 병합한다. Witness와 Deacon이 멈춘 에이전트를 감시한다. | `gt convoy show`. | `gt feed`(터미널, problems view), `gt dashboard`(웹). | X2 [V] |

표에 넣지 않은 것.
- Vibe Kanban 0.1.48: 칸반 issue에서 브랜치 작업공간, PR로 이어지는 제품이다. README 첫머리에 "Vibe Kanban is sunsetting."이 걸려 있고, issue 기능은 "needs a self-hosted Vibe Kanban Cloud server"라고 적혀 있다. X4 [V]
- git-bug: issue를 git 객체로 저장한다("no files are added in your project"). 웹 UI와 GitHub·GitLab·Jira·Launchpad bridge가 있다. X3 [V]
- Jira "Agents in Jira", Linear의 issue delegation(담당자는 사람, 위임 대상이 에이전트), GitHub Agent HQ, `gitea-mcp`, Cline Kanban, OpenKanban, kandev, Claude Squad는 검색 요약으로 이름과 개요만 확인했다. Z1 [S]

### 1.2 가로로 읽으면

1. **기록 위치는 넷으로 갈린다.** 작업 트리의 파일(OpenSpec, BMAD, Spec Kit, Backlog.md, llm_workflow), git ref(AI-DLC의 팀 기록, git-bug, Beads의 원격 동기화), 데이터베이스(Beads, AWS sample), forge(Gitea).
2. **작성 주체는 둘로 갈린다.** 내용(요약, 설계, 계획)은 어디서나 에이전트가 쓴다. 사실(시각, 상태 전이, 누가, 어느 커밋, 검사 결과)은 도구가 찍는 쪽이 AI-DLC audit, Beads, AWS sample, Backlog.md의 history, Gitea timeline이다. OpenSpec, Spec Kit, BMAD 본문, llm_workflow는 사실도 에이전트가 적는다.
3. **동시 쓰기를 떼어 놓는 방법은 넷이다.** 작성자별 파일(AI-DLC `<host>-<clone>.md`), ref에 compare-and-swap(AI-DLC claim), 셀 단위로 병합하는 DB(Beads), checkout 분리(OpenSpec `dedicated`). 동시 쓰기를 설계로 다룬 시스템은 이 넷 가운데 하나를 쓴다. OpenSpec의 `specs/`, BMAD의 `tickets.toml`, Spec Kit의 `tasks.md`는 공유 파일로 남아 있고 충돌은 git 병합에 맡긴다(OpenSpec: "resolve it like any merge conflict").
4. **점유와 사망 처리.** lease와 heartbeat와 reclaim(Beads), CAS 점유에 사람이 release(AI-DLC), 감시 에이전트(Gas Town), 엔진이 배정(AWS sample). 나머지는 assignee 문자열뿐이다.
5. **사람이 보는 화면은 대부분 기록에서 파생한다**(AI-DLC board, OpenSpec view, BMAD status, Backlog.md board). 상태를 따로 저장하는 보드는 Gitea, Beads, AWS sample인데 이들은 그 저장소가 곧 정본이다. 같은 상태를 두 저장소에 두는 것은 BMAD의 외부 추적기 게시, Beads의 외부 추적기 동기화(`bd jira sync` 등), Spec Kit 확장의 issue 내보내기이고, 각각 맞추는 절차(`mirror`, `sync`)나 한 방향 규칙이 붙어 있다.
6. **기간(일·주·월) 묶음과 사용자 정의 양식의 보고서를 내장한 시스템은 읽은 범위에 없다.**

## 2. 설계 위험

심각도: 높음 = 적힌 대로 만들면 원하는 일을 못 하거나 사용자를 오도한다. 중간 = 운영하다 다시 만들게 될 가능성이 크다. 낮음 = 사소하다.

| 번호 | 심각도 | 대상 | 지적 | 근거 |
|---|---|---|---|---|
| F-01 | 높음 | 제안 D, 기본안 2 | **정본이 둘이 된다.** 이 저장소는 이미 "작업 폴더와 git 이력이 이력의 정본"이라고 정해 두었다. "Jira와 유사한 시스템"이 상태·담당·완료를 따로 저장하면 같은 사실이 두 곳에 있게 되고, 아이디어에는 어느 쪽이 이기는지가 없다. 둘을 다 두는 BMAD는 쓴 뒤마다, 보드를 보기 전마다 `tickets.py mirror`를 돌리게 하고, 추적기에만 있는 항목(`unmatched`), 본문 불일치("show both and ask"), 상태 매핑 손실("when two states share a tracker status the query cannot tell apart")을 사람에게 묻는다. AWS sample은 저장소마다 역할을 못 박았다(DynamoDB가 일정의 정본, 그래프는 "traceability projection", 추적기 쓰기 실패는 실행 결과를 바꾸지 않는다). AI-DLC의 보드는 저장하지 않는 파생물이다. Beads에는 커밋 메시지에는 나왔는데 열려 있는 이슈를 찾는 `bd orphans`가 있다. Spec Kit은 `tasks.md`를 issue로 내보내는 명령을 코어에서 뺐다. 추론: 보드를 저장하지 않는 파생 화면으로 만들면 이 항목은 낮음으로 내려간다. | L1, M1 M3, W2 W5, A3 A6, B3, K1 K2 [V] |
| F-02 | 높음 | 기본안 2·3·4 | **에이전트가 쓴 산문이 사실로 집계된다.** 세션이 기록을 쓰고, 지휘세션이 그것을 요약하고, 기간 보고가 그 요약을 다시 묶는다. 사용자는 맨 위만 보고 "전체 작업내용과 진척도를 관리"한다. 세 단을 거치는 동안 사실을 다시 확인하는 지점이 아이디어에 없다. AI-DLC는 반대로 한다: 감사 기록은 도구만 쓰고("The tool stamps the row"), 작업자의 완료 주장을 믿지 않으며("A swarm worker can claim its Unit converged. The framework never takes that claim on faith"), 보고의 숫자는 기록에서만 가져오고 서사만 합성한다("The skills never estimate or recount"). 그 엔진에서도 기록이 사람의 승인을 부풀린 일이 변경 기록에 남아 있다(2.11.5 "it said no findings were open and the record said you had accepted them", 2.12.0 "the agent could record it before you were asked and the record said you chose it"). 계획을 나중에 써넣은 현장 보고도 있다("a conductor generating the code first and backfilling `code-generation-plan.md`"). AWS sample은 에이전트가 보고하던 토큰 수 도구를 없애고 CLI 출력에서 잰 값으로 바꿨다. 이 저장소에서도 커밋 58건 중 메시지에 작업 ID가 있는 것은 21건이다. 실제 세션의 작업 보고 435건 중 37.24%에 사실과 다른 주장이 하나 이상 있었다는 측정이 노트에 있다 [S]. | A3 A4 A7 A9 A11 A16 A18, W4, L7 [V], N2 §7 [S] |
| F-03 | 중간 | 제안 D, 기본안 2 | **하네스와 LLM이 다르면 믿을 수 있는 공통분모가 좁다.** 일곱 하네스를 지원하는 AI-DLC가 그 차이를 문서로 남겼다: 그 문서의 표에서 Stop 시점에 대화 이력(`transcript_path`)을 주는 쪽은 Claude Code와 Codex이고, Kiro와 opencode는 "These harnesses expose no turn history to a hook at all"이다. 토큰 사용 기록은 "Claude-only"라 다른 하네스에서는 "the ledger stays empty". 파일 쓰기 훅은 셸 명령으로 쓴 파일을 놓친다("a file written by a shell command is not"). 훅으로 막을 수 없는 하네스에서는 "the prose bounds still govern". Spec Kit의 GitHub 확장은 MCP가 없는 에이전트에서 돌지 않고, Backlog.md는 2.0에서 MCP 서버를 없애고 CLI로 돌아갔다. 이 저장소의 자동화도 Claude Code 훅뿐이고 Codex는 규칙과 프롬프트만 받는다. 추론: 하네스가 공통으로 가진 것은 git, 셸에서 부를 수 있는 CLI, 저장소의 파일, 세션 식별 환경 변수(이름은 제각각: `CLAUDE_CODE_SESSION_ID`, `CODEX_THREAD_ID`)다. 기록 규약을 훅에 걸면 Codex 하위세션의 기록만 산문으로 남는다. 에이전트가 부르는 스크립트 하나에 걸어야 양쪽이 같아진다. | A3 A9 A12 A17, K2, X1, L1, C5 [V] |
| F-04 | 중간 | 기본안 2 | **여러 세션이 같은 기록에 쓴다.** 이 저장소의 `status.md`, `test-register.md`, `decisions.md`는 싱글턴이고, 소유자의 병렬 분석도 "단일 파일이라 여러 에이전트가 쓰면 충돌"이라 적고 "문서(work-log·대장·status·plan)는 쓰지 않는다 … 리드만 기록한다"(P-05)를 방안으로 냈다. 기본안 2의 "세션별로 … 모든 작업기록을 남기는"은 그 방안과 반대 방향이다. 둘을 함께 만족시키려면 기록이 작성자별 파일이어야 한다. AI-DLC가 그렇게 한다("Each clone writes its own `<host>-<clone>.md` shard, so concurrent appends never merge-conflict"). 그 대가로 작성자 사이의 순서가 사라진다(`unordered: true`, 같은 초의 행은 fail closed). git-bug는 Lamport 시계를 쓰고 Backlog.md는 "Clock differences can affect the order"라고 적는다. 잠금으로 푸는 쪽은 사고 이력이 있다(Claude Code 2.1.328 "Lock file is already being held", 2.1.333 팀 inbox "messages being lost during a write", AI-DLC "Lock Files Left Behind"). | L3 L4, A3 A10, X1 X3, C2 [V] |
| F-05 | 중간 | 전제 P, 기본안 2 | **세션을 가리키는 키와 커밋을 작업 단위에 잇는 키가 없다.** 한 클론의 worktree들은 git 이름과 이메일을 공유한다("Worktrees of one clone share its name and email"). 그러니 하위세션의 커밋은 author로 구분되지 않는다. AI-DLC는 사람을 클론의 git 이름이나 이메일로만 알고, 기록에 남기는 git 이름이 "not a signature or proof of identity"라고 적는다. Beads는 "no agent registry — assignees are plain strings"다. 커밋 메시지에 거는 방법에 대해 AI-DLC는 "Commit messages are not a channel", "Most commits are manual"이라 하고 내용 지문으로 귀속을 계산한다. Claude Code의 attribution 문구는 모델에게 주는 안내문으로 전달된다(2.1.267 "arrives as a conversation note", 2.1.269, 2.1.330). 추론: 모델이 따르지 않으면 trailer는 빠진다. 이 저장소 이력: `Co-Authored-By` 57/58(모델 이름일 뿐 세션도 작업도 아니다), `Claude-Session` 9/58(클라우드 세션만), 작업 ID 21/58. 또 세션과 작업 단위는 일대일이 아니다("A workflow may span multiple sessions"; 이 저장소에도 세션 인계 훅이 있다). 추론: 기록의 주 키는 작업 단위(작업 ID, TASK)여야 하고 세션은 그 아래의 자식이어야 롤업이 중복 없이 된다. | A5 A6 A8 A13, B2 B3, C4 C5, L1 L7, W2 [V] |
| F-06 | 중간 | 기본안 2 | **"모든 작업기록"의 분량과 보존.** 작성자가 하나인 지금도 작업 기록 21개가 300,473바이트이고, 이 저장소는 분량을 줄이는 사이클을 한 번 돌렸으며 분량을 린트로 검사한다. AI-DLC는 "this clone's audit shard has grown to thousands of lines"를 문제 해결 항목으로 두고, 옮기면 끝난 일이 안 끝난 것으로 읽힌다고 경고한다. 하네스가 가진 세션 기록은 저장소 밖에 있고 지워진다(Claude Code `cleanupPeriodDays`, 2.1.117부터 `~/.claude/tasks/`도 대상). Beads는 실행 흔적을 공유 이력에 넣지 않고("so execution traces never enter shared history"), journal은 기본이 꺼져 있고 7일·100,000행으로 자르며, 닫힌 이슈를 요약으로 줄인다. AI-DLC는 작업 기록을 `.gitattributes`로 generated 표시해 PR에서 접는다. 추론: 원본(전사)과 기록(사실과 결정)을 나누고, 원본에는 보존 기한을, 기록에는 크기 상한을 두지 않으면 저장소와 컨텍스트가 먼저 찬다. | L1 L7 L8, A1 A10, B1 B4 B5, C6 [V] |
| F-07 | 중간 | 기본안 2·3·4 | **비용이 한쪽 하네스에서만 보인다.** 기록하고 요약하는 일 자체가 토큰을 쓴다. 그런데 AI-DLC의 사용량 기록은 Claude Code에서만 돈다("Claude-only … on Kiro/Codex/opencode no producer runs"). AI-DLC는 파일 크기로 토큰을 어림하던 것을 버렸다("guesswork and has been removed"). AWS sample은 하네스마다 계산이 다르다고 길게 적는다(Codex는 누적값이라 빼야 하고, Kiro는 credit 추정이며, 불완전하면 "At least"로 표시). Claude Code는 2.1.345부터 요청별 비용을 OpenTelemetry로 내보낸다. 추론: 대시보드에 비용 칸을 두면 Codex 하위세션은 빈칸이 되고, 채우려면 하네스별 수집기를 따로 만들어야 한다. | A9 A11 A12, W3 W4, C7 [V] |
| F-08 | 중간 | 제안 D | **추적기에 쓰는 에이전트의 자격증명과 권한.** Gitea 토큰 scope는 `read:issue`·`write:issue`·`write:repository`처럼 범주 단위다. 봇 계정 유형은 v28.0.0에 있다. BMAD의 Jira store는 사용자가 로그인해 둔 `acli`를 에이전트가 그대로 쓴다. AWS sample은 반대로 에이전트에게 자격증명을 주지 않고, Jira 댓글은 위임한 계정 이름으로 올라가며 `write:jira-work` scope를 따로 요구한다. AI-DLC는 다른 Claude 세션이 보낸 "Approve"를 사람의 답으로 치지 않게 고쳤다(2.11.3). 추론: 지휘세션이 사람의 토큰으로 추적기에 쓰면 "승인됨", "완료"를 에이전트가 사람 이름으로 적을 수 있다. 사람이 여럿이 되면 이 항목은 높음으로 올라간다. | G4 G7, M2, W2 W5, A5 A16 [V] |
| F-09 | 중간 | 제안 D | **오프라인, 추적기 장애, 재시도.** 서버형 추적기는 꺼질 수 있고 세션은 그 사이에도 일한다. 읽은 시스템은 로컬 기록을 먼저 쓰고 원격은 나중에 맞춘다: AI-DLC("A claimed checkout resumes from its local stamp and disk evidence without network access", take는 "recorded there when a push next goes through"), Beads("Works offline"), Backlog.md("A failed fetch leaves the last fetched branches readable"), AWS sample("Tracker write failures do not change a successfully completed intent to failed"). 재시도는 중복을 만든다: Spec Kit "an uncheckpointed side effect can repeat; make external writes safe to retry", Claude Code 2.1.341 "background sessions sometimes repeating their first prompt or a tool call after a restart", Spec Kit 0.11.3 "skip tasks that already have a GitHub issue". 이 저장소의 훅은 fail-open이다. 추론: 기록 쓰기는 멱등 키를 가져야 하고, 추적기가 없어도 작업이 끝날 수 있어야 한다. | A2 A6, B4, X1, W5, K1 K4, C8, L1 [V] |
| F-10 | 중간 | 기본안 4 | **사용자 정의 양식과 기간 묶음은 구조화된 필드가 있어야 된다.** 요약이 산문이면 양식을 바꿀 때마다 LLM으로 다시 써야 하고, 그때마다 내용이 달라질 수 있다. 읽은 시스템은 데이터와 표현을 나눈다: AI-DLC `aidlc engine runtime summary --json`, `aidlc engine audit history`, Beads `--json`과 journal, BMAD `tickets.py`("Output is one JSON object on stdout"), Backlog.md `statistics --json`, Gitea 목록 API의 `since`·`before`. 완료 시각을 경로에 넣는 방법도 있다(OpenSpec `changes/archive/YYYY-MM-DD-<name>/`). Gitea 저장소의 `cliff.toml`에는 커밋 메시지를 유형별 그룹("Features", "Bug Fixes" 등)으로 나누는 규칙(`commit_parsers`)이 있다(추론: 릴리스 노트 생성용). 이 저장소의 `status.md`는 완료 행을 지우고 완료 시각을 요약 문장과 변경 이력 표에 적는다. 그대로는 기간별 집계의 입력이 되지 못한다. 그리고 6번(1.2)대로 이 기능을 내장한 시스템이 없으므로 이 조각만은 직접 만들게 된다. | L2, A3 A11, B3 B5, M4, O2, X1, G1 G6 [V] |
| F-11 | 중간 | 전제 P | **통합이 지휘세션의 판단에 걸려 있다.** 읽은 시스템은 조정하는 LLM과 병합을 결정하는 도구를 나눈다. AI-DLC에서 conductor는 "a thin forwarding loop"이고 순서는 엔진이, 병합 가부는 referee가 정한다(`finalize`가 "re-run the check on every claimed unit"). Gas Town은 Refinery가 검증 게이트를 거쳐 병합한다. AWS sample은 엔진이 의존 순서대로 직렬 병합한다. AI-DLC 2.11.5는 병합 질문 전에 main과의 병합을 먼저 시도한다. worktree의 출발점도 걸린다: Claude Code의 `worktree.baseRef` 기본값 `fresh`는 `origin/<default>`에서 갈라지므로 하위세션은 지휘세션의 push 안 된 커밋을 못 본다(2.1.133). 서로 다른 파일만 고쳐도 충돌한 쌍이 충돌의 47.3%였다는 측정이 노트에 있다 [S]. Claude Code 2.1.330부터 2.1.346 사이 여섯 판에 worktree가 지워지거나 커밋이 사라지는 문제의 수정이 들어 있다. 소유자의 분석 문서도 병합 뒤 HEAD에서 다시 검증(P-06), 범위 확인(P-07)을 방안으로 적었으나 보류 상태다. | A7 A13 A16 A18, X2, W2, C1 C3, L4 [V], N1 §1 [S] |
| F-12 | 중간 | 전제 P, 제안 D | **죽은 하위세션, 죽은 지휘세션.** 하위세션이 컨텍스트 소진이나 재시작으로 끝나면 기록은 "진행 중"에 머문다. Beads는 lease가 만료되면 되돌리고, AI-DLC는 가져간 날짜를 보드에 보여 주며("so a take that has gone quiet is plain to see") 회수는 사람이 한다. Gas Town은 감시 계층을 따로 둔다(Zombie = "Dead tmux session"). Claude Code 쪽 이력: 2.1.333 "idle background sessions … never being retired, which left their processes running for days", 2.1.198 죽은 teammate가 "failed"를 보고하게 수정, 2.1.251 teammate의 마지막 답이 lead에 닿지 않던 문제, 2.1.311 재개하면 팀 task list가 비던 문제. 지휘세션이 죽는 경우는 더 크다. 소유자 문서도 "병렬 실행 중 인계하면 진행 중 서브에이전트가 사라짐"이라 적었다. 추론: 묶음의 상태(누구에게 무엇을 맡겼고 무엇이 돌아왔나)가 지휘세션의 대화가 아니라 파일에 있어야 새 지휘세션이 이어받는다. | B2 B3, A6, X2, C2 C8 C9, L4 [V] |
| F-13 | 중간 | 제안 D("만들어서") | **직접 만든 대시보드의 유지 비용.** 같은 것을 만든 쪽의 규모: AWS sample은 VPC, Neptune, ECS Fargate, Lambda, DynamoDB, Cognito 등을 배포한다. BMAD는 티켓 읽기 스크립트만 3,967줄이다. AI-DLC는 v2.11.1에서 v2.12.0까지 7주에 커밋 1,010개, 릴리스 다섯 번이 모두 "breaking for scripts"다. 검색에서 가장 많이 나온 에이전트용 칸반인 Vibe Kanban [S]은 README에 "sunsetting"을 걸었다 [V](이유는 [U]). Beads 문서의 커뮤니티 UI 목록에는 "Historical / Stale" 절이 따로 있다. Spec Kit은 추적기 연동을 코어에서 뺐다("provider-specific project management, not part of the provider-neutral Spec-Driven Development lifecycle"). | W1, M4, A16 A19, X4, B8, K1 K2 [V] |
| F-14 | 낮음 | 기본안 3 | **통합 요약의 자기 참조.** 통합을 정리한 기록은 병합 커밋의 SHA를 담아야 하는데 같은 커밋에 들어갈 수 없다. 이 저장소의 종결 절차가 이미 같은 문제를 적어 두었다("커밋은 자기 SHA를 담을 수 없고"). AI-DLC는 기록을 브랜치 밖 ref에 두고, 커밋을 가리키는 행(`SOURCE_COMMITTED`)은 나중에 덧붙이는 "enrichment only"로 둔다. 추론: 단위 요약은 통합 커밋 다음의 문서 전용 커밋이거나 생성물이어야 한다. | L6, A1 A8 [V] |

## 3. 공백과 중복

### 3.1 읽은 시스템 어디에도 없는 것

1. **기간(일·주·월)으로 묶어 사용자 양식으로 내는 보고서.** AI-DLC는 작업 하나의 보기만 있고(`/aidlc-session-cost`, `/aidlc-replay`, `OUTCOMES.md`), AWS sample은 intent와 space 단위 지표, Beads와 Backlog.md는 현재 상태 통계, Gitea는 재료(기간 필터, milestone, time tracking)만 준다 [V]. 세션 로그와 커밋에서 주간 보고를 만드는 작은 도구들이 있다는 것은 검색으로만 확인했다(Iiwi, gadaj, ai-code-sessions) [S].
2. **이 워크플로우의 Markdown 기록 형식에 세션을 도구로 찍어 넣는 층.** 도구가 찍는 기록은 AI-DLC(자기 디렉터리 구조), Beads(Dolt), AWS sample(DynamoDB)에 있지만 모두 자기 저장 형식이다. `docs/work/<작업-ID>/` 아래에 wf-doc 형식으로 남기는 것은 당연히 어디에도 없다.
3. **승인된 기준선, ADR/DCR, 테스트 대장의 증거와 보드의 연결.** 이 워크플로우 고유의 것이다. AI-DLC는 자기 gate와 receipt로 같은 일을 한다.
4. **Gitea용 연동.** Beads의 동기화 대상(Jira, Linear, GitHub, GitLab, Azure DevOps, Notion), BMAD의 store(GitHub, Jira, Linear, Notion, Trello), git-bug의 bridge(GitHub, GitLab, Jira, Launchpad), Spec Kit 저장소 전체에 Gitea는 없다 [V, 부재 확인]. `gitea-mcp`가 있다는 것은 검색으로만 확인했다 [S].

### 3.2 새로 만들면 다시 만드는 것

| 만들려는 것 | 이미 있는 것 | 근거 |
|---|---|---|
| ID·상태·의존·담당을 가진 이슈 모델 | Beads, Backlog.md, BMAD `tickets.toml`, Gitea issue, git-bug | B4, X1, M1, G1, X3 |
| 칸반 보드 화면 | Gitea Projects(API 포함), Backlog.md 웹·터미널 보드, Beads 커뮤니티 UI, Gas Town `gt dashboard` | G1, X1, B8, X2 |
| 점유, lease, 죽은 작업자 회수 | Beads `--claim`·`heartbeat`·`reclaim`, AI-DLC claim ref | B2 B3, A2 A6 |
| 병렬 실행, worktree 격리, 되돌려 병합 | Claude Code subagent·`/batch`·workflows, AI-DLC swarm referee, Gas Town Refinery, AWS sample lane | C1 C9, A7, X2, W2 |
| 도구가 찍는 감사 기록 | AI-DLC audit shard, Beads 이력·provenance·journal, Spec Kit `log.jsonl` | A3, B3 B5, K4 |
| 세션 전사와 사용량 | Claude Code transcript, OpenTelemetry | C5 C6 C7 |
| 추적기 동기화 엔진 | BMAD `mirror`, Beads `bd jira sync` 등, Spec Kit 커뮤니티 미러 | M3, B3, K5 |
| 커밋을 작업 단위에 귀속 | AI-DLC `aidlc attest resolve`, Beads `bd provenance`·`bd orphans`, Gitea timeline의 commit 참조 | A8, B3, G1 |
| 계획 트리와 진행 중 목록 | 이 저장소의 `render.py`, `docs/status.md` | L2 L8 |
| 조정자와 작업자와 기록을 묶은 전체 | Gas Town(Mayor, polecat, convoy, Beads). Beads 문서에 실린 `beads-pm-kit`은 "report progress", "run a batch in parallel worktrees"를 내걸고 Claude Code와 Codex용으로 배포한다고 적혀 있다(목록의 설명만 읽음) | X2, B8 |

## 4. 선택지

| 선택지 | 주는 것 | 비용 | 1인(지금) | 다인(나중) | 근거 |
|---|---|---|---|---|---|
| **A. git 기록에서 뷰를 생성 (추적기 없음)** | 지금의 `docs/work/` 기록이 그대로 정본. 보드와 기간 보고는 스크립트가 만든다. 서버 없음, 오프라인. 추론: 셸을 쓸 수 있는 하네스면 같은 스크립트를 부를 수 있어 하네스를 가리지 않는다. | 작다. 이미 `render.py` 343줄, `lint_worklog.py` 353줄이 있다. 더할 것: 작성자별 세션 기록 파일, 사실을 찍는 스크립트, 보고서 생성기. 실시간 보드, 알림, lease는 없다. | 맞는다 | 기록 구조는 그대로 간다. 싱글턴을 생성 색인으로 바꾸는 일(소유자 문서의 S35)이 먼저다. | L2 L5 L8, A3 A11, O4, M4 |
| **A′. 같은 계열을 도입: Backlog.md** | task당 Markdown 1파일, 도구가 찍는 상태 이력, final summary, 웹·터미널 칸반, 통계, 정적 HTML. 브랜치와 worktree를 가로질러 읽는다. | 중간. wf-doc 형식과 다른 두 번째 task 형식이 생긴다(작은 F-01). 설계·승인·테스트 대장과의 연결은 직접 해야 한다. Windows 동작은 확인하지 못했다 [U]. | 조건부 | 조건부. "Independent clones cannot guarantee exclusive ownership"이라 점유는 약하다. | X1 |
| **B0. forge의 PR을 작업 단위 기록으로** | 하위세션 브랜치마다 PR 하나. PR 설명이 단위 요약, merge가 통합 사건. 시각·커밋 목록·병합자는 forge가 찍는다(Gitea API의 `merged_at`, `merged_by`, `merge_commit_sha`, `/pulls/{index}/commits`). 커밋 귀속이 따로 만들지 않아도 생긴다. | 작다. 오프라인에서는 못 쓴다. 요구사항·설계 단계의 기록은 PR 모양이 아니다. | 맞는다(지금 origin이 forge다) | 맞는다. 승인자 지정, 보호 브랜치와 이어진다. | W2, O2, G1, A1 |
| **B1. Gitea issue·Projects·milestone·time tracking을 추적기로** | 웹 칸반, issue timeline(commit 참조 필드 `ref_commit_sha`), milestone 집계, 기간 필터 API, 봇 계정, 낙관적 잠금. | 중간. Gitea 인스턴스, 토큰 관리, 에이전트의 쓰기 경로(CLI나 MCP). `docs/work/`와 issue 사이의 정본 규칙을 정해야 한다(F-01). lease 없음. 보고서는 여전히 직접 만든다. | 과하다 | 맞는다. 단 issue는 색인으로, 내용의 정본은 git으로 두는 조건에서. | G1 G2 G3 G4, M3 |
| **C. 에이전트용 추적기: Beads (필요하면 Gas Town)** | 원자적 점유, lease, 회수, hash ID, 의존 그래프(`bd ready`), 다중 작성자 병합, `--json`, 커뮤니티 보드, `bd setup claude`·`bd setup codex`. Gas Town은 조정자·작업자·merge queue·감시까지. | 중간에서 큼. Dolt 의존, git 브랜치 밖의 두 번째 저장소(F-01), Markdown 문서와 양방향 링크라는 이 워크플로우의 전제와 다른 모델. Gitea 연동 없음. | 과하다 | 동시에 도는 에이전트가 많아져 점유와 회수가 병목일 때 맞는다. 사람 사이의 승인과 리뷰는 여전히 forge가 맡는다. | B1 B2 B3 B4 B6, X2 |
| **D. 엔진 도입: AI-DLC, 또는 AWS sample 플랫폼** | 전부(Unit, 점유, 보드, 감사, 귀속, 일곱 하네스, Windows 네이티브 설치). sample은 웹 대시보드와 비용 화면까지. | 크다. 이 워크플로우를 통째로 바꾼다(5 phase 33 stage, `aidlc/` 구조). 7주에 릴리스 다섯 번이 모두 "breaking for scripts". sample은 AWS 계정과 상시 과금 자원. 기간 보고는 없다. | 맞지 않는다 | 방법론을 갈아탈 때만 | A1 A16 A19, W1 |
| **E. 추적기를 직접 제작 (제안 D 문자 그대로)** | 원하는 양식과 화면 그대로. | 가장 크다. 서버, DB, UI, 인증, 하네스별 어댑터, git 동기화, 그리고 유지. 3.2의 대부분을 다시 만든다. | 맞지 않는다 | Gitea와의 연동을 또 만들어야 한다 | F-13의 근거 |

**어느 쪽이 맞는가.** 1인인 지금은 A다. 같은 기록 위에 forge가 생기면 B0를 얹는다. 다인이 되면 A의 기록을 그대로 두고 B1을 색인으로 얹는다.

**한 경로가 둘을 다 받는가.** 받는다. 조건은 셋이다. 추론이지만 각각 읽은 사례가 있다.
1. 기록이 작업 단위당, 작성자당 한 파일이다(AI-DLC shard, Backlog.md, OpenSpec change 폴더, 소유자 문서 S35).
2. 사실은 도구가 찍고 보드와 보고서는 생성한다(AI-DLC "never authoritative", `runtime summary --json`).
3. forge가 생기면 정본을 나눈다: 내용과 증거는 git, 배정·리뷰·병합 상태는 forge. issue와 PR은 같은 작업 ID를 가진 색인이다(AWS sample의 "projection", BMAD의 "publication").

이 조건이면 Gitea로 옮길 때 기록을 옮기지 않는다. 반대로 E나 C로 시작하면 두 번째 저장소가 먼저 생기고, 나중에 Gitea가 세 번째가 된다.

**A에서 더 만들 것 (제안).** 근거가 되는 사례를 괄호에 적는다.
- 세션 기록은 `docs/work/<작업-ID>/` 아래에 세션(작성자)마다 파일 하나, 덧붙이기만 한다(A3).
- 시각, 세션 ID(환경 변수), HEAD SHA, 작업 ID와 TASK ID, 실행한 검증 명령과 종료 코드는 스크립트가 찍는다. 에이전트는 그 스크립트를 부르기만 한다(A4, A9).
- 통합 지점에서 검증 명령을 스크립트가 다시 돌리고 그 결과를 단위 요약에 붙인다(A7, A18).
- `status.md`와 기간 보고서는 생성물로 둔다. 숫자와 목록은 기록에서, 서사만 LLM이 쓴다(A11).
- 원본 전사는 저장소에 넣지 않고 하네스 보관분을 가리키기만 한다(B4, C6).

## 5. 아이디어가 시스템 설계로서 옳은 점

1. **통합자를 하나로 둔 것(전제 P).** 병합을 다루는 시스템은 모두 병합을 직렬로 만든다: AI-DLC("main lands each Unit", 기록 병합 직렬화), AWS sample("serialized `--no-ff` merges in dependency-safe order"), Gas Town Refinery, Beads `bd merge-slot`("only one agent can hold at a time"). [V] A6 A7, W2, X2, B2
2. **작업자가 각자 커밋하게 한 것(전제 P).** 커밋은 세션이 죽어도 남는 인계 단위다. AWS sample은 "commits and pushes after **every** stage exit … so no work is ever lost"이고, Claude Code는 커밋 안 된 worktree 작업이 사라지는 문제를 최근까지 고쳤다. [V] W2, C3
3. **작업 단위마다 대화 밖에 기록을 둔 것(기본안 2).** 방법론과 추적기 쪽 시스템은 모두 안정된 ID를 가진 단위 기록을 둔다(Claude Code만 저장소 밖 세션 기록에 머문다). AWS sample README의 문제 진술이 같은 말이다: "When an agent session ends, the reasoning goes with it." [V] W1
4. **이슈 아래에 세션 기록을 두는 모양(기본안 2).** 이슈가 부모이고 세션 기록이 자식인 구조는 세션과 작업 단위가 일대일이 아니라는 사실에 맞는다. [V] A13
5. **통합 경계에서 단위 요약을 만들어 사람에게 그것을 보이는 것(기본안 3).** AI-DLC의 Unit checkpoint와 `code-summary.md`, Backlog.md의 final summary가 같은 자리에 있다. LLM 리뷰어에게 전체 궤적을 줘도 재현율이 23.03%에서 25.87%로만 올랐다는 측정이 노트에 있다 [S]. 요약으로 보는 것 자체는 맞고, 남는 조건은 요약의 사실 부분이 기록에서 나와야 한다는 것(F-02)이다. [V] A7 A14, X1, [S] N2 §4
6. **양식을 사용자가 정하게 한 것(기본안 4).** 데이터와 표현을 나누라는 요구와 같고, 읽은 시스템의 `--json` 출력들이 그 방식이다. [V] A11, B3, M4, X1
7. **사람과 AI의 병렬, 사람과 사람의 병렬을 같은 문제로 본 것.** AI-DLC가 한 Unit 모델로 둘을 다 받는다("Units in Construction"과 "People, in team mode"를 한 목록에 둔다). 소유자 문서도 "한 번 설계해 두 용도에 쓴다"고 적었다. [V] A15, L4

## 6. 종합 판단과 확인하지 못한 것

1. 전제 P의 뼈대(통합자 하나, 작업자별 커밋)와 기본안 2~4의 모양(단위 기록, 단위 요약, 롤업)은 읽은 시스템들과 같은 방향이다.
2. 제안 D를 "상태를 따로 저장하는 Jira 유사 시스템을 새로 만든다"로 읽으면 높음이 둘이다: 정본이 둘이 되어 어긋나고(F-01), 에이전트의 산문이 사실로 집계된다(F-02).
3. 이슈 모델, 보드, 점유와 회수, 병렬 실행과 병합, 감사 기록, 추적기 동기화는 이미 있다. 없는 것은 기간별·사용자 양식 보고서와, 이 워크플로우의 Markdown 기록에 세션을 찍어 넣는 얇은 층뿐이다.
4. 1인인 지금은 git 기록에서 보드와 보고서를 생성하는 쪽(A)이 맞는다. 서버가 없고, 오프라인에서 돌고, 하네스를 가리지 않는다.
5. 다인이 되면 같은 기록 위에 Gitea의 PR·issue·Projects를 색인으로 얹는다(A에 B). 기록을 옮기지 않으므로 한 경로가 둘을 다 받는다.
6. AI-DLC는 통째로 들일 대상이 아니라 설계를 빌려 올 곳이다: 작성자별 덧붙이기 파일, 도구가 찍는 사실, 통합 지점의 검사 재실행, 저장하지 않는 보드.
7. Beads는 동시에 도는 에이전트가 많아져 점유와 회수가 병목이 될 때 다시 본다.

**확인하지 못한 것**
- `code.claude.com` 문서에 닿지 못했다. agent teams의 task 점유 방식(파일 잠금), teams에 worktree 격리가 없다는 점, `/batch`의 규모는 노트에서 옮긴 것이다 [S]. Claude Code는 `CHANGELOG.md`만 직접 읽었다.
- Gitea의 사용자 문서와 릴리스 페이지를 열지 못했다. 기능은 태그의 swagger, `app.example.ini`, 소스 두 파일에서 확인했다. Projects 화면의 실제 동작, 29.0 출시일, Jenkins 연동은 [U]. `gitea-mcp`는 [S].
- Codex CLI 자체 문서는 읽지 않았다. `CODEX_THREAD_ID`, Stop의 `transcript_path`는 AI-DLC 문서의 기술이다.
- Beads 클론은 얕아서 태그가 없다. v1.4.0 출시일은 노트의 값이다 [S]. Windows에서의 Dolt 설치는 [U].
- AI-DLC와 다른 도구의 소스 코드는 읽지 않았다. 동작 서술은 문서와 변경 기록의 문장이다. 어느 도구도 실행하지 않았다.
- Gas Town은 README만, Spec Kit 커뮤니티 확장과 Beads 커뮤니티 도구는 목록의 설명만 읽었다.
- Vibe Kanban이 접는 이유 [U]. Jira, Linear, GitHub Agent HQ는 [S].
- 전제 P를 소유자가 실제로 어디서 써 왔는지. 이 저장소에는 merge 커밋이 없고 병렬 규정도 보류 상태라, 다른 저장소에서의 실천으로 보인다(추론).
- arXiv 수치는 모두 노트를 거친 것이다 [S].

검토 중 만든 보조 자료(결과물 아님): 추가로 받은 얕은 클론 `/tmp/claude-0/s/455215274821/scratchpad/collab_review_extra/`(backlog-md, gastown, git-bug, vibe-kanban), 변경 기록 검색 스크립트와 추출 파일 `/tmp/claude-0/s/455215274821/scratchpad/collab_review_tools/`.

## 부록 A. 근거 목록

### llm_workflow — `/home/user/llm_workflow`, HEAD f730339 (2026-12-12) [V]
- **L1** `README.md` L50("작업 폴더와 git 이력이 이력의 정본"), L52(작업 기록의 형식과 분량을 린트로 검사), L65~84(Claude Code 훅, "훅은 fail-open"), L97~108(Codex는 진입 규칙과 프롬프트)
- **L2** `docs/status.md` L13(완료 작업은 싣지 않음), L44~48(작업 목록), L63~105(변경 이력 표)
- **L3** `docs/work/20260814-multiuser-workflow/work-log.md` L48~51(싱글턴 충돌, 전역 번호), L73, L77~80
- **L4** `docs/research/20261025-aidlc-trends/07_parallel_tasks.md` L7(보류, 적용 0건), §0 4항, §2, P-05~P-07, §4 마지막 항("한 번 설계해 두 용도에 쓴다")
- **L5** `docs/research/20261025-aidlc-trends/00_trends_vs_workflow.md` L18, S35("행 1개 = 파일 1개 + 생성 색인")
- **L6** `skills/wf-implement/references/closing.md` L7~9
- **L7** `git log`: 커밋 58, merge 커밋 0, 메시지에 작업 ID가 있는 커밋 21, `Co-Authored-By`가 있는 커밋 57, `Claude-Session`이 있는 커밋 9
- **L8** `skills/wf-tree/scripts/render.py`(343줄), `skills/wf-doc/scripts/lint_worklog.py`(353줄), `docs/work/*/work-log.md` 21개 합계 300,473바이트

### AWS AI-DLC — `/tmp/claude-0/s/455215274821/scratchpad/repos/aidlc-workflows`, 태그 `v2.12.0` (2026-12-09) [V]
- **A1** `CHANGELOG.md` 2.12.0 절: L8, L18("Just me" / "Several teams or people"), L21("AI-DLC never opens a pull request"), L25, L81(`.gitattributes`로 generated 표시), L124~125(`refs/aidlc/claims/…`, `refs/aidlc/plans/…`, State Version 9)
- **A2** `docs/guide/12-cli-commands.md` L36, L49~74, L734~742, L751~757(claim CAS), L815~855(`unit take`), 그 다음 절 `/aidlc unit push`(`source-manifest.json`의 파일만 커밋, "no force, no `--no-verify`")
- **A3** `docs/guide/10-state-and-audit.md`: State File("the single source of truth"), Unit Progress("rewritten by `next`, never authoritative"), Audit Trail("AIDLC's tools and hooks write it"), What gets logged("a file written by a shell command is not"), How to read(`unordered: true`), Who decided, 표("Append-only", "per-clone shards under `audit/`; no merge conflicts")
- **A4** `core/aidlc-common/protocols/stage-protocol.md` L576("The tool stamps the row. Never write the audit shard yourself."), L817 이하(Audit trail rules)
- **A5** `core/knowledge/aidlc-shared/audit-format.md`: Emitter-Owned Fields, Git Name("It is not a signature or proof of identity")
- **A6** `docs/guide/workshop-mode.md` L1~40, L293~345("Exactly one concurrent claimant wins"), L547~630(보드, doctor의 24시간, release tombstone, "without network access"), L631~690(신원: git 이름·이메일, "Worktrees of one clone share its name and email"), L940~1008(보드 예시, "so a take that has gone quiet is plain to see", "records nothing")
- **A7** `docs/harness-engineering/08-construction-and-swarm.md`: Checkpoint and approval evidence("Verified with `<full command>` (exit 0)"), Wiring convergence("The framework never takes that claim on faith"), The driver seam, Where it becomes a code change("the lying-conductor guard", "serialise AIDLC metadata merge-back")
- **A8** `docs/reference/20-commit-provenance.md` §2~§4, §7("Most commits are manual", "Commit messages are not a channel", "anyone who can write to the repository can write a receipt", "enrichment only")
- **A9** `docs/reference/06-hooks-and-tools.md` L50(`fold-usage.ts` "Claude-only"), L1192(세션 환경 변수), L1670~1677(evidence 표, "These harnesses expose no turn history to a hook at all"), L2197(field report)
- **A10** `docs/guide/15-troubleshooting.md` L953 이하(Audit Log Growing Too Large, Lock Files Left Behind)
- **A11** `docs/guide/11-session-management.md` L182~245(Session Skills, "Every number they report comes straight from the data plane", "There is deliberately no token estimate")
- **A12** `docs/guide/02-your-first-workflow.md` L455("Tokens and cost … (Claude Code only …)")
- **A13** `docs/guide/glossary.md`: Board, Audit trail, Claim, Conductor, Engine, Result, Session
- **A14** `docs/guide/14-artifacts-reference.md` L275(3.5 Code Generation 산출물)
- **A15** `docs/guide/04-phases-and-stages.md` L72~89, L284~294
- **A16** `CHANGELOG.md` 2.11.5 L155, L179, L189(`/aidlc unit pin`이 병합 질문 전에 main과의 병합을 시도); 2.11.3 L398; 2.11.2~2.12.0 다섯 절의 "Compatibility: breaking for scripts"(L6, L139, L239, L383, L464)
- **A17** `docs/harness-engineering/09-porting-to-a-new-harness.md` 머리말, Step 2
- **A18** `docs/reference/17-skill-system.md` §6 L224~246(referee `finalize`)
- **A19** `README.md` L1~52; `git rev-list --count v2.11.1..v2.12.0` = 1010

### AWS sample — `/tmp/claude-0/s/455215274821/scratchpad/repos/sample-collaborative-ai-dlc`, HEAD c4915db (2026-12-11), CHANGELOG 최신 2.5.1 (2026-12-10) [V]
- **W1** `README.md`: 소개 문단, Watch 절의 문제 진술("When an agent session ends, the reasoning goes with it."), Quickstart의 WARNING(배포 자원), How it works
- **W2** `docs/concepts/execution.md`: Durable execution state, Engine-owned git, Human gates, The artifact graph, Observability
- **W3** `docs/using-the-platform/intent-observability.md`: The execution page(Usage & activity), Space-level metrics
- **W4** `CHANGELOG.md` L306(#466 소유권 검사), L310(`collect_metric` 제거)
- **W5** `docs/using-the-platform/git-integration.md`: Binding a tracker to a space(Jira 위임 계정), Delivery updates("Tracker write failures do not change a successfully completed intent to failed", `write:jira-work`)

### Beads — `/home/user/steveyegge/beads`, HEAD 3a6b78c (2026-12-11). `CHANGELOG.md` 맨 위는 `[Unreleased]`, 날짜가 있는 마지막 절은 1.3.4 (2026-11-04) [V]
- **B1** `README.md` L1~70
- **B2** `docs/multi-agent/coordination.md`
- **B3** `docs/CLI_REFERENCE.md`: 명령 색인, L324(`--actor`), `bd heartbeat` L968 이하, `bd provenance` L1303 이하, `bd reclaim` L1463 이하, `bd orphans` L8066 이하. 저장소 전체에서 "gitea" 검색 결과는 테스트 파일 1개뿐
- **B4** `docs/architecture/index.md`
- **B5** `docs/reference/events-journal.md`
- **B6** `docs/reference/worktrees.md`
- **B8** `docs/community-tools.md`(Web UIs, Claude Code Orchestration, Coordination Servers, Historical / Stale)

### Claude Code — `/home/user/anthropics/claude-code/CHANGELOG.md`, HEAD ec74d79 (2026-12-12), 맨 위 2.1.346 [V]
- **C1** 2.1.49, 2.1.50(worktree 격리, `WorktreeCreate` 훅), 2.1.63(`/batch`), 2.1.133(`worktree.baseRef`, 기본 `fresh`)
- **C2** 2.1.178(`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`), 2.1.84, 2.1.117, 2.1.119, 2.1.323, 2.1.311, 2.1.328, 2.1.333, 2.1.251, 2.1.198
- **C3** 2.1.346, 2.1.345, 2.1.339, 2.1.335, 2.1.334, 2.1.330(worktree 삭제와 작업 유실 수정)
- **C4** 2.0.60, 2.0.62, 2.1.9, 2.1.183, 2.1.251, 2.1.267, 2.1.269, 2.1.281, 2.1.330(커밋 attribution)
- **C5** 2.1.132(`CLAUDE_CODE_SESSION_ID`), 2.1.154, 2.1.69(`agent_id`), 2.0.42(`agent_transcript_path`), 2.1.47, 2.1.139, 2.1.145
- **C6** 2.1.101, 2.1.248(30일), 2.1.117(`~/.claude/tasks/`), 2.1.336(transcript 5 MB 초과), 2.1.345(`~/.claude/projects`)
- **C7** 2.1.345(OpenTelemetry에 요청별 비용)
- **C8** 2.1.341, 2.1.336, 2.1.333(백그라운드 세션의 반복 실행, 은퇴하지 않는 세션)
- **C9** 2.1.345, 2.1.305(workflow를 실행 journal에서 재개)

### OpenSpec — `/tmp/claude-0/s/455215274821/scratchpad/repos/OpenSpec`, HEAD 0512477 (2026-12-12), 2.4.0 [V]
- **O1** `CHANGELOG.md` 2.4.0 L9~15, 2.3.0 L31~43
- **O2** `docs/team-workflow.md`
- **O3** `docs/stores-beta/user-guide.md`, `docs-lab/multi-repo/stores.md` L259~303
- **O4** `openspec/specs/cli-view/spec.md`, `docs/cli.md` L510~518

### BMAD — `/tmp/claude-0/s/455215274821/scratchpad/repos/BMAD-METHOD`, HEAD 5b9138e (2026-12-06) = v7.2.1 [V]
- **M1** `skills/method/bmod-method/help/ticketing-setup.md`, `ticketing-and-epics.md`
- **M2** `skills/method/bmad-agent-po/config/repo-ticketing.toml`, `jira-ticketing.toml`
- **M3** `skills/method/bmad-agent-po/references/board.md`(Start, Status, Tracker sync)
- **M4** `skills/method/bmod-method/scripts/tickets.py`(3,967줄, 머리 docstring)

### Spec Kit — `/tmp/claude-0/s/455215274821/scratchpad/repos/spec-kit`, HEAD 425e9b1 (2026-12-11), 1.5.0 (2026-12-09) [V]
- **K1** `CHANGELOG.md`: 1.3.0 "feat!: remove taskstoissues from core (#5053)", 1.1.3, 1.0.13, 0.11.3
- **K2** `extensions/github/README.md`
- **K3** `templates/commands/implement.md` L145~169, `templates/commands/tasks.md` L162~175
- **K4** `docs/workflows/api.md` L250~276, `docs/workflows/developing.md` L139
- **K5** `extensions/catalog.community.json`(213개 항목), `presets/catalog.community.json`. 설명만 읽음. 두 파일과 저장소 전체에 "gitea" 없음

### Gitea — `/home/user/go-gitea/gitea`, 태그 v28.0.0 (2026-09-29), v28.4.0 (2026-11-15), main 9cf23ed (2026-12-12) [V]
- **G1** `templates/swagger/v1-swagger.generated.json` @v28.4.0와 @v28.0.0: projects·columns·issues 경로, issue의 dependencies·timeline·times, milestones, statuses, `EditIssueOption.content_version`("optimistic locking", 응답 412), 목록의 `since`·`before`, `TimelineComment.ref_commit_sha`, `PullRequest.merged_at`·`merged_by`·`merge_commit_sha`, `/pulls/{index}/commits`
- **G2** 같은 파일 @main: `/projects/{id}/workflows`, `/pulls/{index}/merge-queue`
- **G3** `custom/conf/app.example.ini` @v28.4.0 L960~969, L1202~1205, L1344~1349
- **G4** `models/auth/access_token_scope.go` @v28.4.0 L56~84, `models/user/user.go` @v28.0.0 L64~65(`UserTypeBot`)
- **G5** `AGENTS.md` @main(`Assisted-by` trailer)
- **G6** `cliff.toml` @main
- **G7** `git log v28.4.0..HEAD`: #30205(2026-10-22), #40109(2026-10-31)

### 클론 밖에서 내가 받아 읽은 것 — `/tmp/claude-0/s/455215274821/scratchpad/collab_review_extra/` [V]
- **X1** Backlog.md, HEAD 11b3b1e (2026-12-23), `package.json` 2.0.5: `README.md` L55, L76~82, L176, L282~290; `CLI-INSTRUCTIONS.md` L46~61, L176~181, L203, L244; `MIGRATING-TO-2.0.md` L22~26
- **X2** Gas Town, HEAD c781c12 (2026-12-17): `README.md` L1~140, L586~640
- **X3** git-bug, HEAD 8901056 (2026-12-16): `README.md` L18~27, L118~134; `bridge/` 디렉터리; `doc/design/data-model.md`
- **X4** Vibe Kanban, HEAD 09576b3 (2026-12-05, 0.1.48): `README.md` L18~21, `docs/issue-management.mdx` L6~8

### 노트 — `/home/user/llm_workflow/research_notes/AIDLC 동향 2026년 10월 이후/` [S]
- **N1** `collaboration_conflicts.md` §1(MergeGym 2610.04779), §2, §5(Claude Code 문서의 병렬 모델), §7
- **N2** `gates_hooks_oversight.md` §2, §4(2611.31316), §7(2611.25760)
- **N3** `aws_aidlc_and_methodologies.md` Q1, Q4(릴리스 날짜와 OpenSpec 2.4.0의 날짜)

### 검색으로만 확인한 것 [S]
- **Z1** Vibe Kanban 개요, Cline Kanban, OpenKanban, kandev, Claude Squad, Conductor; `gitea/gitea-mcp`; Jira "Agents in Jira", Linear의 delegation, GitHub Agent HQ; Iiwi, gadaj, ai-code-sessions. 검색 8회.
