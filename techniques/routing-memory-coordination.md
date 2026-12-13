# Route by open-endedness, test memory retrieval, separate workers from coordination (2026-12-13)

Sources:
- LangChain, Robin routing (2026-12-12): live traffic split GPT-6.1 Sol medium vs Claude Opus 5.5 high; no overall difference, but on open-ended asks Opus friction-free +0.17 (p<0.001), on well-specified asks no edge at 3.9x cost. Jev decision model answers two yes/no questions on first message, routes once per thread; ~70% to Sol, mean cost $1.94->$1.13/thread (-42%), no measurable completion/friction/merge drop. Vendor self-report, PR code quality not measured. https://www.langchain.com/blog/second-frontier-of-intelligence
- Hugging Face recall-eval (2026-12-09): 676 questions, 6 sets, real coding-agent transcripts; BM25 top-30 misses answer for 19-33% of coding questions (reranker never sees it) vs ~96% found@8 on chat control; funes 82-92% but tuned on the benchmark. https://www.beri.net/article/hugging-face-recall-eval-agent-memory-benchmark-coding-agent-transcripts-bm25-misses-19-33-percent-reranker-ceiling-found-at-8-reply-size-vendor-acceptance-test
- Bespoke Labs MAC Bench (2026-11-18, missed earlier): 12 four-hour tasks, 3 frontier models; single 0.35, eight silent 0.44, eight messaging 0.42; coordination effect -0.018 (n.s.); 8 agents ~8.8x cost, ~2.2x faster to single score; board ate 27% of tool calls at 8 agents. Vendor benchmark, unreplicated. https://benchmarks.bespokelabs.ai/multi-agent-coordination-bench/
- EviMAD, arXiv:2612.15896 (2026-12-09): evidential aggregation vs majority debate; +4.00pts avg over 6 benchmarks, wrong-majority subset 42.46% (+8.64). Preprint, cost not in abstract. https://arxiv.org/abs/2612.15896

## Adopted rules

1. Route once at intake by open-endedness (how much the agent must figure out), not task type: well-specified -> cheap model, open-ended -> strong model; judge with completion + user-correction (friction) metrics, and record mean cost per thread including the classifier call.
2. Memory retrieval is a first-stage recall problem: measure found@k and the candidate-pool ceiling on real transcripts before buying rerankers/embeddings; questions in the test must not share wording with the answer message, and reply size is scored so dumping transcripts cannot win.
3. Separate worker gain from coordination gain in any team test: always run the silent-parallel control (same N, no communication); messaging must beat silent, not just beat single, and board/tool-call overhead counts as cost.
4. Majority agreement is not correctness: in debate/voting, keep minority evidence and explicit uncertainty/conflict; a confident wrong majority must not suppress a correct minority by vote alone.
