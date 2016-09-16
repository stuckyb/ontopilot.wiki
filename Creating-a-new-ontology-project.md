# Creating a new ontology project

To begin using ontobuilder, you will need to create a new, "empty" ontology project.  Although you could do this from scratch, it is much easier to copy the example project that is included when you install ontobuilder, then customize the copy to suit your new ontology project.  All you need to do is copy the directory `example_project`, which you will find inside the main ontobuilder directory.  Give the copy a name that describes your new ontology.

After copying the example project, look in your new project's main directory and open the file called `Makefile` in your favorite text editor (e.g., vim, emacs, notepad, etc.).  Near the top of this file, you will see a section labeled

> IMPORTANT: Customize the variables in this section to configure the ontology build process.

This section contains two variables that you will need to set -- `termsfiles` and `ontology_IRI` -- and one variable that you *might* need to set, depending on how you installed ontobuilder -- `ontobuilder_bin`.  For now, we won't worry about `termsfiles`.  Set `ontology_IRI` and `ontobuilder_bin` as follows.

* `ontology_IRI`: This is the IRI (which is usually a URL) for your new ontology.  Describing what this is and how to create one is a broad topic that is well beyond the scope of these instructions, but suffice it to say that all OWL ontologies should have an IRI.  If you plan to host your ontology development on a service like GitLab or GitHub, then the URL of the ontology file in your source repository can serve as the IRI for your ontology.  This approach is illustrated by the example in `Makefile`.

* `ontobuilder_bin`: The value of this variable specifies the location of the ontobuilder executable programs.  If, when you [installed ontobuilder](Installation), you added the ontobuilder executables to your search path, then you can leave `ontobuilder_bin` undefined.  Otherwise, you will need to set this variable to the location of the ontobuilder executables.  For example, if you installed ontobuilder in `/opt`, then you would set the value of `ontobuilder_bin` to `/opt/ontobuilder/bin`.


TODO: Describe creating a base ontology.


That's it!  You are now ready to begin [developing your ontology](Ontology-development).

