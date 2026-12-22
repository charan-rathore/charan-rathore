# Charan Rathore

I fix the parts of AI systems that break quietly: a cache that forgets, a retry that runs twice, an answer with nothing behind it.

**215 pull requests merged into 63 open-source projects**, including model serving, data loading and agent tools. [Every one, in plain words](CONTRIBUTIONS.md) · [on GitHub](https://github.com/pulls?q=is%3Apr+author%3Acharan-rathore+is%3Amerged+-user%3Acharan-rathore)

[Writing](https://charanrathore.substack.com) · [Portfolio](https://charan-tetris-portfolio.vercel.app/) · [Email](mailto:ra7hore.charan@gmail.com)

## Fixes I'd show you first

**Running models**

- **KServe** counted the whole machine's CPUs instead of the container's share, so it started too many workers. It now reads the real limit. [#6347](https://github.com/kserve/kserve/pull/6347)
- **XGrammar** accepted any number when a schema gave limits but no type. The limits now hold. [#1101](https://github.com/mlc-ai/xgrammar/pull/1101)
- **FastEmbed** made a huge temporary copy while pooling a document. It now works in place. [#893](https://github.com/qdrant/fastembed/pull/893)
- **Hermes** requests to llama.cpp servers all failed because of one oversized limit in a tool's description. [#131286](https://github.com/NousResearch/hermes-agent/pull/131286)

**Loading data and running work in parallel**

- **fsspec** could hang forever once its background thread had stopped. It now says so. [#2210](https://github.com/fsspec/filesystem_spec/pull/2210)
- **fsspec with Dask** lost track of files waiting to be saved. They're now saved or discarded properly. [#2495](https://github.com/fsspec/filesystem_spec/pull/2495)
- **joblib** let leftovers from a failed run leak into the next one. Each run now starts clean. [#1967](https://github.com/joblib/joblib/pull/1967)
- **AnyIO** left a network connection open when a task was cancelled at the wrong moment. [#1367](https://github.com/agronholm/anyio/pull/1367)

**Agents and safety**

- **openfuse** wrote a file twice if a task was retried. A retry now finds the first one. [#45](https://github.com/CopilotKit/openfuse/pull/45)
- **OpenDots** approvals could be reused. One approval now covers one action. [#137](https://github.com/CopilotKit/OpenDots/pull/137)
- **Locust** let another website stop your running test. That's closed. [#3567](https://github.com/locustio/locust/pull/3567)

I've stayed longest with [Magpie](https://github.com/yetone/magpie) (27 merged), [urwid](https://github.com/urwid/urwid) (16), [React Hook Form](https://github.com/react-hook-form/react-hook-form) (14), [Scalar](https://github.com/scalar/scalar) (12), [Kivy](https://github.com/kivy/kivy) (11) and [Recharts](https://github.com/recharts/recharts) (11).

## What I'm building

| | What it does | |
| --- | --- | --- |
| **[IntelliRAG](https://github.com/charan-rathore/IntelliRAG)** | Ask about a library or a repo. Every sentence of the answer points to the line that proves it, and it says so when the source doesn't cover it. | [Try it](https://intellirag-live-own-track.vercel.app) |
| **[memoRABLE](https://github.com/charan-rathore/memoRABLE)** | Turns documents into a memory you can check. Click a point and the original line lights up. | [Try it](https://memo-rable.vercel.app) |
| **[Scout](https://github.com/charan-rathore/scout)** | A shop owner speaks in Hindi or English. Scout picks one thing to promote this week and shows why. National finalist, Scaler × Wispr Flow. | [Try it](https://scout-cloud.vercel.app) |
| **[Voice Memory](https://github.com/charan-rathore/voice-memory)** | Answers questions about records that keep changing, and knows which version was corrected. | [Try it](https://voice-memory-beige.vercel.app) |
| **[infer-tab](https://github.com/charan-rathore/infer-tab)** | Shows what a language model does step by step, on an ordinary laptop. | [Run it](https://github.com/charan-rathore/infer-tab#quick-start) |

I also build [Kaam Ki Baat](https://github.com/harshsinha-12/kaam-ki-baat), voice agents that turn meetings into next steps, with Harsh Sinha. [Notes on all of these](PROJECTS.md)

## How I work

I reproduce the bug first and write the test that fails. Then I fix it, and tell the maintainer what I didn't check. I use AI tools, and I answer for every line.

<sub>Analyst at MiQ · BITS Pilani, class of 2026 · before that, product analytics at Flipkart</sub>
