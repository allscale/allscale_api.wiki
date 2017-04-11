# Matrix Multiplication

Starting from a basic sequential implementation ...

````Cpp
const int N = 10;
using Matrix = double**;

// computes the product of matrix a and b and store it in c
void mm(double** c, const double** a, const double** b) {
  // for each resulting element ...
  for(int i = 0; i<N; i++) {
    for(int j = 0; j<N; j++) {
      // .. sum up the contributions
      c[i][j] = 0;
      for(int k = 0; k<N; k++) {
        c[i][j] += a[i][k] * b[k][j];
      }
    }
  }
}
````

## Fixing the Data Structures
Use a data structure for more convenience ...
````Cpp
#include <allscale/api/user/data/static_grid.h>

using namespace allscale::api;

template<std::size_t N>
using Matrix = user::StaticGrid<N,N>;

template<std::size_t N>
Matrix<N> mm(const Matrix<N>& a, const Matrix<N>& b) {
  Matrix<N> c;
  // for each resulting element ...
  for(int i = 0; i<N; i++) {
    for(int j = 0; j<N; j++) {
      // .. sum up the contributions
      c[i][j] = 0;
      for(int k = 0; k<N; k++) {
        c[i][j] += a[i][k] * b[k][j];
      }
    }
  }
  return c;
}
````

Side effects:
* more concise, maintainable code
* eases the experimentation with alternatives to the double type (e.g. float)
* implicit facilitation of code to be distributed among multiple address spaces


## Parallelization
````Cpp
#include <allscale/api/user/data/static_grid.h>
#include <allscale/api/user/operator/pfor.h>

using namespace allscale::api;

template<std::size_t N>
using Matrix = user::StaticGrid<N,N>;

template<std::size_t N>
Matrix<N> mm(const Matrix<N>& a, const Matrix<N>& b) {
  Matrix<N> c;
  // in parallel, for each resulting element ...
  pfor(N,[&](int i){
    for(int j = 0; j<N; j++) {
      // .. sum up the contributions
      c[i][j] = 0;
      for(int k = 0; k<N; k++) {
        c[i][j] += a[i][k] * b[k][j];
      }
    }
  });
  return c;
}
````

## Tuning
````Cpp
#include <allscale/api/user/data/static_grid.h>
#include <allscale/api/user/operator/pfor.h>

using namespace allscale::api;

template<std::size_t N>
using Matrix = user::StaticGrid<N,N>;

template<std::size_t N>
Matrix<N> mm(const Matrix<N>& a, const Matrix<N>& b) {
  using Point = data::Vector<int,2>;
  Matrix<N> c;
  // in parallel, for each resulting element ...
  pfor(Point{N,N},[&](const Point& p){
    int i = p.x;  // < extract i and j components
    int j = p.y;
    // .. sum up the contributions
    c[i][j] = 0;
    for(int k = 0; k<N; k++) {
      c[i][j] += a[i][k] * b[k][j];
    } 
  });
  return c;
}
````
