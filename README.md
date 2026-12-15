## Ishrak Iltut

I’m a Senior Technical Product Manager at **AWS Applied AI**, where I lead product work on enterprise AI deployments for Amazon Connect Decisions. I work with planners who have to decide what to order, what to question and when to step in.

My personal projects explore how to tell whether an agent made a good decision. I start by checking what changed in the underlying system.

### [Stockroom](https://github.com/iltutishrak/stockroom-agents) · [Try the demo](https://iltutishrak.github.io/stockroom-agents/)

Two store agents bid for the last eight cartons. A warehouse accepts their plan, then loses the reply. Should they try again?

Choose **Lost reply** to inspect the receipt. Then try **Canceled event**. The agents agree with a central planner and still send four cartons to the wrong store. You can replay a local Gemma run, take over as the planner and see what changes.

[1,000 paired simulations](https://github.com/iltutishrak/stockroom-agents#evaluation) · [12 model responses](https://github.com/iltutishrak/stockroom-agents/blob/main/comparison.json) · [Concurrency tests](https://github.com/iltutishrak/stockroom-agents/blob/main/stockroom.test.js)

### Other experiments

| Question | What you can inspect |
| --- | --- |
| Can a coding agent pass visible tests and still fail the task? | [swe-eval](https://github.com/iltutishrak/swe-eval) grades patches against held-out tests. |
| When should a sales agent ask a person? | [Sales handoffs](https://github.com/iltutishrak/sales-agent-handoff-eval) compares 14 fictional requests with saved Claude replies. |
| Can a successful refund message hide a double payment? | [Refund retries](https://github.com/iltutishrak/refund-agent-retry-eval) checks the ledger after a timeout. |
| Is growth in API usage profitable? | [Growth Lab](https://github.com/iltutishrak/Growth-Lab) models cohorts, margin and experiment power. |

[LinkedIn](https://www.linkedin.com/in/ishrakbiltut/) · [Email](mailto:iltut.ishrak@gmail.com)
