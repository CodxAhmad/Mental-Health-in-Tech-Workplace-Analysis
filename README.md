🧠 Project Summary: Mental Health in Tech
🔍 Dataset Source
Found on Kaggle: "Mental Health in Tech Survey"

Focused on workplace mental health and employee experiences

🎯 Research Questions
What are the strongest predictors of mental health treatment at work?

What factors influence willingness to discuss mental health with employers?

⚙️ Workflow Summary
✅ Data Loading
Imported using Pandas into Jupyter Notebook

✅ Data Cleaning
Dropped unnecessary columns (e.g., state, comments)

Handled missing values

Standardized categorical variables (e.g., Gender normalization)

✅ Exploratory Data Analysis (EDA)
Used .value_counts() and bar plots to understand distributions

Visualized relationships between key features and the treatment column

✅ Statistical Analysis
Performed Chi-Square tests to find categorical predictors of treatment

Identified significant predictors:

family_history

work_interfere

benefits

leave

mental_vs_physical

Gender

✅ Visual Insights
Used Seaborn plots to visualize how treatment varied by these predictors

✅ Output
Exported final filtered dataset to CSV: