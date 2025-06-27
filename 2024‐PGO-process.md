# Principles
* The PGO team and the expert group aims to identify "core concepts" that are generally applicable to the pharmaceutical industry. <br/>
* The core concepts should be conceptually more specific than foundational concepts, found for example in BFO, and more general than specific ontologies such as IDMP-O, clinical operations ontologies. <br/>
* The first domain in focus is research and early development (R & ED). NB: At the moment there is no formal definition of the pharmaceutical domains. <br/>
* The preferred core concepts are identified by experts based on their practice.<br/>
* If at all possible PGO will avoid minting new definitions and refer instead to existing authoritative ones.  <br/>
* Each definition must have a unique resource identifier.   <br/>
* While expert consensus is used as much as possible in order to support a wide adoption of the PGO controlled vocabulary, the PO steering group has decision power on a majority vote-basis.   <br/>
* The steering group can welcome new members any time (see: [PGO stakeholders and governance](https://github.com/PistoiaAlliance/Pistoia-Alliance-Pharma-General-Ontology/wiki/1-PGO-2024-Stakeholders-and-Governance)).  <br/>
* The expert group can be expanded or updated as needed any time (see: [PGO stakeholders and governance](https://github.com/PistoiaAlliance/Pistoia-Alliance-Pharma-General-Ontology/wiki/1-PGO-2024-Stakeholders-and-Governance)).  <br/>

# PGO 2024 Process flow

<!-- Table Of Contents -->
- [Initial core concepts](#initial-core-concepts)
- [Core concept identification](#core-concept-identification)
- [Preliminary definition gathering from the sponsor experts](#preliminary-definition-gathering-from-the-sponsor-experts)
  * [Classification in "simple" to "complex" concepts](#classification-in--simple--to--complex--concepts)
- [Expert opinion input](#expert-opinion-input)
- [Alignment calls](#alignment-calls)
- [Decision from the PGO steering committee](#decision-from-the-pgo-steering-committee)
- [Coding in LinkML and output.](#coding-in-linkml-and-output)

# Simplified PGO phase 1 flow

```mermaid 
 graph TD; 

a1(Create PGO core concept list - R&ED scope in phase 1)
a2(Identify definitions and vocabularies for each concept. )
a3(Discuss and recommend definitions. If required: recommend additional core concepts to be added to list)
a4(Approve definitions )
a5(Disseminate recommendations for approved core concepts)

a1 --> a2 --> a3 --> a4 --> a5

```




## Initial core concepts

The creation of a "Pharma general ontology" (PGO) was proposed in 2023 as the focus of the working group “Tools” within the FAIR Implementation Project of the Pistoia Alliance. <br/>

Experts from various companies participating in the project were consulted and tasked to provide a list of their “top 40 concepts” in the pharmaceutical industry. (The companies included: AstraZeneca, Bayer, Bristol Myers Squibb, Elsevier, Elucidata, Iqvia, Merck KgaA, Nagarro, Novartis, Novo Nordisk, Pfizer , Roche and Semantic Arts). <br/>

After several iterations, a set of “core concepts,” primarily within the R&D domain, was identified. 
This list served as the starting point for the PGO 2024 project. [^PGO_start_list]  <br/>
Reference: https://github.com/PistoiaAlliance/Pistoia-Alliance-Pharma-General-Ontology/wiki/Original-PGO-term-list-from-the-FAIR-2023-project <br/>

## Core concept identification
In this phase each core concept is assigned a temporary label, for example "cell".
The label may be changed at a later stage for example, based on an expert recommendation. <br/>
The initial list of Core Concept (more precisely their initial labels) was provided by the FAIR implementation project in 2023. See: [Initial Core concept list](#Initial_core_concepts)

## Preliminary definition gathering from the sponsor experts
For each label the experts of the sponsor group provide one or more preferred definitions, including a definition text and publicly accessible URI.Initially this list was collected on an Excel sheet. The list of experts can be found in [PGO experts](https://github.com/PistoiaAlliance/Pistoia-Alliance-Pharma-General-Ontology/wiki/PGO-2024-expert-list).

### Classification in "simple" to "complex" concepts
This intermediate step involved polling the steering group experts and provided a first rough classification of the core concepts list in terms of simple, complicated or complex core concepts. See: [Clear,Complicated, Complex concepts](https://github.com/PistoiaAlliance/Pistoia-Alliance-Pharma-General-Ontology/wiki/Clear,-Complicated,-Complex-Core-concepts:-definitions-and-ways-of-working). In order not to waste precious expert time the concept is deemed simple where initially discussed by a reduced set of experts within the steering group.

This resulted in the [PGO core concept list](https://github.com/PistoiaAlliance/Pistoia-Alliance-Pharma-General-Ontology/wiki/A-Core-concepts-list-of-PGO).

## Expert opinion input
For each core concept deemed complicated or complex, and input request is issued to the expert group (see: [PGO experts](https://github.com/PistoiaAlliance/Pistoia-Alliance-Pharma-General-Ontology/wiki/PGO-2024-expert-list)). The input request includes the initial proposals put forward by the steering group and provides a mean to provide comments, preferences and alternative definitions, via a set of Excel sheet on the [Sharepoint for the Expert group](https://pistoiaallianceorg.sharepoint.com/sites/PharmaGeneralOntology/Shared%20Documents/Forms/AllItems.aspx). One Excel sheet for each core concept under consideration is used. The Excel sheets are structured according to the same template. <br/>
The expert group also includes the Project Managers and experts from other ontology projects at the Pistoia Alliance.

## Alignment calls
During the alignment calls, experts that contributed to the definition or are part of the steering group discuss the merits of different definitions and make a consensus proposal to the PGO steering group for their decisions. The outcome of the discussions are documented in the Wiki pages of the [PGO Github private repository](https://github.com/PistoiaAlliance/Pistoia-Alliance-Pharma-General-Ontology). There is one wiki page for each core concept. Expert recommendation include for example: preferred definition and URI, change of label of the core concept, creation of an additional concept label, merging of one or more concept into one, using a specific definition for a give context or foreseen use case scenario.<br/>

During the alignment calls, it's also possible that additional information is requested to the [Project Management Office](https://github.com/PistoiaAlliance/Pistoia-Alliance-Pharma-General-Ontology/wiki/1-PGO-2024-Stakeholders-and-Governance#project-management-office-pmo--project-managerpm-and-ontology-pm). The Pistoia Alliance project managers can contribute also directly raising and solving issues on the [PGO Github private repository](https://github.com/PistoiaAlliance/Pistoia-Alliance-Pharma-General-Ontology). 


## Decision from the PGO steering committee
Once an expert recommendation has been provided the PGO steering committee may approve the recommendation. The steering committee may also require additional clarification to the expert group for a given concept. This requires an additional set of alignment calls.


## Coding in LinkML and output.
[LinkML](https://linkml.io/) was chose by the steering group as the means to code the PGO controlled vocabulary in 2024. 
Once a given core concept label, definition, URI etc. are approved by the steering group the core concept is coded in LinkML (link to be created). The LinkML code is also stored in [PGO Github private repository](https://github.com/PistoiaAlliance/Pistoia-Alliance-Pharma-General-Ontology).
Output files in different formats, for example OWL, can be generated from the LinkML and disseminated for example via the [Pharma General Ontology webpage](https://www.pistoiaalliance.org/project/pharma-general-ontology/). 

<!-- PGO flow 2024-2025 = Phase 1 -->
```mermaid 
graph TD

s100{{Stakeholder}} --> |action| a100[artefact-data]
c100[[recurrent-process-meetings]]

 
s1{{PGO Steering Committee-}}
s2{{PGO Expert Group}}
s3{{Pistoia Ontologies Project Managers/Project Management Office}}
%% s4{{Pistoia Members}} 
s10{{PGO Steering Committee-Phase1-evaluation-2025-06}}

a1[FAIR 2023 working group output concept list]
a2[PGO core concept candidate list- Phase 1]  
a3[PGO core concept candidate list- Phase 2]  
a5[PGO Core-concept-candidate-definitions. XLS / Github Wiki]
%% a55[PGO Github Wiki]
a6[de-prioritized concepts list . Wiki]

a10[Core-concept-proposal-recommendations.GithUb.Private.WIki]
a11[Core-concept_Phase1.LinkML.yaml]
a12[Core-concept_Phase1/.owl/.rdf/.md]

c4[[ PGO expert alignment meetings / weekly to monthly frequency/ phase 1 2024-2025 ]]

%% b1[/PGO-sharepoint-private/PGO_members/]
%% b2[/PGO-Github-private/PGO_funders/]
b3[/PGO-Github-public/]
b4[/PGO-Webpage-public/PA_members/]

a1-->s1-->|2024-05 decision| a2 
%%s1 --> |request input/ raise / address Issues| --> s3 
s2 --> |request input/ raise / address Issues| s3 -->a10

a2 --> |collect recommended definitions| a5--> s2 
%%s3 --> |request input| s1
s3 --> |request input/ raise / address Issues| s2 

s2--> c4 -->|meetings, emails, raise & address GitHub issues | a10 --> s10 --> |approve expert recommendations| a11 --> a12 
 
a12 --> |dissemination|b3
a12 --> |dissemination|b4

s10 --> |request more experts input on pending core-concepts| a3
s10 --> |de-prioritize| a6
s10 --> |approve additional core-concepts to be defined| a3 

 ```

[PGO Expert group](https://github.com/PistoiaAlliance/Pistoia-Alliance-Pharma-General-Ontology/wiki/PGO-2024-expert-list)
