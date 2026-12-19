# TrainWhen Specification

Status: draft — the executable item grammar (Section 2.1.1) and repetition containers (Section 4.2) are settled for v0.0.1; remaining design questions are listed in Section 10.

This document is the authoritative draft for TrainWhen prescription semantics. Examples and agent skills must follow it. Sections marked **Unresolved** are design questions, not implicit permission for an implementation to guess.

## 1. Scope

TrainWhen is a plain-text language for readable, deterministic training prescriptions. Markdown provides document structure; TrainWhen defines the training semantics.

A conforming implementation must be able to:

1. Parse a prescription without relying on an AI interpretation.
2. Resolve inheritance and overrides.
3. Expand structural containers into an ordered normalized representation.
4. Reject ambiguous or conflicting prescriptions with useful errors.
5. Preserve instructions that a destination format cannot represent structurally.

## 2. Line roles

Indentation establishes parent-child hierarchy. The presence of a hyphen determines whether a line creates an ordered item.

### 2.1 Ordered items

A hyphenated line creates an ordered item:

```text
- run 10 min @ easy
- recover 2 min @ easy
- run 5 min @ threshold
```

An item may be:

- an executable activity or exercise (Section 2.1.1);
- a structural container: a `sequence` or a repetition container (Section 4.2);
- a transition such as `rest` or `recover`;
- a reference such as a warmup or cooldown; or
- a partial prescription completed through inheritance.

Sibling items execute in listed order unless a structural container defines repetition.

### 2.1.1 Executable item grammar

A physical work item has the fixed form:

```text
- <exercise> <volume> [@ <load>...]
```

For example:

```text
- run 45 min @ 80%
- rest 60 s
- recover 400 m @ marathon pace
```

**exercise** is the activity or exercise to perform, such as `run`, `bike`, or `half-squat jump`. Plain activities and file-backed exercises occupy the same slot. `rest` and `recover` are reserved exercises that describe transitions (Section 6). An item may instead reference a canonical object by Obsidian wiki link, such as a generic `[[cooldown]]` exercise or a sub-prescription such as `[[RAMP for Sprints]]`; reference resolution is unresolved (Section 10).

**volume** is the completion condition for one uninterrupted execution: a duration (`45 min`), a distance (`400 m`), or a repetition count (`8 reps`).

**load**, introduced by `@`, is what the work is performed against. Load has two sub-components:

- **external load**: absolute, environmental, or equipment parameters that can be executed without athlete benchmarks, such as `2% incline`;
- **internal load**: the athlete-relative sub-component, resolved against a benchmark, such as `80% 1RM`, `95% FTP`, `RPE 5`, or `80%` of a default benchmark. Internal load **is** intensity: the two terms name the same concept.

Rules:

1. Slot order is fixed: exercise, then volume, then load.
2. Every slot is optional at the line level; inheritance supplies missing slots (Sections 3 and 5), and completeness is enforced only after inheritance.
3. An item line must supply at least one slot.
4. Nothing else may appear on an item line. Prose belongs on an indented display line beneath it (Section 2.3).
5. Load is specified per item, not per workout: items in one workout may use different exercises and different load types.

### 2.2 Structured properties

An indented, non-hyphenated line using a recognized `key: value` form adds a structured property to its parent item. It does not create another ordered item.

```text
- half-squat jump 8 reps
  tempo: 1 rep/s
  load: 35-45% squat 1RM
```

The recognized property vocabulary is not yet complete. Unknown keys must not silently acquire semantics.

### 2.3 Display instructions

Other indented, non-hyphenated text is a display instruction attached to its parent item:

```text
- @ 10% incline
  skip while you do it
```

Display instructions do not alter execution semantics unless a later specification version assigns them structured meaning. Exporters should preserve them as notes when possible.

## 3. Partial prescriptions

An ordered item does not need to repeat components inherited from its ancestors. It may supply only the components that vary:

```text
- sequence: run 2 min @ RPE 5
  - @ 5% incline
  - @ 10% incline
  - @ 15% incline
```

Each child becomes a complete run step after inheriting the shared exercise, volume, and load from the sequence.

Human-facing source should favor compact prescription syntax. Implementations may normalize it internally into the slots of Section 2.1.1 — exercise, volume, and load — plus structured properties such as tempo; authors should not have to write that expanded representation.

## 4. Containers

Containers establish execution structure and an inheritance scope.

### 4.1 Sequence

`sequence` executes each child once in listed order. Text after the colon is a shared partial prescription inherited by its children.

```text
- sequence: @ 1% incline
  - run 3 min @ RPE 2
  - run 3 min @ RPE 3
  - run 3 min @ RPE 4
```

A sequence does not imply repetition.

### 4.2 Repetition containers

A repetition container repeats its child block `N` times. It is one construct with two spelling families:

```text
- 2x
- 2 series
- 6 sets
- 8 reps
```

Rules:

