# Algorithms

**Notation:**
- `m` — Number of rows
- `n` — Number of columns
- `i` — Row index
- `j` — Column index

All implementations use native Python lists and assume rectangular matrices unless otherwise specified.

## 1. Matrix Traversal

### Explanation

Matrix traversal is the process of visiting every element of a matrix in a specific order.

The two fundamental traversal techniques are:

- **Row-wise traversal:** Visit elements from left to right, row by row.
- **Column-wise traversal:** Visit elements from top to bottom, column by column.

### Algorithm

**Row-wise traversal:**

1. Iterate through each row from `0` to `m - 1`.
2. For each row, iterate through each column from `0` to `n - 1`.
3. Process the current element `matrix[i][j]`.

**Column-wise traversal:**

1. Iterate through each column from `0` to `n - 1`.
2. For each column, iterate through each row from `0` to `m - 1`.
3. Process the current element `matrix[i][j]`.

### Python Implementation

```python
def row_traversal(matrix):
    if not matrix or not matrix[0]:
        return []

    m, n = len(matrix), len(matrix[0])
    result = []

    for i in range(m):
        for j in range(n):
            result.append(matrix[i][j])

    return result


def column_traversal(matrix):
    if not matrix or not matrix[0]:
        return []

    m, n = len(matrix), len(matrix[0])
    result = []

    for j in range(n):
        for i in range(m):
            result.append(matrix[i][j])

    return result
```

### Dry Run

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

**Row-wise traversal:**

```text
Row 0: 1 → 2 → 3
Row 1: 4 → 5 → 6
Row 2: 7 → 8 → 9

Result: [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

**Column-wise traversal:**

```text
Column 0: 1 → 4 → 7
Column 1: 2 → 5 → 8
Column 2: 3 → 6 → 9

Result: [1, 4, 7, 2, 5, 8, 3, 6, 9]
```

### Complexity

| Operation | Complexity |
|---|---|
| Time complexity | O(m × n) |
| Auxiliary space | O(1) |
| Output space | O(m × n) |

Every element is visited exactly once.

---

## 2. Spiral Traversal

### Explanation

Spiral traversal visits matrix elements in a spiral pattern, starting from the outer boundary and gradually moving toward the center.

The clockwise traversal follows four directions:

```text
Right → Down → Left → Up
```

Four variables maintain the boundaries of the unvisited portion of the matrix:

```python
top = 0
bottom = m - 1
left = 0
right = n - 1
```

After traversing each boundary, shrink it toward the center.

### Algorithm

1. Initialize `top`, `bottom`, `left`, and `right`.
2. Traverse the top row from left to right. Increment `top`.
3. Traverse the right column from top to bottom. Decrement `right`.
4. If rows remain, traverse the bottom row from right to left. Decrement `bottom`.
5. If columns remain, traverse the left column from bottom to top. Increment `left`.
6. Repeat while `top <= bottom` and `left <= right`.

### Python Implementation

```python
def spiral_traversal(matrix):
    if not matrix or not matrix[0]:
        return []

    m, n = len(matrix), len(matrix[0])

    top, bottom = 0, m - 1
    left, right = 0, n - 1

    result = []

    while top <= bottom and left <= right:

        # Left to right
        for j in range(left, right + 1):
            result.append(matrix[top][j])
        top += 1

        # Top to bottom
        for i in range(top, bottom + 1):
            result.append(matrix[i][right])
        right -= 1

        # Right to left
        if top <= bottom:
            for j in range(right, left - 1, -1):
                result.append(matrix[bottom][j])
            bottom -= 1

        # Bottom to top
        if left <= right:
            for i in range(bottom, top - 1, -1):
                result.append(matrix[i][left])
            left += 1

    return result
