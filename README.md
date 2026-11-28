# CPers Codebook

A compact C++ reference of reusable data-structure operations and competitive-programming snippets for learners who want to study common implementations without starting from scratch. It collects examples for singly linked lists, binary search trees, number theory, ordered sets, and basic string operations in a small set of standalone source files.

## About

CPers Codebook is an educational collection of implementations and notes, rather than a complete library or a single application. It is intended for competitive-programming learners who want to inspect, adapt, and practice common algorithms and data structures.

The repository currently contains C++ source files only. It has no package manager, external dependency manifest, automated test suite, or unified build system. The code uses GNU C++ conveniences such as `<bits/stdc++.h>`; the ordered-set examples also use GNU Policy-Based Data Structures (PBDS).

## Contents

| File | What it contains |
| --- | --- |
| [`basic operations .cpp`](basic%20operations%20.cpp) | A small string section with prefix/suffix helpers and an empty `main`. |
| [`binary_tree.cpp`](binary_tree.cpp) | Binary search tree insertion, search, traversals, height and node counts, min/max, deletion, and cleanup. |
| [`linked list ( singly ) .cpp`](linked%20list%20(singly)%20.cpp) | Singly linked-list creation, printing, length, search, insertion, deletion, reversal, middle-node and cycle detection, and cleanup. |
| [`number theory.cpp`](number%20theory.cpp) | LCM, divisor enumeration, modular exponentiation, primality testing, a sieve, prime generation, and factorization helpers. |
| [`priority based ordered set.cpp`](priority%20based%20ordered%20set.cpp) | GNU PBDS ordered-set and order-statistics examples, plus notes on representing a multiset with `(value, id)` pairs. |

## Requirements

- A C++ compiler. GNU `g++` is the most suitable choice because the files use `<bits/stdc++.h>`.
- GNU PBDS support for the examples in `priority based ordered set.cpp` (commonly available with GCC; it is not standard C++).

No third-party packages or environment variables are specified in the repository.

## Getting started

Clone the repository and move into its directory:

```bash
git clone https://github.com/mugdha-sarker81/CPers-Codebook-.git
cd CPers-Codebook-
```

These files are reference snippets, not a single ready-to-run program. Read the relevant source, copy the functions you need into your solution, and provide a `main()` with suitable input and output for your problem. For example, `binary_tree.cpp` and `linked list ( singly ) .cpp` include commented quick-usage examples, but those examples are comments and are not executed automatically.

To check the syntax of a source file that has no `main()` without linking an executable, use a compiler invocation such as:

```bash
g++ -std=c++17 -c "linked list ( singly ) .cpp" -o linked_list.o
```

The `-c` option compiles to an object file and does not create a runnable program. Compile your completed solution after adding an entry point. PBDS code requires GNU compiler support and may need adaptation for other compilers or platforms.

## Usage notes

- **Binary trees:** The insertion, search, minimum/maximum, and deletion functions implement a **binary search tree**, not an arbitrary binary tree. Duplicate values are ignored by `insertNode`.
- **Linked lists:** Functions that insert or remove at the head return the potentially changed head pointer; assign the return value back to `head`. Call `deleteList` only when the list has no cycle.
- **Number theory:** `powm` uses the fixed modulus `1'000'000'007`. Call `genprimes` before `factors`; ensure the sieve bound fits the global `prime` array and is large enough for the values being factored.
- **Ordered sets:** `order_of_key` and `find_by_order` are PBDS extensions. The file's `ordered_multiset` alias uses `less_equal`, and its own comments note that several usual lookup and erase operations do not behave reliably with that comparator; prefer the pair-with-unique-ID approach shown in the file for duplicate values, and validate/adapt snippets before use.
- **Basic operations:** The source has an empty `main()` and helper definitions; it is not a complete program by itself.

As with competitive-programming snippets generally, check boundary cases and adapt types, constraints, and input/output to your problem before relying on an implementation.

## Limitations

- The repository does not currently provide a common executable, documented input format, build configuration, or automated tests.
- The files are independent examples and may need a `main()` or integration into a problem solution before they can be run.
- Some snippets have constraints or caveats, including the fixed modular exponentiation modulus, the fixed-size sieve array, and the PBDS multiset comparator noted above.
- No screenshots or other visual assets are present in the repository.
- No license is currently specified. Unless a license is added, do not assume the code is available for reuse under an open-source license.

## Possible next steps

Potential improvements, if useful for the codebook, include adding tested examples for each snippet, documenting input assumptions and complexity, grouping topics into directories as the collection grows, and choosing a license. These are suggestions, not existing project commitments.

## Author

**Mugdha Sarker** — [GitHub profile](https://github.com/mugdha-sarker81)
