# Memory.fit MCP

[![Listed on Best MCP](https://bestmcp.it/badge/listed.svg?theme=mono)](https://bestmcp.it/?utm_source=badge&utm_medium=site&utm_campaign=badge)

<img src="assets/logo.png" alt="Memory.fit" width="96" align="right">

**Memory.fit** keeps your training, sleep, recovery and fuel in one place for the AI you already use. Your AI reads workouts from your watch and apps, sleep and HRV, and what you ate, then writes your week back: sessions, daily targets and meal plans, which show in the [Memory.fit app](https://memory.fit/app) on iPhone and Android.

This repository holds only the connection settings for Memory.fit MCP, a hosted server. There is nothing to run or build.

- **Address:** `https://api.memory.fit/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 with dynamic client registration. Your AI opens the Memory.fit sign-in page; you choose what it may do. No key needed. AIs without sign-in can use a personal key from the app (Settings › AI agents › Use a key instead), sent as `Authorization: Bearer mem_pat_…`.
- **Needs:** a Memory.fit account, set up in the app first.

## Connect

| App | How |
|---|---|
| Claude | Settings › Connectors › Add custom connector, paste the address |
| ChatGPT | Settings › Apps and connectors › Create, paste the address |
| Grok, Grok Bot | Connectors › New connector › Custom, paste the address |
| Cursor | Install this plugin, or add `mcp.json` from this repo to `~/.cursor/mcp.json` |
| Claude Code | `claude mcp add --transport http memory-fit https://api.memory.fit/mcp` |
| Codex | `codex mcp add memory-fit --url https://api.memory.fit/mcp` |
| Gemini CLI | `gemini extensions install https://github.com/Fun-Management-SRL/memory-fit-mcp` |
| Cline | MCP Servers › Remote Servers: name `memory-fit`, URL `https://api.memory.fit/mcp`, transport Streamable HTTP (or the JSON below) |
| Hermes Agent | Add the server with `auth: oauth`, or use the key package in [`hermes-plugin/`](hermes-plugin/) |
| Anything else | Any MCP client: the address above, then sign in |

Step-by-step pages for each AI: [memory.fit/ai-coaches](https://memory.fit/ai-coaches).

### Cline, or any client with a JSON settings file

```json
{
  "mcpServers": {
    "memory-fit": {
      "type": "streamableHttp",
      "url": "https://api.memory.fit/mcp",
      "disabled": false
    }
  }
}
```

The first call opens the Memory.fit sign-in (OAuth 2.1). A client without OAuth can use a personal key from the app (Settings › AI agents › Use a key instead) as a header:

```json
"headers": { "Authorization": "Bearer mem_pat_..." }
```

## What your AI can do

- Read: workouts (Garmin, Wahoo, COROS, Polar, Suunto, Apple Health, Health Connect and more), sleep, HRV and resting heart rate, body composition, what you ate and drank, your races and goals.
- Write, with your permission: training sessions (sent to your watch), daily targets, meal plans, logged meals, notes for your other AIs.
- Check in: `get_updates` returns only what arrived since it last looked.

Memory.fit recommends nothing itself: the plans are your AI's, the data is yours. It is not medical advice.

## Supported devices and apps

Each device page explains what your AI can read and do with it, compares the other MCP options, and links the setup for each AI.

| Device or app | Step by step setup |
|---|---|
| [Garmin MCP server](https://memory.fit/mcp/garmin) | [Claude](https://memory.fit/mcp/garmin/claude) · [ChatGPT](https://memory.fit/mcp/garmin/chatgpt) · [Grok Bot](https://memory.fit/mcp/garmin/grok-bot) |
| [Strava MCP server](https://memory.fit/mcp/strava) | see the device page |
| [COROS MCP server](https://memory.fit/mcp/coros) | [Claude](https://memory.fit/mcp/coros/claude) · [ChatGPT](https://memory.fit/mcp/coros/chatgpt) · [Grok Bot](https://memory.fit/mcp/coros/grok-bot) |
| [WHOOP MCP server](https://memory.fit/mcp/whoop) | [Claude](https://memory.fit/mcp/whoop/claude) · [ChatGPT](https://memory.fit/mcp/whoop/chatgpt) · [Grok Bot](https://memory.fit/mcp/whoop/grok-bot) |
| [Oura MCP server](https://memory.fit/mcp/oura) | [Claude](https://memory.fit/mcp/oura/claude) · [ChatGPT](https://memory.fit/mcp/oura/chatgpt) · [Grok Bot](https://memory.fit/mcp/oura/grok-bot) |
| [Apple Health MCP server](https://memory.fit/mcp/apple-health) | [Claude](https://memory.fit/mcp/apple-health/claude) · [ChatGPT](https://memory.fit/mcp/apple-health/chatgpt) · [Grok Bot](https://memory.fit/mcp/apple-health/grok-bot) |
| [intervals.icu MCP server](https://memory.fit/mcp/intervals-icu) | [Claude](https://memory.fit/mcp/intervals-icu/claude) · [ChatGPT](https://memory.fit/mcp/intervals-icu/chatgpt) · [Grok Bot](https://memory.fit/mcp/intervals-icu/grok-bot) |
| [TrainingPeaks MCP server](https://memory.fit/mcp/trainingpeaks) | [Claude](https://memory.fit/mcp/trainingpeaks/claude) · [ChatGPT](https://memory.fit/mcp/trainingpeaks/chatgpt) · [Grok Bot](https://memory.fit/mcp/trainingpeaks/grok-bot) |
| [Suunto MCP server](https://memory.fit/mcp/suunto) | [Claude](https://memory.fit/mcp/suunto/claude) · [ChatGPT](https://memory.fit/mcp/suunto/chatgpt) · [Grok Bot](https://memory.fit/mcp/suunto/grok-bot) |
| [Wahoo MCP server](https://memory.fit/mcp/wahoo) | [Claude](https://memory.fit/mcp/wahoo/claude) · [ChatGPT](https://memory.fit/mcp/wahoo/chatgpt) · [Grok Bot](https://memory.fit/mcp/wahoo/grok-bot) |
| [Polar MCP server](https://memory.fit/mcp/polar) | [Claude](https://memory.fit/mcp/polar/claude) · [ChatGPT](https://memory.fit/mcp/polar/chatgpt) · [Grok Bot](https://memory.fit/mcp/polar/grok-bot) |
| [Withings MCP server](https://memory.fit/mcp/withings) | [Claude](https://memory.fit/mcp/withings/claude) · [ChatGPT](https://memory.fit/mcp/withings/chatgpt) · [Grok Bot](https://memory.fit/mcp/withings/grok-bot) |
| [Hevy MCP server](https://memory.fit/mcp/hevy) | [Claude](https://memory.fit/mcp/hevy/claude) · [ChatGPT](https://memory.fit/mcp/hevy/chatgpt) · [Grok Bot](https://memory.fit/mcp/hevy/grok-bot) |
| [Lyfta MCP server](https://memory.fit/mcp/lyfta) | [Claude](https://memory.fit/mcp/lyfta/claude) · [ChatGPT](https://memory.fit/mcp/lyfta/chatgpt) · [Grok Bot](https://memory.fit/mcp/lyfta/grok-bot) |
| [Zwift MCP server](https://memory.fit/mcp/zwift) | [Claude](https://memory.fit/mcp/zwift/claude) · [ChatGPT](https://memory.fit/mcp/zwift/chatgpt) · [Grok Bot](https://memory.fit/mcp/zwift/grok-bot) |
| [Concept2 MCP server](https://memory.fit/mcp/concept2) | [Claude](https://memory.fit/mcp/concept2/claude) · [ChatGPT](https://memory.fit/mcp/concept2/chatgpt) · [Grok Bot](https://memory.fit/mcp/concept2/grok-bot) |
| [TrainerRoad MCP server](https://memory.fit/mcp/trainerroad) | [Claude](https://memory.fit/mcp/trainerroad/claude) · [ChatGPT](https://memory.fit/mcp/trainerroad/chatgpt) · [Grok Bot](https://memory.fit/mcp/trainerroad/grok-bot) |
| [Samsung Health MCP server](https://memory.fit/mcp/samsung-health) | [Claude](https://memory.fit/mcp/samsung-health/claude) · [ChatGPT](https://memory.fit/mcp/samsung-health/chatgpt) · [Grok Bot](https://memory.fit/mcp/samsung-health/grok-bot) |
| [Health Connect MCP server](https://memory.fit/mcp/health-connect) | [Claude](https://memory.fit/mcp/health-connect/claude) · [ChatGPT](https://memory.fit/mcp/health-connect/chatgpt) · [Grok Bot](https://memory.fit/mcp/health-connect/grok-bot) |
| [Apple Watch MCP server](https://memory.fit/mcp/apple-watch) | [Claude](https://memory.fit/mcp/apple-watch/claude) · [ChatGPT](https://memory.fit/mcp/apple-watch/chatgpt) · [Grok Bot](https://memory.fit/mcp/apple-watch/grok-bot) |
| [Runna MCP server](https://memory.fit/mcp/runna) | see the device page |
| [Peloton MCP server](https://memory.fit/mcp/peloton) | see the device page |
| [Final Surge MCP server](https://memory.fit/mcp/final-surge) | [Claude](https://memory.fit/mcp/final-surge/claude) · [ChatGPT](https://memory.fit/mcp/final-surge/chatgpt) · [Grok Bot](https://memory.fit/mcp/final-surge/grok-bot) |
| [ROUVY MCP server](https://memory.fit/mcp/rouvy) | see the device page |
| [MyWhoosh MCP server](https://memory.fit/mcp/mywhoosh) | see the device page |
| [Hammerhead MCP server](https://memory.fit/mcp/hammerhead) | [Claude](https://memory.fit/mcp/hammerhead/claude) · [ChatGPT](https://memory.fit/mcp/hammerhead/chatgpt) · [Grok Bot](https://memory.fit/mcp/hammerhead/grok-bot) |
| [Bryton MCP server](https://memory.fit/mcp/bryton) | see the device page |
| [Stryd MCP server](https://memory.fit/mcp/stryd) | see the device page |
| [Strong MCP server](https://memory.fit/mcp/strong) | see the device page |
| [Fitbod MCP server](https://memory.fit/mcp/fitbod) | see the device page |
| [Zepp (Amazfit) MCP server](https://memory.fit/mcp/zepp) | [Claude](https://memory.fit/mcp/zepp/claude) · [ChatGPT](https://memory.fit/mcp/zepp/chatgpt) · [Grok Bot](https://memory.fit/mcp/zepp/grok-bot) |
| [Huawei Health MCP server](https://memory.fit/mcp/huawei-health) | [Claude](https://memory.fit/mcp/huawei-health/claude) · [ChatGPT](https://memory.fit/mcp/huawei-health/chatgpt) · [Grok Bot](https://memory.fit/mcp/huawei-health/grok-bot) |
| [Xiaomi Mi Fitness MCP server](https://memory.fit/mcp/xiaomi-mi-fitness) | see the device page |
| [Fitbit MCP server](https://memory.fit/mcp/fitbit) | [Claude](https://memory.fit/mcp/fitbit/claude) · [ChatGPT](https://memory.fit/mcp/fitbit/chatgpt) · [Grok Bot](https://memory.fit/mcp/fitbit/grok-bot) |
| [Ultrahuman MCP server](https://memory.fit/mcp/ultrahuman) | [Claude](https://memory.fit/mcp/ultrahuman/claude) · [ChatGPT](https://memory.fit/mcp/ultrahuman/chatgpt) · [Grok Bot](https://memory.fit/mcp/ultrahuman/grok-bot) |
| [Eight Sleep MCP server](https://memory.fit/mcp/eight-sleep) | see the device page |
| [Renpho MCP server](https://memory.fit/mcp/renpho) | see the device page |
| [Hume MCP server](https://memory.fit/mcp/hume) | see the device page |
| [MyFitnessPal MCP server](https://memory.fit/mcp/myfitnesspal) | see the device page |
| [Cronometer MCP server](https://memory.fit/mcp/cronometer) | see the device page |
| [MacroFactor MCP server](https://memory.fit/mcp/macrofactor) | see the device page |
| [Lose It! MCP server](https://memory.fit/mcp/lose-it) | see the device page |
| [YAZIO MCP server](https://memory.fit/mcp/yazio) | see the device page |
| [Lifesum MCP server](https://memory.fit/mcp/lifesum) | see the device page |
| [FatSecret MCP server](https://memory.fit/mcp/fatsecret) | see the device page |
| [Carb Manager MCP server](https://memory.fit/mcp/carb-manager) | see the device page |
| [Clue MCP server](https://memory.fit/mcp/clue) | see the device page |
| [Flo MCP server](https://memory.fit/mcp/flo) | see the device page |
| [Natural Cycles MCP server](https://memory.fit/mcp/natural-cycles) | see the device page |

All of them use the same address, `https://api.memory.fit/mcp`. The full list: https://memory.fit/mcp

## Links

- Website: https://memory.fit
- Privacy: https://memory.fit/privacy
- Terms: https://memory.fit/terms
- Support: support@memory.fit
- Glama: https://glama.ai/mcp/servers/Fun-Management-SRL/memory-fit-mcp
- Glama connector: https://glama.ai/mcp/connectors/fit.memory/memory-fit

[![Memory.fit MCP server on Glama](https://glama.ai/mcp/servers/Fun-Management-SRL/memory-fit-mcp/badges/score.svg)](https://glama.ai/mcp/servers/Fun-Management-SRL/memory-fit-mcp)
[![Memory.fit MCP connector](https://glama.ai/mcp/connectors/fit.memory/memory-fit/badges/score.svg)](https://glama.ai/mcp/connectors/fit.memory/memory-fit)

The connection settings in this repository are MIT licensed. Memory.fit, the server and the app are not.
