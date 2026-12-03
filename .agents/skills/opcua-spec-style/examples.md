# Before and after

"Before" is text from real drafts that an OPC Foundation reviewer rejected or that breaks the
rules. "After" is how a base-committee part handles the same job (OPC 10000-18, -20), or a
rewrite in that style. Rule numbers refer to [rules.md](rules.md).

How much changes is part of the lesson. A clause of several paragraphs often becomes one or two
sentences. That is the expected outcome, not too much cutting. Requirements are the exception:
they are moved and merged but never silently dropped.

---

## 1. Scope

**Before** (four paragraphs; first and last shown)

> xRegistry is a specification for metadata registries. A registry organizes related
> *Resources*, such as schemas, message definitions, or Thing Descriptions, into *Groups*. A
> *Group* can also stand for a real-world entity; the xRegistry Endpoint Registry, for example,
> represents each endpoint as a *Group*. […]
>
> This specification aligns with release candidate `v1.0-rc4` of the xRegistry Core and Events
> specifications […]. For each entity, it uses separate OPC UA *EventTypes* for setting or
> changing and for removing deprecation metadata, but maps both to the same xRegistry event
> type; only the companion update event carries `Changed`, when included […]. For this Release
> Candidate, the event interaction clause applies the upstream correction to the v1.0-rc4
> companion-event rules […].

**After**

> This specification defines an OPC UA *Information Model* that represents an xRegistry
> (see xRegistry Core) in the *AddressSpace*. It defines the base *ObjectTypes* for
> *Registries*, *Groups*, *Resources* and *Versions*, the *Methods* that create and delete
> them, the *EventTypes* that report their changes, and *DataTypes* for typed access to
> registry documents. Domain companion specifications derive concrete subtypes of these types.

Core (OPC 10000-20): "This part of the OPC Unified Architecture defines an Information Model.
The Information Model describes the basic infrastructure to model file transfers."

**Why** D1. Scope says what is defined. A tutorial on xRegistry, event-mapping edge cases and
upstream errata are not scope; the edge cases belong in the clauses they constrain.

---

## 2. Overview that previews, and re-explains the notation

**Before**

> This clause first defines the notation of the *AddressSpace* figures, shows how the
> folder-and-file structure of a registry maps to the *AddressSpace*, relates the model to the
> three xRegistry representations, and states the baseline for a *Client* and a *Server*. It
> then introduces the registry entities, […]
>
> The *AddressSpace* figures use the OPC UA graphical notation of OPC 10000-3, Annex C. An
> *Object* is a rectangle, a *Variable* is a rounded rectangle, a *Method* is an ellipse, […]
> `HasSubtype` has two hollow triangular markers pointing toward the supertype. […]

**After**

> The figures in this document use the graphical notation defined in OPC 10000-3, Annex C.

The first paragraph is deleted.

**Why** D6 (previews), restating a referenced specification. The reader already knows Annex C.

---

## 3. Rationale and rejected alternatives

**Before** (clause "Collection ordering", three paragraphs)

> xRegistry *Group*, *Resource*, and *Version* collections are unordered maps keyed by
> identifier. xRegistry Core prescribes no stored order for their entries. […]
>
> OPC UA `OrderedListType` assigns a position to each entry (see OPC 10000-5, 6.10). That type
> would add ordering semantics that these collections do not have, so the model uses folders
> instead. The Browse order of a folder is chosen by the *Server* and carries no meaning.
>
> A *Client* that needs a presentation order can sort `Browse` results locally by an attribute
> it reads […]. A domain or *Server* that needs a deterministic order may add its own index
> *Property* to the entities; the base model does not define one.

**After** — the clause is removed. If the working group wants the point made, one sentence in
the child paragraph of the folder:

> The order of the entries returned by *Browse* has no meaning.

**Why** D5 (why folders and not `OrderedListType`), B6 and B7 (no order, no index defined),
"a *Client* can" sentences. None of it changes an implementation.

---

## 4. Telling the Client what it can do

**Before**

> A *Client* that needs a document follows the `FileType` read sequence. Because the logical
> *Resource* and each *Version* are `FileType` *Objects*, any OPC UA *Client* that can browse
> folders and read a file can read the document of the default *Version*. A registry-aware
> *Client* can also browse `Versions` to read an exact *Version*. The logical *Resource* and its
> default *Version* expose the same bytes, but they have distinct `NodeId` and `Xid` values […]

