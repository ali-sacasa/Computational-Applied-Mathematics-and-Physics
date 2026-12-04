# Computational & Applied Mathematics

**Sebastián Alí Sacasa Céspedes** — Universidad de Costa Rica

Original work in numerical analysis, parallel computing and simulation: three technical reports, C++/MPI and Python implementations, and two nonlinear simulations. Written during the Computational Physics course (FS0432) at UCR. This repository contains **only my own work**; see [Credits](#credits) for the course itself.

---

## Technical reports (Spanish)

| Report | Mathematics | Engineering |
|---|---|---|
| [**Parallelism in the Discrete Fourier Transform and the inner product**](reports/parallelism-dft-and-inner-product.pdf) | The DFT as a dense linear operator; reductions; race conditions as non-associativity of unsynchronised updates | OpenMP (shared memory) for the DFT, MPI (distributed memory) for the inner product; speed-up and efficiency |
| [**Numerical analysis of dynamical systems**](reports/numerical-analysis-of-dynamical-systems.pdf) | Stability and order of convergence of Runge–Kutta 4 | A C++ `Matrix` class: memory layout, object-oriented design |
| [**Bash and data analysis**](reports/bash-and-data-analysis.pdf) | The data space as a discrete topological space, with pipeline stages as continuous maps that compose | Large-scale filtering and generation with `awk`, `sed` and `grep`, with no explicit loops |

## High-performance computing — `hpc/`

| File | What it does |
|---|---|
| [`pi_mpi.cpp`](hpc/pi_mpi.cpp) | $\pi = \int_0^1 4/(1+t^2)\, dt$ with MPI: load-balanced domain decomposition (the remainder spread across the first ranks), reduction, error control |
| [`pi_serial.cpp`](hpc/pi_serial.cpp) | Serial reference, with absolute error around $10^{-13}$ |
| [`matmult_contiguous.cpp`](hpc/matmult_contiguous.cpp) | Matrix product on contiguous row-major storage |
| [`scalability.png`](hpc/scalability.png) | OpenMP scaling study of the π integral: 3.2× speed-up on 4 threads, 80 % efficiency |

```bash
g++ -O2 hpc/pi_serial.cpp -o pi && ./pi
mpicxx -O2 hpc/pi_mpi.cpp -o pi_mpi && mpirun -np 4 ./pi_mpi --n 100000000
g++ -O2 hpc/matmult_contiguous.cpp -o mm && ./mm --l 3 --m 3 --n 2
```

## Numerical integration — `numerics/`

- [`pi_trapezoid.py`](numerics/pi_trapezoid.py): composite trapezoid rule for π, handling either orientation of the interval.
- [`gaussian_integral_trapezoid.ipynb`](numerics/gaussian_integral_trapezoid.ipynb): the trapezoid rule applied to $\int e^{-x^2} dx$.

## Simulations — `simulations/`

- [**φ⁴ domain walls in 2D**](simulations/phi4_domain_walls_2d.ipynb). The nonlinear Klein–Gordon equation $\phi_{tt} = c^2\Delta\phi - \lambda(\phi^3 - \phi)$ has a double-well potential with vacua $\pm 1$. A sinusoidally perturbed interface between the two vacua evolves as a domain wall, which is a topological defect. Solved by finite differences with periodic boundaries.
- [**Billiards as a rigid-body dynamical system**](simulations/billiards.ipynb). Several balls with a full (slightly anisotropic) inertia tensor, sliding and rolling friction, and penalty contact forces. The notebook builds up from point masses to a full rigid-body engine.

---

## Credits

Written while taking **Computational Physics (FS0432)**, School of Physics, Universidad de Costa Rica. The course was designed by Dr. Federico Muñoz Rojas, Dr. Marlon Brenes Porras and their teaching assistants. The course materials (lecture slides, starter code and exercise notebooks) belong to their authors and are available at [mbrenesn/FisicaComputacional](https://github.com/mbrenesn/FisicaComputacional). They are **not** redistributed here.

---

## License and citation

© 2026 Sebastián Alí Sacasa Céspedes. **Free for research, teaching and personal use. Commercial use requires a licence.**

| What | Licence |
|---|---|
| Source code | [PolyForm Noncommercial 1.0.0](LICENSE) |
| Technical reports (`reports/`), figures and README | [CC BY-NC-ND 4.0](LICENSE-DOCS) |

You may read, run, share and cite this work for any non-commercial purpose, with attribution. Any commercial use needs a separate licence from the author(s), including use inside a company product or service, paid consulting, or redistribution of the written material. See [COMMERCIAL.md](COMMERCIAL.md); enquiries to sebastian.sacasa@ucr.ac.cr.

To cite it, use GitHub's **"Cite this repository"** button, which reads [`CITATION.cff`](CITATION.cff).
