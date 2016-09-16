# Importing terms from external source ontologies

## Overview

As you define terms for your new ontology, you will probably need to use at least some terms from other ontologies, either as parent classes or properties for your own terms or in formal, logical definitions of your new terms.  If you use terms from other ontologies, you need some way to import those terms into your new ontology.  OWL provides an `import` mechanism that can be used to import external ontologies in their entirety, but this is usually discouraged because you will often use only a small subset of terms from an external ontology.  In that case, importing the entire external ontology to get only a handful of terms is inefficient.  A better approach is to create import "modules" by extracting a set of terms from an external ontology and saving the extracted terms to a standalone OWL file.  These import module OWL files can then be imported by your new ontology.

The files in the directory `src/imports` in your ontology project directory define which terms your ontology needs to import from other ontologies.  The procedure for importing terms from an external ontology is as follows.

1. Make sure there is a row for the external ontology in `imported_ontologies.csv`.
2. Create a CSV file to contain terms from the external ontology (if it does not already exist).  The CSV file name must correspond to the file name given in `imported_ontologies.csv` (see details below).
3. Add the terms to import from the external ontology to the CSV file.

When you build your ontology, `import_module_builder.py` will read the ontology-specific CSV files and use them, along with OWLTools, to generate syntactic locality import modules for each source ontology, using the STAR method implemented by the OWL API's [SyntacticLocalityModuleExtractor](http://owlapi.sourceforge.net/javadoc/uk/ac/manchester/cs/owlapi/modularity/SyntacticLocalityModuleExtractor.html).


## CSV file formats

### imported_ontologies.csv

This file contains three columns and should mostly be self-explanatory:

* `name`: The name of the external ontology; this can be any character string.
* `IRI`: The location of the ontology; this must be a functional HTTP URL.
* `termsfile`: The name of the CSV file containing terms to import from the external ontology.


### Ontology terms CSV files (e.g., po_ppo_terms.csv)

These files should have three columns:

* `label` (The label for the term.)
* `ID` (The OBO ID for the term.)
* `seed_subclasses` (Whether to include subclasses in the seed set.)

The column `seed_subclasses` specifies how to construct the seed set of terms (i.e., the signature) for generating the import module.  If, for a given term, `seed_subclasses` is set to "T" (or "t", "True", "Yes", "y", etc.), then all subclasses of the term will be included in the seed set.  Otherwise, no subclasses will explicitly be included in the seed set (although they could end up in the final import module anyway).

Once you've [defined some new terms](Ontology-development) for your ontology and specified your ontology's imports, you are ready to [build your ontology](Building-an-ontology).