```

### Dry Run

```python
matrix = [
    [1,  2,  3,  4],
    [5,  6,  7,  8],
    [9, 10, 11, 12]
]
```

Initial boundaries:

```text
top = 0, bottom = 2
left = 0, right = 3
```

| Step | Direction | Elements visited | Boundary update |
|---|---|---|---|
| 1 | Right | 1, 2, 3, 4 | top = 1 |
| 2 | Down | 8, 12 | right = 2 |
| 3 | Left | 11, 10, 9 | bottom = 1 |
| 4 | Up | 5 | left = 1 |
| 5 | Right | 6, 7 | top = 2 |

Now `top > bottom`, so traversal terminates.

```python
result = [1, 2, 3, 4, 8, 12, 11, 10, 9, 5, 6, 7]
```

Traversal path:

```text
 1 →  2 →  3 →  4
                 ↓
 5    6 →  7     8
 ↑               ↓
 9 ← 10 ← 11 ← 12
```

### Complexity

| Operation | Complexity |
|---|---|
| Time complexity | O(m × n) |
| Auxiliary space | O(1) |
| Output space | O(m × n) |

### Important Points

- Works for both square and rectangular matrices.
- Boundary checks prevent duplicate visits.
- Handles single-row and single-column matrices.
- No visited array is required.

---

## 3. Diagonal Traversal

### Explanation

Diagonal traversal visits matrix elements along diagonal directions.

Important diagonal properties:

| Diagonal | Condition |
|---|---|
| Main diagonal | `i == j` |
| Secondary diagonal | `i + j == n - 1` (square matrix) |
| Parallel to main diagonal | `i - j` is constant |
| Parallel to secondary diagonal | `i + j` is constant |

For an `m × n` nonempty matrix, there are `m + n - 1` diagonals in each diagonal direction.

### A. Main and Secondary Diagonals

Consider a square matrix:

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

Main diagonal:

```text
[1]  2   3
 4  [5]  6
 7   8  [9]
```

Secondary diagonal:

```text
 1   2  [3]
 4  [5]  6
[7]  8   9
```

**Python Implementation:**

```python
def get_diagonals(matrix):
    n = len(matrix)

    main = []
    secondary = []

    for i in range(n):
        main.append(matrix[i][i])
        secondary.append(matrix[i][n - 1 - i])

    return main, secondary
```

### B. Zigzag Diagonal Traversal

In zigzag traversal, elements are visited diagonally while alternating between upward and downward directions.

Elements belonging to the same anti-diagonal have the same value of `i + j`.

```text
Matrix values:       Diagonal numbers (i + j):

1  2  3              0  1  2
4  5  6              1  2  3
7  8  9              2  3  4
```

### Algorithm

1. Iterate over diagonal numbers `d` from `0` to `m + n - 2`.
2. Calculate the valid row boundaries for the current diagonal.

```python
start = max(0, d - n + 1)
end = min(m - 1, d)
```

3. For each valid row `i`, calculate the column using `j = d - i`.
4. If `d` is even, traverse upward (decreasing row index).
5. If `d` is odd, traverse downward (increasing row index).

### Python Implementation

```python
def diagonal_traversal(matrix):
    if not matrix or not matrix[0]:
        return []

    m, n = len(matrix), len(matrix[0])
    result = []

    for d in range(m + n - 1):

        start = max(0, d - n + 1)
        end = min(m - 1, d)

        if d % 2 == 0:
            # Upward diagonal
            for i in range(end, start - 1, -1):
                j = d - i
                result.append(matrix[i][j])

        else:
            # Downward diagonal
            for i in range(start, end + 1):
                j = d - i
                result.append(matrix[i][j])

    return result
```

### Dry Run

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

Total diagonals = `3 + 3 - 1 = 5`.

| d | Direction | Coordinates visited | Elements |
|---|---|---|---|
| 0 | Upward | (0,0) | 1 |
| 1 | Downward | (0,1), (1,0) | 2, 4 |
| 2 | Upward | (2,0), (1,1), (0,2) | 7, 5, 3 |
| 3 | Downward | (1,2), (2,1) | 6, 8 |
| 4 | Upward | (2,2) | 9 |

```python
result = [1, 2, 4, 7, 5, 3, 6, 8, 9]
```

---

## 4. Matrix Transposition

### Explanation

Matrix transposition converts rows into columns and columns into rows.

An `m × n` matrix becomes an `n × m` matrix after transposition.

Index mapping:

```python
transpose[j][i] = matrix[i][j]
```

Example:

```text
Original (2 × 3)       Transpose (3 × 2)

