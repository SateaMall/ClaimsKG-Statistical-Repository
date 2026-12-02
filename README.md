# ClaimsKG Statistical Observatory

A web application to explore statistics on fact-checked claims from [ClaimsKG](https://data.gesis.org/claimskg/), a knowledge graph that gathers about 74,000 claims verified by fact-checking websites (PolitiFact, AFP, Snopes, etc.) and annotated with DBpedia entities.

The observatory turns this RDF data into interactive graphs: you can see how true, false and mixed claims evolve over time, which entities and topics appear the most, and compare them across sources, languages and periods. Every graph can be downloaded as an image or as a data file for further analysis.

The project was built during the first year of the Master's degree in Computer Science at the University of Montpellier (2023-2024), with the LIRMM research team, supervised by Konstantin Todorov.

## Overview

### Home page

The home page gives a quick summary of the dataset: number of claims, number of reviews, and the period they cover.

![Home page](Rapport/Homepage.png)

### Dashboard

The dashboard shows the distribution of claims by truth rating (true, false, mixture, other), the number of claims over time, the most cited entities and the breakdown by fact-checking source. Graphs are built with Plotly, so they support zoom, hover and export. A filter panel lets you restrict the data by dates and entities.

![Dashboard](Rapport/Dashboard.jpg)

### Search

The search page offers three modes: by topic, by entity, or by a combination of a topic and several entities, over a chosen date range. Entities are suggested with autocomplete, and the results are displayed as the same kind of graphs as the dashboard.

![Search engine](Rapport/search_engine.png)

## Architecture

![Architecture](Rapport/schema.png)

- **Data extraction**: the backend queries the public ClaimsKG SPARQL endpoint (Virtuoso triple store) with paginated requests. Results of each page are cached in Redis, so a new extraction does not hit the endpoint again for pages already fetched.
- **Transformation**: the results are cleaned with pandas and saved as CSV dataframes (claims, entities, keywords, topics).
- **Backend**: a Flask API loads these dataframes once at startup, computes the metrics (counts per label, per date, per source, per language, per entity, per topic) and returns the graphs as JSON. Most endpoints accept optional date and entity filters in the URL.
- **Frontend**: an Angular 17 application with Tailwind CSS, Angular Material and Plotly, which calls the API and renders the graphs.

The full project report (in French) is available here: [Rapport/rapport-claimsKG.pdf](Rapport/rapport-claimsKG.pdf).

## Tech stack

| Layer | Technologies |
|---|---|
| Data | SPARQL, SPARQLWrapper, Redis, pandas |
| Backend | Python, Flask, Flask-CORS |
| Frontend | Angular 17, TypeScript, Tailwind CSS, Angular Material, Plotly |

## Installation and deployment

### 0. Prerequisites

- Python 3
- Redis server installed
- Node.js v18.13 or later

### 1. Clone the project

```bash
git clone git@github.com:SateaMall/ClaimsKG-Statistical-Repository.git
cd ClaimsKG-Statistical-Repository
```

### 2. Install the backend dependencies

```bash
cd claimsKG-Backend
pip install -r requirements.txt
```

### 3. Start the Redis server

Redis is used to cache the SPARQL queries while the dataframes are generated.

```bash
redis-server
```

### 4. Run the backend

```bash
python3 app.py
```

### 5. Generate the dataframes

Open this link in your browser. It queries the ClaimsKG SPARQL endpoint and writes the CSV files into `claimsKG-Backend/modules`. This step can take some time.

```
http://127.0.0.1:5000/update_dataframes
```

### 6. Download the topic dataframe

Download the topic file here: [df_topic.tsv on Google Drive](https://drive.google.com/file/d/1VG-3ZnDwHTbzQ_ZyeU4e4TVN0rZVk7c0/view?usp=drive_link)

### 7. Copy it into the backend

Make sure the file is named `df_topic.tsv`, then place it in:

```
ClaimsKG-Statistical-Repository/claimsKG-Backend/modules
```

### 8. Restart the backend

Stop `app.py` and run it again, so it loads all the dataframes:

```bash
python3 app.py
```

### 9. Install the frontend dependencies

```bash
cd ../ClaimsKG-Interface
npm install
```

### 10. Run the interface

```bash
npm start
```

The application is then available at `http://localhost:4200`.

## Authors

- Mohamad Satea Almallouhi
- Thomas Laguerre
- Ayoub Chenini
