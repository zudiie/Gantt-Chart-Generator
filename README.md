# Gantt Chart Generator

A terminal-based Gantt chart generator written in C. Define tasks with start/end months and dependencies, and the program renders a formatted ASCII chart, detects circular dependencies, and finds the critical path through your task chain.

---

## Features

- **ASCII Gantt chart** rendered in the terminal across all 12 months
- **Task dependencies** - link tasks to others they depend on
- **Circular dependency detection** - uses depth-first search with a recursion stack to catch invalid dependency chains before they're saved
- **Critical path analysis** - finds the longest dependency chain from any starting task
- **Edit mode** - modify any existing task and the chart re-renders automatically
- **Preloaded test example** - 10-task interior design project to explore the tool instantly
- **Cross-platform** - works on Windows and Unix/macOS (clear screen handled automatically)

---

## Getting Started

### Requirements

- A C compiler (GCC or Clang)
- Works on Windows, macOS, and Linux

### Compile

```bash
gcc -o gantt main.c
```

### Run

```bash
./gantt
```

On Windows:
```bash
gantt.exe
```

---

## Usage

On launch, choose a mode:

```
Would you like to use the "test" example or "create" your own Gantt Chart?
```

| Command | What it does |
|---|---|
| `test` | Loads a prebuilt 10-task example and displays the chart |
| `create` | Prompts you to enter tasks one by one |
| `edit` | Edit an existing task by name |
| `quit` | Exit the program |

### Creating a task

For each task you enter:
- **Name** - up to 25 characters, use `_` instead of spaces
- **Start month** - 1 (January) to 12 (December)
- **End month** - must be equal to or after the start month
- **Dependencies** - how many other tasks this one depends on, then enter each task number

If a circular dependency is detected after you finish entering tasks, creation is aborted and nothing is saved.

### Critical path

Type `test` after a chart is loaded to run critical path analysis. Enter a starting task number and the program prints the longest dependency chain from that task, for example:

```
Critical Path: Final_Inspection -> Construction_phase -> Permits_Approvals -> Fixture_Selection -> Site_Analysis -> Interior_design
No circular dependencies found. Critical path is valid.
```

---

## Constraints

| Limit | Value |
|---|---|
| Maximum tasks | 10 |
| Maximum task name length | 25 characters |
| Maximum dependencies per task | 10 |

---

## How Circular Dependency Detection Works

Uses a depth-first search algorithm with two tracking arrays:

- `visited[]` - marks tasks that have been fully processed
- `recursionStack[]` - marks tasks on the current active path

If a dependency is encountered that is already on the current recursion stack, a cycle exists. The offending task pair is printed before aborting.

```
Circular dependency detected: Task_B (2) -> Task_A (1)
```

## How Critical Path Works

Recursively explores all dependency chains from a starting task, tracking the current path length. When a longer path is found it replaces the stored best path. Backtracks after each branch so all possible paths are explored. The longest chain found is the critical path.

---

## Authors

King Mbachu and Sebastians Zudie
