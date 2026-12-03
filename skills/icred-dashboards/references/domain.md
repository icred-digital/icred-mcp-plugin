# What the words mean

`tools.md` says which tool answers which question. This file says what the answers' words mean: what
a status label is, what a metric measures, what a filter token selects.

Two rules hold over everything below:

- **It explains, it does not license.** Knowing that a status means a lost contract never makes a
  recommendation appropriate. The tools report what happened; the decision is not theirs and not
  yours.
- **The label in the answer wins.** The tables here give the label as the catalogue carries it, plus
  a stable key for the same state. Labels are editable text and are not all in the same language, so
  match by meaning, and when a label is not in these tables, report it exactly as it came and say it
  is not one you can explain. Do not translate it into an outcome.

## The three products

| Product | What it is |
|---|---|
| INSS | payroll loan taken against an INSS benefit, deducted from the benefit |
| FGTS | advance of the worker's FGTS birthday withdrawal — credit over a balance that is already theirs |
| CLT | payroll loan for formally employed workers, created by Brazil's MP 1.292/2025 and deducted from the payslip |

`quality_production` and `quality_operational_indicators` break their numbers down by these three.

## Portability: two opposite directions

Portability moves an existing payroll loan from the institution that holds it to another one.

- **Defense** (`portability_defense_*`, `quality_portability_defense`): another institution asks to
  take a contract **away from iCred**. iCred is the holder.
- **Attack** (`portability_attack_*`): iCred asks for a contract **held by another institution**.
  iCred is the proposing side.

The vocabulary both sides share:

| Term | Meaning |
|---|---|
| holding or creditor institution | the one that holds the original contract |
| proposing institution | the one the contract would move to |
| outstanding balance (*saldo devedor*) | what is still owed on the original contract. The proposing side pays it to the holder to complete the move |
| registration (*averbação*) | the act by which the paying body registers the contract and the deduction starts. It is what confirms the move |
| portability refinancing (*refin da portabilidade*) | a refinancing tied to a portability that has just been registered. `typedChange` in `portability_attack_summary` comes from it |

**The same label can mean opposite outcomes on the two sides.** "Retida" in a defense answer means
the contract **stayed with iCred** — the good outcome for the defense. "Retida" in an attack answer
means the other institution **kept** the contract — the attack failed. Always check which tool the
number came from before calling it good or bad.

## Defense statuses

`portability_defense_by_status` and `portability_defense_by_bank` report the request's **current**
status. The outcome column is the classification the dashboards themselves apply.

| Label | Key | What the state says | Outcome group |
|---|---|---|---|
| Recebida | `received` | a request against iCred arrived and has not been answered | in progress |
| Ag. Confirmação | `waiting-intent-confirmation` | waiting for the customer's intent to be confirmed | in progress |
| Intenção Confirmada | `intent-confirmed` | the customer's intent to port was confirmed | in progress |
| Negociação | `negotiation` | the request is open and in negotiation | in progress |
| Retenção Enviada | `retention_sent` | a retention answer was sent to the requesting institution | in progress |
| Aceite Enviado | `accepted_sent` | an acceptance answer was sent to the requesting institution | in progress |
| Aceita Autom. | `accepted_automatically` | the request was accepted without a manual answer | in progress |
| Aceita-Ag. Liquidar | `waiting_settlement` | accepted, waiting for settlement | in progress |
| Retida | `retained` | the contract stayed with iCred | **retained** |
| Liquidada | `settled` | the contract was settled and left iCred | **lost** |
| Desconhece Intenção | `intent-unknown` | the customer did not recognise the portability intent | closed without portability |
| Canc. p/ Cliente | `canceled_by_customer` | cancelled by the customer | closed without portability |
| Canc. p/ Solicitante | `canceled_by_creditor` | cancelled by the institution that requested the portability | closed without portability |

Four things follow, and all four change how a number reads:

1. **Only *retained* and *lost* are measured.** The effectiveness and evasion rates of
   `quality_portability_defense` are built from those two. "In progress" and "closed without
   portability" are classified but feed no rate, so they are not in either side of those ratios.
2. **In progress stays in the denominator.** A request still open counts, which is why a recent
   period's rate moves as requests close.
3. **No status is final by construction.** A later update from the counterparty can move a request
   that already looked closed, so a breakdown is a photograph of today, not of the period.
4. **The rates are weighted by outstanding balance**, not by number of requests — `coverage`
   repeats this on every answer.

## Attack statuses

`portability_attack_by_attack_status` returns a `category` beside each status. The category is the
dashboards' own four-way classification of the status, not a separate measurement.

