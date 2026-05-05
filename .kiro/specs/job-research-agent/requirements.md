# Requirements Document

## Introduction

A Jupyter notebook-based LLM agent that performs structured web research on a company where the user is applying for a job. The agent accepts the user's resume and a job description as inputs, then conducts research in two sequential phases: a general phase covering company news, history, and performance, and a contextual phase targeting information relevant to the specific role and the user's qualifications. Rather than producing a lengthy report, the agent surfaces key findings and then enters an interactive follow-up loop where the user can direct deeper investigation. The implementation follows the style of `4_lab4.ipynb`, using the OpenAI Agents SDK with structured Pydantic outputs, async/await patterns, and support for a dry-run mode to avoid incurring tool-call costs during development and testing.

## Glossary

- **Agent**: An `agents.Agent` instance from the OpenAI Agents SDK that uses tools and produces structured or free-form output.
- **Job_Research_Agent**: The top-level orchestrating agent that coordinates the two research phases and the interactive follow-up.
- **Planner_Agent**: An Agent responsible for generating a list of `SearchItem` objects for a given research phase.
- **Search_Agent**: An Agent that executes a single web search using `WebSearchTool` and returns a concise summary.
- **Synthesis_Agent**: An Agent that consolidates raw search summaries into structured `ResearchFindings`.
- **Follow_Up_Agent**: An Agent that handles a single user follow-up question by planning and executing additional targeted searches.
- **WebSearchTool**: The hosted tool from the OpenAI Agents SDK used to perform live web searches.
- **SearchItem**: A Pydantic model representing one planned search, containing a `query` string and a `reason` string.
- **SearchPlan**: A Pydantic model containing a list of `SearchItem` objects produced by the Planner_Agent.
- **ResearchFindings**: A Pydantic model containing `key_findings` (list of strings), `company_snapshot` (short string), and `follow_up_suggestions` (list of strings).
- **Dry-Run Mode**: An execution mode in which all agent orchestration logic runs but no actual `WebSearchTool` calls are made; mock summaries are returned instead.
- **Search_Depth**: An integer parameter that caps the total number of `SearchItem` objects executed across both research phases.
- **General_Phase**: The first research phase, focused on company news, history, culture, and financial performance.
- **Contextual_Phase**: The second research phase, focused on the specific role, team, required skills, and alignment with the user's resume.
- **Resume**: A plain-text string provided by the user summarising their professional background.
- **Job_Description**: A plain-text string provided by the user describing the target role and company.

## Requirements

### Requirement 1: Accept Resume and Job Description as Inputs

**User Story:** As a job applicant, I want to provide my resume and the job description to the agent, so that the research is personalised to my application.

#### Acceptance Criteria

1. THE Job_Research_Agent SHALL accept a `resume` string parameter and a `job_description` string parameter as its primary inputs.
2. WHEN either `resume` or `job_description` is an empty string, THE Job_Research_Agent SHALL raise a `ValueError` with a descriptive message before initiating any research phase.
3. THE Job_Research_Agent SHALL extract the company name from the `job_description` and use it as the primary subject of all web searches.

---

### Requirement 2: Two-Phase Research Planning

**User Story:** As a job applicant, I want the agent to research the company in two structured phases, so that I receive both broad context and role-specific insights.

#### Acceptance Criteria

1. THE Planner_Agent SHALL produce a `SearchPlan` for the General_Phase containing searches focused on company news, history, culture, and financial performance.
2. THE Planner_Agent SHALL produce a `SearchPlan` for the Contextual_Phase containing searches focused on the specific role, required skills, team structure, and alignment with the provided `resume`.
3. WHEN planning the Contextual_Phase, THE Planner_Agent SHALL incorporate keywords and skills extracted from both the `job_description` and the `resume`.
4. THE Job_Research_Agent SHALL complete the General_Phase before initiating the Contextual_Phase.

---

### Requirement 3: Configurable Search Depth

**User Story:** As a developer, I want to limit the number of web searches performed, so that I can control API costs during testing and production runs.

#### Acceptance Criteria

1. THE Job_Research_Agent SHALL accept a `max_searches` integer parameter with a default value of 6.
2. WHEN the total number of planned `SearchItem` objects across both phases exceeds `max_searches`, THE Job_Research_Agent SHALL truncate the combined list to `max_searches` items before executing any searches, prioritising General_Phase items first.
3. WHEN `max_searches` is set to 0, THE Job_Research_Agent SHALL skip all search execution and return empty search results to the Synthesis_Agent.

