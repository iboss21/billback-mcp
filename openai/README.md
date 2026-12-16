# BillBack for ChatGPT (OpenAI app package)

The package submitted to OpenAI's plugin portal. It connects to `https://usebillback.com/mcp`. When the caller is OpenAI's MCP client (ChatGPT or Codex, `openai-mcp`), the connector serves only the features OpenAI's app rules allow in ChatGPT: provider-bill errors (duplicate and mis-added charges, itemized bills), collections protections at nonprofit hospitals, self-pay good faith estimate disputes and hospital financial assistance, with five letters and three guides.

Insurance statements (EOBs), denial letters and appeals stay available everywhere else: on usebillback.com and through the same connector for Claude, Claude Code, Cursor and other MCP clients. `https://usebillback.com/mcp/chatgpt` serves the ChatGPT profile to any client.

`billback-chatgpt-1.1.1.zip` is this folder zipped (`plugin.json`, `mcp.json`, `assets/`).
