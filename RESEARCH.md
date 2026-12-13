# GeMorph research workstreams

[Project overview](README.md) · [NUST project record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic)

I co-designed our research plan around a question that followed us from early experiments to the application. When a result looks wrong, how can we tell whether the difference comes from geometry, surface appearance or a separate model assumption? Our team examined these questions separately.

## Autoencoder and reconstruction

An autoencoder compresses a shape into a smaller representation and reconstructs it. We wanted to understand how much local detail survived that round trip. I developed the reference geometry workflow and measured differences between corresponding mesh vertices.

[![A synthetic surface with a localized bump. The heatmap locates the largest deviation at a small patch of vertices.](https://raw.githubusercontent.com/Me-AU/mesh-fit-diagnostics/main/assets/mesh-fit-preview.png)](https://github.com/Me-AU/mesh-fit-diagnostics)

*In this independent example, one small region moves by 0.22 units at its peak. Across the full 1,089-point grid the mean is only 0.013. The displacement is deliberately introduced so the expected answer is known.*

[Reproduce the figure](https://github.com/Me-AU/mesh-fit-diagnostics#reproduce-the-figure) · [Check the reference geometry](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/mesh-reference-geometry.md)

## Ancestry research

The team explored ancestry as population-level research context. I worked with my teammates to integrate and maintain existing research components. Their original research teams developed the underlying methods. Population-level information carries uncertainty and cannot establish an individual's appearance.

## Trait and pigmentation research

I planned the appearance experiments with my teammates and worked on the analysis and modeling notebooks. An error in surface color and an error in the position of a vertex call for different checks.

The [UV example](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/geometry-surface-preparation.md) keeps the mesh fixed and samples a two-color material. It isolates the display step. Evaluating trait predictions would require separate data and validation.

## Team and project context

The [NUST SEECS project record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic) credits the students and supervisors. The original research components, participant materials and model artifacts remain private. [See the separate product walkthrough](README.md#from-research-to-a-product-workflow)
