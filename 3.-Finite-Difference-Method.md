## 1. Introduction

The finite-difference method (FDM) is one of the most widely used numerical approaches for solving partial differential equations in wave propagation problems. Its main idea is to replace the continuous spatial and temporal derivatives of the governing equation by discrete approximations defined on a grid.

In this repository, the finite-difference method is used to simulate the propagation of a 2D scalar wavefield in a spatially varying medium.

---
<p align="center">
  <img src="https://github.com/user-attachments/assets/17707ad1-01a0-4fcd-b23a-c09cf975b437" alt="Finite difference schemes" width="85%">
</p>

<p align="center">
  <em>Image Source: <strong>Python Programming and Numerical Methods: A Guide for Engineers and Scientists</strong>, section on finite-difference approximations.</em>
</p>


---

## 2. Governing Equation

The 2D scalar wave equation can be written as:

$$
\frac{\partial^2 u(x,z,t)}{\partial t^2}
= c^2(x,z)
\left(
\frac{\partial^2 u(x,z,t)}{\partial x^2}
+
\frac{\partial^2 u(x,z,t)}{\partial z^2}
\right)
+
s(x,z,t)
$$

where:

- $u(x,z,t)$ is the wavefield
- $c(x,z)$ is the wave velocity
- $s(x,z,t)$ is the source term
- $x$ and $z$ are the spatial coordinates
- $t$ is time

## 3. Spatial and Temporal Discretization

The computational domain is discretized using:

- spatial step: $\Delta x$
- temporal step: $\Delta t$

The wavefield is evaluated at discrete grid points:

$$
u(x,z,t) \rightarrow u_{i,j}^{n}
$$

where:

- $i$ denotes the grid index in the $x$ direction
- $j$ denotes the grid index in the $z$ direction
- $n$ denotes the time step

## 4. Second-Order Time Derivative Approximation

The second derivative with respect to time is approximated using a centered finite difference:

$$
\frac{\partial^2 u}{\partial t^2}
\approx
\frac{u_{i,j}^{n+1} - 2u_{i,j}^{n} + u_{i,j}^{n-1}}{\Delta t^2}
$$

## 5. Second-Order Spatial Derivative Approximation

Using second-order centered finite differences, the spatial derivatives are approximated as:

$$
\frac{\partial^2 u}{\partial x^2}
\approx
\frac{u_{i+1,j}^{n} - 2u_{i,j}^{n} + u_{i-1,j}^{n}}{\Delta x^2}
$$

$$
\frac{\partial^2 u}{\partial z^2}
\approx
\frac{u_{i,j+1}^{n} - 2u_{i,j}^{n} + u_{i,j-1}^{n}}{\Delta x^2}
$$

assuming the same spatial spacing in both directions.

## 6. Discrete Wave Equation

Substituting the finite-difference approximations into the governing equation gives:

$$
\frac{u_{i,j}^{n+1} - 2u_{i,j}^{n} + u_{i,j}^{n-1}}{\Delta t^2}
= c_{i,j}^2
\left[
\frac{u_{i+1,j}^{n} - 2u_{i,j}^{n} + u_{i-1,j}^{n}}{\Delta x^2}
+
\frac{u_{i,j+1}^{n} - 2u_{i,j}^{n} + u_{i,j-1}^{n}}{\Delta x^2}
\right]
+
s_{i,j}^{n}
$$

## 7. Explicit Update Equation

Solving for the future time step $u_{i,j}^{n+1}$:

$$
u_{i,j}^{n+1} = 2u_{i,j}^{n} - u_{i,j}^{n-1} + \Delta t^2 \, c_{i,j}^2 \left [\frac{u_{i+1,j}^{n} - 2u_{i,j}^{n} + u_{i-1,j}^{n}}{\Delta x^2} + \frac{u_{i,j+1}^{n} - 2u_{i,j}^{n} + u_{i,j-1}^{n}}{\Delta x^2}\right] + \Delta t^2 s_{i,j}^{n} 
$$

This is the explicit finite-difference time-marching equation used to update the wavefield.

## 8. Numerical Interpretation

At each time step, the future wavefield is computed from:

- the current wavefield
- the previous wavefield
- the local spatial curvature
- the source contribution

This structure makes the method easy to implement and computationally efficient.

## 9. Stability Condition

The explicit finite-difference method is conditionally stable. A common Courant-type condition for the 2D scalar wave equation is:

$$
\frac{c_{\max} \Delta t}{\Delta x}
\leq
\frac{1}{\sqrt{2}}
$$

where $c_{\max}$ is the maximum wave velocity in the model.

This condition ensures that the numerical time step is sufficiently small relative to the spatial resolution and wave speed.

## 10. Accuracy Considerations

The standard scheme presented above is:

- second-order accurate in time
- second-order accurate in space

Higher-order finite-difference schemes can be introduced to improve numerical accuracy and reduce dispersion.

## 11. Advantages of the Finite-Difference Method

- simple and intuitive implementation
- direct physical interpretation
- efficient for structured grids
- widely used in wave propagation and seismic modeling

## 12. Limitations

- numerical dispersion may appear if the grid is too coarse
- conditional stability requires careful selection of $\Delta t$
- accuracy depends strongly on spatial resolution

## 13. Final Remark

The finite-difference method provides a robust and transparent framework for understanding wave propagation numerically. For educational purposes, it is especially useful because the update equation can be directly interpreted in terms of local wavefield interactions on the grid.