# Grid

The `grid` data structure represents a regular n-dimensional array of values, with a statically-fixed number of dimensions, and a size to be defined at creation.

## Member types

| Member type | Definition |
|---|---|
| `coordinate_type` | `GridPoint<Dims>` |
| `region_type` | `GridRegion<Dims>` |

## Member functions
| Member function | Description |
|---|---|
| `Grid(const coordinate_type& size)` | Constructs a `Grid` of the given size |
| `Grid(Grid&&)` | Move constructor |
| `Grid& operator=(Grid&&)` | Move assignment operator |
| `coordinate_type size() const` | Returns the size of the `Grid`. |
| `T& operator[](const coordinate_type& index)` | Mutable read/write access operator |
| `const T& operator[](const coordinate_type& index) const` | Immutable read/write access operator |
| `template<typename Op> void forEach(const Op& op) const` | Sequential scan through all elements of the `Grid` with immutable element access |
| `template<typename Op> void forEach(const Op& op)` | Sequential scan through all elements of the `Grid` with mutable element access |
| `template<typename Op> void pforEach(const Op& op) const` | Parllel scan through all elements of the `Grid` with immutable element access |
| `template<typename Op> void pforEach(const Op& op)` | Parallel scan through all elements of the `Grid` with mutable element access |
