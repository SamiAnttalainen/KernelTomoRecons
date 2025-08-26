# KernelTomoRecons.jl

Tomographic Reconstruction using Gaussian Reproducing Kernel. Run **main_tomo_recons.jl** or **main_temo_recons.ipynb** for an example. Note that only .jl file can be run on multiple threads to improve performance. If you don't want to run the files, you can check the .ipynb file to see the results compared to filtered backprojection when trying to reconstruct 9V-battery.

Note that this is a fork of the original repository to test how the kernel reconstruction works in practice.

Original repository can be found here: [Original repository](https://github.com/HoYUN-stat/KernelTomoRecons/blob/main/src/KernelTomoRecons.jl)

# Data

Some data samples can be found from the "simul" folder. For example, 9V battery data sample can be used.

# Reference

Yun H, Panaretos VM. (2024+) Computerized Tomography and Reproducing Kernels. _SIAM Review (Research Spotlight)_.

