# iCred

Read iCred's operational dashboards in a conversation with Claude: production and average ticket
by product, network and seller quality, approval and pending times, user and assignment movements,
and both sides of credit portability — the requests other institutions make for iCred contracts,
and the contracts iCred goes after.

This plugin bundles the iCred connector with the skills that teach Claude to use it well. The
connector alone gives Claude fourteen tools; the skills give it the three habits that make the
answers trustworthy: say which date a number was filtered by, report what an answer does not cover
instead of reading absence as zero, and explain an access refusal instead of working around it.

**Everything here is read-only, and no tool decides, recommends, approves or denies credit.** The
tools answer questions about what already happened. The server declares that in its own
instructions, and the skills keep Claude on that side of the line.

## Who it is for

iCred employees and authorised partners who have an account on the iCred platform. There is no
anonymous access and no public data: every call is authenticated, and every answer comes back
inside the access scope the person already has in iCred's systems. An account with no viewing
scope for a dashboard gets a refusal, not a wider answer.

## Use it

Add the plugin, then connect the bundled **iCred** connector from the plugin's Connectors tab. You
sign in with your own iCred account over OAuth 2.0; no iCred credential is typed into Claude.

Then ask in plain language — "how was production in November", "which banks asked for portability
last quarter", "where are the attacks stopping". Claude picks the tool, sends the period every tool
requires, and tells you which date that period filtered by. Ask for a comparison and it checks that
the two numbers are filtered by the same date before putting them in one sentence.

Two limits are worth knowing in advance, because they refuse rather than truncate: 200 elements per
list and 100 KB per answer. A very wide question comes back as a refusal, and Claude will offer you
a narrower one — a shorter period, or a filter — instead of a number that was quietly cut.

## What it contains

| Component | What it is |
|---|---|
| `icred` connector | the iCred MCP server at `https://mcp.icred.app/mcp`, fourteen read-only tools: twelve dashboards and two proposal listings |
| `icred-dashboards` skill | which tool answers which question, how to read the coverage an answer declares, and what to do with each refusal |
| `icred-period-compare` skill | lining up two numbers before comparing, combining or dividing them |

## Data

The plugin itself stores nothing and runs nothing on your machine. Your question and the numbers
that come back are processed by your assistant's provider — for Claude, by Anthropic, under
Anthropic's privacy policy.

Calls go to `https://mcp.icred.app/mcp` with your own iCred account's token. The twelve dashboard
tools return aggregated figures and labels such as bank trading name, partner name and manager
name, and no personal data of a borrower.

The two proposal listings do return a person's data, and iCred reduces it at the source before it
leaves: of the name, the first name arrives whole and the rest masked; of the cpf, the first three
and the last two digits; of the phone, the area code and the last two digits; of the e-mail, the
first letter and the domain; of the date of birth, the year; of the address, city and state. Mother's
name, identity document, disbursement account, pix key and benefit number are not in the answer at
all. A cpf you send to find someone travels in the request body and is not recorded in the call's
technical record. The skills tell Claude to report a reduced value as it came, never to try to
complete one, and never to repeat the cpf back in its answer.

iCred's privacy policy: <https://icred.digital/politica-de-privacidade>. Connector documentation,
in Portuguese and English: <https://pub.icred.digital/mcp/documentation.html>.

## Em português

O conector iCred dá ao Claude acesso somente de leitura aos painéis operacionais da iCred:
produção, qualidade da rede, customer success e portabilidade. Nenhuma ferramenta decide,
recomenda, aprova ou nega crédito. Cada resposta sai no escopo de acesso que a sua conta iCred já
tem, e declara qual data o período filtrou — porque num mesmo registro existem datas diferentes
(criação, liquidação, resposta) e o número muda com a escolha. As skills deste plugin ensinam o
Claude a ler essa declaração antes de interpretar o número, a não tratar ausência de dimensão como
ausência de dado, e a explicar a recusa por falta de escopo em vez de insistir na chamada.
Documentação: <https://pub.icred.digital/mcp/documentacao.html>.

## License

Proprietary. Copyright (c) 2026 iCred Solucoes Financeiras Ltda, all rights reserved.
You may install this plugin and use it with an iCred account you are authorised to use;
redistribution, modification and derivative works are not permitted. The iCred name and logo
are trademarks and are not licensed by this permission. See `LICENSE` for the full terms.
