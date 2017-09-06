Welcome to the neon wiki!

# Introduction

Neon is predominately a non-linear finite element code, written as a research tool with a focus on industrial applications.  Simulations in neon can be specified using a text based input file.  This file is written using the `json` syntax and follows an object orientated approach which reflects the internal structure of the code.

This code is designed from the ground up to use the latest c++ language features.  Neon aims to leverage the ubiquitous multi-core computing architecture with the aid of state-of-the-art linear solvers and compiler optimised linear algebra libraries.  Shared memory parallelisation of the finite element matrix assembly and expensive internal variable update routines have been implemented to complement the parallel direct and iterative linear solvers.

# Creating a simulation

To run a finite element simulation, geometry, material, simulation type and boundary condition information are required.

First start by defining
* A job name
* The number of CPUs available for compute
* [Create the material section](https://github.com/dbeurle/neon/wiki/Materials)
* [Create the simulation module(s)](https://github.com/dbeurle/neon/wiki/Simulation-modules).