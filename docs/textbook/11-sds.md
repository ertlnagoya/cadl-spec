---
sidebar_position: 11
sidebar_label: "11 — Purposes and legal basis"
title: "Chapter 11 — Purposes and legal basis: CADL for a software-defined society"
---

# Chapter 11 — Purposes and legal basis: CADL for a software-defined society

Chapters 4–9 wrote the rules of a delivery system and checked a simulation against them. They did
not say *why* each rule is there, nor *which law or internal rule* it comes from. When the rules of
a service are implemented in software and the laws and standards behind them change while it runs, both questions have
to be answered from the model itself. This chapter shows how the purpose extension of the
specification ([Appendix M](../spec/appendix-m-purpose.md)) records them, on a bundled example of
driverless vehicles and emergency responders, and then asks you to annotate your own delivery
model. The procedure takes about 15 minutes; the exercises make up an optional sixth session of the
class ([Appendix C](appendix-c-teaching.md)).

## 11.1 What you'll learn

**In the procedure:**

- What a software-defined society (SDS) is and why the rules implemented in software must be
  traceable to their purpose and their source.
- The four keys of the purpose extension: `sources:`, `interests:`, `serves:` and `basis:`.
- How to read `cadl purpose-report`, `cadl purpose-impact` and the Appendix M findings of
  `cadl amend-diff`.

**In the exercises:**

- Make each warning of the extension appear by one edit, and explain it.
- List what a change of a law may affect, and classify the changes between two versions of a model.
- Add purposes and a basis to your own delivery model.

## 11.2 Background

### A software-defined society and the rules it follows

A joint report of IPA and KILAP on the rules (laws and standards) of the AI era and software
engineering [10] calls a **software-defined society (SDS)** one that presupposes that the rules of social
institutions and public services are implemented and operated in software, and that keeps adapting
as the law, the operation and the environment change. Services such as dispatching deliveries, or directing
driverless vehicles away from an emergency scene, are its parts: what they do is decided by software
that is updated continuously. The rules they must follow change too, but much more slowly: the
report observes that software is improved every week or every day, while making or amending a law
usually takes years. As a method for dealing with this difference in speed, it proposes **LE4SDS**
(Legal Engineering for Software-Defined Society), built on the following cycle, which it describes as
isomorphic to DevOps:

```mermaid
flowchart LR
  P["purpose<br/>(protected interest)"] --> B["benchmark"]
  B --> I["implementation"]
  I --> E["evidence"]
  E --> V["evaluation"]
  V --> U["update"]
  U --> P
```

Two ideas of the report matter for this chapter.

- **Design from the protected interest.** A rule exists to protect something: the safety of an
  emergency scene, the reach of a human in real time. The report puts the interest and a benchmark
  that measures it first, and the technical means second. A rule whose interest is not written down
  cannot be evaluated, and a rule that protects nothing goes unnoticed.
- **Traceability between rules and their sources.** The report lists traceability design among the
  software engineering techniques that can be applied to law, and its Appendix B lists following the
  references between provisions to show where a change to one provision reaches, and keeping
  versions so that a provision can be restored as it stood at a past time. CADL takes this up from
  the side of the rules: if every rule implemented in software points to the provision and the
  version of the provision it rests on, the rules that rest on a changed provision can be found
  when the law changes. Keeping with the rule how the provision was read (`role: interpretation`,
  see "The four keys of the purpose extension" below) is not in the report; CADL adds it.

### Where CADL fits in the cycle

CADL already covers most of the right half of the cycle. The purpose extension adds the start of the
cycle and the links back to the sources.

| Step of the cycle | What CADL provides | Where |
| --- | --- | --- |
| Purpose | `interests:` and `serves:` | Appendix M (this chapter) |
| Benchmark | `metrics:` named by `benchmarks:` of an interest | Appendix A, A.3; Appendix M |
| Implementation | contracts, the norms of Appendix F, the lifecycle and monitors of Chapter 5, generated code | Chapters 4–8; Appendix F |
| Evidence | traces of the runtime, `cadl norms-eval`, decision records | Chapter 7; Appendices F and L |
| Evaluation | `cadl purpose-report`; the metrics measured on the traces | this chapter; Chapter 9 |
| Update | versions and `cadl amend-diff`; `cadl purpose-impact` for a change of a source | Appendix K; this chapter |

