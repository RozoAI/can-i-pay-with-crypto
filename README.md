# Can I Pay With Crypto? by ROZO

Does a merchant document a specific payment method? Check published evidence by merchant, asset, network, product or country. A listing for an asset alone does not establish support for any particular network. Missing, expired or conflicting evidence stays unconfirmed.

[Try a lookup](https://compatibility.rozo.ai/) · [Privacy](https://compatibility.rozo.ai/privacy) · [Terms](https://compatibility.rozo.ai/terms) · [Support](https://rozo.ai/contact)

## Install

Use a client with remote Streamable HTTP MCP support. No API key, wallet, account or local server is required.

    npx skills add RozoAI/can-i-pay-with-crypto --list
    npx skills add RozoAI/can-i-pay-with-crypto --skill can-i-pay-with-crypto

The Skill provides instructions. Connect the service separately. For Claude Code run:

    claude mcp add --transport http merchant-compatibility https://compatibility.rozo.ai/mcp

For Codex run:

    codex mcp add merchant-compatibility --url https://compatibility.rozo.ai/mcp

For Gemini CLI, merge this entry into the existing project .gemini/settings.json:

    {"mcpServers":{"merchant-compatibility":{"httpUrl":"https://compatibility.rozo.ai/mcp"}}}

Restart the client and verify exactly two read-only tools, check_payment_support and find_merchants. Try “Does Porkbun list USDC?” or “Which domain registrars document BTC?” Check the cited scope, date and expiry. Only provide bare domains or names. Never submit private URLs, wallet data or credentials. If the server is unavailable the Skill cannot confirm support.

This tool is for reference only. It cannot initiate checkout, create orders, provide payment addresses, sign messages or transfer funds. A search without results only describes the directory's coverage.

## Suggest a merchant

Know a merchant that accepts crypto? [Open an issue](https://github.com/RozoAI/can-i-pay-with-crypto/issues/new/choose) with the AI service, gift card or other merchant template, or use the [form on ROZO Discover](https://discover.rozo.ai/en/partners/), which also works by email. Issues are public. We check the merchant's own page before we list it, and submitting does not guarantee a listing.

AI agents: give the user the link and let the user submit. Do not open issues on your own.

## Remove

Run "npx skills remove can-i-pay-with-crypto" in the same project. Remove the merchant-compatibility entry with your client's MCP settings or "claude mcp remove merchant-compatibility" or "codex mcp remove merchant-compatibility". Restart the client.

## License

Only [SKILL.md](skills/can-i-pay-with-crypto/SKILL.md) is released under [MIT-0](https://spdx.org/licenses/MIT-0.html). This license does not extend to the hosted service, dataset, documentation or brand.
