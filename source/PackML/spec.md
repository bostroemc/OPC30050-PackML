---
# SPDX-FileCopyrightText: Copyright (C) <YEAR> OPC Federation AISBL
# SPDX-License-Identifier: LicenseRef-OPC-Specification-1.15
# License: https://opcfoundation.org/license/specifications/1.15/
---

<!-- The authored prose. Everything not here is generated from manifest.json, profiles.json
     and the NodeSet - see AUTHORING.md, which `upgrade --write` puts at the repository root.

     Headings carry no numbers. Numbering comes from document order, so inserting a clause
     renumbers everything after it and nothing goes stale. Every heading needs an anchor,
     because that is what cross-references bind to.

     The `{clause}` directives below ask for a generated clause where you want it. Clauses 1,
     2 and 3 are always produced; the rest appear only where they are asked for. -->

## Scope {#sec-scope}

This standard is an extension of the overall OPC Unified Architecture standards and defines an information model that conforms to the PackML object model defined in ISA-TR88.00.02-2022 Machine and Unit States: An Implementation Example of ISA-88, and in the OMAC (Organization for Machine and Automation Control) PackML Unit/Machine Implementation Guide, referred to collectively as PackML. The PackML object model describes a standard way to monitor and control a wide variety of production equipment, following the models defined in the ANSI/ISA 88 standard. [ISA-TR88.00.02-2022](#ref-tr88) has been implemented by manufacturers and machine builders worldwide on various control platforms to increase speed to production, ease line integration and improve reliability. PackML defines standard state models for external control of a piece of equipment, a standard mode model for determining which state model to follow, standard tag names and tag values to command the equipment, determine the status of the equipment, and perform administration of the equipment. The PackML goal is to provide an easy to use and easy to test method of integration of equipment control, into a production line.

The modelling targets of this standard shall exist in an OPC UA *AddressSpace*. This standard does not consider the modelling targets that are identified in other standards or vendor specifications.


**OPC Foundation**

OPC is the interoperability standard for the secure and reliable exchange of data and information in the industrial automation space and in other industries. It is platform independent and ensures the seamless flow of information among devices from multiple vendors. The OPC Foundation is responsible for the development and maintenance of this standard.

OPC UA is a platform independent service-oriented architecture that integrates all the functionality of the individual OPC Classic specifications into one extensible framework. This multi-layered approach accomplishes the original design specification goals of:

* Platform independence: from an embedded microcontroller to cloud-based infrastructure
* Secure: encryption, authentication, authorisation, and auditing
* Extensible: ability to add new features including transports without affecting existing applications
* Comprehensive information modelling capabilities: for defining any model from simple to complex 

**Other Organization**

[INFORMATION ABOUT OTHER ORGANIZATIONS CONTRIBUTING TO THE SPECIFICATION]

<!-- 2 Normative references - from normativeReferences in manifest.json -->

<!-- 3 Terms, definitions and abbreviations -->

<!-- 3.1 Overview - filled from identity in manifest.json -->

<!-- 3.2 Terms and definitions - from terms in manifest.json. 
     If no terms, delete the directive below. -->

```{clause}
kind: terms
```

<!-- 3.3 Abbreviations - from abbreviations in manifest.json -->


## Concept {#sec-concept}

### Overview {#sec-overview}

When the [ANSI/ISA–88.01–1995](#ref-s88) standard was applied to applications across a plant, there was a need to align the terminologies, models and key definitions between different process types: continuous, batch, and discrete processes. Discrete processes involve machines found in the packaging, converting, and material handling applications. The operation of these machines is typically defined by the OEM, system integrator, end user, or is industry specific.

OMAC (Organization for Machine Automation and Control) created a task group with members from technology providers, OEMs, system integrators, and end users to generate the PackML guidelines as a method to show how the [ANSI/ISA–88.01–1995](#ref-s88) concepts could be extended into packaging machinery and other types of machines typically used in assembly lines, filling lines, and other production lines. 

The purpose of PackML is to:
- Define a standard state-based model for automated machines.
- Identify definitions for common terminology.
- Explain to practitioners how to use state programming for automated machines.
- Provide references to actual implementation examples and templates from automation and control vendors.
- Identify a common tag structure for automated machines in order to:
    - Provide for "connect & pack" functionality
    - Provide functional interoperability and a consistent look and feel across the plant floor.
    - Provide consistent tag structure for connection to plant MES and enterprise systems.

If automated machinery is modelled in an [ANSI/ISA–88.01–1995](#ref-s88) physical hierarchy, the example mapping shown in [](#fig-automated-machines-using-the-isa-88-models) is possible, from [ISA-TR88.00.02-2022](#ref-tr88). The example in this document will assume that a machine can represent the unit level in the ISA88 hierarchy.

```{figure}
id: fig-automated-machines-using-the-isa-88-models
caption: Automated Machines using the ISA 88 Models
source: figures/fig_1_automated-machines-using-the-isa-88-models.png
```
 
In the figure, the OPC UA interface and the PackML model might exist at the machine level. The communication and interactions below this level are machine specific. Some machines might have multiple Units which communicate using OPC UA / PackML, but they might also only expose the Machine using the OPC UA PackML interface to other Machines in packaging line or to the Packaging line controller.


### PackML Overview {#sec-packml-overview}

#### Introduction {#sec-introduction}

For an OPC UA user that may not be familiar with PackML, the following section provides a brief overview of key features that PackML provides along with a little background related to PackML and the concepts behind it.


#### Why PackML? {#sec-why-packml}

The Organization for Machine Automation and Control (OMAC) was formed to help manufacturers work together to find new and innovative ways to be successful in their production operations. OMAC brought together leading manufacturers representing End-User Manufacturers, OEM Machine Builders, System Integrators, Technology Providers, and Non-Profit / Government Agency organizations to address issues that confront global manufacturing today. OMAC aims to collectively derive common solutions for both technical and non-technical issues in the development, implementation, and commercialization of open, modular architecture control technologies.
          
Manufacturing systems are made of collections of equipment, often from multiple suppliers, usually each with its own specific and custom interface. In order to make this collection of equipment operate together as a complete system, there is an integration effort required, and it is often time consuming and custom for each supplier.
          
PackML stands for Packaging Machine Language and is an interface standard originally used in batch manufacturing in the packaging industry but which is now used in multiple different types of production and assembly lines. The primary objective of PackML is to bring a common "look and feel" and operational consistency to all machines that make up a production line. PackML provides:
- Standard defined machine states and operational flow
- Overall Equipment Effectiveness (OEE) data
- Root Cause Analysis (RCA) data
- Flexible recipe schemes and common SCADA or MES inputs

PackML has been implemented in multiple formats for different industrial networks, with a proven benefit of reducing the integration time for adding new equipment to existing lines, or installing new lines.


#### PackML Elements {#sec-packml-elements}

In order to provide a standard interface PackML defines three elements:
          
1. PackML Unit Modes - A standard model that is used to control which state is being used (Production, Maintenance, Manual, ….).
          
2. PackML StateMachine - Standard state machine models that are used to represent the internal operational state of the machine/unit. (Note: StateMachine may change for Units and for the Mode of the unit.)
          
3. PackTags -A standard set of tag names and extension used to control the mode and state, send commands to the machine/unit, and monitor the status of the machine/unit.
          
These three aspects will be translated to OPC UA models.


#### Standard Modes {#sec-standard-modes}

A Unit can be in different modes, for example Production, Maintenance, Manual, Clean, Calibration, etc. A Unit control mode is an ordered subset of states and commands that determines the strategy carried out by the Unit process, as shown in [](#fig-mode-management-of-states). For example, the production mode is used when the unit is producing, a manual mode may be used when the unit is being manually controlled for troubleshooting.
          
The states that a unit can be in depends on the mode. In production mode there is a state called SUSPENDED, where the equipment is not running due to an external event, but this state is not available in maintenance mode, neither is the COMPLETED state.

```{figure}
id: fig-mode-management-of-states
caption: Mode Management of States
source: figures/fig_2_mode-management-of-states_alt.png
```

PackML includes a standard manner of changing modes as well as displaying the current mode.  For additional information please see the [ISA-TR88.00.02-2022](#ref-tr88).

#### Standard States {#sec-standard-states}

PackML Interface State Model is used to visualize and control the state of a unit/machine. The PackML Interface State Model is a state model that represents the Unit/Machine State in a standardized manner. The interface description is based on a state model, a state description and related control commands. For additional information see [ISA-TR88.00.02-2022](#ref-tr88).

#### Standard Tag Names {#sec-standard-tag-names}

At its core, PackML is the definition of standard tag names and standard values for the tags. These are used to control the state model of the unit (command tags), determine the state and status of the equipment (status tags), and administer the equipment (admin tags).


#### PackML Object Model {#sec-packml-object-model}

##### Overview {#sec-overview}

The PackML object model is composed of a series of tags. These tags can be one of three general type of tags Command Tags, Status Tags and Administrative Tags.


##### Command Tags {#sec-command-tags}

Command tags allow interaction with the state machine and general functionality of the server.  Command tags include changing units, changing state machines. For additional detail see [ISA-TR88.00.02-2022](#ref-tr88). In OPC UA command tags are generally mapped to *Methods*.


##### Status Tags {#sec-status-tags}

Status tags provide information about the state of the machine or device. This includes feedback from the commands issued and the general status. For additional detail see [ISA-TR88.00.02-2022](#ref-tr88).

##### Admin Tags {#sec-admin-tags}

Admin tags provide information about alarming in the machines or device. This include Alarm history and some summary statistics about the machine or device.  For additional detail see [ISA-TR88.00.02-2022](#ref-tr88).


#### Standard Tag Values {#sec-standard-tag-values}

##### Overview {#sec-overview}

Several PackTags have specific values defined.

##### Machine Speed {#sec-machine-speed}

This describes the set point for the current speed of the unit/machine in primary packages per minute. Keeping speed in a primary package unit of measure (UOM) allows for easier control integration. The primary package UOM is the normalized rate for the machine, normalized to a value chosen on the line.

The following example is for a bottle line running at balance line speed of 1000 packages/minute. The UOM chosen is equivalent to be the actual count of the Filler, or Labeler.


| **Machine** | **Actual Pack Counts** | **Primary Packages (UOM)** |
| --- | --- | --- |
| Bulk depalletizer | 41.667 (24 pack -> 1000/24=41.667) | 1.000 |
| Filler | 1.000 | 1.000 |
| Labeler | 1.000 | 1.000 |
| Packer| 66.667 (15 pack -> 1000/15=66.667) | 1.000 |


##### Material Interlock {#sec-material-interlock}

Indicates materials are ready for processing. It is comprised of a series of bits with 1 equalling ready or not low, 0 equalling not ready, or low. Each bit represents a different user material. The word contains bits that indicate when a critical material or process parameter is ready for use. It can also be used for production, and/or indication of low condition. This information may be sent to the unit machine at any time as the interlock information changes.

The format and meaning of the material interlock bits are determined by the machine/unit supplier, as shown in the example below:

| **Machine/Unit** | **Material Interlock, bit #** | **Material Description** |
| --- | --- | --- |
| Filler  | 0 |  500 ml Bag |
| Filler  | 1 |  Flaked Cereal |
| Labeler | 0 |  Small Box |
| Labeler | 1 |  500 ml Bag |
| Labeler | 2 |  Small Box Label |


### OPC UA Overview {#sec-opc-ua-overview}

#### Introduction {#sec-introduction}

For PackML users that may not be familiar with OPC UA the following section provides a brief overview of key features that OPC UA provides.


#### What is OPC UA? {#sec-what-is-opc-ua}

OPC UA is an open and royalty free set of standards designed as a universal communications protocol. While there are numerous communication solutions available, OPC UA has several advantages:
- A state of art security model (see [OPC 10000-2](#ref-uapart2)).
- A fault tolerant communication protocol.
- An information modelling framework that allows application developers to represent their data in a way that makes sense to them.

OPC UA has a broad scope which delivers for economies of scale for application developers. This means that a larger number of high quality applications at a reasonable cost are available. When combined with powerful semantic models such as PackML, OPC UA makes it easier for end users to access data via generic commercial application.

The OPC UA model is scalable from small devices to ERP systems. OPC UA devices process information locally and then provide that data in a consistent format to any application requesting data - ERP, MES, PMS, Maintenance Systems, HMI, Smartphone or a standard Browser, for examples. For a more complete overview see [OPC 10000-1](#ref-uapart1).

#### Basics of OPC UA {#sec-basics-of-opc-ua}

 As an Open Standard, OPC UA is based on standard Internet technologies - TCP/IP, HTTPS, Ethernet, and XML.

As an Extensible Standard, OPC UA provides a set of services ([OPC 10000-4](#ref-uapart4)) and a basic information model framework. This framework provides an easy manner for creating and exposing vendor defined information in a standard way. More importantly all OPC UA *Clients* are expected to be able to discover and use vendor defined information. This means OPC UA users can benefit from the economies of scale that come with generic visualization and historian applications. This specification is an example of an OPC UA Information Model designed to meet the needs of developers and users.

OPC UA *Clients* can be any consumer of data from another device on the network to browser based thin clients and ERP systems. The full scope of OPC UA applications are shown in [](#fig-the-scope-of-opc-ua-within-an-enterprise).

```{figure}
id: fig-the-scope-of-opc-ua-within-an-enterprise
caption: The Scope of OPC UA within an Enterprise
source: figures/fig_3_the-scope-of-opc-ua-within-an-enterprise.png
```

OPC UA provides a robust and reliable communication infrastructure having mechanisms for handling lost messages, failover, heartbeat, etc. With its binary encoded data, it offers a high-performing data exchange solution. Security is built into OPC UA as security requirements become more and more important especially since environments are connected to the office network or the internet and attackers are starting to focus on automation systems.

####  Information Modelling in OPC UA {#sec-information-modelling-in-opc-ua}

##### Concepts {#sec-concepts}

OPC UA provides a framework that can be used to represent complex information as *Objects* in an address space which can be accessed with standard web services. These *Objects* consist of *Nodes* connected by *References*. Different classes of *Nodes* convey different semantics. For example, a *Variable* *Node* represents a value that can be read or written. The *Variable* *Node* has an associated *DataType* that can define the actual value, such as a string, float, structure etc. It can also describe the variable value as a variant. A *Method* *Node* represents a function that can be called. Every *Node* has a number of *Attributes* including a unique identifier called a *NodeId* and non-localized name called as *BrowseName*. An *Object* representing a 'Reservation' is shown in [](#fig-a-basic-object-in-an-opc-ua-address-space).

```{figure}
id: fig-a-basic-object-in-an-opc-ua-address-space
caption: A Basic Object in an OPC UA Address Space
source: figures/fig_4_a-basic-object-in-an-opc-ua-address-space.png
```
*Object* and *Variable* *Nodes* are called *Instance* *Nodes* and they always reference a *TypeDefinition* (*ObjectType* or *VariableType*) Node which describes their semantics and structure. [](#fig-the-relationship-between-type-definitions-and-instances) illustrates the relationship between an Instance and its Type Definition.

The *Type* *Nodes* are templates that define all of the children that can be present in an *Instance* of the *Type*. In the example in [](#fig-the-relationship-between-type-definitions-and-instances) the PersonType *ObjectType* defines two children: First Name and Last Name. All instances of PersonType are expected to have the same children with the same *BrowseNames*. Within a Type the *BrowseNames* uniquely identify the child. This means *Client* applications can be designed to search for children based on the BrowseNames from the Type instead of *NodeIds*. This eliminates the need for manual reconfiguration of systems if a *Client* uses *Types* that multiple devices implement.

OPC UA also supports the concept of sub typing. This allows a modeller to take an existing *Type* and extend it. There are rules regarding sub typing defined in [OPC 10000-3](#ref-uapart3), but in general they allow the extension of a given type or the restriction of a *DataType*. For example, the modeller may decide that the existing *<underline>ObjectType</underline>* in some cases needs an additional variable. The modeller can create a Subtype of the object and add the variable. A *Client* that is expecting the parent type can treat the new *Type* as if it was of the parent Type. With regard to DataTypes, if a *Variable* is defined to have a numeric value, a sub type could restrict the value to a float.

```{figure}
id: fig-the-relationship-between-type-definitions-and-instances
caption: The Relationship between Type Definitions and Instances
source: figures/fig_5_the-relationship-between-type-definitions-and-instances.png
```

*References* allow Nodes to be connected together in ways that describe their relationships. All *References* have a *ReferenceType* that specifies the semantics of the relationship. *References* can be hierarchical or non-hierarchical. *Hierarchical* *References* are used to create the structure of *Objects* and *Variables*. *Non*-*Hierarchical* are used to create arbitrary associations. Applications can define their own *ReferenceType* by creating Subtypes of the existing *ReferenceType*. Subtypes inherit the semantics of the parent but may add additional restrictions. [](#fig-examples-of-references-between-objects) depicts several references connecting different *Objects*.

```{figure}
id: fig-examples-of-references-between-objects
caption: Examples of References between Objects
source: figures/fig_6_examples-of-references-between-objects.png
```
The figures above use a notation that was developed for the OPC UA specification. The notation is summarized in [](#fig-the-opc-ua-information-model-notation). UML representations can also be used; however, the OPC UA notation is less ambiguous because there is a direct mapping from the elements in the figures to Nodes in the address space of an OPC UA server.

```{figure}
id: fig-the-opc-ua-information-model-notation
caption:  The OPC UA Information Model Notation
source: figures/fig_7_the-opc-ua-information-model-notation.png
```

A complete description of the different types of *Nodes* and *References* can be found in [OPC 10000-3](#ref-uapart3) and the base OPC UA Address space is described in [OPC 10000-5](#ref-uapart5).

OPC UA specification defines a very wide range of functionality in its basic information model. It is not expected that all *Clients* or *Servers* support all functionality in the OPC UA specifications. OPC UA includes the concept of profiles, which segment the functionality into testable certifiable units. This allows the development of companion specification (such as OPC UA for ISA-95) that can describe the subset of functionality that is expected to be implemented. The profiles do not restrict functionality, but generate requirements for a minimum set of functionality (see [OPC 10000-7](#ref-uapart7)).

The OPC Foundation also defines a set of information models that provide a basic set of functionality. The Data Access specification (see [OPC 10000-8](#ref-uapart8)) provides a basic information model for typical data. The Alarm and Condition specification (see [OPC 10000-9](#ref-uapart9)) defines a standard information model for Alarms and Conditions. The Programs specification (see [OPC 10000-10](#ref-uapart10)) defines a standard information model for extending the functionality available via method calls and state machines. The Historical Access specification (see [OPC 10000-11](#ref-uapart11)) defines the information model associated with Historical Data and Historical Events. The aggregates specification (see [OPC 10000-13](#ref-uapart13)) defines a series of standard aggregate functions that allow a *Client* to request summary data. Examples of aggregates include averages, minimums, time in state, standard deviation, etc.


##### Namespaces {#sec-namespaces}

OPC UA allows information from many different sources to be combined into a single coherent address space. Namespaces are used to make this possible by eliminating naming and id conflicts between information from different sources. Namespaces in OPC UA have a globally unique string called a *NamespaceUri* and a locally unique integer called a *NamespaceIndex*. The *NamespaceIndex* is only unique within the context of a *Session* between an OPC UA *Client* and an OPC UA *Server*. All of the web services defined for OPC UA use the *NamespaceIndex* to specify the *Namespace* for qualified values.

There are two types of values in OPC UA that are qualified with *Namespaces*: *NodeIds* and *QualifiedNames*. *NodeIds* are globally unique identifiers for *Nodes*. This means the same *Node* with the same *NodeId* can appear in many *Servers*. This, in turn, means *Clients* can have built in knowledge of some Nodes. OPC UA information models generally define globally unique *NodeIds* for the *TypeDefinitions* defined by the information model.

*QualifiedNames* are non-localized names qualified with a *Namespace*. They are used for the *BrowseNames* of Nodes and allow the same names to be used by different information models without conflict. The *BrowseName* is used to identify the children within a *TypeDefinitions*. Instances of a *TypeDefinition* are expected to have children with the same *BrowseNames*. *TypeDefinitions* are not allowed to have children with duplicate *BrowseNames*; however, instances do not have that restriction.


##### Companion Specifications {#sec-companion-specifications}

An OPC UA companion specification for an industry specific vertical market describes an information model by defining *ObjectTypes*, *VariableTypes*, *DataTypes* and *ReferenceTypes* that represent the concepts used in the vertical market. [](#tbl-example-objecttype-definition) contains an example of an *ObjectType* definition.

*Table - Example ObjectType Definition* {#tbl-example-objecttype-definition }

| **Attribute**	| **Value** |  |  |  |  | 
| --- | --- | --- | --- | --- | --- |
| BrowseName | 	WidgetType |  |  |  |  | 
| IsAbstract | False |  |  |  |  | 

| **References**	| **NodeClass**	| **BrowseName** | **DataType**	| **TypeDefinition** | **ModellingRule** |
| --- | --- | --- | --- | --- | --- |
| Subtype of the BaseObjectType from [](#ref-uapart5). |  |  |  |  |  | 
| HasProperty	| Variable	| Color	| String	| PropertyType	| Mandatory | 
| HasProperty	| Variable	| Flavor	| LocalizedText	| PropertyType	| Mandatory | 
| HasProperty	| Variable	| Rank	| Int32	| PropertyType	| Mandatory | 

The *BrowseName* is a non-localized name for an *ObjectType*.

*IsAbstract* is a flag indicating whether instances of the *ObjectType* can be created.

The bottom of the table lists the child nodes for the type. The *Reference* is the type of reference between the *Object* instance and the child Node. The *NodeClass* is the class of Node. The *BrowseName* is the non-localized name for the child. The *DataType* is the structure of the Value accessible via the *Node* (only used for *Variable* *NodeClass* *Nodes*) and the *TypeDefinition* is the *ObjectType* or *VariableType* for the child.

The *ModellingRule* indicates whether a child is *Mandatory* or *Optional*. It can also indicate cardinality. Note that the *BrowseName* is not defined if the cardinality is greater than 1. [](#fig-a-visual-representation-of-the-sample-objecttype) visually depicts the *ObjectType* defined in [](#tbl-example-objecttype-definition) along with two instances of the *ObjectType*.

```{figure}
id: fig-a-visual-representation-of-the-sample-objecttype
caption:  A Visual Representation of the Sample ObjectType
source: figures/fig_8_a-visual-representation-of-the-sample-objecttype.png
```

## Modelling Approach of PackML {#sec-modelling-approach-of-packml}

The modelling approach for generating an UA model from the PackML specification follows the following general concepts / suggestions.

In PackML a number of standard tag names and standard values are defined, OPC UA defines standard types from which any number of instances can be created. Each instance will contain the same items as defined in the type, allowing easy access for *Clients*.

When possible OPC UA constructs will be used to represent parallel PackML concepts including:
    
    - *StateMachines* to reflect the state of the system
    - *Methods* to issue commands to the *Server*
    - *DataTypes*


### OPC UA Notation {#sec-opc-ua-notation}

This standard uses the *ModellingRules* *OptionalPlaceholder* and *MandatoryPlaceholder* to define instance declarations, and defines a rule that the BrowseName of instance declarations having an *OptionalPlaceholder* or *MandatoryPlaceholder* *ModellingRule* be enclosed in angle brackets (<>). Originally, this rule is defined in OPC 10000-3 as a recommendation. This naming rule is also used in the description of a table. The *BrowseName* of a *Node* that has *OptionalPlaceholder* or *MandatoryPlaceholder* *ModellingRule* are described with angle brackets, which denotes that the name is not fixed. For example, *BrowseName* of *Property* is described as <PropertyName> in graphical notation and tables results in a *Property* that can have any name.


<!-- ## General information {#sec-general-information}

[Explain the domain to a reader who knows OPC UA but not this industry.]

## Use cases {#sec-use-cases}

### [First use case] {#sec-first-use-case}

[What a user wants to be able to do, and what the model has to carry for them to do it.]

### [Second use case] {#sec-second-use-case}

[What a user wants to be able to do, and what the model has to carry for them to do it.]

## Information Model overview {#sec-information-model-overview}

[An overview of the model elements and how they relate to each other.] -->

<!-- a figure showing the relationships between the major elements -->
<!-- ```{figure}
id: fig-information-model-overview
caption: Information Model overview
source: figures/information-model-overview.drawio.svg
``` -->

<!-- Draw it in draw.io and save as .drawio.svg - the picture and its editable source in one
     file, so nothing in the pipeline ever renders a diagram. Drag the shapes out of the OPC UA
     palette, source/figures/uashapes-library.drawio.xml, which you import once; the shapes and
     arrowheads are normative and are not drawn by hand. -->


## PackML Data Representation Model {#sec-packml-data-representation-model}

### General {#sec-general}

The OPC UA PackML information model is a representation of the PackML data model in OPC *ObjectTypes*, *VariableTypes*, *DataTypes* and *ReferenceTypes*.

This model generates standard types. All PackML types will be defined in their own *Namespace* and will begin with "PackML" A key point is a standard *ObjectType* representation of the *StateMachines* defined in PackML. The model also defines some standard instances that are expected as a starting point for this model.

The following conventions apply to *ObjectType*, *VariableType* and *DataType* naming:
- All ObjectTypes include "*ObjectType*" as part of the name
- All StateMachines will end in "StateMachine", all States will end in "State", All Transitions will end in "Transition"
- All *DataTypes* that are structures include "DataType" as part of the name, this is to be able to differentiate them from any *VariableTypes* that will just end in Type.
- All enumerations will end in "Enum", to clearly identify that it is an enumeration.
- All base *DataTypes* (int32, float, …) used in the OPC UA server will be those defined in OPC UA, see [OPC 10000-6](#ref-uapart6) for more detail on the representation of the datatypes. This specification is typically implemented in a PLC, [](#anx-informative-datatype) provides a non-normative copy of the DataType mapping described in PLC Open

```{figure}
id: fig_9_system-overview
caption: System Overview
source: figures/fig_9_system-overview.png
```

Figure 9 illustrates the scope of PackML in a typical environment, with units acting as OPC UA *Servers* and a line controller as an OPC UA *Client* application. It defines a standard set of interfaces to and from a unit/machine, so that it can be controlled as an element of an overall production line. It maps the internal states of the unit into a standard state model, and internal commands into a standard set of commands, hiding the details of the actual implementation of the unit's code.

Figure 9 also illustrates another typical example in which units perform peer-to-peer communication to coordinate the states and modes of an entire line. In this situation, each unit could act as both an OPC UA *Server* (of their own local state) and an OPC UA *Client* to communicate to upstream and downstream units. 

### Instance AddressSpace {#sec-general}

[](#fig-packml-object-instance-overview) provides an overview of the instance object model for PackML

```{figure}
id: fig-packml-object-instance-overview
caption: PackML Object Instance Overview
source: figures/fig_10_packml-object-instance-overview.png
```

The OPC UA Server shall have a PackMLObjects folder under the OPC defined *Objects* folder on a UA *Server*. This folder shall contain one or more instances of *PackMLBaseObjectType* (see [](#sec-packmlbaseobjecttype) for definition of *PackMLBaseObjectType*). A single OPC UA *Server* might contain a single instance of a PackML system or it might contain multiple PackML systems.

The *PackMLObjects* node is formally defined in [](#tbl-packmlobjects-definition).

*Table - PackMLObjects Definition* {#tbl-packmlobjects-definition defines=PackMLObjects}

| **Attribute** | **Value** |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| BrowseName | 4:PackMLObjects |  |  |  |  |
| IsAbstract | False |  |  |  |  |

| **References** | **Node Class** | **BrowseName** | **DataType** | **TypeDefinition** | **Other** |
| --- | --- | --- | --- | --- | --- |


### Objects and ObjectTypes {#sec-objects-and-objecttypes}

#### Overview {#sec-overview}

The PackML model when adapted to OPC UA results in a number of *StateMachines* (see section [](#sec-statemachines-overview) for a definition). Instances of these *StateMachines* may not expose all states and transitions at all times. The actual list of *AvailableStates* and *AvailableTransitions* are configured and each instance would be defined by either the end user or the machine builder. The PackML model also includes other meta data such as available mode, current mode, see section [](#sec-packmlbaseobjecttype) for a complete list 

#### PackMLBaseObjectType {#sec-packmlbaseobjecttype}

The *PackMLBaseObjectType* defines a base type that can be used with any machine or object. This base type provides all required information for a working PackML system.

```{figure}
id: fig_11_packmlbaseobjecttype-overview
caption: PackMLBaseObjectType Overview
source: figures/fig_11_packmlbaseobjecttype-overview.png
```

[](#tbl-packmlbaseobjecttype-definition) formally defines the *PackMLBaseObjectType*.

*Table - PackMLBaseObjectType Definition* {#tbl-packmlbaseobjecttype-definition defines=PackMLBaseObjectType}

| **Attribute** | **Value** |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| BrowseName | 4:PackMLBaseObjectType |  |  |  |  |
| IsAbstract | False |  |  |  |  |

| **References** | **Node Class** | **BrowseName** | **DataType** | **TypeDefinition** | **Other** |
| --- | --- | --- | --- | --- | --- |
| Subtype of the 0:BaseObjectType defined in [](#ref-uapart5) |  |  |  |  |  |
| 0:HasComponent | Object | 4:Admin |  | 4:PackMLAdminObjectType | M |
| 0:HasComponent | Object | 4:BaseStateMachine |  | 4:PackMLBaseStateMachineType | M |
| 0:HasComponent | Method | 4:SetInterlock | Defined in [](#sec-setinterlock-method). | < | O |
| 0:HasComponent | Method | 4:SetMachSpeed | Defined in [](#sec-setmachspeed-method). | < | M |
| 0:HasComponent | Method | 4:SetParameter | Defined in [](#sec-setparameter-method). | < | M |
| 0:HasComponent | Method | 4:SetProduct | Defined in [](#sec-setproduct-method). | < | M |
| 0:HasComponent | Method | 4:SetUnitMode | Defined in [](#sec-setunitmode-method). | < | M |
| 0:HasComponent | Object | 4:Status |  | 4:PackMLStatusObjectType | M |
| 0:HasProperty | Variable | 4:PackMLVersion | 0:String | 0:PropertyType | O |
| 0:HasProperty | Variable | 4:TagID | 0:String | 0:PropertyType | O |

TagID - provide an additional field in which an associated name (third party cross reference or other string) can be stored.  It can also be an additional name used to identify this PackML System.

*PackMLVersion* - provides the version of the supported OMAC PackML

*Admin* provides administrative functionality required for the PackML OPC UA server. It is defined in section [](#sec-packmladminobjecttype). The administrative functionality exposed by this *Object* should be restricted to only users with administrative rights.
            
*Status* provides the status information required for a PackML OPC UA *Server*. It is defined in section [](#sec-packmlstatusobjecttype).

*SetUnitMode* method allows an OPC UA *Client* to change the mode of the machine. The available modes are part of the supported Modes and a *Client* can pass any of the values listed. The *Method* may return an error if the requested mode is not allowed based on either the current mode of the machine or the state of the machine. For additional details see the definition of the *SetUnitMode* *Method* in [](#sec-setunitmode-method)

*SetMachSpeed* *Method* allows a *Client* to change the machine speed.
            
*SetProduct* *Method* allows a *Client* to change the product(s) and the *ProcessVariables* and Ingredients. For additional details see the definition of *SetProduct* *Method* in [](#sec-setproduct-method).

*SetParameter* *Method* allows a *Client* to set the parameters for the machine. For additional details see the definition of SetParameter *Method* in [](#sec-setparameter-method).

SetInterlock method allows a *Client* to set one of the interlocks associated with the system.  For additional details see the definition of the SetInterlock *Method* in [](#sec-setinterlock-method)


#### PackMLStatusObjectType {#sec-packmlstatusobjecttype}

The *PackMLStatusObjectType* defines an *ObjectType* that is used to group all of the status information that is part of the PackML information model. It is illustrated in [](#fig-packmlstatusobjecttype-overview) 

```{figure}
id: fig-packmlstatusobjecttype-overview
caption: PackMLStatusObjectType Overview
source: figures/fig_12_packmlstatusobjecttype-overview.png
```

[](#tbl-packmlstatusobjecttype-definition) formally defines the *PackMLStatusObjectType*.

*Table - PackMLStatusObjectType Definition* {#tbl-packmlstatusobjecttype-definition defines=PackMLStatusObjectType}

| **Attribute** | **Value** |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| BrowseName | 4:PackMLStatusObjectType |  |  |  |  |
| IsAbstract | False |  |  |  |  |

| **References** | **Node Class** | **BrowseName** | **DataType** | **TypeDefinition** | **Other** |
| --- | --- | --- | --- | --- | --- |
| Subtype of the 0:BaseObjectType defined in [](#ref-uapart5) |  |  |  |  |  |
| 0:HasComponent | Variable | 4:UnitModeRequested | 0:Boolean | 0:BaseDataVariableType | O |
| 0:HasProperty | Variable | 4:UnitSupportedModes | 0:NodeId | 0:PropertyType | M |
| 0:HasComponent | Variable | 4:UnitModeCurrent | 0:Enumeration | 0:BaseDataVariableType | M |
| 0:HasComponent | Variable | 4:UnitModeChangeInProcess | 0:Boolean | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:StateCurrent | 0:Int32 | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:StateRequested | 0:Int32 | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:StateChangeInProcess | 0:Boolean | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:MachSpeed | 0:Float | 0:AnalogItemType | M |
| 0:HasComponent | Variable | 4:CurMachSpeed | 0:Float | 0:AnalogItemType | M |
| 0:HasComponent | Variable | 4:EquipmentInterlock | 4:PackMLEquipmentInterlockDataType | 0:BaseDataVariableType | O |
| 4:HasInterlock | Variable | 4:MaterialInterlock | 0:Boolean[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:Parameter_REAL | 4:PackMLParameterRealDataType[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:Parameter_STRING | 4:PackMLParameterStringDataType[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:Parameter_LREAL | 4:PackMLParameterLRealDataType[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:Parameter_DINT | 4:PackMLParameterDIntDataType[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:Recipe | 4:PackMLRecipeDataType[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:RecipeChangeInProcess | 0:Boolean | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:RecipeCurrent | 0:Int32 | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:RecipeRequested | 0:Int32 | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:Stacklight | 0:UInt32[] | 0:BaseDataVariableType | O |

In OPC UA defined *StateMachines*, a mandatory *Variable* *CurrentState* provides the current state of the *StateMachine*, which is the current state of the PackML device. *CurrentState* is defined in [OPC 10000-5](#ref-uapart5).
            
    *UnitModeRequested* - if TRUE, indicates that a unit mode change was requested, reflects the status of the Command UnitModeRequested.
            
    *UnitSupportedModes* - provides the *NodeId* of the enumeration *DataType* that describes the available modes for this PackML instance. A *Server* might have more than one of these instances; each instance might expose a different set of available modes and thus have a different enumeration. 
          
    *UnitModeCurrent* - is used to display the current mode of the instance of this type. The *DataType* is *Enumeration* which is abstract, but an instance shall be assigned a concrete enumeration, which corresponds to the enumeration listed in *UnitSupportedModes*.

    *UnitModeChangeInProcess* - a flag that indicates a unit change has been requested and is in progress

    *StateCurrent* - the current state of the PackML device.  This value is included here for completeness only and must always agree with the state as defined in the *StateMachine*.

    *StateRequested* - this value is used for state transition checking, to ensure that transitions to a target state can be achieved. The target state, *StateRequested*, is a numerical value corresponding to a state in the base state model (shown above).

    *StateChangeInProcess* - a flag that indicates that a state change has been requested and is in progress. The StateMachine will report the current state.

    *MachSpeed* - setpoint speed of the unit.

    *CurMachSpeed* - current speed of the unit.

    *EquipmentInterlock.Blocked* - if TRUE, then processing is suspended because downstream equipment is unable to receive material (e.g. downstream buffer is full)

    *EquipmentInterlock.Starved* - if TRUE, then processing is suspended because upstream equipment is unable to send material.

    *MaterialInterlock* - this is an array and describes the status of the materials that are ready for processing. It is comprised of a series of Boolean with 1 equaling readyor not low, 0 equaling not ready or low. Each bit represents a different user material.

    *Parameter_REAL* - current parameters of type float used in the production job. This reflects the last parameter of this type sent via the *SetParameter_REAL* *Method*.
 
    *Parameter_STRING* - current parameters of type string used in the production job. This reflects the last parameter of this type sent via the *SetParameter_STRING* *Method*.

    *Parameter_LREAL* - current parameters of type double used in the production job. This reflects the last parameter of this type sent via the *SetParameter_LREAL* *Method*.

    *Parameter_DINT* - current parameters of type int32 used in the production job. This reflects the last parameter of this type sent via the *SetParameter_DINT* *Method*.

    *Recipe* - provides a list of the recipes supported by this machine. The array is typically needed for machines that run multiple recipes. It defines the IDs of the products and process &amp; process variables associated with the recipe. The recipe data can come from either a local HMI or remote systems and are used to process the recipe on the unit machine.

    *RecipeChangeInProcess* -  an indicator for the user-defined recipe changeover process

    *RecipeCurrent* -  numeric value or index of the recipe currently running in production

    *RecipeRequested* - numeric value or index of the recipe currently selected for production

	*Stacklight* - can be used simultaneously for reporting stacklight conditions and as control bits for physical outputs. The status of a light in the stack is associated to a particular bit location within the register and the user has the ability to define more than one stacklight. Certain bits are reserved as follows in accordance with IEC 60073 and the companion OMAC guideline for HMI and stacklight design.
 
#### PackMLAdminObjectType {#sec-packmladminobjecttype}

The *PackMLAdminObjectType* defines an *ObjectType* that is used to group all of the Admin information that is part of the PackML information model. It is illustrated in [](#fig-packmladminobjecttype-overview).

```{figure}
id: fig-packmladminobjecttype-overview
caption: PackMLAdminObjectType Overview
source: figures/fig_13_packmladminobjecttype-overview.png
```

[](#tbl-packmladminobjecttype-definition) formally defines the PackMLAdminObjectType.

*Table - PackMLAdminObjectType Definition* {#tbl-packmladminobjecttype-definition defines=PackMLAdminObjectType}

| **Attribute** | **Value** |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| BrowseName | 4:PackMLAdminObjectType |  |  |  |  |
| IsAbstract | False |  |  |  |  |

| **References** | **Node Class** | **BrowseName** | **DataType** | **TypeDefinition** | **Other** |
| --- | --- | --- | --- | --- | --- |
| Subtype of the 0:BaseObjectType defined in [](#ref-uapart5) |  |  |  |  |  |
| 4:HasAlarm | Variable | 4:Alarm | 4:PackMLEventDataType[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:AlarmExtent | 0:Int32 | 0:BaseDataVariableType | O |
| 4:HasAlarmHistory | Variable | 4:AlarmHistory | 4:PackMLEventDataType[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:AlarmHistoryExtent | 0:Int32 | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:MachDesignSpeed | 0:Float | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:Parameter_DINT | 4:PackMLParameterDIntDataType[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:Parameter_LREAL | 4:PackMLParameterLRealDataType[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:Parameter_REAL | 4:PackMLParameterRealDataType[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:Parameter_STRING | 4:PackMLParameterStringDataType[] | 0:BaseDataVariableType | O |
| 4:HasStopReason | Variable | 4:StopReason | 4:PackMLEventDataType | 0:BaseDataVariableType | O |
| 4:HasWarning | Variable | 4:Warning | 4:PackMLEventDataType[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:WarningExtent | 0:Int32 | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:ModeTimeCurrent | 0:Int32 | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:StateTimeCurrent | 0:Int32 | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:CumulativeTimes | 4:PackMLCumulativeTimesDataType[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:ProductData | 4:PackMLProductDataType[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:DisabledStatesCfg | 0:UInt32[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:CurDisabledStates | 0:UInt32 | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:EnabledModesCfg | 0:UInt32 | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:ModeTransitionCfg | 0:UInt32[] | 0:BaseDataVariableType | O |
| 0:HasComponent | Variable | 4:PLCDateTime | 0:DateTime | 0:BaseDataVariableType | O |
						
*Parameter_DINT* - The parameter tags associated to the local interface are typically used for parameters that are displayed by the end user’s supervisory HMI. These parameters can be used to display any quality, alarm, or machine downtime parameter. *Parameters_DINT* is typically limited to Int32-valued parameters related the unit/machine. The extent of the array is the maximum number of parameters needed. 

*Parameter_LREAL* - The parameter tags associated to the local interface are typically used for parameters that are displayed by the end user’s supervisory HMI. These parameters can be used to display any quality, alarm, or machine downtime parameter. *Parameters_LREAL* is typically limited to Double-valued parameters related the unit/machine. The extent of the array is the maximum number of parameters needed. 

*Parameter_REAL* - The parameter tags associated to the local interface are typically used for parameters that are displayed by the end user’s supervisory HMI. These parameters can be used to display any quality, alarm, or machine downtime parameter. *Parameters_REAL* is typically limited to Float-valued parameters related the unit/machine. The extent of the array is the maximum number of parameters needed. 

*Parameter_STRING* - The parameter tags associated to the local interface are typically used for parameters that are displayed by the end user’s supervisory HMI. These parameters can be used to display any quality, alarm, or machine downtime parameter. *Parameters_STRING* is typically limited to String-valued parameters related the unit/machine. The extent of the array is the maximum number of parameters needed. 

*Alarm* - The alarm tags associated to the local interface are typically used as parameters that are displayed or used on the unit locally, for example from an HMI. These alarm parameters can be used to display any alarm, or machine downtime cause, that is currently occurring in the system. The alarms are typically limited to the machine unit. The extent of the array is the maximum number of alarms needed to be enunciated. 

*AlarmExtent* - The alarm extent is associated with the maximum number of alarms needed for the machine annunciation or reporting. This tag can be used by a remote machine to understand the extent of the alarm array, or locally to manage the use of the array.

*AlarmHistory* - The AlarmHistory array is reserved for alarms that have occurred on the unit/machine and can be sorted in chronological order with the most recently occurring alarmed indexed as Admin.AlarmHistory[0]. The extent of the array is the maximum number of historical alarms needed to be retained for later viewing.

*AlarmHistoryExtent* - The alarm history extent is associated with the maximum number of alarms needed to be archived or tagged as alarm history for the machine. This tag can be used by a remote machine to understand the extent of the alarm array, or locally to manage the array.

*Warning* - Machine warnings are for general events that do not cause the machine to stop, but may require operator action as a stoppage may be imminent. Warnings are not typically stored in history.

*WarningExtent* - The warning extent is associated with the maximum number of warnings needed to be archived or tagged as warnings for the machine. This tag can be used by a remote machine to understand the extent of the warning array, or locally to manage the array.

*StopReason* - *StopReason* is typically used for “First Out Fault” reporting and other stoppage events. The stop reason is the first event captured during an abort, held, suspended, or stop event.

*ModeTimeCurrent* - *ModeTimeCurrent* represents the current amount of time in seconds spent in the current Mode as indicated by Status.UnitModeCurrent. The value will start from 0 every time the Mode is changed. The values roll over to 0 after 2,147,483,647.

*StateTimeCurrent* - *StateTimeCurrent* represents the current amount of time in seconds spent in the current State as indicated by Status.StateCurrent. The value will start from 0 every time the State is changed. The values roll over to 0 after 2,147,483,647.

*CumulativeTimes* - *CumulativeTimes* represents a collection of accumulated time in seconds spent in any defined state of any defined mode. The user may define a variable number of time-tracking collections indicated by the array index and may also define when the time values in each collection are reset. The minimum array extent is 1.

*ProductData* - *ProductData* represents a collection of information about each unique input or output product stream of the machine unit. The extent of the array is typically limited to the maximum number of input and output product streams. The array index of # = 0 can typically be reserved for data regarding the primary product stream (i.e., cans, bottles) flowing through the machine unit. In such a case, Admin.RecipeData[0].PrimaryQty would equal 1.0.

*MachDesignSpeed* - *MachDesignSpeed* represents the maximum design speed of the machine in primary packages per minute for the package configuration being run. This speed is NOT the maximum speed as specified by the manufacturer, but rather the speed of the machine is designed to run in its installed environment. Note that in practice the maximum speed of the machine as used for efficiency calculations will be a function of how it is set up and what products it is producing.

*DisabledStatesCfg* -  An array reflecting the Disabled States Configuration for all defined Modes. The array index represents the Mode number. Bit locations within the DWORD value represent State numbers. A value of 1 in a bit location indicates that the corresponding state number is disabled. State 0 is an Undefined State, therefore bit 0 is unused. Ex: If the SUSPENDED, SUSPENDING and UNSUSPENDING states were to be disabled for Mode 2, a 1 would be placed in bit locations 13, 5 and 14 of array element 2. Admin.DisabledStatesCfg[2] = 0110_0000_0010_0000 (binary), = 6020 (hex), = 24608 (decimal). See section 4.3 for Minimum Required States that should not be disabled. Note that some state transition rules may over-ride the disable bits. For example, if HOLDING is not disabled, then HELD cannot be disabled.

*CurDisabledStates* - Reflects the disabled states for the current Mode (Status.UnitModeCurrent). State numbers are represented by bit location. A value of 1 in a certain bit location indicates that the corresponding state number is disabled. State 0 is an Undefined State, therefore bit 0 is unused. Ex: If the SUSPENDING, SUSPENDED and UNSUSPENDING states were disabled for the current mode, a 1 would be placed in bit locations 13, 5 and 14. Admin.CurDisabledStates = 0110_0000_0010_0000 (binary), = 6020 (hex), = 24608 (decimal). Note that some state transition rules may over-ride the disable bits set in Admin.DisabledStatesCfg[#]. For example, if HOLDING is not disabled, then HELD cannot be disabled.

*EnabledModesCfg* - An element reflecting the Enabled Modes Configuration for the unit/machine. Bit locations within the DWORD represent Mode numbers. A value of 1 in a bit location [0-31] indicates that the corresponding Mode number is enabled. Mode 0 is an Invalid Mode, therefore bit 0 is unused. Ex: If Modes 1, 2 and 3 are used in the Unit/machine, a 1 would be placed in bit locations 1, 2 and 3. Admin.EnabledModesCfg = 0000_0000_0000_1110 (binary), = 000E (hex), = 14 (decimal).

*ModeTransitionCfg* - An array reflecting the Mode Transition Configuration for all modes of the unit/machine. The array index represents the Mode number. Bit locations within the DWORD value represent State numbers. A value of 1 in a bit location indicates that a mode transition from the corresponding state number is allowed. Ex: For Mode 2, if transitions are to be allowed while in the Stopped, Aborted or Idle states, a 1 would be placed in bit locations 2, 9 and 4. Admin.ModeTransitionCfg[2] = 2# 0000 0010 0001 0100, = 16#214, = DINT#532. Both modes involved in a mode transition attempt from a particular state must be configured to allow a transition to/from that state.

*PLCDateTime* - Current date and time of the programmable logic controller.


#### StateMachines Overview {#sec-statemachines-overview}

[](#fig-packml-statemachines-overview) provides an overview of the *StateMachines* that are part of the model.

```{figure}
id: fig-packml-statemachines-overview
caption: PackML StateMachines Overview
source: figures/fig_14_packml-statemachines-overview.png
```

A key point in PackML *StateMachines* is that all of the *StateMachines *defined in PackML shall require that the optional *AvailableTransitions* and *AvailableStates* component of the FiniteStateMachineType be provided on all instance of the *StateMachine*. This allows *Clients* to understand the available *States* and *Transitions* for the given instance of the *StateMachine*. A *StateMachine* may restrict the *States* and *Transition* that are currently available. The following figure provides an overview of the PackML States. The Stopped *State* is commonly the initial sub-state that will be the starting point for the *Cleared* parent state. The *Running* *State* commonly will use the *Resetting* *State* as the initial state, but not all instance of the *Running* *State* sub-state model will include *Resetting*, so no initial state is defined for the *Running* *State*. The proposed valid initial *States* for this model are the *Idle* or *Resetting* *States.* This is *Server* dependant. The initial state for the system is Aborted. Alternative it could be Cleared as parent state with the proposal of Stopped as initial sub state. [](#fig-packml-states) provide an overview of the states and transitions in the *StateMachine. *The model refers to the PackML state model Version 2015. The dashed lines for the Hold transitions are optional extensions of the state model

```{figure}
id: fig-packml-states
caption: PackML States
source: figures/fig_15_packml-states.png
```

#### PackMLBaseStateMachineType {#sec-packmlbasestatemachinetype}

The *PackMLBaseStateMachineType* is the top level *StateMachine* for PackML. It is illustrated in [](#fig-packmlbasestatemachinetype-illustration). The TR-88 specification does not define an initial *State* for this *StateMachine*, but typically the state machine uses either the *Aborted* or Stopped *State* as an initial *State*. [](#anx-informative-recommended-localized-names) provide recommended display names for the various states.

```{figure}
id: fig-packmlbasestatemachinetype-illustration
caption: PackMLBaseStateMachineType illustration
source: figures/fig_16_packmlbasestatemachinetype-illustration.png
```

The *PackMLBaseStateMachineType* defines the available states in a PackML system. The type is defined in [](#tbl-packmlbasestatemachinetype-definition).* StateTypes* and *TransitionTypes* only exist in the type system, thus they do not have a modelling rule.

*Table - PackMLBaseStateMachineType Definition* {#tbl-packmlbasestatemachinetype-definition defines=PackMLBaseStateMachineType}
| **Attribute** | **Value** |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| BrowseName | 4:PackMLBaseStateMachineType |  |  |  |  |
| IsAbstract | False |  |  |  |  |

| **References** | **Node Class** | **BrowseName** | **DataType** | **TypeDefinition** | **Other** |
| --- | --- | --- | --- | --- | --- |
| Subtype of the 0:FiniteStateMachineType defined in OPC 10000-5 |  |  |  |  |  |
| 0:HasComponent | Method | 4:Abort | Defined in [](#sec-abort-method). | < | O |
| 0:HasComponent | Object | 4:Aborted |  | 0:StateType |  |
| 0:HasComponent | Object | 4:AbortedToCleared |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:Aborting |  | 0:StateType |  |
| 0:HasComponent | Object | 4:AbortingToAborted |  | 0:TransitionType |  |
| 0:HasComponent | Method | 4:Clear | Defined in [](#sec-clear-method). | < | O |
| 0:HasComponent | Object | 4:ClearedToAborting |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:MachineState |  | 4:PackMLMachineStateMachineType | M |
| 0:HasComponent | Object | 4:Cleared |  | 0:StateType | O |
| 0:HasComponent | Variable | 0:AvailableTransitions | 0:NodeId[] | 0:BaseDataVariableType | M |
| 0:HasComponent | Variable | 0:AvailableStates | 0:NodeId[] | 0:BaseDataVariableType | M |
					
The *AvailableTransitions* and *AvailableStates* are optional variables in the *FiniteStateMachine*, but they are overridden in the *PackMLBaseStateMachine* and are made *Mandatory*. The *PackMLBaseStateMachine* does include a sub-state machine that provides sub-states for the *Cleared* *State*.

*Aborting* - The ABORTING state can be entered at any time in response to the *Abort* command or on the occurrence of a machine fault. The aborting logic will bring the machine to a rapid safe stop. Operation of the emergency stop will cause the machine to be tripped by its safety system. It will also provide a signal to initiate the ABORT State. The value of this *StateType* is 8.

*Aborted* - This state maintains machine status information relevant to the Abort condition. The machine can only exit the ABORTED state after an explicit Clear command, subsequently to manual intervention to correct and reset the detected machine faults. The value of this *StateType* is 9.

*Cleared* - this state exposes the MachineState sub StateMachine and state associated with this substate machine. The value of this *StateType* is 19.

*MachineState* - A PackMLMachineStateMachineType defined in section [](#sec-packmlmachinestatemachinetype).

*Abort* - a *Method* to trigger a change of state to *Aborting*. This will affect all sub-states in cleared state. Defined in [](#sec-abort-method).

*Clear* - a *Method* to trigger a change of state to the *Cleared. Defined in [](#sec-clear-method).
 
[](#tbl-packmlbasestatemachinetype-additional-references) defines the available *Transitions* in the PackMLBaseStateMachineType.

*Table - PackMLBaseStateMachineType Additional References* {#tbl-packmlbasestatemachinetype-additional-references}
| Source Path	| Reference Type	| Is Forward	| Target Path |
| --- | --- | --- | --- |  
| ClearedToAborting	| ToState	| True	| Aborting |
|	| FromState	| True	| Cleared |
|	| HasCause	| True	| Abort |
| AbortingToAborted	| ToState	| True	| Aborted |
|	| FromState	| True	| Aborting |
| AbortedToCleared	| ToState	| True	| Cleared |
|	| FromState	| True	| Aborted |
|	| HasCause	| True	| Clear |


#### PackMLMachineStateMachineType {#sec-packmlmachinestatemachinetype}

The *PackMLMachineStateMachineType* defines the machine level state machine. It is illustrated in [](#fig-packmlmachinestatemachinetype-illustration).

The TR-88 specification does not define an initial *State* for this *StateMachine*, but typically the state machine uses *Stopped* *State* as an initial *State*. [](#anx-informative-recommended-localized-names) provides recommended display names for the various states.

```{figure}
id: fig-packmlmachinestatemachinetype-illustration 
caption: PackMLMachineStateMachineType illustration 
source: figures/fig_17_packmlmachinestatemachinetype-illustration.png
```

[](#tbl-packmlmachinestatemachinetype-definition) defines the *PackMLMachineStateMachineType*. *StateTypes* and *TransitionTypes* only exist in the type system, thus they do not have a modelling rule.


*Table - PackMLMachineStateMachineType Definition* {#tbl-packmlmachinestatemachinetype-definition defines=PackMLMachineStateMachineType}
| **Attribute** | **Value** |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| BrowseName | 4:PackMLMachineStateMachineType |  |  |  |  |
| IsAbstract | False |  |  |  |  |

| **References** | **Node Class** | **BrowseName** | **DataType** | **TypeDefinition** | **Other** |
| --- | --- | --- | --- | --- | --- |
| Subtype of the 0:FiniteStateMachineType defined in OPC 10000-5 |  |  |  |  |  |
| 0:HasComponent | Object | 4:Clearing |  | 0:StateType |  |
| 0:HasComponent | Object | 4:ClearingToStopped |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:ExecuteState |  | 4:PackMLExecuteStateMachineType | M |
| 0:HasComponent | Method | 4:Reset | Defined in [](#sec-packmlmachinestatemachinetype-reset-method). | < | O |
| 0:HasComponent | Object | 4:Running |  | 0:StateType |  |
| 0:HasComponent | Object | 4:RunningToStopping |  | 0:TransitionType |  |
| 0:HasComponent | Method | 4:Stop | Defined in [](#sec-stop-method). | < | O |
| 0:HasComponent | Object | 4:Stopped |  | 0:StateType |  |
| 0:HasComponent | Object | 4:StoppedToRunning |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:Stopping |  | 0:StateType |  |
| 0:HasComponent | Object | 4:StoppingToStopped |  | 0:TransitionType |  |
| 0:HasComponent | Variable | 0:AvailableTransitions | 0:NodeId[] | 0:BaseDataVariableType | M |
| 0:HasComponent | Variable | 0:AvailableStates | 0:NodeId[] | 0:BaseDataVariableType | M |

The *AvailableTransitions* and *AvailableStates* are optional variables in the *FiniteStateMachine*, but they are overridden in the *PackMLMachineStateMachineType* and are made *Mandatory*. The *PackMLMachineStateMachineType* does include a sub-state machine that provides sub-states for the Run State.

*Stopped* - The machine is powered and stationary after completing the STOPPING state. All communications with other systems are functioning (if applicable). The value of this StateType is 2

*Stopping* - This state executes the logic which brings the machine to a controlled stop as reflected by the STOPPED state. The value of this StateType is 7.

*Clearing* - Initiated by a state command to clear faults that may have occurred when ABORTING, and are present in the ABORTED state. The value of this StateType is 1.

*Running* - the *State* that allows the *ExecuteState* machine to become active, enabling sub-states provided by this *StateMachine.* The value of this StateType is 18.

*ExecuteState* - *StateMachine* that provides additional sub states.

*Stop* - A *Method* to trigger a change of state to *Stopping*. This will affect all sub-states in *Run* state. Defined in [](#sec-stop-method)

*Reset* - A *Method* to trigger a change of state to *Running, *enabling all of the sub-states of *Running* and the respective *Methods* that they expose. Defined in [](#sec-packmlmachinestatemachinetype-reset-method)

The transitions are defined in [](#tbl-packmlmachinestatemachinetype-additional-references).

*Table - PackMLMachineStateMachineType Additional References* {#tbl-packmlmachinestatemachinetype-additional-references}
| Source Path	| Reference Type	| Is Forward	| Target Path |
| --- | --- | --- | --- |  
| StoppedToRunning	| FromState	| True	| Stopped|
|	| ToState	| True	| Running|
|	| HasCause	| True	| Reset|
| StoppingToStopped	| FromState	| True	| Stopping|
|	| ToState	| True	| Stopped|
| ClearingToStopped	| FromState	| True	| Clearing|
|	| ToState	| True	| Stopped|
| RunningToStopping	| FromState	| True	| Running|
|	| ToState	| True	| Stopping|
|	| HasCause	| True	| Stop|

 
#### PackMLExecuteStateMachineType {#sec-packmlexecutestatemachinetype}

The *PackMLExecuteStateMachineType* provides all of the base states defined in PackML. It is illustrated in [](#fig-packmlexecutestatemachinetype-illustration). The TR-88 specification does not define an initial State for this StateMachine, but typically the state machine use either the *Idle* or *Resetting* *State* as an initial *State*. [](#anx-informative-recommended-localized-names) provide recommended display names for the various states.

```{figure}
id: fig-packmlexecutestatemachinetype-illustration 
caption: PackMLExecuteStateMachineType illustration 
source: figures/fig_18_packmlexecutestatemachinetype-illustration.png
```

The *PackMLExecuteStateMachineType* is defined in [](#tbl-packmlexecutestatemachinetype-definition). *StateTypes* and *TransitionTypes* only exist in the type system, thus they do not have a modelling rule.


*Table - PackMLExecuteStateMachineType Definition* {#tbl-packmlexecutestatemachinetype-definition defines=PackMLExecuteStateMachineType}
| **Attribute** | **Value** |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| BrowseName | 4:PackMLExecuteStateMachineType |  |  |  |  |
| IsAbstract | False |  |  |  |  |

| **References** | **Node Class** | **BrowseName** | **DataType** | **TypeDefinition** | **Other** |
| --- | --- | --- | --- | --- | --- |
| Subtype of the 0:FiniteStateMachineType defined in OPC 10000-5 |  |  |  |  |  |
| 0:HasComponent | Object | 4:Completed |  | 0:StateType |  |
| 0:HasComponent | Object | 4:CompletedToResetting |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:Completing |  | 0:StateType |  |
| 0:HasComponent | Object | 4:CompletingToCompleted |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:Execute |  | 0:StateType |  |
| 0:HasComponent | Object | 4:ExecuteToCompleting |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:ExecuteToHolding |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:ExecuteToSuspending |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:Held |  | 0:StateType |  |
| 0:HasComponent | Object | 4:HeldToUnholding |  | 0:TransitionType |  |
| 0:HasComponent | Method | 4:Hold | Defined in [](#sec-hold-method). | < | O |
| 0:HasComponent | Object | 4:Holding |  | 0:StateType |  |
| 0:HasComponent | Object | 4:HoldingToHeld |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:Idle |  | 0:StateType |  |
| 0:HasComponent | Object | 4:IdleToStarting |  | 0:TransitionType |  |
| 0:HasComponent | Method | 4:Reset | Defined in [](#sec-packmlexecutestatemachinetype-reset-method). | < | O |
| 0:HasComponent | Object | 4:Resetting |  | 0:StateType |  |
| 0:HasComponent | Object | 4:ResettingToIdle |  | 0:TransitionType |  |
| 0:HasComponent | Method | 4:Start | Defined in [](#sec-start-method). | < | O |
| 0:HasComponent | Object | 4:Starting |  | 0:StateType |  |
| 0:HasComponent | Object | 4:StartingToExecute |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:StartingToHolding |  | 0:TransitionType |  |
| 0:HasComponent | Method | 4:Suspend | Defined in [](#sec-suspend-method). | < | O |
| 0:HasComponent | Object | 4:Suspended |  | 0:StateType |  |
| 0:HasComponent | Object | 4:SuspendedToHolding |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:SuspendedToUnsuspending |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:Suspending |  | 0:StateType |  |
| 0:HasComponent | Object | 4:SuspendingToHolding |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:SuspendingToSuspended |  | 0:TransitionType |  |
| 0:HasComponent | Method | 4:Complete | Defined in [](#sec-complete-method). | < | O |
| 0:HasComponent | Method | 4:Unhold | Defined in [](#sec-unhold-method). | < | O |
| 0:HasComponent | Object | 4:Unholding |  | 0:StateType |  |
| 0:HasComponent | Object | 4:UnholdingToExecute |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:UnholdingToHolding |  | 0:TransitionType |  |
| 0:HasComponent | Method | 4:Unsuspend | Defined in [](#sec-unsuspend-method). | < | O |
| 0:HasComponent | Object | 4:Unsuspending |  | 0:StateType |  |
| 0:HasComponent | Object | 4:UnsuspendingToExecute |  | 0:TransitionType |  |
| 0:HasComponent | Object | 4:UnsuspendingToHolding |  | 0:TransitionType |  |
| 0:HasComponent | Variable | 0:AvailableTransitions | 0:NodeId[] | 0:BaseDataVariableType | M |
| 0:HasComponent | Variable | 0:AvailableStates | 0:NodeId[] | 0:BaseDataVariableType | M |
				
This *FiniteStateMachine* supports multiple *Active* states. It also supports 19 *Transitions* and a *Method* for transition between states.
            
*Resetting*: In response to a *Reset* command, the unit/machine will transition to *Resetting* from either *Stopped* or *Completed*. In this state the unit/machine attempts to clear any standing errors or stop causes. If successful, the unit/machine transitions to *Idle*. No hazardous motion should happen in this state. The value of this *StateType* is 15

*Idle*: The unit/machine is in an error-free state, waiting to start. The unit/machine transitions automatically to *Idle* after all steps necessary for *Resetting* have been completed. All conditions achieved during *Resetting* are maintained. A *Start* command will transition the unit/machine from *Idle* to *Starting. *The value of this *StateType* is 4.

*Starting*: The unit/machine completes all steps necessary to begin execution of the active machine mode. A *Start* command will cause the unit/machine to transition from Idle to *Starting*. The unit/machine will transition automatically from *Starting* to *Execute* once all required steps have been completed. The value of this *StateType* is 3.

*Suspending*: The unit/machine will transition from *Execute* to *Suspending* if conditions external to the unit/machine require a pause in production. Such conditions include faults to upstream or downstream equipment. The decision to *Suspend* may be made be a supervisory system monitoring the production line conditions or by unit/machine sensors detecting downstream blockages or upstream product scarcity. (In the former case, the unit/machine is 'blocked"; in the latter case, the unit/machine is "starved") After all steps required to suspend the machine have been completed, the unit/machine will automatically transition to *Suspended* state. The value of this *StateType* is 13.

*Suspended*: The unit/machine is paused, waiting for external process conditions to clear. In this state, the unit/machine shall not produce product, but may, if required, dry-cycle. Once external conditions have returned to normal, the unit/machine will transition to *Unsuspending*, typically without operator intervention. The value of this *StateType* is 5.

*Unsuspending*: After all external process conditions that caused the unit/machine to suspend have cleared, the unit/machine completes all steps required to resume execution of the active machine mode. Once all required actions to unsuspend the unit/machine have been completed, the unit/machine will automatically transition to *Execute* state. The value of this *StateType* is 14.

*Holding*: The unit/machine will transition from *Execute* to *Holding* if conditions internal to the unit/machine require a pause in production. Such conditions would include low levels on materials required for production or other minor issues requiring operator service, for example. The decision to hold may be made automatically by the unit/machine itself or by an operator. After all steps required to hold the machine have been completed, the unit/machine will transition automatically to *Held* state. The value of this *StateType* is 10.

*Held*: The unit/machine is paused, waiting for internal process conditions to clear. In this state, the unit/machine shall not produce product, though it may, if required, dry-cycle. A transition to *Unholding* will occur once internal machine conditions have cleared or if the *Unhold* command is initiated by an operator. The value of this *StateType* is 11.

*Unholding*: After all internal process conditions that caused the unit/machine to hold have cleared, the unit/machine completes all steps required to resume execution of the active machine mode. Once all required actions to unhold the machine have been completed, the unit/machine will transition automatically to *Execute* state. The value of this *StateType* is 12.

*Execute*: If the unit/machine is actively carrying out the behaviour or activity defined by the selected mode, then the machine is in *Execute* state. If the unit/machine is in production mode, for example, this means that the machine is producing product. The value of this *StateType* is 6.

*Completing*: Once the process associated with the current mode has reached a defined threshold (e.g. the required number of products for the current job have been produced), the unit/machine transitions from *Execute* to *Completing*. In this state all steps necessary to shut down the current process are carried out. The machine then transitions automatically to *Completed* state. The value of this *StateType* is 16.

*Completed*: *Completed* indicates the process associated with the active mode has come to its defined end. The unit/machine will wait in this state until a *Reset* command is issued (in which case it will transition to *Resetting*), or until the unit/machine is *Stopped* or *Aborted*. The value of this *StateType* is 17.

The *Transitions* are described in [](#tbl-packmlexecutestatemachinetype-additional-references). This *FiniteStateMachine* also supports six *Method*s, for transitioning between states. This *StateMachine* includes transition to Holding from Unholding, *Starting*, *Unsuspending*, *Suspended*, *Suspending*, all of which are extension to the [ISA-TR88.00.02-2022](#ref-tr88) specification.

*Table - PackMLExecuteStateMachineType Additional References* {#tbl-packmlexecutestatemachinetype-additional-references}
| Source Path	| Reference Type	| Is Forward	| Target Path |
| --- | --- | --- | --- |  
| ResettingToIdle	| FromState	| True	| Resetting |
	|| ToState	| True	| Idle |
| IdleToStarting	| FromState	| True	| Idle |
	|| ToState	| True	| Starting |
	|| HasCause	| True	| Start |
| StartingToExecute	| FromState	| True	| Starting |
	|| ToState	| True	| Execute |
| ExecuteToSuspending	| FromState	| True	| Execute |
	|| ToState	| True	| Suspending |
	|| HasCause	| True	| Suspend |
| SuspendingToSuspended	| FromState	| True	| Suspending |
	|| ToState	| True	| Suspended |
| SuspendedToUnsuspending	| FromState	| True	| Suspended |
	|| ToState	| True	| Unsuspending |
	|| HasCause	| True	| Unsuspend |
| UnsuspendingToExecute	| FromState	| True	| Unsuspending |
	|| ToState	| True	| Execute |
| ExecuteToHolding	| FromState	| True	| Execute |
	|| ToState	| True	| Holding |
	|| HasCause	| True	| Hold |
| StartingToHolding	| FromState	| True	| Starting |
	|| ToState	| True	| Holding |
	|| HasCause	| True	| Hold |
| SuspendingToHolding	| FromState	| True	| Suspending |
	|| ToState	| True	| Holding |
	|| HasCause	| True	| Hold |
| SuspendedToHolding	| FromState	| True	| Suspended |
	|| ToState	| True	| Holding |
	|| HasCause	| True	| Hold |
| UnsuspendingToHolding	| FromState	| True	| Unsuspending |
	|| ToState	| True	| Holding |
	|| HasCause	| True	| Hold |
| UnholdingToHolding	| FromState	| True	| Unholding |
	|| ToState	| True	| Holding |
	|| HasCause	| True	| Hold |
| HoldingToHeld	| FromState	| True	| Holding |
	|| ToState	| True	| Held |
| HeldToUnholding	| FromState	| True	| Held |
	|| ToState	| True	| Unholding |
	|| HasCause	| True	| Unhold |
| UnholdingToExecute	| FromState	| True	| Unholding |
	|| ToState	| True	| Execute |
| ExecuteToCompleting	| FromState	| True	| Execute |
	|| ToState	| True	| Completing |
	|| HasCause	| True	| Complete |
| CompletingToCompleted	| FromState	| True	| Completing |
	|| ToState	| True	| Completed |
| CompletedToResetting	| FromState	| True	| Completed |
	|| ToState	| True	| Resetting |
	|| HasCause	| True	| Reset |
			


### Variables and VariableTypes {#sec-variables-and-variabletypes}

This section left blank.

### DataTypes {#sec-datatypes}

#### Overview {#sec-overview}

This section defines any enumeration or structure that are defined as part of the PackML specification. 


#### ProductionMaintenanceModeEnum {#sec-productionmaintenancemodeenum}

*ProductionMaintenanceModeEnum* describes the predefined modes. This is a default mode enumeration. A *Server* may define additional enumerations that describe the modes it supports, but any such enumeration must include "Production" as enumeration 1 and if Maintenance or Manual are included, they must be 2 and 3 respectively. Any additional modes must start at 4 or greater. If vendor specific or end user specific mode enumerations are included, they shall be defined as a subtype of this enumeration. ProductionMaintenanceModeEnum is the default enumeration that shall be used if no vendor or end user mode enumeration is defined. *ProductionMaintenanceModeEnum* is defined in [](#tbl-productionmaintenancemodeenum-values).

*Table - ProductionMaintenanceModeEnum values* {#tbl-productionmaintenancemodeenum-values defines=ProductionMaintenanceModeEnum}
| Name	| Value	| Description |
| --- | --- | --- |
| Invalid	| 0	| Not used |
| Production	| 1	| Machine is in production mode |
| Maintenance	| 2	| Machine is in maintenance mode |
| Manual	| 3	| Machine is in manual mode |


where the following definitions apply:
-Production corresponds to the PackML Production Mode which is routine production.
-Maintenance corresponds to the PackML Maintenance Mode which is the ability to run a machine independent of other machine in a production line.
-Manual corresponds to the PackML Manual Mode which provides direct control of the individual machine elements.


#### PackMLCountDataType {#sec-packmlcountdatatype}

The *PackMLCountDataType* is used to generate summary information about the system.  The information depending on the use might be related to produced product, defective materials or any other information that needs to be tracked. It is formally defined in [](#tbl-packmlcountdatatype-structure)

*Table - PackMLCountDataType Structure* {#tbl-packmlcountdatatype-structure defines=PackMLCountDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLCountDataType	| Structure	 | |
| ID	| Int32	| A user defined value that represents the consumed (processed or defective) material. Typically, this is an SKU number or a user material master number. |
| Name	| String	| The name is used to literally describe the material ID, and its associated material. |
| Unit	| EUInformation	| The unit tag is used to describe the names associated with a specific material used by the machine. |
| Count	| Int32	| The amount of consumed (processed or defective) material on the current production job. |
| AccCount	| Int32	| The cumulative count value of the material produced (or consumed). This counter gives the user a non-resetting counter that may be used for OEE calculations |


#### PackMLDescriptorDataType {#sec-packmldescriptordatatype}

The *PackMLDescriptorDataType* provides the PackML Parameter structure. The *PackMLDescriptorDataType* is formally defined in [](#tbl-packmldescriptordatatype-structure)

*Table - PackMLDescriptorDataType Structure* {#tbl-packmldescriptordatatype-structure defines=PackMLDescriptorDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLDescriptorDataType	| Structure	 | |
| ID	| Int32	| A unique number assigned to the parameter. |
| Name	| String	| The name of the parameter  |
| Unit	| EUInformation	| OPC UA engineering unit information |
| Value	| Float	| This is the numeric value of the parameter |


<!-- #### PackMLIngredientsDataType {#sec-packmlingredientsdatatype}

The *PackMLIngredientsDataType* provides the PackML Parameter structure. The *PackMLIngredientsDataType* is formally defined in [](#tbl-packmlingredientsdatatype-structure).



*Table - PackMLIngredientsDataType Structure* {#tbl-packmlingredientsdatatype-structure defines=PackMLIngredientsDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLIngredientsDataType	| Structure	 | |
| IngredientID	| Int32	| A unique number assigned to the ingredient. |
| Parameter	| PackMLDescriptorDataType[]	| The array of Parameter that correspond to the ingredient  | -->



#### PackMLProductDataType {#sec-packmlproductdatatype}

The *PackMLProductDataType* provides the PackML product information. The *PackMLProductDataType* is formally defined in [](#tbl-packmlproductdatatype-structure). 

*Table - PackMLProductDataType Structure* {#tbl-packmlproductdatatype-structure defines=PackMLProductDataType}
| Name	| Type	| Description |
| --- | --- | --- |
|ID|Int32| Numeric value used to report product identity for each product stream. |
|Name|String| String value used to further report the identity of the product within the product stream.|
|Unit|EUInformation| Unit of measure of each product stream.|
|PrimaryQty|Float| Product primary quantity value of each product stream.|
|ConsumedCount|Int32|Consumed count of each product stream.|
|ProcessedCount|Int32|Processed count of each product stream.|
|DefectiveCount|Int32|Defective count of each product stream.|
|AccConsumedCount|Int32|Accumulated consumption count of each product stream since last reset.|
|AccProcessedCount|Int32|Accumulated processed count of each product stream since last reset.|
|AccDefectiveCount|Int32|Accumulated defective count of each product stream since last reset.|

#### PackMLParameterRealDataType {#sec-packmlparameterrealdatatype}

*PackMLParameterRealDataType* provides the PackML PARAMETER_REAL structure where member Value has IEC data type REAL. *PackMLParameterRealDataType* is formally defined in [](#tbl-packmlparameterrealdatatype-structure).

*Table - PackMLParameterRealDataType Structure* {#tbl-packmlparameterrealdatatype-structure defines=PackMLParameterRealDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLParameterRealDataType	| Structure	 | |
| ID	| Int32	| A unique number assigned to the parameter |
| Name	| String	| The name of the parameter  |
| Unit	| EUInformation	| OPC UA engineering unit information |
| Value	| Float	| This is the numeric value of the parameter |

#### PackMLParameterStringDataType {#sec-packmlparameterstringdatatype}

*PackMLParameterStringDataType* provides the PackML PARAMETER_STRING structure where member Value has IEC data type STRING. *PackMLParameterStringDataType* is formally defined in [](#tbl-packmlparameterstringdatatype-structure).

*Table - PackMLParameterStringDataType Structure* {#tbl-packmlparameterstringdatatype-structure defines=PackMLParameterStringDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLParameterStringDataType	| Structure	 | |
| ID	| Int32	| A unique number assigned to the parameter. |
| Name	| String	| The name of the parameter  |
| Unit	| EUInformation	| OPC UA engineering unit information |
| Value	| String | This is the string value of the parameter |

#### PackMLParameterLRealDataType {#sec-packmlparameterlrealdatatype}

*PackMLParameterLRealDataType* provides the PackML PARAMETER_LREAL structure where member Value has IEC data type LREAL. *PackMLParameterLRealDataType* is formally defined in [](#tbl-packmlparameterlrealdatatype-structure).

*Table - PackMLParameterLRealDataType Structure* {#tbl-packmlparameterlrealdatatype-structure defines=PackMLParameterLRealDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLParameterLRealDataType	| Structure	 | |
| ID	| Int32	| A unique number assigned to the parameter. |
| Name	| String	| The name of the parameter  |
| Unit	| EUInformation	| OPC UA engineering unit information |
| Value	| Double	| This is the numeric value of the parameter |

#### PackMLParameterDIntDataType {#sec-packmlparameterdintdatatype}

*PackMLParameterDIntDataType* provides the PackML PARAMETER_DINT structure where member Value has IEC data type DINT. *PackMLParameterDIntDataType* is formally defined in [](#tbl-packmlparameterdintdatatype-structure).

*Table - PackMLParameterDIntDataType Structure* {#tbl-packmlparameterdintdatatype-structure defines=PackMLParameterDIntDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLParameterDintDataType	| Structure	 | |
| ID	| Int32	| A unique number assigned to the parameter. |
| Name	| String	| The name of the parameter  |
| Unit	| EUInformation	| OPC UA engineering unit information |
| Value	| Int32	| This is the numeric value of the parameter |

#### PackMLRecipeDataType {#sec-packmlrecipedatatype}

*PackMLRecipeDataType* provides the PackML RECIPE structure used to describe the product that the machine is making or can make. *PackMLRecipeDataType* is formally defined in [](#tbl-packmlrecipedatatype-structure).

*Table - PackMLRecipeDataType Structure* {#tbl-packmlrecipedatatype-structure defines=PackMLRecipeDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLRecipeDataType	| Structure	 | |
| ID	| Int32	| A unique number assigned to the recipe |
| Name	| String	| The name of the recipe  |
| Unit	| EUInformation	| OPC UA engineering unit information |
| PrimaryQty	| Float	| Primary quantity value of the recipe |
| ProcessVariables	| PackMLProcessVariablesDataType	| Recipe process variables |
| Ingredients	| PackMLIngredientsDataType	| Recipe ingredients |

#### PackMLCumulativeTimesDataType {#sec-packmlcumulativetimesdatatype}

*PackMLCumulativeTimesDataType* provides the PackML CUMULATIVE_TIMES structure used to track the total amount of cumulative time a machine unit has spent in each Mode and State.This data type is used inside the PMLa structure as an array. The user is able to decide the extent of the array depending on the strategy for resetting times. *PackMLCumulativeTimesDataType* is formally defined in [](#tbl-packmlcumulativetimesdatatype-structure).

*Table - PackMLCumulativeTimesDataType Structure* {#tbl-packmlcumulativetimesdatatype-structure defines=PackMLCumulativeTimesDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLCumulativeTimesDataType	| Structure	 | |
| AccTimeSinceRecet	| Int32	| Accumulated time since last reset  |
| ModeStateTimes	| PackMLModeStateTimesDataType[]	| Structured array of mode and state time values for each cumulative time tracker  |

#### PackMLModeStateTimesDataType {#sec-packmlmodestatetimesdatatype}

*PackMLModeStateTimesDataType* provides the PackML MODESTATE_TIMES structure used to track the total amount of cumulative time a machine unit has spent in each mode and state. *PackMLModeStateTimesDataType* is formally defined in [](#tbl-packmlmodestatetimesdatatype-structure).

*Table - PackMLModeStateTimesDataType Structure* {#tbl-packmlmodestatetimesdatatype-structure defines=PackMLModeStateTimesDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLModeStateTimesDataType	| Structure	 | |
| Mode	| Int32	|  Mode time values for each mode  |
| State	| Int32[]	|  State time values for each state in each mode  |

#### PackMLProcessVariablesDataType {#sec-packmlprocessvariablesdatatype}

*PackMLProcessVariablesDataType* provides the PackML PROCESS_VARIABLES structure used to describe the key process variables for a given recipe, such as speed or time setpoints. *PackMLProcessVariablesDataType* is formally defined in [](#tbl-packmlprocessvariablesdatatype-structure).

*Table - PackMLProcessVariablesDataType Structure* {#tbl-packmlprocessvariablesdatatype-structure defines=PackMLProcessVariablesDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLProcessVariablesDataType	| Structure	 | |
| Parameter_REAL | PackMLParameterRealDataType[]	| Structured array of recipe process Variable information for values with Float data type  |
| Parameter_STRING | PackMLParameterStringDataType[]	| Structured array of recipe process Variable information for values with String data type   |
| Parameter_LREAL | PackMLParameterLrealDataType[]	|  Structured array of recipe process Variable information for values with Double data type  |
| Parameter_DINT | PackMLParameterDintDataType[]	|  Structured array of recipe process Variable information for values with Int32 data type  |

#### PackMLIngredientsDataType {#sec-packmlingredientsdatatype}

*PackMLIngredientsDataType* provides the PackML INGREDENTS structure used to describe the raw materials that are needed for a given recipe. *PackMLProcessVariablesDataType* is formally defined in [](#tbl-packmlingredientsdatatype-structure).

*Table - PackMLIngredientsDataType Structure* {#tbl-packmlingredientsdatatype-structure defines=PackMLIngredientsDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLIngredientsDataType	| Structure	 | |
| Parameter_REAL | PackMLParameterRealDataType[]	|  Structured array of ingredient information for values with Float data type   |
| Parameter_STRING | PackMLParameterStringDataType[]	|  Structured array of ingredient information for values with String data type  |
| Parameter_LREAL | PackMLParameterLrealDataType[]	|  Structured array of ingredient information for values with Double data type  |
| Parameter_DINT | PackMLParameterDintDataType[]	|  Structured array of ingredient information for values with Int32 data type  |

#### PackMLEquipmentInterlockDataType {#sec-packmlequipmentinterlockdatatype}

*PackMLEquipmentInterlockDataType* provides the PackML EQUIPMENT_INTERLOCK structure used to provide an indicator of Blocked or Starved conditions at the machine unit when integrated into a complete production line.  *PackMLEquipmentInterlockDataType* is formally defined in [](#tbl-packmlequipmentinterlockdatatype-structure).

*Table - PackMLEquipmentInterlockDataType Structure* {#tbl-packmlequipmentinterlockdatatype-structure defines=PackMLEquipmentInterlockDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLEquipmentInterlockDataType	| Structure	 | |
| Blocked | Boolean	|  Indicator for unit/machine blocked |
| Starved | Boolean	|  Indicator for unit/machine starved |



### ReferenceTypes {#sec-referencetypes}

#### HasInterlock {#sec-hasinterlock}

This reference type is used to point to an Interlock. It is defined in [](#tbl-hasinterlock-reference-type)

*Table - HasInterlock reference type* {#tbl-hasinterlock-reference-type defines=HasInterlock}
| Attributes	| Value | | |
| --- | --- | --- | --- |
| BrowseName	| HasInterlock | | |
| InverseName	| InterlockFor | | |
| Symmetric	| False | | |
| IsAbstract	| False | | |
| References	| NodeClass	| BrowseName 	| Comment |
| Subtype of HasComponent defined in OPC 10000-5	 | | | |
| | | | |


#### HasAlarm {#sec-hasalarm}

This reference type is used to point to an Alarm. It is defined in [](#tbl-hasalarm-reference-type).

*Table - HasAlarm reference type* {#tbl-hasalarm-reference-type defines=HasAlarm}
| Attributes	| Value | | |
| --- | --- | --- | --- |
| BrowseName	| HasAlarm | | |
| InverseName	| AlarmFor | | |
| Symmetric	| False | | |
| IsAbstract	| False | | |
| References	| NodeClass	| BrowseName 	| Comment |
| Subtype of HasComponent defined in OPC 10000-5	 | | | |
| | | | |


#### HasAlarmHistory {#sec-hasalarmhistory}
          
This reference type is used to point to an Alarm History. It is defined in [](#tbl-hasalarmhistory-reference-type)

*Table - HasAlarmHistory reference type* {#tbl-hasalarmhistory-reference-type defines=HasAlarmHistory}
| Attributes	| Value | | |
| --- | --- | --- | --- |
| BrowseName	| HasAlarmHistory | | |
| InverseName	| AlarmHistoryFor | | |
| Symmetric	| False | | |
| IsAbstract	| False | | |
| References	| NodeClass	| BrowseName 	| Comment |
| Subtype of HasComponent defined in OPC 10000-5	 | | | |
| | | | |



#### HasWarning {#sec-haswarning}

This reference type is used to point to a Warning. It is defined in [](#tbl-haswarning-reference-type).

*Table - HasWarning reference type* {#tbl-haswarning-reference-type defines=HasWarning}
| Attributes	| Value | | |
| --- | --- | --- | --- |
| BrowseName	| HasWarning | | |
| InverseName	| WarningFor | | |
| Symmetric	| False | | |
| IsAbstract	| False | | |
| References	| NodeClass	| BrowseName 	| Comment |
| Subtype of HasComponent defined in OPC 10000-5	 | | | |
| | | | |


#### HasStopReason {#sec-hasstopreason}

This reference type is used to point to a StopReason. It is defined in [](#tbl-hasstopreason-reference-type).

*Table - HasStopReason reference type* {#tbl-hasstopreason-reference-type defines=HasStopReason}
| Attributes	| Value | | |
| --- | --- | --- | --- |
| BrowseName	| HasStopReason | | |
| InverseName	| StopReasonFor | | |
| Symmetric	| False | | |
| IsAbstract	| False | | |
| References	| NodeClass	| BrowseName | Comment | 
| Subtype of HasComponent defined in OPC 10000-5	 | | | |
| | | | |


### Methods {#sec-methods}

#### Overview {#sec-overview}

This section provides definition of the method used in this specification. These methods are referenced from more than one location or are part of more than one object in some cases. The functionality for the method is the same for all objects

#### SetUnitMode Method {#sec-setunitmode-method type=PackMLBaseObjectType method=SetUnitMode}

This *Method* allows an OPC UA *Client* to change the mode of the unit. *Parameters* are defined in [](#tbl-packmlbaseobjecttype-setunitmode-method-parameters)

**Signature**
```
SetUnitMode (
  [in]  0:Int32 RequestedMode);
```

*Table - SetUnitMode Method Parameters* {#tbl-packmlbaseobjecttype-setunitmode-method-parameters}
| Argument	| Description |
| --- | --- |
| RequestedMode	| The requested mode from the list of available modes in the enumeration from NodeID “UnitSupportedModes” in PackMLStatusObjectType |

Method result codes are defined in [](#tbl-packmlbaseobjecttype-setunitmode-method-result-codes)

*Table - SetUnitMode Method Result Codes* {#tbl-packmlbaseobjecttype-setunitmode-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
| Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| Bad_ArgumentsMissing	| See OPC 10000-4 – Services for the description of this result code (The Client did not specify all of the input arguments for the Method.) |
| Bad_TooManyArguments	| See OPC 10000-4 – Services for the description of this result code (The Client specified more input arguments than defined for the Method.) |
| Bad_InvalidArgument	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate in the operation level results that one or more of the input arguments are invalid. The inputArgumentResults contain the specific status code for each invalid argument.) |
| Bad_TypeMismatch	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that an input argument does not have the correct data type.) |


[](#tbl-packmlbaseobjecttype-setunitmode-method-addressspace-definition) specifies the *AddressSpace* representation for the *SetUnitMode Method*. *SetUnitMode* includes an *InputArgument*, where the input argument details are provided in [](#tbl-packmlbaseobjecttype-setunitmode-method-parameters).


*Table - SetUnitMode Method AddressSpace Definition* {#tbl-packmlbaseobjecttype-setunitmode-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName	| SetUnitMode | | | | |
| References	| NodeClass	| BrowseName 	| DataType	| TypeDefinition	| ModellingRule |
| HasProperty	| Variable	| InputArguments	| Argument[] 	| PropertyType	| Mandatory |


#### SetMachSpeed Method {#sec-setmachspeed-method type=PackMLBaseObjectType method=SetMachSpeed}

This *Method* allows an OPC UA *Client* to change the speed of the machine or unit. *Parameters* are defined in [](#tbl-packmlbaseobjecttype-setmachspeed-method-parameters)

**Signature**
```
SetMachSpeed (
  [in]  0:Float RequestedMachineSpeed);
```

*Table - SetMachSpeed Method Parameters* {#tbl-packmlbaseobjecttype-setmachspeed-method-parameters}
| Argument	| Description |
| --- | --- | 
| RequestedMachineSpeed	| The target machine speed |
| | |

Method result codes are defined in [](#tbl-packmlbaseobjecttype-setmachspeed-method-result-codes)

*Table - SetMachSpeed Method Result Codes* {#tbl-packmlbaseobjecttype-setmachspeed-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
| Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| Bad_ArgumentsMissing	| See OPC 10000-4 – Services for the description of this result code (The Client did not specify all of the input arguments for the Method.) |
| Bad_TooManyArguments	| See OPC 10000-4 – Services for the description of this result code (The Client specified more input arguments than defined for the Method.) |
| Bad_InvalidArgument	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate in the operation level results that one or more of the input arguments are invalid. The inputArgumentResults contain the specific status code for each invalid argument.) |
| Bad_TypeMismatch	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that an input argument does not have the correct data type.) |

[](#tbl-packmlbaseobjecttype-setmachspeed-method-addressspace-definition) specifies the *AddressSpace* representation for the *SetMachSpeed Method*. *SetMachSpeed* includes an array of *InputArguments*, where the input argument details are provided in [](#tbl-packmlbaseobjecttype-setmachspeed-method-parameters).

*Table - SetMachSpeed Method AddressSpace Definition* {#tbl-packmlbaseobjecttype-setmachspeed-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName	| SetMachSpeed| | | | |
| References	| NodeClass	| BrowseName 	| DataType	| TypeDefinition	| ModellingRule |
| HasProperty	| Variable	| InputArguments	| Argument[] 	| PropertyType	| Mandatory |


#### SetProduct Method {#sec-setproduct-method type=PackMLBaseObjectType method=SetProduct}

This *Method* allows an OPC UA *Client* to change product associated with this PackML system. *Parameters* are defined in [](#tbl-packmlbaseobjecttype-setproduct-method-parameters).

**Signature**
```
SetProduct (
  [in]  4:PackMLProductDataType[] Product);
```

*Table - SetProduct Method Parameters* {#tbl-packmlbaseobjecttype-setproduct-method-parameters}
| Argument	| Description |
| --- | --- | 
| Product	| This structure is an array of product definition, which includes the ProductId, ProcessVariables array and Ingredients array.  See 6.5.6 for a definition of the DataType. |
| | |


Method result codes are defined in [](#tbl-packmlbaseobjecttype-setproduct-method-result-codes)

*Table - SetProduct Method Result Codes* {#tbl-packmlbaseobjecttype-setproduct-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
| Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| Bad_ArgumentsMissing	| See OPC 10000-4 – Services for the description of this result code (The Client did not specify all of the input arguments for the Method.) |
| Bad_TooManyArguments	| See OPC 10000-4 – Services for the description of this result code (The Client specified more input arguments than defined for the Method.) |
| Bad_InvalidArgument	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate in the operation level results that one or more of the input arguments are invalid. The inputArgumentResults contain the specific status code for each invalid argument.) |
| Bad_TypeMismatch	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that an input argument does not have the correct data type.) |

[](#tbl-packmlbaseobjecttype-setproduct-method-addressspace-definition) specifies the *AddressSpace* representation for the *SetProduct Method*. *SetProduct* includes an array of *InputArguments*, where the input argument details are provided in [](#tbl-packmlbaseobjecttype-setproduct-method-parameters).

*Table - SetProduct Method AddressSpace Definition* {#tbl-packmlbaseobjecttype-setproduct-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName	| SetProduct | | | | |
| References	| NodeClass	| BrowseName 	| DataType	| TypeDefinition	| ModellingRule |
| HasProperty	| Variable	| InputArguments	| Argument[] 	| PropertyType	| Mandatory |


#### Abort Method {#sec-abort-method type=PackMLBaseStateMachineType method=Abort}

This *Method* is used as part of the *PackMLBaseStateMachineType*. It allows an OPC UA *Client* to change the state of this state machine to the *Aborting* state.

**Signature**
```
Abort ();
```

Method result codes are defined in [](#tbl-packmlbasestatemachinetype-abort-method-result-codes).

*Table - Abort Method Result Codes* {#tbl-packmlbasestatemachinetype-abort-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
|  Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| | |


[](#tbl-packmlbasestatemachinetype-abort-method-addressspace-definition) specifies the *AddressSpace* representation for the *Abort Method*. *Abort* has no input or output parameters and has no referenced objects or variables.

*Table - Abort Method AddressSpace Definition* {#tbl-packmlbasestatemachinetype-abort-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName | Abort | | | | |
| References | NodeClass | BrowseName | DataType | TypeDefinition | ModellingRule |
| | | | | | |


#### Clear Method {#sec-clear-method type=PackMLBaseStateMachineType method=Clear}

This *Method* is used as part of the *PackMLBaseStateMachineType*. It allows an OPC UA *Client* to change the state of this state machine to the *Cleared* state.

**Signature**
```
Clear ();
```

Method result codes are defined in [](#tbl-packmlbasestatemachinetype-clear-method-result-codes).


*Table - Clear Method Result Codes* {#tbl-packmlbasestatemachinetype-clear-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
|  Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| | |


[](#tbl-packmlbasestatemachinetype-clear-method-addressspace-definition) specifies the *AddressSpace* representation for the *Clear Method*. *Clear* has no input or output parameters and has no referenced objects or variables.

*Table - Clear Method AddressSpace Definition* {#tbl-packmlbasestatemachinetype-clear-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName | Clear | | | | |
| References | NodeClass | BrowseName | DataType | TypeDefinition | ModellingRule |
| | | | | | |


#### Stop Method {#sec-stop-method type=PackMLMachineStateMachineType method=Stop}

This *Method* is used as part of the *PackMLMachineStateMachineType*. It allows an OPC UA *Client* to change the state of this state machine to the *Stopping* state.

**Signature**
```
Stop ();
```

Method result codes are defined in [](#tbl-packmlmachinestatemachinetype-stop-method-result-codes)

*Table - Stop Method Result Codes* {#tbl-packmlmachinestatemachinetype-stop-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
|  Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| | |


[](#tbl-packmlmachinestatemachinetype-stop-method-addressspace-definition) specifies the *AddressSpace* representation for the *Stop Method*. *Stop* has no input or output parameters and has no referenced objects or variables.

*Table - Stop Method AddressSpace Definition* {#tbl-packmlmachinestatemachinetype-stop-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName | Stop | | | | |
| References | NodeClass | BrowseName | DataType | TypeDefinition | ModellingRule |
| | | | | | |


#### Reset Method {#sec-packmlmachinestatemachinetype-reset-method type=PackMLMachineStateMachineType method=Reset}

This *Method* is used as part of the *PackMLMachineStateMachineType*. It allows an OPC UA *Client* to change the state of this state machine to the *Resetting* state.

**Signature**
```
Reset ();
```

Method result codes are defined in [](#tbl-packmlmachinestatemachinetype-reset-method-result-codes).

*Table - Reset Method Result Codes* {#tbl-packmlmachinestatemachinetype-reset-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
|  Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| | |

[](#tbl-packmlmachinestatemachinetype-reset-method-addressspace-definition) specifies the *AddressSpace* representation for the *Reset Method*. *Reset* has no input or output parameters and has no referenced *Objects* or *Variables*.

*Table - Reset Method AddressSpace Definition* {#tbl-packmlmachinestatemachinetype-reset-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName | Reset | | | | |
| References | NodeClass | BrowseName | DataType | TypeDefinition | ModellingRule |
| | | | | | |

#### Reset Method {#sec-packmlexecutestatemachinetype-reset-method type=PackMLExecuteStateMachineType method=Reset}

This *Method* is used as part of the *PackMLExecuteStateMachineType*. It allows an OPC UA *Client* to change the state of this state machine to the *Resetting* state.

**Signature**
```
Reset ();
```

Method result codes are defined in [](#tbl-packmlexecutestatemachinetype-reset-method-result-codes).

*Table - Reset Method Result Codes* {#tbl-packmlexecutestatemachinetype-reset-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
|  Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| | |

[](#tbl-packmlexecutestatemachinetype-reset-method-addressspace-definition) specifies the *AddressSpace* representation for the *Reset Method*. *Reset* has no input or output parameters and has no referenced *Objects* or *Variables*.

*Table - Reset Method AddressSpace Definition* {#tbl-packmlexecutestatemachinetype-reset-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName | Reset | | | | |
| References | NodeClass | BrowseName | DataType | TypeDefinition | ModellingRule |
| | | | | | |


#### Complete Method {#sec-complete-method type=PackMLExecuteStateMachineType method=Complete}

This *Method* is used as part of the *PackMLExecuteStateMachineType*. It allows an OPC UA *Client* to change the state of this state machine to the *Completed* state.

**Signature**
```
Complete ();
```

Method result codes are defined in [](#tbl-packmlexecutestatemachinetype-complete-method-result-codes).

*Table - Complete Method Result Codes* {#tbl-packmlexecutestatemachinetype-complete-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
|  Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| | |

[](#tbl-packmlexecutestatemachinetype-complete-method-addressspace-definition) specifies the *AddressSpace* representation for the *Complete Method*. *Complete* has no input or output parameters and has no referenced objects or variables.

*Table - Complete Method AddressSpace Definition* {#tbl-packmlexecutestatemachinetype-complete-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName | Complete | | | | |
| References | NodeClass | BrowseName | DataType | TypeDefinition | ModellingRule |
| | | | | | |


#### Start Method {#sec-start-method type=PackMLExecuteStateMachineType method=Start}

This *Method* is used as part of the *PackMLExecuteStateMachineType*. It allows an OPC UA *Client* to change the state of this state machine to the *Starting* State and send parameters at the same time. Which is an extension to the [ISA-TR88.00.02-2022](#ref-tr88) specification. The parameter is defined in [](#tbl-packmlexecutestatemachinetype-start-method-parameters)

**Signature**
```
Start (
  [in]  4:PackMLDescriptorDataType[] Parameter);
```

*Table - Start Method Parameters* {#tbl-packmlexecutestatemachinetype-start-method-parameters}
| Argument	| Description |
| --- | --- |
| Parameter	| The array of parameter with Id, Name, Unit and Value can be used by the method. See 6.5.4 for the definition of the DataType. |

*Method* result codes are defined in [](#tbl-packmlexecutestatemachinetype-start-method-result-codes).

*Table - Start Method Result Codes* {#tbl-packmlexecutestatemachinetype-start-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
| Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| Bad_ArgumentsMissing	| See OPC 10000-4 – Services for the description of this result code (The Client did not specify all of the input arguments for the Method.) |
| Bad_TooManyArguments	| See OPC 10000-4 – Services for the description of this result code (The Client specified more input arguments than defined for the Method.) |
| Bad_InvalidArgument	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate in the operation level results that one or more of the input arguments are invalid. The inputArgumentResults contain the specific status code for each invalid argument.) |
| Bad_TypeMismatch	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that an input argument does not have the correct data type.) |

[](#tbl-packmlexecutestatemachinetype-start-method-addressspace-definition) specifies the *AddressSpace* representation for the *Start Method*. *Start* includes an array of *InputArguments*, where the input argument details are provided in [](#tbl-packmlexecutestatemachinetype-start-method-parameters).

*Table - Start Method AddressSpace Definition* {#tbl-packmlexecutestatemachinetype-start-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName	| Start | | | | |
| References	| NodeClass	| BrowseName 	| DataType	| TypeDefinition	| ModellingRule |
| HasProperty	| Variable	| InputArguments	| Argument[] 	| PropertyType	| Mandatory |


#### Unhold Method {#sec-unhold-method type=PackMLExecuteStateMachineType method=Unhold}

This *Method* is used as part of the *PackMLExecuteStateMachineType*. It allows an OPC UA *Client* to change the state of this state machine to the *Unholding* state.


**Signature**
```
Unhold ();
```

*Method* result codes are defined in [](#tbl-packmlexecutestatemachinetype-unhold-method-result-codes)

*Table - Unhold Method Result Codes* {#tbl-packmlexecutestatemachinetype-unhold-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
|  Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| | |

[](#tbl-packmlexecutestatemachinetype-unhold-method-addressspace-definition) specifies the *AddressSpace* representation for the *Unhold Method*. *Unhold* has no input or output parameters and has no referenced objects or variables.

*Table - Unhold Method AddressSpace Definition* {#tbl-packmlexecutestatemachinetype-unhold-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName | Unhold | | | | |
| References | NodeClass | BrowseName | DataType | TypeDefinition | ModellingRule |
| | | | | | |


#### Suspend Method {#sec-suspend-method type=PackMLExecuteStateMachineType method=Suspend}

This *Method* is used as part of the *PackMLExecuteStateMachineType*. It allows an OPC UA *Client* to change the state of this state machine to the *Suspending *state.

**Signature**
```
Suspend ();
```

*Method* result codes are defined in [](#tbl-packmlexecutestatemachinetype-suspend-method-result-codes)

*Table - Suspend Method Result Codes* {#tbl-packmlexecutestatemachinetype-suspend-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
|  Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| | |

[](#tbl-packmlexecutestatemachinetype-suspend-method-addressspace-definition) specifies the *AddressSpace* representation for the *Suspend Method*. *Suspend* has no input or output parameters and has no referenced objects or variables.

*Table - Suspend Method AddressSpace Definition* {#tbl-packmlexecutestatemachinetype-suspend-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName | Suspend | | | | |
| References | NodeClass | BrowseName | DataType | TypeDefinition | ModellingRule |
| | | | | | |


#### Unsuspend Method {#sec-unsuspend-method type=PackMLExecuteStateMachineType method=Unsuspend}

This *Method* is used as part of the *PackMLExecuteStateMachineType*. It allows an OPC UA *Client* to change the state of this state machine to the *Unsuspending* state.

**Signature**
```
Unsuspend ();
```

*Method* result codes are defined in [](#tbl-packmlexecutestatemachinetype-unsuspend-method-result-codes) 

*Table - Unsuspend Method Result Codes* {#tbl-packmlexecutestatemachinetype-unsuspend-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
|  Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| | |

[](#tbl-packmlexecutestatemachinetype-unsuspend-method-addressspace-definition) specifies the *AddressSpace* representation for the *Unsuspend Method*. *Unsuspend* has no input or output parameters and has no referenced *Objects* or *Variables*.


*Table - Unsuspend Method AddressSpace Definition* {#tbl-packmlexecutestatemachinetype-unsuspend-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName | Unsuspend | | | | |
| References | NodeClass | BrowseName | DataType | TypeDefinition | ModellingRule |
| | | | | | |

#### Hold Method {#sec-hold-method type=PackMLExecuteStateMachineType method=Hold}

This *Method* is used as part of the *PackMLExecuteStateMachineType*. It allows an OPC UA *Client* to change the state of this state machine to the *Holding* state.

**Signature**
```
Hold ();
```

*Method* result codes are defined in [](#tbl-packmlexecutestatemachinetype-hold-method-result-codes)

*Table - Hold Method Result Codes* {#tbl-packmlexecutestatemachinetype-hold-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
|  Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| | |

[](#tbl-packmlexecutestatemachinetype-hold-method-addressspace-definition) specifies the *AddressSpace* representation for the *Hold Method*. *Hold* has no input or output parameters and has no referenced objects or variables.

*Table - Hold Method AddressSpace Definition* {#tbl-packmlexecutestatemachinetype-hold-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName | Hold | | | | |
| References | NodeClass | BrowseName | DataType | TypeDefinition | ModellingRule |
| | | | | | |


#### SetInterlock Method {#sec-setinterlock-method type=PackMLBaseObjectType method=SetInterlock}

This *Method* allows an OPC UA *Client* to set an interlock associated with this PackML system parameter. The parameters for the *SetInterlock* *Method* are defined in [](#tbl-packmlbaseobjecttype-setinterlock-method-parameters).

**Signature**
```
SetInterlock (
  [in]  0:Int32   InterlockId,
  [in]  0:Boolean State);
```

*Table - SetInterlock Method Parameters* {#tbl-packmlbaseobjecttype-setinterlock-method-parameters}
| Argument	| Description |
| --- | --- |
| InterlockId	| ID of the target interlock to set or reset. The ID typically refer to the element in the Boolean Array in the MaterialInterlock tag. |
| State	| The state that the targeted interlock should be set to. True is set to interlocked, false is not interlocked. |

*Method* result codes are defined in [](#tbl-packmlbaseobjecttype-setinterlock-method-result-codes)
 

*Table - SetInterlock Method Result Codes* {#tbl-packmlbaseobjecttype-setinterlock-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
| Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.) |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_ArgumentsMissing	| See OPC 10000-4 – Services for the description of this result code (The Client did not specify all of the input arguments for the Method.) |
| Bad_TooManyArguments	| See OPC 10000-4 – Services for the description of this result code (The Client specified more input arguments than defined for the Method.) |
| Bad_InvalidArgument	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate in the operation level results that one or more of the input arguments are invalid. The inputArgumentResults contain the specific status code for each invalid argument.) |
| Bad_TypeMismatch	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that an input argument does not have the correct data type.) |

[](#tbl-packmlbaseobjecttype-setinterlock-method-addressspace-definition) specifies the *AddressSpace* representation for the *SetInterlock Method*. *SetInterlock* includes an array of *InputArguments*, where the input argument details are provided in [](#tbl-packmlbaseobjecttype-setinterlock-method-parameters).


*Table - SetInterlock Method AddressSpace Definition* {#tbl-packmlbaseobjecttype-setinterlock-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName	| SetInterlock | | | | |
| References	| NodeClass	| BrowseName 	| DataType	| TypeDefinition	| ModellingRule
| HasProperty	| Variable	| InputArguments	| Argument[] 	| PropertyType	| Mandatory

#### SetParameter Method {#sec-setparameter-method type=PackMLBaseObjectType method=SetParameter}

This *Method* allows an OPC UA *Client* to set the parameters that are by the machine.

**Signature**
```
SetParameter (
  [in]  4:PackMLDescriptorDataType[] Parameter);
```

*Table - SetParameter Method Parameters* {#tbl-packmlbaseobjecttype-setparameter-method-parameters}
| Argument	| Description |
| --- | --- |
| Parameter	| The array of parameter that can be used by the method |

*Method* result codes are defined in [](#tbl-packmlbaseobjecttype-setparameter-method-result-codes)

*Table - SetParameter Method Result Codes* {#tbl-packmlbaseobjecttype-setparameter-method-result-codes}
| Result Code	| Description |
| --- | --- |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |
| Bad_NotImplemented	| See OPC 10000-4 – Services for the description of this result code. (Requested operation is not implemented.) |
| Bad_NodeIdUnknown	| See OPC 10000-4 – Services for the description of this result code. (Used to indicate that the specified Object is not valid) |
| Bad_InvalidState	| See OPC 10000-4 – Services for the description of this result code. (The operation cannot be completed because the Object is closed, uninitialized or in some other invalid state.). If a machine determines that it is not in a state that allows parameter changes this error is returned. |
| Bad_MethodInvalid	| See OPC 10000-4 – Services for the description of this result code. (The Method id does not refer to a Method for the specified Object.) |

[](#tbl-packmlbaseobjecttype-setparameter-method-addressspace-definition) specifies the *AddressSpace* representation for the *SetParameter Method*. *SetParameter* includes an array of *InputArguments*, where the input argument details are provided in [](#tbl-packmlbaseobjecttype-setparameter-method-parameters).



*Table - SetParameter Method AddressSpace Definition* {#tbl-packmlbaseobjecttype-setparameter-method-addressspace-definition}
| Attribute	| Value | | | | |
| --- | --- | --- | --- | --- | --- |
| BrowseName	| SetParameter | | | | |
| References	| NodeClass	| BrowseName 	| DataType	| TypeDefinition	| ModellingRule
| HasProperty	| Variable	| InputArguments	| Argument[] 	| PropertyType	| Mandatory


### Alarms {#sec-alarms}

#### Overview {#sec-overview}

The section defines alarms. Alarms in PackML are provided via a set of tags. Alarms in OPC UA are provided via events and a full alarming system. This is a preferred method for providing alarms, but it does require some additional overhead. To allow the PackML information model to be implemented in smaller devices it was decided to initially support the existing Tag based representation of Alarm information, and to add the OPC UA *Event* based definition of alarms in the next release. *Servers* shall be able to report alarms in both manners, and *Clients* can use the manner that is most appropriate for them. Some smaller device might find it easier to just access the tags for Alarm information, but display system or other HMIs would probably make use of the OPC UA *Event* based system for alarming.

#### Alarm Tags {#sec-alarm-tags}

##### Overview {#sec-overview}

The following *VariableType* is used to report alarms in the PackML unit. In addition, the data is also available as a structured datatype, which is much like an event.

##### PackMLEventDataType {#sec-packmleventdatatype}

The PackMLEventDataType provides the PackML tag alarm structure. It is formally defined in [](#tbl-packmleventdatatype-structure). 


*Table - PackMLEventDataType Structure* {#tbl-packmleventdatatype-structure defines=PackMLEventDataType}
| Name	| Type	| Description |
| --- | --- | --- |
| PackMLEventDataType	| Structure	 | |
| ID	| Int32	| A unique number assigned to each type of alarm, stop or warning. |
| Value	| Int32	| An alarm, stop or warning message number associated to the ID to allow for user specific detail or to break down the Alarm.ID to greater detail |
| Message	| String	| The actual text of the alarm, stop or warning for those machines capable of providing string information |
| Category	| Int32	| A user defined value which indicates what type of alarm, stop or warning has occurred. E.g. electrical, mechanical, process limit, … |
| DateTime	| UtcTime	| The date and time that the alarm, stop or warning occurred |
| AckDateTime	| UtcTime	| The date and time that the alarm, stop or warning was Acknowledged, |
| Trigger	| Boolean	| This variable is true when the alarm is active  |


#### Alarm Events {#sec-alarm-events}

[note: This section will be defined in a future release]

<!-- `objecttypes` is a key in the manifest's `markdown` block, and the manifest names the
     file. Everything in object-types.md - its heading and all - is read in here, at the
     heading levels it was written with, so a part can hold several clauses rather than one.
     It is still one document - anchors declared there are cited from here and back.

     Where the include sits decides the depth: this one is at the top of the document, so the
     part opens at ##. Under a ## heading it would open at ###. -->


```{clause}
kind: profiles
```

```{clause}
kind: namespaces
```

```{clause}
kind: annex-a
```

## Recommended localized names {#anx-informative-recommended-localized-names annex=informative}

### Recommended state names for *StateMachine* *Variables* {#anx-recommended-state-names-for-statemachine-variables}


#### LocaleID "en" {#anx-recommended-display-names-for-localeid-en}


The recommended state display names for the LocaleId "en" and the State values for all *StateMachines* defined in this specification are listed in Table B.1

*Table - Recommended display names for LocaleId "en"* {#tbl-recommended-display-names-for-localeid-en}
| StateMachine	| Browse Name	| display name	| State Value |
| --- | --- | --- | --- |
| PackMLBaseStateMachineType	| Cleared	| Cleared	| 18 |
| | Aborting	| Aborting	| 8 |
| | Aborted	| Aborted	| 9 |
| PackMLMachineStateMachineType	| Running	| Running	| 19 |
| | Clearing	| Clearing	| 1 |
| | Stopping	| Stopping	| 7 | 
| | Stopped	| Stopped	| 2 |
| PackMLExecuteStateMachineType	| Resetting	| Resetting	| 15 |
| | Idle	| Idle	| 4 |
| | Starting	| Starting	| 3 |
| | Unsuspending	| Unsuspending	| 14 |
| | Suspended	| Suspended	| 5 |
| | Suspending	| Suspending	| 13 |
| | Execute	| Execute	| 6 |
| | Holding	| Holding	| 10 |
| | Held	| Held	| 11 |
| | Unholding	| Unholding	| 12 |
| | Completing	| Completing	| 16 |
| | Completed	| Completed	| 17 |



#### LocaleID "de" {#anx-recommended-display-names-for-localeid-de}


The recommended state display names for the LocaleId "de" are listed in Table B.2<break /><xref ref-type="other" rid="ref_382998185"> </xref>. 

*Table - Recommended display names for LocaleId "de"* {#tbl-recommended-display-names-for-localeid-de}
| StateMachine	| Browse Name	| display name	| State Value |
| --- | --- | --- | --- |
| PackMLBaseStateMachineType	| Cleared	| Geleert	| 18 |
| | Aborting	| Abbrechen	| 8 |
| | Aborted	| Abgebrochen	| 9 |
| PackMLMachineStateMachineType	| Running	| Im Betrieb	| 19 |
| | Clearing	| Leeren	| 1 |
| | Stopping	| Stoppen	| 7 | 
| | Stopped	| Gestoppt	| 2 |
| PackMLExecuteStateMachineType	| Resetting	| Rücksetzen	| 15 |
| | Idle	| Leerlauf	| 4 |
| | Starting	| Anlaufen	| 3 |
| | Unsuspending	| Aus Bereitschaft anlaufen	| 14 |
| | Suspended	| In Bereitschaft	| 5 |
| | Suspending	| Aussetzend	| 13 |
| | Execute	| Ausführen	| 6 |
| | Holding	| Innehalten	| 10 |
| | Held	| Angehalten	| 11 |
| | Unholding	| Wiederanlaufen	| 12 |
| | Completing	| Fertigstellen	| 16 |
| | Completed	| Vollständig	| 17 |


#### LocaleID "fr" {#anx-recommended-display-names-for-localeid-fr}


The recommended state display names for the LocaleId "fr" are listed in Table B.3

*Table - Recommended display names for LocaleId "fr"* {#tbl-recommended-display-names-for-localeid-fr}
| StateMachine	| Browse Name	| display name	| State Value |
| --- | --- | --- | --- |
| PackMLBaseStateMachineType	| Cleared	| Nettoyé	| 18 |
| | Aborting	| Annulation	| 8 |
| | Aborted	| Annulé	| 9 |
| PackMLMachineStateMachineType	| Running	| En fonction	| 19 |
| | Clearing	| Nettoyage	| 1 |
| | Stopping	| En cours d'arrêt	| 7 | 
| | Stopped	| Arrêté	| 2 |
| PackMLExecuteStateMachineType	| Resetting	| Réinitialisation	| 15 |
| | Idle	| Suspendu	| 4 |
| | Starting	| Démarrage	| 3 |
| | Unsuspending	| Repris	| 14 |
| | Suspended	| Suspendu	| 5 |
| | Suspending	| Suspendu (ing)	| 13 |
| | Execute	| Execute	| 6 |
| | Holding	| Tenu (ing)	| 10 |
| | Held	| Tenu	| 11 |
| | Unholding	| Libéré	| 12 |
| | Completing	| Achevé (ing)	| 16 |
| | Completed	| Achevé	| 17 |

## DataType {#anx-informative-datatype annex=informative}


### Mapping of elementary data types {#anx-mapping-of-elementary-data-types}


The mapping of IEC 61131-3 elementary data types to OPC UA data types is formally defined in OPC 30000 (PLCOpen companion specification). <xref ref-type="table" rid="tbl_71_mapping-iec-61131-3-elementary-data-types-to-opc-ua-built-in">Table 71</xref> is copied from that specification as a reference, any differences with OPC 30000 indicate that this specification is out of date.

*Table - Mapping IEC 61131-3 elementary data types to OPC UA built in data types* {#tbl-mapping-iec-61131-3-elementary-data-types-to-opc-ua-built-in-data-types}
| IEC 61131-3 elementary data types	| OPC UA built in data types	| Comment |
| --- | --- | --- | 
| BOOL	| Boolean	| A one bit value (true or false). |
| SINT	| SByte	| An 8 bit signed integer value. |
| USINT	| Byte	| An 8 bit unsigned integer value. |
| INT	| Int16	| A 16 bit signed integer value. |
| UINT	| UInt16	| A 16 bit unsigned integer value. |
| DINT	| Int32	| A 32 bit signed integer value. |
| UDINT	| UInt32	| A 32 bit unsigned integer value. |
| LINT	| Int64	| A 64 bit signed integer value. |
| ULINT	| UInt64	| A 64 bit unsigned integer value. |
| BYTE	| Byte	| The PLC open specific OPC UA simple data type BYTE is derived from the built in data type Byte. It describes that the type is used as bit string of length 8. |
| WORD	| UInt16	| The PLC open specific OPC UA simple data type WORD is derived from the built in data type UInt16. It describes that the type is used as bit string of length 16 |
| DWORD	| UInt32	| The PLC open specific OPC UA simple data type DWORD is derived from the built in data type UInt32. It describes that the type is used as bit string of length 32 |
| LWORD	| UInt64	| The PLC open specific OPC UA simple data type LWORD is derived from the built in data type UInt64. It describes that the type is used as bit string of length 64 |
| REAL	| Float	| OPC UA definition: An IEEE-754 single precision (32 bit) floating point value. IEC 61131-3 definition: Real (32 bit) with a range of values as defined in IEC 60559 for the basic single width floating-point format. Both standards are identical. |
| LREAL	| Double	| OPC UA definition: An IEEE-754 double precision (64 bit) floating point value. IEC 61131-3 definition: Long real (64 bit) with a range of values as defined in IEC 60559 for the basic double width floating-point format. Both standards are identical. |
| STRING	| String	| The PLC open specific OPC UA simple data type STRING is derived from the built in data type String. It describes that the type is used as a variable-length single-byte character string. |
| CHAR	| Byte	| The PLC open specific OPC UA simple data type CHAR is derived from the built in data type Byte. It describes that the type is used as single-byte character |
| WSTRING	| String	| OPC UA definition: A sequence of UTF8 characters. IEC 61131-3 definition: Variable-length double-byte character string |
| WCHAR	| UInt16	| The PLC open specific OPC UA simple data type WCHAR is derived from the built in data type UInt16. It describes that the type is used as double-byte character. |
| DT | DATE_AND_TIME	| DateTime	OPC UA definition: A 64-bit signed integer which represents the number of 100 nanosecond intervals since January 1, 1601.  IEC 61131-3 definition: Date and time of day. |
| DATE	| DateTime	| The PLC open specific OPC UA simple data type DATE is derived from the built in data type DateTime. It describes that the type is used as a date only. |
| TOD TIME_OF_DAY	| DateTime	| The PLC open specific OPC UA simple data type TOD is derived from the built in data type DateTime. It describes that the type is used as time of day only. |
| TIME	| Double  | The OPC UA simple data type Duration is derived from the built in data type Double. It describes that the type is used as interval of time in milliseconds. |



### Mapping of generic data types {#anx-mapping-of-generic-data-types}

The mapping of IEC 61131-3 generic data types to OPC UA *DataTypes* is formally defined in OPC 30000 (PLCOpen companion specification). <xref ref-type="table" rid="tbl_72_mapping-iec-61131-3-generic-data-types-to-opc-ua-data-types">Table 72</xref>. is copied from that specification as a reference, any differences with OPC 30000 indicate that this specification is out of date. This mapping definition is defined for completeness but is normally not used in an OPC UA *AddressSpace*.

*Table - Mapping IEC 61131-3 generic data types to OPC UA data types* {#tbl-mapping-iec-61131-3-generic-data-types-to-opc-ua-data-types}
| IEC 61131-3 generic data types	| OPC UA data types	| Description |
| --- | --- | --- | 
| ANY	| BaseDataType	| This abstract OPC UA DataType defines a value that can have any valid OPC UA DataType. |
| ANY_DERIVED	| BaseDataType	 | "" |
| ANY_ELEMENTARY	| BaseDataType	 | "" |
| ANY_MAGNITUDE	| BaseDataType	 | "" |
| ANY_NUM	| Number	| This abstract OPC UA DataType defines a number value that can have any of the OPC UA Number subtypes. | 
| ANY_REAL	| Number	 | "" |
| ANY_INT	| Number	 | "" |
| ANY_BIT	| Number	 | "" |
| ANY_STRING	| String	| This OPC UA Built-in DataType defines a Unicode character string that should exclude control characters that are not whitespaces (0x00 - 0x08, 0x0E-0x1F or 0x7F). |
| ANY_DATE	| DateTime	| This OPC UA Built-in DataType defines a Gregorian calendar date. It is a 64-bit signed integer which represents the number of 100 nanosecond intervals since January 1, 1601. |

### Mapping of derived data types {#anx-mapping-of-derived-data-types}

#### Mapping of enumerated data types {#anx-mapping-of-enumerated-data-types}

Both OPC UA and IEC 61131-3 allow the definition of enumerations on a data type or on a variable instance.

In OPC UA the enumerated *DataTypes* are defined as subtypes of *Enumeration*. The data has an *EnumStrings Property* that contains the possible string values. The value is transferred as integer on the wire where the integer defines the index into the *EnumStrings* array. The index is zero based and has no gaps. Another option is to provide the possible string values in the *Property EnumValues*. This option is used if individual integer values are assigned to the string. The used option depends on the way the string enumeration is defined in the *Controller* program. If integer values are assigned to the string values the *Property EnumValues* is used to represent the enumeration values. If the integer value is zero based and has no gaps the *EnumStrings Property* should be used since the processing on the client side is more efficient.

The definition on a variable instance is using the MultiStateDiscreteType Variable Type which defines also the *EnumStrings* or the *EnumValues Property* containing the enumeration values as string array.

Example for an enumerated data type declaration in IEC 61131-3:
```
TYPE 
  ANALOG_SIGNAL_TYPE : (SINGLE_ENDED, DIFFERENTIAL); 
END_TYPE
```

Example for use of an enumeration in a *Ctrl Variable* instantiation in IEC 61131-3:
```
VAR 
  Y : (Red, Yellow, Green); 
END_VAR
```

#### Mapping of array data types {#anx-mapping-of-array-data-types}

OPC UA provides the information if a value is an array in the *Variable* *Attributes* *ValueRank* and *ArrayDimensions*. Every data type can be exposed as array. Arrays can have multiple dimensions. The dimension is defined through the *Attribute* *ValueRank*. Arrays can have variable or fixed lengths. The length of each dimension is defined by the *Attribute* *ArrayDimensions*. The array index starts with zero.

IEC 61131-3 allows the declaration of array data types with one or multiple dimensions and an index range instead of a length.

OPC UA has no standard concept for defining special array data types or exposing index ranges.

Example for an array data type declaration in IEC 61131-3:
```
TYPE 
  ANALOG_16_INPUT_DATA : ARRAY [1..16] OF INT ; 
END_TYPE
```

Example for use of an array in a *Ctrl Variable* instantiation in IEC 61131-3:
```
 VAR 
  MyArray : ARRAY [1..16] OF INT; 
END_VAR
```
