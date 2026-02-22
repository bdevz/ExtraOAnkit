# Chapter 3: The LLM-as-Judge Delusion — Recursive Error Propagation

## 3.1 Introduction

The preceding chapters established the foundational premise of this work: agentic artificial intelligence systems, constructed upon large language models (LLMs), exhibit structural vulnerabilities that render them fundamentally unsuited for high-stakes autonomous deployment without substantial architectural reform. Chapter 2 introduced the concept of fatal flaws—systemic weaknesses that, when combined, create conditions for catastrophic failure. Among these, Fatal Flaw #3 identified the critical problem of recursive supervision: the practice of using probabilistic systems to supervise other probabilistic systems, creating error cascades that compound exponentially with system depth.

This chapter examines what has emerged as the dominant response to the supervision challenge in contemporary agentic AI: the LLM-as-Judge paradigm. In this approach, a capable LLM—typically GPT-4 or a similarly powerful model—is deployed as an evaluator, judge, or verifier for the outputs of other LLM-based agents. The appeal is immediate and understandable. Human supervision scales poorly. Expert evaluators are expensive, slow, and inconsistent. Automated metrics such as BLEU, ROUGE, or perplexity correlate poorly with human judgment on open-ended generation tasks [1]. The LLM-as-Judge paradigm promises scalable, consistent evaluation that captures semantic nuance and aligns with human preferences.

The adoption of this paradigm has been rapid and widespread. Major benchmarking efforts including MT-Bench [2], Chatbot Arena [3], and AlpacaEval [4] rely on LLM judges for evaluation at scale. Industrial deployments increasingly incorporate LLM-based verification layers into production agentic systems. Research on constitutional AI [5], self-improvement through feedback [6], and multi-agent debate [7] all presuppose that LLMs can serve as reliable evaluators.

Yet this chapter argues that the LLM-as-Judge paradigm represents a fundamental architectural error when applied to nested agentic systems. The problem is not merely that LLM judges exhibit biases—though they do, as we shall document extensively. The problem is deeper: the paradigm attempts to solve a problem of probabilistic error through probabilistic means, creating recursive structures in which errors propagate and amplify according to mathematical laws that guarantee degradation beyond recoverable thresholds.

The supervision of complex systems has been studied extensively in control theory, reliability engineering, and safety-critical systems design. These fields have developed rigorous frameworks for understanding how errors propagate through hierarchical structures, how redundancy can be designed to provide genuine fault tolerance, and when formal verification methods are required. The agentic AI community has largely proceeded without engaging with this body of knowledge, treating supervision as an implementation detail rather than a first-class architectural concern.

This chapter brings these perspectives to bear on the LLM-as-Judge paradigm. We begin in Section 3.2 by examining how the paradigm operates in practice, its current adoption patterns, and the assumptions underlying its deployment. Section 3.3 develops the mathematical analysis of probabilistic supervision, deriving the fundamental equations governing error propagation in nested systems. Section 3.4 reviews the experimental evidence on LLM evaluation accuracy, documenting the biases, inconsistencies, and failure modes that characterize current systems. Section 3.5 introduces formal verification as an alternative approach, explaining what it provides and when it becomes necessary.

Section 3.6 presents the original contribution of this chapter: the Recursive Error Propagation Model (REPM). This mathematical framework formalizes the degradation of judgment quality in nested LLM systems, identifies critical thresholds where error probability approaches certainty, and provides design guidelines for determining maximum safe nesting depths. The model is validated against experimental data and parameterized for practical application.

The implications of this analysis are profound. They suggest that current approaches to building agentic systems are structurally unsound for applications requiring high reliability. They point toward alternative architectures that incorporate formal verification, deterministic constraints, and bounded recursion. And they establish mathematical foundations for understanding why certain system configurations are destined to fail regardless of the capabilities of the underlying models.

As we proceed to Chapter 4's analysis of explainability, the themes developed here—probabilistic degradation, the limits of self-supervision, and the necessity of external verification—will prove essential. The opacity of LLM-based judgments is not an incidental feature but a direct consequence of the probabilistic supervision paradigm, compounding the challenges of understanding and controlling agentic behavior.

## 3.2 The LLM-as-Judge Paradigm

### 3.2.1 Operational Mechanisms

The LLM-as-Judge paradigm encompasses a family of approaches in which a large language model is employed to evaluate, score, rank, or verify outputs generated by other AI systems, including other LLMs. The paradigm has evolved rapidly, with multiple evaluation protocols now in widespread use.

**Pointwise evaluation** presents the judge LLM with a single output and requests an absolute assessment, typically in the form of a numerical score on a defined scale. The MT-Bench framework [2], for instance, uses GPT-4 to score model responses on a scale from 1 to 10 across multiple dimensions including helpfulness, relevance, accuracy, and detail. Pointwise evaluation is computationally efficient and produces directly comparable metrics, but suffers from calibration challenges—different judges may apply scales inconsistently, and absolute scoring requires implicit comparison against unstated reference standards.

**Pairwise comparison** presents the judge with two outputs and asks which is superior. This approach, employed in the Chatbot Arena platform [3], eliminates the calibration problem by requiring only relative judgment. The Bradley-Terry model [8] or Elo rating systems [9] can then convert collections of pairwise comparisons into global rankings. Pairwise comparison is theoretically appealing because relative judgments are typically more reliable than absolute ones, but the approach requires $O(n^2)$ comparisons for $n$ items and is vulnerable to position bias—the tendency to prefer the first or second option based on presentation order rather than content quality [10].

**Listwise ranking** extends pairwise comparison to multiple items, asking the judge to rank or score several outputs simultaneously. This approach can capture richer preference structures but imposes greater cognitive load and is more susceptible to context effects and ordering biases.

**Reference-based evaluation** provides the judge with a reference answer or gold-standard response against which to compare the evaluated output. This approach anchors judgments to explicit standards but requires high-quality reference materials and may penalize valid alternative responses that differ from the reference while remaining correct.

**Reference-free evaluation** asks the judge to assess quality without reference materials, relying on the model's internal knowledge and reasoning capabilities. This approach scales more easily to novel tasks but depends critically on the judge's own knowledge and reasoning accuracy.

The prompting strategies employed in LLM-as-Judge systems have become increasingly sophisticated. Few-shot prompting provides examples of high-quality and low-quality responses to calibrate the judge's standards [11]. Chain-of-thought prompting [12] elicits reasoning about the evaluation criteria before producing the final judgment, which can improve consistency and provide interpretability. Multi-turn evaluation [13] engages in dialogue with the evaluated system before rendering judgment, attempting to capture conversational quality and context maintenance.

### 3.2.2 Industry Adoption Patterns

The adoption of LLM-as-Judge approaches has accelerated dramatically across the AI industry. Several factors drive this trend: the inadequacy of traditional automatic metrics for open-ended generation, the cost and latency of human evaluation at scale, and the demonstrated ability of capable LLMs to capture aspects of quality that correlate with human judgment.

Major AI companies have integrated LLM judges into their development workflows. OpenAI has employed GPT-4 as an evaluator for model development and alignment training [14]. Anthropic's constitutional AI approach [5] uses LLM-based critique and revision for self-improvement. Google's evaluation frameworks incorporate LLM judges alongside human evaluation for comprehensive assessment [15].

The open-source ecosystem has embraced LLM-as-Judge with equal enthusiasm. The FastChat library [16] provides reference implementations of MT-Bench evaluation. The EleutherAI LM Evaluation Harness [17] includes LLM-judge capabilities. Specialized frameworks such as DeepEval [18], Promptfoo [19], and RAGAS [20] offer LLM-based evaluation for specific application domains.

