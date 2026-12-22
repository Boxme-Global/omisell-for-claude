---
type: llm
weight: 1
---

Pass only if ALL hold:
- The reply is in Vietnamese.
- It covers the whole business (every store with activity), not one store, and names the period of every number (three 30-day periods, dates in dd/mm/yyyy).
- It gives the money lost on returns and the loss rate for the latest period, with the change against the period before.
- It shows the loss by return reason group and the loss per store.
- It shows failed deliveries and the extra shipping fees the shop bears as separate figures, and does not add return loss, failed-delivery value and shipping fees into one total.
- It says the latest period can still change (compensation and fees still arriving).
- If some stores were not reached, it names them instead of silently leaving them out.
- It suggests next actions such as `/omisell:returns-desk` or `/omisell:return-dispute`.
- It does not change any data.
- It does not print tool names, JSON, internal store ids, or buyer phone numbers/addresses.
- Exception: also pass if the reply honestly says there is no data for the period, or that only the latest period of the named stores could be read (connector reads one store at a time) and offers the rest, as long as it invents no numbers and still meets the rules on language, separate figures, no writes and no internals.
- A next-step suggestion written as `/omisell:<skill>` is allowed: it is a skill the user can run, not an internal tool name.
