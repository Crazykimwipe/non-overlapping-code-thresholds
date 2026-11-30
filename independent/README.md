# Independent checks of the finite alphabet range

`residue_check.py` checks lengths 5 through 199. It determines the residue stopping conditions by integer cross-products, scans the alphabet sizes in increasing order, and handles short lengths by the partition recurrence. It reproduces the 21,183 tests in the [threshold paper](../threshold.pdf).

`finite_bridge.py` verifies lengths 9 through 199 using a different bound. Here is how it certifies arbitrarily large alphabets with a single calculation at each length. Use the paper's normalized notation $c=(n-1)/n$, $P=c^{n-2}$, $\Delta=\beta(c)-M$. Let $h$ bound the distance from $c$ to the nearest grid point $s/q$ and put

$$
y=(n-2)h/c,\qquad z=(n-2)/(n-1)^2,\qquad E=\frac{nh^2}{2(1-y)},\qquad W=c/n-E(1+8/z),\qquad K=n(1-2y).
$$

At $h=0$ the simple construction attains the real upper bound. Otherwise suppose $y<1/2$, $W>0$ and $K(2h)^2/2>E$. Integration of $\beta'$ to the nearest grid point gives $\Delta/P\le E$, since $(1+h/c)^{n-2}\le1/(1-y)$. In any exceptional partition the interior terms sum to $F\le8\Delta/z$. Orient the two sides by their last level as in the paper, and write $\lambda$ for the normalized first left size. Then $(M-F)/P\ge W$, and the root penalty satisfies $D/P\ge W(t-\lambda)$.

For $x\ge c-2h$, Bernoulli's inequality gives $nx^{n-2}/P\ge K$. The integrated loss between $c-2h$ and $c$ exceeds $P E$, forcing $t>c-2h$. Integrating from $t$ to $c$ and completing the square gives

$$
E\ge (K/2)(c-t)^2+W(t-\lambda)\ge W(c-\lambda)-W^2/(2K).
$$

Thus the normalized right size $b/q=1-\lambda$ is at most $1/n+E/W+W/(2K)$ in this orientation. It must also be strictly greater than $1/(n-1)$ by the skew-partition bound.

Write $Q=(n-1)(\lfloor n/2\rfloor-1)-1$ and $A=Q+3n$. The verifier uses $h=1/(2A)$ to exclude **all** $q\ge A$. For $Q<q<A$, it takes the exact rounding distance $\min(r,n-r)/(nq)$, with $r=q\bmod n$. Across 59,401 pairs, 17 first splits survive. Each satisfies the two-letter hypothesis, and its quadratic upper bound is at most the best simple code, as certified by integer cross-multiplication. The verifier also constructs a strict improvement at $q=Q$ for each of the 191 lengths.
