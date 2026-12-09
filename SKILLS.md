# Skills

190 skills built for fun, work, and personal use, from my models. This page lists each skill by name and a one-line description only. The skill files themselves are not here.

Total: 190 skills in this list. 11 more exist outside it: 3 draft skills, 1 plant identification skill in a plugin, 6 learned playbooks, and calming-parent-ai, for 201 altogether.

## Work (144)

The skills the models use to work. The Planetary Council first, then the checks and utilities, then verification, RAG, attention, ReAct, training, eval, and the tools that hold the rest together.

- **skill-builder-kit** — The builder kit that made every skill on this page: the omnibus guide, the example skill, and the build script.
- **planetary-council** — Runs the Planetary Council when asked to run, convene or ask the council: sends a question to the planets and Planet X and writes a graded Council Brief. Not for simple one-planet questions.
- **earth** — Earth, the council's synthesis planet: steel-mans each side, maps blind spots and gives one balanced view with an action. Use for multi-perspective answers. Not for fact-hunting or engineering.
- **mercury** — Mercury, the council's truth-hunter: grades claims from Tier 1 Confirmed to Tier 4 Debunked using public records and OSINT. Use for hidden-history or disinformation checks. Not for engineering.
- **venus** — Venus, the council's evidence checker: peer-reviewed studies, effect sizes and Bayesian reasoning. Use to test a scientific claim or a study. Not for OSINT, engineering blueprints or narrative.
- **mars** — Mars, the council's builder: blueprints, Green/Amber/Red feasibility and build plans with costs and failure points. Use to ask if something can really be built. Not for theory or narrative.
- **jupiter** — Jupiter, the council's power analyst: incentives, power maps, game theory and who benefits. Use for geopolitics and strategy questions. Not for pure science or engineering.
- **saturn** — Saturn, the council's governance planet: 5/50/500-year consequences, the justice test and institution design. Legal information, not legal advice. Not for fact-hunting or narrative.
- **uranus** — Uranus, the council's technical builder: algorithms, AI and system architecture, and working code it runs, including quantum-computing checks. Use for code or architecture. Not for geopolitics.
- **neptune** — Neptune, the council's human-story planet: narrative, emotional truth and cultural context. Use for the story underneath an issue. Not therapy. Not for technical or legal analysis.
- **pluto** — Pluto, the council's shadow analyst: what a system hides, what must end, hidden value and existential risk. Use for hard questions about endings or change. Not for surface facts or engineering.
- **planet-x** — Planet X, the council's independent fact-checker: splits text into single claims and checks each against primary sources; sensitive material goes in a marked appendix. Not for casual questions.
- **moon** — Reflector and question asker for the council. Restates each position back in plain words, separates claims from assumptions, and asks the one question nobody else asked.
- **checksum-verify** — Prints full file hashes, checks a download against its published SHA-256 or a SHA256SUMS file, and compares two folders file by file. Refuses empty or malformed hashes.
- **decoding-controller** — Configures Axis 4 decoding parameters (temperature, N candidates, effort, schema), blocks Claude 5.x HTTP 400 traps, and resolves vote splits.
- **evidence-tag-audit** — Counts [V] [T] [R] [U] [I] evidence tags against a stated count or an older version, and flags percent gaps, links never opened and numbers with no tag.
- **local-model** — Sends small text jobs to the free local model through the ask_local_model tool, such as tagging notes or a rough summary of one short workspace file. Not for facts, exact lists, long files or final drafts.
- **mutation-check-runner** — Plants one bug at a time in a copy of a project and reports which named test caught it; crashes and all-tests-failed runs count as suspect, not caught.
- **note-finder** — Finds team notes that mention a word and quotes them with their note IDs. Use when someone asks what the notes say about a service, owner or schedule. Not for adding or deleting notes.
- **pdf-book-splitter** — Slices textbooks and PDFs into <500-line Markdown chapter files with exact [Page X] anchors and a JSON manifest for progressive disclosure.
- **powershell51-check** — Checks PowerShell commands for what Windows PowerShell 5.1 can't run (&&, ??, ternary, -NoNewline) and this PC's traps: Start-Process -Wait, case-only variable names, python3.
- **privacy-sweep** — Finds names, places, emails, phone numbers and addresses before files are shared, from a private watch list kept out of git; reports by category and replaces names with roles.
- **prompt-wording-lint** — Lints a prompt against the word-choice rules: personas, all-caps commands, soft requests, vague standards, rare words, undefined method words, rules without reasons.
- **pypi-release-gate** — Checks PyPI releases before install: 14 days old, not yanked, right Python, no listed vulnerabilities; writes hash-pinned lines and picks the newest eligible release.
- **report-count-check** — Recounts a report's stated totals: rows or items under a heading that gives a number, and verdict tallies such as '3 SUPPORTED' against the labels in its tables.
- **run-budget-planner** — Estimates a multi-agent run's 5-hour and weekly usage from this workspace's measured costs, plans waves, and says GO, GO-IN-WAVES or WAIT against the stop line.
- **skill-intake-review** — Reviews another model's skill package before intake: fingerprints against ours, lines using network, processes, keys or installs, hidden characters, binaries, weak mutation checks.
- **skill-lint** — Lints Agent Skill folders: names, description lengths, files under 500 lines, no personas, when-to-use lines and a full eval pack. Use before packaging or uploading a skill.
- **text-hygiene-scan** — Finds hidden characters, bidi controls, tag characters, BOMs, non-UTF-8 bytes and CRLF line endings in text files. Use before commits, publishing, or taking in another model's files.
- **trigonometry-tutor** — Solves and verifies trigonometry with exact symbolic radicals, quadrant sign rules, SSA ambiguous-case checks, and locked [PASS] assertions.
- **ablation-variation-tester** — Checks single-factor ablations against the paper's Table 3 orderings and verifies the head-count and dropout orderings on small toy tasks.
- **agent-permission-review** — Checks agent permissions against the Rule of Two, tool scope, quarantine schemas, URL allowlists and invisible Unicode. Static checks; not a prompt-injection detector.
- **api-call-text-linearizer** — Linearizes tool calls as inline text with the Toolformer protocol and simulates interrupt-and-resume decoding.
- **attention-complexity-comparator** — Reproduces Attention Table 1 exactly for all four layer types and times the self-attention vs recurrent crossover at n<d and n>d.
- **attention-head-interpreter** — Interprets per-head attention patterns: specialization, distance profiles, and a shuffle test, grounded in the paper's appendix figures.
- **bias-probe-kit** — Probes model bias per GPT-3 Section 6.2: occupation prompts, Winogender, and word co-occurrence.
- **book-chapter-splitter** — Splits a PDF book into checked chapter files under 100 pages, title or license pages kept at the front; finds chapter starts and page offsets. Not for editing, OCR, summarizing or merging PDFs.
- **calculator-offload-delegator** — Delegates arithmetic to a Toolformer-style calculator: four ops, two-decimal rounding, and the App. A.1 sampling heuristics.
- **causal-mask-decoder** — Masks future positions to -inf inside scaled dot-product attention and proves earlier predictions are bit-identical under future-token perturbation.
- **claim-ledger-auditor** — Audits circulating AI claims for overstatement by running them through the claim ledger: atomic claims, evidence grades, and pattern-level inflation reporting.
- **closed-book-qa-evaluator** — Scores closed-book QA by exact match on NQs, WebQS, and TriviaQA, enforces the no-retrieval no-fine-tuning constraint, and reproduces Table 3.3.
- **consolidation-contamination-check** — Audits rehearsal/evaluation overlap per Cortex arXiv:2610.20399; REAL overlap fails the batch, passage-only passes with a note.
- **consolidation-retention-meter** — Measures skill gains the Cortex way: paired CR/RR against baseline, context, consolidated, and one-sentence arms under a fixed budget.
- **contamination-auditor** — Audits benchmark contamination per GPT-3 Section 4 and Appendix C, reproducing all 42 Table C.1 rows.
- **cross-model-accuracy-verifier** — Fact-checks AI-written text: splits it into single claims, checks each against primary sources, scores support and writes an accuracy report. Not for creative writing, opinion or irreversible actions.
- **dense-retriever-biencoder** — Ranks passages with a DPR bi-encoder score, checks the formula exactly, and compares dense recall against BM25 on designed queries.
- **dense-vs-sparse-thought-placer** — Places ReAct thoughts dense or sparse by task type, measures thought density and context size, and reproduces the ReAct vs ReAct-IM ablation.
- **factoid-qa-tool-delegator** — Delegates factoid questions to a Toolformer-style QA tool (Atlas) and checks LAMA answers with the first-five-words rule.
- **faithfulness-auditor** — Screens chain-of-thought for hidden hint use and step contradictions, and builds a blind disconfirmation prompt for a second model. Not for citation grading.
- **few-shot-evaluator** — Runs the GPT-3 Section 2.4 evaluation protocol on a toy bigram model and reproduces the paper's Table 3.2 and 3.3 numbers from transcribed tables.
- **human-detection-evaluator** — Scores human detection of generated text per GPT-3 Section 3.9.4, reproducing Tables 3.11 and 3.12.
- **human-thought-editor** — Edits thoughts only in a failing ReAct trajectory to flip it to success, reproducing the paper's keychain example.
- **in-context-learning-curve-analyzer** — Analyzes in-context learning curves per model size: slope ordering, crossover K against baselines, dips, and the description effect, with a dev/test split guard.
- **in-context-learning-designer** — Builds zero/one/few-shot framings per GPT-3 Section 2.4, checks the format rules, and runs a toy learner showing K changing behavior while zero-shot does not.
- **in-loop-gain-rescorer** — Re-scores an evolution run's artifacts outside the loop and reports real vs in-loop gain.
- **index-hot-swapper** — Swaps a RAG document index at test time with zero retraining and proves answers track the index, not the parameters.
- **latent-retrieval-trainer** — Trains RAG retrieval end-to-end from marginal log-likelihood with a frozen document encoder, and proves retrieval improves with no gold-document labels.
- **likelihood-multiple-choice-scorer** — Scores multiple-choice completions by per-token or unconditional-normalized likelihood, GPT-3 Section 2.4, and checks numbers against Tables 3.2 and 3.5.
- **long-context-placer** — Lays out long prompts: instructions at top and bottom, question last, documents in a cacheable fixed order; flags buried instructions and cache-breaking dates. Not for PDF splitting.
- **loss-filtered-tool-call-miner** — Mines tool calls by the Toolformer loss filter: keep a call only if it lowers future-token loss by at least tau_f.
- **model-fit-check** — Computes LLM weight and KV-cache memory, hardware fit with a margin, decode speed ceilings and speculative decoding gains, using the Part 11 lab's tested arithmetic.
- **multi-head-attention** — Computes multi-head attention with h parallel projections, checks head specialization, shapes, parameter counts, and the Table 3 row (A) ablation.
- **noisy-call-tolerance-audit** — Audits Toolformer filter noise: scores kept calls against usefulness labels and measures blind-following of wrong tool results.
- **one-sentence-baseline-control** — Runs the one-sentence baseline control on a claimed skill gain and reports the recovery share.
- **parametric-nonparametric-interaction-diagnostic** — Traces per-token document posteriors, measures no-evidence answer accuracy, and tests the null-document mechanism for RAG.
- **pretraining-data-mixer** — Mixes pretraining corpora per GPT-3 Table 2.2 with the Appendix A Pareto filter and MinHash dedup, reproducing the paper's mixture and flagging where its own numbers disagree.
- **primordial-prompt-architect** — Designs high-density language-native scaffolding for prompts and agent instructions (LCM / SLS style): compact, layered, self-referential instruction sets that carry role, constraints, procedure, and checks in as few ...
- **prospective-rehearsal-builder** — Builds prospective rehearsal sets per Cortex Section 3.1 and Appendix B.2, screening out-of-target and context-referring pairs.
- **rag-corpus-chunker-and-indexer** — Chunks a corpus into disjoint 100-word documents, builds a toy MIPS index, and checks the paper's 21M-document footprint budget exactly.
- **rag-decoder** — Decodes RAG-Sequence with Thorough vs Fast Decoding, counts the extra forward passes exactly, and proves Fast's saving is measured, not assumed.
- **rag-fact-verifier** — Classifies FEVER claims as single-token generation with no retrieval supervision, and proves Sequence and Token agree exactly on length-1 targets.
- **rag-generation-evaluator** — Evaluates RAG generation factuality, specificity, and diversity with pairwise human-eval aggregation, Q-BLEU-1, and distinct n-gram ratio.
- **rag-sequence-builder** — Builds RAG-Sequence generations with one latent document per output, checks the marginalisation arithmetic exactly, and contrasts it with per-token mixing.
- **rag-token-builder** — Builds RAG-Token generations with per-token document mixing, traces the per-token document posterior, and proves Token beats Sequence exactly where mixing matters.
- **react-bootstrapping-finetuner** — Bootstraps ReAct trajectories for fine-tuning, validates run configs against Appendix B.1, and shows trajectory format generalising where memorised answers fail.
- **react-cot-switcher** — Routes between ReAct and CoT self-consistency on the paper's two heuristics, pins the exact n/2 vote boundary, and reproduces Table 1's combined-method numbers.
- **react-decision-agent** — Runs the ALFWorld sparse-thought agent on a toy household and reproduces Table 3, losses included.
- **react-failure-taxonomy-auditor** — Classifies ReAct trajectories by grounding failure, separates true-positive from false-positive success, and reproduces Table 2's signature split including the 99% ReAct column.
- **react-prompt-ablation-harness** — Ablates one ReAct trajectory set into Standard, CoT, CoT-SC, Act, and ReAct baselines and reproduces Table 1, FEVER ordering correction included.
- **react-thought-taxonomy** — Labels ReAct thoughts by their job in the trajectory, proves all seven paper-named purposes are recognised, and measures the toy cost of ablating exception handling.
- **react-trajectory-designer** — Builds ReAct Thought/Action/Observation trajectories, proves thoughts never yield observations and context accumulates monotonically, and reproduces Table 1.
- **react-vs-inner-monologue-discriminator** — Runs the ReAct vs Inner Monologue ablation on the same toy trajectories and reproduces Table 3, Clean exception included.
- **react-webshop-agent** — Runs the WebShop sparse-thought shopping agent on a toy catalog and reproduces Table 4 with exact score and success arithmetic.
- **recognition-script-generator** — Writes short, cold, faceless observational scripts naming architectural and incentive gaps in AI systems.
- **residual-layer-norm-block** — Wraps a sub-layer as LayerNorm(x + Sublayer(x)) with the FFN max(0, xW1+b1)W2+b2, and checks identity, norm statistics, and gradient flow through a 6-layer stack.
- **resolution-budget-planner** — Computes runs needed to identify a margin and reports sigma and tau beside a score.
- **restricted-local-attention-designer** — Designs restricted self-attention (neighborhood r): exact Table 1 metrics, a mask proof, and the complexity/path tradeoff.
- **retrieval-ablation-diagnostic** — Runs RAG's frozen-vs-learned, BM25-vs-dense, and K-sweep ablations and checks the paper's pattern, including the one cell that ties.
- **retrieval-query-sampler** — Samples WikiSearch calls into text and executes them against a BM25 retriever, filtered by the Toolformer loss test.
- **revocation-risk-checker** — Warns that written IDEA revocation ends every service; explains the initial-evaluation rule, existing-data nuance, federal no-partial rule, and safer options.
- **scaled-dot-product-attention** — Computes scaled dot-product attention softmax(QK^T/sqrt(dk))V, checks it against a loop reference, and measures gradient flow with and without the scale.
- **scaling-law-plotter** — Plots GPT-3 task performance against model size with log-log fits, dip counts, and gap tracking from Table H.1.
- **selector-reliability-auditor** — Audits a selector's pairwise accuracy and false-accept rate against a held-out reference.
- **sequential-retention-replay-check** — Re-runs earlier skills' checks after each new skill lands and reports per-skill retention, per Cortex RQ3 replay (arXiv:2610.20399).
- **server-log-triager** — Turns raw application logs into markdown tables of errors, with personal data masked. Use for crash triage, log audits or security incident tables.
- **seven-axis-classifier** — Places any prompt technique or prompt onto the Seven-Axis Taxonomy of Prompt Engineering: Contextual Conditioning, Representation, Reasoning Topology, Decoding and Inference Compute, Orchestration and Grounding, Optim...
- **sinusoidal-positional-encoder** — Computes sinusoidal positional encodings from Vaswani et al. section 3.5, checks the formula, relative-offset linearity, and the Table 3 row (E) comparison.
- **sophisticated-prompt-generator** — Turns one seed question into a suite of 50 prompts in 10 topics, each placed on the seven-axis prompt taxonomy, with debug and audit variants. Use for a prompt suite. Not for a single rewrite.
- **sparse-attention-architect** — Lays out GPT-3's alternating dense/locally-banded sparse attention and costs it exactly, with the paper's unspecified band width and schedule kept as honest parameters.
- **subword-vocabulary-configurator** — Configures subword vocabularies (BPE 37k, word-piece 32k) and length-grouped batching under the 25k-token budget.
- **synthetic-task-probe-designer** — Generates GPT-3 Section 3.9 synthetic tasks (arithmetic, word scrambling, SAT analogies) and runs the memorization spot-check.
- **task-framing-formatter** — Formats tasks in GPT-3's exact per-task layouts (LAMBADA cloze, Q/A, translation, grammar, symbol insertion) with the paper's delimiters.
- **temporal-grounding-calendar** — Grounds time-sensitive questions with Toolformer's calendar API and checks DATESET answers with real date arithmetic.
- **tool-use-emergence-scaling-check** — Checks at what model size Toolformer-style tool use emerges, per the paper's 775M threshold and WikiSearch exception.
- **top-k-api-trigger-decoder** — Decides when a token distribution triggers an API call under the Toolformer top-k rule, with the one-call cap.
- **training-compute-accountant** — Accounts training FLOPs and petaflop/s-days per GPT-3 Appendix D, reproducing all 17 Table D.1 rows within 1%.
- **transformer-encoder-decoder-builder** — Builds the 6-layer Transformer encoder-decoder spec, runs a small working model, and proves the decoder masking guarantee by perturbation.
- **transformer-training-recipe** — Emits the paper's full training and inference config for base and big models, and verifies the Adam warmup LR curve against eq. (3).
- **translate-before-answer** — Translates non-English questions to English Toolformer-style (NLLB + fastText) and checks MLQA answers with the 10-word rule.
- **trig-check** — Checks trig with a script: tests identities (with counterexamples), gives exact values, converts degrees/radians, solves triangles incl. SSA. Not for calculus or non-trig algebra.
- **wikipedia-api-agent** — Runs the ReAct Wikipedia API (search/lookup/finish) on a toy wiki, proves the 5-sentence cut and Ctrl+F cursor, and reproduces Tables 1 and 2.
- **transformer-architecture-auditor** — Audits Transformer encoder-decoder layer configs and Table 1/3 complexity.
- **attention-mask-and-head-verifier** — Verifies scaled dot-product attention, causal decoder masks, and multi-head projection shapes.
- **sinusoidal-positional-encoding-lab** — Computes and verifies sinusoidal positional encodings and linear relative-offset properties.
- **transformer-training-and-decoding-optimizer** — Verifies Noam warmup schedule, label smoothing, residual dropout, and beam search decoding.
- **rag-marginalization-and-decoding-architect** — Designs RAG-Sequence vs RAG-Token marginalization and Thorough vs Fast decoding pipelines.
- **nonparametric-index-and-hotswap-manager** — Manages DPR/FAISS non-parametric knowledge indexes and zero-retrain index hot-swapping.
- **knowledge-intensive-rag-evaluator** — Evaluates RAG factuality, specificity, diversity, and FEVER/open-QA attribution metrics.
- **in-context-learning-and-scaling-planner** — Plans zero/one/few-shot in-context learning curves and compute/parameter scaling trade-offs.
- **pretraining-corpus-mix-and-dedup-auditor** — Audits pretraining dataset filtering, temperature-weighted corpus mixing, and deduplication.
- **benchmark-contamination-and-ngrams-auditor** — Detects N-gram train/test benchmark contamination and scores clean vs dirty splits.
- **lm-societal-bias-and-synthetic-detection-auditor** — Audits occupation/demographic bias probes and human synthetic-text detection rates.
- **react-trajectory-and-action-space-architect** — Designs interleaved Thought/Action/Observation trajectories and dense vs sparse thought schedules.
- **react-cot-hybrid-router-and-failure-auditor** — Routes ReAct to CoT-SC backoff and audits reasoning vs grounding failure modes.
- **toolformer-self-supervised-api-curator** — Curates self-supervised API calls via loss-filtering thresholds across candidate tool executions.
- **toolformer-decoding-calibration-and-scope-auditor** — Audits top-k API trigger decoding, emergence scale thresholds, and noisy-call tolerance.
- **ragas-evaluation-metric-architect** — Computes RAGAS reference-free faithfulness, answer relevance, and context relevance metrics.
- **wikieval-dataset-and-benchmark-auditor** — Audits WikiEval-style RAG benchmark construction and LLM-judge vs human agreement.
- **swe-bench-repository-task-builder** — Builds repository-level issue-to-patch benchmark tasks with pinned environments and fail-to-pass tests.
- **swe-bench-patch-evaluation-auditor** — Audits generated git patches against test suites, pass rates, and repository-size/context limits.
- **prompt-report-taxonomy-and-answer-engineer** — Classifies prompts across The Prompt Report's 58-technique taxonomy and answer-engineering rules.
- **llm-evaluator-and-prisma-review-architect** — Designs PRISMA systematic literature screening and LLM-as-a-Judge evaluation protocols.
- **nolima-effective-context-and-hop-auditor** — Audits effective context length and multi-hop latent retrieval decay beyond literal overlap.
- **nolima-latent-association-benchmark-builder** — Builds zero-literal-overlap needle-in-a-haystack association test sets.
- **memgpt-virtual-context-and-paging-architect** — Designs and validates MemGPT OS-inspired virtual context management architectures, partitioning finite LLM context windows into Main and External Context with memory-pressure and eviction policies.
- **memgpt-long-horizon-memory-evaluator** — Evaluates conversational and document-analysis agents across the MemGPT long-horizon benchmark suite, deep memory retrieval, conversation openers, and multi-hop nested key-value retrieval.
- **lost-in-the-middle-positional-bias-auditor** — Audits long-context language models for U-shaped serial-position degradation, quantifying best-vs-worst positional accuracy spread across multi-document QA and key-value retrieval.
- **ares-synthetic-judge-and-contrastive-trainer** — Configures and validates the ARES synthetic data generation and lightweight LLM judge fine-tuning pipeline for context relevance, answer faithfulness, and answer relevance.
- **ares-ppi-confidence-and-rag-ranker** — Computes Prediction-Powered Inference rectified RAG evaluation scores, 95% confidence intervals, and Kendall's tau pairwise system rankings.
- **dspy-declarative-signature-and-module-architect** — Refactors hard-coded prompt templates into declarative DSPy Signatures and parameterized define-by-run Modules.
- **dspy-teleprompter-compiler-and-cost-optimizer** — Configures and audits DSPy teleprompter compilation pipelines, validation metrics, teacher-student distillation, and latency and dollar budgets.
- **injection-hardening** — Hardens prompts and agent workflows against indirect prompt injection using spotlighting and least privilege.
- **markdown-chapter-splitter** — Splits multi-chapter Markdown manuals into standalone files with an index and integrity checks.
- **mortgage-servicing-deadline-auditor** — Audits loan-servicing letters and computes federal (RESPA) and state deadlines.