### The norms of Appendix F in one page

The example of this chapter writes its rules as **norms** of the norms extension
([Appendix F](../spec/appendix-f-norms.md)), not as the lifecycle of Chapter 5. A norm sits in
`norms:` of a contract and has a kind, a bearer, and a content:

```yaml
norms:
  - id: answer_call
    kind: obligation                 # obligation | permission | prohibition | power
    bearer: REMOTE_OPERATOR          # who must do it
    counterparty: RESPONDER          # to whom
    trigger: "RESPONDER -> REMOTE_OPERATOR : emergency_call"   # when it starts
    content: "REMOTE_OPERATOR -> RESPONDER : call_answered"    # what must happen
    deadline: 30s
    on_violation: { severity: Critical }
```

A **power** (`kind: power`) is the ability to change the norms in force; `effects: { activate: [...] }`
names the obligations that its exercise creates. In the example, a responder issuing a geofence
(`issue_geofence`) obliges the manufacturer to tell its vehicles to leave the area
(`relay_directive`). The purpose extension requires `norms: 0.1` because it annotates norms.

### The four keys of the purpose extension

```yaml
extensions:
  - norms: 0.1
  - purpose: 0.1

sources:                             # the documents the norms rest on
  - id: veh38751_ab1777
    title: "Vehicle Code §38751 (AB 1777, Stats. 2024, ch. 682, SEC. 2)"
    kind: statute                    # statute | regulation | finding | guideline
                                     # | standard | permit | case | internal
    in_force: { from: "2026-07-01", until: "2028-07-01" }   # until is exclusive

interests:                           # the values the norms protect
  - id: scene_access
    text: "Emergency scenes ... are not obstructed by driverless AVs"
    holder: public                   # public, or an actor
    benchmarks: [m_long_obstructions]   # metrics that measure it

contracts:
  - id: EMERGENCY_GEOFENCE
    serves: [scene_access]           # the interests it protects
    basis:                           # the provisions it rests on
      - { source: veh38751_ab1777, provision: "(d)" }
```

Read them together with these rules (Appendix M, M.2 and M.4):

1. **One source per version.** When an amendment changes a provision, the new text is a new source
   with its own `in_force:`. The example declares §38751 as added by AB 1777 and, in version 2, as
   re-enacted by SB 1246.
2. **A norm inherits from its contract.** A norm without `serves:` or `basis:` takes those of its
   contract. A norm that gives its own replaces the contract's value; the two are not merged.
3. **A power passes its interests on.** The norms a power activates also serve what the power
   serves. The basis is not passed on, since the power and the obligation may rest on different
   provisions.
4. **The role of a basis.** `role: direct` (the default) means the provision lays down the norm;
   `delegated`, that it does so through a regulation made under a delegation; `interpretation`, that
   the value is the author's reading (for example a number of seconds for a text that says
   "immediately"); `finding`, that the provision states a purpose and obliges no one.
5. **Legal and stakeholder interests.** `kind: legal` (the default) is an interest the law protects.
   `kind: stakeholder` is the interest of a party, such as a manufacturer's service level; the
   checks about unprotected or unmeasured interests do not apply to it.

### What the extension does not decide

The keys are annotations: they change no verdict of a norm and no state machine. A generated
monitor only writes them next to a verdict of the norm ([Appendix M, M.9](../spec/appendix-m-purpose.md)).
`cadl` checks that what you wrote is consistent (every norm serves an interest, every legal
interest is measured, every cited source is in force on the day the version takes effect). It does
not check that you read the law correctly, nor that the interest is the right one. Those judgements
stay with the author, and a model records them through the roles above and through the decision
records of [Appendix L](../spec/appendix-l-decisions.md).

## 11.3 Procedure (about 15 minutes)

### Step 1 — Update `cadl`

The purpose extension is in the `master` branch of `cadl_repo`. Section 2.4 installed it in editable
mode, so pulling is enough:

```bash
cd ~/program/cadl_repo
git pull
cadl purpose-report --help
```

If the last command says `invalid choice: 'purpose-report'`, run `pip install -e .` again in the
virtual environment of Section 2.4.

