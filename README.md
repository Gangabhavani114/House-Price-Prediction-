# House Price Prediction Using Machine Learning

## 1. Project Overview

The **House Price Prediction** project is a Machine Learning-based web application developed using Python and Flask. It predicts the estimated price of a house based on user-provided details such as bedrooms, bathrooms, living area, lot size, floors, condition, location, and year of construction.

The application provides a simple web interface where users can enter house details and get the predicted house price.

## 2. Project Files Description

The project contains the following files:

| File Name | Description |
|---|---|
| `app.py` | Main Python application. Handles user input, loads the trained ML model, processes the data, and predicts house prices. |
| `index.html` | Frontend webpage that allows users to enter house details and view the predicted price. |
| `House_price_prediction.pkl` | Pre-trained Machine Learning model used to predict house prices. |
| `requirements.txt` | Contains the Python libraries and dependencies required to run the project. |

## 3. Technologies Used

- Python
- Flask
- Machine Learning
- Pandas
- Scikit-learn
- HTML
- CSS
- Pickle

## 4. Features

- User-friendly web interface.
- Predicts house prices based on 14 input features.
- Supports multiple city selections.
- Displays the predicted house price in USD.
- Includes input validation through HTML form fields.
- Uses a pre-trained Machine Learning model.

## 5. Input Features

The application collects the following 14 features:

1. Bedrooms – Number of bedrooms in the house.
2. Bathrooms – Number of bathrooms.
3. Sqft Living – Total living area in square feet.
4. Sqft Lot – Total land area in square feet.
5. Floors – Number of floors in the house.
6. Waterfront – Indicates whether the house has a waterfront view (Yes/No).
7. View – View rating from 0 to 4.
8. Condition – House condition rating from 1 to 5.
9. Sqft Above – Area above ground level.
10. Sqft Basement – Basement area in square feet.
11. Year Built – Year in which the house was constructed.
12. Year Renovated – Year in which the house was renovated.
13. City – Location of the house.
14. Country – Country information (USA).

## 6. Installation and Setup (Step-by-Step Manual)

### Step 1: Clone the GitHub Repository

Open your terminal or command prompt and execute:

```bash
git clone <your-github-repository-url>
```

### Step 2: Open the Project Folder

```bash
cd <project-folder-name>
```

### Step 3: Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate the virtual environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux/Mac:**
```bash
source venv/bin/activate
```

### Step 4: Install Required Libraries

Install all dependencies using the requirements file:

```bash
pip install -r requirements.txt
```

### Step 5: Check Project Files

Make sure the following files are available:

```text
House-Price-Prediction/
│
├── app.py
├── index.html
├── House_price_prediction.pkl
├── requirements.txt
└── README.md
```

**Note:** The `index.html` file must be placed inside a folder named `templates` because Flask uses `render_template()` to load HTML templates.

The recommended folder structure is:

```text
House-Price-Prediction/
│
├── app.py
├── House_price_prediction.pkl
├── requirements.txt
│
├── templates/
│   └── index.html
│
└── README.md
```

### Step 6: Run the Application

Execute the following command:

```bash
python app.py
```

### Step 7: Open the Application in Browser

After running the application, open your browser and visit:

```text
http://127.0.0.1:5000/
```

The House Price Prediction homepage will appear.

## 7. How to Use the Application

1. Open the application in your web browser.
2. Enter the number of bedrooms and bathrooms.
3. Enter the living area and lot size.
4. Enter the number of floors.
5. Select whether the house has a waterfront.
6. Enter the view rating and house condition.
7. Enter the above-ground and basement areas.
8. Enter the construction and renovation years.
9. Select the city from the dropdown list.
10. Click the **Predict House Price** button.
11. The application displays the estimated house price in USD.

## 8. Working Process

The application follows these steps:

1. The user enters house details through the HTML form.
2. Flask receives the submitted information through the `/predict` route.
3. The input values are converted into the required numerical format.
4. The selected city is converted into its corresponding numerical value using city mapping.
5. Country information is encoded as `0`.
6. Pandas creates a DataFrame containing the 14 input features.
7. The pre-trained Machine Learning model loads the input data and predicts the house price.
8. The predicted price is displayed on the webpage.

## 9. Application Output

After submitting the house details, the application displays:

**Predicted House Price**

The predicted value is displayed in US Dollars ($).

## 10. Important Notes

- Python must be installed on your system.
- All required dependencies must be installed before running the application.
- The trained model file must be available in the project directory.
- The HTML file must be placed inside the `templates` folder.
- The city names and their numerical mappings must match the trained model's expected input.
- The application currently uses the USA as the country.
- The Flask application runs in debug mode in the provided code.

## 11. Conclusion

The House Price Prediction project demonstrates how Machine Learning can be integrated with a Flask web application to estimate house prices. It provides an easy-to-use interface for entering property details and obtaining price predictions using a pre-trained Machine Learning model.

---
