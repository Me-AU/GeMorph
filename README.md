# GeMorph

**3D facial modeling · NUST SEECS · 2025 final-year project**

I’m Syed Ahsan Ullah Tanweer, technical co-founder at GeMorph. My two teammates and I began at NUST with a research question. What could we learn about the relationship between genomic information and 3D facial shape?

I co-designed the study, planned experiments and built the prototype with my team. I wanted to know where a reconstruction went wrong, even when the average error was small. I developed tools to compare surfaces point by point and carried that work into our Flutter and FastAPI application.

[Run the mesh comparison](https://github.com/Me-AU/mesh-fit-diagnostics#run-it) · [Walk through the app](#from-research-to-a-product-workflow) · [NUST project record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic)

## From research to a product workflow

A request can be accepted before a report exists. We separated the status check from report retrieval so the user could return to the same request without submitting it twice.

[![Recreated GeMorph screens follow DEMO-104 from receipt through processing to report R-104. The fictional report highlights vertex 5.](assets/app-walkthrough.png)](assets/app-walkthrough.png)

*Recreated screens with simulated processing. The report uses an invented nine-point grid from [Mesh Fit Diagnostics](https://github.com/Me-AU/mesh-fit-diagnostics). It illustrates the interface independently of the research models.*

Download [the self-contained walkthrough](walkthrough.html) and open it locally. Select **Start walkthrough**, then **Check status** and **Check again**. When the report is ready, select **View report** to see why two large shifts can produce a small average.

```mermaid
sequenceDiagram
    participant App as Flutter app
    participant API as FastAPI
    App->>API: Submit request
    API-->>App: Received · DEMO-104
    App->>API: Check DEMO-104
    API-->>App: Processing
    App->>API: Check DEMO-104 again
    API-->>App: Complete
    App->>API: Fetch report for DEMO-104
    API-->>App: Report R-104
```

I implemented the report view and status polling and changed how the backend processed requests. I also made the app's HTTP client replaceable for tests and wrote tests for submission and report retrieval. [Read the application case](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/prototype-to-report.md)

## How the work fits together

A 3D shape can look plausible even if its vertices are in the wrong order. Before comparing two surfaces, we needed a way to tell which points corresponded. I built tools for constructing reference shapes, assigning surface materials and measuring differences between aligned meshes.

## See the engineering

| Engineering question | Independent example |
|---|---|
| Which points can we average? | [Build a reference mesh](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/mesh-reference-geometry.md) and see why changing the order of a triangle's corners matters. |
| Why did a color appear in the wrong place? | [Trace two UV coordinates](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/geometry-surface-preparation.md) through a two-color material while the geometry stays fixed. |
| Where does a reconstruction differ? | [Compare two aligned meshes](https://github.com/Me-AU/mesh-fit-diagnostics) and inspect the per-vertex error map alongside the mean. |

## Research workstreams

The team investigated [shape representation](RESEARCH.md#autoencoder-and-reconstruction), [ancestry as research context](RESEARCH.md#ancestry-research) and [trait-specific questions](RESEARCH.md#trait-and-pigmentation-research). Each has different evaluation requirements. The public geometry examples measure controlled changes to synthetic shapes. They cannot establish predictive accuracy for an individual.

## My contribution

Navaira Rehman, Syeda Fatima Roshan Haneef and I built the [NUST student project](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic). We made research and engineering decisions together, from choosing experiments to evaluating the prototype.

**Access.** This repository is a public project guide. All four linked research components are private. The walkthrough and linked geometry examples work without initializing any submodules.

[My portfolio](https://github.com/Me-AU) · [Research notes and team credit](RESEARCH.md)
