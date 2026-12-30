# Hi, I'm Omkar

**AI Product Manager. I build agents that do real work, and I test whether they can be trusted with it.**

An agent that can freeze a bank card needs more than a good prompt. It needs rules it can't talk its way around, a person's yes at the right moment, and tests that show where it still fails. That's the part of the product I work on.

**What I want to do more of:** take one AI product deep, from its first eval to everyday use at scale.

## Start here

| [Enterprise Agent Lab](https://github.com/Omkar-55/enterprise-agent-lab) | [Bank Teller](https://github.com/Omkar-55/bank-teller) |
|---|---|
| **Breadth: many jobs, small agents.** 100+ agent demos and skills for everyday business work: planning a roadmap, entering invoices, triaging claims, answering calls. They run on a laptop without an API key. | **Depth: one job, tested hard.** A support agent for banks that follows the bank's own policies. It can freeze a card or file a dispute, but nothing changes until the customer approves. |
| **Where it stands:** tested offline on made-up data, with rules in place of a live model. Its computer use agents recovered from [about 9 in 10 failures planted on purpose](https://github.com/Omkar-55/enterprise-agent-lab/blob/main/computer_use_agents/WHAT_BROKE.md). | **Where it stands:** in progress, with a live demo on made-up data. [First scores](https://github.com/Omkar-55/bank-teller#results), on the tasks used to build it: 7 of 7 safety cases and 4 of 9 customer journeys passed. One journey ordered a card it shouldn't have. The code now blocks that, and a full rerun is next. |
| **[Pick from five demos](https://github.com/Omkar-55/enterprise-agent-lab#start-here)** | **[Try the live demo](https://bank-teller-bo7pcsvcia-as.a.run.app)** |

**Also worth a look:** [Databricks Pipeline Doctor](https://github.com/Omkar-55/databricks-pipeline-doctor) reads the logs of a failed data job, names the cause and proposes a fix, which a person approves before anything is applied. It works in simulation for three common failure types. Checking a fix on a real workspace isn't built yet.

**Only have two minutes?** Read [what broke when we broke the page](https://github.com/Omkar-55/enterprise-agent-lab/blob/main/computer_use_agents/WHAT_BROKE.md): what an agent should do when its session expires just as it presses Submit.

## Recent

<!-- Keep the newest four, with no dates. Add a line when something ships, and drop the oldest. -->
- **Bank Teller** is live, with its first scores published and tests running on every change.
- **[Agent rollout review](https://github.com/Omkar-55/enterprise-agent-lab/tree/main/agent_skills/workflows/agent-rollout-review)** in the lab brings together three skills for AI product managers: [how much an agent may do alone](https://github.com/Omkar-55/enterprise-agent-lab/tree/main/agent_skills/skills/agent-autonomy-policy), [reviewing an AI incident](https://github.com/Omkar-55/enterprise-agent-lab/tree/main/agent_skills/skills/ai-incident-review), and [build, buy or wait](https://github.com/Omkar-55/enterprise-agent-lab/tree/main/agent_skills/skills/ai-build-buy-wait).
- **Databricks Pipeline Doctor** is public, and runs on a laptop in simulation.

## How I build

- **The model does the messy part, code does the exact part.** Limits, totals and permissions live in tested code, not in the prompt.
- **People approve what matters.** Payments, refunds and system changes wait for a yes.
- **I say what isn't proven.** Each project lists what works, what is simulated and what is still to be measured.

*MBA from IIM Nagpur, earlier in analytics at Amazon. I build with Claude Code and Cursor.*
