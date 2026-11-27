# arrows: Arrow Puzzle Solver

## Project Description

`arrows` is a Linux command line utility that solves two-dimensional arrow puzzles.

- Each cell of the puzzle holds an arrow: `^` (up), `v` (down), `<` (left), or `>` (right).
- An arrow can be cleared when every cell between it and the edge of the board, in the direction it points, has already been cleared. Clearing one arrow can unblock others.
- `arrows` reads a puzzle from a file or standard input, clears as many arrows as possible, and prints the puzzle again with an `X` on every arrow that could not be cleared. When the output goes to a terminal, the `X`s are shown in red.
- Puzzles of any size are supported. The board is stored in a dynamically allocated 2D array that grows as rows are read in.

**Technologies:** C, gcc, make, and GitHub Actions for continuous integration.

**Code structure:**

| File | Purpose |
|---|---|
| `main.c` | handles arguments, calls the other modules, frees memory |
| `board.c` / `board.h` | reads, copies, and displays boards |
| `solve.c` / `solve.h` | clears every arrow that can be cleared |
| `small.txt`, `medium.txt`, `large.txt` | sample puzzles |

**Challenges:** The number of rows isn't known until the whole puzzle has been read, so the board is read into a buffer that doubles in size with `realloc` as needed. Since a 2D array type can't be returned from a function, the board is returned as `char *` and cast back to `char (*)[cols]` in `main`.

**Future features:** a puzzle generator that creates solvable puzzles of any size, and an interactive mode for playing the game.

## Installation Instructions

Requires `gcc` and `make` on Linux. No other packages are needed.

```
git clone https://github.com/Sam-Scott-McMaster/sfwreng-2xc3-array-processing-assignment-aaniyadhakalll-ship-it.git
cd sfwreng-2xc3-array-processing-assignment-aaniyadhakalll-ship-it
make          # builds ./arrows
make clean    # removes the executable and solved.txt
```

The GitHub Actions workflow (`.github/workflows/ci.yml`) builds and uploads the `arrows` executable, then solves `large.txt` and uploads the result as `solved.txt` on every push to `main`.

## Usage

```
Usage: arrows [FILE]
```

### Full Help (`arrows --help`)

```
Usage: arrows [FILE]

Solves an arrow puzzle. Each cell of the puzzle holds an arrow:
  ^ up   v down   < left   > right
An arrow can be cleared when every cell between it and the edge of
the board, in the direction it points, has already been cleared.

The puzzle is read from FILE, or from standard input if no FILE is
given. It must start with the number of columns, followed by the
arrows (whitespace between arrows is ignored). The number of rows
is worked out from the number of arrows.

The original puzzle is printed, then a line of dashes, then the
puzzle again with an X on every arrow that can't be cleared.

Options:
  --help   display this help and exit

Exit status:
  0  success
  1  bad arguments, file not found, or invalid puzzle
```

### Puzzle Format

An integer `C` (the number of columns), followed by whitespace, followed by `R * C` arrow characters. Whitespace between the arrows is optional and ignored. The number of rows `R` is worked out from the number of arrows.

### Exit Codes

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | bad arguments, file can't be opened, invalid puzzle (bad column count, invalid character, arrows don't fill the last row), or out of memory. A message is printed to stderr. |

### Examples

Solve a puzzle from a file:

```
$ ./arrows small.txt
>v>v>
<<vv<
v<vv^
v>>v>
<>vvv
-----
>v>v>
<<vv<
v<vv^
v>>v>
<>vvv
```

No `X`s, so every arrow can be cleared.

Solve a puzzle from standard input:

```
$ ./arrows
6
^<^^>> >^>^^> <<<vv> ^^^^<> <<<v<^ <<<v>v >>^vv> <>>>v> <<<<<>
<ctrl-d>
^<^^>>
>^>^^>
<<<vv>
^^^^<>
<<<v<^
<<<v>v
>>^vv>
<>>>v>
<<<<<>
------
^<^^>>
>^>^^>
<<<XX>
^^^XX>
<<<v<^
<<<v>v
>>^vv>
<>>>v>
<<<<<>
```

Save the solution to a file:

```
$ ./arrows large.txt > solved.txt
```

Error cases:

```
$ ./arrows missing.txt
Error: can't open file missing.txt.

$ ./arrows a.txt b.txt
Usage: arrows [FILE]
```

## Credits

- Aaniya Dhakal ([aaniyadhakalll-ship-it](https://github.com/aaniyadhakalll-ship-it)), 400625814
- Assignment specification and sample puzzles (`small.txt`, `medium.txt`, `large.txt`): Sam Scott, McMaster University, SFWRENG 2XC3 ([2XC3-data](https://github.com/ProfSamScott/2XC3-data))
- Course example code and documentation standards: [2XC3-code](https://github.com/ProfSamScott/2XC3-code)
- K.N. King, *C Programming: A Modern Approach*, 2nd ed.
- [Markdown Guide cheat sheet](https://www.markdownguide.org/cheat-sheet/)
