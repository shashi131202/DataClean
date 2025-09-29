# Iris Dataset Analysis 

## Objective
Perform basic data analysis and visualization for the Iris dataset using Python and Pandas, following the structure required in the internship task.

## Tools Used
- Python 3.x
- Pandas
- Matplotlib
- scikit-learn (for dataset loading)

## Instructions
1. Clone/download this repository.
2. Make sure you have the necessary libraries installed:
   
   pip install pandas matplotlib scikit-learn
   
3. Run the analysis script:
   
   python iris_analysis.py
   
4. The script will print data insights and save a boxplot image (`petal_length_boxplot.png`).

## Features
- Loads Iris dataset into a Pandas DataFrame.
- Displays initial rows, DataFrame shape and columns.
- Aggregates mean sepal length for each species.
- Creates and saves a boxplot of petal length by species.
- Shows rows with petal length greater than 5.0 cm.
- Demonstrates DataFrame indexing with `loc` and `iloc`.
- Reports rows with missing values (none for this dataset).
