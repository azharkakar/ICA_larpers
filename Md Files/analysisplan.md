# Analysis Plan

## Questions
1. How does recorded disability prevalence vary across Pakistan's provinces/regions, urban vs. rural areas, and sex (`clean_disability_by_province_columns.csv`)?
2. How do registered disability counts break down by province/region, disability type, and sex (`Clean_TypesOfDisability_Province.csv`, totaling 779,209 registered persons across 7 regions), and where do under-ascertainment or rural-urban/gender gaps appear?
3. How do 2026 childhood immunization coverage rates and Round 2 to Round 3 (`R2 to R3`) changes compare across provinces/regions (`Clean_Immunization_by_Provinces.csv`), and how do these patterns align with broader poverty, malnutrition, and welfare context in the report?

## Planned steps
1. Load `clean_disability_by_province_columns.csv`, `Clean_Immunization_by_Provinces.csv`, and `Clean_TypesOfDisability_Province.csv` with `pandas` and inspect shapes, column names, and data types.
2. Apply dataset-specific structural handling: forward-fill (`ffill`) `Province` in `Clean_TypesOfDisability_Province.csv`, cast whole-number count columns (`Male`, `Female`, `Grand Total`) to integers where appropriate, and inspect missing (`NaN`) cells and negative R2-to-R3 changes in `Clean_Immunization_by_Provinces.csv`.
3. Compute descriptive summary statistics (`df.describe()`, totals, shares, and regional/gender/urban-rural differences) across disability prevalence, disability type counts, and immunization coverage.
4. Reshape wide or grouped tables using `pd.melt` / groupby aggregations where needed for comparative plotting.
5. Generate grouped bar charts comparing disability prevalence by sex and rural/urban area across provinces, multi-panel charts of disability types by province and sex, and a provincial bar chart of 2026 full immunization coverage using `Matplotlib` / `Seaborn`.
6. Cross-reference quantitative findings with the report's contextual indicators (such as MPI, Standard of Living scores, IPC malnutrition maps, and NOWPDP/fiscal policy notes) to identify gaps and policy implications.
7. Document chart interpretations, data limitations, and what the analysis cannot establish.

## Interpretation rules
- Clearly distinguish between prevalence rates (`%`), percentage-point shifts (`pp`), and administrative registration counts (such as the 779,209 total in `Clean_TypesOfDisability_Province.csv`).
- Do not claim direct causation from aggregated/ecological cross-comparisons across provinces or external indicators.
- Account for missing (`NaN`) cells in `Clean_Immunization_by_Provinces.csv` and grouped `NaN` block headers in `Clean_TypesOfDisability_Province.csv` before aggregating or averaging.
- Avoid unweighted averaging or summing of percentages across provinces/regions without appropriate weighting.
- Check underlying rows and notes (such as under-detection/registration gaps in rural or lower-coverage areas and regional exclusions in raw totals) before interpreting surprising values.