1  2  3                1  4
4  5  6       →        2  5
                       3  6
```

### A. Transposition Using Extra Space

Works for both square and rectangular matrices.

### Algorithm

1. Create a new matrix of dimensions `n × m`.
2. Traverse the original matrix.
3. Assign each element at `(i, j)` to `(j, i)` in the new matrix.
4. Return the transposed matrix.

### Python Implementation

```python
def transpose(matrix):
    if not matrix or not matrix[0]:
        return []

    m, n = len(matrix), len(matrix[0])

    result = [[0] * m for _ in range(n)]

    for i in range(m):
        for j in range(n):
            result[j][i] = matrix[i][j]

    return result
```


### B. In-place Transposition (Square Matrix)

For a square matrix, transposition can be performed without creating another matrix.

Swap elements across the main diagonal:

```python
matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
```

### Algorithm

1. Iterate over the rows.
2. For each row `i`, iterate over columns from `i + 1` to `n - 1`.
3. Swap `matrix[i][j]` with `matrix[j][i]`.
4. Leave the main diagonal unchanged.

Only traverse the upper triangular portion to avoid swapping elements twice.

### Python Implementation

```python
def transpose_inplace(matrix):
    n = len(matrix)

    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = (
                matrix[j][i], matrix[i][j]
            )

    return matrix
```

### Important Points

- The main diagonal remains unchanged.
- Transposing twice produces the original matrix.
- The simple in-place swapping approach requires a square matrix.


---

## 5. Matrix Rotation

### Explanation

Matrix rotation rearranges matrix elements by rotating their positions around the center.

Common rotations:

- 90° clockwise
- 90° counterclockwise
- 180°

For a square matrix, these rotations can be performed in-place using transposition and reversal.

### Index Mapping

For an `m × n` matrix:

| Rotation | Original → New index |
|---|---|
| 90° clockwise | `(i, j) → (j, m - 1 - i)` |
| 90° counterclockwise | `(i, j) → (n - 1 - j, i)` |
| 180° | `(i, j) → (m - 1 - i, n - 1 - j)` |

A 90° rotation changes the dimensions from `m × n` to `n × m`.

### A. 90° Clockwise Rotation

**Approach:** Transpose the matrix, then reverse every row.

### Algorithm

1. Transpose the square matrix in-place.
2. Reverse each row.
3. Return the rotated matrix.

### Python Implementation

```python
def rotate_clockwise(matrix):
    n = len(matrix)

    # Transpose
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = (
                matrix[j][i], matrix[i][j]
            )

    # Reverse each row
    for row in matrix:
        row.reverse()

    return matrix
```

### Dry Run

```text
Original:

1  2  3
4  5  6
7  8  9

Step 1: Transpose

1  4  7
2  5  8
3  6  9

Step 2: Reverse each row

7  4  1
8  5  2
9  6  3
```

### B. 90° Counterclockwise Rotation

**Approach:** Transpose the matrix, then reverse the order of rows.

### Python Implementation

```python
def rotate_counterclockwise(matrix):
    n = len(matrix)

    # Transpose
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = (
                matrix[j][i], matrix[i][j]
            )

    # Reverse row order
    matrix.reverse()

    return matrix
```

### Dry Run

```text
Original:

1  2  3
4  5  6
7  8  9

Step 1: Transpose

1  4  7
2  5  8
3  6  9

Step 2: Reverse row order

3  6  9
2  5  8
1  4  7
```

### C. 180° Rotation

**Approach:** Reverse the order of rows and reverse every row.

### Python Implementation

```python
def rotate_180(matrix):
    matrix.reverse()

    for row in matrix:
        row.reverse()

    return matrix
```

### Dry Run

```text
Original:

1  2  3
4  5  6
7  8  9

Step 1: Reverse row order

7  8  9
4  5  6
1  2  3

Step 2: Reverse each row

