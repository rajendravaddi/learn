# AVL Tree

## 1. Introduction

An **AVL Tree (Adelson-Velsky and Landis Tree)** is a self-balancing Binary Search Tree (BST) that maintains a height difference of at most one between the left and right subtrees of every node.

An ordinary BST can become skewed when elements are inserted in sorted or nearly sorted order, causing its height to approach `O(n)` and degrading search, insertion, and deletion performance.

An AVL Tree prevents this degeneration by maintaining its balance through **tree rotations** after structural modifications.

```text
Ordinary BST                AVL Tree

10                             20
  \                           /  \
   20                       10    30
     \                              \
      30                             40
        \
         40
```

By maintaining logarithmic height, an AVL Tree guarantees `O(log n)` worst-case search, insertion, and deletion.

---

## 2. Properties

An AVL Tree satisfies both the Binary Search Tree property and the AVL balance property.

### 2.1 Binary Search Tree Property

For every node:

- All keys in its left subtree are smaller than its key.
- All keys in its right subtree are greater than its key.
- Both subtrees are themselves valid Binary Search Trees.
- Inorder traversal produces keys in sorted order.

This definition assumes unique keys. Duplicate keys can alternatively be handled using a frequency counter or another explicitly defined ordering policy.

### 2.2 AVL Balance Property

For every node:

```text
|height(left subtree) - height(right subtree)| ≤ 1
```

- Every subtree must independently satisfy the AVL balance property.
- A balanced root does not necessarily imply that the entire tree is balanced.
- An AVL Tree is not necessarily a complete, full, or perfect binary tree.
- Multiple valid AVL Trees can represent the same collection of keys.

### 2.3 Height Guarantee

The minimum number of nodes required for an AVL Tree of height `h` follows the recurrence:

```text
N(h) = 1 + N(h - 1) + N(h - 2)

N(0) = 0
N(1) = 1
```

The minimum-node configuration contains one subtree of height `h - 1` and another of height `h - 2`.

| Height | Minimum nodes |
|---:|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 2 |
| 3 | 4 |
| 4 | 7 |
| 5 | 12 |
| 6 | 20 |

This recurrence follows Fibonacci-like growth. Therefore, the maximum possible height of an AVL Tree grows logarithmically with the number of nodes.

```text
h = O(log n)
```

This height guarantee is the fundamental reason AVL Trees provide logarithmic worst-case operation complexity.

---

## 3. Height and Balance Factor

### 3.1 Height

The height of a node is the length of its longest downward path to a leaf, measured using either nodes or edges.

Two conventions are commonly used:

| Node type | Node-based height | Edge-based height |
|---|---:|---:|
| Empty subtree | 0 | -1 |
| Leaf node | 1 | 0 |
| Parent of a leaf with no deeper descendants | 2 | 1 |

This document uses the **node-based height convention** consistently.

```text
height(node) = 1 + max(height(node.left), height(node.right))
```

```text
          30 (h=3)
         /  \
  (h=2) 20   40 (h=1)
       /
      10 (h=1)
```

AVL Trees typically store the height of each node rather than recursively recalculating subtree heights whenever needed.

Cached heights allow height retrieval and balance-factor calculation in `O(1)` time.

### 3.2 Balance Factor

The balance factor measures the relative heights of a node's left and right subtrees.

```text
BF(node) = height(node.left) - height(node.right)
```

| Balance factor | Interpretation | Status |
|---:|---|---|
| 0 | Both subtrees have equal height | Balanced |
| +1 | Left subtree is one level taller | Balanced |
| -1 | Right subtree is one level taller | Balanced |
| ≥ +2 | Left subtree is excessively tall | Unbalanced |
| ≤ -2 | Right subtree is excessively tall | Unbalanced |

```text
          30 (BF=+1)
         /  \
(BF=+1) 20   40 (BF=0)
       /
      10 (BF=0)
```

Some implementations calculate the balance factor as right height minus left height. Either convention is valid, but the rotation conditions must match the chosen convention.

### 3.3 Maintaining Height

After insertion, deletion, or rotation:

1. Update the heights of structurally affected nodes.
2. Calculate their balance factors.
3. Perform rotations where necessary.

Height updates must occur from the bottom upward because a parent's height depends on its children's heights.

Failing to update cached heights correctly can cause incorrect balance calculations and subsequent rotations.

