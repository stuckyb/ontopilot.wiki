# OntoPilot: Software for Ontology Development and Deployment

## Introduction

### Developing ontologies with OntoPilot

OntoPilot is first and foremost a system for managing the development of ontologies.  The key idea behind OntoPilot is the use of simple, familiar, tabular data formats, such as spreadsheet files or CSV files, to manage the specification and development of an ontology.  Ontology components are described as rows in tabular data files, and these files then become the "source code" for "compiling" the ontology.  This has multiple benefits, including:

1. Familiar spreadsheet software, such as LibreOffice Calc and Excel, become tools for writing ontologies.
2. Ontology development is easily modularized by organizing terms into separate source files.
3. Anyone with basic spreadsheet skills can contribute to ontology development without investing a great deal of time in learning specialized ontology editing tools or ontology implementation languages.  This makes it much easier for domain experts to directly participate in the process of creating and reviewing an ontology.

OntoPilot is intended to manage four major tasks in ontology development: 1) importing existing terms from other ontologies; 2) defining new terms in a new ontology; 3) generating release versions of an ontology; and 4) creating documentation for an ontology.  These tasks are controlled by a simple project configuration file and a set of tabular data files that act as the source code for building a new, complete ontology.

### Data reasoning with OntoPilot

OntoPilot can also be used in data ingest pipelines to "pre-reason" raw source data prior to inserting it in a triple store.  Why is this useful?  The basic problem is that even though the ontologies we use often support sophisticated reasoning, triple store databases typically either do not support complex reasoning tasks or reasoning over large data sets in real time is too slow to be practical.  One solution is to reason data *before* adding it to a triple store.  Then, the triple store can be optimized to perform very fast SPARQL queries without inferencing overhead.  OntoPilot provides a highly customizable pre-reasoning solution that is easy to integrate with other data processing software.


## OntoPilot documentation

This documentation is still incomplete.  Most notably, documentation for using OntoPilot in data ingest pipelines is missing.

1. Guide to developing ontologies with OntoPilot
    1. [Install OntoPilot](Installation)
    1. [Create a new ontology project](Creating-a-new-ontology-project)
    1. [Define new terms for the ontology](wiki/Ontology-development)
    1. [Define the ontology's import modules](wiki/Managing-imports)
    1. [Build the ontology](wiki/Building-the-ontology)
    1. [Make a release version of the ontology](wiki/Releasing-the-ontology)
    1. [Create documentation for the ontology](wiki/Ontology-documentation)
1. [Command-line reference](wiki/Command-line-reference)

