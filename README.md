# Bayān | بيان

**Concept** · Public project overview

A project concept for an Arabic writing assistant focused on academic and professional prose.

## Can a clearer sentence make a weaker study sound stronger?

Consider an author describing a possible relationship between two variables. Removing a few words can improve readability while quietly changing what the author claims. Bayān explores how an Arabic writing assistant could explain an edit and let the writer decide whether the meaning survives.

**Design stage** · The Arabic examples are original illustrations of the intended review experience. They illustrate the review criteria and carry no measured quality score.

## An Arabic editing example

**Original**

> تشير النتائج الأولية إلى وجود ارتباط محتمل بين قلة النوم وتراجع التركيز لدى المشاركين في الدراسة.

**A shorter version that preserves the qualifications**

> تشير النتائج الأولية إلى ارتباط محتمل بين قلة النوم وتراجع التركيز لدى المشاركين.

**A fluent rewrite that changes the claim**

> أثبتت الدراسة أن قلة النوم تؤدي إلى تراجع التركيز.

The last sentence turns a possible association into a proven cause. It also drops the limitation to the people who participated. A readability score alone could reward the shortest sentence.

| Expression | What it contributes | Review question |
| --- | --- | --- |
| النتائج الأولية | Preliminary evidence | Did the rewrite imply a final conclusion? |
| ارتباط محتمل | Possible association | Did the wording introduce causation or certainty? |
| لدى المشاركين | Population studied | Did the claim expand beyond the sample? |

## Proposed review flow

```mermaid
flowchart TD
    A["Arabic passage and intended register"] --> B["Identify a sentence worth reviewing"]
    B --> C["Highlight the exact phrase"]
    C --> D["Offer a revision and explain the change"]
    D --> E{"Does the claim change?"}
    E -->|"Possible change"| F["Flag the qualification at risk"]
    E -->|"No change identified"| G["Present as a style suggestion"]
    F --> H["Writer accepts, edits or dismisses"]
    G --> H
```

## What the writer should control

An academic author may need to retain careful qualifications. A professional memo may benefit from stating the requested action earlier. Choosing the intended register gives the assistant a reason to suggest an edit. Each suggestion should identify the phrase it affects and explain what the alternative gains or loses.

The first interface would show the original and suggested wording together. A writer could accept the shorter phrasing while keeping a technical term. Automatic rewriting of the entire paragraph would make that decision harder to inspect.

## How I would evaluate the concept

Give Arabic-speaking reviewers the original paragraph and two anonymized revisions in varied order. Ask them to rate clarity, register and preservation of meaning separately. Include short passages with negation, numerical ranges, attributed claims and uncertainty.

A revision that changes a number, reverses a negation or strengthens a conclusion should fail the meaning check even when reviewers prefer its style. Disagreements are useful examples for refining the rubric before selecting an implementation.

---

[More projects by Fateh Lebbier](https://github.com/kateb7566) · Documentation only
