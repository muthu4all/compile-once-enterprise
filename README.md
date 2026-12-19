# The Compile-Once Enterprise

**The LLM builds. Code runs.**

[![The Compile-Once Enterprise: the LLM builds, code runs](assets/og/home.png)](https://muthu4all.github.io/compile-once-enterprise/)

An open architecture for the agent era by **Muthukumar Subramanian** (Agentic AI Architect · [linkedin.com/in/muthu4all](https://www.linkedin.com/in/muthu4all)).

The Compile-Once Enterprise uses a large language model to **build** small, tested programs, one business function at a time, and lets **plain code run them**. The model works when something changes, never when someone asks a routine question.

- **Site:** https://muthu4all.github.io/compile-once-enterprise/
- **Architecture definition:** [architecture/](https://muthu4all.github.io/compile-once-enterprise/architecture/)
- **Specification (draft v0.1):** [spec/](https://muthu4all.github.io/compile-once-enterprise/spec/), with JSON Schemas in [`spec/schemas`](spec/schemas) and examples in [`spec/examples`](spec/examples)
- **Industry walkthroughs:** [industries/](https://muthu4all.github.io/compile-once-enterprise/industries/) (insurance is live)
- **Film (2 minutes):** [`media/compile-once-insurance.mp4`](media/compile-once-insurance.mp4)

## The five parts

| Part | What it is |
|---|---|
| **Data Sphere** | A bounded domain of data reached only through a versioned contract (connection reference, schema, rules, owners). |
| **The Forge** | The only place a model runs: it turns a plain-language request into a program and its tests, checks data access, and waits for a named owner to approve. |
| **Capsule** | One business function as a small, deterministic program bound to one sphere, with a manifest. No model calls at run time. |
| **Capsule Exchange** | An internal app store of tested functions. Teams install instead of raising tickets. |
| **Constellation** | Capsules composed across spheres into a bigger job, with explicit decision points for people. |

## Check your own files against the spec

Write your document, name it `<anything>.<kind>.json`, and run:

```
pip install jsonschema
python spec/validate.py my-file.capsule.json
```

It picks the schema from the file name (or pass `--schema spec/schemas/<name>.schema.json`), lists every problem with its path, and exits non-zero if anything fails. `python spec/validate.py --examples` checks the worked examples. Needs Python 3 and jsonschema 4 or newer.

## License

- Text, pages and media: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Share and adapt with attribution. See [`LICENSE`](LICENSE).
- Code and schemas: MIT. See [`LICENSE-CODE`](LICENSE-CODE).

## How to cite

Subramanian, M. (2026). *The Compile-Once Enterprise: an architecture for the agent era* (v0.1). https://muthu4all.github.io/compile-once-enterprise/

See [`CITATION.cff`](CITATION.cff).

## Contributing

Questions, critiques and proposals for the specification are welcome as GitHub issues. Companies in the industry walkthroughs are fictional composites; industry facts are sourced on each page.

## Part of the Architecture Atlas

Named, specified architectures for the agent era, by Muthukumar Subramanian: https://muthu4all.github.io/

| | | |
|---|---|---|
| [Proven Autonomy](https://muthu4all.github.io/proven-autonomy/) | An AI agent's freedom, proven per task from verified outcomes, scoped and revocable | [repo](https://github.com/muthu4all/proven-autonomy) |
| [Proof Before Price](https://muthu4all.github.io/proof-before-price/) | Buy AI on a working preview scored against hidden tests, with the price read last | [repo](https://github.com/muthu4all/proof-before-price) |
| [Agent Motifs](https://muthu4all.github.io/agent-motifs/) | 24 small circuits that keep AI agents honest, each with an on/off simulation, plus System words for AI agents | [repo](https://github.com/muthu4all/agent-motifs) |
| [Load-Bearing](https://muthu4all.github.io/load-bearing/) | Survey existing apps before AI agents lean on them: ten checks, one verdict, a scanner and a Handover Pack | [repo](https://github.com/muthu4all/load-bearing) |
| [LIFT](https://muthu4all.github.io/lift-standard/) | An open standard for bringing AI into existing applications: Look, Identify, Fit, Tend, with a board record and 16 templates | [repo](https://github.com/muthu4all/lift-standard) |
| [The Legend](https://muthu4all.github.io/legend/) | Every concept in the Atlas, one address each: agents, patterns, architecture and system design, with a classic and an agent view |  |

If this is useful to you, a star on the repo helps other people find it. Questions, critiques and real-world cases are welcome in [Discussions](https://github.com/muthu4all/compile-once-enterprise/discussions).
