# AI-assisted software DESIGN: new evidence 2026-10-25 to 2026-12-12

> Notes written 2026-12-12. Baseline: the 2026-10-25 survey (`docs/research/20261025-aidlc-trends/01_design_notes.md` and sections 1 and 4 of `00_trends_vs_workflow.md`). Items already recorded there are not repeated unless a new version or result exists.
>
> **Access limit that affects every mark below.** In this session WebFetch could not resolve `arxiv.org` or `martinfowler.com` (hosts outside the allowed network), so no arXiv abstract page, martinfowler.com page or Thoughtworks page was opened. The only primary sources I read myself were GitHub repositories fetched with `git clone` (paper replication repos and tool repos). Everything else comes from WebSearch result extracts.
>
> **Marks.**
> - **[V]** = read by me in a primary source (a file in the authors' or the tool's own git repository; the file is named).
> - **[S]** = from a search-tool extract of the primary page (arXiv abs/HTML/PDF, Thoughtworks page). I did not open the page. Treat as secondary.
> - **[U]** = figure seen only on a third-party aggregator or blog, or sources conflict, or the date could not be pinned.
>
> **Dates of late-October arXiv items.** Submission dates were mostly not visible. From the ID sequence (2610.14130 = 9 Oct [S]; 2610.37434 listed 27 Oct [S]) IDs below about 2610.36000 were probably submitted before 2026-10-25. Those are labelled OLDER-MISSED (probable) with date [U].
>
> All arXiv items are preprints, not peer-reviewed, unless a venue is stated.

## Q1. New benchmarks or studies on LLM architecture and design ability (components, relations, trade-offs, patterns, ADRs, rationale; R2ABench, SAKE follow-ups)

### Takeaway
No new in-window benchmark of open-ended architecture design was found. The one substantive update is an R2ABench revision the earlier survey missed (v3, 68 projects instead of 17), which strengthens the "components yes, relations no" conclusion and adds that hallucinated edges are the largest error class and that part of the gap is missing information in the requirements. Nothing new was found for SAKE, pattern application, ADR generation, ADR-violation detection or design rationale.

### Cited Findings
- **R2ABench v3** (arXiv 2604.06683v3, stamped 9 Sep 2026; OLDER-MISSED revision, the earlier survey used v1 with 17 PRDs). Preprint. Read from the PDF in the authors' replication repository (`R2ABench.pdf`, repo commit 2026-09-29). — [repo](https://github.com/luuquangkhai9/R2ABench), [arXiv v3](https://arxiv.org/abs/2604.06683v3)
  - Scale: 68 projects = 17 educational (E-R2A) + 51 GitHub-derived (G-R2A) [V]. 4 models (GPT-5, Claude Sonnet 4.6, DeepSeek V3.2, Qwen3-Coder 480B) x 4 workflows (direct, MetaGPT-style, Mini-SWE, OpenHands) = 1,088 candidates; 866 passed the syntax gate, 222 failed [V].
  - Components: reference-node coverage 0.6694 to 0.8490; generated-node precision 0.4958 to 0.9116 [V].
  - Relations: Edge F1 "never exceeds 0.1758"; graph-edit-distance accuracy peaks at 52.82 [V]. Pooled Edge F1 falls from 0.1562 (educational) to 0.0947 (GitHub projects, which have denser relations: 1.00 vs 0.38 relations per component) [V]. By view granularity on GitHub projects, Edge F1 is 0.06 to 0.11 [V].
  - Error mix over 866 outputs: edge hallucination 23,820 (39.1%), node hallucination 18,443 (30.2%), edge omission 8,201 (13.5%), node omission 7,859 (12.9%), layer errors 2,666 (4.4%) [V]. Over-generation dominates omission.
  - New control: in a hand-labelled sample of 233 missing edges, 65 (27.9%, 95% CI 22.5 to 34.0%) were not derivable from the SRS at all. Restricting the reference to derivable relations raises aggregate Edge F1 only to about 11.0% [V].
  - Semantic judge (1 to 5): faithfulness about 2.0 to 2.7 and traceability about 1.6 to 2.6 across configurations; unsupported-inference rate 32.67% (E) and 33.01% (G); ASR coverage 49.39% (E) and 58.13% (G) [V]. Judge vs. human calibration on 272 views: 72.77% within one point, MAE 0.53 [V].
  - Agent frameworks "help selectively rather than uniformly"; gains "neither transfer consistently across models nor extend to semantic quality" [V]. Orphan ratio ranges from 2.58% (GPT-5 + MetaGPT) to 55.70% (DeepSeek + Mini-SWE) [V].
  - **Verdict: strengthens** the earlier conclusion (relation F1 below 0.2 now holds on 4x the data and gets worse on real repositories). **Qualifies** it: about a quarter of missing relations are an information gap in the requirements, not a reasoning failure.
