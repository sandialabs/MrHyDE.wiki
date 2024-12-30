# Overview

MrHyDE is designed to allow for rapid development of physics modules with automatic coupling to any existing physics module. This is achieved by having a lightweight and simple format for the physics modules that derives from a common base class. The physics modules are also isolated from the rest of code. Only the physics interface interacts with the physics modules, and the modules themselves only interact with the workset and the function manager.
The MrHyDE repository has a number of physics modules to serve as examples for future users.  Some of the more interesting (or more developed) physics modules live in external repositories and are not open source.  Adding in a new physics module is straightforward and this part of the code rarely changes.

In general, weak formulations of partial differential equations can have three different types of contributions: volumetric, boundary and face. In MrHyDE, we consider general equations of the form

<p align="center">
<img width="242" alt="Screenshot 2024-12-30 at 9 16 35 AM" src="https://github.com/user-attachments/assets/455be02f-5d4a-4ff5-9739-420095f4414f" />
</p>

where $u$ is the solution, $v$ is the test function, and $V$, $B$, and $F$ represent the volumetric, boundary and face contributions respectively. As a concrete example, consider a Poisson equation on some domain $\Omega \subset \mathbb{R}^d$ with mixed (Robin) boundary conditions:

<p align="center">
<img width="243" alt="Screenshot 2024-12-30 at 9 17 18 AM" src="https://github.com/user-attachments/assets/972d875a-42e3-449d-b459-718077ba6f9a" />
</p>

The weak formulation seeks $u\in V = H^1(\Omega)$ such that,

<p align="center">
<img width="382" alt="Screenshot 2024-12-30 at 9 19 36 AM" src="https://github.com/user-attachments/assets/cd3aed7e-4704-4645-8e9b-1fb69238f9f0" />
</p>

for all $v \in V$. While this example is linear, any of the contributions can be nonlinear in $u$. Thanks to the utilization of automatic differentiation, the Jacobian is automatically computed from the residual, regardless of the complexity in residuals.


# Solving Multi-physics Problems
Any number of physics modules can be added to a simulation and solved fully coupled or iteratively.  In this section, we focus on the fully-coupled case and the next section will illustrate the iteratively coupled case.

The key to enabling both of these cases is the workset object.  Worksets span both physics modules and physics sets, which are groups of physics modules.  They always know the latest available solutions for all physics in the problem and can provide this information at the integration points for any variable, e.g.:

# Physics Sets

# Existing Modules