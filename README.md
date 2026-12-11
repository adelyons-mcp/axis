# aXis: Gemini CLI extension

Ask about your training and physique: workouts, lifts over time, body-fat and measurement trends, symmetry, food totals.

Ask Gemini CLI about your own [aXis](https://mcp.adelyons.com/axis) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/axis
```

## Connect

1. In the aXis app, open **Profile → Connect an AI assistant** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth axis`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `period_summary`, `exercise_history`, `list_workouts`, `body_trend`, `symmetry_report`, `food_summary`, `log_food`, `log_body_measurement`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/axis/mcp`.
Step-by-step setup: https://mcp.adelyons.com/axis#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
