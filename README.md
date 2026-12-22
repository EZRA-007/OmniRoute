# EZRA OmniRoute

Unofficial Claude Code plugin for [OmniRoute](https://github.com/ChrisCompton/omniroute).

Install Node.js and an OmniRoute CLI that supports --mcp. Start the gateway. Both node and omniroute must be on PATH.

In Add marketplace enter EZRA-007/OmniRoute and click Sync. Install omniroute from ezra-tools. Restart Claude Code and try /mcp and /omniroute:status.

Defaults to http://localhost:20128. Set OMNIROUTE_BASE_URL and OMNIROUTE_API_KEY locally if needed. Never commit keys. Review tool permissions for paid requests or gateway changes. This adds tools and leaves Claude's main model unchanged.
