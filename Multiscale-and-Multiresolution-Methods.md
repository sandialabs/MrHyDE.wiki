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


## Transient Case

### Synchronous Time Integration

### Asynchronous Time Integration