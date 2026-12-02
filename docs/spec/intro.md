---
sidebar_position: 0
title: "CADL Specification v0.3"
description: "Entry page of the CADL language specification v0.3: overview, architecture, reading guide, how to get the cadl tool, and related tools."
---

# CADL: Contract Architecture Description Language

**Language Specification — Version 0.3 (Draft)**

Graduate School of Informatics, Nagoya University — ERTL

October 20, 2026

---

## Overview

CADL (Contract Architecture Description Language) is a domain-specific language (DSL)
for formally specifying, verifying, and deploying **institutional designs** in
multi-agent **System of Systems (SoS)**.

CADL adopts a **three-layer architecture** — Institution, Protocol, and Algorithm —
so that governance rules and coordination mechanisms are described precisely
within a single unified language. The Algorithm layer names the central and
local algorithms each side runs; it does not describe their internals. From a CADL specification,
the toolchain automatically generates simulator configurations and verifies
design consistency.

## Architecture at a Glance

```mermaid
flowchart LR
    SRC["CADL source (.cadl)<br/>Institution / Protocol / Algorithm"]
    IR["Three-layer IR<br/>(cadl sim-ir)"]
    VER["Verifier<br/>type check / SMT consistency /<br/>deadlock detection"]
    CFG["Simulator config<br/>(Unity / Go / Python)"]
    CODE["Codegen<br/>Python / Solidity / OPA-Rego / Unity C#"]
    EXP["Experiment runner<br/>(simulator / CADL Explorer)"]
    EVAL["Evaluation<br/>throughput / autonomy / fairness"]

    SRC --> VER
    SRC --> CODE
    SRC --> IR
    IR --> CFG
    CFG --> EXP
    EXP --> EVAL
    VER -. feedback .-> SRC
    EVAL -. feedback .-> SRC
```

One source drives three outputs: formal verification and
institutional-constraint code (smart contracts / policy / runtime
classes) are produced from the parsed definition, and runtime simulator
configs from the three-layer IR. Experiment results feed back into the
CADL source so governance parameters ([α, β, λ, ρ](./glossary.md)) can be
tuned; α, β, and λ are the per-contract parameters, and ρ belongs to the
motivation extension ([Appendix C](./appendix-c-motivation.md)). The `cadl`
tool covers the source, verifier, codegen, IR, and simulator-config steps;
running experiments and evaluating them is done with a simulator or with
CADL Explorer.

## How to Read This Specification

This document is organized into three parts. Readers are encouraged to follow
the order below, but each chapter is also self-contained.

### Part I — Background and Requirements

- **[1. Introduction](./01-introduction.md)** — Motivation, problem setting, and
  the role of CADL within the SoS research agenda.
- **[2. Objectives](./02-objectives.md)** — What CADL aims to solve, and the
  scope of this draft.
- **[3. Comparison](./03-comparison.md)** — Relationship to existing ADLs,
  contract languages, and multi-agent DSLs.
- **[4. Requirements](./04-requirements.md)** — Functional and non-functional
  requirements that drive the language design.

### Part II — Language and Design

- **[5. Language Specification](./05-language-spec.md)** — Core syntax and
  semantics of the three layers (Institution / Protocol / Algorithm).
