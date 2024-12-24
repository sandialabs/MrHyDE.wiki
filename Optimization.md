# General Framework

The infrastructure of MrHyDE was designed to reduce the burden for users to be able to access some of the large-scale optimization tools developed within the Rapid Optimization Library (ROL) at Sandia.  By leveraging automatic differentiation tools and an abstract framework for solving multiscale/multiphysics problems, MrHyDE automates the construction of discrete adjoints which can then be used to provide gradient information (or Hessian vector products) which is required for higher-order optimization methods.
A full derivation of the adjoint-based gradient is beyond the intended scope of this wiki, but we will mention a few key aspects that may impact a user:
* For transient problems, the adjoint problems runs backwards in time and needs to be linearized around the state approximation. Thus, the state solutions needs to be available as the adjoint solver progresses. If an adjoint solve is required, MrHyDE automatically stores the full forward solution at each time node. Checkpointing is a common approach to reduce the memory requirements in storing the forward solution, but this is not implemented in MrHyDE.
* The adjoint solve requires the derivative of the forward residual with respect to the state (the Jacobian) and the derivative of the objective function with respect to the state. The gradient calculation also requires the derivative of the forward residual with respect to the active and/or discretized parameters.
* For these discrete adjoints, the Jacobian for the adjoint system is the transpose of the forward Jacobian. MrHyDE assembles the adjoint Jacobian directly by transposing the row and column indices in the scatter step. No transposes are required at the linear algebra level.
* MrHyDE does not support Hessians or Hessian-vector products at this time (future work).
* The adjoint gradients are supported for multi-step time integrators, but not for multi-stage
integrators. This is work in progress.

MrHyDE support several different types of objective functions for optimization and inversion. The general form of the objective function is given by:

<img width="465" alt="Screenshot 2024-12-16 at 5 01 26 PM" src="https://github.com/user-attachments/assets/4492a17f-85f7-449c-bc30-c0d93469a606" />

where $u$ denotes the state variable, $\lambda$ denotes the parameters (discretized or active), $f_i(u,\lambda)$ is a misfit function, $w_i$ is the weight on this misfit function, $R_{i,j}(\lambda)$ is a regularization term, and $\eta_{i,j}$ is the weight on this regularization term. Multiple misfit functions are allowed, but only the weighted average will be optimized.  Multi-objective optimization is not supported at this time. 

# Examples of Objective Functions
## Integrated Response
An integrated response is meant for cases where the simulation produces a scalar QoI (as an integrated quantity) and the user wants to find the model input parameters that force the QoI to match a given target value.  The misfit for an integrated response takes the following form:

where $r(u,\lambda,x)$ is the response function, $\overline{q}$ is a given target value. An example of an integrated response objective is
<img width="673" alt="Screenshot 2024-12-24 at 9 59 45 AM" src="https://github.com/user-attachments/assets/c956c637-aafd-474b-be84-0aea82a39b45" />


## Integrated Control

## Discrete Control

## Sensors

# Examples of Regularization Functions

# Sample Output