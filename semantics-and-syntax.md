# Colloquium: Proto-Language, Semantics, Symbol and Syntax

**Project:** Computational Philosophy  
**Status:** Working Notes / Colloquium  
**Date:** 2026-08-29

---

## 1. Context

This colloquium continues the construction of the minimal computational universe.

The previously established working model contains:

- Universe;
- Resources;
- States of resources;
- Information as the state of the Universe;
- Transitions between states;
- Computation as a chain of transitions;
- Demiurge as an external initiator and selector;
- Goal;
- Program / Computational Object;
- Proto-evaluation through resources and transitions.

The present discussion introduces the first approximation to the notion of **language**.

At this stage we intentionally do **not** study programming languages in their usual concrete form.

We introduce only a **Proto-Language**.

The detailed theory of programming languages, comparative analysis of existing languages, and the theory of algorithms remain separate future layers of the research.

---

## 2. Methodological Position

The Proto-Language must arise from concepts already available in the minimal computational universe.

We therefore do not initially introduce:

- alphabets;
- grammars;
- types;
- expressions;
- functions;
- instructions;
- variables;
- control structures;
- programming paradigms.

These concepts may be introduced later only when the development of the theory makes them necessary.

The purpose of the present stage is to determine what must exist **before** any of these notions can exist.

---

## 3. Resource and State

The Universe consists of resources and their distinguishable states.

Let

$$
R \in U
$$

be a resource and

$$
S(R)
$$

its state.

At this level a resource and its state possess no intrinsic computational meaning merely by virtue of their existence.

They are distinguishable within the Universe, but distinguishability alone does not yet constitute semantics.

Thus:

$$
\text{State} \neq \text{Meaning}.
$$

This distinction becomes essential when language is introduced.

---

## 4. Semantics

Semantics cannot be derived merely from the material existence of a resource in the current model.

Meaning arises in the relation between the Universe and the **Demiurge**.

The Demiurge interprets resources and their states as having meaning.

Schematically:

$$
D \longleftrightarrow (R,S(R)).
$$

We may provisionally denote such an interpretation by

$$
M_D(R,S),
$$

where \(M\) denotes meaning relative to the Demiurge \(D\).

This notation does **not** introduce Meaning as another material entity of the Universe.

It only records the semantic relation.

---

## 5. The Boundary of the Theory

A fundamental philosophical question immediately appears:

> How can an idea or meaning become materially represented?

The present theory deliberately does not attempt to answer this question.

The philosophical nature of the relation between:

- meaning;
- idea;
- sign;
- matter;
- consciousness;
- interpretation

is outside the scope of the current research.

Just as the internal nature and origin of the Demiurge are not investigated, the metaphysical mechanism by which meaning becomes material representation is also not investigated.

For the purposes of Computational Philosophy we accept only the observable consequence:

> **The Demiurge can materially represent meaning through resources and states of the Universe.**

Everything beyond this statement is delegated to philosophy and other relevant disciplines.

---

## 6. Symbol

The first material manifestation of meaning required by the theory is the **Symbol**.

A resource is not intrinsically a symbol.

Likewise, a state of a resource is not intrinsically a symbol.

A resource or its state **becomes a symbol when it is used as a material representation of meaning**.

Therefore:

$$
\text{Resource} \neq \text{Symbol}.
$$

Rather, provisionally:

$$
\boxed{
\text{Symbol}
=
\text{Resource State in a semantic role}
}
$$

or, more generally,

$$
(R,S)
\leftrightarrow_D
M.
$$

The symbol is therefore not a new substance added to the Universe.

Its material side already exists as a resource and its state.

What is new is the semantic role established through the relation with the Demiurge.

---

## 7. Symbol as Proto-Syntax

A single symbol is not yet syntax in the usual linguistic or formal sense.

Nevertheless, the symbol may be regarded as **Proto-Syntax**.

It is the minimal material unit from which syntax may subsequently emerge.

Conceptually:

$$
\text{Meaning}
\xrightarrow{\text{Demiurge}}
\text{Symbol}
\rightarrow
\text{Proto-Syntax}.
$$

The term *Proto-Syntax* is used here deliberately.

At this level we do not yet require:

- grammar;
- composition rules;
- well-formed expressions;
- parsing;
- formal languages.

We require only the possibility that meaning can have a distinguishable material representation inside the Universe.

The Symbol provides that possibility.

---

## 8. From Symbol to Syntax

When multiple symbols exist, relations between them become possible.

Schematically:

$$
s_1,\;s_2,\;\ldots,\;s_n.
$$

Their material organization may itself carry meaning.

At some later stage it may become necessary to distinguish

$$
\text{possible combinations}
$$

from

$$
\text{admissible combinations}.
$$

At that point a stronger notion of **Syntax** will emerge.

A provisional development is therefore:

