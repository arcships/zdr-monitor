<!-- https://docs.oracle.com/en-us/iaas/Content/generative-ai/regions.htm -->
### Oracle Cloud Infrastructure Documentation
All Pages
Skip to main content
# Generative AI Regions
Find regions for OCI-hosted foundation models, externally hosted models, imported models, and agents and applications.
Regional availability depends on the model's hosting location and the features your application uses. Select an option to find supported regions, access methods, and model processing locations.
Select a Model Type or Use Case
| Model Type or Use Case | Where to Find Regional Information |
| Models by Region | Compare availability for Cohere, Meta Llama, OpenAI gpt-oss, Google Gemini, and xAI Grok. The tables group OCI-hosted and externally hosted models and show access modes by region. |
| Regions without local on-demand model hosting | Use a routing profile or routing header to access an on-demand model through another region. Direct access to externally hosted models depends on the provider and model. |
| Externally hosted models: routing and processing | Google and xAI host these models. OCI Generative AI sends inference requests to the provider. Check both OCI access regions and provider processing information:
Google Gemini Regions · xAI Grok Regions
| Imported models | Select the catalog for OC1, OC2, OC3, OC4, or OC19, then check hardware availability. The model must be supported in the realm and have a compatible unit shape in the region. |
| Agents and applications | Find model, tool, and project-memory availability for applications using the OCI Responses API and OCI Chat Completions API. |
## Region Names and Identifiers
Use the region identifier when configuring an API or CLI request. Each model-region page lists the relevant identifiers. For the OCI region inventory, see OCI Regions.
Government and sovereign model availability is listed separately by realm: OC2 , OC3 , OC4 , and OC19 . For imported models, use the realm catalogs.
## Services that Call into the Generative AI Service
Some OCI services call the Generative AI service. The following table lists the calling and destination regions for those service integrations.
There are OCI services which document (in the “*Oracle PaaS and IaaS Universal Credits Service Descriptions*”) that they make calls into the OCI Generative AI Service. For a given call into the OCI Generative AI Service, if the Calling Region and Destination Region are not the same, then a cross-region call will be made.
Area
| Calling Regions:
OCI regions from which (cross-region) calls can be made to the OCI Generative AI Service
| Destination Region:
OCI region offering OCI Generative AI Service
| Brazil | `GRU`, `VCP` | `GRU` |
| EU | `AMS`, `MRS`, `LIN`, `ARN`, `CDG`, `MAD`, `ZRH`, `FRA` | `FRA` |
| India | `BOM`, `HYD` | `HYD` |
| Japan | `KIX`, `NRT` | `KIX` |
| Saudi Arabia | `RUH` | `RUH` |
| UAE | `DXB` | `DXB` |
| UAE | `AUH` | `AUH` |
| UK | `CWL`, `LHR` | `LHR` |
| USA | `IAD` | `IAD` |
| USA | `SJC`, `ORD` | `ORD` |
| USA | `PHX` | `PHX` |
- Generative AI Regions
- Services that Call into the Generative AI Service
