---
sidebar_position: 20.7
title: "Appendix M: Interests and Legal Basis"
description: "Purpose extension (purpose 0.1): the sources a model rests on, each version of a provision a source of its own with the period in which it is in force; the interests the norms protect, measured by metrics as benchmarks; for every contract and norm the interests it serves and the provisions it rests on; static rules; the comparison of two versions; the impact of a change of a source; and the IR addition."
---

# Appendix M — Interests and Legal Basis (purpose 0.1)

The norms of [Appendix F](./appendix-f-norms.md) say what an actor must,
may and must not do, and [Appendix K](./appendix-k-amendment.md) and
[Appendix L](./appendix-l-decisions.md) say how a model is amended and
who decided. A model says neither **why** a norm is there, which value
it protects and how well that value is protected, nor **on what** it
rests, which provision of which version of which document. This
appendix adds both. It follows the cycle *purpose (protected interest)
→ benchmark → implementation → evidence → evaluation → update* of the
legal engineering for a software-defined society (LE4SDS) of
[[IPA & KILAP, 2026]](./appendix-b-references.md), whose first two steps
a CADL model could not express.

## M.1 Motivation and scope

The extension adds two things.

1. **Interests.** A model declares the values its norms protect (the
   safety of an emergency scene, the reach of a human in real time, the
   oversight of a permit authority) and names metrics
   ([Appendix A, A.3](./appendix-a-syntax.md)) that measure them as
   benchmarks. A contract or a norm says which interests it serves.
   A processor can then find a norm that serves no interest, an interest
   that nothing measures, and an interest that no norm protects.
2. **Legal basis.** A model declares the sources its norms rest on
   (statutes, regulations, findings, guidelines, standards, permit
   conditions, internal rules), each with the period in which it is in
   force, and a contract, a norm, an interest, a metric or an amendable
   parameter cites the provisions it rests on. A processor can then
   find a norm that cites a provision not in force when its version
   takes effect, and list what a change of a provision may affect.

The keys are annotations. They change no verdict of Appendix F, no state
machine of [Appendix E](./appendix-e-sos-dsl.md), and no generated
monitor. The extension does not decide what ought to be protected nor
whether a provision is read correctly; those remain with the author and
with the human decisions recorded under Appendix L.

## M.2 Concepts

| Term | Meaning |
|---|---|
| source | One version of a document that a rule rests on. A provision whose text or period in force is changed by an amendment is declared as a new source (for example §38751 as added by one act and §38751 as re-enacted by a later one) |
| basis | A source, a provision of it (`provision:`) and the role it plays (`role:`) |
| interest | A value that norms protect. `kind: legal` is a protected legal interest; `kind: stakeholder` is the interest of a party, for example an operational goal of a manufacturer |
| benchmark | A metric that measures how well an interest is protected |
| serves | A contract or norm is there to protect an interest |

The roles of a basis:

| `role:` | Meaning |
|---|---|
| `direct` | The provision lays down the norm (default) |
| `delegated` | The norm is laid down through a source made under a delegation |
| `interpretation` | The author's reading or a provisional value, for example a number put on a deadline that the text gives only as "immediately" |
| `finding` | A finding or a statement of purpose. It can ground an interest but obliges no one |

## M.3 Syntax (additions to A.2, A.3, A.4, F.3 and K.3)

```ebnf
(* additions to sos_body (A.2) *)
                [ "sources:"   , { "-" , source_def } ] ,
                [ "interests:" , { "-" , interest_def } ]

source_def    = "id:"    , identifier ,
                "title:" , text ,
                "kind:"  , source_kind ,
                [ "jurisdiction:" , text ] ,
                [ "uri:"          , text ] ,         (* a URI reference: ELI, a national ID *)
                [ "in_force:"     , in_force_def ] ,
                [ "delegated_by:" , identifier ] ;   (* the source that delegated it *)
source_kind   = "statute" | "regulation" | "finding" | "guideline"
              | "standard" | "permit" | "case" | "internal" ;
in_force_def  = [ "from:" , date ] , [ "until:" , date ] ;   (* until is exclusive *)

interest_def  = "id:"   , identifier ,
                "text:" , text ,
                [ "kind:"       , ( "legal" | "stakeholder" ) ] ,   (* default legal *)
                [ "holder:"     , ( "public" | actor_ref ) ] ,
                [ "basis:"      , basis_list ] ,
                [ "benchmarks:" , { "-" , identifier } ] ,           (* ids of metrics *)
                [ "unmeasured:" , text ] ;                           (* why there is none *)

basis_list    = { "-" , basis_entry } ;
basis_entry   = "source:" , identifier ,
                [ "provision:" , text ] ,
                [ "role:"      , ( "direct" | "delegated" | "interpretation" | "finding" ) ] ,
                [ "note:"      , text ] ;

(* additions to contract_def (A.4) and to a norm (F.3) *)
                [ "serves:" , { "-" , identifier } ] ,   (* ids of interests *)
                [ "basis:"  , basis_list ]

(* additions to metric_def (A.3) and to an amendable parameter (K.3) *)
                [ "basis:"  , basis_list ]
```

