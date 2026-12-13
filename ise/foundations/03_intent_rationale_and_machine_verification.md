# Recording Intent and Using Machine-Verifiable Representations

## Engineering activity and ISE's premises

In the engineering activity of designing and building artifacts or systems that realize human intent, ISE focuses on making indeterminate, incomplete and evolving intent concrete through judgment, and on realizing and evaluating the resulting artifacts. This does not reject the familiar account of engineering as drawing on mathematics and natural science. Science, mathematics, experience, and experimentation support concretization and evaluation as appropriate to the situation.

A related account appears in Martin Dzbor’s [Knowledge-intensive design support](https://kmi.open.ac.uk/publications/pdf/kmi-99-10.pdf) (1999, Section 2.1), which describes problem formalization as transforming an initially uncertain situation into formally soluble problems. Building on this idea, ISE considers the formation of problems, the realization of artifacts, and their evaluation in use.

Intent and understanding need not be complete at the outset. Investigation and dialogue help form problems and constraints; design choices lead to artifacts; evaluation in their environment can prompt revision of both intent and design. These activities are not necessarily a one-way sequence.

ISE reframes this process more abstractly as conditional transformation between nondeterminism and determinism in a broad sense. This is an ISE perspective for understanding engineering activity, not a general definition of engineering or a claim made by the report itself. Conditions and evaluation criteria are formed, formalization and verification are applied within defined bounds, and results inform reconsideration of intent and conditions. This is not the same as the precise conversion between nondeterminism and determinism in computation. Indeterminacy, incomplete knowledge, and uncertainty about the future are distinct; a concrete specification or artifact can itself permit nondeterministic behavior.

### What mathematics actually provides

Mathematical transformations and proofs apply to formally defined problems, but for the entire process starting with unformed intent, the inputs and the meaning of correctness must themselves be established. Each guarantee has conditions of application.

- **Within formal models**: The subset construction converts a nondeterministic finite automaton to an equivalent deterministic one. Formal refinement can establish properties of implementations under specified assumptions. These techniques rely on defined models and criteria.
- **General assurance from unformed intent**: No general guaranteed transformation has been established for the entire process from unformed intent to an artifact fit for its purpose. Defining inputs and fitness is itself a challenge; this is not a proof that such a method is impossible. If different intents yield the same request but require incompatible outcomes, the request alone cannot identify an outcome suitable for both; additional information or judgment is needed.
- **Limits on recovery**: In a model where different intents map to the same artifact, no inverse function uniquely recovers the original intent from that artifact alone. Other records or stakeholder knowledge may provide evidence that the artifact itself does not contain.
- **Limits of mechanical checking**: The halting problem and Rice’s theorem establish limits on particular classes of computation and semantic properties. They do not prove that every possible method of handling unformed intent is impossible.

Formal guarantees are powerful within their defined scope, but do not by themselves guarantee the formation of intent or fitness in the real world.

### How engineering—and ISE—responds

For problems related to these limits on transformation and assurance, foundational engineering research and standards have developed approaches combining discovery, judgment, and bounded assurance:

- **Design science and problem formation**: Michael Polanyi's concept of *tacit knowledge* highlights that people know more than they can explicitly articulate. Herbert A. Simon (*The Sciences of the Artificial*) argued that under bounded rationality, designers seek *satisficing* rather than optimal solutions. Rittel and Webber (1973) characterized *wicked problems* as problems whose formulation evolves through solving them, and Dorst and Cross (2001) empirically showed that creative design proceeds through the *co-evolution of problem and solution spaces*.
- **Systems engineering**: The [NASA Systems Engineering Handbook](https://www.nasa.gov/reference/systems-engineering-handbook/) (Chapter 4, System Design Processes) explicitly warns against relying solely on initial requirements; it defines system design as an iterative, recursive process incorporating stakeholder feedback loops and recording design rationale for future evaluation.
- **Reliability and safety engineering**: Engineering distinguishes between *aleatory uncertainty* (inherent variability) and *epistemic uncertainty* (incomplete knowledge), as well as between *verification* (meeting defined specifications) and *validation* (fitness for purpose in the real world). Assurance cases (see Section 3.2) structure claims, arguments, evidence, and assumptions within an explicit scope.

Building on these foundations, ISE separates four distinct activities:

- **Transformation**: Converting already-defined information into another representation using established rules or tools.
- **Refinement**: Narrowing down permissible designs and behaviors within defined constraints.
- **Decision**: Resolving what existing information leaves open—through dialogue, prototypes, trade-offs, and co-evolution of problem and solution.
- **Verification and validation**: Verifying that an artifact satisfies defined conditions, using mechanical checks where feasible, and continually assessing whether those conditions and the artifact are fit for purpose in their real environment, using assumptions, evidence, assurance cases, and other means.

Engineering establishes assurance locally by defining a subject, properties, assumptions, and evaluation methods so that what has and has not been checked is clear. Even when individual parts pass verification, combining them can still fail if their assumptions or interactions conflict.

AI can assist with—and take on parts of—investigation, design, implementation, verification, and clarifying intent. Regardless of whether humans or AI perform a task, ISE requires clarity about what is delegated and who is responsible for evaluating, adopting, and revisiting decisions.

One source of engineering’s value is gathering information, exercising judgment, building bounded assurance, and managing remaining uncertainty even when the conditions and guarantees for a transformation are not given in advance.

Intent and rationale that cannot be recovered from an artifact but are needed for future decisions must be retained in an accessible, maintainable form. Natural language is one useful means, alongside diagrams and structured records. Tests, types, contracts, and formal methods can check defined properties. Document Engineering addresses what to retain, where to retain it, and how to maintain its relationship with implementation.

The sections below explain how records of intent and machine-verifiable representations work together; [ISE Document Engineering: Problem Statement](../../document_engineering/02_ise_problem_statement.md) connects these premises to document structure.

## 1. Making intent concrete in an implementation

Intent and requirements do not necessarily determine every implementation decision uniquely. Natural language helps communicate purpose and context, but its interpretation can depend on context and it can contain ambiguity or unresolved matters. Development requires investigation and agreement with stakeholders to resolve these matters and select concrete behavior.

A higher-level specification does more than retain rationale: it also groups related behaviors into a view that supports understanding. For example, the goal of letting users manage their information safely can be refined into authentication and access-control requirements, relating unauthenticated navigation, API authentication errors, and denial of access to another user’s information. Each level requires additional decisions and checks on their relationships.

Removing a specification does not remove those decisions. They can be made and recorded elsewhere, such as in conversations, issues, code reviews, or comments; if they are not recorded, however, their rationale becomes harder to establish later. The question is not just whether a document exists, but where necessary information is retained and who can consult and update it.

The distinction here is between ambiguity and incompleteness in intent or descriptions and the need to make concrete implementation decisions. Code execution itself is not necessarily deterministic: external inputs and concurrency, for example, can affect its results.

## 2. Why retain intent and rationale?

### 2.1 Refinement requires new information and decisions

Initial intent may not include all necessary constraints or their scope. For example, while considering registration for a service, a team might discover a constraint that only people aged 18 or over may register under a hypothetical Law X. The team must investigate the constraint's origin and scope and reach agreement. See also [Information Boundary and Adoption Gates](../../document_engineering/04_information_boundary_and_gates.md) for the adoption of new information.

### 2.2 Behavior alone cannot uniquely recover its rationale

The behavior “reject registration by users under 18” could follow from a law, an internal policy, or a temporary technical constraint. If implementation and tests retain only the behavior, they cannot uniquely establish which rationale was adopted. When the law changes, the team lacks a clue needed to decide whether to change the restriction.

Rationale may also be recorded in code comments, issues, ADRs, or history, and these sources or stakeholders' knowledge can sometimes help recover it. Recovery is difficult if the record has been lost. ISE's [Reverse](../reverse/README.md) gathers clues from existing artifacts and operations; it does not assume that the original intent can always be recovered completely.

### 2.3 Implementation verification and fitness for purpose

Tests and types help check mechanically whether an implementation satisfies expressed conditions. Judging whether those conditions suit the purpose and actual constraints also requires their origin and stakeholder judgment. Test examples and results can inform that discussion, but cannot by themselves guarantee context that was never recorded.

## 3. Refinement and validation in other disciplines

Turning information about purposes and situations into rules or designs that can be applied and checked involves selecting assumptions and making judgments. The issue here includes ambiguity, incomplete information, and uncertainty about the future; it is broader than computational nondeterminism. A formal model can itself represent nondeterminism or uncertainty.

These examples do not prove that the problems are identical. They illustrate how different fields connect refinement, verification, and judgment.

### 3.1 Difficulties beyond software engineering

- **Legal interpretation**: Statutes articulate standards for decisions, but applying them requires interpretation. Theories differ in the weight they give to text, legislative intention, and statutory purpose. Referring to purpose and context is one approach, not the sole answer in every legal system or case. See [Stanford Encyclopedia of Philosophy, Legal Interpretation](https://plato.stanford.edu/entries/legal-interpretation/).
- **Incomplete contracts**: Contracts turn agreements into concrete rights and obligations, but cannot necessarily specify every future contingency in advance. Research on incomplete contracts also considers who has the right to decide when an omitted situation arises. See [Oliver Hart, Incomplete Contracts and Control](https://www.nobelprize.org/uploads/2018/06/hart-lecture.pdf).

These institutions are not the same as software specifications. Their connection to ISE is that, alongside establishing rules, they must address interpretation and decisions about circumstances not specified in advance.

### 3.2 Assumptions, evidence, and argument in engineering

Engineering design selects design conditions from purposes and operating environments, then uses models, calculations, drawings, and tests to refine and verify the design. Assessing the results also involves asking whether their assumptions apply to the intended environment.

For example, a **safety case** presents a claim of safety for a particular application and environment as a structured argument supported by evidence. It examines not only test results but also how evidence supports the claim and which assumptions apply. Changes to assumptions or the operating environment can require the argument to be reviewed. See the [UK Ministry of Defence safety case guidance](https://www.asems.mod.uk/guidance/posms/smp12) and [UK NPSA Claims, Arguments and Evidence](https://www.npsa.gov.uk/system/files/documents/npsa-concepts-and-their-applicationcae-concepts1.pdf).

### 3.3 Connection to ISE

ISE likewise connects assumptions, choices, and evidence when refining intent into implementation. A passing test and the adequacy of that test and its assumptions for the current purpose are separate matters for assessment. Practices in other fields inform this approach, but do not by themselves prove ISE's methods or the necessity of natural-language documentation.

## 4. Retaining and maintaining documentation

A stale document that conflicts with implementation or current agreement can mislead readers. Duplicating detailed behavior in both code and documentation also makes missed updates more likely. These criticisms are valid, and merely creating a document does not resolve them.

ISE brings intent, the origins of constraints, rationale, important alternatives, and trade-offs needed for change and agreement into shared, maintainable documentation. Rationale can also be recorded in ADRs, issues, or code comments, but scattered records can make the currently adopted decisions and their relationships hard to find. Documentation serves as a synchronization artifact that references those records as needed and provides a path to current intent. Documentation here is not limited to prose: it can include structured records and diagrams that people or tools can consult and update. It does not require a particular file format or duplication of all information in one document.

Maintenance includes at least the following:

- Link relevant code, tests, and supporting issues or ADRs.
- Assign responsibility for checking affected intent, constraints, implementation, and verification during changes, and for updating records as needed.
- Review documentation against implementation, explicitly recording unresolved questions and temporary inconsistencies.
- Limit duplication of details adequately expressed and verified in implementation, and prioritize context needed for later decisions.

Synchronization is not automatic and maintenance has a cost. Choose what to record and how according to the impact of changes, the difficulty of recovery, and the cost of recording and maintenance. The reasonable scope differs between an individual prototype and a long-lived system. Choosing not to record something is also possible when the risks of future recovery or renewed decision-making are understood and accepted. See [Document Drift and Intent Decay](01_document_drift_and_intent_decay.md).

## 5. Combining records with machine-verifiable representations

What information to retain, how to represent it, and what can be checked mechanically are separate questions. Natural language can describe behavior and constraints, while structured or formal representations can also associate goals and rationale. Visual representations such as diagrams can support understanding. These forms overlap and complement one another as needed.

- **Records of intent and rationale** share purpose, the origins of constraints, reasoning, and trade-offs, supporting change decisions and assessment of fitness for purpose.
- **Tests, types, schemas, contracts, and formal specifications** help check an implementation against expressed behavior and constraints. What they can verify depends on their definitions and execution environment.
- **BDD** is a practice for sharing behavior among stakeholders through concrete examples. Executable scenarios can check an implementation against those examples, but do not necessarily cover every intention or condition.

The same applies when AI generates or changes code: make rationale accessible and mechanically check conditions that can be verified. Passing tests alone does not guarantee alignment with intent or synchronization.
