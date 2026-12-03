
# Mathematical Model

## 1. Generalized Lotka–Volterra System

We model an ecological community consisting of $n$ interacting species.

Let $x_i(t)$ denote the population density of species $i$ at time $t$.

The dynamics of the system are described by the generalized Lotka–Volterra equations:

```math
\frac{dx_i}{dt}
=
x_i\left(r_i+\sum_{j=1}^{n}a_{ij}x_j\right),
\qquad i=1,\ldots,n.
```

In matrix notation, the system can be written as:

```math
\dot{x}
=
\operatorname{diag}(x)(r+Ax).
```

Here:

- $x=(x_1,\ldots,x_n)^T$ is the population vector.
- $r=(r_1,\ldots,r_n)^T$ contains the intrinsic growth rates.
- $A=(a_{ij})$ is the interaction matrix.
- $a_{ij}$ describes the effect of species $j$ on species $i$.

## 2. Ecological Interpretation

The coefficients have the following interpretation:

- $r_i>0$ means that species $i$ grows in the absence of other species.
- $a_{ij}>0$ represents a positive effect of species $j$ on species $i$.
- $a_{ij}<0$ represents a negative effect.
- $a_{ij}=0$ means that there is no direct interaction between the two species.

The diagonal coefficients $a_{ii}$ typically represent intraspecific density dependence. Negative values model self-regulation: as a population grows, competition for limited resources reduces its per-capita growth rate.

## 3. Equilibrium Points

An equilibrium $x^*$ satisfies:

```math
x_i^*\left(r_i+\sum_{j=1}^{n}a_{ij}x_j^*\right)=0,
\qquad i=1,\ldots,n.
```

An equilibrium is called a coexistence equilibrium if:

```math
x_i^*>0
\qquad \text{for all } i.
```

At such an equilibrium, the following condition holds:

```math
r+Ax^*=0.
```

If $A$ is invertible, the coexistence equilibrium is therefore:

```math
x^*=-A^{-1}r.
```

For the equilibrium to be ecologically feasible, all its components must be strictly positive.

## 4. Local Stability

The local stability of an equilibrium is determined by the Jacobian matrix of the vector field.

For the generalized Lotka–Volterra system, its entries are:

```math
J_{ij}(x)
=
\delta_{ij}\left(r_i+\sum_{k=1}^{n}a_{ik}x_k\right)
+x_i a_{ij}.
```

At a coexistence equilibrium, this simplifies to:

```math
J(x^*)=\operatorname{diag}(x^*)A.
```

The eigenvalues of this matrix determine the local asymptotic stability of the equilibrium, provided that no eigenvalue has zero real part.

In particular, the equilibrium is locally asymptotically stable if all eigenvalues have strictly negative real parts.

## 5. Research Objective

The main objective is to investigate how the interaction structure of an ecological community influences:

- The existence of feasible coexistence equilibria.
- Local asymptotic stability.
- The response to external perturbations.
- The emergence of secondary extinctions.
- The resilience of the ecosystem following species removal.

The model will first be studied theoretically and then explored through numerical simulations.
