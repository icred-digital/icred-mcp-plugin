# Reading a refusal

A refused call comes back as an error object, never as a partial number. The object always carries
`error.code`, and carries `error.sourceErrorCode`, `error.retryAfterSeconds` and `error.remedy` when
they apply: a rate limit arrives as `error.code` `RATE_LIMITED` with `error.retryAfterSeconds` 23,
and a source refusal arrives as `error.code` `SOURCE_REFUSED` with `error.sourceErrorCode`
`IBA__DASHBOARD_SCOPE_NOT_CONFIGURED` and `error.remedy`
`CORRECT_THE_REQUEST_AGAINST_THE_SOURCE_CONTRACT`.

`code` is the connector's own refusal. `sourceErrorCode`, when present, is the key the data source
refused with. `remedy` is a coarse hint from the protection layer and is not a diagnosis: with a
`sourceErrorCode` about access, "correct the request" is the wrong reading, because no argument the
user can change will make that call succeed.

A refusal is never evidence that the number is zero, and never evidence that the period is empty.
Say the call was refused, say why, and do not present an unretrieved number as a result.

## Codes, and what the right action is

| `code` | What happened | Do |
|---|---|---|
| `RATE_LIMITED` | the account passed the call allowance (20 calls per minute, 300 per hour) | wait `retryAfterSeconds` and retry the same call once. Tell the user you are waiting |
| `BUSY` | too many calls in flight for this account right now | wait a few seconds and retry the same call once |
| `DEADLINE_EXCEEDED` | the call ran out of its time budget | retry once with a shorter period. If it refuses again, say the question is too heavy and offer a narrower one |
| `SOURCE_TIMEOUT` | the data source did not answer in time | same as `DEADLINE_EXCEEDED` |
| `SOURCE_UNAVAILABLE` | the data source could not be reached | stop. Say the dashboards are unavailable right now. Do not retry in a loop |
| `SOURCE_REFUSED` | the source refused. Read `sourceErrorCode` before deciding anything | see the next table |
| `PARAMETERS_INVALID` | the arguments do not match the tool's schema | fix the arguments against the schema and retry. Most often a date that is not `uuuu-MM-dd`, an uppercase uuid, or a token outside the declared enum |
| `COMPLETE_ARRAY_EXCEEDS_CAP` | a list in the answer is over 200 elements and may not be cut, so the whole answer was refused | narrow the question: a shorter period, or a dimension filter that the tool declares. Say that the question is too wide, not that there is no data |
| `RESPONSE_TOO_LARGE` | the answer stayed over 100 KB after trimming | same as `COMPLETE_ARRAY_EXCEEDS_CAP` |

Any code that starts with `INTERNAL_` is a server-side condition. Nothing the user writes changes
it, so do not retry and do not rephrase the question: report that the connector failed and name the
code so it can be investigated.

## Reading `sourceErrorCode`

The key arrives sanitized, and keys from the source carry the `IBA__` prefix. Group it by the
action it implies rather than guessing at the text:

| Shape of the key | Means | Do |
|---|---|---|
| `IBA__DASHBOARD_SCOPE_NOT_CONFIGURED` | this account has no viewing scope configured for that dashboard | explain that the connector answers inside the access the account already has, and that this one needs the scope set up by whoever administers iCred access. Do not retry, do not try a neighbouring tool to get around it |
| `ACCESS_DENIED`, `IBA__PERMISSION_DENIED`, `IBA__USER_NOT_RELATED_TO_PARTNER` | the account may not see what was asked | same as above: a permission answer, not an argument answer |
| `IBA__MCP_PERIOD_WINDOW_EXCEEDED`, `IBA__PERIOD_RANGE_EXCEEDED` | the period is longer than the source accepts. The connector does not publish that maximum | shorten the period and retry once. If the user needs the whole range, ask several shorter periods and say that you did |
| `IBA__PERIOD_REQUIRED`, `IBA__MCP_PERIOD_WINDOW_REQUIRED`, `IBA__PERIOD_RANGE_INVALID` | the period is missing or backwards | fix the period and retry |
| `IBA__FILTER_NOT_ALLOWED`, `IBA__*_NOT_FOUND` | a filter value does not exist or is not accepted for this account | drop that filter, or ask the user to confirm the value. Never substitute a value of your own |
| `SOURCE_ERROR_CODE_UNRECOGNISED` | the source refused with something the connector does not recognise | stop and report it. Do not guess what it meant |

When the answer to the user is "your account cannot see this", say exactly that, in one sentence,
and name the dashboard. Offer the tools that did answer. Do not keep calling.
