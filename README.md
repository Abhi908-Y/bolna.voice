# Bajaj Finance EMI reminder voice agent

An outbound voice agent that verifies a borrower, says what EMI is due, records a promise to pay or creates a payment link, and hands over to a person when needed.

Case study for Mesa School. Mock API and mock data. Not affiliated with or endorsed by Bajaj Finance.

- Agent ID: 5aa0d193-1397-46ed-978b-32dc00252d4f
- Call link: https://abhi908-y.github.io/bolna.voice/
- Languages: English and Hindi

## Components map

```mermaid
flowchart LR
  B[Borrower] <--> C[Web call or phone]
  C --> S[Speech to text] --> L[LLM with prompt] --> T[Voice] --> C
  L -->|verify_loan| A[Loan API, mock]
  L -->|record_promise_to_pay| A
  L -->|send_payment_link| A
  L -->|"Handover line, then hang up"| H[Human agent]
```

## Tools

| Tool | Method and path | Filler line |
|---|---|---|
| [verify_loan](tools/verify_loan.json) | GET /v1/bank/loans | Thank you. One moment while I check your loan. |
| [record_promise_to_pay](tools/record_promise_to_pay.json) | POST /v1/bank/promise-to-pay | Thank you. I am noting your payment date now. |
| [send_payment_link](tools/send_payment_link.json) | POST /v1/bank/payment-links | Sure. I am creating your payment link now. |

Failure line: "Sorry, something went wrong on my side, so I could not do that. Shall I transfer you to a human agent?"

## Files

- [prompt.md](prompt.md): welcome message and prompt
- [tools/](tools/): tool JSON, with the class key replaced by `${MESA_CLASS_KEY}`
- [eval-set.md](eval-set.md): 20 test cases and the test log
- [one-pager.md](one-pager.md): latency, cost and business case
- [pitch-deck.pdf](pitch-deck.pdf): 10-slide pitch

## Setup

1. Create a Bolna agent and paste the welcome message and prompt.
2. Tools tab, Custom Function, Write manually: paste each tool JSON and put the class key in place of `${MESA_CLASS_KEY}`.
3. There is no live transfer. The agent tries to help once, says it is handing over to a human agent, and the call ends.

## Limits

- The loan data is mock data. Nothing here touches a real loan or payment.
- Tool errors return HTTP 200 with an error body (header `X-Mesa-Soft-Errors: 1`), so the agent can say what went wrong.
