##  Welcome to the **HEV-GLUE** User Guide!

**HEV-GLUE** is an open resource supporting comparative genomic analysis of  **Hepatitis E virus (HEV)**, developed using the **[GLUE](https://github.com/giffordlabcvr/gluetools)** software framework.

**HEV** is a major cause of acute viral hepatitis worldwide, particularly in developing regions with poor sanitation. It belongs to the Hepeviridae family and is classified as a positive-sense, single-stranded RNA virus. HEV primarily affects the liver, leading to inflammation and impaired liver function, though in most cases the infection is self-limiting.

**GLUE** is an open, integrated software toolkit designed for storing and interpreting sequence data. It supports the creation of bespoke **projects** that incorporate essential data items for comparative genomic analysis, such as sequences, multiple sequence alignments, genome feature annotations, and other associated data. Projects are loaded into the GLUE "engine," forming a **relational database** that [represents the semantic relationships between data items](https://github.com/giffordlabcvr/HEV-GLUE/wiki/Core-Schema). This foundation supports systematic comparative analyses and the development of sequence-based resources.

## Key Features


- **Comprehensive Database**: HEV-GLUE integrates genome feature definitions, reference genome sequences, multiple sequence alignments, and standardised metadata for all HEV genotypes and subtypes. 

- **GLUE Framework Integration**: Built on the GLUE software framework, HEV-GLUE offers an extensible platform for efficient, standardized, and reproducible computational genomic analysis of HEV.

- **Phylogenetic Structure**: Sequence data in HEV-GLUE is organized in a phylogenetically-structured manner, allowing users to explore evolutionary relationships easily.

- **Rich Annotations**: Annotated reference sequences enable rigorous comparative genomic analysis related to conservation, adaptation, structural context, and genotype-to-phenotype associations.

- **Automated Genotyping**: HEV-GLUE can perform automated genotyping of HEV sequences (including subgenomic sequences).

- **Exploratory and operational**: The GLUE framework allows sequence-based resources to be used for exploratory work in a research setting, as well as more operational processes performed in a public health setting.

## Getting Started

To begin using HEV-GLUE for comparative genomic analysis, follow these steps:

1. **Install GLUE**: First, [install the GLUE software framework](glue-tools.cvr.gla.ac.uk/#/installation), which forms the foundation of HEV-GLUE. 
2. **Install the HEV-Project**: Once GLUE is installed, HEV-GLUE can be installed as a prebuilt database, or constructed from scratch via a local project build process. The prebuilt database allows for quick setup, while the local build process allows for more customization.

* * * * *