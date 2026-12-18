# AI Usage Status Bar

AI usage for Codex, Claude, Copilot, and Gemini is shown in the VS Code status bar, with a sidebar panel for detailed usage and provider controls.

## Features

- Status bar usage summary for:
  - Codex
  - Claude
  - Copilot
  - Gemini
- Sidebar panel:
  - provider visibility toggle
  - Gemini model-group toggle (`Pro`, `Flash`, `Flash Lite`)
  - full refresh / per-provider refresh
- Fixed auto refresh: every 60 seconds
- Output channel: `AI Usage`

## Screenshots

### Panel - Show Providers

Controls which providers are shown in the status bar and panel.

![Show Providers](images/show-providers.png)

### Panel - Usages

Shows per-provider usage cards and reset timing.

![Usages](images/usage.png)

### Panel - Show Providers (Gemini)

Controls Gemini model-group visibility (`Pro`, `Flash`, `Flash Lite`).

![Show Providers Gemini](images/show-providers-gemini.png)

### Panel - Languages

Sidebar language selector.

![Languages](images/language.png)

### Status Bar

Compact provider usage summary.

![Status Bar](images/statusbar.png)

### Tooltip

Detailed usage information on hover.

![Tooltip](images/tooltip.png)

## Settings

- `aiUsage.language`
- `codexUsage.enabled`
- `codexUsage.source` (`auto | command | sessionLog`)
- `codexUsage.command`
- `codexUsage.commandTimeoutMs`
- `codexUsage.sessionsRoot`
- `claudeUsage.enabled`
- `claudeUsage.sessionsRoot`
- `claudeUsage.command`
- `claudeUsage.commandTimeoutMs`
- `copilotUsage.enabled`
- `copilotUsage.command`
- `copilotUsage.commandTimeoutMs`
- `geminiUsage.enabled`
- `geminiUsage.showPro`
- `geminiUsage.showFlash`
- `geminiUsage.showFlashLite`

## License

[MIT](./LICENSE)

## Support

If you like what I do, you can buy me a coffee*:

<p align="center">
  <a href="https://ko-fi.com/knutwurst"><img src="https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-on%20Ko--fi-00BFA5?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support me on Ko-fi" height="56"></a>
</p>

<sub>*It doesn't have to be a big donation. A few cents show me who uses the tool and cares about where it goes next. That keeps me motivated, and I know I'm not coding for the bin ;)</sub>
