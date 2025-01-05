MrHyDE is designed to enable data-informed physics-based predictions by combining inference with modeling and simulation.
There are several ways to incorporate experimental (or synthetic) data into a simulation, but these can be broken down into two classes:
1. **Input data**: information that can be defined as parameters, coefficients, forcing functions, etc.  This is often used along with the `forward` analysis mode.
2. **Output data**: information that the simulation will try to predict and then try to find the parameters that best match the data.  This is usually used in PDE-constrained optimization, stochastic inversion, data-assimilation, etc.  

Incorporating output data in a simulation is described in the [Optimization](https://github.com/sandialabs/MrHyDE/wiki/Optimization) and [Data-Consistent Inversion](https://github.com/sandialabs/MrHyDE/wiki/Data%E2%80%90Consistent-Inversion) pages.  We focus the rest of this page on incorporating input data.

Obviously if the data is simply a scalar, then one can simply define a scalar parameter as described in [Optimization](https://github.com/sandialabs/MrHyDE/wiki/Optimization).  If one has a set of samples for a particular parameter, e.g., the parameter is stochastic and set of samples have been generated elsewhere, one can perform a UQ study using a user-defined set of parameters as described in [Optimization](https://github.com/sandialabs/MrHyDE/wiki/UncertaintyWuantification).  

It is a bit more complicated to incorporate data from a spatially varying field.  MrHyDE assumes that this data is given at *seed* locations in physical space and the values for each element are computed using a nearest neighbor algorithm in `Compadre`.  The seeds are not assumed to be associated with the mesh and can be completely unstructured.  This information needs to be stored in two different files: one for the seeds (physical xyz-locations) and another for the seed data.  For example:

<p align="center">
<img width="665" alt="Screenshot 2025-01-05 at 4 28 06 PM" src="https://github.com/user-attachments/assets/7e239b80-5057-4c8f-92bc-5066c8821f60" />
</p>

These files are actually `mesh_data_rotations.dat` and `mesh_data_pts.dat`.  MrHyDE automatically adds the `.dat` extension to the prefix given in the input file.  This data is then automatically available in the workset, so the physics module just needs to know what to do with it.  For example, the crystal elasticity capability will use these seeds and data to generate a microstructure:

![Ibeam_r4_grains](https://github.com/user-attachments/assets/0bd09047-8797-4b30-ba92-c9de866e391b)

or can be used to import a heterogeneous permeability field:

<p align="center">
<img width="673" alt="Screenshot 2025-01-05 at 4 49 34 PM" src="https://github.com/user-attachments/assets/7ffee35c-5aa0-448f-8fcc-a0f7526b3f6f" />
</p>
