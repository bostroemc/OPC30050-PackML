# Style rules

Each rule has a short reason. "SME" marks rules taken from OPC Foundation reviewer comments on
an earlier draft; they come up again and again.

## A. Terms and typography

- **A1** A defined term, and any name defined in a NodeSet (types, *BrowseNames*, *Methods*,
  arguments), is written in italics, except in titles and captions (A9): `*FileType*`. Do not use code font for them. Reason: the
  published style uses italics; code font is a different face. (SME) This applies in tables
  too: a *BrowseName*, field name or argument referred to in a Description, Value or Notes cell
  is italic (`| GroupId | *NodeId* of the created *Group*. |`), never in backticks. Names from
  a mapped specification (xRegistry or JSON member names such as *available* or *registryid*)
  are italic too: *RegistryId* is the xRegistry *registryid*. Code font is only for an inline
  expression or literal that is not a name — `x = a + b`, a path pattern such as
  `/versions/<VersionId>`, a number written in a source syntax such as `1e0`. Boolean values
  are written TRUE and FALSE in plain text, never `true` or `false`.
- **A2** Defined terms are PascalCase with no spaces: *Registry*, *SourceIdentity*, not
  "registry" or "source identity". Older Core parts mix camelCase in; do not copy that. (SME)
- **A3** A term definition is a noun phrase, never a sentence, per IEC rules:
  "catalog of identified *Groups* and their *Resources*", not "A Registry is a catalog…". (SME)
- **A4** Every term, identifier and abbreviation used must be defined in clause 3, in a table,
  or in a cited specification. Check for: identifiers used as if known (*Xid*, *GroupId*),
  abbreviations (ABI). (SME) Clause 3 is generated from the `terms` and `abbreviations` of the
  specification's `manifest.json`; add a definition there as a noun phrase (A3). Applying A2
  creates terms: when "source-authority key" becomes *SourceAuthorityKey*, define
  *SourceAuthorityKey*. When you delete a sentence that defined a term in passing, move the
  definition to clause 3 first. A term whose meaning is lost is an implementer-visible defect,
  even if every *shall* that uses it survives.
