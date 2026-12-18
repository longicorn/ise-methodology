# Determinacy, Indeterminacy, and the Difficulty of Transformation and Synchronization

Engineering is commonly defined as the practice of applying mathematics, physics, and other natural sciences—alongside experience—to design and build useful artifacts and systems. Building on this view, ISE (Intent-Synchronizing Engineering) frames engineering activity as **transformation that scopes work and increases determinacy while evaluating validity from indeterminate information**, combined with **synchronization that maintains valid relationships among changing Environment, Intent, and Reality over time**.

Earlier explanations occasionally referred to these properties as "nondeterminism" and "determinism." Because those terms carry distinct meanings in philosophy and computability theory, ISE redefines them as **Determinacy** and **Indeterminacy** to avoid confusion and to clarify why transformation and synchronization are inherently difficult in engineering.

## 1. Determinacy and Indeterminacy

### 1.1 Definitions and Difference from Computational Determinism

ISE characterizes how firmly the meaning and behavior of information or specifications are settled using two concepts:

- **Determinacy**: The property that the meaning or behavior prescribed by information is uniquely determined within a defined scope and abstraction level, independent of who interprets it or when it is interpreted.
- **Indeterminacy**: The property that the meaning or behavior prescribed by information is not uniquely determined. This includes not only states where multiple interpretations or realizations are permissible, but also states where the permissible range or criteria for judgment have not yet been formed.

> Note: The terms "Determinacy" and "Indeterminacy" defined here are specific to ISE's conceptual framework. Because other fields—such as computability theory, quantum mechanics, economics, and design theory—use the same words with different meanings, they should not be conflated with or applied directly as general technical terms outside ISE.

Determinacy is also relative to **what is being evaluated**—whether it is the meaning of a specification, the set of permissible behaviors, or an individual implementation's behavior. For example, in a specification stating "take an integer and return an integer greater than the input," the meaning of the specification and the set of permissible behaviors are determinate, whereas an individual implementation's behavior (such as returning `n + 1` versus `n + 2`) is intentionally left open. Thus, a specification having determinate meaning is distinct from fixing a single concrete implementation behavior.

Determinacy and indeterminacy in this sense differ from **determinism and nondeterminism** in computability theory or runtime execution.

For example, even a probabilistic algorithm or a program using random numbers has **determinate** rules of operation if its behavioral rules, probability distributions, and state transitions are uniquely defined in its specification or code. Whether individual runtime outputs are deterministic is separate from whether the specification's meaning is indeterminate.

Conversely, computational nondeterminism formally defines multiple transitions or computation paths, whereas human intent and early requirements often lack even a defined set of permissible options or decision criteria.

### 1.2 Difference from Information Volume and Representation Form

The determinacy of information is orthogonal to its volume and its form of representation (natural language versus formal language). A large specification written in natural language may still allow multiple interpretations, while a concise statement may uniquely fix the target behavior. Likewise, natural language can be unambiguous in meaning, and formal specifications can lack necessary assumptions or context.

### 1.3 Properties to Distinguish from Determinacy

When evaluating engineering artifacts, determinacy must be distinguished from the following properties:

| Property | What it evaluates |
|---|---|
| **Determinacy** | Whether meaning or behavior is uniquely determined |
| **Completeness** | Whether the necessary information for the target scope is present |
| **Validity** | Whether it is fit for the original intent and purpose |
| **Feasibility** | Whether it can be realized under the current environment and constraints |
| **Robustness** | Whether validity and feasibility hold under environmental changes |

A specification can be completely determinate yet infeasible, or unambiguous in meaning yet invalid relative to the original intent.

## 2. Information Transformation and Progressive Scoping

### 2.1 Permissible Behavior Sets and Stepwise Scoping

If we conceptually denote the set of behaviors permitted by a piece of information $I$ as $B(I)$, then within a defined scope and observation level, $|B(I)| = 1$ means the behavior is uniquely determined (Determinate), whereas $|B(I)| > 1$ means the information alone cannot uniquely determine the behavior (Indeterminate). When intent is still unformed, the boundary of $B(I)$ itself may not yet be definable.

