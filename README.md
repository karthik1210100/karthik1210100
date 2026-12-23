# Karthikeyan Subramanian

**Full-stack engineer · Ruby on Rails, React, TypeScript and PostgreSQL**

I have 3+ years of experience building web applications. At Lingaasys, I build features for DezinersKnot, a marketplace where clients fund design work one milestone at a time.

**Available immediately** for full-time or contract Rails and full-stack roles. Based in Coimbatore, India. Open to remote work or relocation to Bengaluru, Chennai or Hyderabad.

[Download my résumé (PDF)](https://karthik1210100.github.io/portfolio_2026/Karthikeyan-Subramanian-Resume.pdf) · [Contact me on LinkedIn](https://www.linkedin.com/in/karthik-webdev/) · [View my portfolio](https://karthik1210100.github.io/portfolio_2026/)

## What I build at work

- **Payments.** I work on Cashfree order funding, milestone escrow and payouts. I use database locks to guard against concurrent payout attempts.
- **Contract reminders.** I built in-app notifications and transactional emails that track each milestone separately so a reminder goes out only when it is due.
- **Feature delivery.** I take features from PostgreSQL schema changes and Rails background jobs through the React interface, automated tests and deployment.

## Code worth exploring

| Project | What to look for |
| --- | --- |
| [Movie Review](https://github.com/karthik1210100/movie_review) | A Rails app with ratings and threaded comments. Devise handles sign-in, CanCanCan controls permissions and RSpec tests run in CI. |
| [Developer Toolbox](https://github.com/karthik1210100/dev-toolbox) · [Try it](https://karthik1210100.github.io/dev-toolbox/) | Twelve offline tools in an installable web app. I used browser APIs for tasks like hashing without adding dependencies. |
| [Portfolio](https://github.com/karthik1210100/portfolio_2026) · [Live site](https://karthik1210100.github.io/portfolio_2026/) | A React 19 site with a single typed content model, strict TypeScript and Vitest tests. |
| [Architecture checks](https://github.com/karthik1210100/diagram-conformance-gates) | A CI check that flags pull requests when the code diverges from the architecture diagrams. |

## Recent projects

- **[Spec Compass](https://github.com/karthik1210100/spec-compass) · [Demo](https://karthik1210100.github.io/spec-compass/)**: Ask questions about Markdown requirements and trace each answer to its source passage. The hosted demo runs retrieval in the browser. Playwright tests run in CI.
- **[Agent Stream Kit](https://github.com/karthik1210100/agent-stream-kit)**: Two TypeScript-ready packages with no runtime dependencies. One decodes streaming server events and the other caps the number of tool calls an AI agent can make.

## When is an AI feature worth shipping?

I use coding agents to build experiments, compare them with a simpler approach and publish the failures alongside the results.

- **[Claims Desk](https://github.com/karthik1210100/claims-desk-agents) · [Demo](https://karthik1210100.github.io/claims-desk-agents/)** — I ran the same 30 claims three times each. Four agents got 90 of 90 decisions right at $0.0022 per claim. One prompt got 89 right at $0.0016. For this workload, I would use one prompt.
- **[Résumé Injection Guard](https://github.com/karthik1210100/resume-injection-guard) · [Demo](https://karthik1210100.github.io/resume-injection-guard/)** — Hidden text fooled the unguarded screener in 21 of 24 trials. The guard stopped all 24 attempts in that test. Two of 30 adaptive attempts still succeeded.

More experiments with [answer caching](https://github.com/karthik1210100/support-answer-cache), [multimodal retrieval](https://github.com/karthik1210100/field-manual-rag) and [receipt extraction](https://github.com/karthik1210100/receipt-extraction-lora).