**After** — deleted. The facts that matter are already requirements elsewhere: the *Resource*
is a *FileType* (the type table), and its content is the content of the default *Version* (the
*ResourceType* clause).

**Why** "a *Client* can" sentences are consequences of the model, not rules for it.

---

## 5. Walking through a standard sequence

**Before**

> The document of a *Resource* or *Version* is the content of the *Object* that represents the
> entity. That *Object* is an instance of a `ResourceType` subtype, and `ResourceType` is a
> subtype of `FileType`. A *Client* therefore reads the document with the standard `FileType`
> *Methods* (see OPC 10000-20, 4.2):
>
> 1. Call `Open(mode = Read)` on the *Object*. The call returns a `fileHandle`.
> 2. Call `Read(fileHandle, length)` one or more times […]
> 3. Call `Close(fileHandle)`.
>
> When `Open` succeeds on a logical *Resource*, the *Server* pins the handle to the *Version*
> that is the default at that moment. A later change of the default *Version* affects only
> later `Open` calls, not an existing handle.

**After** — in the *ResourceType* clause, as a behaviour paragraph:

> When *Open* is called on a logical *Resource*, the *Server* shall associate the returned
> *fileHandle* with the *Version* that is the default *Version* at that time, until *Close*.

**Why** D3. Only the one sentence that adds to OPC 10000-20 survives, and it becomes a *shall*
in the clause of the type it constrains (B4).

---

## 6. ObjectType clause

**Before** (prose of *RegistryType*, shortened)

