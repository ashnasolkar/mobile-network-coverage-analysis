# Mobile Network Coverage Analysis

Big data analysis of over 4.7 million global cell tower records to identify which mobile carriers provide the best coverage across urban, suburban, and rural areas. Built using PySpark for scalable data processing and K-Means clustering to uncover meaningful patterns in tower distribution and signal characteristics.

---

## Live Dashboard

Explore the interactive Tableau Public dashboard:
[**Global Network Dashboard**](https://public.tableau.com/app/profile/ashna.solkar/viz/ALY6110_FinalProject/GlobalNetworkDashboard)

The dashboard includes:
- Global atlas view of cell tower distribution across 100+ countries
- Country-level drilldown with carrier performance, radio technology breakdown (2G–5G), and signal activity
- Cluster-level summaries for urban, suburban, and rural zones
- Time-series chart showing growth in tower deployments and signal activity

---

## Business Question

*Which mobile carrier provides the best network coverage in specific areas, particularly in remote or outdoor locations?*

---

## Dataset

| Property | Details |
|---|---|
| Source | OpenCelliD Global Cell Tower Dataset |
| Records | 4.7M+ cell tower records |
| Coverage | 100+ countries |
| Reference | MCC/MNC reference list from mcc-mnc.com |
| Key Variables | Radio type, signal range, GPS coordinates, sample count, carrier, country |

---

## Workflow

### 1. Data Ingestion
- Loaded cell tower CSV and MCC/MNC reference list using PySpark in Google Colab (connected via Google Drive)
- Merged datasets using left joins on MCC and MNC to enrich towers with country and carrier metadata

### 2. Data Cleaning
- Imputed missing values in country, country code, and network fields with `"Unknown"` to preserve all 4.7M records
- Confirmed no duplicate records using `dropDuplicates()`
- Converted Unix timestamps to human-readable datetime format using `from_unixtime()`
- Noted that `averageSignal` column contained only zero values — used signal `range` as proxy for coverage

### 3. Feature Engineering
- Designed a custom UDF to classify each tower as **Urban**, **Suburban**, or **Rural** based on radio technology type (GSM, CDMA, UMTS, LTE, NR) and estimated signal range
- Applied telecom engineering standards (3GPP) for range thresholds per radio type
- Converted `area_type` to numeric index using `StringIndexer` for use in clustering

### 4. K-Means Clustering
- Assembled features: latitude, longitude, signal range, area type index using `VectorAssembler`
- Standardized features using PySpark's `StandardScaler`
- Applied K-Means with k=3 (domain-driven: Urban / Suburban / Rural) using `seed=1`
- Evaluated using **Silhouette Score: 0.902** — strong cluster cohesion and separation

### 5. Cluster Interpretation
| Cluster | Area Type | Avg Signal Range |
|---|---|---|
| Cluster 1 | Urban (93.54%) | ~1,143 m |
| Cluster 0 | Suburban (73.81%) | ~6,970 m |
| Cluster 2 | Rural (100%) | ~19,562 m |

- Urban towers dominated by 4G/5G; rural towers relied on 2G/3G
- Urban towers accounted for 75.80% of all signal activity (samples)

### 6. Pearson Correlation Analysis
- Conducted in PySpark using `Correlation.corr()`
- Strongest correlation: range vs area_type_num (r = 0.83) — validates the custom area_type feature
- Moderate correlation: samples vs area_type_num (r = 0.44)

### 7. Network Preference Analysis
- Grouped towers by cluster and country to identify most active carriers per area type
- Suburban zone top carriers: Orange, Safaricom, T-Mobile, Vodafone
- Country-level insights showed carrier dominance varied significantly by geography

---

## Key Findings

- K-Means with k=3 cleanly separated towers into urban, suburban, and rural zones with a Silhouette score of 0.902
- Urban towers are dominated by 4G/5G with high signal activity; rural towers use longer-range 2G/3G
- Carrier preference patterns vary significantly by country and area type
- Signal range is a reliable proxy for area classification when signal strength data is unavailable

---

## Tech Stack

`Python` `PySpark` `Google Colab` `Pandas` `Matplotlib` `Tableau Public`

---

## How to Run

1. Upload `cell_towers.csv` and `mcc_reference_list.csv` to your Google Drive
2. Open `mobile_network_coverage_analysis.ipynb` in Google Colab
3. Mount Google Drive and update file paths as needed
4. Run all cells sequentially

> Dataset available from [OpenCelliD](https://www.opencellid.org/downloads.php). MCC/MNC reference list available from [mcc-mnc.com](https://mcc-mnc.com/).

---

## References

- OpenCelliD. (n.d.). OpenCelliD Global Cell Tower Dataset. https://www.opencellid.org/downloads.php
- OpenCelliD. (n.d.). OpenCelliD Cell Tower Database Format Documentation. https://wiki.opencellid.org/wiki/Database_format
- mcc-mnc.com. (n.d.). Mobile country codes (MCC) and mobile network codes (MNC). https://mcc-mnc.com/
- 3GPP. (2022). Study on channel model for frequencies from 0.5 to 100 GHz (TR 38.901 v17.0.0). https://www.3gpp.org
- 3GPP. (2023). E-UTRA; Radio frequency system scenarios (TS 36.942 v17.2.0). https://www.3gpp.org
- ITU-R. (2009). Guidelines for evaluation of radio interface technologies for IMT-Advanced (Report M.2135-1). https://www.itu.int
- Rappaport, T. S. (2002). Wireless communications: Principles and practice (2nd ed.). Prentice Hall.
- Schwartz, M. (2005). Mobile wireless communications. Cambridge University Press.
- Solkar, A. (2025). ALY6110 final project: Global network dashboard [Data visualization]. Tableau Public. https://public.tableau.com/app/profile/ashna.solkar/viz/ALY6110_FinalProject/GlobalNetworkDashboard
