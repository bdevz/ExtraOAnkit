# Chapter 12: Adversarial Testing for Agentic Systems

## 12.1 Introduction

The deployment of autonomous agentic systems in safety-critical domains has created an urgent imperative for robust testing methodologies that extend far beyond conventional software quality assurance. As artificial intelligence agents transition from experimental prototypes to production systems managing financial transactions, healthcare decisions, and autonomous vehicle navigation, the consequences of undetected failures have escalated from mere inconvenience to potentially catastrophic outcomes [1]. Traditional software testing approaches, while foundational, prove fundamentally inadequate when applied to systems exhibiting emergent behaviors, non-deterministic decision-making, and complex multi-agent interactions that characterize modern agentic architectures.

The limitations of conventional testing methodologies become starkly apparent when examining the unique characteristics of agentic systems. Unlike deterministic software where inputs map predictably to outputs, AI agents operate within high-dimensional state spaces where identical inputs may produce divergent behaviors based on learned policies, environmental context, and interaction history [2]. The combinatorial explosion of possible states, actions, and inter-agent communication patterns renders exhaustive testing computationally infeasible. Furthermore, the adaptive nature of learning-based agents means that test cases effective at one point in time may become irrelevant as the system evolves, creating a moving target problem that static test suites cannot adequately address [3].

Adversarial testing emerges as a critical paradigm shift in addressing these challenges. Drawing from cybersecurity practices where red teams actively probe systems for vulnerabilities, adversarial testing for agentic systems involves the systematic generation of challenging scenarios designed to expose failure modes that might remain hidden under normal operating conditions [4]. This approach recognizes that the most dangerous failures are often those that occur at the boundaries of system competence, in edge cases that developers failed to anticipate, or under adversarial conditions where malicious actors deliberately exploit weaknesses.

The theoretical foundation for adversarial testing rests on the observation that robust systems must demonstrate resilience not merely to expected inputs but to deliberately challenging and potentially hostile conditions. This principle, articulated in the context of machine learning by Szegedy et al. [5] and extended to autonomous systems by subsequent researchers, suggests that test coverage must explicitly target the boundaries of system capability. For multi-agent systems, this boundary extends beyond individual agent behavior to encompass emergent properties arising from agent interactions, coordination protocols, and collective decision-making processes [6].

The economic and safety imperatives driving adversarial testing adoption are substantial. Industry reports indicate that AI system failures in production environments cost organizations an estimated $2.5 billion annually, with a significant portion attributable to inadequate pre-deployment testing [7]. More critically, incidents involving autonomous systems have resulted in loss of life, highlighting the ethical obligation to subject such systems to rigorous adversarial evaluation before deployment. The emerging regulatory landscape, including the European Union's AI Act and sector-specific guidelines for autonomous systems, increasingly mandates adversarial testing as a prerequisite for high-risk AI deployments [8].

This chapter presents a comprehensive framework for adversarial testing of agentic systems, addressing the theoretical foundations, practical methodologies, and evaluation metrics necessary for effective implementation. Section 12.2 examines red team methodology specifically adapted for agentic systems, establishing principles for organizing adversarial testing efforts and identifying agent-specific attack vectors. Section 12.3 explores automated adversarial test generation techniques, including fuzzing approaches, grammar-based generation, and evolutionary methods that can scale testing efforts beyond manual capabilities. Section 12.4 develops novel coverage metrics appropriate for agentic systems, addressing the limitations of traditional code coverage when applied to AI-driven behaviors. Section 12.5 presents the Agentic AI Failure Benchmark Suite, a comprehensive collection of test cases designed to evaluate system robustness across multiple failure categories. Section 12.6 introduces the Agent Adversarial Testing Framework (AATF), an original contribution providing an integrated approach to adversarial testing workflow, test generation, coverage measurement, and continuous integration. Finally, Section 12.7 synthesizes these elements and identifies directions for future research and development.

The methodologies presented in this chapter build upon and extend existing research in adversarial machine learning, software testing, and multi-agent systems. By integrating these perspectives into a unified framework, we provide practitioners with the tools necessary to evaluate agentic system robustness systematically and comprehensively. The goal is not merely to identify failures but to develop testing practices that drive continuous improvement in system design, ultimately contributing to the development of agentic systems that can be deployed with confidence in safety-critical applications.

## 12.2 Red Team Methodology for Agents

### 12.2.1 Red Teaming Principles for Agentic Systems

Red teaming, originating from military strategic planning, has evolved into a systematic approach for identifying security vulnerabilities and testing system robustness through adversarial simulation [9]. When applied to agentic AI systems, red teaming must adapt its principles to address the unique characteristics of autonomous agents, including their learning-based decision-making, emergent behaviors, and complex interaction patterns. The fundamental principle underlying effective red teaming for agents is the assumption of an intelligent adversary capable of understanding and exploiting system weaknesses, rather than merely injecting random perturbations or edge cases [10].

The first principle of agent red teaming is **behavioral targeting**. Unlike traditional software where vulnerabilities typically manifest as code-level defects, agentic systems exhibit failures through inappropriate behaviors, suboptimal decisions, or harmful actions. Red team activities must therefore focus on inducing specific behavioral failures rather than merely achieving code coverage or triggering exceptions. This behavioral focus requires red team operators to develop deep understanding of agent decision-making processes, policy structures, and reward mechanisms that guide agent behavior [11].

The second principle is **interaction complexity exploitation**. Multi-agent systems introduce combinatorial complexity through inter-agent communication, coordination protocols, and emergent collective behaviors. Effective red teaming must systematically explore this interaction space, identifying scenarios where agent coordination breaks down, communication protocols are exploited, or collective decisions lead to undesirable outcomes [12]. This principle recognizes that multi-agent failures often arise not from individual agent deficiencies but from interaction dynamics that are difficult to predict or control.

The third principle is **adaptive adversary modeling**. Red team strategies must evolve in response to agent adaptations, particularly for learning-based systems that may improve their defenses based on observed attacks. This requires red teaming approaches that incorporate feedback loops, where successful attack strategies inform subsequent testing iterations, and where agent responses to adversarial inputs are analyzed to identify persistent vulnerabilities [13]. The adaptive nature of both attackers and defenders creates an arms race dynamic that red teaming must actively simulate.

The fourth principle is **context-aware attack generation**. Agentic systems operate within specific environmental contexts that constrain possible behaviors and define acceptable action spaces. Effective red teaming must generate attacks that are contextually appropriate, respecting environmental constraints while pushing agents toward failure boundaries. This contextual awareness distinguishes sophisticated red teaming from naive perturbation-based approaches that may generate inputs violating environmental assumptions [14].

### 12.2.2 Agent-Specific Attack Vectors

Agentic systems present a distinctive attack surface that extends beyond traditional software vulnerabilities to encompass AI-specific weaknesses in perception, reasoning, decision-making, and coordination. Understanding these attack vectors is essential for organizing effective red team operations and developing comprehensive test coverage.

**Perception Attacks** target the sensory processing components that enable agents to perceive their environment. For vision-based agents, adversarial examples can cause misclassification of critical objects, leading to dangerous decision-making [15]. For language-based agents, prompt injection attacks can manipulate natural language understanding, causing agents to misinterpret instructions or extract unintended information [16]. Multi-modal agents face compounded risks as attacks can target any sensory channel or exploit inconsistencies between modalities.

**Reasoning Attacks** exploit limitations in agent cognitive architectures, including planning algorithms, logical inference systems, and knowledge representation structures. Chain-of-thought reasoning, widely used in large language model agents, can be manipulated through carefully crafted prompts that lead agents down erroneous reasoning paths [17]. Goal misgeneralization attacks cause agents to pursue objectives that diverge from intended goals when deployed in contexts differing from training environments.

