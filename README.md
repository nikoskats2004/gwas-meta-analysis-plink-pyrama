# GWAS Meta-Analysis: PLINK vs PYRAMA

This repository contains a comparative meta-analysis of Genetic Data using PLINK 1.9 and PYRAMA. The project analyzes 2318 SNPs across three independent genome-wide association studies (DGI, MAGIC FUSION, and SARDINIA) applying the Direct BETA/SE method.

## Author
* Name: Νικόλαος Κατσικαβάλης

## Features & Methodology
The analysis combines effect sizes (BETA) and standard errors (SE) from the individual studies to evaluate genetic associations[cite: 6]. The workflow includes:
* Environment setup utilizing PLINK 1.9 and Python 3 (with Numpy, Scipy, Pandas, and Polars)[cite: 6].
* Execution of both Fixed Effects and Random Effects meta-analysis models[cite: 6].
* Calculation of heterogeneity among the studies using Cochran's Q test and the I^2 index[cite: 6].

## Key Findings
The comparison between PLINK and PYRAMA yielded the following observations:
* Tool Consistency: The statistical outputs of both tools are practically identical, with negligible discrepancies attributed to internal decimal rounding algorithms[cite: 6].
* Model Behavior (Low Heterogeneity): For SNPs exhibiting zero or very low heterogeneity, both the Fixed Effects and Random Effects models produce the exact same estimates[cite: 6].
* Model Behavior (High Heterogeneity): For SNPs with high heterogeneity, the Random Effects model yields significantly more conservative estimates[cite: 6]. For instance, SNP rs2954939 has an I^2 of 68.17%; the Fixed Effects model calculated P=0.098, whereas the Random Effects model calculated a stricter P(R)=0.202[cite: 6].
* Single Study Handling: For SNPs containing data from only one study (N=1, e.g., rs10167993), PYRAMA correctly evaluates the heterogeneity as `nan`, since heterogeneity calculation requires a comparison between at least two studies[cite: 6].
