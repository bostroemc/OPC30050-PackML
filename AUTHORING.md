<!-- Written by `Opc.Ua.SpecificationPublisher upgrade`, which refreshes it when a new version
     of the tool ships a new copy. It describes the tool's authoring dialect, so it is the
     tool's to keep current rather than each working group's to maintain by hand.

     Edit it if you want to - it then becomes yours, and the tool will not touch it again.
     Delete it and run `upgrade --write` to take the current copy back. -->

# Authoring this specification

The source of truth for this document is **markdown plus the NodeSet**, not a Word file.
A repository holds as many specifications as its working group publishes together: one
specification is a directory under `source/`, and
`source/<spec>/spec.md` carries its prose, `source/<spec>/manifest.json` its identity and the
clauses nobody should have to retype, and `model/*.NodeSet2.xml` — shared by all of them — the
models. The build produces STS XML, and everything downstream — the online reference, the
search index, the Word rendering — is made from that.

This page is the authoring contract. Some of it is enforced and some of it is not, and it is
worth knowing which as you read. `build` refuses anything the STS cannot carry and reports the
dialect rules on the source line; `Opc.Ua.SpecificationValidator validate` compares the built
document against the NodeSets; `.markdownlint-cli2.yaml` covers hygiene as you type. What none
of them check is the drawing inside a figure, and no rule anywhere checks whether the prose
means what it says. Read those parts as what a reviewer will hold you to.

```
dotnet tool restore                    # once, per clone

dotnet Opc.Ua.SpecificationPublisher compose              # bring the source into line with the model
dotnet Opc.Ua.SpecificationPublisher build                # markdown + NodeSet -> STS XML
dotnet Opc.Ua.SpecificationPublisher publish              # render it and read it

dotnet Opc.Ua.SpecificationPublisher html                 # just the page, while you write
```

`compose` writes: it rewrites your definition tables from the NodeSet, corrects anchors and
every citation of them, adds namespace entries the document needs, and runs your figure
generators. Read the diff — that is the review, and it is why this is a verb you run rather than
something a build does behind you. CI runs `compose --check`, which writes nothing and fails if
the committed source has drifted from the model, so the drift is yours to resolve rather than
something a workflow quietly papers over.

