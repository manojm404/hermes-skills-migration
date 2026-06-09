# Hermes Skills Migration

This repository contains a normalized, English-only migration of Kimi Desktop skills into a Git-ready structure.

## Layout

- `skills/` contains one folder per skill.
- Every skill includes `SKILL.md` and `README.md`.
- Supporting folders such as `references/` and `scripts/` are preserved when present.

## Add to Hermes

Hermes uses `~/.hermes/skills/` as its main local skills directory.

### Option 1: Copy selected skills into Hermes

1. Open your local Hermes skills folder:
   ```bash
   open ~/.hermes/skills
   ```
2. Copy one or more folders from this repo's `skills/` directory into `~/.hermes/skills/`.
3. Restart Hermes Desktop or reload skills if Hermes is already running.
4. Open Hermes and invoke the skill by name or slash command if exposed.

### Option 2: Use this repo as an external skills directory

Hermes supports external skill directories through configuration.

Add this to `~/.hermes/config.yaml`:

```yaml
skills:
  external_dirs:
    - "/ABSOLUTE/PATH/TO/hermes-skills-migration/skills"
```

Then restart Hermes so it rescans skills.

### Recommended setup

- Start by copying or enabling only a small batch of high-value skills.
- Prefer strict English-only skills.
- Validate tool-dependent skills one by one, especially browser, cron, code execution, or repo automation skills.
- Keep this repo separate from the live Hermes runtime until you finish review.

### Notes

- Hermes skill folders should contain `SKILL.md` as the main definition file.
- Supporting folders like `references/`, `scripts/`, `templates/`, and `assets/` can remain inside each skill folder.
- If two skills have similar names, keep only the stronger one in the live Hermes folder.

## Skills