- **[6. Design](./06-design.md)** — Design rationale, toolchain architecture,
  verification engine, and runtime system. The intermediate
  representation (IR) is described in
  [Appendix E, §E.7](./appendix-e-sos-dsl.md#e7-intermediate-representation-ir-addition)
  and the [Glossary](./glossary.md).
- **[7. Examples](./07-examples.md)** — Worked examples illustrating typical
  CADL usage.

### Part III — Applications and Outlook

- **[8. Use Cases](./08-use-cases.md)** — Application domains and case studies.
- **[9. Research](./09-research.md)** — Open research questions and theoretical
  foundations.
- **[10. Roadmap](./10-roadmap.md)** — Implementation phases and the current
  status of the reference implementation.

### Appendices

- **[Appendix A — Syntax](./appendix-a-syntax.md)** — EBNF grammar reference.
- **[Appendix B — References](./appendix-b-references.md)** — Cited literature.
- **[Appendix C — Motivation Extension](./appendix-c-motivation.md)** — Agent motivation models and profiles.
- **[Appendix D — Code Generation Targets](./appendix-d-codegen.md)** — Catalogue of codegen targets.
- **[Appendix E — SoS-DSL Extension](./appendix-e-sos-dsl.md)** — Contract lifecycles and runtime monitors.
- **[Appendix F — Norms Extension](./appendix-f-norms.md)** — Obligations, permissions, prohibitions and powers, counts-as rules, bounded temporal operators, and amendments.
- **[Appendix G — Agent Governance Extension](./appendix-g-agents.md)** — Agents and tool servers as actors, allow / deny / escalate decisions from norms at the message boundary, delegation with provenance, and boundary-policy generation.
- **[Appendix H — Stochastic Model Extension](./appendix-h-stochastic.md)** — A parametric Markov model in which α, β and λ appear, properties, regime map queries, and export to the PRISM language.
- **[Appendix I — Strategic Model Extension](./appendix-i-games.md)** — Players, profiles and payoffs on the model of Appendix H, checks that a named memoryless deterministic profile is an equilibrium against unilateral deviations, and equilibrium maps over institutional parameters.
- **[Appendix J — Grounding of the Institutional Parameters](./appendix-j-grounding.md)** — Indices for α and β and a coverage measure for incentives, derived from the norms of a contract; their comparison with the declared values; and the payoff term of a sanction.
- **[Appendix K — Amendment of a Model](./appendix-k-amendment.md)** — Amendable parameters, versions of a model with their effective times and transitional rules, metric targets that change over time, and references to records of human decisions.
- **[Appendix L — Decision Records](./appendix-l-decisions.md)** — A file format for the record of how amendments were decided: parties, proposals, measurements, votes, recommendations, decisions and their basis, follow-ups, and a hash chain.
- **[Appendix M — Interests and Legal Basis](./appendix-m-purpose.md)** — The sources a model rests on with their periods in force, the interests its norms protect with metrics as benchmarks, the interests and basis of every norm, the comparison of two versions, and the impact of a change of a source.
- **[Glossary](./glossary.md)** — Terms used throughout the specification.

## Suggested Reading Paths

- **First-time readers** — To try the language first, start with the
  [Quick Start](../quickstart/index.md); to learn it step by step, with the
  [Textbook](../textbook/index.md). To read this specification itself, read
  Chapters 1–2, skim Chapter 5, then look at Chapter 7 for concrete examples.
  The Chapter 7 listings are conceptual; runnable examples are in the
  [`examples/` directory](https://github.com/ertlnagoya/cadl/tree/master/examples)
  of the cadl repository.
- **Implementers / tool builders** — Focus on Chapters 5, 6, and Appendix A.
- **Researchers** — Chapters 3, 9, and 10 give the broader context and
  open problems.

## Getting the tool

The reference implementation is [`cadl`](https://github.com/ertlnagoya/cadl),
published on PyPI as `cadl-lang`; the command is `cadl`. To install it and
check a first example, follow [Path B of the Quick Start](../quickstart/index.md#path-b).
To work with a clone of the repository (an editable install, as the
hands-on materials do), follow [Section 2.4 of the Textbook](../textbook/02-toolchain-setup.md).
The [repository README](https://github.com/ertlnagoya/cadl#readme) lists all
commands.

## Related Tools

- **[cadl](https://github.com/ertlnagoya/cadl)** — The CADL compiler and
  command-line tool (reference implementation), published on PyPI as
  [cadl-lang](https://pypi.org/project/cadl-lang/).
- **[CADL Explorer](https://cadl-explorer.streamlit.app/)** — An interactive
  web application that demonstrates the CADL governance pipeline end-to-end,
  from specification through simulation to governance evaluation.
- **[cadl-raspimouse-simulator](https://github.com/ertlnagoya/cadl-raspimouse-simulator)** —
  The simulator used by the hands-on course.

## Learning by doing

To write and run the language rather than only read about it, see the [Textbook](../textbook/index.md): starting from robot delivery, it walks through authoring a spec, generating code, and running the simulation. The [hands-on materials](../handson/index.md) add courses on other domains.

## Status

This is **Version 0.3 (Draft)**. The language and toolchain are under active
development; syntax and semantics may change in future revisions.

Version 0.3 extends Version 0.2 as follows. A file that is valid under
Version 0.2 is valid under Version 0.3 and is read the same way.

- **Unary minus**: an expression may contain a unary `-`
  (`permit_state == -2`, `x > -0.5`, `-a * b`); it binds tighter than `*`
  and `/`, and `-x` has the value of `0 - x`
  ([Appendix A, §A.10](./appendix-a-syntax.md#a10-expressions)).
- **Verification target of a transition**: the `target:` of a
  `verification:` entry may name a transition as `FROM->TO`
  ([Appendix A, §A.8](./appendix-a-syntax.md#a8-verification-block)).
- **The SoS `name` is a string**, not an identifier
  ([Appendix A, §A.3](./appendix-a-syntax.md#a3-context-actors-metrics)).
- **`model: hybrid` is reserved** in the motivation extension: a
  processor MUST accept it and treat it as `commitment_budget`
  ([Appendix C](./appendix-c-motivation.md)).
- **Norms extension**: the new extension `norms: 0.1`
  ([Appendix F](./appendix-f-norms.md)) makes obligations, permissions,
  prohibitions, and powers first-class objects of a contract and adds
  bounded temporal operators. A file that does not declare it is read as
  before.
- **Agent governance extension**: `agents: 0.1`
  ([Appendix G](./appendix-g-agents.md)) binds actors to agents and tool
  servers and defines the allow / deny / escalate decision that the
  norms of a contract give for a message, with delegation and audit
  records.
- **Stochastic model extension**: `stochastic: 0.1`
  ([Appendix H](./appendix-h-stochastic.md)) gives a file an explicit
  parametric Markov model in which the institutional parameters appear,
  and defines the regime map as a query on it.
- **Strategic model extension**: `games: 0.1`
  ([Appendix I](./appendix-i-games.md)) reads that model as a
  turn-based game among players and defines whether a named
  memoryless deterministic profile, in particular compliance, is an
  equilibrium against unilateral deviations, also as a map over
  parameters. The reference implementation provides it from `cadl`
  0.3.23 (`cadl game-check`).
- **Grounding extension**: `grounding: 0.1`
  ([Appendix J](./appendix-j-grounding.md)) derives indices for α
  and β and a coverage measure for incentives from the norms of a
  contract, compares the declared values with the indices, and
  defines the payoff term of the sanction of a norm. The reference
  implementation provides it from `cadl` 0.3.23
  (`cadl norms-indices`).
- **Purpose extension**: `purpose: 0.1`
  ([Appendix M](./appendix-m-purpose.md)) declares the sources the
  norms rest on and the interests they protect, finds norms without a
  purpose or a basis and citations of provisions not in force, and
  compares the interests and the basis of two versions. The reference
  implementation provides it from `cadl` 0.3.52
  (`cadl purpose-report`, `cadl purpose-impact`).

Version 0.2 reconciled the text of Version 0.1 with the reference
implementation. The changes that affect how a Version 0.1 file is read are:

- **β is the degree of centralisation of decision-making**: 0 is fully
  decentralised and 1 is fully centralised
  ([Section 5.4.2](./05-language-spec.md)). Parts of Version 0.1 described
  it in the opposite direction.
- **SoS-DSL extension ([Appendix E](./appendix-e-sos-dsl.md))**: `on_violation.transition` and
  `on_match.transition` name a target *state* (rules L-5 and M-3), and
  `on_match.violation` is a label that needs no declaration (rule M-2). The
  extension itself is still `sos-dsl: 0.1`.
- **A `sharing:` entry MUST be a quoted string**
  (`- "TAXI[*] -> CENTRAL : position"`); unquoted, YAML reads it as a
  mapping and not as a string
  ([Appendix A, §A.4](./appendix-a-syntax.md#a4-contracts-institution-layer)).
- **The bound of a symbolic range is a symbolic size**: in `[1..N]`, `N`
  stands for any number of actors, and the language has no construct that
  gives it a value ([Section 5.2.2](./05-language-spec.md),
  [Appendix A, §A.3](./appendix-a-syntax.md#a3-context-actors-metrics)).
- **Identifiers are ASCII**; strings and comments may contain any Unicode
  character (requirement NFR-7 in [Chapter 4](./04-requirements.md),
  [Appendix A, §A.1](./appendix-a-syntax.md#a1-lexical-rules)).

The [motivation extension](./appendix-c-motivation.md) keeps its own label,
v0.1-ext.

The specification and the reference implementation are numbered
independently: this specification is Version 0.3. The release of the
reference implementation it was checked against, and how that release
deviates from the grammar, are given in
[Appendix A, §A.12](./appendix-a-syntax.md#a12-reference-implementation-status-v03).

Feedback and discussion are welcome via [GitHub Issues](https://github.com/ertlnagoya/cadl/issues).
Problems with the specification or this site can be reported at
[cadl-spec Issues](https://github.com/ertlnagoya/cadl-spec/issues).
