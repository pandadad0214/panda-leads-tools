**Install** from [PyPI](https://pypi.org/project/panda-leads-tools/) (needs [uv](https://docs.astral.sh/uv/) and a free [Apify token](https://console.apify.com/settings/integrations)):

```bash
uvx panda-leads-tools@{{VERSION}}
```

- **Cursor / Claude / VS Code:** command `uvx`, args `["panda-leads-tools"]`, env `APIFY_TOKEN`.
- Official MCP Registry name: `io.github.pandadad0214/panda-leads-tools`.

### Changed
- Syncs the leads domain with panda-federation-tools 1.9.3 (48 tools across four focused servers). This server has 16 tools, including `dataset_merge_dedupe`.
- Requires `panda-federation-tools>=1.8.0,<2`.

Full docs: [README](https://github.com/pandadad0214/panda-leads-tools#readme).
