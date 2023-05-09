In this tutorial, we demonstrate how application data can be stored in various kinds of persistent stores.  The BusinessEvents platform supports many options for data persistence, and you can select or change a database at the application deployment time and so the performance requirements of the application are satisfied.

This tutorial uses the [Open Library Data](https://openlibrary.org/developers/dumps) to demonstrate the CRUD (Create, Read, Update, and Delete) operations on persisted data in a BE application.  Thus, as your hardware resource permits, you may use this application to test the application performance and scalability with tens of millions of real-world data records.

## Key Concepts and Implementation Tips

## Prerequisites
This tutorial will not describe the details about how to create individual BE application artifacts from scratch.  Beginner BE developer may refer to the previous tutorial, [Get Started](https://github.com/learn-tibco-cep/tutorials/wiki/Get-Started), to learn about the steps for creating key BE artifacts in BE studio.  Since this project uses Apache Ignite cluster as data cache, The previous tutorial on [Ignite Cache performance](https://github.com/learn-tibco-cep/tutorials/wiki/Ignite-Cache-and-Performance-Test) is also helpful to understand the configuration of Ignite cache.

## Service Components

## Unit Tests

## Practical Tips
In each of the above linked pages, a list of BE implementation tips are explained to help readers to understand the design of the corresponding application component.  These tips will help BE application developers to design and implement cleaner and more efficient applications.

## Source Code
The complete BE project described in this tutorial can be downloaded from [Books](https://github.com/learn-tibco-cep/Books).  The Project [README](https://github.com/learn-tibco-cep/Books/blob/main/README.md) also summarizes the implementation of data CRUD operations and explains how to start the application nodes and run unit tests.

You may clone the `Books` repository, and import it into your BE studio workspace as an `Existing TIBCO BE Studio Project`.

&nbsp;

**Next Step:** 