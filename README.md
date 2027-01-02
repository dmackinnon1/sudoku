# sudoku
Simple Sudoku puzzle generator, solver, and display in JavaScript.

Traditional Sudoku puzzles require you to place the digits 1 through 9 in cells so that each digit appears only once in each row, only once in each column, and only once in each 3x3 boxed area.

This implementation provides traditional 9x9 grids along with 4x4 (with 2x2 boxes), 6x6 (with 2x3 boxes) and 8x8 (with 2x4 boxes) puzzle grids. 

If hints are turned on, then all cells that only have one possible value are highlighted in green, while rows that have an invalid values are highlighted in red. Note that the hints are updated based on the values that you have entered, not based on the actual solution.

![example](https://raw.githubusercontent.com/dmackinnon1/sudoku/master/imgs/example.png)

The puzzles do not use advanced solving techniques so are of limited difficulty. 

Try out a live version at https://dmackinnon1.github.io/sudoku/.

