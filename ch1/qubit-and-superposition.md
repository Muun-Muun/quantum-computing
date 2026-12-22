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

# 1.2 Qubits and Superposition

The state of a qubit is a mix of two basic states: $|0\rangle$, which stands for 0, and $|1\rangle$, which stands for 1. It's a bit like mixing two colors of paint, except that here the amounts can be negative, or even complex numbers. We write it like this:

$$
|\psi\rangle = \alpha|0\rangle + \beta|1\rangle
$$

The symbol $|\ \rangle$ marks a quantum state and is read "ket." For now, think of it as a name tag on an arrow. We'll come back to it in [Section 1.3](dirac-notation.md).

## Superposition: is it 0 and 1 at the same time?

You've probably heard superposition described as "being 0 and 1 at the same time." That isn't exactly wrong, but it's easy to take the wrong way. **A superposition isn't a 0 and a 1 packed in together. It's a single state that points somewhere between $|0\rangle$ and $|1\rangle$.**

Think of northeast on a map. You could call it "north and east at the same time," but really it's just one direction. A superposition is also one definite state, and $\alpha$ and $\beta$ are the coordinates that tell you which way it points.

:::{note}
Superposition is also different from not knowing. If you flip a coin and cover it with your hand, you can't see the result, but it's already heads or tails. A qubit in superposition hasn't settled on either one until you measure it. In Chapter 2, interference will let us see this difference in actual results.
:::

## Probability amplitudes and complex numbers

The numbers $\alpha$ and $\beta$ are called **probability amplitudes**. Despite the name, they aren't probabilities. To get a probability, you square the size of the amplitude. Measure the qubit, and you'll see 0 with probability $\lvert\alpha\rvert^2$ and 1 with probability $\lvert\beta\rvert^2$.

Amplitudes are complex numbers. For $\alpha = a + bi$, the squared size is

$$
\lvert\alpha\rvert^2 = \alpha^*\alpha = a^2 + b^2
$$

where $\alpha^* = a - bi$ is the **complex conjugate**, the same number with the sign of its imaginary part flipped. An amplitude of $0.6i$, for example, gives a probability of $0.36$. So do $0.6$ and $-0.6$.

If they all give the same probability, why keep track of the signs and the $i$'s? Because amplitudes get added together. Add $0.6$ and $-0.6$ and you get zero. Probabilities are never negative, so they can't cancel like that. This is exactly where interference comes from.

## Normalization

A measurement always gives either 0 or 1, so the two probabilities have to add up to 1.

$$
\lvert\alpha\rvert^2 + \lvert\beta\rvert^2 = 1
$$

Take $\alpha = 0.8$ and $\beta = 0.6$. Since $0.64 + 0.36 = 1$, that's a valid qubit. You may recognize the Pythagorean theorem here: it's why the state of a qubit is an arrow of length 1.

```{figure} ../figures/fig1_2a_amplitudes.png
:alt: An arrow of length 1 with horizontal part 0.8 and vertical part 0.6, whose squares add up to 1
:width: 90%
```

Watch out for $0.5$ and $0.5$. They add up to 1, but they aren't valid amplitudes, because their squares only add up to $0.5$. For an even split between 0 and 1, each amplitude has to be $\frac{1}{\sqrt{2}} \approx 0.707$.

$$
|+\rangle = \frac{1}{\sqrt{2}}|0\rangle + \frac{1}{\sqrt{2}}|1\rangle
$$

This state shows up so often that it has its own name, $|+\rangle$, read "plus."

## Building state vectors in code

Write $|0\rangle$ and $|1\rangle$ as vectors, and the state of a qubit becomes a vector too.

$$
|0\rangle = \begin{pmatrix} 1 \\ 0 \end{pmatrix}, \quad
|1\rangle = \begin{pmatrix} 0 \\ 1 \end{pmatrix}, \quad
|\psi\rangle = \begin{pmatrix} \alpha \\ \beta \end{pmatrix}
$$

In Python, all we need is a complex array with two entries. The function below takes any two numbers and scales them so the vector has length 1.

```{code-cell} python
import numpy as np

def make_state(alpha, beta):
    """Build a state vector of length 1 from two amplitudes."""
    psi = np.array([alpha, beta], dtype=complex)
    norm = np.linalg.norm(psi)
    if norm == 0:
        raise ValueError("At least one amplitude must be nonzero.")
    return psi / norm

def probabilities(psi):
    """Square the size of each amplitude to get probabilities."""
    return np.abs(psi) ** 2
```

```{code-cell} python
states = {
    "0.8, 0.6": make_state(0.8, 0.6),
    "1, 1": make_state(1, 1),
    "1, -1": make_state(1, -1),
    "1, 1i": make_state(1, 1j),
}
for name, psi in states.items():
    state, prob = np.round(psi, 3), np.round(probabilities(psi), 3)
    print(f"{name:9s} state={state}  prob={prob}")
```

The last three states all give 50/50 odds, yet their amplitudes are different, so they're different states. Probabilities alone can't tell them apart. For that we need a way to compare the vectors themselves, and that's what Dirac notation is for.