$$
\boxed{
\text{Symbol}
\rightarrow
\text{Relations of Symbols}
\rightarrow
\text{Syntax}
}
$$

The exact point at which Proto-Syntax becomes Syntax remains open.

---

## 9. Materiality of Syntax

An important consequence follows immediately.

If symbols are represented by resources and their states, then syntax itself is material within the accepted Universe.

Thus syntax does not exist outside the computational universe as an abstract entity for the purposes of the current model.

Its realization exists as resources.

Therefore:

$$
\boxed{
\text{Syntax}
\subseteq
\text{material organization of } U
}
$$

in the broad conceptual sense of the present theory.

Examples in later concrete computational systems may include:

- states of memory;
- marks on paper;
- holes in punched cards;
- electrical states;
- magnetic states;
- mechanical positions;
- sequences of bytes.

These examples are illustrations only and are not part of the fundamental definition.

---

## 10. Semantics and Syntax

The current model therefore exposes two different aspects.

### Semantics

Meaning arises through the relation between the Demiurge and the Universe.

### Syntax

Syntax is the material representation and organization of that meaning through resources and their states inside the Universe.

Schematically:

$$
\boxed{
\text{Meaning}
\xrightarrow{\text{Demiurge}}
\text{Material Symbol}
\rightarrow
\text{Syntax}
}
$$

or, viewed from the two sides of the boundary:

$$
\boxed{
\text{Semantic relation}
\longleftrightarrow
\text{Material representation in } U
}
$$

The philosophical nature of this correspondence is explicitly outside the scope of the theory.

The theory studies its computational consequences.

---

## 11. Proto-Language

We can now introduce a first working approximation of **Proto-Language**.

A Proto-Language does not yet require grammar or conventional programming-language constructs.

It requires at minimum:

1. distinguishable resources and states;
2. semantic interpretation associated with the Demiurge;
3. material symbols representing meaning;
4. relations or possible organization among those symbols.

A provisional definition is:

> **Proto-Language is a system in which meanings can be materially represented by symbols realized through resources and states of the Universe.**

A somewhat stronger future formulation may include relations among symbols:

> **Proto-Language is a system of semantic relations materially represented through resources, their states, and relations among their symbolic representations.**

Neither formulation is considered final.

---

## 12. Proto-Language and Computation

The introduction of Proto-Language gives computation two distinguishable aspects.

The first is the already established material chain of state transitions:

$$
S_0
\rightarrow
S_1
\rightarrow
\cdots
\rightarrow
S_n.
$$

The second is the semantic interpretation of some resources and states participating in those transitions.

Thus the same material computation may simultaneously be considered:

- as a transformation of resource states;
- as a transformation carrying or realizing meaning.

This distinction is fundamental for the future theory of programs and programming languages.

It also explains why identical material structures may play different computational roles under different semantic interpretations.

A sequence of states may represent:

- data;
- an instruction;
- a program;
- an address;
- a number;
- a description of another program;

depending upon the semantic relation in which it participates.

These categories are not yet fundamental properties of the resource itself.

They are roles arising within a computational and semantic context.

---

## 13. Syntax Is Itself a Resource

A particularly important consequence of the present construction is:

> **The material representation of language is itself part of the resource structure of the Universe.**

Therefore symbols and syntax can themselves:

- consume resources;
- occupy states;
- undergo transitions;
- be copied;
- be transformed;
- be produced by computation;
- become input to subsequent computation.

Thus language is not merely an external description *of* computation.

Once materially represented, language itself becomes something upon which computation can operate.

Schematically:

$$
\text{Meaning}
\rightarrow
\text{Symbolic Resource}
\rightarrow
\text{Computation}
\rightarrow
\text{New Symbolic Resource}
\rightarrow
\cdots
$$

This connects Proto-Language directly to the previously established chain of computational transitions.

---

## 14. Connection to Proto-Evaluation

Previously, the material trace of a Program was provisionally represented as

$$
E(P)=(R,C),
$$

where:

- \(R\) represents resources involved or consumed;
- \(C\) represents state transitions / proto-cycles.

Since symbols and syntax are materially represented by resources, language itself participates in this proto-evaluation.

Creating, storing, reading, copying, interpreting, and transforming syntax necessarily involves \(R\) and \(C\).

Therefore different material realizations of language may eventually be compared through the same resource-transition framework used for programs.

No such comparison is introduced yet.

The present result is only that **language is not free with respect to the computational Universe**.

Its material existence has a resource and transition trace.

---

## 15. Relation to Program and Computational Object

The exact relation among:

- Proto-Language;
- Program;
- Computational Object

remains open.

The current working hypothesis is that Program and Computational Object may be closely related or potentially different names for the same underlying construction.

This distinction must not be introduced artificially.

If later theory reveals that the two concepts perform identical roles, the principle of minimality should eliminate the unnecessary distinction.

Proto-Language provides a new instrument for investigating this question because a Program can now be studied simultaneously as:

