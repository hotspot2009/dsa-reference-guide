# DSA Reference Guide — Data Structures & Algorithms

A quick-reference guide for software engineers when you're out of practice. Instructions only — no full solutions.

---

## Table of Contents

### Data Structures

- [Array](#array)
- [Singly Linked List](#singly-linked-list)
- [Doubly Linked List](#doubly-linked-list)
- [Stack](#stack)
- [Queue](#queue)
- [Hash Map (Hash Table)](#hash-map-hash-table)
- [Tree](#tree)
  - [Binary Tree](#binary-tree)
  - [Binary Search Tree (BST)](#binary-search-tree-bst)
- [Heap](#heap)
  - [Max Heap](#max-heap)
  - [Min Heap](#min-heap)
- [Graph](#graph)

### Algorithms

- [Sorting Algorithms](#sorting-algorithms)
  - [Bubble Sort](#bubble-sort)
  - [Selection Sort](#selection-sort)
  - [Insertion Sort](#insertion-sort)
  - [Merge Sort](#merge-sort)
  - [Quick Sort](#quick-sort)
  - [Heap Sort](#heap-sort)
- [Searching Algorithms](#searching-algorithms)
  - [Linear Search](#linear-search)
  - [Binary Search](#binary-search)
- [Tree Algorithms](#tree-algorithms)
  - [BFS (Tree)](#breadth-first-search-bfs--tree)
  - [DFS (Tree)](#depth-first-search-dfs--tree)
- [Graph Algorithms](#graph-algorithms)
  - [BFS (Graph)](#bfs-on-graphs)
  - [DFS (Graph)](#dfs-on-graphs)
  - [Dijkstra's Algorithm](#dijkstras-algorithm)
  - [A\* Algorithm](#a-algorithm)
- [Algorithmic Techniques](#algorithmic-techniques)
  - [Recursion](#recursion)

---

# DATA STRUCTURES

---

## Array

### What it is

A fixed-size (or dynamic) collection of elements stored in **contiguous memory**, accessible by index in O(1) time.

---

### Static Array

1. Declare the array with a fixed size and data type.
2. Access elements directly using their index (`arr[i]`).
3. Remember: indices are **zero-based**.
4. Iterating is straightforward — loop from index `0` to `length - 1`.

---

### Dynamic Array (rebuilding a resizable one from scratch)

This is the tricky part. A dynamic array grows by:

1. Starting with an initial capacity (e.g. `4`).
2. Tracking two things separately: **size** (elements currently stored) and **capacity** (total slots allocated).
3. When `size == capacity` on an insert:
   - Allocate a **new array** at double the capacity.
   - **Copy** every existing element over.
   - Replace the old internal array with the new one.
4. Appending then stores the element at index `size` and increments `size`.

> **Snippet — the resize/copy moment:**
>
> ```
> newCapacity = capacity * 2
> newArray = allocate array of size newCapacity
> for i from 0 to size - 1:
>     newArray[i] = oldArray[i]
> internal array = newArray
> capacity = newCapacity
> ```

---

### Common Operations

| Operation             | Steps                                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Access**            | Return `arr[index]`. Validate index bounds first.                                                                         |
| **Insert at end**     | Check/resize if needed, place at `arr[size]`, increment `size`.                                                           |
| **Insert at index**   | Bounds check → shift elements right from the end down to `index` → place new element → increment `size`.                  |
| **Delete at index**   | Shift elements left starting from `index + 1` → decrement `size`. No need to zero the last slot, but it's clean practice. |
| **Search (unsorted)** | Linear scan, compare each element.                                                                                        |
| **Search (sorted)**   | Binary search — mid = (lo + hi) / 2, compare, recurse/iterate on the correct half.                                        |

---

### Things to remember

- Off-by-one errors are the classic trap — double-check your loop bounds.
- When shifting for insert/delete, always shift from the **correct direction** (right-shift goes backward, left-shift goes forward) to avoid overwriting data.
- Binary search: the loop/recursion ends when `lo > hi`, not `lo == hi`.

---

## Singly Linked List

### What it is

A sequence of **nodes**, where each node holds a **value** and a **pointer to the next node**. The list itself only tracks the `head` (and optionally `tail` and `size`).

---

### Node Structure

Each node needs two things:

1. The data/value it stores.
2. A `next` pointer, initialized to `null`.

---

### The List Structure

Keep track of:

- `head` — points to the first node (`null` if empty).
- `tail` _(optional but useful)_ — points to the last node, avoids O(n) append.
- `size` _(optional)_ — lets you return length in O(1).

---

### Common Operations

#### Prepend (insert at head) — O(1)

1. Create a new node.
2. Set `newNode.next = head`.
3. Set `head = newNode`.
4. If list was empty, also set `tail = newNode`.
5. Increment `size`.

---

#### Append (insert at tail) — O(1) with tail pointer

1. Create a new node.
2. If list is empty, set both `head` and `tail` to the new node.
3. Otherwise: `tail.next = newNode`, then `tail = newNode`.
4. Increment `size`.

---

#### Insert at index — O(n)

This is the most error-prone operation. Think carefully about the **node before** the target index.

> **Snippet — traversal to the node just before position `i`:**
>
> ```
> current = head
> for step from 0 to index - 2:   // stop one node early
>     current = current.next
> // current is now the node at index - 1
> newNode.next = current.next
> current.next = newNode
> ```

Edge cases to handle explicitly:

- `index == 0` → use prepend logic.
- `index == size` → use append logic.
- `index > size` → throw an error or return early.

---

#### Delete by value — O(n)

You need a reference to the node **before** the one you're deleting.

1. Handle the case where `head` holds the value: set `head = head.next`.
2. Otherwise, traverse with two pointers: `prev` and `current`.
3. When `current.value == target`: set `prev.next = current.next`.
4. If you deleted the last node, update `tail = prev`.
5. Decrement `size`.

> **Snippet — two-pointer traversal:**
>
> ```
> prev = null
> current = head
> while current != null:
>     if current.value == target:
>         if prev == null: head = current.next   // deleting head
>         else: prev.next = current.next
>         if current.next == null: tail = prev   // deleting tail
>         size--
>         return
>     prev = current
>     current = current.next
> ```

---

#### Delete at index — O(n)

Same idea as delete by value, but traverse by counting steps instead of matching a value.

---

#### Search — O(n)

Walk from `head`, compare each node's value. Return the node (or index) when found, `null` (or `-1`) if you exhaust the list.

---

#### Reverse in-place — O(n)

Classic three-pointer technique. This trips people up after time away.

> **Snippet:**
>
> ```
> prev = null
> current = head
> while current != null:
>     next = current.next    // save next before overwriting
>     current.next = prev    // reverse the pointer
>     prev = current         // advance prev
>     current = next         // advance current
> head = prev                // prev is the new head
> ```

---

### Things to remember

- Always handle the **empty list** case at the top of every method.
- `tail` pointer updates are easy to forget on insert/delete — bugs here are subtle.
- Reversing: the order of the three pointer assignments matters. Save `next` **before** you redirect `current.next`.
- Traversing to index `n` vs index `n-1` — know which one you need before writing the loop.

---

## Doubly Linked List

### What it is

Like a singly linked list, but each node holds **both a `next` and a `prev` pointer**. Traversal works in either direction.

### Node Structure

Each node needs three things:

1. The data/value.
2. A `next` pointer (initially `null`).
3. A `prev` pointer (initially `null`).

### The List Structure

Track: `head`, `tail`, and optionally `size`.

### Common Operations

#### Append (insert at tail) — O(1)

1. Create a new node.
2. If empty, set `head` and `tail` to the new node.
3. Otherwise: `newNode.prev = tail`, `tail.next = newNode`, `tail = newNode`.

#### Prepend (insert at head) — O(1)

1. Create a new node.
2. If empty, set `head` and `tail` to the new node.
3. Otherwise: `newNode.next = head`, `head.prev = newNode`, `head = newNode`.

#### Delete a node — O(1) if you have the node reference

This is where doubly linked lists shine — no need to traverse for `prev`.

> **Snippet — unlinking a node:**
>
> ```
> if node.prev != null: node.prev.next = node.next
> else: head = node.next          // node was the head
>
> if node.next != null: node.next.prev = node.prev
> else: tail = node.prev          // node was the tail
> ```

#### Reverse in-place — O(n)

Swap `next` and `prev` on every node, then swap `head` and `tail`.

> **Snippet:**
>
> ```
> current = head
> while current != null:
>     swap(current.next, current.prev)
>     current = current.prev       // move forward via what used to be next
> swap(head, tail)
> ```

### Things to remember

- Every insert/delete must update **both** `next` and `prev` — forgetting one half is the most common bug.
- Deleting head or tail requires a null-guard before updating the neighbour's pointer.
- Reversing: after swapping pointers, you advance using `current.prev` (since that's now the forward direction).

---

## Stack

### What it is

A **LIFO** (Last In, First Out) structure. Only the top element is accessible. Can be implemented with an array or a linked list.

### Core Operations

| Operation       | Steps                                                           |
| --------------- | --------------------------------------------------------------- |
| **push(value)** | Add to top. Array: append to end. List: prepend to head.        |
| **pop()**       | Remove and return top. Check for underflow (empty stack) first. |
| **peek()**      | Return top without removing. Check for empty first.             |
| **isEmpty()**   | Return `size == 0` or `head == null`.                           |

### Array-backed Stack

- `top` is just the last index (`size - 1`).
- Resize as needed (same pattern as dynamic array).

### Linked-list-backed Stack

- `head` is the top of the stack.
- `push` = prepend, `pop` = remove head.

> **Snippet — pop with underflow guard:**
>
> ```
> if isEmpty(): throw error / return null
> value = top element
> remove top element
> size--
> return value
> ```

### Things to remember

- Always check for empty before `pop` or `peek`.
- With arrays, `pop` just decrements `size` — no need to erase the value, just don't expose it.

---

## Queue

### What it is

A **FIFO** (First In, First Out) structure. Enqueue at the back, dequeue from the front.

### Core Operations

| Operation          | Steps                                                   |
| ------------------ | ------------------------------------------------------- |
| **enqueue(value)** | Add to back/tail.                                       |
| **dequeue()**      | Remove and return from front/head. Check for underflow. |
| **peek()**         | Return front without removing.                          |
| **isEmpty()**      | Return `size == 0`.                                     |

### Linked-list-backed Queue (cleanest)

- `head` = front (dequeue here).
- `tail` = back (enqueue here).
- Enqueue is the same as linked list append.
- Dequeue is remove-head, same as linked list prepend's inverse.

### Array-backed Queue — Circular Buffer

A naive array queue causes O(n) dequeues due to shifting. The fix is a **circular buffer**.

> **Snippet — circular index math:**
>
> ```
> front = 0
> back  = 0
> size  = 0
> capacity = N
>
> enqueue(value):
>     if size == capacity: resize
>     arr[back] = value
>     back = (back + 1) % capacity
>     size++
>
> dequeue():
>     if isEmpty(): error
>     value = arr[front]
>     front = (front + 1) % capacity
>     size--
>     return value
> ```

### Things to remember

- Linked list queue is simpler to implement and usually preferred.
- Circular buffer is worth knowing — the `% capacity` wrapping is the key insight.
- Always guard dequeue against an empty queue.

---

## Hash Map (Hash Table)

### What it is

A key-value store that maps keys to values via a **hash function**. Average O(1) get/set when implemented well.

### Structure

1. An internal array of a fixed initial capacity (commonly `16`).
2. A hash function that converts a key to a bucket index.
3. A collision resolution strategy (chaining is most common).

### Hash Function

1. Take the key, produce an integer hash code.
2. Map it to a valid index: `index = hashCode(key) % capacity`.
3. Handle negative hash codes: `index = ((hashCode % capacity) + capacity) % capacity`.

### Collision Resolution — Chaining

Each bucket holds a **list** of (key, value) pairs. Multiple keys can hash to the same bucket.

> **Snippet — get and set:**
>
> ```
> set(key, value):
>     index = hash(key) % capacity
>     for each pair in bucket[index]:
>         if pair.key == key:
>             pair.value = value   // update existing
>             return
>     bucket[index].append((key, value))  // insert new
>     size++
>     if loadFactor() > 0.75: resize()
>
> get(key):
>     index = hash(key) % capacity
>     for each pair in bucket[index]:
>         if pair.key == key: return pair.value
>     return null
> ```

### Resizing

When `size / capacity > 0.75` (load factor threshold):

1. Double the capacity.
2. Create a new array of that size.
3. **Re-hash every existing key** into the new array — you cannot just copy buckets.

### Delete

1. Find the bucket via `hash(key) % capacity`.
2. Scan the chain for the matching key.
3. Remove it from the list, decrement `size`.

### Things to remember

- Re-hashing on resize is mandatory — indices change when capacity changes.
- Two keys can be equal and must hash to the same bucket; your equality check in the chain scan must be value equality, not reference equality.
- Load factor of `0.75` is the standard threshold before resizing.

---

## Tree

### What it is

A hierarchical structure with a **root** node and child nodes. No cycles. Each node has at most one parent.

### Terminology

- **Root** — top node, no parent.
- **Leaf** — node with no children.
- **Height** — longest path from root to a leaf.
- **Depth** — distance from root to a given node.
- **Subtree** — a node and all its descendants.

---

### Binary Tree

Every node has **at most two children**: `left` and `right`.

#### Node Structure

1. Value.
2. `left` pointer (null if no left child).
3. `right` pointer (null if no right child).

#### Tree Traversals

All three visit every node exactly once; they differ only in when the current node is processed relative to its children.

> **Snippet — recursive traversal template:**
>
> ```
> inorder(node):           // left → node → right  (sorted order for BST)
>     if node == null: return
>     inorder(node.left)
>     visit(node)
>     inorder(node.right)
>
> preorder(node):          // node → left → right  (useful for copying)
>     if node == null: return
>     visit(node)
>     preorder(node.left)
>     preorder(node.right)
>
> postorder(node):         // left → right → node  (useful for deletion)
>     if node == null: return
>     postorder(node.left)
>     postorder(node.right)
>     visit(node)
> ```

#### Things to remember

- Every recursive tree function starts with a null-check base case.
- Height of a node = `1 + max(height(left), height(right))`.

---

### Binary Search Tree (BST)

A binary tree with one rule: **left child < node < right child** for every node.

#### Insert — O(h)

1. If tree is empty, new node becomes root.
2. Traverse: if value < current, go left; if value > current, go right.
3. Insert when you hit a null slot.

> **Snippet — recursive insert:**
>
> ```
> insert(node, value):
>     if node == null: return new Node(value)
>     if value < node.value:  node.left  = insert(node.left,  value)
>     if value > node.value:  node.right = insert(node.right, value)
>     return node
> ```

#### Search — O(h)

Same traversal logic as insert — go left if smaller, right if larger, return true when found, false when null.

#### Delete — O(h)

Three cases, in order of difficulty:

1. **Node is a leaf** → just remove it (return null).
2. **Node has one child** → replace node with its only child.
3. **Node has two children** → find the **in-order successor** (smallest value in right subtree), copy its value into the current node, then delete the successor from the right subtree.

> **Snippet — finding in-order successor:**
>
> ```
> findMin(node):
>     while node.left != null:
>         node = node.left
>     return node
> ```

#### Things to remember

- Height `h` is O(log n) for a balanced BST, O(n) worst-case (sorted input = skewed tree).
- Deletion case 3 is the tricky one — don't actually swap nodes, just copy the value.
- In-order traversal of a BST always yields a sorted sequence.

---

## Heap

### What it is

A **complete binary tree** stored as an array, where every parent satisfies the heap property relative to its children. "Complete" means all levels are filled except possibly the last, which fills left to right.

### Array Representation (no pointers needed)

For a node at index `i`:

- Left child: `2i + 1`
- Right child: `2i + 2`
- Parent: `floor((i - 1) / 2)`

> **This index math is the foundation of every heap operation — memorise it.**

---

### Max Heap

**Every parent ≥ its children.** The maximum value is always at index `0`.

#### Insert — O(log n)

1. Append the new value to the end of the array.
2. **Sift up**: compare with parent, swap if larger, repeat until the heap property holds.

> **Snippet — sift up:**
>
> ```
> i = last index
> while i > 0:
>     parent = floor((i - 1) / 2)
>     if arr[i] > arr[parent]:
>         swap(arr[i], arr[parent])
>         i = parent
>     else: break
> ```

#### Remove Max (Extract) — O(log n)

1. Save `arr[0]` (the max).
2. Move last element to index `0`, shrink size.
3. **Sift down**: compare with both children, swap with the **larger** child if it's greater, repeat.

> **Snippet — sift down:**
>
> ```
> i = 0
> while true:
>     left  = 2i + 1
>     right = 2i + 2
>     largest = i
>     if left < size and arr[left] > arr[largest]:   largest = left
>     if right < size and arr[right] > arr[largest]: largest = right
>     if largest == i: break
>     swap(arr[i], arr[largest])
>     i = largest
> ```

#### Build Heap from Array — O(n)

Don't insert one by one. Start from the last non-leaf node (`floor(n/2) - 1`) and sift down each node backwards to index `0`.

---

### Min Heap

**Every parent ≤ its children.** The minimum value is always at index `0`.

The logic is identical to Max Heap — flip every `>` comparison to `<`, and swap with the **smaller** child during sift down.

---

### Things to remember

- Sift up on insert, sift down on extract.
- Sift down: always swap with the more extreme child (larger for max, smaller for min), not just any child that violates the property.
- Build heap is O(n), not O(n log n) — the math works out because most nodes are near the bottom.

---

## Graph

### What it is

A set of **nodes (vertices)** connected by **edges**. Can be directed or undirected, weighted or unweighted.

### Representations

#### Adjacency List (most common)

A map/array where each key is a node and the value is a list of its neighbours.

```
{ A: [B, C], B: [A, D], C: [A], D: [B] }
```

- Space: O(V + E). Efficient for sparse graphs.

#### Adjacency Matrix

A 2D array where `matrix[i][j] = 1` (or weight) if an edge exists between `i` and `j`.

- Space: O(V²). Better for dense graphs or frequent edge-existence checks.

### Adding Nodes and Edges

- **Add node**: add key to the map with an empty list.
- **Add edge (undirected)**: append B to A's list AND A to B's list.
- **Add edge (directed)**: append B to A's list only.

### Things to remember

- Graphs can have **cycles** — always track visited nodes in traversals.
- A tree is a special case of a graph (connected, acyclic, undirected).
- Disconnected graphs require running traversal from every unvisited node, not just one start node.

---

# ALGORITHMS

---

## Sorting Algorithms

---

### Bubble Sort

**Complexity:** O(n²) time / O(1) space

1. Loop through the array repeatedly.
2. On each pass, compare adjacent pairs — swap if left > right.
3. After each pass, the largest unsorted element has "bubbled" to its final position.
4. Repeat for `n - 1` passes (or until a pass makes no swaps — early exit optimisation).

> **Snippet — optimised with early exit:**
>
> ```
> for i from 0 to n - 1:
>     swapped = false
>     for j from 0 to n - i - 2:
>         if arr[j] > arr[j+1]:
>             swap(arr[j], arr[j+1])
>             swapped = true
>     if not swapped: break
> ```

---

### Selection Sort

**Complexity:** O(n²) time / O(1) space

1. Divide the array conceptually into sorted (left) and unsorted (right).
2. Find the **minimum** in the unsorted portion.
3. Swap it into the first unsorted position.
4. Advance the boundary by one and repeat.

---

### Insertion Sort

**Complexity:** O(n²) worst / O(n) best (nearly sorted) / O(1) space

1. Treat the first element as sorted.
2. For each subsequent element, store it as `key`.
3. Shift all sorted elements that are greater than `key` one position right.
4. Insert `key` into the gap that opens up.

> **Snippet — the inner shift loop:**
>
> ```
> for i from 1 to n - 1:
>     key = arr[i]
>     j = i - 1
>     while j >= 0 and arr[j] > key:
>         arr[j + 1] = arr[j]
>         j--
>     arr[j + 1] = key
> ```

---

### Merge Sort

**Complexity:** O(n log n) time / O(n) space

Divide and conquer. Split the array in half, sort each half recursively, then merge.

1. Base case: array of length 0 or 1 is already sorted.
2. Find `mid = floor(length / 2)`, split into left and right halves.
3. Recursively sort left, recursively sort right.
4. Merge the two sorted halves back together.

> **Snippet — the merge step (the part people forget):**
>
> ```
> merge(left, right):
>     result = []
>     i = 0, j = 0
>     while i < left.length and j < right.length:
>         if left[i] <= right[j]:
>             result.append(left[i]);  i++
>         else:
>             result.append(right[j]); j++
>     append remaining left[i:] to result
>     append remaining right[j:] to result
>     return result
> ```

---

### Quick Sort

**Complexity:** O(n log n) average / O(n²) worst / O(log n) space (call stack)

Divide and conquer. Pick a **pivot**, partition the array around it, recurse on each side.

1. Base case: array of length 0 or 1.
2. Choose a pivot (last element is simplest; random is safer).
3. Partition: rearrange so everything less than pivot is left, everything greater is right.
4. Recursively sort the left and right partitions.

> **Snippet — Lomuto partition scheme:**
>
> ```
> partition(arr, low, high):
>     pivot = arr[high]
>     i = low - 1              // i tracks the boundary of the "less than" region
>     for j from low to high - 1:
>         if arr[j] <= pivot:
>             i++
>             swap(arr[i], arr[j])
>     swap(arr[i + 1], arr[high])  // place pivot in correct spot
>     return i + 1             // return pivot's final index
>
> quicksort(arr, low, high):
>     if low < high:
>         p = partition(arr, low, high)
>         quicksort(arr, low, p - 1)
>         quicksort(arr, p + 1, high)
> ```

### Things to remember

- The `i + 1` swap at the end of partition is what places the pivot correctly.
- Worst case (already sorted + last-element pivot) can be avoided with random pivot selection.

---

### Heap Sort

**Complexity:** O(n log n) time / O(1) space

Uses a max heap built in-place within the array.

1. **Build a max heap** from the entire array (sift down from `n/2 - 1` to `0`).
2. Repeatedly:
   a. Swap `arr[0]` (the max) with `arr[end]`.
   b. Reduce heap size by 1 (the swapped element is now sorted at the end).
   c. Sift down `arr[0]` to restore the heap property.

> The sift-down logic is identical to max heap's extract — use the same index math (`2i+1`, `2i+2`).

---

## Searching Algorithms

---

### Linear Search

**Complexity:** O(n) time / O(1) space

Walk through every element from start to end, return the index when found, `-1` if not.
Works on any array, sorted or not.

---

### Binary Search

**Complexity:** O(log n) time / O(1) space — **requires a sorted array**

1. Set `lo = 0`, `hi = length - 1`.
2. While `lo <= hi`:
   - `mid = floor((lo + hi) / 2)`.
   - If `arr[mid] == target`: return `mid`.
   - If `arr[mid] < target`: `lo = mid + 1`.
   - If `arr[mid] > target`: `hi = mid - 1`.
3. Return `-1` (not found).

> **Things to remember:**
>
> - Loop condition is `lo <= hi`, not `lo < hi` — you need to check when they converge.
> - Avoid integer overflow on mid: prefer `lo + floor((hi - lo) / 2)` over `(lo + hi) / 2` in languages with fixed-size integers.
> - Know both iterative (above) and recursive versions.

---

## Tree Algorithms

---

### Breadth-First Search (BFS) — Tree

**Complexity:** O(n) time / O(n) space

Visits nodes **level by level** using a queue.

1. Enqueue the root.
2. While the queue is not empty:
   - Dequeue the front node.
   - Process/visit it.
   - Enqueue its left child (if exists).
   - Enqueue its right child (if exists).

> **Snippet:**
>
> ```
> queue = [root]
> while queue is not empty:
>     node = queue.dequeue()
>     visit(node)
>     if node.left:  queue.enqueue(node.left)
>     if node.right: queue.enqueue(node.right)
> ```

---

### Depth-First Search (DFS) — Tree

**Complexity:** O(n) time / O(h) space (h = height)

Three orderings — see [Binary Tree traversals](#binary-tree) above for snippets. They are all DFS: in-order, pre-order, and post-order.

**Iterative DFS** (using an explicit stack instead of recursion):

> **Snippet — iterative pre-order:**
>
> ```
> stack = [root]
> while stack is not empty:
>     node = stack.pop()
>     visit(node)
>     if node.right: stack.push(node.right)  // push right first
>     if node.left:  stack.push(node.left)   // so left is processed first
> ```

---

## Graph Algorithms

---

### BFS on Graphs

**Complexity:** O(V + E) time / O(V) space

Same queue-based approach as tree BFS, but graphs can have cycles — use a **visited set**.

> **Snippet:**
>
> ```
> visited = set containing start
> queue = [start]
> while queue is not empty:
>     node = queue.dequeue()
>     visit(node)
>     for each neighbour of node:
>         if neighbour not in visited:
>             visited.add(neighbour)
>             queue.enqueue(neighbour)
> ```

Use when: finding **shortest path in an unweighted graph**, level-order exploration, or checking if a path exists.

---

### DFS on Graphs

**Complexity:** O(V + E) time / O(V) space

Stack-based (or recursive), with a **visited set**.

> **Snippet — recursive:**
>
> ```
> visited = empty set
>
> dfs(node):
>     visited.add(node)
>     visit(node)
>     for each neighbour of node:
>         if neighbour not in visited:
>             dfs(neighbour)
> ```

Use when: detecting cycles, topological sort, finding connected components, maze solving.

### Things to remember (BFS vs DFS on graphs)

- Both need a visited set — without it you'll loop forever on a cycle.
- BFS guarantees **shortest path** (unweighted). DFS does not.
- For disconnected graphs, loop over all nodes and call the traversal on any unvisited one.

---

### Dijkstra's Algorithm

**Complexity:** O((V + E) log V) with a min-heap / O(V²) with a simple array

Finds the **shortest path from one source node to all other nodes** in a weighted graph with **non-negative edge weights**.

1. Initialise a `distances` map: source = `0`, all others = `Infinity`.
2. Use a **min-heap (priority queue)** of `(distance, node)` pairs, seeded with `(0, source)`.
3. Track a `visited` set.
4. While heap is not empty:
   - Pop the node with the smallest distance.
   - If already visited, skip.
   - Mark as visited.
   - For each neighbour: compute `newDist = distances[current] + edgeWeight`.
   - If `newDist < distances[neighbour]`: update `distances[neighbour]`, push `(newDist, neighbour)` to the heap.
5. Return `distances`.

> **Snippet — core relaxation step:**
>
> ```
> for each (neighbour, weight) in graph[current]:
>     newDist = distances[current] + weight
>     if newDist < distances[neighbour]:
>         distances[neighbour] = newDist
>         heap.push((newDist, neighbour))
> ```

### Things to remember

- Does **not** work with negative edge weights — use Bellman-Ford instead.
- The "relaxation" step is the heart of the algorithm.
- You can reconstruct the path by tracking a `previous` map alongside `distances`.

---

### A\* Algorithm

**Complexity:** O((V + E) log V) — often faster in practice than Dijkstra due to heuristic pruning

Finds the **shortest path between a specific source and target**. It extends Dijkstra by adding a **heuristic function `h(node)`** that estimates the cost from a node to the target.

#### Key Concepts

- `g(node)` — actual cost from source to this node (same as Dijkstra's `distances`).
- `h(node)` — **heuristic**: estimated cost from this node to target. Must be **admissible** (never overestimates).
- `f(node) = g(node) + h(node)` — the priority used in the heap.

Common heuristics:

- Grid/map: **Manhattan distance** (`|x1-x2| + |y1-y2|`) or **Euclidean distance**.
- Must be 0 for the target node.

#### Steps

1. Initialise `g(source) = 0`, `g(all others) = Infinity`.
2. Min-heap of `(f, node)`, seeded with `(h(source), source)`.
3. Track a `visited` set and a `previous` map.
4. While heap is not empty:
   - Pop the node with smallest `f`.
   - If it's the **target**: reconstruct path via `previous` and return.
   - If already visited, skip.
   - Mark visited.
   - For each neighbour: compute `newG = g[current] + edgeWeight`.
   - If `newG < g[neighbour]`: update `g[neighbour]`, set `previous[neighbour] = current`, push `(newG + h(neighbour), neighbour)`.

> **Snippet — priority comparison:**
>
> ```
> f(node) = g[node] + h(node)
> heap.push((f(neighbour), neighbour))
> ```

### Things to remember

- If `h(node) = 0` always, A\* degenerates into Dijkstra.
- The heuristic must be **admissible** — if it overestimates, the path found may not be optimal.
- A\* only searches toward the target, making it much faster than Dijkstra on large grids.
- Path reconstruction: follow `previous` map from target back to source, then reverse.

---

## Algorithmic Techniques

---

### Recursion

### What it is

A function that **calls itself** to solve a smaller version of the same problem. Every recursive solution can also be written iteratively (with an explicit stack).

### The Two Non-Negotiable Parts

1. **Base case** — the condition that stops the recursion. Without it, you get infinite recursion / stack overflow.
2. **Recursive case** — the call that moves toward the base case.

> **Snippet — structure of every recursive function:**
>
> ```
> function solve(input):
>     if base_case(input):     // 1. define when to stop
>         return base_result
>
>     smaller = reduce(input)  // 2. make the problem smaller
>     result = solve(smaller)  // 3. recurse
>     return build(result)     // 4. combine/return
> ```

### Common Patterns

#### Linear Recursion

One recursive call per invocation. Classic example: factorial, linked list traversal.

- Base case: `n == 0` or `n == 1`.
- Recursive case: `f(n) = n * f(n-1)`.

#### Binary Recursion

Two recursive calls per invocation. Classic example: merge sort, binary tree traversal.

- Each call handles roughly half the input.

#### Tail Recursion

The recursive call is the **last thing** that happens — no work after it returns. Can be optimised by compilers into iteration (tail call optimisation).

> **Snippet — tail vs non-tail factorial:**
>
> ```
> // Non-tail: multiplication happens AFTER the recursive call returns
> factorial(n):
>     if n == 0: return 1
>     return n * factorial(n - 1)   // work left to do after return
>
> // Tail: accumulator carries the state forward
> factorial(n, acc = 1):
>     if n == 0: return acc
>     return factorial(n - 1, n * acc)  // nothing left to do after return
> ```

#### Divide and Conquer

Split the problem into independent subproblems, solve each, combine.

- **Split**: divide input into halves (or other fractions).
- **Recurse**: solve each independently.
- **Combine**: merge the results.
- Examples: merge sort, quick sort, binary search.

### Recursion vs Iteration trade-offs

|             | Recursion                              | Iteration               |
| ----------- | -------------------------------------- | ----------------------- |
| Readability | Often cleaner for tree/graph problems  | Better for simple loops |
| Stack usage | O(depth) call stack — risk of overflow | O(1) if using loop      |
| Performance | Overhead per call                      | Generally faster        |

### Things to remember

- Always write the base case **first**, before thinking about the recursive case.
- Trust the recursion — assume the recursive call returns the correct answer for the smaller input and build from there.
- Draw the call tree for small inputs when you're confused.
- Memoisation (caching results) converts naive recursion with overlapping subproblems from exponential to polynomial time (dynamic programming).

---

_Good luck — you've got this._