| Label | Key | What the state says | Category |
|---|---|---|---|
| Quitação Enviada | `settlement-sent` | the outstanding balance was paid to the holding institution | converted |
| Liquidada | `settled` | the contract was settled and moved to iCred | converted |
| Intenção Aceita | `accepted` | the holding institution accepted the intent | convertible |
| Aceita-Ag. Liquidar | `waiting-settlement` | accepted, waiting for settlement | convertible |
| Pnd. Desb. Benefício | `pending-benefit-unblocking` | held up because the benefit is blocked by its holder | convertible |
| Ag. Aprovar Troca de Produto | `waiting-approve-product-change` | waiting for a product change to be approved | convertible |
| Ag. Assinatura | `waiting-signature` | waiting for the customer's signature | pending return |
| Intenção Enviada | `intended` | the portability intent was sent to the holding institution | pending return |
| Pendente | `pending` | pending, with no further state declared by the catalogue | pending return |
| Retida | `retained` | the holding institution kept the contract | lost |
| Desconhece Intenção | `intent-unknown` | the customer did not recognise the intent | lost |
| Desistiu | `waiver` | the customer gave up | lost |
| Cancelada | `canceled` | cancelled | lost |
| Falha na Quitação | `settlement-fail` | the settlement payment failed | lost |
| Fila de Cancelamento | `cancellation-queue` | queued for cancellation | lost |

**`lost` is a catch-all, not a measured outcome.** Converted, convertible and pending return are
defined by an explicit list of statuses; everything else falls into `lost`. So a status the
classification does not know — a new one, for instance — is reported as `lost` without anyone having
decided that. When `lost` carries weight in an answer, say it is the residual class.

## Metric vocabulary

What the words in the numbers mean. Each tool's `coverage` says what its own figure does **not**
cover; read that too.

| Term | What it measures |
|---|---|
| average ticket | average financed amount per proposal, over proposals counted by disbursement date |
| insurance penetration | share of production that carries credit life insurance, weighted by loan amount rather than by number of proposals |
| defense effectiveness | share of portability requests against iCred that ended retained, weighted by outstanding balance |
| evasion | the mirror of effectiveness: share that ended settled, so the contract left |
| typed count, typed balance | attacks entered, and the balance they carry |
| balance return rate | share of attacks for which the holding institution returned the balance figure |
| balance accuracy | how close the returned balance came to the one typed |
| approval rate | approved share of the proposals created in the period, weighted by loan amount |
| pending rate | share of proposals disbursed in the period that reached a terminal status and went through an anti-fraud review |
| cancellation and return rate | one figure for every product together, and its two sides are different sets of proposals |
| active partner, active seller | a partner or seller with production in the period, by disbursement date |
| referred penetration | share of production that came through a referral |
| assignment | the link between a user and a partner. `customer_success_period_summary` counts links created and ended, not people hired and fired |

**Proposal status words that appear inside coverage text.** Four are used in the tools' own
declarations: `finished` and `settled` are the two statuses whose proposals the quality tools count;
`reproved` and `canceled` appear in the pending-rate definition of terminal status. Other proposal
status labels can come back inside `portability_attack_distribution` — report those as they come.

## Proposal status in a listing row

A row from `proposals_list` or `proposal_detail` carries its status three ways: a **label**, a stable
**name** and a **uuid**. Use the name as the identity of the state and report the label as it came —
that is what keeps you right when a label is reworded.

The catalogue of proposal states is much larger than the four words the dashboards name, and this
file does not map it. Two rules cover the gap:

- **Do not read an outcome into a state you cannot explain.** A name that reads like a queue, a
  review or a wait is a proposal still in flight: it is not a refusal and not a loss. Say what the
  state is called and that it is not concluded.
- **A row has two statuses, and they are not the same thing.** The proposal's own status is where it
  is now; the last event's status is where it was when that event was recorded, with the event's own
  date beside it. Name which one you are quoting.

The four words that the dashboards' own declarations already use: `finished` and `settled` are the
two whose proposals the quality tools count; `reproved` and `canceled` appear in the pending-rate
definition of a terminal status.

## Filter token vocabulary

| Filter | Tokens | What it selects |
|---|---|---|
| `species` | `LOAS`, `OTHERS` | the benefit species behind the contract. LOAS is Brazil's means-tested assistance benefit, which is not a contributory pension; `OTHERS` is every other species |
| `retention_efforts` | `WITH_EFFORT`, `WITHOUT_EFFORT` | whether a retention effort was registered on the request. This file does not describe what one consists of |
| `signature` | `SIGNED`, `UNSIGNED` | whether the customer has signed |
| `margin` | `POSITIVE`, `NEGATIVE` | the sign of the payroll margin — the deductible limit the instalment has to fit into |
| `balance_returned` | `RETURNED`, `PENDING` | whether the holding institution has returned the balance figure |

## What is not here

This file carries no internal deadline, no target, no threshold and no process. If an answer looks
late, stuck or below expectation, the connector has no figure that says so, and neither do you —
say what the number is and what it covers, and stop there.

## Where this came from

Status labels, keys and groupings come from the iCred status catalogue the tools read and from the
classifications the dashboards apply to it, not from prose. Metric definitions come from what each
tool declares in its own `coverage` and description. Product vocabulary comes from iCred's published
product material and, for CLT, from the law that created the product.
