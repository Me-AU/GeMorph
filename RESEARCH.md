# GeMorph research workstreams

[Project overview](README.md) · [NUST project record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic)

Our [NUST project](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic) explored whether genomic information could help model aspects of facial shape and appearance. I worked with my two teammates on the study design, data preparation, modeling and the application. The most useful distinction in our evaluation was between a problem with the shape itself and a problem with how it was displayed.

## Three questions that need different evidence

| Question | Comparison | What a reviewer can inspect here |
|---|---|---|
| Can the representation preserve shape? | Compare a mesh with its reconstruction in the original units. | A [known-offset test](https://github.com/Me-AU/spiralnet_plus) and a [local displacement map](https://me-au.github.io/engineering-case-studies/geometry.html). |
| Can we separate texture from geometry? | Change the material while keeping the coordinates fixed. | [Two UV samples](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/geometry-surface-preparation.md) on the same surface. |
| Does genomic information improve prediction? | A separate study would need held-out participants and a clearly specified baseline. | The [NUST team record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic) describes the research scope. No individual accuracy estimate is published here. |

The first two checks let a reviewer identify implementation errors before interpreting any model output. One example came from the reference helper. It reused the first mesh’s faces even when the second mesh used a different order. In the public example I reject that mismatch before calculating an average.

## Autoencoder and reconstruction

Start with a simpler question than prediction. If we already have a mesh, how much of its shape do we retain after compressing and reconstructing it? An encoder turns the shape into a compact representation. A decoder turns that representation back into coordinates. Comparing the result to the original tells us what changed in that round trip.

I worked on three parts of that comparison.

1. **Choose a reference.** I averaged corresponding vertices on aligned meshes. If two meshes use different point orderings, a coordinate-by-coordinate average can blend unrelated locations. [Try the two-triangle example](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/mesh-reference-geometry.md).
2. **Restore the coordinate scale.** Error in normalized training coordinates can be hard to interpret. In my separate [SpiralNet++ adaptation](https://github.com/Me-AU/spiralnet_plus), a controlled test checks that restoring the scale recovers a known displacement.
3. **Map the error.** For corresponding points I measured the Euclidean distance between the two positions. The mean summarizes the fit. Plotting each distance on the mesh reveals where the fit breaks down.

[![A synthetic surface with a localized bump. The heatmap locates the largest deviation at a small patch of vertices.](https://raw.githubusercontent.com/Me-AU/mesh-fit-diagnostics/main/assets/mesh-fit-preview.png)](https://github.com/Me-AU/mesh-fit-diagnostics)

*In this independent example, one small region moves by 0.22 units at its peak. Across the full 1,089-point grid the mean is only 0.013. The displacement is deliberately introduced so the expected answer is known.*

[Reproduce the figure](https://github.com/Me-AU/mesh-fit-diagnostics#reproduce-the-figure) · [Check the reference geometry](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/mesh-reference-geometry.md)

### Related geometric learning experiments

In [SpiralNet++](https://github.com/Me-AU/spiralnet_plus) I checked whether de-normalization restored the expected distance. In [3D-CGAN](https://github.com/Me-AU/3D-CGAN) I checked what the discriminator returned when the final batch held one mesh. These adaptations explore different engineering questions. The [CPU checks](https://github.com/Me-AU/Me-AU/blob/main/WORK-SAMPLES.md#geometry-adaptation-checks) exercise the interfaces without training the research models.

## Ancestry research

The team explored ancestry as population-level research context. I worked with my teammates to integrate and maintain existing research components. Their original research teams developed the underlying methods. I treated this as context for the experiments. A population-level association cannot establish an individual’s appearance.

## Trait and pigmentation research

I planned the appearance experiments with my teammates and worked on the analysis and modeling notebooks. An error in surface color and an error in the position of a vertex call for different checks.

The [UV example](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/geometry-surface-preparation.md) keeps the mesh fixed and samples a two-color material. It isolates the display step. Evaluating trait predictions would require separate data and validation.

## What the measurements establish

The synthetic exercise tests the geometry calculation. A trained model’s reconstruction error would measure something different, and a prediction study would also need independent participants, a baseline and a clearly defined evaluation protocol. The public examples make no estimate of individual predictive accuracy.

## Team and project context

The [NUST SEECS project record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic) credits the students and supervisors. The original research components, participant materials and model artifacts remain private. [See the separate product walkthrough](README.md#from-research-to-a-product-workflow)
