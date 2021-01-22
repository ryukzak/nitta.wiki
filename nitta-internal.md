# NITTA internal

This document aims to engage the reader in the NITTA project internal structure. Therefore, we will leave out the motivation part and go straight to the technical details.

The central points in the project:

- target processor architecture;
- intermediate algorithm representation;
- synthesis method.


## Target processor architecture

From the hardware point of view, the target processor looks very simple if we don't consider how processor units work inside and where we get software for it. A target processor contains:

- The control unit provides control signals for all processor units. Stored software does not need any decoder and contains control signals as is (thank you, NISC).

- A set of processor units (PU) allow processing data, including storing and IO.

- The `signal bus`, which transfers signals from the control unit to all PUs.

- The `value bus`, which includes two components: data and attributes buses.  It is not a real bus on a chip. It is imitation on logical OR (for more detail, see `NITTA.Model.ProcessorUnits`), so when PU is not sending data, it's output should provide zero.

- IO ports, which make a link between target processor environment and processor unit with UI.

The specific configuration of PU set and buses we will call **microarchitecture**.

```text
                                                                               || I
+--------------+       signal bus                                          sclk|| O
| Control Unit +--+----+----+-------+-------+------+-----+----+----+       mosi||
+--------------+  |    |    |       |       |      |     |    |    |       miso|| P
                  |wr  |oe  |addr   |reset  |load  |neg  |oe  |wr  |oe       cs|| o
                  |    |    |       |       |      |     |    |    |           || r
                  v    v    v       v       v      v     v    v    v           || t
                 +-------------+   +----------------------+  +------------+    || s
                 | PU1 :: Fram |   |     PU2 :: Accum     |  | SPI :: SPI +====+/
                 +------+------+   +----------+-----------+  +------------+
                        ^                     ^                    ^
                        |                     |                    |
                        v                     v                    v
                     [================================================] value bus^1
```

Let see how it work on the example: counter. This program executes counter from zero, increases value one time per computational cycle, and sends it by SPI process unit outside of the processor (question about synchronization between computational and data transfer cycles we will consider later).

The following code implement counter on Lua:

```lua
function counter(x1)
    send(x1)
    local x2 = x1 + 1
    counter(x2)
end
counter(0)
```

Each PU is controlled individually and independently from each other. You can see each PU's microprogram in the following table. Each command is directly mapping to control signals. A hardware decoder is not required.

| PC | Fram          | Accum              | SPI     |
|:---|:--------------|:-------------------|:--------|
| 0  | PrepareRead 1 | Nop                | Nop     |
| 1  | Nop           | ResetAndLoad False | Sending |
| 2  | PrepareRead 0 | Nop                | Nop     |
| 3  | Nop           | Load False         | ″       |
| 4  | ″             | Nop                | ″       |
| 5  | ″             | Out                | ″       |
| 6  | Write 1       | Nop                | ″       |
| 7  | Nop           | ″                  | ″       |

All instruction is heavy PU centric and does not have any interpretation outside of the PU context. Instruction is only a readable version of PU control signals. However, that program as a whole can organize the computational process in the entire NITTA processor.

The second part of NI**TTA** architecture is Transport Triggered Architecture, which means that a computational process can be described from a transport point of view. We do it in the next section.

<!-- We have the following points of view: -->

<!-- - an application algorithm representation as a data flow; -->
<!-- - a processor unit as a source and destination of data transfers; -->
<!-- - a network as a transport environment. -->


## Intermediate algorithm representation and execution

Any NITTA program can be represented as a data flow graph (DFG). A DFG represents a computational process by an oriented graph, where nodes represent functions for storing, processing, or IO; edges represent value transfers between functions. Another type of object is not allowed, which means that all values should be represented as functions, including constant.

During a synthesis process, it can be changed several times for:

- preparing an algorithm to executable form (see `BreakLoop`);
- an algorithm adaptation for the microarchitecture (see `ResolveDeadLock`);
- an algorithm optimization for the microarchitecture (see `OptimizaAccum`).

Let see how it works (you can see such a graph in NITTA UI in the more rounded form).


### Initial cyclic graph

Initial DFG is a result of Lua source code translation. Transpiler uses the following rules:

- operators and function call translated to a node in DFG (except function with the `debug` prefix, which used for debugging purpose);
- all edges represent transferring values between functions (e.g., `x1` value transferred two times: as argument of `send` and as operand of `+`), so we need to create aliases for them in the following `<original-name>#<usage-index>` (in our example: `x1` transforms into `x1#1` and `x1#2`);
- all constant in the algorithm should be translated in a constant function (like `const(1)` with output `1#1`), multiple usages of constant should be merged (`1#1`, `1#2`...);
- function arguments should be represented as a `loop` function with the initial value, provided and consumed value at the beginning and end of a computational cycle consequence.

```text
                /----------------------------------\
            x2#1|                                  |
                v                                  |
+-------------------------+       x1#1  +------+   |
| loop(x2#1) = x1#1, x1#2 |------+----->| send |   |
+-------------------------+      |      +------+   |
                                 |                 |
                             x1#2|             x2#1|
                                 |                 |
                                 v                 |
          +----------+ 1#1  +-------------------+  |
          | const(1) |----->| x1#2 + 1#0 = x2#1 |--/
          +----------+      +-------------------+
```


### Executable acyclic graph

To make DFG executable, we need to break all `loop` functions in the algorithm, make the graph acyclic. Of course, we don't forget the history of our `LoopIn` and `LoopOut` functions.

The result is represented on the following scheme:

```text
+------------------------+       x1#1  +------+       +-----------------------------------+
| loopOut() = x1#1, x1#2 |------+----->| send |   /-->| loopIn(x2#1) pair out: x1#1, x1#2 |
+------------------------+      |      +------+   |   +-----------------------------------+
                                |                 |
                            x1#2|             x2#1|
                                |                 |
                                v                 |
+----------+   1#1   +-------------------+        |
| const(1) |-------->| x1#2 + 1#0 = x2#1 |--------/
+----------+         +-------------------+
```

We can describe a process of one computational cycle from the transport point of view. Let do it.

| PC | Transport                    | Fram                  | Accum         | SPI           |
|:---|:-----------------------------|:----------------------|:--------------|:--------------|
| 0  |                              |                       |               |               |
| 1  | `x1`: Fram -> { SPI, Accum } | Source `x1#1`, `x1#2` | Target `x1#2` | Target `x1#1` |
| 2  |                              |                       |               |               |
| 3  | `1#1`: Fram -> Accum         | Source `1#1`          | Target `1#1`  |               |
| 4  |                              |                       |               |               |
| 5  |                              |                       |               |               |
| 6  | `x2#1`: Accum -> Fram        | Target `x2#1`         | Source `x2#1` |               |
| 7  |                              |                       |               |               |

Right now, you can compare this table and table with PU instructions and see their consistency. PU receives the instruction for performing the necessary computational process from the transport point of view. In the next section, we show how the computational process happens across many cycles. How `Loop` function work.


### Computational process on intermediate level

A target processor should repeat an algorithm infinite times, and usually, it is required to transfer data between cycles. `Loop` function allows doing that. At the first computational cycle, the `Loop` function produces an initial value and consumes the new value at the end. On the next cycles, it produces the value from the previous.

```text
                           Cycle 0                                                  Cycle 1

][----------------------+       x1#1  +------+       +---][----------------------+       x1#1  +------+       +---][------...
][op(x2#1) = x1#1, x1#2 |------+----->| send |   /-->| lo][op(x2#1) = x1#1, x1#2 |------+----->| send |   /-->| lo][op(x2#...
][----------------------+      |      +------+   |   +---][----------------------+      |      +------+   |   +---][------...
][                             |                 |       ][                             |                 |       ][      ...
][                         x1#2|             x2#1|       ][                         x1#2|             x2#1|       ][      ...
][                             |                 |       ][                             |                 |       ][      ...
][                             v                 |       ][                             v                 |       ][      ...
][      +----------+ 1#1  +-------------------+  |       ][      +----------+ 1#1  +-------------------+  |       ][      ...
][      | const(1) |----->| x1#2 + 1#0 = x2#1 |--/       ][      | const(1) |----->| x1#2 + 1#0 = x2#1 |--/       ][      ...
][      +----------+      +-------------------+          ][      +----------+      +-------------------+          ][      ...
```

We show `loopOut` and `loopIn` as the original `Loop` function. It is implemented:

- on intermediate level by metadata;
- on target processor by PU internal implementation (e.g., in FRAM both parts are bound to the same address).

Logical simulation can be executed by the following command: `stack build && stack exec nitta -- -l examples/counter.lua`.

| Cycle | x1 | x2 |
|:------|:---|:---|
| 0     | 0  | 1  |
| 1     | 1  | 2  |
| 2     | 3  | 3  |
| 3     | 4  | 4  |


## Transport triggered at compile time

In this section, we will try to connect intermediate algorithm representation and target processor architecture. Before we start, we need to separate compile-time (CT) and run-time (RT) elements for a NITTA processor. All talks about the intermediate level happen on compile time, target processor knows only about hardware and software in the form of control signals (but we show its mnemonics).

In the figure, you can see a computational process from the transport point of view, which happens at compile time. You can see computational cycles and states of the value bus on each processor tick. By `*` we represent providing (one or more) or consuming (only one at once) value by PU.

```text
                             Cycle 0                                   Cycle 1
          ][--0----1----2----3----4----5----6----7--][--0----1----2----3----4----5----6----7--][...
spi out
fram out           **        *                               **        *
accum out          ||        |              *                ||        |              *
                   ||        |              |                ||        |              |
value bus:         ||        |              |                ||        |              |
                   ||        |              |                ||        |              |
accum in:          v|        v              v           x1#1 v|    1#1 v              v
fram in:      x1#1 *v    1#1 *         x2#1 *                *v        *         x2#1 *
spi in:        x1#2 *                                    x1#2 *
```

So, software generation for a NITTA processor looks simple. We need only:

- modify intermediate algorithm representation;
- bound functions of intermediate representation to available processor units;
- scheduling all needed transports within PU and algorithm restrictions.

After that, we will receive something like you can see the table. In the next section, we will try to explain how it happens.

| PC | Transport (CT)               | Fram (CT)             | Fram (RT)     | Accum (CT)    | Accum (RT)         | SPI (CT)      | SPI (RT) |
|:---|:-----------------------------|:----------------------|:--------------|:--------------|:-------------------|:--------------|:---------|
| 0  |                              |                       | PrepareRead 1 |               | Nop                |               | Nop      |
| 1  | `x1`: Fram -> { SPI, Accum } | Source `x1#1`, `x1#2` | Nop           | Target `x1#2` | ResetAndLoad False | Target `x1#1` | Sending  |
| 2  |                              |                       | PrepareRead 0 |               | Nop                |               | Nop      |
| 3  | `1#1`: Fram -> Accum         | Source `1#1`          | Nop           | Target `1#1`  | Load False         |               | ″        |
| 4  |                              |                       | ″             |               | Nop                |               | ″        |
| 5  |                              |                       | ″             |               | Out                |               | ″        |
| 6  | `x2#1`: Accum -> Fram        | Target `x2#1`         | Write 1       | Source `x2#1` | Nop                |               | ″        |
| 7  |                              |                       | Nop           |               | ″                  |               | ″        |