---

## 4. Node Structure and Representation

An AVL Tree generally uses a linked-node representation. Each node contains:

| Attribute | Purpose |
|---|---|
| `key` | Value used for ordering and searching |
| `left` | Reference to the left child |
| `right` | Reference to the right child |
| `height` | Cached height of the subtree rooted at the node |

Optional attributes include associated values, parent references, and duplicate-key frequency counters.

```python
class AVLNode:
    def __init__(self, key: int):
        self.key = key
        self.left: AVLNode | None = None
        self.right: AVLNode | None = None
        self.height = 1
```

A newly created node has height `1` because it initially represents a leaf.

The tree maintains a reference to its root. An empty tree has `root = None`.

### 4.1 Height and Balance Helpers

The following helper methods belong to the AVL Tree implementation:

```python
@staticmethod
def _height(node: AVLNode | None) -> int:
    return node.height if node else 0

def _update_height(self, node: AVLNode) -> None:
    node.height = 1 + max(
        self._height(node.left),
        self._height(node.right)
    )

def _balance_factor(self, node: AVLNode | None) -> int:
    if node is None:
        return 0

    return self._height(node.left) - self._height(node.right)
```

All three operations take `O(1)` time because subtree heights are cached.

An alternative implementation stores only the balance factor instead of the height. This can reduce metadata requirements in low-level implementations but makes insertion and deletion bookkeeping more complicated.

---

## 5. Tree Rotations

A **tree rotation** is a local restructuring operation that changes parent-child relationships while preserving the Binary Search Tree ordering property.

Rotations redistribute subtree heights without changing the collection of keys or their inorder traversal order.

AVL Trees use two primitive rotations:

- Left rotation
- Right rotation

Double rotations are compositions of these primitive rotations.

Each rotation operates on a subtree and returns its new root. The caller must reconnect the returned root to the appropriate parent or update the overall tree root.

### 5.1 Left Rotation

A left rotation promotes a node's right child and moves the original node to the promoted child's left side.

It is used to correct right-heavy imbalance when the right child is balanced or right-heavy.

```text
Before rotation                  After rotation

       x                               y
      / \                             / \
     A   y                           x   C
        / \                         / \
       B   C                       A   B
```

The ordering relationship is:

```text
A < x < B < y < C
```

Subtree `B` becomes the right subtree of `x` because its keys are greater than `x` but smaller than `y`.

#### Example

```text
    10                            20
      \                          /  \
       20       ─────────►      10   30
         \
          30
```

#### Algorithm

1. Store the right child of `x` as `y`.
2. Store the left subtree of `y` as `B`.
3. Make `x` the left child of `y`.
4. Make `B` the right child of `x`.
5. Update the height of `x`.
6. Update the height of `y`.
7. Return `y` as the new subtree root.

```python
def _left_rotate(self, x: AVLNode) -> AVLNode:
    y = x.right
    assert y is not None

    x.right = y.left
    y.left = x

    self._update_height(x)
    self._update_height(y)

    return y
```

The original root's height must be updated before the promoted root's height.

**Precondition:** The node must have a right child.

### 5.2 Right Rotation

A right rotation promotes a node's left child and moves the original node to the promoted child's right side.

It is used to correct left-heavy imbalance when the left child is balanced or left-heavy.

```text
Before rotation                  After rotation

        y                             x
       / \                           / \
      x   C                         A   y
     / \                               / \
    A   B                             B   C
```

The ordering relationship remains:

```text
A < x < B < y < C
```

Subtree `B` becomes the left subtree of `y` because its keys are greater than `x` but smaller than `y`.

#### Example

```text
       30                         20
      /                          /  \
     20         ─────────►      10   30
    /
   10
```

#### Algorithm

1. Store the left child of `y` as `x`.
2. Store the right subtree of `x` as `B`.
3. Make `y` the right child of `x`.
4. Make `B` the left child of `y`.
5. Update the height of `y`.
6. Update the height of `x`.
7. Return `x` as the new subtree root.

```python
def _right_rotate(self, y: AVLNode) -> AVLNode:
    x = y.left
    assert x is not None

    y.left = x.right
    x.right = y

    self._update_height(y)
    self._update_height(x)

    return x
```

**Precondition:** The node must have a left child.

### 5.3 Double Rotations

