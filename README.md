Titanic Survival Prediction
Overview
This project uses the Titanic dataset to predict passenger survival using machine learning techniques. The dataset is analyzed, cleaned, and visualized, followed by the application of a predictive model to classify whether a passenger survived or not. The final model achieves an accuracy of 79.88% on the test set.
Dataset
The dataset used is train.csv, which contains information about Titanic passengers, including:

PassengerId: Unique identifier for each passenger
Survived: Survival status (0 = No, 1 = Yes)
Pclass: Passenger class (1 = 1st, 2 = 2nd, 3 = 3rd)
Name: Passenger's name
Sex: Gender of the passenger
Age: Age of the passenger
SibSp: Number of siblings/spouses aboard
Parch: Number of parents/children aboard
Ticket: Ticket number
Fare: Ticket fare
Cabin: Cabin number
Embarked: Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton)

Project Structure
The analysis is implemented in a Jupyter Notebook (Titanic_Data.ipynb) with the following key steps:

Data Import and Initial Exploration:

Libraries: pandas, numpy, matplotlib, seaborn
Loaded the dataset using pd.read_csv('train.csv')
Displayed initial data insights using titanic.head(), titanic.describe(), and titanic.info()


Data Cleaning:

Checked for duplicates (none found)
Identified missing values:
Age: 177 missing values, filled with the mean age
Cabin: 687 missing values (not addressed in the provided code)
Embarked: 2 missing values (not addressed in the provided code)




Data Visualization:

Visualized survival rates by sex using a bar plot (Sex vs Survived)
Compared actual vs. predicted survival counts using a bar plot


Model Evaluation:

Generated a comparison DataFrame (comparison_df) to evaluate model performance
Visualized actual vs. predicted survival counts
Achieved an accuracy of 79.88% on the test set



Prerequisites
To run the notebook, ensure you have the following Python libraries installed:
pip install pandas numpy matplotlib seaborn

Additionally, the train.csv dataset file must be in the same directory as the notebook.
How to Run

Clone or download this repository.
Ensure the train.csv file is available in the project directory.
Open Titanic_Data.ipynb in Jupyter Notebook or JupyterLab.
Run the cells sequentially to reproduce the analysis and visualizations.

Results

The model achieves an accuracy of 79.88% on the test set.
Key visualizations include:
A bar plot showing higher survival rates for females compared to males.
A comparison of actual vs. predicted survival counts, highlighting model performance.



Future Improvements

Handle missing values in Cabin and Embarked columns (e.g., imputation or dropping).
Explore additional features (e.g., feature engineering with Name or Ticket).
Test other machine learning models (e.g., Random Forest, XGBoost) to improve accuracy.
Include cross-validation to ensure robust model evaluation.

License
This project is licensed under the MIT License. See the LICENSE file for details.
