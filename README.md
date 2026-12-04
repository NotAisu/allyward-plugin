# Allyward plugin for Claude Code

Checks HTML, React, Vue, Svelte, Angular and Astro code against WCAG 2.2 AA with Allyward's deterministic Check and a
verified fix loop. The plugin adds the Allyward MCP server (`npx -y allyward@1.4.0 mcp`) and the `allyward` and
`allyward-browser-audit` Skills. The Check runs on your machine; your code is not sent anywhere.

```
/plugin install allyward --marketplace NotAisu/allyward-plugin
```

This repository is a copy of the plugin in [NotAisu/allyward](https://github.com/NotAisu/allyward), written by each
release. Report issues and send changes there. Website: https://notaisu.github.io/allyward/
