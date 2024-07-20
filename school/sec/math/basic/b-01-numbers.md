<h1 style="color: #ccc">Basic Mathematics</h1>

# Numbers

<div class="badge">
    <span class="key">Type</span>
    <span class="value">Book</span>
</div>
<div class="badge">
    <span class="key">Author</span>
    <span class="value">Serge Lang</span>
</div>
<div class="badge">
    <span class="key">Note Updated</span>
    <span class="value">2026-12-08</span>
</div>

## Introduction

The important thing is to understand the basic concepts and definitions, be at ease with their simpler computational aspects, and then proceed to a more advanced topic.

It should be a source of pleasure to understand why a mathematical result is true—that is, to understand its proof as well as how to use the result in concrete circumstances.

There is no "right" way to do things. Taste differs, and this book is not meant to suppress yours. It is meant to propose some basic mathematical topics, according to my taste. If I am successful, you will agree with my taste, or you will have developed your own.

In organising the properties of numbers, I have found it best to look successively at the integers, rational numbers, and real numbers, at the cost of slight repetition. There are several reasons for this. First, it is a good way to learn certain rules and their consequences in a special context (e.g., associativity and commutativity in the context of integers), and then observe that they hold in more general contexts. This sort of thing happens very frequently in mathematics. Following the sequence from integers to rational numbers to real numbers plants in your mind a pattern that you will encounter again in mathematics. This pattern relates to the extension of one system of objects to a larger system in which more equations can be solved than in the smaller system.

## The Integers

**Natural numbers** are the counting numbers.

$$
1,2,3,\cdots
$$

**Whole numbers** are natural numbers with $0$ included.

$$
0,1,2,3,\cdots
$$

**Integers** are whole numbers and their negatives.

$$
\cdots,-3,-2,-1,0,1,2,3,\cdots
$$

On a number line, $0$ is the **origin**.

**N1.**

$$
0+a = a+0 = a
$$

The additive identity of integers is $0$ and adding $0$ to an integer does not change it.

**N2.**

$$
a+(-a) = 0 \quad \text{and also} \quad -a+a = 0
$$

The additive inverse of an integer $a$ is $-a$ and adding $a$ and $-a$ results in $0$.

## Rules for Addition

**Commutativity.**

If $a,b$ are integers, then

$$
a+b = b+a
$$

The sum of integers remains the same regardless of the order of addition.

**Associativity.**

If $a,b,c$ are integers, then

$$
(a+b) + c = a + (b+c)
$$

The sum of integers remains the same regardless of the way they are grouped.

**N3.**

$$
\text{If} \quad a+b = 0 \text{, then} \quad b=-a \quad \text{and} \quad a=-b
$$

If the sum of two integers is $0$, they are additive inverses of each other.

**N4.**

$$
a = -(-a)
$$

The inverse of the inverse of an integer is the integer itself.

This is a special case of N3: applying N3 to $(-a)+a = 0$ gives $a = -(-a)$.

**N5.**

$$
-(a+b) = -a-b
$$

The negation of a sum of integers is equal to the sum of their negations.

**Proof.**

To prove $-(a+b) = -a-b$, it suffices to show that $(a+b)+(-a-b)=0$, since additive inverses are defined by having sum zero. Indeed,

$$
\begin{aligned}
\text{LHS} & = (a+b) + (-a-b) \\
& = a+b-a-b & \quad & \text{by associativity} \\
& = a-a + b-b & & \text{by commutativity} \\
& = 0
\end{aligned}
$$

$\blacksquare$

**Lemma.**

*If $a,b$ are positive integers, then $a+b$ is also a positive integer.*

**Corollary.**

*If $a,b$ are negative integers, then $a+b$ is negative.*

**Proof.**

We can write $a=-n$ and $b=-m$, where $m,n$ are positive. Therefore,

$$
a+b = -n-m = -(n+m)
$$

Since $n+m$ is positive by the lemma, $a+b$ is negative.

**Practice.**

1.  Prove the following identity.

    $$
    (a-b) + (c-d) = -(b+d) - (-a-c)
    $$

    Solution:

    $$
    \begin{aligned}
    \text{LHS} & = (a-b) + (c-d) \\
    & = a-b+c-d & \quad & \text{by associativity} \\
    & = -b-d+a+c & \quad & \text{by commutativity} \\
    & = (-b-d) + (a+c) & \quad & \text{by associativity} \\
    & = -(b+d) + (a+c) & \quad & \text{by N5} \\
    & = -(b+d) - [-(a+c)] & \quad & \text{by N4} \\
    & = -(b+d) - (-a-c) & \quad & \text{by N5} \\
    & = \text{RHS}
    \end{aligned}
    $$

$\blacksquare$

## Rules for Multiplication

**Commutativity.**

If $a,b$ are integers, then

$$
ab = ba
$$

The product of integers remains the same regardless of the order of multiplication.

**Associativity.**

If $a,b,c$ are integers, then

$$
(ab)c = a(bc)
$$

The product of integers remains the same regardless of the way they are grouped.

**Distributivity.**

If $a,b,c$ are integers, then

$$
a(b+c) = ab+ac \quad \text{and} \quad (a+b)c = ac+bc
$$

Multiplication distributes over addition: multiplying a sum by an integer is the same as multiplying each term by that integer and then adding the products.

**N6.**

$$
1a = a \quad \text{and} \quad 0a = 0
$$

The multiplicative identity of integers is $1$, and multiplying an integer by $1$ does not change it.

**Proof that $0a = 0$.**

Since $0+0=0$, distributivity gives

$$
0a = (0+0)a = 0a+0a
$$

Therefore,

$$
\begin{aligned}
\text{LHS} & = 0a \\
& = 0+0a & \quad & \text{by N1} \\
& = (-(0a)+0a)+0a & & \text{by N2} \\
& = -(0a)+(0a+0a) & & \text{by associativity} \\
& = -(0a)+0a & & \text{since } 0a = 0a+0a \\
& = 0 & & \text{by N2}
\end{aligned}
$$

$\blacksquare$

**N7.**

$$
(-1)a = -a
$$

Multiplying an integer by $-1$ gives its additive inverse.

**Proof.**

To prove that $(-1)a=-a$, it suffices to show that $(-1)a+a=0$.

$$
\begin{aligned}
\text{LHS} & = (-1)a+a \\
& = (-1)a+1a & \quad & \text{by N6} \\
& = ((-1)+1)a & & \text{by distributivity} \\
& = 0a & & \text{by N2} \\
& = 0 & & \text{by N6}
\end{aligned}
$$

$\blacksquare$

**N8.**

$$
-(ab) = (-a)b \quad \text{and} \quad -(ab) = a(-b)
$$

The negation of a product is equal to the product with either factor negated.

**Proof.**

To prove that $-(ab) = (-a)b$, it suffices to show that $ab+(-a)b=0$, since additive inverses are defined by having sum zero. Indeed,

$$
\begin{aligned}
\text{LHS} & = ab+(-a)b \\
& = (a+(-a))b & \quad & \text{by distributivity} \\
& = 0b & & \text{by N2} \\
& = 0 & & \text{by N6}
\end{aligned}
$$

Therefore, by N3, $(-a)b=-(ab)$. The second equality, $a(-b)=-(ab)$, follows similarly.

$\blacksquare$