A single rotation is insufficient when the heavy child leans in the opposite direction from its parent.

Double rotations first correct the child's orientation and then rotate the unbalanced parent.

#### Left-Right Rotation (LR)

Occurs when:

```text
BF(node) > 1
BF(node.left) < 0
```

The node is left-heavy, but its left child is right-heavy.

```text
Initial tree        Left rotation       Right rotation
                    on node 10          on node 30

      30                  30                  20
     /                   /                   /  \
    10        ───►      20        ───►      10   30
      \                /
       20             10
```

Implementation:

```python
node.left = self._left_rotate(node.left)
return self._right_rotate(node)
```

#### Right-Left Rotation (RL)

Occurs when:

```text
BF(node) < -1
BF(node.right) > 0
```

The node is right-heavy, but its right child is left-heavy.

```text
Initial tree        Right rotation      Left rotation
                    on node 30          on node 10

    10                  10                    20
      \                   \                  /  \
       30     ───►         20     ───►      10   30
      /                      \
     20                       30
```

Implementation:

```python
node.right = self._right_rotate(node.right)
return self._left_rotate(node)
```

Double rotations do not require separate primitive rotation implementations.

### 5.4 Imbalance Cases and Rotation Selection

The four imbalance cases describe the orientation of the heavy subtree relative to the unbalanced node.

| Case | Node balance factor | Heavy child balance factor | Correction |
|---|---:|---:|---|
| Left-Left (LL) | `> 1` | Left child `>= 0` | Right rotation |
| Right-Right (RR) | `< -1` | Right child `<= 0` | Left rotation |
| Left-Right (LR) | `> 1` | Left child `< 0` | Left rotation, then right rotation |
| Right-Left (RL) | `< -1` | Right child `> 0` | Right rotation, then left rotation |

The LL and RR names describe the imbalance direction, not the rotation direction.

A heavy child with balance factor `0` can occur during deletion and requires a single rotation.

### 5.5 Rotation Properties

- Preserves the Binary Search Tree ordering property.
- Preserves inorder traversal.
- Changes only a constant number of node references.
- Does not create or delete nodes.
- May change the root of the affected subtree.
- Requires updating cached heights.
- Takes `O(1)` time and `O(1)` auxiliary space.

A double rotation also takes `O(1)` time because it consists of exactly two primitive rotations.

---

## 6. Tree Rebalancing

Rebalancing restores the AVL balance property after a structural modification.

A common implementation centralizes the rotation-selection logic in a reusable method used by both insertion and deletion.

```python
def _rebalance(self, node: AVLNode) -> AVLNode:
    self._update_height(node)

    balance = self._balance_factor(node)

    # Left-heavy subtree
    if balance > 1:
        assert node.left is not None

        if self._balance_factor(node.left) < 0:
            node.left = self._left_rotate(node.left)

        return self._right_rotate(node)

    # Right-heavy subtree
    if balance < -1:
        assert node.right is not None

        if self._balance_factor(node.right) > 0:
            node.right = self._right_rotate(node.right)

        return self._left_rotate(node)

    return node
```

This method:

1. Updates the current node's height.
2. Determines whether the node is unbalanced.
3. Examines the heavy child's balance factor.
4. Performs the appropriate single or double rotation.
5. Returns the resulting subtree root.

Using child balance factors instead of comparing the inserted or deleted key makes the same rebalancing logic applicable to both insertion and deletion.

### 6.1 Rebalancing Preconditions

The local rebalancing method assumes:

- The tree was a valid AVL Tree before the operation.
- The current node's child subtrees are already balanced.
- Child heights are accurate.
- The imbalance resulted from a standard insertion or deletion.

Under these conditions, one single or double rotation is sufficient to restore balance at the current node.

This method is not a general-purpose algorithm for converting an arbitrary, severely unbalanced BST into an AVL Tree.

### 6.2 Reconnecting Subtree Roots

Rotations may change subtree roots. Their return values must not be ignored.

Incorrect:

```python
self._left_rotate(node)
```

Correct:

```python
node = self._left_rotate(node)
```

When modifying a child subtree:

```python
node.left = self._rebalance(node.left)
```

When modifying the entire tree:

```python
self.root = self._rebalance(self.root)
```

These assignments assume the supplied nodes satisfy the corresponding method preconditions.

---

## 7. Search

