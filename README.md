# Find Largest Block

A Java console program that finds the largest square block of `1`s in a square matrix of `0`s and `1`s.

## How it works

For every cell that contains `1`, the program tries to grow a square from that cell down and to the right, one row and column at a time, until it reaches a `0` or the edge of the matrix. It keeps the biggest square found and prints its top-left corner and size.

## Example

```
Enter the number of rows in matrix: 5
Enter the matrix row by row:
1 0 1 0 1
1 1 1 0 1
1 0 1 1 1
1 0 1 1 1
1 0 1 1 1
The maximum square submatrix is at (2, 2) with size 3
```

## Running

```bash
cd findLargestBlock
javac -d out src/Main.java
java -cp out Main
```

## Project structure

```
findLargestBlock/src/
└── Main.java   # Input, the search and the output
```
