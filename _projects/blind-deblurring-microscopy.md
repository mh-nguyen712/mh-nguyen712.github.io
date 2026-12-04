---
title: Blind deblurring in fluorescence microscopy
summary: Estimating the unknown, spatially varying blur from a single fluorescence microscopy image with deep learning, and using it to restore the sharp image.
role: PhD project
years: Ongoing
image: publication_preview/deepblur_estimated_psf.png
order: 2
links:
  - name: Paper
    url: https://arxiv.org/abs/2611.34607
  - name: Code
    url: https://github.com/pierre-weiss/deepblur-napari
  - name: Demo
    url: https://deepblur.mambo-utoulouse.fr
  - name: Poster
    url: /assets/pdf/poster_iabm_2025.pdf
---

- Covers diffraction-limited blurs (Zernike polynomials), spatially varying blurs, and 2D/3D settings.
- Efficient PyTorch implementation, with ongoing validation on RIM, TIRF and confocal microscopes.
- DeepBlur: a neural network trained only on physical simulations that estimates spatially varying PSFs from a single image, validated on 1,290 images aberrated with a deformable mirror. Available in [DeepInverse](https://deepinv.github.io/deepinv/), as a [napari plugin](https://napari-hub.org/plugins/deepblur-napari.html) and as a [web demo](https://deepblur.mambo-utoulouse.fr).
- Joint work with Pierre Weiss, Florian Sarron, Paul Escande, Thomas Mangeat and Sylvain Cantaloube. Presented at [MIFOBIO 2025](https://imabio-cnrs.fr/mifobio-2025/).