9  8  7
6  5  4
3  2  1
```

### D. Rotation of a Rectangular Matrix

For a rectangular matrix, a 90° rotation can be performed using an additional matrix.

```python
def rotate_rectangular(matrix):
    if not matrix or not matrix[0]:
        return []

    m, n = len(matrix), len(matrix[0])

    result = [[0] * m for _ in range(n)]

    for i in range(m):
        for j in range(n):
            result[j][m - 1 - i] = matrix[i][j]

    return result
```

### Dry Run

```text
Original (2 × 3):

1  2  3
4  5  6

90° Clockwise (3 × 2):

4  1
5  2
6  3
```

### Complexity

| Approach | Time | Auxiliary space | Output space |
|---|---|---|---|
| 90° clockwise (square) | O(n²) | O(1) | In-place |
| 90° counterclockwise (square) | O(n²) | O(1) | In-place |
| 180° rotation | O(m × n) | O(1) | In-place |
| Rectangular 90° rotation | O(m × n) | O(1) | O(m × n) |

---

## 6. Matrix Multiplication

### Explanation

Matrix multiplication produces a new matrix by calculating the dot product of each row of the first matrix with each column of the second matrix.

Two matrices can be multiplied only when the number of columns in the first matrix equals the number of rows in the second matrix.

```text
A = m × n
B = n × p

C = A × B = m × p
```

Each element in the result is calculated as:

```text
C[i][j] = Σ A[i][k] × B[k][j]

where k ranges from 0 to n - 1
```

Matrix multiplication is different from element-wise multiplication.

### Algorithm

1. Check whether the number of columns in `A` equals the number of rows in `B`.
2. Initialize a result matrix of dimensions `m × p` with zeros.
3. Iterate through every row `i` of `A`.
4. Iterate through every column `j` of `B`.
5. Multiply corresponding elements of row `i` and column `j`.
6. Sum the products and store the result in `C[i][j]`.

### Python Implementation

```python
def multiply(A, B):
    if not A or not A[0] or not B or not B[0]:
        return []

    m, n = len(A), len(A[0])
    r, p = len(B), len(B[0])

    if n != r:
        raise ValueError("Incompatible matrix dimensions")

    C = [[0] * p for _ in range(m)]

    for i in range(m):
        for j in range(p):
            for k in range(n):
                C[i][j] += A[i][k] * B[k][j]

    return C
```

### Dry Run

```python
A = [
    [1, 2, 3],
    [4, 5, 6]
]

B = [
    [7,  8],
    [9, 10],
    [11, 12]
]
```

Dimensions:

```text
A = 2 × 3
B = 3 × 2
C = 2 × 2
```

**Calculate C[0][0]:**

```text
Row 0 of A:     [1, 2, 3]
Column 0 of B:  [7, 9, 11]

C[0][0] = (1 × 7) + (2 × 9) + (3 × 11)
        = 7 + 18 + 33
        = 58
```

**Calculate C[0][1]:**

```text
C[0][1] = (1 × 8) + (2 × 10) + (3 × 12)
        = 8 + 20 + 36
        = 64
```

**Calculate C[1][0]:**

```text
C[1][0] = (4 × 7) + (5 × 9) + (6 × 11)
        = 28 + 45 + 66
        = 139
```

**Calculate C[1][1]:**

```text
C[1][1] = (4 × 8) + (5 × 10) + (6 × 12)
        = 32 + 50 + 72
        = 154
```

Final result:

```python
C = [
    [58,  64],
    [139, 154]
]
```

### Optimization for Matrices Containing Zeros

Change the loop ordering from `i → j → k` to `i → k → j` and skip zero elements in `A`.

```python
def multiply_optimized(A, B):
    if not A or not A[0] or not B or not B[0]:
        return []

    m, n = len(A), len(A[0])
    r, p = len(B), len(B[0])

    if n != r:
        raise ValueError("Incompatible matrix dimensions")

    C = [[0] * p for _ in range(m)]

    for i in range(m):
        for k in range(n):

            if A[i][k] == 0:
                continue

            for j in range(p):
                C[i][j] += A[i][k] * B[k][j]

    return C
