# Building an ontology

## Overview

[GNU make](https://www.gnu.org/software/make/) is used to manage the ontology build process.  Practically, this means that you can build (and rebuild) your ontology by issuing only one or a few commands.  To use make, run the `make` command from the command line, giving it the location of your project's `Makefile` and the name of a build "target".  The default `Makefile` (i.e., the `Makefile` that comes with the example project) defines two top-level build targets: "imports" and "ontology" (the default).  The target "imports" generates the external ontology import modules, and "ontology" compiles the complete ontology.

The ontology build process is designed to support out-of-source builds, which have [many advantages over traditional, in-source builds](http://voices.canonical.com/jussi.pakkanen/2013/04/16/why-you-should-consider-using-separate-build-directories/).  This means that `make` should not be run from the root of the main source tree (it will actually refuse to do so); instead, you should first create a separate build directory (which can be located anywhere) and then run `make` from within the build directory.  For example:

```
$ cd /location/of/ontology/project
$ mkdir build
$ cd build
$ make -f ../Makefile ontology
```

If you are building your ontology for the first time, you will need to first build the import modules (see below), then build the actual ontology (again, see below).  As you continue developing your ontology, you will not need to rebuild the import modules unless you add new terms to them or add additional ontologies to import.


### Building the import modules

To build the import modules, make the build directory your working directory and then run:

```
$ make -f ../Makefile imports
```

This will create a set of OWL files with names that end with `import_module.owl` (assuming you are using the provided `Makefile`), one for each external ontology that you are importing.  If you are using the suggested project layout, move or copy these import module files to the `import_modules` directory in your ontology project directory.  Then, push the new (or updated) module files to your remote source repository so that they are available to be imported by your new ontology.

TODO: Discuss how to add the required import statements to the base ontology.


### Building the ontology

To compile the actual ontology, make the build directory your working directory and then run:

```
$ make -f ../Makefile ontology
```

Or, because "ontology" is the default build target, you can just run:

```
$ make -f ../Makefile
```

This will produce a single OWL file that contains the complete ontology, including all terms from the source CSV files listed in the project's `Makefile`.

