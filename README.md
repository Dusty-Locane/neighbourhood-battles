# 🗺️ The Battle of Neighborhoods

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![Foursquare API](https://img.shields.io/badge/API-Foursquare-purple.svg)](https://location.foursquare.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An advanced location-based data science project that leverages geospatial data, machine learning, and venue clustering techniques to perform comparative analysis between different neighborhoods. This project helps businesses, travelers, or home buyers make data-driven decisions on where to set up or relocate.

---

## 📌 Project Overview

When moving to a new city or opening a new business branch, finding the right location is critical. This project aims to analyze the similarities and differences between neighborhoods across different areas using geolocation data.

By extracting venue types, ratings, and densities, we group neighborhoods into clusters to discover hidden patterns and find "look-alike" neighborhoods across regions.

### 🚀 Key Features
- **Geospatial Data Extraction**: Web scraping or API integration to gather neighborhood data and postal codes.
- **Geocoding**: Converting physical addresses and locations into latitude and longitude coordinates using **Geopy**.
- **Foursquare API Integration**: Fetching real-time venue information, categories, and localized venue density within a specified radius.
- **Machine Learning Clustering**: Applying **K-Means Clustering** to segment neighborhoods based on their venue profiles.
- **Interactive Visualizations**: Generating insightful maps using **Folium** to overlay cluster details dynamically.

---

## 🛠️ Tech Stack & Libraries

The project is built entirely in **Python** using standard data science and geospatial libraries:

* **Data Manipulation**: `pandas`, `numpy`
* **Web Scraping & API Data Fetching**: `requests`, `BeautifulSoup4`
* **Geospatial Processing**: `geopy` (Nominatim)
* **Machine Learning**: `scikit-learn` (K-Means)
* **Data Visualization**: `matplotlib`, `seaborn`
* **Map Rendering**: `folium`

---

## 📂 Project Architecture & Methodology

The analytical workflow is divided into five distinct stages:

1. **Data Collection & Scraping:** Scraping postal code tables or importing neighborhood boundary datasets.
2. **Geocoding:** Retrieving exact coordinates (Latitude/Longitude) for every targeted neighborhood area.
3. **Exploratory Data Analysis (EDA):** Utilizing the **Foursquare API** to explore nearby venues (cafes, restaurants, parks, gyms, schools) for each coordinate.
4. **Feature Engineering:** Transforming text categories into numeric venue frequency vectors per neighborhood via one-hot encoding.
5. **K-Means Clustering & Mapping:** Determining optimal clusters to group mathematically similar neighborhoods together and visualizing them on interactive maps.

---

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3.8+ installed. You will also need a **Foursquare Developer Account** to generate API credentials.

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Siddharth-Mishra-Personal/Neighbourhood-Battles.git](https://github.com/Siddharth-Mishra-Personal/Neighbourhood-Battles.git)
   cd Neighbourhood-Battles/Battle-of-Neighbourhoods-master
