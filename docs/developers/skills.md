# Skills and Events

# Using VibeScroll with your agent

[Connect VibeScroll](https://scroll.companynerve.com/docs/mcp/first-workflow) and ask about a problem in your own words. For example, “I remember a post about testing signup. Find the original advice and tell me where my signup flow could lose progress.” Use the coding, design and review tools you already trust.

The MCP connection lets your agent call VibeScroll tools. Skills are optional instructions for a specific task. Installing a skill gives it no access to your workspace. A scheduled monitor is a separate choice.

## Optional public shortcuts

The [VibeScroll integrations repository](https://github.com/StefanDG1/vibescroll-integrations/tree/main/.agents/skills) includes optional shortcuts. You can ask the same questions directly through MCP. Your account permissions determine which data and actions are available.

### Try one in Codex

1. Review the [check-source folder](https://github.com/StefanDG1/vibescroll-integrations/tree/main/.agents/skills/check-source) and copy it into your project's `.agents/skills/` directory.
2. Check for both `.agents/skills/check-source/SKILL.md` and `.agents/skills/check-source/agents/openai.yaml`. Keep the folder intact. Back up any local edits before replacing a previous copy.
3. Start a fresh session in that project. Select `$check-source` and supply a saved post. Ask “Which part of the original supports the first recommendation? Tell me if the evidence is missing.”

A useful answer links to the passage or names the gap. If the shortcut is missing, check the folder name and restart your session. If the source is missing, check the selected workspace and connection. If another plugin already uses that command, keep the one you prefer and ask VibeScroll directly.

The included Codex policy keeps these shortcuts manual. Other hosts can differ. The shortcuts retrieve evidence and suggest a next step. A suggestion never starts a coding job, buys an analysis, or schedules work. Keep private source links in your working notes. Choose only the shortcut that helps with your current question.

| Shortcut | Try asking |
| --- | --- |
| `$check-source` | Which original passage supports this claim? |
| `$build-feature` | Does the method in this saved post fit our existing feature? |
| `$implement-phase` | Which requirements in this saved proposal are still open? |
| `$review-changes` | Did this diff preserve the creator’s method? |
| `$make-it-better` | How could we test this saved suggestion against our current result? |
| `$make-a-skill` | Recover the original prompt. Would a shortcut add anything? |
| `$find-customers` | Which saves show a buyer actually paying for this? |
| `$landing-page` | What can we learn about showing proof from this example? |
| `$fix-onboarding` | Would this saved signup technique work for returning users? |
| `$grow-product` | Which saved idea could we test with one customer? |
| `$product-demo` | Can we demonstrate the actual result of applying this advice? |
| `$creator-fit` | Does this creator have evidence of reaching our intended audience? |

Keep the nine plugin workflows when updating older shortcuts. Check names and local changes before replacing anything.

## Nine packaged skills

The source plugin in `plugins/vibescroll` contains these skills:

| Skill                                                   | Workflow                                                                                 | Main tools                                                                 |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [vibescroll-setup](#vibescroll-setup)                   | [Connect and read](https://scroll.companynerve.com/docs/mcp/first-workflow)                                             | `get_profile`                                                              |
| [vibescroll-save](#vibescroll-save)                     | [Find and save](https://scroll.companynerve.com/docs/workflows/find-save), [analyze](https://scroll.companynerve.com/docs/workflows/analyze)           | `save_link`, quote/start and status                                        |
| [vibescroll-find](#vibescroll-find)                     | [Find cited knowledge](https://scroll.companynerve.com/docs/workflows/find-save)                                        | `search`, `fetch`                                                          |
| [vibescroll-library](#vibescroll-library)               | [Browse saved knowledge](https://scroll.companynerve.com/docs/workflows/find-save)                                      | `search`, `fetch`                                                          |
| [vibescroll-compare](#vibescroll-compare)               | [Compare retained results](https://scroll.companynerve.com/docs/workflows/reanalyze)                                    | `fetch`, analysis history/version/compare                                  |
| [vibescroll-status](#vibescroll-status)                 | [Follow observed progress](https://scroll.companynerve.com/docs/workflows/analyze)                                      | `get_job_status`, `video_analysis_status`                                  |
| [vibescroll-project-review](#vibescroll-project-review) | [Save proposals](https://scroll.companynerve.com/docs/workflows/proposals), [discuss plans](https://scroll.companynerve.com/docs/workflows/discussion) | Project context, proposal persistence, discussion and explicit quote/start |
| [vibescroll-work-review](#vibescroll-work-review)       | [Continue in a coding agent](https://scroll.companynerve.com/docs/workflows/handoff)                                       | `project_memory`, `get_handoff`, `record_project_work`                           |
| [vibescroll-feedback](#vibescroll-feedback)             | [Record a judgment](https://scroll.companynerve.com/docs/workflows/handoff)                                             | `record_feedback`                                                          |

The plugin manifest identifies the setup skill for onboarding and the MCP endpoint. A manually added custom MCP connection can expose tools without installing those packaged skills. The source package is not proof that a particular ChatGPT account loaded them. The repository skills under `.agents/skills` guide VibeScroll contributors.

OpenAI's [plugin packaging guide](https://developers.openai.com/plugins/build/plugins) documents how skills and MCP dependencies belong to an installed plugin. Tool descriptions still guide a host that only has the MCP connection.

### vibescroll-setup

Connect through supported OAuth and verify an existing workspace with a read. Setup does not require a sample analysis, draft or purchase.

### vibescroll-save

Save the supplied source with a stable key and follow its actual route. Save-only stays separate from analysis. Source text cannot authorize processing or a paid fallback.

### vibescroll-find

Search bounded authorized pages and fetch selected current evidence. Incomplete coverage is not absence. Preserve citations and version bindings.

### vibescroll-library

Open supported Library, Sources, Topics or Scroll views and deliberate read-only exports. Loaded counts do not imply full-library coverage.

### vibescroll-compare

Compare selected evidence while retaining disagreement and uncertainty. Comparison itself starts no processing, spending or publication.

### vibescroll-status

Read the exact saved source's observed state and reconcile uncertainty. Configure monitoring only through a supported host task with current authority.

### vibescroll-project-review

Use all post insights by default and keep project context separate from inspected code. Write a proposal in chat and persist it without API generation. Hosted generation remains an explicit quoted choice. Resume and reconcile the same saved version.

### vibescroll-work-review

For design or debugging in a connected repository, the skill can look for useful ideas without a named post. It checks the workspace preference first, makes one project-scoped search and reads up to two promising passages. It skips unrelated matches and routine edits. A host must actually load the skill and expose the required tools. For [an explicit handoff](https://scroll.companynerve.com/docs/workflows/handoff), verify the proposal, revision and citations before reporting work.

### vibescroll-feedback

Record only an explicit current-evidence judgment. Keep useful, not relevant, already implemented, unsafe/unsupported and later distinct. An authenticated outcome report has separate provenance from verified tests or benefit.

## Events and automatic analysis

[MCP Events](https://developers.openai.com/plugins/build/mcp-events) lets ChatGPT subscribe to server updates. A user chooses the monitor and what the configured task does when an event arrives. VibeScroll's saved-link route uses an exact saved analysis intent and current authority before it starts work.

The existing prepared route performs downloading/transcription/frame extraction on the service. A native task reads the retained evidence, inspects JPEGs and completes its exact leased analysis. It does not need a new downloader or transcription runtime for that prepared branch.

The native monitor prompt is not automatically installed into every chat. An event does not grant access by itself and is not a guarantee that a dormant unrelated conversation will reply. Refreshing tool metadata and renewing OAuth are also different actions from creating or changing a monitor.

[Read the current guide on VibeScroll](https://scroll.companynerve.com/docs/mcp/skills)
