# Data Quality Log

## Files inspected
- **Raw workbooks (`.xlsx` saved with `.csv` extension) vs. Cleaned CSVs:**
  1. `disability_by_province_clumns.csv` (3 sheets: `Table 1` [72×10], `Table 2` [36×10], `Table 3` [32×10]) → `clean_disability_by_province_columns.csv` (3×16)
  2. `pakistan_immunization_coverage_2026_tpvics_r3 (1).csv` (1 sheet: `TPVICS 2026 Provincial Data`, 14×7) → `Clean_Immunization_by_Provinces.csv` (8×6)
  3. `TypesOfDisability_Province.csv` (1 sheet: `Table 1`, 39×5) → `Clean_TypesOfDisability_Province.csv` (28×5)

## Checks and results
| Check | Method / rule | Raw workbook findings | Cleaned CSV check result | Decision |
|---|---|---|---|---|
| File format & dimensions | Check file signature, sheets, and `.shape` | All 3 raw files are `.xlsx` ZIP archives disguised as `.csv` with multi-row headers/notes/totals | `clean_disability_by_province_columns.csv`: `3×16`; `Clean_Immunization_by_Provinces.csv`: `8×6`; `Clean_TypesOfDisability_Province.csv`: `28×5` | Recorded; use cleaned CSVs for flat table analysis |
| Missing values & placeholders | Count nulls, `"N/A"`, and `"-"` | Raw immunization has `8` `"N/A"` cells across data rows; raw disability prevalence has `63` `"-"` cells across sheets (15 in Table 1, 33 in Table 2, 15 in Table 3); raw disability types has blank/note rows and `NaN` block continuations | Cleaned disability prevalence: `0` nulls; Cleaned immunization: `3` nulls each in `Partially Immunized 2026 (%)` and `Not Immunized 2026 (%)`, `1` null each in `TPVICS Round 2 Fully Immunized (%)` and `Percentage Point Change (R2 to R3)`; Cleaned disability types: `21` nulls in `Province` (block headers), `0` in other columns | Retained as-is in cleaned CSVs; forward-fill `Province` and handle `NaN`s per metric during analysis |
| Duplicate records | Check exact duplicate rows (`.duplicated().sum()`) | Raw sheets contain repeated header/title blocks and subtotal/total rows (`*PAKISTAN TOTAL` and 7 regional `TOTAL` rows in disability types) | `0` duplicate rows in all three cleaned CSVs; subtotal/total rows removed in cleaned disability types | Verified clean |
| Key / category labels | Inspect region, sex, and disability values | Raw disability prevalence spans national, provincial, and district rows across 3 sheets; raw disability types includes `*PAKISTAN TOTAL`, 7 regional subtotals, and a footnote | Cleaned disability prevalence has `3` rows (`Male`, `Female`, `Total`); Cleaned immunization has `8` region/national rows; Cleaned disability types has `7` regions × `4` disability types (`28` rows) | Accepted |
| Data types | Inspect `.dtypes` and numeric behavior | Raw sheets mix text headers/notes/placeholders (`"N/A"`, `"-"`) with numeric cells | Label columns parsed as `object`; numeric columns parsed as `float64` (whole-number counts in `Male`, `Female`, `Grand Total`) | Accepted; cast count fields to integer (`int64`) when needed |
| Plausible ranges | Check min/max and non-positive values | Raw sheets include `0.0` entries (e.g., Sujawal urban female `0.0`, Malakand urban male `0.0`, Barkhan/Dera Bugti/Duki/Kharan/Sohbatpur `0.0` cells) and negative R2-to-R3 changes | Cleaned disability prevalence: `2.21` to `4.33` (`0` non-positive); Cleaned immunization `%`: `0.4` to `92.2` (`0` non-positive), R2-to-R3 change: `-6.3` to `19.0` (`2` negative values: `-6.3` ICT, `-0.3` GB); Cleaned disability counts: `115.0` to `217753.0` (`0` non-positive) | Accepted; negative values in R2-to-R3 change indicate coverage drops |
| Units | Confirm headers and units | Raw immunization includes a `Key Notes` column and source/date notes | Percentages (`%`), percentage points (`pp`), and person counts documented in data dictionary | Recorded |

## Cleaning decisions
You already cleaned the raw workbook data into the three flat `.csv` files prior to/during this session—reshaping multi-sheet/hierarchical tables, removing non-data title/note/total rows (`*PAKISTAN TOTAL`, provincial `TOTAL` rows, and `Key Notes`), converting placeholders (`"N/A"`, `"-"`) to missing values or filtering rows/columns, and standardizing headers. No rows were altered in the cleaned CSVs during inspection.

## Remaining concerns
- **Extension mismatch on raw files:** The raw files have `.csv` extensions despite being `.xlsx` files.
- **Partial data & exclusions:** Missing cells in `Clean_Immunization_by_Provinces.csv` should be accounted for in comparisons, and per the raw NADRA sheet note, AJ&K and Gilgit-Baltistan were excluded from the raw `*PAKISTAN TOTAL` registration figure.
- **Unweighted percentages:** Avoid averaging or summing percentages across regions without proper weighting.