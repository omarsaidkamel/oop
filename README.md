# C++ Object-Oriented Programming Exercises

Console examples exploring classes, inheritance and simple linked records through a shop exercise.

## Contents

- [Shop program](oop%20Shop%20Program/main.cpp): food/book entry, record fields and console listing.
- [Simple inheritance example](Simple%20inheritance.txt): a parent/child class example stored as a text file.

## Build and run

With a C++ compiler installed, run from the repository root:

```bash
g++ -std=c++17 "oop Shop Program/main.cpp" -o shop
./shop
```

## Example walkthrough

1. Choose `1` for food or `2` for books.
2. Enter the prompted ID, name and price. Food also asks for quantity; books ask for an author.
3. Answer `yes` when asked to display the record.
4. The program returns to the selection prompt. Stop the console process with `Ctrl+C` when finished.

Names are read with `cin >>`, so use a single token such as `Notebook` while exploring the example.

To try the inheritance file separately:

```bash
g++ -x c++ -std=c++17 "Simple inheritance.txt" -o inheritance
./inheritance
```

That example prints `daughter` from the child's `display()` method.

## Learning scope

The shop is an early in-memory exercise with manual linked nodes and a repeating input loop. It has no persistent database or complete inventory workflow; linked-list insertion and input handling need further work. The repository contains console programs rather than application screenshots.
