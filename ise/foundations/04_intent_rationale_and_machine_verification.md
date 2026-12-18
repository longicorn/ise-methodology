# Recording Intent and Using Machine-Verifiable Representations

Engineering activity consists of transformation that scopes work and increases determinacy from indeterminate information, alongside synchronization that maintains valid relationships among changing Environment, Intent, and Reality over time (see [Determinacy, Indeterminacy, and the Difficulty of Transformation and Synchronization](03_determinacy_indeterminacy_and_synchronization.md)). Because no inverse function uniquely recovers original intent or decision rationale from artifacts and behavior alone, intent and rationale needed for future decisions must be retained in an accessible, maintainable form.

AI can assist with—and take on parts of—investigation, design, implementation, verification, and clarifying intent. Regardless of whether humans or AI perform a task, ISE requires clarity about what is delegated and who is responsible for evaluating, adopting, and revisiting decisions. What to retain, where to retain it, and how to maintain its relationship with implementation are central concerns of Document Engineering (see [ISE Document Engineering: Problem Statement](../../document_engineering/02_ise_problem_statement.md)).

This document explains the roles played by records of intent and rationale alongside machine-verifiable representations, and how they are maintained together. Theoretical and interdisciplinary background is gathered at the end.

## 1. Making intent concrete in an implementation

Intent and requirements do not necessarily determine every implementation decision uniquely. Natural language helps communicate purpose and context, but its interpretation can depend on context and it can contain ambiguity or unresolved matters. Development requires investigation and agreement with stakeholders to resolve these matters and select concrete behavior.

A higher-level specification does more than retain rationale: it also groups related behaviors into a view that supports understanding. For example, the goal of letting users manage their information safely can be refined into authentication and access-control requirements, relating unauthenticated navigation, API authentication errors, and denial of access to another user’s information. Each level requires additional decisions and checks on their relationships.

Removing a specification does not remove those decisions. They can be made and recorded elsewhere, such as in conversations, issues, code reviews, or comments; if they are not recorded, however, their rationale becomes harder to establish later. The question is not just whether a document exists, but where necessary information is retained and who can consult and update it.

## 2. Why retain intent and rationale?

### 2.1 Refinement requires new information and decisions

Initial intent may not include all necessary constraints or their scope. For example, while considering registration for a service, a team might discover a constraint that only people aged 18 or over may register under a hypothetical Law X. The team must investigate the constraint's origin and scope and reach agreement. See also [Information Boundary and Adoption Gates](../../document_engineering/04_information_boundary_and_gates.md) for the adoption of new information.

### 2.2 Behavior alone cannot uniquely recover its rationale

The behavior “reject registration by users under 18” could follow from a law, an internal policy, or a temporary technical constraint. If implementation and tests retain only the behavior, they cannot uniquely establish which rationale was adopted. When the law changes, the team lacks a clue needed to decide whether to change the restriction.

Rationale may also be recorded in code comments, issues, ADRs, or history, and these sources or stakeholders' knowledge can sometimes help recover it. Recovery is difficult if the record has been lost. ISE's [Reverse](../reverse/README.md) gathers clues from existing artifacts and operations; it does not assume that the original intent can always be recovered completely.

### 2.3 Implementation verification and fitness for purpose

Tests and types help check mechanically whether an implementation satisfies expressed conditions. Judging whether those conditions suit the purpose and actual constraints also requires their origin and stakeholder judgment. Test examples and results can inform that discussion, but cannot by themselves guarantee context that was never recorded.

## 3. Retaining and maintaining documentation

A stale document that conflicts with implementation or current agreement can mislead readers. Duplicating detailed behavior in both code and documentation also makes missed updates more likely. These criticisms are valid, and merely creating a document does not resolve them.

ISE brings intent, the origins of constraints, rationale, important alternatives, and trade-offs needed for change and agreement into shared, maintainable documentation. Rationale can also be recorded in ADRs, issues, or code comments, but scattered records can make the currently adopted decisions and their relationships hard to find. Documentation serves as a synchronization artifact that references those records as needed and provides a path to current intent. Documentation here is not limited to prose: it can include structured records and diagrams that people or tools can consult and update, without requiring a single fixed format or location.

Maintenance includes at least the following:

- Link relevant code, tests, and supporting issues or ADRs.
- Assign responsibility for checking affected intent, constraints, implementation, and verification during changes, and for updating records as needed.
- Review documentation against implementation, explicitly recording unresolved questions and temporary inconsistencies.
- Limit duplication of details adequately expressed and verified in implementation, and prioritize context needed for later decisions.

