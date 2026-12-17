# Contribute to the docs

Use the [public integrations repository](https://github.com/StefanDG1/vibescroll-integrations) to propose corrections to these guides, plugin setup or examples.

## Suggest a change

1. Check the [tool reference](https://scroll.companynerve.com/docs/mcp/tools) and the tools available in your connected host.
2. Describe the affected page, the step you tried and what you expected. Include the host and version when relevant.
3. Use a synthetic example. Remove credentials, private links, personal identifiers and customer content before sharing.
4. Open an issue or propose a documentation edit. For security reports, use [private support](https://scroll.companynerve.com/contact).

Maintainers regenerate the public reference from tool discovery and check requests against the current schemas before publishing. The hosted implementation stays private.

## Write safe examples

Start with a read-only request such as "Find my saved insights about retries; do not start analysis or spend credits." Use returned IDs for dependent operations. A synthetic ID illustrates a shape; it is not runnable account data.

Write complete example calls as inline code with a tool name and a JSON argument object in parentheses. For longer examples use a fenced JSON object with `name` and `arguments`. The guidance tests compare these requests with discovery and use a fake backend to check scope denials. Use synthetic serializer fixtures for exact output examples. Until an example is checked against a serializer, label it schematic and avoid presenting it as an exact contract. Include pending, stale and unknown outcomes where they affect recovery. Never test discovery by starting a paid job or publishing a sample issue.

## Review public claims

Keep infrastructure cost separate from model generation, quotes separate from holds, and holds separate from final charges. Record host-specific acceptance in [Host support](https://scroll.companynerve.com/docs/mcp/host-support). Additional suggestions in the owner review remain later work unless separately approved.

[Read the current guide on VibeScroll](https://scroll.companynerve.com/docs/contributing)
