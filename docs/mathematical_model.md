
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

In vector notation, the system can be written as:

```math
\dot{x}=x\odot(r+Ax).
```

Here:

- $x=(x_1,\ldots,x_n)^T$ is the population vector.
- $r=(r_1,\ldots,r_n)^T$ contains the intrinsic growth rates.
- $A=(a_{ij})$ is the interaction matrix.
- $a_{ij}$ describes the effect of species $j$ on species $i$.
- $\odot$ denotes component-wise multiplication between vectors.

## 2. Ecological Interpretation

The coefficients have the following interpretation:

- $r_i>0$ means that species $i$ grows in the absence of other species.
- $a_{ij}>0$ represents a positive effect of species $j$ on species $i$.
- $a_{ij}<0$ represents a negative effect.
- $a_{ij}=0$ means that there is no direct interaction between the two species.

The diagonal coefficients $a_{ii}$ typically represent intraspecific density dependence.

Negative diagonal coefficients model self-regulation: as a population grows, competition for limited resources reduces its per-capita growth rate.

The interaction matrix $A$ therefore contains information about both the structure and the strength of the interactions within the ecological community.

## 3. Equilibrium Points

An equilibrium point $x^*$ is a population vector for which all population derivatives vanish.

Consequently, it satisfies:

```math
x_i^*\left(r_i+\sum_{j=1}^{n}a_{ij}x_j^*\right)=0,
\qquad i=1,\ldots,n.
```

An equilibrium is called a coexistence equilibrium if all species have strictly positive populations:

```math
x_i^*>0,
\qquad i=1,\ldots,n.
```

At a coexistence equilibrium, the following condition must hold:

```math
r+Ax^*=0.
```

If the interaction matrix $A$ is invertible, the coexistence equilibrium is uniquely determined by:

```math
x^*=-A^{-1}r.
```

However, the existence of this mathematical solution does not guarantee ecological feasibility.

For the equilibrium to represent a possible ecological community, all its components must be strictly positive.

Therefore, the feasibility condition is:

```math
-A^{-1}r>0,
```

where the inequality is understood component-wise.

## 4. Local Stability

The local stability of an equilibrium is determined by the Jacobian matrix of the vector field.

Let $f(x)$ denote the vector field defining the system:

```math
f_i(x)=x_i\left(r_i+\sum_{k=1}^{n}a_{ik}x_k\right).
```

The entries of its Jacobian matrix are:

```math
J_{ij}(x)
=
\delta_{ij}\left(r_i+\sum_{k=1}^{n}a_{ik}x_k\right)
+x_i a_{ij}.
```

Here, $\delta_{ij}$ is the Kronecker delta:

```math
\delta_{ij}
=
\begin{cases}
1 & \text{if } i=j,\\
0 & \text{if } i\neq j.
\end{cases}
```

At a coexistence equilibrium, the equilibrium condition implies that:

```math
J_{ij}(x^*)=x_i^*a_{ij}.
```

Thus, the Jacobian at the coexistence equilibrium is obtained by multiplying each row of the interaction matrix by the corresponding equilibrium population.

The eigenvalues of this Jacobian determine the local asymptotic stability of the equilibrium, provided that no eigenvalue has zero real part.

In particular:

- If all eigenvalues have strictly negative real parts, the equilibrium is locally asymptotically stable.
- If at least one eigenvalue has strictly positive real part, the equilibrium is unstable.
- If some eigenvalues have zero real part and none have positive real part, linearization alone may not determine stability.

## 5. Ecological Perturbations and Resilience

An ecosystem may be perturbed by environmental changes, external disturbances or the disappearance of one or more species.

Suppose that the system initially lies at a stable coexistence equilibrium $x^*$.

A perturbation changes the initial population vector, producing a new initial condition:

```math
x(0)=x^*+\varepsilon,
```

where $\varepsilon$ represents the perturbation.

The subsequent dynamics determine whether the ecosystem returns to its original equilibrium, approaches a different equilibrium or experiences further population losses.

One of the main experiments in this project will consist of removing a species from the ecosystem.

Removing species $k$ can be modelled by setting its initial population to zero:

```math
x_k(0)=0.
```

The remaining populations initially retain their equilibrium values:

```math
x_i(0)=x_i^*,
\qquad i\neq k.
```

We will investigate whether the removal of one species can cause additional species to disappear.

This phenomenon will be referred to as an extinction cascade.

## 6. Research Objectives

The main objective of this project is to investigate how the interaction structure of an ecological community influences its stability and resilience.

The mathematical and computational analysis will focus on the following questions:

- Under what conditions can an ecological community maintain the coexistence of all its species?
- How does the interaction matrix influence local asymptotic stability?
- How does the structure of the interaction network affect ecosystem resilience?
- Can the removal of a single species trigger secondary extinctions?
- Which species have the greatest impact on the stability of the ecosystem?
- Can local stability indicators predict the consequences of large perturbations?

The model will first be studied theoretically using tools from dynamical systems and linear algebra.

Subsequently, numerical simulations will be developed in Python to investigate ecological communities with an increasing number of interacting species.
