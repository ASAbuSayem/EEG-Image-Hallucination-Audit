<p align="center"><img src="assets/banner.png" alt="Brain or Prior banner" width="100%"></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/code-MIT-2b6cb0"></a>
  <img src="https://img.shields.io/badge/annotations-CC%20BY%204.0-7c3aed">
  <img src="https://img.shields.io/badge/datasets-THINGS--EEG2%20%7C%20Alljoined--1.6M-d97706">
  <img src="https://img.shields.io/badge/runs%20on-Kaggle%20T4-20beff">
  <a href="https://doi.org/10.5281/zenodo.24972005"><img src="https://img.shields.io/badge/data%20DOI-10.5281%2Fzenodo.24972005-1682D4"></a>
  <img src="https://img.shields.io/badge/paper-under%20review-lightgrey">
</p>

**Brain or Prior: An Attribute-Level Audit of Hallucination in EEG-to-Image Reconstruction**
Md. Abu Sayem

EEG-to-image models now produce strikingly realistic pictures. Realism, however, is not evidence: a diffusion prior can paint a convincing dog from nothing more than the word "dog". This repository audits **which visual attributes in a reconstruction actually come from the EEG and which are supplied by the generative prior**, for a research-grade 63-channel dataset and a consumer-grade 32-channel dataset recorded on the same images.

## Key findings

| | THINGS-EEG2 (63 ch) | Alljoined-1.6M (32 ch) |
|---|---|---|
| 200-way retrieval, top-1 (chance 0.5%) | **17.5%** | **5.3%** |
| Two-way CLIP: EEG reconstruction | **0.86** | **0.73** |
| Two-way CLIP: category-only baseline | 0.71 | 0.62 |
| Edge density decoding (r) | 0.76 | 0.66 |
| Luminance decoding (r) | 0.70 | 0.29 |
| Split-half noise ceiling | 0.24 | 0.09 |

- **From the brain:** edge density, luminance, saturation, colourfulness and spectral slope.
- **From the prior:** red–green colour content and object count in consumer EEG; animacy and naturalness are explained almost entirely by category.
- **Absent everywhere:** object position.
- **A fair baseline:** the purple mark uses the true category and is therefore an upper bound for the prior; the black dot uses the category decoded from EEG.
- **Consumer EEG** scores lower on every attribute, even when the research-grade data are restricted to the same 32 electrodes, so the gap reflects signal quality rather than channel count.

<p align="center"><img src="assets/audit_map.png" width="85%"></p>

## How the audit works

<p align="center"><img src="assets/pipeline.png" width="100%"></p>

1. **Attributes:** 12 automatic (luminance, contrast, colour, edges, spectral slope, object size/count/position) and 7 human-annotated by two independent raters.
2. **Probes:** each attribute is predicted from EEG, from the concept name alone, and from both. The difference is the EEG's own contribution.
3. **Reconstruction:** ridge decoder to CLIP ViT-H embeddings, then Stable Diffusion 1.5 + IP-Adapter. The generator is validated with oracle embeddings (two-way CLIP = 1.00).
4. **Audit:** the same attribute extractors are applied to the EEG reconstruction, a category-only image (prior alone) and an oracle image, and each is compared with the seen image.

## Repository layout

```
EEG-Image-Hallucination-Audit/
├── notebooks/        NB1a–NB6 (Kaggle notebooks, run in order)
├── results/          all summary tables (CSV)
├── figures/          paper figures (PNG)
├── data/annotations/ manual annotations from both raters (CSV, CC BY 4.0)
└── assets/           README graphics
```

## Reproducing

| Notebook | Purpose | Accelerator (Kaggle) | Runtime |
|---|---|---|---|
| NB1a | THINGS-EEG2 loading and averaging | None (CPU) | 10 min 48 s |
| NB1b | Alljoined-1.6M loading, mapping and QC | None (CPU) | 49 min 29 s |
| NB2 | Automatic attributes and annotation templates | GPU T4 ×2 | 7 min 7 s |
| NB3 | Attribute decoding (probes, time, electrodes) | GPU T4 ×2 | 10 h 2 min 57 s |
| NB4 | Decoder and reconstructions | GPU T4 ×2 | 8 h 23 min 29 s |
| NB5 | Hallucination audit | GPU T4 ×2 | 30 min 44 s |
| NB6 | Statistics and figures | GPU T4 ×2 | 6 min 52 s |

Runtimes are from the final Kaggle runs; NB2 reused cached attributes in its final run.

Alljoined-1.6M is gated on Hugging Face: accept its terms and add your token as the Kaggle secret `HF_TOKEN`. Each notebook takes the previous notebook's output as a Kaggle input.

## Data and licences

- **Code:** MIT.
- **Annotations:** CC BY 4.0.
- **Not redistributed here:** EEG recordings and THINGS images. Obtain them from the original sources: THINGS-EEG2 (Gifford et al., 2022), Alljoined-1.6M (CC BY-NC-SA 4.0, gated) and THINGS (Hebart et al., 2019).

## Citation

Annotations, attributes and audit results are archived on Zenodo: [doi:10.5281/zenodo.24972005](https://doi.org/10.5281/zenodo.24972005)


```bibtex
@misc{sayem2026brainorprior,
  title  = {Brain or Prior: An Attribute-Level Audit of Hallucination in EEG-to-Image Reconstruction},
  author = {Sayem, Md. Abu},
  year   = {2026},
  note   = {Manuscript under review},
  url    = {https://github.com/ASAbuSayem/EEG-Image-Hallucination-Audit}
}
```

## Contact

Md. Abu Sayem · mdabusayemedu@gmail.com · ORCID [0009-0008-9183-2246](https://orcid.org/0009-0008-9183-2246)