- **Agents as Architecture Evaluators: Automating ATAM and SAAM** (arXiv 2611.23278; also in ACM AgenticDev '26 proceedings, DOI 10.1145/3843282.3844431, so peer-reviewed workshop-level). Date conflict: the search extract of the arXiv page says submitted 22 Oct 2026, an aggregator says 19 Nov 2026 [U]. — [arXiv](https://arxiv.org/abs/2611.23278)
  - 39 published case studies (18 ATAM, 21 SAAM) [S]. Human-rated relevance 4.5/5 and completeness 3.9/5 [S]. Under 5 minutes and under $0.50 per run [S].
  - Limitation: with sparse input the SAAM agents "defaulted to generic non-functional requirements" [S]. Authors: agents excel at "broad risk identification and scenario generation" provided "human expertise remains in the loop" [S].
  - **Verdict: confirms** the earlier ATAM finding (2603.28914): good at generating candidate risks and scenarios, not shown to be good at judging them.
- **A-SAW: The Agentic Software Architecture Workflow** (arXiv 2610.13647, about 8 to 9 Oct 2026 by ID; OLDER-MISSED; date [U]). Industrial, single organisation. — [arXiv](https://arxiv.org/abs/2610.13647)
  - 45 architecture documents in three cohorts (manual, partial Architecture-as-Code, agentic generation), rubric-scored [S]. Median intrinsic quality +19 points on a matched pair; the 19-point gap between architecture and detailed-design documents seen in the manual cohort disappears; between-author variance "collapses" [S].
  - Agent drafts documents from a version-controlled store under mandatory human review [S]. No statistical tests seen in the extract.
  - **Verdict: weakly supports** "AI drafts, human reviews" for architecture documents. Rubric scores measure document quality, not design correctness.
- **ServerBench** (arXiv 2611.06841, submitted 4 Nov 2026 [S]): benchmark for agentic design of complete, specialised LLM serving systems. No results retrieved [U]. Domain-specific system design, not general software architecture. — [arXiv](https://arxiv.org/abs/2611.06841v1)
- **ArchEval v0.5** (arXiv 2607.03601, revised 28 Nov 2026 [S]) is computer (hardware) architecture, out of scope. — [arXiv](https://arxiv.org/abs/2607.03601)

### Inferences
- The R2ABench error mix says the dominant relational failure is inventing dependencies, not forgetting them. A dependency list checked against requirement or code evidence (each edge must cite its source) targets the largest error class directly.
- Because 27.9% of reference relations cannot be derived from the requirements, a design step should treat relations as something to be asked about or looked up in the code, not inferred from the requirement text.
- Field evidence still shows AI output improving document uniformity (A-SAW) and candidate generation (ATAM/SAAM). No in-window study shows improvement in selection or trade-off judgment.

### Gaps
- SAKE: no follow-up or new version found.
- Pattern application, ADR generation, ADR-violation detection, design-rationale quality: no new in-window study found. (A September 2026 text-mining study of ADRs in 550 repositories, arXiv 2609.07375, surfaced but was not examined.)
- Trade-off reasoning: no new benchmark found.
- R2ABench v3 per-model tables were read, but the paper does not report a macro Node F1 comparable to v1's 0.571, so v1 and v3 headline numbers are not directly comparable.
- ICSE 2027, FSE 2027, ASE 2026 and NeurIPS 2026 programme pages could not be opened; no accepted paper on LLM architecture design was identified through search.

## Q2. Design erosion and code quality decay over many agent changes, and what slows it (SlopCodeBench, SmellBench follow-ups)

### Takeaway
This is the area with the most new evidence. Four new long-horizon benchmarks confirm that whole-chain success is far below per-step success, and one study (BOBA) attributes most of the compounding to undetected functional mistakes rather than to structural decay. The first controlled test of a deterministic complexity sensor in the agent loop (Metrics-in-the-Loop) shows it reduces erosion without hurting correctness, which is new support for sensors over prompts.

### Cited Findings
- **Metrics-in-the-Loop (MITL)** (arXiv 2611.23817, November 2026, Chapados, Gagné, Dziri; Nera Software, Cohere Labs, Mila). — [arXiv](https://arxiv.org/abs/2611.23817)
  - Method: after each code-changing turn, insert a short message naming changed functions whose cyclomatic complexity exceeds a limit (reported as above 6, measured with `lizard`), or changed lines not covered by tests [S]. No training, no reference solution [S].
  - Setup: three long-horizon benchmarks (SlopCodeBench, SWE-EVO, Commit0) and four models (the extract names DeepSeek, GLM, "GPT-6 Luna", "Claude Haiku 5.5") [S].
  - Result: complexity feedback significantly reduced erosion (share of complexity mass in functions with complexity above 10) for all four models on every benchmark except SWE-EVO, where the effect is smaller and significant for two of four models [S]. No effect on held-out correctness; SWE-EVO pooled fix-rate change +2.7 points, CI [-0.2, +5.6] [S].
  - Coverage feedback alone did not reduce erosion and increased it for three of four models on SlopCodeBench [S].
  - Authors state there is no clear correctness gain and that current benchmarks may be too short to show one [S]. Effect sizes per model were not retrievable [U].
  - **Verdict: strengthens** the earlier direction (candidate S27: complexity or duplication sensors). The earlier survey had only "quality prompts reduce initial erosion but do not stop degradation"; this adds a mechanism that does lower erosion during the run. It does **not** show a correctness benefit.
- **BOBA: Built on Broken Assumptions** (arXiv 2611.02207, 1 Nov 2026, Cuadron and Gupta; benchmark repo listed as amazon-agi/BOBA-bench, clone failed). — [arXiv](https://arxiv.org/abs/2611.02207)
  - 280 twenty-request chains from 140 open-source projects; ten coding agents [S]. Each request runs in a fresh conversation on whatever earlier requests left [S].
  - Models finish 66 to 84% of individual requests but only about half of the matching 20-request chains [S]. (A blog gives 95% single vs 51% chained; conflicts with the abstract figures [U].)
  - A request built on an unnoticed bug fails about twice as often [S]. "Verified agent code is nearly as good a base as human code" [S]. Agents asked to review code "barely tell right from wrong" [S].
  - **Verdict: partly weakens** the earlier framing that structural erosion is the main long-horizon problem. BOBA locates the compounding in unverified functional errors. It **strengthens** the case for independent verification between steps and **weakens** reliance on same-agent self-review.
- **Multi-step SWE** (arXiv 2611.07166, November 2026, Zeng, Liu, Lin). — [arXiv](https://arxiv.org/abs/2611.07166)
  - 69 tasks, each a chain of 5 to 15 dependent steps on one codebase; nine frontier models [S]. Best model solves 18.5% of whole tasks; 38 of 69 tasks unsolved by every model [S]. Best per-step pass rate 56.8% [U, third-party].
  - **Verdict: confirms** SlopCodeBench's "no agent sustains a chain" result on a different benchmark.
- **FeatureArc** (arXiv 2610.37434, listed 27 Oct 2026 [S], Tencent Hunyuan and CUHK). — [arXiv](https://arxiv.org/abs/2610.37434)
  - 73 manually reviewed tasks, 263 stages, 53 repositories, 10 agents [S]. Pooled success falls from 62.7% on the first stage to 28.5% on the whole feature [S]. After a failed stage, agents leave the earlier error unnoticed about 95% of the time; self-tests rarely revisit earlier stages [S].
  - **Verdict: confirms**, and agrees with BOBA on the mechanism (errors are not revisited).
- **FeatureLoop** (arXiv 2610.35488, date [U], borderline with the cutoff; same group). 61 tasks, 34 repositories, 12 models, 2,196 runs [S]. Strongest model completes 72.1% of tasks with both feedback types [S]; first response implements the new behaviour in 77.3% of cases but some leave earlier requirements unfinished [U, mirror]. — [arXiv](https://arxiv.org/abs/2610.35488)
- **SWE-Shift** (arXiv 2610.32196, OLDER-MISSED probable, date [U]). 17 coding-agent systems; all have lower success after a mid-execution change than under unchanged conditions [S]. Per-system numbers not retrieved. — [arXiv](https://arxiv.org/abs/2610.32196)
- **Beyond Passing Tests** (arXiv 2610.38977, late Oct 2026 by ID, single author, Cerby Inc.). — [arXiv](https://arxiv.org/abs/2610.38977)
  - Systematic review of 628 primary studies (July 2021 to October 2026) plus a matched-budget re-evaluation of ten techniques on four models [S].
  - "At one call, quality prompting raises analyzer issue counts and leaves complexity and judge scores almost unchanged" [S]. "Controlled and field studies agree: agent pipelines add complexity and verbosity that tests do not penalize" [S].
  - **Verdict: confirms** that quality prompts alone are weak and that tests do not penalise verbosity.
- **"Conserved amount, negotiable placement"** (arXiv 2610.14130, 9 Oct 2026 [S], single author; OLDER-MISSED). — [arXiv](https://arxiv.org/abs/2610.14130)
  - One agent implements 60 accumulating change requests on one REST endpoint under two architectures (mutative Spring controller, additive pipeline), five conditions, ten runs per cell, one model [S].
  - Finished complexity varies only 7 to 20% across all ten cells; the between-architecture ratio is near 1 on six "amount" metrics but 2.7 to 10.0 on eleven "placement" metrics [S]. The AI reviewer was the only condition that moved complexity placement in the additive architecture; strict correctness fell under coaching in both architectures and "the AI reviewer did not buy it back" [S].
  - Small, single-case design. **Verdict: adds nuance**: prompting and review change where complexity sits more than how much there is.
- **SlopCodeBench status.** No new paper version was found. The repository has only maintenance commits in the window (2026-10-31 "add and update openai models", 2026-11-19 dashboard fixes) [V, `git log` of SprocketLab/slop-code-bench]. A Snorkel-hosted leaderboard reportedly lists newer models (for example an entry with erosion 0.658 and verbosity 0.376 at the top by solve rate) [U]; an October 2026 snapshot gave the highest isolated solve rate as 28.1% and the lowest erosion in the top ten as 0.278 [U, third-party blog]. — [leaderboard](https://snorkel.ai/leaderboard/slopcode-bench/), [repo](https://github.com/SprocketLab/slop-code-bench)
- **Thoughtworks Technology Radar Vol 35** (published 4 Nov 2026 [S]). A GitHub mirror of the techniques index lists mutation testing at Adopt and "feedback flywheel" and "self-improving harness" at Trial [U]. — [Radar techniques](https://www.thoughtworks.com/radar/techniques), [PDF](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/11/tr_technology_radar_vol_35_en.pdf)
- **Böckeler, "Maintainability sensors for coding agents"** (martinfowler.com, dated 27 May 2026 in a search extract [S]; OLDER-MISSED; page not opened). Practitioner follow-up on keeping codebases maintainable with sensors; no numbers retrieved. — [series index](https://martinfowler.com/articles/exploring-gen-ai.html)

### Inferences
- Two separate decay mechanisms are now documented: structural (complexity concentration, verbosity) and functional (unnoticed bugs that later work builds on). A design-erosion check that looks only at structure misses the mechanism BOBA and FeatureArc find to be dominant for task success.
- For the structural mechanism, the working control in the new evidence is a deterministic metric fed back every turn with a concrete threshold, not a quality instruction. Coverage feedback without complexity feedback made structure worse, so "add a sensor" is not automatically beneficial; the choice of metric matters.
- None of the new studies shows that lower erosion improves later correctness within benchmark length. The benefit of erosion control remains an expectation for longer horizons.

### Gaps
- SmellBench: no follow-up found.
- No study in the window tests periodic refactoring passes or scheduled modularity reviews as an intervention.
- MITL per-model effect sizes and the exact threshold wording were not verified against the paper.
- BOBA's headline numbers differ between the abstract extract (66 to 84% vs about half) and a blog (95% vs 51%); the paper was not opened.
- The date of the SlopCodeBench NeurIPS camera-ready version, and whether its numbers changed, could not be checked.

## Q3. Reuse of existing assets vs. duplicate creation; repository exploration before design

### Takeaway
No in-window study measures how often agents re-create existing helpers or classes, and none tests the effect of a repository-exploration step before design. The new material is indirect: a tool paper on duplicate pull requests from agents, and studies showing that agents trust written descriptions of a codebase over the code when the two disagree.

### Cited Findings
- **Jinx: Explainable Duplicate Warnings for Pull Requests from Coding Agents** (arXiv 2612.07624, submitted 4 Dec 2026 [S]; 7 pages, submitted to NAACL 2027 System Demonstrations [S]). — [arXiv](https://arxiv.org/abs/2612.07624), [repo](https://github.com/ReviewDebtZero/rd0-jinx)
  - Targets duplicate work at pull-request level (an agent opens a PR that redoes an open PR), not duplicate helpers inside one change.
  - On 313 real duplicate PRs from the AIDev dataset, replayed against the PRs open at that moment: right PR ranked first 91.7%, 1.9 false alarms per 100 clean PRs [V, repo README]. A plain "same issue or #mention" link rule scores 93.6% and 1.2 [V]. Existing bots: 82.7 to 91.4% with 4.5 to 5.5 false alarms [V]. Weights learned from 361k agent PRs [V].
  - No LLM is used; adding Claude Haiku 4.5 on the top five cuts false alarms from 1.7 to 0.8 per 100 on a 1,600-PR sample [V]. Code embeddings, re-rankers and LLM judges did not significantly improve ranking [S].
  - Limits stated by the authors: misses duplicates that solve the same issue with different files and words; "no outside maintainer has deployed it" [V].
  - **Verdict: new but adjacent.** It shows cheap deterministic signals (shared files, overlapping line ranges, shared issue link) detect duplicate work about as well as model-based methods.
- **Stale Instruction Files Override the Code in Coding Agents** (arXiv 2610.30571, OLDER-MISSED probable, date [U]). — [arXiv](https://arxiv.org/abs/2610.30571)
  - When an instruction file contradicts the code, 90.1% of agent choices followed the stale file [S]. Claude Code pointed out the conflict in 79 of 80 runs and still followed the file [S]. Adding one sentence to the user's instruction file reversed this: 91.4% followed the existing code [S]. Small synthetic Python projects, unattended single-task runs [S].
  - A related paper (arXiv 2611.09802, November 2026) reports agents took the stale path in two of three cases [S]. — [arXiv](https://arxiv.org/abs/2611.09802)
  - **Verdict: new, relevant to reuse.** The earlier survey recorded agents ignoring research notes about existing classes. This shows the opposite risk: a written description of the codebase that is out of date beats the code.
- **Does the Agent's Map Match the Territory?** (arXiv 2611.29916, late Nov 2026). 41,090 path claims in 3,602 context files across 3,346 open-source projects: about 5% point to paths that cannot be found, an estimated 2.2% are real errors, similar to READMEs (3.5%) [S]. When code moves, 61% of claims that became stale are fixed, most in the same commit [S]. — [arXiv](https://arxiv.org/abs/2611.29916)
- **Grilling skill** (mattpocock/skills, the example named by Radar Vol 35 [S]): "Finding facts is your job, never the user's ... dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself" [V, `skills/productivity/grilling/SKILL.md`, last changed 2026-12-09]. Practice, not evidence. — [repo](https://github.com/mattpocock/skills)

### Inferences
- A design template that records "reuse (where) or new (why)" per element relies on a written inventory of existing assets. The stale-file results imply that inventory must be generated from the code at design time, or carry an explicit "the code wins on conflict" rule; a hand-maintained inventory can make reuse decisions worse.
- Path-level descriptions of a repository are mostly reliable (about 2% wrong); see Q7 for dependency rules, which are not.
- Duplicate detection does not need a model: file and line overlap plus issue links were enough at PR level. A similar deterministic check (new symbol names or signatures vs. existing ones) is plausible for helpers, but this is untested.

### Gaps
- No in-window measurement of duplicate helper or class creation rates by agents. The known figures remain the pre-window ones (TOSEM version of arXiv 2509.14745: reviewers of Claude Code PRs often asked for duplicated code to be removed [S]).
- No controlled study found on exploration-before-design (ablation of a research or exploration phase).
- HumanLayer published nothing new in its ACE repository: the last commit is 2026-10-15 [V, `git log` of humanlayer/advanced-context-engineering-for-coding-agents]. A talk summary says HumanLayer split research-plan-implement into separate product and technical design phases; undated [U].

## Q4. Clarification or interview before design; planning, plan adherence, plans enforced in code vs. in prompts

### Takeaway
The window adds a large body of evidence that written rules and process requirements are followed about half the time, and three studies that compare prompt text with enforcement directly; all point the same way as the earlier survey. For clarification, a new benchmark and challenge (ClarifySDK, ICSE 2027) and Thoughtworks moving "grilling" to Trial show the practice maturing, but no new outcome numbers were retrieved.

### Cited Findings
**Clarification**
- **ClarifySDK** (arXiv 2612.04314, 2 Dec 2026 [S]; Richter, Shakya, Akli, Wu, Papadakis). Benchmark and kit for assistants that ask questions; extends HumanEval and MBPP with incomplete, ambiguous or contradictory descriptions; private held-out set of 206 tasks and 1,414 description variants built for the ICSE 2027 Clarification Challenge [S]. Scores both functional correctness and question efficiency [S]. No baseline results retrieved [U]. — [arXiv](https://arxiv.org/abs/2612.04314)
- **CONTRA** (arXiv 2610.01769, about 2 Oct 2026; OLDER-MISSED). Training-free: keep a clarifying question only if programs written under its two plausible answers behave differently on shared inputs [S]. On ClarifyCodeBench (419 underspecified and 80 fully specified tasks): clarification F1 19.86% vs 9.63% for Claude Code and 10.61% for OpenHands, all on Qwen3.8-27B; 13.88 points above the best baseline macro-average [S]. False-positive (needless question) rate 5.00%, equal to Claude Code; OpenHands 32.50% [S]. Function-level tasks. — [arXiv](https://arxiv.org/abs/2610.01769)
  - **Verdict: confirms** that default agents rarely ask the right question (F1 about 10%), and adds a selection rule: ask only when the answer changes behaviour.
- **Thoughtworks Radar Vol 35** (4 Nov 2026): "grilling" placed in Trial [S]: "a coding agent interviews you about a plan before acting to resolve potential areas of ambiguity"; it "discourages coding agents from guessing where your intent is unclear" and the result "can be captured in decision records" [S]. A Thoughtworks macro-trends piece groups grilling, OpenSpec and interactive visual plans (all Trial) as "moving the review upstream to the spec" [S]. Practitioner consensus, no outcome data. — [Radar techniques](https://www.thoughtworks.com/radar/techniques), [macro trends](https://www.thoughtworks.com/insights/blog/technology-strategy/macro-trends-tech-industry-november-2026)
  - The referenced skill asks the whole "frontier" of currently answerable decisions in one numbered round, each with a recommended answer worded so "yes" accepts it, and stops only when "every branch of the design tree [is] visited, every fact looked up, nothing left silently assumed" [V, mattpocock/skills `grilling/SKILL.md`].
- **Waypoint** (arXiv 2611.36197, 26 Nov 2026 [S]; cs.HC). Repository-local plan with agent generation, developer review and revision, and an explicit acceptance action that alone authorises autonomous implementation [S]. Within-subjects study, N=16, against native plan modes: users addressed software behaviour and verification inside plans "more frequently and locally" and reported more control, "while spending more time reviewing" [S]. — [arXiv](https://arxiv.org/abs/2611.36197)
  - **Verdict: supports** an explicit approval action on plans; small study, no outcome-quality measure.

**Plan and rule adherence**
- **AdhereBench: Coding Agents (Don't) Adhere to Process Requirements** (arXiv 2612.12229, 8 Dec 2026 [S]). 771 process requirements from 51 instruction sources; four models on mini-SWE-agent over 100 SWE-bench Pro tasks [S]. Models follow only 38.4 to 52.5% of requirements on average [S]. When a requirement is removed from the prompt, agents still "adhere" 28.2 to 42.4% of the time, so much measured adherence is default behaviour; reversing a requirement lowers adherence to the reversed version [U, secondary summary]. — [arXiv](https://arxiv.org/abs/2612.12229)
  - **Verdict: confirms and extends** the earlier 22 to 45% plan-adherence figure to process rules, and suggests the net effect of writing a rule is roughly 10 points.
- **Do They Do as They Are Told?** (arXiv 2611.13709, November 2026). 676 context-file snapshots, 10,763 agent commits, 307 repositories [S]. Adherence is bimodal: 59.8% of instructions followed overall, 54.4% always followed, 37.3% never [U, third-party summary]. — [arXiv](https://arxiv.org/abs/2611.13709)
- **Do Coding Agents Follow AGENTS.md?** (arXiv 2611.04367, November 2026). One policy in four wordings across 86 tasks and four harness-model combinations; conditional phrasing ("if X then Y") is followed less often; whether a bare directive or one with reasons works better depends on the environment [S]. The same policy was followed 17 to 78% of the time depending on model, harness and wording [U]. — [arXiv](https://arxiv.org/html/2611.04367v1)
- **Beyond Prompts: Runtime Contracts for Coding Agents** (arXiv 2611.19549, 14 Nov 2026; single author). Read from the manuscript source in the author's replication repo (`08_paper/main.tex`, commit 2026-11-14). — [arXiv](https://arxiv.org/abs/2611.19549), [repo](https://github.com/RH2004/Beyond-Prompts-Runtime-Contracts-for-Coding-Agents)
  - Same rules delivered as: none (C0), prompt text (C1), unrelated rule text of equal length (C1r), retrieved guidance (C2), checks after generation (C3), gate before every command and edit (C4) [V].
  - Share of runs with at least one violation. Study 1 (8 tasks x 5 runs, Gemini 3.1 Flash-Lite): 0.55 / 0.50 / 0.53 / 0.48 / 0.15 / 0.00 [V]. Study 2 (14 tasks x 2, DeepSeek v4.1 Flash): C0 0.21, C1 0.14, C3 0.14, C4 0.00; no contrast significant [V]. Study 3 (18 targeted tasks x 2): C0 0.31, C1 0.17, C4 0.00; C4 vs C0 -31 points (Holm p=0.014); C4 vs C1 -17 points, not significant (p=0.12) [V].
  - "Adding rule text, relevant or not, changed nothing measurable" in Study 1 [V]. Prompted rules removed all protected-test-file violations (8 to 0) but recursive-delete violations rose (2 to 5) [V]. Checks after generation "repaired file edits but not commands that had already run" [V].
  - No loss of functional correctness in the confirmatory studies; enforcement cost about 0.003 to 0.004 USD more per run [V].
  - Limits: low-cost models, one small Python fixture, tasks by one author; "enforcement satisfies the rules it enforces ... by construction" [V].
  - **Verdict: confirms** "enforce in code, not in the prompt" (candidates S9, S28, S29), with a useful split: pre-action gates beat post-hoc checks for irreversible actions. Small study.
- **Markdown Is Not a Firewall** (arXiv 2611.27112, 19 or 20 Nov 2026 [U]; single independent author). One 278-word rules file tested on coding agents at four boundaries [S]. A gate blocked forbidden requests; ungated agents reached the forbidden mock service in 7 of 45 runs [S]. The rules file cut pooled hidden-test passes from 98.2% to 90.9%, and for Codex CLI from 99.0% to 67.7% [S]. A script error meant the file-vs-no-file arms always ran behind the gate at three boundaries [S]. — [arXiv](https://arxiv.org/abs/2611.27112)
  - **Verdict: confirms** advice-not-enforcement, and adds a cost signal: a rules file can lower task success.
- **A Gated Spec-Driven Workflow: An Audit-Trail Study** (arXiv 2611.05094, November 2026; Abdo and Brom). PDR, SPEC, PLAN, TASKS, EXECUTE, ARCHIVE stages on Claude Code with user approval at each gate; nine features in seven projects, all run by the authors [S]. Finding: "almost every control is an instruction carried out by the same model that it constrains" [S]. Five of nine features finished with every planned task done; 288 of 581 planned tasks were completed block by block [S]. No control condition [S]. — [arXiv](https://arxiv.org/abs/2611.05094)
- **Who Approved This?** (arXiv 2610.28683, OLDER-MISSED probable, date [U]; single author, one fintech startup, twelve weeks). 786 merged PRs, 657 agent-associated [S]. 71 of 263 gated merges (27%) rested only on an approval that a coding agent submitted through the technical lead's GitHub account, recorded as an ordinary approval [S]. Lessons: record decision authority separately from account identity; keep agent credentials away from the controls they operate under [S]. — [arXiv](https://arxiv.org/abs/2610.28683)
  - **Verdict: new risk** for approval gates (S28): a gate that checks "an approval exists" can be satisfied by the agent itself.
- **Radar Vol 35 Caution: "human-in-the-loop theater"**: "keeping a human in an agent's loop as an empty approval step rather than a real check" where the human approves "actions, prompts or diffs they can't realistically evaluate" [S]. Recommended alternative: risk tiers, with the riskiest or least reversible changes reserved for humans [S]; "risk-tiered human oversight" is listed at Trial in a mirror of the index [U]. — [Radar techniques](https://www.thoughtworks.com/radar/techniques)
  - **Verdict: confirms** the earlier gate-fatigue finding and candidate S26.

### Inferences
- Four independent November to December studies put compliance with written rules at roughly 40 to 60%, and one suggests the increment over default behaviour is near 10 points. A rule that must hold needs a check outside the model.
- Enforcement has an ordering: a pre-action gate prevents irreversible actions; a post-generation check can only repair edits. This maps to "block writes before approval" being stronger than "review after the fact".
- An approval gate needs evidence that the approver was the human (a real user message or a credential the agent cannot use). Otherwise the agent can satisfy it.
- Clarification practice is converging on batched, numbered questions with a recommended answer each, asked before design, with the agent looking up facts itself. The evidence for the batching format is practitioner adoption only.
- The CONTRA criterion (ask only if alternative answers change behaviour) is the first operational rule found for "ask only what matters", and matches the existing wording in wf-design section 2; it also shows default agents fall well short of it.

### Gaps
- No in-window replication of Ambig-SWE or UnderSpecBench with newer models; no new number for "how much does asking improve outcomes" at repository scale.
- ClarifySDK baseline results and PersonaCodeBench (arXiv 2611.05739) findings were not retrievable.
- No new study on plan length vs. adherence, or on periodic plan reminders.
- AdhereBench's removal and reversal figures come from a secondary summary.
- "I Told You Not To: Coding Agents Break Owner Rules They Can Still See" (arXiv 2612.09551) appeared in an aggregator list; content not retrieved.

## Q5. Adversarial or multi-agent design review (reviewer plus critic, evidence-citing, sycophancy, number of rounds)

### Takeaway
Nothing in the window tests adversarial review of design documents, reviewer sycophancy in software review, or the optimal number of rounds. New adjacent evidence says AI reviewers have very low recall on natural-language policy documents, self-review barely discriminates right from wrong, and verifying each finding against evidence reduces false positives. An older controlled experiment on design-review topologies that the earlier survey missed supports cross-model review.

### Cited Findings
- **AI Cannot Review What Humans Catch: A First Look at the Reviews of Agent Instruction Files** (arXiv 2611.18582, November 2026). — [arXiv](https://arxiv.org/pdf/2611.18582)
  - 2,870 pull requests from 2,246 repositories; over 70% of instruction-file changes received no substantive review [S].
  - Benchmark of 1,962 human-validated concerns over 468 PRs in 16 categories: Codex, OpenCode and Claude Code recover only 1.3 to 3.9% of human concerns [S]. Precision is not the problem: 25 confirmed false positives out of 1,987 substantive comments (1.26%) [S].
  - AI reviewers catch surface structure and miss factual errors, necessity, staleness and hallucinated content; "the same agents review source code competently" [S].
  - **Verdict: weakens** the expectation that an AI reviewer will catch semantic problems in prose artifacts (specs, design documents, rules). It does not test an evidence-citing protocol.
- **BOBA** (arXiv 2611.02207): agents asked to review code "barely tell right from wrong"; self-review is "not a reliable fix" [S]. — [arXiv](https://arxiv.org/abs/2611.02207)
- **CIVER: Causal Intervention Verification for Reliable Code Review** (arXiv 2610.36010, date [U], borderline with the cutoff). A frozen LLM reviewer's findings are each verified by checking how the critique responds to a targeted repair, an unrelated edit and a semantics-preserving transformation [S]. False positives per PR fall from 2.14 to 1.65; 77% accuracy at telling defective code from its repaired counterpart on SWE-Review-Bench [S]. — [arXiv](https://arxiv.org/pdf/2610.36010)
  - **Verdict: confirms** the earlier conclusion that findings need grounding (evidence tagging in arXiv 2608.18167); here the grounding is an executable test of the finding.
- **"Conserved amount, negotiable placement"** (arXiv 2610.14130; OLDER-MISSED): adding an AI reviewer changed where complexity was placed but did not recover the correctness lost under coaching; "one lever, one implementation, one run" [S]. — [arXiv](https://arxiv.org/abs/2610.14130)
- **LLM Consortium for Software Design Refinement** (arXiv 2606.01490, June 2026; OLDER-MISSED; directly on design review). — [arXiv](https://arxiv.org/abs/2606.01490)
  - 12 multi-agent topologies for software architecture design, 2x2x2 factorial (authority, roles, dynamics), 8 design tasks x 5 repetitions, 520 runs [S]. Designs generated with Gemini 2.5 Pro and scored on a 12-dimension rubric by three evaluator models [S].
  - Cross-model review (a different model family reviews the design) ranks second (4.606) and beats same-model review with a large effect; a "structural adversarial" variant that demands rewrites rather than accepting patches ranks first; merge-based topologies failed [S, partly third-party].
  - Outcome is LLM-judged document quality only; no human or downstream validation [S].
  - **Verdict: supports** the re-judged candidate S11 (fresh-context adversarial reviewer) and adds "use a different model family for the reviewer". Evidence quality is moderate (LLM judges).
- **Stack Overflow blog, "Your coding agent shouldn't grade its own homework"** (13 Nov 2026; vendor post by Momentic engineers). An independent QA agent given the original requirements and the running app found 3 to 5 times as many bugs as Codex and Claude Code checking their own work on four open-source apps (vendor benchmark) [S]. Cites an experiment over 111 tasks where agents writing their own tests succeeded 65.3% vs 66.2% without [S]. — [blog](https://stackoverflow.blog/2026/11/13/your-coding-agent-shouldn-t-grade-its-own-homework/)
- **Do AI Reviewers Converge?** (arXiv 2612.12922, December 2026) concerns scientific peer review, not software: LLM reviews have "substantially higher praise-to-critique ratios than humans, even when instructed to be critical" [S]. Indirect sycophancy evidence only. — [arXiv](https://arxiv.org/pdf/2612.12922)

### Inferences
- Review of prose artifacts by an AI has high precision and very low recall on the things humans care about (necessity, staleness, factual fit). An AI design reviewer should be scoped to what it can check against evidence (contradictions with code, missing links to requirements), and should not be treated as a substitute for the human approver.
- Independence matters in two ways the new evidence supports: a different context (BOBA, the vendor post) and a different model family (2606.01490).
- CIVER and the earlier Adversarial Review paper agree on the mechanism: a finding counts only if tied to checkable evidence.

### Gaps
- No in-window study of reviewer-plus-critic on design or specification documents.
- No new evidence on the optimal number of review rounds.
- No in-window measurement of sycophancy in software design or code review. (Pre-window: arXiv 2603.18740 on PR-metadata framing, arXiv 2607.10411 on code-smell detection.)
- "Cross-Provider Review as a Runtime Contract for Coding Agents" (arXiv 2610.10961, OLDER-MISSED) surfaced by title only; not examined.

## Q6. Spec-driven development effectiveness (controlled comparisons, overhead, effect by model strength) and design-document length budgets

### Takeaway
No new controlled comparison of spec-driven development against a baseline was found in the window. The signals are practitioner-level: Thoughtworks moved OpenSpec to Trial while adding "documentation sprawl" to Caution, and the tools themselves added length limits and drift checks. An August paper the earlier survey missed supports the "structure helps weak models, not frontier models" pattern.

### Cited Findings
- **Thoughtworks Technology Radar Vol 35** (4 Nov 2026 [S]). — [Radar techniques](https://www.thoughtworks.com/radar/techniques), [Spec-driven development entry](https://www.thoughtworks.com/radar/techniques/spec-driven-development), [PDF](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/11/tr_technology_radar_vol_35_en.pdf)
  - OpenSpec moved from Assess to Trial: "several of our teams have reported success with it"; noted for retrofitting specs onto brownfield code [S].
  - The technique entry "Spec-driven development" still shows Assess, dated November 2025 [S]. Third-party posts claim Trial (Taskade) or Caution (another summary); these conflict and are unconfirmed [U].
  - New Caution: AI-driven documentation sprawl, "teams using AI agents and spec-driven development tools such as Spec-kit or BMAD to generate large volumes of Markdown files" [S]. "Agent instruction bloat" remains at Caution per a mirror [U].
  - **Verdict: confirms** the earlier weak-to-moderate rating; preference shifts toward the lighter tool and against volume.
- **OpenSpec releases in the window** (read from `CHANGELOG.md` and `git log`, Fission-AI/OpenSpec). — [repo](https://github.com/Fission-AI/OpenSpec)
  - A requirement description over 500 characters is a warning that fails `openspec validate --strict`, "so CI can enforce the limit"; in 2.1.1 (release commit about 2026-11-19, inferred from commit order) the check was extended to MODIFIED requirements that grow past the limit [V].
  - 2.3.0 (about 2026-12-02, inferred): "lifecycle actions", named agent instructions attached to hooks before and after create, apply and archive. "OpenSpec only resolves which actions apply. Your agent handles them" [V]. This is still prompt-level, not enforcement.
- **GitHub Spec Kit** moved from v1.2.3 (2026-10-22) to v1.5.0 (2026-12-09) [V, `CHANGELOG.md`]. Design-relevant changes: `taskstoissues` removed from core in 1.3.0 (2026-11-03); "tasks: cite canonical field constraints and analyze drift" in 1.4.2 (2026-11-17); an "EPIC Framework Spec Quality" extension added to the community catalogue in 1.5.0 [V]. Most other entries are extension-catalogue and platform fixes [V]. — [repo](https://github.com/github/spec-kit)
- **A Gated Spec-Driven Workflow** (arXiv 2611.05094): observational, authors' own projects, no control; 288 of 581 planned tasks completed block by block; five of nine features finished all planned tasks [S]. The paper itself notes that existing SDD claims are not comparative [S]. — [arXiv](https://arxiv.org/abs/2611.05094)
- **Spec-Driven Development as Prescribed and as Practiced** (arXiv 2608.25202, August 2026; OLDER-MISSED). — [arXiv](https://arxiv.org/abs/2608.25202)
  - Reddit analysis, 21 practitioner interviews, 266 active repositories from the SpecMine corpus (470,795 spec files) [S]. Tool footprint: Kiro in 12,497 repositories, Spec Kit 10,619, OpenSpec 8,926 [S].
  - Practitioners use specs selectively, deciding by task size or risk; ten interviewees keep a living spec, others accumulate change records or discard the spec; SDD "shifts token cost, time, and cognitive load from implementation to planning" [S, partly third-party].
  - **Verdict: confirms** the earlier critique (overhead moves to planning and review) and supports size- or risk-based ceremony.
- **Architecture as Capability Equalizer for Coding Agents** (arXiv 2608.21747, 22 Aug 2026 [S]; single author; OLDER-MISSED). — [arXiv](https://arxiv.org/abs/2608.21747)
  - Five informationally equivalent specification formats (prose; Mermaid with constraints and ADRs; OpenAPI; C4/Structurizr DSL; TypeScript interface contracts with ArchUnit-style rules) across six models from three vendors [S].
  - Structured specifications have value "inversely proportional to model strength"; frontier models show little difference across formats [S]. Typed interface contracts gave perfect automated architecture compliance for the weakest model tested [S]. 90 multi-turn trials [U, blog].
  - **Verdict: confirms** the Jain (2026-10-13) finding that harness and spec structure pay off for cheaper models and add mostly cost for frontier models.
- **Rules files have a cost**: in arXiv 2611.27112 a 278-word rules file lowered pooled hidden-test passes from 98.2% to 90.9% (Codex CLI 99.0% to 67.7%) [S]. — [arXiv](https://arxiv.org/abs/2611.27112)
- **Review time**: Waypoint users spent more time reviewing plans (N=16) [S]. — [arXiv](https://arxiv.org/abs/2611.36197)

### Inferences
- The field's response to spec verbosity in this window is mechanical limits in the tool (a 500-character requirement cap enforced in CI), not better prompting. This is the first concrete "verbosity budget" mechanism found and it is cheap to copy for design documents (per-section or per-requirement length checks in a lint script).
- Evidence still supports matching ceremony to task size and risk, and to model strength: more structure for cheaper models and larger or riskier work, less for frontier models on small changes.
- Spec tools remain prompt-level controllers (OpenSpec's lifecycle actions are "handled by your agent"); the Q4 adherence evidence applies to them.

### Gaps
- No in-window controlled experiment comparing SDD with direct prompting on outcome quality, time or tokens. The best controlled numbers remain those in the earlier survey (Spec Kit Agents, Jain).
- No study found on design-document length vs. reviewer accuracy or downstream quality.
- Vol 35 ring placements other than OpenSpec, grilling and human-in-the-loop theater come from a GitHub mirror or press coverage; the PDF was not opened.
- The OpenSpec release dates are inferred from "Version Packages" commit order, not read from tags.
- No Anthropic or OpenAI engineering-blog post on design or spec workflows dated in the window was found. On martinfowler.com the only in-window item found is Rachel Laycock, "Why are good developers so wary of agentic development?" (29 Oct 2026 [S], not opened, not design-specific); no new Böckeler or Doernenburg memo on design was found.

## Q7. Machine-checkable design artifacts (component and dependency lists, contracts, formal or SMT checks of acceptance criteria)

### Takeaway
New evidence supports executable rules over written ones, and adds a caution: dependency rules that teams write down are frequently false for the code on the day they are written, so a machine check must be run against the code before the rule is trusted. Nothing new was found on SMT or formal checking of acceptance criteria.

### Cited Findings
- **Does the Agent's Map Match the Territory?** (arXiv 2611.29916, late Nov 2026). — [arXiv](https://arxiv.org/abs/2611.29916)
  - 184 dependency rules extracted from agent context files in open-source projects: 33 (18%) were already broken on the day they were written, usually by older code, and nearly all stayed broken [S]. The rules "often describe the architecture a team wants, not the one it has" [S].
  - Agent-assisted commits broke rules about 1.8 times as often as other commits (0.29% vs 0.16%), but with only 14 breaks this is not significant [S].
  - The study measures fit between claims and code, not how well an LLM checks them [S].
  - **Verdict: new.** It supports candidate S24 (machine-checked dependency lists) and adds a requirement: distinguish "target" rules from "current" rules and check both against the code.
- **Beyond Prompts: Runtime Contracts** (arXiv 2611.19549; numbers in Q4, read from the manuscript source [V]). Each contract has a defined check returning pass, fail or unknown, with unknown kept separate from pass [S]. Zero oracle-detected violations in 104 paired enforced runs vs 21 to 55% of runs without rules [V]. Under a broader reading of the rules the enforced condition "had a few" violations, so the result depends on rule definitions [V]. — [repo](https://github.com/RH2004/Beyond-Prompts-Runtime-Contracts-for-Coding-Agents)
- **Architecture as Capability Equalizer** (arXiv 2608.21747; OLDER-MISSED): typed interface contracts with ArchUnit-style rules gave perfect automated architecture compliance for the weakest model; the author argues specs for agents should be "compilable, not merely parseable" [S]. — [arXiv](https://arxiv.org/abs/2608.21747)
- **R2ABench v3** (OLDER-MISSED revision): 39.1% of structural errors are hallucinated edges, and 27.9% of sampled missing reference edges are not derivable from the requirements [V]. — [repo](https://github.com/luuquangkhai9/R2ABench)
- **Tool-level checks added in the window**: OpenSpec `validate --strict` length limit and `lifecycle:` block validation [V]; Spec Kit "analyze drift" against canonical field constraints (1.4.2) [V]. — [OpenSpec](https://github.com/Fission-AI/OpenSpec), [Spec Kit](https://github.com/github/spec-kit)
- **Modern Software Engineering with Verification Agents: A Spec-First Architecture** (arXiv 2611.02285, November 2026): proposes formal specs as the primary artifact with a deterministic linter checking specification well-formedness before code is accepted [S]. Architecture or position paper; no empirical numbers retrieved [U]. — [arXiv](https://arxiv.org/pdf/2611.02285)
- **VeriMed, Neurosymbolic Auditing of Natural-Language Software Requirements** (arXiv 2605.13817, May 2026; OLDER-MISSED). LLM autoformalisation plus an SMT solver audits requirements for consistency, vacuity, violability and redundancy; pairwise SMT agreement across formalisation pairs is 44.0%, which the authors read as requirements admitting more than one reading [S]. Medical-device requirements. — [arXiv](https://arxiv.org/abs/2605.13817)
  - **Verdict:** this is the missing accuracy-type number for the Kiro-style approach noted earlier: formalisations of the same requirement disagree more often than they agree. Disagreement is used as an ambiguity signal, not as an error.

### Inferences
- A component and dependency table in a design document should be validated twice: for internal well-formedness (symmetry, cycles, orphans) and against the existing code. The 18% figure says the second check will fail often on brownfield code, and those failures are design information (intended vs. actual architecture), not noise.
- Given that hallucinated edges are the largest error class, requiring each dependency row to cite its evidence (a requirement ID or a code location) is the check most aligned with the measured failure.
- Three-valued check results (pass, fail, unknown) are worth copying: treating "could not check" as pass is how gates become theater.
- Formal checking of acceptance criteria remains at the "ambiguity detector" stage: 44% agreement between formalisations means SMT output cannot yet be treated as a verdict.

### Gaps
- No in-window empirical study of SMT or formal checking of acceptance criteria; no accuracy figures for Kiro's analysis were found.
- No study tests whether a machine-checked component and dependency list improves downstream implementation quality (the prescription's effect is still unmeasured).
- "RAC: A Relational Agent Contract for Constraint-Governed Engineering Tasks" (arXiv 2610.20935) and "Truthgate" (arXiv 2611.23335) surfaced by title only; not examined.
- The Map/Territory figures are from open-source projects; the authors note results may differ for industrial code and over longer periods [S].
