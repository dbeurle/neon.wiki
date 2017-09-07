A simulation module is everything required for one particular simulation.  Modules can inherit from a previous module and can utilise different simulation procedures.  For example, a structure is heated to a steady-state conditions and then a coupled thermo-mechanical simulation module is run to determine thermal stresses.

Modules must contain information about how to run the simulation:
* [Mesh](https://github.com/dbeurle/neon/wiki/Simulation-modules#mesh) (geometrical discretisation)
* [Linear solver](https://github.com/dbeurle/neon/wiki/Simulation-modules#linear-solvers) options
* [Non-linear solver options](https://github.com/dbeurle/neon/wiki/Simulation-modules#non-linear-solvers)(when applicable)
* Visualisation of approximate solutions
* Solution strategy (transient (dynamic) or steady state (static))
* [Time](https://github.com/dbeurle/neon/wiki/Simulation-modules#time) information

## Mesh

The mesh section is the work-horse of the finite element method.  All the element matrices are computed on the local level and assembled into a system of linear equations.  Each mesh can contain
* Multiple [boundary conditions](https://github.com/dbeurle/neon/wiki/Boundary-conditions)
* A constitutive model
* [A material](https://github.com/dbeurle/neon/wiki/Materials)


## Linear solvers

Often the most computationally expensive portion of the method, the linear solve routine requires a large number of floating point operations.  For this, two major solvers are used; iterative and direct solvers.

### Direct

Direct solvers are regarded as the default option for one, two and small three dimensional simulations.  These solvers are typically more robust than their iterative counterparts, but exhibit poor parallel scaling and often have a high memory cost.  There are three sparse direct solvers available for use
* [`"MUMPS`"] (http://mumps.enseeiht.fr/)
* [`"PaStiX`"] (https://gitlab.inria.fr/solverstack/pastix)
* [`"Direct`"] (https://eigen.tuxfamily.org/dox/group__TopicSparseSystems.html) from Eigen

These are accessed by specifying `"Solver"` and the corresponding solver name as listed above.

### Iterative

Iterative solvers _approximate_ the solution of Ax=b to a specified tolerance.  While direct methods provide the solution of the system to machine precision, or very close to, iterative solvers can trade accuracy for computational speed.  For large 3D simulations, iterative solvers are often preferred due to low memory requirements.  For symmetric positive definite (SPD) matrices, the conjugate gradient (CG) method is often applied.  For non-symmetric matrices, the Bi-CG Stabilised (BiCGStab) algorithm is used in place of the vanilla CG method.

In `neon` the available iterative solvers are chosen based on the matrix properties and are specified with

* `"Iterative"` selects the CG or Bi-CG Stabilised method
* `"IterativeGPU"` - performs the CG method with a CUDA enabled GPU if available

These require the following parameters to be specified

* `"Tolerance"` 2-norm of (A*x - b)
* `"MaxIterations"` The maximum number of iterations before aborting solve routine

Both methods are parallelised, with the GPU version showing good speed up for larger problems.

## Non-linear solvers

The non-linear solver used in `neon` is the Newton-Raphson method, where only converged values are used in the computation of the stress results.  This is sometimes known as the _secant_ Newton-Raphson method.  Two parameters are currently required for the solver, namely
* `"ResidualTolerance"` - The 2-norm of the residual force vector
* "`DisplacementTolerance"` - The 2-norm of the incremental displacement vector

Since the 2-norm measure is used, these are tolerances are unit sensitive and should be adjusted according to the problem and the solver tolerances required.  If these are set too tight, additional linear solves are performed, and if too loose inaccurate results are likely to occur.

## Time

During a static simulation, the time doesn't hold any meaning except to specify a load parameterisation.  This field can be defined by 

* `"Period"` with the total time in the module

Each period must specify a set of increments allowed for the adaptive time step algorithm:

* `"Increments"` which allows specification of the `"Initial"`, `"Minimum"` and `"Maximum"` increment sizes

# Multiple simulation modules

More complex simulations involve chaining modules together, using the results from the previous simulation.  This is handled through the `"Inherits"` field.  This field expects the name of the previous module as a key.  If this module isn't found, then an error is reported.