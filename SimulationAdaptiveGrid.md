# Simulation with AdaptiveGrid
The objective of this tutorial is to illustrate the general use case of the `AdaptiveGrid` data structure and highlight when it should be preferred over a `Grid`.
To get an overview of the data structure the reference is a good way to start: [[AdaptiveGrid]]

The codes presented in this tutorial are in pseudocode style. If you look for a full implementation that uses the `AdaptiveGrid` you may look at the [AdaptiveGrid wave simulation sources](https://github.com/allscale/allscale_api/tree/master/code/tutorials/src/adaptivegrid) directory.

## Overview
This tutorial covers the following steps:
 - [Basic Simulation](#basic-simulation) - how a simulation application can be structured
 - [AdaptiveGrid](#adaptivegrid) - using the `AdaptiveGrid` to speed up the simulation

## Basic Simulation

To implement a basic simulation in C++ a program may have the following structure:

````Cpp
const int rows = 50;
const int columns = 50;
Grid<double,2> u({rows, columns});
init(u);
while(!simulation_ends) {
    simulate(u);
}
````

The `Grid u` is the data structure that contains the current simulation data.
After setting the initial values of the grid, the simulation is executed until a certain condition is fulfilled.

For some simulations there may be parts in the `Grid` that only change slightly or don't change at all.
If these parts of the `Grid` only have minor impact on the total outcome of the simulation, the `AdaptiveGrid` data structure can be used to reduce the number of data points to simulate.
The elements of the `AdaptiveGrid` data structure are cells which can switch between layers to change the amount of data points.
These layers can be switched at runtime to focus the computation power on regions that are interesting for the outcome of the simulation.
However, the `AdaptiveGrid` introduces additional overhead due to the refine and coarsen of the layers.

## AdaptiveGrid

If we now use the `AdaptiveGrid` the program may have this structure:

````Cpp
using TwoLayerCellConfig = CellConfig<2, layers<layer<2, 2>>>;

const int rows = 50;
const int columns = 50;
AdaptiveGrid<double, TwoLayerCellConfig> u({rows / 2, columns / 2});
init(u);
while(!simulation_ends) {
    adapt(u);
    simulate(u);
}
````

The `CellConfig` describes the dimension and the size of the different layers in the `AdaptiveGrid`.
The `TwoLayerCellConfig` is a two layer configuration with `2 x 2` elements for the fine layer and the implicit `1 x 1` single element layer that is always created.
The number of rows and columns of the `AdaptiveGrid` is now half of the previous numbers because the `AdaptiveGrid` will have the size of the `Grid` if every cell in the `AdaptiveGrid` is using the `2 x 2` layer.
With the AdaptiveGrid the computation focuses on the important parts and therefore uses less computation power.
However, this will lead to slightly more inaccurate results due to the less data points.
Note that the `AdaptiveGrid` does not use less memory compared to the implementation with `Grid` because all layers are allocated statically.

In most cases the initialization of the fine layer, which is selected by default, is useful.
For the simulation loop we add a new step `adapt` which refines and coarsens the cells if needed.

If a certain cell seems to be interesting for the simulation the `refineGrid` method allows us to refine the cell to use more data points.
The following C++ code refines the cell at `pos` in `AdaptiveGrid u` and sets each new value to the current cell value.

````Cpp
u[pos].refineGrid([](const double& element) { 			
    allscale::utils::StaticGrid<double, 2, 2> newGrid;
    newGrid.forEach([element](auto& e) { e = element; });
    return newGrid;
});
````

If a certain cell is not interesting anymore the `coarsenGrid` method allows to coarsen the cell to use a coarser layer.
The following code illustrates how this is done by calculating the average:
````Cpp
u[pos].coarsenGrid([&](const auto& grid) { 			
    double count = 0;
    grid.forEach([&](const double& element) { count += element; });
    return count / (grid.size()[0] * grid.size()[1]);
});
````
Accesses to values of the `AdaptiveGrid` also have to be adjusted because the cells may have different granularity.
