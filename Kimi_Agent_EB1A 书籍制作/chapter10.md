# Chapter 10: Specification-Driven Agent Development

## 10.1 Introduction

The development of agentic artificial intelligence systems represents one of the most significant paradigm shifts in software engineering since the advent of object-oriented programming. Unlike traditional software systems that execute predetermined algorithms within well-defined boundaries, agentic systems exhibit autonomous behavior, make decisions under uncertainty, and interact with dynamic environments in ways that are difficult to predict exhaustively [1][2]. This inherent complexity and unpredictability makes specification-driven development not merely beneficial but essential for creating reliable, maintainable, and verifiable agentic systems.

The fundamental premise of specification-driven development is that rigorous, unambiguous specifications should precede and guide implementation rather than emerge as post-hoc documentation [3]. This approach stands in contrast to conventional software development practices where requirements are often captured informally and implementation proceeds with considerable latitude for interpretation. For agentic systems, where autonomous decision-making can have significant consequences, the cost of specification ambiguity is substantially higher than in traditional software domains.

### 10.1.1 Why Specification-Driven Development Matters for Agentic Systems

The rationale for specification-driven development in agentic systems stems from several unique characteristics that distinguish these systems from conventional software. First, agentic systems operate with degrees of autonomy that traditional software lacks. An autonomous agent must make decisions when faced with incomplete information, conflicting objectives, and dynamic environmental conditions [4]. Without precise specifications of desired behavior, verification becomes impossible and validation becomes subjective.

Second, agentic systems frequently engage in multi-party interactions where the behavior of one agent affects others in complex, emergent ways. The composition of agent behaviors can produce system-level properties that are not readily apparent from individual agent specifications [5]. Specification-driven development provides the foundation for compositional reasoning about such systems, enabling developers to predict and verify emergent properties before deployment.

Third, the non-deterministic nature of many agentic systems—particularly those incorporating machine learning components—creates challenges for traditional testing approaches. While testing can demonstrate the presence of errors, it cannot guarantee their absence in systems with large or infinite state spaces [6]. Formal specifications, combined with appropriate verification techniques, offer stronger guarantees about system behavior across all possible execution paths.

Fourth, regulatory and safety considerations increasingly demand traceability from high-level requirements through implementation to verification evidence. Industries such as healthcare, finance, transportation, and critical infrastructure face stringent requirements for demonstrating that autonomous systems behave as intended [7]. Specification-driven development establishes the documentation trail necessary for regulatory compliance and safety certification.

### 10.1.2 FAGA's Specification-Centric Approach

The Formal Agent Governance Architecture (FAGA) framework, introduced in preceding chapters, embodies a specification-centric philosophy that permeates every aspect of agent development. FAGA recognizes that the reliability of agentic systems depends fundamentally on the clarity, completeness, and correctness of their specifications [8]. This recognition leads to several architectural commitments:

**Explicit Specification Layers**: FAGA mandates distinct specification layers that capture requirements at different levels of abstraction. High-level goal specifications describe what the system should achieve without prescribing how. Behavioral specifications define agent responses to environmental conditions and interactions. Implementation specifications constrain the mechanisms through which behaviors are realized [9]. Each layer refines the previous while maintaining traceability relationships.

**Formal Foundation**: FAGA encourages the use of formal specification languages, particularly temporal logics such as Linear Temporal Logic (LTL) and Computation Tree Logic (CTL), for expressing behavioral requirements [10]. These formalisms eliminate the ambiguity inherent in natural language while enabling automated verification through model checking and theorem proving.

**Contract-Based Design**: FAGA adopts contract-based design principles where components specify their assumptions about the environment and their guarantees about behavior [11]. This approach supports compositional verification, allowing system-level properties to be derived from component contracts without examining implementation details.

**Continuous Validation**: Rather than treating specification validation as a one-time activity, FAGA integrates validation throughout the development lifecycle. Specifications are validated against stakeholder expectations, verified for internal consistency, and checked for implementability before significant implementation investment [12].

### 10.1.3 Chapter Roadmap

This chapter provides a comprehensive treatment of specification-driven development for agentic systems, progressing from foundational concepts through practical methodology. Section 10.2 examines requirements engineering practices specifically adapted for agentic systems, addressing the unique challenges of eliciting, analyzing, and documenting requirements for autonomous, goal-directed behavior. Section 10.3 explores the critical transition from natural language requirements to formal specifications, presenting techniques for identifying and resolving ambiguity while constructing domain models that support formalization.

Section 10.4 delves into specification refinement—the systematic process of transforming abstract requirements into increasingly concrete specifications while preserving correctness properties. This section establishes the theoretical foundation for stepwise refinement and presents practical strategies for managing refinement relationships. Section 10.5 addresses validation and verification, describing techniques for ensuring that specifications accurately capture stakeholder intentions and that implementations satisfy their specifications.

Section 10.6 presents the Specification Refinement Methodology (SRM), an original contribution that provides a systematic, step-by-step approach to developing formal specifications for agentic systems. SRM integrates structured natural language capture, semi-formal modeling, formal temporal logic specification, and continuous validation within a traceability-preserving framework. A detailed case study demonstrates SRM's application to customer service agent specification.

Section 10.7 concludes the chapter by summarizing the specification-driven approach and establishing connections to Chapter 11's treatment of verification-first orchestration. Throughout, the chapter maintains focus on practical applicability while grounding techniques in rigorous theoretical foundations.

## 10.2 Requirements Engineering for Agentic Systems

Requirements engineering for agentic systems presents challenges that extend beyond conventional software requirements engineering. The autonomous, proactive, and social characteristics of agents introduce requirements dimensions that traditional approaches may not adequately address [13]. This section examines these unique requirements, presents adapted elicitation techniques, discusses specification approaches, and describes validation methods tailored to agentic systems.

### 10.2.1 Unique Requirements of Agentic Systems

Agentic systems exhibit several characteristics that create distinctive requirements engineering challenges:

**Autonomy Requirements**: Autonomy—the capacity for independent action without continuous human intervention—requires careful specification of decision-making boundaries. Requirements must define not only what decisions agents can make independently but also the conditions under which human oversight or intervention is required [14]. Autonomy requirements intersect with safety, legal, and ethical considerations, creating complex trade-offs that must be explicitly documented.

**Proactivity Requirements**: Proactive agents initiate actions based on goals rather than merely responding to external stimuli. Specifying proactivity requires defining goal structures, goal priorities, and goal selection criteria [15]. Requirements must address questions such as: Under what conditions should agents pursue new goals? How should conflicts between goals be resolved? When should agents abandon or modify existing goals?

**Reactivity Requirements**: Despite their proactive nature, agents must also respond appropriately to environmental changes and external requests. Reactivity requirements specify response times, handling of unexpected events, and graceful degradation when optimal responses are not achievable [16]. The balance between proactive goal pursuit and reactive response represents a critical design decision requiring explicit specification.

**Social Ability Requirements**: Multi-agent systems require specifications for inter-agent communication, coordination, and negotiation. Social requirements encompass interaction protocols, commitment management, and conflict resolution mechanisms [17]. These requirements must address both cooperative scenarios where agents share common goals and competitive scenarios where agent interests may conflict.

**Adaptability Requirements**: Many agentic systems must adapt to changing environmental conditions, user preferences, or task requirements. Adaptability requirements specify learning objectives, adaptation boundaries, and constraints on behavioral change [18]. Requirements must balance the benefits of adaptation against the risks of unpredictable behavior.

