Sales Prediction Using Linear Regression

Project Overview

This project uses Machine Learning to predict sales using a Linear Regression model. The Sample Superstore dataset is used to predict sales based on Quantity and Discount.

Dataset

- Dataset Name: Sample Superstore
- File Name: "Sample - Superstore.csv.zip"
- Data is loaded using the Pandas library.

Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

Project Workflow

1. Import the required libraries.
2. Load the Sample Superstore dataset.
3. Explore and understand the dataset.
4. Check column names, data types, and dataset dimensions.
5. Select Quantity and Discount as input features.
6. Select Sales as the target variable.
7. Split the dataset into training and testing sets.
8. Train the Linear Regression model.
9. Predict sales values using the test data.
10. Evaluate model performance using MAE and R² Score.

Model Details

- Algorithm: Linear Regression
- Input Features: Quantity and Discount
- Target Variable: Sales
- Training Data: 80%
- Testing Data: 20%
- Random State: 42

Model Evaluation

The model performance is evaluated using the following metrics:

- Mean Absolute Error (MAE): Measures the average absolute difference between actual and predicted sales values.
- R² Score: Measures how well the model explains the variation in sales values.

The evaluation scores are displayed when the notebook is executed.

How to Run the Project

1. Install Python and Jupyter Notebook.

2. Install the required libraries:
   
   "pip install numpy pandas matplotlib scikit-learn jupyter"

3. Place the dataset in the appropriate folder.

4. Open the Jupyter Notebook.

5. Update the dataset file path if necessary.

6. Run all notebook cells in order.

Conclusion

This project demonstrates how Linear Regression can be applied to sales prediction using Quantity and Discount as input features. The model's performance is assessed using Mean Absolute Error and R² Score.

Author

S.Brindha

