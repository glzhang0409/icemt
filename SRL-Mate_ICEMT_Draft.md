# SRL-Mate: Struggle-Preserving LLM Scaffolding to Reduce AI Dependency in Programming Education

## Abstract

Generative AI is changing how students learn programming: it can explain errors, generate code, and accelerate task completion, but it can also encourage direct answer seeking, code copying without verification, and metacognitive offloading. This paper presents **SRL-Mate**, a struggle-preserving LLM scaffolding system for programming education. Rather than optimizing for immediate correctness, SRL-Mate diagnoses students' self-regulated learning (SRL) processes from programming traces, AI dialogues, code versions, and reflections, and uses this diagnosis to provide calibrated scaffolds that withhold direct answers until students have engaged in planning, debugging, self-explanation, and verification.

We evaluate SRL-Mate through a controlled study with **TODO: number of students**, comparing struggle-preserving scaffolding with a direct-answer LLM tutor. We also validate whether an LLM can code programming process data into SRL and AI-interaction behaviors against human annotations. Results show that LLM behavior coding achieved **TODO: macro-F1/kappa/agreement**, and that SRL-Mate reduced AI dependency by **TODO: effect/percentage** while improving **TODO: debugging/self-explanation/transfer metric** relative to the direct-answer condition. These findings suggest that AI tutors for programming should be evaluated not only by answer quality or speed, but also by whether they preserve productive struggle and support durable learning processes.

## CCS Concepts

TODO: Add ACM CCS concepts, for example: Applied computing -> Education; Social and professional topics -> Computing education; Human-centered computing -> Human computer interaction (HCI).

## Keywords

Programming education; Generative AI; Self-regulated learning; Adaptive scaffolding; AI dependency; Learning analytics

## ACM Reference Format

TODO: Insert ACM reference format after author information is finalized.

## 1. Introduction

Generative AI has introduced a new instructional reality in programming education. Students can now ask an AI system to write code, explain an error message, debug a function, generate tests, or provide an entire solution. These capabilities create important opportunities for personalized support, but they also expose a limitation in many AI-supported programming systems: they often focus on whether a student reaches a correct answer, while paying less attention to how the student plans, monitors, debugs, verifies, and learns.

Programming competence is not reducible to syntax knowledge or single-task correctness. Students must interpret requirements, decompose problems, choose strategies, run tests, compare expected and actual behavior, locate faults, revise hypotheses, and evaluate whether a solution is trustworthy. These are self-regulated learning (SRL) processes. In GenAI-mediated programming environments, they become even more consequential because students must also decide when to ask AI for help, how to frame requests, whether to accept AI suggestions, and how to verify AI-generated code. A student may submit correct AI-generated code while failing to develop debugging competence, transfer ability, or metacognitive control.

This paper therefore argues for a shift from **knowledge-point mastery diagnosis** to **SRL process diagnosis** in GenAI-supported programming education. The central question is not only whether a student has mastered loops, arrays, or recursion. It is whether the student can engage in productive problem solving: planning before asking for help, debugging from evidence, explaining code in their own words, questioning AI output, and verifying answers before submission.

To address this challenge, we present **SRL-Mate**, an LLM-driven scaffolding system designed to preserve productive struggle. SRL-Mate collects process evidence from programming activity and AI interaction, uses LLM-assisted coding to identify SRL and AI-use behaviors, estimates a compact learner state focused on debugging and AI dependency, and provides calibrated hints that intentionally avoid premature answer giving. Counterfactual execution traces are used to ground debugging scaffolds in observable program behavior rather than unconstrained LLM speculation.

This paper is guided by three research questions:

**RQ1.** Can an LLM reliably code students' programming process data, AI dialogues, and reflections into SRL and AI-interaction behaviors when validated against human coding?

**RQ2.** Compared with a direct-answer LLM tutor, does SRL-Mate's struggle-preserving scaffolding reduce AI dependency and improve debugging, self-explanation, and answer verification?

**RQ3.** Does struggle-preserving scaffolding affect short-term task efficiency and delayed or transfer learning differently?

The paper makes three contributions:

