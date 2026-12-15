<p align="center"><img src="https://raw.githubusercontent.com/toolcloud-app/.github/main/assets/logo.png" alt="Tool Cloud" width="96"></p>

<h1 align="center">Tool Cloud</h1>

<p align="center">Free online converter and editor for images, video, audio, vectors and text, right in your browser.</p>

<p align="center"><a href="https://tool-cloud.com">Website</a> · <a href="https://www.tool-cloud.com/docs/">API docs</a> · <a href="mailto:support@tool-cloud.com">support@tool-cloud.com</a></p>

- Convert, compress and trim images, video, audio, vectors and text files
- Works in the browser, nothing to install
- Free credits every day

## For developers

Run all 160+ tools from your code or your AI assistant. Create an API key under **Settings → API keys** on [tool-cloud.com](https://www.tool-cloud.com/settings/).

| | Install | Links |
|---|---|---|
| **REST API** | `curl https://www.tool-cloud.com/api/v1/tools` | [Documentation](https://www.tool-cloud.com/docs/) · [OpenAPI spec](https://www.tool-cloud.com/api/v1/openapi.json) |
| **Python SDK + CLI** | `pip install toolcloud` | [PyPI](https://pypi.org/project/toolcloud/) · [GitHub](https://github.com/toolcloud-app/toolcloud-python) |
| **JavaScript SDK** | `npm install @toolcloud/sdk` | [npm](https://www.npmjs.com/package/@toolcloud/sdk) · [GitHub](https://github.com/toolcloud-app/toolcloud-js) |
| **MCP server (local)** | `uvx toolcloud-mcp` | [PyPI](https://pypi.org/project/toolcloud-mcp/) · [GitHub](https://github.com/toolcloud-app/toolcloud-mcp) |
| **MCP server (hosted)** | `https://mcp.tool-cloud.com` | [Setup guide](https://mcp.tool-cloud.com/setup/) |

The Python package also installs the `toolcloud` command-line tool:

```bash
pip install toolcloud
toolcloud run resize photo.jpg -p width=800 -o out/
```

Tool Cloud is made by [Kewlify](https://github.com/kewlify).
