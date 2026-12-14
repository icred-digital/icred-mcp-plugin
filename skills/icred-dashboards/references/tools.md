# The fourteen iCred tools

These fourteen are everything the connector serves, in two families that behave differently:

- **twelve dashboards** — aggregates over a period: counts, sums, rates, averages, plus labels such
  as bank trading name, partner name and manager name. No person's data in them.
- **two listings** — rows about **one person's proposals**, selected by a key instead of a period.
  They carry personal data, reduced but not removed. The rules for those are in their own section
  below, and the reduction rule in this skill main file applies to every answer they give.

If a question needs a tool that is not here, say so instead of improvising with a tool that answers
something else.

**The dashboards all require a period**, and the period argument is not always called the same
thing. Both dates are ISO (`uuuu-MM-dd`) and both days are inclusive. Every other dashboard filter
is optional. **The listings have no period at all** — their required argument is the key that
selects the answer, and their answers carry no `period` block inside `coverage`.

`uuid` filters take lowercase uuids, up to 200 values. No dashboard lists those uuids, so use a uuid
filter only when the user supplies the uuid.

## Customer success

| Tool | Answers | Period argument | Date the period filters |
|---|---|---|---|
| `customer_success_period_summary` | users created, assignments created, users blocked, assignments ended | `period_start` / `period_end` | one date per counter: user creation date for `createdUsers`, assignment start date for `createdAssignments`, assignment end date for `blockedUsers` and `endedAssignments` |

`blockedUsers` counts distinct users whose assignment ended in the period. It is not a block date,
and the answer does not contain the current number of active users.

## Quality

| Tool | Answers | Period argument | Date the period filters |
|---|---|---|---|
| `quality_network` | active partners, partners above the threshold, referred penetration rate, active sellers, sellers above the threshold | `period_start` / `period_end` | proposal disbursement date |
| `quality_production` | by product (INSS, FGTS, CLT): average ticket, insurance premium, premium count, insurance penetration rate, breakdown by operation type | `period_start` / `period_end` | proposal disbursement date |
| `quality_portability_defense` | defense effectiveness rate and evasion rate | `period_start` / `period_end` | date of the portability request against iCred |
| `quality_operational_indicators` | average approval time and average pending resolution time in minutes, pending rate, approval rate, cancellation and return rate | `period_start` / `period_end` | two dates: disbursement date for `time` and the pending rates, proposal creation date for the approval rates and `cancellationAndReturnRate` |

Both quality tools that count proposals count only proposals in status finished or settled, by
disbursement date: a proposal created inside the period and not yet disbursed is not in the number.
Proposal creation date is not filterable in `quality_network` and `quality_production`.

The insurance fields of CLT are always null in `quality_production`. Its
`insurancePenetrationRate` is weighted by loan amount, not by number of proposals.

In `quality_operational_indicators`, `cancellationAndReturnRate` is one number for every product
together, unlike every other rate there, and its two sides are different sets.

## Portability defense

Defense is another institution trying to take a contract away from iCred.

| Tool | Answers | Period argument | Date the period filters |
|---|---|---|---|
| `portability_defense_by_status` | quantity by current status, as label and quantity | `request_period_start` / `request_period_end` | date of the portability request against iCred |
| `portability_defense_by_bank` | by requesting bank: trading name, total value, quantity, monthly average rate | `request_period_start` / `request_period_end` | date of the portability request against iCred |

Both take the same optional filters: `limit_date_start` / `limit_date_end`, `status_uuids`,
`bank_uuids`, `partner_uuids`, `seller_uuids`, `species` (`LOAS`, `OTHERS`) and
`retention_efforts` (`WITH_EFFORT`, `WITHOUT_EFFORT`).

What neither of them says:

- the status is the current one, not the status the request had inside the period;
- a request made before the period and answered or settled inside it is not counted;
- response date and retention date are not filterable;
- `totalValue` in `portability_defense_by_bank` is the due balance of the requested contracts, not
  an amount settled, and the bank is the one requesting the portability;
- `portability_defense_by_status` carries no value at all — for values use
  `portability_defense_by_bank`.

## Portability attack

Attack is iCred going after contracts held by other institutions.

| Tool | Answers |
|---|---|
| `portability_attack_summary` | typed count, typed balance, typed change, balance return rate, balance accuracy |
| `portability_attack_funnel` | by bank, quantity and value at each stage: total, signed, number generated, responded, balance informed, settled |
| `portability_attack_by_attack_status` | by attack status: label, category, quantity, loan amount, loan share |
| `portability_attack_bank_flows` | origin bank, purchaser bank, quantity, plus average installment amount and count per purchaser |
| `portability_attack_distribution` | by proposal status, by state and by partner: label, quantity, loan amount, loan share |

