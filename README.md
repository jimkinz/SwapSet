# SwapSet

**Context-oriented execution framework for Z80 systems**

SwapSet is an experimental execution architecture for Z80-based systems that treats register sets as independent execution contexts instead of temporary shared CPU resources.

The project extends the hardware idea behind:

* `EXX`
* `EX AF,AF'`

from two hardware contexts to an arbitrary number of software-defined contexts stored in RAM.

Rather than thinking in terms of:

```text
call → stack → return
```

SwapSet enables:

```text
context → yield → scheduler → another context
```

This creates a lightweight cooperative multitasking and agent-oriented execution model for classic Z80 systems.

---

# Why?

Traditional Z80 programming revolves around:

* stack preservation
* register ownership
* push/pop balancing
* linear execution flow

As projects grow, the mental overhead increases rapidly.

SwapSet explores a different model:

* each context owns its own registers
* contexts are isolated
* switching is explicit
* execution becomes non-linear
* tasks behave like independent agents

The result feels closer to:

* coroutines
* actors
* cooperative multitasking
* object-oriented state machines
* swarm systems

than traditional assembly programming.

---

# Core Idea

Each context is an isolated register set stored in RAM:

```text
[F][A][C][B][E][D][L][H]
```

A context may represent:

* a task
* an object
* a parser state
* a game entity
* a coroutine
* a swarm agent
* a scheduler node
* a virtual CPU

Switching contexts replaces the active register state with another one.

---

# Minimal Example

```asm
MainLoop:
    call SwapSet0
    call Task0

    call SwapSet1
    call Task1

    call SwapSet2
    call Task2

    jr MainLoop
```

Each task works with its own private register state.

No push/pop balancing.
No shared register ownership.
No hidden stack dependencies.

---

# Architectural Model

## Hardware Context Layer

Ultra-fast hardware switching:

```asm
exx
ex af,af'
```

~8T total switching cost.

Acts like an L1 context cache.

---

## Software Context Layer

SwapSet extends the model using RAM-backed contexts:

```text
EXX            -> 2 hardware contexts
SwapSet        -> N software contexts
RAM            -> thousands of possible states
```

This creates a hierarchical context architecture:

```text
L1 -> hardware register banks
L2 -> RAM-backed contexts
L3 -> persistent serialized states
```

---

# Features

* Cooperative multitasking
* Context-oriented execution
* Agent-based computation
* Deterministic scheduling
* Lightweight coroutines
* Explicit execution graphs
* Dynamic task spawning
* Context serialization
* Live state inspection
* Snapshot/rollback mechanics
* Object-like register isolation

---

# What Makes It Different?

SwapSet is NOT:

* a traditional RTOS
* preemptive threading
* stack virtualization
* a VM interpreter

Instead, it changes the execution model itself.

Registers stop being temporary scratch space and become persistent object state.

---

# Performance

## Hardware EXX Switching

```asm
exx
ex af,af'
```

Approximate cost:

```text
8T
```

Extremely fast but limited to two contexts.

---

## SwapSet Software Switching

Typical SP-based switching:

```text
~192T
```

IX/IY-based variants are slower but cleaner and reentrant.

---

# Tradeoffs

| Method   | Speed      | Scalability | Isolation |
| -------- | ---------- | ----------- | --------- |
| push/pop | excellent  | poor        | none      |
| EXX      | ultra-fast | 2 contexts  | good      |
| SwapSet  | slower     | massive     | excellent |

SwapSet prioritizes:

* architectural clarity
* isolation
* scalability
* execution flexibility

over raw instruction throughput.

---

# Potential Applications

## Cooperative Task Scheduling

Multiple independent execution flows:

* UI
* sound
* gameplay
* communication
* timers

---

## Agent Systems / Swarm Intelligence

Each context becomes an autonomous agent.

Applications:

* flood fill
* pathfinding
* simulations
* distributed search
* procedural generation

---

## Parsers and State Machines

Contexts naturally model parser states:

* tokenizer
* expression parser
* formatter
* protocol decoder

---

## Audio Engines

Each PSG voice may own a dedicated context.

---

## Coroutine-style Programming

Execution may jump between unrelated contexts without stack dependency.

---

# Contexts as Objects

SwapSet naturally enables object-like behavior:

```text
same code
different context
different behavior
```

For example:

```asm
call SwapSet0
call DrawObject

call SwapSet1
call DrawObject
```

The code remains identical while behavior changes according to context data.

---

# Philosophy

Traditional assembly programming treats execution as a linear story.

SwapSet treats execution as a world of interacting contexts.

Instead of:

```text
program = sequence
```

SwapSet explores:

```text
program = graph of active states
```

---

# Status

Experimental research project.

The goal is exploration of alternative execution architectures for Z80 systems.

---

# Future Ideas

* Dynamic schedulers
* Context graphs
* Persistent execution snapshots
* Message-passing contexts
* Hybrid EXX + SwapSet scheduling
* Agent pools
* Live context debugging
* Context-based virtual machines
* Swarm execution models

---

# License

MIT / Public Domain / Use it wisely.

---

# Author

Dmytro

ZX Spectrum / Z80 experimental architecture research