Synchronization is not automatic and maintenance has a cost. Choose what to record and how according to the impact of changes, the difficulty of recovery, and the cost of recording and maintenance. The reasonable scope differs between an individual prototype and a long-lived system. Choosing not to record something is also possible when the risks of future recovery or renewed decision-making are understood and accepted. See [Document Drift and Intent Decay](01_document_drift_and_intent_decay.md).

## 4. Combining records with machine-verifiable representations

What information to retain, how to represent it, and what can be checked mechanically are separate questions. Natural language can describe behavior and constraints, while structured or formal representations can also associate goals and rationale. Visual representations such as diagrams can support understanding. These forms overlap and complement one another as needed.

- **Records of intent and rationale** share purpose, the origins of constraints, reasoning, and trade-offs, supporting change decisions and assessment of fitness for purpose.
- **Tests, types, schemas, contracts, and formal specifications** help check an implementation against expressed behavior and constraints. What they can verify depends on their definitions and execution environment.
- **BDD** is a practice for sharing behavior among stakeholders through concrete examples. Executable scenarios can check an implementation against those examples, but do not necessarily cover every intention or condition.

The same applies when AI generates or changes code: make rationale accessible and mechanically check conditions that can be verified. Because passing tests show conformance to stated conditions rather than automatically guaranteeing alignment with intent or synchronization, both must be maintained together.

## 5. Background and Theoretical Foundations

Separating verification within defined bounds from validation in the real world—and retaining the rationale behind decisions under uncertainty—is well established across engineering research and standards in other fields (for the limits of formal guarantees, see [Determinacy, Indeterminacy, and the Difficulty of Transformation and Synchronization](03_determinacy_indeterminacy_and_synchronization.md)).

### 5.1 Foundational Research in Engineering and Design Science

- **Problem formation and design science**: Martin Dzbor’s [Knowledge-intensive design support](https://kmi.open.ac.uk/publications/pdf/kmi-99-10.pdf) (1999, Section 2.1) describes problem formalization as transforming an initially uncertain situation into formally soluble problems. Michael Polanyi's concept of *tacit knowledge* highlights that people know more than they can explicitly articulate, and Herbert A. Simon (*The Sciences of the Artificial*) argued that under bounded rationality, designers seek *satisficing* rather than optimal solutions. Rittel and Webber (1973) characterized *wicked problems* as problems whose formulation evolves through solving them, and Dorst and Cross (2001) empirically showed that design proceeds through the *co-evolution of problem and solution spaces*.
- **Systems engineering**: The [NASA Systems Engineering Handbook](https://www.nasa.gov/reference/systems-engineering-handbook/) (Chapter 4, System Design Processes) warns against relying solely on initial requirements, calling instead for an iterative, recursive process with stakeholder feedback loops and recorded design rationale for future evaluation.
- **Reliability and safety engineering**: Engineering distinguishes between *aleatory uncertainty* (inherent variability) and *epistemic uncertainty* (incomplete knowledge), as well as between *verification* (meeting defined specifications) and *validation* (fitness for purpose in the real world). Assurance cases structure claims, arguments, evidence, and assumptions within an explicit scope.

### 5.2 Refinement and Validation in Other Disciplines

Turning rules or designs into something that can be applied and checked—and deciding how to handle interpretation, omitted cases, and structured evidence—is a shared challenge beyond software engineering:

- **Legal interpretation**: Statutes articulate standards for decisions, but applying them requires interpretation, with ongoing debate over the weight given to text, legislative intention, and statutory purpose (see [Stanford Encyclopedia of Philosophy, Legal Interpretation](https://plato.stanford.edu/entries/legal-interpretation/)).
- **Incomplete contracts**: Contracts cannot specify every future contingency in advance; research in this area examines who holds the right to decide when an omitted situation arises (see [Oliver Hart, Incomplete Contracts and Control](https://www.nobelprize.org/uploads/2018/06/hart-lecture.pdf)).
- **Safety cases**: A safety case presents a claim of safety for a particular application and environment as a structured argument supported by evidence, examining not only test results but also how evidence supports the claim and under which assumptions (see [UK Ministry of Defence safety case guidance](https://www.asems.mod.uk/guidance/posms/smp12) and [UK NPSA Claims, Arguments and Evidence](https://www.npsa.gov.uk/system/files/documents/npsa-concepts-and-their-applicationcae-concepts1.pdf)).
