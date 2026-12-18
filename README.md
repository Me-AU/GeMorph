# GeMorph

**Forensic research · Computational genomics and 3D computer vision · NUST SEECS**

When a DNA profile has no match in a reference database, what could an investigator still learn about a person’s appearance? For our [final-year research project at NUST](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic), Navaira Rehman, Syeda Fatima Roshan Haneef and I studied how genomic information relates to facial shape and pigmentation. Our prototype won [Best Industrial Project at SEECS Open House 2025](https://www.linkedin.com/posts/ahsan-ullah-tanweer_were-proud-to-announce-that-gemorph-won-activity-7331298245375143937-69jc).

I co-designed the experiments, built tools to locate errors on 3D surfaces and developed the Flutter and FastAPI reporting workflow.

**[Explore the research and its limits](RESEARCH.md)** · [Try the recreated app](https://me-au.github.io/engineering-case-studies/app.html) · [From university project to startup](https://me-au.github.io/engineering-case-studies/story-geomorph.html)

## My contribution

### Building GeMorph

As technical co-founder of [GeMorph](https://www.gemorph.com/), I also work on investigative AI. When two reports give different causes for the same event, an investigator needs to see both accounts and the evidence behind each. I co-designed the search planner and built the review logic that keeps supported findings in an answer when its explanation fails a citation check. [Follow a fictional investigation](https://me-au.github.io/engineering-case-studies/story-investigation.html).

In 2026 the Punjab Information Technology Board [selected GeMorph for its Accelerate Punjab incubation program](https://www.gemorph.com/).

### From reference meshes to a report

I built a reference surface by averaging corresponding points on aligned meshes. For the app, I used a persistent request ID so users could leave while a report was processing and retrieve it later. [Follow one request through Flutter and FastAPI](#from-research-to-a-product-workflow).

### Finding the detail a model loses

A face can look convincing even when the shape is wrong. I worked on reference geometry, modeling and evaluation with the team. To inspect a reconstruction, I mapped the distance between corresponding points back onto the surface. That let us see *where* the model struggled.

In a separate [experiment on synthetic surfaces](https://github.com/Me-AU/mesh-fit-diagnostics/tree/main/experiment), I added a narrow bump to each of 32 shapes. Moving from six to ten principal components lowered the mean reconstruction error on every shape. **On 17 of those surfaces the worst error grew.**

[![Cross-section through one synthetic surface and an error map. The reconstruction misses the narrow peak.](https://raw.githubusercontent.com/Me-AU/mesh-fit-diagnostics/main/experiment/results.svg)](https://github.com/Me-AU/mesh-fit-diagnostics#a-reconstruction-experiment)

*The ten-component model retained only 10% of the added height on average. This test measures how faithfully a model reconstructs a shape it sees. It cannot tell us how accurately genomic information predicts anyone’s appearance.*

## How the work fits together

Our prototype brought shape and appearance into a single report. We had to ask separate questions about the geometry, the materials applied to it and the evidence for each prediction. [What we can establish publicly](RESEARCH.md#three-questions-that-need-different-evidence)

~~~mermaid
flowchart TD
    A[Research question] --> B[Genomic and trait studies]
    A --> C[3D reference geometry]
    B --> D[Team modeling experiments]
    C --> D
    D --> E[Shape and appearance review]
    E --> F[Application and report]
~~~

[Explore a synthetic error map](https://me-au.github.io/engineering-case-studies/geometry.html) · [Run a mesh comparison](https://github.com/Me-AU/mesh-fit-diagnostics#run-it) · [Application walkthrough](#from-research-to-a-product-workflow)

## From research to a product workflow

A submission receipt tells the user the service has accepted a request. It may still be too early to download anything. I used the receipt’s request ID to check progress independently of report retrieval.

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
