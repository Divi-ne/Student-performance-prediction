# Student Performance Prediction

A Machine Learning powered web application that predicts student performance based on various factors like study hours, previous scores, and extracurricular activities. Built with Django and Scikit-Learn.

## Features

*   **Performance Prediction API**: accurate predictions using a trained Random Forest Regressor.
*   **Web Interface**: specialized views for user interaction.
*   **Data Processing**: Handles categorical data encoding and feature scaling.

## Tech Stack

*   **Backend**: Django, Django REST Framework
*   **Machine Learning**: Scikit-Learn, Pandas, NumPy, Joblib
*   **Database**: SQLite (default)

## Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/Divi-ne/Student-performance-prediction.git
    cd student-performance-prediction
    ```

2.  **Create and activate a virtual environment** (optional but recommended)
    ```bash
    python -m venv venv
    # Windows
    venv\Scripts\activate
    # Linux/Mac
    source venv/bin/activate
    ```

3.  **Install dependencies**
    ```bash
    pip install -r student_ml/requirements.txt
    ```

4.  **Run Migrations**
    ```bash
    python manage.py migrate
    ```

## Usage

### Running the Server
```bash
python manage.py runserver
```
Access the application at `http://127.0.0.1:8000/`.

### API Endpoint

**POST** `/api/predict/` (Adjust URL based on your `urls.py` configuration)

**Request Body:**
```json
{
    "hours_studied": 7,
    "previous_scores": 85,
    "extracurricular": true,
    "sleep_hours": 8,
    "sample_papers": 5
}
```

**Response:**
```json
{
    "predicted_performance_index": 92.5
}
```

## Model Training

The model is pre-trained and saved as `model.pkl`. To retrain the model with new data:

1.  Update `dataset.csv` in `student_ml/performance/`.
2.  Run the training script (needs to be executed via Django shell or specific management command if configured, or standalone if paths are adjusted).
