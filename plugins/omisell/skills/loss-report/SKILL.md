---
name: loss-report
description: Loss dashboard for the whole business - money lost on returns, failed deliveries, and extra shipping charged (overweight, return shipping), per store and by return reason, compared over the last three 30-day periods. Use when the user says "báo cáo thất thoát", "thất thoát đổi trả", "mất bao nhiêu tiền vì hàng hoàn", "dashboard thất thoát", "phí ship bị thu thêm", "phí hoàn hàng", "giao thất bại mất bao nhiêu", "รายงานความสูญเสีย", "เสียเงินจากการคืนสินค้าเท่าไหร่", "ค่าส่งที่ถูกเรียกเก็บเพิ่ม", "loss report", "return loss dashboard", "how much did returns cost us", "extra shipping fees charged".
---

# Omisell: loss report

Goal: the owner sees how much money returns, failed deliveries and extra shipping fees cost the whole business, which stores and which return reasons drive it, and whether it is getting better or worse over three 30-day periods.

## Steps

Default: three back-to-back 30-day periods ending yesterday in the business country's days (P3 = the last 30 days, P2 = the 30 before, P1 = the 30 before that). Pass each as `period="dd/mm/yyyy - dd/mm/yyyy"`. The user can name another length (at most 92 days a period); keep three periods of equal length.

1. **Stores.** `list_stores` with `is_active=true`, `limit=200`: names and platforms, to label the stores in the answer and to know the store ids if step 3 is needed.
2. **Whole business, one call per period.** `return_loss_report` with `period=…` and `detail="reasons"`, and NO `store_id` / `store_name`. Three calls (P3, P2, P1). Each returns:
   - `stores`: one block per store with anything in the period (`store_id`, `store_name`, `channel`, `currency`, `money_window_days`, `returns`, `failed`, `shipping_fees`); `empty_stores`: how many stores had nothing.
   - `totals`: one block per currency with the same `returns` / `failed` / `shipping_fees` added up and `stores` (how many). Use `totals` for the headline; never add two currencies together.
   - `not_done`: store ids not reached in time.
3. **Stores not reached.** For each id in `not_done`, `return_loss_report` with `store_id=<id>`, the same `period` and `detail="reasons"`, and add its block to that period yourself (money and counts add; work rates out again from the added money). Within the budget do this for P3 first; for the rest, show what you have, name the stores missing from which period, and offer to finish in the next turn.
4. **Older connector.** If the call without a store returns an error (`store_not_found`, or no `stores` / `totals` in the answer), the server reads one store at a time: send P3 first; on this error call `return_loss_report` per active store for P3 only (in `list_stores` order, at most 3 calls), say the totals cover only those stores, name the stores not covered, and offer the rest and the three-period comparison in the next turn.

