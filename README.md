# QWZ and Multiplicative Chern Insulator notebooks

This repository contains five Jupyter notebooks covering the two-band QWZ model and a four-band parallel multiplicative Chern insulator (MCI).

## Contents

- `notebooks/chern_insulator_calculation.ipynb` — symbolic diagonalization of a general two-band Hamiltonian.
- `notebooks/qwz_band_diagram.ipynb` — QWZ Hamiltonian, eigenvalues, and bulk band surfaces.
- `notebooks/qwz_chern_number.ipynb` — Berry-curvature integrand and numerical Chern-number integration.
- `notebooks/bulk_boundary.ipynb` — QWZ ribbon Hamiltonian, edge spectrum, edge localization, and dispersion slopes.
- `notebooks/MCI_Hamiltonian_Diagonalization_BulkBoundary.ipynb` — parallel MCI tensor-product Hamiltonian, bulk bands, ribbon spectrum, and edge localization.

## Run

Install the packages in `requirements.txt`, then open the notebooks in Jupyter or Google Colab. The notebooks are saved with executed outputs. Run them from top to bottom to reproduce the figures.

## Report

The short report source is `report/report.tex`; figures extracted from notebook outputs are in `report/figures/`. A compiled PDF is included as `report/report.pdf`.

## Notes

The QWZ Berry-curvature integral in `qwz_chern_number.ipynb` uses the convention
`C = (1/4*pi) integral n dot (d_n/d_kx cross d_n/d_ky) d^2k`.
For the Hamiltonian used here, this convention gives `C=+1` for `-2<m<0` and `C=-1` for `0<m<2`. This is an overall sign convention relative to some published tables; the phase boundaries and absolute Chern numbers are unchanged.

## References

- D. Tong, *Lectures on the Quantum Hall Effect*, TIFR Infosys Lectures (2016), arXiv:1606.06687: https://arxiv.org/abs/1606.06687. Course page: https://davidtong.org/teaching/quantum-hall-effect/.
- X.-L. Qi, Y.-S. Wu, and S.-C. Zhang, *Phys. Rev. B* 74, 085308 (2006).
- A. Banerjee and A. M. Cook, *Phys. Rev. B* 113, 085105 (2026).
