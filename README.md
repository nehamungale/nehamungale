# Neha Mungale

Forward Deployed Engineer on GSK's Enterprise AI team in London. MSc AI for Biomedicine (UCL, Distinction).

**I build the checks that let AI systems act on their own: permission gates, sandboxes, verifiers and evals.
I measure whether they hold instead of assuming it.**

## Agents that use tools

| Project | The question | What it shows |
|---|---|---|
| [toolgate](https://github.com/nehamungale/toolgate) ([live demo](https://nehamungale.github.io/toolgate/)) | Which tool calls may an agent run without a person? | Risk ontology for 525 MCP tools, rules + local LLM cascade, LangGraph approval gate, rug-pull defence |
| [code-mode-lab](https://github.com/nehamungale/code-mode-lab) | Where does code mode actually help? | Docker sandbox with a checked host bridge; harness-counted evals caught an agent faking 0-experiment results |
| [astra](https://github.com/nehamungale/astra) | Can an agent's tool result be verified? | Independent recomputation of Cytoscape network analyses before accepting them |

## Evals that measure the real harm

| Project | The question | What it shows |
|---|---|---|
| [lasa-stress-test](https://github.com/nehamungale/lasa-stress-test) | How often does speech-to-text turn one drug into another? | 1.1% wrong-drug rate that WER hides; 0% with a formulary vocabulary |
| [sanctions-screening](https://github.com/nehamungale/sanctions-screening) | Is this sanctions hit really the customer? | Deterministic, traceable decisions; REVIEW whenever evidence can't settle it |

## AI choosing the next experiment (MSc thesis)

| Project | The question | What it shows |
|---|---|---|
| [llm_af_evo](https://github.com/nehamungale/llm_af_evo) | Where does LLM knowledge help Bayesian optimisation in self-driving labs? | 6 LLM integration points tested; GP diagnostics that catch silent surrogate failure; why LLM-evolved acquisition functions don't generalise to noisy real data |
| [bo-decision-models](https://github.com/nehamungale/bo-decision-models) | Can typed decision models replace free-text LLM proposals? | Proposer-agnostic BO loop; reactive BO experiments |
| [active-perturbation-lab](https://github.com/nehamungale/active-perturbation-lab) | Can adaptive selection cut CRISPR experiments? | UCB's selection bias leaves low-effect perturbations unseen |

## Other work

- [DR-fundus-classification](https://github.com/nehamungale/DR-fundus-classification): diabetic retinopathy grading with an ordinal head and explanation maps (QWK 0.861)
- [signal-decay-sandbox](https://github.com/nehamungale/signal-decay-sandbox): detecting when a model has gone stale after a regime shift
- Earlier self-driving-lab explorations: [sdl-causal](https://github.com/nehamungale/sdl-causal), [aede](https://github.com/nehamungale/aede), [sdl-adaptive-campaigns](https://github.com/nehamungale/sdl-adaptive-campaigns)

More at [nehamungale.github.io](https://nehamungale.github.io/).
