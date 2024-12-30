## General Description
MrHyDE is designed to use heterogeneous computational architectures to enable concurrent multiscale modeling and simulation. The general form of a coupled multiscale system is:

<p align="center">
<img width="250" alt="Screenshot 2024-12-29 at 4 30 57 PM" src="https://github.com/user-attachments/assets/a3e60e42-95cd-4f1a-b1dd-b208986644f6" />
</p>

where $u_c$ denotes the coarse-scale variables and $u_f$ denotes the fine scale variables. Either $F_c$ or $F_f$ may also depend on space and/or time, but we omit this explicit dependence for simplicity.  If we assume that the fine scale variables can be eliminated (preferably locally), then we can solve an equation only involving the coarse scale variables:

<p align="center">
<img width="250" alt="Screenshot 2024-12-29 at 4 32 12 PM" src="https://github.com/user-attachments/assets/c3a03cb3-3840-49b3-b89f-11dd5ecbcb3d" />
</p>

where the notation $h(u_c)$ represents the local nonlinear elimination of the fine scale information, which depends on the current coarse scale state. As we will soon see, this is related to the Schur complement in the case of steady-state linear operators.
At this point, there are two possible interpretations of the coupled system and the reduced system. If the objective is to compute an approximation to 𝑢𝑐 that is informed by the fine scale information, then one interpretation is that this can be obtained by solving the reduced system. However, if the objective is to approximate the fine scale solution that is informed by global information, then we can interpret the reduced system as providing the time evolution of the coarse scale global coupling between fine scale models. The appropriate interpretation is problem dependent.

For simplicity, we will ignore any spatial discretizations throughout this section and proceed as if we are solving coupled systems of ODEs, but in general, all of the use cases involve spatial discretization and are typically based on variational formulations.

To simplify the notation, we will rewrite the reduced system as:

<p align="center">
<img width="250" alt="Screenshot 2024-12-29 at 4 35 14 PM" src="https://github.com/user-attachments/assets/e8edd130-ce84-4fc5-9738-183549c51e71" />
</p>

where $g(u_c)$ represents the time derivative.
The precise form of h(𝑢𝑐) depends on the multiscale formulation, e.g., variational multiscale, homogenization, FE2, etc. In some cases, it may simply be a numerical approximation of $u_f$ given $u_c$, and in other cases it may be a model for the subgrid effects. However, in all cases we refer to h as the Macro-Micro-Macro map, since macro-scale information is sent to the local fine scale (subgrid) models, fine scale information is computed, and a reduced (upscaled) version of this information gets returned to the coarse scale problem (see the following figure).

<p align="center">
<img width="600" alt="MmM map" src="https://github.com/user-attachments/assets/15fe065f-84ba-4cf9-bd58-715cf46cfef6")
</p>

MrHyDE is designed to utilize any type of subgrid model, but the primary demonstration is a multiscale Dirichlet-to-Neumann map which is described in below. MrHyDE also requires the gradient of $h$ with respect to $u_c$ to enable accurate Jacobians for implicit time integration. This is often complicated since $h$ will can depend on $u_c$ either explicitly or implicitly through $u_f$, which depends on $u_c$. Thus, the subgrid models typically compute

<p align="center">
<img width="250" alt="Screenshot 2024-12-29 at 4 41 15 PM" src="https://github.com/user-attachments/assets/20341469-8e5c-4af6-9ba7-9129559d9777" />
</p>

Computing $\partial u_f / \partial u_c$ is the most challenging step.  We first describe it for the steady-state case before moving on to the transient case.

## Steady-state Case
In this section, we focus on solving the following steady-state multiscale system,

<p align="center">
<img width="200" alt="Screenshot 2024-12-29 at 8 23 24 PM" src="https://github.com/user-attachments/assets/639f99e7-e025-4b15-a7c0-aa750a5902d3" />
</p>

which is a simplification of the original coupled system. 
Recall that we assume that the fine scale equation can be localized, so given the current approximation for $u_c$, we can solve

<p align="center">
<img width="200" alt="Screenshot 2024-12-29 at 8 24 32 PM" src="https://github.com/user-attachments/assets/a5d1678c-e17e-4df8-b3dc-6e39f37b5b69" />
</p>

