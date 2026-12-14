---
name: icred-dashboards
description: Use when the user asks for iCred operational numbers — production, average ticket, insurance penetration, active partners or sellers, approval and pending times, users and assignments, portability defense or attack — or when an iCred connector tool refuses a call, answers with fewer tools than expected, or returns a number whose date basis is unclear.
---

# iCred dashboards

The iCred connector reads operational dashboards. It is read-only, it answers about what already
happened, and the server says so in its own instructions: no tool decides, recommends, approves or
denies credit.

Fourteen tools in two families. **Twelve dashboards** are aggregates over a period — counts, sums,
rates, averages — plus labels such as bank trading name, partner name and manager name, and no
person's data. **Two listings** answer about one person's proposals, selected by a key and not by a
period, and they do return personal data, reduced but not removed. Pick the tool from `references/tools.md`, which
carries each one's required argument, its date axis and its filters. When the words in an answer need meaning — what a status label is, what a metric
measures, what a filter token selects — read the domain reference in this skill references folder.

## Every answer declares what it covered. Read that first

Every successful answer has a `coverage` block beside `data`. Read it before you state a number:

- `coverage.period.axes` — **which date the period filtered by**, per field. The two listings have
  no period, so their `coverage` carries no `period` block: there is no date axis to name, and no
  date filter you can claim. The same record has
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

## Personal data, in the two listings only

`proposals_list` and `proposal_detail` return rows about a person. Personal fields arrive
**reduced at the source**, before they leave iCred's systems — reduced, not removed, so say what
you actually got and never call a field hidden when part of it is there:

| field | what arrives |
|---|---|
| name | the first name, whole; the rest masked |
| cpf | the first three and the last two digits |
| phone | the area code and the last two digits |
| e-mail | the first letter and the domain |
| date of birth | the year |
| address | city and state |

Mother's name, identity document, disbursement account, pix key and benefit number are not in the
answer at all.

- **A reduced value is the answer, not an obstacle.** Report it as it came. Never reconstruct,
  guess or complete it, and never combine rows, dashboards or outside knowledge to re-identify the
  person behind one.
- **The cpf the user gives you is an argument, not content.** Send it in the call and do not repeat
  it in your prose, your summary, a file name or a title.
- **An aggregate is never about a person.** A dashboard number plus a listing row is still a number
  about a population and a row about one proposal; do not present the first as if it described the
  second.
- **An empty answer is about proposals, not about the person.** The reach is decided proposal by
  proposal, so an empty page means no proposals of that person are within this account's reach — it
  does **not** mean the person has no proposals, is not a customer, or is not in iCred's records.
  Say "no proposals of this person within your account's reach" and stop. Never tell the user that
  someone is not their client, is not an iCred customer, or does not exist: the connector never
  answered any of those questions.
- **Check that the rows answer the cpf you sent.** On some account profiles the listing answers
  about the account's own holder whatever cpf was sent. Compare the row's three-plus-two cpf digits
  against the ones you sent: if they differ, say the answer is not about the person asked for, and
  stop. Do not present those rows as that person's.
- The rest of the connector is unchanged: twelve dashboards return no person's data at all.

## Refusals

Caps are 200 elements per list and 100 KB per answer, and the allowance is 20 calls per minute and
300 per hour. Over any of those the connector refuses instead of silently truncating, so a refusal
is never a zero. `references/refusals.md` maps each code to the one right action — waiting and
retrying for a rate limit, narrowing the question for a cap, explaining scope for an access refusal.

## Never

- Never decide, recommend, approve or deny credit, for a person, a partner or a portfolio, even
  when the user asks for a recommendation and the numbers seem to support one. Give the numbers and
  what they cover; the decision is not yours and not the connector's.
- Never name a tool the connector does not serve, in any tense. The fourteen in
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
| "this person is not your client" after an empty page | "no proposals of this person within your account's reach" |
| calling the name hidden | the first name arrives whole; say what came |
| reporting rows whose cpf digits differ from the ones sent | say the answer is not about the person asked for |
| reading "Retida" as the same outcome in attack and in defense | opposite outcomes — see the domain reference |

## Red flags — stop

- You are about to write a number without saying which date it was filtered by.
- You are about to call the same tool again after an access refusal.
- You are about to tell the user something does not exist because it is not in your tool list.
- You are about to answer "should we" instead of "what happened".
