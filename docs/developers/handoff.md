# Continue in a coding agent

Choose **Copy handoff** on a saved proposal. Review the prompt and paste it into your coding assistant. It contains references to your project and proposal. Your assistant needs access to both VibeScroll and the repository to verify the plan.

## Decide how far to go

From a proposal, the agent checks the repository and writes a plan for review. From a plan with agreed steps, the prompt requests implementation in your checkout. Review the prompt before sending. Publishing and deployment remain separate decisions. Copying alone starts no paid generation.

1. Check for an existing [VibeScroll MCP](https://scroll.companynerve.com/docs/mcp) connection. If disconnected, use [OAuth setup](https://scroll.companynerve.com/connect). Keep credentials out of chat.
2. Use `get_handoff` with the exact profile, proposal and version. Check current status, the repository, its revision, discussion and any existing plan. Ask for clarification if the scope has changed.
3. Compare `project_memory` to the checkout. Preserve founder priorities. Use `sync_project_context` for approved revisions. The Projects page also supports refreshing from GitHub and restoring a previous summary.
4. Save an external plan or report with `record_project_work`. Include the exact project version, proposal ID and version where applicable, plus the retained source versions and insight IDs that influenced the work. Use a stable key. Check existing records before repeating an uncertain write.
5. For work that began in chat, cite the posts you actually used. Do not count simple views. Report observed checks and limitations separately from expected benefit.

A decision to accept, reject or defer an idea is separate from changing the code. Record an existing solution as **Already solved**. For applied work, distinguish what changed, which checks passed and what shipped. Include the observed before and after results and their limitations before reporting measured benefit. VibeScroll attributes reports to the person or assistant that submitted them. It cannot verify the claims independently.

## Check an exact version

These are synthetic requests. Replace every ID and version with the values from your workspace and the copied handoff. A different project revision or proposal version requires a new review.

1. Confirm the workspace with `get_profile({"detail":"summary"})`, then list its projects with `get_profile({"profileId":"workspace","detail":"summary"})`.
2. Read `get_handoff({"profileId":"workspace","proposalId":"proposal","version":1})`. Check that it is current. Compare its project and any external plan with the checkout and your agreement.
3. Before saving, read `project_memory({"profileId":"workspace","projectId":"project"})`. Its version becomes `expectedVersion` below. The proposal has its own `proposalVersion`.

This example records a plan for review. Choose a new key for each distinct write. After a lost reply check project memory and the handoff first. Keep the same key and payload for an exact retry.

```json
{
  "name": "record_project_work",
  "arguments": {
    "profileId": "workspace",
    "projectId": "project",
    "expectedVersion": 4,
    "proposalId": "proposal",
    "proposalVersion": 1,
    "kind": "plan",
    "key": "example-plan-1",
    "summary": "Delay the first page in a test. Check that the library shows loading until the last page confirms there are no matches.",
    "sources": [
      {
        "sourceId": "post",
        "analysisVersionId": "analysis",
        "insightIds": ["insight"]
      }
    ]
  }
}
```

## If a tool is missing

Refresh discovery on the existing connection and check a new session. Compare your client's tools and scopes with the [server reference](https://scroll.companynerve.com/docs/mcp/tools). Handoff reads require `context:read` and `knowledge:read`. Recording work requires `context:read`, `suggestions:draft` and workspace permission. Keep the same grant. Only an authentication challenge calls for sign-in.

For review on an older client, use `get_project_proposal({"profileId":"workspace","proposalId":"proposal"})` and `get_proposal_discussion({"profileId":"workspace","proposalId":"proposal"})`. Confirm both versions against the copied prompt. These reads cannot verify a separate external plan. If the current handoff is unavailable, stop before implementation. If reporting is unavailable, keep the unsaved result in chat or use **Record outcome** in Projects.

## Configure the workflow

Use `workspace_overview` for project model preferences, automatic draft usage and limits. Use `update_workspace` for requested changes within the granted permissions. Access increases require the website. Host schedules can use the same tools. Keep schedules in your own assistant. VibeScroll handles shared post extraction and analysis. You can reason about private projects in your chat and save the result without a hosted rewrite.

The website offers [model estimates](https://scroll.companynerve.com/project-models.html) for hosted project work. Automatic drafts are optional and have a monthly limit. Older issue activity remains historical. New handoffs do not create issues or pull requests in VibeScroll.

[Read the current guide on VibeScroll](https://scroll.companynerve.com/docs/workflows/handoff)
