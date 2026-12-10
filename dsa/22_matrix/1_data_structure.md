# Matrix

## 1. Matrix Definition

A matrix is a two-dimensional data structure that stores elements in rows and columns.

A matrix containing `m` rows and `n` columns is called **m x n matrix** (m by n matrix).

### Matrix representation in Python

Python matrices are commonly represented using a list of lists. Each inner list represents a row.

**Example :**
```python
matrix = [
    [1, 2, 3, 4],
    [4, 5, 6, 7],
    [7, 8, 9, 10]
]
```

The matrix have
- 3 rows => `len(matrix)`
- 3 columns => `len(matrix[0])`

## 2. Row-major and Column-major Ordering

### Definition

Row-major and column-major ordering are two methods of mapping a two-dimensional matrix into a one-dimensional memory layout.

- **Row-major ordering** : Elements are stored row by row.
- **Column-major ordering** : Elements are stored column by column.

Consider the following 3x4 matrix:

```python
matrix = [
    [1,  2,  3,  4],
    [5,  6,  7,  8],
    [9, 10, 11, 12]
]

m, n = 3, 4
```

### Row-major ordering

Elements are stored row by row in a linear representation

```python
row_major = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
```

**Index mapping formula**

To convert a 2D index (i,j) into a 1D index:

$$
k = i \times n + j
$$

Where:
- `i` = Row index
- `j` = Column index
- `n` = Total number of columns
- `k` = Linear index

To convert 1D index into 2D (i,j) index:

```python
i = k // n
j = k % n
```

### Column-major ordering

Elements are stored column by column.

```python
column_major = [1, 5, 9, 2, 6, 10, 3, 7, 11, 4, 8, 12]
```

**Index mapping formula**

To convert a 2D index (i, j) into a 1D index:
$$
k=j\times m+i
$$

Where m is the total number of rows.

To convert 1D index into 2D (i,j) index:
```python
i = k % m
j = k // m
```

### Memory address calculation
For a contiguous matrix with fixed-size elements, we can calculate the actual memory address of any element.

Let:
- `B` = Base address of the matrix
- `w` = Size of each element in bytes
- `m` = Number of rows
- `n` = Number of columns

**Row-major**:
$$
Address(i,j)=B+w(i\times n+j)
$$

**Column-major**:
$$
Address(i,j)=B+w(j\times m+i)
$$

Example:

```python
base_address = 1000
element_size = 4

m, n = 3, 4
i, j = 1, 2

row_address = base_address + element_size * (i * n + j)
col_address = base_address + element_size * (j * m + i)

print(row_address)  # 1024
print(col_address)  # 1028
```


These formulas assume zero-based indexing and contiguous memory without padding.

### Row-major vs Column-major in Python
There is an important distinction between memory ordering and traversal ordering.

Python's native list of lists does not guarantee contiguous storage of all matrix elements. Each inner list is a separate object.

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6]
]
```

We can traverse or flatten this matrix in either order, but that does not change its underlying memory layout.

NumPy, however, supports actual row-major and column-major contiguous memory layouts.

```python
import numpy as np

# Row-major (C-style)
a = np.array(matrix, order="C")

# Column-major (Fortran-style)
b = np.array(matrix, order="F")

print(a.flags.c_contiguous)  # True
print(b.flags.f_contiguous)  # True
```

### Why does memory ordering matter?
Memory ordering affects cache locality and performance.

When a CPU accesses an element from memory, it typically loads a block of nearby memory into its cache.

Accessing consecutive memory locations can therefore be faster than jumping between distant memory locations.

## 3. Dense matrix

### Definition

A dense matrix is a matrix in which most or all elements are non-zero. In dense representation, every element is explicitly stored, including zeros.

### Python Representation

A dense matrix can be represented using a list of lists.

```python
matrix = [
    [1, 2, 3],
    [4, 0, 6],
    [7, 8, 9]
]