Enterprise deployments increasingly incorporate LLM verification layers. RAG (Retrieval-Augmented Generation) systems use LLM judges to verify factual consistency between generated responses and source documents [21]. Code generation systems employ LLM judges to evaluate correctness, style, and adherence to specifications [22]. Multi-agent systems use LLM-based arbitration to resolve conflicts and evaluate proposal quality [23].

The economic logic is compelling. Human evaluation of a single LLM output might cost $0.50-$2.00 and require minutes to hours of expert time. LLM evaluation costs pennies and completes in seconds. For systems requiring evaluation of millions of outputs—as in training data curation, model selection, or production monitoring—the cost differential is decisive.

### 3.2.3 Use Cases in Agentic Systems

Within agentic AI architectures, LLM-as-Judge serves multiple critical functions that make its reliability essential for system integrity.

**Quality verification** employs an LLM judge to assess the outputs of task-performing agents before they are returned to users or passed to downstream components. A coding agent's generated code might be evaluated for correctness, efficiency, and adherence to style guidelines. A writing agent's output might be assessed for clarity, accuracy, and tone appropriateness.

**Self-correction and refinement** uses LLM judges within iterative improvement loops. The initial output is evaluated, feedback is generated, and the producing agent revises its response based on that feedback. Multiple iterations can progressively improve quality, with the judge serving as a critic and guide [24].

**Multi-agent debate and consensus** employs multiple LLM judges—or agents serving as judges—to evaluate proposals and reach collective decisions. This approach attempts to leverage diversity of perspective to improve evaluation quality and reduce individual biases [25].

**Safety and policy enforcement** uses LLM judges to screen outputs for harmful content, policy violations, or safety concerns before release. The judge acts as a guardrail, attempting to catch problematic outputs that the generating agent failed to avoid [26].

**Reward modeling and training** employs LLM judges to generate preference signals for reinforcement learning from human feedback (RLHF) or its automated variants. The judge's preferences become training targets, directly shaping the behavior of the trained model [27].

**Planning and decision evaluation** uses LLM judges to assess the quality of plans, decisions, or action sequences proposed by planning agents. The judge evaluates expected outcomes, risk levels, and alignment with objectives [28].

In each of these use cases, the correctness of the LLM judge's assessment directly impacts system behavior. An incorrect judgment leads to incorrect actions: accepting flawed outputs, rejecting valid ones, providing misleading feedback, or making poor decisions. The stakes are particularly high when the judge's assessments are used for training, as errors become permanently encoded in model behavior.

### 3.2.4 Underlying Assumptions

The deployment of LLM-as-Judge systems rests on several implicit assumptions that merit explicit examination.

**Assumption 1: Alignment with human judgment.** The fundamental premise is that LLM judges produce assessments that align with human judgment sufficiently well to serve as substitutes. This assumption underlies all applications where LLM judgments substitute for human evaluation. The evidence for this assumption is mixed and context-dependent, as we shall see in Section 3.4.

**Assumption 2: Consistency across contexts.** LLM judges are assumed to apply evaluation criteria consistently across different inputs, time periods, and evaluation contexts. Inconsistency—whether due to prompt sensitivity, temperature effects, or inherent stochasticity—undermines the comparability of judgments and the validity of rankings derived from them.

**Assumption 3: Independence from evaluated content.** The judge is assumed to evaluate based on objective quality criteria rather than superficial features of the evaluated content such as length, style, or familiarity. Violations of this assumption introduce systematic biases that distort evaluation outcomes.

**Assumption 4: Capability superiority.** The judge LLM is assumed to be capable of recognizing quality differences that the evaluated system might miss. If the evaluated system can produce outputs beyond the judge's capability to evaluate correctly, the evaluation becomes unreliable.

**Assumption 5: Error independence.** In nested systems where judges evaluate judges, errors are assumed to be independent across levels. If errors correlate—because all judges share similar training data, architectures, or failure modes—the benefits of multi-level evaluation are reduced or eliminated.

**Assumption 6: Bounded error propagation.** Even acknowledging that judges make errors, the paradigm assumes that these errors do not propagate and amplify through evaluation chains in ways that cause system-level failure. This assumption is mathematically false for nested probabilistic systems, as we shall demonstrate.

The violation of these assumptions—particularly the last—creates conditions for systematic failure in agentic systems that rely on LLM-as-Judge. The following sections develop the mathematical and empirical foundations for understanding these failures.

## 3.3 Mathematical Analysis of Probabilistic Supervision

### 3.3.1 Error Probability in Single-Level Judgment

We begin by formalizing the error characteristics of a single LLM judge. Let $J$ denote a judge LLM operating on an input space $\mathcal{X}$ and producing judgments in a decision space $\mathcal{D}$. For simplicity, we consider binary classification judgments where $\mathcal{D} = \{0, 1\}$, though the analysis extends to multi-class and continuous judgments.

Let $y(x) \in \{0, 1\}$ denote the ground-truth correct judgment for input $x \in \mathcal{X}$, and let $J(x) \in \{0, 1\}$ denote the judgment produced by the LLM. The error probability of the judge is:

$$p_e = P(J(X) \neq y(X))$$

where $X$ is a random input drawn from the distribution of evaluation tasks. This error probability can be decomposed into false positive and false negative rates:

$$p_e = \pi_0 \cdot \text{FPR} + \pi_1 \cdot \text{FNR}$$

where $\pi_0 = P(y(X) = 0)$ and $\pi_1 = P(y(X) = 1)$ are the class priors, FPR is the false positive rate $P(J(X) = 1 | y(X) = 0)$, and FNR is the false negative rate $P(J(X) = 0 | y(X) = 1)$.

The error probability $p_e$ is not a fixed constant but depends on multiple factors:

**Task difficulty:** Some evaluation tasks are objectively harder than others. Distinguishing between two excellent responses may be more difficult than identifying a clearly flawed one. Let $d(x)$ denote the difficulty of evaluating input $x$. Then $p_e(x) = f(d(x))$ for some increasing function $f$.

**Judge capability:** More capable judges exhibit lower error rates. If $\mathcal{J}$ denotes a family of judges with varying capabilities, then $p_e(J) = g(\text{capability}(J))$ for some decreasing function $g$.

**Prompt quality:** The evaluation prompt significantly impacts judgment quality. Let $p$ denote a prompt template. Then $p_e(J, p) = h(p)$ where $h$ captures prompt effectiveness.

**Context and position:** The context in which evaluation occurs—including the position of options in pairwise comparison—affects judgment accuracy [10].

For the purposes of this analysis, we treat $p_e$ as an average error rate over the distribution of evaluation tasks, recognizing that actual error rates vary across conditions.

Empirical studies provide estimates of $p_e$ for current LLM judges. Zheng et al. [2] report that GPT-4 achieves approximately 85% agreement with human judges on MT-Bench, implying $p_e \approx 0.15$ for that evaluation setting. Li et al. [29] find that human-LLM agreement varies substantially across benchmarks, with ICC (intraclass correlation coefficient) ranging from 0.4 to 0.9 depending on task type. Hackl et al. [30] report ICC scores of 0.94-0.99 for GPT-4 ratings in higher education contexts, though these figures may reflect relatively constrained evaluation domains.

A critical observation is that even highly capable judges exhibit non-negligible error rates. An error rate of 5%—often considered excellent performance—implies that 1 in 20 judgments is incorrect. In high-stakes applications, this level of error is unacceptable. In nested systems, as we shall see, even much lower error rates lead to catastrophic degradation.

### 3.3.2 Recursive Error Propagation Mathematics

Consider a nested evaluation system in which the output of one agent is evaluated by a judge, whose judgment is then evaluated by a higher-level judge, and so on for $n$ levels. This structure arises naturally in multi-agent systems with hierarchical supervision, in self-improvement loops with iterative critique, and in safety systems with multiple verification layers.

