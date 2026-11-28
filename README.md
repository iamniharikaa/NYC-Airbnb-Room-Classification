# NYC Airbnb Room Type Predictor

A machine learning web app that predicts the room type of a New York City Airbnb listing (**Entire home/apt**, **Private room**, or **Shared room**) from its location, price, availability, and review history.

A scikit-learn pipeline is served through a **FastAPI** backend. A static **HTML, CSS, and JavaScript** frontend sends the listing details to the API and displays the predicted room type along with the probability for each class.

> **Live API:** https://nyc-airbnb-room-classification-e3g9.onrender.com
> Status check: `GET /` · Interactive API docs: `/docs`

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Model Input](#model-input)
- [API Reference](#api-reference)
- [Getting Started](#getting-started)
- [Deployment](#deployment)
- [Model Notes](#model-notes)
- [Limitations](#limitations)

## Features

- Predicts room type from 10 listing attributes
- Returns class probabilities, not just the top label
- Automatic input validation with Pydantic
- REST API with built-in interactive documentation (Swagger UI at `/docs`)
- Frontend with an API status indicator and a "Try an example" button that fills in sample NYC listings
- Responsive, dark-themed interface with animated results

## Tech Stack

| Layer      | Technology                                  |
|------------|---------------------------------------------|
| Model      | scikit-learn pipeline, pandas, joblib       |
| Backend    | FastAPI, Pydantic, Uvicorn                  |
| Frontend   | HTML5, CSS3, vanilla JavaScript             |
| Hosting    | Render (backend)                            |

## Project Structure

```
.
├── main.py                # FastAPI app: loads the model, validates input, exposes routes
├── Model_Pipeline.pkl     # Saved scikit-learn pipeline (preprocessing + classifier)
├── requirements.txt       # Pinned Python dependencies
├── runtime.txt            # Python version used for deployment
├── .gitignore             # Files Git should not track
├── index.html             # Frontend page structure
├── style.css              # Frontend styling
└── script.js              # Frontend logic: form handling, API calls, result rendering
```

## Model Input

The `POST /predict` endpoint expects the following fields. FastAPI rejects any request that doesn't meet these rules with a `422` response.

| Field                            | Type   | Allowed values        | Description                                                        |
|----------------------------------|--------|-----------------------|--------------------------------------------------------------------|
| `latitude`                       | float  | -90 to 90             | Latitude of the listing                                            |
| `longitude`                      | float  | -180 to 180           | Longitude of the listing                                           |
| `price`                          | float  | greater than 0        | Price per night in USD                                             |
| `minimum_nights`                 | int    | 1 to 365              | Minimum number of nights per booking                               |
| `number_of_reviews`              | int    | 0 or more             | Total number of reviews                                            |
| `reviews_per_month`              | float  | 0 or more             | Average reviews per month                                          |
| `calculated_host_listings_count` | int    | 0 or more             | Number of listings owned by the host                               |
| `availability_365`               | int    | 0 to 365              | Days the listing is available per year                             |
| `neighbourhood_group`            | string | non-empty             | Borough: Manhattan, Brooklyn, Queens, Bronx, or Staten Island      |
| `neighbourhood`                  | string | non-empty             | Neighbourhood name, for example `Williamsburg`                     |

## API Reference

### `GET /`

Returns a greeting string. The frontend calls this route to check whether the API is reachable.

### `POST /predict`

Predicts the room type for one listing.

**Example request**

```json
{
  "latitude": 40.7484,
  "longitude": -73.9857,
  "price": 120,
  "minimum_nights": 2,
  "number_of_reviews": 84,
  "reviews_per_month": 2.3,
  "calculated_host_listings_count": 1,
  "availability_365": 210,
  "neighbourhood_group": "Manhattan",
  "neighbourhood": "Midtown"
}
```

**Example response** (illustrative values)

```json
{
  "Predicted_room_type": "Entire home/apt",
  "Probability": [0.78, 0.17, 0.05]
}
```

`Probability` lists the probability for each class in this order: `Entire home/apt`, `Private room`, `Shared room`.

## Getting Started

### Prerequisites

- Python 3.12 (matches `runtime.txt`)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Create and activate a virtual environment

**Windows (PowerShell)**

```powershell
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the API

Run this command from the project folder, because the model file is loaded by a relative path:

```bash
uvicorn main:app --reload
```

The API will be available at `http://127.0.0.1:8000`. Open `http://127.0.0.1:8000/docs` to try the endpoints in the browser.

### 5. Run the frontend

Open `index.html` in your browser. By default, `script.js` sends requests to the live API. To use your local server instead, change `API_BASE_URL` at the top of `script.js`:

```js
const API_BASE_URL = "http://127.0.0.1:8000";
```

## Deployment

The backend is deployed on [Render](https://render.com) as a web service with these settings:

| Setting         | Value                                                  |
|-----------------|--------------------------------------------------------|
| Runtime         | Python 3.12 (from `runtime.txt`)                       |
| Build command   | `pip install -r requirements.txt`                      |
| Start command   | `uvicorn main:app --host 0.0.0.0 --port $PORT`         |

After deploying, set `API_BASE_URL` in `script.js` to your Render URL.

## Model Notes

- **Preprocessing is built in.** The pipeline receives the raw columns, including the text fields `neighbourhood_group` and `neighbourhood`, and encodes them internally. The API passes the values through unchanged.
- **Class order matters.** scikit-learn stores classes in alphabetical order. The frontend pairs each probability with its label by position, so the order must stay `Entire home/apt`, `Private room`, `Shared room`.
- **Version compatibility.** The pipeline was saved with `joblib`. Load it with the same scikit-learn version listed in `requirements.txt` (`1.6.1`), or unpickling may fail.

## Limitations

- Predictions reflect patterns in the training data. They estimate the most likely room type and are not an official classification of a listing.
- CORS is set to allow all origins (`allow_origins=["*"]`). Restrict this to your frontend's domain in production.
- The API URL is hardcoded in `script.js`, so each environment needs a manual change.
- On free hosting tiers, the server can go to sleep after a period of inactivity, which makes the first request slow.