Searching an AVL Tree is identical to searching an ordinary Binary Search Tree.

No rotations or height updates are necessary because searching does not modify the tree.

### 7.1 Algorithm

Starting at the root:

1. If the current node is `None`, the key does not exist.
2. If the target equals the current key, return the node.
3. If the target is smaller, continue in the left subtree.
4. Otherwise, continue in the right subtree.

```python
def search(self, key: int) -> AVLNode | None:
    current = self.root

    while current is not None:
        if key == current.key:
            return current

        if key < current.key:
            current = current.left
        else:
            current = current.right

    return None
```

### 7.2 Complexity

- Best-case time: `O(1)` — the key is at the root.
- Worst-case time: `O(log n)` — traversal follows a root-to-leaf path.
- Auxiliary space: `O(1)` for iterative search.
- Recursive search requires `O(log n)` auxiliary stack space.

Other read-only BST operations, such as finding minimum, maximum, predecessor, successor, and performing traversals, also retain their ordinary BST logic.

---

## 8. Insertion and Rebalancing

Insertion consists of ordinary BST insertion followed by bottom-up height updates and rebalancing.

A newly inserted leaf is inherently balanced. However, inserting it can increase the heights of its ancestors and violate their balance properties.

### 8.1 Algorithm

1. Traverse the tree using BST ordering.
2. Insert the new key at the appropriate empty child position.
3. Return the newly created leaf.
4. While returning through the recursive calls:
   - Reconnect the modified child subtree.
   - Update the current node's height.
   - Calculate its balance factor.
   - Perform rotations if necessary.
5. Update the tree's root.

Only nodes on the insertion path can have their heights or balance factors affected.

### 8.2 Insertion Cases

| Insertion sequence | Imbalance | Required rotations |
|---|---|---|
| `30, 20, 10` | LL | Right rotation |
| `10, 20, 30` | RR | Left rotation |
| `30, 10, 20` | LR | Left rotation, then right rotation |
| `10, 30, 20` | RL | Right rotation, then left rotation |

All four sequences produce the following balanced tree:

```text
       20
      /  \
     10   30
```

### 8.3 Implementation

```python
def insert(self, key: int) -> None:
    self.root = self._insert(self.root, key)

def _insert(
    self,
    node: AVLNode | None,
    key: int
) -> AVLNode:

    if node is None:
        return AVLNode(key)

    if key < node.key:
        node.left = self._insert(node.left, key)

    elif key > node.key:
        node.right = self._insert(node.right, key)

    else:
        return node  # Ignore duplicate keys

    return self._rebalance(node)
```

### 8.4 Why Insertion Requires at Most Two Rotations

Consider the lowest ancestor that becomes unbalanced after insertion.

After applying the appropriate single or double rotation, the height of that subtree returns to its height before insertion.

Consequently, higher ancestors cannot become newly unbalanced because of that insertion.

Therefore, a standard AVL insertion requires:

- At most one rebalancing event involving rotations.
- At most two primitive rotations.
- Up to `O(log n)` ancestor visits and height updates.

The recursive implementation still visits higher ancestors while unwinding, but they do not require additional rotations.

### 8.5 Important Cases

- **Empty tree:** The inserted node becomes the root.
- **Duplicate key:** This implementation ignores it.
- **Root imbalance:** The returned subtree root becomes the new tree root.
- **No imbalance:** Heights are updated without rotations.
- **Sorted insertion:** Rotations prevent the tree from degenerating into a linked list.

If duplicates must be supported, storing a frequency counter in each node is a straightforward approach. Simply placing equal keys consistently on one side can violate that duplicate-placement rule after rotations.

---

## 9. Deletion and Rebalancing

Deletion consists of ordinary BST deletion followed by bottom-up height updates and rebalancing.

Unlike insertion, deletion can decrease subtree height, potentially causing multiple ancestors to become unbalanced.

### 9.1 BST Deletion Cases

| Node type | Deletion strategy |
|---|---|
| Leaf node | Replace it with `None` |
| One child | Replace it with its child |
| Two children | Replace its key with its inorder successor or predecessor, then remove that replacement key from its original position |

The **inorder successor** is the smallest key in the right subtree.

The **inorder predecessor** is the largest key in the left subtree.

Either replacement preserves BST ordering. This implementation uses the inorder successor.

