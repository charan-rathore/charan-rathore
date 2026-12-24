# Project notes

[Back to my profile](README.md)

<details>
<summary>Implementation notes, demos and adjacent projects</summary>

**[IntelliRAG](https://github.com/charan-rathore/IntelliRAG)**  
*I wanted to know where RAG actually breaks.*

ingestion → chunking → hybrid retrieval → rerank → citations → evaluation → observability  
The live browser lab exposes issue ingestion, cited retrieval traces and a lexical knowledge graph. The public demo uses cited extracts by default and storage is temporary; visitors can add a model key, with real-provider answer quality still unverified. Persistent hybrid retrieval and real-provider evaluation are next. The Python platform has separate deterministic CI benchmarks.

Graph-first vector retrieval with weighted shortest-path ranking is now in main ([PR #9](https://github.com/charan-rathore/IntelliRAG/pull/9)).

Recent correctness fixes:
- Search stopped reading service and failure wording as meaningful, so a generic runbook no longer outranks the chunk that answers the question.
- The answer cache stored a follow-up under its own words instead of the question searched; follow-ups missed their own cache and a new conversation could be served another question's answer.
- Document chunks now carry the same embedding instruction as queries, so the two sides are comparable.
- Embedding instructions follow the model, so nomic's prefixes are no longer applied to models that never use them.
- The MCP server's index_folder read any absolute path a client sent and followed symlinks out of the workspace, so a link inside a folder could get anything on the machine indexed and then queried as tool output. It now reads only inside INTELLIRAG_MCP_ROOT and refuses paths outside it.
- The eval gate scored a mean of per-answer rates while printing a pooled count, so the number it gated on and the sentence it printed could disagree. It now gates on the pooled figure.
- The quality gate counted a claim with no citation in the same numerator as a claim the sources contradicted, so a grounded answer without citation markers scored like an invented one. A missing citation is now a format gap, counted separately.
- The API-existence gate stripped punctuation out of the packed text before looking for a named API, so the word nonempty satisfied onEmpty and "add all the items" satisfied addAll. It now matches the name as words.
- A generated answer was labelled grounded without checking that it cited a retrieved passage; the label now requires a valid citation.
- The refusal path only guarded positive questions, so a reworded question about something the source never names was answered from a neighbouring passage. Ambiguous questions now go through the same absent-subject check.
- A provider outage surfaced as an empty result; the failure is now stated as an outage, and web search is capped per run.
- A citation into a later code chunk resolved to the wrong line, because the offset was measured from the chunk's own start; it now resolves to the cited line.

[try the live lab →](https://intellirag-live-own-track.vercel.app/) · [read the measured audit →](https://github.com/charan-rathore/IntelliRAG/blob/main/docs/audit/REPORT.md)

**[memoRABLE](https://github.com/charan-rathore/memoRABLE)**  
*What if documents became memory?*

Six source-linked blocks. Click a memory, the original lines light up. Publish once to email / web / doc without rewriting the truth. Local-first.

[try it →](https://memo-rable.vercel.app)

**[infer-tab](https://github.com/charan-rathore/infer-tab)**  
*What changes between prefill and decode?*

CPU-only KV-cache experiments write traces of attention arithmetic and tensor bytes; a Next.js visualizer replays them. No model download needed.

[run the experiments →](https://github.com/charan-rathore/infer-tab#quick-start)

---

</details>