- a material organization of resources and transitions;
- a symbolic construction;
- a carrier of semantics.

---

## 16. Future Connection to Programming Languages

The present Proto-Language is **not yet a theory of programming languages**.

Concrete language concepts will be introduced incrementally only when required.

Possible future notions include:

$$
\text{Symbol}
\rightarrow
\text{Composition}
\rightarrow
\text{Syntax}
\rightarrow
\text{Grammar}
\rightarrow
\text{Expression}
\rightarrow
\text{Program Representation}
\rightarrow
\ldots
$$

The order above is illustrative and is not yet asserted as part of the theory.

The detailed investigation of programming languages remains a future layer.

---

## 17. Bottom-Up and Top-Down Research

The project currently has at least two complementary directions.

### Bottom-Up

Construction from the minimal computational Universe:

$$
\text{Resource}
\rightarrow
\text{State}
\rightarrow
\text{Transition}
\rightarrow
\text{Computation}
\rightarrow
\text{Program / Computational Object}
\rightarrow
\text{Proto-Language}.
$$

This direction attempts to introduce concepts only when logically required.

### Top-Down

Comparative study of existing computational systems and programming languages.

Concrete languages and paradigms may reveal distinctions that the bottom-up theory must eventually explain.

However:

> **Observations from existing programming languages must not automatically become axioms of the foundational theory.**

They serve as empirical and conceptual tests for it.

The two directions are expected to meet gradually as more specific notions are introduced.

---

## 18. Algorithms

The concept of **Algorithm** is intentionally not yet introduced as fundamental.

Its relation to:

- Computation;
- Program;
- Computational Object;
- Proto-Language;
- resources;
- goals

remains to be investigated.

One possible future question is whether an Algorithm represents a class or rule of computations independent of particular resource realizations.

No commitment to this interpretation is made at the present stage.

---

## 19. Future Bookmark: Program as Proof and Readability

A separate future research direction is recorded here without development.

When the project reaches the notions of:

- Program as Proof;
- readability;
- naming;
- domain models;

the following working hypothesis should be revisited:

> **Names of computational objects should correspond to terms and concepts of the model represented by the program.**

This is potentially stronger than a conventional programming style recommendation.

If a Program acts as a representation or proof of some model transformation, then naming may participate in preserving the semantic correspondence:

$$
\text{Model Concept}
\longleftrightarrow
\text{Computational Object}
\longleftrightarrow
\text{Name}.
$$

Under this interpretation, poor naming may represent not merely reduced readability but a loss of semantic correspondence between model and program.

This topic is deliberately postponed.

---

## 20. Current Working Construction

The current conceptual development may provisionally be summarized by two related chains.

The material/computational chain:

$$
\boxed{
\text{Resource}
\rightarrow
\text{State}
\rightarrow
\text{Transition}
\rightarrow
\text{Computation}
\rightarrow
\text{Program / Computational Object}
}
$$

The semantic/symbolic chain:

$$
\boxed{
\text{Meaning}
\xrightarrow{\text{Demiurge}}
\text{Symbol}
\rightarrow
\text{Proto-Syntax}
\rightarrow
\text{Proto-Language}
}
$$

These chains are conceptually related but are not yet asserted to form a formal dependency graph.

Their exact point of intersection remains part of the investigation.

---

## 21. Open Questions

The present colloquium leaves several questions deliberately unresolved.

### Symbol

Is a Symbol best defined as

$$
\text{Resource in a semantic role}
$$

or more specifically as

$$
\text{Resource State in a semantic role}?
$$

### Syntax

At what point does a collection of symbols become Syntax?

Does Syntax require rules of admissible composition, or is material symbolic organization already sufficient?

### Semantics

Should semantics remain entirely a relation involving the Demiurge, or does materialized semantics become a characteristic of a resource inside the Universe?

### Proto-Language

What is the minimum structure necessary before the term Language becomes justified?

### Program

Does a Program require Proto-Language?

Or can a computation/program exist without symbolic representation and only later acquire one?

### Computational Object

Are Program and Computational Object distinct concepts?

Or will they collapse into a single notion under the principle of minimality?

### Materiality

What precisely does it mean for syntax to be material when the theory intentionally leaves the ultimate nature of Resource outside its scope?

---

## 22. Current Status

The principal result of this colloquium is not a completed definition of Language.

It is the identification of a possible minimal bridge between semantics and the computational Universe:

$$
\boxed{
\text{Meaning}
\xrightarrow{\text{Demiurge}}
\text{Symbol}
}
$$

where the Symbol has a material realization through resources and their states.

From Symbol, the notions of Proto-Syntax and Proto-Language become available for further development.

The philosophical nature of the transition from meaning to material representation is explicitly outside the scope of Computational Philosophy.

The theory accepts the relation and investigates its computational consequences.

---

**Working Colloquium — Computational Philosophy — 2026-08-29**