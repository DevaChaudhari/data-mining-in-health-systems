# Data Mining and Knowledge Discovery in Health Systems

A nine slide research presentation on how data mining turns hospital data into useful knowledge, what recent research has achieved with AI, and what makes these tools safe and fair to use.

I built this with two teammates, Akhil Atul Ramteke and Mokshkumar Rupeshkumar Shah. I researched and presented the AI part: how the field moved from classic machine learning to large language models, and a real hospital case study (NYUTron).

![Title slide](slides/images/slide-01.png)

## What I learnt / practised

- **Reading primary research and pulling out the numbers that matter.** For NYUTron (Jiang et al., 2023, *Nature*), slide 6 takes the scale of the study (7.25 million clinical notes, 387,144 patients) and the AUC on each of the five tasks from the paper and charts them.
- **Comparing a test result with a live result.** NYUTron scored 79.9% AUC for 30 day readmission on test data and 78.7% when it was run on new patients. I used that gap to explain what "it held up in practice" actually means.
- **Explaining the KDD process end to end.** Select, clean, transform, mine, interpret (Fayyad et al., 1996), with health examples for each step on slide 3.
- **Matching technique to problem.** Classification, clustering, association rules and anomaly detection, each tied to a health use on slide 4, plus why 98% accuracy means nothing when only 2% of patients have the disease.
- **Linking the research to my own work.** Slide 5 uses my flu vaccine uptake prediction project (ROC AUC 0.84, with class imbalance handling improving F1 by about 12%) to show that data quality matters as much as the model.
- **Honest charting.** The NYUTron chart starts its axis at 50 because 50% AUC is chance, and the slide says so in the chart title.
- **Ethics as a design choice.** The Obermeyer et al. (2019) case on slide 7 shows an accurate model can still be unfair when it predicts the wrong target, and federated learning is covered as one way to keep patient records inside each hospital.

## Architecture

The diagram shows how the talk is built: the health data sources feed the KDD process, the mining step splits into classic techniques and newer AI methods, a real hospital case study tests the idea, and the ethics section sets the conditions for using any of it.

```mermaid
flowchart TD
    A["Health data sources: EHR, imaging, lab results, genomics, wearables, claims (slide 3)"] --> B["KDD process: select, clean, transform, mine, interpret (slide 3)"]
    B --> C["Classic techniques: classification, clustering, association rules, anomaly detection (slide 4)"]
    B --> D["AI methods: deep learning, foundation models, LLMs, RAG, SHAP (slide 5)"]
    C --> E["Case study: NYUTron at NYU Langone Health (slide 6)"]
    D --> E
    E --> F["Ethics, privacy and bias: Obermeyer case, Privacy Act 1988, WHO guidance, federated learning (slide 7)"]
    F --> G["Conclusion: process, methods, trust (slide 8)"]
    H["data/*.csv"] -.->|"chart values"| D
    H -.->|"chart values"| E
```

## Tools

- Microsoft PowerPoint for the slides and charts
- Published research as the source material: 15 references, listed on slide 9

## Project structure

```
slides/
  data_mining_in_health_systems.pptx   Editable slide deck
  data_mining_in_health_systems.pdf    Same deck as a PDF
  images/                              Each slide as a PNG (slide-01 to slide-09)
data/
  fda_ai_devices_cleared_per_year.csv  Values behind the chart on slide 2
  medqa_accuracy_by_model.csv          Values behind the chart on slide 5
  nyutron_auc_by_task.csv              Values behind the chart on slide 6
```

## Data

The three CSV files hold the numbers plotted in the deck's charts. They are small on purpose: each one is a figure taken from a published source.

| File | Rows | Columns | Source |
|---|---|---|---|
| `fda_ai_devices_cleared_per_year.csv` | 3 | `year`, `devices_cleared` | US FDA AI enabled device list, yearly counts from Textbook of Digital Health (2026) |
| `medqa_accuracy_by_model.csv` | 2 | `model`, `medqa_accuracy_percent` | Singhal et al. (2023), Singhal et al. (2025) |
| `nyutron_auc_by_task.csv` | 5 | `task`, `auc_percent` | Jiang et al. (2023) |

## How to view

There is no code to run. Open `slides/data_mining_in_health_systems.pdf` in the browser, or download the `.pptx` to edit it. The slide images in `slides/images/` can be read straight from GitHub.

## Key slides

My two slides, on where AI comes in and on the NYUTron case study:

![Where AI comes in](slides/images/slide-05.png)

![NYUTron case study](slides/images/slide-06.png)

The three points the talk ends on:

1. **Process.** KDD is a process, not a product. The data matters as much as the algorithm.
2. **Methods.** The field has moved from classic data mining to foundation models and LLMs that are now being tested on real patients.
3. **Trust.** These tools only help patients when they are privacy preserving, fair and well governed.

## What I would explore next

- Run the KDD steps myself on MIMIC IV, the deidentified hospital dataset mentioned on slide 3, starting with 30 day readmission
- Add SHAP explanations to my flu vaccine model and check its performance by age and sex group
- Try a small federated learning setup to see how much accuracy is lost when the data never leaves each site
