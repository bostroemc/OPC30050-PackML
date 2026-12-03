---
name: opcua-spec-style
description: >-
  Content and style rules for the prose of an OPC UA specification: what belongs in a clause,
  what to leave out, where each requirement goes, and the shape of a type, Method or EventType
  clause. Use it to draft a new clause, or to review or tighten one that is too long, explains
  too much, or reads like a tutorial. WHEN: write or rewrite any normative clause, review a
  draft for style, respond to SME comments on wording, or cut a specification down to size.
  Not for markdown dialect, tables, figures or the build — that is opcua-companion-spec.
---

# OPC UA specification style

A specification tells an implementer what to build and what a test can check. It is not a
textbook, a design rationale or a user guide. The reader already knows OPC 10000-1 to -5 and
any external specification this one maps; do not explain them again.

Rules are numbered in [rules.md](rules.md). Before/after pairs taken from real drafts are in
[examples.md](examples.md); read them before your first rewrite, because the rules alone do
not show how much to cut.

Example cross-references in these files are written `\[](#…)` so that the repository link
check skips them. In a specification, write them without the backslash: `[](#…)`.

## The sentence test

Every sentence in a normative clause must be one of:

1. **A requirement** — *shall*, *should* or *may* on something a *Server*, *Client* or
   companion specification does, that a test could check. It sits in the clause of the
   *Node*, *Method* or *EventType* it constrains.
2. **A definition** — what a type, child, field or argument represents.
3. **Necessary context** — the least needed to read (1) or (2), usually a reference.

Anything else goes. In particular, delete a sentence if any of these hold:

- It restates a referenced specification, a table, the NodeSet, or another clause. Check the
  table as `compose` writes it: if the composed table drops the fact (D13), the sentence stays.
- It explains *why* (rationale, alternatives rejected, history, upstream errata).
- It says what something is *not*, or what is *not* required. A testable guarantee is not this
  case, even in negative form: "a Bad result commits no change" stays (B6).
- It tells a *Client* what it *can* do with standard OPC UA, or what it "therefore" can derive.
- It walks through a standard *Service* or *Method* sequence step by step.
- It previews or summarises other clauses ("This clause first defines…").
- Removing it would not change what anyone implements or tests.

Detail is not the problem; detail that constrains nothing is. A paragraph of ten *shall*
sentences about one *Property* is fine (see OPC 10000-18, *RoleType*). One sentence of
explanation about it is not.

## Where things go

- A requirement lives in exactly one place: the clause of the *Node* or *Method* it
  constrains. A security mode for a *Method* goes in that *Method*'s clause, not a general
  security clause. Do not repeat it elsewhere; refer to it.
- Optional versus mandatory is stated by ModellingRules in tables and by Conformance Units and
  Profiles — never by prose, headings or "(optional)" labels.
- The overview orients: what the model is, which types exist, one figure. Behaviour is
  specified in the type and *Method* clauses, not in the overview.
- Namespace URI, NodeIds and Profiles are generated clauses. Do not write them in prose.

## Clause shapes

**ObjectType, VariableType, DataType, ReferenceType**

1. One sentence: *This ObjectType represents …* (or *DataType*, *VariableType*,
   *ReferenceType*). One sentence, not a paragraph.
2. Paragraphs for behaviour that involves more than one child or is not obvious from the
   table. Omit when there is none. Each sentence passes the sentence test.