In addition, conflicting constraints within a specification can leave no permissible behavior at all, and environmental changes can render a specification unrealizable even when the specification itself has not changed.

Engineering activity narrows the range of permissible behaviors stepwise through decisions and additional information:

```text
Intent ─(Refinement / Decision)→ Requirements ─(Refinement / Decision)→ Specification ─(Refinement / Decision)→ Design ─(Realization)→ Artifact
```

Crucially, complete determinacy ($|B(I)| = 1$) does not need to be achieved at every stage. Rather than jumping directly from indeterminate to determinate, most engineering steps transform **indeterminate information into scoped, still-indeterminate information**, deferring appropriate decisions to subsequent stages while progressively increasing determinacy.

### 2.2 Abstraction Level and Degrees of Freedom

Leaving implementation freedom in a specification is not the same as leaving its meaning unclear. Consider specifying a cloud server at different levels of abstraction:

- Use a specific instance type.
- Satisfy specific CPU and memory capacities.
- Satisfy specific processing throughput.
- Complete a required business task within a given time.

Which abstraction level is appropriate depends on the original intent and constraints. Leaving implementation choices open at a lower observation level can improve resilience to environmental change, whereas in other cases using a specific hardware type or method is itself part of the intent.

### 2.3 Four Core Activities in Engineering

To break down the work of increasing determinacy from indeterminate information and maintaining valid artifacts, ISE separates four distinct activities:

- **Transformation**: Converting determinately defined information into another representation using established rules or tools (transformation in the narrow sense).
- **Refinement**: Narrowing down permissible designs and behaviors within defined constraints.
- **Decision**: Resolving open matters that existing information leaves undecided—through dialogue, prototypes, trade-offs, and co-evolution of problem and solution—to establish conditions.
- **Verification and validation**: Verifying that an artifact satisfies defined conditions, using mechanical checks where feasible, and continually assessing whether those conditions and the artifact are fit for purpose in their real environment, using assumptions, evidence, assurance cases, and other means.

Importantly, **increasing determinacy is different from increasing determinacy in the right direction**. Even if a team refines information through mistaken decisions, it can still produce an artifact whose behavior is completely determinate. Each stage must continually assess whether the scope of work is appropriate, whether added decisions are valid for the original intent, and whether the freedom left to downstream stages is appropriate. Moreover, whether an activity requires recording rationale and explicit evaluation depends not on whether a human or an AI performs it, but on whether it involves **decisions that narrow options and degrees of freedom**.

In particular, engineering activity requires distinguishing three distinct problems:

1. Refining information within a defined scope.
2. Appropriately defining the target scope itself.
3. Re-evaluating the validity of that scope over time.

When a scope is properly bounded, work within it can often be delegated to AI or automated tools. However, correct execution within a scope does not guarantee that the scope boundary itself was chosen appropriately; scoping work is itself an engineering decision made under indeterminate and incomplete information.

## 3. Time, Environmental Change, and the Difficulty of Synchronization

### 3.1 Temporal Change in Environment ⇄ Intent ⇄ Reality

ISE assumes that Environment, Intent, and Reality interact and change over time (see [Overview of the Three Frameworks](../../overview.md)).

```text
Environment ⇄ Intent ⇄ Reality
```

Even if a specification or design is determinate and valid when created, its assumptions and scope can shift over time. For instance, a server specification naming a specific cloud instance type might remain unambiguous ten years later (its semantic determinacy holds), yet if that instance type has been retired, the same artifact can no longer be built.

In such situations, at least the following distinct issues must be separated:

- The meaning of the specification changed.
- The meaning did not change, but feasibility changed.
- The assumptions or target scope behind the specification changed.
- The original intent changed.
- The original intent did not change, but the appropriate way to realize it changed.

Moreover, the Environment when a transformation activity (Lane) begins may differ from the Environment when it finishes, and upstream assumptions may shift while downstream work is underway. A decision that later becomes invalid was not necessarily wrong at the time it was made.

