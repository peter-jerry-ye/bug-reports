# Bug Reports

These are small reproductions I shared with upstream maintainers. Each branch
preserves the project and dependencies as reported. The `main` branch is just
this index.

| Upstream project | Issue status | What to reproduce | Branch |
| --- | --- | --- | --- |
| Sphinx Design | [![Sphinx Design #234](https://img.shields.io/github/issues/detail/state/executablebooks/sphinx-design/234)](https://github.com/executablebooks/sphinx-design/issues/234) | Translation extraction skips table cells inside a tab. | [sphinx-design-234](https://github.com/peter-jerry-ye/bug-reports/tree/sphinx-design-234) |
| MCP Python SDK | [![MCP Python SDK #192](https://img.shields.io/github/issues/detail/state/modelcontextprotocol/python-sdk/192)](https://github.com/modelcontextprotocol/python-sdk/issues/192) | The client hangs after a log notification or a response with a string ID. | [mcp-python-sdk-192](https://github.com/peter-jerry-ye/bug-reports/tree/mcp-python-sdk-192) |

After cloning, run `git switch <branch>` and follow the reproduction steps
in the linked issue. The examples target the versions used in the reports,
not necessarily the latest releases.