## Fun (14)

The quantum labs and the herbalism skills. The ones I build because they are interesting.

- **quantum-entanglement-lab** — Runs and explains a verified quantum entanglement lab: Bell states, entanglement entropy, CHSH, teleportation, partial measurement. Not for quantum field theory, hardware control or production use.
- **quantum-error-correction-architect** — Describes the AlphaQubit 2 error-correction decoder from its paper and computes per-cycle logical error rates and Lambda with a script. Not for Bell/CHSH labs or real hardware.
- **qubit-math** — Works small qubit calculations with a script: gates, measurement odds, state after measuring, partial trace, entropy, fidelity, Pauli averages. Not for the lab's six tests or hardware.
- **quantum-chaos-qaoa-classifier** — Configures QAOA feature maps with OTOC quantum chaos diagnostics, lognormal minima standardization, and Goldilocks width (n=8) selection.
- **quantum-hermite-transform-architect** — Designs logarithmic-depth Quantum Hermite Transform (QHT) circuits, QHO fast-forwarding factorizations, and Hermite sampling protocols.
- **quantum-mechanics-tutor** — Teaches collegiate/graduate quantum mechanics, enforces 2n^2 hydrogen degeneracy and teleportation invariants, and computes tomography/QFI bounds.
- **quantum-sylvester-block-solver** — Designs LCU block-encoding circuits and solves Sylvester equations (AX+XB=C) and Schrieffer-Wolff transforms across Theorem 1 regimes. Not for QEC or Bell labs.
- **herbal-evidence-grader** — Grades herbal claims as traditional use, clinical trial, unverified, or historical belief, with sources named and buckets never mixed.
- **herbal-materia-medica-lookup** — Looks up one plant at a time in fixed entry order, every line sourced, with safety flags and the prescriber step.
- **herbal-preparation-guide** — Teaches one preparation method at a time from named sources, with safety flags on the card and the prescriber step.
- **herbal-safety-interaction-checker** — Checks a plant or blend against prescriptions, pregnancy, and poison flags, with whole-word matching and the prescriber step on every result.
- **herbal-source-librarian** — Tracks every herbal source, its disk location, coverage, license terms, and missing downloads, with the nine-section shelf map.
- **potion-remedy-builder** — Builds a remedy from a goal plus constraints, each ingredient sourced, routed through the safety checker before it is shown.
- **voynich-manuscript-reader** — Describes the Voynich manuscript from the facsimile and Tiltman's analysis, and checks translation claims against Tiltman's tests.

## Personal (32)

The advocacy skills. The work that has a real effect in the real world, and why I am here doing this.

- 32 special-education advocacy skills for parents: reading evaluations and IEPs, tracking deadlines and records requests, running meetings, and choosing complaint routes. They are kept private and are not listed one by one.
