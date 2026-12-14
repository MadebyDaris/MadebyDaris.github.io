---
title: "Kirin: Compiler Infrastructure You Write in Python"
date: 2026-11-23
description: "A short introduction to Kirin, QuEra's open-source compiler infrastructure for embedded domain-specific languages, and why I think it's worth paying attention to."
tags: ["Compilers", "Quantum Computing", "Kirin", "Python"]
type: post
katex: true
showTableOfContents: true
---

[Kirin](https://github.com/QuEraComputing/kirin) (Kernel Intermediate Representation INfrastructure) is an open-source compiler framework from [QuEra Computing](https://www.quera.com/). It's what QuEra's [Bloqade](https://github.com/QuEraComputing/bloqade) SDK is built on, but it isn't tied to quantum computing. It's a general toolkit for building small, domain-specific languages that live inside Python.

## What it does

The idea is simple: you write a normal Python function, put a decorator on it, and Kirin turns it into a proper compiler IR that you can analyse, rewrite, interpret, or lower to some other target.

{{< figure src="figures/fig1_kirin.svg" alt="Kirin pipeline" caption="Figure 1: A decorated Python function is lowered into SSA IR made of statements from several dialects. Rewrites and analyses work on that IR, and it can then be interpreted or emitted to a back end." >}}

The main pieces:

- **Kernels.** A Python function decorated with a *dialect group* (for example Bloqade's quantum kernels, or my own `@xag_kernel`). Kirin parses the function body and lowers it to IR.
- **SSA IR.** The IR looks a lot like MLIR: statements, blocks, regions, typed SSA values. You can print it and read it.
- **Dialects.** Sets of statements that you can mix and match. Kirin ships with dialects for Python basics, functions, control flow and so on, and you add your own for your domain.
- **Rewrites.** Pattern-based rules and passes to transform the IR, e.g. constant folding, dead code elimination, or your own domain-specific simplifications.
- **Analysis.** An abstract interpretation framework for things like type inference and constant propagation.
- **Interpreter.** Every statement can have a concrete implementation, so you can just *run* a kernel in Python to test it.

## Why it's cool

- **It's all Python.** No C++ build, no TableGen. A new dialect is a few classes. That makes compiler infrastructure accessible to physicists and domain experts, not just compiler engineers.
- **Dialects compose.** A program can mix classical control flow, arithmetic and quantum operations in one IR, and each dialect only has to know about itself.
- **The interpreter comes for free.** Being able to execute the source and the optimised version of a kernel and compare them is a really easy way to test your rewrites.
- **It's used in production.** Bloqade uses it for real neutral-atom quantum programs, so it isn't just a research toy.

## How I'm using it

In [toffoli-oracle](https://github.com/MadebyDaris/toffoli-oracle) I wrote a tiny `xag` dialect (AND, XOR, OR, NOT) so that a quantum oracle can be written as plain Python:

```python
@xag_kernel
def maj_and(a: bool, b: bool, c: bool, d: bool) -> bool:
    return ((a & b) | (a & c) | (b & c)) & d
```

Kirin parses it into SSA IR, a couple of rewrite rules remove the OR statements (an XAG only has AND and XOR), and a small bridge exports the result to the XAG format the optimiser understands. Kirin's interpreter then checks the optimised kernel against the original on all inputs. The whole dialect is about a hundred lines of Python.

## Links

- Kirin: [github.com/QuEraComputing/kirin](https://github.com/QuEraComputing/kirin)
- Bloqade: [github.com/QuEraComputing/bloqade](https://github.com/QuEraComputing/bloqade)
