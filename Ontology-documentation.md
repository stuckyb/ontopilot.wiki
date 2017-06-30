# Creating documentation for an ontology

## Overview

Once you've developed an ontology and are ready to share it with others, OntoPilot makes it easy to create user-friendly documentation for the terms and entities in your ontology.  Just as important, OntoPilot also makes it easy to keep your documentation up-to-date with the latest changes to your ontology.

To create ontology documentation with OntoPilot, you first write a plain text documentation specification file that tells OntoPilot what ontology entities you want included in the documentation.  OntoPilot then translates this file into a documentation file in a format of your choice (currently, HTML and Markdown are supported).

## The documentation specification file

The documentation specification file ("docspec file", from here onward) is how you tell OntoPilot *what* should be included in the documentation for an ontology.  The key idea behind OntoPilot docspec files is that they mix ordinary Markdown text with special statements that tell OntoPilot to retrieve information about entities in the target ontology.  An example should help clarify how this works.

