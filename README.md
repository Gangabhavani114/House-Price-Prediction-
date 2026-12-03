Here is your updated **GitHub README.md**, based on all four files you uploaded: `app.py`, `index.html`, `House_price_prediction.pkl`, and `requirements.txt`.

I've written it in a simple, professional, step-by-step manual format so anyone can understand and run your project.

# 🏠 House Price Prediction Using Machine Learning

## 1. Project Description

House Price Prediction is a Machine Learning-based web application developed using Python and Flask. This application predicts the estimated price of a house based on different property features such as bedrooms, bathrooms, living area, lot size, floors, house condition, location, and construction year.

The application provides a user-friendly web interface where users can enter house details and receive an estimated house price in US Dollars ($).

## 2. Project Objectives

- To predict house prices using Machine Learning.
- To develop a simple and user-friendly web application.
- To collect house details through an HTML form.
- To integrate a trained Machine Learning model with Flask.
- To display the predicted house price based on user inputs.

## 3. Technologies Used

- **Programming Language:** Python
- **Frontend:** HTML, CSS
- **Backend:** Flask
- **Machine Learning:** Scikit-learn
- **Data Processing:** Pandas, NumPy
- **Model Storage:** Pickle
- **Deployment:** Gunicorn and Render

## 4. Project Files Description

The project contains the following files:

| File Name                    | Description                                                                                              |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- |
| `app.py`                     | Main Python file that handles the Flask application, user inputs, data processing, and price prediction. |
| `index.html`                 | Frontend webpage used to enter house details and display prediction results.                             |
| `House_price_prediction.pkl` | Pre-trained Machine Learning model used to predict house prices.                                         |
| `requirements.txt`           | Contains the required Python libraries and their versions.                                               |

## 5. Input Features

The application takes the following 14 input features:

1. **Bedrooms:** Number of bedrooms in the house.
2. **Bathrooms:** Number of bathrooms.
3. **Sqft Living:** Total living area in square feet.
4. **Sqft Lot:** Total land area in square feet.
5. **Floors:** Number of floors in the house.
6. **Waterfront:** Indicates whether the property has a waterfront.
7. **View:** View rating between 0 and 4.
8. **Condition:** House condition rating between 1 and 5.
9. **Sqft Above:** Area above ground level.
10. **Sqft Basement:** Basement area in square feet.
11. **Year Built:** Year the house was constructed.
12. **Year Renovated:** Year the house was renovated.
13. **City:** Location of the house.
14. **Country:** Country information (USA).

## 6. Working Process

1. The user opens the House Price Prediction web application.
2. The user enters the required house details.
3. The HTML form sends the information to the Flask backend.
4. Flask receives the input values through the `/predict` route.
5. The input values are converted into numerical formats.
6. City names are converted into numerical values using city mapping.
7. Pandas creates a DataFrame containing the 14 input features.
8. The pre-trained Machine Learning model processes the input data.
9. The model predicts the estimated house price.
10. The predicted price is displayed on the webpage.

## 7. Installation and Setup (Step-by-Step Manual)

### Step 1: Install Python

Download and install Python from the official website:

[https://www.python.org/downloads/](https://www.python.org/downloads/)

### Step 2: Clone the GitHub Repository

Open Command Prompt or Terminal and execute:

```
git clone <your-github-repository-url>
```

### Step 3: Open the Project Folder

```
cd House-Price-Prediction
```

### Step 4: Create a Virtual Environment (Optional)

```
python -m venv venv
```

Activate the environment.

**Windows:**

```
venv\Scripts\activate
```

**Linux/Mac:**

```
source venv/bin/activate
```

### Step 5: Install Required Libraries

Install the dependencies using the requirements file:

```
pip install -r requirements.txt
```

### Step 6: Check the Project Folder Structure

Make sure all files are placed correctly.

```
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

**Important:** The `index.html` file must be placed inside the `templates` folder because Flask uses `render_template()` to load the webpage.

The model file must be present in the project root directory with the exact filename `House_price_prediction.pkl`.

### Step 7: Run the Application

Execute the following command:

```
python app.py
```

### Step 8: Open the Application

Open your web browser and visit:

```
http://127.0.0.1:5000/
```

The House Price Prediction homepage will appear.

## 8. How to Use the Application

1. Open the application in your browser.
2. Enter the number of bedrooms.
3. Enter the number of bathrooms.
4. Enter the living area and lot size.
5. Enter the number of floors.
6. Select the waterfront option.
7. Enter the view rating and house condition.
8. Enter the above-ground and basement areas.
9. Enter the construction year and renovation year.
10. Select the city from the dropdown list.
11. Click the **Predict House Price** button.
12. View the predicted house price displayed on the screen.

## 9. Output

The application displays the predicted house price based on the entered property details.

The result is displayed in US Dollars ($).

## 10. Deployment

The application can be deployed using Render.

Deployment steps:

1. Upload the project files to GitHub.
2. Make sure the model file is included in the repository.
3. Open [https://render.com/](https://render.com/).
4. Create a new Web Service.
5. Connect your GitHub repository.
6. Select Python as the runtime.
7. Enter the following build command:

```
pip install -r requirements.txt
```

8. Enter the following start command:

```
gunicorn app:app
```

9. Click Deploy.
10. Open the generated application URL to access the project.

## 11. Requirements

The project uses the following main Python libraries:

- Flask
- Pandas
- NumPy
- Scikit-learn
- Gunicorn

All required library versions are specified in `requirements.txt`.

## 12. Conclusion

The House Price Prediction project demonstrates the practical application of Machine Learning in real estate price estimation. By integrating a pre-trained Machine Learning model with Flask, the application provides a simple interface for users to enter property details and obtain estimated house prices.

This project helps demonstrate how Python, Machine Learning, and web development technologies can be combined to build a real-world prediction application.

---

**Project Name:** House Price Prediction Using Machine Learning

**Application:** Flask Web Application

**Prediction Output:** House Price in US Dollars ($)

## **Important before uploading to GitHub**

- Rename `House_price_prediction(2).pkl` to `House_price_prediction.pkl`.
- Put `index.html` inside the `templates` folder.
- Keep `app.py` and `requirements.txt` in the root directory.
- Keep the model version compatible with the Scikit-learn version specified in `requirements.txt`.

**You can copy the README above directly into your GitHub repository's&#x20;**`README.md`**&#x20;file.**
