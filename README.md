# 🎯 DSA MCQ Practice Bank — Part 1: Theory & Numerical (150 MCQs)

> **Exam-pattern MCQs for Rajasthan Senior Computer Instructor exam**
> Detailed solutions for every question
> Difficulty: Easy → Medium → Hard

---

# 📚 SECTION A: COMPLEXITY & ASYMPTOTIC NOTATION (Q1-25)

---

**Q1.** What is the time complexity of accessing an element in an array by index?
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(n²)

**Ans: A** — Arrays support random access via index in constant time.

---

**Q2.** What is the worst-case time complexity of binary search?
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(n log n)

**Ans: B** — Each step halves the search space.

---

**Q3.** Which of these grows the fastest as n → ∞?
(A) n²  (B) 2ⁿ  (C) n log n  (D) n³

**Ans: B** — Exponential beats any polynomial.

---

**Q4.** Time complexity of T(n) = T(n/2) + 1 is:
(A) O(n)  (B) O(log n)  (C) O(n log n)  (D) O(1)

**Ans: B** — Classic binary search recurrence.

---

**Q5.** Master Theorem applied to T(n) = 8T(n/2) + n² gives:
(A) O(n²)  (B) O(n² log n)  (C) O(n³)  (D) O(n³ log n)

**Ans: C** — a=8, b=2, log₂(8)=3. f(n)=n² < n³, so Case 1: T(n) = O(n³).

---

**Q6.** For f(n) = 2n² + 3n, which is FALSE?
(A) f(n) = O(n²)  (B) f(n) = Ω(n²)  (C) f(n) = Θ(n²)  (D) f(n) = O(n)

**Ans: D** — f(n) is quadratic, cannot be O(n).

---

**Q7.** Which has best asymptotic time complexity?
(A) O(n!)  (B) O(2ⁿ)  (C) O(n³)  (D) O(n^100)

**Ans: D** — Polynomial always beats exponential/factorial.

---

**Q8.** Big Theta (Θ) notation represents:
(A) Upper bound  (B) Lower bound  (C) Tight bound  (D) None

**Ans: C** — Θ = both upper AND lower bound.

---

**Q9.** What is the time complexity of finding maximum in an unsorted array?
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(n log n)

**Ans: C** — Must check all n elements.

---

**Q10.** For f(n) = n log n and g(n) = n², which is true?
(A) f(n) = O(g(n))  (B) g(n) = O(f(n))  (C) f(n) = Θ(g(n))  (D) None

**Ans: A** — n log n grows slower than n², so f = O(g).

---

**Q11.** Space complexity of recursive Fibonacci is:
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(2ⁿ)

**Ans: C** — Recursion depth is n, stack uses O(n).

---

**Q12.** Time complexity of inserting at the beginning of an array:
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(n²)

**Ans: C** — Need to shift all elements right.

---

**Q13.** Time complexity of T(n) = 2T(n-1) + 1 is:
(A) O(n)  (B) O(n²)  (C) O(2ⁿ)  (D) O(log n)

**Ans: C** — Exponential due to branching factor 2 per call.

---

**Q14.** Which is the TIGHTEST upper bound for f(n) = 3n + 2n log n?
(A) O(n²)  (B) O(n log n)  (C) O(n)  (D) O(n³)

**Ans: B** — n log n is the dominant term; tightest = smallest valid bound.

---

**Q15.** If algorithm A is O(n) and algorithm B is O(n²), then for large n:
(A) A is always faster  (B) B is always faster  (C) Depends on input  (D) Same

**Ans: A** — For sufficiently large n, linear beats quadratic.

---

**Q16.** Complexity of computing n! iteratively:
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(n²)

**Ans: C** — Multiply n times.

---

**Q17.** What is little-o (o) notation?
(A) Tight bound  (B) Strictly upper bound  (C) Strictly lower bound  (D) Equal bound

**Ans: B** — f(n) = o(g(n)) means f grows STRICTLY slower.

---