1. We design struggle-preserving adaptive scaffolding, an LLM-driven feedback policy that calibrates hints to a learner's regulation state and withholds direct answers by design.
2. We show that LLMs can code fine-grained SRL and AI-interaction behaviors from programming process data with **TODO: human-agreement result**, enabling process-level diagnosis beyond correctness and submission counts.
3. Through a controlled study with **TODO: N** students, we provide evidence that struggle-preserving scaffolding **TODO: summarize key empirical result**, reframing how AI tutors for programming should be evaluated.

## 2. Related Work

### 2.1 Learning Analytics in Programming Education

Programming education has long used automated assessment systems, online judges, code tracing tools, and intelligent tutoring systems. These systems commonly collect submission logs, correctness status, compilation errors, runtime errors, and time-on-task. Such data can support performance prediction and early warning, but it often treats programming activity as a sequence of outcomes rather than a sequence of learning regulation actions. A wrong submission may represent random guessing, a purposeful test of a hypothesis, a partial implementation, or a productive debugging attempt. A long interval between submissions may reflect confusion, careful planning, off-task behavior, or reflection.

Recent learning analytics work has emphasized temporally ordered trace data, process mining, sequence analysis, and epistemic network analysis. These methods make it possible to study how learning actions co-occur and develop over time. For programming education, this creates a path toward modeling not only whether students solve problems, but also how they engage in planning, debugging, help-seeking, revision, and verification. However, most existing systems do not model GenAI interaction as part of the learning process. SRL-Mate addresses this gap by treating AI prompts, AI-generated code, copying, critique, and verification as observable process evidence.

### 2.2 Self-Regulated Learning and GenAI Dependency

Self-regulated learning refers to learners' ability to plan, monitor, control, and evaluate their own learning. In programming tasks, SRL is visible in behaviors such as reading the problem statement carefully, setting subgoals, writing tests, monitoring comprehension, comparing expected and actual outputs, explaining code logic, and revising strategy after failed attempts. Students with stronger SRL are more likely to persist productively and transfer skills across tasks.

GenAI complicates SRL because students can outsource planning, monitoring, implementation, and evaluation to AI. Direct-answer prompts, unverified copying, and immediate submission after AI output may produce short-term success while weakening debugging practice and metacognitive engagement. This suggests that AI tutors should not be evaluated only by response quality, speed, correctness, or satisfaction. They should also be evaluated by whether they reduce harmful AI dependency and support self-explanation, verification, debugging competence, and transfer. SRL-Mate is built around this evaluation stance.

### 2.3 Adaptive Scaffolding for Productive Struggle

Adaptive scaffolding aims to provide timely support without removing the cognitive work necessary for learning. In programming, effective scaffolds may include conceptual hints, error localization prompts, test-generation tasks, trace questions, pseudocode, or reflection prompts. The challenge in GenAI-supported programming is that a highly capable LLM can easily over-scaffold by giving executable code too early.

Prior AI tutoring work often emphasizes helpfulness and correctness, while fewer systems explicitly operationalize **withholding direct answers** as a learning design principle. SRL-Mate contributes a struggle-preserving feedback policy: the system responds to learner state and help history, but it requires evidence of planning, explanation, or verification before providing more explicit support. This distinguishes SRL-Mate from a generic ChatGPT-style programming assistant.

## 3. SRL-Mate: System and Method

SRL-Mate consists of four components: a process evidence layer, an LLM-assisted behavior coding module, a compact learner-state model, and a struggle-preserving scaffolding engine. A teacher-facing dashboard was implemented as an exploratory prototype, but it is not treated as a primary contribution in this paper because the present evaluation focuses on student learning processes and AI dependency.

### 3.1 Process Evidence

For each programming task, SRL-Mate collects evidence from four sources:

| Evidence source | Examples | Role in the study |
|---|---|---|
| Programming traces | submissions, code versions, diffs, compiler errors, test results, timestamps | Identify attempts, debugging cycles, testing, and task progress |
| AI interaction | prompts, AI responses, copied code segments, follow-up questions | Identify help-seeking, direct-answer prompting, copying, critique, and verification |
| Reflection and explanation | self-explanations, prediction prompts, post-task reflections | Identify metacognitive monitoring, conceptual explanation, and reflection quality |
| Assessment | pre-test, post-test, delayed or transfer task | Measure learning outcomes and transfer |

TODO: Confirm final data sources used in the study and remove unavailable rows before submission.

### 3.2 LLM-Assisted SRL and AI-Interaction Coding

