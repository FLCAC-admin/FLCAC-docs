---
title: FLCAC Repositories
description: List of repositories on the FLCAC
abbreviations:
    EPA: US Environmental Protection Agency
    FHWA: Federal Highways Administration
    NETL: National Energy Technology Laboratory
    NREL: National Renewable Energy Laboratory
    NIST: National Institute of Standards and Technology
    USFS: US Forest Service
    FPL: Forest Products Laboratory
    ANL: Argonne National Laboratory
---

## Repository List

The repositories available on the FLCAC are shown below.
Visit the FLCAC Collaboration Server to [Access these Repositories](https://www.lcacommons.gov/lca-collaboration).
See [Accessing FLCAC Data](Accessing_data.md) for information on how to download and use data.
Repositories are classified as the following types:

- **LCI**: contains Life Cycle Inventory data as {term}`unit processes <unit process>` or {term}`system processes <system process>` or input-output data.
- **LCIA**: Repositories of Life Cycle Inventory Assessment methods
- **Merged**: Compilations of multiple LCI and LCIA respositories. See [Commons Merged](Commons_merged.md).
- **Background**: Repositories with background data such as flow lists.
- **Legacy**: Repositories with LCI data not actively maintained.

| Type            |  Name                                    | Owner           | Contact Information                                           | Upcoming Updates |
| --------------- | ---------------------------------------- | ----------------| ------------------------------------------------------------- | ---------------- |
| LCI             | [US Life Cycle Inventory (USLCI)](#us-life-cycle-inventory)| NREL | uslci@erg.com or lci@nrel.com                          | USLCI is updated quarterly.               |
| LCI             | [US Electricity Baseline](#us-electricity-baseline)                  | Federal LCA Commons            | https://github.com/NETL-RIC/ElectricityLCI                       | Hover[^eLCI] for ongoing updates |
| LCI             | [Asphalt and Concrete Mixtures](#pavement-lca)  | FHWA     |                                                               |                  |
| LCI             | Heavy Equipment Operation                | EPA             |                                                               |                  |
| LCI             | Construction and Demolition Debris (CDD) | EPA             | lca@epa.gov with subject line containing [CDD LCI]            |
| LCI             | Cement and Concrete                      | ANL             |                                                               |                  |
| LCI             | Coal Extraction                          | NETL            | lca@netl.doe.gov                                              |                  |
| LCI             | Forestry and Forest Products             | USFS FPL        | https://research.fs.usda.gov/fpl/contactus                    | Hover[^Woody] for ongoing updates.                   |
| LCI             | Forestry and Forest Products             | USFS FPL / CORRIM | info@corrim.org                                             | Hover[^Woody] for ongoing updates.                   |
| LCI             | Construction Materials                   | NIST            |                                                               |  
| LCI             | Building Systems                   | NIST            |                                                               |                  |
| LCI             | USEEIO v2.0                              | EPA             | [useeio@epa.gov](mailto:useeio@epa.gov)                       |                  |
| LCI             | USEEIO v1.1                              | EPA             | [useeio@epa.gov](mailto:useeio@epa.gov)                       |                  |
| LCIA            | ReCiPe 2016                              | Federal LCA Commons                                  | [FederalLCACommons@erg.com](mailto:FederalLCACommons@erg.com) |                  |
| LCIA            | TRACI 2.1                                | Federal LCA Commons                                  | [FederalLCACommons@erg.com](mailto:FederalLCACommons@erg.com) |                  |
| LCIA            | TRACI 2.2                                | Federal LCA Commons                                  | [FederalLCACommons@erg.com](mailto:FederalLCACommons@erg.com) |                  |
| LCIA            | CED Method                               | Federal LCA Commons                                  | [FederalLCACommons@erg.com](mailto:FederalLCACommons@erg.com) |                  |
| LCIA            | ImpactWorld+                             | Federal LCA Commons                                  | [FederalLCACommons@erg.com](mailto:FederalLCACommons@erg.com) | ImpactWorld+ v2 coming soon |
| LCIA            | IPCC Global Warming Potentials           | Federal LCA Commons                                  | [FederalLCACommons@erg.com](mailto:FederalLCACommons@erg.com) |                  |
| LCIA            | FEDEFL Inventory Methods                 | Federal LCA Commons                                  | [FederalLCACommons@erg.com](mailto:FederalLCACommons@erg.com) |                  |
| LCIA            | Characterization Factors for Construction Material EPD Indicators (ISO21930-LCIA-US) | EPA      | [embodiedcarbon@epa.gov](mailto:embodiedcarbon@epa.gov)       |                  |
| Merged          | Commons Merged (alpha)                   | Federal LCA Commons                                  | [FederalLCACommons@erg.com](mailto:FederalLCACommons@erg.com) |                  |
| Merged          | Commons Merged Hybrid (with USEEEIO) (alpha)  | Federal LCA Commons                             | [FederalLCACommons@erg.com](mailto:FederalLCACommons@erg.com) |                  |
| Background      | Federal Elementary Flow List             | Federal LCA Commons                                  | [FederalLCACommons@erg.com](mailto:FederalLCACommons@erg.com) |                  |
| Background      | Federal LCA Commons Core Database        | Federal LCA Commons                                  | [FederalLCACommons@erg.com](mailto:FederalLCACommons@erg.com) |                  |

[^eLCI]: U.S. 2023 Baseline; new residual mix datasets; new international generation mixes.

[^Woody]: Clear connections to USLCI. Additional processes for the full forest product’s supply chain from forest management and harvesting to primary forest products like lumber and secondary forest products like wood flooring. Combining the USFS FPL and the CORRIM Forestry and Forest Products repository into one.

## US Life Cycle Inventory

The NREL U.S. Life Cycle Inventory Database (USLCI) is a home for U.S. industry LCI data. The USLCI database provides individual gate-to-gate, cradle-to-gate, and cradle-to-grave accounting of the energy and material flows into and out of the environment that are associated with producing a material, component, or assembly in the U.S.

For more information, please visit the [USLCI Homepage](https://www.nrel.gov/analysis/lci.html) or the [USLCI GitHub Site](https://github.com/FLCAC-admin/uslci-content/releases) for the latest changes.
A change log for each release is listed on [Repository Change Logs](Release_Change_Logs.md).

📺 🔉 [Training videos are also provided](video.md) for accessing, using, and submitting data to the USLCI.

## US Electricity Baseline

The U.S. Electricity Baseline is a regionalized life cycle inventory for electricity generation and consumption in the U.S.
It is a joint effort with participation from NETL, EPA, and NREL.
The dataset is developed using the ElectricityLCI python package available on [GitHub](https://github.com/NETL-RIC/ElectricityLCI).
See the underlying python package or the list of [Frequently Asked Questions](eLCI_FAQ.md) for more details on its development and use.

## Pavement LCA

### [LCA Pave Tool](https://www.fhwa.dot.gov/pavement/lcatool/)

> LCA Pave is a Microsoft® Excel® based tool developed by FHWA that can be used to assess environmental impacts of pavement material and design decisions. <br> <br>
> The tool is intended to be used as a training and informational product only and for voluntary use by agencies and individuals with an understanding of fundamental LCA principles. Its use is not required by Federal statute or regulation.
>
> -- FHWA.dot.gov

### [Sustainable Pavement Reference Library](https://www.fhwa.dot.gov/pavement/sustainability/library/)

This website links to many useful resources regarding pavement LCA, pavement EPDs and sustainable pavement programs.

---
% block for footnotes