### Step 2 — Check the example

The example has two versions: `examples/purpose_av_responder_v1.cadl` (§38751 as added by AB 1777,
in force from 2026-07-01) and `examples/purpose_av_responder_v2.cadl` (as re-enacted by SB 1246, in
force from 2028-07-01, which adds an acknowledgement of a geofence). Open version 1 and find the four
keys of Section 11.2. Then check it:

```bash
cadl check examples/purpose_av_responder_v1.cadl
```

```text
Type check passed: examples/purpose_av_responder_v1.cadl
```

No warning: every norm serves an interest, every legal interest has a benchmark or says why it has
none, and every cited source is in force on 2026-07-01.

### Step 3 — Read the report

```bash
cadl purpose-report examples/purpose_av_responder_v1.cadl
```

```text
examples/purpose_av_responder_v1.cadl (takes effect 2026-07-01)
norms: 5; serving an interest: 5 (inherited: 5); with a basis: 5
  scene_access [legal, public]: 2 norm(s); m_long_obstructions
      issue_geofence
      relay_directive
  realtime_contact [legal, public]: 1 norm(s); m_hotline_late
      answer_call
  oversight [legal, public]: 2 norm(s); unmeasured: no public record counts the suspensions
      suspend
      cease_operation
  service_level [stakeholder, MANUFACTURER]: 0 norm(s); m_assist_wait
norms by source:
  veh38751_ab1777: answer_call, issue_geofence, relay_directive
  ccr13_av_2026: suspend, cease_operation
```

All five norms take their interests from their contract (`inherited: 5`); no norm of version 1 says
`serves:` itself. `oversight` has no benchmark and says why. `service_level` is served by no norm,
and that is not reported, because it is a stakeholder interest.

### Step 4 — Ask what a change of the law may affect

Suppose subdivision (d) of §38751, on geofencing, is amended:

```bash
cadl purpose-impact examples/purpose_av_responder_v1.cadl --source veh38751_ab1777 --provision "(d)"
```

```text
a change of veh38751_ab1777 (d) may affect:
  delegated_sources: -
  norms: issue_geofence, relay_directive
  contracts: EMERGENCY_GEOFENCE
  interests: scene_access
  benchmarks: m_long_obstructions
  metrics: -
  parameters: geofence_deadline
```

`--provision "(d)"` matches `(d)`, `(d)(1)` and `(d)(2)`. The amendable parameter
`geofence_deadline` is listed because its `at:` names the deadline of `relay_directive`.

### Step 5 — Compare the two versions

```bash
cadl amend-diff examples/purpose_av_responder_v1.cadl examples/purpose_av_responder_v2.cadl
```

The end of the output lists the findings. The lines marked `Appendix M` are those of the purpose
extension:

```text
Findings
  warning  contracts.EMERGENCY_GEOFENCE.norms.issue_geofence.effects.activate is changed and no declared parameter explains it; a structural change decided by LEGISLATURE (amendment.structure)
  warning  contracts.EMERGENCY_GEOFENCE.norms.acknowledge_geofence is added and no declared parameter explains it; a structural change decided by LEGISLATURE (amendment.structure)
  info     interests.scene_access: norms that now serve it: acknowledge_geofence (Appendix M, M-14)
  info     interests.realtime_contact: norms that now serve it: acknowledge_geofence (Appendix M, M-14)
  info     contracts.RESPONDER_HOTLINE.norms.answer_call: the content is unchanged and the basis is replaced: veh38751_ab1777 (b)(1)(B) -> veh38751_sb1246 (b)(1)(B) (Appendix M, M-15)
  info     contracts.EMERGENCY_GEOFENCE.norms.relay_directive: the content is unchanged and the basis is replaced: veh38751_ab1777 (d)(2) -> veh38751_sb1246 (d)(2) (Appendix M, M-15)
  info     sources.veh38751_sb1246: a source is added (Appendix M, M.7)

Result: the changes respect the declared amendability
```

The two warnings come from the amendment extension (Appendix K): adding a norm is a structural
change that the legislature decides. The Appendix M findings say what the change means for the
purposes: a new norm now serves two interests (M-14), and two norms keep their content while their
basis moves to the new version of the statute (M-15).

## 11.4 Exercises

