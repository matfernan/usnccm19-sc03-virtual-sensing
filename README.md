<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/virtual_sensing_dark.svg">
  <img alt="Virtual sensing for process monitoring: when the gauge fails, the virtual sensor estimate continues" src="assets/virtual_sensing_light.svg" width="640">
</picture>

# Data-Driven and Physics-Guided Modeling for Computational Engineering
### Applications in Virtual Sensing

**Short Course SC-03 at [USNCCM19](https://usnccm19.usacm.org/short-courses)**

</div>

| | |
|---|---|
| **Event** | 19th U.S. National Congress on Computational Mechanics (USNCCM19) |
| **Date** | Sunday, July 25, 2027, 9:00 AM - 5:00 PM PDT |
| **Location** | Pasadena Convention Center, Pasadena, California, USA |
| **Instructor** | [Mateus de Araujo Fernandes](https://scholar.google.com/citations?user=p2_aTCkAAAAJ), University of São Paulo and Petrobras ([ORCID](https://orcid.org/0000-0002-6416-5061)) |
| **Contact** | [matfernan@usp.br](mailto:matfernan@usp.br) |

## About the course

Many engineering systems operate under incomplete measurement conditions, where relevant physical variables are difficult, expensive, or impractical to measure directly. Virtual sensing estimates these quantities from available measurements using data-driven machine learning models, which can be enhanced with physical knowledge so that predictions stay consistent with the underlying physics.

This short course introduces practical methods for building virtual sensors for complex engineering systems, using examples from multiphase flow and offshore production. Participants work through the main stages of development, from problem formulation and model selection to validation and implementation, with particular attention to temporal validation, generalization across operating conditions, extrapolation, and changing system behavior.

Hands-on activities use preconfigured Python notebooks. Generative AI tools are encouraged as programming assistants, so the exercises remain accessible to participants with varied coding experience. The emphasis is on understanding the methods, interpreting results, and critically assessing generated code.

## What you will learn

- Prepare data and select features for virtual sensing
- Apply regression methods, ensemble learning, and supervised machine learning
- Handle different operating regimes with clustering and regime-specific models
- Incorporate physical relationships and constraints into data-driven models
- Validate models in time and assess generalization across operating conditions
- Critically evaluate AI-generated code

## Hands-on modules

| # | Module | Focus | Status |
|---|--------|-------|--------|
| 1 | **CURATE** | Virtual sensing foundations and industrial data engineering | Coming soon |
| 2 | **MODEL** | Sequence learning and nonlinear dynamics | Coming soon |
| 3 | **CONSTRAIN** | Physics-guided machine learning (PGML) | Coming soon |
| 4 | **ADAPT** | Domain shift quantification and transfer learning | Coming soon |

The notebooks will be preconfigured to run in Google Colab, with no local installation required.

## Related work

M. A. Fernandes, E. Gildin, M. A. Sampaio.
[Soft Sensor for Bottom-Hole Pressure Estimation in Petroleum Wells Using Long Short-Term Memory and Transfer Learning](https://arxiv.org/abs/2602.03737).
Preprint, 2026.

<details>
<summary>BibTeX</summary>

```bibtex
@misc{fernandes2026soft,
  title         = {Soft Sensor for Bottom-Hole Pressure Estimation in Petroleum Wells Using Long Short-Term Memory and Transfer Learning},
  author        = {Fernandes, Mateus de Araujo and Gildin, Eduardo and Sampaio, Marcio Augusto},
  year          = {2026},
  eprint        = {2602.03737},
  archivePrefix = {arXiv}
}
```

</details>
