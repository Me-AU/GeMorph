# GeMorph

**3D facial modeling from genomic data · NUST SEECS research prototype · 2025**

How much could genomic information tell us about the shape and appearance of a face? My two teammates and I took on that question for our [final-year project at NUST](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic). We wanted to build a textured 3D model and understand which parts of the result we could trust.

I co-designed the experiments and worked on the models with the team. I built the tools we used to compare 3D surfaces and the Flutter and FastAPI workflow for retrieving reports. Our prototype took [first place in the industry category at SEECS Open House 2025](https://www.gemorph.com/).

**[Read the project story](https://me-au.github.io/engineering-case-studies/story-geomorph.html)** · **[Explore the 3D error map](https://me-au.github.io/engineering-case-studies/geometry.html)** · **[Try the recreated app](https://me-au.github.io/engineering-case-studies/app.html)**

## My contribution

**At NUST**, Navaira Rehman, Syeda Fatima Roshan Haneef and I shared the research design, implementation and evaluation. I wanted us to be able to spot local errors in a reconstruction. A whole patch of vertices can move while two renderings still look nearly identical.

**As technical co-founder**, I now work on GeMorph’s investigative software. I co-designed how our software searches case records and built checks that let an investigator trace individual statements to their sources. If one explanation lacks support, the investigator can still see the facts the records establish. [Try a separate example with fictional records.](https://github.com/Me-AU/claim-evidence-tracer)

The research continues alongside that work. In 2026 the Punjab Information Technology Board [selected GeMorph for its Accelerate Punjab incubation program](https://www.gemorph.com/).

## How the work fits together

For the university prototype, we had to distinguish what the model could learn from what our software could display. Even a perfect reconstruction of a known surface would leave the original prediction question open.

~~~mermaid
flowchart TD
    A[Research question] --> B[Genomic and trait studies]
    A --> C[3D reference geometry]
    B --> D[Team modeling experiments]
    C --> D
    D --> E[Shape and appearance review]
    E --> F[Application and report]
~~~

I compared corresponding points on aligned meshes and mapped the distance each point moved. That gave us a way to find a problem region even when the average error was small.

[![Reference mesh, perturbed surface and local displacement](https://raw.githubusercontent.com/Me-AU/mesh-fit-diagnostics/main/assets/mesh-fit-preview.png)](RESEARCH.md)

*Controlled example from [Mesh Fit Diagnostics](https://github.com/Me-AU/mesh-fit-diagnostics). I introduced a bump in a synthetic surface. The peak displacement is **0.22 units**, but the mean across 1,089 vertices is only **0.013**.*

[Run a mesh comparison](https://github.com/Me-AU/mesh-fit-diagnostics#run-it) · [Research and evaluation](RESEARCH.md) · [Application walkthrough](#from-research-to-a-product-workflow)

## From research to a product workflow

What if someone closes the app before a report is ready? I used the request ID on the receipt to let the user check progress and retrieve the report later. Submitting the same material again could start a second job.

[![Recreated GeMorph screens follow DEMO-104 from receipt through processing to report R-104. The fictional report highlights vertex 5.](assets/app-walkthrough.png)](assets/app-walkthrough.png)

*Recreated screens with simulated processing. The report uses a separate [nine-point grid](https://github.com/Me-AU/mesh-fit-diagnostics#run-it). Only two vertices move. Vertex 5 moves twice as far as vertex 6.*

Download [the self-contained walkthrough](walkthrough.html) and open it locally. Select **Start walkthrough**, **Check status**, then **Check again**. Select **View report** and follow the same request ID into report R-104.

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

I made the HTTP client replaceable so Flutter tests could supply responses without a running service. On the FastAPI side I changed request processing and wrote tests for submission and retrieval. [Read the application case](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/prototype-to-report.md)

## See the engineering

| Question | What to inspect |
|---|---|
| Which points can we average? | [Build a reference mesh](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/mesh-reference-geometry.md) from two triangles. See what happens when one triangle’s corners change order. |
| Why did a color appear in the wrong place? | [Trace two UV coordinates](https://github.com/Me-AU/engineering-case-studies/blob/main/cases/geometry-surface-preparation.md) on a fixed surface. |
| Where does a reconstruction differ? | [Compare two aligned meshes](https://github.com/Me-AU/mesh-fit-diagnostics) and inspect the individual distances behind the mean. |

## Research workstreams

The [research notes](RESEARCH.md) cover [shape reconstruction](RESEARCH.md#autoencoder-and-reconstruction), [ancestry as population context](RESEARCH.md#ancestry-research) and [trait and pigmentation studies](RESEARCH.md#trait-and-pigmentation-research). The public examples illustrate engineering decisions with synthetic inputs. They cannot establish individual predictive accuracy.

This repository is a public guide. All four research components remain private. You can use the walkthrough and geometry examples without initializing the submodules.

[My portfolio](https://github.com/Me-AU) · [Research notes and team credit](RESEARCH.md)
