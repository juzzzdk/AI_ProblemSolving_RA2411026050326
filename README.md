1. Smart Navigation System (BFS & DFS)

Problem Description

A navigation system is designed to find a path between two locations. The system takes a start node, goal node, and connections between locations (graph) as input and determines a valid path using search algorithms.

 Objective

* Build a graph dynamically
* Find a path from start to goal node
* Compare Breadth-First Search (BFS) and Depth-First Search (DFS)
* 

 Algorithms Used

 Breadth-First Search (BFS)

* Explores nodes level by level
* Uses a queue (FIFO)
* Guarantees shortest path in unweighted graphs

 Depth-First Search (DFS)

* Explores as deep as possible first
* Uses recursion or stack
* Does NOT guarantee shortest path


 Working Principle

1. Represent locations as a graph (nodes and edges)
2. Take start and goal nodes as input
3. Apply BFS and DFS:
    * BFS finds shortest path
    * DFS finds any valid path
4. Display the path found

 input:
 Graph:
A → B, C  
B → D, E  
C → F  

Start Node: A  
Goal Node: F
output:

BFS Path: A → C → F  
DFS Path: A → B → E → F

Sudoku Solver (CSP Approach)

 Problem Description

Sudoku is a 9×9 puzzle where some cells are pre-filled. The goal is to fill the remaining cells so that:

* Each row contains digits 1–9 without repetition
* Each column contains digits 1–9 without repetition
* Each 3×3 grid contains digits 1–9 without repetition

 Objective

* Solve Sudoku using Constraint Satisfaction Problem (CSP)
* Validate user input and generate correct solution


 Algorithm Used

Constraint Satisfaction Problem (CSP)

* Variables → Empty cells
* Domain → Numbers (1–9)
* Constraints → Sudoku rules

Backtracking Technique

* Try placing a number
* Check if valid
* If not valid → backtrack
* Continue until solution is found


 Working Principle

1. Identify empty cells
2. Try numbers from 1–9
3. Check constraints:
    * Row constraint
    * Column constraint
    * 3×3 grid constraint
4. If valid → move forward
5. If invalid → backtrack
6. Repeat until solved

input:
5 3 0 | 0 7 0 | 0 0 0  
6 0 0 | 1 9 5 | 0 0 0  
0 9 8 | 0 0 0 | 0 6 0

output:
Solved Sudoku:
5 3 4 | 6 7 8 | 9 1 2  
6 7 2 | 1 9 5 | 3 4 8  
1 9 8 | 3 4 2 | 5 6 7
