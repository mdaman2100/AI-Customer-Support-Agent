# AI Customer Support Agent: Final Artifact Inventory

---

## 1. Executive Summary & Core Reports
- **[`reports/final_report.md`](final_report.md)**: The primary 6-page comprehensive technical report covering problem framing, brand selection, system architecture, baselines vs. semantic reranking, grounded response generation, LLM-as-a-judge evaluation, failure modes, and one-more-week engineering plan.
- **[`reports/submission_checklist.md`](submission_checklist.md)**: Complete audit checklist verifying all required assignment criteria.
- **[`decision_log.md`](../decision_log.md)**: Comprehensive chronological log of 37 non-obvious engineering decisions made across Phases 0–10.
- **[`README.md`](../README.md)**: Main project documentation with end-to-end architecture diagrams, quick-start guides, reproduction commands, and baseline performance tables.

---

## 2. Evaluation Datasets & Benchmarks
- **[`data/golden/golden_inputs.jsonl`](../data/golden/golden_inputs.jsonl)**: 200 held-out customer queries from post-cutoff timestamps, completely isolated from training.
- **[`data/golden/golden_labels.jsonl`](../data/golden/golden_labels.jsonl)**: Ground-truth human annotations for the 200 golden queries (intent and triage routing).
- **[`data/evaluation/human_eval_set.jsonl`](../data/evaluation/human_eval_set.jsonl)**: Stratified 50-example subset balancing all 11 intents and routing decisions for human evaluation.
- **[`data/evaluation/human_annotations_template.jsonl`](../data/evaluation/human_annotations_template.jsonl)**: Ready-to-use human reviewer annotation template with full 1–5 scoring schema.

---

## 3. Evaluation Scripts & Reproduction Tools
- **[`scripts/evaluate_baselines.py`](../scripts/evaluate_baselines.py)**: Evaluates Baseline 1 (Majority Class) and Baseline 2 (TF-IDF Intent Classifier + TF-IDF Retriever) on the 200 golden queries.
- **[`scripts/build_semantic_index.py`](../scripts/build_semantic_index.py)**: Encodes 8,000 pre-cutoff development support interactions into dense MiniLM embeddings and builds `faiss.IndexFlatIP`.
- **[`scripts/evaluate_semantic_retrieval.py`](../scripts/evaluate_semantic_retrieval.py)**: Evaluates pure semantic retrieval (Top-k=5) against the 200 golden queries.
- **[`scripts/evaluate_intent_aware_retrieval.py`](../scripts/evaluate_intent_aware_retrieval.py)**: Evaluates intent-aware candidate reranking with soft compatibility bonuses and confidence fallback gates.
- **[`scripts/evaluate_phase8_agent.py`](../scripts/evaluate_phase8_agent.py)**: Executes the full end-to-end AI Support Agent across 200 golden queries, computing confusion matrices and dangerous false auto-handles.
- **[`scripts/run_llm_judge.py`](../scripts/run_llm_judge.py)**: Runs multi-dimensional LLM-as-a-Judge evaluation across all 200 generated responses.
- **[`scripts/build_human_eval_set.py`](../scripts/build_human_eval_set.py)**: Stratified sampler generating the 50-example human review benchmark.
- **[`scripts/import_human_annotations.py`](../scripts/import_human_annotations.py)**: Validates human reviewer annotations against schema constraints without fabricating missing data.
- **[`scripts/analyze_judge_human_agreement.py`](../scripts/analyze_judge_human_agreement.py)**: Calculates exact match %, MAD, weighted Cohen's Kappa, and Pearson correlation between LLM Judge and human reviewers.

---

## 4. Phase-by-Phase Technical Reports
- **Phase 1**: [`reports/dataset_schema.md`](dataset_schema.md), [`reports/speaker_analysis.md`](speaker_analysis.md), [`reports/brand_candidates.md`](brand_candidates.md)
- **Phase 2**: [`reports/amazonhelp_response_patterns.md`](amazonhelp_response_patterns.md)
- **Phase 3**: [`reports/intent_taxonomy.md`](intent_taxonomy.md), [`reports/intent_boundary_analysis.md`](intent_boundary_analysis.md)
- **Phase 4**: [`reports/golden_set.md`](golden_set.md)
- **Phase 5**: [`reports/baseline_results/baseline_summary.md`](baseline_results/baseline_summary.md)
- **Phase 6**: [`reports/semantic_retrieval_results/summary.md`](semantic_retrieval_results/summary.md)
- **Phase 7**: [`reports/intent_aware_retrieval_results/summary.md`](intent_aware_retrieval_results/summary.md)
- **Phase 8**: [`reports/phase8_results/summary.md`](phase8_results/summary.md), [`reports/phase8_results/metrics.json`](phase8_results/metrics.json)
- **Phase 9**: [`reports/judge/judge_summary.md`](judge/judge_summary.md), [`reports/judge/judge_metrics.json`](judge/judge_metrics.json), [`reports/human/agreement_summary.md`](human/agreement_summary.md)
- **Phase 10**: [`reports/final_report.md`](final_report.md)

---

## 5. Core Source Code Architecture (`src/`)
- **`src/preprocessing/`**: PII sanitization and conversation reconstruction graph traversal.
- **`src/intents/`**: 11-intent taxonomy schemas and TF-IDF logistic regression classifier.
- **`src/retrieval/`**: Sentence-transformers MiniLM dense embedding generator, FAISS vector index, and intent-aware soft reranker.
- **`src/generation/`**: Evidence selection & heuristic quality scoring, prompt construction, LLM provider abstraction (`MockLLMProvider`, `GeminiLLMProvider`, `OpenAILLMProvider`), and grounding guardrails.
- **`src/escalation/`**: Deterministic rule-based triage engine with mandatory escalation logic.
- **`src/pipeline/`**: Unified `AISupportAgent` end-to-end customer interaction orchestrator.
- **`src/evaluation/`**: Baseline systems, LLM Judge (`MockLLMJudge`, `GeminiLLMJudge`, `OpenAILLMJudge`), and mathematical agreement calculator (Weighted Cohen's Kappa, MAD, Pearson $r$).

---

## 6. Unit Test Suite (`tests/`)
- Total of **68 passing unit tests** verifying conversation reconstruction, PII masking, taxonomy validation, baseline classification, vector indexing, reranking logic, response schema, guardrails, triage rules, LLM judge scoring, and agreement mathematics.
