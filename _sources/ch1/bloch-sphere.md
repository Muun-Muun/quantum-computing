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

# 1.5 The Bloch Sphere

The Bloch sphere shows every possible state of a single qubit as a point on the surface of a ball with radius 1. Two numbers, latitude and longitude, are enough to locate any place on Earth. In the same way, two angles are enough to pin down a qubit.

But wait: a qubit has two complex amplitudes, and that makes four real numbers. Let's see how four becomes two.

## Global and relative phase

You can describe a complex number by its size and its angle. The angle is called the **phase**, and you can picture it as the direction of a clock hand. A qubit has two of these clocks, one for $\alpha$ and one for $\beta$.

```{figure} ../figures/fig1_5a_phases.png
:alt: Turning both clock hands together gives the same state, while turning only one gives a different state
:width: 95%
```

Turn both hands by the same angle, and the whole state gets multiplied by $e^{i\gamma}$. That angle $\gamma$ is the **global phase**. It doesn't change the probabilities in any basis, so physically it's still the same state.

$$
\lvert\langle x|e^{i\gamma}\psi\rangle\rvert^2
= \lvert e^{i\gamma}\rvert^2\,\lvert\langle x|\psi\rangle\rvert^2
= \lvert\langle x|\psi\rangle\rvert^2
$$

Turn only one hand, and the angle between the two changes. That angle is the **relative phase**, and changing it gives you a different state. $|+\rangle$ and $|-\rangle$ differ only by a relative phase of 180 degrees, yet measuring in the $\lbrace|+\rangle, |-\rangle\rbrace$ basis tells them apart every time.

## A qubit in two angles

So, four numbers. Normalization fixes one of them, and the global phase doesn't matter, so we can drop another. That leaves two, which we write as the angles $\theta$ and $\varphi$.

$$
|\psi\rangle = \cos\frac{\theta}{2}\,|0\rangle + e^{i\varphi}\sin\frac{\theta}{2}\,|1\rangle
$$

The angle $\theta$ measures how far down you are from the north pole, and it sets the balance between 0 and 1. The angle $\varphi$ measures how far around the equator you've gone, and it's the relative phase. The point on the ball is

$$
(x, y, z) = (\sin\theta\cos\varphi,\ \sin\theta\sin\varphi,\ \cos\theta)
$$

The height $z$ is the difference between the two probabilities, $p(0) - p(1)$. Near the north pole you'll mostly measure 0, near the south pole mostly 1, and on the equator it's 50/50.

## Six states to know

The three axes meet the surface at six points, and each one has a name.

```{figure} ../figures/fig1_5b_bloch_sphere.png
:alt: The Bloch sphere with ket 0 at the top, ket 1 at the bottom, and four states around the equator
:width: 80%
```

| State | Formula | Position |
| --- | --- | --- |
| $\lvert 0\rangle$ | $\lvert 0\rangle$ | $+z$ (north pole) |
| $\lvert 1\rangle$ | $\lvert 1\rangle$ | $-z$ (south pole) |
| $\lvert +\rangle$ | $(\lvert 0\rangle + \lvert 1\rangle)/\sqrt{2}$ | $+x$ |
| $\lvert -\rangle$ | $(\lvert 0\rangle - \lvert 1\rangle)/\sqrt{2}$ | $-x$ |
| $\lvert +i\rangle$ | $(\lvert 0\rangle + i\lvert 1\rangle)/\sqrt{2}$ | $+y$ |
| $\lvert -i\rangle$ | $(\lvert 0\rangle - i\lvert 1\rangle)/\sqrt{2}$ | $-y$ |

Measure any of the four equator states in the computational basis and you'll get 50/50. In Section 1.2, probabilities alone couldn't tell states like these apart. On the Bloch sphere, each one has its own spot.

```{code-cell} python
import numpy as np

def bloch_vector(psi):
    """Turn a state vector into its point (x, y, z) on the Bloch sphere."""
    a, b = psi / np.linalg.norm(psi)
    c = np.conj(a) * b
    return np.array([2 * c.real, 2 * c.imag, abs(a) ** 2 - abs(b) ** 2])

def state_from_angles(theta, phi):
    """Build a state vector from the two angles."""
    return np.array([np.cos(theta / 2), np.exp(1j * phi) * np.sin(theta / 2)])
```

```{code-cell} python
s = 1 / np.sqrt(2)
states = {
    "0": [1, 0], "1": [0, 1],
    "+": [s, s], "-": [s, -s],
    "+i": [s, 1j * s], "-i": [s, -1j * s],
}
for name, amps in states.items():
    point = bloch_vector(np.array(amps, dtype=complex))
    print(f"|{name}>".ljust(5), np.round(point, 3) + 0.0)

psi = state_from_angles(np.pi / 3, np.pi / 4)
turned = np.exp(0.7j) * psi
same = np.allclose(bloch_vector(psi), bloch_vector(turned))
print("same point after global phase:", same)
```

The last line confirms it: multiplying by a global phase leaves the point exactly where it was.

## Why do orthogonal states sit on opposite sides?

In the flat drawing from Section 1.2, $|0\rangle$ and $|1\rangle$ were 90 degrees apart. On the Bloch sphere they're at opposite poles, 180 degrees apart. **Angles on the Bloch sphere are twice the angles between state vectors, so orthogonal states end up on opposite sides of the ball.** That's also why the formula has $\theta/2$ in it rather than $\theta$.

If $\Theta$ is the angle between two points on the sphere, then

$$
\lvert\langle\phi|\psi\rangle\rvert^2 = \cos^2\frac{\Theta}{2}
$$

At $\Theta = 180^\circ$ this is 0, and at $\Theta = 0^\circ$ it's 1. Check it with $|0\rangle$ and $|+\rangle$, which are 90 degrees apart on the ball: $\cos^2 45^\circ = 0.5$, exactly the 50% chance of getting 0 when you measure $|+\rangle$.

:::{note}
The Bloch sphere only works for one qubit. Two or more qubits can be entangled, and then drawing a separate ball for each one no longer captures the full state.
:::

If a qubit is a point on a ball, then computing means moving that point around. In Chapter 2 we'll meet the tools that move it: quantum gates.