#### Example: Deleting a Node with Two Children

```text
Before deleting 30           After replacing and removing 35

        30                              35
       /  \                            /  \
      20   40                         20   40
          /  \                               \
         35   50                              50
```

The successor key replaces `30`, and the original successor node is removed from the right subtree.

If nodes store associated values in addition to keys, the associated payload must also be transferred or the nodes must be structurally transplanted.

### 9.2 Algorithm

1. Locate the target using BST ordering.
2. Delete the target using the appropriate BST deletion case.
3. Reconnect the modified subtree.
4. While returning through the recursive calls:
   - Update the current node's height.
   - Calculate its balance factor.
   - Perform rotations if necessary.
5. Continue rebalancing toward the root.
6. Update the tree's root.

For a node with two children, structural height changes originate from the removal of the successor or predecessor, not merely from copying its key.

### 9.3 Deletion Rebalancing Cases

Deletion uses the same LL, RR, LR, and RL rotation-selection rules as insertion.

However, the heavy child may have a balance factor of `0`.

#### Example: LL Imbalance with a Balanced Left Child

Delete `40`:

```text
Before deletion       After deletion        After right rotation

       30                   30                      20
      /  \                 /                       /  \
     20   40              20                      10   30
    /  \                 /  \                         /
   10   25              10   25                      25
```

After deletion:

```text
BF(30) = 2
BF(20) = 0
```

A single right rotation restores balance.

This is why the LL condition includes a left-child balance factor of `0`, and the RR condition includes a right-child balance factor of `0`.

### 9.4 Implementation

```python
@staticmethod
def _min_node(node: AVLNode) -> AVLNode:
    while node.left is not None:
        node = node.left

    return node

def delete(self, key: int) -> None:
    self.root = self._delete(self.root, key)

def _delete(
    self,
    node: AVLNode | None,
    key: int
) -> AVLNode | None:

    if node is None:
        return None

    if key < node.key:
        node.left = self._delete(node.left, key)

    elif key > node.key:
        node.right = self._delete(node.right, key)

    else:
        # Zero or one child
        if node.left is None:
            return node.right

        if node.right is None:
            return node.left

        # Two children
        successor = self._min_node(node.right)
        node.key = successor.key

        node.right = self._delete(
            node.right,
            successor.key
        )

    return self._rebalance(node)
```

Returning the existing child directly in the zero-child or one-child cases is valid because that child subtree was already balanced and its internal structure has not changed.

The ancestors are subsequently updated and rebalanced during recursion unwinding.

### 9.5 Why Deletion Can Require Multiple Rotations

After correcting an imbalance caused by deletion, the resulting subtree may remain shorter than it was before deletion.

This height reduction can propagate upward and create another imbalance at a higher ancestor.

Therefore:

- Multiple ancestors may require rotations.
- Rebalancing cannot always stop after the first rotation.
- Worst-case deletion requires `O(log n)` primitive rotations.

An optimized implementation can stop propagating height changes once a subtree's height remains unchanged. The recursive implementation instead processes the entire affected ancestor path for simplicity and correctness.

### 9.6 Important Cases

- **Empty tree:** Deletion has no effect.
- **Missing key:** The tree remains structurally unchanged.
- **Deleting the root:** The root reference may change.
- **Deleting the only node:** The root becomes `None`.
- **Deleting a node with one child:** The child replaces the deleted node.
- **Deleting a node with two children:** The successor or predecessor must also be removed from its original position.
- **Cascading imbalance:** Multiple ancestors may require rebalancing.

---

## 10. Complete Implementation

The following implementation combines the previously explained operations into a reusable AVL Tree.

Implementation conventions:

- Python 3.10 or later.
- Integer keys.
- Unique-key semantics; duplicate insertions are ignored.
- Empty subtree height is `0`.
- Leaf height is `1`.
- Recursive insertion and deletion.
- Iterative search.
- Cached node heights.
- Shared rebalancing logic.
- Inorder traversal for sorted key retrieval.

