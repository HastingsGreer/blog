@def title = "Pleccatives"
@def rss = "Pleccatives"
@def rss_title = "Pleccatives"
@def rss_pubdate = Date(2026, 12, 11)

Hey, lets do the Pleccative numbers $\mathbb{P}$!

We start with a picture of them from twitter:

\fig{/assets/Pleccative/plecc.png}


and explore their properties.

First of all I'm assuming that the Pleccative number line is closed under addition and multiplication- the twitter picture (extrapolated to infinity) containes every element of $\mathbb{P}$. (If you make a different choice and allow copouts like $1 + \imath 1$
not equal to $n$, $-n$ or  $\imath n$ for any $n \in \mathbb N$ you just get the complex plane with special names for $e^{i\pi / 3}$ and $e^ {2i \pi / 3}$ which is adequately explored all over [youtube](https://www.youtube.com/shorts/RP6hlKQOuzw)

Second, I want the positive ray to be isomorphic to the natural numbers under addition and multiplication, I want 0 to be the additive identity, and 1 to be the multiplicative identity. 

Typically in these explorations addition is tackled first, but I'm actually going to start with multiplication since it has fewer hard choices. Just like multiplication of the positive and negative numbers, or multiplication of complex numbers, I'm going to split the Pleccatives into magnitude (which multiplies as natural numbers) and sign (which multiplies like the group with 3 elements). There is no problem- $2 \times 2 \to 4$, $-1 \times -1 \to \imath 1$, $0 \times \imath 69 \to 0$. We get associativity, identity, and commutivity just from being the product of a group and a commutative monoid.

Addition is a bit funkier. Adding numbers of the same sign is tightly restricted by multiplication: if $2 \times \imath 4 \to \imath 8$, then of course $\imath 4 + \imath 4 \to \imath 8$.  For different signs of equal magnitude, I chose cancellation like different signed integers. $1 + -1 \to 0, 1 + \imath 1 \to 0, \text{and} -1 + \imath 1 \to 0$. What this loses is associativity
 
$$(1 + \imath 1) + -1 \neq 1 + (\imath 1 + -1)$$

We have a ring like structure *(a rong?)* but where ring-likes such as octonions that are associative in addition but not multiplication are pretty common, ringlikes that are associative in multiplication but not addition are pretty alien.

This is enough to set out a well defined set of rules for the Pleccatives. 

Let N stand in for any positive integer, then a Pleccative expression is a literal Pleccative $0$, $N$, $-N$, or $\imath N$, or $(e_1 + e_2)$ or $(e_1 \times e_2)$ where $e_1, e_2$ are Pleccative expressions. Any Pleccative expression can be reduced to a Pleccative number by  recursive evaluation and there's only one order to do so (essentially)

$$
\begin{aligned}
&((1 + -3) + (-4 + \imath7)) \\
&(-2 + (-4 + \imath7)) \\
&(-2 + \imath3) \\
&\imath1
\end{aligned}
\qquad\qquad
\begin{aligned}
&((1 + -3) + (-4 + \imath7)) \\
&((1 + -3) + \imath3) \\
&(-2 + \imath3) \\
&\imath1
\end{aligned}
$$

so equality of Pleccative expressions can be checked by just evaluating them. We can do algebra: if $e_1 = e_2$ then $\exists\, x \in \mathbb{P}$ s.t. $e_1 \to x$ and $e_2 \to x$

therefore $e_1 \times y \Rightarrow x \times y$ and $e_2 \Rightarrow x \times y$ so $e_1 \times y = e_2 \times y$

and finally I can stop writing $\to$ and just $=$ freely.


I'd like to prove at least one property nicely: multiplication distributes

Stated clearly, $\forall\, a, b, c \in \mathbb{P}$

$$a \times (b + c) = (a \times b) + (a \times c)$$

to get a vibe, let's check $a = 1,\ b = -2,\ c = 13$

$$1 \times (-2 + 13) = 11; \quad (1 \times -2) + (1 \times 13) = 11$$


**lemma:** $N \in \mathbb{N}$, i.e. positive then 
 $N \times (a + b) = N \times a + N \times b$

proof:

case $a, b$ same sign:

then by inspection both sides have that sign, and both sides have magnitude $N(|a| + |b|)$ 

case $a, b$ different sign:

wlog assume $|a| > |b|$

by inspection both sides have sign of $a$ and magnitude

$$N (|a| - |b|)$$

**lemma:** $\imath 1 \times (a + b) = \imath 1 \times a + \imath 1 \times b$

proof: by inspection both sides have same magnitude.

let $q$ be the sign of the larger of $a$ or $b$.

both sides have sign $\imath 1 \times q$

**lemma:** $-1 \times (a + b) = -1 \times a + -1 \times b$

proof: likewise

**proof:** distributive: 

in $a \times (b + c)$

break $a$ into sign then magnitude, then use lemmas and associativity of multiplication

I leave to the reader / assert that it is trivial to prove that: addition is commutative, multiplicative and additive identities are unique, additive inverses are _not_ unique. 

If two of a, b, and c share  a sign, then (a + b) + c = a + (b + c)

Pleccative numbers with sqare magnitudes have unique square roots. 

Hang on what the heck was that last one? because that sounds like polynomials might have weird numbers of roots- a guide star for investigation


We can make plecative functions by putting variables into plecative expressions

$$f(q) = 4 \times (q + 17)$$

Then an "equation" to solve is just a pair of functions slapped together with an equals sign, with the solutions being the assignments that make the equation true.

$$
\begin{array}{c|c}
\begin{aligned}
6 \cdot x &= 12 \\
x &= 2
\end{aligned}
&
\begin{aligned}
x \cdot x &= -1 \\
x &= \imath 1
\end{aligned}
\\[1.5em] \hline \\[-0.5em]
\begin{aligned}
x \cdot x + 1 &= 0 \\
x = \imath 1 \quad &\text{or} \quad x = -1
\end{aligned}
&
\begin{aligned}
x + 100 &= 80 \\
x = -20 \quad &\text{or} \quad x = \imath 20
\end{aligned}
\end{array}
$$

So far these are just solved by exhaustive guess and check. There are some surprises about which equations have one vs two solutions! Now, two of these are deeply ominous- if we want a better way to solve equations than guess and check we're gonna have to be incredibly careful, since apparently adding 1 to both sides of an equation is not safe, creating a solution out of thin air.  

The way it works (and this is common in a variety of weird number systems, even the complex numbers) is a swip swapping of implication directions: 

I want to add $\imath 47$ to both sides of an equation.

 $f(x) = g(x)$ implies $f(x) + \imath 47 = g(x) + \imath 47$. 

This can be proven because f(x) and g(x) must both evaluate to some pleccative, and then that number will behave the same way both times it is added to 47. 

However,

$f(x) + \imath 47 = g(x) + \imath 47$ does not imply $f(x) = g(x)$ !

We can do the standard algebraic manipulations (add to both sides and multiply both sides) and will gain solutions but not lose them- we will always have to plug in at the end to find out which solutions were illusory. The manipulations are still worthwhile since they will vastly reduce the number of solutions that need checking. 

To wrap things up, lets solve everyone's favorite polynomial

$(x * x +  (- 2) * x) + 1 = 0$

We would love to factor. 

Well, multiplicaiton is associative
$$(x*x + (-1) * 2 * x) + 1 = 0$$

$$(x*x + (-1) * (x + x)) + 1 = 0$$

$$(x*x + ((-1 * x) + (-1 * x))) + 1 = 0$$

If we ansatz that x is positive, then we get associativity between the three outer terms being added and can


$$(x* (x + - 1) + (-1) * (x + \imath 1))$$

That doesn't lead anywhere. 

Ok, obviously x = 1 is a solution by guess and check.

Plugging in -1

$$((-1) * (-1) + (-2) * (-1)) + 1$$

$$(\imath 1 + \imath 2) + 1 $$

$$\imath 2 $$

ok -1 isn't a solution

Plugging in $\imath 1$

$$((\imath 1 * \imath 1) + (-2 * \imath 1)) + 1 $$
$$(-1  + 2) + 1 $$
$$ 2 $$

Ok, we have ruled out the obvious guesses- how to prove that 1 is the only solution?

First of all, by inspection, if x is 0 or positive, then there is no way for a term in the triple addition to be anything but positive zero or negative, so a solution must also satisfy the ordinary polynomial $x * x - 2x + 1$. This means we only have to rule out negative and pleccative solutions. 

If x is negative, then x * x and (-2) * x are both pleccative, which means their sum is pleccative and has a magnitude of at least 2, which cannot match magnitudes with 1. So x cannot be negative.

If x is pleccative, then x * x is negative and -2 * x is positive, so there will actually be cancellation. We already saw that $\imath1$ doesn't work. What about $\imath 2$ ? 

$$((\imath 2 * \imath 2) + (-2 * \imath 2)) + 1 $$
$$(-4  + 4) + 1 $$
$$ 1 $$

Also not a solution, but starting to have a code smell


$$((\imath 3 * \imath 3) + (-2 * \imath 3)) + 1 $$
$$(-9  + 6) + 1 $$
$$ -2 $$

From here the magnitude will only increase, proving no other solutions in the integers. However it sure looks like there is a solution between $\imath 2$ and $\imath 3$ in the pleccative reals. 

Which I guess we have to define. 

Multiplication: positive real ray times $\mathbb{Z} / 3\mathbb{Z}$ same as before, addition is just addition of magnitudes if signs match, subtraction of magnitudes + largest magnitude picks sign if they don't match.

With that out of the way, time to wrap up this post by thoughtlessly beating the problem with the overwhelming power of modern computing:

```python
def plecprint(x):
    print("+-i"[x[0]] + str(x[1]))

def mul(a, b):
    return ((a[0] + b[0]) % 3, a[1] * b[1])
    

def add(a, b):
    if a[0] == b[0]:
        return (a[0], a[1] + b[1])
    if a[1] > b[1]:
        return (a[0], a[1] - b[1])
    if a[1] < b[1]:
        return (b[0], b[1] - a[1])
    return (0, 0)

def polynomial(x):
    return add(add(mul(x, x), mul((1, 2), x)), (0, 1))
    
```
and then
```python
#repeat our work from earlier

print("1 solves? ")
plecprint(polynomial((0, 1)))
print("-1 solves? ")
plecprint(polynomial((1, 1)))
print("-1 solves? ")
plecprint(polynomial((2, 1)))

solution = (2, 12.5)
score = polynomial(solution)[1]

import random
for _ in range(10000):
    new_solution = (2, random.random() + 2)
    new_score = polynomial(new_solution)[1]
    if new_score < score:
        solution = new_solution
        score = new_score
plecprint(solution)
print(score)
```
```
1 solves? 
+0
-1 solves? 
i2
-1 solves? 
+2
i2.4142217756143336
2.3230621758685288e-05
```

Well, that's $\imath(1 + \sqrt(2))$. Mad world.

Information about LLM usage:

I argued earlier that with modern LLM based OCR being cheaper than water, it would be possible to blog on pen and paper and then scan it in and post with some editting. That is what I've done here, 
but the nagging question is whether this would be destructive to both the thought process and reader experience, as blogging by chatting with an LLM is super destructive to both. While notebook-blogging this, I had a much easier time focussing as expected: however, during the OCR step Claude did catch a typo in the distributive property proof (on paper I wrote $|a| + |b|$ when I meant $N \times (|a| + |b|)$ ). I suspect that if I learned to expect this sort of catch, I could get lazier in thought? Seems harmless but these are paranoid times. The OCR chatlog is here if you want to pry. [lonk](https://claude.ai/share/4029292c-8f64-45fc-a94a-476a58ce8051)

