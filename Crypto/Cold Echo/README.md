# Cold Echo – GlacierCTF Writeup

**Category:** Cryptography  
**Difficulty:** Advanced  
**Flag:** `gctf{th3_1c3_k3pt_th3_r3c31pt}`

## 1. Challenge Overview

The challenge provides an `archive.json` file containing information about a hidden polynomial \(P(x)\) of degree 42 over a finite field.

The field modulus is:

\[
p = 17179869143
\]

We are given several pieces of information:

- 42 echo readings of the form \(P(u)\cdot P(1/u)\).
- A normalization constraint \(P(1)=1\).
- One forward evaluation \(P(89)\).
- An ECDSA signature over a receipt containing the polynomial coefficients.
- A masked flag encrypted using an XOR pad derived from SHA-256 of the receipt.

The objective is to reconstruct the hidden polynomial, reproduce the exact receipt, verify its signature, and finally recover the flag.

## 2. Recovering the Autocorrelation

Instead of directly solving for the polynomial coefficients, I first looked for a way to simplify the quadratic equations.

Let:

\[
P(x)=\sum_{i=0}^{42}p_ix^i
\]

Define the autocorrelation coefficients as:

\[
c_k=\sum_{i=0}^{42-k}p_ip_{i+k}
\]

Using this definition, we can rewrite the product:

\[
P(u)P(1/u)
=
c_0+\sum_{k=1}^{42}c_k(u^k+u^{-k})
\]

This is an important observation.

Although the original expression is quadratic in the unknown polynomial coefficients, it is linear in the autocorrelation coefficients.

Therefore, each echo reading provides one linear equation in:

\[
c_0,c_1,\ldots,c_{42}
\]

There are 42 echo readings, giving 42 equations.

The normalization condition \(P(1)=1\) provides one additional equation:

\[
c_0+2\sum_{k=1}^{42}c_k=1
\]

We now have 43 equations for 43 unknowns.

I solved this system using Gaussian elimination modulo \(p\). The coefficient matrix had full rank 43, meaning the autocorrelation was uniquely determined.

## 3. Spectral Factorization

After recovering the autocorrelation coefficients, we can construct:

\[
Q(x)=P(x)P^*(x)
\]

where:

\[
P^*(x)=x^{42}P(1/x)
\]

Since \(Q(x)\) is self-reciprocal and has degree 84, it can be represented as:

\[
Q(x)=x^{42}q(y)
\]

where:

\[
y=x+\frac{1}{x}
\]

The resulting polynomial \(q(y)\) has degree 42.

To construct it, I used the following recurrence:

\[
V_0=2,\qquad V_1=y
\]

\[
V_k=yV_{k-1}-V_{k-2}
\]

This recurrence expresses \(x^k+x^{-k}\) as a polynomial in \(y\).

After constructing \(q(y)\), I factored it over the finite field \(\mathbb{F}_p\).

Interestingly, it split completely into 42 distinct linear factors.

Each root \(y_j\) gives a quadratic equation:

\[
x^2-y_jx+1=0
\]

Its two solutions are:

\[
r_j,\quad r_j^{-1}
\]

All 42 discriminants \(y_j^2-4\) were quadratic residues in the field.

Therefore, every factor provides two possible roots for the original polynomial.

The polynomial must select exactly one root from each pair:

\[
P(x)=s\prod_{j=1}^{42}(x-\rho_j)
\]

where:

\[
\rho_j\in\{r_j,r_j^{-1}\}
\]

This creates:

\[
2^{42}
\]

possible root combinations.

Directly testing every combination would be computationally expensive.

## 4. Using the Forward Reading

The normalization constraint \(P(1)=1\) determines the scaling factor:

\[
s=\frac{1}{\prod_j(1-\rho_j)}
\]

The forward reading provides another constraint:

\[
P(89)=v
\]

Substituting the expression for \(s\):

\[
\prod_{j=1}^{42}
\frac{89-\rho_j}{1-\rho_j}=v
\]

Now each root pair has two possible contributions.

