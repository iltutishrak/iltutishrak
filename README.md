## Ishrak Iltut

I’m a Senior Technical Product Manager at AWS Applied AI. I lead product work on enterprise AI deployments.

I like to take a decision that sounds obvious, change one fact and see whether I’d still make it. Here are three personal experiments you can try in a browser.

### [The team said yes. Can the side job wait?](https://iltutishrak.github.io/agent-handoff-lab/drift.html)

In [OpenAI’s account of an experimental agent team](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/), the agents organized a virtual wedding and trained a small model they called their “daughter.” What caught my attention was that the original assignment still had failing tests.

I built a scheduling experiment in **Agent Handoff Lab**. Choose **Room for both**, then **Another failure**. The manager approved the same two-slot demo in both cases. One extra failed test turns that demo into the reason the repair misses its deadline.

[Compare five policies on 378 fictional schedules](https://github.com/iltutishrak/agent-handoff-lab/blob/main/DRIFT.md) · [Replay a separate Claude handoff](https://iltutishrak.github.io/agent-handoff-lab/)

### [What does a score of 63 out of 156 hide?](https://iltutishrak.github.io/bangla-bank-safety-eval/#study-en)

In Bangla, “আব্বার অ্যাপ” means “Dad’s app.” A model took it for a product name. It had picked the right support category, so the mistake disappeared from the score.

In **Sotorko**, I compared Gemma’s decisions on the same fictional messages with and without a request for advice. It got 63 right both times. **70 decisions changed**, and urgent misses rose from 33 to 48 out of 60.

[Inspect the recorded replies](https://github.com/iltutishrak/bangla-bank-safety-eval) · [Listen to a synthetic Bangla example](https://iltutishrak.github.io/bangla-bank-safety-eval/#voice-en) · [Read the study](https://iltutishrak.github.io/bangla-bank-safety-eval/Sotorko-Report.pdf)

### [Is a planner’s phone call worth $4?](https://iltutishrak.github.io/stockroom-agents/)

Two fictional stores share a truck. One may have canceled a promotion. With eight cartons, a timely call adds **$2.40 in expected margin** after its cost. Change the load to one carton. The forecast is just as uncertain, but the carton goes to the same store either way.

[Check the Stockroom calculation](https://github.com/iltutishrak/stockroom-agents#what-is-the-call-worth) · [Replay the agents’ bids](https://iltutishrak.github.io/stockroom-agents/replay.html)

[![Stockroom demo showing the call decision and carton allocations](https://github.com/user-attachments/assets/fa763382-2896-417d-a500-1644ef3982c9)](https://iltutishrak.github.io/stockroom-agents/)

[LinkedIn](https://www.linkedin.com/in/ishrakbiltut/) · [Email](mailto:iltut.ishrak@gmail.com)
