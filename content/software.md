---
title: Software
---

# Software

Tools for checking event logs, exploring software behavior, and planning tasks under constraints. Many support runtime verification: automatically checking recorded or running system behavior against requirements.

**Where to start**

- **Check whether a test log meets your requirements:** [PyContract](#tool-pycontract) lets you write checks in Python; [LogScope](#tool-logscope-python) checks execution logs against specifications.
- **Check event order and deadlines:** [DejaVuMT](#tool-dejavumt) supports checks involving events, data, and time.
- **Check a task plan’s dependencies and resource limits:** [TaskSAT](#tool-tasksat) models, schedules, and verifies task networks.
- **Explore alternative software executions:** [Java PathFinder](/java-pathfinder) is my early work on systematically checking Java program behavior.

[Contact me](/contact) to discuss which approach fits your problem and what would be needed to try it with your data. These are research tools; suitability and integration effort depend on your system.

## Projects · newest first

### DejaVuMT

`Python` · `Temporal logic` · `SMT`

Monitor event traces with first-order temporal logic, extending DejaVu with future and timed operators. Uses Z3 or CVC5 to reason about data and infer constraints on symbolic time bounds.

[Repository ↗](https://github.com/havelund/dejavu-mt)

### TaskSAT

`SMT` · `Task networks`

Model, schedule, and verify task networks with temporal and resource constraints.

[Repository ↗](https://github.com/nasa-jpl/tasksat)

### TaskTree

`Python` · `React` · `Task management`

Organize tasks in an unlimited hierarchy and filter by today, this week, importance, and more. Edit tasks directly in filtered views while keeping the original hierarchy in sync.

[Repository ↗](https://github.com/havelund/tasktree)

### Fuzzing

`Python` · `Test generation`

Generate tests using constraints, including temporal constraints on event sequences.

[Repository ↗](https://github.com/havelund/fuzzing)

### LogScope / C++

`C++` · `Log analysis`

The C++ LogScope project and its repositories.

[Repositories ↗](https://github.com/logscope)

### PyContract

`Python` · `Trace analysis`

Write monitors in Python to check event traces and detect violations of expected behavior.

[Repository ↗](https://github.com/pyrv/pycontract)

### MonAmI

`Python` · `Temporal logic`

Monitoring for First-Order Allen Temporal Logic. I contributed the parser and mentored the work.

[Repository ↗](https://github.com/moraneus/MonAmI)

### F Prime Scala

`Scala` · `Flight software`

A Scala implementation of the F Prime flight software framework.

[Repository ↗](https://github.com/JPLOpenSource/fprime-scala)

### DejaVu

`Temporal logic` · `Monitoring`

Check first-order temporal properties over event streams, using binary decision diagrams to represent observed data.

[Repository ↗](https://github.com/havelund/dejavu)

### nfer

`Scala` · `Event abstraction`

Turn detailed event traces into higher-level intervals that describe patterns of activity.

[Repository ↗](https://github.com/rv-tools/nfer)

### K

`Language design`

K is a textual language for modeling systems and writing formal specifications, combining ideas from programming and modeling languages. Its tools support type checking and use the Z3 SMT solver to check consistency and correctness of models.

[Repository ↗](https://github.com/Open-MBEE/klang/tree/feature/advanced-solver-features)

### Daut

`Scala` · `Data automata`

Combine state machines, temporal operators, and rules to monitor streams of events.

[Repository ↗](https://github.com/havelund/daut)

### LogFire

`Scala` · `Rules`

A rule-based approach to monitoring event streams, built around a variation of the RETE algorithm.

[Repository ↗](https://github.com/havelund/logfire)

### TraceContract

`Scala` · `Event streams`

Specify trace properties with data-parameterized automata and temporal logic in a Scala DSL.

[Repository ↗](https://github.com/havelund/tracecontract)

### LogScope / Python

`Python` · `Log analysis`

A monitoring framework for checking execution logs against specifications.

[Repository ↗](https://github.com/havelund/logscope)

### Java PathFinder 1 (JPF1)

`Java` · `Model checking`

The original Java-to-Promela model checker, with its user guide and papers.

[Project & documentation →](/java-pathfinder)

### Garbage collector refinement

`PVS` · `Proof development`

A mechanized refinement proof for a garbage collection algorithm.

[Repository ↗](https://github.com/havelund/refinement-proof)
