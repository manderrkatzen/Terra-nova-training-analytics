# Terra-nova-training-analytics

[![Video Title](https://img.youtube.com/vi/ueN4r4t0Fs4/0.jpg)](https://www.youtube.com/watch?v=ueN4r4t0Fs4)

# Employee Motivation Segmentation using PCA and K-Means

This repository documents the analytical work completed as part of a team-based segmentation case study focused on understanding employee motivations toward organizational training programs. The objective of the project was to uncover latent motivation patterns from employee survey data, group employees into meaningful segments based on those patterns, and assess how these segments differ in training engagement and learning outcomes.

The project was completed collaboratively. My primary responsibility was the end-to-end analytics, including data preparation, dimensionality reduction, clustering, and the creation of analytical charts used to support interpretation. Other team members focused on synthesizing insights into the final written report and presentation.

---

## Presentation Overview

**Final Team Presentation**  
[Insert presentation link here]

The presentation provides a business-facing summary of the problem context, segmentation results, and managerial recommendations. The analytical foundation underlying the insights presented in the deck, including all modeling decisions and intermediate results, is developed and documented in this repository.

---

## Problem Context and Objective

Organizations invest significant resources in employee training, yet participation and outcomes often vary widely across employees. These differences are frequently driven by underlying motivations that are not directly observable from surface-level metrics.

The objective of this analysis was to:
- Identify underlying motivation themes reflected in employee survey responses
- Segment employees into distinct groups based on these latent motivation patterns
- Examine whether these segments differ meaningfully in training completion and learning gains
- Provide an analytical foundation that can be used to inform more targeted training strategies

The focus of this repository is on the segmentation and modeling work rather than final reporting or storytelling.

---

## Data Overview

The analysis draws on multiple survey and administrative datasets provided as part of the case. These include employee attributes, motivation- and attitude-related survey responses, respondent-to-employee mappings, and training enrollment and outcome data.

Key steps included:
- Merging multiple source files into a single respondent-level analytical dataset
- Ensuring consistent granularity across survey responses and training outcomes
- Selecting motivation-related variables relevant to segmentation
- Cleaning and standardizing variables to prepare them for unsupervised modeling

All data preparation steps are documented directly in the notebook.

---

## Analytical Methodology

### Data Preparation

The initial phase focused on constructing a clean analytical dataset suitable for unsupervised learning. Survey response data was merged with employee and training outcome data using respondent and employee identifiers. Motivation-related variables were isolated, missing values were addressed, and features were standardized to ensure comparability across scales.

### Principal Components Analysis (PCA)

Given the high dimensionality of the survey data, Principal Components Analysis was used to reduce the feature space while preserving the dominant patterns in employee motivations. Components were selected based on explained variance and interpretability. Rather than treating individual survey questions as standalone inputs, retained components were interpreted as broader latent motivation dimensions.

PCA served two purposes:
- Reducing noise and multicollinearity in the data
- Creating a more stable and interpretable input space for clustering

### K-Means Clustering

K-Means clustering was applied to the PCA-transformed data to identify distinct employee segments. Multiple cluster solutions were evaluated using silhouette scores as well as qualitative assessment of cluster interpretability. The final solution was selected based on a balance between statistical separation and business relevance.

### Segment Profiling and Interpretation

Once clusters were finalized, each segment was profiled using original survey variables and linked training outcomes. This step focused on understanding how motivation patterns translated into observable differences in course completion and learning gains. These profiles formed the analytical basis for downstream recommendations presented in the team deliverables.

---

## Code and Reproducibility

- `Segmentation.ipynb`  
  This notebook contains the complete analytical workflow, including data preparation, PCA implementation, K-Means clustering, model evaluation, and supporting charts. Markdown commentary is included throughout to explain modeling choices, assumptions, and tradeoffs.

The notebook is designed to be readable end-to-end and reproducible given the provided data files.

---

## Tableau Visualizations

This section will be updated to include Tableau dashboards used to visualize motivation dimensions, cluster characteristics, and segment-level differences in training outcomes. These visualizations are intended to complement the analytical work documented here by supporting business-facing interpretation.

---

## Key Analytical Takeaways

This analysis demonstrates how high-dimensional survey data can be transformed into actionable employee segments by combining dimensionality reduction and clustering techniques. PCA enables the extraction of latent motivation structures, while clustering on those structures produces segments that are more interpretable and useful than those based on raw survey responses alone.

The resulting segments provide a strong analytical foundation for targeted training design, communication strategies, and delivery modalities.

---

## Tools Used

Python (pandas, numpy, scikit-learn, matplotlib), Jupyter Notebook, Tableau

---

## Notes

This repository highlights my individual analytical contributions within a collaborative project and is intended to demonstrate modeling workflow, analytical reasoning, and the translation of quantitative results into business-relevant insights.

