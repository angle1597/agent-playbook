# 技能清单（给另一个智能体）

**技能包下载地址（209个技能+本清单，链接48小时内有效，任何人有链接可下载）：https://muse.ai/files/1481395168392962/2226814681544446/uw788k7qv9ccm84mc0avtd4i/___-209_.zip**

说明：这些技能是本地自建/适配的，没有各自的公开下载地址，统一打包在上面链接里。解压后把 custom-skills 里的技能文件夹放进你的技能目录即可。

共 209 个自定义技能（另有57个内置技能不在此列）。按类别整理，描述为一句话用途。

## 最推荐先装（必装核心）
- 小说：novel_expert_team_orchestration、novel_editorial_board_review、novel_red_team_gauntlet、chapter_task_card_zh、continuity_state_card、chapter_consistency_review_zh、opening_three_chapters_zh、volume_outline_climax_first_zh、payoff_density_retention_zh、ai_feel_selfcheck_zh、humanizer_zh_novel、webnovel_trend_search、zh_en_novel_localization、english_title_blurb_packaging、web_serial_launch_ops、kdp_listing_package
- 多智能体：agent_orchestration、coordinator_playbook、parallel_research_sprint、decision_council、red_team_review、devils_advocate、pre_mortem、quality_gate_review、expert_panel_scoring_loop、autonomous_execution_loop
- 搜索研究：deep_research_planner、multi_hop_search、source_chain_tracer、contradiction_hunter、fact_check_verifier、forum_deep_dive、github_code_search、dataset_search、trend_velocity_tracker
- 工程：github_actions_pro、github_actions_debug、api_quota_cartographer、free_model_quota_search、cron_monitoring、incident_commander、open_source_project_auditor
- 组织：planning_with_files、project_registry、quota_ledger、experiment_registry、risk_register_keeper、memory_curation、skill_inventory_auditor
- 安全：account_safety_guard、verification_handoff、oauth_signin_flow、api_key_onboarding、browser_takeover_protocol

## 使用原则（给另一个智能体）
1. 不要整包乱塞：按任务挑技能，一个技能只做一件事。
2. 不能臆造：结构/格式/文风/数据以实证为准，无证据标假设。
3. 多智能体分工：选题、标题、前五章、连贯、英文、红队，协调者汇总淘汰。
4. 纠错队列：失败先入队修复复跑，未清不扩产；错例回存数据集。
5. 密钥走安全入口，不发聊天；不绕人机验证，不自动注册账号。
6. 先跑通小闭环再扩量，用结果验收不用数量验收。


## 小说生产（核心）（23个）

