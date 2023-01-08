# Welcome to the PySquaredle wiki!

## See it in action

[Video of the GUI in action](https://youtu.be/UmehAN-eWkE)

## Options

```text
./squaredle.py --help                                                              
usage: PySquaredle [-h] [-c] [-g] [-l] [-n] [-N] [-r] [-s] [-w WORD_LIST] [-u] [-o] [-m] [letters]

Solves the Squaredle puzzle, as seen on https://squaredle.app

positional arguments:
  letters               the puzzle letters. If not specified will try to download from https://squaredle.app

options:
  -h, --help            show this help message and exit
  -c, --single-column   display results as a single column.
  -g, --grid            display letters in grid layout.
  -l, --length          group solutions by word length.
  -n, --neighbours      display cell neighbour list for debugging.
  -N, --no-headers      don't display headers for length-grouped solutions.
  -r, --random          randomise letter order. For setting puzzles. Automatically shows grid.
  -s, --sort            sort solutions alphabetically.
  -w WORD_LIST, --word-list WORD_LIST
                        use different word list to default (./word_list.txt)
  -u, --gui             run in GUI mode. Other flags affect text output, not GUI
  -o, --rainbow         in GUI mode, don't reset color palette for each word
  -m, --multiple        in GUI mode, show all solutions for a given word. (messy)

```