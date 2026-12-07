# Data Source and Data Dictionary

## Dataset Provenance

These files cover disability prevalence, disability types by province/region, and childhood immunization coverage across Pakistan. The uploaded "unclean" files are Excel workbooks (`.xlsx` saved with `.csv` extensions) that were cleaned by you into flat `.csv` tables for analysis.

### 1. Disability Prevalence by Province, Region, and Sex
- **Raw file:** `disability_by_province_clumns.csv` (`.xlsx` format with 3 sheets: `Table 1` [72 rows × 10 cols: Pakistan, Punjab + 36 districts, Sindh + 29 districts], `Table 2` [36 rows × 10 cols: Khyber Pakhtunkhwa + 32 districts], `Table 3` [32 rows × 10 cols: Balochistan + 29 districts]; titled *"Table 5.1 Percentage of Disable persons by Province and District"*)
- **Cleaned file:** `clean_disability_by_province_columns.csv` (3 rows × 16 columns: `Male`, `Female`, `Total` across Urban/Rural/Total for Pakistan, Punjab, Sindh, KPK, and Balochistan)
- **Creator / Source:** Cleaned by you from project workbook; exact original survey/census source and date not embedded in sheet
- **Source URL:** Not recorded in file
- **License / permission:** For academic / project analysis; verify underlying source terms prior to external publication

### 2. Childhood Immunization Coverage by Province / Region
- **Raw file:** `pakistan_immunization_coverage_2026_tpvics_r3 (1).csv` (`.xlsx` format, sheet `TPVICS 2026 Provincial Data`, 14 rows × 7 cols)
- **Cleaned file:** `Clean_Immunization_by_Provinces.csv` (8 rows × 6 columns)
- **Creator / Source:** Source note in raw sheet lists *"Third-Party Verification Immunization Coverage Survey (TPVICS Round 3, August 2026) — Children Aged 12–23 Months"*; cleaned by you for project analysis
- **Source URL:** Not recorded in file
- **License / permission:** For academic / project analysis; verify underlying source terms prior to external publication

### 3. Disability Types by Province / Region and Sex
- **Raw file:** `TypesOfDisability_Province.csv` (`.xlsx` format, sheet `Table 1`, 39 rows × 5 cols)
- **Cleaned file:** `Clean_TypesOfDisability_Province.csv` (28 rows × 5 columns)
- **Creator / Source:** Title/note in raw sheet states *"PROVINCE / GENDER WISE SPECIALLY-ABLED PERSON REGISTRATION DATED 27-02-2025"* and *"Data Soruce: National Database and Registration Authority (NADRA)"*, noting AJ&K and Gilgit-Baltistan are excluded from `*PAKISTAN TOTAL`; cleaned by you for project analysis
- **Source URL:** Not recorded in file
- **License / permission:** For academic / project analysis; verify underlying source terms prior to external publication

---

## Data Dictionary

### 1. `clean_disability_by_province_columns.csv` (Cleaned from `disability_by_province_clumns.csv`)
| Field | Meaning | Type | Unit / Allowed Values |
|---|---|---|---|
| `Percentage of Disable persons by Province` | Demographic sex/total breakdown label | Text | `Male`, `Female`, `Total` |
| `Urban Pakistan` | Percentage of persons with disability in urban Pakistan | Float | Percentage (`%`) |
| `Rural Pakistan` | Percentage of persons with disability in rural Pakistan | Float | Percentage (`%`) |
| `Total Pakistan` | Overall percentage of persons with disability in Pakistan | Float | Percentage (`%`) |
| `Urban Punjab` | Percentage of persons with disability in urban Punjab | Float | Percentage (`%`) |
| `Rural Punjab` | Percentage of persons with disability in rural Punjab | Float | Percentage (`%`) |
| `Total Punjab` | Overall percentage of persons with disability in Punjab | Float | Percentage (`%`) |
| `Urban Sindh` | Percentage of persons with disability in urban Sindh | Float | Percentage (`%`) |
| `Rural Sindh` | Percentage of persons with disability in rural Sindh | Float | Percentage (`%`) |
| `Total Sindh` | Overall percentage of persons with disability in Sindh | Float | Percentage (`%`) |
| `Urban KPK` | Percentage of persons with disability in urban Khyber Pakhtunkhwa | Float | Percentage (`%`) |
| `Rural KPK` | Percentage of persons with disability in rural Khyber Pakhtunkhwa | Float | Percentage (`%`) |
| `Total KPK` | Overall percentage of persons with disability in Khyber Pakhtunkhwa | Float | Percentage (`%`) |
| `Urban Balochistan` | Percentage of persons with disability in urban Balochistan | Float | Percentage (`%`) |
| `Rural Balochistan` | Percentage of persons with disability in rural Balochistan | Float | Percentage (`%`) |
| `Total Balochistan` | Overall percentage of persons with disability in Balochistan | Float | Percentage (`%`) |