```

This avoids unnecessary multiplication when elements of `A` are zero and accesses rows of `B` sequentially.

### Complexity

For matrices `A(m × n)` and `B(n × p)`:

| Operation | Complexity |
|---|---|
| Time complexity (worst case) | O(m × n × p) |
| Auxiliary space | O(1) |
| Output space | O(m × p) |

For two square matrices of size `n × n`:

- Time: O(n³)
- Output space: O(n²)

If `z` is the number of non-zero elements in `A`, the zero-skipping implementation takes O(m × n + m × p + z × p) time, including result initialization.

### Important Properties

- Matrix multiplication is generally not commutative: `AB != BA`.
- Matrix multiplication is associative: `(AB)C = A(BC)`.
- Matrix multiplication is distributive: `A(B + C) = AB + AC`.
- Multiplying by a compatible identity matrix preserves the original matrix.
- The result dimensions depend on the outer dimensions of the input matrices.


---

## 7. Search in a Sorted Matrix

### Explanation

Searching in a sorted matrix can be optimized by exploiting the ordering of its elements.

There are two common types of sorted matrices, and each requires a different searching technique.

### Type 1: Globally Sorted Matrix

Properties:

- Every row is sorted in non-decreasing order.
- The first element of each row is greater than or equal to the last element of the previous row.

Example:

```python
matrix = [
    [1,  3,  5,  7],
    [10, 11, 16, 20],
    [23, 30, 34, 60]
]
```

When flattened in row-major order, the entire matrix is sorted.

```python
[1, 3, 5, 7, 10, 11, 16, 20, 23, 30, 34, 60]
```

Therefore, binary search can be applied directly without actually flattening the matrix.

### Approach: Binary Search

Use row-major index mapping to convert a virtual 1D index into a 2D index.

```python
row = mid // n
col = mid % n
```

### Algorithm

1. Initialize `low = 0` and `high = m * n - 1`.
2. Calculate the middle index.
3. Convert the middle index into row and column indices.
4. Compare the middle element with the target.
5. If equal, return `True`.
6. If the middle element is smaller, search the right half.
7. Otherwise, search the left half.
8. Return `False` if the search space becomes empty.

### Python Implementation

```python
def search_matrix(matrix, target):
    if not matrix or not matrix[0]:
        return False

    m, n = len(matrix), len(matrix[0])

    low, high = 0, m * n - 1

    while low <= high:
        mid = low + (high - low) // 2

        i = mid // n
        j = mid % n

        value = matrix[i][j]

        if value == target:
            return True

        elif value < target:
            low = mid + 1

        else:
            high = mid - 1

    return False
```

### Dry Run

```python
matrix = [
    [1,  3,  5,  7],
    [10, 11, 16, 20],
    [23, 30, 34, 60]
]

target = 16
```

Initial search space:

```text
low = 0
high = 11
n = 4
```

| low | high | mid | (i, j) | Value | Action |
|---|---|---|---|---|---|
| 0 | 11 | 5 | (1,1) | 11 | low = 6 |
| 6 | 11 | 8 | (2,0) | 23 | high = 7 |
| 6 | 7 | 6 | (1,2) | 16 | Found |

```python
return True
```

### Complexity

- Time: O(log(m × n))
- Auxiliary space: O(1)

No additional flattened array is required.

---

### Type 2: Row-wise and Column-wise Sorted Matrix

Properties:

- Every row is sorted in non-decreasing order.
- Every column is sorted in non-decreasing order.
- The entire matrix is not necessarily sorted in row-major order.

Example:

```python
matrix = [
    [1,  4,  7, 11],
    [2,  5,  8, 12],
    [3,  6,  9, 16],
    [10, 13, 14, 17]
]
```

Flattening this matrix does not produce a sorted array. Therefore, the previous binary search approach cannot be applied directly.

### Approach: Staircase Search

Start from the top-right corner.

At any position `(i, j)`:

- All elements to the left are smaller than or equal to the current element.
- All elements below are greater than or equal to the current element.

Therefore:

```text
Current element > target → Move left
Current element < target → Move down
Current element = target → Found
```

Each comparison eliminates an entire row or column from the remaining search space.

### Algorithm

1. Start at the top-right corner: `i = 0`, `j = n - 1`.
2. Compare the current element with the target.
3. If equal, return `True`.
4. If the current element is greater than the target, decrement `j`.
5. If the current element is smaller than the target, increment `i`.
6. Repeat until the target is found or the indices move outside the matrix.

### Python Implementation

```python
def staircase_search(matrix, target):
    if not matrix or not matrix[0]:
        return False

    m, n = len(matrix), len(matrix[0])

    i, j = 0, n - 1

    while i < m and j >= 0:

        value = matrix[i][j]

        if value == target:
            return True

        elif value > target:
            j -= 1

        else:
            i += 1

    return False
