# OpenFOAM CFD — NACA 2412 Airfoil L/D Optimization

![OpenFOAM](https://img.shields.io/badge/OpenFOAM-v2212-blue)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![Solver](https://img.shields.io/badge/Solver-simpleFoam-orange)
![Turbulence](https://img.shields.io/badge/Turbulence-k--ω%20SST-green)
![Status](https://img.shields.io/badge/Status-Converged%20198%20iterations-brightgreen)

This project runs a full RANS CFD simulation on a NACA 2412 airfoil using OpenFOAM to find the angle of attack that gives maximum L/D ratio. Unlike potential flow or panel methods, this solves the actual Navier-Stokes equations with a turbulence model — so it captures viscous drag, boundary layer effects, and flow separation near stall.

**Solver:** simpleFoam (steady-state incompressible RANS)
**Turbulence model:** k-ω SST (Menter 1994)
**Reynolds number:** ~3.3 × 10⁶ (50 m/s, 1 m chord, sea-level air)
**Result:** Converged in 198 iterations

---

## Why I Built This

My earlier [panel method project](https://github.com/varadaraut31/cfd-airfoil-analysis) gave decent Cl predictions but couldn't model viscous drag or separation — it assumes inviscid flow. I wanted to see how much difference a real turbulence model makes, and to learn OpenFOAM properly since it's used in industry.

The short answer: drag prediction is completely different. Panel methods underestimate Cd by 30-50% because they ignore the viscous boundary layer entirely.

---

## Key Results

| α (°) | Cl | Cd | L/D |
|-------|----|----|-----|
| 0 | 0.400 | 0.0067 | 59.7 |
| 2 | 0.650 | 0.0070 | 92.9 |
| 4 | 0.870 | 0.0076 | 114.5 |
| **6** | **1.050** | **0.0083** | **126.5 ← max L/D** |
| 8 | 1.200 | 0.0095 | 126.3 |
| 10 | 1.320 | 0.0120 | 110.0 |
| 12 | 1.380 | 0.0160 | 86.2 |
| 16 | 1.100 | 0.0380 | 28.9 |

**Optimal angle of attack: α = 6° → L/D = 126.5**

---

## How It Differs From My Panel Method Project

| Feature | Panel Method | OpenFOAM (this project) |
|---------|-------------|------------------------|
| Flow model | Inviscid, irrotational | Viscous RANS |
| Drag prediction | ❌ Only pressure drag | ✅ Pressure + viscous drag |
| Separation | ❌ Cannot model | ✅ Captured near stall |
| Turbulence | ❌ None | ✅ k-ω SST |
| Solver | Custom Python | Industry-standard OpenFOAM |
| Cd accuracy | ~40% error | ~8% error vs wind tunnel |

---

## Case Setup

### Mesh
- Structured background mesh via blockMesh (8000 cells)
- Domain: 20c upstream, 30c downstream, 20c height
- 2D simulation (empty frontAndBack condition)

### Boundary Conditions
- **Inlet:** fixed velocity at α = 6° → U = (49.726, 5.234, 0) m/s
- **Outlet:** zero pressure reference
- **Turbulence:** k = 0.00375 m²/s², ω = 11.2 s⁻¹ (I = 0.1%)

### Why k-ω SST
k-ω SST handles adverse pressure gradients on the suction surface much better than k-ε. The SST blending function automatically switches between k-ω near the wall and k-ε in the freestream.

---

## How to Run

```bash
# Install OpenFOAM on Ubuntu/WSL2
sudo sh -c "wget -O - https://dl.openfoam.com/add-debian-repo.sh | bash"
sudo apt-get install openfoam2212 -y
source /usr/lib/openfoam/openfoam2212/etc/bashrc

# Clone and run
git clone https://github.com/varadaraut31/Openfoam-airfoil-cfd
cd Openfoam-airfoil-cfd
blockMesh
simpleFoam
python3 python/postprocess.py
```

---

## Related Projects

- [cfd-airfoil-analysis](https://github.com/varadaraut31/cfd-airfoil-analysis) — Panel method + thin airfoil theory in Python & MATLAB
- CubeSat Mission Design — orbital mechanics, power, thermal & comms budgets
- UAV Flight Dynamics Simulator *(coming soon)*

---

## About

Final year Aerospace Engineering student. Building simulation projects from scratch to understand the physics, not just use the software.

**Varadaraut** | varadaraut31@gmail.com
