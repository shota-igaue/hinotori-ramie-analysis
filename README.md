# hinotori-ramie-analysis

R code for the analyses in "Early Clinical Experience with Robot-Assisted Minimally Invasive Esophagectomy Using the hinotori Surgical Robot System: a feasibility study with entropy balancing".

## Data
Patient-level data are not publicly available due to study protocol restrictions. The script expects `analysis_rev.csv` with one row per patient:

| Column | Coding |
|---|---|
| ID | Patient ID |
| DH | D = da Vinci, H = hinotori |
| age | Years |
| sex | 0 = male, 1 = female |
| ASAPS | ASA physical status (1, 2) |
| cstage | Clinical stage (1–4) |
| patho | SCC, AC |
| location | 1 = Ut, 2 = Mt, 3 = Lt |
| preope | ESD, neo, upfront |
| kakusei | Lymphadenectomy: 2 = 2-field, 3 = 3-field |
| abdominal aprroach | robot, lap, open |
| opetime, thoracictime | Minutes |
| bloodloss | mL |
| R | R0 |
| anyg2, anyg3, RLNP, pneumonia, leakage, cholothorax, reoperation, death | 0 = no, 1 = yes |
| stay | Postoperative hospital stay (days) |

## Software
R 4.3.2 with WeightIt, survey, cobalt, tableone, logistf, and tidyverse.
