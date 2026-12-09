---
layout: page
title: Generative Thermodynamics
description: Normalising flows and machine learning for molecular crystal free energies, entropy and polymorph stability.
---

Free energy connects molecular motion to thermodynamic stability. For molecular crystals, small differences in free energy can determine which polymorph is stable at a given temperature. Ranking structures by lattice energy alone misses the contributions of entropy and anharmonic motion. We develop generative modelling approaches to include these effects in practical free-energy calculations.

<figure>
  <a href="{{ '/images/generative-thermodynamics.png' | relative_url }}" aria-label="View the generative thermodynamics figure at full resolution">
    <img src="{{ '/images/generative-thermodynamics.png' | relative_url }}" alt="Three panels comparing free-energy differences via a common reference state, configurational overlap through intermediate perturbation states, and overlap through learned mappings between end states" width="1000" />
  </a>
  <figcaption>Free-energy differences via a common reference state (A), overlap through intermediate states (B), and overlap through learned mappings (C). Select the figure to view it at full resolution.</figcaption>
</figure>

## Learning molecular probability distributions

Normalising flows are invertible probabilistic models that learn transformations between distributions. In our work, they connect simple reference distributions with the configurations sampled by molecular dynamics, or map between the ensembles of different crystal forms. Their tractable probability densities make it possible to estimate free energies and assess the quality of the learned distribution.

We use these models in two complementary ways: to improve configurational overlap for targeted free-energy perturbation, and to estimate lattice free energies from molecular dynamics data. Reweighting and convergence checks remain essential: the usefulness of a model depends on how well it represents the relevant molecular configurations.

## From polymorph rankings to anharmonic thermodynamics

Our work has progressed from assessing reweighted flow-based free-energy differences to calculating the relative stability of packing polymorphs and estimating lattice free energies without a chain of alchemical intermediate states. The latter approach is described in our [2026 paper in *npj Computational Materials*](https://doi.org/10.1038/s41524-026-02290-9).

Our [December 2026 preprint](https://arxiv.org/abs/2612.05888) combines normalising flows with fine-tuned machine learning interatomic potentials. Molecular dynamics samples an anharmonic potential energy surface, while the flow models provide access to configurational entropy. Across the X23 molecular crystal benchmark, the work finds that anharmonic corrections are largely entropic and can be comparable to the free-energy differences between competing polymorphs. This extends the approach towards first-principles-quality crystal thermodynamics. The study is currently a preprint.

## Publications

- **2026 · Preprint.** [Anharmonic Lattice Free Energies of Molecular Crystals from Normalizing Flows and Fine-Tuned Machine Learning Interatomic Potentials](https://arxiv.org/abs/2612.05888). H. Kaur, E. Olehnovics, V. Kapil and M. Salvalaglio. arXiv:2612.05888.
- **2026.** [Lattice free energies of molecular crystals using normalizing flow](https://doi.org/10.1038/s41524-026-02290-9). E. Olehnovics, Y. M. Liu, N. Mehio, A. Y. Sheikh, M. R. Shirts and M. Salvalaglio. *npj Computational Materials*.
- **2025.** [Accurate Lattice Free Energies of Packing Polymorphs from Probabilistic Generative Models](https://doi.org/10.1021/acs.jctc.4c01612). E. Olehnovics, Y. M. Liu, N. Mehio, A. Y. Sheikh, M. R. Shirts and M. Salvalaglio. *Journal of Chemical Theory and Computation* **21**, 2244–2255.
- **2024.** [Assessing the Accuracy and Efficiency of Free Energy Differences Obtained from Reweighted Flow-Based Probabilistic Generative Models](https://doi.org/10.1021/acs.jctc.4c00520). E. Olehnovics, Y. M. Liu, N. Mehio, A. Y. Sheikh, M. R. Shirts and M. Salvalaglio. *Journal of Chemical Theory and Computation* **20**, 5913–5922.

## Code and further reading

- [FEcrys: source code and example notebooks](https://github.com/E471r/FEcrys).
- [Edgar Olehnovics's PhD thesis](https://discovery.ucl.ac.uk/id/eprint/10226229/) on machine learning for polymorph free-energy ranking.
- Related research: [crystal structure prediction]({{ '/beyondLatticeEnergy' | relative_url }}) and [enhanced sampling]({{ '/enhanced' | relative_url }}).