**Temporal Requirements**: Agent behaviors unfold over time, creating requirements for sequencing, synchronization, and timing. Temporal requirements may specify deadlines, ordering constraints, and duration bounds for agent activities [19]. These requirements are particularly critical in real-time applications where timing violations can have serious consequences.

### 10.2.2 Elicitation Techniques for Agentic Requirements

Traditional requirements elicitation techniques require adaptation for agentic systems. The following techniques have proven effective:

**Goal-Oriented Elicitation**: Goal-oriented requirements engineering (GORE) provides a natural fit for agentic systems by focusing on the objectives agents should achieve rather than the functions they should perform [20]. The KAOS methodology (Knowledge Acquisition in automated Specification) offers systematic techniques for goal identification, refinement, and operationalization. Goal graphs capture hierarchical relationships between high-level organizational goals and concrete system requirements, enabling traceability from business objectives to implementation.

In goal-oriented elicitation, analysts ask "why" questions to identify higher-level goals and "how" questions to refine goals into subgoals or operational requirements. For agentic systems, this approach naturally captures the goal-directed nature of agent behavior while providing structure for requirements documentation. Goal models can be formalized using temporal logic, enabling automated analysis of goal satisfaction and conflict detection [21].

**Scenario-Based Elicitation**: Scenarios—concrete narratives describing system usage—help stakeholders envision agent behavior in realistic contexts [22]. For agentic systems, scenarios should capture both normal operation and exceptional situations, including agent-agent interactions and human-agent collaborations. Scenario-based elicitation can reveal unstated assumptions about agent capabilities and behavioral expectations.

The use of BDD (Behavior-Driven Development) scenarios written in structured natural language (such as Gherkin syntax) provides a bridge between informal stakeholder descriptions and formal specifications [23]. Scenarios follow the "Given-When-Then" structure that explicitly captures preconditions, triggering events, and expected outcomes.

**Role-Playing and Simulation**: Agent-based systems can be challenging to conceptualize through static documentation alone. Role-playing exercises where stakeholders act out agent behaviors can reveal coordination requirements, communication patterns, and decision-making needs [24]. Computational simulations of proposed multi-agent organizations can explore emergent behaviors and validate requirements before implementation commitment.

**Ontology-Based Elicitation**: Domain ontologies provide shared vocabularies for describing agent environments, capabilities, and interactions [25]. Ontology-based elicitation uses structured conceptual models to guide requirements capture, ensuring consistency and completeness. For agentic systems, ontologies typically include concepts for agents, goals, plans, resources, and environmental entities.

### 10.2.3 Specification Approaches

Once requirements are elicited, they must be documented in forms that support analysis, communication, and verification. Several specification approaches are particularly relevant for agentic systems:

**Semi-Formal Specifications**: Semi-formal specifications use structured notations with defined syntax but informal or partially formal semantics. The Agent UML (AUML) notation extends UML with constructs for agent-specific concepts such as roles, protocols, and mental attitudes [26]. AUML sequence diagrams can represent agent interactions, while AUML activity diagrams can model agent plans and decision processes.

The i* (i-star) modeling framework provides semi-formal notation for representing organizational contexts, stakeholder goals, and system dependencies [27]. i* strategic dependency models capture relationships between actors who depend on each other for goal achievement, while strategic rationale models explain how actors achieve their goals through task decomposition.

**Formal Specifications**: Formal specifications use mathematically precise notations with unambiguous semantics. For agentic systems, several formalisms have proven valuable:

*Temporal Logics*: Linear Temporal Logic (LTL) and Computation Tree Logic (CTL) express properties of system behavior over time [28]. LTL is particularly suited for specifying agent behaviors that must maintain properties across all execution paths, such as safety requirements ("the agent never enters an unsafe state") and liveness requirements ("the agent eventually completes its task").

*Z Notation*: The Z specification language provides set-theoretic and predicate logic foundations for describing system state and operations [29]. Z schemas can capture agent state (beliefs, goals, intentions) and operations that transform that state.

*BDI Formalisms*: Formalizations of the Belief-Desire-Intention (BDI) agent architecture provide direct support for specifying rational agent behavior [30]. These formalisms capture the mental attitudes that drive agent decision-making and enable reasoning about agent plans and commitments.

**Executable Specifications**: Executable specifications can be directly interpreted or compiled, enabling early validation through simulation and testing [31]. Specification languages such as Promela (for the SPIN model checker) or the input languages of NuSMV allow specifications to be animated and verified through model checking.

### 10.2.4 Validation Methods

Requirements validation ensures that specifications accurately capture stakeholder intentions and are suitable for guiding implementation. For agentic systems, validation must address both the correctness of individual requirements and the coherence of requirements as a whole.

**Stakeholder Review**: Structured review sessions with stakeholders examine requirements for completeness, accuracy, and feasibility [32]. For agentic systems, reviews should include scenarios that illustrate agent behavior in realistic contexts, allowing stakeholders to confirm that specified behaviors align with expectations.

**Consistency Checking**: Automated tools can detect logical inconsistencies in formal specifications [33]. Inconsistent requirements—such as specifications that require an agent to both achieve and avoid the same state—must be resolved before implementation proceeds.

**Animation and Simulation**: Executable specifications can be animated to demonstrate behavior to stakeholders who may lack technical expertise in formal notations [34]. Simulation of multi-agent scenarios can reveal emergent behaviors that individual requirement specifications do not explicitly address.

**Prototype Validation**: Rapid prototypes implementing key agent behaviors can validate requirements through hands-on stakeholder interaction [35]. While prototypes do not replace formal verification, they provide valuable feedback on requirements feasibility and appropriateness.

## 10.3 From Natural Language to Formal Specifications

Natural language remains the primary medium through which stakeholders express requirements. However, natural language is inherently ambiguous, context-dependent, and imprecise—characteristics that conflict with the precision required for reliable agent implementation [36]. This section examines the challenges of natural language requirements, presents approaches for translating them into formal specifications, discusses ambiguity identification techniques, and describes domain modeling practices that support formalization.

### 10.3.1 Challenges of Natural Language Requirements

Natural language requirements present several categories of challenges:

**Lexical Ambiguity**: Words with multiple meanings create uncertainty about intended semantics. Terms such as "process," "handle," or "manage" have different interpretations in different contexts [37]. Domain-specific terminology may be unfamiliar to requirements analysts, leading to misinterpretation.

**Syntactic Ambiguity**: Sentence structure can create multiple valid interpretations. Consider the requirement: "The agent shall notify the supervisor and log the event or take corrective action." This could mean (notify AND log) OR (take action), or notify AND (log OR take action), among other interpretations [38].

**Semantic Ambiguity**: Even when lexical and syntactic ambiguities are resolved, requirements may lack sufficient context for precise interpretation. Terms like "timely," "appropriate," or "reasonable" have subjective meanings that vary across stakeholders and contexts [39].

**Vagueness and Imprecision**: Requirements often use quantifiers without precise bounds ("many," "few," "sometimes") or temporal expressions without clear timing ("soon," "eventually," "when appropriate") [40]. Such imprecision creates implementation uncertainty and verification difficulty.

**Incompleteness**: Natural language requirements frequently omit information assumed to be understood by readers. Implicit assumptions about environmental conditions, error handling, or edge cases may not be explicitly documented [41].

**Inconsistency**: Different requirements may make contradictory assumptions or impose incompatible constraints. Inconsistencies may be subtle, emerging only when requirements are examined in combination rather than isolation.

