# Startup Profit Prediction Using Machine Learning

## About the Project

I built this project to predict the profit of a startup using Machine Learning.

The project uses Multiple Linear Regression to estimate profit based on different business investments and the state in which the startup operates.

I also created a simple web application using Flask. Users can enter the required details through the website and get the predicted profit.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Flask
- HTML
- CSS
- Pickle

## Inputs Used for Prediction

The model takes four inputs:

1. **R&D Spend** – Amount invested in Research and Development.
2. **Administration** – Administrative expenses.
3. **Marketing Spend** – Amount spent on marketing.
4. **State** – State in which the startup operates.

## How the Project Works

1. Loaded and explored the startup dataset.
2. Prepared the data for Machine Learning.
3. Converted categorical data into numerical values.
4. Separated the input features and target variable (Profit).
5. Split the dataset into training and testing sets.
6. Trained a Multiple Linear Regression model using Scikit-learn.
7. Saved the trained model as `MLR_Model.pkl`.
8. Created a Flask application to load the saved model.
9. Designed a web page to collect user inputs.
10. Displayed the predicted profit on the website.

## Project Structure

```text
Startup-Profit-Prediction/
│
├── app.py
├── MLR_Model.pkl
├── templates/
│   └── index.html
└── README.md
```

## How to Run the Project

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the Project Folder

```bash
cd Startup-Profit-Prediction
```

### 3. Install Required Libraries

```bash
pip install flask numpy scikit-learn
```

### 4. Run the Application

```bash
python app.py
```

### 5. Open in Browser

Visit:

```text
http://127.0.0.1:5000/
```

Enter the investment details, select the state, and click the prediction button to see the estimated startup profit.

## What I Learned

Working on this project helped me understand:

- How Multiple Linear Regression works.
- How to prepare data for Machine Learning.
- How to handle categorical data.
- How to train and test a Machine Learning model.
- How to save and load a trained model using Pickle.
- How to connect a Machine Learning model with Flask.
- How to build a simple web interface for predictions.

## Future Improvements

- Try different Machine Learning algorithms.
- Improve prediction accuracy.
- Add more visualizations.
- Improve the website design and user experience.



---

⭐ Feel free to explore the project!
