---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---

# 1.1 What Is Quantum Computing?

Quantum computing uses effects from quantum mechanics, such as superposition and interference, to do calculations. It's often sold as "a really, really fast computer," but it doesn't speed up everything. To see what actually changes, let's put a bit and a qubit side by side.

:::{admonition} Watch the video
:class: tip
Prefer to watch first? [Quantum Computing: Why It's Not Just a Faster Computer](https://youtu.be/49jmMhumUC8) covers the main ideas in about three minutes.
:::

## Bits and qubits

A bit is like a light switch. It's on or it's off, and there's nothing in between. A qubit is more like an arrow on a dial, free to point in any direction.

```{figure} ../figures/fig1_1a_bit_vs_qubit.png
:alt: A bit drawn as a switch with two positions, next to a qubit drawn as an arrow that can point in any direction
:width: 90%
```

Pointing right means 0, and pointing up means 1. Any slanted direction is a mix of the two. That mix is called a **superposition**, and it's the topic of [Section 1.2](qubit-and-superposition.md).

The gap widens as you add qubits. Three bits store one of eight patterns, from 000 to 111. To describe three qubits, you need a number for every one of those eight patterns. These numbers are called **amplitudes**, and $n$ qubits need $2^n$ of them.

How much memory would an ordinary computer need to store them all? Each amplitude is a complex number, which takes 16 bytes.

```{code-cell} python
def statevector_gib(n_qubits):
    """Memory (GiB) needed to store every amplitude of n qubits."""
    return 2**n_qubits * 16 / 2**30
```

```{code-cell} python
for n in (10, 30, 40, 50):
    print(f"{n} qubits: {statevector_gib(n):,.6g} GiB")
```

A good laptop can just about handle 30 qubits. At 50, you'd need around 17 million GiB, because every extra qubit doubles the bill.

## Quantum parallelism: do we get every answer at once?

With $2^n$ amplitudes in play, it's tempting to think a quantum computer hands you $2^n$ answers in one go. **It can work on many inputs at once, but a measurement gives you only one answer.** Run a calculation on a superposition of eight inputs, and the moment you measure, one result comes out and the other seven are gone.

```{figure} ../figures/fig1_1b_one_answer.png
:alt: Eight amplitudes pass through interference, and measurement returns a single answer
:width: 90%
```

If you measure right away, you've done no better than picking one of the eight at random. So quantum algorithms do something first: they use **interference**. The amplitudes of wrong answers are made to cancel, and the amplitudes of right answers are made to add up. Designing a quantum algorithm mostly means designing that interference.

## Where quantum computers help, and where they don't

A quantum computer only has an edge on problems where we know how to set up useful interference. Here are some well-known cases.

| Problem | What a quantum computer offers | In this book |
| --- | --- | --- |
| Factoring large numbers | Exponentially faster than the best classical algorithms we know | Chapter 5 |
| Searching an unsorted list | About $\sqrt{N}$ queries instead of about $N$ | Chapter 4 |
| Simulating molecules and materials | A promising fit, since it uses one quantum system to imitate another | Chapter 7 |
| Machine learning | Still unclear whether there's an advantage | Chapter 8 |
| Writing documents, browsing, streaming video | No advantage | – |

So don't picture a replacement for your laptop. Picture something closer to a GPU: a separate device you call on for one particular kind of work.

## A short history, and where things stand

In the early 1980s, Richard Feynman suggested that simulating quantum physics properly would take a computer that is itself quantum. In 1985, David Deutsch worked out a theoretical model of a universal quantum computer. Interest took off in the 1990s, when Peter Shor published his factoring algorithm in 1994 and Lov Grover followed with his search algorithm in 1996.

The biggest obstacle today is errors. Qubits are easily disturbed by their surroundings, so long calculations fall apart. In 2024, a team at Google [combined 101 qubits into a single logical qubit and showed that errors go down as the group gets bigger](https://arxiv.org/html/2408.13687v1). There's still a long way to go. In a 2025 paper, Jens Eisert and John Preskill conclude that [practically useful quantum advantage hasn't been achieved yet](https://arxiv.org/html/2510.19928v2).

:::{note}
You'll often see headlines announcing "quantum advantage." Most of those results come from problems chosen because they're hard for classical computers to imitate, not because anyone needs the answer.
:::

So far our qubit has only been a drawing of an arrow. Next, we'll write it as an equation.
