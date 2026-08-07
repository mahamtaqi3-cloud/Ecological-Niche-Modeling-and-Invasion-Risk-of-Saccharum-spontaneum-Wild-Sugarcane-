# Invasive Species Niche Modeling: *Saccharum spontaneum* (Wild Sugarcane)

A data science workflow to investigate the invasion biology and habitat suitability of wild sugarcane (*Saccharum spontaneum*) using real-world biodiversity occurrences and machine learning models.

---

## 🌍 Project Overview

Understanding the ecological drivers and geographic distribution of invasive weed species is critical for preventing landscape-level ecological disruption. This project builds an **Ecological Niche Model (ENM)** prototype that integrates:

* **Real-time open-access biodiversity data** pulled directly via the Global Biodiversity Information Facility (GBIF) API.
* **Pseudo-absence background generation** to accurately contrast presence points against environmental bounds.
* **Machine Learning classification (Random Forest)** to map out current habitat suitability and potential invasion risk gradients.

---

## 🛠️ Tech Stack & Libraries

* **Language:** Python
* **Data Retrieval:** `pygbif`
* **Data Manipulation & Spatial Analysis:** `pandas`, `numpy`, `geopandas`, `shapely`
* **Machine Learning:** `scikit-learn` (Random Forest Classifier)
* **Visualization:** `matplotlib`

---

## 🚀 Quick Start & Installation

1. **Clone the repository:**
```bash
git clone https://github.com/your-username/saccharum-niche-modeling.git
cd saccharum-niche-modeling

```


2. **Install dependencies:**
```bash
pip install -r requirements.txt

```


3. **Run the Notebook:**
Open the main notebook in Jupyter or upload it straight to **Google Colab** to execute the pipeline interactively.

---

## 📊 Methodology Snapshot

1. **Data Extraction:** Queries the GBIF database for georeferenced records of *Saccharum spontaneum*.
2. **Background Sampling:** Generates spatial pseudo-absence points to represent background environmental conditions.
3. **Classification & Evaluation:** Trains a Random Forest classifier using spatial coordinates/environmental proxies, measuring predictive power via **ROC-AUC scoring**.
4. **Risk Mapping:** Visualizes high-risk invasion zones using custom heatmaps.

---

## 🔮 Future Enhancements

* Integrating high-resolution bioclimatic raster layers (e.g., WorldClim) for true temperature and precipitation gradients.
* Expanding the pipeline to incorporate Genotype-Environment Association (GEA) workflows and redundancy analysis (RDA).

---

## 📜 License

This project is open-source and available under the [MIT License](https://www.google.com/search?q=LICENSE).
