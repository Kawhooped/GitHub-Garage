# SUPEROBJECT: Bits, Referents, and Higher-Level Consideration

**Status:** Exploratory research note — November 28, 2026  
**Purpose:** Invite technical criticism, experiments, and collaboration. This is a set of questions and hypotheses, not a claim that a new computing breakthrough has already been demonstrated.

## The central intuition

A small symbolic configuration can designate a much larger object.

A bit is an abstract binary information unit: one of two distinguishable values. Hardware physically realizes and manipulates those values through circuits, storage elements, and other mechanisms. The bit is not itself a transistor or a particular ON/OFF switch.

The important opportunity is to separate:

- **Physical state:** what the hardware is doing.
- **Symbolic configuration:** the ordered or structured pattern the system reads.
- **Referent:** the object, method, body of evidence, conclusion, or operation designated by that pattern.
- **Runtime/interpretation:** the rules that resolve the reference and decide what to do with the object.

A selector does not need to contain the object it selects. A short address can designate a book, a research corpus, a complex conclusion, or an executable tool, provided the larger system has a mapping and access to that object.

## Eight bits: two different ways to use the same pattern

Eight bits provide 256 possible binary patterns (2^8).

There are two distinct interpretations worth keeping separate:

1. **Binary address / key:** Treat the entire eight-bit pattern as one value from 0 to 255. A lookup table can map each value to one referent. For example, 00000101 could designate a particular research conclusion. The eight-bit key selects one entry; it does not contain the conclusion.
2. **Bitmask / independent switches:** Treat each position as its own ON/OFF flag. Each position can activate a different referent or property. Multiple active positions select a combination. Eight independent flags also have 256 possible patterns, but the meaning is compositional rather than a single lookup key.

These are not interchangeable. The design must state which interpretation is being used. A one-hot pattern (exactly one position ON) can select one of eight slots. A general eight-bit address can select one of 256 entries. One isolated bit can distinguish only two alternatives in a given mapping.

The selector's size limits the number of distinct choices available in that address space. The selected referent's complexity is not limited to the selector's size: the referent can be arbitrarily rich relative to the key, because it is stored or otherwise available elsewhere.

## Higher-level objects

A body of understanding could be stored as an inspectable object containing, for example:

- source observations and citations;
- claims, arguments, and counterarguments;
- assumptions and uncertainty;
- relationships among claims;
- a derived conclusion;
- provenance and revision history.

That body, or a particular conclusion produced from it, could receive its own stable identity. Another process could refer to it as one unit, retrieve its details when needed, compare it with other objects, and produce a new object.

This suggests a possible progression:

**evidence objects → reasoning operation → conclusion object → comparison with other conclusion objects → new consideration**

The key idea is not merely storing text more compactly. It is making bodies of information and their results independently addressable, inspectable, composable, and usable by further computation.

## The predictive-machine hypothesis

A system could examine a current situation and a collection of available objects, then select which objects or operations should be activated next. The selected objects could be combined into a new consideration, which produces another object.

In abstract form:

**current context → evaluate candidate objects → select/activate → combine or execute → produce a new object → evaluate again**

This is a research direction, not yet a demonstrated predictive capability. The hard problem is the evaluator: how does it decide what is relevant, what follows, what is missing, and when a conclusion is trustworthy? It needs evidence, provenance, uncertainty, tests, and ways to challenge or revise results. A reference alone does not make its referent true.

## Questions for investigation

1. What should a computational object minimally contain: payload, identity, type, references, executable operations, provenance, and validation?
2. When should a configuration be treated as a single address, a set of independent flags, or a structured program?
3. How should references remain stable as objects are revised, moved, merged, or deleted?
4. How can a system combine large referents without losing their provenance or important internal distinctions?
5. What mechanisms can select the next objects or operations, and how can their decisions be evaluated?
6. What is the smallest useful experiment that demonstrates a real object being selected, inspected, composed with another object, and used to produce a verifiable result?

## Invitation

We invite researchers, engineers, builders, and curious people to critique these distinctions, identify existing work, propose better models, and build small reproducible experiments. In particular, we want to learn where this idea overlaps with addressing, symbolic references, databases, programming languages, knowledge representation, neural computation, and predictive systems—and where a genuinely new capability might emerge.

**The proposal is open. The claims are deliberately testable. Contributions should distinguish established facts, working implementations, hypotheses, and speculation.**
