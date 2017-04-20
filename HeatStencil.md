# Heat Stencil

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

## Fixing the Data Structure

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

### Using the `pfor` Operator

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

### Reducing the Amount of Global Synchronization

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

### Removing Global Synchronization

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

### Using the `stencil` Operator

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