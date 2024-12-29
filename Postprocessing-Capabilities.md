Extracting meaningful data from a simulation to provide insights to a user is critical if the computational model is to be used for anything meaningful. MrHyDE provides a variety of mechanisms for extracting data from the simulation as it is running, i.e., without requiring the state solution to be stored throughout the simulation. These capabilities are described in the following sections

# Visualization
As previously mentioned, MrHyDE uses the Exodus data format for both mesh import and for data export. The Panzer STK interface is the primary mechanism for writing data to an Exodus file. By default, this output is stored in output.exo, but this file name can be changed by modifying the appropriate option in the “Postprocess” sublist in the input file:

<p align="center">
<img width="710" alt="Screenshot 2024-12-29 at 12 44 54 PM" src="https://github.com/user-attachments/assets/8ead410f-7e6c-404f-8a84-b4502570d96b" />
</p>

The exodus file can contain arbitrary data on the nodes of the mesh, which get linearly interpolated in the volume of the element, or at the cell-centers, which are represented as piecewise constants over the mesh. While nodal interpolations are well-suited for the solutions that use the lowest order HGRAD basis functions, they are less appropriate for most of the other discretizations. For now, MrHyDE only plots the cell average for the solutions that use HDIV, HCURL, HVOL and HFACE basis functions. Exodus and STK have recently added the ability to visualize both edge and face data, but this is not enabled in MrHyDE yet.
If visualization is enabled, then several cell and nodal fields are added automatically, e.g., the state variables, the cell number, the processor number, etc. The one type of variable that is not automatically added is HFACE. These are more expensive to compute, so the user needs to explicitly request this feature using:

<p align="center">
<img width="706" alt="Screenshot 2024-12-29 at 12 44 45 PM" src="https://github.com/user-attachments/assets/d86312ad-edb8-4fb6-9fa6-c8c8c69f25a8" />
</p>

While the data that can be visualized at the nodes is quite limited, there is virtually no limit on the data that can be visualized at the cell centers. This is because MrHyDE can evaluate arbitrary functions at the volumetric integration points, through the function manager, and taking the cell-average of these quantities is trivial. To visualize arbitrary functions, one simply needs to add these functions in the “Extra cell fields” sublist within the “Postprocess” sublist:

<p align="center">
<img width="711" alt="Screenshot 2024-12-29 at 12 44 34 PM" src="https://github.com/user-attachments/assets/de9b7c41-fad2-4063-a07f-b135645e0d49" />
</p>

In principle, anything that is composed of leafs, or basic building blocks that the function manager is aware of, can be visualized at the cell centers.

The default behavior is to output to the Exodus file after every time step. For some problems, this is too much data, so there is an option to only output every 𝑃 time steps:

<p align="center">
<img width="707" alt="Screenshot 2024-12-29 at 12 44 24 PM" src="https://github.com/user-attachments/assets/23281942-703d-4467-92fe-f7a65471c145" />
</p>

where here we have set $P=10$.



# Verification


# Generating Responses and Other Data
Make sure to describe the postprocess manager's record and report functions.