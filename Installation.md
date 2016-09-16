# Installation

## Prerequisites

To use ontobuilder, you need to first make sure that the following software is installed on your system.

* [OWLTools](https://github.com/owlcollab/owltools) (currently only required for building import modules).
* [Jython](http://www.jython.org/).
* [GNU make](https://www.gnu.org/software/make/) (other versions of make might not work).  Note that you need to have a modern release of make; at least version 4.0.  Recent GNU/Linux and Cygwin releases should work out of the box.  If you use OSX, you probably have a very old version of make, in which case you should use homebrew to install an up-to-date make (which will be called gmake).


## Installing ontobuilder

Begin by deciding where on your system you'd like to install ontobuilder.  Once you've chosen a location, you can install ontobuilder in one of two ways.  First, you can use `git` to install ontobuilder, as follows.  (Note the first command, in which `/path/to/installation/location` should be replaced with the path to your chosen installation location.)

```
$ cd /path/to/installation/location
$ git clone https://github.com/stuckyb/ontobuilder.git
```

Or, you can download the [ontobuilder zip archive](https://github.com/stuckyb/ontobuilder/archive/master.zip) and expand it in your chosen installation location.

After installing ontobuilder, you can optionally set your search path to include ontobuilder's executable programs.  The ontobuilder executables are located in the directory `ontobuilder/bin`, so you will need to add this directory to your search path.  On all major PC operating systems (GNU/Linux, Windows, and OSX), the search path is controlled by the value of an environment variable called `PATH` that contains a list of directories; you will need to add `ontobuilder/bin` to this list.  So, for example, if you installed ontobuilder in the directory `/opt`, then you would add `/opt/ontobuilder/bin` to your search path.  If you are unsure about how to do this, see [these detailed instructions](https://www.java.com/en/download/help/path.xml) (if you use OSX, follow the directions for Solaris and Linux).

Note that modifying your search path is completely optional.  If you choose not to add ontobuilder to your search path, then you will need to specify ontobuilder's location in the Makefile for your ontology project, which is discussed in [creating a new ontology project](Creating-a-new-ontology-project).

