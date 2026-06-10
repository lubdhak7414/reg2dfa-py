# Regex to DFA

A Jupyter notebook that converts regular expressions into deterministic finite automata (DFA). Built for a Theory of Computation course assignment.

Given a regex like `(a|b*)*cc*b`, it walks through the whole construction process step by step:

1. Augment the regex and add explicit concatenation operators
2. Convert to postfix notation
3. Build a syntax tree from the postfix expression
4. Compute nullable, firstpos, lastpos for every node
5. Compute followpos for each position
6. Build the DFA using the subset construction
7. Validate the result against Python's `re` module

The notebook also draws the DFA graph and syntax tree using Graphviz (if installed), with a plain-text fallback otherwise.

## How to use

Open `regex_to_dfa.ipynb` in Jupyter or VS Code, change the `regex_input` variable at the top of the first code cell, and run all cells.

```python
regex_input = "(a|b*)*cc*b"  # change this to any regex you want
```

Supported syntax:
- `|` or `+` for union
- `*` for Kleene star
- `()` for grouping
- Any alphanumeric characters as symbols

## Requirements

```bash
pip install graphviz pandas matplotlib
```

You also need [Graphviz](https://graphviz.org/download/) installed on your system (`dot` command must be on PATH) for the diagram rendering to work. Without it, the notebook falls back to printing edge lists as text.

## How it works

The algorithm follows the standard approach from the Dragon Book (Compilers: Principles, Techniques, and Tools). The key idea is:

- Each symbol in the regex gets a unique position number
- The syntax tree tracks which positions can start (firstpos) or end (lastpos) a match at each node
- followpos tells us: "if we just matched position `i`, which positions could come next?"
- The DFA states are built by grouping positions that must be active simultaneously

The notebook prints every intermediate table (node properties, followpos, transition table) so you can trace the construction by hand and compare with your own work.

## Validation

Cell 6 runs an exhaustive test: it generates every string up to length 8 over {a, b, c}, feeds each one to both the DFA and Python's regex engine, and checks they agree. For the default regex, that's ~9800 strings with 0 mismatches.

## Project structure

```
regex_to_dfa.ipynb   # the main notebook (run this)
requirements.txt     # pip dependencies
```
