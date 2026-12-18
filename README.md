# 📘 Data Science Projects: Stock Analysis & Neighbourhood Clustering

This repository contains three data science projects:

1. A notebook summarising the **Data Science ecosystem** (languages, libraries, tools).
2. A notebook that **extracts and visualises stock data** for Tesla and GameStop, using the `yfinance` API and web scraping.
3. A **presentation** that uses **K-Means clustering** and the Foursquare API to recommend neighbourhoods in Scarborough, Toronto.

---

## 📁 What's in This Repository

```text
AI_ML_Based_Disease_Detection/
├── DataScienceEcosystem.ipynb        # Data science tools & ecosystem summary
├── Completed Final Assignment.ipynb  # Extracting and visualising stock data (Tesla & GameStop)
└── Presentation.pdf                  # Report: neighbourhood clustering in Scarborough
```

| File | Topic | Skills shown |
|---|---|---|
| `DataScienceEcosystem.ipynb` | Data science tools | Markdown, tables, lists, simple Python arithmetic |
| `Completed Final Assignment.ipynb` | Stock data analysis | APIs (`yfinance`), web scraping (`requests`, BeautifulSoup), Pandas cleaning, Plotly charts |
| `Presentation.pdf` | Neighbourhood clustering | Data collection, Foursquare API, K-Means clustering, Folium maps |

---

## 1️⃣ Data Science Ecosystem (`DataScienceEcosystem.ipynb`)

A short notebook that summarises:
- **Popular data science languages:** Python, R, Julia, SQL, Java, MATLAB
- **Common libraries:** Pandas, NumPy, Matplotlib, Beautiful Soup
- **A table of tools:** Python, Scikit-learn, R
- **Basic Python arithmetic**, e.g. converting 200 minutes to hours (`200 / 60 = 3.33`)

---

## 2️⃣ Extracting and Visualising Stock Data (`Completed Final Assignment.ipynb`)

### What it does
| Step | Task | How |
|---|---|---|
| Q1 | Get Tesla (**TSLA**) share-price history | `yfinance.Ticker("TSLA").history(period="max")` |
| Q2 | Scrape Tesla's annual revenue | `requests` + `BeautifulSoup` + `pd.read_html` on a revenue web page, then strip `$` and `,` |
| Q3 | Get GameStop (**GME**) share-price history | `yfinance.Ticker("GME").history(period="max")` |
| Q4 | Scrape GameStop's revenue | Same scraping approach on the GME sample page |
| Q5 | Plot Tesla share price vs. revenue | `make_graph()`: a two-panel Plotly chart (price on top, revenue below), data up to June 2021 |
| Q6 | Plot GameStop share price vs. revenue | Same `make_graph()` function |

### How it works
```text
yfinance API ──► share-price DataFrame ─┐
                                        ├──► make_graph() ──► Plotly 2-panel chart
Web page ──► BeautifulSoup ──► revenue ─┘
             (clean $ and ,)
```

---

## 3️⃣ Finding the Best Neighbourhood in Scarborough (`Presentation.pdf`)

**Problem:** people moving to Scarborough (Toronto, Canada) need to compare neighbourhoods by housing prices, school ratings and nearby amenities (cafés, supermarkets, hospitals, transport, etc.).

**Data:**
- Postal codes, latitude and longitude of Toronto neighbourhoods, scraped from [Wikipedia: List of postal codes of Canada: M](https://en.wikipedia.org/wiki/List_of_postal_codes_of_Canada:_M)
- Nearby venues (name, category, location) for each neighbourhood from the **Foursquare API**

**Method:**
1. Scrape the neighbourhood list and coordinates.
2. Query Foursquare for venues around each neighbourhood.
3. Find the most common venue types per neighbourhood.
4. Group similar neighbourhoods with **K-Means clustering** (Scikit-learn).
5. Map the clusters with **Folium**, and compare average housing prices and school ratings per cluster.

**Result:** 103 locations grouped into **10 clusters** of similar neighbourhoods, with charts of average house price and school rating per cluster to support the choice of where to live.

**Libraries:** Pandas, Scikit-learn (K-Means), Folium, Foursquare API.

---

## 🚀 How to Run

### Option A: Google Colab (easiest)
1. Open [Google Colab](https://colab.research.google.com/).
2. Go to **File → Open notebook → GitHub**, paste this repo's URL, and select a notebook.
3. Click **Runtime → Run all**.

### Option B: Run locally
```bash
git clone https://github.com/PrajeetDesai/AI_ML_Based_Disease_Detection.git
cd AI_ML_Based_Disease_Detection

python -m venv .venv
# Windows: .venv\Scripts\activate    Mac/Linux: source .venv/bin/activate

pip install yfinance pandas numpy requests beautifulsoup4 html5lib lxml plotly nbformat jupyter
jupyter notebook
```
Open a notebook and run the cells from top to bottom.

> 💡 The first cell of the stock notebook pins old versions (`yfinance==0.1.67`) and uses `mamba`, which may not be available on your machine. **Skip that cell** and use the `pip install` line above instead. Old `yfinance` versions no longer work with Yahoo Finance.

### Viewing the presentation
`Presentation.pdf` opens directly on GitHub or in any PDF viewer. No code is needed.

---

## ⚠️ Known Issues in the Saved Stock Notebook

- **Empty share-price data:** the saved run shows empty `tesla_data` and `gme_data`. Yahoo Finance couldn't be reached (SSL error / "symbol may be delisted") when the notebook was run. Re-running with an up-to-date `yfinance` fixes this.
- **GameStop revenue shows Tesla's numbers:** in Question 4 the GME page is never downloaded again (`html_data = requests.get(url).text` is missing), so the Tesla page is parsed a second time.
- **Question 6 plots Tesla data:** the GameStop graph function uses `tesla_data` and `tesla_revenue` instead of `gme_data` and `gme_revenue`.

---

## 🛠️ Tech Stack

Python · Jupyter Notebook · Pandas · NumPy · yfinance · Requests · BeautifulSoup · Plotly · Scikit-learn · Folium · Foursquare API

## 👤 Author

**Prajeet G Desai** · GitHub: [@PrajeetDesai](https://github.com/PrajeetDesai)
