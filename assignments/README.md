# Assignment Submissions - CSCI 330

This directory contains student assignment submissions organized by student.

## Directory Structure

```
assignments/
└── CSCI330_FirstName_LastName/
    ├── chapter-01/
    ├── chapter-02/
    ├── chapter-03/
    └── ...
```

Each student creates their own folder and organizes work by chapter.

## Quick Start

### 1. Create Your Folder

```bash
mkdir -p assignments/CSCI330_FirstName_LastName
```

### 2. Copy Assignment Template

```bash
# Example for chapter 2
cp -r assignment-templates/chapter-02/* assignments/CSCI330_FirstName_LastName/chapter-02/
```

### 3. Complete Your Work

Edit the files in your chapter folder, following the requirements in `chapters/chapter-XX/assignments.md`.

### 4. Submit via Pull Request

```bash
git checkout -b chapter-02-types
git add assignments/CSCI330_FirstName_LastName/chapter-02/
git commit -m "Complete Chapter 2 assignment"
git push origin chapter-02-types
```

Then create a Pull Request on GitHub.

## Full Workflow Details

See [setup/GIT_WORKFLOW.md](../setup/GIT_WORKFLOW.md) for complete instructions on:
- Forking the repository
- Creating branches
- Submitting Pull Requests
- Addressing feedback

## Important Rules

- Work in your own folder only
- One chapter per Pull Request
- Never commit directly to main branch
- Keep your fork synchronized

## Getting Help

- Git commands: [reference/git-commands.md](../reference/git-commands.md)
- Assignment requirements: `chapters/chapter-XX/assignments.md`
- Office hours for questions
