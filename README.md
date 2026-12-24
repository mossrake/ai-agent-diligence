# AI Agent Diligence from Mossrake

**A framework for governing AI agents that act.**

> Exposure is the gap between consequence and coverage.

This repository hosts the AI Agent Diligence Self-Assessment and its associated materials.

**[Take the Self-Assessment →](https://mossrake.github.io/ai-agent-diligence/aiad-a.html)**

## What's Here

- **aiad-a.html** — The AI Agent Diligence Self-Assessment. Six questions that measure the gap between what's at stake when an agent acts and what you can see and control around it. It runs in your browser and sends nothing anywhere.
- **aiad-a-terms-of-use.html** — Terms of Use governing the Self-Assessment.
- **AI_Agent_Diligence_Framework_Mossrake.pdf** — The framework paper (provisional release, December 2026).
- **LICENSE.md** — License terms for everything in this repository.

## About AI Agent Diligence

A language model answers, and someone decides what to do with the answer. An agent acts. It holds credentials, calls tools and changes things in systems that matter. AI Agent Diligence is the practice of applying established governance disciplines to that kind of deployment.

An assessment covers one agent doing one defined job in one process. The framework measures two things:

- **Consequence** — how much it matters if the agent takes a wrong action, counting everything it is able to do. The top of the scale turns on one test: could the business be made whole?
- **Coverage** — what the organization can see and control around the agent, across five dimensions: Identity, Drift, Understanding, Verification, and Recovery

The gap between consequence and coverage is your **exposure**. The assessment produces one of three tiers: **Calibrated** (coverage matches consequence), **Partial** (coverage falls short on one or more dimensions), or **Uncertain** (coverage doesn't bound the exposure).

Three things to know about this release:

- **Understanding is provisional.** It is scored and shown, and it does not yet count toward the tier.
- **At the highest consequence level there is no Partial.** Where the business can't be made whole, any shortfall is Uncertain.
- **Coverage here has nothing to do with insurance cover.** It means what an organization can see and control.

A tier is not a certification, and a result does not mean an agent is safe to operate. For the full framework, see the paper in this repository or [mossrake.ai/ai-agent-diligence](https://www.mossrake.ai/ai-agent-diligence).

## Privacy

The Self-Assessment is a single file. It makes no network requests, loads nothing from anywhere and stores nothing. Your answers exist only in your browser until you close the tab. The source is here so that anyone can check.

## License

See [LICENSE.md](LICENSE.md) for full terms.

- ✅ View, study, fork, and reference the source for personal, non-commercial use
- ✅ Take the Self-Assessment for your own organization
- ✅ Publish, share, and use your own assessment results however you choose
- ✅ Academic citation and discussion
- 🤝 **Commercial use — assessments, consulting, products, integrations — requires a license.** If you want to deliver assessments to clients, build the framework into a product or service, or practice with it commercially, contact us.
- ❌ Rehosting the assessment instrument as a service, or copying and reskinning it (relabeling doesn't make a copy permissible)
- ❌ Representing Mossrake certification, verification, or endorsement without it

The ❌ items are licensable, not forbidden. Commercial licenses for framework implementations, integrations, and service offerings are available.

Contact: info@mossrake.com

## Intellectual Property

"AI Agent Diligence" describes a practice — the application of established governance disciplines to deployments of AI agents. As a category, it is not proprietary to Mossrake, Mossrake does not claim it as a trademark, and its broad adoption is encouraged.

Mossrake's AI Agent Diligence framework — including the six-question structure, the five coverage dimensions and their anchor scales, the scoring methodology, the tier designations, the concept of "exposure" as the gap between consequence and coverage, the assessment instrument, and all associated documentation — is the intellectual property of Mossrake Group, LLC.

Organizations are encouraged to adopt AI Agent Diligence as a practice and to use the Mossrake framework for internal evaluation with attribution to Mossrake Group, LLC. Your assessment results are yours to use, publish, and share without restriction.

## Related Work

- **[Mossrake Language Model Diligence](https://github.com/mossrake/language-model-diligence)** — the earlier framework for a single language model in a process. It remains available. If your AI answers and does not act, start there.
- **[Language Model Tectonics™](https://github.com/mossrake/lmt)** (`lmt`) — a drift monitoring tool for language model endpoints (Apache-2.0, beta).

## Contact

For questions, commercial licensing, or engagement inquiries: info@mossrake.com

---

© 2026 Mossrake Group, LLC. Mossrake® is a registered trademark of Mossrake Group, LLC. Language Model Tectonics™ is a trademark of Mossrake Group, LLC.