m, n = len(matrix), len(matrix[0])
```

### Characteristics

- Stores all `m × n` elements, including zeros.
- Supports direct access and modification using `matrix[i][j]`.
- Simple to implement and manipulate.
- Memory inefficient when the matrix contains many zeros.

### Initialization

```python
matrix = [[0] * n for _ in range(m)]
```

### Applications

- Image processing
- Matrix arithmetic
- Dynamic programming
- Grid-based algorithms
- Scientific computing

### Key Points

- Dense representation stores elements regardless of their values.
- There is no universal threshold for classifying a matrix as dense.
- Dense matrices are preferred when most elements are non-zero.
- When most elements are zero, sparse representation can reduce memory consumption.

## 4. Sparse Matrix

### Definition

A sparse matrix is a matrix in which most elements are zero. In sparse representation, only non-zero elements and their positions are stored to reduce memory consumption.

### Example

```python
matrix = [
    [0, 0, 3, 0],
    [0, 0, 0, 0],
    [5, 0, 0, 8]
]
```

Total elements = 12  
Non-zero elements = 3  
Sparsity = 9 / 12 = 75%

### Sparse Matrix Representations

**1. Dictionary of Keys (DOK)**

Stores `(row, col)` as the key and the non-zero element as the value.

```python
sparse = {
    (0, 2): 3,
    (2, 0): 5,
    (2, 3): 8
}

# Access an element
value = sparse.get((0, 2), 0)

# Insert or update
sparse[(1, 2)] = 10

# Remove an element
sparse.pop((1, 2), None)
```

**2. Coordinate Format (COO)**

Stores non-zero elements as `(row, column, value)` tuples.

```python
sparse = [
    (0, 2, 3),
    (2, 0, 5),
    (2, 3, 8)
]
```

**3. Compressed Sparse Row (CSR)**

Stores non-zero values using three arrays:

```python
values      = [3, 5, 8]
col_indices = [2, 0, 3]
row_ptr     = [0, 1, 1, 3]
```

`row_ptr` stores the cumulative count of non-zero elements before each row.

Start with `row_ptr = [0]`.

### Python implementation 

#### Dense to CSR

```python
def to_csr(matrix):
    values = []
    col_indices = []
    row_ptr = [0]

    for row in matrix:
        for j, value in enumerate(row):
            if value != 0:
                values.append(value)
                col_indices.append(j)

        row_ptr.append(len(values))

    return values, col_indices, row_ptr
```

#### Accessing an element in CSR

```python
def get_element(i, j, values, col_indices, row_ptr):
    start = row_ptr[i]
    end = row_ptr[i + 1]

    for k in range(start, end):
        if col_indices[k] == j:
            return values[k]

    return 0
```

**4. Compressed Sparse Column (CSC)**

Similar to CSR, but compresses the matrix column-wise.

```python
values      = [5, 3, 8]
row_indices = [2, 0, 2]
col_ptr     = [0, 1, 1, 2, 3]
```

Efficient for column-wise operations.

`col_ptr` stores the cumulative count of non-zero elements before each column.

### Dense to Sparse Conversion (DOK)

```python
def to_sparse(matrix):
    sparse = {}

    for i, row in enumerate(matrix):
        for j, value in enumerate(row):
            if value != 0:
                sparse[(i, j)] = value

    return sparse
```

### Storage Comparison

| Representation | Space |
|---|---|
| Dense | O(m × n) |
| DOK | O(k) |
| COO | O(k) |
| CSR | O(k + m) |
| CSC | O(k + n) |

### Applications

- Graph adjacency matrices
- Recommendation systems
- Natural language processing
- Scientific computing
- Machine learning

### Key Points

- Stores only non-zero elements along with positional information.
- Missing elements are implicitly treated as zero.
- Matrix dimensions must be maintained separately where necessary.
- Remove entries when their values become zero.
- DOK is suitable for frequent insertions and updates.
- CSR and CSC are suitable for efficient row-wise and column-wise operations, respectively.
- Sparse representation is beneficial when `k` is significantly smaller than `m × n`.