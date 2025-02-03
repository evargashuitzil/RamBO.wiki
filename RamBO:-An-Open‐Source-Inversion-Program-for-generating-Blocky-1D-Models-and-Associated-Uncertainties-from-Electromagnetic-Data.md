# Code structure: RamBO-Light and RamBO-Full
We split the code into two independent sections. RamBO-Light is, as the name suggests, light in the amount of code, but limited in its applicability. The light version can be used to understand how blocky Occam and RamBO function and how the results can be illustrated and interpreted. RamBO-Light only supports MT data on a uniform grid and is possibly useful to experiment with other forward models (provided the grid is uniform). RamBO-Full is our complete code and it supports MT and DC resistivity data, as well as uniform and logarithmic grids. The full version requires that one sets several input parameters in a “startup” file.

# How to cite this code

This code is part of the paper Vargas Huitzil et al. (2024). If the code is used in research or adapted for research, please cite our paper:
Vargas Huitzil, E., Morzfeld, M., and Constable, S. (2024). Rambo: Randomized blocky Occam, a practical algorithm for generating blocky models and associated uncertainties. Geophysical Journal International (2025).