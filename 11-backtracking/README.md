# Backtracking — Patterns and Variants

### Pattern1: 1D Backtracking

```text
*** Time complexity ≈ (number of choices per step) ^ (height of the recursion 
tree)

*** Return true / false in backtracking ONLY when:
-> You are searching for ONE valid solution and want to stop as soon as you find it
-> You do NOT return true/false when you want all solutions.

*** You do NOT need to undo primitives passed as parameters in recursion
as long as they are not shared mutable state.

*** Handle duplicates in path 
used[i] = true;

*** Handle duplicates on same recursion level
1. sorting the input
2. skip duplicates 
if (i > index && nums[i] == nums[i - 1]) continue;

*** Different ways of passing index to next level
pass i+1 
pass i 
or we can loop from 0 to n every recursion level 
pass end + 1 for splitting strings


*** Return is used when:
✅ Case 1 — You reached a terminal depth
✅ Case 2 — Invalid state reached
✅ Case 3 — Exactly one solution per path

void backtrack(state) {
    if (state is a solution) {
        record answer
        return
    }

    for (each choice you can make) {
        if (choice is valid) {
            make choice
            backtrack(updated state)
            undo choice
        }
    }
}

*** CQ's
Can the input contain duplicate numbers?
If yes, should duplicate results be removed?
Also, can each number be used only once per subset or reused?
And does the order of numbers matter in the result?”
“What are the constraints on input size and values?”

*** -Stringbuilder backtracking 
 sb.deleteCharAt(sb.length() - 1);

*** Backtracking in Graph 
Mark current
Choose a neighbor
Recurse
Unmark current

*** Backtracking otherwise
Choose
Recurse
Undo choice

*** Sets for Sudoku Solver
 Set<Character>[] rows = new HashSet[9];
 Set<Character>[] cols = new HashSet[9];
 Set<Character>[][] boxes = new HashSet[3][3];
 List<int[]> emptyCells = new ArrayList<>();

*** General directed graph (cycles may exist)
✅ Use visited (or some form of cycle detection).
```

### Pattern2: Word Partitioning

```java
/* Given a string s, partition s such that every substring of the partition is a palindrome. Return all possible palindrome partitioning of s.*/

//string s = "aab"
//output = [["aa" , "b"], ["a", "a", "b"]]

//cq
//does s only contain 26 lowercase characters?
//max length of string ? 16
//duplicate palindromes allowed?
//order of palindromes matter?

void dfs(int start) {
    if (start == s.length()) {
        result.add(new ArrayList<>(path));
        return;
    }

    for (int end = start; end < s.length(); end++) {
        if (isPalindrome(start, end)) {
            path.add(s.substring(start, end + 1));
            dfs(end + 1);
            path.remove(path.size() - 1);
        }
    }
}

```

#### Sub-pattern (returning true/false)

```text

backtrack(start):
    if start == s.length:
        return true

    for end = start+1 to s.length:
        prefix = s[start:end]
        if prefix in wordDict:
            if backtrack(end):
                return true

    return false

```

#### Sub-pattern (returning all segments)

```text

backtrack(start, path):
    if start == s.length:
        add path.join(" ") to result
        return
    for end from start → s.length-1:
        substring = s[start:end+1]
        if substring in dictionary:
            path.add(substring)
            backtrack(end+1, path)
            path.remove last
          
```

#### Time complexity

```text
time complexity - O(n × 2^n)
Between every character, you have a choice:
cut ✅
don’t cut ❌
There are n-1 cut positions.
2^(n-1)   ≈ O(2^n)


```



### Pattern 3: 2D Backtracking

