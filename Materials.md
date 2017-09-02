# Materials

Depending on the simulation procedure (e.g. elasticity or temperature diffusion), different material parameters are required.  These are given in the `Material` section of the input file.  If you're not exactly sure which material parameters are required for a simulation, the code will report an error and let you know what is missing.

In later stages, materials will be referenced by meshes so constitutive models can use the material properties to compute internal variables.  Each material needs to have a unique name, so a mesh can refer to this material.