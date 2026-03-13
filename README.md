# ml_recipe
THE RECIPE FOR ML ALGORITHMS


**Author:** Olejar Damir  
**Originally written:** Jul 13, 2025

---

## Overview

A long time ago, I had an interview with a company in Markham, in the Greater Toronto Region. At the time, I was still junior, and I remember being impressed by stories about someone having created hundreds of machine learning algorithms.

That memory led me to a simpler question:

> What is the most basic recipe that any machine learning algorithm must satisfy?

This document proposes a generalized answer.

The core idea is that any valid machine learning algorithm must satisfy a small mandatory checklist. From there, the same logic can be stretched, reinterpreted, and generalized into broader refinement frameworks. With modern LLMs, it is even possible to reinterpret strange or nonstandard processes as machine-learning-like systems, provided the mandatory ingredients are present.

---

## Table of Contents

- [Overview](#overview)
- [Machine Learning Algorithm: Mandatory Checklist](#machine-learning-algorithm-mandatory-checklist)
- [Validation Test](#validation-test)
- [An Absurd Example from *War and Peace*](#an-absurd-example-from-war-and-peace)
  - [What It Learns](#what-it-learns)
  - [What It Predicts](#what-it-predicts)
- [Why This Can Be Generalized](#why-this-can-be-generalized)
- [Industries That Can Benefit](#industries-that-can-benefit)
- [Mapping the Example to the ML Checklist](#mapping-the-example-to-the-ml-checklist)
- [Book-Specific Pseudocode Structure](#book-specific-pseudocode-structure)
- [Generalized Data-Driven Refinement Framework](#generalized-data-driven-refinement-framework)
- [Generic Workflow](#generic-workflow)
- [Conclusion](#conclusion)

---

# Machine Learning Algorithm: Mandatory Checklist

A system counts as machine learning only if all of the following are present.

## 1. Defined Input Space

**Key question:** What raw data does the system process?

Examples:

- vectors
- images
- text
- sensor readings
- state representations

**Requirement:**  
A machine learning system must have an explicit input specification.

---

## 2. Defined Output Space

**Key question:** What predictions or actions does it produce?

Examples:

- class labels
- regression values
- probabilities
- control signals

**Requirement:**  
A machine learning system must have an explicit output specification.

---

## 3. Parametrized Prediction

**Key question:** How does it transform inputs into outputs?

Examples:

- weights in linear regression
- stored data in k-nearest neighbors
- Q-table in reinforcement learning

**Requirement:**  
A machine learning system must use adjustable parameters, usually denoted by \(\theta\).

---

## 4. Performance Objective

**Key question:** How does it measure success or failure?

Examples:

- mean squared error
- cross-entropy loss
- reward signal
- cost function

**Requirement:**  
A machine learning system must quantify prediction quality.

---

## 5. Learning Rule

**Key question:** How does it improve over time?

Examples:

- gradient descent
- Bellman updates in reinforcement learning
- data storage in k-nearest neighbors

**Requirement:**  
A machine learning system must update \(\theta\) so that future performance improves.

---

# Validation Test

An algorithm is **not** machine learning if it fails even one of the required conditions above.

## Not ML: No Inputs or Outputs

Example:

- random number generator

---

## Not ML: No Parameters

Example:

- hard-coded calculator  
  \(f(x) = x + 3\)

---

## Not ML: No Performance Measure

Example:

- system that always outputs `1` regardless of input

---

## Not ML: No Learning Rule

Example:

- static model \(frozen_\theta(x)\) that never updates

---

## Important Note

This generalized checklist is intentionally minimal.

In practice, many refinements may be required to make a real system useful, stable, efficient, or safe. But from a generalized perspective, these five conditions form the minimum recipe.

---

# An Absurd Example from *War and Peace*

To stress-test the framework, consider a strange example based on *War and Peace*.

Suppose we define an “algorithm” whose goal is to predict a spelling variant whose letters sum to a target numeric value such as **666**, and then iteratively refine the spelling until it hits that target.

At first glance this sounds absurd. But if the checklist is satisfied, it can still be described in machine-learning-like terms.

## What It Learns

It learns which character substitutions, insertions, or deletions move the current spelling’s numeric sum closer to the target.

In other words, it learns which local edits improve the candidate.

## What It Predicts

It predicts a modified name or phrase whose letter-to-number mapping exactly equals the desired total.

Example:

- `L’russe Besuhof`

---

# Why This Can Be Generalized

Yes, this can be generalized.

The generalized version is essentially a **domain-agnostic local-search or meta-optimization engine**.

Instead of being limited to strings or letter sums, the same pattern can be applied anywhere you have:

1. a candidate solution,
2. a way to generate nearby variations,
3. an objective function,
4. a rule for preferring better candidates.

That is the larger recipe.

---

# Industries That Can Benefit

This generalized refinement framework can be applied across many domains.

## Logistics and Supply Chain

- route planning
- vehicle routing
- warehouse slotting
- delivery scheduling

These benefit from local search under capacity and time constraints.

## Manufacturing and Industrial Engineering

- job-shop scheduling
- production-line balancing
- facility layout design

These use mutation-and-score loops to meet throughput, cost, or quality targets.

## Automotive and Aerospace

- control-system tuning
- flight trajectory refinement
- component design optimization

These often involve constrained iterative improvement.

## Semiconductor and Electronics

- circuit placement and routing
- PCB layout
- hardware-design verification

These rely heavily on discrete edits and constraint enforcement.

## Pharmaceuticals and Materials Science

- molecular design
- material design under property constraints

Useful when working with black-box evaluators and no gradient information.

## Energy and Utilities

- power-grid configuration
- load balancing
- unit-commitment scheduling

These can use iterative tuning over simulations.

## Finance and Trading

- hyperparameter optimization
- portfolio rebalancing
- stress testing via black-box simulations

## Telecommunications

- network-topology optimization
- capacity planning
- dynamic resource allocation

## Healthcare and Medical Planning

- treatment-plan refinement
- clinical-trial design
- equipment scheduling

## Software Development and DevOps

- automated code repair
- test-case prioritization
- configuration tuning

## Retail and E-commerce

- dynamic pricing
- inventory replenishment
- promotion optimization

## Defense and Security

- mission planning
- asset allocation
- wargaming scenario refinement

---

# Mapping the Example to the ML Checklist

Below is how the *War and Peace* example maps onto the five mandatory parts.

## Defined Input Space

Example source material:

> “Glancing through the army orders, Pierre found in one of them, in the lists of killed, wounded, and rewarded, the name of Nicholas Rostov, awarded a St. George’s Cross of the Fourth Class for courage shown in the Ostrovna affair…”

This provides the raw textual input.

---

## Defined Output Space

Example output:

> “‘What do you think of it, Prince?’ Dessalles ventured to ask.”

This serves as a concrete output structure.

---

## Parametrized Prediction

Example passage:

> “Then he wrote his own name in French, Comte Pierre Besouhoff, but the sum of the numbers did not come right. Then he changed the spelling, substituting a z for the s and adding de and the article le, still without obtaining the desired result. Then it occurred to him: if the answer to the question were contained in his name, his nationality would also be given in the answer. So he wrote L’russe Besuhof and adding up the numbers got 671. This was only five too much, and five was represented by e… by omitting the e, though incorrectly, Pierre got the answer he sought. L’russe Besuhof made 666.”

This acts as a parameterized prediction process over candidate spellings.

---

## Performance Objective

Example passage:

> “Moreover, by applying the same system to the words quarante-deux, which was the term allowed to the beast that ‘spoke great things and blasphemies,’ the same number 666 was obtained; from which it followed that the limit fixed for Napoleons power had come in the year 1812…”

This gives the objective: hit the target sum.

---

## Learning Rule

Example passage:

> “Then he changed the spelling… still without obtaining the desired result… by omitting the e… Pierre got the answer he sought. L’russe Besuhof made 666.”

and

> “He wrote the words L’Empereur Alexandre, La nation russe and added up their numbers, but the sums were either more or less than 666.”

This is the update rule: generate a modification, score it, keep improving until the target is reached.

---

# Book-Specific Pseudocode Structure

Below is the book-specific idea in structured pseudocode form.

## Defined Input Space

```text
FUNCTION LOAD_TEXT(filepath):
    OPEN file at filepath
    READ entire contents INTO text
    RETURN text

FUNCTION EXTRACT_AWARDED_NAME(text):
    orders ← SPLIT text INTO sections by "army orders"
    FOR EACH order IN orders:
        killed_list ← PARSE order FOR list labeled "killed"
        wounded_list ← PARSE order FOR list labeled "wounded"
        rewarded_list ← PARSE order FOR list labeled "rewarded"
        all_entries ← CONCATENATE killed_list, wounded_list, rewarded_list
        FOR EACH entry IN all_entries:
            IF entry CONTAINS "Nicholas Rostov":
                RETURN entry
    RETURN NULL
````

## Defined Output Space

```text
FUNCTION POSE_QUESTION():
    speaker ← "Dessalles"
    question ← "What do you think of it, Prince?"
    RETURN speaker + ": " + question
```

## Letter-to-Number Mapping

```text
FUNCTION LETTER_VALUE(char):
    U ← UPPERCASE(char)
    IF U BETWEEN 'A' AND 'Z':
        RETURN ORD(U) - ORD('A') + 1
    ELSE:
        RETURN 0

FUNCTION SUM_LETTER_VALUES(s):
    total ← 0
    FOR EACH c IN s:
        total ← total + LETTER_VALUE(c)
    RETURN total
```

## Mutation Generator

```text
FUNCTION GENERATE_MUTATIONS(s):
    mutations ← EMPTY LIST
    ALPHABET ← LIST OF 'A' TO 'Z'
    LENGTH ← LENGTH OF s

    FOR i FROM 0 TO LENGTH - 1:
        mutated ← s[0:i] + s[i+1:]
        ADD mutated TO mutations

        FOR EACH letter IN ALPHABET:
            IF letter != UPPERCASE(s[i]):
                mutated ← s[0:i] + letter + s[i+1:]
                ADD mutated TO mutations

    FOR i FROM 0 TO LENGTH:
        FOR EACH letter IN ALPHABET:
            mutated ← s[0:i] + letter + s[i:]
            ADD mutated TO mutations

    RETURN mutations
```

## Parametrized Prediction and Learning Rule

```text
FUNCTION REFINE_TO_TARGET(base_name, target_sum):
    current ← UPPERCASE(base_name)
    current_val ← SUM_LETTER_VALUES(current)

    LOOP UNTIL current_val == target_sum:
        candidates ← GENERATE_MUTATIONS(current)
        best ← NULL
        best_diff ← INFINITY

        FOR EACH candidate IN candidates:
            value ← SUM_LETTER_VALUES(candidate)
            diff ← ABS(value - target_sum)

            IF diff < best_diff:
                best ← candidate
                best_diff ← diff

        IF best_diff >= ABS(current_val - target_sum):
            BREAK

        current ← best
        current_val ← SUM_LETTER_VALUES(current)

    RETURN current
```

## Performance Objective

```text
FUNCTION ASSESS_NAPOLEON_LIMIT(words, target_sum):
    results ← EMPTY MAP
    FOR EACH word IN words:
        IF SUM_LETTER_VALUES(word) == target_sum:
            results[word] ← 1812
    RETURN results
```

## Main Program

```text
FUNCTION MAIN():
    text ← LOAD_TEXT("pg2600.txt")
    awarded ← EXTRACT_AWARDED_NAME(text)
    PRINT "Awarded entry:", awarded

    question ← POSE_QUESTION()
    PRINT question

    refined ← REFINE_TO_TARGET("Comte Pierre Besouhoff", 666)
    PRINT "Refined name:", refined

    words ← ["QUARANTE-DEUX", "L'EMPEREUR ALEXANDRE", "LA NATION RUSSE"]
    limits ← ASSESS_NAPOLEON_LIMIT(words, 666)
    PRINT "Napoleon limits:", limits

END FUNCTION
```

---

# Generalized Data-Driven Refinement Framework

Now generalize the same idea beyond the book example.

The result is a reusable refinement architecture.

## 1. Data Loading and Preprocessing

```text
FUNCTION LOAD_DATA(source, loader):
    data ← loader(source)
    RETURN data

FUNCTION EXTRACT_ENTRIES(data, extraction_rules):
    entries ← EMPTY LIST
    FOR rule IN extraction_rules:
        entries.extend(rule(data))
    RETURN entries
```

## 2. Initial Prediction Mechanism

```text
FUNCTION INITIAL_PREDICT(entry, base_model):
    RETURN base_model.predict(entry)
```

## 3. Variation or Mutation Generator

```text
FUNCTION GENERATE_VARIATIONS(candidate, variation_funcs):
    variations ← EMPTY LIST
    FOR func IN variation_funcs:
        variations.extend(func(candidate))
    RETURN variations
```

## 4. Evaluation Metric

```text
FUNCTION EVALUATE(candidate, objective_fn):
    RETURN objective_fn(candidate)
```

## 5. Refinement Loop

```text
FUNCTION REFINE_TO_TARGET(
    base_candidate,
    objective_fn,
    variation_funcs,
    compare_fn,
    max_iterations = 1000,
    min_improvement = 1e-6
):
    current ← base_candidate
    current_score ← EVALUATE(current, objective_fn)

    FOR i FROM 1 TO max_iterations:
        variants ← GENERATE_VARIATIONS(current, variation_funcs)
        best_variant ← current
        best_score ← current_score

        FOR v IN variants:
            score_v ← EVALUATE(v, objective_fn)
            IF compare_fn(best_score, score_v):
                best_variant ← v
                best_score ← score_v

        improvement ← ABS(current_score - best_score)
        IF improvement < min_improvement:
            BREAK

        current ← best_variant
        current_score ← best_score

    RETURN current, current_score
```

## 6. Performance Assessment

```text
FUNCTION ASSESS_PERFORMANCE(results, assessment_fn):
    RETURN assessment_fn(results)
```

---

# Generic Workflow

```text
FUNCTION MAIN():
    raw_data ← LOAD_DATA(source, loader)
    entries ← EXTRACT_ENTRIES(raw_data, extraction_rules)

    initial_results ← EMPTY LIST
    FOR e IN entries:
        pred ← INITIAL_PREDICT(e, base_model)
        initial_results.append(pred)

    refined_results ← EMPTY LIST
    FOR pred IN initial_results:
        refined, score ← REFINE_TO_TARGET(
            base_candidate = pred,
            objective_fn = objective_fn,
            variation_funcs = variation_funcs,
            compare_fn = compare_fn,
            max_iterations = MAX_ITERS,
            min_improvement = IMPROVEMENT_THRESH
        )
        refined_results.append((refined, score))

    assessment ← ASSESS_PERFORMANCE(refined_results, assessment_fn)

    PRINT "Refinement complete."
    PRINT assessment

END FUNCTION
```

---

# Conclusion

The central claim of this document is simple:

> A machine learning algorithm can be reduced to a small core recipe.

That recipe is:

1. define the input space,
2. define the output space,
3. define a parameterized prediction mechanism,
4. define a performance objective,
5. define a learning rule.

Once those are present, the system qualifies as machine learning in the generalized sense.

From there, many strange-looking systems can be reframed as optimization or refinement engines. In modern practice, LLMs make it even easier to reinterpret unusual frameworks as data-driven learning systems, especially when the underlying process is:

* generate,
* score,
* refine,
* repeat.

That is the recipe.

```