**Q18.** Recurrence T(n) = T(n/3) + T(2n/3) + n gives:
(A) O(n)  (B) O(n log n)  (C) O(n²)  (D) O(log n)

**Ans: B** — Similar to merge sort variant.

---

**Q19.** Best case of bubble sort with early termination:
(A) O(1)  (B) O(n)  (C) O(n²)  (D) O(n log n)

**Ans: B** — Already sorted needs one pass.

---

**Q20.** Average case complexity of quicksort:
(A) O(n)  (B) O(n log n)  (C) O(n²)  (D) O(log n)

**Ans: B** — Random pivot gives balanced partitions on average.

---

**Q21.** For f(n) = log(n!), the complexity is:
(A) O(log n)  (B) O(n)  (C) O(n log n)  (D) O(n²)

**Ans: C** — Stirling's approximation: log(n!) ≈ n log n.

---

**Q22.** What is the result of T(n) = T(√n) + 1?
(A) O(n)  (B) O(log n)  (C) O(log log n)  (D) O(1)

**Ans: C** — Square root recurrence gives log log n.

---

**Q23.** Worst-case complexity of building a heap from n elements:
(A) O(n)  (B) O(n log n)  (C) O(log n)  (D) O(n²)

**Ans: A** — Heap construction is O(n), surprisingly linear!

---

**Q24.** Which sorting algorithm is NOT comparison-based?
(A) Quick Sort  (B) Merge Sort  (C) Counting Sort  (D) Heap Sort

**Ans: C** — Counting sort uses key as index, no comparisons.

---

**Q25.** A polynomial algorithm is one whose complexity is:
(A) O(n)  (B) O(n^k) for some constant k  (C) O(2ⁿ)  (D) O(log n)

**Ans: B** — Polynomial means n raised to any constant power.

---

# 📚 SECTION B: ARRAYS & STRINGS (Q26-50)

---

**Q26.** Address of A[5] in 1D array, base=1000, element size=4 bytes:
(A) 1020  (B) 1024  (C) 1016  (D) 1005

**Ans: A** — 1000 + 5×4 = 1020.

---

**Q27.** For array A[10..50], base=100, size=2 bytes, address of A[25]:
(A) 130  (B) 150  (C) 100  (D) 200

**Ans: A** — 100 + (25-10)×2 = 130.

---

**Q28.** 2D array A[5][4], row-major, base=1000, size=2. Address of A[2][3]:
(A) 1022  (B) 1024  (C) 1018  (D) 1044

**Ans: A** — 1000 + (2×4 + 3)×2 = 1000 + 22 = 1022.

---

**Q29.** 2D array A[5][4], column-major, base=1000, size=2. Address of A[2][3]:
(A) 1024  (B) 1034  (C) 1014  (D) 1022

**Ans: B** — 1000 + (3×5 + 2)×2 = 1000 + 34 = 1034.

---

**Q30.** Length of array A[5..20] is:
(A) 15  (B) 16  (C) 14  (D) 20

**Ans: B** — UB - LB + 1 = 20 - 5 + 1 = 16.

---

**Q31.** Time complexity to reverse an array of n elements:
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(n²)

**Ans: C** — Swap n/2 pairs = O(n).

---

**Q32.** Searching for element in sorted array using linear search:
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(n²)

**Ans: C** — Linear search ignores sorted property = O(n).

---

**Q33.** A sparse matrix is one in which:
(A) Most elements are zero  (B) All elements are zero  (C) No zeros  (D) Diagonal is zero

**Ans: A** — Sparse means most elements are zero.

---

**Q34.** Pattern matching algorithm with O(n+m) complexity:
(A) Naive  (B) KMP  (C) Quadratic search  (D) Linear search

**Ans: B** — Knuth-Morris-Pratt uses failure function.

---

**Q35.** String length operation on a C-style string is:
(A) O(1)  (B) O(log n)  (C) O(n)  (D) Constant

**Ans: C** — Must scan until null terminator.

---

**Q36.** Number of comparisons in worst case linear search:
(A) 1  (B) n/2  (C) n  (D) log n