**Action Space Attacks** focus on the execution components that translate agent decisions into environmental effects. These attacks may exploit actuation limitations, timing vulnerabilities, or action sequencing weaknesses. For physical agents, action space attacks can induce unsafe behaviors by manipulating the relationship between planned actions and executed movements [18].

**Communication Attacks** target inter-agent messaging protocols in multi-agent systems. Message manipulation attacks alter the content of agent communications to induce coordination failures or deceptive behaviors. Denial-of-service attacks disrupt communication channels, forcing agents to operate with incomplete information [19]. Protocol exploitation attacks leverage weaknesses in communication protocols to inject unauthorized messages or impersonate legitimate agents.

**Coordination Attacks** exploit vulnerabilities in collective decision-making mechanisms. Byzantine agent attacks introduce malicious agents that deliberately disrupt group coordination. Consensus manipulation attacks target agreement protocols, causing groups to reach incorrect collective decisions. Emergent behavior attacks induce undesirable system-level properties that arise from apparently reasonable individual agent behaviors [20].

**Learning System Attacks** target the training processes and learned policies underlying agent behavior. Data poisoning attacks corrupt training data to induce persistent behavioral biases. Reward hacking attacks exploit misspecified reward functions to achieve high measured performance while failing to accomplish intended objectives. Model extraction attacks steal agent policies through systematic query analysis [21].

### 12.2.3 Threat Modeling for Agentic Systems

Threat modeling provides a structured approach for identifying and prioritizing potential attacks against agentic systems. Traditional threat modeling frameworks such as STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege) require adaptation to address AI-specific concerns [22]. The following extended threat model incorporates agent-specific considerations:

**Agent Identity Threats** encompass attacks on agent authentication, authorization, and identity management. These include agent spoofing where malicious entities impersonate legitimate agents, privilege escalation where agents gain unauthorized capabilities, and identity confusion where agents fail to correctly identify interaction partners [23].

**Behavioral Integrity Threats** address attacks that cause agents to behave in ways violating their intended functionality. This category includes goal hijacking where agent objectives are subverted, policy corruption where learned behaviors are degraded, and behavioral inconsistency where agents exhibit unpredictable or contradictory actions [24].

**Information Flow Threats** concern unauthorized access to, or manipulation of, information processed by agentic systems. These threats include information leakage where sensitive data is exposed through agent outputs, observation manipulation where agent perceptions are altered, and knowledge poisoning where agent knowledge bases are corrupted [25].

**Coordination Threats** specifically address multi-agent system vulnerabilities. These include consensus attacks that disrupt agreement protocols, coordination breakdown where agent cooperation fails, and emergent dysfunction where system-level properties emerge that violate design specifications [26].

**Environmental Threats** encompass attacks on the operational context within which agents function. These include context manipulation where environmental conditions are altered to induce agent failures, simulation divergence where training environments inadequately represent deployment conditions, and boundary violation where agents operate outside their intended scope [27].

### 12.2.4 Red Team Organization

Effective red team operations for agentic systems require careful organizational structure that balances independence, expertise, and integration with development teams. The following organizational model addresses these requirements:

**Independent Red Team Structure**: Red teams must maintain operational independence from development organizations to ensure objective evaluation without organizational pressure to minimize findings. This independence should be structural, with red teams reporting to security or risk management functions rather than engineering leadership [28]. However, independence must be balanced against the need for sufficient system access and domain expertise to conduct meaningful testing.

**Cross-Functional Expertise**: Effective red teaming for agents requires diverse expertise spanning AI/ML, software security, domain knowledge, and adversarial thinking. Red teams should include members with deep understanding of the specific agent architectures being tested, security researchers familiar with attack methodologies, and domain experts who can evaluate the real-world implications of identified vulnerabilities [29].

**Continuous Engagement Model**: Red teaming should not be treated as a one-time assessment but as a continuous activity integrated throughout the system lifecycle. This continuous model includes pre-deployment testing, periodic reassessment as systems evolve, and ongoing monitoring for newly discovered attack vectors. The continuous approach recognizes that agent vulnerabilities may emerge from environmental changes, adversarial innovation, or system adaptations [30].

**Responsible Disclosure Process**: Red team findings must be communicated through structured processes that ensure appropriate remediation while managing organizational risk. This includes severity classification, remediation timelines, and escalation procedures for critical vulnerabilities. The disclosure process should balance transparency with the need to prevent premature disclosure that could enable malicious exploitation [31].

**Metrics and Reporting**: Red team effectiveness should be measured through metrics including vulnerability discovery rates, time-to-discovery for specific vulnerability classes, and remediation verification rates. Reporting should provide actionable information enabling development teams to address identified issues while maintaining appropriate confidentiality [32].

## 12.3 Automated Adversarial Test Generation

### 12.3.1 Test Generation Approaches

The complexity and scale of agentic systems necessitate automated approaches to adversarial test generation that can systematically explore vast input spaces and identify failure-inducing scenarios. Manual test creation, while valuable for targeted testing, cannot achieve the coverage necessary for comprehensive robustness evaluation. Automated test generation approaches for agentic systems build upon techniques developed for software testing while incorporating AI-specific considerations related to high-dimensional state spaces, learned behaviors, and emergent properties [33].

**Model-Based Test Generation** leverages formal or semi-formal models of agent behavior to systematically generate test cases targeting specific model properties. These models may capture agent decision-making logic, environmental dynamics, or interaction protocols. Test generation from models can achieve systematic coverage of modeled behaviors while identifying discrepancies between model predictions and actual system behavior [34]. The effectiveness of model-based approaches depends on model fidelity; incomplete or inaccurate models may miss important failure modes.

**Search-Based Test Generation** employs optimization algorithms to search for inputs that maximize test objectives such as fault detection or coverage metrics. These approaches treat test generation as an optimization problem, using techniques such as genetic algorithms, simulated annealing, or gradient-based optimization to navigate high-dimensional input spaces [35]. Search-based methods can discover unexpected failure cases that might not be anticipated by human testers or captured by system models.

**Learning-Based Test Generation** utilizes machine learning to learn effective test generation strategies from experience. Reinforcement learning approaches train test generation agents to maximize discovery of system failures, while supervised learning approaches learn from historical test data to predict which inputs are likely to reveal vulnerabilities [36]. Learning-based methods can adapt to system characteristics and improve over time as more testing experience is accumulated.

**Combination Approaches** integrate multiple test generation techniques to leverage complementary strengths. Hybrid approaches may use model-based generation for systematic coverage of known behaviors while employing search-based or learning-based methods for exploration of unknown regions of the input space. The integration of multiple approaches can achieve more comprehensive testing than any single technique alone [37].

### 12.3.2 Fuzzing for Agents

Fuzzing, a testing technique that involves generating and injecting malformed or unexpected inputs to trigger system failures, has proven highly effective for software security testing and is increasingly applied to AI systems [38]. Coverage-guided fuzzing, which prioritizes inputs that achieve new code coverage, has demonstrated particular effectiveness in discovering software vulnerabilities. Adapting fuzzing techniques for agentic systems requires addressing unique challenges related to input representation, feedback mechanisms, and oracle definition.

**Input Representation for Agent Fuzzing**: Agent inputs typically involve complex structured data including sensory observations, communication messages, and environmental states. Effective fuzzing requires input representations that enable meaningful mutation while preserving structural validity. Grammar-based fuzzing uses formal grammars to define valid input structures, enabling generation of syntactically correct but semantically challenging inputs [39]. Protocol-aware fuzzing leverages knowledge of agent communication protocols to generate messages that respect protocol structure while exploring edge cases.

