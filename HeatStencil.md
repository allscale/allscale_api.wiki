# Heat Stencil
The objective of this tutorial is to illustrate the usage of slightly advanced features offered by the AllScale API. Those features are demonstrated through the step-by-step development of a 2D 5-point stencil code. The covered features include:
 - the utilization of asynchronous parallel loops and loop dependencies
 - the usage of the stencil operator

The codes presented in this tutorial are extracted from the (not much longer) full implementation of the covered development steps. These steps can be obtained from the associated [Heat Stencil tutorial sources](https://github.com/allscale/allscale_api/tree/master/code/tutorials/src/heat_stencil) directory.


## Overview
This tutorial covers the following steps:
 - [Sequential Implementation](#sequential-implementation) - an initial C++ reference version of a 2D 5-point stencil
 - [Using AllScale Data Structures](#using-allscale-data-structures) - adapting AllScale data structures
 - [Parallelization](#parallelization) - distributing computation to parallel resources
 - [Reducing Synchronization Dependencies](#reducing-synchronization-dependencies) - on the space domain
 - [Overlapping Time Steps](#overlapping-time-steps) - breaking global synchronization over time steps
 - [Using the Stencil Operator](#using-the-stencil-operator) - a higher level stencil operator


## Sequential Implementation
Starting from a basic sequential implementation...

````Cpp
#include <algorithm>

const int N = 2000;
const int T = 1000;
using Grid = double[N][N];

// computes heat diffusion in 2D
void computeHeat2D(Grid* bufferA, Grid* bufferB) {
  // for each time step
  for(int t=0; t<T; t++) {
    Grid& tempA = *bufferA;
    Grid& tempB = *bufferB;
    // update each element in space
    for(int i=1; i<N-1; i++) {
      for(int j=1; j<N-1; j++) {
        tempB[i][j] = tempA[i-1][j] + tempA[i+1][j] + tempA[i][j-1] + tempA[i][j+1] - 4*tempA[i][j];
      }
    }
    std::swap(bufferA,bufferB);
  }
}
````

## Using AllScale Data Structures

````Cpp

#include "allscale/api/user/data/grid.h"

using namespace allscale::api::user;

using Grid = data::Grid<double,2>;

// computes heat diffusion in 2D
void computeHeat2D(Grid& bufferA, Grid& bufferB) {
  // for each time step
  for(int t=0; t<T; t++) {
    // update each element in space
    for(int i=1; i<N-1; i++) {
      for(int j=1; j<N-1; j++) {
        tempB[{i,j}] = tempA[{i-1,j}] + tempA[{i+1,j}] + tempA[{i,j-1}] + tempA[{i,j+1}] - 4*tempA[{i,j}];
      }
    }
    std::swap(tempA,tempB);
  }
}
````

Side effects:
* more concise, maintainable code
* implicit facilitation of code to be distributed among multiple address spaces

## Parallelization

````Cpp
#include "allscale/api/user/data/grid.h"
#include "allscale/api/user/operator/pfor.h"

using namespace allscale::api::user;

using Grid = data::Grid<double,2>;

// computes heat diffusion in 2D
void computeHeat2D(Grid& bufferA, Grid& bufferB) {
  // for each time step
  for(int t=0; t<T; t++) {
    // update each element in space
    pfor(1,N-1,[&](int i){
      pfor(1,N-1,[&](int j){
        tempB[{i,j}] = tempA[{i-1,j}] + tempA[{i+1,j}] + tempA[{i,j-1}] + tempA[{i,j+1}] - 4*tempA[{i,j}];
      });
    });
    std::swap(tempA,tempB);
  }
}
````

## Reducing Synchronization Dependencies

````Cpp
#include "allscale/api/user/data/grid.h"
#include "allscale/api/user/operator/pfor.h"

using namespace allscale::api::user;

using Grid = data::Grid<double,2>;
using Point = Grid::coordinate_type;

// computes heat diffusion in 2D
void computeHeat2D(Grid& bufferA, Grid& bufferB) {
  // for each time step
  for(int t=0; t<T; t++) {
    // update each element in space
    pfor(Point{1,1},size-Point{1,1},[&](const Point& p){
      tempB[p] = tempA[p + Point{-1,0}] + tempA[p + Point{+1,0}] + tempA[p + Point{0,-1}] + tempA[p + Point{0,+1}] - 4*tempA[p];
    });
    std::swap(tempA,tempB);
  }
}
````

## Overlapping Time Steps

````Cpp
#include "allscale/api/user/data/grid.h"
#include "allscale/api/user/operator/pfor.h"

using namespace allscale::api::user;

using Grid = data::Grid<double,2>;
using Point = Grid::coordinate_type;

// computes heat diffusion in 2D
void computeHeat2D(Grid& bufferA, Grid& bufferB) {
  Grid* A = &tempA;
  Grid* B = &tempB;
  // for each time step
  for(int t=0; t<T; t++) {
    // update each element in space
    ref = pfor(Point{1,1},size-Point{1,1},[A,B](const Point& p){
      (*B)[p] = (*A)[p + Point{-1,0}] + (*A)[p + Point{+1,0}] + (*A)[p + Point{0,-1}] + (*A)[p + Point{0,+1}] - 4*(*A)[p];
    }, neighborhood_sync(ref));
    std::swap(A,B);
  }
}
````

## Using the Stencil Operator

````Cpp
#include "allscale/api/user/data/grid.h"
#include "allscale/api/user/operator/pfor.h"

using namespace allscale::api::user;

using Grid = data::Grid<double,2>;
using Point = Grid::coordinate_type;

// computes heat diffusion in 2D
void computeHeat2D(Grid& bufferA, Grid& bufferB) {
  // update
  stencil<implementation::parallel_recursive>(tempA,T,
    [](time_t, const Point& p, const Grid& tempA)->double {
      return tempA[p + Point{-1,0}] + tempA[p + Point{+1,0}] + tempA[p + Point{0,-1}] + tempA[p + Point{0,+1}] - 4*tempA[p];
    },
    // boundaries are constants
    [](time_t, const Point&, const Grid&)->double {
      return 0;
    }
  }
}
````