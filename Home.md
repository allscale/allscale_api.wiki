Welcome to the AllScale API wiki, your main source for information, tutorials, and HowTos for building efficient parallel applications -- according to our project's objective:

<p align="center">
To enable developers to be <b>productive</b> and to <b>port</b> their <b>applications</b> to <b>any scale of system.</b>
</p>

---

## Table of Contents:
* **Basics:**
  * [[Quickstart|Quickstart]] - get yourself a running example in 2 minutes
  * [[The Big Picture|BigPicture]] - an overview on the AllScale environment
  * [[Installation|Install]] - all you need to know to get started
  * [[Execution|Execution]] - fun with binaries
  * [[Profiling|Profiling]] - get to know the nature of your application
  * [[Learning C/C++|Cpp]] - references to C/C++ learning material 
* **Tutorials:**
  * [[Matrix Multiplication|MatrixMultiplication]] - the one parallel code everybody understands
  * [[Heat Stencil|HeatStencil]] - how to write a simple stencil based heat equation solver
  * [[Unstructured Multi-Grid Meshes|Meshes]] - getting interesting
  * [[Nested Recursive Parallelism|RecursiveParallelism]] - our speciality
  * [[Simulation with AdaptiveGrid|SimulationAdaptiveGrid]] - how to simulate using refineable grids
  * [[Structured IO|IO]] - since without it, there is no point of doing anything
* **Advanced Topics:**
  * [[The prec Operator|Prec]] - one to rule them all
  * [[Treetures|Treeture]] - orchestrating recursive tasks
  * [[Data Items|DataItems]] - going deep into the rabbit's hole
* **Reference:**
  * [[Overview|Overview]] - a brief introduction of the goods and services
  * **Utilities:**
    * [[Bag|Bag]] - an unordered set of elements
    * [[Vector|Vector]] - exactly what you expect, with an arbitrary number of dimensions
  * **Data Structures:**
    * [[StaticGrid|StaticGrid]] - n-dimensional, regular, statically-sized grids
    * [[Grid|Grid]] - n-dimensional, regular, dynamically-sized grids
    * [[AdaptiveGrid|AdaptiveGrid]] - just like Grids, but refineable
    * [[Mesh|Mesh]] - everything that doesn't fit in a grid
  * **Operators:**
    * [[Pfor|Pfor]] - parallel loops, what else?
    * [[Stencil|Stencil]] - stencil operator for PDEs on grids
    * [[VCycle|VCycle]] - solving PDEs on meshes
