
  1. [Overview](#overview)
  1. [Supported file types](#supported-file-types)
  1. [The structure of the source files](#the-structure-of-the-source-files)
     1. [Column names for all ontology entities](#column-names-for-all-ontology-entities)
     1. [Column names for classes](#column-names-for-classes)
     1. [Column names for object properties.](#column-names-for-object-properties)
     1. [Column names for data properties.](#column-names-for-data-properties)
     1. [Column names for annotation properties.](#column-names-for-annotation-properties)
     1. [Column names for individuals.](#column-names-for-individuals)
     1. [Summary](#summary)
  1. [Example source tables](#example-source-tables)
  1. [Custom annotation columns](#custom-annotation-columns)
  1. [Organizing your term descriptions](#organizing-your-term-descriptions)
  1. [Telling OntoPilot about your source files](#telling-ontopilot-about-your-source-files)


## Overview

Defining new entities (OWL classes, properties, or individuals) is the heart of ontology development.  With OntoPilot, new ontology entities are defined in a set of tabular data files (spreadsheets, e.g.) in the folder `src/entities` in your main project folder (assuming you are using the suggested project structure).  Each source file contains one or more tables of ontology entities, and each table row contains the information needed to define a single entity.  These tabular data files are, effectively, the "source code" that is used to compile the complete ontology.

All ontology projects must also include a base ontology file, which, if you use the default project structure, will have a name like `src/demo-base.owl`, assuming the main ontology file is called `demo.owl`.  When you compile your main ontology, OntoPilot will add the entities defined in your source table files to the base ontology.  Typically, the base ontology is a bare-bones, mostly empty OWL ontology, but you are free to edit and modify it as much as you like.  For example, you might want to edit the base ontology to add ontology metadata (authorship attribution, for instance).

If you used OntoPilot's `init` command to create a new project, your `src/entities` folder will already contain three example source files, one each for classes, properties, and individuals.  These files are a good guide to help you get started.

## Supported file types

OntoPilot seamlessly supports a variety of tabular data file formats, including plain-text [CSV](https://en.wikipedia.org/wiki/Comma-separated_values), [Open Document Format (ODF)](http://opendocumentformat.org/) spreadsheets (the format used by [LibreOffice](https://www.libreoffice.org/) and [OpenOffice](https://www.openoffice.org/)), and Excel spreadsheets (both Excel 97-2003 .xls files and newer .xlsx files).

Which file format should you use?  The short answer is whatever suits you.  The longer answer is that which file format to use depends on a variety of considerations, including the size and scope of your ontology project, your development style, whether you are collaborating with a team, and which developer tools you like to use.

CSV files have the advantage of being a relatively simple, plain-text format that is supported by a wide variety of software tools, including spreadsheet software, and they work very nicely with version control systems such as git.  The biggeset drawback to CSV files is that they do not support any sort of text formatting and they do not support standard spreadsheet functionality such as formulas.  These features are often useful when developing ontology source files, especially for larger ontology projects.  If you want those features, then you need to use one of the full-fledged spreadsheet file formats (i.e., either ODF or Excel).  If you decide to use spreadsheet files, consider using the ODF format (e.g., OpenOffice or LibreOffice).  ODF files do not depend on proprietary software and so can be edited and viewed by anyone with a computer and access to the Internet.  Plus, ODF files are supported by all recent versions of Excel, too.  The biggest drawback to spreadsheet file formats is that they are nt as easy to use with version control software such as git.  However, OntoPilot includes tools to make using spreadsheets with version control software easier.  For more information, read ["Using OntoPilot with version control software"](Using-version-control).

## The structure of the source files

Each source file should contain a table with rows that describe the new entities to create for the ontology.  If you use spreadsheet files as your source files, you can define multiple tables in a single source file by placing each table in a separate sheet.  All input tables must include at least two columns: "ID" and "Type".  "ID" provides the identifer for each entity in the ontology, and "Type" indicates what kind of OWL entity to define (e.g., a class, object property, etc.).  Although those are the only required columns, they are not very useful by themselves, and OntoPilot recognizes many other column names that provide additional information about the entities in an ontology.  Some of these column names apply to all entity types, while others apply only to specific entity types.  Note that column names are not case sensitive (e.g., "Type", "type", or "TYPE" are all fine).

### Column names for all ontology entities

These columns apply to all OWL ontology entities.

|Column&nbsp;name|Description|
|:---------:|:----------|
|*ID*|The identifier to use for a new ontology entity.  This can be specified as a full IRI (e.g., "http://purl.obolibrary.org/obo/BFO_0000002"), a prefix IRI (e.g., "obo:BFO_0000002", assuming the prefix "obo" is defined to mean "http://purl.obolibrary.org/obo/"), or an OBO ID (e.g., "BFO:0000002").|
|*Type*|The kind of OWL ontology entity to create.  Supported values are "Class", "Object property", "Data property", "Annotation property", or "Individual".  Values are not case sensitive and spaces are optional, so "Data property", "data property", and "DataProperty" all mean the same thing.|
|*Label*|The label to use for the entity.|
|*Text&nbsp;definition*|A human-readable definition for the entity.  Class labels in definition strings can be automatically expanded so that the OBO ID for the term is included in the definition.  To enable this, place the class label(s) inside braces (`{` and `}`).  For example, suppose our ontology uses terms from the Plant Ontology.  If a definition contains the text "A {whole plant} that...", it will automatically be converted to "A whole plant (PO:0000003) that...".|
|*Comments*|Human-readable comments about the entity.|
|*Annotations*|Additional annotations for the entity.  These should be of the form annotation_property_ID "annotation text".  Multiple annotations are separated by semicolons.  For example: `'editor note' "This is the annotation text."` adds an annotation for the IAO annotation property 'editor note' (IAO:0000116).|
|*Ignore*|If the value of this field is "true", "yes", "t", or "y" (not case sensitive), then the row will be ignored by OntoPilot when compiling the ontology.  This provides a way to "comment out" one or more rows in a source file if, for whatever reason, you don't want them included in the ontology.|

### Column names for classes

These column names apply to OWL classes.

|Column&nbsp;name|Description|
|:--------------:|:----------|
|*Parent*|Parent classes (superclasses) for the new class.  Can be specified as either individual named classes or complex class expressions in Manchester Syntax.|
|*Subclass of*|Same as *Parent*.|
|*Superclass of*|Child classes (subclasses) of the new class.  Can be specified as either individual named classes or complex class expressions in Manchester Syntax.|
|*Equivalent to*|Classes that are equivalent to the new class.  Can be specified as either individual named classes or complex class expressions in Manchester Syntax.|
|*Disjoint with*|Classes that are disjoint with the new class, meaning they have no members in common.  Can be specified as either individual named classes or complex class expressions in Manchester Syntax.|

### Column names for object properties.

These column names apply to OWL object properties.  Object properties define relationships between instances of ontology classes.

|Column&nbsp;name|Description|
|:--------------:|:----------|
|*Parent*|Parent object properties for the new object property.|
|*Subproperty of*|Same as *Parent*.|
|*Superproperty&nbsp;of*|Child properties (subproperties) of the new object property.|
|*Domain*|The domain of the new property; that is, which classes can serve as `subject` in assertions of the form `subject new_object_property object`.  Can be specified as either individual named classes or complex class expressions in Manchester Syntax.|
|*Range*|The range of the new property; that is, which classes can serve as `object` in assertions of the form `subject new_object_property object`.  Can be specified as either individual named classes or complex class expressions in Manchester Syntax.|
|*Inverse*|Properties that are inverses of the new object property.|
|*Disjoint with*|Properties with which the new object property is disjoint.|
|*Characteristics*|A comma-separated list of characteristics of the new object property.  The list can include any of: `functional`, `inverse functional`, `reflexive`, `irreflexive`, `symmetric`, `asymmetric`, or `transitive`.|

### Column names for data properties.

These column names apply to OWL data properties.  Data properties (also called "datatype properties") define relationships between instances of ontology classes and literal data values, such as numbers and strings.

|Column&nbsp;name|Description|
|:--------------:|:----------|
|*Parent*|Parent data properties for the new data property.|
|*Subproperty of*|Same as *Parent*.|
|*Superproperty&nbsp;of*|Child properties (subproperties) of the new data property.|
|*Domain*|The domain of the new property; that is, which classes can serve as `subject` in assertions of the form `subject new_data_property data_literal`.  Can be specified as either individual named classes or complex class expressions in Manchester Syntax.|
|*Range*|The range of the new property; that is, which values can serve as `data_literal` in assertions of the form `subject new_data_property data_literal`.  Can be either a basic data type (e.g., `xsd:integer`) or a more complicated data range specification (e.g., `xsd:integer[>10]`).  Data ranges should be written in Manchester Syntax.|
|*Disjoint with*|Properties with which the new data property is disjoint.|
|*Characteristics*|Characteristics of the new object property.  The only characteristic that OWL 2 defines for data properties is `functional`.|

### Column names for annotation properties.

These column names apply to OWL annotation properties.  Annotation properties are used to provide meta-information about the entities in an OWL ontology, such as labels and human-readable definitions.

|Column&nbsp;name|Description|
|:--------------:|:----------|
|*Parent*|Parent annotation properties for the new annotation property.|
|*Subproperty of*|Same as *Parent*.|
|*Superproperty&nbsp;of*|Child properties (subproperties) of the new annotation property.|

### Column names for individuals.

These column names apply only to OWL named individuals (that is, instances of classes).

|Column&nbsp;name|Description|
|:--------------:|:----------|
|*Instance of*|The class or classes of which this individual is an instance.|
|*Relations*|Relationships between this individual and other individuals.  These relationships are known as "object property assertions" or "object property facts".  They should be written in the form `object_property_ID object_ID`, which means that the individual defined in the current table row is related to the individual `object_ID` by the property `object_property_ID`.  The word `not` can be added at the beginning of a relationship statement to indicate an individual is *not* related to another individual by the specified property.  This is known as a "negative object property assertion".|
|*Data facts*|Relationships between this individual and literal data values.  These relationships are known as "data property assertions" or "data property facts".  They should be written in the form `data_property_ID data_literal`, which means that the individual defined in the current table row is related to the data value `data_literal` by the property `data_property_ID`.  The word `not` can be added at the beginning of a relationship statement to indicate an individual is *not* related to a data value by the specified property.  This is known as a "negative data property assertion".|

### Summary

This table lists all column names recognized by OntoPilot and indicates to which OWL entity types they apply.

||Class|Object property|Data property|Annotation property|Individual|
|:----|:----:|:----:|:----:|:----:|:----:|
|*Annotations*|X|X|X|X|X|
|*Comments*|X|X|X|X|X|
|*ID*|X|X|X|X|X|
|*Ignore*|X|X|X|X|X|
|*Label*|X|X|X|X|X|
|*Text&nbsp;definition*|X|X|X|X|X|
|*Type*|X|X|X|X|X|
|*Parent*|X|X|X|X||
|*Disjoint with*|X|X|X|||
|*Subclass of*|X|||||
|*Superclass of*|X|||||
|*Equivalent to*|X|||||
|*Characteristics*||X|X|||
|*Domain*||X|X|||
|*Range*||X|X|||
|*Inverse*||X||||
|*Data facts*|||||X|
|*Instance of*|||||X|
|*Relations*|||||X|

In addition to the columns described above, source tables can also contain any number of additional columns; these will simply be ignored by OntoPilot.  Extra columns can be useful for a variety of reasons, such as writing developers' comments or notes.

## Example source tables

Here is a short example of a valid source table, taken from the [Plant Phenology Ontology](https://github.com/PlantPhenoOntology/PPO).

|Type|ID|Label|Parent|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Text&nbsp;definition&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Comments|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Subclass&nbsp;of&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|
|:----:|:----:|:----:|:----:|:----|:----|:----|
|Class|PPO:0002000|phenology observing process|BCO:'observing process'|An {observing process} that has as input a {whole plant} and has as output a {measurement datum} that {is about} some {plant phenological trait}.||"'observing process' AND ('has_specified_input' SOME 'whole plant') AND ('has_specified_output' SOME ('measurement datum' THAT 'quality measurement of' SOME 'plant phenological trait'))"|
|Class|PPO:0002001|plant phenological trait|PATO:'quality'|A {PATO:'quality'} of a {whole plant} that indicates whether the plant is participating in one or more plant phenological stages {$plant phenological stage}.|||
|Class|PPO:0002002|plant structure presence|'plant phenological trait'|A {plant phenological trait} that is measured by the number of some {plant structure} that are part of a {whole plant}.|The number can be 0 or more.||
|Class|PPO:0002003|abscised plant structure presence|'plant phenological trait'|A {plant phenological trait} that is measured by the number of some {plant structure} that a {whole plant} has abscised or that have been removed from a {whole plant}.|The number can be 0 or more.||

And here is an example source table that defines properties, also taken from the [Plant Phenology Ontology](https://github.com/PlantPhenoOntology/PPO).

|Type|ID|Parent|Label|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Text&nbsp;definition&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Domain|Range|Inverse|
|:----:|:----:|:----:|:----:|:----|:----:|:----:|:----:|
|DataProperty|PPO:0001000||lower count|A relationship between a {measurement datum} and the inclusive lower endpoint of a non-negative integer range that contains the datum's value.|'measurement datum'|xsd:nonNegativeInteger||
|DataProperty|PPO:0001001||upper count|A relationship between a {measurement datum} and the inclusive upper endpoint of a non-negative integer range that contains the datum's value.|'measurement datum'|xsd:nonNegativeInteger||
|DataProperty|PPO:0001002||lower percent|A relationship between a {measurement datum} and the inclusive lower endpoint of a real number range within [0.0,1.0] that contains the datum's value.|'measurement datum'|xsd:float[>= 0, <= 1.0]||
|DataProperty|PPO:0001003||upper percent|A relationship between a {measurement datum} and the inclusive upper endpoint of a real number range within [0.0,1.0] that contains the datum's value.|'measurement datum'|xsd:float[>= 0, <= 1.0]||
|ObjectProperty|PPO:0001006|IAO:'is about'|quality measurement of|Relates an {IAO:'measurement datum'} to a {PATO:'quality'}.|'measurement datum'|PATO:'quality'|'has quality measurement'|
|ObjectProperty|PPO:0001007||has quality measurement|Relates a {PATO:'quality'} to an {IAO:'measurement datum'}.|PATO:'quality'|'measurement datum'||

## Custom annotation columns

## Organizing your term descriptions

You can place all of your entity descriptions in a single source file, but OntoPilot allows you to use as many source files as you like.  This makes it easy to group related entities together in multiple source files, which ultimately makes development easier as your ontology grows in size.  For example, you might have one or more source files for classes, another for properties, and another for individuals.

## Telling OntoPilot about your source files

Once you have created one or more source files with entity descriptions, you need to tell OntoPilot that you want it to use those files to build your ontology.  To do this, open your project's configuration file in a text editor.  This file will be called `project.conf` if you used OntoPilot's default folder structure (see [creating a new ontology project](Creating-a-new-ontology-project)).  Set the value of the variable `entity_sourcefiles` to include your source files.  Suppose, for example, that you have two source files defining ontology classes, called `demo_base_classes.ods` and `demo_application_classes.ods`.  Then, in the configuration file, you would define:
```
entity_sourcefiles = demo_base_classes.ods demo_application_classes.ods
```
You can also use shell-style wildcards to specify source file names, so the example above could have been wrtten as :
```
entity_sourcefiles = demo*classes.ods
```

Next, learn about how to [import entities from other ontologies](Managing-imports) for use in your new ontology.

