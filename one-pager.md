# One page: Bajaj Finance EMI reminder agent

## Use case
Call a borrower around the EMI due date, verify them, say what is due, and get a payment date or create a payment link. Disputes and hardship go to a person.

## Live agent
Agent ID: 5aa0d193-1397-46ed-978b-32dc00252d4f. Call link: https://abhi908-y.github.io/bolna.voice/. Languages: English and Hindi.
Speech to text: Deepgram nova-3. LLM: OpenAI gpt-4o-mini. Voice: Sarvam Bulbul v3 (Sumit).

## Latency per turn (from Bolna Call History)
To be measured on voice calls.
Loan API called directly on 23 December: most replies 0.2 to 0.5 s, slowest 8.7 s.

## Cost per call (estimate until measured)
$0.04 a minute (Bolna Value rate) x 1.5 minutes = $0.06, about Rs 5.40 at Rs 90 to the dollar. Voice-call cost still to be measured.
Human caller: about Rs 17.50 per connected call (estimate: Rs 35,000 a month with overheads, 2,000 calls).

## Business case (estimates)
20% of calls handed to a person gives a blended Rs 8.90 a call. Saving Rs 8.6 lakh per 1 lakh calls. A Rs 10 lakh setup pays back in about 5 weeks at 1 lakh calls a month.

## Reliability
Each tool speaks a filler line. On failure the agent says so, never claims success, does not repeat a write, and offers a person.
Not tested: provider outages, noisy lines, real call volume.

## Evals
20 cases in [eval-set.md](eval-set.md). In chat, first run 15 of 18, after fixes 18 of 18. Not yet run: Hindi and the filler line.
