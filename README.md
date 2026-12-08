# Next-Day PM2.5 Concentration Forecasting in Beijing

## Team
- Nursultan Zhantuar
- Maxim Abakarov
- Boris Dubovoy
- Course: Data Mining, Kazakh-British Technical University (KBTU)

## Problem
At the end of day *t*, this project forecasts the next-day (*t+1*) daily mean PM2.5 concentration (ug/m3) at each of Beijing's 12 monitoring stations using only measurements available up to midnight of day *t*. Because PM2.5 is strongly linked to respiratory and cardiovascular disease, reliable next-day forecasts allow authorities to issue timely air-quality alerts and enable residents to plan outdoor activities before pollution episodes peak.

Research questions:
- **RQ1:** How strong are the trend and seasonal components (annual, weekly, daily) of PM2.5 in Beijing, and did pollution decrease over 2013–2017?
- **RQ2:** Which weather conditions (wind direction, wind speed, humidity, pressure) are associated with high PM2.5, and are the differences statistically significant?
- **RQ3:** Do machine learning models with lag, rolling, and weather features beat naive persistence and climatology baselines, and which model family performs best?
- **RQ4:** How much would a weather forecast for day *t+1* improve predictions, using observed day *t+1* weather as a "perfect forecast" upper bound?

## Dataset Link
- https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data
- **Source & Size:** UCI Machine Learning Repository (Beijing Municipal Environmental Monitoring Center and China Meteorological Administration); 420,768 hourly records and 18 columns across 12 stations (35,064 hours per station) from March 1, 2013 to February 28, 2017 (aggregated to 17,532 station-days).
- **Automatic Retrieval:** On first run, the notebook automatically downloads the 8.2 MB ZIP archive from UCI and extracts the 12 station CSV files into `PRSA_Data_20130301-20170228/`.

## Setup Instructions
- **Python Version:** [TODO: specify Python version, e.g., Python 3.10+]
- **Internet Access:** Required on the first run so the notebook can automatically download the dataset from UCI.
- **Virtual Environment & Dependencies:** Create a virtual environment, save the packages below into `requirements.txt`, and install them:
  ```bash
  python -m venv .venv
  source .venv/bin/activate        # Windows: .venv\Scripts\activate
  pip install -r requirements.txt
  ```
- **`requirements.txt` contents (unpinned, matching notebook imports):**
  ```text
  requests
  pandas
  numpy
  matplotlib
  seaborn
  scipy
  scikit-learn
  statsmodels
  jupyter
  ```

## File Structure
```text
.
├── Beijing_PM25_Forecasting.ipynb   # Main analysis, preprocessing, EDA, and modeling notebook
├── README.md                        # Project overview, setup instructions, and exact run order
├── requirements.txt                 # Python package dependencies
├── report.pdf                       # Final project report (approximately 5-8 pages)
├── presentation.pptx                # Defense presentation (10-15 slides)
└── PRSA_Data_20130301-20170228/     # [Generated] 12 station CSV files extracted by the notebook
```

## Exact Run Order
1. Open a terminal in the repository root directory.
2. Create a Python virtual environment: `python -m venv .venv`
3. Activate the virtual environment: `source .venv/bin/activate` (or `.venv\Scripts\activate` on Windows).
4. Save the dependency list above to `requirements.txt` and install packages: `pip install -r requirements.txt`
5. Verify that an internet connection is available for the initial automatic dataset download.
6. Launch Jupyter (`jupyter notebook` or `jupyter lab`) and open `Beijing_PM25_Forecasting.ipynb`.
7. Execute all cells sequentially from top to bottom (`Kernel -> Restart & Run All`). Reproducibility is fixed via `RANDOM_STATE = 42` (expected runtime: not measured).
````[cite: 1, 2, 4]