### 10.3.2 Translation Approaches

Translating natural language requirements into formal specifications requires systematic approaches that address the challenges identified above:

**Pattern-Based Translation**: Pattern libraries capture common requirement structures and their formalizations [42]. Analysts match natural language requirements against known patterns, applying corresponding formalization templates. For example, the pattern "When X occurs, the system shall respond within Y time units" maps to a bounded response property in temporal logic.

The Req2LTL framework demonstrates pattern-based translation for temporal requirements, achieving high accuracy through hierarchical decomposition of requirements into structured intermediate representations [43]. The OnionL intermediate representation captures requirement semantics in a tree structure that bridges natural language and LTL formulas.

**Machine Learning Approaches**: Recent advances in natural language processing enable automated translation using machine learning models [44]. Fine-tuned language models such as T5 have demonstrated capability for translating natural language into regular expressions, first-order logic, and linear temporal logic [45]. These approaches leverage pre-trained knowledge of natural language semantics to generalize beyond training examples.

However, machine learning approaches face challenges with complex industrial requirements that exhibit implicit semantics, nested logical structures, and domain-specific terminology [46]. Hybrid approaches that combine machine learning for semantic extraction with rule-based synthesis for logical composition show promise for addressing these limitations.

**Guided Interactive Translation**: Interactive tools guide analysts through the translation process, prompting for clarifications when ambiguities are detected and suggesting formalization options based on requirement structure [47]. The NL2Spec system exemplifies this approach, using large language models interactively to translate unstructured natural language into temporal logics with model checker validation.

**Domain-Specific Translation**: Domain-specific languages and ontologies constrain both natural language expression and formal interpretation to well-defined vocabularies [48]. By limiting the terms and structures available for requirements expression, domain-specific approaches reduce ambiguity while improving translation accuracy.

### 10.3.3 Ambiguity Identification

Before translation can proceed, ambiguities must be identified and resolved. Several techniques support ambiguity detection:

**Syntactic Analysis**: Parsing natural language requirements reveals structural ambiguities that may not be apparent to human readers [49]. Attachment ambiguities (which clause modifies which phrase), coordination ambiguities (scope of conjunctions), and scope ambiguities (quantifier ranges) can be automatically flagged for analyst attention.

**Semantic Analysis**: Semantic analysis examines requirements for terms with multiple domain interpretations or unclear referents [50]. Ontology-based approaches can identify terms not defined in the domain vocabulary or used inconsistently with their definitions.

**Consistency Checking**: Cross-referencing requirements against each other can reveal inconsistencies that indicate underlying ambiguities [51]. When two requirements cannot simultaneously be satisfied, at least one requirement may be ambiguously specified.

**Stakeholder Validation**: Presenting alternative interpretations to stakeholders can reveal ambiguities that automated techniques miss [52]. Structured walkthroughs that ask stakeholders to paraphrase requirements in their own words often uncover differing interpretations.

### 10.3.4 Domain Modeling

Domain modeling creates structured representations of the application domain that support requirements formalization:

**Conceptual Modeling**: Conceptual models identify the key entities, relationships, and attributes in the application domain [53]. For agentic systems, conceptual models typically include agents, environmental entities, goals, actions, and resources. Entity-relationship diagrams or UML class diagrams provide visual representations of conceptual structures.

**Ontology Development**: Domain ontologies provide formal, machine-readable specifications of domain concepts and their relationships [54]. Ontologies enable automated reasoning about requirements consistency and support translation into formal specifications by grounding natural language terms in formal definitions.

**State Space Modeling**: State space models identify the possible states of the system and environment, along with transitions between states [55]. Statecharts or transition systems can capture the dynamic aspects of agent behavior, providing a foundation for temporal logic specifications.

**Goal Modeling**: Goal models capture the objectives that agents should achieve and the relationships between them [56]. Goal hierarchies, goal dependencies, and goal conflicts can be explicitly represented and analyzed for consistency and feasibility.

## 10.4 Specification Refinement

Specification refinement is the systematic transformation of abstract, high-level specifications into more concrete, implementation-oriented specifications while preserving correctness properties [57]. This section introduces refinement concepts, examines correctness preservation, presents refinement strategies, and discusses tool support for managing refinement relationships.

### 10.4.1 Refinement Concepts

Refinement is based on the principle that a concrete specification correctly implements an abstract specification if every behavior permitted by the concrete specification is also permitted by the abstract specification [58]. Formally, specification $S_{concrete}$ refines specification $S_{abstract}$ if:

$$[[S_{concrete}]] \subseteq [[S_{abstract}]]$$

where $[[S]]$ denotes the set of behaviors (traces) allowed by specification $S$. This subset relationship ensures that the concrete specification does not introduce behaviors that violate the abstract specification.

For agentic systems, refinement operates on multiple dimensions:

**Data Refinement**: Abstract data types are replaced with concrete representations. For example, an abstract specification might refer to "the set of pending tasks" without specifying implementation, while a refined specification might use a priority queue data structure [59]. Data refinement requires demonstrating that concrete operations maintain the abstract properties of the data.

**Behavioral Refinement**: Abstract behaviors are decomposed into more detailed sequences of actions. An abstract specification might state that "the agent shall complete the task," while refined specifications detail the steps involved in task completion [60]. Behavioral refinement must ensure that the detailed behavior achieves the abstract requirement.

**Temporal Refinement**: Abstract temporal properties are refined into more specific timing constraints. An abstract "eventually" property might be refined into a specific deadline or bounded response time [61]. Temporal refinement must preserve the ordering and timing relationships specified at the abstract level.

**Architectural Refinement**: Abstract system structures are decomposed into component architectures. A single abstract agent might be refined into a multi-agent organization with specific roles and interactions [62]. Architectural refinement must ensure that component behaviors compose to achieve system-level requirements.

### 10.4.2 Correctness Preservation

The fundamental requirement of refinement is that correctness properties established at abstract levels are preserved through refinement steps. Several approaches ensure correctness preservation:

**Simulation Relations**: A simulation relation between abstract and concrete states demonstrates that every concrete step can be matched by an abstract step [63]. If such a relation exists, any property satisfied by the abstract specification is also satisfied by the concrete specification.

**Refinement Mapping**: Refinement mappings explicitly relate concrete states to abstract states, enabling proof that concrete operations implement abstract operations [64]. The mapping must satisfy conditions that ensure behavior preservation.

**Contract Refinement**: In contract-based design, component contracts specify assumptions about the environment and guarantees about behavior [65]. Contract refinement requires that concrete contracts be at least as strong as abstract contracts in their assumptions and at most as strong in their guarantees.

**Proof Obligations**: Each refinement step generates proof obligations that must be discharged to establish correctness [66]. Automated theorem provers and model checkers can verify these proof obligations, providing machine-checked assurance of refinement correctness.

### 10.4.3 Refinement Strategies

Effective refinement follows systematic strategies that guide the transformation process:

**Stepwise Refinement**: Specifications are refined through a sequence of small, manageable steps rather than large leaps [67]. Each step addresses a specific aspect of the specification, making verification tractable and errors easier to localize.

**Top-Down Refinement**: Starting from high-level system requirements, refinement proceeds downward through subsystem specifications to component-level specifications [68]. This approach maintains alignment with stakeholder objectives while progressively adding implementation detail.

**Bottom-Up Refinement**: Starting from available components or implementation constraints, refinement proceeds upward toward system-level specifications [69]. This approach is appropriate when implementation decisions constrain design possibilities.