### 3.2 Two Difficulties and the Absence of an Inverse Function

Engineering activity therefore faces at least two fundamental difficulties:

- **Difficulty of transformation**: Refining indeterminate and incomplete information while scoping work and evaluating validity.
- **Difficulty of synchronization**: Maintaining valid relationships among Environment, Intent, and Reality as they change over time.

Furthermore, because different intents can correspond to the same request or the same artifact, no **inverse function** uniquely recovers the original intent or rationale from artifacts and behavior alone. Inferring intent backward from artifacts risks introducing plausible-sounding but ungrounded assumptions (what [Information Boundary and Adoption Gates](../../document_engineering/04_information_boundary_and_gates.md) classifies as "pseudo-reversibility"). Across all engineering disciplines, no general guaranteed method exists for deriving fit-for-purpose artifacts from unformed intent. This is precisely why intent and decision rationale must be recorded during transformation and continuously synchronized (see [Recording Intent and Using Machine-Verifiable Representations](04_intent_rationale_and_machine_verification.md)).

## 4. Limits of Formal Guarantees and Connection to the Lane Model

### 4.1 Scope of Guarantees in Formal Methods and Mechanical Verification

Mathematical and mechanical guarantees—such as formal methods, refinement, and automated verification—are powerful within **closed, defined bounds where states, constraints, and criteria of correctness are determinate and formally specified**.

However, those proofs and checks do not automatically guarantee that:

- The scope of the model is appropriate.
- The model accurately represents reality.
- The formalized properties accurately represent the original intent.
- Each step from intent to requirements and specifications is valid.
- The assumptions underlying the proof will continue to hold over time.

Even in mathematics, proving a formalized proposition in a proof assistant (such as Lean) is distinct from whether that proposition faithfully captures the mathematician's original idea or informal statement. Because formal verification of the final artifact alone cannot guarantee the validity of prior transformations, ISE separates verification within closed bounds from validation in the real world and combines both.

### 4.2 Significance in the Lane Model

The structure of the [Lane Model](../../lane-model/01_philosophy_and_concepts.md)—the conceptual layer capturing ISE's synchronization and transformation flows through Nodes, Lanes, Gates, Routes, Forward, Reverse, and Assessment—is rooted in the properties organized in this document:

- **Separating Nodes (states, artifacts, intermediate goals) from Lanes (transformation activities)**: Rather than resolving all indeterminacy at once, work scopes target Nodes and refines or transforms information stepwise along Lanes. A sequence of transformations selected for a purpose forms a Route.
- **Validity judgment at explicit Gates**: Explicit Gates evaluate whether to proceed to downstream Lanes under indeterminate and incomplete information, or whether to re-synchronize due to shifting assumptions or environment. Passing a Gate does not guarantee that a decision will remain valid indefinitely.
- **Forward / Reverse / Assessment**: Combining forward transformation with Reverse (gathering clues from existing Reality) and Assessment (evaluating drift and change) keeps Environment, Intent, and Reality synchronized.

## 5. Related Academic Background

The perspective on indeterminacy, problem formation, transformation, and synchronization presented here shares concerns with related research in design science and requirements engineering:

- **Indeterminacy of design problems**: Richard Buchanan (1992, *Wicked Problems in Design Thinking*) argued that design problems are fundamentally indeterminate and are defined through progressive concretization of problem and solution.
- **Formalization from uncertain situations**: Martin Dzbor (1999, [Knowledge-intensive design support](https://kmi.open.ac.uk/publications/pdf/kmi-99-10.pdf)) examines problem formalization as transforming an initially uncertain situation into formally soluble problems.
- **Related concepts in requirements engineering and formal methods**: Partial models in requirements engineering, refinement and operationalization in goal-oriented requirements engineering, behavioral and observational equivalence in formal methods, and semantic determinacy and underdetermination in philosophy of language and programming language theory each address related aspects within rigorous contexts. ISE draws on these insights while framing engineering around determinacy of meaning and behavior and synchronization under temporal change.
