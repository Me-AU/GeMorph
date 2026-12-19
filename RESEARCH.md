# GeMorph research · Measuring what genomic information adds to a 3D face model

<a name="gemorph-research-workstreams"></a>

[Project overview](README.md) · [Project story](https://me-au.github.io/engineering-case-studies/story-geomorph.html) · [NUST project record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic)

**Can a model predict facial shape more accurately from DNA than by using an average face for everyone?** I built our reference shape by averaging corresponding points on aligned meshes. That gave us a starting point for generation and a baseline for judging what the genomic input adds.

To answer that question, we would need to compare both predictions with the same measured face for each person held out of model development. Our public results leave that comparison open.

Navaira Rehman and I examined the same problem of attribution in [our review preprint on cross-modal learning](https://github.com/Me-AU/Me-AU/blob/main/CASE-STUDIES.md#selected-publications). A model reconstructing an image from brain activity may already know what a plausible scene looks like. Across 25 core studies, we looked at how researchers test which details came from the measurement.

## What our team studied

Our [university project record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic) describes how our team studied a conditional autoencoder for refining a reference shape and separate classifiers for pigmentation. We needed different ways to inspect each result. A texture can change how a face looks while every vertex stays in place.

I co-designed experiments and worked with my teammates on modeling and analysis. I built tools for inspecting 3D geometry and a reporting workflow that let users return after processing.

- **What can we average?** I built a reference surface from aligned meshes. Each vertex needs to represent the same location across shapes. I investigated how a change in triangle order could slip past a distance check.
- **What should a reviewer see?** I mapped errors onto the mesh so that a small region with a poor fit would remain visible alongside a global score. I also compared two ways of assigning color to the surface.
- **How does someone return to the result?** I built the [Flutter and FastAPI reporting workflow](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/prototype-to-report.md) around a persistent request ID. It connects a submission to its status and report.

The university record establishes the scope of our work. It does not provide a held-out individual prediction result against a reference model. The examples below make specific engineering decisions reproducible with invented geometry.

## Three questions that need different evidence

| Question | What would tell us? | Evidence available here |
|---|---|---|
| How much shape survives compression? | Compare the original mesh with its reconstruction in the same coordinate system. | A [paired experiment](https://github.com/Me-AU/mesh-fit-diagnostics#a-reconstruction-experiment) measures retained detail. A [known displacement](https://github.com/Me-AU/spiralnet_plus) checks the evaluator’s scale. |
| Is an apparent change in the surface actually a change in color? | Hold the vertices still and vary how the texture maps onto them. | [Two samples of the same material](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/geometry-surface-preparation.md) land on different colors. |
| How much does genomic information contribute? | This would require a comparison against a defined baseline on independent participants. | The [university record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic) documents the project’s scope. Individual predictive accuracy remains an open question here. |

### How I would test the genomic contribution

I would compare two predictions for each held-out participant. One would use the same reference shape for everyone. The other would use the genomic input. I would construct the reference and fit the model using only training participants, then compare both predictions with the same aligned target.

I would report the paired difference in surface error for each participant, its uncertainty across participants and the regions where the model lost detail. That would show whether any gain over the reference was consistent or concentrated in a few examples. This is a proposed evaluation. The public material contains no result for that comparison.

**Checking the measurement first.** In a separate [SpiralNet++ adaptation](https://github.com/Me-AU/spiralnet_plus), I saved the normalization statistics needed to recover the original scale. With fixed predictions, the evaluator reported zero for an exact match and two for an offset of two units. [Reproduce the scale check](https://github.com/Me-AU/Me-AU/blob/main/WORK-SAMPLES.md#geometry-adaptation-checks).

## Autoencoder and reconstruction

An autoencoder compresses a mesh into a smaller set of numbers and then reconstructs its coordinates. Starting with a known shape gives us something concrete to compare against. I wanted to know both how far the reconstruction moved and where it moved most.

### How much detail survives compression?

I ran a separate public experiment using principal component analysis (PCA). The inputs are generated surfaces with a common grid, so every vertex has a known counterpart. I fitted the model on 128 smooth surfaces and evaluated it on 32 others. The baseline always returns the training mean. The ten-component model uses each test surface as input.

| Comparison on generated geometry | Mean vertex error | Mean of each surface’s worst error |
|---|---:|---:|
| Training mean on held-out smooth surfaces | 0.0943 | 0.2465 |
| Ten components on the same smooth surfaces | 0.0059 | 0.0177 |
| Six components on copies with a narrow bump | 0.0257 | 0.1927 |
| Ten components on the same copies | 0.0091 | 0.1958 |

![Generated reference surfaces and the loss of local detail in reconstruction](https://raw.githubusercontent.com/Me-AU/mesh-fit-diagnostics/main/experiment/results.svg)

I added a bump 0.22 grid units high to each held-out surface. Moving from six to ten components reduced mean error on every altered surface. Yet the largest error grew on **17 of 32 surfaces**. If I had chosen a model by average error alone, I would have missed that tradeoff.

I also measured the change at the bump’s center relative to the reconstruction of the corresponding smooth surface. Ten components retained **10% of the added height** on average. These measurements describe the behavior of a compression model on a fixed synthetic test set. They provide no estimate of genomic prediction accuracy.

[Reproduce the 32 paired comparisons](https://github.com/Me-AU/mesh-fit-diagnostics#a-reconstruction-experiment) · [Inspect the model, measurements and limitations](https://github.com/Me-AU/mesh-fit-diagnostics/tree/main/experiment)

### When averaging goes wrong

I built a reference shape by averaging corresponding vertices on aligned meshes. That assumes vertex 17 on one mesh represents the same location on the other. A matching vertex count alone tells us very little.

I found a separate issue in the original averaging code. It kept the first mesh’s triangles even when the second mesh listed their corners in a different order. Reversing two corners can flip the direction a triangle faces without moving any of its vertices. A distance check alone would return zero.

In the [two-triangle example](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/mesh-reference-geometry.md), I added a check that rejects a mismatch in the ordered faces before averaging. Alignment and point correspondence still have to be established separately.

### What the mean leaves out

For each pair of corresponding vertices I measured the straight-line distance between their positions. Mapping those distances back onto the surface keeps the location of each discrepancy visible.

[![Synthetic reference and altered surface beside a heatmap showing a localized bump.](https://raw.githubusercontent.com/Me-AU/mesh-fit-diagnostics/main/assets/mesh-fit-preview.png)](https://github.com/Me-AU/mesh-fit-diagnostics)

*For this independent check I introduced a bump with a peak of **0.22 units**. Most of the 1,089 vertices barely moved. Across the whole surface the mean was **0.013 units**. The bright patch tells a reviewer where to look.*

[Reproduce the figure](https://github.com/Me-AU/mesh-fit-diagnostics#reproduce-the-figure) · [Check the reference geometry](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/mesh-reference-geometry.md)

### Related geometric learning experiments

I adapted two existing implementations and wrote [CPU checks](https://github.com/Me-AU/Me-AU/blob/main/WORK-SAMPLES.md#geometry-adaptation-checks) to isolate specific behaviors without training a model.

- In my [SpiralNet++ fork](https://github.com/Me-AU/spiralnet_plus), I saved the dataset statistics used for normalization. The evaluator reported **0.000** for an exact match and **2.000** for a known shift after restoring the scale. [Original implementation by Shunwang Gong and contributors](https://github.com/sw-gong/spiralnet_plus)
- In my [3D-CGAN fork](https://github.com/Me-AU/3D-CGAN), I changed the mesh loader and model interfaces. With two meshes the discriminator returned a vector of two scores. A final batch of one produced a scalar, which can break code that expects a vector. [Original PyTorch implementation](https://github.com/cihanongun/3D-CGAN)

## Ancestry research

We considered ancestry as population-level context for the study. I worked with my teammates to integrate and maintain existing research tools. The original research teams developed the underlying methods. A population-level association cannot establish an individual’s appearance.

## Trait and pigmentation research

I planned appearance experiments with my teammates and worked on the analysis and modeling notebooks. I also built two ways to apply color to a mesh. One assigned colors to indexed regions. The other used Blender’s UV coordinates to place a texture on the surface.

In the [controlled UV example](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/geometry-surface-preparation.md), moving the sample from `u = 0.25` to `u = 0.75` changes teal to rust. The triangles stay put. This gives us a way to isolate a misplaced color before questioning the geometry.

## What the measurements establish

A known offset checks the evaluator. A reconstruction test asks what detail survives when the model sees the target surface. In the original prediction question, the model would have to estimate a shape **without seeing that person’s surface**.

To judge that claim, I would look for a comparison against the same reference face on participants held out of model development, along with the distribution of errors by region and the variation across people. The figures above cannot substitute for that comparison. This project provides no public validation for identifying an individual.

## Team and project context

Syed Ahsan Ullah Tanweer, Navaira Rehman and Syeda Fatima Roshan Haneef completed the final-year project in 2025. The [NUST SEECS project record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic) credits supervisors Muhammad Moazam Fraz, Maajid Maqbool and Muhammad Asghar. The original research components, participant materials and model artifacts remain private.

[Follow a simulated request through the reporting app](README.md#from-research-to-a-product-workflow)
