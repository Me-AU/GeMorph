# GeMorph

**DNA-to-Face (D2F) · Studying facial shape and pigmentation from genomic data**

When DNA yields no database match, could it still offer an investigative lead? In our [NUST research project](https://vision.seecs.edu.pk/projects/gemorph-generating-3d-facial-models-genomic), Navaira Rehman, Syeda Fatima Roshan Haneef and I studied how much genomic information can tell us about facial shape and pigmentation. Our prototype won [Best Industrial Project at SEECS Open House 2025](https://www.linkedin.com/posts/ahsan-ullah-tanweer_were-proud-to-announce-that-gemorph-won-activity-7331298245375143937-69jc).

Our team designed, built and evaluated the prototype together. Navaira Rehman and I co-led the computational work, from representing facial shape to comparing models and integrating the system. Syeda Fatima Roshan Haneef led the biotechnology research. I built a reference face, mapped where reconstructions lost detail and built the Flutter and FastAPI workflow that let users return for a report. I tested the full submission and retrieval process. The project grew into [GeMorph](https://www.gemorph.com/), where I’m technical co-founder.

A face scan gives us a surface made of connected points. Genetic variants describe a different kind of variation. Before comparing the two, we needed the same vertex to mark the same anatomical location across people. Otherwise, a change in alignment could look like a difference in shape.

One decision changed how we read the results. We got lower reconstruction errors when we supplied the correct group’s starting face. For a new person, we couldn’t reliably select that group from DNA alone. [Read the findings and limitations](RESEARCH.md#what-our-team-studied) or [compare starting faces](https://me-au.github.io/engineering-case-studies/story-geomorph.html#starting-face).

[Explore mesh alignment and error maps](https://me-au.github.io/engineering-case-studies/story-geomorph.html#mesh-lab) · [Trace the research design](https://me-au.github.io/engineering-case-studies/story-geomorph.html#research-map)

**[Explore the research and its limits](RESEARCH.md)** · [Try the recreated app](https://me-au.github.io/engineering-case-studies/app.html) · [From university project to startup](https://me-au.github.io/engineering-case-studies/story-geomorph.html) · [Follow a request through to its report](https://me-au.github.io/engineering-case-studies/story-geomorph.html#report)

The four research components are private. You can [run the public reconstruction experiment](https://github.com/Me-AU/mesh-fit-diagnostics/tree/main/experiment) on synthetic surfaces and inspect the reporting workflow here.

## Research overview

| Workstream | Question we investigated |
|---|---|
| 3D facial geometry | How do we align meshes so each vertex describes the same location across people? |
| Genetic associations | Which candidate associations change when we replace principal components with learned representations? |
| Facial prediction | How much does the choice of starting face influence the fit? |
| Pigmentation | How well can separate classifiers distinguish eye, hair and skin color in a different cohort? |
| Evaluation | Which local errors disappear into a single average? |
| Reporting | How can someone retrieve the same report after closing the app? |

In a [separate local ancestry study](RESEARCH.md#ancestry-research), I compared SALAI-Net variants. The [team fork](https://github.com/Me-AU/SALAI-Net) documents our data preparation work.

## My contribution

### From reference meshes to a report

I averaged corresponding points on aligned meshes to create a reference face. That gave us a starting shape and a natural baseline for [testing what the genomic input contributes](RESEARCH.md#how-i-would-test-the-genomic-contribution). In the app, I used a persistent request ID to connect a submission to its status and report. [Follow one request through Flutter and FastAPI](#from-research-to-a-product-workflow).

### Finding the detail a model loses

A face can look convincing even when the shape is wrong. I worked on reference geometry, modeling and evaluation with the team. To inspect a reconstruction, I mapped the distance between corresponding points back onto the surface. That let us see *where* the model struggled.

In a separate [experiment on synthetic surfaces](https://github.com/Me-AU/mesh-fit-diagnostics/tree/main/experiment), I added a narrow bump to each of 32 shapes. Moving from six to ten principal components lowered the mean reconstruction error on every shape. **On 17 of those surfaces the worst error grew.**

[![Cross-section through one synthetic surface and an error map. The reconstruction misses the narrow peak.](https://raw.githubusercontent.com/Me-AU/mesh-fit-diagnostics/main/experiment/results.svg)](https://github.com/Me-AU/mesh-fit-diagnostics#a-reconstruction-experiment)

*The ten-component model retained only 10% of the added height on average. This test measures how faithfully a model reconstructs a shape it sees. It cannot tell us how accurately genomic information predicts anyone’s appearance.*

### Building GeMorph

My team and I also developed GeMorph’s investigative AI platform. I co-designed the search planner and built the logic that checks each claim against the records it cites. When reports disagree about the cause of an event, an investigator can still trace its timing to the original record and compare the competing accounts. [Follow a fictional investigation](https://me-au.github.io/engineering-case-studies/story-investigation.html).

Our prototype won [first place in the industry category at SEECS Open House 2025](https://www.linkedin.com/posts/ahsan-ullah-tanweer_were-proud-to-announce-that-gemorph-won-activity-7331298245375143937-69jc). In 2026, the Punjab Information Technology Board [selected GeMorph for Accelerate Punjab’s top ten](https://www.gemorph.com/). [Competition results and startup programs](https://github.com/Me-AU/Me-AU/blob/main/CASE-STUDIES.md#awards-and-recognition)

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
