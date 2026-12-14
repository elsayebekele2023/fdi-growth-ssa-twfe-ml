Reassessing the Foreign Direct Investment–Economic Growth Nexus in Sub-Saharan Africa: Complementary Evidence from Two-Way Fixed Effects and Explainable Machine Learning

Author(s): Elisaye Bekele Milke¹*, Temesgen Zekarias Andabo², Durga Prasad Sharma³
Affiliation(s):
¹ Department of Information Technology, Wolaita Sodo University, Wolaita Sodo, Ethiopia
² Department of Economics, Wolaita Sodo University, Wolaita Sodo, Ethiopia
³ Faculty of Computing and Software Engineering, Arba Minch University, Arba Minch, Ethiopia
Corresponding Author Contact: [Your Email Address]

Overview

This repository contains the panel dataset and complete replication notebook for the study "Reassessing the Foreign Direct Investment–Economic Growth Nexus in Sub-Saharan Africa: Complementary Evidence from Two-Way Fixed Effects and Explainable Machine Learning." The implementation reproduces all Two-Way Fixed Effects (TWFE) regressions, restricted wild cluster bootstrap sensitivity analyses (using Webb six-point weights and 9,999 replications under both standard CR1 and observation-level HC2-style residual adjustments), and explainable machine learning models.

Repository Structure

Show Code
Download diagram SVG

Data Description

The dataset covers 25 Sub-Saharan African countries over the period [Start Year–End Year].
• Macroeconomic Variables: Sourced from the World Bank World Development Indicators (WDI).
• Institutional Quality: Sourced from the World Bank Worldwide Governance Indicators (WGI).
• The complete Excel panel dataset (25CS.xlsx) required to run the replication notebook is located in the /data directory.

How to Run the Replication Notebook


Option 1: Run in Google Colab (Recommended)

1. Click the Open in Colab badge at the top of this page (or open notebooks/FDI_Growth_SSA_Complete_Research_Implementation.ipynb and click Open in Colab).
2. Download 25CS.xlsx from the /data folder in this repository and upload it to your active Google Colab session (or clone this repository in the first cell).
3. Select Runtime → Run all in the Colab menu to reproduce all regression tables, bootstrap p-values, and SHAP feature importance figures.

Option 2: Run Locally in Jupyter

1. Clone this repository to your local machine:bash
git clone https://github.com/elsayebekele2023/fdi-growth-ssa-twfe-ml.git
Use code with caution.
2. Ensure Python 3.9+ and standard packages (pandas, numpy, openpyxl, linearmodels, statsmodels, scikit-learn, xgboost, shap, matplotlib, seaborn) are installed.
3. Open notebooks/FDI_Growth_SSA_Complete_Research_Implementation.ipynb in Jupyter Notebook or JupyterLab and run all cells.

Citation

If you use this dataset or replication code in your research, please cite:
Milke, E. B., Andabo, T. Z., & Sharma, D. P. (2026). Reassessing the Foreign Direct Investment–Economic Growth Nexus in Sub-Saharan Africa: Complementary Evidence from Two-Way Fixed Effects and Explainable Machine Learning. Working Paper.
