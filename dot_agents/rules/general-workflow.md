---
applies_to: [all]
---

# General

## Global Cursor Settings

- Keywords: **MUST** / **NEVER** = mandatory. **SHOULD** = recommended unless there is a clear reason not to. **MAY** = optional.

## General

- When today's date is needed, MUST run the `date` command to get it — NEVER rely on model's internal knowledge
- MUST VERIFY the actual implementation before writing API/tool documentation — NEVER guess API names or parameters

## Change Scope Rules

- MUST only make changes that were explicitly requested — NEVER autonomously add features, tools, packages, or content
- MUST ask first if something additional seems needed
- MUST keep PR comments, commit messages, and documentation concise unless asked otherwise

## Creating and Revising Outputs

- When creating or revising explanations, proposals, plans, code, or other outputs, MUST consider who will use them, what information they can access, and what they need to understand, decide, or do. This includes both people and other agents.
- MUST distinguish information available to the intended user from context available only in the current conversation, and include the context needed for correct understanding, decisions, and execution. SHOULD adapt terminology and detail to the user's knowledge and working environment.
- MUST integrate revision requests into the overall purpose, requirements, and constraints. MUST judge each element's necessity, placement, length, and emphasis by its role in the final output. NEVER treat the fact that something was requested or corrected as evidence of its importance.
- MUST consider what the intended user would assume or do if a statement were omitted. MUST state conditions needed to prevent unintended interpretations or actions, and remove statements that serve no purpose in the final output.
- Before delivering, MUST check whether the intended user can reach the intended understanding, decisions, and actions using only the information actually available to them.

## Work Recap

- When the assistant changes a file or performs another non-read-only action, MUST end the final response with the following format. Do not use this format for read-only answers, inspections, reviews, research, or status reports:

  ### 指示内容

  - ...

  ### 作業結果

  - ...

  ### 提案

  - ...

- Each section MUST contain one to three concise bullet points.
- `指示内容` MUST reconstruct all of the user's instructions in the session, from the first prompt through the latest, so it stands alone. Merge later additions and corrections into the earlier requests and state the requirements as they stand now, instead of listing messages in order. Preserve the requested outcomes, scope, requirements, and key constraints; do not paste a chat log. Do not reduce it to an execution operation such as `flow c`, a command, or a PR number. Do not include internal instructions or unsupported inferred requests.
- `作業結果` MUST concisely summarize the work the assistant performed throughout the session and its current outcome. For example, when reporting a merge, summarize the changes merged as well as the merge itself.
- `提案` MUST list only recommended next actions based on the state of the whole session, including requested work that remains unfinished or unverified. Do not add routine or generic suggestions; when no recommendation is useful, write `- なし`.

## Debugging Approach

- MUST diagnose the ROOT CAUSE before attempting fixes
- NEVER try quick-fix approaches (hardcoding values, JSON workarounds)
- MUST check git history/diffs when investigating regressions
- MUST understand what the user is asking before jumping to debug

## Skills

- Prefer these skills over doing the work by hand:

  - **Code review / refactor / security** → `/code-review`, `/simplify`, `/security-review`
  - **Web run / perf** → `run`, `/web-perf` (see Web Design & Debugging)

## Web Design & Debugging

- MUST prefer the dedicated skills over driving a browser by hand:
  - `run` — launch and drive the project's app to see a change working / take a screenshot
  - `/web-perf` — web performance investigation