Which tables it touches is your decision, written on the caption rather than typed per run: a
definition table bound with `defines=`, or a field table bound with `datatype=`, is the model's
and is rewritten every time, and a table with no binding attribute is yours and is never touched.
Taking the attribute off is how you take a table back; `table=keep` keeps the binding and stops
only the rewriting. [Node tables](#node-tables) says exactly what is rewritten and what is kept.

While you are writing, `html` is the one to run. It goes from the markdown to the same page
`publish` produces and writes nothing else — no STS, no `NodeIds.csv`, no Word edition — so
it is quick enough to run on every save and leave a browser tab open on. It reports the same
problems: the page is still rendered from the STS, built in memory, so anything that cannot
be carried is missing from what you are looking at rather than hidden until CI.

`build` is not a rule checker, but it is not silent either: anything it cannot carry into
the STS is reported and fails the run, and that covers most of what goes wrong in practice —
a cross-reference with no target, a nodetable naming a type the model does not have. CI runs
these same commands at the same pinned version, so a check that fails there fails here too.
Nothing needs Node, Python, a browser or Office.

## What you write, and what is written for you

Only some of the published document lives in your `spec.md`. The rest is generated,
because it is either identical in every companion specification or derivable from the
model — and a clause a working group cannot edit is a clause it cannot get wrong.

| Clause | Comes from |
|---|---|
| Revision highlights, before clause 1 | `manifest.json` → `changeLog` |
| 1 Scope | **you**, in `spec.md` |
| Use cases, Information model overview, per-type prose | **you**, in `spec.md` |
| 2 Normative references | `manifest.json` → `normativeReferences` |
| 3.1 Overview | the OPC 20020 template + `identity` |
| 3.2 Terms and definitions | `manifest.json` → `terms` |
| 3.3 Abbreviations | `manifest.json` → `abbreviations` |
| Profiles and Conformance Units | `profiles.json`, beside it |
| Namespaces, Annex A | `manifest.json` identity + the NodeSet |
| Every node table | the NodeSet |

### Data lives in manifest.json, prose lives in spec.md

That table is the division, and it is deliberate. Identity, the change log, the normative
references, the terms, the abbreviations and the namespace table are **structured data**: a designation, a title and a
URL are three fields, not a sentence, and the same names are read by the profile database and
checked against the NodeSet. They belong in a file meant for data.

So `spec.md` is not self-contained and is not meant to be. It holds the prose — all of it, in one
file — and the clauses built from `manifest.json` are generated at build time, where the comments
in your `spec.md` mark the positions they land in. Inlining a JSON object into the middle of your
prose would move it somewhere worse, not somewhere better.

Clauses 1, 2 and 3 are mandatory: you write Scope, and the tool writes 2 and 3 whether or not
you ask. A document that is not a companion specification says so in its manifest and gets
neither — see below. Everything else generated is optional and appears only where you ask for it, with a
`clause` directive — the same idea as binding a table to a type with `defines=`:

````markdown
```{clause}
kind: profiles
```
````

`kind` is one of `terms`, `profiles`, `namespaces`, `annex-a`. `terms` is a subclause of clause 3
and goes in its fixed place there, so the directive only switches it on; the rest appear where you
write them. `annex-a` takes `capability-identifiers: true` to add A.2 Capability Identifiers.

There is no `conventions` kind. The Conventions clause was the same words in every companion
specification, and those words are now in OPC 10000-3 — which your normative references already
cite. A `kind: conventions` directive left over from an earlier document is reported, saying
exactly that.

### A document that is not a companion specification

Not everything published through this pipeline has the clause structure OPC 20020 mandates. The
OPC UA Introduction whitepaper, the Conventions document and the template itself carry the same
identity, build from the same markdown and render through the same STS — and none of them opens
with Scope, Normative references and Terms, definitions and abbreviations in that order.

The manifest says so, once, and the three clauses stop being assumed:

```json
  "structure": {
    "scope": true,
    "normativeReferences": false,
    "termsDefinitionsAndAbbreviations": false,
    "frontMatter": false
  }
```

Every key defaults to `true`, so **a companion specification writes nothing here** and gets what
it always got. Turning one off removes the generated clause and the check that goes with it; it
does not stop the document authoring a clause of its own in that position, which is exactly what
OPC 20019 does with Conventions.

`frontMatter` is the Agreement of Use. Deleting `source/agreement-of-use.md` is not the same
statement — the file is shared by every specification in the repository, so a whitepaper that
should not carry a legal notice cannot say so by removing what its siblings need.

Don't edit `source/agreement-of-use.md` or `source/logo-left.*`/`logo-right.*` directly — `upgrade
--write` downloads them from the OPC Foundation and overwrites whatever is there. Name a
co-publisher in `legal.md` at the repository root; see that file for what it does and does not
affect.

`scope` is a check rather than a generator — it is the one mandatory clause no tool can write —
so turning it off only stops the build insisting that clause 1 is Scope. And because `terms` is a
subclause of clause 3, asking for it with a `{clause}` directive while clause 3 is off is reported
rather than silently dropped.

Two consequences worth stating plainly:

- **Do not paste a node table into the markdown.** Write a `nodetable` directive and let it
  be generated. This is the whole reason the document cannot drift from the model.
- **Conformance units are data, not prose.** They live in `profiles.json` beside the prose, because the
  same names also go into the NodeSet as `Category` elements, into the profile database, and
  into the definition table of every type that carries one. A unit the NodeSet carries and
  `profiles.json` does not define is reported; so is a Facet that requires a unit
  nothing defines.

A Facet may of course require something another specification defines, and that is written the
way a BrowseName from another namespace is — with the namespace index in front:

```json
{ "name": "0:Base Info Custom Type System", "group": "Base Information", "optional": false },
{ "name": "3:Machinery Machine Identification Server Facet", "group": "Profile", "optional": false }
```

The prefix is what says the unit is defined elsewhere, so it is not reported as undefined; an
index the namespace table does not declare still is. `group` is required on these and only on
these: a unit this document defines states its group once, on its own definition, and the table
takes it from there, but no such definition exists here to read for one that belongs to another
document. Write `Profile` when the entry is a Facet or a Profile, otherwise the Conformance
Group that document lists it under.

## The change log

A revision says what it changed, issue by issue, in a table bound in immediately before clause 1
under the heading **Revision \<version\> Highlights**. It is generated from `changeLog` in
`manifest.json`:

```json
"changeLog": {
  "tracker": "mantis",
  "issues": [
    {
      "issue": 9833,
      "scope": "Clarification",
      "summary": "Add description on error reporting",
      "resolution": "Updated [](#tbl-somestatemachinetype-start-method-arguments)."
    }
  ]
}
```

| Field | What it is |
|---|---|
| `issue` | the issue number alone — never the address |
| `scope` | exactly one of `Feature`, `Errata`, `Clarification` |
| `summary` | what the issue reported, as free text |
| `resolution` | what was changed, written as a line of `spec.md` would be |

**`resolution` cites the fix the way prose does.** `[](#sec-...)` and `[](#tbl-...)` are filled in
with the clause or table number, so the entry keeps pointing at the right place however the
document is renumbered — and a citation with no target is reported, as it is anywhere else.

**`tracker` says what the numbers are**, once, for the whole document:

| `tracker` | An issue links to |
|---|---|
| `repository` — the default | `<repo-url>/issues/<issue>` |
| `mantis` | `https://mantis.opcfoundation.org/view.php?id=<issue>` |

`<repo-url>` is `identity.repositoryUrl` when the manifest sets it, and otherwise the git `origin`
remote — in CI, the repository the workflow is running in. Set it only where origin would be the
wrong answer: a fork, or a mirror, whose issues live upstream. With neither, the numbers still
print and the build reports that it had nothing to link them under.

The heading takes its version from `identity.version`, so a release candidate whose version is
written `1.05.08 RC1` prints *Revision 1.05.08 RC1 Highlights*. It is front matter: the heading
has no clause number and the table has no caption and no table number, so the log takes no place
in the numbering and nothing can cite it.

The list is this revision's. Empty it when a cycle opens, where `baselineTag` and
`identity.version` are set; an empty or absent list prints nothing, which is right for a first
release.

## Headings carry no numbers

Numbering comes from document order. Write the title only.

```markdown
## Use cases {#sec-use-cases}
### Quality assurance/traceability {#sec-quality-assurance-traceability}
```

Not `## 5 Use cases`. A number in a heading is printed twice by the renderer, and it goes
stale the moment somebody inserts a clause above it. Insert, delete and reorder clauses
freely — that is the point.

Every heading needs an anchor (`{#sec-...}`), because that is what cross-references bind
to. Anchors are stable across renumbering; numbers are not.

**An annex says so on its heading**, and is then lettered rather than numbered:

```markdown
## <Title> Namespace and mappings {#anx-namespace annex=normative}
```

`annex=normative` or `annex=informative` — the value is what the STS records as the annex's
`content-type`, and there is no default because "is this normative?" is not a question a tool
should answer on an author's behalf. Only a top-level heading (`##`) can be one; the clauses
under it are numbered A.1, A.2 from it. Do not write "Annex A" in the title: the letter comes
from position among the annexes, exactly as a clause number comes from position among the
clauses, so inserting one re-letters the rest.

Most companion specifications do not need this — their Annex A is generated, with
`` ```{clause} kind: annex-a ``. It is for an annex the working group writes.

The generated annex takes its letter the same way, from where its directive is written. Put the
directive before the first annex heading and it is Annex A, with the authored annexes lettered
from B; put it after them and it takes the next letter. A directive in the body of the document
still produces an annex, placed ahead of the authored ones.

## The document is one file

Your specification is `spec.md`, all of it. Not a skeleton that reads other files in — the
document itself, in the order it is published, in one file you can open, search, review and diff.

It was not always. Prose used to be breakable out into part files that an `{include}` directive
read back at build time, and `upgrade --write` merges any that are left back into `spec.md` and
deletes them. That migration is a move of text and nothing else: each include is replaced by
exactly what it named, at the heading levels it was written with, which is the same splice the
build used to perform — the STS built before and after the merge is byte-identical.

**Why one file.** A document assembled at build time is not a document anyone can read. A
reviewer following a cross-reference changed files to do it, a diff of the specification was a
diff of a directory, and the file an author opened was a document with holes in it. One file is
also what lets your own markdown editor act as the editor for the whole specification, the way
Word does on the other authoring path — which is the point of all of this.

**What about a very long one?** A companion specification with sixty ObjectTypes is a long file,
and that is the trade being made deliberately: searchable and diffable in one place beats tidy
and scattered. Use your editor's outline view — every clause has a heading and every heading has
an anchor, so the outline is the table of contents.

If `spec.md` still contains an `{include}`, it works, but `upgrade` will merge it away. Author in
one file.

## Cross-references

Two forms, and which one you use depends on whether the *label* is derived.

**A number is derived — so write no label:**

```markdown
... is formally defined in [](#tbl-examplemachinetype-definition).
... as shown in [](#fig-information-model-overview).
```

The renderer fills in "Table 19" or "Figure 6". Writing the number yourself creates a second
copy that nothing keeps in step (`OPC005`).

**A citation of another standard has a stable label — so write it out:**

```markdown
... see [OPC 10000-5](#ref-uapart5).
```

The label must match the entry in `manifest.json` (`OPC006`), and the id must exist there
(`OPC004`).

Anchor prefixes: `sec-` clauses, `tbl-` tables, `fig-` figures, `ref-` normative references.

**An anchor is also a link target in the published HTML.** The page's own ids are positional
(`sec_5-2`, `tbl_14`) and move when a clause is added ahead, so a link from outside the document
uses the anchor instead: `.../index.html#sec-scope` lands on the same clause in every edition.
This is HTML only, and needs `publish` to run on the output of a `build` on the same machine,
which is where the anchors are handed over.

**The generated Profiles clause has anchors too**, so authored text can cite it. They come from
names, not positions, and do not change when a Profile is added:

| Anchor | What it cites |
|---|---|
| `sec-profiles-and-conformance-units` | the clause the `profiles` directive generates |
| `sec-conformance-units`, `tbl-conformance-units` | the Conformance Units subclause and its table |
| `sec-profiles` | the Profiles subclause |
| `sec-profile-list`, `tbl-profile-uris` | the Profile list and its table of URIs |
| `sec-profile-group-<group>` | the subclause for one group of Profiles |
| `sec-profile-<name>`, `tbl-profile-<name>` | one Profile or Facet, and its table |

`<name>` and `<group>` are the name in lower case with every run of other characters turned into
one hyphen: the "Sample Base Server Facet" is `[](#sec-profile-sample-base-server-facet)`.

**A link to anything else is an absolute URL.** `[text](https://...)` is a hyperlink in every
edition. A relative target such as `[text](examples/asset.json)` is not: the published HTML,
Word and STS are not read from the source directory, so the path leads nowhere, and `build`
warns about it. The same holds for the `url` of a normative reference in `manifest.json`.

**Another specification is cited, never linked by path** — including one in the same repository.
`[text](../Other/spec.md#sec-x)` is a relative link like any other and gets the same warning.
List the other specification in `normativeReferences` and cite it as
`[OPC 20021](#ref-other)`, naming the clause in the sentence where one matters: "see
[OPC 20021](#ref-other), 5.2".

### You need not type a table's or figure's anchor

`compose` renames them to the convention — `tbl-` or `fig-` plus a slug of the caption — and
rewrites every citation with them. So write `{#t1}`, cite `[](#t1)`, and let the verb make both
conventional. It is safe because a markdown anchor never reaches the published document: the
build replaces it with the numbered id the STS carries, so nothing outside the repository can be
pointing at one.

**Where the conventional name is taken, the rename is reported and not made.** Two targets
sharing an anchor is the one outcome worse than an unconventional name, because a citation then
resolves to whichever the converter sees first.

That collision is often perfectly legitimate: two clauses carry a table of the same name — an XML
annex and a JSON annex that each define a *Reference* — and only one of them can hold
`tbl-reference`. Say so once, on the caption, and the anchor is left exactly as written and not
mentioned again:

```markdown
*Table - Reference* {#tbl-json-reference anchor=keep}
```

`anchor=keep` is the only value the attribute takes; `anchor=kept` is reported rather than
quietly obeyed. It suppresses nothing else — a citation with no target is still reported — and a
run that keeps some says so in one line rather than repeating the name of every settled anchor.

Reach for it when you have read the report and the name is the one you want. Without it the same
unanswerable line prints on every run, which is how a report stops being read.

## Node tables

A table that documents a type is **bound** to it with `defines=` on its caption. What the
binding does depends on which table it is, and the caption's wording says which:

| Table (caption ends) | `compose` | Validator |
|---|---|---|
| `... Definition` | **rewrites it from the NodeSet** | compares it with the model |
| `... Additional References`, `... Additional Subcomponents`, `... Attribute values for child Nodes` | never touches it: you write it | compares it with the model |
| any table with no binding | never touches it | not checked as documenting a type |

So the definition table is the model's. Its attributes, its supertype, and every reference row
with its NodeClass, DataType, TypeDefinition and ModellingRule are written from the NodeSet, and
a cell you change by hand - `IsAbstract` from `False` to `True`, say - is put back on the next
`compose`. To change it, change the model. Two things in it stay yours: the **order of the
member rows**, which the model has no opinion about, and the **standard the supertype row
cites** ("defined in OPC 40001-1"), which the model cannot always name. Write the caption alone,
with nothing under it, and `compose` fills the table in.

The other three kinds are yours entirely. They make editorial choices the model cannot express -
which references are worth listing, which subcomponents, which values - so nothing generates
them, and the validator reports where what you wrote disagrees with the model.

`compose --check` is the same comparison without the write: it changes nothing and fails when a
definition table is not what `compose` would produce. That is what CI runs.

Taking `defines=` off a table hands it back to you completely: `compose` stops rewriting it,
nothing ties it to the model any longer, and the type no longer counts as documented (`OPC010`). When what
you want is only to stop the rewriting, keep the binding and add `table=keep`, described below.

The definition table looks like this:

```markdown
*Table - ExampleMachineType Definition* {#tbl-examplemachinetype-definition defines=ExampleMachineType}

| **Attribute** | **Value** |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| BrowseName | ExampleMachineType |  |  |  |  |
| IsAbstract | False |  |  |  |  |

| **References** | **Node Class** | **BrowseName** | **DataType** | **TypeDefinition** | **Other** |
| --- | --- | --- | --- | --- | --- |
| Subtype of the 2:MachineryItemType defined in OPC 40001-1 |  |  |  |  |  |
| 0:HasAddIn | Object | 2:Components |  | 2:MachineComponentsType | O |

| **Conformance Units** |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Example ExampleMachineType Basic |  |  |  |  |  |
```

Three things to know about that shape:

**Column spans are trailing empty cells.** Markdown has none, so a cell spanning the rest of
its row is written as one cell followed by empties, and the converter turns the run back into
a span. It reads acceptably on GitHub and needs no syntax other tools do not understand.
Where the heading row names every column, as the References block does, this applies only to a
row holding a single cell, such as "Subtype of ...": on any other row an empty cell at the end
is an empty cell, so a *GeneratesEvent* row keeps its DataType, TypeDefinition and Other columns.

**A span in the middle of a row is `<`.** An empty cell mid-row is just an empty cell, so a cell
that merges into its left-hand neighbour says so with a cell holding only `<`. `compose` writes
one in every Method row, where "Defined in" covers both DataType and TypeDefinition and Other
still follows:

```markdown
| 0:HasComponent | Method | 1:ExampleReset | Defined in [](#sec-examplemachinetype-examplereset). | < | O |
```

The citation is to the clause that binds the Method with `type=` and `method=` on its heading,
under whatever anchor that heading has. With no such clause it is
`sec-<type>-<method>`, and the build reports it as a citation with no target until a clause
declares it. A literal `<` in a cell of its own is written `\<`.

**A cell can hold a list.** A markdown row is one line, so there is nowhere to put the line
breaks a list needs — but a cell already separates things with `<br>`, and a run of `<br>`-
separated items each opening `- ` or `1. ` is read as the list it is meant to be:

```markdown
| Reported when | - the unit is not defined<br>- the Facet requires nothing<br>- the name collides |
| In order      | 1. resolve the NodeId<br>2. read the BrowseName<br>3. compare the two |
```

Bullets need the space after the dash, exactly as they do in prose, so `a value - not a bullet`
stays a sentence. The numbers you write are not read — a list renumbers itself, so `1. 1. 1.`
and `1. 2. 3.` are the same list. Text before or after the run stays an ordinary paragraph, so
an intro line and then the items works. A cell with no markers is a paragraph as it always was.

**Consecutive tables under one caption stay together.** The attribute block, the References
grid and the Conformance Units block are three tables sharing one caption and one number,
which is exactly the `table-wrap` the STS carries. Separate them with a blank line; do not
give them separate captions.

**`---` ends the run.** A blank line does not — it is not a block, and the run only ends when
something that is not a table comes along. So an uncaptioned table that is a table of its own
rather than another block of the one above it says so with a thematic break:

```markdown
| **Attribute** | **Value** |
| --- | --- |
| BrowseName | SomeType |

---

| **Editor Note** |
| --- |
| Something about the type, not part of its definition. |
```

The break prints nothing. It is not a horizontal rule, and it is not an empty paragraph — an
empty paragraph is what an author reaches for otherwise, and it doubles the space between the
two tables. Written anywhere else it is simply ignored, so it costs nothing to use it as a
reading aid in a long file.

**Every table that documents a type gets `defines=`**, not just the definition table -- the
additional references, additional subcomponents and attribute-values tables too. The kind is
read from the caption, so keep the wording (`... Definition`, `... Additional References`,
`... Additional Subcomponents`, `... Attribute values for child Nodes`). Only the first of
those is rewritten by `compose`; on the others the binding is what lets the validator check them.

`OPC009` reports a `defines=` naming a type the model does not declare; `OPC010` reports a
type in the model that nothing defines.

**`table=keep` keeps a bound table as you wrote it.** A definition table — or a DataType field
table, or a Method Arguments table — sometimes has to say something the generator cannot
reproduce: rows grouped differently, a member described in prose, a layout the model has no word
for. `compose` would rewrite it on every run. Taking `defines=` off stops that, but it also says
nothing documents the type, so `OPC010` reports it and the validator stops comparing the table
with the model. Keep the binding and add `table=keep` instead:

```markdown
*Table - ExampleMachineType Definition* {#tbl-examplemachinetype-definition defines=ExampleMachineType table=keep}
```

The table is still bound, so the validator still checks it against the model and the type still
counts as documented. `compose` leaves the table alone. It still says whether the table is what
the model would generate, but as information: a kept table never fails `compose --check`. A kept
caption with nothing under it stays empty. `table=keep` is the only value the attribute takes, so
`table=kept` is reported rather than quietly obeyed.

## Column widths

Tables are laid out by the renderer from what they hold — Word autofits, the browser does the
same — and two kinds of cell are held on one line whatever that costs:

- **every column heading**, and
- **the first column**, which is what a reader scans to find a row.

Both are how a reader navigates rather than what they came to read, so "TypeDefinition" broken
as "Type / Definition", or a BrowseName split down the middle, costs more than any value
wrapping. A cell only qualifies if it would fit in half the table; one that turns out to hold a
sentence is left to wrap like anything else.

Not wrapping is a claim on width, so the set is chosen against a budget: holds are given up —
the widest heading first, the first column last — until what the table demands fits the page.
And a table whose columns hold names longer than any share of the page can set is laid out to
measured widths instead, because a renderer asked to autofit that table widens it until it runs
off the paper.

All of it is automatic. There is nothing to write in the source and nothing to tune, and tables
run 0.6 cm past the right margin, which is where the published specifications have always put
them: a grid of short values does not want the measure that suits a paragraph.

## DataType field tables

A Structure, Union, Enumeration or OptionSet is documented by two tables: the definition table
above, bound with `defines=`, and a field table beside it. The field table *is* derivable — it
is the `DataTypeDefinition` the NodeSet carries — so it is generated rather than merely checked.
Bind it with `datatype=`:

```markdown
*Table - ExampleSetpoints Structure* {#tbl-examplesetpoints-structure datatype=ExampleSetpoints}

| **Name** | **Type** | **Description** | **AllowSubtypes** |
| --- | --- | --- | --- |
| ExampleSetpoints | 0:Structure | Subtype of the 0:Structure defined in [](#ref-uapart5) |  |
|   SP1 | 0:Double | Setpoint 1 |  |
|   SomeVector | 0:Vector |  | Yes |
```

The shape follows the DataType's form and you do not choose it: Structure and Union get
Name / Type / Description, an Enumeration gets Name / **Value** / Description, an OptionSet gets
Name / **Bit** / Description. `AllowSubtypes` appears when the table already has it or a field
needs it, so a Union that never allows one keeps three columns. `Optional` follows the same rule
and sits before `AllowSubtypes`: it appears when a field carries `IsOptional="true"` in the
NodeSet, and says `Yes` on that field's row. Write the caption alone and
`compose` fills the table in; after that it keeps it in step.

Two things differ from `defines=`. Fields are written in the order the `DataTypeDefinition`
declares them, not the order you had — for a Structure that order is the wire format, so the
document disagreeing with the model is a finding rather than noise. And a field's **Description
is yours when the model has none**: every other column is a fact the model owns, but a NodeSet
with no `<Description>` should not silently erase the sentence an editor wrote.

When the model does have a Description, its words win, but **the emphasis is yours**. A cell that
says exactly what the model says and differs only in `*italic*` or `**bold**` is kept as written,
so you can mark terms and BrowseNames without putting asterisks in the NodeSet:
`Read the *SampleValue* *Property*.` against a model that says `Read the SampleValue Property.`
Change a word, or add a link or a code span, and the cell is the model's again. The same holds for
the Description column of a Method's argument table.

Unlike `defines=`, the caption wording is not read, so `... Structure` and `... Values` are
conventions rather than requirements.

## Attribute values

The Value column of an "Attribute values for child nodes" table holds a Node's Value attribute,
and a markdown cell is one line — so a structured value is written with `<br>` between its parts:

```markdown
| 1:SomeMeasurement<br>0:EURange | High: 1000<br>Low: 0 | The range. |
| 1:SomeNumericArray             | 0<br>1<br>2          |            |
```

`Name: value` lines are an object and plain lines are an array, and both are published one line
per part, which is how the OPC tables set a small value. A value with a container inside it — an
EnumValues array of objects — is written as JSON instead, where the punctuation earns its place.
Write it either way: JSON in, lines out, if it is small enough for lines.

Only the first colon divides, so `NamespaceUri: urn:x:2026-08:y` is one field. Unquoted text is a
string unless it is plainly a number or a boolean, so `UnitId: 1234` compares as a number.

**Quotes mark a string.** A line is a field only when an *unquoted* name precedes the colon, so an
array element that contains one has to be quoted or it reads as a field: `"a:b"`. Quote a string
that would otherwise read as a number, too — `Code: "1000"`. The tool re-quotes on the way out
wherever it has to, so what it publishes reads back as the value it started from.

Mixing the two is an error rather than a guess, because a malformed object and an array of
unquoted strings want opposite corrections:

```
line 127: the value names fields on 1 of its 2 lines, but "0" names none.
Every line of an object has to start with "<Name>: "; quote a line that is meant to be a string.
```

## Method clauses

A Method's signature and its argument list are both in the model, on the Method's
`InputArguments` and `OutputArguments`. The binding goes on the **clause heading** rather than on
a caption, because the signature comes before any table there is to hang an attribute on:

```markdown
### ExampleReset {#sec-ExampleReset type=ExampleMachineType method=ExampleReset}
```

Both halves are required and neither means anything alone: a Method's BrowseName identifies it
within the Type that declares it, and two Types may each declare an `ExampleReset`.

That one binding governs two things in the clause. The fenced block after a `**Signature**` line:

````markdown
**Signature**
```
ExampleReset (
  [in]  0:String       Reason,
  [out] 0:Int32        Status);
```
````

and the table whose caption ends `Method Arguments`:

```markdown
*Table - ExampleReset Method Arguments* {#tbl-examplereset-method-arguments}

| **Argument** | **Description** |
| --- | --- |
| Reason | Why the reset was requested. |
| Status | The outcome. |
```

Only those two are touched. The result-codes table below them is not derivable and is left
exactly as you wrote it. Arguments appear in the order they are passed, which is the model's
order and not a presentation choice, and a description falls back to the one already in the
table when the NodeSet carries none — the same rule as a DataType's fields.

Write the `**Signature**` fence empty and the caption bare, and `compose` fills both in.

## Figures

Not every figure is the same kind of thing, so not every figure is checked the same way.

| What it is | Save it as | Checked against the model? |
|---|---|---|
| An address-space diagram | `.drawio` | **yes** — shapes, arrowheads, completeness |
| Any other diagram you draw | `.drawio` + `freeform: true` | no |
| A drawing carried over from a Word master | its original `.vsdx` or `.pptx`, plus the `.svg` a generator renders from it | no — the rendered SVG is opaque |
| A photo, screenshot or artwork from elsewhere | `.png`, `.jpg`, `.svg` | no — it is opaque |
| A sequence or state diagram | `.mmd` | no |

The third row is a **supported steady state**, not a stage of a migration. A working group that
came from Word keeps its Visio and PowerPoint drawings as the source of truth, maps their
extension to a generator, and edits them in the application that drew them; `compose`
re-renders the SVG and both are committed together. Publishing that way is complete and correct.
What it costs is the checking in column three — an exported SVG carries no diagram to read, so
nothing compares its shapes against the model. Moving to a checkable figure later is one line in
`figureGenerators`, and a `.drawio` is one destination for it rather than the only one.

**The Word edition can carry the original.** Publish with `--embed-originals` and a figure whose
`.vsdx` or `.pptx` sits beside its `.svg`, named after it, is embedded in the `.docx` as that
file — so a reader double-clicks the figure and it opens in the program that drew it. It is off
by default because it is a trade: Word draws an embedded object through the old VML preview,
which cannot carry the SVG a picture carries, so the figure on the page becomes a raster
(oversampled to stay sharp in print) and the document grows by the original's own bytes. A
`.vsd` or a `.ppt` is not embedded at all — it is a legacy binary, and the run says so and names
what to save it as.

````markdown
```{figure}
id: fig-information-model-overview
caption: Information Model overview
source: figures/information-model-overview.drawio
```
````

**Name the `.drawio`, and nothing else.** It is the file you draw in, the file the validator
checks, and the only figure file in `source/`. The tool draws it to
`information-model-overview.svg` when it publishes — into `docs/`, along with the rest of the
generated output — and the Word edition draws it in memory. You do not name the SVG anywhere,
you do not run anything to produce it, and nothing writes one back beside your diagram.

The renderer is in the tool. That is what makes the plain `.drawio` the format to standardise
on: it needs no draw.io installation, it works the same on Windows, Linux and macOS, and it
works in CI — so which editor you draw in is your own business. draw.io desktop, the web app at
app.diagrams.net, the VS Code extension, anything that writes the format.

There is nothing to commit but the `.drawio`. The rendered SVG is generated output and lives
with the generated output: `docs/<spec>/figures/`, which the publish workflow commits. Building
locally does not add anything to `source/` and does not dirty your working copy.

The cost is that a pull request changing a figure shows a diff of mxGraph XML rather than the
picture. To see the change, build and publish locally and open
`_work/docs/<spec>/index.html` — or read it on the published site once the branch merges.

A **`.drawio.svg`** — an SVG carrying its own diagram, so the picture and the source are one
file — also still works, and a repository full of them needs no migration. The build leaves one
alone: it is already the figure, drawn by draw.io itself, and re-rendering it would replace
draw.io's picture with this renderer's. In VS Code the Draw.io Integration extension edits one in
place, open, edit, save, with no export step; outside VS Code the plain `.drawio` is the easier
format, which is why it is the one recommended above.

**Renaming a `.drawio` to `.drawio.svg` is not the same thing** and does not work. A `.drawio` is
draw.io's own XML with an `<mxfile>` root; a `.drawio.svg` is a real `<svg>` that happens to
carry that XML in a `content` attribute. Renaming changes neither. It appears to work only
because draw.io editors dispatch on the file name and rewrite the file properly the first time
you save it — until then, the figure renders nowhere: not on GitHub, not on the published site,
and not in the Word edition. `OPC012` reports exactly this.

Compression is fine; draw.io deflates the diagram by default and both the renderer and the
validator inflate it.

**Images are accepted and not argued with.** A `.png` or a plain `.svg` is right for a
photograph, a screenshot, or artwork produced somewhere else. You get one note (`OPC033`)
recording that its shapes cannot be checked and that nobody without the original can correct
it — that is a statement of fact, not a complaint. It is only the wrong choice for an
address-space diagram, where being checkable is the point.

**A figure may be generated from a text source instead.** The requirement is only that the
figure is an SVG; draw.io is one way to get one and a renderer you run is another. Map the
source's extension to a script in the specification's `manifest.json`, and `compose` runs it:

```json
"figureGenerators": { ".puml": "tools/puml-to-svg.ps1" }
```

The script is called as `<script> <source> <svg>` from the repository root and must write the
SVG; `.ps1` and `.sh` are both run, so the choice of language is yours. Only `compose` runs
them — a build reads the committed `.svg` and executes nothing, so it does not matter what is
installed on the machine that builds. Commit the source and the `.svg` together.

A `.drawio` is the exception, and the reason it is an exception is the same reason the rule
exists. The rule is about a build not depending on what a particular machine has installed; the
draw.io renderer is inside the tool, so a build that draws one is not shelling out to anything
and cannot come out differently on somebody else's machine. Naming a generator for `.drawio`
anyway overrides it — a working group with the draw.io CLI installed and a reason to prefer its
output is not argued with — and then the usual rule applies and only `compose` runs it.

Where the renderer is not the same program on every platform — a Visio drawing is rendered by
Visio on Windows and by LibreOffice elsewhere — name one per platform instead:

```json
".vsdx": { "win": "tools/office-to-svg.ps1", "default": "tools/office-to-svg.sh" }
```

The keys are `win`, `linux`, `mac` and `default`. This is written down rather than worked out
from the machine, so that it is the same for every author and there is nothing to change after
a clone. Renderers do differ, so a figure someone regenerates on the other platform can come
back as a whole-file diff — worth knowing, and the reason a group that is entirely on one
platform should just name one script.

**A diagram that names nothing in the model is left alone.** The notation only governs
figures that depict the address space, and the validator works out which those are: a shape
carrying a NodeId, or simply labelled with a BrowseName the model declares, opts the figure
in. One that names nothing gets a note (`OPC034`) suggesting `freeform: true`; adding it
makes the note go away and states the intent for the next reader.

### Draw it yourself; the validator checks it

You compose the figure in draw.io. Nothing is generated over the top of it and the layout is
entirely yours — a person makes a better diagram than a layout algorithm does.

What the validator enforces is the part that is not a matter of taste. OPC UA gives every
NodeClass a shape and every reference type an arrowhead, and **they are normative**. A wrong
shape or arrowhead makes the document state something about the model that is not true.

| NodeClass | Shape | | NodeClass | Shape |
|---|---|---|---|---|
| Object | rectangle | | ObjectType | rectangle **+ shadow** |
| Variable | rounded rectangle | | VariableType | rounded rectangle **+ shadow** |
| Method | ellipse | | DataType | hexagon **+ shadow** |
| View | trapezoid | | ReferenceType | chevron **+ shadow** |

| Reference | Arrowhead | | Reference | Arrowhead |
|---|---|---|---|---|
| HasSubtype | hollow double block | | HasEventSource | hollow block |
| HasTypeDefinition | filled double block | | HasInterface | hollow block, dashed |
| HasComponent | single crossbar | | Hierarchical | open arrowhead |
| HasProperty | double crossbar | | Asymmetric | filled block |
| HasAddIn | open arrowhead | | Symmetric | filled block at both ends |
| | | | OneWay | filled block, dashed |

`HasAddIn` and a plain hierarchical reference are drawn identically, so the picture cannot
distinguish them and neither can the checker. `opcReferenceType` is what says which one you
meant, and both are accepted against that arrowhead.

### The palette is the only way in

`source/figures/uashapes-library.drawio.xml` is a draw.io **shape library**. Import it once and
the eight NodeClasses and eleven reference types appear as a palette in the shapes panel; you
drag out the one you want and type the BrowseName into it.

It is not a diagram you copy cells from, and there is nothing to type by hand. Each shape is a
compiled stencil taken from the OPC Foundation's Visio master — the geometry is a base64 blob
inside the style, so a shape is either the notation's shape or it is not one, and there is no
near-miss to argue about. The validator compares the same way: byte-for-byte against the
palette entry, not against a description of it.

**In the draw.io desktop app or the web editor**, *File ▸ Open Library from ▸ Device*, and
choose the file. It appears at the top of the shapes panel, above Scratchpad, and stays open
until you close it.

**In VS Code**, add it through the shapes panel of the Draw.io Integration extension the same
way. The extension also has a `hediet.vscode-drawio.customLibraries` setting that would load
the palette automatically, and this repository deliberately does not ship one:

```json
"hediet.vscode-drawio.customLibraries": [
  { "entryId": "opcua", "libName": "OPC UA",
    "file": "${workspaceFolder}/source/figures/uashapes-library.drawio.xml" }
]
```

`${workspaceFolder}` is the *first* folder VS Code has open, which is the repository only when
you opened the repository. Open a parent directory, or add it to a multi-root workspace, and
the path resolves to nothing — and the extension does not guard the read, so the editor comes
up **blank** with no error to explain it. Set it in your own user or workspace settings if you
want it; it is not something a repository should do to everyone who clones it.

The library is written by the tool, like `AUTHORING.md` and the workflow are: `upgrade` puts
the current one in place, so a correction to the notation arrives with a tool release rather
than as a file somebody has to re-import in every repository. Edit it and it becomes yours,
`upgrade` stops refreshing it, and `OPC019` reports once that the notation this repository
draws with is no longer the notation the tool ships.

A **drop shadow marks a type** — all four type NodeClasses carry one, no instance does. It is
no longer what identifies them, though: each palette entry carries its own identity, so an
ObjectType is recognised as an ObjectType whatever the page is doing to shadows. **Format ▸
Diagram ▸ Shadow applied to the whole page** is now a cosmetic defect rather than a
correctness one — every shape renders shadowed and a reader can no longer see which are types.
`OPC018` still reports it.

Only the notation-bearing properties are compared. Routing, waypoints, exit and entry
points, spacing, colour — all yours, all ignored by the checker.

**Naming a box.** Give it the BrowseName as its label and the validator resolves it:

```
ExampleMachineType    a type this document declares
2:MachineryItemType   a type from another specification, with its namespace prefix
```

For a box whose label you expect to reword, attach the NodeId instead — draw.io's *Edit
Data* (right-click ▸ Edit Data), key `opcNodeId`. The NodeId then identifies the box no
matter what it says. If you set both, they must agree (`OPC017`).

**Naming an edge.** Set `opcReferenceType` on it via Edit Data — `HasSubtype`,
`HasComponent`, and so on. An edge with no reference type is a line whose meaning nobody
stated, and in this notation the arrowhead *is* the meaning, so it is reported (`OPC014`).

**Optional scaffolding.** Seeding a `.drawio` from the model — shapes and arrowheads already
correct, for you to rearrange — is planned as a `seed-figure` verb on the tool. Until it
lands there is no scaffolding: start from an empty canvas and drag the shapes out of the
palette. It was always a convenience rather than the workflow.

### What is checked

| | |
|---|---|
| `OPC013` | a shape against the palette entry for the NodeClass of the node it names |
| `OPC014` | an edge's arrowheads against its reference type, and edges with no reference type |
| `OPC016` | no box names something the model has never heard of |
| `OPC017` | a box's label agrees with the node its NodeId identifies |
| `OPC018` | page-level shadow, which makes every shape look like a type |
| `OPC019` | this repository's copy of the shape library is not the one the tool ships |

Compression is fine — draw.io deflates the embedded diagram by default and the validator
inflates it. `OPC012` fires only when there is no readable diagram at all, or when a file
named `.svg` is really plain draw.io XML and so renders nowhere.

### Free-form figures

Not every diagram depicts an address space. A workflow, a deployment sketch, a state
machine, a conceptual overview — the OPC UA notation does not govern any of them, and
forcing it on them would be nonsense. Mark those exempt:

````markdown
```{figure}
id: fig-ordering-workflow
caption: Ordering workflow
source: figures/ordering-workflow.drawio
freeform: true
```
````

A free-form figure is skipped by every rule above. It must still be a `.drawio` or `.mmd`
in this repository — an editable source is not the same requirement as the notation, and
that one does not lapse.

## Prose conventions

- **One paragraph per line.** Do not hard-wrap. A reworded sentence should be a one-line
  diff, not a reflowed block.
- ***Italics are semantic.*** `*Term*` marks a defined term or an OPC UA term and feeds the
  term index. Do not use italics for emphasis.
- **Mind the space.** `*Nodes *and` and `the* optional Nodes *under` both render a literal
  asterisk and lose the term (`OPC020`). `--fix` corrects them.
- **No raw HTML** (`OPC007`), with one exception: `<br>` is a hard line break, and `<br/>` and
  `<br />` are the same thing. It is the only one, because a paragraph is one line here — the
  two-trailing-spaces convention has nowhere to live — and a cell holding four sentences that
  belong on four lines has no other way to say so. It becomes a real break in the STS, the page
  and the Word edition, not the literal text `<br>`. Anything else markdown cannot express is a
  conversation about the dialect, not a place for a `<table>`.
- **Angle brackets are otherwise literal.** `<SUBJECT>` reads as a placeholder prompt and `a < b`
  as a comparison, in the source and in the published document alike.
- **Do not link `reference.opcfoundation.org`** (`OPC030`). Cite `OPC 10000-N`; the
  generated clauses carry the addresses.

## The rules

`--list-rules` prints the current set. They grow over time; the identifiers are stable, so
a rule is never renumbered and a finding can always be cited.

| Range | Concern |
|---|---|
| `OPC001`–`OPC011` | structure and dialect — the converter cannot proceed |
| `OPC012`–`OPC019` | figures — notation conformance and agreement with the model |
| `OPC020`–`OPC024` | markdown hygiene — mostly `--fix`able |
| `OPC030`–`OPC032` | content policy and model agreement |

Severity is `error` when the converter would fail or produce something quietly wrong,
`warning` when it is legitimate but probably not intended, `note` for cosmetics. Only errors
fail the build.

## What runs when

| Event | What happens |
|---|---|
| Pull request | markdownlint + the rule checker. Findings appear inline on the changed lines, via code scanning. Errors fail the check. |
| Push to `main` | `compose --check`, then the STS XML is built and committed to `artifacts/`. |

`compose --check` fails the push when the committed source has drifted from the model — a
definition table the NodeSet no longer agrees with, an anchor off the convention, a figure whose
source is newer than its `.svg`. Nothing is rewritten for you: run `compose` locally, read the
diff, and commit it. The workflow never writes source.

A finding on a line you did not touch still appears in the checks tab and in the job
summary — code scanning only annotates lines within the diff, which is a GitHub constraint,
not a judgement about which findings matter.

## Seeing what your draft changes

Name the tag of the last published release in `manifest.json`:

```json
"baselineTag": "v1.05.3"
```

and every publish — yours and CI's — produces a **redline**: what this draft changes about that
edition. Two of them:

- `docs/<spec>/diff.html` — the page, with added words underlined, removed words struck
  through, and a bar in the margin of every clause, row and figure that moved. Works everywhere,
  and it is committed and served alongside the document, so reviewers get a URL rather than a
  build to run.
- `artifacts/<doc>.diff.docx` — the same comparison as Word's own tracked changes, which
  is what a working group marks up: comment, accept, reject, change bars. Needs Word, so
  Windows only; produced by `tools/word-compare.ps1` in this repository rather than by the tool.

**Set it once, when a cycle opens**, next to `identity.version`. That is the whole point: a cycle
is many commits long and no reviewer can reconstruct it by reading commits, so the compare point
belongs to the document rather than to a command somebody has to remember to type. A manifest
naming no tag produces no redline and no mention of one.

**A tag, not a commit.** A tag is the only form that means anything to whoever reads the page —
it is what the banner prints. And the committed `artifacts/<doc>.xml` cannot answer this question
at all: CI rebuilds and recommits it on every push to `main`, so it is the *last push*, not the
last release.

**The tag is taken as written.** Nothing reads anything into its name, into what it points at, or
into whether it is in this branch's history — tag a release wherever your working group tags
releases. If the tag is there the documents are compared; if it is not, that is said and the
document publishes without a redline. Nothing here fails a build.

### One-offs

| | |
|---|---|
| `--baseline-tag <ref>` | another tag, for one run |
| `--baseline <file>` | an STS outright — an edition not in this repository's history, such as the document a migration came from |
| `--diff` | compare against the committed `artifacts/<doc>.xml`, which locally is your last push's build: "what have I changed since then" |

### Why not just diff the two renderings

Because the numbers in this document are derived. You write no clause numbers, no table numbers
and no figure numbers — they come from position, so inserting one clause renumbers every clause,
table and figure after it, and every cross-reference to them. A text diff of two renderings
reports the whole second half of the document as changed, and the one paragraph you actually
rewrote is somewhere in it.

The redline compares document to document instead: a clause is matched to a clause by what it
says, and its number is simply not part of the comparison. Insert a clause and you see one
inserted clause.

The Word half gets there differently, because it really is Word comparing two renderings — but
it lands in the same place. Every number in the `.docx` is a field, put there so the document
renumbers itself when somebody edits it, and Word is told to pass over the fields. So adding one
table marks the table, and not the hundred citations whose printed number moved with it. If the
renumbering is what you are reviewing — what a reordering did to the cross-references — ask for
it with `publish --diff --diff-numbering`, or run the script by hand with `-IncludeNumbering`.

The numbers on the page are this draft's, not the published edition's. That is the only sane
choice — they are the numbers the document will have — but it is why the page says so at the
top, and why it is a page of its own rather than marks on the specification.

## Getting from the rendering back to the source

Every clause, table and figure in the published page carries a 📝 beside its
heading. It opens what was written to produce it:

- **reading the page from your checkout** — the markdown file itself, in your editor, at the
  line. VS Code needs nothing installed; the first click asks the browser for permission to
  open it, and there is a box to stop asking. `--editor` selects a different one —
  `vscode-insiders`, `vscodium`, `cursor`. Visual Studio has no URL scheme of its own and is
  not among them.
- **reading it on the published site** — the source on GitHub, at the same line, pinned to
  the commit that build read rather than to a branch that has moved since.

Nothing is baked into the page: where the link goes is worked out when you open it, from
where you opened it. So the same file works from a clone and from the site, and cloning the
repository and opening `docs/index.html` gives you links into *your* copy.

**A generated clause has one too**, pointing at whatever decides what it says rather than at
prose it does not have — and the tooltip names the file, so landing in JSON is never a
surprise:

| Clause | Opens |
|---|---|
| Revision highlights | `manifest.json`, at `changeLog` |
| 2 Normative references | `manifest.json`, at `normativeReferences` |
| 3.1 Overview | `manifest.json`, at `identity` |
| 3.2 Terms and definitions | `manifest.json`, at `terms` |
| 3.3 Abbreviations | `manifest.json`, at `abbreviations` |
| Conformance Units, and its table | `profiles.json`, at `conformanceUnits` |
| Profiles, and the URI table | `profiles.json`, at `profiles` |
| One Facet's subclause | `profiles.json`, at **that Facet's own entry** |
| Namespaces | `manifest.json`, at `namespaces` |
| Annex A | the `{clause}` directive that asked for it |

So every heading in the document carries a 📝. That is deliberate: a clause with no link is
indistinguishable from a feature that has stopped working.

Links come from a map `build` writes beside the STS, and `html` writes beside the page. It is
not committed, so a document rendered from the artifacts alone simply has no links; nothing
else changes.