```python
from __future__ import annotations


class AVLNode:
    def __init__(self, key: int):
        self.key = key
        self.left: AVLNode | None = None
        self.right: AVLNode | None = None
        self.height = 1


class AVLTree:
    def __init__(self):
        self.root: AVLNode | None = None

    # --------------------------------------------------
    # Height and balance factor
    # --------------------------------------------------

    @staticmethod
    def _height(node: AVLNode | None) -> int:
        return node.height if node else 0

    def _update_height(self, node: AVLNode) -> None:
        node.height = 1 + max(
            self._height(node.left),
            self._height(node.right)
        )

    def _balance_factor(
        self,
        node: AVLNode | None
    ) -> int:

        if node is None:
            return 0

        return (
            self._height(node.left)
            - self._height(node.right)
        )

    # --------------------------------------------------
    # Rotations
    # --------------------------------------------------

    def _left_rotate(self, x: AVLNode) -> AVLNode:
        y = x.right
        assert y is not None

        x.right = y.left
        y.left = x

        self._update_height(x)
        self._update_height(y)

        return y

    def _right_rotate(self, y: AVLNode) -> AVLNode:
        x = y.left
        assert x is not None

        y.left = x.right
        x.right = y

        self._update_height(y)
        self._update_height(x)

        return x

    # --------------------------------------------------
    # Rebalancing
    # --------------------------------------------------

    def _rebalance(self, node: AVLNode) -> AVLNode:
        self._update_height(node)

        balance = self._balance_factor(node)

        if balance > 1:
            assert node.left is not None

            # LR case
            if self._balance_factor(node.left) < 0:
                node.left = self._left_rotate(node.left)

            # LL case or second rotation of LR
            return self._right_rotate(node)

        if balance < -1:
            assert node.right is not None

            # RL case
            if self._balance_factor(node.right) > 0:
                node.right = self._right_rotate(node.right)

            # RR case or second rotation of RL
            return self._left_rotate(node)

        return node

    # --------------------------------------------------
    # Search
    # --------------------------------------------------

    def search(self, key: int) -> AVLNode | None:
        current = self.root

        while current is not None:
            if key == current.key:
                return current

            if key < current.key:
                current = current.left
            else:
                current = current.right

        return None

    # --------------------------------------------------
    # Insertion
    # --------------------------------------------------

    def insert(self, key: int) -> None:
        self.root = self._insert(self.root, key)

    def _insert(
        self,
        node: AVLNode | None,
        key: int
    ) -> AVLNode:

        if node is None:
            return AVLNode(key)

        if key < node.key:
            node.left = self._insert(node.left, key)

        elif key > node.key:
            node.right = self._insert(node.right, key)

        else:
            return node

        return self._rebalance(node)

    # --------------------------------------------------
    # Minimum node
    # --------------------------------------------------

    @staticmethod
    def _min_node(node: AVLNode) -> AVLNode:
        while node.left is not None:
            node = node.left

        return node

    # --------------------------------------------------
    # Deletion
    # --------------------------------------------------

    def delete(self, key: int) -> None:
        self.root = self._delete(self.root, key)

    def _delete(
        self,
        node: AVLNode | None,
        key: int
    ) -> AVLNode | None:

        if node is None:
            return None

        if key < node.key:
            node.left = self._delete(node.left, key)

        elif key > node.key:
            node.right = self._delete(node.right, key)

        else:
            if node.left is None:
                return node.right

            if node.right is None:
                return node.left

            successor = self._min_node(node.right)
            node.key = successor.key

            node.right = self._delete(
                node.right,
                successor.key
            )

        return self._rebalance(node)

    # --------------------------------------------------
    # Inorder traversal
    # --------------------------------------------------

    def inorder(self) -> list[int]:
        result: list[int] = []

        def traverse(node: AVLNode | None) -> None:
            if node is None:
                return

            traverse(node.left)
            result.append(node.key)
            traverse(node.right)

        traverse(self.root)

        return result
```

### 10.1 Practical Usage

```python
tree = AVLTree()

for key in [10, 20, 30, 40, 50, 25]:
    tree.insert(key)

print(tree.inorder())
print(tree.root.key)
print(tree.root.height)

print(tree.search(25) is not None)
print(tree.search(100) is not None)

tree.delete(40)
tree.delete(50)

print(tree.inorder())
print(tree.root.key)
```

Output:

```text
[10, 20, 25, 30, 40, 50]
30
3
True
False
[10, 20, 25, 30]
20
```

Tree after insertion:

```text
         30
        /  \
       20   40
      /  \    \
     10   25   50
```

Tree after deleting `40`:

```text
         30
        /  \
       20   50
      /  \
     10   25
```