```

### Dry Run

```python
matrix = [
    [1,  4,  7, 11],
    [2,  5,  8, 12],
    [3,  6,  9, 16],
    [10, 13, 14, 17]
]

target = 6
```

Start at `(0, 3)`.

| Position | Value | Comparison | Action |
|---|---|---|---|
| (0,3) | 11 | 11 > 6 | Move left |
| (0,2) | 7 | 7 > 6 | Move left |
| (0,1) | 4 | 4 < 6 | Move down |
| (1,1) | 5 | 5 < 6 | Move down |
| (2,1) | 6 | 6 == 6 | Found |

Search path:

```text
 1   4 ←  7 ← 11
     ↓
 2   5    8   12
     ↓
 3  [6]   9   16

10  13   14   17
```

```python
return True
```

### Complexity

- Time: O(m + n)
- Auxiliary space: O(1)
- Maximum comparisons: `m + n - 1` for a nonempty matrix.

### Alternative: Start from Bottom-left

The same algorithm can start from the bottom-left corner.

```python
def staircase_search_bottom_left(matrix, target):
    if not matrix or not matrix[0]:
        return False

    m, n = len(matrix), len(matrix[0])

    i, j = m - 1, 0

    while i >= 0 and j < n:

        value = matrix[i][j]

        if value == target:
            return True

        elif value > target:
            i -= 1

        else:
            j += 1

    return False
```

Movement rules:

```text
Current element > target → Move up
Current element < target → Move right
```

Time and auxiliary space complexities remain unchanged.

### Searching Technique Comparison

| Matrix property | Approach | Time |
|---|---|---|
| Unsorted matrix | Linear search | O(m × n) |
| Only rows sorted | Binary search on each row | O(m log(n + 1)) |
| Globally sorted | Virtual 1D binary search | O(log(m × n)) |
| Rows and columns sorted | Staircase search | O(m + n) |

### Important Points

- Identify the matrix's sorting properties before choosing an algorithm.
- Globally sorted matrices support virtual 1D binary search.
- Independently sorted rows and columns support staircase search.
- Staircase search starts from the top-right or bottom-left corner because these corners provide two opposite ordering directions.
- Both optimized search techniques handle duplicate elements.


## Recommended Practice Problems

| LeetCode | Problem | Concept |
|---|---|---|
| 54 | Spiral Matrix | Boundary traversal |
| 59 | Spiral Matrix II | Spiral construction |
| 498 | Diagonal Traverse | Diagonal grouping |
| 1424 | Diagonal Traverse II | Jagged arrays and diagonals |
| 1572 | Matrix Diagonal Sum | Diagonal properties |
| 867 | Transpose Matrix | Index mapping |
| 48 | Rotate Image | In-place rotation |
| 1886 | Determine Whether Matrix Can Be Obtained By Rotation | Matrix rotation |
| 311 | Sparse Matrix Multiplication | Matrix multiplication |
| 74 | Search a 2D Matrix | Binary search |
| 240 | Search a 2D Matrix II | Staircase search |
| 73 | Set Matrix Zeroes | In-place matrix manipulation |
| 566 | Reshape the Matrix | 1D and 2D index mapping |
