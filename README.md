# The Compile-Once Enterprise

**The LLM builds. Code runs.**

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

## Licence

- Text, pages and media: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Share and adapt with attribution. See [`LICENSE`](LICENSE).
- Code and schemas: MIT. See [`LICENSE-CODE`](LICENSE-CODE).

## How to cite

Subramanian, M. (2026). *The Compile-Once Enterprise: an architecture for the agent era* (v0.1). https://muthu4all.github.io/compile-once-enterprise/

See [`CITATION.cff`](CITATION.cff).

## Contributing

Questions, critiques and proposals for the specification are welcome as GitHub issues. Companies in the industry walkthroughs are fictional composites; industry facts are sourced on each page.

Part of the [Architecture Atlas](https://muthu4all.github.io/).
