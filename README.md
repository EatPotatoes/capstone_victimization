## CMU F26 36-490 Capstone

### Higher Education, Higher Risk? A Quasi-Experimental Test of Victimization Risk Before and After Entering College

In short: **are college students more likely to have a crime committed against them or victimized than someone that doesn’t go to college?**

---

Victimization research has long relied on college student samples, a choice justified not just by sampling convenience but also by theory. For example, some researchers have posited that activities in college life elevate victimization risk. However, it remains unclear whether college students face genuinely higher risk because of college itself, or because of the broader transition out of adolescence and away from parental supervision. This project will use the National Longitudinal Survey of Youth 1997 (NLSY97) to test that question directly. The NLSY97 consists of a nationally representative sample of 8,984 men and women born between 1980-1984 and interviewed annually 1997-2011 and biennially since then. Thus, the NLSY97 provides extensive, longitudinal information about not just college entrance and victimization, but also socioeconomics/demographics, family/environmental factors, and many other variables. Although victimization rates may initially differ between participants who do and do not attend college, a complication is that these two populations may also differ by many confounding factors (e.g., demographics and socioeconomics), thereby making it unclear if college has a causally affects victimization rates.

Thus, this project will explore causal inference methods to account for these confounding factors. For example, students could match college-attending participants to non-college-attending participants who are similar in terms of demographics, socioeconomics, and other factors, thereby creating a statistically viable comparison group. This allows for a quasi-experimental comparison of victimization risk before and after entering college by comparing college students to a “similar” group of non-attendees, rather than to the general population. A nuance is that these data are measured over time; thus, differences in victimization rates between college- and non-college-attending participants may vary over time, and furthermore may depend on other factors, like socioeconomics. This project is especially relevant for students interested in time-varying causal inference and/or sociology/criminology.


## Reproducing the analysis

Start from the repository root. Use a Python environment with Jupyter, NumPy, pandas, Matplotlib, Plotly, SciPy, scikit-learn, and XGBoost. Some notebooks have a hard-coded `root_dir` pointing to the original OneDrive checkout. Set it to the path of your local clone before running those notebooks.

### Run order

1. **Build the analysis dataset.** Run `Data and Resources/create_dataset.ipynb`. It reads the NLSY97 extract and codebook from `Data and Resources/raw_data/` and generates `final_data.csv` and `full_data.csv`.
2. **Run exploratory data analysis.** Run `EDA/treatment_EDA.ipynb`, `EDA/outcome_EDA.ipynb`, and `EDA/covariates_EDA.ipynb` in any order. All three use `final_data.csv`, and treatment EDA also uses `full_data.csv`.
3. **Estimate the average treatment effect (ATE).** In `Causal Inference/`, run `propensity_estimation.ipynb`, then `outcome_model.ipynb`, then `ate_estimate.ipynb`. This order ensures the shared folds and model predictions are available before ATE estimation.
4. **Estimate conditional average treatment effects (CATE).** Run `Causal Inference/cate_univariate_and_rf.ipynb`. It uses `final_data.csv` from step 1 and the provided `respondent_scores.csv` and `results.csv` in `Data and Resources/`.
