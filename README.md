# C++ Programming Course - CSCI 330

A comprehensive C++ programming course based on "C++ Crash Course" by Josh Lospinoso.

## Quick Start for Students

1. **Fork this repository** on GitHub
2. **Clone your fork**: `git clone https://github.com/YOUR_USERNAME/csci330_f25.git`
3. **Set up your environment**: Follow [setup/DEVELOPMENT_SETUP.md](setup/DEVELOPMENT_SETUP.md)
4. **Learn the Git workflow**: Read [setup/GIT_WORKFLOW.md](setup/GIT_WORKFLOW.md)
5. **Start Chapter 1**: Begin with [chapters/chapter-01/](chapters/chapter-01/)

## Repository Structure

```
csci330_f25/
├── chapters/                 # Core course content (Chapters 1-9, 11-15)
│   ├── chapter-01/          # Up and Running
│   ├── chapter-02/          # Types
│   └── ...                  # Each chapter has README, lecture-notes, assignments, quick-help
│
├── supplemental/            # Optional chapters (10, 16-18)
│   ├── chapter-10/          # Testing with Catch2
│   ├── chapter-16/          # Streams
│   ├── chapter-17/          # Filesystems
│   └── chapter-18/          # Algorithms
│
├── setup/                   # Environment and workflow guides
│   ├── DEVELOPMENT_SETUP.md # Docker + VS Code setup
│   ├── GIT_WORKFLOW.md      # Pull Request submission guide
│   └── test_integration.sh  # Environment verification script
│
├── assignments/             # Student submission workspace
├── assignment-templates/    # Starting code for assignments
├── reference/               # Additional learning resources
│   └── homework-hints/      # Help for getting unstuck
├── project/                 # Semester capstone project
└── .github/                 # Pull Request templates
```

## Course Content

### Core Chapters (Required)

| Chapter | Topic | Key Concepts |
|---------|-------|--------------|
| 1 | Up and Running | Environment setup, first programs, compilation |
| 2 | Types | Fundamental types, arrays, memory layout |
| 3 | Reference Types | Pointers, references, memory addresses |
| 4 | Object Lifecycle | RAII, constructors, destructors |
| 5 | Runtime Polymorphism | Interfaces, virtual functions, inheritance |
| 6 | Compile-Time Polymorphism | Templates, generic programming |
| 7 | Expressions | Operators, precedence, evaluation |
| 8 | Statements | Control flow, loops, conditionals |
| 9 | Functions | Function programming, lambdas, closures |
| 11 | Smart Pointers | unique_ptr, shared_ptr, memory management |
| 12 | Utilities | optional, variant, tuple, chrono |
| 13 | Containers | vector, map, set, STL containers |
| 14 | Iterators | Iterator patterns, algorithms |
| 15 | Strings | String handling, text processing |

### Supplemental Chapters (Optional)

| Chapter | Topic | Description |
|---------|-------|-------------|
| 10 | Testing | Unit testing with Catch2 |
| 16 | Streams | File I/O and formatted output |
| 17 | Filesystems | Cross-platform file operations |
| 18 | Algorithms | STL algorithms and data processing |

*Note: Chapter 10 (Testing) is in `supplemental/` as it's optional enrichment material.*

## Development Environment

The course uses **Docker + VS Code** for a consistent development experience:

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop)
2. Install [VS Code](https://code.visualstudio.com/) with Remote Containers extension
3. Open this repository in VS Code
4. Click "Reopen in Container" when prompted

See [setup/DEVELOPMENT_SETUP.md](setup/DEVELOPMENT_SETUP.md) for detailed instructions.

## Assignment Submission

All assignments are submitted via **Pull Requests**:

1. Create a feature branch for your work
2. Complete the assignment in your branch
3. Submit a Pull Request to the main repository
4. Receive feedback through code review

See [setup/GIT_WORKFLOW.md](setup/GIT_WORKFLOW.md) for the complete workflow.

## Learning Objectives

By the end of this course, you will:

- Write modern C++ (C++17/20) with confidence
- Understand memory management and RAII principles
- Apply object-oriented and generic programming patterns
- Debug effectively using professional tools
- Use industry-standard tools: Git, Docker, CMake

## Prerequisites

- Basic programming experience (any language)
- Familiarity with command line
- Computer with 4GB+ RAM

## Resources

- [C++ Reference](https://en.cppreference.com/)
- [Book: C++ Crash Course](https://cppcrash.com/)
- [Docker Documentation](https://docs.docker.com/)
- [CMake Documentation](https://cmake.org/documentation/)

## Getting Help

1. Check the chapter's `quick-help.md` for common issues
2. Review `reference/homework-hints/` for guidance
3. Attend office hours
4. Post questions in the course forum

---

**Course Version**: Fall 2025
**Last Updated**: December 2025