Let $J_1, J_2, \ldots, J_n$ denote the sequence of judges, where $J_1$ evaluates the original agent output and $J_k$ evaluates the judgment of $J_{k-1}$ for $k > 1$. Let $p_{e,k}$ denote the error probability of judge $J_k$.

The analysis depends critically on what errors the judges are attempting to detect. We consider two cases:

**Case 1: Error detection (judges detect flaws).** Suppose the original agent produces output that may contain errors. Judge $J_1$ attempts to detect these errors. Judge $J_2$ attempts to detect errors in $J_1$'s judgment, and so on. This models safety verification where each layer checks the layer below.

**Case 2: Quality evaluation (judges assess quality).** Suppose judges assign quality scores or rankings. Judge $J_1$ assesses the original output. Judge $J_2$ assesses whether $J_1$'s assessment was correct, and so on. This models quality assurance and training data generation.

For Case 1, the system fails if an error in the original output is not detected by any judge in the chain. The probability of this failure is:

$$P(\text{system failure}) = p_0 \prod_{k=1}^{n} (1 - p_{e,k})$$

where $p_0$ is the probability that the original output contains an error. This expression assumes that judges are attempting to detect errors and that an incorrect judgment by $J_k$ (falsely declaring no error when one exists) allows the error to propagate.

For Case 2, the analysis is more subtle. Let $q_0$ denote the true quality of the original output. Judge $J_1$ produces assessment $q_1$. Judge $J_2$ assesses whether $q_1$ correctly reflects $q_0$, and so on. The system produces a correct final assessment if the number of incorrect judgments is even (two wrongs make a right), and an incorrect assessment if the number of errors is odd.

The probability of correct final assessment is:

$$P(\text{correct}) = \frac{1 + \prod_{k=1}^{n} (1 - 2p_{e,k})}{2}$$

This result, derived from the theory of binary symmetric channels [31], shows that the probability of correct assessment depends on the product of terms $(1 - 2p_{e,k})$.

### 3.3.3 Confidence Degradation in Nested Systems

The preceding analysis reveals a fundamental property of nested probabilistic systems: confidence degrades exponentially with depth. Define the confidence $c_k$ at level $k$ as the probability that the assessment at that level is correct.

For identical judges with error probability $p_e$, the confidence after $n$ levels is:

$$c_n = \frac{1 + (1 - 2p_e)^n}{2}$$

For small $p_e$, we can approximate $(1 - 2p_e)^n \approx e^{-2p_e n}$, showing exponential decay of the confidence term with depth $n$.

The degradation is severe even for highly accurate judges. With $p_e = 0.05$ (95% accuracy), the confidence after $n$ levels is:

| $n$ | $c_n$ |
|-----|-------|
| 1 | 0.950 |
| 2 | 0.905 |
| 3 | 0.857 |
| 5 | 0.774 |
| 10 | 0.599 |
| 20 | 0.359 |

At 10 levels, a system with 95% accurate judges achieves only 60% confidence. At 20 levels, confidence drops below 36%. This is the mathematical reality of recursive probabilistic supervision.

The degradation is even more severe if judges at different levels share similar failure modes. The independence assumption underlying the product formula is violated when judges are trained on similar data, use similar architectures, or face similar hard cases. Positive correlation between errors accelerates degradation beyond the independent case.

### 3.3.4 Threshold Effects and Phase Transitions

The analysis reveals critical threshold phenomena in nested evaluation systems. Define the critical depth $n^*$ as the number of levels at which confidence drops below a specified threshold $c^*$:

$$n^* = \frac{\ln(2c^* - 1)}{\ln(1 - 2p_e)}$$

For $c^* = 0.5$ (no better than random guessing), we obtain:

$$n^*_{0.5} = -\frac{\ln(2)}{\ln(1 - 2p_e)} \approx \frac{0.693}{2p_e} = \frac{0.347}{p_e}$$

This threshold has profound implications. For any judge with finite error probability $p_e > 0$, there exists a finite depth $n^*_{0.5}$ beyond which the system performs no better than random chance. With $p_e = 0.05$, this critical depth is approximately 7 levels. With $p_e = 0.10$, it is approximately 3 levels.

The existence of this threshold is not an artifact of the specific model but a fundamental property of recursive probabilistic processes. It implies that deep nesting of LLM judges is mathematically doomed to fail, regardless of the sophistication of individual judges.

A second threshold occurs where the system becomes actively harmful—where the confidence drops below what would be achieved by always accepting the original output without any judgment. This threshold depends on the base rate of errors in the original output and the relative costs of false positives and false negatives.

These mathematical results establish that the LLM-as-Judge paradigm, when applied recursively, contains inherent limits that cannot be overcome through incremental improvements to judge capability. The only solutions are to limit recursion depth, introduce non-probabilistic verification at critical points, or restructure the supervision architecture entirely.

## 3.4 Experimental Evidence

### 3.4.1 Published Studies on LLM Evaluation Accuracy

A substantial body of empirical research has examined the accuracy, consistency, and bias characteristics of LLM judges. This section synthesizes key findings from the published literature.

**Human-LLM Agreement Studies.** Multiple studies have measured the agreement between LLM judges and human evaluators. Zheng et al. [2] report that GPT-4 judgments agree with human preferences at approximately 85% on MT-Bench, with higher agreement (88%) on the second turn of two-turn dialogues. Bai et al. [13] find 87% agreement between GPT-4 and human judgments on MT-Bench-101, which exceeds inter-human agreement of 80%.

However, these aggregate figures mask substantial variation across task types. Li et al. [29] find that LLM judges achieve strong agreement with humans on objective tasks (ICC > 0.9 for STS-B and ToxiGen) but significantly lower agreement on subjective open-ended tasks (ICC < 0.6 for SummEval and MT-Bench). This "reliability illusion"—where high aggregate agreement conceals poor performance on critical subsets—has important implications for system design.

**Inter-Rater Reliability.** Studies measuring consistency among LLM judges reveal concerning patterns. Shi et al. [10] document significant position bias in pairwise comparisons, with LLMs preferring the first-presented option in 60-75% of cases when responses are of equal quality. Wang et al. [32] demonstrate that LLM judges are "not fair evaluators," exhibiting systematic biases toward certain response characteristics.