**Middle-Out Refinement**: Refinement proceeds simultaneously from high-level requirements and low-level constraints toward a meeting point in the middle [70]. This approach can be effective when both requirements and implementation constraints are well-understood.

**Horizontal Refinement**: Specifications are refined across parallel dimensions without increasing detail level [71]. For example, a specification might be refined from functional requirements to include security, performance, and reliability requirements at the same abstraction level.

### 10.4.4 Tool Support

Several categories of tools support specification refinement:

**Refinement Calculus Tools**: Tools based on refinement calculus provide formal frameworks for deriving programs from specifications through systematic transformation [72]. These tools ensure that each transformation step preserves correctness.

**Model Checkers**: Model checkers such as NuSMV, SPIN, and UPPAAL can verify that refined specifications satisfy properties established at more abstract levels [73]. Counterexamples generated by model checkers help identify refinement errors.

**Theorem Provers**: Interactive theorem provers such as Isabelle, Coq, and PVS support machine-checked proofs of refinement correctness [74]. While requiring significant expertise, theorem provers provide the highest level of assurance for critical systems.

**Contract Verification Tools**: Tools such as OCRA (Othello Contracts Refinement Analysis) support checking refinement of temporal contracts [75]. These tools generate and verify proof obligations for contract-based refinement.

**Traceability Tools**: Requirements traceability tools maintain links between specifications at different refinement levels, enabling impact analysis and change propagation [76]. Traceability is essential for managing refinement relationships in large-scale systems.

## 10.5 Validation and Verification

Validation and verification (V&V) ensure that specifications are correct, consistent, and suitable for their intended purpose. Validation asks whether the right specification has been created—does it capture stakeholder requirements? Verification asks whether the specification has been created right—is it internally consistent and does the implementation satisfy it? [77]. This section examines specification validation, property verification, review techniques, and automated checking approaches.

### 10.5.1 Specification Validation

Specification validation confirms that specifications accurately represent stakeholder requirements:

**Stakeholder Review**: Structured reviews with stakeholders examine specifications for completeness, accuracy, and appropriateness [78]. Review checklists focus on common specification errors such as missing requirements, ambiguous terms, and inconsistent constraints.

**Prototype Validation**: Executable prototypes demonstrate specified behavior to stakeholders, enabling feedback on whether the specification captures intended functionality [79]. For agentic systems, prototype animation can reveal behavioral consequences that stakeholders may not have anticipated from static specifications.

**Scenario Validation**: Specifications are validated against concrete scenarios that represent important use cases [80]. Each scenario is checked against the specification to ensure that the specified behavior aligns with stakeholder expectations for that scenario.

**Acceptance Test Generation**: Acceptance tests derived from specifications provide concrete criteria for validation [81]. Stakeholders review acceptance tests to confirm that they capture the intended meaning of requirements.

### 10.5.2 Property Verification

Property verification establishes that specifications satisfy desired properties:

**Model Checking**: Model checking exhaustively explores the state space of a specification to verify that temporal properties hold [82]. For finite-state systems, model checking provides complete verification—if a property holds, the model checker proves it; if not, the model checker produces a counterexample.

**Theorem Proving**: Theorem proving uses logical deduction to establish properties from specifications [83]. Unlike model checking, theorem proving can handle infinite-state systems and complex data structures, though it typically requires more manual guidance.

**Satisfiability Checking**: Satisfiability (SAT) and Satisfiability Modulo Theories (SMT) solvers check whether specifications are consistent—whether there exists any interpretation that satisfies all constraints [84]. Unsatisfiable specifications indicate logical contradictions that must be resolved.

**Type Checking**: Type systems can verify that specifications are well-formed and that operations are applied to appropriate data types [85]. While less powerful than model checking or theorem proving, type checking provides lightweight verification that catches many common errors.

### 10.5.3 Review Techniques

Structured review techniques systematically examine specifications for defects:

**Inspections**: Formal inspections follow defined processes with specific roles (moderator, author, inspectors) and documented procedures [86]. Inspections are highly structured and have demonstrated effectiveness for detecting specification defects.

**Walkthroughs**: Walkthroughs involve the author presenting the specification to reviewers who ask questions and raise concerns [87]. Walkthroughs are less formal than inspections but still effective for identifying issues.

**Checklist-Based Reviews**: Review checklists guide inspectors to examine specific aspects of specifications [88]. Checklists for agentic systems might include items such as "Are all error conditions specified?" and "Are temporal constraints clearly defined?"

**Perspective-Based Reviews**: Reviewers examine specifications from specific perspectives such as user, tester, or maintainer [89]. Each perspective focuses on different aspects of the specification, increasing the likelihood of defect detection.

### 10.5.4 Automated Checking

Automated tools can check specifications for various classes of defects:

**Consistency Checkers**: Automated consistency checkers detect logical contradictions within specifications [90]. These tools can identify conflicting requirements, circular dependencies, and violations of domain constraints.

**Completeness Checkers**: Completeness checkers identify missing information in specifications [91]. For agentic systems, completeness checking might verify that all specified goals have corresponding operationalizations or that all error conditions have specified handlers.

**Traceability Analysis**: Traceability tools verify that requirements are properly linked to downstream artifacts and that all links are valid [92]. Traceability analysis can identify orphaned requirements (not linked to implementation) and untraced implementation elements.

**Metrics Analysis**: Metrics tools compute quantitative measures of specification quality such as size, complexity, and coverage [93]. Thresholds on these metrics can flag specifications that may require additional review.

## 10.6 Original Contribution: Specification Refinement Methodology (SRM)

The Specification Refinement Methodology (SRM) provides a systematic, step-by-step approach to developing formal specifications for agentic systems. SRM integrates structured natural language capture, semi-formal modeling, formal temporal logic specification, and continuous validation within a traceability-preserving framework. This section presents the methodology phases and activities, refinement rules and patterns, validation checkpoints, tool recommendations, and a detailed case study.

### 10.6.1 Methodology Overview

SRM consists of five interconnected phases that progressively transform stakeholder requirements into verifiable formal specifications:

**Phase 1: Structured Natural Language Capture**

The initial phase captures requirements in structured natural language that constrains ambiguity while remaining accessible to stakeholders. Requirements are organized using templates that enforce consistent structure and completeness.

The FAGA Requirement Template (FRT) specifies the following fields for each requirement:
- **Identifier**: Unique requirement identifier for traceability
- **Source**: Stakeholder or document from which the requirement originates
- **Goal**: High-level objective this requirement supports
- **Trigger**: Event or condition that activates the requirement
- **Condition**: Context in which the requirement applies
- **Action**: Behavior the agent must exhibit
- **Response**: Expected outcome or system state change
- **Priority**: Criticality level (Critical, High, Medium, Low)
- **Rationale**: Explanation of why the requirement exists
- **Dependencies**: Related requirements or constraints

**Phase 2: Semi-Formal Specification**

Structured natural language requirements are translated into semi-formal specifications using domain models and behavioral patterns. This phase bridges the gap between natural language and formal notation.

Semi-formal specifications in SRM use:
- Domain ontologies for concept definition
- Goal models for objective hierarchies
- State machines for behavioral modes
- Sequence diagrams for interaction protocols
- Structured English with defined keywords for temporal expressions

**Phase 3: Formal Temporal Logic Specification**

Semi-formal specifications are formalized into temporal logic formulas that can be mechanically verified. SRM primarily uses Linear Temporal Logic (LTL) for its expressiveness and tool support.

