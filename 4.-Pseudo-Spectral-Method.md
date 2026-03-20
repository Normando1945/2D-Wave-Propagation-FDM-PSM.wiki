## 1. Introduction

The pseudo-spectral method (PSM) is a high-accuracy numerical technique for solving partial differential equations, especially when accurate spatial derivatives are required. Instead of approximating derivatives by local finite differences, the pseudo-spectral approach computes them in the Fourier domain.

In this repository, the pseudo-spectral method is used to improve the spatial accuracy of the 2D wave propagation simulation.


---
<p align="center">
  <img src="https://github.com/user-attachments/assets/b290b5c4-3e77-49c1-84a9-3e2397b7d3f2" alt="Finite difference schemes" width="60%">
</p>



---

## 2. Governing Equation

The 2D scalar wave equation is:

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

## 3. Main Idea of the Pseudo-Spectral Method

The key idea is that differentiation in physical space becomes multiplication in Fourier space.

If $\hat{u}(k_x,k_z,t)$ is the Fourier transform of $u(x,z,t)$, then:

$$
\mathcal{F}
\left[
\frac{\partial u}{\partial x}
\right]
= ik_x \hat{u}
$$

$$
\mathcal{F}
\left[
\frac{\partial^2 u}{\partial x^2}
\right]
= -k_x^2 \hat{u}
$$

Similarly, in the $z$ direction:

$$
\mathcal{F}
\left[
\frac{\partial^2 u}{\partial z^2}
\right]
= -k_z^2 \hat{u}
$$

Thus, the Laplacian in Fourier space is:

$$
\mathcal{F}
\left[
\nabla^2 u
\right]
= -(k_x^2 + k_z^2)\hat{u}
$$

## 4. Spatial Derivatives in Fourier Space

The second spatial derivatives are obtained as:

$$
\frac{\partial^2 u}{\partial x^2}
= \mathcal{F}^{-1}
\left[
-k_x^2 \hat{u}
\right]
$$

$$
\frac{\partial^2 u}{\partial z^2}
= \mathcal{F}^{-1}
\left[
-k_z^2 \hat{u}
\right]
$$

and therefore:

$$
\nabla^2 u
= \mathcal{F}^{-1}
\left[
-(k_x^2 + k_z^2)\hat{u}
\right]
$$

## 5. Time Discretization

The pseudo-spectral method in this context usually combines:

- spectral derivatives in space
- finite differences in time

The second derivative in time is still approximated by:

$$
\frac{\partial^2 u}{\partial t^2}
\approx
\frac{u^{n+1} - 2u^{n} + u^{n-1}}{\Delta t^2}
$$

## 6. Discrete Update Equation

Using the pseudo-spectral representation of the Laplacian, the time-marching equation becomes:

$$
u^{n+1}
= 2u^{n} - u^{n-1} + \Delta t^2 \, c^2(x,z)\,\nabla^2 u^{n} + \Delta t^2 s^{n}
$$

where the Laplacian is computed by:

$$
\nabla^2 u^{n} = \mathcal{F}^{-1}\left[-(k_x^2 + k_z^2)\hat{u}^{n}\right]
$$

Thus, the full update can be written as:

$$
u^{n+1} = 2u^{n}-u^{n-1}+\Delta t^2 \, c^2(x,z)\,\mathcal{F}^{-1}\left[-(k_x^2 + k_z^2)\hat{u}^{n}\right]+\Delta t^2 s^{n}
$$

## 7. Numerical Procedure

At each time step, the method proceeds conceptually as follows:

1. Transform the current wavefield $u^{n}$ into Fourier space
2. Multiply by $-(k_x^2 + k_z^2)$ to obtain the Laplacian in spectral form
3. Apply the inverse Fourier transform
4. Update the wavefield in time using the explicit time-stepping formula

## 8. Why It Is Called Pseudo-Spectral

The method is called *pseudo-spectral* because the solution is represented on a grid in physical space, but the spatial derivatives are computed using spectral operations in Fourier space.

This combines the convenience of grid-based methods with the high accuracy of spectral differentiation.

## 9. Advantages of the Pseudo-Spectral Method

- very high spatial accuracy
- reduced numerical dispersion compared with low-order finite differences
- efficient implementation using FFT algorithms
- excellent for smooth wavefields and periodic-type numerical formulations

## 10. Limitations

- usually assumes periodicity in the spectral transform unless special boundary treatments are introduced
- may be less straightforward near complex boundaries
- still requires appropriate time-step selection for stability

## 11. Stability Considerations

Although the spatial derivatives are computed spectrally, the time integration remains explicit in many implementations. Therefore, the time step must still satisfy a stability restriction depending on:

- maximum velocity
- spatial discretization
- highest represented wavenumbers

In practice, $\Delta t$ must be selected carefully to avoid numerical instability.

## 12. Comparison with Finite Differences

Compared with standard finite-difference methods:

- the pseudo-spectral method is generally more accurate in space
- it often requires fewer grid points per wavelength
- it can better reduce dispersion errors
- however, it may be more sensitive to boundary treatment and model assumptions

## 13. Final Remark

The pseudo-spectral method is especially valuable in wave propagation problems because of its excellent spatial accuracy. In educational terms, it provides a powerful example of how Fourier analysis can be used not only for signal processing, but also for solving differential equations numerically.