**Ans: C** — Worst case checks all n elements.

---

**Q37.** A 3D array A[5][4][3], how many total elements?
(A) 12  (B) 60  (C) 15  (D) 20

**Ans: B** — 5 × 4 × 3 = 60.

---

**Q38.** Address of element A[3][2] in row-major 2D array A[5][6], base=2000, size=4:
(A) 2080  (B) 2096  (C) 2076  (D) 2100

**Ans: A** — 2000 + (3×6 + 2)×4 = 2000 + 80 = 2080.

---

**Q39.** Boyer-Moore string matching algorithm has best case complexity:
(A) O(n)  (B) O(n/m)  (C) O(nm)  (D) O(m)

**Ans: B** — Skips m characters at a time in best case.

---

**Q40.** Triplet representation of sparse matrix stores:
(A) Only zeros  (B) Only non-zeros with row, col  (C) All elements  (D) Diagonal only

**Ans: B** — (row, col, value) for each non-zero.

---

**Q41.** Time complexity to concatenate two strings of lengths n and m:
(A) O(1)  (B) O(n)  (C) O(n+m)  (D) O(n×m)

**Ans: C** — Copy both strings = O(n+m).

---

**Q42.** Total elements in array A[-3..3]:
(A) 6  (B) 7  (C) 3  (D) 8

**Ans: B** — 3 - (-3) + 1 = 7.

---

**Q43.** Searching in unsorted vs sorted array (linear search):
(A) Faster in sorted  (B) Same  (C) Faster in unsorted  (D) Cannot apply

**Ans: B** — Linear search ignores order.

---

**Q44.** Rabin-Karp algorithm uses:
(A) Failure function  (B) Hashing  (C) Trie  (D) Suffix array

**Ans: B** — Rolling hash for pattern matching.

---

**Q45.** In a row-major 2D array A[m][n], element A[i][j] is at offset:
(A) i×n + j  (B) i + j×m  (C) i×m + j  (D) j×n + i

**Ans: A** — Row-major: row index × columns + column.

---

**Q46.** Inserting an element at index k in array of size n requires shifting:
(A) k elements  (B) n-k elements  (C) n elements  (D) 1 element

**Ans: B** — Elements from k to n-1 shift right.

---

**Q47.** Deleting first element from array of n elements is O(?):
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(n²)

**Ans: C** — Shift n-1 elements left.

---

**Q48.** Storage required for sparse matrix with k non-zero elements:
(A) O(n)  (B) O(k)  (C) O(n²)  (D) O(nk)

**Ans: B** — Only store non-zeros.

---

**Q49.** Which is NOT a string matching algorithm?
(A) KMP  (B) Rabin-Karp  (C) Boyer-Moore  (D) Dijkstra

**Ans: D** — Dijkstra is for shortest paths in graphs.

---

**Q50.** Time complexity of finding length of unknown C-string:
(A) O(1)  (B) O(log n)  (C) O(n)  (D) Cannot determine

**Ans: C** — Scan until null terminator.

---

# 📚 SECTION C: STACKS & QUEUES (Q51-80)

---

**Q51.** Stack follows which principle?
(A) FIFO  (B) LIFO  (C) FILO  (D) B and C

**Ans: D** — LIFO = First In Last Out = LIFO/FILO (same thing).

---

**Q52.** Operation to add element to stack:
(A) Insert  (B) Add  (C) Push  (D) Enqueue

**Ans: C** — Push adds to stack top.

---

**Q53.** Stack of size 10, top initialized to -1. Max value of top without overflow:
(A) 8  (B) 9  (C) 10  (D) 11

**Ans: B** — Indices 0-9, max top = 9.

---

**Q54.** If stack is empty, top equals:
(A) 0  (B) -1  (C) 1  (D) SIZE-1

**Ans: B** — Convention: top = -1 means empty.

---

**Q55.** Time complexity of push/pop operations:
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(n log n)

**Ans: A** — Constant time operations.

---

**Q56.** Stack is used in:
(A) Recursion  (B) Function call management  (C) Undo operations  (D) All of these

