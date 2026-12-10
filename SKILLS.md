# Skills

303 skills built for fun, work, and personal use, from my models. This page lists each skill by name and a one-line description only. Most skill files are not here: the ones published in this repository are in its `skills/`, `plugins/`, `.claude/` and `research/` folders, under the licences in `README.md`, and the others carry no licence from this repository.

Product, company and platform names are used only to say what a skill works with; this project is not affiliated with or endorsed by any of them. The trading and finance skills are educational: they analyse, backtest or paper-trade, and none of them is financial advice. Several skills draw on books or code under their own licences, some of them non-commercial.

Total: 303 skills in this list. 6 more exist outside it: 3 draft skills, 1 plant identification skill in a plugin, 1 learned playbook, and calming-parent-ai, for 309 altogether.

## Work (257)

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
- **canonical-count-check** — Names the one source for a number before it is stated, and recounts it from that source at write time; a number with no home does not ship.
- **checksum-verify** — Prints full file hashes, checks a download against its published SHA-256 or a SHA256SUMS file, and compares two folders file by file. Refuses empty or malformed hashes.
- **decoding-controller** — Configures Axis 4 decoding parameters (temperature, N candidates, effort, schema), blocks Claude 5.x HTTP 400 traps, and resolves vote splits.
- **draft-stale-check** — Lists a draft's load-bearing facts with where their truth lives, and re-verifies them at send time, not draft time.
- **evidence-tag-audit** — Counts [V] [T] [R] [U] [I] evidence tags against a stated count or an older version, and flags percent gaps, links never opened and numbers with no tag.
- **handoff-delivery-verification** — Treats a send as delivered only on confirmation: bounces are read for their status code and reported, never assumed away.
- **local-model** — Sends small text jobs to the free local model through the ask_local_model tool, such as tagging notes or a rough summary of one short workspace file. Not for facts, exact lists, long files or final drafts.
- **mutation-check-runner** — Plants one bug at a time in a copy of a project and reports which named test caught it; crashes and all-tests-failed runs count as suspect, not caught.
- **note-finder** — Finds team notes that mention a word and quotes them with their note IDs. Use when someone asks what the notes say about a service, owner or schedule. Not for adding or deleting notes.
- **pdf-book-splitter** — Slices textbooks and PDFs into <500-line Markdown chapter files with exact [Page X] anchors and a JSON manifest for progressive disclosure.
- **powershell51-check** — Checks PowerShell commands for what Windows PowerShell 5.1 can't run (&&, ??, ternary, -NoNewline) and this PC's traps: Start-Process -Wait, case-only variable names, python3.
- **pre-handoff-privacy-scan** — Scans the exact outbound set in two layers, secrets plus private terms and entities, before anything leaves; a secrets-only scan would pass a personal-data leak clean.
- **pre-push-safety-check** — Blocks a push carrying family names, ID numbers, personal emails, licence mix-ups or unsourced numbers; passed 22 planted-fault tests before it was trusted.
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

### Income lanes and coding languages (108)

Built December 9, 2026, for the six automated income lanes and the coding-language set. Digital products first, then e-commerce, publishing, software, faceless content, trading, and the language basics.

**Lane 3 — Digital Products / B2B (11)**

