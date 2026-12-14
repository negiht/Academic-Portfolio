[Course overview](../) | [Notebook](age_gender_distortion_assignment.ipynb) | [Open in Colab](https://colab.research.google.com/github/negiht/Academic-Portfolio/blob/main/MSc-Projects/Practical-Data-Science/Assignment2/age_gender_distortion_assignment.ipynb)

# Age and gender in online media

Compare model associations with age judgments in treatment and control groups.

## Two analyses

The first analysis examines correlations in [GPT-2 dimensions](GPT2-large-dimensions.csv). The second compares [control](experiment_control.csv) and [treatment](experiment_treatment.csv) responses. The final model includes a condition-by-gender interaction to test whether the condition difference varies by gender.

Keep the three CSV files beside the notebook. The analysis uses pandas, NumPy, SciPy, Pingouin, statsmodels, Matplotlib, seaborn and Plotly.

The assignment draws on Ana Macanovic's *Online media distorts age and gender perceptions* (Nature, 2025), discussing research by Guilbeault and colleagues.