**Ans: D** — All are stack applications.

---

**Q57.** Postfix of A+B*C is:
(A) AB+C*  (B) ABC*+  (C) A+B*C  (D) +A*BC

**Ans: B** — * has higher precedence than +.

---

**Q58.** Prefix of A+B*C is:
(A) +A*BC  (B) *A+BC  (C) +AB*C  (D) ABC*+

**Ans: A** — + applies to A and (*BC).

---

**Q59.** Evaluate postfix: 2 3 + 4 *
(A) 14  (B) 20  (C) 24  (D) 9

**Ans: B** — 2+3=5, 5*4=20.

---

**Q60.** Evaluate prefix: * + 2 3 4
(A) 14  (B) 20  (C) 11  (D) 24

**Ans: B** — Right to left: +(2,3)=5, *(5,4)=20.

---

**Q61.** Convert (A+B)*C to postfix:
(A) AB+C*  (B) ABC+*  (C) ABC*+  (D) AB*+C

**Ans: A** — A B + then result × C.

---

**Q62.** During infix to postfix, when do we pop from stack?
(A) Operand encountered  (B) Higher/equal precedence operator  (C) Open bracket  (D) Always

**Ans: B** — Pop operators of higher or equal precedence.

---

**Q63.** Stack-based DFS uses how much extra space?
(A) O(1)  (B) O(log n)  (C) O(V)  (D) O(V²)

**Ans: C** — Stack holds at most V vertices.

---

**Q64.** Queue follows which principle?
(A) LIFO  (B) FIFO  (C) Priority  (D) Random

**Ans: B** — First In First Out.

---

**Q65.** Adding element to queue is called:
(A) Push  (B) Enqueue  (C) Insert  (D) Append

**Ans: B** — Enqueue adds to rear.

---

**Q66.** In circular queue of size 5, if front=2 and rear=2, queue is:
(A) Empty  (B) Full  (C) Has 1 element  (D) Depends

**Ans: D** — Depends on implementation (could be empty or full).

---

**Q67.** Condition for full circular queue:
(A) front == rear  (B) (rear+1) % SIZE == front  (C) rear == SIZE-1  (D) front == 0

**Ans: B** — Standard circular queue full condition.

---

**Q68.** Priority queue is best implemented using:
(A) Array  (B) Linked List  (C) Heap  (D) Stack

**Ans: C** — Heap gives O(log n) for both insert and extract.

---

**Q69.** Deque allows:
(A) Insert at both ends  (B) Delete at both ends  (C) Both  (D) Only insert at one end

**Ans: C** — Double-ended queue.

---

**Q70.** BFS uses which data structure?
(A) Stack  (B) Queue  (C) Heap  (D) Tree

**Ans: B** — Queue for level-order exploration.

---

**Q71.** Convert infix (A-B)/(C*D-E) to postfix:
(A) AB-CD*E-/  (B) AB-CDE*-/  (C) AB-CDE-*/  (D) ABCD*-E-/

**Ans: A** — (A-B) → AB-, (C*D-E) → CD*E-, then divide.

---

**Q72.** Maximum stack overflow occurs when:
(A) Top = -1  (B) Top = SIZE-1 and push attempted  (C) Top = 0  (D) Stack empty

**Ans: B** — Pushing to full stack.

---

**Q73.** Stack underflow occurs when:
(A) Pop on empty  (B) Push on full  (C) Peek on full  (D) Push on empty

**Ans: A** — Cannot pop from empty stack.

---

**Q74.** In queue, deletion happens at:
(A) Rear  (B) Front  (C) Middle  (D) Any position

**Ans: B** — Front pointer moves on dequeue.

---

**Q75.** Number of stacks needed to implement a queue:
(A) 1  (B) 2  (C) 3  (D) 4

**Ans: B** — Standard two-stack queue.

---

**Q76.** Postfix expression evaluation requires:
(A) Two stacks  (B) One stack  (C) One queue  (D) Tree

**Ans: B** — Single operand stack.

---