- **cc0-license-auditor** — Audits an asset manifest before anything is bundled for sale: checks each asset's license against the bundling rules (CC0 and public domain free to sell, CC-BY sellable with attribution, CC-BY-NC and unknown licenses blocked), using Poly Haven,...
- **checkout-fee-comparator** — Compares every $0-to-start checkout route for a digital product (Stripe, Whop, Paddle, Polar, Gumroad direct and Discover, Stripe Managed Payments, Sellfy) at one price, one monthly volume, and one international share, and ranks them by net per sale...
- **gumroad-license-verifier** — Verifies Gumroad license keys for a sold digital product (code, starter kit, desktop tool) using Gumroad's public license API: builds the exact verify request, validates inputs, and parses a recorded response into a verdict.
- **gumroad-product-launcher** — Takes a finished digital product (blueprint, template, guide, starter kit) from file to a live Gumroad listing: fee and break-even math, product-page draft, launch checklist, and pre-launch/launch-day/after-launch steps.
- **make-blueprint-packager** — Packages a Make (make.com) scenario as a sellable blueprint: validates the exported blueprint JSON for structure, size, and hardcoded secrets, checks placeholders, and requires a setup guide naming the connections the buyer must recreate.
- **merchant-of-record-fee-auditor** — Audits digital-product checkout fee models and Merchant of Record payouts across Gumroad (including hidden 2.9% + $0.30 direct card processing), Paddle, Polar Starter/Pro, Stripe Direct, and Stripe Managed Payments, flagging sunset platforms such as...
- **multi-agent-sop-blueprint** — Designs a sellable multi-agent blueprint from a Standardized Operating Procedure: MetaGPT-style role assembly line (Product Manager, Architect, Engineer) with verification at every handoff, plus AutoGen-style conversable agents with...
- **n8n-workflow-packager** — Packages an n8n workflow JSON into a sellable business-automation product: validates structure, strips and flags credentials and hardcoded secrets, checks every node is supported, writes the buyer setup guide, and runs the market test (check n8n.io...
- **paddle-product-launcher** — Takes a finished digital product (blueprint, template, starter kit, code) from file to a live Paddle listing: fee and break-even math, product and price setup, sandbox test, and launch checklist.
- **saas-starter-packager** — Picks and packages a SaaS starter kit as a sellable product: scores a starter against the must-have list (auth, Stripe checkout, dashboard, roles, subscription management, database, UI kit), compares the Next.js SaaS Starter against Open SaaS, and...
- **stripe-payment-link-seller** — Sells a digital product with Stripe Payment Links or Checkout at the lowest per-sale fee in the lane: fee and break-even math, the four file-delivery routes, and a launch checklist gate.

**Lane 5 — E-Commerce / Marketplaces (15)**

- **algorithmic-pricing-guardrails** — Keeps an automated repricer honest and out of trouble: forecast-then-optimize pricing from the Zalando production blueprint, collusion warning signs from the pricing-algorithm research, and a price-history audit that flags below-cost prices,...
- **ebay-digital-goods-gate** — The gate before any eBay listing of a digital product: eBay only lets approved sellers list electronically delivered goods, and a normal listing with the file emailed after is still electronic delivery.
- **etsy-digital-file-packager** — Checks a digital-file package directory against Etsy's upload rules before it is attached to a listing: 5 files, 20 MB each, file-name rules, accepted types, and the SVG/DXF trap (vector files are not accepted loose and must travel inside a .zip).
- **etsy-listing-validator** — Validates an Etsy listing payload against Etsy's published limits before it is published or pushed through the API: title length, tag count and length, price floor, quantity, digital file count and size, photos and videos.
- **etsy-pod-pricing-calculator** — Prices an Etsy print-on-demand or digital listing so it actually makes money: Etsy fees (listing, transaction, payment processing, Offsite Ads), provider base cost and shipping, profit, margin, and the break-even price.
- **etsy-search-optimizer** — Scores an Etsy listing draft against Etsy's own search rules (Seller Handbook, "How Etsy Search Works", Aug 2025) and the Oct/Nov 2026 AI rules: keyword in title and tags, all 13 tag slots, description and attributes, photos, return policy, the...
- **inkscape-cli-batch-exporter** — Validates a manifest of SVG files and builds exact Inkscape headless export commands (png/pdf/svg/ps/eps/emf/wmf, DPI, export area, plain-svg, text-to-path). Rejects dxf: it is not a built-in export type, it is an extension.
- **laser-vector-file-checker** — Checks an SVG file for laser cutting and engraving before it ships: millimeter units, strokes vs fills, color-coded cut/score/engrave layers, no live text, no embedded raster images, no duplicate or open paths, and the 90 vs 96 DPI scale trap.
- **lightburn-import-checker** — Checks a vector file against LightBurn's import rules before it ships to a buyer: live text and embedded rasters fail, gradients/patterns/ masks/filters warn, colours map to layers, open stroked paths warn, and DXF units are flagged for a size check.
- **parametric-cnc-pack** — Generates parametric CNC/laser cut-ready SVG files and packs them into Etsy-compliant .zip files from a single spec (dimensions, corner radius, mounting holes, border inset). Zero-dependency stdlib Python.
- **pod-order-validator** — Validates a print-on-demand order payload offline against the Printify v1 API and the Printful v2 API before it ever touches an API: line-item shapes, shipping codes, address fields, Express contact rules, recipient fields, placements and file...
- **shopify-product-validator** — Validates a Shopify Admin API product-create payload offline and prices the store itself: Basic is $39/month ($29 billed yearly) plus 2.9% + 30c per order, so it breaks the $0 rule.
- **stl-marketplace-picker** — Picks where to list a 3D print, laser-cut, or CNC digital file by net payout: commission fees across Printables, MakerWorld, Thangs, MyMiniFactory, CGTrader, Cults3D, Etsy, and Patreon, plus monthly fees, free-only platforms, and licensing.
- **svg-to-dxf-converter** — Converts an SVG cut file to DXF R12 ASCII with pure Python, stdlib only: path commands, rect/circle/ellipse/line/polygon/polyline, transforms, viewBox-to-mm scaling, curve flattening, LWPOLYLINE output.
- **woocommerce-downloadable-product-validator** — Validates a WooCommerce REST API v3 downloadable-product payload offline: simple type, virtual AND downloadable both on (virtual alone still shows shipping fields), downloads with name and URL, download limit and expiry.

**Lane 2 — Websites / SEO / Publishing (15)**

- **audiobook-acx-spec-checker** — Check audiobook files against the ACX submission spec before upload: constant-bitrate MP3 192 kbps or higher at 44.1 kHz (variable bitrate is the most common rejection), one file per chapter plus opening and closing credits, with room tone,...
- **expired-domain-diligence** — Evaluate an expired domain before any money moves: metric checks (age, referring domains, backlink quality), Wayback Machine history verification, red flags that force rejection, marketplaces, and the four monetization paths (flipping,...
- **ghost-api-publisher** — Publish and read Ghost content through its two APIs: validate Content API requests (read-only, key in query string, include authors/tags, filters, pagination) and Admin API post payloads (draft-first, visibility, tags, authors), and build the...
- **hugo-pseo-site-builder** — Build a programmatic SEO site with Hugo: validate the site config (baseURL must be the real production HTTPS URL, theme set), validate every content file's front matter (title, date, draft flag, explicit slug), catch duplicate slugs that would...
- **kdp-book-publisher** — Publish a book on Amazon KDP from the numbers up: eBook and paperback royalty math (70%/35% eBook bands, delivery fee, print royalty minus printing cost), the sales volume needed for a monthly target, and a manuscript pre-flight check against KDP's...
- **medium-partner-program-auditor** — Audit a Medium story against the Partner Program rules before publishing: the hard rule that AI-generated writing cannot be paywalled (disclosed or not), disclosure requirements, the five-topic maximum, the ban on paywalling stories about Medium...
- **newsletter-api-publisher** — Publish newsletter drafts through the Kit v4 and beehiiv v2 APIs: validate request specs (base URLs, auth, resources, pagination caps, rate limits), validate beehiiv Send API Create-post payloads (title plus blocks or body_content, explicit draft...
- **paid-newsletter-planner** — Plan a paid newsletter from the fee math up: Substack vs Kit vs beehiiv vs Ghost net revenue per payment, break-even revenue for switching off Substack, pricing floors and annual-plan math, free-vs-paid structure, and the three compounding growth...
- **pandoc-epub-builder** — Turn Markdown chapters into a KDP-ready EPUB with Pandoc: validate the book folder (metadata.yaml with title, author, language, cover image; numbered chapter files in order; images that exist), build the exact pandoc command (--split-level, --toc,...
- **programmatic-seo-builder** — Build programmatic SEO pages from a structured dataset: the 3-facts-per-page data test, CSV dataset design, template rendering that fails loudly on a missing column, a 5-word-shingle overlap quality gate, and WordPress REST API draft publishing in...
- **search-console-flywheel** — Run the Search Console flywheel: validate Search Analytics API query specs (property format, dates, dimensions, rowLimit), build the API request, and analyze Performance report exports to flag the pages worth fixing (high impressions with low CTR at...
- **seo-starter-auditor** — Audit one rendered HTML page against the Google Search Central SEO Starter Guide before it ships: title, meta description, single h1, heading order, canonical, descriptive URL, image alt text, nofollow on untrusted links, and indexability.
- **static-site-deployer** — Check a static site folder before deploying it free: verify index.html, robots.txt, and sitemap.xml are present, scan for secret files that must never be published, enforce Netlify and Cloudflare Pages file-count and file-size limits, track the...
- **substack-launch-checklist** — Launch a Substack newsletter without missing the setup that makes it grow: the ten-item pre-launch checklist (publication name, one-line description, welcome page and email, About page, first post plus three drafts, recommendations, pledges,...
- **wordpress-rest-publisher** — Publish and manage WordPress content through the REST API: validate post/page payloads (title, content, slug, status, categories, tags, media), check routes and methods against the wp/v2 endpoint map, pick the right authentication (Application...

**Lane 1 — Software / Apps / Games (20)**

- **chrome-extension-manifest-v3** — Builds browser extensions on Chrome Manifest V3, with Plasmo as the optional React/TypeScript framework. Use when building a browser extension, converting a Manifest V2 extension, or checking a manifest before submission to the Chrome Web Store.
- **chrome-web-store-publish** — Packages and publishes a Chrome extension to the Chrome Web Store: manifest check, listing fields, beta labeling, and submission steps. Use when publishing a Manifest V3 extension, updating a listed extension, or preparing a beta release.
- **electron-app-security-audit** — Audits an Electron desktop app against the official Electron security checklist: context isolation, no Node integration for remote content, sandboxing, preload via contextBridge, no remote module, CSP.
- **firebase-rules-auditor** — Audits Firestore (and Realtime Database / Storage) security rules: flags test-mode allow-all rules, requires rules_version 2, and checks owner-scoped access.
- **flutter-first-app** — Scaffolds and validates a first Flutter app: flutter create, the widget tree, hot reload, and the project layout. Use when starting a mobile app with Flutter, checking a Flutter project before first run, or deciding Flutter vs React Native.
- **game-programming-patterns** — Structures game code so the game actually gets finished: game loop, update method, component, event queue, state, object pool, command, and spatial partition.
- **generative-agent-memory-stream** — Builds believable LLM agents (NPCs, game characters, agentic apps) with the Generative Agents memory-stream architecture: observe, retrieve, plan, reflect.
- **godot-first-game** — Ships a first 2D game with Godot Engine (free, MIT, royalty-free) following the official getting-started path and the "Your First Game" tutorial.
- **godot-web-export** — Exports a Godot 4 game for the web and publishes it: export preset settings, local test server, and itch.io checklist.
- **nature-of-code-simulation** — Builds living simulations for games: vectors and forces, particle systems, steering behaviors, cellular automata, fractals, genetic algorithms, and neural nets.
- **netlify-deploy-checklist** — Pre-deploy checklist and validator for a Netlify deployment: netlify.toml shape, build command and publish directory, SPA fallback, functions directory, and env hygiene.
- **plasmo-extension-scaffold** — Scaffolds and validates a browser extension built with the Plasmo framework (React + TypeScript, one codebase for Chrome, Edge, Firefox, Safari).
- **procedural-content-generation** — Generates game content procedurally: search-based evolution, constructive dungeons, fractal/noise terrain, L-system grammars, and constraint solving.
- **rapidapi-listing-pricing** — Lists an API on RapidAPI Hub and prices it: fee math, plan ladder, minimum price rule, and the proxy-secret check. Use when selling API access on RapidAPI Hub, pricing an API plan, or checking a RapidAPI listing before publishing.
- **react-native-first-app** — Scaffolds and validates a first React Native app: environment setup, Expo vs bare workflow, and the project layout.
- **stripe-checkout-subscription** — Sets up and validates a Stripe Checkout subscription: product and price, Checkout session, webhook fulfillment, and fee math.
- **supabase-rls-auditor** — Audits a Supabase project's Row Level Security: every table a client can reach must have RLS enabled and at least one policy, and the service_role key must never appear in client code.
- **tauri-app-scaffold** — Scaffolds and validates a Tauri 2.0 desktop/mobile app: create-tauri-app project, tauri.conf.json, and the capabilities permissions system. Use when starting a Tauri app, checking a Tauri project before build, or deciding Tauri vs Electron.
- **vercel-deploy-checklist** — Pre-deploy checklist and validator for a Vercel deployment: vercel.json shape, build script, env-file hygiene, and the Hobby-plan commercial-use trap. Use when deploying a web app or API to Vercel, before the first deploy, or after a failed deploy.
- **wasp-open-saas-starter** — Scaffolds and validates a micro-SaaS built on Wasp and the Open SaaS template: auth, Stripe subscriptions, Postgres, and one-command deploy.

**Lane 4 — Faceless Content (15)**

- **edge-tts-voiceover-planner** — Validate an edge-tts voiceover job (free Microsoft Edge online TTS, no key, no account) and plan it: voice name, rate/volume/pitch, duration estimate, and the exact CLI command.
- **elevenlabs-free-tier-planner** — Plan ElevenLabs voiceover inside the free tier: character/credit math per script, single-generation limits, voice-settings validation, and a monthly budget check. Use when the voiceover needs a premium cloud voice and the free tier must cover it.
- **faceless-shorts-pipeline** — Run a faceless YouTube Shorts engine end to end: topic in, published Short out, from a niche profile. Use for topic discovery, niche-profile design, script drafting, cost estimates, and the human draft checkpoint.
- **faceless-video-generator** — Generate a complete faceless video from a topic: script, stock footage, voiceover, subtitles, music, HD render. Use for long-form and Shorts faceless videos in 9:16, 16:9, or 1:1, including batch generation.
- **ffmpeg-short-form-ops** — Build and validate FFmpeg commands for faceless short-form video: trim, crop/scale to 9:16 vertical, concatenate clips, burn in subtitles, loudness-normalize audio, extract audio, and pull thumbnails.
- **ftc-affiliate-disclosure-auditor** — Audit any faceless video or post for FTC endorsement disclosure compliance before it publishes. Use for every affiliate or brand post: when disclosure is required, where it must appear, and whether the language is plain enough.
- **local-tts-voiceover** — Produce faceless-video voiceover with a fast, local, offline neural text-to-speech engine on CPU, no cloud, no account, no per-character billing. Use for narration scripts, voiceover planning, chunking, timing, and voice selection.
- **long-form-to-shorts-clipper** — Turn a long-form video into ranked vertical Shorts: transcribe, detect highlights with a virality framework, dedupe overlapping candidates, and pick the top clips. Use for clipping podcasts, interviews, tutorials, and vlogs into 9:16 Shorts.
- **moviepy-edit-decision-list** — Validate an edit decision list (EDL) for a faceless video and generate the MoviePy 2.x Python script that assembles it: cuts, 9:16 cover-crop, crossfades, voiceover/music mix, subtitles.
- **remotion-composition-validator** — Validate a Remotion composition spec for a faceless video (frame, fps, duration in frames, scenes, TikTok-style captions) and generate the project scaffold: RemotionRoot, Composition component, config, and package.json.
- **short-form-format-checker** — Probe a finished video file with ffprobe and check it against the YouTube Shorts and TikTok specs (frame, duration, fps, codecs, size) before upload. Use as the last gate before any platform upload, after assembly and before the API validators.
- **tiktok-content-posting-validator** — Validate a TikTok Content Posting API direct-post job (video limits, caption, privacy, AI-generated flag) and interpret publish-status responses. Use when the Publisher loop posts a faceless video to TikTok through the API.
- **whisper-transcription-planner** — Pick the right Whisper model for the hardware, validate a transcription job, check Whisper JSON output for timestamp and hallucination problems, and write SRT captions from it.
- **youtube-data-api-upload-validator** — Validate a YouTube Data API v3 upload payload (title, description, tags, category, privacy, thumbnail) and cost a day's API calls against the default quota before anything is sent.
- **youtube-monetization-originality-auditor** — Audit a faceless channel against YouTube monetization rules before it invests months of work: the reused-content and originality gate, the Feb 1, 2027 threshold change, and what the recommendation system actually optimizes for.

**Lane 6 — Trading / DeFi / Compute (12)**

- **alpaca-paper-trading-gate** — Gates an Alpaca paper-trading setup: paper must be true, host must be paper-api.alpaca.markets, keys must come from environment variables (never in code or config), no margin, no options, max 10% per position, every market order needs a stop-loss or...
- **amm-lvr-auditor** — Audits a hypothetical AMM liquidity position with Loss-Versus-Rebalancing (LVR) from Milionis, Moallemi, Roughgarden and Zhang (2022), for constant-product (Uniswap v2) and concentrated-liquidity (Uniswap v3) pools: fees must beat LVR, not...
- **backtest-overfitting-probability-auditor** — Estimates the Probability of Backtest Overfitting (PBO) with Combinatorially Symmetric Cross-Validation (CSCV) from Bailey, Borwein, Lopez de Prado and Zhu (2015): the chance the in-sample winning strategy underperforms the median out of sample.
- **backtrader-strategy-auditor** — Audits a Backtrader strategy file and Cerebro runner for paper/backtest-only use: bt.Strategy structure, indicators in __init__, next() logic, look-ahead reads (data[1] is future data), commission and sizer set, analyzers attached.
- **binance-public-data-fetcher** — Fetches public Binance market data (klines) with no API key from the public mirror data-api.binance.vision, and validates it: monotonic timestamps, OHLC sanity, gap detection, incomplete last candle dropped.
- **ccxt-public-market-data** — Validates CCXT public market data (OHLCV candles) and exchange capability tables: monotonic timestamps, OHLC sanity, gap detection, and a hard block on any private method (fetchBalance, createOrder) being planned.
- **deflated-sharpe-auditor** — Audits a backtested Sharpe ratio with the Deflated Sharpe Ratio (DSR) from Bailey and Lopez de Prado (2014): corrects for how many strategies were tried, track-record length, and non-Normal returns. DSR above 0.95 is the significance bar.
- **freqtrade-paper-backtester** — Validates a Freqtrade strategy file and config for paper/backtest-only use: required methods and attributes, stoploss sanity, look-ahead traps (iloc[-1]), dry_run must be true, no API keys in config, static pairlist for reproducible backtests.
- **hummingbot-paper-trading-setup** — Validates a Hummingbot paper-trading config: exchange must be the keyless binance_paper_trade connector (or paper_trade_enabled on), no live connector, no API key or wallet fields, spreads at the docs' 1% beginner guidance, inventory skew on.
- **quantconnect-lean-strategy-checker** — Statically checks a QuantConnect LEAN Python algorithm file for paper/backtest-only use: QCAlgorithm structure, Initialize dates/cash/subscriptions, OnData logic, warm-up, risk guard, and no live brokerage wired in. It does not install or run LEAN.
- **uniswap-v3-position-planner** — Plans and validates a Uniswap v3 concentrated-liquidity position on paper: fee tier to tick spacing, range endpoints divisible by the spacing, ticks in range, token composition from liquidity L and the current price (whitepaper formulas).
- **vectorbt-backtest-auditor** — Audits a vectorbt backtest result for honesty: fees and slippage must be set, freq must be recorded, signals must be shifted one bar (unshifted signals are look-ahead), trial count must be recorded, out-of-sample window must exist, trades must beat...

**Coding Languages (20)**

- **bash-basics** — One skill per language: the working core of Bash — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **cpp-basics** — One skill per language: the working core of C++ — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **csharp-basics** — One skill per language: the working core of C# — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **dart-basics** — One skill per language: the working core of Dart — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **go-basics** — One skill per language: the working core of Go — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **haskell-basics** — One skill per language: the working core of Haskell — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **html-css-basics** — One skill per language: the working core of HTML and CSS — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **java-basics** — One skill per language: the working core of Java — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **javascript-basics** — One skill per language: the working core of JavaScript — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **kotlin-basics** — One skill per language: the working core of Kotlin — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **language-runtime-selector** — Selects the right programming language, $0 toolchain, and verified open-access learning resources from a 16-language catalog for a specific build target under constrained hardware (CPU-only, 8 GB RAM, Windows 11 PowerShell 5.1) while flagging...
- **lua-basics** — One skill per language: the working core of Lua — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **php-basics** — One skill per language: the working core of PHP — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **python-basics** — One skill per language: the working core of Python — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **r-basics** — One skill per language: the working core of R — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **ruby-basics** — One skill per language: the working core of Ruby — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **rust-basics** — One skill per language: the working core of Rust — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **sql-basics** — One skill per language: the working core of SQL — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **swift-basics** — One skill per language: the working core of Swift — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
- **typescript-basics** — One skill per language: the working core of TypeScript — syntax and idioms, common patterns, a runnable example set, and common pitfalls.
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
