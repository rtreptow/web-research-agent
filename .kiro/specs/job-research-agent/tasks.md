# Implementation Plan: Job Research Agent

## Overview

Build a Jupyter notebook (`job_research_agent.ipynb`) that implements a two-phase LLM-powered job research agent using the OpenAI Agents SDK. The notebook follows the structure and conventions of `4_lab4.ipynb`, using Pydantic structured outputs, async/await patterns, parallel search execution with `asyncio.gather`, dry-run/mock mode, and an interactive follow-up loop.

## Tasks

- [ ] 1. Set up notebook structure, imports, and environment
  - Create `job_research_agent.ipynb` with the standard cell layout matching `4_lab4.ipynb`
  - Cell 1 (Markdown): Title and overview of the Job Research Agent
  - Cell 2 (Code): Imports — `Agent`, `WebSearchTool`, `trace`, `Runner`, `gen_trace_id`, `ModelSettings` from `agents`; `BaseModel`, `Field` from `pydantic`; `load_dotenv` from `dotenv`; `asyncio`; `os`; `IPython.display.display`, `Markdown`
  - Cell 3 (Code): `load_dotenv(override=True)`
  - Cell 4 (Code): Constants — `MAX_SEARCHES = 6`, `DRY_RUN = False`, `MOCK_SUMMARY` placeholder string
  - _Requirements: 9.1, 9.2, 9.5_

- [ ] 2. Define Pydantic models
  - [ ] 2.1 Implement `SearchItem` and `SearchPlan` models
    - `SearchItem(BaseModel)`: `query: str = Field(...)`, `reason: str = Field(...)`
    - `SearchPlan(BaseModel)`: `searches: list[SearchItem] = Field(...)`
    - _Requirements: 9.3_

  - [ ] 2.2 Implement `ResearchFindings` model
    - `ResearchFindings(BaseModel)`: `key_findings: list[str] = Field(...)`, `company_snapshot: str = Field(...)`, `follow_up_suggestions: list[str] = Field(...)`
    - Add `Field` descriptions matching the constraints in requirements 6.1–6.3 (max 8 findings, ≤30-word snapshot, 3–5 suggestions)
    - _Requirements: 6.1, 6.2, 6.3, 9.3_

- [ ] 3. Define agents
  - [ ] 3.1 Implement `planner_agent`
    - Instructions: given a research phase description, produce `SearchPlan` with the requested number of searches
    - `output_type=SearchPlan`, `model="gpt-4o-mini"`
    - _Requirements: 2.1, 2.2, 2.3_

  - [ ] 3.2 Implement `search_agent`
    - Instructions: given a search term and reason, search the web and return a concise 2–3 paragraph summary under 300 words
    - `tools=[WebSearchTool(search_context_size="low")]`, `model="gpt-4o-mini"`, `model_settings=ModelSettings(tool_choice="required")`
    - _Requirements: 9.4_

  - [ ] 3.3 Implement `synthesis_agent`
    - Instructions: consolidate raw search summaries into structured `ResearchFindings`; enforce key_findings ≤ 8 items, company_snapshot ≤ 30 words, follow_up_suggestions 3–5 items
    - `output_type=ResearchFindings`, `model="gpt-4o-mini"`
    - _Requirements: 6.1, 6.2, 6.3_

  - [ ] 3.4 Implement `follow_up_agent`
    - Instructions: given a follow-up question and prior findings context, plan and execute targeted searches to answer the question
    - Reuse `planner_agent` and `search_agent` internally via helper functions
    - _Requirements: 7.2_

- [ ] 4. Implement input validation and company name extraction
  - [ ] 4.1 Write `validate_inputs(resume, job_description)` function
    - Raise `ValueError` with descriptive message if either argument is an empty string
    - _Requirements: 1.1, 1.2_

  - [ ] 4.2 Write `extract_company_name(job_description)` async function
    - Use a lightweight agent call (or regex heuristic) to extract the company name from `job_description`
    - Return the company name string used as the primary search subject
    - _Requirements: 1.3_

- [ ] 5. Implement search planning and execution helpers
  - [ ] 5.1 Write `plan_searches(phase_description, num_searches)` async function
    - Call `Runner.run(planner_agent, ...)` with the phase description and desired count
    - Print progress message: `"Planning <phase> searches..."`
    - Return `SearchPlan`
    - _Requirements: 2.1, 2.2, 2.3, 8.2_

  - [ ] 5.2 Write `execute_search(item, phase_label, dry_run)` async function
    - If `dry_run=True`: print `[DRY RUN] [<phase_label>] Searching: <query>` and return `MOCK_SUMMARY`
    - If `dry_run=False`: print `[<phase_label>] Searching: <query>` and call `Runner.run(search_agent, ...)`
    - Return the summary string
    - _Requirements: 4.2, 4.4, 8.3_

  - [ ] 5.3 Write `perform_searches(search_plan, phase_label, dry_run)` async function
    - Dispatch all `SearchItem` tasks concurrently with `asyncio.gather`
    - Await all tasks before returning results list
    - Print `"Finished <phase_label> searching"`
    - _Requirements: 5.1, 5.2_

  - [ ]* 5.4 Write unit tests for `validate_inputs`
    - Test empty resume raises `ValueError`
    - Test empty job_description raises `ValueError`
    - Test valid inputs pass without error
    - _Requirements: 1.2_