The behavior coding module annotates process episodes into SRL and AI-interaction behaviors. Unlike purely rule-based logging, LLM coding is used for open-ended evidence such as student explanations, AI dialogues, and reflections. Rule-based checks are still used where structured signals are sufficient, such as test execution, code overlap, and submission timing.

| Behavior code | Definition | Primary evidence |
|---|---|---|
| Problem understanding | Identifying inputs, outputs, constraints, and task requirements | prompt text, reflection, code comments |
| Planning | Decomposing the task, selecting an algorithm, setting subgoals | AI dialogue, notes, code structure |
| Testing | Running sample, hidden, or self-generated tests | execution logs |
| Debugging | Revising code after errors or failed tests | code diffs, error logs |
| Error localization | Naming a suspected fault location or cause | dialogue, reflection, trace notes |
| Help-seeking | Requesting AI, peer, or teacher support | AI dialogue, help logs |
| Direct-answer prompting | Asking for complete code or final answers | AI prompt |
| AI-code copying | Transferring AI-generated code into a submission with limited modification | code similarity, timing |
| AI-output evaluation | Questioning, testing, comparing, or critiquing AI output | dialogue, tests, reflection |
| Self-explanation | Explaining code logic, strategy, or error cause in the student's own words | explanation prompts |
| Answer verification | Validating a solution through tests, tracing, or critique | test logs, dialogue, reflection |

The coding pipeline has four steps. First, raw evidence is segmented into episodes such as a submission cycle, an AI-help exchange, or a debugging interval. Second, each episode is represented as a structured prompt containing relevant actions, code diffs, errors, test outcomes, AI dialogue excerpts, and reflection text. Third, the LLM assigns behavior codes using a rubric-guided prompt and returns evidence spans and confidence scores. Fourth, a validation layer checks codes against structured signals when possible. For example, "testing" requires an execution event, "AI-code copying" requires overlap between AI output and student code, and "answer verification" requires testing, tracing, or explicit critique.

TODO: Insert final prompt template, model name/version, temperature, and rubric appendix reference.

### 3.3 Learner-State Model

To keep the learner model aligned with the paper's main research questions, SRL-Mate estimates four learner-state dimensions rather than the broader eight-dimension model used in earlier drafts.

| Learner-state dimension | Definition | Computation |
|---|---|---|
| Debugging strategy | Quality and systematicity of locating and fixing errors | code-diff patterns, error-log use, trace evidence, LLM-coded debugging/error localization |
| Metacognitive monitoring | Evidence that the student monitors understanding, uncertainty, and strategy effectiveness | self-explanation, prediction, reflection, AI-output critique |
| AI dependency risk | Likelihood that AI is used to bypass learning work | direct-answer prompt ratio, AI-code overlap, time from AI answer to submission, absence of verification |
| Verification behavior | Extent to which the student validates code or AI output | test use, edge cases, trace reasoning, critique of AI responses |

This compact model supports the scaffolding policy directly. For example, high AI dependency risk triggers verification and explanation requirements before more explicit help is released. Weak debugging strategy triggers trace-based prompts or error-localization tasks. Strong verification behavior allows the system to provide more open-ended extension challenges.

### 3.4 Struggle-Preserving Scaffolding Policy

SRL-Mate's central design principle is to preserve productive struggle. The system is not optimized to make students solve the current task as quickly as possible. Instead, it aims to support the learning processes that make later independent performance more likely.

The scaffolding policy adjusts support along three dimensions: feedback granularity, prompt type, and intervention timing. Early support is conceptual and question-based. More explicit guidance is released only after the learner has produced evidence of effort, such as a plan, a self-explanation, a test, a trace prediction, or a debugging hypothesis.

| Learner evidence | Scaffold response | Rationale |
|---|---|---|
| First help request with little prior work | Conceptual hint without code | Prevent premature answer seeking |
| Confusion about task requirements | Problem restatement and input/output prompt | Support problem understanding |
| Failed test after meaningful attempt | Error-localization question or targeted test case | Shift attention to evidence-based debugging |
| Repeated failure with revised hypotheses | Pseudocode or minimal repair hint | Reward productive effort with more specific guidance |
| High AI dependency risk | Require prediction, self-explanation, and verification before code-level help | Reduce copying without understanding |
| Strong verification and explanation | Extension challenge or alternative test | Encourage transfer and deeper reasoning |

