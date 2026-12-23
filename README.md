# Data Structures & Algorithms in C

My hands-on practice repository for learning data structures and algorithms from the ground up. Everything is written in C, with a few C++ versions for comparison, and the focus is on pointers, dynamic memory and building each structure by hand.

Each `.c` / `.cpp` file is a standalone program with its own `main()`, so you can compile and run any of them individually.

## 📌 Topics

| Topic | What's covered | Status |
| --- | --- | --- |
| [Arrays](Linear%20_DS/Arrays) | Dynamic allocation and resizing, string concatenation, fixed-size safe array | ✅ |
| [Vector](Linear%20_DS/Vectors) | Growable array that doubles its capacity with `realloc` | ✅ |
| [Singly linked list](Linear%20_DS/LinkedList/Single_LinkedList) | Append, insert, delete, traverse, count, in-place reversal | ✅ |
| [Doubly linked list](Linear%20_DS/LinkedList/Double_LinkedList) | Append, insert, delete, forward and backward traversal | ✅ |
| [Circular linked list](Linear%20_DS/LinkedList/Circular_LinkedList) | Manual assembly, append, insert, display, safe cleanup | ✅ |
| [Stack](Stack_implementation.c) | Array-based push, pop and peek with full/empty checks | ✅ |
| [Searching](Searching%20And%20Sorting/Searching) | Linear search (with timing), binary search | ✅ |
| [Sorting](Searching%20And%20Sorting/Sorting) | Bubble sort, selection sort | 🚧 More to come |
| [Queue](Linear%20_DS/Queue) | Basic queue | 🚧 Not started |

## 📂 Repository Structure

```text
DSA/
├── Linear _DS/
│   ├── Arrays/                    # Challenges 1-3, in C and C++
│   ├── LinkedList/
│   │   ├── Single_LinkedList/     # Includes a Practice/ folder
│   │   ├── Double_LinkedList/
│   │   └── Circular_LinkedList/
│   ├── Queue/
│   ├── Vectors/
│   └── Assignment_Ques.md         # Problem statements
├── Searching And Sorting/
│   ├── Searching/
│   └── Sorting/
└── Stack_implementation.c
```

## 📝 Assignments

Most programs are solutions to the problems in [Assignment_Ques.md](Linear%20_DS/Assignment_Ques.md), which has 17 assignments ranging from dynamic arrays to binary search. Many source files also include their problem statement in a comment at the top.

## 🚀 Getting Started

You need GCC (or any other C/C++ compiler). Some folder names contain spaces, so keep the quotes around paths.

```bash
git clone https://github.com/pnoak/DSA.git
cd DSA
```

Compile and run a C program:

```bash
gcc "Searching And Sorting/Sorting/01BubbleSort.c" -o bubble_sort
./bubble_sort
```

Compile and run a C++ program:

```bash
g++ "Linear _DS/Arrays/01challenge.cpp" -o dynamic_array
./dynamic_array
```

> **Note:** `01LinearSearchImplemetation.c` uses `windows.h` for its timer, so it only builds on Windows.

**VS Code:** build tasks for the open file are included in `.vscode/`. They expect MSYS2 at `C:\msys64\ucrt64`, so change the compiler path in `tasks.json` if yours is elsewhere.

## 🛠️ Tech Stack

* **Languages:** C, C++
* **Compiler:** GCC (MSYS2 UCRT64 on Windows)
* **Editor:** VS Code