**Q77.** Stack size after operations: push(1), push(2), pop(), push(3):
(A) 1  (B) 2  (C) 3  (D) 0

**Ans: B** — Pushed 3, popped 1, net = 2 elements.

---

**Q78.** Evaluate postfix: 5 2 + 3 *
(A) 17  (B) 21  (C) 11  (D) 30

**Ans: B** — 5+2=7, 7*3=21.

---

**Q79.** Stack frame in recursion stores:
(A) Local variables only  (B) Return address only  (C) Parameters only  (D) All of these

**Ans: D** — Complete activation record.

---

**Q80.** A 3-level nested function call creates how many stack frames?
(A) 1  (B) 3  (C) 6  (D) 9

**Ans: B** — One frame per active function call.

---

# 📚 SECTION D: TREES (Q81-110)

---

**Q81.** Maximum nodes in a binary tree of height h (root at height 0):
(A) 2^h  (B) 2^(h+1) - 1  (C) 2h+1  (D) h²

**Ans: B** — Perfect binary tree formula.

---

**Q82.** In a binary tree with n nodes, the number of edges is:
(A) n  (B) n-1  (C) n+1  (D) 2n

**Ans: B** — Tree always has n-1 edges.

---

**Q83.** A complete binary tree with 15 nodes has height:
(A) 3  (B) 4  (C) 7  (D) 8

**Ans: A** — ⌊log₂(15)⌋ = 3.

---

**Q84.** Inorder traversal of BST gives elements in:
(A) Random order  (B) Ascending order  (C) Descending order  (D) Level order

**Ans: B** — Property of BST.

---

**Q85.** For preorder ABDECF and inorder DBEACF, the root is:
(A) A  (B) D  (C) B  (D) C

**Ans: A** — First in preorder = root.

---

**Q86.** Building tree requires which traversal always?
(A) Preorder  (B) Postorder  (C) Inorder  (D) Level order

**Ans: C** — Inorder splits left/right subtrees.

---

**Q87.** Height of a single-node tree (root at height 0):
(A) 0  (B) 1  (C) -1  (D) Undefined

**Ans: A** — Single node has height 0 (some conventions use 1).

---

**Q88.** Number of leaf nodes in full binary tree with n internal nodes:
(A) n  (B) n+1  (C) n-1  (D) 2n

**Ans: B** — Always L = I + 1 in full binary tree.

---

**Q89.** Inserting elements 50, 30, 70, 20, 40 in BST. Root is:
(A) 50  (B) 20  (C) 30  (D) 70

**Ans: A** — First inserted becomes root.

---

**Q90.** BST inorder of tree built by inserting 5, 3, 7, 1, 4:
(A) 1 3 4 5 7  (B) 5 3 7 1 4  (C) 1 4 3 7 5  (D) 5 7 3 4 1

**Ans: A** — Inorder of BST is sorted.

---

**Q91.** Heap is a:
(A) Sorted tree  (B) Complete binary tree with heap property  (C) BST  (D) AVL tree

**Ans: B** — Complete tree + parent-child ordering.

---

**Q92.** In max heap stored as array, parent of index i is:
(A) i/2  (B) (i-1)/2  (C) 2i  (D) 2i+1

**Ans: B** — Standard 0-indexed formula.

---

**Q93.** Left child of node at index i in heap array:
(A) i+1  (B) 2i  (C) 2i+1  (D) i-1

**Ans: C** — 0-indexed left child.

---

**Q94.** Right child of node at index 3 in heap:
(A) 6  (B) 7  (C) 8  (D) 4

**Ans: C** — 2×3+2 = 8.

---

**Q95.** Inserting into max heap with current state [10,5,8,3,2]. Insert 12:
(A) [12,10,8,3,2,5]  (B) [12,10,5,3,2,8]  (C) [10,12,8,3,2,5]  (D) [12,5,8,3,2,10]

**Ans: A** — Add 12 at end, bubble up: swap with 5, then 10. Result: [12,10,8,3,2,5].

---

**Q96.** Heap extract-max operation complexity:
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(n log n)