For example, if a student asks for the full solution before attempting a plan, SRL-Mate may respond: "Before I show any code, write the inputs, outputs, and one edge case. Then describe the loop or condition you think the solution needs." If the student has already attempted the task and failed a boundary test, SRL-Mate may use trace evidence to ask the student to inspect the last iteration rather than directly revealing the corrected condition.

### 3.5 Counterfactual Trace-Grounded Feedback

LLM-only debugging feedback can be plausible but unsupported. SRL-Mate therefore grounds some scaffolds in counterfactual execution traces. The module executes the student's code on selected tests, records variable states and control-flow decisions, and compares the trace with a minimally repaired or reference execution. The earliest divergence point is used as evidence for a debugging scaffold.

For instance, if a student's loop uses `i <= n` where the reference uses `i < n`, the trace may show one additional iteration and an invalid array access. SRL-Mate can then ask: "Trace the final two iterations and record the value of `i` before each access. What is the largest valid index?" This keeps the feedback grounded in executable evidence while still requiring the student to reason through the error.

TODO: Confirm whether counterfactual traces were fully implemented in the study or used only for selected tasks. If not fully implemented, describe this as a design mechanism and limitation rather than an evaluated feature.

## 4. Evaluation Design

We evaluate SRL-Mate with one coding-validation study and one controlled instructional study. This replaces the earlier multi-experiment design to keep the paper focused on the main contribution: struggle-preserving scaffolding for reducing AI dependency in programming learning.

### 4.1 Participants and Context

Participants were **TODO: N** undergraduate students enrolled in **TODO: course name/level** at **TODO: institution or anonymized setting**. Students had completed **TODO: prior programming background** before the study. The programming tasks covered **TODO: topics, such as loops, arrays, strings, functions, or recursion**.

TODO: Add IRB/ethics approval status, consent procedure, compensation or course-credit arrangement, exclusion criteria, and final analyzed sample.

### 4.2 Conditions

Students were assigned to two conditions:

| Condition | Description |
|---|---|
| Direct-answer LLM tutor | Students could ask an LLM for explanations, debugging help, and code-level answers. The tutor did not enforce explanation or verification requirements. |
| SRL-Mate struggle-preserving tutor | Students received calibrated scaffolds based on learner state. The tutor withheld direct answers until students engaged in planning, debugging, self-explanation, or verification. |

TODO: State randomization method, group sizes, whether the same base LLM was used in both conditions, and how prompts/system policies differed.

### 4.3 Procedure

The study followed five phases:

1. Pre-test and background survey: students completed a programming pre-test, an AI-literacy questionnaire, and an SRL questionnaire.
2. Training: students received a brief tutorial on the assigned tutor interface and the study tasks.
3. Programming session: students solved **TODO: number** programming tasks while process traces, AI interactions, and reflections were recorded.
4. Immediate post-test: students completed near-transfer tasks and self-explanation prompts.
5. Delayed or transfer assessment: students completed **TODO: delayed interval and task type** to measure durable learning.

TODO: Add task duration, platform details, task examples, and whether students could use external resources.

### 4.4 Measures

The primary process measures are AI dependency, debugging strategy, self-explanation quality, and verification behavior. The primary outcome measures are immediate performance, delayed or transfer performance, and task efficiency.

| Measure | Operationalization | RQ |
|---|---|---|
| LLM coding reliability | macro-F1, precision, recall, Cohen's kappa against human-coded episodes | RQ1 |
| AI dependency index | direct-answer prompt frequency, AI-code overlap, immediate submission after AI response, lack of verification | RQ2 |
| Debugging strategy quality | meaningful code revisions, error localization, test-based hypothesis revision, trace reasoning | RQ2 |
| Self-explanation quality | rubric score for causal explanation, strategy explanation, and reflection depth | RQ2 |
| Verification behavior | test creation, edge-case testing, AI-output critique, trace checking | RQ2 |
| Task efficiency | time-on-task and number of attempts | RQ3 |
| Transfer learning | delayed or far-transfer task score | RQ3 |

TODO: Add exact formulas, scoring rubrics, inter-rater reliability for human-coded measures, and preregistered statistical tests if available.

### 4.5 Analysis