### 2. `Clean_Immunization_by_Provinces.csv` (Cleaned from `pakistan_immunization_coverage_2026_tpvics_r3 (1).csv`)
| Field | Meaning | Type | Unit / Allowed Values |
|---|---|---|---|
| `Pakistan Childhood Immunization Coverage by Province / Region (2026)` | Administrative region or national aggregate | Text | `Punjab`, `Sindh`, `Khyber Pakhtunkhwa (KP)`, `Balochistan`, `Azad Jammu & Kashmir (AJK)`, `Islamabad Capital Territory (ICT)`, `Gilgit-Baltistan (GB)`, `Pakistan (National)` |
| `Fully Immunized 2026 (%)` | Share of target children fully immunized in 2026 (TPVICS Round 3) | Float | Percentage (`%`) |
| `Partially Immunized 2026 (%)` | Share of target children partially immunized in 2026 | Float | Percentage (`%`; `NaN` where `"N/A"` in raw file: KP, AJK, GB) |
| `Not Immunized 2026 (%)` | Share of target children not immunized in 2026 | Float | Percentage (`%`; `NaN` where `"N/A"` in raw file: KP, AJK, GB) |
| `TPVICS Round 2 Fully Immunized (%)` | Fully immunized coverage rate in TPVICS Round 2 | Float | Percentage (`%`; `NaN` where `"N/A"` in raw file: `Pakistan (National)`) |
| `Percentage Point Change (R2 to R3)` | Change in fully immunized coverage from Round 2 to Round 3 (`R2 to R3`) | Float | Percentage points (`pp`, positive or negative; `NaN` where `"N/A"` in raw file: `Pakistan (National)`) |

### 3. `Clean_TypesOfDisability_Province.csv` (Cleaned from `TypesOfDisability_Province.csv`)
| Field | Meaning | Type | Unit / Allowed Values |
|---|---|---|---|
| `Province` | Province or administrative region name (grouped in 4-row blocks; blank/`NaN` on continuation rows) | Text (nullable in raw rows) | `KHYBER-PAKHTUNKHWA`, `PUNJAB`, `SINDH`, `BALOCHISTAN`, `ISLAMABAD`, `AZAD KASHMIR`, `GILGIT-BALTISTAN` |
| `Disability` | Disability category / functional impairment type | Text | `Visually Impaired`, `Hearing Impaired`, `Mentally Challenged`, `Physically Challenged` |
| `Male` | Registered male count for the province and disability category | Float (integer-valued counts) | Count (persons) |
| `Female` | Registered female count for the province and disability category | Float (integer-valued counts) | Count (persons) |
| `Grand Total` | Total registered count across sexes for the province and disability category | Float (integer-valued counts) | Count (persons) |

---

## Data Handling

- **No personal identifiers:** All files contain aggregated regional, demographic, or administrative figures with no personally identifiable information (PII).
- **Workbook-to-CSV structure:** The raw files are `.xlsx` workbooks with `.csv` extensions; use an Excel reader (`openpyxl` / `pd.ExcelFile`) when inspecting the raw sheets, and use the cleaned `.csv` files for tabular analysis.
- **Grouped / missing values:**
  - Forward-fill (`ffill`) `Province` in `Clean_TypesOfDisability_Province.csv` before grouping or filtering by province, and cast `Male`, `Female`, and `Grand Total` to integer when exact counts are needed.
  - Handle `NaN`s in `Clean_Immunization_by_Provinces.csv` (`Partially Immunized 2026 (%)`, `Not Immunized 2026 (%)`, `TPVICS Round 2 Fully Immunized (%)`, `Percentage Point Change (R2 to R3)`) per metric.
- **Units & weighting:** Keep `%` and percentage points (`pp`) distinct, and avoid averaging or summing percentages across regions without proper weights.