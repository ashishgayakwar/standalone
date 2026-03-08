# GPT-5.4 Document — Content Data (PART 3)

Paste this as PART 3 alongside PART 1 (Design System) + PART 2 (your chosen target format) from the Universal Code Generation Prompt.

---

```
DOCUMENT CONTENT:

MODE: standalone
CATEGORY: AI MODEL DEEP DIVE
PAGE_COUNT: 08 PAGES
TITLE_LINE_1: AI Systems Inside
TITLE_LINE_2: GPT-5.4
SUBTITLE: Reasoning, agentic workflows, computer use, tool orchestration, and professional knowledge work — unified in one frontier model
COMPANIES: OpenAI, ChatGPT, Codex, API

OVERVIEW:
  HEADING: The Unified Intelligence Engine Behind GPT-5.4
  PROBLEM: Modern AI models have historically fragmented capabilities across separate systems — one model for reasoning, another for coding, another for tool use. Users face inconsistent quality, excessive back-and-forth, and broken workflows when switching between models. GPT-5.4 consolidates these into a single frontier system designed for end-to-end professional work.
  TAGS: Model fragmentation, Workflow inefficiency, Hallucination risk, Agentic limitations, Token waste

  WHAT_AI_DETERMINES:
    - Thinking & Reasoning: How to decompose complex problems with an upfront visible plan that users can adjust mid-response
    - Agentic Coding: How to generate, debug, and ship production-grade code across full repositories with frontier accuracy
    - Computer Use: How to autonomously navigate desktops, browsers, and applications through screenshots and input commands
    - Tool Orchestration: How to dynamically discover and invoke the right tools from large ecosystems using Tool Search
    - Professional Knowledge Work: How to produce spreadsheets, presentations, documents, and financial models with domain-grade quality

  SCALE_METRICS:
    - 1M Tokens | Context window in API and Codex
    - 75% | OSWorld-Verified — surpassing human baseline (72.4%)
    - 83% | GDPval — matching or exceeding professionals across 44 occupations
    - 33% Fewer | False claims compared to GPT-5.2
    - 47% Less | Token usage on equivalent tasks vs predecessors

  COMPANY_CARDS:
    - ChatGPT: GPT-5.4 Thinking with visible reasoning plans, mid-response steering, deep web research, and professional document creation
    - Codex: Frontier coding with native computer use, hosted shell, and long-horizon agentic task execution
    - API: 1M-token context, Tool Search, structured outputs, MCP support, priority processing for production agents
    - Excel & Sheets: Native add-in for spreadsheet modeling, scenario analysis, formula generation, and workbook reasoning

  CALLOUT: GPT-5.4 achieves 87.3% on OpenAI's internal investment banking benchmark for spreadsheet modeling — up from 43.7% with GPT-5 — while human raters preferred its presentations 68% of the time over GPT-5.2 for stronger aesthetics and visual variety.


SYSTEM_01:
  NAME: Thinking & Reasoning Engine
  SUBTITLE: Visible Planning with Mid-Response Steering
  PROBLEM: Complex professional queries require multi-step reasoning, but users historically had no visibility into how a model was approaching their problem. This led to misaligned outputs, wasted turns, and the need to start over when the model went in the wrong direction.
  TAGS: Misaligned outputs, Wasted iterations, Opaque reasoning, Context loss
  STEPS:
    1. Plan Generation | Model outlines its approach with a visible preamble before executing, showing users how it plans to tackle the problem.
    2. Mid-Response Steering | Users can add instructions or adjust direction while the model is still working, without starting over.
    3. Extended Reasoning | Model thinks longer on difficult tasks while maintaining stronger awareness of earlier steps in the conversation.
    4. Coherent Delivery | Final output maintains relevance and accuracy throughout, even across long workflows and complex prompts.
  DATA:
    📝 Query Context: User prompt complexity, conversation history, task type classification
    🧠 Reasoning State: Step-by-step chain-of-thought, intermediate conclusions, confidence signals
    🔄 User Feedback: Mid-response corrections, constraint updates, preference signals
    📊 Performance Signals: Token efficiency metrics, output coherence scores, factual accuracy rates
  DECISION_LOGIC: The system generates a **visible reasoning plan** before executing, allowing users to course-correct in real time. Extended thinking balances depth with coherence — the model can reason longer without losing track of earlier context, producing outputs aligned with user intent on the first pass.
  NORTH_STAR: First-Pass Output Accuracy
  METRICS:
    - Output alignment rate | Core
    - Turns-to-completion | Core
    - Reasoning coherence score | Core
    - Response latency | Guardrail
    - Token efficiency | Guardrail
  TRADEOFFS:
    - Depth vs Speed | Extended reasoning produces better outputs but increases response time for complex queries.
    - Transparency vs Simplicity | Visible reasoning plans add control but may overwhelm users who prefer quick answers.
  WARNINGS:
    - Over-Steering | Excessive mid-response changes degrading output quality
    - Context Saturation | Very long reasoning chains losing earlier details
  CALLOUT: GPT-5.4 Thinking in ChatGPT now outlines its approach upfront for complex queries, so users can adjust direction mid-response — arriving at aligned outputs with less back-and-forth than any previous model.


SYSTEM_02:
  NAME: Agentic Coding System
  SUBTITLE: Full-Stack Code Generation & Repository-Scale Debugging
  PROBLEM: Previous coding models excelled at isolated tasks — writing a function, explaining a snippet — but struggled with full-stack generation, large repository debugging, and producing aesthetically polished front-end code. Developers needed multiple tools and extensive iteration to go from idea to working software.
  TAGS: Repository-scale gaps, Front-end quality, Multi-file coherence, Iteration overhead
  STEPS:
    1. Codebase Understanding | Analyze repository structure, dependencies, and patterns across up to 1M tokens of context.
    2. Plan & Generate | Produce multi-file code changes with awareness of architecture, styling conventions, and functional requirements.
    3. Test & Debug | Identify bugs across large codebases, trace root causes, and generate targeted fixes with full dependency awareness.
    4. Ship & Verify | Execute code in hosted shells, validate outputs, and iterate autonomously until the task is verified complete.
  DATA:
    💻 Repository State: File structure, dependency graphs, existing patterns, test suites
    🎯 Task Specification: Feature requirements, bug reports, design references, acceptance criteria
    🔧 Execution Environment: Runtime configurations, shell outputs, error logs, build results
    📈 Quality Signals: Test pass rates, linting results, performance benchmarks, code review patterns
  DECISION_LOGIC: The system operates as a **full-stack coding agent** that can plan multi-file changes, generate production-grade code, execute it in sandboxed environments, and verify correctness — all within a single session. It incorporates GPT-5.3-Codex's frontier coding capabilities with improved reasoning for complex architectural decisions.
  NORTH_STAR: Task Completion Rate (SWE-Bench Pro)
  METRICS:
    - SWE-Bench Pro score | Core
    - Terminal-Bench 2.0 accuracy | Core
    - First-attempt pass rate | Core
    - Code quality score | Guardrail
    - Execution safety | Guardrail
  TRADEOFFS:
    - Autonomy vs Control | Fully autonomous coding speeds delivery but reduces developer oversight on critical changes.
    - Context Window vs Cost | 1M-token context enables repository-scale understanding but increases compute cost for large inputs.
  WARNINGS:
    - Hallucinated Dependencies | Generating imports for packages that don't exist
    - Architecture Drift | Multi-file changes diverging from established patterns
  CALLOUT: On Terminal-Bench 2.0, GPT-5.4 achieves 75.1% — competitive with GPT-5.3-Codex's 77.3% — while adding reasoning, tool use, and computer control that pure coding models lack, making it the most versatile developer tool OpenAI has released.


SYSTEM_03:
  NAME: Computer Use System
  SUBTITLE: Native Desktop & Browser Automation Engine
  PROBLEM: AI agents have been limited to text and API interactions — unable to directly operate the software humans use daily. Tasks requiring navigation across multiple applications, filling forms, clicking buttons, or managing file systems required specialized automation scripts or human intervention.
  TAGS: Application silos, Manual workflows, Automation gaps, Multi-step fragility
  STEPS:
    1. Screen Perception | Capture and interpret high-resolution screenshots with full-fidelity visual understanding up to 10.24M pixels.
    2. Action Planning | Determine the sequence of mouse clicks, keyboard inputs, and navigation steps needed to complete the task.
    3. Execution & Verification | Perform actions across desktop environments, browsers, and applications while monitoring for expected outcomes.
    4. Error Recovery | Detect unexpected states, adjust strategy, and retry with corrected approach — achieving 100% success within three attempts on tested portals.
  DATA:
    🖥️ Screen State: Screenshots at original/high detail, UI element positions, text content, application context
    🎯 Task Definition: User goal, workflow steps, success criteria, application targets
    🖱️ Action History: Previous clicks, keystrokes, navigation paths, outcomes per step
    ⚠️ Error Signals: Unexpected UI states, failed actions, timeout events, validation errors
  DECISION_LOGIC: The system uses **native computer-use capabilities** to control desktops and browsers through screenshots and input commands — without requiring external tools or specialized frameworks. It plans multi-step workflows, executes them across applications, and self-corrects when encountering unexpected states.
  NORTH_STAR: OSWorld-Verified Success Rate
  METRICS:
    - OSWorld-Verified score (75.0%) | Core
    - WebArena-Verified score (67.3%) | Core
    - Multi-step completion rate | Core
    - Action accuracy per step | Guardrail
    - Recovery success rate | Guardrail
  TRADEOFFS:
    - Speed vs Accuracy | Faster screenshot intervals improve throughput but may miss transitional UI states.
    - Autonomy vs Safety | Full desktop control enables powerful automation but requires trust boundaries and permission systems.
  WARNINGS:
    - UI Misinterpretation | Misreading dynamic or overlapping UI elements
    - Irreversible Actions | Executing destructive operations without user confirmation
    - Environment Drift | Application updates changing expected UI layouts
  CALLOUT: On OSWorld-Verified, GPT-5.4 achieves 75.0% — surpassing both human performance (72.4%) and Anthropic's Claude Sonnet 4.6 (72.5%) — making it the first general-purpose model to outperform humans on desktop automation benchmarks.


SYSTEM_04:
  NAME: Tool Orchestration System
  SUBTITLE: Dynamic Tool Search & Multi-Connector Workflow Engine
  PROBLEM: AI agents operating in enterprise environments need access to dozens or hundreds of tools, APIs, and connectors. Loading all tool definitions into context consumes massive token budgets, slows response times, and limits the practical number of tools an agent can use in production.
  TAGS: Token bloat, Tool overload, Connector fragility, Discovery latency
  STEPS:
    1. Intent Classification | Analyze user request to determine which tools and data sources are needed for the task.
    2. Tool Search | Dynamically discover and load relevant tool definitions from large ecosystems — without pre-loading all definitions into context.
    3. Orchestrated Execution | Chain multiple tool calls across MCP servers, APIs, file search, web search, code interpreter, and computer use in coordinated workflows.
    4. Result Synthesis | Aggregate outputs from multiple tools into coherent, formatted deliverables with proper citations and source attribution.
  DATA:
    🔌 Tool Registry: Available MCP servers, API endpoints, connector definitions, capability descriptions
    🎯 Task Requirements: User intent, required data types, output format specifications
    📋 Execution State: Tool call results, intermediate outputs, error responses, retry status
    💰 Efficiency Signals: Token usage per tool call, latency per step, success rates by connector
  DECISION_LOGIC: The system uses **Tool Search** to dynamically discover relevant tools at inference time rather than pre-loading all definitions. In testing across 250 tasks and 36 MCP servers, this reduced token usage by 47% with equal accuracy — making large-scale tool ecosystems practically viable for production agents.
  NORTH_STAR: Toolathlon Benchmark Score
  METRICS:
    - Tool discovery accuracy | Core
    - Token reduction vs static loading | Core
    - Multi-tool workflow completion | Core
    - Latency per orchestrated task | Guardrail
    - False tool invocations | Guardrail
  TRADEOFFS:
    - Dynamic vs Static Loading | Tool Search saves tokens but adds a lookup step that may increase latency for simple single-tool tasks.
    - Breadth vs Depth | Supporting many connectors increases versatility but makes testing and reliability assurance harder.
  WARNINGS:
    - Wrong Tool Selection | Invoking incorrect connector for ambiguous requests
    - Cascading Failures | One failed tool call breaking downstream workflow steps
  CALLOUT: GPT-5.4's Tool Search feature tested across 250 tasks and 36 MCP servers achieved 47% token reduction with no loss in accuracy — enabling production agents to work across FactSet, Moody's, MSCI, S&P Global, and dozens of enterprise connectors simultaneously.


SYSTEM_05:
  NAME: Professional Knowledge Work Engine
  SUBTITLE: Enterprise Document, Spreadsheet & Presentation System
  PROBLEM: AI models have historically produced generic, template-like business documents that required extensive manual refinement. Spreadsheet outputs lacked proper formula structures, presentations had poor visual design, and financial models missed domain conventions — making AI output unfit for direct professional use.
  TAGS: Generic outputs, Formula errors, Poor aesthetics, Domain ignorance, Manual cleanup overhead
  STEPS:
    1. Domain Understanding | Interpret task requirements with awareness of professional conventions — financial modeling standards, presentation aesthetics, document formatting norms.
    2. Structured Generation | Produce spreadsheets with proper formulas and cell references, presentations with strong visual design, and documents with appropriate formatting and citations.
    3. Quality Verification | Self-review outputs for formula accuracy, visual consistency, factual correctness, and adherence to professional standards.
    4. Iterative Refinement | Accept user feedback and refine outputs within the same workflow — adjusting formulas, redesigning slides, or restructuring documents without starting over.
  DATA:
    📊 Task Specification: Document type, industry context, output format, quality standards
    📁 Source Materials: Input data, reference documents, financial statements, research reports
    🎨 Style Signals: Brand guidelines, formatting preferences, visual design conventions
    ✅ Quality Benchmarks: Formula accuracy, citation completeness, visual consistency, domain accuracy
  DECISION_LOGIC: The system produces **professional-grade work products** — spreadsheets, presentations, and documents — that match domain conventions. On investment banking spreadsheet tasks, it scores 87.3% vs 68.4% for GPT-5.2. Human raters preferred its presentations 68% of the time over GPT-5.2 for aesthetics and visual variety.
  NORTH_STAR: Professional Output Acceptance Rate
  METRICS:
    - Spreadsheet modeling benchmark (87.3%) | Core
    - Presentation preference rate (68%) | Core
    - Hallucination reduction (33% fewer false claims) | Core
    - Error rate per response (18% fewer errors) | Guardrail
    - Manual cleanup required | Guardrail
  TRADEOFFS:
    - Quality vs Speed | Maximum quality (xhigh reasoning) produces the best outputs but takes significantly longer to generate.
    - Generality vs Specialization | One model handling all document types trades peak domain depth for breadth of capability.
  WARNINGS:
    - Formula Complexity Limits | Edge cases in deeply nested spreadsheet formulas still requiring manual refinement
    - Format Drift | Generated documents occasionally deviating from preferred layout conventions
  CALLOUT: ChatGPT for Excel — launched alongside GPT-5.4 — embeds AI directly into workbooks. Analysts describe tasks in plain language, and ChatGPT builds live models, traces formula connections across sheets, and explains why outputs change when assumptions shift.


AUTHOR:
  NAME: Ashish Gayakwar
  TITLE: AI PRODUCT LEADER
  LINKEDIN: linkedin.com/in/ashishgayakwar
  INTRO: AI Product Leader working at the intersection of **artificial intelligence** and **real-world product execution** — building and scaling AI-powered products from zero to measurable impact.
  EXPERTISE: AI/ML Product Strategy, LLM Systems, Human-in-the-Loop Design, Retrieval-Augmented Generation, Cross-Functional Leadership, 0→1 Product Builds, Trust & Safety AI, Evaluation Frameworks
  BACKGROUND: I build and scale AI-powered products end-to-end — from identifying high-leverage opportunities through production deployment and measurable business outcomes. I translate complex AI and LLM concepts into clear, actionable product strategies that engineering and business teams can rally around.
```