**Coverage-Guided Agent Fuzzing**: Traditional coverage-guided fuzzing uses code coverage as feedback to guide input generation toward unexplored program paths. For agentic systems, code coverage proves insufficient as agents may exhibit diverse behaviors while executing the same code paths due to learned policy variations. Coverage metrics for agent fuzzing must capture behavioral diversity, including state space coverage, action diversity, and interaction pattern coverage [40].

**Feedback Mechanisms**: Effective fuzzing requires feedback mechanisms that indicate when generated inputs have triggered interesting system behaviors. For agents, feedback may include exception detection, reward signal analysis, behavior anomaly detection, or safety constraint violation identification. Multi-objective feedback that considers multiple dimensions of system behavior can guide fuzzing toward comprehensive vulnerability discovery [41].

**Oracle Definition**: Fuzzing requires oracles that determine whether observed behaviors constitute failures. For agents, oracle definition is complicated by the complexity of expected behavior specifications and the difficulty of automatically determining whether observed behaviors are correct. Approaches include specification-based oracles that check behavior against formal requirements, reference oracles that compare behavior against trusted implementations, and anomaly detection oracles that flag unusual behaviors for manual review [42].

**Seed Corpus Development**: Effective fuzzing requires seed inputs that represent typical operational scenarios. For agents, seed development involves collecting representative observations, communication sequences, and environmental states from normal operation. Seed quality significantly impacts fuzzing effectiveness, as high-quality seeds provide starting points for mutation that are more likely to generate realistic failure-inducing scenarios [43].

### 12.3.3 Grammar-Based Generation

Grammar-based test generation leverages formal grammars to define the structure of valid inputs, enabling systematic generation of syntactically correct test cases. For agentic systems, grammars can capture the structure of natural language instructions, communication protocols, environmental descriptions, and action sequences [44].

**Natural Language Instruction Grammars**: Agents receiving natural language instructions can be tested using grammars that capture valid instruction structures while enabling generation of challenging variations. These grammars may include rules for instruction complexity, ambiguity, and edge cases that might confuse language understanding components. Grammar-based generation can systematically explore the space of possible instructions, identifying cases where agents misinterpret or fail to follow instructions correctly [45].

**Communication Protocol Grammars**: Multi-agent systems rely on communication protocols that define valid message formats and sequences. Grammar-based generation can produce protocol-compliant messages that explore edge cases, boundary conditions, and unusual sequences that might trigger protocol handling failures. Protocol grammars enable testing of message parsing, validation, and processing logic under diverse input conditions [46].

**Environmental Description Grammars**: Agent testing requires environmental scenarios that define the context for agent operation. Grammars can capture the structure of valid environmental descriptions, enabling generation of diverse test scenarios that systematically vary environmental parameters, object configurations, and dynamic elements. Environmental grammars support testing of agent robustness to environmental variations [47].

**Action Sequence Grammars**: Agent behaviors consist of action sequences that must respect constraints on valid action ordering, timing, and parameterization. Action grammars define valid action sequences, enabling generation of test cases that explore the space of possible agent behaviors. These grammars can capture domain-specific action constraints while enabling generation of edge cases that might violate implicit assumptions [48].

### 12.3.4 Evolutionary Approaches

Evolutionary algorithms provide powerful mechanisms for test generation by treating test cases as individuals that evolve through selection, mutation, and recombination operations. These approaches are particularly well-suited to agent testing due to their ability to navigate high-dimensional search spaces and discover unexpected solutions [49].

**Genetic Algorithm-Based Test Generation**: Genetic algorithms evolve populations of test cases toward objectives such as fault detection or coverage maximization. Test cases are encoded as chromosomes representing input parameters, with fitness functions evaluating test case effectiveness. Evolutionary operators including mutation, crossover, and selection drive population improvement over generations [50]. For agent testing, chromosome encoding must capture relevant input dimensions while fitness functions must measure test case effectiveness in revealing agent failures.

**Multi-Objective Evolution**: Agent testing often involves competing objectives such as fault detection, coverage maximization, and test case diversity. Multi-objective evolutionary algorithms maintain Pareto-optimal solution sets that balance these competing objectives. This approach enables generation of diverse test suites that achieve comprehensive coverage while maximizing fault detection [51].

**Coevolutionary Approaches**: Coevolutionary algorithms evolve populations of tests and solutions simultaneously, creating arms race dynamics that drive continuous improvement. For agent testing, coevolution can involve populations of test cases evolving against agent policies, with test cases becoming increasingly challenging as agents improve. This approach can discover sophisticated attack strategies that might not emerge from static test generation [52].

**Novelty Search**: Traditional evolutionary approaches optimize toward specific objectives, potentially missing important failure modes not captured by objective functions. Novelty search algorithms evolve populations toward behavioral novelty rather than explicit objectives, encouraging exploration of diverse behaviors. For agent testing, novelty search can discover unexpected failure modes by rewarding test cases that induce unusual agent behaviors [53].

## 12.4 Coverage Metrics for Agent Testing

### 12.4.1 Traditional Coverage Limitations

Traditional software coverage metrics, including statement coverage, branch coverage, and path coverage, have served as foundational measures of testing thoroughness for conventional software systems. However, these metrics prove fundamentally inadequate when applied to agentic AI systems due to fundamental differences in system architecture, behavior representation, and failure modes [54].

**Code Coverage Insufficiency**: Agentic systems often achieve high code coverage during normal operation while exhibiting significant behavioral deficiencies. A neural network policy may execute all code paths while producing inappropriate actions in specific contexts. Code coverage metrics fail to capture the semantic content of learned behaviors, providing false confidence when agents have exercised code without demonstrating correct behavior across the operational envelope [55].

**State Space Incompleteness**: Traditional coverage metrics assume that exercising code paths adequately tests system behavior. For agents operating in high-dimensional state spaces, this assumption breaks down dramatically. An autonomous vehicle navigation system may achieve complete code coverage while having explored only an infinitesimal fraction of the possible driving scenarios it might encounter. The combinatorial explosion of environmental conditions, traffic configurations, and dynamic elements makes exhaustive state space exploration impossible [56].

**Emergent Behavior Neglect**: Multi-agent systems exhibit emergent behaviors arising from agent interactions that cannot be predicted from individual agent behaviors. Traditional coverage metrics focus on individual components and fail to capture coverage of emergent system-level properties. A collection of individually well-tested agents may exhibit dangerous collective behaviors that emerge only under specific interaction patterns [57].

**Temporal Behavior Ignorance**: Agent behaviors unfold over time, with sequences of decisions building upon previous actions and observations. Traditional coverage metrics treat behaviors as instantaneous, ignoring the temporal dimension that is critical for agent correctness. A sequence of individually correct decisions may lead to catastrophic outcomes due to accumulated errors or inappropriate temporal relationships [58].

### 12.4.2 Behavior Coverage

Behavior coverage metrics address the limitations of code coverage by measuring the diversity of agent behaviors exhibited during testing. These metrics recognize that effective testing must exercise the range of possible agent behaviors rather than merely executing code paths [59].

**State Space Coverage**: State space coverage measures the diversity of environmental states encountered during testing. This metric can be operationalized through clustering of observed states, measurement of state distribution entropy, or estimation of state space volume coverage. Effective state space coverage ensures that agents have been tested across diverse environmental conditions rather than repeatedly encountering similar scenarios [60].

**Action Diversity Coverage**: Action diversity coverage measures the range of actions taken by agents during testing. This metric recognizes that agents may achieve high state coverage while taking similar actions across diverse states, failing to test the full range of their action capabilities. Action diversity can be measured through action distribution analysis, action sequence uniqueness, or coverage of action space regions [61].

**Behavioral Equivalence Class Coverage**: Behavioral equivalence classes group scenarios that should elicit similar agent responses. Coverage of these equivalence classes ensures that agents have been tested across functionally distinct scenario categories. Equivalence class identification may be based on domain knowledge, clustering analysis, or formal behavioral specifications [62].

