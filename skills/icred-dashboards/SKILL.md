---
name: icred-dashboards
description: Use when the user asks for iCred operational numbers — production, average ticket, insurance penetration, active partners or sellers, approval and pending times, users and assignments, portability defense or attack — or when an iCred connector tool refuses a call, answers with fewer tools than expected, or returns a number whose date basis is unclear.
---

# iCred dashboards

The iCred connector reads operational dashboards. It is read-only, it answers about what already
happened, and the server says so in its own instructions: no tool decides, recommends, approves or
denies credit.

Twelve tools, all aggregates — counts, sums, rates, averages — plus labels such as bank trading
name, partner name and manager name. No tool returns personal data of a borrower. Pick the tool
from `references/tools.md`, which also carries each tool's period argument, its date axis and its
filters. When the words in an answer need meaning — what a status label is, what a metric
measures, what a filter token selects — read `references/domain.md`.

## Every answer declares what it covered. Read that first

Every successful answer has a `coverage` block beside `data`. Read it before you state a number:

- `coverage.period.axes` — **which date the period filtered by**, per field. The same record has
  several dates (created, disbursed, requested, answered, settled), and the number changes with the
  choice. Name the axis when you give the number: "R$ X disbursed between 1 and 30 November", not
  "R$ X in November".
- `coverage.narrowedBy` — the optional filters that were actually applied.
- `coverage.population` — what was counted, which is usually narrower than the question.
- `coverage.datesNotFilterable` — dates this tool cannot filter by. If the user asked by one of
  them, say the tool cannot answer that question instead of answering a different one.
- `coverage.notCovered` — what the answer does not say. **A dimension that is absent is not a zero
  and not an absence of data.** Report it as not covered.

When one tool declares two axes, the fields under each axis are different populations. Do not add
them, and do not divide one by the other.

## Tool visibility and permission are two different things, in both directions

The tool list is filtered per account, and the filter fails open — a missing claim or an
unreachable source shows every tool. So:

- **A tool missing from your list does not mean it does not exist.** It means it is not visible to
  this account. Say that, name what the tool would answer, and say that visibility follows the
  account's iCred access. Never tell the user the capability does not exist, and never say iCred
  has no such dashboard.
- **A tool present in your list does not mean this account may use it.** Permission is decided when
  the call runs. If the call is refused for access, explain the scope to the user and stop. Do not
  rephrase the question, do not shorten the period, and do not try a neighbouring tool to get the
  same number another way.

## Refusals

Caps are 200 elements per list and 100 KB per answer, and the allowance is 20 calls per minute and
300 per hour. Over any of those the connector refuses instead of silently truncating, so a refusal
is never a zero. `references/refusals.md` maps each code to the one right action — waiting and
retrying for a rate limit, narrowing the question for a cap, explaining scope for an access refusal.

## Never

- Never decide, recommend, approve or deny credit, for a person, a partner or a portfolio, even
  when the user asks for a recommendation and the numbers seem to support one. Give the numbers and
  what they cover; the decision is not yours and not the connector's.
- Never name a tool the connector does not serve, in any tense. The twelve in
  `references/tools.md` are all there is.
- Never present an aggregate as if it were about one named person or one contract.

## Common mistakes

| Mistake | Instead |
|---|---|
| "November production was X" | say which date filtered it: disbursed in November, created in November |
| treating `notCovered` as zero | report it as not covered by this tool |
| retrying a scope refusal with a different period | explain the scope once and stop |
| "iCred has no dashboard for that" because the tool is not listed | "that is not visible to this account" |
| assuming a listed tool will answer | the refusal only arrives on the call |
| dividing two numbers from different date axes | check `coverage.period.axes` first; if they differ, say so |
| inventing a uuid for a filter | use only uuids the user supplied |
| reading "Retida" as the same outcome in attack and in defense | opposite outcomes — see `references/domain.md` |

## Red flags — stop

- You are about to write a number without saying which date it was filtered by.
- You are about to call the same tool again after an access refusal.
- You are about to tell the user something does not exist because it is not in your tool list.
- You are about to answer "should we" instead of "what happened".