For RQ1, we compare LLM behavior codes with human-coded gold-standard episodes using macro-F1, per-code F1, precision, recall, Cohen's kappa, and disagreement analysis. For RQ2, we compare the two tutor conditions on AI dependency, debugging strategy, self-explanation quality, and verification behavior using **TODO: statistical test/model** while controlling for pre-test score and prior AI experience. For RQ3, we compare immediate task efficiency with delayed or transfer outcomes to test whether struggle-preserving scaffolding trades short-term speed for durable learning.

TODO: Insert final statistical model, covariates, alpha level, correction for multiple comparisons, effect size metric, and missing-data handling.

## 5. Results

TODO: Replace all placeholders in this section with real results before submission. If the study has not yet been conducted, this paper should be submitted as a proposal, poster, or work-in-progress rather than as a full ACM conference paper.

### 5.1 RQ1: Reliability of LLM Behavior Coding

The LLM coded **TODO: number** process episodes against **TODO: number** human-coded gold-standard labels. Overall agreement was **TODO: macro-F1**, with Cohen's kappa of **TODO: kappa**. As shown in the table below, visible behaviors such as testing and direct-answer prompting were easier to detect, while metacognitive monitoring and AI-output evaluation required richer contextual evidence.

| Behavior code | Precision | Recall | F1 |
|---|---:|---:|---:|
| Testing | TODO | TODO | TODO |
| Debugging | TODO | TODO | TODO |
| Direct-answer prompting | TODO | TODO | TODO |
| AI-code copying | TODO | TODO | TODO |
| AI-output evaluation | TODO | TODO | TODO |
| Self-explanation | TODO | TODO | TODO |
| Verification | TODO | TODO | TODO |
| Macro average | TODO | TODO | TODO |

Disagreement analysis showed that **TODO: describe main disagreement pattern**, suggesting that **TODO: implication for coding rubric or human calibration**.

### 5.2 RQ2: Effects on AI Dependency and Learning Processes

Students in the SRL-Mate condition showed **TODO: lower/similar/higher** AI dependency than students in the direct-answer condition. The mean AI dependency index was **TODO** for SRL-Mate and **TODO** for the direct-answer tutor, **TODO: statistical result and effect size**.

| Measure | Direct-answer LLM | SRL-Mate | Test statistic / effect |
|---|---:|---:|---|
| AI dependency index | TODO | TODO | TODO |
| Direct-answer prompts per task | TODO | TODO | TODO |
| AI-code overlap | TODO | TODO | TODO |
| Verification behavior | TODO | TODO | TODO |
| Debugging strategy quality | TODO | TODO | TODO |
| Self-explanation quality | TODO | TODO | TODO |

These results indicate that **TODO: concise interpretation tied to RQ2**.

### 5.3 RQ3: Efficiency and Transfer

SRL-Mate was expected to reduce premature answer-giving, which may affect short-term efficiency. Students in the SRL-Mate condition spent **TODO: time** per task compared with **TODO: time** in the direct-answer condition, **TODO: statistical result**. On the delayed or transfer assessment, SRL-Mate students scored **TODO** compared with **TODO** in the direct-answer condition, **TODO: statistical result and effect size**.

| Outcome | Direct-answer LLM | SRL-Mate | Test statistic / effect |
|---|---:|---:|---|
| Task completion rate | TODO | TODO | TODO |
| Time-on-task | TODO | TODO | TODO |
| Immediate post-test | TODO | TODO | TODO |
| Delayed/transfer score | TODO | TODO | TODO |

The pattern suggests **TODO: whether SRL-Mate traded speed for durable learning, improved both, or showed no difference**.

## 6. Discussion

This study examined whether an LLM tutor can support programming learning without becoming a direct answer engine. The central finding is **TODO: summarize strongest result in one sentence**. This matters because GenAI-supported programming education needs evaluation criteria beyond answer correctness, response helpfulness, or task speed. A tutor that helps students finish faster may still weaken debugging practice or encourage unverified copying.

The coding-validation results suggest that LLMs can support process-level learning analytics when their role is carefully bounded. Structured logs remain better for objective events such as test execution and code overlap, while LLMs are useful for open-ended evidence such as reflection, explanation, and critique of AI output. This division is important: SRL-Mate does not use an LLM for every analytic task, but uses it where semantic interpretation is necessary.

The intervention results provide **TODO: strength of evidence** that struggle-preserving scaffolding can reduce AI dependency while supporting debugging, self-explanation, and verification. The design choice to withhold executable code until learners produce evidence of reasoning appears to **TODO: interpretation based on actual result**. This positions productive struggle not as a lack of support, but as a design target for AI-mediated learning.