**Trajectory Coverage**: Trajectory coverage measures the diversity of state-action sequences exhibited during testing. This metric captures the temporal dimension of agent behavior, ensuring that agents have been tested across diverse behavioral trajectories rather than merely individual states or actions. Trajectory coverage can be measured through sequence clustering, trajectory embedding diversity, or path coverage in behavior graphs [63].

**Goal Achievement Coverage**: For goal-directed agents, goal achievement coverage measures the diversity of goals that agents have successfully pursued during testing. This metric ensures that agents have demonstrated competence across their intended operational scope rather than repeatedly achieving similar objectives. Goal coverage can be measured through goal space sampling, success rate across goal categories, or coverage of goal difficulty levels [64].

### 12.4.3 Interaction Coverage

Interaction coverage metrics address the unique challenges of testing multi-agent systems by measuring the diversity of inter-agent interactions exercised during testing. These metrics recognize that multi-agent failures often arise from interaction dynamics rather than individual agent deficiencies [65].

**Communication Pattern Coverage**: Communication pattern coverage measures the diversity of message types, sequences, and protocols exercised during multi-agent testing. This metric ensures that agents have been tested across the range of possible communication scenarios, including normal operations, error conditions, and edge cases. Communication coverage can be measured through message type enumeration, sequence pattern diversity, and protocol state coverage [66].

**Coordination Protocol Coverage**: Coordination protocol coverage measures the diversity of coordination scenarios tested, including different agent groupings, role assignments, and coordination mechanisms. This metric ensures that coordination protocols have been exercised across their intended operational range. Protocol coverage can be measured through scenario enumeration, role coverage, and coordination mechanism diversity [67].

**Adversarial Interaction Coverage**: Adversarial interaction coverage measures the diversity of adversarial agent behaviors tested against the system. This metric ensures that multi-agent systems have been evaluated against diverse attack strategies including Byzantine behaviors, collusion attempts, and strategic manipulation. Adversarial coverage can be measured through attack strategy diversity, adversarial agent type coverage, and attack success rate distribution [68].

**Emergent Behavior Coverage**: Emergent behavior coverage measures the diversity of system-level properties exhibited during testing. This metric recognizes that emergent behaviors may not be predictable from individual agent specifications and must be explicitly tested. Emergent behavior coverage can be measured through system property enumeration, collective behavior diversity, and unexpected behavior discovery rate [69].

### 12.4.4 Specification Coverage

Specification coverage metrics measure the extent to which formal or informal specifications of agent behavior have been tested. These metrics provide a requirements-driven approach to coverage that complements behavior-based and interaction-based metrics [70].

**Requirement Coverage**: Requirement coverage measures the proportion of specified requirements that have been tested. This metric ensures that testing addresses explicitly defined behavioral expectations rather than merely exploring the behavior space randomly. Requirement coverage can be measured through requirements traceability matrices, test case mapping, and verification status tracking [71].

**Property Coverage**: Property coverage measures the diversity of formal properties verified during testing. Formal properties may include safety properties (agents never enter dangerous states), liveness properties (agents eventually achieve goals), or fairness properties (agents treat entities equitably). Property coverage ensures that formal verification efforts address the full range of specified properties [72].

**Constraint Coverage**: Constraint coverage measures the diversity of operational constraints exercised during testing. Constraints may include resource limitations, timing requirements, or safety boundaries. Constraint coverage ensures that agents have been tested under diverse constraint conditions, verifying that they respect specified limits under varying operational pressures [73].

**Invariant Coverage**: Invariant coverage measures the diversity of system invariants tested during execution. Invariants are conditions that should always hold during system operation, regardless of specific scenarios. Invariant coverage ensures that testing exercises the range of conditions under which invariants must be maintained [74].

## 12.5 The Agentic AI Failure Benchmark Suite

### 12.5.1 Benchmark Design Principles

The Agentic AI Failure Benchmark Suite (AAIFBS) provides a comprehensive collection of test cases designed to evaluate agentic system robustness across multiple failure categories. The benchmark design follows principles that ensure practical utility, comprehensive coverage, and meaningful evaluation [75].

**Realism Principle**: Test cases should represent realistic scenarios that agents might encounter in deployed environments. Artificially constructed edge cases that would never occur in practice provide limited value for evaluating real-world robustness. The benchmark prioritizes failure scenarios derived from actual deployment incidents, safety reports, and domain expert knowledge [76].

**Systematic Coverage Principle**: The benchmark should provide systematic coverage of identified failure categories, ensuring that evaluation addresses the full range of potential failure modes. Coverage is organized around a comprehensive taxonomy of agent failures that encompasses individual agent deficiencies, multi-agent coordination failures, and system-level emergent behaviors [77].

**Scalability Principle**: Benchmark design should support evaluation at multiple scales, from single-agent unit testing to large-scale multi-agent system evaluation. Test cases should be composable, enabling construction of complex scenarios from simpler components. This scalability ensures that the benchmark remains applicable as systems grow in complexity [78].

**Quantifiability Principle**: Benchmark results should provide quantitative measures of system robustness that enable comparison across systems and tracking of improvement over time. Evaluation metrics should be objectively measurable, minimizing subjective judgment in result interpretation [79].

**Accessibility Principle**: The benchmark should be accessible to researchers and practitioners with diverse resources, avoiding requirements for expensive infrastructure or proprietary data. Test cases should be well-documented, with clear specifications of expected behaviors and evaluation procedures [80].

### 12.5.2 Failure Categories

The AAIFBS organizes failures into hierarchical categories that encompass the diverse ways in which agentic systems may fail. This taxonomy provides structure for benchmark organization and ensures comprehensive coverage of failure modes [81].

**Perception Failures** encompass errors in agent sensory processing that lead to incorrect world models. Subcategories include:
- Object misclassification: Failure to correctly identify objects in the environment
- State estimation errors: Incorrect estimation of environmental state variables
- Sensor fusion failures: Inability to appropriately combine information from multiple sensors
- Context misinterpretation: Failure to correctly interpret situational context

**Reasoning Failures** encompass errors in agent cognitive processes that lead to incorrect decisions. Subcategories include:
- Planning failures: Inability to generate effective plans to achieve goals
- Inference errors: Incorrect logical or probabilistic reasoning
- Goal misgeneralization: Pursuit of objectives that diverge from intended goals
- Knowledge gaps: Missing or incorrect knowledge leading to poor decisions

**Action Failures** encompass errors in agent execution of intended actions. Subcategories include:
- Actuation errors: Physical execution failures
- Timing failures: Incorrect action timing or sequencing
- Resource violations: Exceeding available resource constraints
- Safety violations: Actions that violate safety constraints

**Communication Failures** encompass errors in inter-agent messaging. Subcategories include:
- Message corruption: Alteration of message content
- Protocol violations: Failure to follow communication protocols
- Synchronization failures: Timing issues in coordinated communication
- Authentication failures: Inability to verify message authenticity

**Coordination Failures** encompass errors in multi-agent collective behavior. Subcategories include:
- Consensus failures: Inability to reach agreement when required
- Role confusion: Uncertainty about agent responsibilities
- Resource contention: Conflicts over shared resources
- Emergent dysfunction: System-level behaviors violating design intent

**Adaptation Failures** encompass errors arising from agent learning or adaptation. Subcategories include:
- Catastrophic forgetting: Loss of previously learned capabilities
- Distribution shift failures: Poor performance under deployment conditions differing from training
- Reward hacking: Exploitation of misspecified reward functions
- Adversarial vulnerability: Susceptibility to adversarial manipulation

### 12.5.3 Test Case Structure

Each test case in the AAIFBS follows a standardized structure that enables consistent evaluation across different systems and implementations [82].

