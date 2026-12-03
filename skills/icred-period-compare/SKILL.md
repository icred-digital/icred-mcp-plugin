---
name: icred-period-compare
description: Use when an answer about iCred numbers needs more than one connector tool, compares two periods, computes growth or a share, or divides one iCred number by another.
---

# Comparing and combining iCred numbers

Each iCred tool declares, in its `coverage` block, which date its period filtered by. Two numbers
filtered by different dates describe different populations, so they do not compare, do not add and
do not divide — even when both came from the same month and the same connector.

Use `icred-dashboards` for picking a tool and reading one answer. This is for putting two numbers
in the same sentence.

## Before you combine, line up three things

1. **The date axis.** Compare `coverage.period.axes` from both answers. Disbursement date and
   proposal creation date are different populations of proposals. One tool can even declare two
   axes for different fields of the same answer, so check per field, not per tool.
2. **The population.** Compare `coverage.population`. The quality tools count only proposals in
   status finished or settled; a proposal created in the period and not yet disbursed is in neither.
3. **The filters.** Compare `coverage.narrowedBy`. A number narrowed by partner and a number that
   was not are not two halves of the same whole.

If any of the three differs, say so and give the two numbers separately. A ratio across different
axes is a wrong number with a right-looking shape.

## What moves between two readings of the same period

- **Current status, not status in the period.** The defense and attack breakdowns, and the funnel
  stages, report where a record is now. Re-asking a recent period gives different numbers as
  records close, and that is not a data error. Say "as of today" when the period is recent.
- **Open records stay in denominators.** Defense rates keep still-open requests in the denominator,
  so a recent period's rate is provisional.
- **Weighting.** Several rates are weighted by amount, not by count — read `coverage.notCovered`
  before calling a rate "the share of proposals".
- **Attack date filters narrow, never widen.** A settlement-date filter still only sees attacks
  created inside `creation_period`. "What settled in December" is not answerable by filtering
  settlement date — what you get is "of the attacks created in the period, which settled in
  December". Say which one you answered.

## Growth between two periods

Call the same tool twice with the same arguments and only the period changed, then compare. Do not
compare a number from one tool with a number from another and call the difference growth. If one of
the two calls is refused, you have no comparison: report the refusal rather than comparing against
the one you got.

## Common mistakes

| Mistake | Instead |
|---|---|
| dividing an approval-rate number by a disbursement-date count | different axes — report separately |
| summing `createdUsers` and `endedAssignments` into "net movement" | three different dates in one answer; keep them apart |
| calling a recent rate final | say it is as of today and still moving |
| "settled in December" from a settlement-date filter | say it is attacks created in the period that settled in December |
| treating a weighted rate as a count share | read `coverage.notCovered` and say which weighting |
