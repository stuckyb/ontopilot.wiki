# Making an ontology release

1. [Introduction](#introduction)
1. [Basic instructions](#basic-instructions)
1. [The components of an ontology release](#the-components-of-an-ontology-release)
1. [Release options](#release-options)
1. [Working with a version control system](#working-with-a-version-control-system)
1. [Onward](#onward)


## Introduction

Once your ontology has reached a point where you or others are ready to use it in a production environment, it is good practice to make an ontology release.  This "freezes" the ontology and import modules in their current state and assigns them unique version IRIs.  The advantage of this is that it provides a stable reference point for end users.  Even as the development ontology continues to change, applications that depend on a certain set of features can always refer to the version they need.

## Basic instructions

As with building your ontology, in most cases, to make an ontology release, you only need to run one simple command.  First, make sure the root directory of your ontology project is your working directory.  If it is not, you'll need to do something like:
```
$ cd /path/to/my/ontology/project
```
Then run:
```
$ ontopilot make release
```
When you run the `make release` command, OntoPilot will first check the status of your compiled import modules and ontology files and build (or rebuild) them, if needed.  Then, OntoPilot will gather all of the import modules and ontology documents, assign each a unique version IRI, and package them up into a unique release folder.  If you are using the default project folder structure, the ontology releases will be placed in the `releases` folder, and each release will reside in a subfolder named according to the date on which the release was made.

As with other OntoPilot commands, you can abbreviate the command names if you prefer.  For example, you could instead run:
```
$ ontopilot make rel
```

## The components of an ontology release

Let's take a closer look at what OntoPilot packages into an ontology release.  Suppose your ontology is called `demo.owl` and you run the `make release` command on June 10, 2017.  Then, OntoPilot would create the following release files and folders: 
```
releases/
└── 2017-06-10/
    ├── imports/
    │   ├── ...
    │   └── ...
    ├── demo.owl
    ├── demo-merged.owl
    └── demo-raw.owl
```
The `imports` folder contains the imports module OWL files for the ontology (represented in the diagram above by `...`), each with its own, unique version IRI.  The file `demo.owl` is the main released ontology document; it contains a reasoned version of the compiled ontology.  The file `demo-merged.owl` is the same as `demo.owl` except that all imported entities have been directly merged into the ontology document (i.e., there are no external imports), and `demo-raw.owl` is the unreasoned ontology, also without merged imports.

## Release options

By default, the `make release` command will generate a release that is named according to the current date.  To specify a custom date for the release name, you can use the `-d` or `--release_date` option.  The custom date must be in the format `YYYY-MM-DD`.  This option should be specified on the command line either before or after the `make release` command.  For example, to create a release with the date February 24, 2017, you would run:
```
$ ontopilot make release --release_date 2017-02-24
```
Or, for the same results with less typing:
```
$ ontopilot make rel -r 2017-02-24
```

## Working with a version control system

If you are using a version control system such as [git](https://git-scm.com/) to manage your ontology development files (which I highy recommend), you should also consider using a [version control "tag"](https://en.wikipedia.org/wiki/Revision_tag) to capture the state of your entire project at the time of the release.  This can be very useful because it allows you to easily revisit any component of your project as it existed at the time a particular release was made.  The procedure for creating a tag varies according to the version control system you are using.  If you are using git with [GitHub](https://github.com/), it is probably easiest to create the tag using GitHub's [web interface](https://help.github.com/articles/creating-releases/).  If you use git with [GitLab](https://about.gitlab.com/), GitLab has [a similar feature](https://docs.gitlab.com/ce/workflow/releases.html).

## Onward

Once you've released your ontology...
