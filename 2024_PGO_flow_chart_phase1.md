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
