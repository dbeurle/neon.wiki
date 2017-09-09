# Classification

Boundary conditions are required for the solution of the underlying boundary value problem (BVP).  These boundary conditions can be roughly split into three classifications:

* Dirichlet
* Neumann
* Robin

In the derivation of the weak form, the Neumann boundary conditions naturally occurs and is hence also known as the _natural_ boundary condition.  In order to solve the BVP, often a Dirichlet condition is required to prevent rigid-body modes and hence is known as an _essential_ boundary condition.

## Dirichlet

Dirichlet conditions prescribe the value(s) of the solution on a nodal point.  These values have a different meaning based on the context of the problem.  In solid mechanics, Dirichlet conditions correspond to prescribed displacements and for the heat equation, they map to the temperature of the nodes.

## Neumann

Neumann boundary conditions specify the gradient on a surface.  This corresponds to tractions for solid mechanics and heat flux for the heat equation.

## Robin

Robin boundary conditions are a mixture between the Dirichlet and Neumann boundary conditions, and can be used to describe natural phenomena such as natural cooling.

# Prescribing loads

Each boundary condition is tied to a mesh in the input mesh file.  These mesh files must have a mesh that matches the `"Name"` field in the boundary condition section.  The `"Type"` field is used to determine the boundary routine to use and must match with the corresponding module, otherwise an error is reported.

For realistic applications, time varying boundary conditions are often a necessity.  Each boundary condition _must_ specify a time and the corresponding prescribed load on the boundary.  For example, a static solution must still specify two times; zero and unity, with the matching initial and final load, for example:

    "Name" : "ZLoad",
    "Type" : "Displacement",
    "Values" : {
        "Time" : [0.0, 1.0],
        "Values" : {
            "z" : [0.0, 1.0e-5]
        }
    }

Here, the direction (or internally - the _degree of freedom_) is specified using the strings `"x"`, `"y"` or `"z"`.  In the future, these could represent a basis other than a Cartesian one.

In order to compare computational results to experimental data, the times entered for the boundary conditions will always be selected by the automatic time step algorithm, even if these are non-optimal.  Time values should appear monotonically (always increasing) and the time is defined as the **step** time, not the entire simulation time.  For times between the specified times, the load will be linearly interpolated.  The `"Time"` field in the simulation module must be as large as the largest time in each boundary condition.