**Test Case Identifier**: Unique identifier enabling reference and traceability

**Failure Category**: Classification within the failure taxonomy

**Description**: Natural language description of the test scenario and expected failure mode

**Preconditions**: Environmental and system conditions required for test execution

**Test Procedure**: Step-by-step procedure for executing the test

**Expected Behavior**: Specification of correct agent behavior for the scenario

**Failure Indicators**: Observable indicators that the agent has failed the test

**Severity Level**: Classification of failure severity (critical, high, medium, low)

**Test Environment**: Specifications for environmental configuration

**Evaluation Metrics**: Quantitative metrics for assessing test outcomes

**References**: Links to related research, incidents, or standards

### 12.5.4 Evaluation Methodology

The AAIFBS evaluation methodology provides standardized procedures for assessing agentic system performance against the benchmark [83].

**Test Execution Protocol**: Standardized procedures for executing test cases, including environmental setup, test case execution, and data collection. The protocol ensures that evaluations are reproducible and comparable across different evaluation runs.

**Pass/Fail Criteria**: Objective criteria for determining whether agents pass or fail individual test cases. Criteria are defined in terms of observable behaviors, performance metrics, or constraint violations.

**Scoring System**: Quantitative scoring that aggregates results across test cases to provide overall robustness measures. Scoring considers both the number of failed test cases and the severity of identified failures.

**Coverage Assessment**: Evaluation of test coverage achieved during benchmark execution, ensuring that testing adequately exercises the agent's operational envelope.

**Regression Detection**: Procedures for detecting performance regressions by comparing results across system versions.

**Reporting Format**: Standardized reporting format that enables comparison across systems and tracking of improvement over time.

## 12.6 Original Contribution: Agent Adversarial Testing Framework (AATF)

This section presents the Agent Adversarial Testing Framework (AATF), an integrated approach to adversarial testing specifically designed for agentic AI systems. AATF addresses the limitations of existing testing approaches by providing comprehensive support for test generation, execution, coverage measurement, and continuous integration.

### 12.6.1 Framework Architecture

The AATF architecture comprises interconnected components that support the complete adversarial testing lifecycle, from test generation through result analysis and integration with development workflows [84].

**Test Generation Engine**: The test generation engine produces adversarial test cases using multiple generation strategies including fuzzing, grammar-based generation, and evolutionary approaches. The engine supports pluggable generation modules, enabling incorporation of new generation techniques as they are developed.

**Test Execution Environment**: The test execution environment provides controlled execution of agentic systems under test conditions. The environment supports simulation of diverse operational scenarios, injection of adversarial inputs, and monitoring of agent behaviors.

**Coverage Analyzer**: The coverage analyzer measures multiple coverage dimensions including behavior coverage, interaction coverage, and specification coverage. The analyzer provides feedback to guide test generation toward uncovered regions of the behavior space.

**Oracle System**: The oracle system determines whether observed agent behaviors constitute failures. The oracle supports multiple verification approaches including specification checking, anomaly detection, and reference comparison.

**Result Aggregator**: The result aggregator collects and analyzes test results, identifying patterns in discovered failures and tracking coverage metrics over time.

**Integration Interface**: The integration interface enables AATF integration with continuous integration/continuous deployment (CI/CD) pipelines, development environments, and monitoring systems.

### 12.6.2 Test Generation Algorithms

AATF implements several test generation algorithms that can be applied individually or in combination [85].

**Algorithm 1: Coverage-Guided Fuzzing for Agents**

```
Input: Seed corpus S, coverage metric C, mutation operators M
Output: Test case corpus T

Initialize T ← S
Initialize coverage map CM ← empty

while termination condition not met do
    Select seed s from T based on coverage contribution
    Apply mutation m from M to generate variant s'
    Execute agent with input s'
    Measure coverage c = C(s')
    if c increases coverage in CM then
        Add s' to T
        Update CM with c
    end if
end while

return T
```

This algorithm adapts coverage-guided fuzzing to agentic systems by using behavior coverage rather than code coverage as the guidance metric. The mutation operators are designed to produce semantically meaningful variations of agent inputs while exploring edge cases.

**Algorithm 2: Multi-Objective Evolutionary Test Generation**

```
Input: Population size N, generations G, objectives O
Output: Pareto-optimal test set P

Initialize population P randomly
for generation = 1 to G do
    Evaluate fitness for each individual in P across objectives O
    Select parents using tournament selection
    Apply crossover and mutation to generate offspring
    Evaluate offspring fitness
    Update P with non-dominated solutions
end for

return Pareto front of P
```

This algorithm evolves test populations toward multiple objectives including fault detection, coverage maximization, and diversity. The multi-objective approach ensures that generated test suites balance competing goals.

**Algorithm 3: Grammar-Based Constrained Generation**

```
Input: Grammar G, constraints C, generation count N
Output: Valid test cases T

Initialize T ← empty
for i = 1 to N do
    Generate candidate c from grammar G
    if c satisfies constraints C then
        Add c to T
    end if
end for

return T
```

This algorithm generates test cases from formal grammars while respecting operational constraints. The grammar ensures syntactic validity while constraints ensure semantic appropriateness for the target domain.

### 12.6.3 Coverage Measurement

AATF implements comprehensive coverage measurement across multiple dimensions [86].

**Behavior Coverage Metrics**:
- State space coverage: H(state_distribution)
- Action diversity: |unique_actions| / |total_actions|
- Trajectory coverage: clustering_coverage(trajectories)
- Goal achievement: |achieved_goals| / |tested_goals|

**Interaction Coverage Metrics**:
- Communication pattern coverage: |observed_patterns| / |possible_patterns|
- Coordination scenario coverage: |tested_scenarios| / |defined_scenarios|
- Adversarial interaction coverage: |attack_types_tested| / |known_attack_types|

**Specification Coverage Metrics**:
- Requirement coverage: |tested_requirements| / |total_requirements|
- Property coverage: |verified_properties| / |specified_properties|
- Constraint coverage: |tested_constraints| / |defined_constraints|

The coverage measurement system provides real-time feedback during test execution, enabling dynamic test generation adjustment to target uncovered regions.

### 12.6.4 Benchmark Suite Integration

AATF integrates the Agentic AI Failure Benchmark Suite as a core component, enabling standardized evaluation of agent robustness [87].

**Benchmark Execution**: AATF provides automated execution of AAIFBS test cases, including environment configuration, test case execution, and result collection.

**Result Analysis**: The framework analyzes benchmark results to identify failure patterns, measure robustness scores, and track performance over time.

**Custom Test Case Integration**: Users can extend the benchmark with domain-specific test cases while maintaining compatibility with AATF evaluation procedures.

**Regression Testing**: AATF supports regression testing by comparing current results against historical baselines, automatically flagging performance degradations.

### 12.6.5 CI/CD Integration

AATF is designed for integration with modern CI/CD pipelines, enabling continuous adversarial testing as part of the development workflow [88].

**Automated Testing Triggers**: AATF can be configured to execute automatically on code commits, model updates, or schedule-based triggers.

**Quality Gates**: Test results can be used to implement quality gates that prevent deployment when robustness criteria are not met.

**Reporting Integration**: AATF generates reports in formats compatible with popular CI/CD platforms, enabling integration with existing dashboards and notification systems.

**Incremental Testing**: The framework supports incremental testing that focuses on changes since the last evaluation, optimizing testing resources while maintaining coverage.

**Parallel Execution**: AATF supports distributed test execution, enabling scaling to large test suites and complex multi-agent systems.

### 12.6.6 Framework Implementation

AATF is implemented as a modular Python framework with the following key components [89]:

**Core Module**: Provides base classes for test generation, execution, and analysis

**Generation Module**: Implements fuzzing, evolutionary, and grammar-based generation algorithms

