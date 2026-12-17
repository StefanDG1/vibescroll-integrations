# VibeScroll integrations

Ask your coding agent to find a saved idea, check the source and see how it applies to your project.

## Connect an agent

1. Open the [connection guide](https://scroll.companynerve.com/connect). If your host accepts a remote MCP endpoint, use `https://scroll.companynerve.com/mcp` over Streamable HTTP.
2. Sign in through the host's OAuth flow and select the workspace you want to share.
3. Try a read-only request such as “Find what I saved about signup friction and show the original passage. Don’t start a new analysis.”

Review [host support](https://scroll.companynerve.com/docs/mcp/host-support) and [tool permissions](https://scroll.companynerve.com/docs/mcp/tools). If the connection already works, keep it.

## Choose a workflow

| Resource | What it provides |
| --- | --- |
| [Developer guides](docs/developers) | Connect, search, inspect results and hand off work |
| [Plugin package](plugins/vibescroll) | MCP configuration and nine workflow skills for compatible hosts |
| [Antigravity package](packages/antigravity-plugin) | Server configuration and an integration skill |
| [Optional shortcuts](.agents/skills) | Twelve individual Codex skills. Copy only the folders you want using the [installation guide](docs/developers/skills.md). |
| [Synthetic results](docs/developers/examples.json) | Example output shapes without live credentials or records |
| [Library regression test](examples/library-back.md) | How to check the first frame after Back |

## Support

[Report an issue](https://github.com/StefanDG1/vibescroll-integrations/issues/new/choose) with a synthetic example. For account problems or suspected vulnerabilities, [contact us privately](SECURITY.md).

## License

The integration code, skills, guides and examples here use the [MIT license](LICENSE). VibeScroll names and marks identify the product. The hosted application is proprietary. An integration grants no access to accounts, paid processing or other people's data. Previously distributed MIT releases retain their original terms.
