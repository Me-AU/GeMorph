# GeMorph

**3D facial modeling from genomic data · NUST SEECS · 2025**

My two teammates and I built GeMorph at NUST to study how genomic information relates to 3D facial shape and appearance. We needed a way to judge a reconstruction even when two surfaces looked almost identical.

As technical co-founder, I co-designed the study and experiments, worked on the models, and built tools to locate errors on a mesh. I also built the Flutter and FastAPI workflow that takes a research request through processing to a report the user can return to.

**[Explore the 3D error map](https://me-au.github.io/engineering-case-studies/geometry.html)** · **[Try the recreated app](https://me-au.github.io/engineering-case-studies/app.html)**

[University project record](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic) · [Research and evaluation](RESEARCH.md) · [Run a mesh comparison](https://github.com/Me-AU/mesh-fit-diagnostics#run-it) · [Application walkthrough](#from-research-to-a-product-workflow)

## How the work fits together

The research brought together two lines of work. We studied the information available in the inputs and, separately, how to represent and evaluate a surface. A plausible rendering alone could not answer either question.

~~~mermaid
flowchart TD
    A[Research question] --> B[Genomic and trait studies]
    A --> C[3D reference geometry]
    B --> D[Team modeling experiments]
    C --> D
    D --> E[Shape and appearance review]
    E --> F[Application and report]
~~~

*Research scope of the team prototype. The public demonstrations use synthetic geometry and simulated requests.*

| Stage | What we worked on | Where I focused |
|---|---|---|
| Research design | Define the roles of genomic inputs, population context and physical traits. | Plan experiments with the team, integrate research tools and work through the modeling notebooks. |
| Shape and appearance | Build a reference shape, study reconstruction and apply surface materials. | Prepare aligned meshes, compare corresponding points and build tools for assigning colors and textures. |
| Evaluation | Find where a reconstructed shape departs from its reference. | Measure vertex displacements and look for large local errors hidden in a global average. |
| Application | Take a request from submission through processing to a report. | Develop the Flutter and FastAPI workflow and test the client and backend. |

A useful example came from evaluation. Two surfaces can look similar and still differ sharply in one region. I built a [public tool](https://github.com/Me-AU/mesh-fit-diagnostics) that makes this easy to check on a synthetic surface.

[![Reference mesh, perturbed surface and local displacement](https://raw.githubusercontent.com/Me-AU/mesh-fit-diagnostics/main/assets/mesh-fit-preview.png)](RESEARCH.md)

*Mean displacement is 0.013 units across 1,089 vertices. The peak is 0.22. The example uses a known offset so you can check the measurement.*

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

I used a replaceable HTTP client to test the Flutter submission and report screens. On the FastAPI side, I changed the processing flow and wrote endpoint tests. If a request is still pending, the client can check again using its receipt instead of starting another job. [Read the application case](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/prototype-to-report.md)

## See the engineering

| Engineering question | Independent example |
|---|---|
| Which points can we average? | [Build a reference mesh](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/mesh-reference-geometry.md) and see why changing the order of a triangle's corners matters. |
| Why did a color appear in the wrong place? | [Trace two UV coordinates](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/geometry-surface-preparation.md) through a two-color material while the geometry stays fixed. |
| Where does a reconstruction differ? | [Compare two aligned meshes](https://github.com/Me-AU/mesh-fit-diagnostics) and inspect the per-vertex error map alongside the mean. |

## Research workstreams

The team investigated [shape representation](RESEARCH.md#autoencoder-and-reconstruction), [ancestry as research context](RESEARCH.md#ancestry-research) and [trait-specific questions](RESEARCH.md#trait-and-pigmentation-research). Each has different evaluation requirements. The public geometry examples measure controlled changes to synthetic shapes. They cannot establish predictive accuracy for an individual.

## My contribution

The final-year project gave us a research prototype. Building a product around it meant deciding what a user should see when a result was still processing, which measurements belonged in the report and how to test the client independently of the research environment. I worked on those decisions alongside the modeling work.

Navaira Rehman, Syeda Fatima Roshan Haneef and I built the [NUST student project](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic). We shared the experimental design, implementation and evaluation. I carried the geometry work through to the reporting workflow so we could inspect a result in the application.

**Access.** This repository is a public project guide. All four linked research components are private. The walkthrough and linked geometry examples work without initializing any submodules.

[My portfolio](https://github.com/Me-AU) · [Research notes and team credit](RESEARCH.md)