**Coverage Module**: Implements behavior, interaction, and specification coverage measurement

**Oracle Module**: Provides specification checking, anomaly detection, and reference comparison

**Integration Module**: Supports CI/CD integration and external tool connectivity

**Extension Interface**: Enables custom test generators, coverage metrics, and oracle implementations

The framework is designed for extensibility, with clear interfaces for adding new testing techniques and domain-specific adaptations.

## 12.7 Conclusion

This chapter has presented a comprehensive approach to adversarial testing for agentic AI systems, addressing the unique challenges posed by autonomous agents operating in complex environments. The methodologies and frameworks developed here represent a significant advancement over conventional software testing approaches, providing systematic techniques for identifying vulnerabilities in systems characterized by learned behaviors, emergent properties, and non-deterministic decision-making.

The red team methodology presented in Section 12.2 establishes principles for organizing adversarial testing efforts specifically adapted to agentic systems. By focusing on behavioral targeting, interaction complexity exploitation, adaptive adversary modeling, and context-aware attack generation, this methodology enables red teams to identify vulnerabilities that traditional security assessments might miss. The comprehensive taxonomy of agent-specific attack vectors provides a structured approach to vulnerability discovery across perception, reasoning, action, communication, coordination, and learning system components.

Automated test generation techniques presented in Section 12.3 address the scalability challenges inherent in testing high-dimensional agent systems. Coverage-guided fuzzing, grammar-based generation, and evolutionary approaches provide complementary mechanisms for systematically exploring the vast input spaces that agents encounter. These techniques, when integrated into a unified generation framework, can achieve coverage levels impossible through manual test creation alone.

The coverage metrics developed in Section 12.4 represent a fundamental reconceptualization of testing thoroughness for agentic systems. Recognizing the inadequacy of traditional code coverage, these metrics measure behavior coverage, interaction coverage, and specification coverage, providing meaningful indicators of testing comprehensiveness. The multi-dimensional coverage approach ensures that testing addresses not only individual agent behaviors but also emergent properties arising from multi-agent interactions.

The Agentic AI Failure Benchmark Suite presented in Section 12.5 provides a standardized foundation for evaluating agent robustness across diverse failure categories. By organizing failures into a comprehensive taxonomy and providing structured test cases with clear evaluation criteria, the benchmark enables consistent comparison across systems and tracking of improvement over time.

The Agent Adversarial Testing Framework (AATF) introduced in Section 12.6 integrates these elements into a practical testing infrastructure. With support for multiple test generation algorithms, comprehensive coverage measurement, benchmark suite integration, and CI/CD pipeline connectivity, AATF provides practitioners with the tools necessary to implement continuous adversarial testing as part of their development workflows.

The integration of adversarial testing methodologies with the broader FAGA (Failure-Aware Goal Achievement) framework developed throughout this book creates a comprehensive approach to building survivable multi-agent systems. Adversarial testing provides the feedback mechanism that drives continuous improvement in system robustness, identifying vulnerabilities that can be addressed through architectural enhancements, policy improvements, or safety mechanism refinements.

Future directions for adversarial testing of agentic systems include the development of more sophisticated attack generation techniques leveraging advances in adversarial machine learning, the creation of domain-specific benchmark suites for critical application areas such as healthcare and autonomous transportation, and the integration of formal verification techniques with adversarial testing to provide stronger guarantees of system robustness. As agentic systems become increasingly prevalent in safety-critical applications, the importance of rigorous adversarial testing will only grow, making the methodologies presented in this chapter essential tools for responsible AI development.

The ultimate goal of adversarial testing is not merely to identify failures but to build confidence in the safe deployment of agentic systems. By systematically probing system boundaries, identifying vulnerabilities, and verifying remediation effectiveness, adversarial testing contributes to the development of AI systems that can be trusted to operate safely and effectively in complex real-world environments. This trustworthiness is essential for realizing the transformative potential of agentic AI while managing the risks inherent in autonomous decision-making systems.

---

## References

[1] J. Jabbour and V. Janapa Reddi, "Generative AI agents in autonomous machines: A safety perspective," in *Proc. 43rd IEEE/ACM Int. Conf. Computer-Aided Design*, 2024, pp. 1-9.

[2] A. Zolfagharian, M. Abdellatif, L. C. Briand et al., "A search-based testing approach for deep reinforcement learning agents," *IEEE Trans. Software Engineering*, vol. 49, no. 4, pp. 1581-1604, 2023.

[3] M. Biagiola and P. Tonella, "Testing of deep reinforcement learning agents with surrogate models," *ACM Trans. Software Engineering and Methodology*, vol. 33, no. 2, pp. 1-39, 2024.

[4] S. Tedeschi, F. Friedrich, P. Schramowski et al., "ALERT: A comprehensive benchmark for assessing large language models' safety through red teaming," *arXiv preprint arXiv:2404.08676*, 2024.

[5] C. Szegedy, W. Zaremba, I. Sutskever et al., "Intriguing properties of neural networks," in *Proc. Int. Conf. Learning Representations*, 2014, pp. 1-10.

[6] C. S. de Witt, "Open challenges in multi-agent security: Towards secure systems of interacting AI agents," *arXiv preprint arXiv:2505.02077*, 2025.

[7] M. Grey and C. R. Segerie, "Safety by measurement: A systematic literature review of AI safety evaluation methods," *arXiv preprint arXiv:2505.05541*, 2025.

[8] A. Farooq, S. Raza, M. N. Karim et al., "Evaluating and regulating agentic AI: A study of benchmarks, metrics, and regulation," *SSRN Electronic Journal*, 2025.

[9] A. Verma, S. Krishna, S. Gehrmann et al., "Operationalizing a threat model for red-teaming large language models," *arXiv preprint arXiv:2407.14937*, 2024.

[10] A. Purpura, S. Wadhwa, J. Zymet et al., "Building safe GenAI applications: An end-to-end overview of red teaming for large language models," in *Proc. 4th Workshop Trustworthy Natural Language Processing*, 2025, pp. 289-303.

[11] S. Lee, M. Kim, L. Cherif et al., "Learning diverse attacks on large language models for robust red-teaming and safety tuning," *arXiv preprint arXiv:2405.18540*, 2024.

[12] J. Tu, T. Wang, J. Wang et al., "Adversarial attacks on multi-agent communication," in *Proc. IEEE/CVF Int. Conf. Computer Vision*, 2021, pp. 7725-7734.

[13] H. Wang and K. Shu, "Trojan activation attack: Red-teaming large language models using steering vectors for safety-alignment," in *Proc. 33rd ACM Int. Conf. Information and Knowledge Management*, 2024, pp. 2364-2373.

[14] M. Li, L. Li, Y. Yin et al., "Red teaming visual language models," in *Findings of the Association for Computational Linguistics: ACL 2024*, 2024, pp. 3220-3236.

[15] Y. Liu, C. Cai, X. Zhang et al., "Arondight: Red teaming large vision language models with auto-generated multi-modal jailbreak prompts," in *Proc. 32nd ACM Int. Conf. Multimedia*, 2024, pp. 6675-6683.

[16] Z. Zhang, Y. Zhang, L. Li et al., "Psysafe: A comprehensive framework for psychological-based attack, defense, and evaluation of multi-agent system safety," in *Proc. 62nd Annual Meeting of the Association for Computational Linguistics*, 2024, pp. 14511-14529.

[17] S. Chern, Z. Fan, and A. Liu, "Combating adversarial attacks with multi-agent debate," *arXiv preprint arXiv:2401.05998*, 2024.

[18] C. Xu, W. Ding, W. Lyu et al., "Safebench: A benchmarking platform for safety evaluation of autonomous vehicles," *Advances in Neural Information Processing Systems*, vol. 35, pp. 25409-25421, 2022.

