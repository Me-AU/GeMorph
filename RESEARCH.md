# GeMorph research workstreams

[Project overview](README.md) · [NUST research record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic)

GeMorph began as a three-person NUST SEECS research project exploring 3D facial modeling. The team investigated three complementary questions about shape representation, research context, and visible traits. Each workstream had a different role and called for its own evaluation.

```mermaid
flowchart TD
    R["GeMorph research questions"]
    R --> A["Autoencoder · compact shape representation"]
    R --> B["Ancestry research · context and uncertainty"]
    R --> C["Trait research · separate appearance questions"]
```

## Autoencoder and reconstruction

A 3D mesh records a surface as many connected points. The autoencoder work asked how much shape information a compact representation could retain. At a high level, a shape is represented in a smaller form, reconstructed, and then compared with a reference to see where the geometry differs.

This was collaborative model work. My contributions include preparing reference geometry and working on geometry evaluation. The public mesh-fit example uses independent synthetic surfaces to show why a localized error can matter even when the average is small. [Mesh Fit Diagnostics](https://github.com/Me-AU/mesh-fit-diagnostics) · [Reference mesh demo](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/mesh-reference-geometry.md)

## Ancestry research

This workstream explored how ancestry-related information could be studied as research context. One design concern was how to represent uncertainty and keep population-level context distinct from conclusions about any individual. That distinction matters when interpreting exploratory outputs.

I contributed to integrating and maintaining existing research components within the team’s workflow. Model credit belongs to the original research teams. The public overview documents the question and scope of the work.

## Trait and pigmentation research

The team explored whether individual aspects of visible appearance could be studied as separate prediction tasks. This separated the questions about appearance from reconstruction of 3D shape. Each prediction task would need its own evaluation before drawing conclusions about reliability.

I contributed analysis and modeling notebooks for the trait workstream. The public geometry samples illustrate a separate part of the project. [Geometry surface preparation](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/geometry-surface-preparation.md)

## Team and project context

GeMorph’s [institutional project record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic) credits the research team. The [project overview](README.md) connects these research questions to the related application prototype and its public engineering examples.
