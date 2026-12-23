# One page: Bajaj Finance EMI reminder agent

## Use case
Call a borrower around the EMI due date, verify them, say what is due, and get a payment date or create a payment link. Disputes and hardship go to a person.

## Live agent
Agent ID: 5aa0d193-1397-46ed-978b-32dc00252d4f. Call link: https://abhi908-y.github.io/bolna.voice/. Languages: English and Hindi.
Speech to text: Deepgram nova-3. LLM: OpenAI gpt-4o-mini. Voice: Sarvam Bulbul v3 (Sumit).

## Latency per turn (from Bolna Call History)
Model plus voice, from Bolna's logs for 4 voice calls (39 replies): median 0.64 s, worst 1.11 s. The agent also waits about 0.5 s for the caller to finish.
Loan API called directly on 23 December: most replies 0.2 to 0.5 s, slowest 8.7 s.

## Cost per call
Measured: average $0.087 over 4 voice calls (about 2.2 minutes each, 30-second billing), about Rs 7.85 at Rs 90 to the dollar.
Human caller: about Rs 17.50 per connected call (estimate: Rs 35,000 a month with overheads, 2,000 calls).

## Business case (estimates)
20% of calls handed to a person gives a blended Rs 11.35 a call. Saving Rs 6.15 lakh per 1 lakh calls. A Rs 10 lakh setup pays back in about 7 weeks at 1 lakh calls a month.

## Reliability
Each tool speaks a filler line. On failure the agent says so, never claims success, does not repeat a write, and offers a person.
Not tested: provider outages, noisy lines, real call volume.

## Evals
20 cases in [eval-set.md](eval-set.md). In chat, first run 15 of 18, after fixes 18 of 18. Hindi and the filler line were then run on voice calls; faults found are listed with their fixes.