The translation from semi-formal to formal specifications follows patterns that map structured constructs to LTL operators:

| Semi-Formal Construct | LTL Pattern | Description |
|----------------------|-------------|-------------|
| Always P | $\Box P$ | P holds in all future states |
| Eventually P | $\Diamond P$ | P holds in some future state |
| P until Q | $P \mathcal{U} Q$ | P holds until Q becomes true |
| Next P | $\bigcirc P$ | P holds in the next state |
| P implies eventually Q | $\Box(P \rightarrow \Diamond Q)$ | Response property |
| P unless Q | $P \mathcal{W} Q$ | Weak until (P may hold forever) |

**Phase 4: Refinement and Decomposition**

High-level formal specifications are refined into component-level specifications through systematic decomposition. Each refinement step generates proof obligations that must be verified.

Refinement in SRM follows the principle of correctness preservation: if specification $S_{refined}$ refines specification $S_{abstract}$, then any property satisfied by $S_{abstract}$ must also be satisfied by $S_{refined}$.

**Phase 5: Continuous Validation**

Validation occurs throughout the SRM process, not merely as a final step. Each phase includes validation activities that check the outputs of that phase against stakeholder expectations and formal correctness criteria.

### 10.6.2 Refinement Rules and Patterns

SRM defines specific rules and patterns for specification refinement:

**Rule 1: Goal Operationalization**

High-level goals are operationalized into agent operations that achieve the goals. For a goal $G$ and operation $Op$ with precondition $Pre$ and postcondition $Post$:

$$\Box(Pre \rightarrow \Diamond Post) \models G$$

This rule requires that the operation, when invoked in appropriate preconditions, eventually establishes the goal postcondition.

**Rule 2: Behavior Decomposition**

Complex behaviors are decomposed into sequences of simpler behaviors. If behavior $B$ is decomposed into sequence $B_1; B_2; ...; B_n$:

$$\Box(B_1 \mathcal{U} (B_2 \mathcal{U} (... \mathcal{U} B_n))) \models B$$

The sequence must maintain the temporal ordering and dependencies of the original behavior.

**Rule 3: Agent Responsibility Assignment**

System-level goals are assigned to specific agents for achievement. For goal $G$ assigned to agent $A$:

$$\Box(Agent(A) \wedge Responsible(A, G) \rightarrow \Diamond Achieves(A, G))$$

This rule requires that responsible agents eventually achieve their assigned goals.

**Rule 4: Protocol Refinement**

Interaction protocols are refined into message sequences with timing constraints. For protocol $P$ refined into message sequence $M_1, M_2, ..., M_n$:

$$\Box(Send(M_1) \rightarrow \bigcirc \Diamond (Receive(M_1) \wedge \bigcirc \Diamond Send(M_2) ...))$$

The refined protocol must preserve the ordering and response requirements of the abstract protocol.

**Pattern 1: Bounded Response**

The bounded response pattern specifies that a response must occur within a time limit after a trigger:

$$\Box(Trigger \rightarrow \Diamond_{\leq t} Response)$$

This pattern is commonly used for real-time requirements in agentic systems.

**Pattern 2: Safety Invariant**

The safety invariant pattern specifies that a dangerous condition must never occur:

$$\Box \neg DangerousCondition$$

Safety invariants are critical for agentic systems operating in safety-critical domains.

**Pattern 3: Liveness Guarantee**

The liveness guarantee pattern specifies that a desired condition must eventually occur:

$$\Box \Diamond DesiredCondition$$

Liveness guarantees ensure that agents make progress toward their goals.

**Pattern 4: Fairness Constraint**

The fairness constraint pattern ensures that enabled actions are not indefinitely postponed:

$$\Box \Diamond Enabled \rightarrow \Box \Diamond Executed$$

Fairness is essential for multi-agent systems where agents compete for resources.

### 10.6.3 Validation Checkpoints

SRM establishes validation checkpoints at key points in the refinement process:

**Checkpoint 1: Requirements Completeness (End of Phase 1)**
- All stakeholder requirements captured
- No undefined terms or acronyms
- Consistent priority assignments
- Traceability links established

**Checkpoint 2: Domain Model Consistency (End of Phase 2)**
- Ontology is logically consistent
- All requirements map to domain concepts
- Goal model is complete and consistent
- Behavioral models are executable

**Checkpoint 3: Formal Specification Correctness (End of Phase 3)**
- All LTL formulas are syntactically correct
- Specifications are satisfiable (not contradictory)
- Properties are expressible in chosen logic
- Formalization reviewed by domain experts

**Checkpoint 4: Refinement Verification (End of Phase 4)**
- All proof obligations discharged
- Component specifications compose correctly
- No circular dependencies introduced
- Performance constraints preserved

**Checkpoint 5: Stakeholder Acceptance (End of Phase 5)**
- Stakeholders confirm specification accuracy
- Acceptance tests derived and approved
- Regulatory requirements satisfied
- Documentation complete and reviewed

### 10.6.4 Tool Recommendations

SRM recommends specific tools for each phase:

**Phase 1 Tools**:
- Requirements management: IBM DOORS, Jama Connect, or Polarion
- Collaboration: Confluence or SharePoint for stakeholder review
- Templates: Custom FRT templates in document management systems

**Phase 2 Tools**:
- Goal modeling: Objectiver (for KAOS) or specialized UML tools
- Ontology development: Protégé for OWL ontology creation
- Modeling: Enterprise Architect or Visual Paradigm for UML/AUML

**Phase 3 Tools**:
- LTL specification: Direct text editing with syntax validation
- Model checking: NuSMV, SPIN, or UPPAAL for verification
- Theorem proving: Isabelle or Coq for complex proofs

**Phase 4 Tools**:
- Refinement tracking: Custom tools or spreadsheet-based traceability
- Contract verification: OCRA for temporal contract refinement
- Version control: Git for specification version management

**Phase 5 Tools**:
- Review support: Code review tools adapted for specifications
- Test generation: Tcases or similar combinatorial test generators
- Metrics: Custom scripts for specification quality metrics

### 10.6.5 Case Study: Customer Service Agent Specification

This case study demonstrates SRM application to a customer service agent system that handles customer inquiries through natural language interaction.

**Phase 1: Structured Natural Language Capture**

The following requirements are captured using the FAGA Requirement Template:

| Field | Requirement CS-001 |
|-------|-------------------|
| Identifier | CS-001 |
| Source | Customer Service Manager Interview |
| Goal | Provide timely customer inquiry response |
| Trigger | Customer submits inquiry via chat interface |
| Condition | Agent is available and inquiry is within scope |
| Action | Agent shall acknowledge receipt and provide substantive response |
| Response | Customer receives acknowledgment within 30 seconds and resolution within 5 minutes |
| Priority | Critical |
| Rationale | Customer satisfaction depends on prompt response |
| Dependencies | CS-002 (Scope Definition), CS-003 (Escalation Protocol) |

| Field | Requirement CS-002 |
|-------|-------------------|
| Identifier | CS-002 |
| Source | Business Rules Document v2.1 |
| Goal | Ensure inquiries are handled by appropriate resources |
| Trigger | Inquiry classification completed |
| Condition | Inquiry type determined |
| Action | Agent shall route inquiry to appropriate handler or escalate if outside scope |
| Response | Inquiry routed to correct queue or escalated to human agent |
| Priority | High |
| Rationale | Misrouted inquiries cause delays and customer frustration |
| Dependencies | CS-004 (Classification Algorithm) |