`date` is an ISO 8601 calendar date `YYYY-MM-DD`. The ids of
`sources:` and `interests:` share one name space. A key whose value is
null counts as absent.

## M.4 Meaning

**The interests and basis of a norm.** The interests a norm n serves,
serves(n), and its basis, basis(n), are:

1. its own `serves:` when it has one, otherwise the `serves:` of its
   contract, otherwise empty; likewise for `basis:`. The value of the
   norm replaces that of the contract; they are not united. The value
   of the contract is the default for the norms that cite no more
   specific provision.
2. When a power p (`kind: power`) activates n by `effects.activate`,
   the interests of p are added to serves(n), to the fixed point. The
   obligation to pay a penalty that the power to sue activates thereby
   serves what the power serves without saying so. The basis is not
   passed on: the power and the obligation may rest on different
   provisions.

**When a source is in force.** A source is in force on a day d when its
`in_force.from` is absent or not after d, and its `in_force.until` is
absent or after d. A source without `in_force:` is always in force.

**The day of a version.** For a version that declares
`amendment.effective.at` ([Appendix K, K.4](./appendix-k-amendment.md)),
that day (its date part) is the day against which M-10 checks the
basis. A version with only `effective.period` is not checked.

**Stakeholder interests.** An interest with `kind: stakeholder` is not
a value the law protects. It may have benchmarks, but M-7, M-8 and M-13
do not apply to it. Declaring it beside the legal interests shows on
one table which benchmarks an amendable parameter acts on, for example
a parameter of the layer `rule` that a manufacturer decides.

## M.5 Static semantics {/* #m5-static-semantics */}

A processor that implements the extension MUST, in a file that
declares `purpose: 0.1`, in addition to existing checks, apply the
rules below. M-1 to M-4 are errors and concern only the keys of this
appendix; M-6 to M-13 are warnings and are applied only when the file
has no error of M-1 to M-4.

- **M-0.** A file that uses `sources:`, `interests:`, or `serves:` or
  `basis:` of a contract, norm, metric or parameter without declaring
  `purpose: 0.1` gets one warning that lists the keys used; the keys are
  not interpreted.
- **M-1.** A file that declares `purpose: 0.1` MUST also declare
  `norms: 0.1`; otherwise the processor reports an error and does not
  interpret the keys of this extension.
- **M-2.** Every entry of `sources:` and `interests:` has an `id:` that
  is an identifier; the ids are unique across both.
- **M-3.** A source has a `title:` and a `kind:` of M.3, and no other
  keys than those of M.3. The dates of `in_force:` are calendar dates
  and `from` is before `until`. `delegated_by:` names a declared source.
- **M-4.** Every entry of `serves:` names a declared interest. Every
  entry of `basis:` has a `source:` that names a declared source, a
  `role:` of M.2, and no other keys. An interest has a `text:` and a
  `kind:` of M.3, its `benchmarks:` name declared metrics, and its
  `holder:` is `public` or a declared actor.
- **M-6 (norm without purpose).** A norm whose interests (M.4) are empty.
- **M-7 (interest that cannot be evaluated).** A legal interest with
  neither `benchmarks:` nor `unmeasured:`. An interest that is not
  measured, for example because it cannot be quantified, says why in
  `unmeasured:` and is then not reported.
- **M-8 (interest that nothing protects).** A legal interest that is
  among the interests of no norm.
- **M-9 (norm without basis).** In a file that declares `sources:`, a
  norm whose basis (M.4) is empty. A file without `sources:` gets no
  such warning, so that a model can be written without citing sources.
- **M-10 (basis not in force).** A norm, interest, metric or parameter
  whose basis names a source that is not in force on the day of the
  version (M.4), with the period in which the source is in force.
- **M-11 (finding only).** A norm every basis of which has the role
  `finding` or names a source of kind `finding`.
- **M-12 (benchmark that cannot be measured).** A metric named as a
  benchmark without `formula:` or `target:`.
- **M-13 (safety parameter that cannot be measured).** A parameter of
  Appendix K with `safety: true` whose `at:` names norms none of which
  serves a legal interest with benchmarks, so that a change of it cannot
  be shown by a measurement not to make the protection worse. A
  parameter whose `at:` names no norm (for example `environment.`) is
  not reported.

## M.6 Report

`cadl purpose-report FILE [--format text|json]` reports, for a file
without errors:

1. the number of norms, of those with interests (and how many of them
   take them from their contract or a power), and of those with a basis;
2. for every interest its kind, holder, benchmarks (or the reason in
   `unmeasured:`), and the norms that serve it;
3. for every source the norms that rest on it.

## M.7 Comparing two versions {/* #m7-comparing-two-versions */}

When both versions declare the extension (with `norms: 0.1`) and have
no error of it, `cadl amend-diff` adds the findings below to those of
[K.7](./appendix-k-amendment.md#k7-comparing-two-versions). M-14 is a
warning when an interest is removed, when a benchmark is dropped, and
when no norm serves an interest any more; every other finding is
informational, except M-16.

- **M-14 (coverage of the interests).** The legal interests added and
  removed; for every legal interest of both versions the norms that
  serve it now and no longer; the benchmarks dropped
  (`interest_added`, `interest_removed`, `interest_coverage`,
  `benchmark_dropped`).
- **M-15 (basis replaced).** A norm of both versions whose content,
  without `serves:` and `basis:`, is the same and whose basis differs
  (`basis_replaced`). This is the case of a provision re-enacted with
  the same content.
- **M-16 (content changed under the same basis).** A norm whose basis is
  the same and whose content differs, with the keys that changed, as a
  warning (`content_changed_same_basis`). The provision did not change,
  so the change is one of interpretation or of the model; its reason
  belongs in a decision record of Appendix L.
- A source added or removed is informational (`source_added`,
  `source_removed`); a source whose declaration changes is a warning
  (`source_changed`), since a new version of a document is declared as
  a new source.

## M.8 Impact of a change of a source

`cadl purpose-impact FILE --source ID [--provision TEXT]
[--format text|json]` lists, for a file without errors, what a change
of the source ID, at the provisions that begin with TEXT or that TEXT
begins with, may affect:

1. the sources made under the delegation of ID, transitively
   (`delegated_by:`), since a change of the delegating provision may
   affect all of them;
2. the norms whose basis names ID at a matching provision, or names a
   source of 1 (a basis without `provision:` cites the whole source and
   matches every provision), and their contracts;
3. the interests of these norms and their benchmarks;
4. the metrics whose basis matches;
5. the parameters of Appendix K whose `at:` names one of these norms or
   whose basis matches.

## M.9 Intermediate Representation (IR) addition

`cadl sim-ir` adds the top-level key `purpose` for a file that declares
the extension with `norms: 0.1` and has no error of it; otherwise the
key is absent.

```json
{
  "purpose": {
    "version": "0.1",
    "sources":   [ { "id": "veh38751_sb1246", "title": "…", "kind": "statute",
                     "in_force": { "from": "2028-07-01" } } ],
    "interests": [ { "id": "realtime_contact", "text": "…", "kind": "legal",
                     "holder": "public", "benchmarks": ["m_hotline_late"],
                     "unmeasured": null, "basis": [ … ] } ],
    "norms": {
      "answer_call": {
        "contract": "RESPONDER_HOTLINE",
        "serves": ["realtime_contact"], "serves_from": "contract",
        "basis": [ { "source": "veh38751_sb1246", "provision": "(b)(1)(B)",
                     "role": "direct" } ],
        "basis_from": "norm"
      }
    }
  }
}
```

The values under `norms` are those of M.4 (`serves_from` is `norm`,
`contract`, `power:<id>` or `none`), so that a generator or a viewer
need not read the source again. A runtime that writes a verdict of a
norm to a trace SHOULD write the interests and the basis of the norm
with it, so that one record leads from a violation to the version of
the provision it rests on. The key `basis` of an entry of a decision
record ([Appendix L](./appendix-l-decisions.md)) lists ids of entries of
the record and is not the `basis:` of this appendix.

## M.10 Example

`examples/purpose_av_responder_v1.cadl` and `_v2.cadl` of the reference
implementation are a reduced form of a model of driverless vehicles and
emergency response officials in California. Version 1 rests on Vehicle
Code §38751 as added by AB 1777 (in force from 2026-07-01 until
2028-07-01); version 2 takes effect on 2028-07-01 and rests on §38751 as
re-enacted by SB 1246, which adds the acknowledgement of a geofencing
message within two minutes.

```yaml
  contracts:
    - id: RESPONDER_HOTLINE
      parties: [RESPONDER, MANUFACTURER, REMOTE_OPERATOR]
      serves: [realtime_contact]
      basis:
        - { source: veh38751_sb1246, provision: "(b)(1)" }
      norms:
        - id: answer_call
          kind: obligation
          basis:
            - { source: veh38751_sb1246, provision: "(b)(1)(B)" }
          bearer: REMOTE_OPERATOR
          counterparty: RESPONDER
          trigger: "RESPONDER -> REMOTE_OPERATOR : emergency_call"
          content: "REMOTE_OPERATOR -> RESPONDER : call_answered"
          deadline: 30s

  sources:
    - id: veh38751_ab1777
      title: "Vehicle Code §38751 (AB 1777, Stats. 2024, ch. 682, SEC. 2)"
      kind: statute
      in_force: { from: "2026-07-01", until: "2028-07-01" }
    - id: veh38751_sb1246
      title: "Vehicle Code §38751 (SB 1246, Stats. 2026, ch. 1021, SEC. 5)"
      kind: statute
      in_force: { from: "2028-07-01" }

  interests:
    - id: realtime_contact
      text: "An emergency response official reaches a qualified human in real time"
      holder: public
      basis:
        - { source: sb1246_findings, provision: "SEC. 1(h)" }
      benchmarks: [m_hotline_late]
```

Both versions pass every rule. `cadl amend-diff` from version 1 to
version 2 reports, besides the added norm `acknowledge_geofence` and the
changed effects of `issue_geofence` as structural changes of K.7, that
`acknowledge_geofence` now serves `scene_access` and `realtime_contact`
(M-14), and that `answer_call` and `relay_directive` keep their content
while their basis moves from the AB 1777 version to the SB 1246 version
of §38751 (M-15). If version 2 still cited the AB 1777 version, M-10
would report it: the day of version 2 is the day that version ceases to
be in force. Written as a comment, `# §38751(b)(1)(B)`, the two citations
cannot be told apart.

`cadl purpose-impact purpose_av_responder_v2.cadl --source
veh38751_sb1246 --provision "(d)(2)"` lists the norm `relay_directive`,
the interest `scene_access` with its benchmark, and the parameter
`geofence_deadline`. With `--source veh38750` it follows the delegation
to the regulation `ccr13_av_2026` and lists the norms of the permit
that rest on it.

The full model, with 32 norms over 13 contracts, has been annotated in
the same way in its versions of 2026 and 2028; every norm has interests
and a basis, 25 of them inherited from a contract or a power, and the
comparison of the versions of 2026 and 2028 finds ten norms whose basis
moves to the re-enacted section while their content stays the same.

## M.11 Relation to Appendix K and backward compatibility

The keys of this appendix are not compared by
[K.7](./appendix-k-amendment.md#k7-comparing-two-versions) when either
version declares the extension: they are annotations of the rules, not
rules, and M.7 compares them. Without the declaration they are compared
as before, as any other key. A file that uses none of the keys is read
the same way as before, and its IR does not change.

Declaring the extension never invalidates a file that declares
`norms: 0.1`. Of the rules that are errors, M-1 cannot fire for such a
file, and M-2 to M-4 apply only to the keys of this appendix.

## M.12 Reference implementation status {/* #m12-reference-implementation-status */}

From `cadl` 0.3.52 the reference implementation implements the rules
M-0 to M-13 (`cadl check`), the report of M.6 (`cadl purpose-report`),
the findings of M.7 and the exclusion of M.11 (`cadl amend-diff`), the
impact of M.8 (`cadl purpose-impact`) and the IR addition of M.9
(`cadl sim-ir`). The keys are kept apart from the AST of the norms, as
those of Appendix J. From `cadl` 0.3.56 a record of a violation has the
interests and the basis of the norm (M.9) in `cadl norms-eval` and in
the generated Python and Rego monitors; the event of a violation of the
Solidity monitor gives the id of the norm only. CADL Explorer shows the
report, the impact and the findings from version 1.14.0. Not provided:
matching a provision by its structure rather than by a prefix of its
text.

## M.13 Open questions

1. **Citing a provision.** `provision:` is text, matched by prefix.
   `(b)(1)` and `(b)(1)(B)` match as they should, but a model that
   writes `38805` and `38805(d)` for the same document depends on how the
   author writes. Identifiers with a structure, such as the European
   Legislation Identifier (ELI), the `eId` of Akoma Ntoso, or the
   article, paragraph and item of the Japanese e-Gov law API, would let
   a processor match by structure.
2. **Degree of service.** `serves:` is yes or no. Main and secondary
   purposes, or the contribution of a norm to an interest as measured by
   removing it in a simulation, are not expressed.
3. **Conflicting interests.** Weighing interests that pull apart, such
   as privacy and public safety, is not addressed; how to declare that
   two interests conflict is open.
4. **Periods in force from the source.** `in_force:` is written by the
   author. Where a source publishes its periods in force in a machine-
   readable form, a tool could fetch them from `uri:` and check them.
5. **Transitional provisions.** Contract instances that keep an older
   version under `transitional:` (K.4) rest on the sources of that
   version; M-10 checks only the day of the version.
