# Santosh Shinde

<p align="center">
  <img src="./assets/profile.svg" width="250" alt="Santosh Shinde" />
</p>

AI Lead Engineer in Pune.

I work on problems where a system can look fine and still be wrong: retrieval that misses the right context, evaluations typed in by hand, and data quality issues that hide between Silver and Gold. I would rather show a repo you can run than list skills.

[LinkedIn](https://www.linkedin.com/in/shindesantosh/) · [Medium](https://medium.com/@santosh-shinde) · [AI That Ships (Substack)](https://santosh0.substack.com/) · [X](https://x.com/sanshinde2012) · [Website](https://www.santoshshinde.com/)

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=flat-square&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/santoshshin)

## What I build

- Retrieval and evaluation that can be rerun, not just described. [ask-santosh](https://github.com/santoshshinde2012/ask-santosh) measures recall and MRR in CI and publishes the latest scores.
- Lakehouse quality problems as executable examples, with a write-up next to the code. [local-data-lakehouse](https://github.com/santoshshinde2012/local-data-lakehouse) and the Silver and Gold repair repos below are the working copies.
- Applied ML with the limits written down. [crop-disease-prediction](https://github.com/santoshshinde2012/crop-disease-prediction) ships a [model card](https://github.com/santoshshinde2012/crop-disease-prediction/blob/main/MODEL_CARD.md) that states where the reported accuracy stops being a useful number.
- Small tools I can run locally, with a demo when there is one: [holdmap](https://santoshshinde2012.github.io/holdmap/), [Catalogfore](https://santoshshinde2012.github.io/Catalogfore/), and [deck-smith-local](https://github.com/santoshshinde2012/deck-smith-local).

## How I navigate the work

Not every problem lives in the same place. I map what I build to the [Cynefin](https://en.wikipedia.org/wiki/Cynefin_framework) domains, because the right approach for a known CRUD API is the wrong approach for a non-deterministic agent.

<p align="center">
  <img src="./assets/cynefin.svg" width="820" alt="A Cynefin map of the work: Complex, Complicated, Chaotic, Clear, and Confusion in the center." />
</p>

## Selected work

Each row is a problem, a repo, and a piece of evidence you can open.

| Project | Problem it takes on | Proof |
| --- | --- | --- |
| [ask-santosh](https://github.com/santoshshinde2012/ask-santosh) | A skills list does not prove that retrieval works over a real corpus. | [Retrieval tests](https://github.com/santoshshinde2012/ask-santosh/blob/main/evals/test_retrieval.py) run in CI. Latest published scores: [metrics](https://raw.githubusercontent.com/santoshshinde2012/ask-santosh/gh-pages/metrics/summary.json) · [live demo](https://santoshshinde2012.github.io/ask-santosh/) <br/> [![recall@3](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/santoshshinde2012/ask-santosh/gh-pages/metrics/recall3.json)](https://raw.githubusercontent.com/santoshshinde2012/ask-santosh/gh-pages/metrics/summary.json) [![MRR](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/santoshshinde2012/ask-santosh/gh-pages/metrics/mrr.json)](https://raw.githubusercontent.com/santoshshinde2012/ask-santosh/gh-pages/metrics/summary.json) |
| [ai-ml-ground-truth](https://github.com/santoshshinde2012/ai-ml-ground-truth) | It is hard to learn AI and ML as a working developer without labs you can actually run. | [Live book](https://santoshshinde2012.github.io/ai-ml-ground-truth/) with interactive explanations and Python labs. Archived at [DOI 10.5281/zenodo.23815936](https://doi.org/10.5281/zenodo.23815936). |
| [crop-disease-prediction](https://github.com/santoshshinde2012/crop-disease-prediction) | A leaf-image classifier is easy to over-claim if the number comes from a friendly dataset split. | The [model card](https://github.com/santoshshinde2012/crop-disease-prediction/blob/main/MODEL_CARD.md) reports 97.83% validation accuracy on a held-out PlantVillage split, and explains why that number will not hold on messy field photos. The repo includes Streamlit, FastAPI, a WhatsApp path, and a React Native TFLite path, with screenshots. |
| [local-data-lakehouse](https://github.com/santoshshinde2012/local-data-lakehouse) | Lakehouse architecture is often read about and rarely started on a laptop. | Runnable local stack (Iceberg, REST catalog, DuckDB, Spark, Trino) plus the article [Stop Reading About Lakehouses. Build One Locally](https://blog.dataengineerthings.org/stop-reading-about-lakehouses-build-one-locally-10e920e3a673). |
| [deck-smith-local](https://github.com/santoshshinde2012/deck-smith-local) | Business decks built from governed data need a trace back to reviewed SQL, not a one-off slide export. | Local agent that builds an editable PowerPoint from a plain-English request, with [bootstrap evidence](https://github.com/santoshshinde2012/deck-smith-local/blob/main/docs/evidence/instabox-bootstrap.gif) and CI including e2e and supply-chain checks. |
| [churn-vs-risk-poc](https://github.com/santoshshinde2012/churn-vs-risk-poc) | A churn score is often treated as a risk score, and the two problems are not the same. | Repo plus [Why Your Churn Model Is Not a Risk Model](https://medium.com/ai-that-ships/why-your-churn-model-is-not-a-risk-model-and-why-it-matters-963e1f9bd2e9). |
| [retention-radar](https://github.com/santoshshinde2012/retention-radar) | A renewal queue needs a score, an explanation, and a way to check whether the action helped. | Calibrated model with SHAP and a holdout, plus [Building a Churn Risk Queue](https://medium.com/data-science-collective/building-a-churn-risk-queue-for-an-ai-platforms-customer-success-team-1414ad462627) and a [UI screenshot](https://github.com/santoshshinde2012/retention-radar/blob/main/docs/img/radar-ui-decision.png). |
| [silver-to-gold-totals](https://github.com/santoshshinde2012/silver-to-gold-totals) | When one Silver row changes, it is unclear which Gold totals must change, and whether a repair matches a full rebuild. | Executable Delta Lake example with a [result snapshot](https://github.com/santoshshinde2012/silver-to-gold-totals/blob/main/docs/results/snapshot.png) and [HTML report](https://github.com/santoshshinde2012/silver-to-gold-totals/blob/main/docs/results/index.html). Companion to [One Silver Row Changed. Which Gold Totals Must Change?](https://blog.dataengineerthings.org/one-silver-row-changed-which-gold-totals-must-change-3430ba3db6f3). |
| [holdmap](https://github.com/santoshshinde2012/holdmap) | It is easy to stop the wrong process when many agents and tools are holding ports. | [Live demo](https://santoshshinde2012.github.io/holdmap/) of a CLI, TUI, desktop app, and MCP server, with screenshots in the repo. |
| [Catalogfore](https://github.com/santoshshinde2012/Catalogfore) | Databricks cost plans are hard to inspect if the rates and assumptions are hidden. | Independent, browser-local [planner](https://santoshshinde2012.github.io/Catalogfore/), with a [screenshot](https://github.com/santoshshinde2012/Catalogfore/blob/main/docs/screenshots/forecast-light.png) and rate evidence in the docs. This is a personal open-source project, not an official calculator. |
| [node-boilerplate](https://github.com/santoshshinde2012/node-boilerplate) | A TypeScript service starter has to stay current, not just look complete on day one. | Created March 2021 and still maintained (last push May 2026), with CI for CodeQL, Snyk, and njsscan. |

## What I have been shipping

<!-- AI-SUMMARY:START -->
- **[voice-isolation-bench-poc](https://github.com/santoshshinde2012/voice-isolation-bench-poc)** — Improve benchmark scoring, reusable workspace widgets and live call workflows (#7) _(+5 more)_
- **[lakehouse-quality-gates](https://github.com/santoshshinde2012/lakehouse-quality-gates)** — Docs prose: American spelling, no CI claims, no article references in recorded results _(+3 more)_
- **[festive-offer-engine](https://github.com/santoshshinde2012/festive-offer-engine)** — Scrub local blogs-workspace paths and article names from recorded evidence _(+3 more)_
- **[retention-radar](https://github.com/santoshshinde2012/retention-radar)** — Remove GitHub Actions workflow, Dependabot config and article mentions _(+1 more)_
- **[churn-vs-risk-poc](https://github.com/santoshshinde2012/churn-vs-risk-poc)** — Remove the GitHub Actions workflows and point the docs at the local checks _(+2 more)_

<sub>Built from my last 21 days of public GitHub activity · [workflow](.github/workflows/ai-summary.yml) · updated Dec 15, 2026</sub>
<!-- AI-SUMMARY:END -->

## Writing

I write at [Medium](https://medium.com/@santosh-shinde) and in the [AI That Ships](https://medium.com/ai-that-ships) publication, and I publish the same weekly short pieces on [Substack](https://santosh0.substack.com/). The list below is filled by a scheduled workflow.

<!-- BLOG-POST-LIST:START -->
- [How to Test an AI Voice Agent Before You Ship It](https://medium.com/data-science-collective/how-to-test-an-ai-voice-agent-before-you-ship-it-dac37addda10)
- [Four Ontology Anti-Patterns in Data and AI Engineering](https://blog.dataengineerthings.org/four-ontology-anti-patterns-in-data-and-ai-engineering-4f8a9fa0c49e)
- [When Does Voice Isolation Help an AI Agent?](https://levelup.gitconnected.com/when-does-voice-isolation-help-an-ai-agent-0e4abe7ce775)
- [How a Voice Agent Turns a Noisy Call Into Feedback](https://medium.com/data-science-collective/how-a-voice-agent-turns-a-noisy-call-into-feedback-fbdad40451c4)
- [Most New AI Ideas Are Old Ideas With New Names](https://levelup.gitconnected.com/most-new-ai-ideas-are-old-ideas-with-new-names-2669e567620a)
- [What’s Wrong with Data Quality?](https://blog.dataengineerthings.org/whats-wrong-with-data-quality-d0de8edd8610)
- [Unity Catalog Governance in Practice: Open Standards, Real Limits, and Staying Unlocked](https://blog.dataengineerthings.org/unity-catalog-governance-in-practice-open-standards-real-limits-and-staying-unlocked-61307117af22)
- [How We Scoped a Neo4j Knowledge Graph with Keycloak](https://levelup.gitconnected.com/how-we-scoped-a-neo4j-knowledge-graph-with-keycloak-c7a0309145c3)
<!-- BLOG-POST-LIST:END -->

## Contact

[LinkedIn](https://www.linkedin.com/in/shindesantosh/) · [X @sanshinde2012](https://x.com/sanshinde2012) · [Substack](https://santosh0.substack.com/) · [Medium](https://medium.com/@santosh-shinde) · [santoshshinde.com](https://www.santoshshinde.com/)

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=flat-square&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/santoshshin)