> `RegistryType` is a subtype of `FolderType` and is the *Registry* root. `RegistryId`, `Xid`,
> `Epoch`, `CreatedAt`, `ModifiedAt`, `SpecVersion`, and the raw `Capabilities` `FileType` are
> `Mandatory` declarations. The `XREG-Registry` Conformance Unit requires readable values and a
> readable effective `Model` `FileType`. […] `CapabilitiesInfo` is an optional partial
> convenience view under `XREG-Capabilities`. The common attributes of \[](#…) also apply.
>
> `EventSourceUrl` is an `Optional` declaration in `RegistryType`, and `XREG-Events` requires
> it. It identifies the *Registry* root in an event envelope. The root's `NodeId` identifies it
> in the *AddressSpace*. Its `Xid` identifies it within the registry. The OPC UA endpoint
> identifies the connection endpoint.
>
> […] Each file *Object* exposes the inherited mandatory `FileType` *Properties* `Size`,
> `Writable`, `UserWritable`, and `OpenCount`, and *Methods* `Open`, `Close`, `Read`, `Write`,
> `GetPosition`, and `SetPosition` […]. The presence of `Write` does not grant write access.
> […] An xRegistry model document and an OPC UA `DataTypeDefinition` serve different purposes.

**After** (shape only; table omitted)

> This *ObjectType* represents the root of a *Registry*.
>
> *(no behaviour paragraph: nothing here involves more than one child)*
>
> *RegistryType* is formally defined in \[](#tbl-registrytype-definition).
>
> *[Definition table: Attribute rows, then all References rows, then Conformance Units rows,
> under the one caption. No separate References or Conformance Units table.]*
>
> *RegistryId* is the xRegistry `registryid` of the *Registry*.
>
> *SpecVersion* is the version of xRegistry Core that the *Registry* implements.
>
> *Capabilities* contains the xRegistry capabilities document of the *Registry*
> (see xRegistry Core).
>
> *CapabilitiesSnapshot* contains the standard fields of the capabilities document as a
> *RegistryCapabilitiesSnapshotDataType*, taken from the same revision as *Capabilities*.
>
> *Model* contains the effective xRegistry model document of the *Registry*.
>
> *EventSourceUrl* is the absolute URL that identifies the *Registry* in *Events*
> (see \[](#sec-xregistryeventtype)).
>
> *\<Group\>* are the *Groups* of a *Registry* that has one *GroupCollection*.
> *\<GroupCollection\>* are the *GroupCollections* of a *Registry* that has more than one.
>
> *CreateGroup* and *GetOrCreateGroup* are defined in \[](#…) and \[](#…).
>
> *TypedAccess* provides typed access to the registry documents (see \[](#…)).

**Why** D7 (re-listing ModellingRules and inherited *FileType* children), B3 ("Optional, and
*XREG-Events* requires it": put it in the Conformance Unit), B7 (four sentences on what
identifies what else), B6. *Xid*, *Epoch* and the other children come from
*IRegistryEntityType* and are described in that *Interface*'s clause, not here.

Core (OPC 10000-20, *FileType*): "*OpenCount* indicates the number of currently valid file
handles on the file." One sentence per child, saying what it means.

---

## 7. Method clause, with the requirement in the right place

**Before**

> This *Method* creates a new *Group* in a *Registry* with one *Group* collection. Its `GroupId`
> is the `String` identifier assigned to the source identity. The `BrowseName` of the created
> *Group* is a `QualifiedName` whose `Name` component is this value. Creating a *Group* that
> already exists is an error. A caller that needs idempotent creation uses `GetOrCreateGroup`
> instead. On a *Registry* with multiple *Group* collections, the *Server* shall reject an
> unqualified call with `Bad_InvalidArgument`; the caller instead uses an operation that
> selects the collection. The *Server* shall accept this *Method* only over an OPC UA
> *SecureChannel* using `MessageSecurityMode` `SignAndEncrypt`.
>
> *(signature, arguments; no result codes table)*

The same security rule was also stated in a general "Registry access and security" clause.

**After**

> This *Method* adds a *Group* to a *Registry* that has one *GroupCollection*.
>
> The *Server* shall create the *BrowseName* of the new *Group* from the xRegistry
> *NamespaceUri* and *GroupId*.
>
> The *Server* shall reject a call that is not made over a *SecureChannel* with
> *MessageSecurityMode* *SignAndEncrypt*.
>
> *(signature, arguments)*
>
> | **Result Code** | **Description** |
> |---|---|
> | Bad_InvalidArgument | The *Registry* has more than one *GroupCollection*. |
> | Bad_BrowseNameDuplicated *(proposed)* | A *Group* with this *GroupId* already exists. |
> | Bad_SecurityModeInsufficient *(proposed)* | The call was not made with *MessageSecurityMode* *SignAndEncrypt*. |
>
> Flags: the draft says creating an existing *Group* "is an error" and requires
> *SignAndEncrypt* but names no code for either; the two codes marked *proposed* need SME
> confirmation (B12).

**Why** B4 (the security rule is stated here and deleted from the general clause), B8 (error
cases go in the table), C2 (the *BrowseName* rule names its namespace), "a caller that needs…"
is advice to the *Client*.

Core (OPC 10000-18, *AddRole*): "The combination of the NamespaceUri and RoleName parameters
are used to construct the BrowseName for the new Node. … The Client shall use an encrypted
channel and shall provide user credentials with administrator rights … when invoking this
Method on the Server."

---

## 8. Saying what is not, or what is not required

**Before**

> `CapabilitiesInfo` is not required by `XREG-Registry`.

> An xRegistry `xid` identifies an entity relative to the selected *Registry*. It is neither an
> OPC UA `NodeId` nor an endpoint URL.

> […] it does not replace the *Object*'s *NodeId*, the registry *Xid* or the OPC UA endpoint
> identity.

**After**

> *(first: deleted; the Conformance Unit table already says which unit requires it)*

> *Xid* is the xRegistry `xid` of the entity, relative to the root of its *Registry*.

> *(third: deleted)*

**Why** B6, B7. If the positive statement is precise, the negative one adds nothing.

---

## 9. Conditional mandatory, and labels in headings

**Before**

> ### Registering a resource (optional)
>
> `EventSourceUrl` is an `Optional` declaration in `RegistryType`, and `XREG-Events` requires it.

**After**

> ### Registering a Resource
>
> *(EventSourceUrl: ModellingRule Optional in the table; listed in the XREG-Events Conformance
> Unit in profiles.json; no prose)*

**Why** B1, B2, B3.

---

## 10. Dense is not the same as verbose — keep this

From OPC 10000-18, *RoleType*:

> If the *ApplicationsExclude* *Property* has a value of *TRUE* then all *ApplicationInstance*
> *Certificates* included in the *Applications* *Property* shall be excluded from this *Role*.
> All other *ApplicationInstance* *Certificates* shall be included in this *Role*. The default
> value of the *ApplicationsExclude* *Property* shall be TRUE if the *Applications* *Property*
> has an empty array.

Every sentence is a testable rule about one *Property*, in that *Property*'s paragraph. Long
clauses made of sentences like these are correct. Do not cut them to make the clause shorter.

---

## 11. DataType and EventType shapes from Core

DataType (OPC 10000-18, *IdentityMappingRuleType*): one sentence of what the structure
represents, the table, then one paragraph per field or field value:

> The *IdentityMappingRuleType* structure defines a single rule for selecting a
> *UserIdentityToken*. […]
>
> If the *criteriaType* is *Thumbprint*, the *criteria* is a thumbprint of a user
> *Certificate*. For this criteria, the thumbprint shall be encoded as a hexadecimal string
> with upper case characters and without spaces.

EventType (OPC 10000-18, *RoleMappingRuleChangedAuditEventType*):

> This *Event* is raised when a mapping rule for a *Role* is changed. […] It shall be raised
> when the *AddIdentity*, *RemoveIdentity*, […] *Method* causes an update to a *Role*.
> […] This *EventType* inherits all *Properties* of the *AuditUpdateMethodEventType*. Their
> semantics are defined in OPC 10000-5.

When a draft keeps an *EventType*'s "when is it raised" rules in a separate behaviour clause,
move them into the *EventType* clause.

---

## 12. Terms defined in passing

**Before** (opening of the Federation overview clause)

> Federation lets a *Server* expose a *Resource* hosted by another *Registry*, called the
> origin *Registry*. A proxy exposes the remote *Resource* without hosting local copies of its
> *Versions*. A mirror also hosts local copies of remote *Versions*. The provider is the
> service that hosts the origin *Registry*. […] This specification does not define how a
> provider binding is configured.

**Wrong after** — the paragraph is cut as an overview, and the type clauses keep *shall*
sentences about *Proxy*, *Mirror*, *Provider* and *ProviderBinding*. Every requirement
survives, but no implementer can tell a *Proxy* from a *Mirror*.

**After** — clause 3 (the `terms` of `manifest.json`) gains:

> **Proxy**: local logical *Resource* that represents a *Resource* of an *Origin* without
> hosting local copies of its *Versions*
>
> **Mirror**: local logical *Resource* that represents a *Resource* of an *Origin* and hosts
> local copies of its *Versions*

and the overview keeps one sentence that names them and refers to the type clauses. The
sentence on configuration goes (B6).

**Why** A4. A sentence that fails the sentence test can still carry a definition. Move the
definition before you delete the sentence, and check every PascalCase term you created under
A2 for a definition.

---

## 13. Double-checking terms

**Before** (after a rewrite, before the term check)

> The *client* opens the document with *open*. *nodeId* of each *Version* in the *Registry*
> is unique. Registry operators decide which *Client* organizations may register schemas.

**After**

> The *Client* opens the document with *Open*. *NodeId* of each *Version* in the *Registry*
> is unique. Registry operators decide which client organizations may register schemas.

Each candidate was checked on its own:

- *client* → *Client*: "the OPC UA client application opens the document" keeps its meaning,
  so it is the term, and the term is spelled *Client*.
- *open* → *Open*: the *FileType* *Method*, so its *BrowseName*, with its casing.
- *nodeId* → *NodeId*: a term keeps its casing at the start of a sentence too.
- *Registry* (second sentence): the defined *Registry*; unchanged.
- "Registry operators": the people who run a registry service, not the *Registry* entity.
  Substituting "catalog of identified *Groups* operators" makes no sense, so it is plain;
  "Registry" is capitalized only because it starts the sentence.
- *Client* organizations → client organizations: companies that are customers, not OPC UA
  client applications. Plain and lowercase.

**Why** A8. A search and replace of "client" with *Client* would have got the first sentence
right and the third wrong. Only reading each sentence tells the two apart.

---

## 14. Terms from a specification that is not an OPC specification

**Before**

> The agent reports the value of a data item when it changes.

**After**

> The *Agent* reports the value of a *DataItem* when it changes.

with *Agent* and *DataItem* declared in clause 3 under their MTConnect names, each with
`"source": "MTConnect"`, and in Flags:

> *DataItem* (MTConnect) conflicts with *DataItem* of OPC 10000-8 (*DataItemType*
> *VariableTypes*), which this specification references. Proposed: prefix all terms
> imported from MTConnect with MT for consistency — *MTAgent*, *MTDataItem*. Alternative:
> prefix *DataItem* only. Decision needed.

**Why** A10. Imported terms keep their own names unless one conflicts; xRegistry terms such
as *Registry* never need a prefix. *DataItem* reads as the OPC UA concept to an OPC UA reader,
so a prefix may be needed. *Agent* has no OPC UA counterpart, but once one MTConnect term is
prefixed, prefixing all of them reads more consistently, so the proposal covers both. The
decision is for review: the rewrite flags it and does not rename. Once clause 3 declares the
prefixed terms, the term check (A8) writes them wherever the MTConnect concept is meant.