---

### Requirement 4: Dry-Run / Mock Mode

**User Story:** As a developer, I want to run the full orchestration logic without making real web search calls, so that I can test and iterate on the code without incurring API costs.

#### Acceptance Criteria

1. THE Job_Research_Agent SHALL accept a `dry_run` boolean parameter with a default value of `False`.
2. WHILE `dry_run` is `True`, THE Search_Agent SHALL return a mock summary string instead of invoking `WebSearchTool`.
3. WHILE `dry_run` is `True`, THE Job_Research_Agent SHALL execute all planning, orchestration, synthesis, and display logic as if real searches had been performed.
4. WHILE `dry_run` is `True`, THE Job_Research_Agent SHALL print a visible `[DRY RUN]` prefix on each mocked search result to distinguish it from live output.

---

### Requirement 5: Parallel Search Execution

**User Story:** As a job applicant, I want searches within each phase to run concurrently, so that the total research time is minimised.

#### Acceptance Criteria

1. WHEN executing searches within a single phase, THE Job_Research_Agent SHALL dispatch all `SearchItem` tasks concurrently using `asyncio.gather`.
2. THE Job_Research_Agent SHALL await all concurrent search tasks before passing results to the Synthesis_Agent.

---

### Requirement 6: Key Findings Synthesis

**User Story:** As a job applicant, I want the agent to surface concise key findings rather than a lengthy report, so that I can quickly absorb the most important information.

#### Acceptance Criteria

1. THE Synthesis_Agent SHALL produce a `ResearchFindings` structured output containing a `key_findings` list of no more than 8 bullet-point strings.
2. THE Synthesis_Agent SHALL populate the `company_snapshot` field with a single sentence (no more than 30 words) summarising the company.
3. THE Synthesis_Agent SHALL populate `follow_up_suggestions` with 3 to 5 suggested topics the user may want to explore further.
4. THE Job_Research_Agent SHALL display `key_findings` and `company_snapshot` using `IPython.display.Markdown` before prompting the user for follow-up input.

---

### Requirement 7: Interactive Follow-Up Loop

**User Story:** As a job applicant, I want to ask follow-up questions after seeing the key findings, so that I can drill into topics most relevant to my interview preparation.

#### Acceptance Criteria

1. WHEN `ResearchFindings` have been displayed, THE Job_Research_Agent SHALL prompt the user to select a follow-up topic or type a custom question.
2. WHEN the user provides a follow-up question, THE Follow_Up_Agent SHALL plan and execute up to `max_searches` additional searches focused on that question.
3. WHEN the user types `"done"` or `"exit"`, THE Job_Research_Agent SHALL end the interactive loop and display a closing summary.
4. THE Job_Research_Agent SHALL continue the interactive loop until the user explicitly exits.

---

### Requirement 8: Tracing and Progress Feedback

**User Story:** As a developer, I want all agent runs to be wrapped in a trace context and to see progress messages during execution, so that I can monitor and debug the agent's behaviour.

#### Acceptance Criteria

1. THE Job_Research_Agent SHALL wrap the entire research workflow in a `trace()` context manager using a unique ID generated by `gen_trace_id()`.
2. THE Job_Research_Agent SHALL print a progress message before each major step: input validation, General_Phase planning, General_Phase searching, Contextual_Phase planning, Contextual_Phase searching, and synthesis.
3. WHEN a search is executed, THE Job_Research_Agent SHALL print the search query and its phase label (e.g., `[General] Searching: <query>`).

---

### Requirement 9: Notebook Structure and Code Style

**User Story:** As a developer, I want the notebook to follow the same structure and conventions as `4_lab4.ipynb`, so that it is consistent with the existing codebase and easy to extend.

#### Acceptance Criteria

1. THE notebook SHALL organise code into separate cells for: imports and environment setup, constants and configuration, Pydantic model definitions, agent definitions, helper async functions, and execution cells.
2. THE notebook SHALL use `dotenv.load_dotenv(override=True)` to load environment variables.
3. THE notebook SHALL define all structured output types as Pydantic `BaseModel` subclasses with `Field` descriptions.
4. THE notebook SHALL use `ModelSettings(tool_choice="required")` for the Search_Agent to ensure `WebSearchTool` is always invoked.
5. THE notebook SHALL use `async`/`await` and `asyncio` throughout all agent invocation functions.