- [ ] 6. Implement search depth (max_searches) truncation
  - [ ] 6.1 Write `apply_search_depth(general_plan, contextual_plan, max_searches)` function
    - Combine general and contextual `SearchItem` lists
    - If total > `max_searches`, truncate to `max_searches` items, prioritising general phase items first
    - If `max_searches == 0`, return empty lists for both phases
    - Return `(truncated_general_items, truncated_contextual_items)`
    - _Requirements: 3.1, 3.2, 3.3_

  - [ ]* 6.2 Write unit tests for `apply_search_depth`
    - Test truncation when combined count exceeds `max_searches`
    - Test general phase items are prioritised
    - Test `max_searches=0` returns empty lists
    - Test no truncation when combined count ≤ `max_searches`
    - _Requirements: 3.2, 3.3_

- [ ] 7. Checkpoint — core helpers complete
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 8. Implement synthesis and display
  - [ ] 8.1 Write `synthesize_findings(query_context, all_summaries)` async function
    - Build input string from original query context and all search summaries
    - Call `Runner.run(synthesis_agent, ...)` and return `ResearchFindings`
    - Print `"Synthesizing findings..."`
    - _Requirements: 6.1, 6.2, 6.3, 8.2_

  - [ ] 8.2 Write `display_findings(findings)` function
    - Format `company_snapshot` and `key_findings` as Markdown
    - Format `follow_up_suggestions` as a numbered list
    - Call `display(Markdown(...))` to render in the notebook
    - _Requirements: 6.4_

- [ ] 9. Implement interactive follow-up loop
  - [ ] 9.1 Write `run_follow_up_loop(findings, resume, job_description, max_searches, dry_run)` async function
    - Display `follow_up_suggestions` as selectable options
    - Prompt user with `input()` for a follow-up question or `"done"`/`"exit"`
    - On valid question: call `plan_searches`, `apply_search_depth`, `perform_searches`, `synthesize_findings`, `display_findings`
    - On `"done"` or `"exit"`: print closing summary and break loop
    - Loop continues until explicit exit
    - _Requirements: 7.1, 7.2, 7.3, 7.4_

- [ ] 10. Implement main orchestration function
  - [ ] 10.1 Write `run_job_research(resume, job_description, max_searches, dry_run)` async function
    - Call `validate_inputs`; print `"Validating inputs..."`
    - Generate trace ID with `gen_trace_id()` and wrap entire workflow in `trace(...)`
    - Call `extract_company_name`; print `"Researching company: <name>"`
    - Plan General_Phase searches; print `"Planning General Phase searches..."`
    - Plan Contextual_Phase searches; print `"Planning Contextual Phase searches..."`
    - Call `apply_search_depth` to enforce `max_searches`
    - Execute General_Phase searches with `perform_searches(..., phase_label="General", ...)`
    - Execute Contextual_Phase searches with `perform_searches(..., phase_label="Contextual", ...)`
    - Call `synthesize_findings` with combined summaries
    - Call `display_findings`
    - Call `run_follow_up_loop`
    - _Requirements: 1.1, 1.2, 1.3, 2.4, 3.1, 3.2, 3.3, 4.3, 5.1, 5.2, 8.1, 8.2_

- [ ] 11. Add execution cell and notebook wiring
  - Add a final notebook cell that calls `run_job_research` with sample `resume` and `job_description` strings, `max_searches=6`, `dry_run=True`
  - Add a Markdown cell above the execution cell explaining how to switch to live mode (`dry_run=False`) and adjust `max_searches`
  - Add a Markdown cell at the end pointing to `https://platform.openai.com/traces` for trace inspection
  - _Requirements: 4.1, 4.3, 8.1, 9.1_

- [ ] 12. Final checkpoint — end-to-end dry-run validation
  - Run the notebook in dry-run mode (`dry_run=True`) and verify:
    - `[DRY RUN]` prefix appears on all mocked search outputs
    - `ResearchFindings` is displayed with `key_findings`, `company_snapshot`, and `follow_up_suggestions`
    - Follow-up loop prompts correctly and exits on `"done"`
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- All agent invocations use `async`/`await` — the notebook must be run in an async-capable kernel (Jupyter supports top-level `await`)
- `dry_run=True` is the safe default for the execution cell to avoid unexpected API charges
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation before proceeding to the next phase