Run the exercises from `~/program/cadl_repo`, on copies of the example:

```bash
cp examples/purpose_av_responder_v1.cadl av_v1.cadl
cp examples/purpose_av_responder_v2.cadl av_v2.cadl
```

### Exercise 11.1 (★) — Read the report

**Goal**: Explain the report of Step 3 from the file.

**Questions**:

1. `relay_directive` has no `serves:` of its own. Through which rule of Section 11.2 does it serve
   `scene_access`? Would it still serve `scene_access` if its contract had no `serves:`?
2. `suspend` has no `basis:` of its own, yet the report lists it under `ccr13_av_2026`. Why?
3. `ccr13_av_2026` has `delegated_by: veh38750`. Run
   `cadl purpose-impact av_v1.cadl --source veh38750` and explain why `suspend` and `cease_operation`
   appear although neither cites `veh38750`.
4. Why does the report not warn that `service_level` is served by no norm?

**Submit**: `session6_report.md` with the four answers.

### Exercise 11.2 (★) — One warning at a time

**Goal**: Make each check of the extension fire by one edit of `av_v1.cadl`, and explain it.

**Procedure**: Make one edit at a time, run `cadl check av_v1.cadl`, note the warning, and undo the
edit before the next.

| Edit | Expected warning |
| --- | --- |
| Delete `serves: [oversight]` of the contract `PERMIT` | M-6 for `suspend` and `cease_operation`, and M-8 for `oversight` |
| Delete the `unmeasured:` line of `oversight` | M-7 for `oversight` |
| Change `effective: { at: "2026-07-01" }` to `"2028-07-01"` | M-10 for the three norms that rest on `veh38751_ab1777` |
| Replace `benchmarks: [m_hotline_late]` of `realtime_contact` by `unmeasured: "not yet counted"` | M-13 for the parameter `hotline_answer` |

For example, the third edit gives:

```text
  [WARNING]: contracts.RESPONDER_HOTLINE.norms.answer_call: source 'veh38751_ab1777' is not in force on 2028-07-01, when this version takes effect (amendment.effective.at); it is in force from 2026-07-01 until 2028-07-01 (Appendix M, M-10)
```

**Questions**:

1. The first edit removes one line, but two kinds of warning appear. What does each say?
2. The fourth edit gives no warning about `realtime_contact` itself. Why does a warning about the
   parameter `hotline_answer` appear instead? (Look at `safety: true` and `at:` of the parameter,
   and at M-13 in Appendix M, M.5.)

**Submit**: add the table, with the warnings you got, and your answers to `session6_report.md`.

### Exercise 11.3 (★★) — Impact of a change of the law

**Goal**: List what an amendment of a provision may affect, and say what has to be re-checked.

**Procedure**:

1. Run `cadl purpose-impact av_v1.cadl --source veh38751_ab1777 --provision "(b)"` and the same for
   `"(d)(2)"`.
2. For each, write which norms, interests, benchmarks and parameters are listed.
3. For `"(d)(2)"`, `issue_geofence` is not listed although it is in the same contract. Explain why,
   from the `basis:` of each norm.

**Question**: An impact list says what *may* be affected. What would you still have to do, by hand
or with other commands of this textbook, before you could say that the new version of the model
protects `scene_access` no worse than the old one?

**Submit**: the two lists and your answers, in `session6_report.md`.

### Exercise 11.4 (★★) — Compare versions

**Goal**: Classify the changes between versions, then make the two warnings of Appendix M appear in
`cadl amend-diff`.

**Procedure**:

1. Run `cadl amend-diff av_v1.cadl av_v2.cadl` and sort its findings into four groups: a change of
   the law with the same content (M-15), a change of what protects an interest (M-14), a new source,
   and a structural change (Appendix K).
2. Make a version 3: copy `av_v2.cadl` to `av_v3.cadl`, set `version: "3"`, `previous: "2"` and
   `effective: { at: "2029-01-01" }`, and change the `severity` of `answer_call` from `Critical` to
   `Major`. Run `cadl amend-diff av_v2.cadl av_v3.cadl`. Besides a warning of Appendix K (the
   severity is a structural change), you should get:

   ```text
     warning  contracts.RESPONDER_HOTLINE.norms.answer_call: on_violation changed under the same basis veh38751_sb1246 (b)(1)(B): a change of interpretation or of the model; record why (Appendix L) (Appendix M, M-16)
   ```

