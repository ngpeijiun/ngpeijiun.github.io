<h1 style="color: #ccc">Idea</h1>

# Beyond $e$: How Rate Shapes Return Over Infinite Horizon

>   Time does not reward patience with interest. Given an infinite horizon, it rewards it with a power.

<div class="badge">
    <span class="key">Type</span>
    <span class="value">Essay</span>
</div>
<div class="badge">
    <span class="key">Author</span>
    <span class="value">Ng Pei Jiun</span>
</div>
<div class="badge">
    <span class="key">Note Updated</span>
    <span class="value">2026-04-30</span>
</div>

## Introduction

The constant $e$ is defined by the limit:

$$e = \lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n$$

The standard story explains this using compounding frequency: fix an annual rate, increase how often it compounds, and in the limit of continuous compounding, the growth factor approaches $e$.

This essay takes a different angle. Here, $n$ represents the investment horizon, and the per-period rate is $\frac{1}{n}$ &mdash; deliberately tied to the horizon, shrinking as $n$ grows. As the horizon extends without bound, the rate approaches zero. Yet the return does not collapse. It converges to a definite value: $e$.

That tension &mdash; a vanishing rate, a definite return &mdash; is the puzzle at the heart of this essay. Resolving it raises a further question: what happens when the per-period rate is not $\frac{1}{n}$ but $\frac{r}{n}$, for some fixed $r$? The answer changes the destination, and with it, the role that rate plays entirely.

## Compound Interest

Consider an investment over $n$ periods, where each period earns a per-period return of $\frac{1}{n}$. The rate is not fixed &mdash; it is deliberately tied to the horizon, shrinking as $n$ grows. After $n$ periods, the total return is:

$$A = \left(1 + \frac{1}{n}\right)^n$$

As the horizon grows, the per-period rate falls &mdash; yet the total return keeps rising. Watch both columns move in opposite directions:

| Horizon $n$ | Per-period Rate $\frac{1}{n}$ | Total Return $\left(1 + \frac{1}{n}\right)^n$ |
|---:|---|---|
| 1 | 1.000000 | 2.000000 |
| 12 | 0.083333 | 2.613035 |
| 365 | 0.002740 | 2.714567 |
| 31,536,000 | 0.000000032 | 2.718282 |

The per-period rate is approaching zero &mdash; a rate so small that you might expect the return to collapse to 1. Yet the table shows something else: the return keeps rising, seemingly indifferent to the shrinking rate.

As $n \to \infty$, the return converges to a definite value:

$$e = \lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n \approx 2.71828\ldots$$

## The Power of Infinite Patience

Look at the limit again:

$$e = \lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n$$

The table above leaves us with a puzzle. As $n$ grows, the per-period rate $\frac{1}{n}$ keeps shrinking toward zero. If the rate is becoming smaller and smaller, why does the total return not fall back toward 1? The limit shows that something else is growing at the same time: the horizon itself.

That is the key tension inside $\left(1 + \frac{1}{n}\right)^n$. The rate becomes infinitesimally small, but the number of periods becomes infinitely large. One effect weakens growth; the other extends it without bound. In the limit, these two forces balance exactly, and the return converges not to 1 but to $e$.

This is why $e$ can be understood as the **inevitable return of infinite patience**. Even a vanishingly small per-period gain, when tied to an infinitely long horizon in this precise way, still produces a definite outcome. And once that idea is clear, the next question follows naturally: what happens if the shrinking rate is not $\frac{1}{n}$ but $\frac{r}{n}$?

## Compounding at Infinity

The same idea extends naturally when the shrinking per-period rate is not $\frac{1}{n}$ but $\frac{r}{n}$, where $r$ is a fixed scaling factor. Investing for $n$ periods at rate $\frac{r}{n}$ per period gives:

$$A = \left(1 + \frac{r}{n}\right)^n$$

As $n \to \infty$, substitute $m = \frac{n}{r}$:

$$\left(1 + \frac{r}{n}\right)^n = \left(1 + \frac{1}{m}\right)^{mr} = \left[\left(1 + \frac{1}{m}\right)^{m}\right]^{r} \to e^{r}$$

Therefore:

$$\lim_{n \to \infty} \left(1 + \frac{r}{n}\right)^n = e^r$$

So the same story still holds: the per-period rate may shrink toward zero, but an infinite horizon still produces a definite return. The difference is that the return is now $e^r$. The factor $r$ does not replace $e$ with a new base; it only determines which power of $e$ the investment converges to.

| Case | Result | Interpretation |
|---|---|---|
| $r = 1$ | $e$ | Infinite horizon, per-period rate $\frac{1}{n}$ |
| $r = r$ | $e^r$ | Infinite horizon, per-period rate $\frac{r}{n}$ |

$e^r$ is the **inevitable return of infinite patience at scaled rate $r$**. In that sense, $e$ itself is only the special case where $r = 1$. It is not a universal boundary for infinite-horizon return; once the rate changes, the destination changes with it, and the new destination is $e^r$.

This is where the deeper insight appears. Because the return is $e^r$, changing the rate does not change the outcome linearly. It changes the outcome as a power:

- **Halve the rate** — $r \to \frac{r}{2}$, return goes from $e^r$ to $e^{r/2} = \sqrt{e^r}$ — the **square root**
- **Double the rate** — $r \to 2r$, return goes from $e^r$ to $e^{2r} = \left(e^r\right)^2$ — the **square**

| Rate | Infinite-Horizon Return |
|---|---|
| $r \to \frac{r}{2}$ | $e^r \to e^{r/2}$ |
| $r \to 2r$ | $e^r \to e^{2r}$ |

Doubling the rate does not double the return; it squares it. Halving the rate does not halve the return; it takes the square root. Over an infinite horizon, rate is not acting like an ordinary multiplier. It is acting like an exponent.

## Statement

This distils into a single principle:

> Over an infinite horizon, the rate does not multiply the return — it becomes its exponent.

## Conclusion

This essay approached $e$ through the horizon rather than through compounding frequency. With the per-period rate tied to $\frac{1}{n}$ and the horizon growing without bound, the return converges to $e$ — not as the ceiling of a fixed-rate investment, but as the inevitable return of infinite patience at rate $r = 1$. Generalising to $\frac{r}{n}$ makes clear that $e$ is just one point on a curve. Change the rate, and the destination becomes $e^r$.

That generalisation is where the deeper insight lives. When the return is $e^r$, rate does not act as a multiplier. Doubling the rate does not double the return — it squares it. Halving the rate does not halve the return — it takes the square root. Over an infinite horizon, rate has become an exponent.

This is what resolves the tension at the heart of the essay. A rate shrinking to zero against a horizon growing without bound does not cancel out — it transforms. Time does not simply extend growth; it changes the role of rate entirely. Rate stops being a parameter. It becomes a power.
