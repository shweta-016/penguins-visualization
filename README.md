
# Penguin Dataset Visualization using Seaborn

# Project overview :

This repository contains an exploratory data analysis and a collection of Seaborn visualizations for the Palmer Penguins dataset. The goal is to explore relationships between morphological features (bill length, bill depth, flipper length, body mass) across penguin species and islands using clear, reproducible plots.


# Contents :

penguins_visuals.ipynb — notebook containing code, results, and markdown explanations.

requirements.txt — Python package dependencies.



README.md — this file.

# About the dataset :

Palmer Penguins is a small, well-known dataset used for teaching data visualization and basic statistics. It contains measurements for three penguin species — Adelie, Chinstrap, and Gentoo — collected from several islands in the Palmer Archipelago, Antarctica.

Key columns used in this project:

species — penguin species (Adelie, Chinstrap, Gentoo)

island — island of sampling

bill_length_mm — bill length in millimeters

bill_depth_mm — bill depth in millimeters

flipper_length_mm — flipper length in millimeters

body_mass_g — body mass in grams

sex — penguin sex

# Visualizations Included :

Below are all the plots used in this project, grouped by their purpose and accompanied by short explanations.

# 🟢 Distribution & Density Plots

Histogram (sns.histplot)
Shows frequency distribution of continuous variables like bill length or body mass.
→ Helps identify the shape (normal, skewed) of data distributions.

Kernel Density Estimate (KDE) Plot (sns.kdeplot)
Smooth curve showing the probability density of a variable.
→ Useful for comparing overlapping distributions between species.

Rug Plot (sns.rugplot)
Displays individual data points along an axis.
→ Adds detail to KDE or histogram plots.

# 🔵 Categorical Plots

Strip Plot (sns.stripplot)
Plots individual data points for categorical variables.
→ Great for small datasets; shows all observations.

Swarm Plot (sns.swarmplot)
Similar to strip plot but automatically adjusts points to avoid overlap.
→ Shows exact data distribution per category.

Box Plot (sns.boxplot)
Summarizes data with median, quartiles, and outliers.
→ Ideal for comparing numeric variables across species.

Violin Plot (sns.violinplot)
Combines boxplot and KDE — shows both summary stats and distribution shape.
→ Provides richer detail about the data spread.

Bar Plot (sns.barplot)
Displays mean (with optional confidence interval) for categorical variables.
→ Simple way to compare group averages.

# 🔶 Relationship Plots

Scatter / Regression Plot (sns.regplot or sns.lmplot)
Shows linear relationship between two numeric variables.
→ Includes regression line and confidence interval.

Line Plot (sns.lineplot)
Plots data trends over continuous variables.
→ Useful for showing relationships or time-based patterns.

Joint Plot (sns.jointplot)
Combines scatter and histogram/KDE plots in one figure.
→ Great for showing correlation + marginal distributions.

Pair Plot (sns.pairplot)
Shows pairwise relationships for all numeric variables in the dataset.
→ Provides an overall EDA (exploratory data analysis) snapshot.

Pair Grid (sns.PairGrid)
Customizable version of pairplot allowing more control over plot types on each axis.
→ Allows mixing scatter, KDE, or regression plots in the same grid.

# 🔴 Matrix & Correlation Plots

Heatmap (sns.heatmap)
Displays correlations between numeric variables using color intensity.
→ Quick way to find strongly related features.

# Tools & Libraries

Python 3.x

Seaborn — for statistical visualizations

Matplotlib — base plotting library

Pandas — data manipulation and loading

Jupyter Notebook / VS Code — for writing and visualizing code