- `ai_feel_selfcheck_zh`：Treat the result as a style self-check for editing. Never claim it proves human or AI authorship, and never promise any detector will pass or fail the text.
- `book_market_search`：Find comparable titles and their pricing and format.
- `chapter_consistency_review_zh`：完稿收口审校 for Chinese web novels. Locally written; mechanism inspired by public skill packs (design reference only).
- `chapter_debt_tracker`：Track pending revision chapters by book, cause, priority and progress.
- `chapter_task_card_zh`：写章前任务卡 for Chinese web novels. Adapted locally from public skill-pack mechanisms (oh-story MIT; other packs design-reference only, no copied text or corpus).
- `character_registry`：Register character relations, abilities, state changes and last appearance.
- `continuity_state_card`：File-based continuity for long serials, adapted from oh-story (MIT) state-card mechanism. Files are memory; conversation is not.
- `english_title_blurb_packaging`：English title, blurb/synopsis, chapter titles, tags and cover brief for overseas web serial and ebook listings. Locally written from public title-craft and blur
- `humanizer_zh_novel`：Edit for human readers and prose quality. Never promise to evade or pass an AI detector, and never present the rewrite as proof of human authorship.
- `kdp_listing_package`：Amazon KDP ebook listing preparation for an English edition: metadata, description, keywords, categories, AI disclosure record, file QA. Locally written from pu
- `novel_bible_keeper`：Maintain world, character, place, timeline and hard-rule indexes for a novel.
- `novel_continuity_search`：Search character names and aliases and place names separately.
- `novel_editorial_board_review`：Locally authored adaptation of public council concepts (ngmeyer/council-review MIT: diverse reasoning methods, anonymous peer review, devil's advocate against c
- `novel_expert_team_orchestration`：Locally authored adaptation of public multi-agent concepts (Ovich/swarmstorm MIT: settle shared files before merge, QA separate from builders; huodebing-alt/Cla
- `novel_red_team_gauntlet`：Locally authored adaptation of public adversarial-review concepts (wise-men-flash MIT error-first judging; swarmstorm MIT QA separate from builders; team-review
- `opening_three_chapters_zh`：开篇黄金三章与章末钩子链 for Chinese web novels. Locally authored from public craft concepts (oh-story-claudecode MIT opening/rhythm modules; other opening guides design-re
- `payoff_density_retention_zh`：爽点密度与留存诊断 for Chinese web novels. Locally authored from public rhythm-review concepts (oh-story-claudecode MIT rhythm/payoff-density ideas; unlicensed rhythm pa
- `reader_comment_search`：Summarize public reader comments into hooks, pain points and drop-off reasons.
- `trope_and_plot_search`：Research genre tropes, plot variants and anti-trope treatments.
- `volume_outline_climax_first_zh`：卷纲高潮先行 for Chinese web novels. Locally authored adaptation of public mechanisms (oh-story-claudecode MIT volume/rhythm ideas; danjdewhurst/story-skills plot-str
- `web_serial_launch_ops`：Royal Road / Patreon English web serial launch and operations for a composite-market novel. Locally written from public author guides and skill-pack mechanisms;
- `webnovel_trend_search`：Track ranking lists and new-book charts over time, not one snapshot.
- `zh_en_novel_localization`：Chinese-to-English novel translation and localization for overseas serialization/ebook editions. Locally written from public open-source translator mechanisms (

## 多智能体与决策（28个）

- `after_action_review`：After-action review: expected, actual, causes, lessons, changes.
- `agent_evaluation`：Evaluate agents with task benchmarks, failure taxonomy, cost and latency tracking.
- `agent_orchestration`：Split a big task across parallel agents with clear briefs, owners and merge rules.
- `autonomous_execution_loop`：Run plan-act-check-report loops without waiting for prompts.
- `conflict_resolution_agents`：Resolve conflicting agent findings by evidence quality and recency.
- `coordinator_playbook`：Coordinate sub-agents: fan out, track, merge, verify, report.
- `daily_standup_agents`：Daily agent standup: yesterday, today, blockers, decisions needed.
- `decision_council`：Convene specialist agent roles to decide with dissent recorded.
- `decision_journal`：Journal decisions with context, alternatives, expected outcome and review date.
- `decision_log`：Capture the decision and the date and who made it.
- `devils_advocate`：Argue the strongest case against the leading option.
- `escalation_policy`：Decide what agents handle alone and what escalates to the user.
- `evidence_based_decision`：Decide from graded evidence with confidence and reversal triggers.
- `experiment_portfolio`：Manage a portfolio of experiments with budgets and verdict dates.
- `expert_panel_scoring_loop`：Locally authored adaptation of public expert-panel concepts (ericosiu/ai-marketing-skills MIT: expert panel scoring with iterative feedback, evolve winners; ngm
- `internal_meeting`：Run an internal agent meeting: agenda, positions, evidence, decision, action items.
- `kill_criteria_design`：Set experiment kill criteria and pivot triggers before starting.
- `option_scoring_matrix`：Score options on impact, cost, risk, speed and reversibility.
- `parallel_research_sprint`：Run time-boxed parallel research sprints across independent questions.
- `pre_mortem`：Imagine failure in advance and list causes, signals and preventions.
- `quality_gate_review`：Gate outputs on quality checklists before publishing or shipping.
- `red_team_review`：Attack a plan for gaps, bias, policy risk and unsupported claims.
- `resource_allocator`：Allocate time, quota and compute across competing workstreams.
- `role_assignment`：Assign agent roles by strength: researcher, builder, auditor, red team, writer.
- `synthesis_red_team`：Red-team a research synthesis for gaps, bias and unsupported leaps.
- `task_decomposition`：Break goals into independent workstreams with dependencies and checkpoints.
- `weekly_review`：List completed work and unfinished commitments from the week.
- `weekly_review_council`：Weekly council review of metrics, experiments and next bets.

## 搜索与研究（57个）

- `academic_literature_search`：Search title terms and method terms and author names separately.
- `api_docs_search`：Start from the provider official docs, not blog copies.
- `archive_snapshot_search`：Find web archive snapshots and when a page changed.
- `ashare_announcement_search`：Search listed-company announcements, regulator inquiries and major events with dates.
- `ashare_research_search`：Prefer exchange announcements and company filings over commentary.
- `china_policy_search`：Search ministry, exchange and local policy originals with publish and effective dates.
- `chinese_operator_intel`：Research Chinese operator communities for overseas video playbooks and pitfalls.
- `citation_manager`：Keep URL, title, author and access date together.
- `comment_demand_mining`：Mine comments for unmet demand, questions and sequel requests.
- `company_research`：Confirm the exact company and its official site first.
- `competitor_channel_teardown`：Teardown competitor channels: formats, cadence, hooks, thumbnails, retention.
- `context7_auto_research`：Pull live library and API documentation into context before coding.
- `contradiction_hunter`：Search deliberately for evidence against the current conclusion.
- `dataset_search`：Check license and whether commercial use is allowed.
- `deep_research_planner`：Plan multi-hour deep research with sub-questions, sources and stopping rules.
- `docs_search`：Search documentation precisely and cite sources for agent answers.
- `earnings_report_search`：Find earnings reports, guidance and call materials and extract key changes.
- `error_message_search`：Search exact error messages in official issues, docs and known fixes.
- `experiment_design_search`：Design content experiments with hypotheses, metrics and kill criteria.
- `fact_check_verifier`：Split the claim into parts that can each be checked.
- `forum_deep_dive`：Deep-dive forums and communities for operator playbooks and failure reports.
- `forum_mining`：Search Reddit, Hacker News, V2EX, Zhihu and niche forums with problem phrasing.
- `free_model_quota_search`：Compare free model providers by quota, rate limits, context and regions.
- `github_actions_log_search`：Locate failing steps, error signatures and first occurrence in workflow logs.
- `github_code_search`：Use repository and language and path qualifiers to narrow results.
- `github_issue_search`：Search exact error strings in issues and discussions.
- `github_release_search`：Track new releases and breaking changes of dependencies and model tools.
- `historical_detail_search`：Verify historical offices, objects, titles, geography and daily-life details for fiction.
- `hook_pattern_mining`：Mine opening hooks and title patterns from high-performing videos.
- `hybrid_search`：Combine keyword and semantic retrieval with fusion and tuning.
- `image_reference_search`：Keep the source page with every image.
- `job_opportunity_search`：Confirm role and location and level before searching.
- `local_services_search`：Verify hours and availability from the business itself.
- `macro_data_search`：Find official macro indicators with definitions, revisions and release times.
- `market_researcher`：Market sizing, segmentation and competitor analysis with sourced evidence.
- `memory_search`：Recall prior decisions, facts and context across conversations effectively.
- `multi_hop_search`：Chain searches where each result defines the next query until the chain closes.
- `news_trend_search`：Limit to the time window the user cares about.
- `open_source_project_auditor`：Audit open-source projects for activity, license, security and maintenance risk.
- `originality_risk_search`：Find similar plots and phrasing to flag originality risk.
- `outlier_video_scanner`：Scan for outlier videos by views versus channel median and velocity.
- `patent_legal_search`：State jurisdiction and effective date.
- `personal_archive_search`：Search memory first for names and dates already known.
- `price_comparison_search`：Compare delivered totals, not headline prices.
- `quant_strategy_search`：State the hypothesis and falsification test before searching.
- `reference_video_teardown`：Teardown reference videos from public metadata, thumbnails, chapters and comments.
- `research_note_index`：Index research notes by topic, source, conclusion and reusability.
- `research_synthesis`：Group claims by theme, not by source.
- `search_strategy`：Break the question into entities and synonyms and likely source terms.
- `social_signal_search`：Use the words people actually post rather than formal terms.
- `source_chain_tracer`：Trace a claim back through citations to its primary source.
- `source_library`：Save key sources with link, date, summary and citation location.
- `thumbnail_pattern_search`：Analyze thumbnail composition, text and color patterns in a niche.
- `trend_velocity_tracker`：Track trend growth velocity with timed snapshots and acceleration.
- `video_research_search`：Prefer transcripts over auto summaries.
- `web_scraper`：Ethical web extraction with robots.txt, rate limits, terms and API-first patterns.
- `web_source_triage`：Prefer primary sources over summaries and aggregators.

## 视频与内容（28个）

- `ai_video_prompts`：Write original AI image/video prompts for hooks and scenes, ethically and consistently.
- `audience_psychology`：Apply audience psychology to hooks, retention and sharing decisions.
- `caption_style_analysis`：Analyze caption timing, size, highlighting and readability.
- `cognitive_load_design`：Reduce cognitive load in scripts, visuals and captions.
- `content_strategist`：Content strategy: audience research, pillar topics, calendar and measurement.
- `curiosity_gap_design`：Design curiosity gaps that pay off honestly in the video.
- `emotion_arc_mapping`：Map emotional arcs across a video to sustain retention.
- `fear_and_fascination`：Balance fear and fascination in horror and dark-history content.
- `ffmpeg_pro`：Batch FFmpeg conversion, trimming, subtitles, compression and QC for the video factory.
- `habit_loop_content`：Design series rituals and return triggers for habitual viewing.
- `hook_first_seconds`：Analyze and design first-seconds hooks that earn the next 30 seconds.
- `identity_appeal`：Appeal to viewer identity and belonging in topic selection.
- `loss_aversion_framing`：Frame stakes with loss aversion without clickbait deception.
- `narrative_tension`：Build tension arcs, open loops and payoff timing in scripts.
- `pacing_analysis`：Analyze shot length, cut rhythm, narration speed and payoff timing.
- `pillow_pro`：Batch image processing with Pillow: resize, thumbnails, overlays and pipelines.
- `retention_curve_reading`：Infer retention drivers from structure, pacing and comment signals.
- `social_media_manager`：Plan cross-platform presence, calendars and performance reporting.
- `social_proof_psychology`：Use social proof ethically in titles, thumbnails and community posts.
- `storytelling_psychology`：Apply story psychology: character, stakes, reversal, resolution.
- `subtitle_pro`：Create accurate timed subtitles and captions with SRT/VTT workflows and QC.
- `thumbnail_analysis`：Analyze thumbnail composition, text, contrast and curiosity design.
- `thumbnail_maker`：Design high-CTR thumbnails with single focal point, readable text and platform specs.
- `trust_and_authority`：Build channel trust through accuracy, sourcing and consistency.
- `video_editor`：Edit videos with narrative structure, pacing, cuts, sound design and color workflow.
- `video_factory_ops`：Operate ada's video factory (~/workspace/video-matrix/) day to day.
- `video_marketer`：YouTube and short-form strategy, repurposing and distribution measurement.
- `video_pro`：Codecs, compression, aspect ratios and delivery specifications for platform upload.

## 工程与运维（30个）

- `alert_deduplicator`：Merge duplicate alerts and keep only state changes and escalations.
- `alert_rules`：Design alert thresholds and routing that fire when it matters, not noise.
- `api_debugger`：Record the method and endpoint and status code without copying secret values.
- `api_key_onboarding`：Guide legitimate API key application and secure storage step by step.
- `api_quota_cartographer`：Map free API quotas, rate limits, resets and failure modes across providers.
- `backup_verifier`：Check important projects have restorable backups and recent verification.
- `code_reviewer`：Read the diff and list every file and line range it changes.
- `cron_audit`：List jobs with cadence, owner and last result.
- `cron_monitoring`：Monitor scheduled jobs with heartbeat checks, missed-run and duration anomaly alerts.
- `data_quality_audit`：Check row counts, date coverage and duplicate keys.
- `dependency_watch`：Track dependency updates, security advisories and compatibility risk.
- `env_file_auditor`：Check config keys exist and are used, without printing secret values.
- `github_actions_debug`：Check run status, heartbeat age and last successful run first.
- `github_actions_pro`：Design fast, secure, maintainable GitHub Actions workflows with least-privilege permissions.
- `incident_commander`：Lead incident response with roles, communication and decisions under pressure.
- `incident_log`：Write the timeline while evidence is fresh.
- `lane_health_board`：Summarize novel-lab lane heartbeats, output, backlog and alerts.
- `pandas_pro`：Pandas data wrangling, merging, time series and performance patterns.
- `planning_with_files`：Plan complex work in files before executing, for agent handoff and review.
- `rag_engineer`：Build retrieval systems with chunking, hybrid retrieval, reranking and cited answers.
- `release_radar`：Watch specified repos and report only changes relevant to current projects.
- `repo_health_report`：Check recent commits, workflow success rate and open issues.
- `repo_inventory`：Inventory repos by purpose, activity, workflows, gates and maintenance risk.
- `repo_issue_archaeology`：Dig repo issues and commits for hidden limits, bugs and roadmap signals.
- `runbook_writer`：Include diagnosis order, safe actions and escalation boundaries.
- `serp_api_pro`：Use search-results APIs with query design, parsing and cost control.
- `sql_explainer`：Summarize what the query returns in one plain sentence.
- `sre_pro`：Reliability practices: SLIs, SLOs, error budgets and toil reduction for agent factories.
- `workflow_automation_design`：Give every job an owner, cadence and stop condition.
- `workflow_cost_auditor`：Analyze GitHub Actions runtime, duplicate triggers and wasted steps.

## 数据与量化（9个）

- `backtest_audit`：Check signal timing against trade execution timing.
- `backtest_ledger`：Record backtest range, sample, cost assumptions, metrics and failure conditions.
- `data_scientist`：End-to-end data science: framing, features, validation and communication.
- `financial_modeler`：Build scenario and unit-economics models with explicit assumptions.
- `free_tier_claim_checklist`：Check eligibility, card requirements, expiry and terms before claiming free tiers.
- `matrix_risk_audit`：Audit multi-account matrix plans for spam, originality and account risks.
- `quota_ledger`：Track model and API quotas, reset times, burn rate and remaining risk.
- `revenue_evidence_grader`：Grade revenue claims by evidence quality: official, third-party model, anecdote, marketing.
- `time_series_analysis`：Analyze time-ordered data with proper temporal validation and changepoint care.

## 组织与台账（22个）

- `bookmark_organizer`：Deduplicate and categorize saved links and flag dead pages.
- `daily_briefing`：Lead with what changed and what needs a decision.
- `experiment_registry`：Register quant or novel experiments with hypothesis, parameters and verdict.
- `file_organizer`：Group by project, then by type.
- `followup_radar`：Find promised items with no progress and build a follow-up list.
- `goal_review`：Compare current state against the goal definition.
- `inbox_triage`：Group by sender and thread.
- `knowledge_base_curator`：Merge duplicates and keep the newest verified version.
- `knowledge_graphs`：Model entities and relations for characters, companies, topics and sources.
- `meeting_notes_organizer`：Separate decisions from discussion.
- `meeting_prep_brief`：State the purpose and the decisions the meeting must make.
- `memory_curation`：Keep decisions, preferences and commitments, not transcripts.
- `platform_policy_tracker`：Track platform monetization and content policy changes from official sources.
- `project_dashboard`：Show snapshot time and data source on every panel.
- `project_registry`：Register projects, repos, owners, status, entry points and next steps.
- `prompt_library`：Store the goal, inputs and expected output with each prompt.
- `reading_queue`：Manage reading queue by priority, time cost and post-read conclusion.
- `skill_inventory_auditor`：Audit skills for duplicates, trigger conflicts, stale text and risky permissions.
- `strategy_version_tracker`：Track strategy version diffs, active state and rollback points.
- `task_capture`：Extract scattered to-dos from chat into tasks with deadlines and context.
- `task_triage`：Separate urgent from merely loud.
- `warranty_tracker`：Record the item and purchase date and warranty end date.

## 账号与安全（4个）

- `account_safety_guard`：Protect accounts from lockouts: rate limits, unusual activity, recovery options.
- `browser_takeover_protocol`：Hand over and resume browser tasks cleanly around login and verification steps.
- `oauth_signin_flow`：Use official OAuth/sign-in flows instead of password sharing or automation tricks.
- `verification_handoff`：Pause at human verification and hand the live browser to the user to complete it.

## 生活与其他（8个）

- `batch_qa_gate`：Gate every video batch through G0-G5 before publish (definitions in ~/workspace/video-matrix/RUNBOOK.md §3).
- `bill_splitter`：Confirm who shared each item before dividing anything.
- `birthday_card_writer`：Use one real memory or detail so the message sounds personal.
- `evidence_table`：One row per claim with its strongest source.
- `pantry_cook`：List the usable ingredients and note anything that looks expired.
- `recipe_scaler`：Keep the original units unless the user asks to convert.
- `resume_tailor`：Extract must have requirements and keywords from the posting.
- `risk_register_keeper`：Maintain a risk register with owner, signal and mitigation.