For each position \(j\), define:

\[
a_j=\frac{89-r_j}{1-r_j}
\]

\[
b_j=\frac{89-r_j^{-1}}{1-r_j^{-1}}
\]

The task is now to select one value from each pair such that their product equals \(v\).

This transforms the problem into a subset-product problem over a finite field.

## 5. Meet-in-the-Middle Attack

Testing all \(2^{42}\) combinations directly is impractical.

Instead, I used a Meet-in-the-Middle approach.

The 42 root pairs were divided into two groups:

- Left half: 21 positions.
- Right half: 21 positions.

Each half contains:

\[
2^{21}=2,097,152
\]

possible combinations.

The approach works as follows:

**Left half:**

1. Enumerate all possible root selections.
2. Calculate the product of their corresponding contributions.
3. Store each product in a lookup table.

**Right half:**

1. Enumerate all possible root selections.
2. Calculate the inverse of each product.
3. Look up the required complementary product in the left-side table.

The matching condition is:

\[
L\cdot R=v
\]

or equivalently:

\[
L=v\cdot R^{-1}
\]

This dramatically reduces the search complexity.

The implementation completed in seconds and produced **243 candidate polynomials**.

This result was expected because:

\[
\frac{2^{42}}{p}\approx256
\]

Therefore, approximately 256 combinations would be expected to satisfy the forward reading by chance.

The 243 candidates were the remaining possibilities that needed further verification.

## 6. Using ECDSA to Identify the Correct Polynomial

The forward reading alone was not enough to identify the original polynomial.

Fortunately, the challenge also provided an ECDSA signature over a receipt containing the polynomial coefficients.

For each of the 243 candidates, I performed the following checks:

1. Reconstructed the polynomial \(P(x)\).
2. Verified all 42 echo readings.
3. Checked the normalization condition \(P(1)=1\).
4. Verified the forward reading \(P(89)=v\).
5. Reconstructed the receipt using the exact required format.
6. Verified its DER-encoded ECDSA signature using P-256 and SHA-256.

The receipt format was:

```text
GLACIER-COLD-ECHO-v1
<batch>
<p> 42
<u reading> × 42
<t> <forward>
<c0> <c1> ... <c42>
```

An important detail was the exact byte representation.

- Every line must end with an LF (`\n`).
- The final line must also end with LF.
- Polynomial coefficients must be listed in ascending order.

Even a small formatting difference would change the SHA-256 digest and cause signature verification to fail.

After checking all candidates, **exactly one polynomial passed the ECDSA signature verification**.

This identified the correct polynomial and allowed me to reconstruct the original receipt.

## 7. Recovering the Flag

The final step was to derive the XOR pad from the reconstructed receipt.

The challenge uses SHA-256 with a specific prefix:

```python
pad = sha256(
    b"cold-echo-flag-pad-v1\n" + msg
).digest()[:len(mask)]
```

Here, `msg` represents the exact reconstructed receipt bytes.

I then XORed the mask with the derived pad:

```python
body = bytes(
    a ^ b for a, b in zip(mask, pad)
)
```

Finally, the result was URL-safe Base64 encoded and wrapped in the flag format:

```python
flag = (
    "gctf{" +
    urlsafe_b64encode(body).rstrip(b"=").decode() +
    "}"
)
```

This successfully revealed the original flag.

## 8. Final Flag

```text
gctf{th3_1c3_k3pt_th3_r3c31pt}
```

## 9. Key Takeaways

- Quadratic polynomial expressions can sometimes become linear by introducing autocorrelation coefficients.
- Spectral factorization transforms polynomial reconstruction into a root-selection problem.
- Meet-in-the-Middle is an effective technique for reducing exponential search complexity.
- A forward polynomial evaluation can reduce millions or billions of possibilities to a manageable candidate set.
- Cryptographic signatures can provide a reliable way to distinguish the correct candidate from mathematically valid alternatives.
- Exact byte formatting matters when reconstructing signed messages and deriving cryptographic hashes.

**Challenge completed!**