- **A5** No `§`. Write "see 6.5" or a cross-reference. (SME)
- **A6** Every table and figure has a caption and is referenced from the text. (SME) Refer to
  a table or figure by its number only, as an empty cross-reference that renders "Table 12":
  "listed in \[](#tbl-registrytype-creategroup-method-result-codes)", not "listed in the
  \[CreateGroup Method Result Codes table](#…)" and not "the table above", "this table" or "its
  Definition table". Do not write "the" before the reference.
- **A7** Do not use italics for emphasis.
- **A8** Italics and casing follow meaning, not spelling. A word is the term only when the
  sentence means the defined thing: replace it with its definition, and if the sentence still
  says the same, it is the term. *Client* in "the *Client* calls *Open*" is the OPC UA client
  application; "client" in "the lawyer's client sends approval" is not, and stays plain and
  lowercase. A term keeps its defined casing wherever it appears, including at the start of a
  sentence and in table cells (*NodeId*, not *nodeId*). Terms include defined terms of any OPC
  specification, *BrowseNames*, argument and field names from a NodeSet, and *StatusCode*
  names. Check every candidate one by one after writing (SKILL.md, Double-checking terms);
  never search and replace.
- **A9** No italics in section titles or in table and figure captions, not even for a term:
  `### CreateGroup`, `*Table - RegistryType Definition*`, not `### *CreateGroup*` or
  `*Table - *RegistryType* Definition*`. The term keeps its defined casing there (A8). This is
  the one exception to A1.
- **A10** A term taken from a specification that is not an OPC specification is declared in
  clause 3 under its own name, with no prefix: an xRegistry *Registry* or *Group* is
  *Registry* and *Group*. The `manifest.json` entry gives a noun phrase definition (A3) and a
  `source` naming the origin (`"xRegistry"`, or `"xRegistry, modified"` when the definition
  is adapted); the origin is in the normative references or the bibliography. A prefix is
  needed only when the name conflicts with an OPC UA term defined in a specification this one
  references — the MTConnect *DataItem* against the *DataItems* of OPC 10000-8 (*DataItemType*
  *VariableTypes*). The prefix names the origin (*MTDataItem*). When any term from an origin
  conflicts, the default proposal is to prefix every term imported from that origin, not
  only the conflicting ones: if 10 terms are imported and 2 conflict, all 10 get the prefix
  (*MTAgent*, *MTDataItem*, …), so the reader sees one consistent set. Adding a prefix is a
  decision for review:
  - Do not rename terms yourself. List each conflict in Flags with the OPC UA term and the
    specification that defines it, and propose the prefix for all terms from that origin
    (naming them), noting that only prefixing the conflicting ones is the alternative.
  - Where a prefix has already been decided (the term is declared prefixed in clause 3), write
    the prefixed term, in italics (A1), wherever the imported concept is meant; the
    substitution test (A8) decides which uses those are.
  - A name written in the origin's syntax — a JSON member, an XML element or attribute, a
    quoted enumeration literal (*registryid*, `category="EVENT"`) — keeps its source spelling
    (A1). *BrowseNames* in the NodeSet are not renamed by this rule (section C).

## B. Normative language

- **B1** A heading never carries "(mandatory)", "(optional)" or "conditionally mandatory".
  What is mandatory is stated with *shall* or by Conformance Units and Profiles. (SME)
- **B2** Optional features are defined by Conformance Units in optional Facets, not by prose
  saying a feature is optional. (SME)
- **B3** A feature that becomes mandatory when a Facet is supported is expressed by putting it
  in that Facet's Conformance Unit — not by prose such as "*X* is Optional, and *XREG-Events*
  requires it". (SME)
- **B4** A *shall* belongs in the definition of the specific *Node* or *Method* it constrains,
  not in a general clause. (SME)
- **B5** Every *shall* must be testable, by the CTT or by inspection. "Shall provide a readable
  specification" is not. If you cannot say how it is tested, it is not a requirement. (SME)
- **B6** Never state what is *not* required. Whatever is not required by a *shall*, a
  ModellingRule or a Conformance Unit is already not required. (SME) This does not cover a
  guarantee that a test can check, even when it is phrased negatively: "a Bad result commits
  no state change", "*Symmetric* is False", "the *Server* emits no *Event*". Keep it, and
  write it as an affirmative *shall* where you can ("…shall leave the state of the *Registry*
  as it was before the call").
- **B7** Never define something by what it is *not* ("is neither a *NodeId* nor a URL",
  "does not replace…"). State what it is. (SME)
- **B8** Error behaviour is given in the Method Result Codes table, with the condition for each
  code. Prose only adds what the table cannot hold.
- **B9** *shall* / *shall not* for requirements, *should* for recommendations, *may* for
  permission, *can* for capability (not normative). Do not use "must", "is required to", "has
  to", or "will".
- **B10** Use active voice with the actor named: "The *Server* shall…", not "It shall be
  ensured that…".
- **B11** A requirement constrains behaviour that a *Client* or the CTT can observe through the
  *AddressSpace*, *Services* or *Methods*. A *shall* about internal implementation — how the
  *Server* persists, caches, repairs or verifies things internally — cannot be tested. Flag it
  as a candidate for removal; do not delete it yourself, and do not reword it to look testable.
- **B12** Do not add, strengthen or weaken requirements while rewriting. Turning "can" into
  "shall", "may" into "shall", or choosing a status code the draft does not name changes the
  specification. When the clause needs one (for example a Result Codes table whose codes the
  draft never named), write the proposal and mark each such row or sentence as **proposed**
  in Flags. Descriptive present tense ("The *Server* binds the snapshot to the *Session*")
  is not a *shall*: keep its verb as written and list it in Flags as "normative intent
  unclear" so the working group decides. Do not convert it.

## C. Modelling — flag, do not fix

These need an editor or modeller. Report them; do not change the NodeSet. The guidance behind
them is OPC 11030 ([reference/OPC-11030.md](reference/OPC-11030.md)); cite its clause in each
flag.

- **C1** A set of *Properties* repeated on several types ("the common attributes also apply")
  should be an *Interface* that those types implement, shown per D9. (SME)
- **C2** A rule that sets a *BrowseName* from an identifier must say where the *NamespaceUri*
  comes from; a *BrowseName* is a *QualifiedName*. (SME; see OPC 10000-18, *AddRole*)
- **C3** A well-known *BrowseName* is defined by declaring it in a type (with a
  ModellingRule), not by prose naming it. (SME)
- **C4** Check whether a *Property* whose meaning is human-readable text should be
  *LocalizedText* rather than *String*. (SME; for fields of a Structure see OPC 11030, 16)
- **C5** The namespace URI and NodeId assignment are defined in the generated namespace annex.
  Remove prose stating them, including "NodeIds are provisional". (SME) This covers only the
  namespace URI and NodeIds. Keep a disclosure that Profile or Conformance Unit URNs are
  provisional or unregistered: nothing generated states it.
- **C6** Names follow OPC 11030, 2: *BrowseNames* are PascalCase, including acronyms
  (*PortMacAddress*, *NodeId*), and use only letters, digits and `_` (and the `<` `>` of a placeholder). *ObjectTypes* and
  *VariableTypes* end in "Type", Structure *DataTypes* in "DataType"; *Enumerations* and
  *ReferenceTypes* have no suffix. A *ReferenceType* is named by a verb from source to target
  (*Organizes*, *HasComponent*). PascalCase and the character rule also apply to Structure
  fields, enumeration values and *Method* arguments.
- **C7** A *ReferenceType* has an *InverseName* only when it is asymmetric, and the
  *InverseName* reads as the inverse of the *BrowseName* (*ComponentOf* for *HasComponent*).
  (OPC 11030, 2.1.3)

## D. Size and shape

- **D1** Scope: at most three sentences. Compare OPC 10000-20 and OPC 10000-18: two each.
- **D2** Overview: at most about a page, with one figure. No requirements.
- **D3** Do not walk through a standard sequence (*FileType* Open/Read/Close, Browse then Read).
  Cite the clause that defines it and state only what this specification adds.
- **D4** An example appears only when the rule is ambiguous without it. One sentence or a short
  block, introduced by "EXAMPLE" or "For example". No worked tutorials with multiple steps.
- **D5** No rationale. If a design choice needs defending, that belongs in a working-group
  document or an informative annex the editor has asked for.
- **D6** No clause that summarises or previews other clauses.
- **D7** Do not re-list in prose what a table already shows (ModellingRules, DataTypes, the
  inherited children of a supertype). "Already shows" means the table as `compose` writes it,
  not as the NodeSet holds it (D13).
- **D8** One Definition table per type. The direct References and Conformance Units of an
  ObjectType, VariableType, DataType, EventType or ReferenceType are rows of its Definition
  table. Remove any separately captioned "*X* References" or "*X* Conformance Units" table and
  the sentence that introduces it. (Generated by older tooling; they duplicate the Definition.)
- **D9** A type that implements an *Interface* lists its References in groups: its own
  declarations first, then for each *Interface* an empty row, the *HasInterface* row
  ("Defined in …") and the members the type carries from that *Interface*. Do not describe
  those members again in the type clause. `compose` (Publisher 1.0.105 or later) writes the
  groups in a bound table from the NodeSet, so such a table no longer needs `table=keep`;
  remove it from a caption that carried it only for this reason, and `compose` replaces an
  older "Applied from *IXxxType*" row with the group. A member belongs to an *Interface*'s
  group when the type declares a child with the BrowseName the *Interface* declares; a member
  of the *Interface* that the NodeSet does not repeat on the type is not listed. If the
  *Interface* is defined in another specification, correct the reference after "Defined in"
  once in the table; `compose` keeps what is written there.
- **D11** In a Definition table, a *Method* row (and a *HasInterface* row) has no DataType or
  TypeDefinition. Those two cells are merged and say where the *Method* is defined:
  "Defined in \[](#sec-…)." for a *Method* of this specification, or "Defined in OPC 10000-5,
  \[](#ref-…)" with the bookmark of the clause for a *Method* from another specification.
  A cell containing only `<` merges into the cell on its left:
  `| 0:HasComponent | Method | 1:Delete | Defined in \[](#sec-grouptype-delete). | < | O |`.
  `compose` (Publisher 1.0.96 or later) writes these rows in bound tables; write them by hand
  only in `table=keep` tables.
- **D10** A DataType Structure table starts with one row naming the *DataType* and its
  supertype, then one row per field with the field name indented by three spaces
  (`|   Effective | 0:DateTime | … |`), as the Publisher generates them. Check hand-written
  Structure tables (no `datatype=`, or `table=keep`) for this; bound ones are generated.
- **D12** A mapping table (xRegistry attribute to OPC UA *Property*, source field to
  *DataType* field) keeps one entry for every member it mapped before. When you merge rows,
  check that each member named in the old rows is named in the new ones. Members such as
  *defaultversionurl* that map to "derived by the protocol" are easy to drop because they
  look like noise, but an implementer needs to know how to treat each one.
- **D13** `compose` does not write every fact of the NodeSet into a bound table. The
  *HasEncoding* references of a *DataType* are left out of the composed table on purpose. For
  a concrete Structure *DataType* whose encodings the specification states, keep the sentence:
  "*X* has *Default Binary* and *Default JSON* encoding *Objects*." Do not delete such a
  sentence as a restatement of the table (D7). The *InverseName* and *Symmetric* rows of a
  *ReferenceType* Definition table are written by `compose` (Publisher 1.0.106 or later; a
  symmetric *ReferenceType* has no *InverseName* row), so a sentence that only restates them
  is a restatement of the table.