**Ans: B** — Heapify down after removal.

---

**Q97.** In AVL tree, balance factor must be:
(A) -2 to 2  (B) -1 to 1  (C) 0 only  (D) Any value

**Ans: B** — Strict AVL property.

---

**Q98.** Red-Black tree height for n nodes is at most:
(A) log n  (B) 2 log n  (C) n  (D) √n

**Ans: B** — Red-Black guarantees O(log n) height.

---

**Q99.** B-Tree is primarily used for:
(A) RAM access  (B) Disk storage  (C) Cache  (D) Hashing

**Ans: B** — Designed for disk-based databases.

---

**Q100.** Number of nodes in complete binary tree at level k (root at level 0):
(A) 2^k  (B) 2^(k+1)  (C) k+1  (D) 2k

**Ans: A** — Each level doubles.

---

**Q101.** Postorder traversal visits in order:
(A) Root, Left, Right  (B) Left, Root, Right  (C) Left, Right, Root  (D) Right, Left, Root

**Ans: C** — LRRo.

---

**Q102.** A binary tree has 10 nodes. Minimum height (root at height 0):
(A) 2  (B) 3  (C) 4  (D) 10

**Ans: B** — ⌊log₂(10)⌋ = 3.

---

**Q103.** A binary tree has 10 nodes. Maximum height:
(A) 9  (B) 10  (C) 4  (D) 5

**Ans: A** — Skewed tree.

---

**Q104.** Threaded binary tree replaces NULL pointers with:
(A) Pointers to root  (B) Pointers to inorder predecessor/successor  (C) Pointers to leaves  (D) Random pointers

**Ans: B** — Avoids recursion for inorder traversal.

---

**Q105.** A binary search tree's worst case search is O(?):
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(n²)

**Ans: C** — Skewed BST = O(n).

---

**Q106.** Inserting in a Min-Heap, the smallest element ends up at:
(A) Leaf  (B) Root  (C) Middle  (D) Random

**Ans: B** — Min heap = root is minimum.

---

**Q107.** Number of nodes deleted in BST deletion of a leaf:
(A) 1  (B) 2  (C) 3  (D) Variable

**Ans: A** — Just remove the leaf.

---

**Q108.** Deleting root of BST [50,30,70,20,40,60,80] using inorder successor gives new root:
(A) 30  (B) 40  (C) 60  (D) 70

**Ans: C** — Smallest in right subtree = 60.

---

**Q109.** Deleting root of BST [50,30,70,20,40,60,80] using inorder predecessor gives new root:
(A) 30  (B) 40  (C) 60  (D) 70

**Ans: B** — Largest in left subtree = 40.

---

**Q110.** Heapify down on root of [5,10,8,3,2] in max heap context:
(A) [10,5,8,3,2]  (B) [10,3,8,5,2]  (C) [10,2,8,3,5]  (D) [10,8,5,3,2]

**Ans: A** — 5 swaps with 10 (larger child). 5 at index 1 has no larger child.

---

# 📚 SECTION E: GRAPHS (Q111-130)

---

**Q111.** Maximum edges in an undirected simple graph with n vertices:
(A) n  (B) n-1  (C) n(n-1)/2  (D) n²

**Ans: C** — Each pair connected once.

---

**Q112.** A complete graph K₅ has how many edges?
(A) 5  (B) 10  (C) 20  (D) 25

**Ans: B** — 5(5-1)/2 = 10.

---

**Q113.** Minimum edges in a connected graph with n vertices:
(A) n  (B) n-1  (C) n+1  (D) 2n

**Ans: B** — Spanning tree has n-1 edges.

---

**Q114.** BFS time complexity using adjacency list:
(A) O(V)  (B) O(E)  (C) O(V+E)  (D) O(V²)

**Ans: C** — Visit all vertices and edges.

---

**Q115.** DFS uses which data structure (iterative):
(A) Queue  (B) Stack  (C) Heap  (D) Set

**Ans: B** — Stack or recursion.

---

