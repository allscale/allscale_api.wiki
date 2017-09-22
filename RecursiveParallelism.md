# Nested Recursive Parallelism
The objective of this tutorial is to illustrate the use of the `prec` operator. The codes presented in this tutorial are snippets extracted from the (not much longer) full implementation of the covered development steps. These steps can be obtained from the associated [Nested Recursive Parallelism tutorial sources](https://github.com/allscale/allscale_api/tree/master/code/tutorials/src/prec) directory.

## Overview
This tutorial covers the following steps:
 - [Sequential Implementation Fibonacci](#sequential-implementation-fibonacci) - an initial implementation of the fibonacci function
 - [Parallelization Fibonacci](#parallelization-fibonacci) - distributing computation to parallel resources of the fibonacci function
 - [Sequential Implementation N-Queens](#sequential-implementation-n-queens) - an initial implementation for the n-queens problem
 - [Parallelization N-Queens](#parallelization-n-queens) - distributing computation to parallel resources of the n-queens problem

## Sequential Implementation Fibonacci
A basic recursive C implementation of the fibonacci function can be done in a few lines of code:
````Cpp
long fibonacci(unsigned int number) {
	if(number < 2)
		return number;
	return fibonacci(number - 1) + fibonacci(number - 2);
}
````
A full version of this example can be obtained from [here](https://github.com/allscale/allscale_api/blob/master/code/tutorials/src/prec/00_fibonacci_c_style.cxx).

If the number is smaller than 2 the recursion base is reached and the current number is returned.
Otherwise it will recursively call itself and return the sum of the two calls.

Note that this implementation of the fibonacci function is for learning purposes only and will perform bad compared to iterative implementations.

## Parallelization Fibonacci
The AllScale API provides an operator called `prec` which is used to parallelize recursive functions. The parallel version of the fibonacci function using the AllScale API can be implemented like this:

````Cpp
#include "allscale/api/core/prec.h"

using namespace allscale::api::core;

long fibonacci(unsigned int number) {
	auto f = prec(fun(
		[](const unsigned int& number) {
			return number < 2;
		},
		[](const unsigned int& number) { 
			return number;
		},
		[](const unsigned int& number, const auto& rec) {
			return run(rec(number - 1)).get() + run(rec(number - 2)).get();
		}
	));
	return f(number).get();
}
````
A full version of this example can be obtained from [here](https://github.com/allscale/allscale_api/blob/master/code/tutorials/src/prec/01_fibonacci_prec.cxx). 

To use the prec operator the `prec.h` header has to be included.
To utilize the prec operator we need three lambdas.
All of them take a single argument `number` which was the argument of the function in the sequential implementation.
The first lambda checks if the `number` should be handled as recursion base or recursion step. If the return value is `true`, the recursion base is called which is the second lambda.
The third lambda additionally takes a second argument which is used to perform the recursive call.

That's it! The code is now parallel. `prec` will automatically fall back to a sequential implementation if there is already enough parallelism to saturate a system's concurrent resources.

## Sequential Implementation N-Queens

This section deals with a slightly more complex problem, namely the n-queens problem:

````Cpp
int valid_pos(std::vector<int> queens, int n, int pos) {
	for(int i = 0; i < n; i++) {
		if(queens[i] == pos || abs(i - n) == abs(queens[i] - pos))
			return 0;
	}
	return 1;
}

int n_queens(std::vector<int> queens, int index, int N) {
	if(index >= N) {
		return 1;
	}

	int solutions = 0;

	for(int i = 0; i < N; i++) {
		if(!valid_pos(queens, index, i))
			continue;
		queens[index] = i;
		solutions += n_queens(queens, index + 1, N);
	}

	return solutions;
}
````
A full version of this example can be obtained from [here](https://github.com/allscale/allscale_api/blob/master/code/tutorials/src/prec/00_nqueens_c_style.cxx). 

The chessboard is represented by a `vector` of size `N`. If the `i`-th value in the vector is set to `j`, then there is a queen in row `i` and column `j`. There is no need of a 2D array because there will never be two queens in the same row. The function `valid_pos` checks if the next queen can be placed on the desired position `pos`.

A single recursive call checks all possible next position of the queen and only recursively calls if the position of the queen is valid.
The call `n_queens(std::vector<int>(N, 0), 0, N)` will return the number of solutions to place `N` queens on a `N x N` field.
The recursion base of the recursive function is reached if `index >= N` which means that all queens are on the board and don't threaten each other.

## Parallelization N-Queens

To parallelize the n-queens problem we capture the arguments of the recursive call in a single struct because the lambdas only accepts a single argument for the recursive calls:

````Cpp
struct qdata {
	std::vector<int> queens;
	int index;
	int size;
};
````

````Cpp
auto nqueens = prec(fun(
	[](const qdata& queen_data) { return queen_data.index >= queen_data.size; },
	[](const qdata& queen_data) { 
		return 1; 
	},
	[](const qdata& queen_data, const auto& rec) {
		int solutions = 0;

		auto calls = forEach(0,queen_data.size, [&](int i){
			qdata queen_data_update = queen_data;
			queen_data_update.queens[queen_data_update.index] = i;
			queen_data_update.index++;
			return run(rec(queen_data_update));
		}, [&](int i) {
			return valid_pos(queen_data.queens, queen_data.index, i);
		});

		for(auto& cur : calls) {
			solutions += cur.get();
		}
	
		return solutions;
	}
));
````
The `prec` operator is utilized as for the fibonacci function.
The only big difference is the lambda for the recursion step.
Here the number of recursive calls depends on the size of the chessboard.
Therefore the `forEach` creates a `vector` with elements on which the `get()`method can be called to get the results of the recursive calls.
The forEach function also takes an optional lambda which works as a filter to only do the recursive call if the filter is satisfied.

To call the function:
````Cpp
qdata queen_data = { std::vector<int>(N, 0), 0, N };

int solutions = nqueens(queen_data).get();
````

A full version of this example can be obtained from [here](https://github.com/allscale/allscale_api/blob/master/code/tutorials/src/prec/03_nqueens_prec.cxx). 