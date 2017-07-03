# Creating documentation for an ontology

## Overview

Once you've developed an ontology and are ready to share it with others, OntoPilot makes it easy to create user-friendly documentation for the terms and entities in your ontology.  Just as important, OntoPilot also makes it easy to keep your documentation up to date as your ontology changes.

To create ontology documentation with OntoPilot, you first write a plain text documentation specification file that tells OntoPilot what ontology entities you want included in the documentation.  OntoPilot then translates this file into documentation in the format of your choice (currently, HTML and [Markdown](https://daringfireball.net/projects/markdown/) are supported).

## The documentation specification file

The documentation specification file ("docspec file", from here onward) is how you tell OntoPilot *what* should be included in the documentation for an ontology.  The key idea behind OntoPilot docspec files is that they mix ordinary [Markdown](https://daringfireball.net/projects/markdown/) text with special statements that tell OntoPilot to retrieve information about entities in the target ontology.  An example should help clarify how this works.

If you tell OntoPilot to [create a new ontology project](Creating-a-new-ontology-project) (i.e., using the `ontopilot init` command), the new project will include a file called `src/doc_specification.txt`.  This file is an example docspec file, and it looks approximately like this:
```
# Sample Documentation

This is a sample documentation specification file.


## Classes

- ID: BFO:'continuant'
  descendants: all


## Properties and individuals

- ID: OPSO:'sample property'
- ID: OPSO:'sample individual'
```

Now, if you tell OntoPilot to generate the documentation,
```
$ ontopilot make documentation
```
you will get a file called `documentation/sample.html` (OntoPilot creates HTML documentation by default).  Click here to see what this file looks like.

The lines in the docspec file that start with `- `, and any indented lines following them, are the special ontology entity statements that tell OntoPilot to retrieve information from the target ontology.  Eerything else is regular Markdown text.  Let's look at these two pieces of a docspec file in more detail.

## Ontology entity statements

### Basic ontology entity statements

Ontology entity statements tell OntoPilot to retrieve information about the target ontology and include it in the documentation.  These statements begin with a dash and a space, `- `, and in their most basic form, they simply provide the ID of some entity in the ontology.  For example:
```
- ID: OPSO:'sample property'
```
or (provided the label is unique in the ontology and its imports)
```
- ID: 'sample property'
```
or
```
- ID: OPSO:0000100
```
or
```
- ID: http://purl.obolibrary.org/obo/OPSO_0000100
```
All of the above examples are equivalent.  They each tell OntoPilot to retrieve information about the property `OPSO:0000100` from the target ontology and include it in the generated documentation.  For each entity referenced in ontology entity statements, OntoPilot will gather information such as the entity's IRI, label, and text definition, and format all of it in a user-friendly manner.

### Nesting ontology entity statements with the `children:` directive

Ontology entity statements can be nested so that one or more entities appear as children (e.g., subclasses or subproperties) of another entity in the documentation.  To do this, use the `children:` directive for the parent entity, followed by an indented list of ontology entity statements that should appear as the children of the parent.  For example:
```
- ID: BFO:'continuant'
  children:
      - ID: OPSO:'sample property'
```
Click here to see what this example looks like when OntoPilot converts it to HTML documentation.  You can nest entity statements as deeply as you like, so, in the example above, we could add another `children:` directive for `OPSO:'sample property'` if we wanted to.

### Automatic nested ontology entities with the `descendants:` directive

Using the basic form of the ontology entity statement, along with the `children:` directive, you can specify each property, class, or other entity you'd like to include in your ontology's documentation and the parent/child relationships among them.  A more powerful option, however, is to specify a single entity and tell OntoPilot to automatically include all of its children or descendants.  This is done with the `descendants:` directive.

For example:
```
- ID: BFO:'continuant'
  descendants: all
```
As you can see, when OntoPilot converts this example to HTML documentation, the results are the same as in the previous example that used the `children:` directive.  The difference, of course, is that OntoPilot automatically figured out which classes to include and how they are related to each other.  For typical ontology designs, the `descendants:` directive makes it possible to document large numbers of entities with only a few lines of docspec code, and it makes it easy to keep the documentation in sync with the state of the ontology.

One final note about using the `descendants:` directive.  Sometimes, you do not want to include *all* descendants of an entity in the documentation.  For example, you might only want to include the direct subclasses of a parent class (i.e., the children) or the direct subclasses and *their* direct subclasses (i.e., the children and grandchildren).  In those cases, instead of saying `descendants: all`, you can say `descendants: 1` or `descendants: 2`.  If `descendants:` is given an integer value, it will determine how many levels of descendant entities to retrieve.  Thus, `descendants: 1` means only retrieve an entity's children; `descendants: 2` means only retrieve an entity's children and grandchildren.  To give a working example:
```
- ID: BFO:'continuant'
  descendants: 1
```

### Markdown

Everything in a docspec file that is not part of an ontology entity statement is interpreted as Markdown text.  If you are unfamiliar with [Markdown](https://daringfireball.net/projects/markdown/), it is a simple, easy-to-learn, plain text format for writing documents.