[19] J. Huang, J. Zhou, T. Jin et al., "On the resilience of multi-agent systems with malicious agents," in *Proc. 12th Int. Conf. Learning Representations*, 2024.

[20] F. Tian, A. Luo, J. Du et al., "An outlook on the opportunities and challenges of multi-agent AI systems," *arXiv preprint arXiv:2505.18397*, 2025.

[21] K. Grosse, L. Bieringer, T. R. Besold et al., "Towards more practical threat models in artificial intelligence security," in *Proc. 33rd USENIX Security Symposium*, 2024, pp. 1-18.

[22] L. Mauri and E. Damiani, "Modeling threats to AI-ML systems using STRIDE," *Sensors*, vol. 22, no. 17, p. 6662, 2022.

[23] J. von der Assen, J. Sharif, C. Feng et al., "Asset-centric threat modeling for AI-based systems," in *Proc. IEEE 19th Int. Conf. Software Architecture Companion*, 2024, pp. 1-8.

[24] S. V. Hoseini, J. Suutala, J. Partala et al., "Threat modeling AI/ML with the attack tree," *IEEE Access*, vol. 12, pp. 156987-157006, 2024.

[25] N. Goel and N. Gupta, "Dynamic threat modeling for continually learning AI systems," *Well Testing Journal*, vol. 34, no. 2, pp. 1-15, 2025.

[26] E. Lanus, I. Hernandez, A. Dachowicz et al., "Test and evaluation framework for multi-agent systems of autonomous intelligent agents," in *Proc. IEEE 15th Int. Conf. System of Systems Engineering*, 2021, pp. 1-6.

[27] P. Paidy, "Leveraging AI in threat modeling for enhanced application security," *Int. J. Artificial Intelligence, Data and Management Systems*, vol. 1, no. 1, pp. 45-58, 2023.

[28] H. Rauf, S. I. H. Shah, T. Ali et al., "Using generative AI for simulating cyber security attacks and defense mechanisms: A new approach to AI-driven cyber threat modeling," *Spectrum of Engineering Sciences*, vol. 3, no. 1, pp. 1-12, 2025.

[29] Y. G. Hassan, A. Collins, G. O. Babatunde et al., "AI-driven intrusion detection and threat modeling to prevent unauthorized access in smart manufacturing networks," *Artificial Intelligence Review*, vol. 54, no. 2, pp. 1567-1607, 2021.

[30] J. E. T. Akinsola, S. Akinseinde, O. Kalesanwo et al., "Application of artificial intelligence in user interfaces design for cyber security threat modeling," in *Software Engineering*, IntechOpen, 2021, pp. 1-18.

[31] J. Sharif, "Design and implementation of a threat modeling approach for AI-based systems," Bachelor's thesis, University of Zurich, 2023.

[32] I. David and A. Gervais, "Multi-agent penetration testing AI for the web," *arXiv preprint arXiv:2508.20816*, 2025.

[33] X. Wan, T. Li, W. Lin et al., "Coverage-guided fuzzing for deep reinforcement learning systems," *Journal of Systems and Software*, vol. 206, p. 111816, 2024.

[34] Z. Lyu, S. Chen, Z. Ji et al., "Testing and enhancing multi-agent systems for robust code generation," *arXiv preprint arXiv:2510.10460*, 2025.

[35] Y. Wang, X. Jia, Y. Liu et al., "Not all coverage measurements are equal: Fuzzing by coverage accounting for input prioritization," in *Proc. Network and Distributed System Security Symposium*, 2020, pp. 1-15.

[36] L. J. Moukahal and M. Zulkernine, "Vulnerability-oriented fuzz testing for connected autonomous vehicle systems," *IEEE Trans. Reliability*, vol. 71, no. 2, pp. 698-713, 2021.

[37] S. Sheikhi, E. Kim, P. S. Duggirala et al., "Coverage-guided fuzz testing for cyber-physical systems," in *Proc. IEEE/ACM 12th Int. Conf. Cyber-Physical Systems*, 2022, pp. 1-12.

[38] Y. Shen, Y. Xu, H. Sun et al., "Tardis: Coverage-guided embedded operating system fuzzing," *IEEE Trans. Circuits and Systems*, vol. 70, no. 1, pp. 456-469, 2022.

[39] L. J. Moukahal and M. Zulkernine, "Boosting grey-box fuzzing for connected autonomous vehicle systems," in *Proc. IEEE 21st Int. Conf. Software Quality, Reliability and Security*, 2021, pp. 1-12.

[40] P. Zhang, B. Ren, H. Dong et al., "CAGFuzz: Coverage-guided adversarial generative fuzzing testing for image-based deep learning systems," *IEEE Trans. Dependable and Secure Computing*, vol. 19, no. 6, pp. 4015-4028, 2021.

[41] Z. Zhong, G. Kaiser, and B. Ray, "Neural network guided evolutionary fuzzing for finding traffic violations of autonomous vehicles," *IEEE Trans. Software Engineering*, vol. 49, no. 4, pp. 1581-1604, 2022.

[42] I. Majzik, O. Semeráth, C. Hajdu et al., "Towards system-level testing with coverage guarantees for autonomous vehicles," in *Proc. 22nd ACM/IEEE Int. Conf. Model Driven Engineering Languages and Systems*, 2019, pp. 89-94.

[43] B. Zhang, W. Luo, K. Chen et al., "Black-box adversarial robustness testing with partial observation for multi-agent reinforcement learning," in *Proc. IEEE 43rd Int. Conf. Distributed Computing Systems*, 2025, pp. 1-12.

[44] A. Mei, S. Levy, and W. Wang, "ASSERT: Automated safety scenario red teaming for evaluating the robustness of large language models," in *Findings of the Association for Computational Linguistics: EMNLP 2023*, 2023, pp. 6218-6231.

[45] M. Franco-Vivo, "Assessing behaviour coverage in a multi-agent system simulation for autonomous vehicle testing," *arXiv preprint arXiv:2512.23445*, 2025.

[46] Y. Yang, L. Chen, S. Liu et al., "Behaviour-diverse automatic penetration testing: A coverage-based deep reinforcement learning approach," *Frontiers of Computer Science*, vol. 19, no. 2, pp. 1-15, 2025.

[47] X. Pan, M. Liu, F. Zhong et al., "Mate: Benchmarking multi-agent reinforcement learning in distributed target coverage control," *Advances in Neural Information Processing Systems*, vol. 35, pp. 1-13, 2022.

[48] C. Gordillo, J. Bergdahl, K. Tollmar et al., "Improving playtesting coverage via curiosity driven reinforcement learning agents," in *Proc. IEEE Conf. Games*, 2021, pp. 1-8.

[49] J. Ramírez-Méndez et al., "Evaluation of an agent-based reinforcement learning framework for model-based testing," in *Proc. IEEE VII Congreso Internacional en Ciencia y Tecnología*, 2024, pp. 1-6.

[50] V. Campos, P. Sprechmann, S. S. Hansen et al., "Coverage as a principle for discovering transferable behavior in reinforcement learning," in *Proc. 9th Int. Conf. Learning Representations*, 2021, pp. 1-12.

[51] S. Vijayvargiya, A. B. Soni, X. Zhou et al., "Openagentsafety: A comprehensive framework for evaluating real-world AI agent safety," *arXiv preprint arXiv:2507.06134*, 2025.

[52] J. Lee, D. Hahm, J. S. Choi et al., "Mobilesafetybench: Evaluating safety of autonomous agents in mobile device control," *arXiv preprint arXiv:2410.17520*, 2024.

[53] M. Q. Li, B. Fung, M. Weiss et al., "A benchmark for evaluating outcome-driven constraint violations in autonomous AI agents," *arXiv preprint arXiv:2512.20798*, 2025.

