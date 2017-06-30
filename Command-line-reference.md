# OntoPilot command-line reference

1. [Overview](#overview)
1. [OntoPilot tasks](#ontopilot-tasks)
    1. [initialize](#initialize)
    1. [make](#make)
    1. [errorcheck](#errorcheck)
    1. [update_base](#update_base)
1. [General options](#general-options)

## Overview
The basic format of all OntoPilot commands is
```
ontopilot [options] TASK_NAME [TASK_ARGUMENT] [options]
```
where `TASK_NAME` is one of `error_check`, `initialize`, `make`, `update_base`, or `inference_pipeline`.  Some tasks require a value for `TASK_ARGUMENT`, and some tasks accept one or more options.  Options can be specified either before or after `TASK_NAME` and `TASK_ARGUMENT`.

## OntoPilot tasks
### initialize
Turns the current directory into a new OntoPilot ontology project.  The name of the compiled ontology file for the new project must be provided as the value of `TASK_ARGUMENT`.  For example:
```
$ ontopilot initialize demo.owl
```
Or, equivalently (task names may be abbreviated):
```
$ ontopilot init demo.owl
```
For more information about the results of running the `initialize` command, see [creating a new ontology project](Creating-a-new-ontology-project).

### make
`make` is the workhorse OntoPilot command; it is used to build ontologies, import modules, ontology releases, and ontology documentation.  The `make` command is called as follows:
```
$ ontopilot [options] make TARGET
```
where TARGET is one of `imports`, `ontology`, `release`, or `documentation`.  Each of these is summarized in the following table, including any relevant options that modify the behavior of the command.

|Target|Purpose|Options|Examples|
|------|-------|-------|--------|
|`imports`|Builds&nbsp;the&nbsp;imports modules.|None.|<code>$&nbsp;ontopilot&nbsp;make&nbsp;imports</code>|
|`ontology`|Compiles an OWL ontology document.|`-m`&nbsp;or&nbsp;`--merge_imports`: Merge import axioms and entities into the target ontology.<br />`-r` or `--reason`: Add inferred axioms to the ontology.|<code>$&nbsp;ontopilot&nbsp;make&nbsp;ontology</code><br /><code>$&nbsp;ontopilot&nbsp;make&nbsp;ontology&nbsp;-m&nbsp;-r</code>|
|`release`|Makes an ontology release.|`-d` or `--release_date`: Set a custom date for the release.  The date must be in the format `YYYY-MM-DD`.|<code>$&nbsp;ontopilot&nbsp;make&nbsp;release</code><br /><code>$&nbsp;ontopilot&nbsp;make&nbsp;release&nbsp;--release_date&nbsp;2017-02-24</code>|
|`documentation`|Builds the ontology documentation files.|None.|<code>$&nbsp;ontopilot&nbsp;make&nbsp;documentation</code><br /><code>$&nbsp;ontopilot&nbsp;make&nbsp;doc</code>|

For more information about the `imports` and `ontology` targets, see [building the ontology](Building-the-ontology).  For more information about the `release` target, see [making a release version of the ontology](Releasing-the-ontology).  For more information about the `documentation` target, see [creating documentation for the ontology](Ontology-documentation).

### error_check (or errorcheck)
Runs a consistency check on the compiled ontology and inspects the ontology for unsatisfiable classes.  Example:
```
$ ontopilot errorcheck
```

### update_base (or updatebase)
Adds OWL `import` statements to the base ontology for each import module.  Ordinarily, `import` statements are only added to compiled ontologies.  However, for some ontology development workflows, it might be useful to add the imports directly to the base ontology.  For example, if the base ontology is directly edited as part of the development process, it might be necessary for imported entities to be available within the base ontology.  Example:
```
$ ontopilot update_base
```

## General options
A few options are not specific to any particular task.  These include:

* `-h` or `--help`: Print usage information to the console.
* `-c` or `--config_file`: Use a custom project configuration file.
* `-f` or `--force`: Rebuild all components (ontology, imports, or both, depending on the build task), even if they appear to be up to date.

For example, to show help information:
```
$ ontopilot -h
```
To specify a custom project configuration file for compiling an ontology:
```
$ ontopilot -c /path/to/config_file.conf make ontology
```
To force the compiled ontology to be (re)built, even if it appears to be up to date:
```
$ ontopilot make ontology --force
```

