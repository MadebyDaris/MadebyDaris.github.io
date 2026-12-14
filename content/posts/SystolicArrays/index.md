---
title: "How Systolic Arrays Work"
date: 2026-11-23
description: "A visual walkthrough of systolic arrays: why they exist, what a processing element does, why the inputs have to be skewed, and how a matrix product sweeps across the grid as a wavefront."
tags: ["Computer Architecture", "Systolic Arrays", "Hardware Acceleration", "GEMM"]
type: post
katex: true
showTableOfContents: true
---

Almost every neural network, once you strip the framework away, spends most of its time doing one thing: multiplying matrices. A general matrix multiply (GEMM), $C = A \cdot B$, is a very regular computation. Every output element is a dot product:

$$c_{ij} = \sum_{k=0}^{K-1} a_{ik} b_{kj}$$

The arithmetic itself is cheap. A multiply-accumulate (MAC) on 8-bit integers costs very little silicon and energy. Getting the operands *to* the multiplier is what costs. Fetching a value from DRAM, or even from a big on-chip SRAM, uses far more energy than the multiply that consumes it. This post covers the systolic array, a structure built around that fact. It's the background for my [INT8 GEMM accelerator](https://github.com/MadebyDaris/gemm_int8_acc), which uses a small 4×4 one.

## Kung's idea: pump the data, don't fetch it again

The term comes from H. T. Kung's 1982 paper *Why Systolic Architectures?*. The analogy is the heart: data is pumped rhythmically through a network of simple cells, and each cell does a bit of work on it before passing it on to its neighbour.

{{< figure src="figures/fig1_kung.svg" alt="Conventional processor versus systolic chain" caption="Figure 1: In a conventional design every operand goes back and forth between memory and the processing element. In a systolic design, one fetch feeds a chain of PEs, and each one reuses the value." >}}

The key point is **reuse**. In a matrix product each element of $A$ is used $N$ times and each element of $B$ is used $M$ times. If every use is a fresh memory access, memory bandwidth limits you long before the multipliers do. In a systolic array a value enters once at the edge of the array and is reused by every processing element it passes through.

The structure also has a hardware benefit: every wire is short and only connects neighbours. There's no global bus or crossbar, and nothing on the critical path grows with the array size. That's why it scales so well, from my 16 PEs up to the 65,536 in Google's first TPU.

## The processing element

Each cell, or *processing element* (PE), is very simple. In the *output-stationary* variant used here, each PE does three things every clock cycle:

1. multiply the value coming from the left ($a_{\text{in}}$) by the value coming from above ($b_{\text{in}}$),
2. add the product into a local accumulator,
3. pass $a_{\text{in}}$ to the right and $b_{\text{in}}$ downward, each through one register.

{{< figure src="figures/fig2_pe.svg" alt="Processing element block diagram" caption="Figure 2: An output-stationary PE. The A and B values pass through one register each, and the accumulator keeps the partial sum for one output element. With INT8 inputs the product is 16 bits and the accumulator is 32 bits." >}}

In SystemVerilog the whole thing fits on a screen:

```systemverilog
always_ff @(posedge clk) begin
    a_out <= a_in;              // pass A to the right
    b_out <= b_in;              // pass B down
    if (clear) acc <= '0;       // start of a new output tile
    else       acc <= acc + ACC_W'(a_in * b_in);
end
```

The PE has no control logic. It doesn't know which $k$ it's working on or when the computation started. All of the coordination comes from *when* data shows up at its inputs.

## Putting PEs in a grid

Arrange $n \times n$ PEs in a grid. PE$(r,c)$ will hold $c_{rc}$. Rows of $A$ enter from the left edge, columns of $B$ enter from the top edge, and both move one PE per cycle.

{{< figure src="figures/fig3_array.svg" alt="4x4 systolic array with skewed inputs" caption="Figure 3: A 4×4 output-stationary array. Row r of A is delayed by r cycles and column c of B by c cycles. The grey zeros are the padding that creates the skew." >}}

