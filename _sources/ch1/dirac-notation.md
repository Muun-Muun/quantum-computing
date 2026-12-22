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

# 1.3 Dirac Notation and Linear Algebra

Dirac notation writes vectors with bracket-like symbols such as $|\psi\rangle$. It can look like a secret code at first, but there's no new math in it. It's shorthand for things you already know: column vectors, row vectors, and inner products. Once you're used to it, a page of matrix arithmetic often shrinks to a single line.

## Kets and bras

A **ket** $|\psi\rangle$ is a column vector. A **bra** $\langle\psi|$ is the same vector turned into a row, with every entry replaced by its complex conjugate.

$$
|\psi\rangle = \begin{pmatrix} \alpha \\ \beta \end{pmatrix}
\quad\Rightarrow\quad
\langle\psi| = \begin{pmatrix} \alpha^* & \beta^* \end{pmatrix}
$$

Put a bra and a ket together and you get a *bra-ket*, or bracket. That's the joke: the physicist Paul Dirac split the word in two to name the pieces. Here are the symbols you'll see most, next to their NumPy versions.

| Symbol | Read as | Meaning | NumPy |
| --- | --- | --- | --- |
| $\lvert\psi\rangle$ | ket psi | Column vector | `psi` |
| $\langle\psi\rvert$ | bra psi | Conjugated row vector | `psi.conj()` |
| $\langle\phi\vert\psi\rangle$ | bra-ket | Inner product (a number) | `np.vdot(phi, psi)` |
| $\lvert\psi\rangle\langle\phi\rvert$ | ket-bra | Outer product (a matrix) | `np.outer(psi, phi.conj())` |

## Inner products: how alike are two states?

Multiply a bra by a ket and you get a single number.

$$
\langle\phi|\psi\rangle = \sum_i \phi_i^* \psi_i
$$

**The size of the inner product tells you how alike two states are. It's 1 when they're the same state and 0 when they have nothing in common.**

```{figure} ../figures/fig1_3a_inner_product.png
:alt: Three pairs of arrows with inner products 1, 0.71 and 0
:width: 95%
```

When the inner product is 0, we say the states are **orthogonal**. The classic example is $|0\rangle$ and $|1\rangle$. One measurement is enough to tell two orthogonal states apart perfectly. If they aren't orthogonal, no measurement can do that, however clever it is. In Chapter 3, this is what will protect quantum key distribution from eavesdroppers.

It also gives us a shorter way to write the normalization rule from the last section: $\langle\psi|\psi\rangle = 1$.

:::{warning}
Use `np.vdot` for inner products of quantum states, not `np.dot`, which skips the complex conjugate. With real numbers the two give the same result, so this bug is easy to miss.
:::

## Outer products and projection

Flip the order, ket first and then bra, and you get a matrix instead of a number. The most useful case is $|\phi\rangle\langle\phi|$, built from one state. It's a **projection**: it keeps the part of a vector that lies along $|\phi\rangle$ and throws away the rest.

$$
|\phi\rangle\langle\phi|\,|\psi\rangle = \langle\phi|\psi\rangle\,|\phi\rangle
$$

Think of the shadow a stick casts on the ground when the sun is directly overhead. In the middle drawing above, the yellow strip is the shadow of $|\psi\rangle$ on $|\phi\rangle$. As an example, applying $|0\rangle\langle 0|$ wipes out the $|1\rangle$ part of a state.

$$
|0\rangle\langle 0| = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix},
\qquad
|0\rangle\langle 0|\,(\alpha|0\rangle + \beta|1\rangle) = \alpha|0\rangle
$$

## Switching to another orthonormal basis

A set of length-1 vectors that are all orthogonal to each other, with enough of them to describe every state, is an **orthonormal basis**. The standard choice is $\lbrace|0\rangle, |1\rangle\rbrace$, called the **computational basis**. It isn't the only one, though. These two states form a basis as well:

$$
|+\rangle = \frac{|0\rangle + |1\rangle}{\sqrt{2}}, \qquad
|-\rangle = \frac{|0\rangle - |1\rangle}{\sqrt{2}}
$$

Add up the projections onto every state in a basis and you get the identity matrix, which changes nothing.

$$
\sum_i |i\rangle\langle i| = I
$$

That sounds useless, but it's a handy trick. Slip it in front of a state and you can rewrite the state in any basis you like.

$$
|\psi\rangle = |+\rangle\langle +|\psi\rangle + |-\rangle\langle -|\psi\rangle
$$

The new amplitudes are just inner products with the new basis states. It's like giving someone a street address or GPS coordinates: the place stays put, and only the description changes.

```{code-cell} python
import numpy as np

def projector(phi):
    """The matrix |phi><phi| that projects onto phi."""
    return np.outer(phi, phi.conj())

def amplitudes_in(psi, basis):
    """Amplitudes of psi in a new basis, from inner products."""
    return np.array([np.vdot(b, psi) for b in basis])
```

```{code-cell} python
zero, one = np.array([1, 0], dtype=complex), np.array([0, 1], dtype=complex)
plus, minus = (zero + one) / np.sqrt(2), (zero - one) / np.sqrt(2)
psi = 0.8 * zero + 0.6 * one

amps = amplitudes_in(psi, [plus, minus])
print("identity :\n", np.round(projector(plus) + projector(minus), 3).real)
print("amplitude:", np.round(amps, 3))
print("prob     :", np.round(np.abs(amps) ** 2, 3))
```

In the computational basis, $0.8|0\rangle + 0.6|1\rangle$ is a 64/36 mix. In the $\lbrace|+\rangle, |-\rangle\rbrace$ basis, the same state is almost entirely $|+\rangle$. The odds depend on the basis you look in, and measurement is where those odds turn into actual results.