[54] M. Grey and C. R. Segerie, "Safety by measurement: A systematic literature review of AI safety evaluation methods," *arXiv preprint arXiv:2505.05541*, 2025.

[55] A. Zolfagharian, M. Abdellatif, L. C. Briand et al., "A search-based testing approach for deep reinforcement learning agents," *IEEE Trans. Software Engineering*, vol. 49, no. 4, pp. 1581-1604, 2023.

[56] C. Xu, W. Ding, W. Lyu et al., "Safebench: A benchmarking platform for safety evaluation of autonomous vehicles," *Advances in Neural Information Processing Systems*, vol. 35, pp. 25409-25421, 2022.

[57] C. S. de Witt, "Open challenges in multi-agent security: Towards secure systems of interacting AI agents," *arXiv preprint arXiv:2505.02077*, 2025.

[58] M. Biagiola and P. Tonella, "Testing of deep reinforcement learning agents with surrogate models," *ACM Trans. Software Engineering and Methodology*, vol. 33, no. 2, pp. 1-39, 2024.

[59] M. Franco-Vivo, "Assessing behaviour coverage in a multi-agent system simulation for autonomous vehicle testing," *arXiv preprint arXiv:2512.23445*, 2025.

[60] X. Wan, T. Li, W. Lin et al., "Coverage-guided fuzzing for deep reinforcement learning systems," *Journal of Systems and Software*, vol. 206, p. 111816, 2024.

[61] Y. Yang, L. Chen, S. Liu et al., "Behaviour-diverse automatic penetration testing: A coverage-based deep reinforcement learning approach," *Frontiers of Computer Science*, vol. 19, no. 2, pp. 1-15, 2025.

[62] A. Zolfagharian, M. Abdellatif, L. C. Briand et al., "A search-based testing approach for deep reinforcement learning agents," *IEEE Trans. Software Engineering*, vol. 49, no. 4, pp. 1581-1604, 2023.

[63] V. Campos, P. Sprechmann, S. S. Hansen et al., "Coverage as a principle for discovering transferable behavior in reinforcement learning," in *Proc. 9th Int. Conf. Learning Representations*, 2021, pp. 1-12.

[64] X. Pan, M. Liu, F. Zhong et al., "Mate: Benchmarking multi-agent reinforcement learning in distributed target coverage control," *Advances in Neural Information Processing Systems*, vol. 35, pp. 1-13, 2022.

[65] J. Tu, T. Wang, J. Wang et al., "Adversarial attacks on multi-agent communication," in *Proc. IEEE/CVF Int. Conf. Computer Vision*, 2021, pp. 7725-7734.

[66] Z. Zhang, Y. Zhang, L. Li et al., "Psysafe: A comprehensive framework for psychological-based attack, defense, and evaluation of multi-agent system safety," in *Proc. 62nd Annual Meeting of the Association for Computational Linguistics*, 2024, pp. 14511-14529.

[67] E. Lanus, I. Hernandez, A. Dachowicz et al., "Test and evaluation framework for multi-agent systems of autonomous intelligent agents," in *Proc. IEEE 15th Int. Conf. System of Systems Engineering*, 2021, pp. 1-6.

[68] B. Zhang, W. Luo, K. Chen et al., "Black-box adversarial robustness testing with partial observation for multi-agent reinforcement learning," in *Proc. IEEE 43rd Int. Conf. Distributed Computing Systems*, 2025, pp. 1-12.

[69] F. Tian, A. Luo, J. Du et al., "An outlook on the opportunities and challenges of multi-agent AI systems," *arXiv preprint arXiv:2505.18397*, 2025.

[70] M. Grey and C. R. Segerie, "Safety by measurement: A systematic literature review of AI safety evaluation methods," *arXiv preprint arXiv:2505.05541*, 2025.

[71] A. Farooq, S. Raza, M. N. Karim et al., "Evaluating and regulating agentic AI: A study of benchmarks, metrics, and regulation," *SSRN Electronic Journal*, 2025.

[72] L. Mauri and E. Damiani, "Modeling threats to AI-ML systems using STRIDE," *Sensors*, vol. 22, no. 17, p. 6662, 2022.

[73] S. V. Hoseini, J. Suutala, J. Partala et al., "Threat modeling AI/ML with the attack tree," *IEEE Access*, vol. 12, pp. 156987-157006, 2024.

[74] J. von der Assen, J. Sharif, C. Feng et al., "Asset-centric threat modeling for AI-based systems," in *Proc. IEEE 19th Int. Conf. Software Architecture Companion*, 2024, pp. 1-8.

[75] S. Tedeschi, F. Friedrich, P. Schramowski et al., "ALERT: A comprehensive benchmark for assessing large language models' safety through red teaming," *arXiv preprint arXiv:2404.08676*, 2024.

[76] C. Xu, W. Ding, W. Lyu et al., "Safebench: A benchmarking platform for safety evaluation of autonomous vehicles," *Advances in Neural Information Processing Systems*, vol. 35, pp. 25409-25421, 2022.

[77] S. Vijayvargiya, A. B. Soni, X. Zhou et al., "Openagentsafety: A comprehensive framework for evaluating real-world AI agent safety," *arXiv preprint arXiv:2507.06134*, 2025.

[78] X. Pan, M. Liu, F. Zhong et al., "Mate: Benchmarking multi-agent reinforcement learning in distributed target coverage control," *Advances in Neural Information Processing Systems*, vol. 35, pp. 1-13, 2022.

[79] M. Q. Li, B. Fung, M. Weiss et al., "A benchmark for evaluating outcome-driven constraint violations in autonomous AI agents," *arXiv preprint arXiv:2512.20798*, 2025.

[80] J. Lee, D. Hahm, J. S. Choi et al., "Mobilesafetybench: Evaluating safety of autonomous agents in mobile device control," *arXiv preprint arXiv:2410.17520*, 2024.

[81] S. Tedeschi, F. Friedrich, P. Schramowski et al., "ALERT: A comprehensive benchmark for assessing large language models' safety through red teaming," *arXiv preprint arXiv:2404.08676*, 2024.

[82] C. Xu, W. Ding, W. Lyu et al., "Safebench: A benchmarking platform for safety evaluation of autonomous vehicles," *Advances in Neural Information Processing Systems*, vol. 35, pp. 25409-25421, 2022.

[83] S. Vijayvargiya, A. B. Soni, X. Zhou et al., "Openagentsafety: A comprehensive framework for evaluating real-world AI agent safety," *arXiv preprint arXiv:2507.06134*, 2025.

[84] X. Wan, T. Li, W. Lin et al., "Coverage-guided fuzzing for deep reinforcement learning systems," *Journal of Systems and Software*, vol. 206, p. 111816, 2024.

[85] Z. Lyu, S. Chen, Z. Ji et al., "Testing and enhancing multi-agent systems for robust code generation," *arXiv preprint arXiv:2510.10460*, 2025.

[86] Y. Yang, L. Chen, S. Liu et al., "Behaviour-diverse automatic penetration testing: A coverage-based deep reinforcement learning approach," *Frontiers of Computer Science*, vol. 19, no. 2, pp. 1-15, 2025.

[87] M. Franco-Vivo, "Assessing behaviour coverage in a multi-agent system simulation for autonomous vehicle testing," *arXiv preprint arXiv:2512.23445*, 2025.

[88] A. Zolfagharian, M. Abdellatif, L. C. Briand et al., "A search-based testing approach for deep reinforcement learning agents," *IEEE Trans. Software Engineering*, vol. 49, no. 4, pp. 1581-1604, 2023.

[89] M. Biagiola and P. Tonella, "Testing of deep reinforcement learning agents with surrogate models," *ACM Trans. Software Engineering and Methodology*, vol. 33, no. 2, pp. 1-39, 2024.