Note the staircase shape of the inputs. This **skew** is what makes the array work. PE$(r,c)$ needs to receive $a_{rk}$ and $b_{kc}$ **in the same cycle**, for every $k$. If we feed row $r$ starting at cycle $r$ and column $c$ starting at cycle $c$:

- $a_{rk}$ enters row $r$ at cycle $k + r$, then takes $c$ hops to the right. It reaches PE$(r,c)$ at cycle $k + r + c$.
- $b_{kc}$ enters column $c$ at cycle $k + c$, then takes $r$ hops down. It reaches PE$(r,c)$ at cycle $k + r + c$.

Both arrive at $t = k + r + c$. Every pair that should meet does meet, and pairs that shouldn't meet never do. The skew is just a chain of $r$ (or $c$) registers on each input lane. In hardware it's a small shift-register "skew feeder" in front of the array, and it pushes zeros when there is nothing to feed, so idle cycles add $0$ to the accumulators.

## The wavefront

Flip the relation around. At cycle $t$, PE$(r,c)$ is working on index $k = t - r - c$. It's busy when $0 \le k < K$, waiting before that, and done after.

{{< figure src="figures/fig4_wavefront.svg" alt="Three snapshots of the array at cycles 1, 3 and 6" caption="Figure 4: Snapshots of a 4×4 array with K = 4. The active PEs form an anti-diagonal band that sweeps from the top-left corner to the bottom-right corner." >}}

Two numbers follow from this picture:

- **Latency.** The last product, $k = K-1$, reaches the bottom-right PE at $t = (K - 1) + 2(n-1)$. For a 4×4 array that's $K + 5$ cycles after the first feed, plus whatever pipeline latency the memory adds.
- **Utilisation.** While the band fills and drains, some PEs sit idle. The overhead is a fixed $2(n-1)$ cycles per output tile, so it matters a lot for small $K$ and very little for large $K$. Reading the results out of the accumulators (the *drain*) costs some extra cycles too.

## Other ways to keep things stationary

What stays in place is a design choice. The three classic options:

| Dataflow | Stays in the PE | Moves through the array | Example |
|---|---|---|---|
| Output-stationary | partial sum $c_{ij}$ | $A$ and $B$ | this post, my GEMM accelerator |
| Weight-stationary | one weight $b_{kj}$ | activations in, partial sums out | Google TPU v1 |
| Input-stationary | one activation $a_{ik}$ | weights in, partial sums out | some CNN accelerators |

Output-stationary is the easiest to reason about: each PE owns one answer, and the accumulator never moves until the end. Weight-stationary pays off when the same weights are reused across many inputs, as in batched inference, because the weights are loaded once and stay put.

## Trade-offs

Systolic arrays are great at one thing: dense, regular, large matrix products. They're less good at:

- **Small or ragged problems.** Fill and drain overhead dominates when $K$ is small, and dimensions that aren't multiples of the array size have to be padded with zeros.
- **Sparsity.** A zero still takes a full cycle in a PE.
- **Flexibility.** The array's shape is fixed in silicon, so software has to tile every problem to fit it.

None of these matter much for the workloads systolic arrays are built for, which is why they keep showing up in ML hardware.

The [full accelerator](https://github.com/MadebyDaris/gemm_int8_acc) is built around a 4×4 array of these PEs: scratchpads, skew feeders, a controller that tiles larger matrices, and a connection to a RISC-V core. A post on it is coming next.

## References

- H. T. Kung, *Why Systolic Architectures?*, IEEE Computer 15(1), 1982
- N. Jouppi et al., *In-Datacenter Performance Analysis of a Tensor Processing Unit*, ISCA 2017, [arXiv:1704.04760](https://arxiv.org/abs/1704.04760)
- V. Sze, Y.-H. Chen, T.-J. Yang, J. Emer, *Efficient Processing of Deep Neural Networks: A Tutorial and Survey*, Proc. IEEE 2017, [arXiv:1703.09039](https://arxiv.org/abs/1703.09039)
