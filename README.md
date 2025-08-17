# Medicine Recommendation System

A Flask-based web application that uses machine learning to predict
diseases from symptoms and provide complete health recommendations.

## Features

-   **Disease Prediction**: AI-driven system that analyzes symptoms and
    predicts 41 different diseases\
-   **Comprehensive Recommendations**: Includes:
    -   Disease descriptions\
    -   Precautions\
    -   Suggested medications\
    -   Diet recommendations\
    -   Workout and lifestyle guidance\
-   **Modern UI**: Clean, responsive design using Bootstrap\
-   **Real-time Results**: Instant predictions and recommendations

## Supported Diseases

The system can predict and provide guidance for 41 conditions such as:

-   Fungal infection, allergy, GERD\
-   Diabetes, hypertension, migraine\
-   Hepatitis (A--E)\
-   Tuberculosis, pneumonia, typhoid\
-   Heart attack, arthritis, and more

## Technology Stack

-   **Backend**: Python Flask\
-   **Machine Learning**: Scikit-learn (SVC, Random Forest)\
-   **Frontend**: HTML, CSS, Bootstrap 5\
-   **Data Processing**: Pandas, NumPy\
-   **Model Storage**: Pickle files

## Installation

Clone the repository:

``` bash
git clone https://github.com/Sunil-0507/MediGuide
cd Medicine-Recommendation-System
```

Create a virtual environment and activate it:

``` bash
python -m venv venv

# On Windows
venv\Scripts\activate  

# On macOS/Linux
source venv/bin/activate
```

Install the required dependencies:

``` bash
pip install flask pandas numpy scikit-learn
```

## Usage

Run the Flask application:

``` bash
python main.py
```

Open your browser and go to:

    http://localhost:5000

Enter your symptoms separated by commas (for example:
`cough, fever, headache`) and receive instant disease predictions with
recommendations.

## Project Structure

    Medicine-Recommendation-System/
    ├── main.py                          # Flask application
    ├── templates/                       # HTML templates
    │   ├── index.html                   # Main page
    │   ├── about.html                   # About page
    │   ├── contact.html                 # Contact page
    │
    ├── static/                         # Static assets
    │   └── heal.jpg                    # Application image
    ├── dataset/                        # Dataset files (not included)
    ├── model/                          # Trained ML models (not included)
    └── README.md                       # Documentation

## API Endpoints

-   `GET /` → Home page with input form\
-   `POST /predict` → Predicts disease from symptoms\
-   `GET /about` → About page\
-   `GET /contact` → Contact page

## Machine Learning Model

-   **Primary Model**: Support Vector Classifier (SVC) with linear
    kernel\
-   **Accuracy**: 100% on test dataset\
-   **Features**: 132 symptoms mapped to binary vectors\
-   **Output**: 41 disease predictions
