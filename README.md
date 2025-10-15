# UNUSUAL Method for Reaction–Diffusion Problems with Variable Coefficients (FreeFEM++)

This repository contains a **FreeFEM++** implementation of the **UNUSUAL (Unusual Stabilized Finite Element Method)** for solving **reaction–diffusion problems with variable coefficients** using finite elements of arbitrary order \( P_k \), with \( k \ge 1 \).

The method is designed to handle problems with strong discontinuities or large variations in the diffusion coefficient while maintaining numerical stability even under high Peclet regimes.

---

## 🧩 Main Features

- General implementation for **Pk** elements (P1, P2, P3).  
- Support for **heterogeneous and highly contrasting coefficients**.  
- Automatic computation of the stabilization parameter \(\tau_K\).  
- Optional analytical solutions for verification (boundary layer when epsilon->0 or polynomial type).
- Benchamark using an heterogeneus oscillatory kappa with a checkerboard pattern. 
- Support for **file-based coefficients** (e.g., SPE10 dataset).  
- **VTK export** for visualization in **ParaView**.  
- Modular configuration for experiments with different mesh levels, polynomial orders, and physical parameters.

---

## ⚙️ Requirements

A working installation of **FreeFEM++** with the following modules:

- `qf11to25` – high-order quadrature formulas  
- `iovtk` – VTK output support for visualization  
- `Element_P3` – for P3 finite elements  
- `getARGV.idp` – command-line argument parsing  

Optional:
- `PETSc` – for parallel sparse solvers
- `lapack` – linear algebra routines 

---

## 🚀 Running the Code

Run the code from the terminal using:

```bash
mpirun -np 1 FreeFem++-mpi unusual_Pk.edp -meshLevel 4 -polyDegree 1