for $u_f$. Note that this does assume that the fine scale solution can be uniquely determined given any coarse scale data, but this is a fairly reasonable assumption. The goal is then to solve the nonlinear coarse scale equation,

<p align="center">
<img width="200" alt="Screenshot 2024-12-29 at 8 25 12 PM" src="https://github.com/user-attachments/assets/9a0d6550-2b15-4bf4-86f3-872497e0db86" />
</p>

for $u_c$. The default procedure in MrHyDE is to use Newton’s method, which, given an
approximation $u_c^{(k)}$, solves

<p align="center">
<img width="275" alt="Screenshot 2024-12-29 at 8 26 17 PM" src="https://github.com/user-attachments/assets/f9ab8d70-bc85-44e0-934c-e951babf68e7" />
</p>

where

<p align="center">
<img width="200" alt="Screenshot 2024-12-29 at 8 26 33 PM" src="https://github.com/user-attachments/assets/cce9b3c7-9117-4491-a518-0985d3f413d0" />
</p>

and we set $_c^{(k+1)} = u_c^{(k)} +\Delta_c$. The iterations continue until a user-prescribed convergence 𝑐𝑐𝑐
tolerance, typically a relative tolerance on the norm of residual, is met. For the sake of simplicity, we will drop the iteration index on 𝑢𝑐 in the remainder of this section.
In order to evaluate the residual, we need to be able to evaluate the Macro-Micro-Macro map, $h(u_c)$. This typically requires the following steps:
1. Either project the coarse scale data, $u_c$, onto the fine scale mesh or simply evaluate $u_c$ at the fine scale quadrature points.
2. Use another Newton-based procedure to solve for $u_f$ . Given an approximation $u_f^{(i)}$ (noting that $i$ is different from the outer Newton solve index $k$), we solve 

<p align="center">
<img width="250" alt="Screenshot 2024-12-29 at 8 39 41 PM" src="https://github.com/user-attachments/assets/d811be30-9f15-4516-a200-aad5cb16ccdd" />
</p>

where

<p align="center">
<img width="200" alt="Screenshot 2024-12-29 at 8 39 55 PM" src="https://github.com/user-attachments/assets/f6010e31-fbf0-41c1-8029-035f951ae08c" />
</p>

and we set $u_f^{(i+1)} = u_f^{(i)} +\Delta_i$. Continue until convergence criteria is met.

3. Project $u_f$ back to the coarse scale or directly use the approximation.

At the discrete level, the projection steps above may involve a matrix-vector product or integrating the solutions against the appropriate test functions. MrHyDE precomputes the coarse scale basis functions at the fine scale quadrature points, so all of these integrals occur at the fine scale.

The coarse scale Jacobian can be written as,

<p align="center">
<img width="350" alt="Screenshot 2024-12-29 at 8 46 25 PM" src="https://github.com/user-attachments/assets/8e05934c-0de9-40b0-85fb-446ca4325db4" />
</p>

Computing $\partial F_c/\partial h$ is typically straightforward, but computing $\partial h/\partial u_c$, i.e., the derivative of the upscaled information with respect to the coarse scale data, requires more work. MrHyDE assumes that the subgrid models will provide $\partial h/\partial u_c$, which can be written as

<p align="center">
<img width="200" alt="Screenshot 2024-12-29 at 8 47 59 PM" src="https://github.com/user-attachments/assets/4492a061-be2c-4289-b01d-1e8767f4a758" />
</p>

The key is computing $\partial u_f/\partial u_c$. To obtain this information, we differentiate the final scale equation with respect to $u_c$,

<p align="center">
<img width="350" alt="Screenshot 2024-12-29 at 8 49 17 PM" src="https://github.com/user-attachments/assets/168e8e18-45c1-488b-9218-cd397a110cfd" />
</p>

We note that $\partial F_f/\partial u_f = J_f$, which we have already computed. In MrHyDE, we store the LU factorization (if using a direct method) or multilevel preconditioner (if using an iterative method) for the last Jacobian in the subgrid Newton solver, and solve

<p align="center">
<img width="200" alt="Screenshot 2024-12-29 at 8 50 17 PM" src="https://github.com/user-attachments/assets/8f41ce32-3137-43b4-a01c-c1be1175182c" />
</p>

