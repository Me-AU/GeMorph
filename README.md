# GeMorph

**A NUST SEECS research prototype for 3D facial modeling**

GeMorph began as a three-person final-year project exploring the relationship between genomic data and 3D facial shape. The team brought together data preparation, geometric modeling, and evaluation of 3D outputs. The NUST Vision and Image Processing Lab records the project and credits the team. [NUST lab project](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic)

## How the work fits together

```mermaid
flowchart LR
    A["Research inputs"] --> B["Prepare inputs and mesh representations"]
    B --> C["Explore models of 3D shape"]
    C --> D["Inspect and evaluate geometry"]
    D --> E["Review prototype outputs"]
```

The diagram shows the research workflow at a high level. The geometry work included preparing aligned meshes, building a reference shape, and inspecting where a reconstruction differs from its reference.

## Research workstreams

Explore the team’s questions around [compact 3D shape representation](RESEARCH.md#autoencoder-and-reconstruction), [ancestry research context](RESEARCH.md#ancestry-research), and [trait and pigmentation research](RESEARCH.md#trait-and-pigmentation-research). The overview explains how each question fits into the project and gives credit for the work.

## From research to a product workflow

A related application prototype explored how someone would submit an intake request, check progress, and retrieve a report. The app and API case illustrates that workflow with a fictional request. [Intake-to-report case](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/prototype-to-report.md)

## See the engineering

| Work sample | What you can inspect |
|---|---|
| [Build a reference mesh](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/mesh-reference-geometry.md) | Run a small example that averages corresponding points on two invented meshes. |
| [Locate differences in a mesh fit](https://github.com/Me-AU/mesh-fit-diagnostics) | Compare two fabricated surfaces and see which vertices contribute most to the error. |
| [Prepare mesh regions and materials](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/geometry-surface-preparation.md) | See how UV coordinates determine where a texture appears on a shape. |

The examples above use independently generated geometry.

## My contribution

I contributed as a member of the student research team and now serve as a technical co-founder. My portfolio includes reference-mesh experiments, geometry preparation, and work on the related application and API. [Portfolio case study](https://github.com/Me-AU/Me-AU/blob/main/CASE-STUDIES.md#gemorph-final-year-research-prototype) · [Component references](.gitmodules)