Tree after deleting `50` and rebalancing:

```text
         20
        /  \
       10   30
           /
          25
```

### 10.2 Validating AVL Tree Correctness

Sorted inorder traversal alone is insufficient to verify an AVL Tree. An unbalanced BST also produces sorted inorder traversal.

A complete structural validation must verify:

- BST ordering across entire subtrees.
- AVL balance property at every node.
- Accuracy of cached node heights.

The following standalone validation function checks all three properties in a single bottom-up traversal:

```python
def is_valid_avl(root: AVLNode | None) -> bool:

    def validate(
        node: AVLNode | None,
        lower: int | None,
        upper: int | None
    ) -> tuple[bool, int]:

        if node is None:
            return True, 0

        if lower is not None and node.key <= lower:
            return False, 0

        if upper is not None and node.key >= upper:
            return False, 0

        left_valid, left_height = validate(
            node.left,
            lower,
            node.key
        )

        right_valid, right_height = validate(
            node.right,
            node.key,
            upper
        )

        actual_height = 1 + max(
            left_height,
            right_height
        )

        valid = (
            left_valid
            and right_valid
            and abs(left_height - right_height) <= 1
            and node.height == actual_height
        )

        return valid, actual_height

    return validate(root, None, None)[0]
```

Validation calculates actual subtree heights independently instead of trusting cached heights.

Complexity:

- Time: `O(n)`
- Auxiliary space: `O(h)`, where `h` is the actual tree height.
- For a valid AVL Tree, auxiliary space is `O(log n)`.

### 10.3 Testing Rotations and Edge Cases

```python
# Test all four insertion imbalance cases
for keys in [
    [30, 20, 10],  # LL
    [10, 20, 30],  # RR
    [30, 10, 20],  # LR
    [10, 30, 20],  # RL
]:
    tree = AVLTree()

    for key in keys:
        tree.insert(key)
        assert is_valid_avl(tree.root)

    assert tree.root is not None
    assert tree.root.key == 20
    assert tree.inorder() == [10, 20, 30]


# Test deletion and duplicate handling
tree = AVLTree()

for key in [30, 20, 40, 10, 25, 35, 50]:
    tree.insert(key)

tree.insert(20)
assert tree.inorder() == [10, 20, 25, 30, 35, 40, 50]

expected = {10, 20, 25, 30, 35, 40, 50}

# Missing key, leaf, one child, two children, root
for key in [999, 10, 20, 30, 25, 35, 40, 50]:
    tree.delete(key)
    expected.discard(key)

    assert is_valid_avl(tree.root)
    assert tree.inorder() == sorted(expected)

assert tree.root is None


# Test sorted insertion and repeated deletion
tree = AVLTree()

for key in range(100):
    tree.insert(key)
    assert is_valid_avl(tree.root)

for key in range(100):
    tree.delete(key)
    assert is_valid_avl(tree.root)

assert tree.root is None
```

The validation function is intended for testing and debugging. Running it after every operation in production would increase the effective operation cost to `O(n)`.

The implementation assumes valid integer keys and does not perform runtime type validation. Type annotations alone do not enforce argument types in Python.

The returned nodes are mutable references. External code should not directly modify their keys, child references, or heights because doing so can violate tree invariants.

---

## 11. Time and Space Complexity

Let:

- `n` be the number of nodes.
- `h` be the tree height.
- `k` be the number of keys returned by a range query.

Since an AVL Tree maintains `h = O(log n)`, operations following a single root-to-leaf path have logarithmic worst-case complexity.

### 11.1 Operation Complexity

| Operation | Best-case time | Worst-case time | Auxiliary space |
|---|---:|---:|---:|
| Get cached height | `O(1)` | `O(1)` | `O(1)` |
| Calculate balance factor | `O(1)` | `O(1)` | `O(1)` |
| Update node height | `O(1)` | `O(1)` | `O(1)` |
| Left rotation | `O(1)` | `O(1)` | `O(1)` |
| Right rotation | `O(1)` | `O(1)` | `O(1)` |
| Double rotation | `O(1)` | `O(1)` | `O(1)` |
| Rebalance one node | `O(1)` | `O(1)` | `O(1)` |
| Search | `O(1)` | `O(log n)` | `O(1)` iterative |
| Insertion | `O(1)` | `O(log n)` | `O(log n)` recursive |
| Deletion | `O(1)` | `O(log n)` | `O(log n)` recursive |
| Find minimum/maximum | `O(1)` | `O(log n)` | `O(1)` iterative |
| Predecessor/successor | `O(1)` | `O(log n)` | `O(1)` iterative |
| Inorder traversal | `O(n)` | `O(n)` | `O(log n)` |
| Range query | `O(1)` | `O(log n + k)` | `O(log n)` recursive |
| Validate tree | `O(n)` | `O(n)` | `O(log n)` for valid trees |