3. The Definition table, introduced by one sentence: *\<Type\> is formally defined in
   \[](#tbl-…-definition).* The Definition table holds **everything** about the type's
   declaration: the Attribute rows, **all direct References** of the type (supertype,
   *HasProperty*, *HasComponent*, *HasInterface*, *Organizes*, *GeneratesEvent*, …) and its
   Conformance Units, as consecutive tables under the one caption. There is no separate
   References table or Conformance Units table, and no sentence introducing one — they only
   duplicate the Definition table. A DataType's Structure (fields) table is separate and
   follows the Definition; its field names are indented under the type row (rules.md D10).

   *Interfaces*: the References rows are grouped by where a member comes from. First the
   type's own declarations; then, for each *Interface* the type implements, an empty row,
   the *HasInterface* row citing the *Interface*'s clause —
   `| 0:HasInterface | ObjectType | 1:IXxxType | Defined in \[](#sec-ixxxtype). | < |  |` —
   and under it the members the type carries from that *Interface* (with this type's
   ModellingRules). `compose` (Publisher 1.0.105 or later) writes these groups in a bound
   table, so the table needs no `table=keep` (rules.md D9). The members are described once,
   in the *Interface*'s clause; the type clause says only "The *Interfaces* and their members
   are described in \[](#…)." and adds a paragraph only where this type changes a member (for
   example makes it Mandatory).
4. One paragraph per child **declared by this type** — not inherited children, not children
   from an *Interface* (those are described where the *Interface* is defined). Each starts
   with the child's name and its kind: "The *ResourceId* *Property* …", "The *Labels*
   *Object* …", "The *CreateGroup* *Method* …" (a *Variable* that is not a *Property* is
   "The *X* *Variable* …"). The paragraph never starts with the bare name ("*VersionId*, when
   present, …" is "The *VersionId* *Property*, when present, …"). A placeholder child
   (ModellingRule OP or MP) stands for many instances and takes the plural: "The *\<Group\>*
   *Objects* are …", "The *\<Attribute\>* *Properties* are …". Children described together
   take the plural too: "The *A* and *B* *Properties* are …". For a DataType, one paragraph
   per field: "The *Kind* field …".
   Children whose meaning is fully given by name and table may share one sentence.

**Method**

1. One sentence: *This Method …* (what it does).
2. Requirements on the *Server* and the caller: preconditions, effects, atomicity, security.
3. Signature, Arguments table (one line per argument: what it is).
4. Method Result Codes table — every Bad_ code the *Method* returns and when. Error behaviour
   goes here, not in prose.
5. AddressSpace table, if the dialect needs one.

**EventType**

1. One sentence: *This EventType represents …* / *is raised when …*.
2. When the *Server* shall raise it, and the value of each field it adds or constrains.
3. Definition table. One paragraph per new field.

**Scope** — at most three sentences: what the document defines and for whom. Version
alignment and release status belong in the front matter or changelog.

**Overview** — at most a page: what is being modelled, the main types and how they relate,
one figure. No requirements.

## Modelling guidelines (OPC 11030)

[reference/OPC-11030.md](reference/OPC-11030.md) is OPC 11030 v1.03.04, *UA Modelling Best
Practices*, with its figures. It is how the OPC Foundation expects a model to be built, and it is
the basis for the flags in rules.md section C. Read the clause that applies before you flag a
modelling issue or draft the clause of a new type, and cite it in the flag ("OPC 11030, 7.5"):

| Question | OPC 11030 |
|---|---|
| Is this *BrowseName*, field, enumeration value, *NamespaceUri* or argument named correctly? | 2 |
| Does a change to a released model break existing *Clients*? | 3 |
| Which *StatusCodes* may a *Method* return, and how does it report an application status? | 4, 5 |
| *ObjectType* or *VariableType*; *Variables*, a Structure, a *Method* or an *Event*; arrays or *Objects*; *Enumeration* or multi-state | 7 |
| Should configuration change the *AddressSpace* through *Methods* or writes? | 8 |
| How does the model use or extend another companion specification? | 10, 11 |
| How are Conformance Units and Profiles cut? | 12 |
| How is a *BrowseName* written in text and in *Description* cells? | 13 |
| How is a *Node* deprecated? | 14 |
| Audit *Events*, *LocalizedText* in Structures, well-known static *Nodes* | 15, 16, 17 |

OPC 11030 is guidance, not a requirement: a deviation is a flag for the editor, not an error to
fix. Where it disagrees with rules.md, follow rules.md, which records what OPC Foundation
reviewers asked for, and mention the difference in Flags. One known difference: OPC 11030, 13.2
writes a *BrowseName* in prose with its namespace index ("0:EngineeringUnits"), and A1 writes it
in italics without one (*EngineeringUnits*).

## Procedures

**Drafting.** Write the clause in the shape above. Then apply the sentence test to every
sentence and delete what fails. Then check [rules.md](rules.md) section A (terms and
typography), in table cells as well as prose. Finish with **Double-checking terms** (below).

This skill edits only the markdown. The NodeSet is an input: do not change it, and how it is
produced is out of scope. A table whose caption has `defines=` or `datatype=` (without `table=keep`) is
bound: `compose` refills its rows and Description cells from the NodeSet, so an edit there is
lost. The sentence test and section A apply to those cells too, but report the corrected
wording in Flags as a NodeSet change instead of editing the cell. Unbound and `table=keep`
tables are markdown: edit them directly.

**Tightening an existing draft.** Do not start by deleting.

1. Inventory: list, with where each is:
   - every *shall*, *should* and *may*;
   - every guarantee stated in the present tense or in negative form ("a Bad result commits
     no change", "the *ReferenceType* is not symmetric") — these are requirements (B6);
   - every definition, including a term defined in passing in an overview or introduction
     ("A proxy exposes…; a mirror also hosts…") — these are the easiest to lose, because the
     surrounding sentences fail the sentence test;
   - every row of a mapping table (each xRegistry member, each source field) (D12);
   - every status disclosure (provisional identifiers, draft URNs) (C5);
   - every fact a sentence states that a bound table is supposed to carry: inverse names,
     symmetry, encodings (D13).
2. Relocate: move each to the clause of the *Node* or *Method* it constrains, and each
   definition to clause 3 (A4). Merge duplicates into one statement.
3. Delete everything the sentence test rejects.
4. Reconcile: compare the inventory with the result. Each item is either present, merged
   (say into what), or deliberately dropped (say why — for example, it restated OPC 10000-20).
   No item may disappear silently. Then check terms in the other direction: every term the
   result uses — including each phrase you turned into a PascalCase term under A2 — is defined
   in clause 3, in the clause, or in a cited specification.
5. Report modelling issues (rules.md section C) as flags for the editor. Do not change the
   NodeSet or the type structure to fix them.
6. Double-check terms (below).

While doing this, keep the meaning fixed: do not add, strengthen or weaken a requirement
(B12). Where the draft states internal *Server* behaviour no test can observe, keep it and
flag it (B11): much of an over-long draft is over-specification, and only the working group
can remove it.

Before removing a heading or anchor, search the whole repository for references to it: the
specification and its annexes (CTT annex, Profiles), the other specifications, and tests that
look for heading text. Keep anchors that are referenced, or list each broken reference in
Flags.

Removing, merging or reordering clauses renumbers them, and other specifications cite this
one by clause number ("\[OPC 30460-1](#ref-xreg), 4.9"), which no link check catches. Record
the clause numbers before you start (the numbering follows the heading order, with clauses 2
and 3 generated, so the first heading after Scope is 4). Afterwards, find every citation of this
specification by number in the other specifications and their annexes. Update each one to the
clause that now holds the cited content — not simply the clause with the old title — and list
the changes under **Moved**.

After `compose`, compare each bound table with the NodeSet for facts that the composed table
does not show (D13). State each missing fact in the type clause, or list it in Flags.

When you move a requirement in from a clause you were not asked to rewrite, list its source
location under **Moved** so the editor deletes the original; otherwise it is stated twice.

**Double-checking terms.** This is the last step of every draft and every rewrite, after all
other edits. Read the finished text again, sentence by sentence, in prose and in every table
cell you can edit, and check each word that could be a term (A8). A term is:

- a term formally defined in clause 3 of this specification or of any OPC specification it
  uses (*Client*, *Server*, *Session*, *AddressSpace*, *Registry*);
- a name from a NodeSet: a *BrowseName* (types, *Objects*, *Variables*, *Methods*), an
  argument name or a field name (*FileType*, *GroupId*, *ExpectedEpoch*);
- a *StatusCode* name (*Bad_InvalidArgument*);
- a term taken from a specification that is not an OPC specification, declared in clause 3
  under its own name, or with an origin prefix where review decided one (A10).

For each candidate, decide from the sentence whether the term is meant:

1. Substitute the definition for the word and reread the sentence. If it keeps its meaning,
   the word is the term: italicize it and write it exactly as defined. "The *Client* calls
   *Open*" reads as "the OPC UA client application calls *Open*", so it is the term.
2. If the substitution changes the meaning, the word is the ordinary English word: no italics,
   ordinary casing. In "The lawyer's client sends approval to the plaintiff", "the lawyer's OPC
   UA client application" is nonsense, so "client" stays plain.
3. Check casing in every position — at the start of a sentence, in a heading, in a caption,
   in a table cell and mid-sentence alike. A term is always spelled as defined (*NodeId*,
   never *nodeId*, *Nodeid* or *node id*; *GroupId*, never *groupId*). An ordinary word is
   lowercase except where English capitalizes it.
4. Section titles (headings) and table and figure captions take no italics, even for a term:
   `### GroupType Delete Method`, `*Table - CreateGroup Method Result Codes*`. Check them for
   casing only. (The asterisks around a caption are the caption syntax, not italics inside it.)
5. Where the word means a concept of a specification that is not an OPC specification, check
   that clause 3 declares it with a `source` (A10). If its name is also an OPC UA term of a
   referenced specification (*DataItem*, OPC 10000-8), do not rename it: list the conflict
   in Flags and propose the prefix for every term from that origin (*MTDataItem*, and also
   *MTAgent* although *Agent* does not conflict). If clause 3 already declares the prefixed
   terms, use them.

Do not do this with a search and replace, and do not italicize every occurrence of a defined
word. The same spelling is a term in one sentence and plain English in the next, and only the
sentence tells you which. Where you cannot decide, leave the word as written and list it in
Flags as an ambiguous term.

## Output when reviewing

Give the rewritten text, then:

- **Dropped** — requirements removed, each with its reason.
- **Moved** — requirements relocated, from where to where.
- **Flags** — issues that need an editor or SME decision: modelling (section C), undefined
  terms, requirements that cannot be tested or that constrain internals (B11), anything
  marked **proposed** (B12), broken references, contradictions found, words you could not
  classify as term or ordinary word (A8), name conflicts between an imported term and an OPC UA term,
  with the proposed prefix for all terms from that origin (A10).
