# Creating documentation for an ontology

1. [Overview](#overview)
1. [The documentation specification file](#the-documentation-specification-file)
1. [Ontology entity statements](#ontology-entity-statements)
   1. [Basic ontology entity statements](#basic-ontology-entity-statements)
   1. [Nesting ontology entity statements with the children: directive](#nesting-ontology-entity-statements-with-the-children-directive)
   1. [Automatic entity retrieval with the descendants: directive](#automatic-entity-retrieval-with-the-descendants-directive)
   1. [Filtering ontology entities](#filtering-ontology-entities)
1. [Introduction to Markdown](#introduction-to-markdown)
   1. [Paragraphs and links](#paragraphs-and-links)
   1. [Headings](#headings)
   1. [Lists](#lists)
   1. [Complete example](#complete-example)
1. [Generating the documentation](#generating-the-documentation)
1. [Publishing documentation](#publishing-documentation)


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
      - ID: OPSO:'sample class'
```
Click here to see what this example looks like when OntoPilot converts it to HTML documentation.  You can nest entity statements as deeply as you like, so, in the example above, we could add another `children:` directive for `OPSO:'sample class'` if we wanted to.

### Automatic entity retrieval with the `descendants:` directive

Using the basic form of the ontology entity statement, along with the `children:` directive, you can specify each property, class, or other entity you'd like to include in your ontology's documentation and the parent/child relationships among them.  A more powerful option, however, is to specify a single entity and tell OntoPilot to automatically include all of its children or descendants.  This is done with the `descendants:` directive.

For example:
```
- ID: BFO:'continuant'
  descendants: all
```
As you can see, when OntoPilot converts this example to HTML documentation, the results are the same as in the previous example that used the `children:` directive.  The difference, of course, is that OntoPilot automatically figured out which classes to include and how they are related to each other.  For typical ontology designs, the `descendants:` directive makes it possible to document large numbers of entities with only a few lines of docspec code, and it makes it easy to keep the documentation in sync with the state of the ontology.

Sometimes, you do not want to include *all* descendants of an entity in the documentation.  For example, you might only want to include the direct subclasses of a parent class (i.e., the children) or the direct subclasses and *their* direct subclasses (i.e., the children and grandchildren).  In those cases, instead of saying `descendants: all`, you can say `descendants: 1` or `descendants: 2`.  If `descendants:` is given an integer value, it will determine how many levels of descendant entities to retrieve.  Thus, `descendants: 1` means only retrieve an entity's children; `descendants: 2` means only retrieve an entity's children and grandchildren.  To give a working example:
```
- ID: BFO:'continuant'
  descendants: 1
```

One final note about using the `descendants:` directive.  OntoPilot will use the reasoned version of the ontology to calculate parent/child relationships between entities.  OntoPilot works this way because the reasoned version of the ontology will generally be the version most commonly deployed by end users of your ontology.

### Filtering ontology entities

By default, the `descendants:` directive will retrieve all descendants of a target entity (up to the specified depth), but this is not always desirable.  OntoPilot provides two directives that can be used to "filter" the entities that are included in an ontology's documentation: `filter_by_label:` and `filter_by_IRI:`.  These directives can be used to limit included entities to those with labels that contain a particular text string, those with IRIs that contain a particular text string, or both.

For example, to only include entities with "sample" in their label:
```
- ID: BFO:'continuant'
  descendants: all
  filter_by_label: "sample"
```

or, to only include entities with "OPSO_" in their label:
```
- ID: BFO:'continuant'
  descendants: all
  filter_by_IRI: "OPSO_"
```

As already mentioned, the filter directives can also be used together:
```
- ID: BFO:'continuant'
  descendants: all
  filter_by_label: "sample"
  filter_by_IRI: "OPSO_"
```

In the case of default sample project, all three examples above produce the same documentation output.


## Introduction to Markdown

Everything in a docspec file that is not part of an ontology entity statement is interpreted as Markdown text.  If you are unfamiliar with [Markdown](https://daringfireball.net/projects/markdown/), it is a simple, easy-to-learn, plain text format for writing documents.  Here, I will introduce a few basic Markdown features and give pointers to more complete documentation for those who wish to learn more.

If this sounds daunting, fear not: writing in Markdown is easy.  Basically, you just write your content in a text editor, and you occasionally insert simple formatting marks.

### Paragraphs and links
Paragraphs are nothing more than one or more lines of text.  Paragraphs are separated with blank lines.  To emphasize (italicize) text, enclose it in asterisks; e.g., `*emphasized text*`.  To embolden text, enclose it in two asterisks; e.g., `**strongly emphasized text**`.

Links are included by putting the link text in square brackets (`[]`) and the link URL in parentheses (`()`); e.g. `[this is the link text](http://this.is.the/link/url)`.

Here is an example of two paragraphs:
```
A paragraph of text.
This paragraph includes a link to the [official Markdown documentation](https://daringfireball.net/projects/markdown/).

Another paragraph of text with an *emphasized* word.
```

### Headings
Headings are distinguished by lines that start with one or more hash marks (`#`).  Top-level headings start with a single `#`, level-two headings start with `##`, and so on.  For example:
```
# Top-level heading

## Level-two heading
```

### Lists
Unordered (bulleted) lists are created by starting each list item with an asterisk (`*`).  Ordered (numbered) lists are created by starting each list item with any number.
```
* unordered list item
* 2nd unordered list item

1. ordered list item
1. 2nd ordered list item
1. 3rd ordered list item
```
Note that for the ordered list, the `1.` placeholders will automatically be converted to the correct numbering when the Markdown is translated to a display format, such as HTML.

### Complete example
To put all of this together, here is an example that uses all of the formatting marks discussed above:
```
# Markdown example

## Paragraphs
A paragraph of text.
This paragraph includes a link to the [official Markdown documentation](https://daringfireball.net/projects/markdown/).

Another paragraph of text with an *emphasized* word.

## Lists

### Unordered list
* unordered list item
* 2nd unordered list item

### Ordered list
1. ordered list item
1. 2nd ordered list item
1. 3rd ordered list item
```
And here is what it looks like after OntoPilot converts it to HTML.

That's just about all there is to it.  Markdown includes a few more features and nuances not covered here; see the [official documentation](https://daringfireball.net/projects/markdown/) for more.  OntoPilot's Markdown support is based on the [Python Markdown](https://pythonhosted.org/Markdown/) package; see that package's [official documentation](https://pythonhosted.org/Markdown/siteindex.html) for more details about how it works and a few minor differences from the reference Markdown implementation.


## Generating the documentation

Once you've written a docspec file, generating documentation for your ontology is very easy.  Run
```
$ ontopilot make documentation
```
and OntoPilot will read your docspec file, convert it to documentation in some format (HTML by default), and write the results to your project's `documentation` directory.  OntoPilot allows you to abbreviate commands, so you could also run:
```
$ ontopilot make doc
```

Assuming you are generating HTML documentation, OntoPilot will generate a file called `ontology_name.html`, where "ontology_name" is your base ontology file name.  To view this file, you can simply open it in your preferred web browser.

If you would like to customize anything about the documentation build process, such as how the documentation files are named, where they are located, or what format to use, you can change the relevant settings in your project's configuration file (called `project.conf` by default).


## Publishing documentation

If you choose to generate HTML documentation for your ontology (HTML is the default output format), you can of course view the documentation locally by opening the main HTML file in a web browser.  But, if you want others to be able to use it, you need to publish it on the Web.  The HTML documentation generated by OntoPilot is so-called "static" Web content, which means you can host the files on any server that provides basic [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) support.  However, many users will find it most convenient to simply host their documentation files with the rest of the ontology project's files in an online version control repository, as provided by [GitHub](http://www.github.com/) or [GitLab](http://www.gitlab.com/).

The catch is that these services do not, by default, serve HTML files in a repository in a format that a web browser will render as normal HTML.  One simple solution is to use an "in between" service, such as [rawgit.com](https://rawgit.com/).  Rawgit.com makes it ridiculously easy to serve HTML files directly from a GitHub repository, and it is undoubtedly one of the easiest ways to deliver ontology documentation to your end users.