```text
** Word Search 
Remember to return true or false from backtracking. 

You can start DFS from any cell in the grid: M×N
From each subsequent character:
You can go up to 4 directions
BUT you cannot go back to the previous cell
Depth of recursion:
Each recursive call matches one character
Max depth = L (length of word) 
time = O(M * N * 3 ^ L)

** Sudoku Solver
What does true / false mean here?
In this problem:
true → “A valid solution has been found from this state onward”
false → “No solution is possible from this state — backtrack”

When you use auxiliary sets (or any helper data structures to track state), 
always remember to maintain them consistently with the actual board.
Placement → update sets
Undo → remove from sets

Set<Character>[] rows = new HashSet[9];
Set<Character>[] cols = new HashSet[9];
Set<Character>[][] boxes = new HashSet[3][3];
List<int[]> emptyCells = new ArrayList<>();

for (int i = 0; i < 3; i++)
            for (int j = 0; j < 3; j++)
                boxes[i][j] = new HashSet<>();

boxes[r / 3][c / 3].add(ch);

** N-Queens 
Since we need to explore all valid solutions we don't return true or false 

All "\" diagonals have the same row - col
All "/" diagonals have the same row + col

Suppose you've already placed a queen at:(1,2)
diag1 = row - col = -1
diag2 = row + col = 3

Any future queen with:row - col = -1 is on same "\" diagonal
Any future queen with:row + col = 3 is on same "/" diagonal

so sets of col and diagonal index can be used for O(1) scanning

		Set<Integer> cols = new HashSet<>();
    Set<Integer> diag1 = new HashSet<>(); // row - col
    Set<Integer> diag2 = new HashSet<>(); // row + col

```

### Pattern 4: Backtracking in trees

```text
** Root-to-leaf paths in a binary tree
				
				
				
				       1
				     /.  \
				    3 	   4
					/  \.   /  \
				 6    7. 5.   8
				 
	result = [[1,3,6], [1,3,7], [1,4,5], [1,4,8]]
	
	dfs(root, new ArrayList<>())
	
	dfs (root, path)//1
	if root == null
		return 
	path.add(root); //[1, 4, 8]
	if leaf node
		output.add(new ArrayList<>(path)); //[[1,3,6],  [1,3,7], [1,4,5], [1,4,8]]
	dfs(root.left, path) //dfs(null)
	dfs(root.right, path) //dfs(null)
	path.remove(path.size() - 1) //[]

	
```

### Pattern 5: Backtracking in DAG

```text
*** All paths from source to target in a DAG 
This is root-to-leaf paths on a graph instead of a tree.
They're the same backtracking pattern. The only difference is where the "next nodes" come from:

Binary tree: left and right children.

Graph: adjacency list.
	
	1 -> 2  - 5 - 6 
	  \   /
	     4
	     
	source - 1 
	target - 6
	output = [[1,2,5,6], [1,4,5,6]
	
	adjList 
	1 -> [2,4]
	2 -> [5]
	4 -> [5]
	5 -> 6
	
	Assumptions: DAG has no cycles, so visited is not needed 
	
	dfs(node, target, path)//dfs(1)
	path.add(node); //[1,4,5
	if node == target
		output.add(new ArrayList<>(path));
	for neighbor : adjList.get(node) 
			dfs(neighbor, target, path)//dfs(2)
	path.remove(path.size() - 1);//[ 
```

## Technical review notes

- The branching-factor exponent is a rough search-tree bound, not necessarily total runtime; include work per node and output copying.
- Boolean return is useful for existence or early termination, but not mandatory; enumerating all solutions normally uses void or collects results.
- `used[i]` prevents reusing an index on a path, not duplicate values by itself. Same-level duplicate skipping assumes sorted input and the appropriate start index.
- Palindrome partitioning complexity depends on palindrome checking, substring creation and output copying; the stated O(n × 2^n) assumes suitable accounting or preprocessing.
- Word Search's O(M × N × 3^L) bound absorbs the first step's four choices as a constant; restore visited state when backtracking.
- Sudoku sets must be initialized and seeded from the board before search. N-Queens set checks are expected O(1), not a scan.
- Root-to-leaf pseudocode should add node values if the output is a list of integers. Copy the path when recording a result.
- DAG traversal should stop exploring at the target after recording the path (while still undoing the choice); handle vertices with no adjacency list. For cyclic graphs enumerating simple paths, use path-local visited state, not a global visited set.
- These are conceptual templates and pseudocode; not standalone compiled Java programs. No tests were run.
