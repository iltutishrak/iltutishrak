## Ishrak Iltut

I’m an Applied AI and senior product leader at AWS Applied AI. I lead product work on enterprise deployments of AWS Applied AI Solutions.

“Ask a planner when the model is unsure” sounds reasonable until you picture the planner opening a queue of hundreds of orders. I’m interested in which of those orders would actually change if someone took a look.

### [Stockroom — try the demo](https://iltutishrak.github.io/stockroom-agents/)

Stockroom is a personal experiment around two fictional stores and a truck about to leave. One store may have called off a promotion. With eight cartons, it pays to check. **Change the load to one carton.** The forecast is just as uncertain, but now the carton goes to the same store either way.

With the original eight, I’d give the warehouse one instruction while the planner checks on the promotion. Set aside three for Harbor and one for Hill. Only four cartons depend on the answer. In the default scenario, a timely check adds **$2.40 in expected margin after the $4 call cost**.

[Read the calculation](https://github.com/iltutishrak/stockroom-agents#what-is-the-call-worth) · [Replay the agents’ bids](https://iltutishrak.github.io/stockroom-agents/replay.html)



### A few other things I’ve built

In [swe-eval](https://github.com/iltutishrak/swe-eval), I use held-out tests to catch patches that only fix the visible example. The [audit and saved runs](https://github.com/iltutishrak/swe-eval/blob/main/RESULTS.md) document a corrected test-edit experiment and the synthetic suite's ceiling: a harness regression check, not a model ranking.

In [Refund retries](https://github.com/iltutishrak/refund-agent-retry-eval), I compare three policies across 14 simulated cases. Reusing the approval key and checking history at expiry passed 14/14, with $0 excess posted and 6 cases sent for review; a new key on each call passed 6/14, with $230 excess and 2 sent for review.

In [Growth Lab](https://github.com/iltutishrak/Growth-Lab), a simulated guided-call experiment lifts activation from 18.5% to 21.1%. Under the model's conversion and margin assumptions, first-month contribution changes from -$109.55 at 4 cents per treated signup to +$170.45 at 2 cents.

[LinkedIn](https://www.linkedin.com/in/ishrakbiltut/) · [Email](mailto:iltut.ishrak@gmail.com)

### Stockroom demo

<img width="1120" height="798" alt="Stockroom demo showing a call decision and carton allocations" src="https://github.com/user-attachments/assets/fa763382-2896-417d-a500-1644ef3982c9" />