The counterfactual trace mechanism also illustrates how LLM feedback can be grounded in executable evidence. Rather than asking an LLM to infer errors from code alone, SRL-Mate uses trace divergence to identify where the student's execution departs from expected behavior. This can make feedback more explainable and less speculative, although **TODO: state whether this was evaluated directly or remains a design implication**.

### 6.1 Implications

For AI tutor design, SRL-Mate suggests that the most helpful response is not always the most explicit response. In programming education, systems should support planning, error localization, testing, explanation, and verification before releasing complete code. For learning analytics, the study shows the value of modeling AI use as part of the learning process rather than as an external tool. For instructors, AI dependency should be treated as a process pattern involving prompting, copying, verification, and reflection rather than as a simple count of AI uses.

### 6.2 Limitations and Future Work

Several limitations should be acknowledged. First, the study used **TODO: sample size/context**, which limits generalizability. Second, LLM-coded SRL behaviors may be sensitive to prompt design, model version, and available context; human validation remains necessary for subtle metacognitive constructs. Third, the scaffolding policy may increase frustration for some students because it intentionally delays direct answers. Fourth, counterfactual trace diagnosis is easier for well-scoped programming tasks than for open-ended projects with external dependencies. Fifth, the teacher-facing dashboard was not evaluated as a primary contribution in this study. Future work should examine how teachers interpret, validate, and act on SRL-Mate's process analytics in authentic classrooms.

## 7. Conclusion

SRL-Mate reframes GenAI-supported programming education around learning process quality. Instead of treating AI as a direct answer provider, SRL-Mate uses LLM-assisted process diagnosis and struggle-preserving scaffolding to support planning, debugging, self-explanation, verification, and transfer. In a controlled study with **TODO: N** students, SRL-Mate **TODO: key empirical result**. These findings suggest that programming AI tutors should be judged not only by whether they help students solve today's problem, but by whether they help students become more capable, critical, and self-regulated programmers.

## References

Azevedo, R. (2015). Defining and measuring engagement and learning in science: Conceptual, theoretical, methodological, and analytical issues. *Educational Psychologist*, 50(1), 84-94.

Bannert, M., Reimann, P., & Sonnenberg, C. (2014). Process mining techniques for analysing patterns and strategies in students' self-regulated learning. *Metacognition and Learning*, 9, 161-185.

Fan, Y., Tang, L., Le, H., Shen, K., Tan, S., Zhao, Y., Yuan, Y., & Gasevic, D. (2024). Beware of metacognitive laziness: Effects of generative artificial intelligence on learning motivation, processes, and performance. *arXiv preprint arXiv:2412.09315*.

Li, X., Fan, Y., Li, T., Rakovic, M., Singh, S., van der Graaf, J., Lim, L., Moore, J., Molenaar, I., Bannert, M., & Gasevic, D. (2024). The FLoRA engine: Using analytics to measure and facilitate learners' own regulation activities. *arXiv preprint arXiv:2412.09763*.

Shaffer, D. W., Collier, W., & Ruis, A. R. (2016). A tutorial on epistemic network analysis: Analyzing the structure of connections in cognitive, social, and interaction data. *Journal of Learning Analytics*, 3(3), 9-45.

Srivastava, N., Jain, S., Cohn, C., Mohammed, N., Timalsina, U., & Biswas, G. (2025). LearnLens: An AI-enhanced dashboard to support teachers in open-ended classrooms. *arXiv preprint arXiv:2509.10582*.

Winne, P. H., & Hadwin, A. F. (1998). Studying as self-regulated learning. In D. J. Hacker, J. Dunlosky, & A. C. Graesser (Eds.), *Metacognition in Educational Theory and Practice* (pp. 277-304). Lawrence Erlbaum.

Yang, K., Fan, Y., Tang, L., Rakovic, M., Li, X., Gasevic, D., & Chen, G. (2025). Beyond self-regulated learning processes: Unveiling hidden tactics in generative AI-assisted writing. *arXiv preprint arXiv:2508.10310*.

Zimmerman, B. J. (2000). Attaining self-regulation: A social cognitive perspective. In M. Boekaerts, P. Pintrich, & M. Zeidner (Eds.), *Handbook of Self-Regulation* (pp. 13-39). Academic Press.