Notes:

- Best-case insertion and deletion include trivial cases such as insertion into an empty tree or deletion of the only node.
- Traversal and range-query auxiliary space exclude returned results, which require `O(n)` and `O(k)` space respectively.
- Range-query complexity assumes BST-based subtree pruning rather than traversing the entire tree.
- Complexity assumes constant-time key comparisons.

### 11.2 Rotation Complexity

| Operation | Maximum primitive rotations |
|---|---:|
| Search | 0 |
| Insertion | 2 |
| Deletion | `O(log n)` |

Although deletion can require multiple rotations, each rotation takes constant time. The total deletion complexity remains `O(log n)`.

### 11.3 Construction Complexity

| Construction method | Time complexity |
|---|---:|
| Insert `n` arbitrary keys individually | `O(n log n)` worst case |
| Insert `n` sorted distinct keys individually | `Θ(n log n)` |
| Build directly from a sorted array of distinct keys | `O(n)` |

Direct construction from a sorted array selects the middle element as the root, recursively constructs both subtrees, and calculates heights bottom-up.

This avoids repeated insertion and rotation costs.

### 11.4 Storage Complexity

An AVL Tree requires `O(n)` total storage.

Each node stores a key, two child references, and balancing metadata.

Compared with an ordinary BST, the additional height field introduces constant extra metadata per node without changing the asymptotic storage complexity.

Recursive insertion and deletion additionally require `O(log n)` call-stack space.

---

## 12. Advantages and Disadvantages

### 12.1 Advantages

- **Guaranteed logarithmic performance:** Search, insertion, and deletion remain `O(log n)` in the worst case.
- **Strict height balance:** Prevents degeneration even with sorted or adversarial insertion orders.
- **Efficient searching:** Relatively short root-to-leaf paths make AVL Trees attractive for lookup-heavy ordered workloads.
- **Sorted traversal:** Keys can be retrieved in ascending order in `O(n)` time.
- **Efficient ordered operations:** Supports minimum, maximum, predecessor, successor, and range queries.
- **Dynamic updates:** Maintains ordering and balance without rebuilding the entire tree after each modification.
- **Deterministic guarantees:** Performance does not depend on randomized priorities or expected input distributions.

### 12.2 Disadvantages

- **Additional metadata:** Every node requires a cached height or balance factor.
- **Implementation complexity:** Rotations, subtree reconnection, and height maintenance introduce additional logic.
- **Update overhead:** Insertion and deletion require ancestor height checks and possible rotations.
- **Deletion rebalancing:** A deletion can trigger rotations at multiple ancestors.
- **Memory locality:** Linked-node representations generally have poorer cache locality than contiguous arrays.
- **No constant-time exact lookup:** Hash tables may provide better average-case performance when ordering is unnecessary.
- **Limited suitability for disk-oriented storage:** Multiway structures such as B-Trees and B+ Trees generally reduce storage-page accesses more effectively.

---

## 13. Applications

AVL Trees are particularly useful when data must remain dynamically sorted while providing predictable worst-case lookup performance.

| Application | Purpose |
|---|---|
| Ordered sets | Maintain unique keys in sorted order |
| Ordered maps | Maintain sorted key-value associations |
| In-memory indexing | Provide predictable lookup and update performance |
| Symbol tables | Maintain searchable identifiers with ordered access |
| Range queries | Retrieve keys within specified lower and upper bounds |
| Predecessor/successor queries | Find the nearest smaller or greater key |
| Memory management | Maintain ordered collections of memory blocks in suitable allocator designs |
| Scheduling systems | Maintain ordered timestamps, deadlines, or event keys |
| Lookup-heavy systems | Support frequent searches with occasional structural updates |
| Augmented search trees | Maintain additional subtree information for specialized queries |
