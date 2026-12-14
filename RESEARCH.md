# GeMorph research workstreams

[Project overview](README.md) · [Project story](https://me-au.github.io/engineering-case-studies/story-geomorph.html) · [NUST project record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic)

A face can look plausible even if the model has learned very little about the person it represents. In our [NUST research prototype](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic), we studied how genomic information relates to facial shape and appearance. I co-designed the study with my teammates and worked across data preparation, modeling, evaluation and reporting.

## Three questions that need different evidence

| Question | What would tell us? | Evidence available here |
|---|---|---|
| How much shape survives compression? | Compare the original mesh with its reconstruction in the same coordinate system. | A [known displacement](https://github.com/Me-AU/spiralnet_plus) checks the scale. A [local error map](https://me-au.github.io/engineering-case-studies/geometry.html) shows where points moved. |
| Is an apparent change in the surface actually a change in color? | Hold the vertices still and vary how the texture maps onto them. | [Two samples of the same material](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/geometry-surface-preparation.md) land on different colors. |
| How much does genomic information contribute? | This would require a comparison against a defined baseline on independent participants. | The [university record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic) documents the project’s scope. Individual predictive accuracy remains an open question here. |

## Autoencoder and reconstruction

An autoencoder compresses a mesh into a smaller set of numbers and then reconstructs its coordinates. Starting with a known shape gives us something concrete to compare against. I wanted to know both how far the reconstruction moved and where it moved most.

### How much detail survives compression?

I ran a separate public experiment using principal component analysis (PCA). The inputs are generated surfaces with a common grid, so every vertex has a known counterpart. I fitted the model on 128 smooth surfaces and evaluated it on 32 others. The baseline always returns the training mean. The ten-component model uses each test surface as input.

| Test on generated geometry | Mean vertex error |
|---|---:|
| Training mean on held-out smooth surfaces | 0.0943 |
| Ten components on the same surfaces | 0.0059 |
| Ten components on copies with a narrow bump | 0.0091 |

![Generated reference surfaces and the loss of local detail in reconstruction](https://raw.githubusercontent.com/Me-AU/mesh-fit-diagnostics/main/experiment/results.svg)

I added a bump 0.22 units high to each test surface and compared each reconstruction with its smooth counterpart. The model preserved **10% of the added height** at the center on average. A small overall error hid most of the feature I had deliberately introduced.

[Run the experiment and inspect the results](https://github.com/Me-AU/mesh-fit-diagnostics/tree/main/experiment). These are measurements of shape compression on synthetic geometry. They provide no estimate of genomic prediction accuracy.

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

A known offset tells us whether the evaluator recovers the expected distance. A reconstruction experiment asks how much information the model retains about a shape it has already seen as input. Neither result tells us how accurately the system could predict an unseen person’s appearance. The numerical examples here come from controlled software checks and the independent PCA experiment.

## Team and project context

Syed Ahsan Ullah Tanweer, Navaira Rehman and Syeda Fatima Roshan Haneef completed the final-year project in 2025. The [NUST SEECS project record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic) credits supervisors Muhammad Moazam Fraz, Maajid Maqbool and Muhammad Asghar. The original research components, participant materials and model artifacts remain private.

[Follow a simulated request through the reporting app](README.md#from-research-to-a-product-workflow)