**Q116.** Dijkstra's algorithm fails when graph has:
(A) Cycles  (B) Negative weights  (C) Disconnected components  (D) Self loops

**Ans: B** — Cannot handle negative edges.

---

**Q117.** Bellman-Ford complexity:
(A) O(V)  (B) O(E)  (C) O(VE)  (D) O(V²E)

**Ans: C** — V-1 iterations over E edges.

---

**Q118.** Floyd-Warshall finds:
(A) MST  (B) Single source shortest path  (C) All pairs shortest path  (D) Topological order

**Ans: C** — All pairs in O(V³).

---

**Q119.** Kruskal's algorithm uses:
(A) Priority queue only  (B) DFS  (C) Union-Find  (D) Topological sort

**Ans: C** — DSU to detect cycles.

---

**Q120.** Prim's algorithm complexity with min-heap:
(A) O(V)  (B) O(E)  (C) O(E log V)  (D) O(V²)

**Ans: C** — Each edge processed via heap.

---

**Q121.** Topological sort exists for:
(A) Any graph  (B) Trees only  (C) DAG only  (D) Complete graphs

**Ans: C** — Directed Acyclic Graph required.

---

**Q122.** Adjacency matrix space for n vertices:
(A) O(n)  (B) O(n²)  (C) O(n³)  (D) O(log n)

**Ans: B** — n×n matrix.

---

**Q123.** Adjacency list space for graph with V vertices, E edges:
(A) O(V)  (B) O(E)  (C) O(V+E)  (D) O(V²)

**Ans: C** — Each vertex has list of neighbors.

---

**Q124.** BFS from node s. If d(s,u) = 3 and d(s,v) = 5, then:
(A) v visited before u  (B) u visited before v  (C) Same time  (D) Cannot determine

**Ans: B** — BFS visits in increasing distance.

---

**Q125.** Degree of a vertex in undirected graph is:
(A) Number of edges incident to it  (B) Number of vertices  (C) Number of cycles  (D) Path length

**Ans: A** — Count of incident edges.

---

**Q126.** Sum of degrees in undirected graph equals:
(A) Number of edges  (B) 2 × Number of edges  (C) Number of vertices  (D) V²

**Ans: B** — Handshaking lemma: Σdeg = 2|E|.

---

**Q127.** A tree with n vertices has exactly:
(A) n edges  (B) n-1 edges  (C) n+1 edges  (D) 2n edges

**Ans: B** — Tree property.

---

**Q128.** Strongly connected component in directed graph means:
(A) Path between every pair (bidirectional)  (B) Edges in both directions  (C) Only outgoing edges  (D) Bipartite

**Ans: A** — Every pair has paths both ways.

---

**Q129.** Articulation point in graph is:
(A) Heaviest vertex  (B) Vertex whose removal disconnects graph  (C) Leaf vertex  (D) Center

**Ans: B** — Critical vertex for connectivity.

---

**Q130.** Maximum edges in a tree with n vertices:
(A) n  (B) n-1  (C) n+1  (D) Cannot determine

**Ans: B** — Tree has exactly n-1 edges (any more = cycle).

---

# 📚 SECTION F: HASHING & SEARCHING (Q131-150)

---

**Q131.** Best case for hash table operations:
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(n²)

**Ans: A** — No collisions.

---

**Q132.** Worst case for hash table with chaining:
(A) O(1)  (B) O(log n)  (C) O(n)  (D) O(n²)

**Ans: C** — All keys hash to same bucket.

---

**Q133.** Load factor of hash table is:
(A) Size/Items  (B) Items/Size  (C) Items + Size  (D) Items × Size

**Ans: B** — n/m where n=items, m=table size.

---

**Q134.** Linear probing causes:
(A) Primary clustering  (B) Secondary clustering  (C) No clustering  (D) Random distribution

**Ans: A** — Consecutive occupied slots form clusters.

---

**Q135.** Quadratic probing reduces:
(A) Primary clustering  (B) Secondary clustering  (C) Hash collisions completely  (D) Memory usage

