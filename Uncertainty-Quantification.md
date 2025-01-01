One of the analysis modes in MrHyDE is `UQ`, but the embedded uncertainty quantification (UQ) capabilities are quite simple.  It allows a user to set one MrHyDE simulation, but run multiple realization for different values of stochastic parameters.  MrHyDE also has the ability to change the random orientation of the microstructure for each realization.

To create a UQ study using the default random number generator/seed, add the following `Analysis` block to the input file:

<p align="center">
<img width="663" alt="Screenshot 2024-12-31 at 8 49 46 PM" src="https://github.com/user-attachments/assets/77a0f57f-b244-4008-a7d7-f3ede96a47e9" />
</p>

Sometimes, a user will want to generate a set of samples offline and then use MrHyDE to generate the data for these sample.  This can be achieved by using the following setting:

<p align="center">
<img width="662" alt="Screenshot 2024-12-31 at 8 50 03 PM" src="https://github.com/user-attachments/assets/1653c7ef-688e-481a-9b81-2b137e5022eb" />
</p>

Of course, performing a proper UQ study assumes that the user has defined a set of stochastic parameters than can be changed for each realization:

<p align="center">
<img width="665" alt="Screenshot 2024-12-31 at 8 56 52 PM" src="https://github.com/user-attachments/assets/dcb93120-f9f5-46b7-9082-96de85c18de7" />
</p>

