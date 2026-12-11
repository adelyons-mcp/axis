# aXis

The `axis` MCP server (https://mcp.adelyons.com/axis/mcp) reads the user's own aXis data, read-only:
Ask about your training and physique: workouts, lifts over time, body-fat and measurement trends, symmetry, food totals.
Use its tools (`period_summary`, `exercise_history`, `list_workouts`, `body_trend`, `symmetry_report`, `food_summary`, `log_food`, `log_body_measurement`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the aXis app (Profile → Connect an AI assistant). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/axis.
