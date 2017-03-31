# Importing terms from external source ontologies

## Overview

As you define terms for your new ontology, you will probably need to use at least some terms from other ontologies, either as parent classes or properties for your own terms or in formal, logical definitions of your new terms.  If you use terms from other ontologies, you need some way to import those terms into your new ontology.  OWL provides an `import` mechanism that can be used to import external ontologies in their entirety, but this is usually discouraged because you will often use only a small subset of terms from an external ontology.  In that case, importing the entire external ontology to get only a handful of terms is inefficient.  A better approach is to create import "modules" by extracting a set of terms from an external ontology and saving the extracted terms to a standalone OWL file.  These import module OWL files can then be imported by your new ontology.

The files in the directory `src/imports` in your ontology project directory define which terms your ontology needs to import from other ontologies.  There is a single top-level imports file, called `imported_ontologies.csv` by default, which lists all of the ontologies that you wish to import.  For each imported ontology (and each row in `imported_ontologies.csv`), there is a corresponding CSV or spreadsheet file that lists all of the terms to import from the external ontology.  Thus, the procedure for importing terms from an external ontology is as follows (assuming you are using the [default project folder structure](https://github.com/stuckyb/ontopilot/wiki/Creating-a-new-ontology-project)).

1. Add a row for the external ontology to `imported_ontologies.csv`.
2. Create a CSV file or spreadsheet file to contain terms from the external ontology.  The name of this file must correspond to the file name given in `imported_ontologies.csv` (see details below).
3. Add the terms to import from the external ontology to the new CSV or spreadsheet file.

When you build your ontology, OntoPilot will read the ontology-specific CSV files and use them, along with OWLTools, to generate syntactic locality import modules for each source ontology, using the STAR method implemented by the OWL API's [SyntacticLocalityModuleExtractor](http://owlapi.sourceforge.net/javadoc/uk/ac/manchester/cs/owlapi/modularity/SyntacticLocalityModuleExtractor.html).


## The structure of the imports source files

### Top-level imports file

This file is called `imported_ontologies.csv` by default.  Each row in the file specifies one external ontology from which an import module should be extracted.

|Column&nbsp;name|Description|
|--------------|----------|
|*Name*|The name of the external ontology; this can be any character string.|
|*IRI*|The location of the ontology; this must be a functional HTTP URL.|
|*Entities file*|The name of the CSV or spreadsheet file containing the entities to import from the external ontology.|
|*Ignore*|If the value of this field is "true", "yes", "t", or "y" (not case sensitive), then the row will be ignored by OntoPilot when building the import modules.  This provides a way to "comment out" one or more source ontologies if, for whatever reason, you don't want them included in the set of import modules.


### Ontology-specific entities files

These files list the terms to import from a single external source ontology.

|Column&nbsp;name|Description|
|--------------|----------|
|*ID*|The identifer of an entity to import.  This can be specified as a label (e.g., `'whole plant'` or `PO:'whole plant'`), a full IRI (e.g., `http//purl.obolibrary.org/obo/BFO_0000002`), a prefix IRI (e.g., `obo:BFO_0000002`, assuming the prefix `obo` is defined to mean `http://purl.obolibrary.org/obo/`), or an OBO ID (e.g., `BFO:0000002`).|
|*Method*|The method (algorithm) to use when constructing an import module.  This must be one of either `locality` or `single`.  If this column is missing or no value is provided, `locality` is used by default.  For more information about these methods, see the section "Module extraction methods" below.|
|*Related entities*|Whether to retrieve entities that are related to the target entity for inclusion in the import module.  This can either be empty, in which case no related entities are explicitly retrieved, or it can be a comma-separated list of one or more of the following values: `ancestors`, `descendants`, `equivalents`, `disjoints`, `domains`, `ranges`, `inverses`, `types`, or `property assertions`.  For more information, see "Retrieving related entities", below.|
|*Exclude*|If the value of this field is “true”, “yes”, “t”, or “y” (not case sensitive), then this entity (and related entities, if specified in the `Related entities` column), will be explicitly *excluded* from the final import module.|
|*Ignore*|If the value of this field is "true", "yes", "t", or "y" (not case sensitive), then the row will be ignored by OntoPilot when building the import module.  This provides a way to "comment out" one or more rows in a source file if, for whatever reason, you don't want them included in the module.|

## Example imports source files

Here is an excerpt of a valid `imported_ontologies.csv`, taken from the [Plant Phenology Ontology](https://github.com/PlantPhenoOntology/PPO).

|Name|IRI|Entities file|Ignore|
|----|---|---------|------|
|*Basic Formal Ontology*|http&#58;//purl.obolibrary.org/obo/bfo.owl|bfo_ppo_terms.csv|
|*Relations Ontology*|http&#58;//purl.obolibrary.org/obo/ro.owl|ro_ppo_terms.csv|
|*Plant Ontology*|http&#58;//purl.obolibrary.org/obo/po.owl|po_ppo_terms.csv|
|*Phenotypic Quality Ontology*|http&#58;//purl.obolibrary.org/obo/pato.owl|pato_ppo_terms.csv|
|*Ontology for Biomedical Investigations*|http&#58;//purl.obolibrary.org/obo/obi.owl|obi_ppo_terms.csv|

As an example of an ontology-specific entities file, here are the contents of `obi_ppo_terms.csv`.

|ID|Method|Exclude|Related entities|
|--|:----:|:-----:|----------------|
|OBI:'has_specified_input'|single||ancestors, inverses, domains, ranges|
|OBI:'has_specified_output'|single||ancestors, inverses, domains, ranges|
|BFO:'quality'||Y||

And for an example of an ontology-specific entities file that uses a different module building algorithm, here are the contents of `bfo_ppo_terms.csv`.

|ID|Method|Related entities|Exclude|
|--|:----:|-------|----------------|
|BFO:'occurrent'|locality|||
|BFO:'spatiotemporal region'|locality|||


## Module extraction methods

## Retrieving related entities

Once you've [defined some new terms](Ontology-development) for your ontology and specified your ontology's imports, you are ready to [build your ontology](Building-an-ontology).