All five take `creation_period_start` / `creation_period_end`, and the period filters by the date
the attack was created in iCred. Optional filters: `limit_date_start` / `limit_date_end`,
`settlement_date_start` / `settlement_date_end`, `response_date_start` / `response_date_end`,
`attack_status_uuids`, `proposal_status_uuids`, `partner_uuids`, `state_uuids`, `bank_uuids`,
`signature` (`SIGNED`, `UNSIGNED`), `margin` (`POSITIVE`, `NEGATIVE`) and `balance_returned`
(`RETURNED`, `PENDING`). `portability_attack_summary` also takes `refin_status_uuids`.

What none of them says:

- the limit, settlement and response date filters only narrow the attacks created in the period.
  They never reach an attack created outside it, so a settlement-date filter does not answer
  "what settled in December" — it answers "of the attacks created in the period, which settled in
  December";
- request date and decision date of the attack are not filterable;
- the population excludes internal partners;
- in `portability_attack_funnel`, a stage means the attack has reached it by now, not that it
  reached it inside the period;
- in `portability_attack_by_attack_status` and `portability_attack_distribution`, the status is the
  current one.

## The two listings

These two answer about **one person's proposals**. They are the only tools that return personal
data, and what they return about a person is reduced at the source — reduced, not removed.

| Tool | Answers | Required argument |
|---|---|---|
| `proposals_list` | one page of that person's proposals: product, status, dates, amounts, rates, bank, benefit, and the people of the row (customer, seller, referrer, partner, sales manager, partner manager) | `document` — the person's cpf, 11 digits, with or without punctuation |
| `proposal_detail` | one proposal, everything the list carries plus its instalments and its settled contracts | `proposal_uuid` — lowercase uuid |

### The key is the only filter

`proposals_list` takes the cpf and nothing else: **no date, status, partner, product or seller
filter**. If the user asks for "this person's proposals from last month", the tool cannot filter
that — read the page and say you filtered the dates yourself, or say it cannot be filtered at the
source. Neither listing is searchable by proposal number.

`proposal_detail` takes only the uuid. It is not searchable by cpf, by proposal number or by any
date: get the uuid from `proposals_list` first.

### Paging

`proposals_list` returns one page per call, plus `startRow`, and the answer carries `nextStartRow`.
To continue, send `start_row` with the `nextStartRow` of the previous answer. Three things follow:

- **the page size is the server's and is not an argument** — you cannot ask for a bigger page;
- **there is no total and no page count**: the end of the list is an **empty page**, so never state
  how many proposals a person has unless you paged to the empty one, and say so when you did not.
  A **first** page that is empty is a different fact: the reach is decided proposal by proposal, so
  it means no proposals of that person are within this account's reach, and says nothing about
  whether the person exists or is a customer;
- **the order is by the proposal's uuid**, which is stable for paging and **is not chronological**.
  The first page is not the most recent proposals. To answer "the latest", you have to page through.

In `proposal_detail`, an instalment or settlement list above the cap comes back **cut**, and the cut
path is named in `truncatedPaths`. Check that field before summing instalments.

### What comes reduced, and what is simply not there

Reduced for every person in the row — the customer and the network people alike. The first name
arrives **whole**; of the cpf, the first three and last two digits; of the phone, the area code and
last two digits; of the e-mail, the first letter and the domain; of the date of birth, the year. Of
the address, only **city and state** come back. Do not describe any of these as hidden.

Not in the answer at all: **mother's name, identity document, disbursement account, pix key, benefit
number**, and the signature and contact links. The last proposal event's free-text history is out
too, because it is typed by an operator and no mask reaches a cpf inside a sentence.

And the general rule the routes apply: **the answer carries only the fields the route declares**. A
field the source starts returning does not reach you until the route declares it, so absence here is
not evidence that iCred does not hold the field.

### The cpf you send

It travels in the request body and **is not recorded** in the call's technical record. The
`coverage.narrowedBy` of the answer shows the document filter as a marker, not as the number. Do not
repeat the cpf back in your prose, and do not put it in a summary or a file name: you were given it
to make a call, not to publish it.

## Reading the question into a tool

| The user asks about | Tool |
|---|---|
| average ticket, insurance, production by product | `quality_production` |
| active partners or sellers, referred penetration | `quality_network` |
| approval time, pending time, approval or cancellation rate | `quality_operational_indicators` |
| how well defense is working, evasion | `quality_portability_defense` |
| how many portability requests arrived, and in which status | `portability_defense_by_status` |
| how much value other banks asked to take, and which banks | `portability_defense_by_bank` |
| users and assignments created, blocked or ended | `customer_success_period_summary` |
| attack result in one block | `portability_attack_summary` |
| where attacks stop | `portability_attack_funnel` |
| attacks by status | `portability_attack_by_attack_status` |
| which bank attacks reach, from which bank | `portability_attack_bank_flows` |
| attacks by state, partner or proposal status | `portability_attack_distribution` |
| one person's proposals, found by cpf | `proposals_list` |
| one proposal in full, found by its uuid | `proposal_detail` |