| Field | Requirement CS-003 |
|-------|-------------------|
| Identifier | CS-003 |
| Source | Compliance Department |
| Goal | Maintain audit trail for all customer interactions |
| Trigger | Any agent-customer interaction |
| Condition | Always applicable |
| Action | Agent shall log all interactions with timestamp and outcome |
| Response | Complete interaction log available for audit |
| Priority | Critical |
| Rationale | Regulatory compliance requires interaction logging |
| Dependencies | None |

**Phase 2: Semi-Formal Specification**

Domain concepts are defined in an ontology:

```
Concept: CustomerInquiry
  Attributes: content, timestamp, customerId, inquiryType
  Relationships: hasPriority, requiresResponse, escalatedTo

Concept: CustomerServiceAgent
  Attributes: agentId, capabilities, currentLoad
  Relationships: handles, escalates, logs

Concept: Response
  Attributes: content, timestamp, responseType
  Relationships: respondsTo, satisfies
```

Goal model hierarchy:

```
Goal: ProvideExcellentCustomerService
  Subgoal: RespondToInquiriesPromptly
    Subgoal: AcknowledgeReceipt [CS-001]
    Subgoal: ProvideSubstantiveResponse [CS-001]
  Subgoal: RouteInquiriesCorrectly [CS-002]
  Subgoal: MaintainAuditTrail [CS-003]
```

State machine for agent behavior:

```
States: IDLE, CLASSIFYING, RESPONDING, ESCALATING, LOGGING
Transitions:
  IDLE -> CLASSIFYING: on inquiryReceived
  CLASSIFYING -> RESPONDING: if inScope and hasCapability
  CLASSIFYING -> ESCALATING: if outOfScope or noCapability
  RESPONDING -> LOGGING: on responseSent
  ESCALATING -> LOGGING: on escalationComplete
  LOGGING -> IDLE: on logComplete
```

**Phase 3: Formal Temporal Logic Specification**

Key requirements are formalized in LTL:

CS-001 (Timely Response):
```
□(inquiryReceived(i) → ◇_{≤30s} acknowledgmentSent(i) ∧ 
   ◇_{≤5min} substantiveResponseSent(i))
```

CS-002 (Correct Routing):
```
□(classificationComplete(i) ∧ inScope(i) ∧ hasCapability(agent, i.type) → 
   ◇ routedToCorrectHandler(i))
□(classificationComplete(i) ∧ (¬inScope(i) ∨ ¬hasCapability(agent, i.type)) → 
   ◇ escalatedToHuman(i))
```

CS-003 (Audit Logging):
```
□(interactionOccurred(e) → ◇ loggedWithTimestamp(e))
```

Safety property (no lost inquiries):
```
□(inquiryReceived(i) → ◇ (responded(i) ∨ escalated(i)))
```

Liveness property (eventual response):
```
□(inquiryReceived(i) ∧ inScope(i) → ◇ responded(i))
```

**Phase 4: Refinement and Decomposition**

The customer service agent is decomposed into four component agents:

1. **Intake Agent**: Receives and acknowledges inquiries
2. **Classification Agent**: Determines inquiry type and scope
3. **Response Agent**: Generates substantive responses
4. **Escalation Agent**: Handles out-of-scope inquiries

Refinement proof obligations are generated and verified:

For CS-001 refinement:
- Intake Agent must acknowledge within 30 seconds
- Response Agent must provide substantive response within 5 minutes
- Composition must ensure both conditions are met

Formal verification using NuSMV confirms that the composed agent behaviors satisfy the abstract requirements.

**Phase 5: Continuous Validation**

Validation activities confirm specification correctness:

- Stakeholder review confirms that formal specifications capture intended behavior
- Model checking verifies that specifications satisfy all stated properties
- Acceptance tests derived from specifications are approved by customer service management
- Traceability analysis confirms all requirements are addressed by specifications

The SRM process produces a complete, verifiable specification for the customer service agent system that serves as the foundation for implementation and subsequent verification activities.

## 10.7 Conclusion

This chapter has presented a comprehensive treatment of specification-driven development for agentic systems. The fundamental argument throughout has been that the unique characteristics of agentic systems—autonomy, proactivity, social ability, and adaptability—create requirements engineering challenges that demand rigorous, specification-centric approaches.

The chapter began by establishing why specification-driven development matters for agentic systems, emphasizing that autonomous decision-making under uncertainty requires precise behavioral specifications to enable verification and validation. The FAGA framework's specification-centric approach was introduced, highlighting its commitments to explicit specification layers, formal foundations, contract-based design, and continuous validation.

Requirements engineering for agentic systems was examined in detail, identifying unique requirements dimensions including autonomy boundaries, goal structures, reactivity constraints, and social interaction protocols. Adapted elicitation techniques including goal-oriented approaches, scenario-based methods, role-playing, and ontology-based capture were presented. Specification approaches ranging from semi-formal notations such as AUML and i* to formal temporal logics and BDI formalisms were discussed, along with validation methods appropriate for agentic requirements.

The transition from natural language to formal specifications was explored, acknowledging the inherent challenges of ambiguity, vagueness, and incompleteness in natural language requirements. Translation approaches including pattern-based methods, machine learning techniques, and guided interactive translation were presented. Ambiguity identification techniques and domain modeling practices that support formalization were described.

Specification refinement was examined as the systematic transformation of abstract specifications into concrete implementations while preserving correctness. Refinement concepts, correctness preservation mechanisms, refinement strategies, and tool support were discussed in detail. The importance of maintaining traceability and generating verifiable proof obligations was emphasized.

Validation and verification approaches for agentic specifications were presented, distinguishing between validation (building the right specification) and verification (building the specification right). Specification validation techniques, property verification methods, review approaches, and automated checking tools were described.

The Specification Refinement Methodology (SRM) was introduced as an original contribution providing systematic guidance for developing formal specifications for agentic systems. SRM's five phases—structured natural language capture, semi-formal specification, formal temporal logic specification, refinement and decomposition, and continuous validation—were presented along with refinement rules, validation checkpoints, tool recommendations, and a detailed customer service agent case study.

The specification-driven approach presented in this chapter establishes the foundation for Chapter 11's treatment of verification-first orchestration. While this chapter has focused on creating correct specifications, Chapter 11 will address how to ensure that agent implementations satisfy their specifications through systematic verification integrated into the orchestration process. The traceability relationships established during specification refinement provide the structural basis for connecting requirements to verification evidence, enabling comprehensive assurance arguments for agentic system behavior.

---

## References

[1] M. Wooldridge, "Agent-based software engineering," *IEE Proceedings on Software Engineering*, vol. 144, no. 1, pp. 26-37, Feb. 1997.

[2] M. Wooldridge and N. R. Jennings, "Intelligent agents: Theory and practice," *The Knowledge Engineering Review*, vol. 10, no. 2, pp. 115-152, 1995.

[3] R. Rutledge, "Formal Specification-Driven Development," in *Proc. of the International Conference on Software Engineering Research and Practice*, 2014.

[4] Y. Shoham, "Agent-oriented programming," *Artificial Intelligence*, vol. 60, no. 1, pp. 51-92, 1993.

[5] G. Weiss, Ed., *Multi-Agent Systems*. Cambridge, MA: The MIT Press, 1999.

[6] C. Baier et al., "Model checking," in *Handbook of Software Engineering*, Springer, 2008.

