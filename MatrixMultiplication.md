# Matrix Multiplication
The objective of this simple tutorial is to illustrate a user's basic interaction with the AllScale API based on a well known example code. The codes presented in this tutorial are snippets extracted from the (not much longer) full implementation of the covered development steps. Those steps can be obtained from the associated [Matrix Multiplication tutorial sources](https://github.com/allscale/allscale_api/tree/master/code/api/tutorial/matrix_multiplication) directory.

## Sequential Implementation
A basic, sequential C-style implementation of a matrix multiplication operation in C++ could be as simple as the following code example:
````Cpp
double** mm(double** a, double** b) {
	double** c = createMatrix();
	for(int i=0; i<N; ++i) {
		for(int j=0; j<N; ++j) {
			c[i][j] = 0;
			for(int k=0; k<N; ++k) {
				c[i][j] += a[i][k] * b[k][j];
			}
		}
	}
	return c;
}
````
A full version of this example can be obtained from [here](https://github.com/allscale/allscale_api/blob/master/code/api/tutorial/matrix_multiplication/00_c_style.cxx). 

Although functional correct, this version does not utilize C++ capabilities to abstract data structures and to implicitly manage the life cycle of objects automatically. This leads to the need of a large amount of boiler plate code, as can be seen in the full code version, that skilled C++ developers would avoid through the proper utilization of containers.

Thus, a more advanced -- and thus more compact -- version of the algorithm could look like this:
````Cpp
#include <array>

const int N = 100;
using Matrix = std::array<std::array<double,N>,N>;

Matrix operator*(const Matrix& a, const Matrix& b) {
	Matrix c;
	for(int i=0; i<N; ++i) {
		for(int j=0; j<N; ++j) {
			c[i][j] = 0;
			for(int k=0; k<N; ++k) {
				c[i][j] += a[i][k] * b[k][j];
			}
		}
	}
	return c;
}
````
A full version of this example can be obtained from [here](https://github.com/allscale/allscale_api/blob/master/code/api/tutorial/matrix_multiplication/01_basic.cxx). 

In this version, matrices are encoded through nested instantiations of the `std::array` container. This way, memory management is automatically managed by the implementation of this container. Additionally, the definition of the `Matrix` type enables a simpler experimentation with e.g. changing the underlying data type from `double` to `float`.

We will use this example code to illustrate the process of parallelizing the given algorithm using the AllScale API.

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
