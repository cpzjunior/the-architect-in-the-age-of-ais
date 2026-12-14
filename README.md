| 🇺🇸 [en](README.md) | 🇪🇸 [es](README.es.md) | 🇮🇹 [it](README.it.md) | 🇧🇷 [pt-BR](README.pt-BR.md) | 🤖 [ai](README.ai.md) |
|---|---|---|---|---|

# The Architect in the Age of AIs

*When software also decides*

The Architect in the Age of AIs addresses architectural decisions in systems that include AI agents, skills, and models.

For decades, architecting systems meant organizing predictable behavior. Given an input, an output was expected. AI changes this premise. Systems begin to interpret, suggest, choose, and act, and architecture no longer organizes only data and flows but also decisions. AI is no longer just one component among others: it is a new decision layer within systems and processes.

This shift raises questions that do not fit traditional methods. Where does AI actually add value, and where does it only add complexity? How much autonomy should an agent have? How can specialized capabilities be composed instead of relying on a generalist agent? How can non-deterministic behavior be evaluated? How can a system be protected when its attack surface includes language itself? And how can an architecture remain coherent when models change within months?

The title uses the plural on purpose. This is not about a single AI, but about many: models, agents, and skills that are composed, specialized, and evolve at different paces. Architecting in the age of AIs means deciding how these capabilities are distributed, combined, and constrained.

For this reason, the guide does not focus on specific tools, models, or protocols, which age quickly. It focuses on the decisions that remain: where to place AI, with how much autonomy, with which data, under which governance, and with what level of security. The technologies mentioned serve as examples, not prescriptions.

Security does not appear as a separate topic, but as a dimension present in all of these decisions. In the age of AIs, the same technology expands the attack surface, changes attacker behavior, and transforms the way systems are defended.

This is an open and evolving project, developed in this repository as concepts, examples, and learnings are incorporated.

## Decision Architecture Series

This guide is part of the Decision Architecture series and applies the concepts of the [Decision Architecture Handbook](https://github.com/cpzjunior/decision-architecture-handbook) to architectural decisions in AI systems. Reading the original handbook is not required, but it helps to understand the decision structure used throughout the chapters.

* [Decision Architecture Handbook](https://github.com/cpzjunior/decision-architecture-handbook)
* [The Architect in the Age of AIs](https://github.com/cpzjunior/the-architect-in-the-age-of-ais)
* [The Architect-Manager Handbook](https://github.com/cpzjunior/the-architect-manager-handbook)
* [The Architect-Entrepreneur Handbook](https://github.com/cpzjunior/the-architect-entrepreneur-handbook)

## Status

In progress. The index below is an initial proposal and may change as the book evolves. Chapters will be linked as they are published.

## Index

- Metadata
- Cover
- Introduction
- 1. The Architect Facing Systems That Decide
- 2. Identifying Where AI Adds Value
- 3. Defining Levels of Autonomy
- 4. Composing Capabilities: Agents, Skills, and Models
- 5. Integrating AI with Existing Systems and Data
- 6. Build, Buy, or Integrate
- 7. Evaluating Non-Deterministic Behavior
- 8. Designing Security for AI Systems
- 9. AI in the Hands of Attackers and Defenders
- 10. Governance, Accountability, and Compliance
- 11. Dealing with the Evolution of Models and Architectures
- 12. The Architect's Work in the Age of AIs
- Conclusion

## Languages

The texts are originally written in Brazilian Portuguese.

* `README.pt-BR.md` — original and canonical version
* `README.md` — English translation
* `README.es.md` — Spanish translation
* `README.it.md` — Italian translation
* `README.ai.md` — compressed English representation for AI systems

The maintainer has only included languages in which he has some degree of proficiency, rather than relying solely on AI-generated translations. Contributions to review translations into additional languages are welcome and would enable him to expand language support.

## Book formats

PDF and EPUB editions will be available on the [Releases](https://github.com/cpzjunior/the-architect-in-the-age-of-ais/releases) page. While the book is being written, partial versions will be published as pre-releases.

## AI-readable content

The repository is intentionally available for indexing and processing by search engines, AI systems, and other automated tools.

The `README.ai.md` files contain compressed representations of the chapters, preserving their main ideas and arguments while reducing the amount of text required to process them.

They are written in English because English is predominant in the training data and ecosystem of many large language models. Using a compressed English representation can reduce token usage and, consequently, processing and API costs.

The `README.ai.md` files are derived representations. The `README.pt-BR.md` file remains the original and canonical source.

## Skill

A skill derived from the content of this book is planned to help architects structure and analyze decisions about using AI in systems: where to apply it, with how much autonomy, with which risks, and under which governance.

## License

This repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

You may reproduce, redistribute, translate, adapt, summarize, and build upon the writings, including for commercial purposes, provided that appropriate attribution is given.
