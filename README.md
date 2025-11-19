# Iris Flower Species Predictor

This is a simple web application that predicts the species of an Iris flower based on its sepal and petal measurements. The application is built with FastAPI and uses a logistic regression model trained on the Iris dataset from scikit-learn.

## Setup

To run this application, you will need Python 3.11.5 or higher.

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Create and activate a virtual environment (optional but recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## Usage

1.  **Start the application:**
    ```bash
    uvicorn app:app --host 127.0.0.1 --port 8000
    ```

2.  **Open your web browser** and navigate to `http://127.0.0.1:8000`.

You will see a simple interface where you can enter the sepal length, sepal width, petal length, and petal width of an Iris flower. Click the "Predict" button to see the predicted species.

### API Endpoint

You can also interact with the prediction endpoint programmatically.

*   **Endpoint:** `/predict`
*   **Method:** `POST`
*   **Request Body:**
    ```json
    {
      "sepal_length": 5.1,
      "sepal_width": 3.5,
      "petal_length": 1.4,
      "petal_width": 0.2
    }
    ```
*   **Success Response:**
    *   **Code:** 200
    *   **Content:**
        ```json
        {
          "prediction": "setosa"
        }
        ```