[7] O. C. Z. Gotel and C. W. Finkelstein, "An analysis of the requirements traceability problem," in *Proc. of IEEE International Conference on Requirements Engineering*, 1994, pp. 94-101.

[8] M. Wood and S. A. DeLoach, "An overview of the multiagent systems engineering methodology," in *Agent-Oriented Software Engineering -- Proceedings of AOSE-2000*, Springer, 2000.

[9] A. van Lamsweerde, "Requirements engineering in the year 00: a research perspective," in *Proc. 22nd International Conference on Software Engineering (ICSE'00)*, IEEE Computer Society Press, 2000, pp. 5-19.

[10] R. Koymans, "Specifying real-time properties with metric temporal logic," *Real-Time Systems*, vol. 2, no. 4, pp. 255-299, 1990.

[11] A. Cimatti, M. Dorigatti, and S. Tonetta, "OCRA: A tool for checking the refinement of temporal contracts," in *Proc. of the 28th IEEE/ACM International Conference on Automated Software Engineering*, 2013.

[12] P. Mäder and O. Gotel, "Towards automated traceability maintenance," *Journal of Systems and Software*, vol. 85, no. 10, pp. 2205-2227, Oct. 2012.

[13] C. Bernon, M. Cossentino, and J. Pavón, "An overview of current trends in European AOSE," *Journal of Informatica*, vol. 29, no. 4, pp. 379-390, 2005.

[14] M. E. Bratman, *Intention, Plans, and Practical Reason*. Cambridge, MA: Harvard University Press, 1987.

[15] A. Dardenne, A. van Lamsweerde, and S. Fickas, "Goal-directed requirements acquisition," *Science of Computer Programming*, vol. 20, pp. 3-50, 1993.

[16] A. Pnueli, "The temporal logic of programs," in *Proc. 18th IEEE Symposium on Foundations of Computer Science*, 1977, pp. 46-57.

[17] F. Zambonelli, N. R. Jennings, and M. Wooldridge, "Developing multiagent systems: The Gaia methodology," *ACM Transactions on Software Engineering and Methodology*, vol. 12, no. 3, pp. 317-370, 2003.

[18] M. d'A. Maia and R. F. Lafetá, "On the impact of trace-based feature location in the performance of software maintainers," *Journal of Systems and Software*, vol. 86, no. 4, pp. 1023-1037, 2013.

[19] R. Alur, T. Feder, and T. A. Henzinger, "The benefits of relaxing punctuality," *Journal of the ACM*, vol. 43, no. 1, pp. 116-146, 1996.

[20] E. Yu, "Towards modelling and reasoning support for early-phase requirements engineering," in *Proc. 3rd IEEE International Symposium on Requirements Engineering*, 1997, pp. 226-235.

[21] A. van Lamsweerde, "Goal-oriented requirements engineering: A guided tour," in *Proc. 5th IEEE International Symposium on Requirements Engineering*, 2001, pp. 249-262.

[22] A. Cockburn, *Writing Effective Use Cases*. Boston: Addison-Wesley, 2001.

[23] L. P. Binamungu et al., "Behaviour Driven Development: A Systematic Mapping Study," *arXiv preprint arXiv:2305.05567*, 2023.

[24] S. V. Alves et al., "A study of the characteristics of behaviour driven development," in *Proc. 37th EUROMICRO Conference on Software Engineering and Advanced Applications*, 2011.

[25] T. Moser et al., "Requirements management with semantic technology: An empirical study on automated requirements categorization and conflict analysis," in *Proc. 23rd International Conference on Advanced Information Systems Engineering*, Springer, 2011, pp. 3-17.

[26] J. Odell, H. V. D. Parunak, and B. Bauer, "Representing agent interaction protocols in UML," in *Agent-Oriented Software Engineering*, Springer, 2001, pp. 121-140.

[27] E. Yu, "Modelling strategic relationships for process reengineering," Ph.D. dissertation, University of Toronto, 1995.

[28] E. M. Clarke, O. Grumberg, and D. Peled, *Model Checking*. Cambridge, MA: MIT Press, 1999.

[29] J. M. Spivey, *The Z Notation: A Reference Manual*, 2nd ed. Prentice Hall International, 1992.

[30] M. E. Bratman, D. J. Israel, and M. E. Pollack, "Plans and resource-bounded practical reasoning," *Computational Intelligence*, vol. 4, no. 3, pp. 349-355, 1988.

[31] G. J. Holzmann, *The SPIN Model Checker: Primer and Reference Manual*. Boston: Addison-Wesley, 2004.

[32] T. Gilb and D. Graham, *Software Inspection*. Boston: Addison-Wesley, 1993.

[33] J. Mylopoulos, L. Chung, and B. Nixon, "Representing and using nonfunctional requirements: A process-oriented approach," *IEEE Transactions on Software Engineering*, vol. 18, no. 6, pp. 483-497, 1992.

[34] A. Gargantini and C. Heitmeyer, "Using model checking to generate tests from requirements specifications," *Software Engineering Notes*, vol. 24, no. 6, pp. 146-162, 1999.

[35] S. J. Prowell et al., *Cleanroom Software Engineering: Technology and Process*. Addison-Wesley, 1999.

[36] I. Buzhinsky, "Formalization of natural language requirements into temporal logics: A survey," in *Proc. IEEE 17th International Conference on Industrial Informatics (INDIN)*, 2019.

[37] B. Meyer, "On formalism in specifications," *IEEE Software*, vol. 2, no. 1, pp. 6-26, 1985.

[38] D. Berry, "The importance of ignorance in requirements engineering," *Journal of Systems and Software*, vol. 28, no. 2, pp. 179-184, 1995.

[39] N. A. Kraft, B. W. Bonds, and R. K. Smith, "Cross-functional traceability: A study of the compatibility of requirement specifications and source codes," *Journal of Software Maintenance and Evolution*, vol. 21, no. 6, pp. 435-461, 2009.

[40] J. H. Hayes, A. Dekhtyar, and S. K. Sundaram, "Advancing candidate link generation for requirements tracing: The study of methods," *IEEE Transactions on Software Engineering*, vol. 32, no. 1, pp. 4-19, 2006.

[41] A. Egyed and P. Grünbacher, "Supporting software understanding with automated requirements traceability," *International Journal of Software Engineering and Knowledge Engineering*, vol. 15, no. 5, pp. 783-810, 2005.

[42] M. G. Hinchey and J. P. Bowen, "Introduction to formal methods," in *Industrial-Strength Formal Methods*, Springer, 1995, pp. 1-14.

[43] Z. Ma et al., "Bridging Natural Language and Formal Specification: Automated Translation of Software Requirements into Linear Temporal Logic," *arXiv preprint arXiv:2512.17334*, 2025.

[44] F. Schmitt et al., "Formal specifications from natural language," *arXiv preprint arXiv:2206.01962*, 2022.

[45] C. Wang et al., "Learning a natural language to LTL executable semantic parser for grounded robotics," *arXiv preprint arXiv:2008.03277*, 2020.

[46] C. Hahn et al., "nl2spec: Interactively translating unstructured natural language to temporal logics with large language models," in *Proc. International Conference on Computer Aided Verification*, Springer, 2023, pp. 383-396.

[47] D. Mendoza, C. Hahn, and C. Trippel, "Translating natural language to temporal logics with large language models and model checkers," in *Proc. Formal Methods in Computer-Aided Design (FMCAD)*, 2024.

[48] Y. Li and J. Cleland-Huang, "Ontology-based trace retrieval," in *Proc. 7th International Workshop on Traceability in Emerging Forms of Software Engineering (TEFSE)*, 2013, pp. 30-36.

[49] J. Guo, M. Gibiec, and J. Cleland-Huang, "Tackling the term-mismatch problem in automated trace retrieval," *Empirical Software Engineering*, vol. 22, no. 3, pp. 1103-1142, 2017.

[50] A. Mahmoud and N. Niu, "On the role of semantics in automated requirements tracing," *Requirements Engineering*, vol. 20, no. 3, pp. 281-300, 2015.

[51] S. Maro, J.-P. Steghöfer, and M. Staron, "Software traceability in the automotive domain: Challenges and solutions," *Journal of Systems and Software*, vol. 141, pp. 85-110, 2018.

[52] A. Egyed, F. Graf, and P. Grünbacher, "Effort and quality of recovering requirements-to-code traces: Two exploratory experiments," in *Proc. 18th IEEE International Requirements Engineering Conference*, 2010, pp. 221-230.

[53] P. Chen, "The entity-relationship model—toward a unified view of data," *ACM Transactions on Database Systems*, vol. 1, no. 1, pp. 9-36, 1976.

[54] T. R. Gruber, "A translation approach to portable ontology specifications," *Knowledge Acquisition*, vol. 5, no. 2, pp. 199-220, 1993.

[55] D. Harel, "Statecharts: A visual formalism for complex systems," *Science of Computer Programming*, vol. 8, no. 3, pp. 231-274, 1987.

[56] A. Dardenne, A. van Lamsweerde, and S. Fickas, "Goal-directed requirements acquisition," *Science of Computer Programming*, vol. 20, no. 1-2, pp. 3-50, 1993.

[57] C. Morgan, *Programming from Specifications*, 2nd ed. Prentice Hall, 1994.

[58] J. M. Wing, "A specifier's introduction to formal methods," *Computer*, vol. 23, no. 9, pp. 8-22, 1990.

[59] J. Woodcock and J. Davies, *Using Z: Specification, Refinement, and Proof*. Prentice Hall, 1996.

[60] C. B. Jones, *Systematic Software Development Using VDM*, 2nd ed. Prentice Hall, 1990.

[61] T. A. Henzinger, Z. Manna, and A. Pnueli, "Temporal proof methodologies for timed transition systems," *Information and Computation*, vol. 112, no. 2, pp. 273-337, 1994.

[62] N. R. Jennings, "On agent-based software engineering," *Artificial Intelligence*, vol. 117, no. 2, pp. 277-296, 2000.

[63] L. Lamport, "Specifying concurrent program modules," *ACM Transactions on Programming Languages and Systems*, vol. 5, no. 2, pp. 190-222, 1983.

[64] R. J. R. Back and J. von Wright, *Refinement Calculus: A Systematic Introduction*. Springer, 1998.

[65] B. Meyer, "Applying 'design by contract'," *Computer*, vol. 25, no. 10, pp. 40-51, 1992.

[66] E. W. Dijkstra, *A Discipline of Programming*. Prentice Hall, 1976.

[67] N. Wirth, "Program development by stepwise refinement," *Communications of the ACM*, vol. 14, no. 4, pp. 221-227, 1971.

[68] H. D. Mills, "Stepwise refinement and verification in box-structured systems," *Computer*, vol. 21, no. 6, pp. 23-36, 1988.

[69] D. L. Parnas, "A technique for software module specification with examples," *Communications of the ACM*, vol. 15, no. 5, pp. 330-336, 1972.

[70] M. Jackson, *Problem Frames: Analysing and Structuring Software Development Problems*. Addison-Wesley, 2001.

[71] I. Sommerville, *Software Engineering*, 10th ed. Pearson, 2016.

[72] R. Back, "A calculus of refinements for program derivations," *Acta Informatica*, vol. 25, pp. 593-624, 1988.

[73] A. Cimatti et al., "NuSMV 2: An openSource tool for symbolic model checking," in *Proc. 14th International Conference on Computer Aided Verification*, Springer, 2002, pp. 359-364.

[74] T. Nipkow, M. Wenzel, and L. C. Paulson, *Isabelle/HOL: A Proof Assistant for Higher-Order Logic*. Springer, 2002.

[75] A. Cimatti, M. Dorigatti, and S. Tonetta, "OCRA: A tool for checking the refinement of temporal contracts," in *Proc. 28th IEEE/ACM International Conference on Automated Software Engineering*, IEEE Press, 2013, pp. 662-667.

[76] O. Gotel et al., "Traceability fundamentals," in *Software and Systems Traceability*, Springer, 2012, pp. 3-22.

[77] B. Boehm, "Verifying and validating software requirements and design specifications," *IEEE Software*, vol. 1, no. 1, pp. 75-88, 1984.

[78] D. P. Freedman and G. M. Weinberg, *Handbook of Walkthroughs, Inspections, and Technical Reviews*, 3rd ed. Dorset House, 1990.

[79] G. B. Davis, "Management information systems: Conceptual foundations, structure, and development," *McGraw-Hill*, 1974.

[80] A. J. Albrecht and J. E. Gaffney, "Software function, source lines of code, and development effort prediction: A software science validation," *IEEE Transactions on Software Engineering*, vol. SE-9, no. 6, pp. 639-648, 1983.

[81] K. Beck, *Test-Driven Development: By Example*. Addison-Wesley, 2002.

[82] E. M. Clarke, O. Grumberg, and D. A. Peled, *Model Checking*. MIT Press, 1999.

[83] N. Shankar, "Machine-assisted verification using theorem proving," *Formal Methods Update*, 1995.

[84] C. Barrett and C. Tinelli, "Satisfiability modulo theories," in *Handbook of Model Checking*, Springer, 2018, pp. 305-343.

[85] B. Pierce, *Types and Programming Languages*. MIT Press, 2002.

[86] M. E. Fagan, "Design and code inspections to reduce errors in program development," *IBM Systems Journal*, vol. 15, no. 3, pp. 182-211, 1976.

[87] R. W. Reiter, "A program for software walkthroughs," *Computer*, vol. 14, no. 4, pp. 68-73, 1981.

[88] D. A. Wallace and R. T. Fuji, "Software verification and validation process improvements for a safety-critical system," in *Proc. 12th Annual Conference on Computer Assurance (COMPASS)*, 1997, pp. 159-168.

[89] A. A. Porter, H. P. Siy, and L. G. Votta, "A review of software inspections," in *Advances in Computers*, vol. 42, Academic Press, 1996, pp. 39-76.

[90] J. H. Hayes, A. Dekhtyar, and J. Osborne, "Improving requirements tracing via information retrieval: A study of the effects of analyzer and software qualifier weights," in *Proc. 11th IEEE International Conference on Requirements Engineering*, 2003, pp. 138-147.

[91] P. Rempel, P. Mäder, and T. Kuschke, "Towards feature-aware retrieval of refinement traces," in *Proc. 7th International Workshop on Traceability in Emerging Forms of Software Engineering (TEFSE)*, 2013, pp. 100-104.

[92] R. Sinha et al., "TORUS: Scalable requirements traceability for large-scale cyber-physical systems," *ACM Transactions on Cyber-Physical Systems*, vol. 3, no. 2, pp. 1-25, 2018.

[93] V. R. Basili and D. M. Weiss, "A methodology for collecting valid software engineering data," *IEEE Transactions on Software Engineering*, vol. SE-10, no. 6, pp. 728-738, 1984.
