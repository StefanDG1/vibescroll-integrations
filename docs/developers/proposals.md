# Apply insights to a project

Turn a saved post's insights into a private project proposal, then resume that same proposal from another chat or the website.

## Read the full post context

1. Find the intended project through `get_profile` and read the saved analysis.
2. Call `get_project_application_context` with the exact source, project and intended analysis version.
3. Use all returned post insights by default, up to twenty. Pass a narrower insight selection only when the user requests it.
4. Keep its context hash, version, insight IDs and repository references for the save.

A project profile is not inspected repository code. Inspect separately authorized code before making code-specific implementation claims. Keep no-fit, already implemented, unsupported, needs-context and deferred judgments visible.

If analysis is still pending, follow the existing [analysis state](https://scroll.companynerve.com/docs/workflows/analyze). A ready shared result needs no repeated model job. If project access or retained evidence is unavailable, resolve that exact limitation before saving a claimed evidence-backed plan.

## Combine sources when they change the decision

Start with the problem and a connected project. Check existing proposals, the checkout and the original passages. Two posts repeating the same claim may share one source. If a second post adds no independent support, conflict or useful alternative, leave it out.

Keep the primary context. If your client exposes `related` on `save_project_proposal`, include up to three other posts. For each, use its exact `sourceId`, `analysisVersionId`, one to five `insightIds`, a role of `support`, `conflict` or `alternative`, and a reason. Explain which assumption fits the code. Read the proposal back and check the bindings. A discussion note alone cannot attach a structured citation.

## Write in chat and save

Ask: "Discuss a plan here using this post's full insights. Save the agreed proposal without starting an API generation job."

Use your host's reasoning to write the proposal. Persist it with `save_project_proposal`, using `expectedVersion=0` for creation and one stable key. The server supplies citations. Saving supplied text starts no paid generation, issue publication or coding.

The visible result is a durable proposal ID and review URL. `draft_project_suggestion` remains a separate route for an exact existing server evaluation; do not invent evaluation IDs for a chat-written plan.

## Resume and revise

Find the proposal with `list_project_proposals`, following its cursor even across empty filtered pages. Open the selected ID with `get_project_proposal`.

Before editing, read its current version, review state and context. Keep the source, project, analysis and insight binding. Save with the current expected version and review plus a new key for that intentional edit. If the response is unknown, retry identical content with the same key. If it is stale, reconcile the newer record before saving.

Use [discussion](https://scroll.companynerve.com/docs/workflows/discussion) to keep feedback with the proposal or [continue in a coding agent](https://scroll.companynerve.com/docs/workflows/handoff) at either stage.

## Compare two posts in a project

Open **Combine two saved posts** in the project. Search by problem, check existing proposals and open each original. Choose the specific insight from each analysis. Explain how the second insight supports, conflicts with or offers an alternative to the first. Record one change and a way to test it. Saving this draft starts no paid analysis.

For hosts that advertise `related` on `save_project_proposal`, supply up to three distinct additional posts. Each needs its source ID, exact analysis version, one to five insight IDs, role (`support`, `conflict` or `alternative`) and reason. A discussion link alone does not bind evidence. Existing proposals keep their original bindings across edits. A change to a related post requires review, and loss of access prevents reading the combined proposal.

## Report what happened

Open **Record outcome** and select only the insights that influenced your decision. Report a decision, application, test, shipment or measured benefit separately. Include the observed comparison and limitations for a measured benefit. Reports remain private and the service does not independently verify them. Find recent reports under **Outcomes** or **Ideas and outcomes** in the project. You can turn one report into a private preference for future automatic drafts and correct or remove it in **Project memory**. No preference is inferred from reading, popularity or acceptance alone.

[Read the current guide on VibeScroll](https://scroll.companynerve.com/docs/workflows/proposals)