1. A hyphenated line consisting solely of `Nx`, `N series`, `N sets`, or `N reps` is a repetition container.
2. `N` must be a positive integer, and a repetition container must have at least one child.
3. Repetition containers may nest to any depth.
4. On an item line, `Nx` or `N reps` immediately following the exercise is a volume spelling, not a container: `- half-squat jump 8x` and `- half-squat jump 8 reps` name one item whose volume is `8 reps`.
5. A repetition container whose entire block is one volume-less exercise line normalizes identically to that exercise with the count written inline: `- 8x` wrapping `- half-squat jump` and `- half-squat jump 8 reps` produce the same normalized steps.
6. A terminal `rest` or `recover` inside a repetition container is interstitial (Section 6.1), at every nesting level.

`series`, `sets`, and `reps` are domain spellings of the same repetition construct. They carry no additional structural semantics and none is a synonym for `sequence`.

```text
- 6 sets
  - half-squat jump 8 reps
  - rest 60 s
```

```text
- 2 series
  - 6 sets
    - half-squat jump 8 reps
      tempo: 1 rep/s
      load: 35-45% squat 1RM
    - rest 60 s
  - recover 10 min
```

The same inheritance rules apply to `sequence` and repetition containers. Their execution behavior differs.

## 5. Inheritance and overrides

Structured prescription components inherit from parent containers to descendants.

Rules:

1. A child inherits components it does not declare.
2. A child-local value overrides an inherited value for that child and its descendants.
3. The nearest declared value wins.
4. Two conflicting values for the same single-valued component on one item are invalid.
5. Display instructions accumulate; they do not override one another.
6. After inheritance, every executable item must contain enough information to execute or must have an explicit open completion condition.

## 6. Rest and recovery

`rest` and `recover` describe different transition modes, not different structural levels:

- `rest` is passive.
- `recover` is active and may carry its own prescription.

Either may follow a step, set, series, sequence, or another suitable item.

### 6.1 Repetition boundary rule

A terminal `rest` or `recover` inside a repeated container is interstitial: it is inserted between repetitions and omitted after the final repetition.

```text
- 3 sets
  - half-squat jump 8 reps
  - rest 60 s
```

expands conceptually to:

```text
half-squat jump 8 reps
rest 60 s
half-squat jump 8 reps
rest 60 s
half-squat jump 8 reps
```

Outside that terminal position in a repeated container, rest or recovery executes literally where listed.

## 7. Worked composition example

Source:

```text
- sequence: run 2 min @ RPE 5
  - @ 5% incline
    sing while you do it
  - @ 10% incline
    skip while you do it
  - @ 15% incline
    sing and skip while you do it
```

Normalized result:

| Step | Exercise | Volume | Internal load | External load | Instruction |
|---:|---|---|---|---|---|
| 1 | run | 2 min | RPE 5 | 5% | sing while you do it |
| 2 | run | 2 min | RPE 5 | 10% | skip while you do it |
| 3 | run | 2 min | RPE 5 | 15% | sing and skip while you do it |

## 8. Validation requirements

A validator should reject at least:

- conflicting single-valued properties at one scope;
- a partial item that remains incomplete after inheritance;
- an unknown structural container;
- a repeated container with an invalid or non-positive count, or a repetition container with no children;
- malformed or dimensionally invalid units;
- text on an item line that matches no slot (Section 2.1.1);
- indentation that does not identify a unique parent; and
- a structured property key whose meaning is unknown.

A validator should preserve, rather than reject, ordinary display instructions.

## 9. Export model

Exporters operate on the normalized prescription, not directly on shorthand source.

The pipeline is:

```text
TrainWhen source
    → parse
    → resolve inheritance and overrides
    → expand containers and transitions
    → validate normalized steps
    → export
```

Destination formats may not preserve TrainWhen's compact inheritance structure. An exporter may flatten it as long as execution order and meaning are preserved.

If a destination cannot represent a component structurally, the exporter must either:

1. preserve it as a display instruction or note and report the downgrade; or
2. fail with a useful unsupported-feature error.

It must not silently discard the component.

## 10. Unresolved

The following require concrete examples and explicit decisions:

- the complete vocabulary of structured properties, and whether a property line may restate an item slot — current examples conflict (`tempo` appears both hyphenated and in `key:` form; load appears both as an `@` slot and as a `load:` property);
- load component grammar: ranges (`35-45%`), comparison operators (`<= AeT HR`), unit attachment (`10%` vs `10 %`), and several load components on one line;
- volume and completion-condition grammar (`open`, `10 min or until HR stabilizes`), and inline repetition chains such as `4x4x`;
- where transitions bind in multi-level repetition: the proposed canonical `2x > 6x > 8x` example places `rest` inside the reps container and `recover` inside the sets container, which under Section 6.1 separates repetitions and sets rather than sets and series;
- named sections and role prefixes (`mainset:`, `warmup: [[...]]`, `cooldown: run 15 min ...`) — whether a role key takes a wiki-link reference, an inline item, or an indented block;
- attached load lines — an indented `@ ...` line beneath an item currently parses as a display instruction under Section 2.3;
- bare zone-word load — whether a load may appear without `@`, as in `run 15 min super easy`;
- reference resolution and parameterized reusable workouts, including which item forms accept wiki links and whether a referenced item may carry its own volume or load;
- progression-level inheritance;
- exact normalized intermediate representation;
- validation error format;
- FIT and other vendor-specific lowering rules; and
- versioning and compatibility declarations.