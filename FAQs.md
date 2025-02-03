1. Why does MrHyDE take almost as long as Trilinos to compile?
> This is due to the explicit template instantiation associated with the autotune feature.  MrHyDE used static FAD types to compute derivatives, which require a fixed number of derivatives at _compile time_.  Thus, older versions of MrHyDE required the user to have different build for different problems if they wanted optimized performance.  The autotuning defines a set of predefined AD types and sleect the one that is most efficient for the problem being solved, including the case where the AD type is set to the ScalarT (double).
2. Do you have a set of examples that I can start from?
> Yes, the regression tests are all examples running MrHyDE for various applications.  They are typically stripped down to solve small problems with few time steps or optimization steps so they run quickly, but any of them can be scaled up to billions of DOFs and thousands of processors.
3. I see that some of the regression tests define source terms or coefficients as strings.  How does this work?
> MrHyDE has a custom interpreter that takes strings and break them down into Directed Acyclic Graphs (DAGs) where the end points of the graphs are things MrHyDE knows about and the edges corresponding to basis mathematical operations, such as plus or cosine.
4. My problem has a small number of parameters, but a large number of outputs.  Therefore, it would be better to use a forward sensitivity propagation method rather than an adjoint. Is this possible?
> MrHyDE does use a forward sensitivity propagation in the multiscale formulation where the derivative of the macro-micro-macro map is required, but forward sensitivity as an outer-loop capability is work in progress.
5. If I add a new physics module, can I couple it with existing modules and will I need to define a new adjoint?
> Yes and no.  The coupling between physics modules is automatically enabled.  Just request the desired variable from the workset (see examples).  The adjoint is also automatically enabled for you.  Current work is underway to enable adjoints for operator split formulations, but the adjoint for fully implicit is already in place.  MrHyDE uses discrete adjoints, so there is no need to define adjoint residuals or Jacobians.
6. Where can I find a list of all of the keywords for the input file?
> Most of the regression tests have a flag in the main block (not in a subblock) called `verbosity'.  Setting the verbosity to 10 or higher will print out all of the settings that are available for the problem you running.  Some problems have more settings available than others.
7. Is there a way to set everything up, but not go into the time stepping and solver phase?  This would be useful to make sure all the settings are configured properly.
> Yes.  Under the `Analysis` block, set `analysis type: dry run`.
8. Why is the assembly time is quite a bit longer when using the multiscale capabilities?
> Simply because it is doing more things.  You can speed this up significantly by increasing the workset size to 100 or larger.  This does require each coarse element in the workset to use the same subgrid model, which can be restrictive when using dynamic adaptive subgrid models.
9. What is the difference between a workset and a group, or boundary group?
> Both worksets and groups are associated with the idea that processing a few elements together in beneficial.  For instance, when using on-node parallelism, e.g., OpenMp or a GPU, the _first_ layer of parallelism is over the elements.  Even without on-node parallelism, processing at least 100 elements together is very useful and efficient.  A group is one such collection of these elements.  A workset prepares and stores the data for the current group that is being processed, or worked on.  If a mesh has 10,000 elements and the workset size is 1000, then there is only only one workset, but 10 groups.  The physics modules only communicate with the workset, which allows them to be agnostic to the actual group of elements that are being processed.  A boundary group is the same concept as a group, but performs calculations only on elements within a given boundary region.  An element can belong to just one group, but more than one boundary group, e.g., elements in a corner.
10. What do you do when trying to diagnose a problem?
> I go back to the simplest regression tests: `regression/thermal/2D_verfication` and `regression/ODE/BWE`.  I turn up the `verbosity` and `debug level` up to 10, and inspect the output.
11. What is the `debug level`?
> The debugger is a useful tool embedded throughout MrHyDE that prints progress to std::cout as the simulation is running.  The higher the number, the more output gets printed.
12. My problem crashed and MrHyDE indicated that I have not allocated enough derivatives.  What does this mean and how do I fix it?  
> MrHyDE uses static FAD types, which have a fixed number of derivatives that is set at compile time.  The default max is 64.  To increase this amount, go into the MrHyDE configure script and modify (or add) the following line: `-D MrHyDE_MAX_DERIVS=64 \`.
Increase this number as high as you need.  Then, recompile MrHyDE.
13. Why does MrHyDE use so many Kokkos parallel for loops?
> This is to enable performance and execution portability.  On a CPU in serial mode (no on-node parallelism), there is no difference between this and a standard C++ for loop.  However, these loops have different, and highly tuned, behavior on other architectures.  If you only intend to run on CPU nodes in serial mode, then you can use standard C++ for loops.  
14. What are the requirements for pushing code changes to MrHyDE?
> We are fairly relaxed about this.  You will need to added to the repository with the proper permissions (email tmwilde@sandia,gov) and make sure all of the regression tests pass before you push.
15. Is it possible to embed ML/SciML algorithms within MrHyDE that are written in Python?
> Yes, in fact it already uses neural network classifiers to predict the optimal subgrid model for dynamic adaptive subgrid modeling.
16. Can MrHyDE incorporate moving meshes, e.g., ALE methods?
> Yes, but this capability has been deprecated due to lack of use.  It would be easy to revive though.
17. What is the difference between an interface and a manager?
> An interface is code that talks to specific Trilinos libraries and typically is the only place in MrHyDE where it uses these libraries.  For example, the discretization interface is the only place in MrHyDE that utilizes Intrepid2 functionality.  A manager implements capabilities local to MrHyDE.  For example, the assembly manager handles all of the functionality associated with constructing residuals and Jacobians for MrHyDE.
18. How do I add a new physics module?
> This is meant to be fairly straightforward.  Copy one of the existing physics modules into new files (both .hpp and .cpp).  Modify these as needed to use the variables you need and the appropriate residuals.  Then, open `MrHyDE/src/physics/physicsImporter.cpp` and add your header file at the top and a "push_back" for your physics modules that appends it to the list of enabled modules.  Nothing else should be required in MrHyDE.
19. How do I add a new time integrator?
> If your time integration method can be represented as a Butcher tableau, then you can do this from the input file. See `MrHyDE/regression/ODE/custom` for an example.  Otherwise, this might be more complicated.
20. My problem is running slowly.  How can I speed it up?
> The first question I would ask is: what part of the code is running slowly?  MrHyDE has solid timer coverage, but this output is turned off by default.  You can enable it by adding `print timers: true` on the same level as `verbosity` and `debug level` in the input file.  Increasing the verbosity to at least 10 will also print the timers.  Keep in mind that some timers are subsets of other timers.
21. How do I add a new regression test?
> Create a new directory under `regression`.  This can be within one of the existing directories or a new one.  The python script that runs the tests is recursive and will find it.  Copy the input files and the `mrhyde.tst` file from an existing test and modify to suit your test.  From the new directory, run the tests, e.g., `python3 ../../runtests.py`.  This will fail, but it will create a file called `mrhyde.log`.  If this output looks correct, move the `.log` file to a `.gold` file.  Your test should now pass.
22. Does MrHyDE have DOxygen documentation?
> Yes. In the configure script, add `-D MrHyDE_BUILD_DOXYGEN=ON` and recompile.  The DOxygen documentation is not comprehensive, but what is there should be useful.
23. I enabled the in situ data compression and now the simulation is taking a long time to initialize.  Did I do something wrong?
> Possibly.  The compression creates a dictionary/library of known transformations and checks each element in the mesh against the existing entries.  This has a complexity of $O(N*M)$ where $N$ is the number of elements in the mesh (on a given processor) and $M$ is the number of entries in the dictionary.  If the information is not compressible, i.e., if each element is unique, then this is an $O(N^2)$ calculation.
24. Can I perform optimization with any time integration method?
> Not yet.  At the moment, we are limited to single stage, single step methods, e.g., `FWE`, `BWE`, and `DIRK-1,2`.  Multi-stage, multi-step, and operator splitting methods (implemented by using multiple physics sets) are still in development.