- `ad-creative` — When the user wants to generate, iterate, or scale ad creative — headlines, descriptions, primary text, or full ad variations — for any paid advertising platform. Also use when the user mentions 'ad copy variations,' 'ad
- `api-shape-explorer` — Generate multiple radically different interface designs for a module using parallel sub-agents. Use when user wants to design an API, explore interface options, compare module shapes, or mentions "design it twice".
- `audience-adaptive-comms` — Adapt stakeholder communication to the target audience (CEO, VP, Tech Lead, or Operations), adjusting detail level, language, and focus. Output tailored emails, briefings, or slide outlines. Trigger when a user asks for 
- `auto-hypothesis-test` — Automatically selects and runs the right statistical test for your data — t-test, ANOVA, chi-square, Mann-Whitney, or others — and provides plain-language interpretations of the results. Triggered when you ask about grou
- `batch-download` — >
- `brand-name-forge` — A systematic brand naming workshop that generates 8 distinct name candidates using classic methods like portmanteau and metaphor, each with meaning, rationale, and domain suggestions. Triggered when a user needs to name 
- `browse` — Automate browser interactions via CLI commands to navigate web pages, extract data, take screenshots, fill forms, and interact with web apps. Supports remote sessions with CAPTCHA solving and anti-bot stealth for scrapin
- `campaign-plan` — Generate a full campaign brief with objectives, audience, messaging, channel strategy, content calendar, and success metrics. Use when planning a product launch, lead-gen push, or awareness campaign, when you need a week
- `chart-image` — Generate publication-quality PNG chart images from data, supporting line, bar, area, candlestick, pie, and heatmap charts. Triggers when the user asks to visualize data, create a graph, plot a time series, or generate a 
- `churn-prevention` — Reduce voluntary and involuntary churn through cancel flow design, save offers, exit surveys, and dunning sequences. Use when designing or optimizing a cancel flow, building save offers, setting up dunning emails, or red
- `cite-style-converter` — Convert academic citations between APA, MLA, IEEE, and Harvard styles with batch processing and format validation. Trigger when users ask to convert, check, or fix their references, mention specific citation styles, or t
- `code-mentor` — Comprehensive AI programming tutor offering interactive lessons, code reviews, debugging help, algorithm practice, and project guidance for Python and JavaScript. Triggers when users ask to learn a language, debug code, 
- `code-to-diagram` — Analyze codebases and automatically generate architecture diagrams, flowcharts, and org charts. Uses AST parsing to map import dependencies for Python, JS/TS, Go, and Java, outputting Mermaid or SVG files. Triggered when
- `code-vuln-audit` — Scan code for security issues: dependency vulnerabilities (npm/pip audit), secret leaks (regex and entropy analysis), and OWASP anti-patterns like SQL injection, XSS, or command injection. Use when the user mentions secu
- `content-research-writer` — Assists in writing high-quality content by conducting research, adding citations, improving hooks, iterating on outlines, and providing real-time feedback on each section. Transforms your writing process from solo effort
- `conventional-commit-gen` — Analyzes git diff to generate commit messages following the Conventional Commits spec, with automatic scope detection and commit type inference. Trigger when users ask to write or generate a commit message, mention Conve
- `copy-editing` — When the user wants to edit, review, or improve existing marketing copy. Also use when the user mentions 'edit this copy,' 'review my copy,' 'copy feedback,' 'proofread,' 'polish this,' 'make this better,' 'copy sweep,' 
- `copywriting` — When the user wants to write, rewrite, or improve marketing copy for any page — including homepage, landing pages, pricing pages, feature pages, about pages, or product pages. Also use when the user says "write copy for,
- `correlation-auditor` — Analyzes correlation matrices (Pearson/Spearman), computes partial correlations to control for confounding variables, and flags potential spurious correlations in your data. Triggered when users ask about relationships b
- `cron` — Author and manage recurring, one-time scheduled, or manually triggerable local-conversation automation when the current session exposes a `Cron` external tool. Use when the user wants scheduled local client conversations
- `cross-examine` — Interview the user relentlessly about a plan or design until reaching shared understanding, resolving each branch of the decision tree. Use when user wants to stress-test a plan, get grilled on their design, or mentions 
- `cross-platform-adapter` — Adapts and repurposes content (blog posts, articles, reports, newsletters) for LinkedIn, Twitter/X, WeChat Official Accounts, Zhihu, and Slack — adjusting tone, length, formatting, and language to match each platform's n
- `cv-tailor` — Optimize resumes by matching keywords to the job description, rewriting experience with the quantified STAR method, and checking ATS compatibility. Triggered when users ask for resume help, review, or polishing, mention 
- `daily-report` — Generate a professional daily intelligence brief PDF covering global geopolitics, macro policy, industrial supply chains, and tech trends. Use when user needs a comprehensive daily report similar to institutional researc
- `data-viz-renderer` — Generate self-contained HTML/SVG infographics from JSON data, including stat cards, bar charts, flow diagrams, and mixed dashboards. Offers 8 color palettes and built-in icons with no external dependencies. Triggered whe
- `database-scout` — Explore SQLite and PostgreSQL databases: list tables, inspect schemas (columns/types/constraints), preview data, generate Mermaid ER diagrams, and run safe read-only queries. Triggered by requests to explore a database, 
- `dataset-quality-audit` — Run comprehensive quality checks on tabular data (CSV/Excel/TSV/JSON), detecting missing values, duplicates, outliers, format issues, and type inconsistencies to produce an overall score, grade, and actionable suggestion
- `deep-module-refactor` — Explore a codebase to find opportunities for architectural improvement, focusing on making the codebase more testable by deepening shallow modules. Use when user wants to improve architecture, find refactoring opportunit
- `deep-research-swarm` — >
- `design-system-builder` — Extract design systems from reference UI images and generate implementation-ready UI design prompts. Use when users provide UI screenshots/mockups and want to create consistent designs, generate design systems, or build 
- `dev-guide-generator` — Generates complete technical tutorials from prerequisites and environment setup to core steps, troubleshooting, and a final cheatsheet. Trigger on requests to write a tutorial, create a setup guide, organize steps for be
- `discounted-cashflow-model` — Builds a discounted cash flow (DCF) valuation model, calculating enterprise value, equity value, and per-share price with a growth-rate × discount-rate sensitivity analysis matrix. Triggered by requests like 'do a DCF on
- `docx` — Create, edit, repair, and review Word documents (.docx). Use for docx-js document creation, in-place editing of existing .docx files, comments, tracked changes, and DOCX package validation/auto-repair.
- `domain-glossary` — Extract a DDD-style ubiquitous language glossary from the current conversation, flagging ambiguities and proposing canonical terms. Saves to UBIQUITOUS_LANGUAGE.md. Use when user wants to define domain terms, build a glo
- `ecom-listing-copywriter` — Writes complete e-commerce product listing copy including titles, selling points, specifications, and FAQs, styled for Taobao, JD.com, or Amazon. Triggered by requests for product copy, titles, detail pages, bullet point
- `email-newsletter-builder` — Generate professional HTML email newsletters compatible with Gmail and Outlook. Creates table-based layouts with inline CSS for reliable rendering. Use it when asked to \"build a newsletter,\" \"create an email template,
- `email-to-calendar` — Extract calendar events and deadlines from emails and create calendar entries. Two modes: monitor your inbox directly, or process emails you forward to a dedicated address. Trigger when a user asks to scan emails for eve
- `equity-research` — Analyze companies and generate investment research for Chinese A-shares, HK stocks, and US stocks. Two output modes:(1) Tear Sheet — concise 3-5 page PDF. (2) Equity Report — in-depth ≥25 page PDF with financial model. T
- `fast-browser-use` — Fastest browser automation with anti-bot bypass and DOM extraction. Navigate pages, capture screenshots, manage sessions, and harvest data from infinite scroll via Chrome DevTools Protocol. Runs 10x faster than Puppeteer
- `financial-ratio-toolkit` — Analyzes company fundamentals by computing 20+ financial ratios (profitability, solvency, liquidity, efficiency, and growth) and DuPont Analysis from user-provided financial statements. Triggered by requests for financia
- `financial-statement-analyzer` — Analyzes income statement, balance sheet, and cash flow statement data to generate YoY/QoQ trend analysis and flag anomalies like AR surges or cash flow divergence. Trigger when users ask to analyze financials, compare Y
- `fund-risk-compare` — Compare multiple ETFs using NAV CSV data, generating key risk-return metrics like annualized return, max drawdown, Sharpe ratio, and a correlation matrix. Triggered when users ask to compare ETFs or funds, calculate perf
- `gantt-planner` — Generate interactive HTML Gantt charts with Critical Path Method (CPM) analysis from task lists and dependencies, highlighting the critical path and calculating float times. Use when the user asks to create a Gantt chart
- `general-writing` — >
- `gitlab-cli-skills` — GitLab personal access token with 'api' scope. Used by automation scripts (e.g. post-inline-comment.py) to post MR comments via the REST API. If not set, scripts fall back to reading the token from glab CLI config (~/.co
- `html-mailer-builder` — Generate professional HTML email templates compatible with Gmail, Outlook, and Apple Mail, using table layouts and inline CSS for responsive design. Triggered by requests for welcome emails, promotional campaigns, passwo
- `http-load-profiler` — Run stepped HTTP load tests with ab/wrk, ramping concurrency levels to collect p50/p90/p99 latency, detect performance inflection points, and recommend optimal concurrency. Triggered by requests like 'load test this URL'
- `humanizer` — Remove signs of AI-generated writing from text. Use when editing or reviewing text to make it sound more natural and human-written. Based on Wikipedia's comprehensive 'Signs of AI writing' guide. Detects and fixes patter
- `humanizer-zh` — |
- `imap-smtp-email` — Manage email through IMAP and SMTP: read and search inboxes, check for new messages, fetch content, mark as read/unread, and send emails with attachments. Works with Gmail, Outlook, 163.com, and other standard servers. T
- `incident-review-guide` — Blameless postmortem and incident review writing tool based on SRE best practices. Produces structured incident reports with timelines, root cause analysis (5 Whys), action items, and lessons learned. Trigger when users 
- `investor-pitch-planner` — Generate a structured fundraising pitch deck outline covering Problem, Solution, Market, Business Model, Team, and The Ask, with data visualization suggestions. Trigger when users mention pitch decks, fundraising, invest
- `keynote-composer` — Generates professional speech drafts for product launches, galas, TED-style talks, and more using the Rhetorical Triangle framework, with auto-annotated pause/tone/pace cues and delivery time estimates. Trigger when user
- `kimi-data-tools-v2` — Use Daimon's built-in Kimi data tools for current web search, URL fetching, and stock finance data. Use when a task needs kimi_search_v2, kimi_fetch_v2, or kimi_finance_v2, especially in bundle or no-OpenClaw environment
- `kimi-find-skills` — Search and discover skills for the agent. Use when the user expresses intent to find a skill, search for a skill, or needs a skill to solve a specific problem. Triggers on phrases like "find skill", "search skill", "look
- `kimi-webbridge` — |
- `legal-risk-assessment` — Assess and classify legal risks using a severity-by-likelihood framework with escalation criteria. Use when evaluating contract risk, assessing deal exposure, classifying issues by severity, or determining whether a matt
- `localization-toolkit` — This skill should be used when setting up, auditing, or enforcing internationalization/localization in UI codebases (React/TS, i18next or similar, JSON locales), including installing/configuring the i18n framework, repla
- `longread` — >
- `md-to-pdf` — Convert Markdown documents to PDF format. Use when the user needs to transform .md files into .pdf, including documentation export, report generation, or document sharing. Supports multiple conversion methods from simple
- `okr-strategist` — OKR drafting, breakdown, and retrospective coach that helps users craft high-quality objectives and key results, decompose goals into actionable layers, and conduct periodic reviews. Use when the user mentions OKR, goal 
- `paper-writing` — >
- `pdf` — Create and process PDF files. Creation covers reports, papers, and documents with charts, tables, math formulas, and code listings. Processing covers text/table extraction, form filling, and page operations (merge, split
- `pipeline-blueprint` — Provide CI/CD best practices and pipeline templates for GitHub Actions and GitLab CI, recommending configurations based on project type (frontend, backend, fullstack, library, monorepo, mobile). Trigger when users ask ab
- `playwright-scraper-skill` — Scrape dynamic and anti-bot protected websites using Playwright, returning page content, titles, and screenshots. Triggers when users ask to fetch, scrape, or extract data from a URL, especially for sites with JavaScript
- `podcast-episode-writer` — Creates complete, structured podcast scripts with timestamps for intros, segmented topics, transitions, prepared questions, and closing CTAs. Triggered by requests like 'help me write a podcast episode', 'plan my script'
- `pptx` — Exclusive skill for generating PowerPoint/PPT/PPTX presentations. Any request involving creating, generating, producing, designing, or laying out slides or presentations **must** use the domain-specific language provided
- `pptx-swarm` — Exclusive skill for generating PowerPoint/PPT/PPTX presentations. Any request involving creating, generating, producing, designing, or laying out slides or presentations **must** use the domain-specific language provided
- `pricing-strategy` — Design, optimize, and communicate SaaS pricing — tier structure, value metrics, pricing pages, and price increase strategy. Use when building a pricing model from scratch, redesigning existing pricing, planning a price i
- `process-doc` — Document a business process — flowcharts, RACI, and SOPs. Use when formalizing a process that lives in someone's head, building a RACI to clarify who owns what, writing an SOP for a handoff or audit, or capturing the exc
- `product-spec-writer` — Transform one-line product ideas into complete PRD documents with user stories, feature lists, MoSCoW prioritization, and acceptance criteria. Trigger when users ask to 'write a PRD', 'turn this idea into a spec', 'flesh
- `professional-email-composer` — Write professional business emails for reminders, follow-ups, declines, thank-yous, apologies, and more, with tone automatically adjusted for the recipient's role and bilingual Chinese-English support. Trigger when users
- `project-sizing-guide` — Software project effort estimation assistant. Outputs three-point estimates (optimistic/most-likely/pessimistic values with confidence intervals), T-shirt sizes, or Function Point Analysis (FPA) counts. Triggered when us
- `r2-upload` — Upload files to Cloudflare R2, AWS S3, or any S3-compatible storage (like MinIO) and generate secure, time-limited presigned download links with configurable expiration, typically set to 5 minutes. Use when the user need
- `report-writing` — >
- `saas-metrics-coach` — SaaS financial health advisor. Use when a user shares revenue or customer numbers, or mentions ARR, MRR, churn, LTV, CAC, NRR, or asks how their SaaS business is doing.
- `scholarly-writing-refiner` — Polishes academic English paragraph by paragraph, reviewing grammar, word choice, voice, coherence, and sentence structure. Outputs revision suggestions alongside polished text. Triggered by phrases like 'polish this par
- `scientific-problem-selection` — This skill should be used when scientists need help with research problem selection, project ideation, troubleshooting stuck projects, or strategic scientific decisions. Use this skill when users ask to pitch a new resea
- `seaborn-visualization` — charting, plotting, graphing, visualization, seaborn, matplotlib, pandas reports, Chinese chart labels, and data-viz code in Daimon's managed Python runtime. Covers both interactive (PythonRun, when the user is waiting) 
- `secure-code-review` — Systematically reviews code for SQL injection, XSS, SSRF, broken access control, cryptographic failures, and other common OWASP Top 10 vulnerabilities, providing vulnerable code examples and ready-to-use remediation guid
- `seo-audit` — When the user wants to audit, review, or diagnose SEO issues on their site. Also use when the user mentions "SEO audit," "technical SEO," "why am I not ranking," "SEO issues," "on-page SEO," "meta tags review," "SEO heal
- `seo-content-writer` — Creates keyword-optimized SEO content like blog posts, articles, product descriptions, and landing pages, using a 12-step workflow that includes title optimization, meta descriptions, header hierarchy, and a full CORE-EE
- `skill-creator` — Guide for creating effective skills. This skill should be used when users want to create a new skill (or update an existing skill) that extends Kimi's capabilities with specialized knowledge, workflows, or tool integrati
- `sprint-plan-builder` — Agile Sprint planning assistant that builds actionable plans by selecting scope based on team capacity and historical velocity, breaking down stories into estimated tasks, analyzing dependencies, and balancing workloads.
- `sql-insight` — Translate natural language to SQL, optimize query performance, and interpret EXPLAIN plans for SQLite and PostgreSQL. Triggered when users ask to convert questions into SQL, improve slow queries, tune indexes, analyze ex
- `stock-assistant` — |
- `stock-signal-analyzer` — Analyzes OHLCV data to compute 15+ technical indicators (including MA, MACD, RSI, Bollinger Bands, KDJ) and generates a bullish/bearish signal summary with an overall assessment. Triggered when users request technical an
- `story-map-builder` — Generates an interactive HTML user story map visualizing product requirements in an Epic → Feature → Story structure, with MoSCoW priority tagging and Release swimlane grouping. Trigger when the user mentions story mappi
- `structured-minutes` — Transforms raw meeting materials (transcripts, notes, chat logs) into structured minutes by automatically extracting agenda topics, discussion highlights, decisions, and action items with owners and deadlines. Use when a
- `sun-path` — Analyzes sunlight and shadows for architectural design, generating sun path diagrams, solar position data, shadow plots, and thermal comfort charts. Triggered by requests about sun position, shadow analysis, annual sun h
- `support-response-writer` — Generate professional customer support replies for pre-sale, after-sale, complaints, and returns, including emotional de-escalation strategies. Triggered by requests like \"help me write a support reply,\" \"the customer
- `swarm-coding` — Coordinate swarm coding work for substantial software tasks, including general repositories and webapps. Use when a task benefits from delegation, parallel implementation, subagents, workers, git worktrees, design-first 
- `terraform-deploy-pitfalls` — Operational traps for Terraform provisioners, multi-environment isolation, and zero-to-deployment reliability. Covers provisioner timing races, SSH connection conflicts, DNS record duplication, volume permissions, databa
- `test-driven-dev` — Test-driven development with red-green-refactor loop. Use when user wants to build features or fix bugs using TDD, mentions "red-green-refactor", wants integration tests, or asks for test-first development.
- `test-suite-architect` — This skill should be used when establishing comprehensive QA testing processes for any software project. Use when creating test strategies, writing test cases following Google Testing Standards, executing test plans, tra
- `theme-factory` — Toolkit for styling artifacts with a theme. These artifacts can be slides, docs, reportings, HTML landing pages, etc. There are 10 pre-set themes with colors/fonts that you can apply to any artifact that has been creatin
- `timeline-builder` — Generate beautiful interactive timeline HTML pages from JSON data, with vertical, horizontal, or dual-side layouts, collapsible details, and custom colors. Ideal for project milestones, company histories, or resumes. Tri
- `tos-clause-scanner` — Audit Terms of Service, user agreements, and privacy policies for consumer risks, producing a structured report that flags unfair clauses, data traps, and liability issues. Trigger when a user asks to review, audit, or a
- `translation-craft` — Delivers professional Chinese-English translation across academic, business, technical, and legal domains, adhering to the Faithfulness-Expressiveness-Elegance framework with rigorous quality checks. Triggered by transla
- `value-investing-scorecard` — Buffett/Graham value investing scorecard — evaluates a company across 20 criteria in four dimensions (moat, management, financials, valuation) for a 0-100 score. Triggered when users request a value-investing analysis, f
- `video-quality-diff` — This skill should be used when comparing two videos to analyze compression results or quality differences. Generates interactive HTML reports with quality metrics (PSNR, SSIM) and frame-by-frame visual comparisons. Trigg
- `weighted-scorer` — Builds weighted scoring decision matrices for technology selection, vendor evaluation, and multi-criteria option comparisons. Guides you through defining criteria, assigning weights, scoring options, and validating resul
- `whatsapp-integration` — WhatsApp integration for sending messages, managing contacts, and interacting with chats and groups. Use when the user wants to send a WhatsApp message, check a contact, read a chat, or perform any other action related t
- `work-recap-writer` — Turn scattered work notes and git logs into structured weekly or monthly reports in data-driven, narrative, or OKR-aligned styles. Triggered when the user mentions a weekly report, monthly report, work summary, sprint su
- `x-thread-crafter` — Craft engaging Twitter/X threads from long-form content, with ≤280-character tweets, a compelling hook opener, and a clear CTA closing. Triggered when users provide articles, blog posts, or essays and ask to \"make this 
- `xlsx` — Create and analyze Excel spreadsheets (.xlsx/.csv). Supports formula-driven analysis, charts, conditional formatting, styled reports, and financial modeling (three-statement models, DCF, comps analysis). Use when the use
- `market-chart` — Analyze market data and produce clear chart-oriented summaries for trends, comparisons, and performance review.