**Ans: A** — But has secondary clustering.

---

**Q136.** Double hashing formula:
(A) (h(k)+i) mod m  (B) (h(k)+i²) mod m  (C) (h₁(k)+i·h₂(k)) mod m  (D) h(k×i) mod m

**Ans: C** — Uses second hash function.

---

**Q137.** Chaining advantage over open addressing:
(A) Less memory  (B) Easier deletion  (C) Faster search always  (D) No collisions

**Ans: B** — Just remove from list; open addressing needs tombstones.

---

**Q138.** Open addressing requires:
(A) Linked lists  (B) Table size ≥ items  (C) Sorted data  (D) Tree structure

**Ans: B** — All items fit in table itself.

---

**Q139.** Binary search prerequisites:
(A) Sorted data  (B) Random access  (C) Both  (D) Neither

**Ans: C** — Both required.

---

**Q140.** Binary search on linked list is:
(A) O(log n)  (B) O(n) due to no random access  (C) Not possible  (D) O(1)

**Ans: B** — No O(1) middle access; degrades to linear-ish.

---

**Q141.** Number of comparisons in binary search for n=1024 (worst case):
(A) 10  (B) 11  (C) 1024  (D) 512

**Ans: B** — ⌈log₂(1024)⌉ + 1 ≈ 11.

---

**Q142.** Linear search average case complexity:
(A) O(1)  (B) O(n/2) = O(n)  (C) O(log n)  (D) O(n²)

**Ans: B** — On average n/2 comparisons.

---

**Q143.** Cuckoo hashing uses:
(A) One hash function  (B) Two hash functions  (C) Linked lists  (D) Trees

**Ans: B** — Two tables/hash functions.

---

**Q144.** Bloom filter is used for:
(A) Exact membership  (B) Probabilistic membership  (C) Sorting  (D) Counting

**Ans: B** — May have false positives, no false negatives.

---

**Q145.** Interpolation search works best on:
(A) Random data  (B) Uniformly distributed sorted data  (C) Unsorted data  (D) Linked lists

**Ans: B** — Estimates position via interpolation.

---

**Q146.** Interpolation search best case:
(A) O(1)  (B) O(log log n)  (C) O(log n)  (D) O(n)

**Ans: B** — For uniform distribution.

---

**Q147.** Jump search complexity:
(A) O(1)  (B) O(log n)  (C) O(√n)  (D) O(n)

**Ans: C** — Jump in blocks of √n.

---

**Q148.** Hash function should be:
(A) Fast and uniform  (B) Slow but secure  (C) Random  (D) Always identity

**Ans: A** — Fast computation + uniform distribution.

---

**Q149.** Rehashing happens when:
(A) Table is empty  (B) Load factor exceeds threshold  (C) Search fails  (D) Insertion fails

**Ans: B** — Usually load factor > 0.7.

---

**Q150.** Ternary search divides array into:
(A) 2 parts  (B) 3 parts  (C) 4 parts  (D) n parts

**Ans: B** — Two pivots create 3 sections.

---

# 🎯 ANSWER KEY SUMMARY

```
Q1-25:    A B B B C D D C C A C C C B A C B B B B C C A C B
Q26-50:   A A A B B C C A B C C B A B C C B A B B C B B B C
Q51-80:   D C B B A D B A B B A B C B B D B C C B A B A B B
          B B B D B
Q81-110:  B B A B A C A B A A B B C C A B B B B C C B A B C
          B A C B A
Q111-130: C B B C B B C C C C C B C B A B B A B B
Q131-150: A C B A A C B B C B B B B B B B C A B B
```

---

## 💪 HOW TO USE THIS SHEET

1. **First pass:** Solve without looking at answers, mark difficulty
2. **Second pass:** Review wrong answers, understand WHY
3. **Third pass:** Re-solve only the wrong ones
4. **Final pass:** Time yourself — 90 seconds per question

**Target: 90%+ accuracy = You're exam ready for theory/numerical!**

**Continue to Part 2 for Output Prediction & Tracing problems!** 🚀
