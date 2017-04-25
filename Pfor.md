# Pfor

The `pfor` operator iterates over a given iterator range and applies a given function (loop body) to the elements of this range in parallel.

## Signatures

Multiple signatures are offered for the `pfor` operator:

````Cpp
pfor(Iterator begin, Iterator end, Body body);
````
takes two iterators `begin` and `end` spanning a range and applies a function `body` to each element.

````Cpp
loop_reference pfor(Iterator begin, Iterator end, Body body, Dependency dependency);
````
takes two iterators `begin` and `end` spanning a range and applies a function `body` to each element after the specified `dependency` requirements have been fulfilled. `dependency` can be `one_on_one` or `neighborhood_sync` (see the [synchronization examples](Pfor#synchronization)).

For convenience, there are also overloads that iterate over the entire range of a container:
````Cpp
pfor(Container container, Body body);
pfor(Container container, Body body, Dependency dependency);
````

## Examples

### Ranges

#### Iterating Over a One-dimensional Array

````Cpp
#include <array>
#include <allscale/api/user/operator/pfor.h>

using namespace allscale::api::user;

const int N = 200;

// increment each element by one
void increment(std::array<int,N>& data) {
  pfor(0,N,[&](int i) {
    data[i]++;
  });
}
````

#### Iterating Over a Multi-dimensional Grid

````Cpp
#include <allscale/api/user/data/grid.h>
#include <allscale/api/user/operator/pfor.h>

using namespace allscale::api::user;

using Grid = data::Grid<int, 3>;
using GridPoint = Grid::coordinate_type;

const GridPoint N = { 200, 300, 400 };

// increment each element by one
void increment(Grid& data) {
  const GridPoint zero = { 0, 0, 0};
  pfor(zero,N,[&](GridPoint pos) {
    data[pos]++;
  });
}
````

### Synchronization

#### Global Synchronization

````Cpp
#include <array>
#include <allscale/api/user/operator/pfor.h>

using namespace allscale::api::user;

const int N = 200;

// increment each element by one
void initAndIncrement(std::array<int,N>& data) {
  pfor(0,N,[&](int i) {
    data[i] = 1;
  });
  // second pfor will execute after every iteration of the first pfor completed
  pfor(0,N,[&](int i) {
    data[i]++;
  });
}
````

#### Fine-Grained Synchronization - One-On-One

````Cpp
#include <array>
#include <allscale/api/user/operator/pfor.h>

using namespace allscale::api::user;

const int N = 200;

// increment each element by one
void initAndIncrement(std::array<int,N>& data) {
  auto ref = pfor(0,N,[&](int i) {
    data[i] = 1;
  });
  // second pfor will execute iteration i after first pfor has finished iteration i
  pfor(0,N,[&](int i) {
    data[i]++;
  }, one_on_one(ref));
}
````

#### Fine-Grained Synchronization - Neighborhood

````Cpp
#include <array>
#include <allscale/api/user/operator/pfor.h>

using namespace allscale::api::user;

const int N = 200;

// increment each element by one
void initAndIncrement(const std::array<int,N>& data, std::array<int,N>& output) {
  auto ref = pfor(0,N,[&](int i) {
    output[i] = 0;
  });
  // second pfor will execute iteration i after first pfor has finished iterations i-1, i and i+1
  pfor(1,N-1,[&](int i) {
    output[i] += data[i+1] + data[i] + data[i-1];
  }, neighborhood_sync(ref));
}
````