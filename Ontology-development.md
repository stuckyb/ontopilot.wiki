# Ontology development

## Overview

Defining new terms is the heart of ontology development.  With ontobuilder, new ontology terms are defined in a set of CSV files in the directory `src/terms` in your project directory (assuming you are using the suggested project structure).  Each file contains a table of ontology terms, where each row in the table contains the information needed to define a single term.  These CSV files are, effectively, the "source code" that is used to compile the complete ontology.  The program `csv_to_owl.py`, which is part of the ontobuilder installation, will compile your ontology by adding the terms defined in the source CSV files to the empty base ontology in the directory `src` in your ontology project.

If you began by copying the example project, your `src/terms` directory will already contain an example source CSV file, which is a good guide to help you get started.


## The format of the source CSV files

Each source CSV file must contain a table with 6 columns: "ID", "Label", "Parent class", "Text definition", "Formal definition", and "Ignore".  The source tables can also contain additional columns; they will simply be ignored when compiling the PPO.  Here is a short example of a valid source table.

| ID  | Label | Parent class | Text definition | Formal definition | Ignore |
| --- | ----- | ------------ | --------------- | ----------------- | :----: |
| PPO:0000000 | plant phenological stage | 'spatiotemporal region' (BFO:0000011) | A {spatiotemporal region} that encompasses some part of the life of a plant part, a {whole plant}, or a population of whole plants and is part of a {plant growth cycle}. | | |
| PPO:0000001 | whole plant phenological stage | 'plant phenological stage' (PPO:0000000) | A {plant phenological stage} that has as participant exactly one {whole plant}. | 'plant phenological stage' THAT 'has participant' EXACTLY 1 'whole plant' | |
| PPO:? | experimental class | | A PPO class that is in development. | | Y |

Below, each column in the table is documented in detail; "required" indicates that for a given row, a value for this column must be provided, while "optional" indicates that the table cell may be empty.

### ID (**required**)

The OBO ID for the PPO term.

### Label (**required**)

A string value for the `rdfs:label` property.

### Parent class (**required**)

The parent class of the PPO term.  This can be specified as either a class label, an OBO ID, or both.  Class labels should be contained in single quotes.  If both a label and an ID are provided, they should be in the format `'class label' (OBO_ID)`.

### Text definition (**optional**)

A string value for the IAO "definition" property (IAO:0000115).  During compilation, class labels in definition strings can be automatically expanded so that the OBO ID for the term is included in the definition.  To enable this, place the class label(s) inside braces (`{` and `}`).  For example, if a definition contains the text "A {whole plant} that...", it will be converted to "A whole plant (PO:0000003) that...".

### Formal definition (**optional**)

A logical definition for the PPO class, written using Manchester Syntax.  The anonymous class defined by the Manchester Syntax definition will be linked to the new PPO class by an equivalency axiom.

### Ignore (**optional**)

Whether to include the row in the compiled PPO.  If the value of this column is "Y" (or "Yes", "y", "yes", etc.), then the row will be ignored during compilation.  If the column contains any other values or is empty, the row will be included in the compiled ontology.


## Organizing your term descriptions

You can place all of your term definitions in a single CSV file, but ontobuilder allows you to use as many source CSV files as you like.  This makes it easy to group related terms together in multiple source files, which ultimately makes development easier as your ontology grows in size.


## Telling ontobuilder about your source files

Once you have created one or more CSV files with term definitions, you need to tell ontobuilder that you want it to use those files to build your ontology.  To do this, open your project's `Makefile` (this is the same file you customized when you [created your new ontology project](Creating-a-new-ontology-project)) in a text editor.  Set the value of the variable `termsfiles` to include your source CSV files.  Suppose, for example, that you have created two CSV source files defining ontology terms, called `base_terms.csv` and `application_terms.csv`.  Then, in the `Makefile`, you would define:
```
termsfiles := base_terms.csv application_terms.csv
```

Next, learn about how to [create import modules of terms from other ontologies](Managing-imports) for your new ontology.

