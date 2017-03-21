## Prerequisites

OntoPilot is mostly self-contained and has few software installation dependencies.  The only required software is [Jython](http://www.jython.org/), so you will need to first make sure that you have [Jython installed on your computer](https://wiki.python.org/jython/InstallationInstructions).

Although it is not required by OntoPilot, I recommend that you also install and use [Prot&eacute;g&eacute;](http://protege.stanford.edu/), a powerful GUI-based tool for working with ontologies.

## Installing OntoPilot

Begin by deciding where on your system you'd like to install OntoPilot.  Once you've chosen a location, you can install OntoPilot in one of two ways.  First, you can use `git` to install OntoPilot, as follows.  (Note the first command, in which `/path/to/installation/location` should be replaced with the path to your chosen installation location.)

```
$ cd /path/to/installation/location
$ git clone https://github.com/stuckyb/ontopilot.git
```

Or, you can download the [OntoPilot zip archive](https://github.com/stuckyb/ontopilot/archive/master.zip) and expand it in your chosen installation location.

After installing OntoPilot, you can optionally set your search path to include OntoPilot's executable programs.  The OntoPilot executables are located in the directory `ontopilot/bin`, so you will need to add this directory to your search path.  On all major PC operating systems (GNU/Linux, Windows, and OSX), the search path is controlled by the value of an environment variable called `PATH` that contains a list of directories; you will need to add `ontopilot/bin` to this list.  So, for example, if you installed OntoPilot in the directory `/opt`, then you would add `/opt/ontopilot/bin` to your search path.  If you are unsure about how to do this, see [these detailed instructions](https://www.java.com/en/download/help/path.xml) (if you use OSX, follow the directions for Solaris and Linux).

Note that modifying your search path is completely optional, but if you choose not to add OntoPilot to your search path then you will need to specify the full path to OntoPilot's location every time you run OntoPilot.  This quickly gets annoying, so it is probably easiest to just to update your search path.