What the blocks hold:
- `returns.counts`: `claims` (return requests), `disputed`, `won`, `compensated`, `lost`, `pending`, `refunded`, `open`, `unknown`. `returns.money` (text, 2 decimals): `goods` (goods value of the claims), `loss` (money actually lost), `comp` + `comp_won` (compensation received: `comp_won` is for claims the marketplace compensated, `comp` for the others; add both), `fee` (return fees). `loss_rate` = loss ÷ goods whose money is known; `estimate` = the loss including claims whose money is not known yet. Both null while no money is known: show "not known yet", not 0. `returns.excluded`: returns left out (buyer cancelled, ended after a dispute). `returns.reasons`: per group `reason` = `change_mind` (changed mind / wrong order info), `not_as_described`, `damaged`, `missing_or_wrong` (missing, wrong, fake, expired item), `not_received`, `other`, each with its own counts, money and `loss_rate`.
- `failed`: `cases`, `kinds` (`failed_delivery`, `undelivered`, `parcel` = parcel back with no request), `statuses` (`open`, `handled`, `skipped`), `damaged_qty`, `lost_qty`, `value` (goods value). `null` for staff limited to some warehouses (who also see only their warehouses' returns): say failed delivery is hidden for this account.
- `shipping_fees`: charged on top of the normal fee on every order of the period, not only claims. `overweight` and `return`, each with `marketplace`, `refunded` (paid back by the marketplace, return only), `carrier` (Boxme carrier), `total`, `net` (what the shop bears). `overweight.marketplace` exists only for Lazada: null means the marketplace does not send it (never show 0), and in `totals` it covers the Lazada stores only. Then `total`, `refunded`, `net`, `orders` (orders in the period), `settled`, `charged_orders`, `charged_parcels`.

Derived numbers (work them out, label them as such):
- Claim rate = `claims` ÷ `shipping_fees.orders`.
- Win rate = (`won` + `compensated`) ÷ (`won` + `compensated` + `lost`), the disputes already decided; show `pending` (still open) beside it; none decided → say so, not 0%.
- Change vs previous period = (P3 − P2) ÷ P2, only when P2 is above 0.
- Settled share = `settled` ÷ `orders`: below 100% means the marketplace part of the fees can still grow.

## Answer

When the client can make an artifact or page, build the dashboard there; otherwise use the tables below in the reply. Either way the reply starts with the 1-2 sentence summary.

- Summary: money lost on returns in P3 (with the period), its change vs P2, the loss rate, the store and the reason group that lost the most.
- Headline cards (P3, with P2 beside it): money actually lost + estimate; loss rate; return requests + claim rate; win rate; failed deliveries (cases, open, goods value); extra shipping fees the shop bears (`net`, charged orders and parcels).
- Trend: money lost per period per store (bars, P1 → P3).
- Claim outcomes: won, compensated, lost, pending, refunded, open for P3.
- By reason: reason group, claims, money lost, loss rate, sorted by money lost.
- Shipping fees: overweight and return, each marketplace / carrier / refunded / net, per period.
- Per store: store, platform, orders, claims, claim rate, money lost, loss rate, failed cases, shipping `net`, sorted by money lost; top 10 (+N more).
- Under each number its period ("23/11-22/12/2026"). One currency per table; a second currency gets its own rows.
- Notes, short: P3 is not final (compensation and fees can arrive up to `money_window_days` after a refund, carrier fees up to about 8 days after the parcel); warehouse-limited staff see only their warehouses' returns and no failed delivery; stores missing from `not_done`.
- Next: open returns to act on → `/omisell:returns-desk`; dispute a return you disagree with → `/omisell:return-dispute`; carrier fees vs what was charged → `/omisell:carrier-reconciliation`; the store with the worst loss rate → `/omisell:shop-health`.

## Do not

- Do not add return loss, failed-delivery value and shipping fees into one "total loss": on Shopee the return shipping in `shipping_fees` already holds the return fees in `returns.money.fee`, and failed-delivery value is goods value, not money lost. Show the three side by side.
- Do not add money across currencies, and do not average the stores' `loss_rate`: work the rate out again from the added money.
- Do not call `detail="shipping_fees"`: it is for a file export of one store, not for this report.
- Do not loop over every store when the call without a store works: one call per period.

<!-- omisell:house-rules:start (generated by scripts/skills.py sync; edit shared/house-rules.md) -->
## Omisell house rules (apply to every step of this skill)

**Data source.** Every number comes from an Omisell MCP tool call in this conversation. Tools are named here by their bare name (`sales_summary`); the client may show them with a prefix. Never invent an order code, SKU, amount or cause. If no Omisell tool is available at all, say the Omisell connector is not connected and stop.

**One business per answer.** If `list_my_businesses` is available and returns more than one business, ask which one before any other call (show company name + country), then use that `business_id` on every call. Never mix data across businesses. A result `business_required` means you forgot it: ask, do not guess.

**Permissions.** Some calls are refused for this user. Translate, never print the raw error:
- `missing_permission` (read tools, with `required_rules`) or `insufficient_permission` (write proposals, with `required_rule`) → "This needs the <area> permission in Omisell. Ask the shop owner to grant it." Name the area in plain words, not the rule code.
- an owner-only tool refused, or `not_permitted_on_business` → "Only the shop owner can see this." Then use the fallback the skill names, if any.
- a write tool absent from the tool list → "Changing data from Claude is not enabled on this connection. Reconnect the Omisell connector and tick the write permission, or do it in Omisell: <screen>." Still finish the read part.
- a timeout → say that part took too long, offer a narrower period or fewer items, and keep the parts that worked.
Run what you can; one refused tool never ends the whole answer.

**Writes: preview, confirm, check.** Write tools only PROPOSE: they return a preview, a `request_id` and a one-time `confirm_token`. Show the preview (what changes, how many items, anything blocked). Call `confirm_action` only when the user clearly says yes to THAT preview in their latest message. Then call `get_action_status` and report succeeded / failed items. Never confirm on the user's behalf, never reuse an old token, never batch two previews into one yes. Prefer a `dry_run_*` tool first when one exists; when none does, the write tool's own proposal is the preview. If `confirm_action` answers `token_expired` or `invalid_or_used_token`, propose again and show the new preview; `already_handled` means read `get_action_status`; `batch_too_large` means split into batches of at most 200; `write_disabled` means writing is off for this business (say so, point to the Omisell screen); `permission_denied` is the permission refusal above, re-checked at confirm time (if the user is the owner, the connection lacks this write permission: reconnect and tick it); `not_found` means the request is gone: propose again; `audit_unavailable` means nothing was changed: say it did not start and offer to propose again later; `dispatch_failed` means it most likely did not start: ask the user to check the Omisell screen before proposing again, so the change is never applied twice. A status reply where you expected a preview means the same change was already proposed or done: report that status, do not confirm.

**Time and money.** Tools speak unix seconds. Show dates in the business country's time zone (VN, TH: UTC+7; PH: UTC+8) as dd/mm/yyyy. Money stays in the store's own currency with its symbol. Every number carries its period ("7 days to 05/11/2026"). When the user gives no period, use the skill's default (the last 7 days unless the skill says otherwise) and say so; do not ask first. Respect each tool's longest window (often 31 or 90 days): split or shorten, and say which.

**Language.** Reply in the user's language (Vietnamese, Thai or English), including table headers. When the user has written nothing to go by (only a slash command), use the business country's language: VN → Vietnamese, TH → Thai, otherwise English. The country comes from `list_my_businesses`; when that tool is absent, read it once per conversation from `store_detail` (any store id from `list_stores` with `limit` 1) or `pickup_address_detail` (any id from `list_pickup_addresses` with `limit` 1); list rows carry no country. With no source at all, use the user's interface language if known, else English. Take status names from the tools' `label`, never from a code. Labels and `note` texts come in the Omisell account's language, which can differ from the reply language: translate them into the reply language (e.g. "On processing" → "Đang diễn ra", "Upcoming" → "Sắp diễn ra"). When a tool returns a bare status code with no label, use the name the skill gives for it; if the skill gives none, describe the state in words instead of printing the number.

**Answer shape.**
1. One or two sentences that answer the question.
2. The numbers: a short table or list, top items only (say how many more).
3. What to do next: one to three concrete actions, plus the Omisell skill that does it (`/omisell:<skill>`).

**Privacy and internals.** Never show customer phone numbers, addresses or emails unless the user asked about one specific order. Never show table names, SQL, internal ids, tool names or JSON. (A `/omisell:<skill>` next-step suggestion is not a tool name; keep it.) Order codes, tracking codes and SKUs are fine.

**Budget.** At most about 6 tool calls per turn. Prefer one aggregate tool over a loop of per-item calls. If the question needs more, answer the core first and offer the rest.
<!-- omisell:house-rules:end -->