which typically involves one additional linear solve per degree-of-freedom in $u_c$. Since the matrix is already assembled and numerically factorized, this sensitivity propagation is typically faster than the actual subgrid nonlinear solve for $u_f$.

## Transient Case
For transient simulations, we consider separately the cases where the nonlinear elimination occurs before or after the discretization in time. If we first discretize the coupled system in time, e.g., with a diagonally implicit RK scheme, and then perform nonlinear elimination to compute each of the stage solutions, then we call this synchronous time integration. Conversely, if the coarse scale and fine scale equations evolve at different time scales, then we might want to pursue a multirate formulation where the fine scale equation uses a different time integrator than the coarse scale equation. We refer to this as asynchronous time integration.

### Synchronous Time Integration
First, we consider the simpler case where we discretize in time and then perform nonlinear elimination. Note that this does imply that both the coarse and fine scale equations evolve at the same rate. Recall that in MrHyDE, time integration schemes are implemented using a Butcher tableau and a BDF formula. Once discretized, we solve a sequence of nonlinear systems

<p align="center">
<img width="271" alt="Screenshot 2024-12-29 at 8 55 36 PM" src="https://github.com/user-attachments/assets/7e5b16b5-806a-47cf-b3b0-83fcd824a5cd" />
</p>

for the stage solutions $z_{f,i}$ and $z_{c,i}$, where $g$ and $m$ involve the current, and possibly previous, stage solutions, and the step solutions are computed using

<p align="center">
<img width="259" alt="Screenshot 2024-12-29 at 8 56 57 PM" src="https://github.com/user-attachments/assets/da22b85e-790d-4365-bac2-50657e8f8ec9" />
</p>

The reduced version of this problem solves

<p align="center">
<img width="289" alt="Screenshot 2024-12-29 at 8 57 18 PM" src="https://github.com/user-attachments/assets/c7c4878c-2667-4d32-80bf-f7a298ad8891" />
</p>

for $z_{c,i}$.

### Asynchronous Time Integration
The asynchronous case is more complicated due to the fact that the coarse and fine scale integrators each have their own time step size, BDF formula and Butcher tableau. In addition, if the fine scale integrator uses a finer step size, then the coarse scale solution needs to be interpolated in time. For simplicity, we describe the solution process assuming we are using a Backward Euler integrator at both the coarse and fine scale, with $M$ substeps at the fine scale. Other variations are implemented and the solution process is similar.

Given $u_{c,n}$, the reduced version of the problem solves

<p align="center">
<img width="305" alt="Screenshot 2024-12-29 at 9 01 02 PM" src="https://github.com/user-attachments/assets/1ee29040-d651-47d1-bb38-8c457b31a8c3" />
</p>

where we have used the fact that the backward Euler scheme is fairly simple to omit $g$ and $m$. Assuming that $u_{f,n}$ is given, we need to time step the fine scale model to obtain $u_{f,n+1}$ and
$\partial u_{f,n+1}/\partial u_{c,n+1}$. We obtain this by taking $M$ subgrid time steps to go from $t_n$ to $t_{n+1}$. To simplify the notation, we set $u_f^{(0)} = u_{f,n}$ and compute

<p align="center">
<img width="339" alt="Screenshot 2024-12-29 at 9 01 48 PM" src="https://github.com/user-attachments/assets/fa447408-481d-4d8b-b0cf-1724aac6525b" />
</p>

where $t^{(k)} = t^{(k)} + k\Delta t_f$ and $p(t^{(k)}, u_{c,n+1})$ denotes the interplant of $u_{c,n+1}$ in time at $t^{(k)}$.  At the
end, we set $u_{f,n+1} = u_f^{(M)}$. To compute $\partial u_{f,n+1} / \partial u_{c,n+1}$, we need to propagate this through the
solution sequence appropriately. For ease of notation, set $v^{(k)} = \partial u_{f}^{(k)}/\partial u_{c,n+1}$. Then we have

<p align="center">
<img width="336" alt="Screenshot 2024-12-29 at 9 02 14 PM" src="https://github.com/user-attachments/assets/9a251341-0b92-4bd0-82b5-1381213ad270" />
</p>

where $v^{(0)} = 0$ and we set $\partial u_{f,n+1}/\partial u_{c,n+1} = v^{(M)}$. 

# Multiscale Hybridized Methods


# Dynamic Adaptive Subgrid Modeling