3. Copy `av_v3.cadl` to `av_v3b.cadl`, put the severity back to `Critical`, and instead replace
   `benchmarks: [m_long_obstructions]` of `scene_access` by `unmeasured: "no longer counted"`. Run
   `cadl amend-diff av_v2.cadl av_v3b.cadl` and note the M-14 warning.

**Questions**:

1. In step 2 the statute did not change, but the model did. Who could have decided this change, and
   what should the record of the decision say? (See M-16 in Appendix M, M.7.)
2. Why is dropping a benchmark a warning, while adding a norm that serves an interest is only
   information?

**Submit**: `av_v3.cadl` (with the change of step 2) and your answers.

### Exercise 11.5 (★★★) — Purposes and basis of your delivery model

**Goal**: Annotate the delivery model of Chapters 4–9 with sources, interests, metrics, and the
purposes and basis of two norms. Save it as `my_delivery_sds.cadl`.

**Procedure**:

1. Copy `my_delivery_v2.cadl` (or `examples/sos_dsl_robot_delivery.cadl`) to `my_delivery_sds.cadl`
   and add `norms: 0.1` and `purpose: 0.1` to `extensions:`.
2. Declare two sources of `kind: internal`: the operating rules of the fleet and the terms of service
   for customers. Give the operating rules an `in_force:`.
3. Declare two interests: a stakeholder interest of the customers in receiving their orders on time,
   and a legal interest of the public in robots that do not stall or collide on the pavement. Give
   each a benchmark, adding the metrics to `metrics:` (a file has one `metrics:` block).
4. Add `serves:` and `basis:` to `DELIVERY_SLA`, and two norms under its `norms:`: an obligation of
   `ROBOT[i]` to acknowledge an assignment within 5 seconds, and a prohibition for `DISPATCHER` of
   keeping a robot assigned with a low battery. The bearer of a norm must be one actor (`ROBOT[i]`,
   not `ROBOT[*]`).
5. The operating rules say "promptly", not "within 5 seconds". Cite them with
   `role: interpretation` and a `note:`.
6. Run `cadl check my_delivery_sds.cadl` until it passes with no warning, then
   `cadl purpose-report my_delivery_sds.cadl`.

A model that passes has a report of this shape:

```text
my_delivery_sds.cadl (takes effect -)
norms: 2; serving an interest: 2 (inherited: 1); with a basis: 2
  on_time [stakeholder, CUSTOMER[1..M]]: 1 norm(s); m_late_rate
      acknowledge
  pedestrian_safety [legal, public]: 1 norm(s); m_collisions
      no_low_battery_task
norms by source:
  fleet_rules: acknowledge, no_low_battery_task
```

**Questions**:

1. `takes effect -`: your model has no `amendment:` block. Which check of Section 11.2 can therefore
   not be applied?
2. The legal interest of the public rests only on an internal rule of the company. Is that enough?
   What kind of source would you look for, and what would change in the model if you found one?

**Submit**: `my_delivery_sds.cadl` and your answers.

### Exercise 11.6 (★★★) — The cycle for your model

**Goal**: A one-page note on how your model of Exercise 11.5 would go around the LE4SDS cycle.

| Step | What to write |
| --- | --- |
| Purpose and benchmark | the interests and metrics you declared, and one interest you could not measure |
| Implementation | which norms, lifecycle transitions and monitors protect each interest |
| Evidence | what trace of Chapter 7 would show the value of each benchmark, and what is missing from it |
| Evaluation and update | who may change each norm, and what `cadl purpose-impact` would list if the terms of service changed |

**Submit**: `session6_cycle.md` (1 page).

### Using this chapter in a class

**Before the session.**

- `my_delivery_v2.cadl` from Chapter 5.
- Read Section 11.2 and skim [Appendix M](../spec/appendix-m-purpose.md), Sections M.1 to M.5.

**Wrap-up and homework.**

- `session6_report.md` (Exercises 11.1–11.4) and `av_v3.cadl`.
- (Optional) `my_delivery_sds.cadl` and `session6_cycle.md`.
