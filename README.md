# Sliding 15-Puzzle Blitz: Fastest Solver

Reads the single `/input/<id>.in` file (or `$MAKEFUN_INPUT_DIR`), which
holds 1 to 14 solvable 4x4 sliding-puzzle boards back to back, and
writes the exact minimum number of single-tile slides for each board,
one per line, to `/output/<id>.out` (or `$MAKEFUN_OUTPUT_DIR`).

Method: A* search (bucket queue by f = g + h, reopening allowed)
guided by additive pattern databases. Two disjoint 5-5-5 tile
partitions are stored precomputed in `main.py` as delta-filtered,
lzma-compressed base64 text (blankless tables: for each group of five
tiles, the fewest moves of those tiles that brings them home,
minimised over the blank position; the three group values of a
partition add up to an admissible bound). Each partition is also read
under the board's diagonal reflection, giving four bounds in all; h
is their maximum, updated incrementally as tiles move. The search
stops only when the solved board is taken from the lowest f bucket,
so every shorter length has been exhausted and the answer is proven
minimal.
