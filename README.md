# 🏠 Bengaluru House Price Prediction

Learning project: built by following the codebasics "Bangalore Home Prices" tutorial to learn the full workflow (data cleaning, modelling, Flask API and a web page).

A machine learning web app that estimates house prices in Bengaluru from total area, number of bedrooms (BHK), bathrooms and location. A Flask API serves a trained Linear Regression model, and a simple HTML/CSS/JavaScript page shows the estimate in lakh rupees.

![App screenshot](website_images/homepage.png)

## 📊 Dataset
-  Source: Bengaluru house price data (public dataset)
- Raw data: `data/raw_data.csv` (13,320 listings)
- Cleaned data: `data/cleaned_data.csv`
- Model inputs: total area (sq ft), bathrooms, BHK, location (241 locations)
- Target: price in lakh rupees

## 🔄 Workflow
1. **Clean the data** in `Bangalore_House_Data.ipynb`: drop unused columns (`area_type`, `society`, `balcony`, `availability`) and rows with missing values.
2. **Prepare features:** turn `size` ("2 BHK", "4 Bedroom") into a number, and turn area ranges like "2100 - 2850" into their average.
3. **Group rare locations:** locations with 10 or fewer listings are grouped as "other".
4. **Remove outliers:** very small rooms (under 300 sq ft per BHK), unusual price per sq ft within each location, unusual BHK pricing, and houses with 2 or more extra bathrooms than bedrooms. 7,251 listings remain.
5. **Train:** one-hot encode location, split 80/20, and fit Linear Regression.
6. **Serve:** the model is saved in `server/artifacts/` and used by the Flask API.

## 📈 Results
- R² on the 20% test set: **0.85**
- 5-fold shuffled cross-validation R²: **0.82** on average (range 0.77 to 0.85)
- Model comparison with GridSearchCV: Linear Regression 0.82, Decision Tree 0.72, Lasso 0.69, so Linear Regression was chosen.

## 🛠 Tech Used
Python, Pandas, NumPy, Matplotlib, scikit-learn, Flask, HTML, CSS, JavaScript

## 🔌 API
- `GET /get_location_names` returns the list of locations.
- `POST /predict_home_price` takes `total_sqft`, `location`, `bhk` and `bath` as JSON and returns `estimated_price` in lakh.

## 📁 Project Structure
- `Client/`: web page (`app.html`, `app.css`, `app.js`)
- `server/`: Flask server (`server.py`), helper code (`util.py`) and saved model (`artifacts/model.pkl`, `artifacts/columns.json`)
- `data/`: raw and cleaned datasets
- `website_images/`: screenshot
- `Bangalore_House_Data.ipynb`: data cleaning and model training

## 🚀 Run it locally
Developed with Python 3.13, NumPy 2.2.4 and scikit-learn 1.6.1.

1. Install the packages: `pip install flask numpy==2.2.4 scikit-learn==1.6.1`
   (`requirements.txt` is an export of my whole Anaconda environment, so don't use it.)
2. Open `server/util.py`. In `load_saved_artifacts()`, set `columns_path` and `model_path` to the full paths of `server/artifacts/columns.json` and `server/artifacts/model.pkl` on your computer.
3. Start the server: `python server/server.py`
4. Open `Client/app.html` in your browser, choose a location and click **Estimate Price**.

To re-run the notebook, the first cell reads `Bengaluru_House_Data.csv`. Use `data/raw_data.csv` (or rename it) and keep it next to the notebook.

## ⚠️ Limits
- Linear Regression is a simple baseline, and the data covers only Bengaluru listings.
- Outliers were removed using price per sq ft before the train/test split, so the scores are somewhat optimistic.
- The prices are estimates, not valuations.

## 👤 Author
Surabhi H R 
· [LinkedIn](https://www.linkedin.com/in/surabhihr/) 
· License: MIT
