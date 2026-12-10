# Mini Weather Dashboard

A small Flask web app that shows a 24-hour temperature line chart (Chart.js) for a selected country and city.
Note: temperatures are randomly generated around a base value per city (demo data, not a live weather API).

## Run locally
```bash
python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
Open http://127.0.0.1:5000

## Structure
```
app.py
requirements.txt
templates/index.html
static/style.css
static/script.js
```