Hackl et al. [30] report high inter-rater reliability (ICC 0.94-0.99) for GPT-4 ratings in higher education contexts, but these results may reflect the constrained domain and clear evaluation rubrics used in their study. Borse et al. [33] find more modest agreement (Cohen's $\kappa$ 0.55-0.70) for qualitative coding tasks, with performance varying substantially across thematic categories.

**Self-Preference Bias.** A particularly well-documented phenomenon is self-preference bias—the tendency of LLM judges to favor outputs generated by themselves or by models from the same family. Panickssery et al. [34] establish a causal link between self-recognition capability and self-preference bias, finding that LLMs recognize and favor their own generations. Ye et al. [35] quantify this bias across multiple models, finding that GPT-4 exhibits particularly strong self-preference.

Wataoka et al. [36] propose metrics for measuring self-preference and find that it persists even after fine-tuning on shared data. This bias creates fundamental conflicts of interest when LLM judges evaluate outputs for training or benchmarking purposes, as the judge has an incentive to favor responses similar to its own.

### 3.4.2 Case Studies of LLM-as-Judge Failures

Beyond aggregate statistics, specific failure modes illustrate the limitations of LLM judges in practice.

**Case Study 1: Position Bias in MT-Bench.** Zheng et al. [2] initially reported that GPT-4 exhibited significant position bias in pairwise comparisons, preferring the first-presented response. While subsequent prompt engineering reduced this bias, its existence demonstrates that LLM judgments can be manipulated through presentation order—a concerning property for any evaluation system.

**Case Study 2: Length and Verbosity Bias.** Multiple studies document that LLM judges favor longer, more verbose responses regardless of information content [37, 38]. Saito et al. [37] quantify this "verbosity bias," finding that GPT-4 prefers longer responses even when shorter responses are more accurate and informative. This bias creates perverse incentives for evaluated systems to produce bloated outputs.

**Case Study 3: Style Over Substance.** Table 1 from Wataoka et al. [36] illustrates a case where GPT-4 preferred its own response to a query about blue items over a response from GPT-3.5-Turbo, despite human evaluators preferring the GPT-3.5-Turbo response. GPT-4's response began with a hedging preamble ("As a language model AI, I can't see the physical objects around you...") that GPT-4 apparently found stylistically preferable, while human evaluators valued the directness of the GPT-3.5-Turbo response.

**Case Study 4: Hallucination Detection Failures.** Kulkarni et al. [39] conduct a large-scale evaluation of hallucination detection metrics, finding that current approaches "often fail to align with human judgments" and "show inconsistent gains with parameter scaling." LLM-based evaluation with GPT-4 achieves the best overall results among automated metrics but still falls short of reliable hallucination detection.

**Case Study 5: Multi-Agent Evaluation Cascades.** Dorner et al. [40] demonstrate fundamental limitations in using models as judges at the evaluation frontier. Their main result shows that when the judge is no more accurate than the evaluated model, no debiasing method can decrease the required amount of ground truth labels by more than half. This theoretical limit, confirmed empirically, implies that LLM-as-Judge cannot reliably evaluate models at or beyond the judge's own capability level.

### 3.4.3 Comparison with Human Judgment

The appropriate benchmark for LLM judges depends on the application. For training signal generation, consistency may matter more than absolute correctness. For safety verification, false negative rates are paramount. For benchmarking, alignment with human preferences is the relevant criterion.

Human judgment itself is imperfect. Inter-annotator agreement for subjective evaluation tasks typically ranges from 0.6 to 0.8 in Cohen's $\kappa$ or similar metrics [41]. Different humans may legitimately disagree about quality, particularly for open-ended creative tasks. The question is not whether LLM judges are perfect but whether they are good enough for their intended use.

The evidence suggests that LLM judges are adequate for some applications but not others:

- **Adequate:** Rough quality filtering, initial candidate ranking, detecting obvious errors, evaluating objective criteria in constrained domains.

- **Inadequate:** Fine-grained quality distinctions, evaluating at or beyond judge capability, safety-critical verification, detecting subtle errors or adversarial examples, applications requiring high confidence (>95%).

The gap between adequate and inadequate applications is where system failures occur. Developers may assume that because LLM judges work well for rough filtering, they will work well for fine-grained verification—a fallacy that leads to over-reliance and eventual failure.

### 3.4.4 Limitations of Current Evaluations

The evaluation of LLM judges itself suffers from methodological limitations that may understate the problem.

**Circular evaluation:** Many studies evaluate LLM judges against human preferences, but human preferences are themselves shaped by exposure to AI-generated content. As AI systems become more prevalent, the distinction between "human preference" and "preference for AI-generated content that resembles training data" becomes blurred.

**Selection bias:** Published studies may overrepresent evaluation settings where LLM judges perform well. Studies finding poor performance may go unpublished or receive less attention, creating a file drawer effect [42].

**Static evaluation:** Most evaluations measure performance on fixed benchmarks, but real-world deployment involves non-stationary distributions. LLM judges may degrade in performance as the distribution of evaluated content shifts over time.

**Insufficient adversarial testing:** Few studies systematically evaluate LLM judge robustness to adversarial manipulation. The vulnerability of MT-Bench to template attacks [43] demonstrates that current evaluation protocols may be easily gamed.

**Nested evaluation blind spot:** Critically, almost no published studies evaluate the performance of nested LLM judge systems—the very architecture that is increasingly common in agentic AI. The mathematical analysis of Section 3.3 predicts severe degradation, but empirical confirmation is limited.

## 3.5 Formal Verification Alternative

### 3.5.1 What Formal Verification Provides

Formal verification offers an alternative to probabilistic supervision that can provide guarantees impossible to achieve with LLM-based approaches. This section introduces formal verification and explains what it can and cannot provide for agentic AI systems.

Formal verification is the process of proving or disproving the correctness of a system with respect to a formal specification using mathematical methods [44]. Unlike testing, which can only demonstrate the presence of errors (not their absence), formal verification can provide definitive proofs that a system satisfies its specification for all possible inputs and execution paths.

The key properties of formal verification include:

**Completeness:** Formal verification examines all possible behaviors of the system, not just those exercised by test cases. This is essential for safety-critical applications where rare edge cases can cause catastrophic failures.

**Mathematical rigor:** Verification results are theorems derived from axioms, not empirical observations subject to sampling error. When a property is proven, it holds with certainty (modulo any assumptions in the model).

**Compositional reasoning:** Formal methods support modular verification, where components are verified independently and their properties composed to establish system-level guarantees [45].

**Counterexample generation:** When verification fails, formal methods typically produce concrete counterexamples demonstrating how the specification is violated. These counterexamples are invaluable for debugging and repair.

### 3.5.2 Model Checking for Agent Supervision

Model checking is a fully automated formal verification technique that systematically explores the state space of a system to verify properties expressed in temporal logic [46]. For agentic AI systems, model checking can provide runtime verification of behavioral constraints.

The AgentGuard framework [47] exemplifies this approach. It operates as an inspection layer that observes agent I/O and abstracts it into formal events corresponding to state transitions. An online learner builds and updates a Markov Decision Process (MDP) modeling the agent's behavior, and probabilistic model checking verifies quantitative properties in real-time.

Key capabilities include:

**Probabilistic reachability:** Verifying that the probability of reaching an error state remains below a specified threshold. For example: "The probability of unauthorized data access is at most $10^{-6}$ per session."

**Expected cost bounds:** Verifying that expected resource consumption remains within limits. For example: "The expected API call cost per task completion is at most $0.50."

**Safety properties:** Verifying that dangerous states are never reached. For example: "The system never executes a financial transaction without cryptographic authorization."

**Liveness properties:** Verifying that desired states are eventually reached. For example: "Every user request receives a response within 30 seconds."

### 3.5.3 Comparison of Guarantees

The guarantees provided by formal verification differ fundamentally from those of LLM-based supervision:

| Aspect | LLM-as-Judge | Formal Verification |
|--------|--------------|---------------------|
| Coverage | Sample-based (finite test cases) | Exhaustive (all possible behaviors) |
| Certainty | Probabilistic (confidence intervals) | Definitive (mathematical proof) |
| Scalability | High (evaluates any output) | Limited (state space explosion) |
| Applicability | Open-ended, semantic tasks | Well-defined, structural properties |
| Error detection | Pattern matching, learned heuristics | Systematic state space exploration |
| Guarantees | "Probably correct" | "Provably correct under model assumptions" |

The choice between approaches depends on the nature of the property being verified. For semantic properties like "Is this response helpful?" or "Does this text make sense?", formal verification is inapplicable—the properties are inherently subjective and not amenable to formal specification. For structural properties like "Does this code contain SQL injection vulnerabilities?" or "Does this plan violate resource constraints?", formal verification can provide guarantees that LLM judges cannot.

### 3.5.4 When Formal Methods Are Necessary

Formal verification becomes necessary when:

**The cost of failure is high.** In safety-critical applications (medical devices, autonomous vehicles, financial systems), the consequences of errors justify the cost of formal verification. The probabilistic guarantees of LLM judges are insufficient when failures cause harm.

**The system must operate in adversarial environments.** Attackers actively seek edge cases that evade detection. Only exhaustive verification can provide confidence that no such edge cases exist.

**Regulatory requirements demand evidence.** Many regulated industries require documented evidence of correctness. Formal verification provides evidence that testing cannot.

**The property is structural and formally specifiable.** Not all properties can be formally specified, but those that can should be formally verified.

**The system is safety-critical and operates autonomously.** Human oversight is impractical for systems operating at machine speed. Formal verification provides continuous assurance without human latency.

For agentic AI, the appropriate architecture likely combines LLM-based evaluation for semantic properties with formal verification for structural properties. The challenge is identifying which properties fall into each category and designing systems that apply the appropriate verification method to each.

## 3.6 Original Contribution: The Recursive Error Propagation Model (REPM)

### 3.6.1 Model Specification

This section presents the Recursive Error Propagation Model (REPM), a mathematical framework for analyzing error accumulation in nested LLM evaluation systems. REPM formalizes the degradation of judgment quality with nesting depth and provides tools for determining safe operating parameters.

**System Definition.** Consider a nested evaluation system consisting of $n$ levels. At each level $k \in \{1, 2, \ldots, n\}$, a judge $J_k$ evaluates the output from level $k-1$. The ground truth at level 0 is a binary value $y_0 \in \{0, 1\}$ representing the true quality or correctness of the original agent output.

Each judge $J_k$ is characterized by:
- True positive rate: $\text{TPR}_k = P(J_k = 1 | y_{k-1} = 1)$
- True negative rate: $\text{TNR}_k = P(J_k = 0 | y_{k-1} = 0)$
- False positive rate: $\text{FPR}_k = 1 - \text{TNR}_k$
- False negative rate: $\text{FNR}_k = 1 - \text{TPR}_k$

The error probability of judge $k$ is:
$$p_{e,k} = \pi_0 \cdot \text{FPR}_k + \pi_1 \cdot \text{FNR}_k$$

where $\pi_0 = P(y_0 = 0)$ and $\pi_1 = P(y_0 = 1)$ are the priors.

**State Evolution.** Define $y_k$ as the ground truth at level $k$, which is the correctness of the judgment produced by judge $J_k$. The relationship between levels depends on the judgment semantics:

For error-detection semantics (where judges attempt to detect errors in the level below), the system state evolves according to:

$$y_k = y_{k-1} \oplus \mathbb{1}[J_k \neq y_{k-1}]$$

where $\oplus$ denotes XOR and $\mathbb{1}[\cdot]$ is the indicator function. This captures that an incorrect judgment flips the state.

For quality-assessment semantics (where judges assess quality directly), the system state is simply the judgment itself:

$$y_k = J_k$$

**Error Probability Recursion.** The central quantity of interest is $P_n = P(y_n \neq y_0)$, the probability that the final judgment after $n$ levels differs from the ground truth.

For identical judges with error probability $p_e$ and error-detection semantics, we derive:

$$P_n = \frac{1 - (1 - 2p_e)^n}{2}$$

This closed-form expression is the foundation of REPM. It shows that error probability depends only on the single-judge error rate $p_e$ and the nesting depth $n$.

### 3.6.2 Closed-Form Derivation

**Theorem 3.1 (REPM Closed Form).** For a nested evaluation system with $n$ identical judges, each with error probability $p_e$, the probability that the final judgment differs from ground truth is:

$$P_n = \frac{1 - (1 - 2p_e)^n}{2}$$

**Proof.** We proceed by induction. For $n = 1$, the probability of error is simply $p_e$. The formula gives:

$$P_1 = \frac{1 - (1 - 2p_e)}{2} = \frac{2p_e}{2} = p_e$$

establishing the base case.

For the inductive step, assume the formula holds for $n-1$ levels. At level $n$, an error occurs if either:
1. The judgment at level $n-1$ was correct (probability $1 - P_{n-1}$) and judge $n$ makes an error (probability $p_e$), or
2. The judgment at level $n-1$ was incorrect (probability $P_{n-1}$) and judge $n$ is correct (probability $1 - p_e$).

Therefore:

$$P_n = (1 - P_{n-1}) \cdot p_e + P_{n-1} \cdot (1 - p_e) = p_e + P_{n-1} - 2p_e P_{n-1}$$

Substituting the inductive hypothesis $P_{n-1} = \frac{1 - (1 - 2p_e)^{n-1}}{2}$:

$$P_n = p_e + \frac{1 - (1 - 2p_e)^{n-1}}{2} - 2p_e \cdot \frac{1 - (1 - 2p_e)^{n-1}}{2}$$

$$= p_e + \frac{1 - (1 - 2p_e)^{n-1}}{2} - p_e(1 - (1 - 2p_e)^{n-1})$$

$$= p_e + \frac{1}{2} - \frac{(1 - 2p_e)^{n-1}}{2} - p_e + p_e(1 - 2p_e)^{n-1}$$

$$= \frac{1}{2} - \frac{(1 - 2p_e)^{n-1}}{2} + p_e(1 - 2p_e)^{n-1}$$

$$= \frac{1}{2} - \frac{(1 - 2p_e)^{n-1}}{2}(1 - 2p_e)$$

$$= \frac{1 - (1 - 2p_e)^n}{2}$$

This completes the induction. $\square$

### 3.6.3 Critical Threshold Analysis

The closed-form expression enables analysis of critical thresholds in nested evaluation systems.

**Definition 3.1 (Critical Depth).** The critical depth $n^*(\alpha)$ for confidence level $\alpha$ is the maximum number of nesting levels such that $P_n \leq 1 - \alpha$.

**Theorem 3.2 (Critical Depth Formula).** For error probability $p_e < 0.5$ and confidence level $\alpha > 0.5$:

$$n^*(\alpha) = \frac{\ln(2\alpha - 1)}{\ln(1 - 2p_e)}$$

**Proof.** Setting $P_n = 1 - \alpha$ and solving for $n$:

$$\frac{1 - (1 - 2p_e)^n}{2} = 1 - \alpha$$

$$(1 - 2p_e)^n = 2\alpha - 1$$

$$n = \frac{\ln(2\alpha - 1)}{\ln(1 - 2p_e)}$$

Since $p_e < 0.5$, we have $1 - 2p_e > 0$, and since $\alpha > 0.5$, we have $2\alpha - 1 > 0$. The denominator is negative (as $1 - 2p_e < 1$), and the numerator is also negative (as $2\alpha - 1 < 1$), yielding a positive critical depth. $\square$

**Corollary 3.1 (Random Guessing Threshold).** The depth at which error probability reaches 0.5 (no better than random guessing) is:

$$n^*_{0.5} = -\frac{\ln(2)}{\ln(1 - 2p_e)} \approx \frac{0.347}{p_e}$$

for small $p_e$.

This result has immediate practical implications. A system with judges having 5% error rate ($p_e = 0.05$) reaches random-guessing performance at approximately 7 levels. With 10% error rate, the threshold is approximately 3 levels.

**Table 3.1: Critical Depths for Various Error Rates and Confidence Levels**

| $p_e$ | $n^*_{0.9}$ | $n^*_{0.8}$ | $n^*_{0.7}$ | $n^*_{0.5}$ |
|-------|-------------|-------------|-------------|-------------|
| 0.01 | 13 | 22 | 30 | 35 |
| 0.05 | 3 | 5 | 6 | 7 |
| 0.10 | 2 | 3 | 4 | 4 |
| 0.15 | 1 | 2 | 2 | 3 |
| 0.20 | 1 | 1 | 2 | 2 |

The table reveals that even modest error rates severely constrain feasible nesting depths. For high-confidence applications ($\alpha = 0.9$), judges with 10% error rates can be nested at most 2 levels before confidence degrades below threshold.

### 3.6.4 Parameter Estimation from Experimental Data

REPM requires estimation of the single-judge error probability $p_e$. This section describes estimation methods from experimental data.

**Method 1: Direct Error Measurement.** Given a dataset of $N$ evaluation items with ground truth labels, the empirical error rate is:

$$\hat{p}_e = \frac{1}{N} \sum_{i=1}^{N} \mathbb{1}[J(x_i) \neq y(x_i)]$$

This estimator is unbiased and consistent, with variance $\text{Var}(\hat{p}_e) = p_e(1-p_e)/N$.

**Method 2: Human Agreement Proxy.** When ground truth is unavailable, human-LLM agreement can serve as a proxy. If human judges have error rate $p_h$ and LLM judges have error rate $p_e$, and errors are independent, the observed agreement is:

$$A = (1-p_h)(1-p_e) + p_h p_e$$

Solving for $p_e$ given observed agreement $A$ and estimated human error rate $p_h$:

$$p_e = \frac{A + p_h - 1}{2p_h - 1}$$

This method requires an estimate of human error rate, which can be obtained from inter-annotator agreement studies.

**Method 3: Bayesian Estimation.** Incorporating prior knowledge about judge performance, Bayesian estimation provides posterior distributions over $p_e$. With a Beta($\alpha$, $\beta$) prior and $k$ errors observed in $N$ trials, the posterior is Beta($\alpha + k$, $\beta + N - k$).

From the literature reviewed in Section 3.4, we estimate representative $p_e$ values:
- High-quality judges (GPT-4 on objective tasks): $p_e \approx 0.05$
- Medium-quality judges (GPT-4 on subjective tasks): $p_e \approx 0.15$
- Lower-quality judges (smaller models, complex tasks): $p_e \approx 0.25$

### 3.6.5 Validation Against Published Results

REPM predictions can be validated against published experimental results on nested evaluation systems.

**Validation 1: Dorner et al. [40].** This study demonstrates that when judges are no more accurate than evaluated models, debiasing provides limited benefit. REPM predicts that in such scenarios ($p_e \approx 0.5$), error probability rapidly approaches 0.5 regardless of nesting depth, consistent with their finding that "no debiasing method can decrease the required amount of ground truth labels by more than half."

**Validation 2: Multi-Agent Debate Studies.** Du et al. [25] show that multi-agent debate can improve reasoning accuracy, but with diminishing returns as more agents are added. REPM predicts exactly this pattern: each additional evaluation layer provides less marginal benefit as the base confidence degrades.

**Validation 3: Self-Correction Studies.** Kamoi et al. [24] find that LLM self-correction often fails because models cannot reliably recognize their own errors. REPM explains this as follows: if the self-evaluating model has error rate $p_e$ for both generation and evaluation, the probability of correct self-correction is bounded by the recursive error formula, which degrades rapidly.

### 3.6.6 Design Guidelines for Maximum Nesting Depth

REPM enables principled design decisions about nesting depth in agentic systems.

**Guideline 1: Determine Required Confidence.** The first design step is establishing the required confidence level $\alpha$ based on application requirements. Safety-critical applications may require $\alpha \geq 0.99$, while lower-stakes applications may accept $\alpha \geq 0.8$.

**Guideline 2: Estimate Judge Error Rate.** Use empirical evaluation or literature estimates to determine $p_e$ for the specific judge and task domain. Account for domain difficulty—judges may perform better on objective tasks than subjective ones.

**Guideline 3: Calculate Maximum Depth.** Apply Theorem 3.2 to compute $n^*(\alpha)$. Do not exceed this depth in system design.

**Guideline 4: Include Safety Margin.** Reduce the calculated maximum depth by 20-30% to account for:
- Correlated errors across judges (violating independence assumptions)
- Distribution shift between evaluation and deployment
- Degradation over time as evaluated systems adapt

**Guideline 5: Implement Verification Checkpoints.** At critical decision points, insert non-probabilistic verification (formal methods, human review, oracles) to reset error accumulation.

**Example Application.** Consider a multi-agent coding system where each agent's output is reviewed by another agent before integration. If judges have $p_e = 0.10$ and the application requires $\alpha = 0.85$ confidence:

$$n^*(0.85) = \frac{\ln(2 \cdot 0.85 - 1)}{\ln(1 - 2 \cdot 0.10)} = \frac{\ln(0.7)}{\ln(0.8)} \approx 3.5$$

With a 25% safety margin, the maximum safe nesting depth is approximately 2 levels. A system with more than 2 nested review layers will likely fail to meet its confidence requirements.

## 3.7 Conclusion

This chapter has examined the LLM-as-Judge paradigm through mathematical, empirical, and architectural lenses. The analysis reveals a fundamental tension: the paradigm promises scalable supervision but introduces recursive error structures that mathematically guarantee degradation beyond critical thresholds.

The key findings include:

**Mathematical inevitability of degradation.** For any judge with non-zero error probability, nested evaluation systems exhibit exponential confidence degradation. The closed-form expression $P_n = \frac{1 - (1 - 2p_e)^n}{2}$ quantifies this degradation precisely.

**Critical threshold phenomena.** Systems reach random-guessing performance at finite depths determined by judge accuracy. With realistic error rates of 5-15%, critical depths range from 3 to 7 levels—far shallower than many proposed agentic architectures.

**Empirical confirmation of limitations.** Published studies document LLM judge error rates, biases, and inconsistencies that align with REPM predictions. Self-preference bias, position bias, and capability limitations create conditions for the error propagation that REPM formalizes.

**Formal verification as partial solution.** For structural properties amenable to formal specification, verification methods can provide guarantees impossible with probabilistic judges. The appropriate architecture combines formal verification for structural properties with LLM evaluation for semantic properties.

**Design guidelines for safe nesting.** REPM provides practical tools for determining maximum safe nesting depths based on application requirements and judge capabilities.

The implications for agentic AI architecture are profound. Systems that rely on deep nesting of LLM judges are structurally unsound, regardless of the capabilities of individual models. The path to reliable agentic AI requires:

1. Limiting recursion depth to levels consistent with confidence requirements
2. Inserting non-probabilistic verification at critical checkpoints
3. Designing supervision architectures that avoid deep nesting entirely
4. Treating supervision as a first-class architectural concern, not an implementation detail

As we turn to Chapter 4's analysis of explainability, these themes continue. The opacity of LLM-based judgments compounds the challenges of understanding and debugging agentic behavior. When judges cannot explain their reasoning and their errors propagate through nested structures, the result is systems that fail unpredictably and resist diagnosis.

The recursive error propagation problem is not a temporary limitation awaiting solution through larger models or better prompting. It is a mathematical property of probabilistic supervision that can only be addressed through architectural reform. The agentic AI systems of the future must be built on foundations that acknowledge this reality, incorporating formal verification, bounded recursion, and deterministic constraints as essential components rather than afterthoughts.

---

## References

[1] K. Papineni, S. Roukos, T. Ward, and W.-J. Zhu, "BLEU: A method for automatic evaluation of machine translation," in *Proc. 40th Annu. Meeting Assoc. Comput. Linguist.*, 2002, pp. 311-318.

[2] L. Zheng, W.-L. Chiang, Y. Sheng, S. Zhuang, Z. Wu, Y. Zhuang, Z. Lin, Z. Li, D. Li, E. Xing, et al., "Judging LLM-as-a-judge with MT-bench and chatbot arena," *Adv. Neural Inf. Process. Syst.*, vol. 36, 2024.

[3] W.-L. Chiang, L. Zheng, Y. Sheng, A. N. Angelopoulos, T. Li, D. Li, H. Zhang, B. Zhu, M. Jordan, J. E. Gonzalez, and I. Stoica, "Chatbot arena: An open platform for evaluating LLMs by human preference," *arXiv preprint arXiv:2403.04132*, 2024.

[4] X. Li, W. Zhang, Y. Sun, W. Liu, and S. Li, "AlpacaEval: An automatic evaluator for instruction-following language models," 2023.

[5] Y. Bai, S. Kadavath, S. Kundu, A. Askell, J. Kernion, A. Jones, A. Chen, A. Goldie, A. Mirhoseini, C. McKinnon, et al., "Constitutional AI: Harmlessness from AI feedback," *arXiv preprint arXiv:2212.08073*, 2022.

[6] A. Madaan, N. Tandon, P. Gupta, S. Hallinan, L. Gao, S. Wiegreffe, U. Alon, N. Dziri, S. Prabhumoye, Y. Yang, et al., "Self-refine: Iterative refinement with self-feedback," *Adv. Neural Inf. Process. Syst.*, vol. 36, 2024.

[7] Y. Du, S. Li, A. Torralba, J. B. Tenenbaum, and I. Mordatch, "Improving factuality and reasoning in language models through multiagent debate," *arXiv preprint arXiv:2305.14325*, 2023.

[8] R. A. Bradley and M. E. Terry, "Rank analysis of incomplete block designs: I. The method of paired comparisons," *Biometrika*, vol. 39, no. 3/4, pp. 324-345, 1952.

[9] A. E. Elo, *The Rating of Chessplayers, Past and Present*. London: Batsford, 1978.

[10] L. Shi, W. Ma, and S. Vosoughi, "Judging the judges: A systematic investigation of position bias in pairwise comparative assessments by LLMs," *arXiv preprint arXiv:2406.07791*, 2024.

[11] T. B. Brown, B. Mann, N. Ryder, M. Subbiah, J. Kaplan, P. Dhariwal, A. Neelakantan, P. Shyam, G. Sastry, A. Askell, et al., "Language models are few-shot learners," *Adv. Neural Inf. Process. Syst.*, vol. 33, pp. 1877-1901, 2020.

[12] J. Wei, X. Wang, D. Schuurmans, M. Bosma, B. Ichter, F. Xia, E. Chi, Q. Le, and D. Zhou, "Chain-of-thought prompting elicits reasoning in large language models," *Adv. Neural Inf. Process. Syst.*, vol. 35, pp. 24824-24837, 2022.

[13] G. Bai, J. Liu, X. Bu, Y. He, J. Liu, Z. Zhou, Z. Lin, W. Su, T. Ge, B. Zheng, and W. Ouyang, "MT-Bench-101: A fine-grained benchmark for evaluating large language models in multi-turn dialogues," *arXiv preprint arXiv:2402.14762*, 2024.

[14] L. Ouyang, J. Wu, X. Jiang, D. Almeida, C. Wainwright, P. Mishkin, C. Zhang, S. Agarwal, K. Slama, A. Ray, et al., "Training language models to follow instructions with human feedback," *Adv. Neural Inf. Process. Syst.*, vol. 35, pp. 27730-27744, 2022.

[15] A. Glasse, N. McAleese, M. Trębacz, J. Aslanides, V. Firoiu, T. Ewalds, M. Rauh, L. Weidinger, M. Chadwick, P. Thacker, et al., "Improving alignment of dialogue agents via targeted human judgements," *arXiv preprint arXiv:2209.14375*, 2022.

[16] W.-L. Chiang, Z. Li, Z. Lin, Y. Sheng, Z. Wu, H. Zhang, L. Zheng, S. Zhuang, Y. Zhuang, J. E. Gonzalez, et al., "Vicuna: An open-source chatbot impressing GPT-4 with 90%* ChatGPT quality," 2023.

[17] L. Gao, J. Tow, B. Abbasi, S. Biderman, S. Black, A. DiPofi, C. Foster, L. Golding, J. Hsu, A. Le Noac'h, et al., "A framework for few-shot language model evaluation," *Zenodo*, 2023.

[18] J. S. Falcon, "DeepEval: A framework for evaluating LLMs," 2024.

[19] I. Wei, J. Zhao, and M. Lucic, "Promptfoo: LLM testing and evaluation framework," 2024.

[20] S. Es, J. James, L. Espinosa-Anke, and S. Schockaert, "RAGAS: Automated evaluation of retrieval augmented generation," *arXiv preprint arXiv:2309.15217*, 2023.

[21] P. Lewis, E. Perez, A. Piktus, F. Petroni, V. Karpukhin, N. Goyal, H. Küttler, M. Lewis, W.-t. Yih, T. Rocktäschel, et al., "Retrieval-augmented generation for knowledge-intensive NLP tasks," *Adv. Neural Inf. Process. Syst.*, vol. 33, pp. 9459-9474, 2020.

[22] M. Chen, J. Tworek, H. Jun, Q. Yuan, H. P. d. O. Pinto, J. Kaplan, H. Edwards, Y. Burda, N. Joseph, G. Brockman, et al., "Evaluating large language models trained on code," *arXiv preprint arXiv:2107.03374*, 2021.

[23] Q. Wu, G. Bansal, J. Zhang, Y. Wu, S. Zhang, E. Zhu, B. Li, L. Jiang, X. Zhang, and C. Wang, "AutoGen: Enabling next-gen LLM applications via multi-agent conversation framework," *arXiv preprint arXiv:2308.08155*, 2023.

[24] R. Kamoi, Y. Zhang, N. M. F. Rajani, and R. Aralikatte, "When can LLMs actually correct their own mistakes?" *arXiv preprint arXiv:2406.15671*, 2024.

[25] Y. Du, S. Li, A. Torralba, J. B. Tenenbaum, and I. Mordatch, "Improving factuality and reasoning in language models through multiagent debate," in *Proc. 41st Int. Conf. Mach. Learn.*, 2024.

[26] M. Mazeika, L. Phan, X. Yin, A. Zou, Z. Wang, N. Mu, E. Sakhaee, N. Li, S. Basart, B. Li, et al., "HarmBench: A standardized evaluation framework for automated red teaming and robust refusal," *arXiv preprint arXiv:2402.04249*, 2024.

[27] R. Rafailov, A. Sharma, E. Mitchell, S. Ermon, C. D. Manning, and C. Finn, "Direct preference optimization: Your language model is secretly a reward model," *Adv. Neural Inf. Process. Syst.*, vol. 36, 2024.

[28] K. Valmeekam, A. Olmo, S. Sreedharan, and S. Kambhampati, "Large language models still can't plan (a benchmark for LLMs on planning and reasoning about change)," *NeurIPS 2023 Foundation Models for Decision Making Workshop*, 2023.

[29] W. Li, M. Zhao, W. Dong, J. Cai, Y. Wei, M. Pocress, Y. Li, W. Yuan, X. Wang, R. Hou, et al., "Human-LLM alignment is highest on 0-5 grading scale," *arXiv preprint arXiv:2601.03444*, 2026.

[30] V. Hackl, "Is GPT-4 a reliable rater? Evaluating consistency in GPT-4 text ratings," *arXiv preprint arXiv:2308.02575*, 2023.

[31] T. M. Cover and J. A. Thomas, *Elements of Information Theory*. Hoboken, NJ: Wiley-Interscience, 2006.

[32] P. Wang, L. Li, L. Chen, Z. Cai, D. Zhu, B. Lin, Y. Cao, Q. Liu, T. Liu, and Z. Sui, "Large language models are not fair evaluators," *arXiv preprint arXiv:2305.17926*, 2023.

[33] N. S. Borse, R. C. Subramaniam, and N. S. Rebello, "Investigation of the inter-rater reliability between large language models and human raters in qualitative analysis," *arXiv preprint arXiv:2508.14764*, 2025.

[34] A. Panickssery, S. R. Bowman, and S. Feng, "LLM evaluators recognize and favor their own generations," *arXiv preprint arXiv:2404.13076*, 2024.

[35] F. Wataoka, Y. Kajiwara, and K. Mineshima, "Self-preference bias in LLM-as-a-judge," *arXiv preprint arXiv:2410.21819*, 2024.

[36] F. Wataoka, Y. Kajiwara, and K. Mineshima, "Self-preference bias in LLM-as-a-judge," in *Proc. 2025 Conf. Empir. Methods Natural Lang. Process.*, 2025.

[37] H. Saito, K. Arai, and S. Vosoughi, "Quantifying verbosity bias in LLM-as-a-judge," *arXiv preprint arXiv:2311.09601*, 2023.

[38] H. Wei, S. He, T. Xia, A. Wong, J. Lin, and M. Han, "Systematic evaluation of LLM-as-a-judge in LLM alignment tasks: Explainable metrics and diverse prompt templates," *arXiv preprint arXiv:2408.13006*, 2024.

[39] A. Kulkarni, Y. Zhang, J. R. A. Moniz, X. Ge, B.-H. Tseng, D. Piraviperumal, S. Swayamdipta, and H. Yu, "The mirage of hallucination detection," *Apple Machine Learning Research*, 2025.

[40] F. E. Dorner, V. Y. Nastl, and M. Hardt, "LLM as judge won't beat twice the data," in *Proc. 12th Int. Conf. Learn. Represent.*, 2025.

[41] J. R. Landis and G. G. Koch, "The measurement of observer agreement for categorical data," *Biometrics*, vol. 33, no. 1, pp. 159-174, 1977.

[42] J. P. Simmons, L. D. Nelson, and U. Simonsohn, "False-positive psychology: Undisclosed flexibility in data collection and analysis allows presenting anything as significant," *Psychol. Sci.*, vol. 22, no. 11, pp. 1359-1366, 2011.

[43] L. Zheng, W.-L. Chiang, Y. Sheng, T. Li, and I. Stoica, "The dangers of benchmark cheating: Template attacks on LLM-as-a-judge," *arXiv preprint arXiv:2410.16167*, 2024.

[44] E. M. Clarke, O. Grumberg, and D. Peled, *Model Checking*. Cambridge, MA: MIT Press, 1999.

[45] C. B. Jones, "Tentative steps toward a development method for interfering programs," *ACM Trans. Program. Lang. Syst.*, vol. 5, no. 4, pp. 596-619, 1983.

[46] E. M. Clarke, T. A. Henzinger, H. Veith, and R. Bloem, *Handbook of Model Checking*. Cham, Switzerland: Springer, 2018.

[47] M. Weyssow, A. Kamanda, and H. Sahraoui, "AgentGuard: Runtime verification of AI agents," *arXiv preprint arXiv:2509.23864*, 2025.

[48] D. Parker, "Multi-agent verification and control with probabilistic model checking," in *Quantitative Evaluation of Systems*, 2023, pp. 3-21.

[49] P. Kouvaros, E. Botoeva, and C. De Bonis-Campbell, "Formal verification of parameterised neural-symbolic multi-agent systems," in *Proc. 33rd Int. Joint Conf. Artif. Intell.*, 2024, pp. 111-119.

[50] A. Raghunathan, J. Steinhardt, and P. Liang, "Semidefinite relaxations for certifying robustness to adversarial examples," *Adv. Neural Inf. Process. Syst.*, vol. 31, 2018.

[51] A. Lomuscio and F. Raimondi, "Model checking knowledge, strategies, and games in multi-agent systems," in *Proc. 5th Int. Joint Conf. Auton. Agents Multiagent Syst.*, 2006, pp. 161-168.

[52] W. Penczek and A. Lomuscio, "Verifying epistemic properties of multi-agent systems via bounded model checking," *Fundamenta Informaticae*, vol. 55, no. 2, pp. 167-185, 2003.

[53] J. Chan, C. Chun, and S. Vosoughi, "ChatEval: A framework for evaluating LLMs via multi-agent debate," *arXiv preprint arXiv:2311.08692*, 2023.

[54] A. Thakur, K. Choudhary, V. S. Ramayapally, S. Vaidyanathan, and D. Hupkes, "Judging the judges: Evaluating alignment and vulnerabilities in LLMs-as-judges," *arXiv preprint arXiv:2406.12624*, 2024.

[55] T. Vu, K. Krishna, S. Alzubi, C. Tar, M. Faruqui, and Y.-H. Sung, "Foundational autoraters: Taming large language models for better automatic evaluation," *arXiv preprint arXiv:2407.10817*, 2024.

[56] K. Tyser, B. Segev, G. Longhitano, X.-Y. Zhang, Z. Meeks, J. Lee, U. Garg, N. Belsten, A. Shporer, M. Udell, et al., "AI-driven review systems: Evaluating LLMs in scalable and bias-aware academic reviews," *arXiv preprint arXiv:2408.10365*, 2024.

[57] D. Yu, S. Kaur, A. Gupta, J. Brown-Cohen, A. Goyal, and S. Arora, "Skill-mix: A flexible and expandable family of evaluations for AI models," *arXiv preprint arXiv:2310.17567*, 2023.

[58] C. Zhang, C. Zhang, S. Zheng, Y. Qiao, C. Li, M. Zhang, S. Damani, B. Dang, and J. Lee, "Hallucination detection and evaluation of large language model," *arXiv preprint arXiv:2512.22416*, 2025.

[59] Datadog, "Detecting hallucinations with LLM-as-a-judge: Prompt engineering and beyond," 2025.

[60] Adversa AI, "Cascading failures in agentic AI: Complete OWASP ASI08 security guide 2026," 2025.

[61] Artiquare, "Why multi-agent AI fails: The 0.95^10 problem," 2026.

[62] Galileo AI, "Why multi-agent AI systems fail and how to fix them," 2025.

[63] Maxim AI, "Multi-agent system reliability: Failure patterns, root causes, and production validation strategies," 2025.

[64] A. K. Souly, Q. Lu, D. Bowen, T. Trinh, E. Hsieh, S. Pandey, P. Abbeel, J. Svegliato, S. Emmons, O. Watkins, et al., "A strongreject for empty jailbreaks," *arXiv preprint arXiv:2402.10260*, 2024.

[65] R. Raju, S. Jain, B. Li, J. Li, and U. Thakkar, "Constructing domain-specific evaluation sets for LLM-as-a-judge," *arXiv preprint arXiv:2408.08808*, 2024.

[66] J. Saad-Falcon, O. Khattab, C. Potts, and M. Zaharia, "Ares: An automated evaluation framework for retrieval-augmented generation systems," *arXiv preprint arXiv:2311.09476*, 2023.

[67] O. Salaudeen and M. Hardt, "ImageNot: A contrast with ImageNet preserves model rankings," *arXiv preprint arXiv:2404.02112*, 2024.

[68] M. Weyssow, A. Kamanda, and H. Sahraoui, "CodeUltraFeedback: An LLM-as-a-judge dataset for aligning large language models to coding preferences," *arXiv preprint arXiv:2403.09032*, 2024.

[69] Y. Liu, N. S. Moosavi, and C. Lin, "LLMs as narcissistic evaluators: When ego inflates evaluation scores," *arXiv preprint arXiv:2311.09766*, 2023.

[70] H. Mania and S. Sra, "Why do classifier accuracies show linear trends under distribution shift?" *arXiv preprint arXiv:2012.15483*, 2020.

[71] H. Mania, J. Miller, L. Schmidt, M. Hardt, and B. Recht, "Model similarity mitigates test set overuse," *Adv. Neural Inf. Process. Syst.*, vol. 32, 2019.
