Welcome to the Machinuino wiki!
===============================

## Intro

## Dependencies
In order to use this compiler, you will need to have installed:
* [Java 8](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html)
* [Maven](https://maven.apache.org/install.html)
* [Graphviz](http://www.graphviz.org/) (Optional)


## Usage
Download the repository and in the root directory (the one that has the `pom.xml` file) execute the command

    mvn package

Maven will generate the .jar files and handle other dependencies of this project automatically, hence the first time you run it might take a while.

A directory named `target/` will appear, and there you will find a file named `Machinuino-X.X-jar-with-dependencies.jar`.

Compiling code from a `.moore` file:

    java -jar <path_to_Machinuino.jar> <input_file.moore>

For instance, you can compile the file `doc/example1.moore` with the version 1.0 with:

    java -jar target/Machinuino-1.0-jar-with-dependencies.jar doc/example1.moore

It should generate an successful output message like this:

    Compiling file doc/example1.moore
     No Syntactic Errors.
     No Semantic Errors.
     No Semantic Warnings.
    
    Generating code.
    Code generated successfully!
    
    Generating graphviz file.
    Graphviz file generated successfully!

And the files `doc/example1.gv` and `doc/example1.ino` were generated.