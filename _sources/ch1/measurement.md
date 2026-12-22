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

# 1.4 Measurement

Measuring a qubit means reading out a 0 or a 1. A thermometer barely changes the temperature of the water it's in, but a quantum measurement does change the qubit. That's why measurement isn't just a way to look at the answer. It's a step in the computation.

## The Born rule

If you measure a state $|\psi\rangle$, the probability of getting the result $x$ is

$$
p(x) = \lvert\langle x|\psi\rangle\rvert^2
$$

This is the **Born rule**. Since $\langle x|\psi\rangle$ is the amplitude along $|x\rangle$, it says the same thing as [Section 1.2](qubit-and-superposition.md): square the size of the amplitude to get the probability. Measure $0.8|0\rangle + 0.6|1\rangle$ and you'll get 0 with a 64% chance and 1 with a 36% chance.

There's no way to know in advance which one you'll get. Prepare two qubits in exactly the same way, measure them in exactly the same way, and the results can still differ. The probabilities are all we can predict.

## State collapse: what's left after you measure?

**After a measurement, the qubit is in the state that matches the result, and the original amplitudes are gone.** If you saw 0, the qubit is now $|0\rangle$.

```{figure} ../figures/fig1_4a_measurement.png
:alt: Measuring 0.8 ket 0 plus 0.6 ket 1 gives ket 0 with probability 64 percent and ket 1 with probability 36 percent
:width: 90%
```

Measure again right away and you'll get the same result. The qubit is already $|0\rangle$, so the chance of seeing 0 is now 100%. This change is called **state collapse**, and we can write it as a projection:

$$
|\psi\rangle \;\longrightarrow\; \frac{|x\rangle\langle x|\psi\rangle}{\sqrt{p(x)}}
$$

Projecting makes the arrow shorter, so dividing by $\sqrt{p(x)}$ stretches it back to length 1.

Notice what this means: one measurement can't tell you $\alpha$ and $\beta$. All you get is a single 0 or 1. And since the state has already changed, measuring the same qubit again won't tell you anything new.

```{code-cell} python
import numpy as np

def measure(psi, basis, rng):
    """Draw one result with the Born rule and return it with the collapsed state."""
    amps = np.array([np.vdot(b, psi) for b in basis])
    p = np.abs(amps) ** 2
    x = rng.choice(len(basis), p=p / p.sum())
    return x, basis[x]
```

```{code-cell} python
zero, one = np.array([1, 0], dtype=complex), np.array([0, 1], dtype=complex)
psi = 0.8 * zero + 0.6 * one
rng = np.random.default_rng(0)

for trial in range(5):
    first, after = measure(psi, [zero, one], rng)
    second, _ = measure(after, [zero, one], rng)
    print(f"trial {trial}: first={first}, second={second}")
```

The first result varies from trial to trial, but the second always matches the first.

## Measuring in a different basis

"Are you 0 or 1?" isn't the only question a measurement can ask. Change the basis, and you can ask "are you $|+\rangle$ or $|-\rangle$?" instead. The Born rule still works. Just use the new basis states in place of $|x\rangle$.

Here's what happens when we measure $|+\rangle$ both ways.

| Basis | Possible results | Probabilities |
| --- | --- | --- |
| $\lbrace\lvert 0\rangle, \lvert 1\rangle\rbrace$ | 0 or 1 | 50%, 50% |
| $\lbrace\lvert +\rangle, \lvert -\rangle\rbrace$ | $+$ or $-$ | 100%, 0% |

In the first basis, $|+\rangle$ looks like a coin flip. In the second, the result is certain. A coin that randomly landed on 0 or 1 could never do that, so $|+\rangle$ has to be one definite state of its own.

Most real quantum computers can only measure in the computational basis. To measure in another one, you rotate the state with a gate just before measuring. We'll see how in Chapter 2.

## Shots and estimation error

To estimate a probability, prepare the same state many times, measure it each time, and count how often you get 0. Each run is called a **shot**. After $N$ shots, the estimate $\hat{p}$ has a standard error of

$$
\text{standard error} = \sqrt{\frac{p(1-p)}{N}}
$$

```{figure} ../figures/fig1_4b_shots.png
:alt: Six estimates of the probability of 0 settling toward the true value 0.64 as the number of shots grows
:width: 90%
```

Each blue line is one repeat of the same experiment, six in all, and the pale band covers two standard errors on either side. Because of the $\sqrt{N}$, making the error 10 times smaller takes 100 times as many shots. Shots cost time and money on a real quantum computer, so this trade-off will come back in Chapters 7 and 8.

```{code-cell} python
def estimate_p0(psi, shots, rng):
    """Count of 0s in `shots` measurements, their share, and its standard error."""
    p0 = np.abs(psi[0]) ** 2
    zeros = rng.binomial(shots, p0)
    p_hat = zeros / shots
    return zeros, p_hat, np.sqrt(p_hat * (1 - p_hat) / shots)
```

```{code-cell} python
rng = np.random.default_rng(1)
for shots in (100, 10_000, 1_000_000):
    zeros, p_hat, se = estimate_p0(psi, shots, rng)
    print(f"{shots:>9,} shots: p0 = {p_hat:.4f} ± {se:.4f}")
```

With only a few shots, a single number can mislead you. It's better to work out a whole distribution over what the probability might be. Each shot is a yes-or-no result, so the beta-binomial model from Bayesian statistics fits perfectly. Start with the uniform prior $\text{Beta}(1, 1)$, which treats every probability as equally likely. If 0 comes up $k$ times in $N$ shots, the posterior is $\text{Beta}(1+k,\ 1+N-k)$.

```{code-cell} python
def posterior_p0(zeros, shots):
    """Mean and standard deviation of p0 after a uniform prior."""
    a, b = 1 + zeros, 1 + shots - zeros
    mean = a / (a + b)
    return mean, np.sqrt(mean * (1 - mean) / (a + b + 1))
```

```{code-cell} python
for zeros, shots in ((5, 5), (64, 100)):
    mean, sd = posterior_p0(zeros, shots)
    print(f"{zeros}/{shots}: posterior mean = {mean:.3f}, sd = {sd:.3f}")
```

Say you take five shots and get 0 every time. The raw share says the probability is 100%, which is far too confident. The posterior says it's around 0.86, with plenty of room for doubt.

Almost all our amplitudes so far have been real numbers. Once they're complex, an arrow on a flat page isn't enough to draw the state, so next we'll move to the surface of a ball.
