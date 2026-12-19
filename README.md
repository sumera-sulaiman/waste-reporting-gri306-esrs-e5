# Why 3% vs 29% isn't the whole story: comparing waste reporting

At first glance, the numbers look clear: Electrolux sends 3% of its waste to non-recycling and Husqvarna sends 29%. I mapped both companies' waste disclosures against GRI 306 and ESRS E5-5 to see whether those two numbers really measure the same thing.

![One-page summary of the waste reporting comparison](images/one_pager.png)

## Key findings

1. **The two figures aren't directly comparable.** They come from different years (Electrolux 2025, Husqvarna 2024, the last year Husqvarna published waste figures), different site scopes and different classifications.
2. **Definitions change the numbers.** Electrolux counts incineration with energy recovery as diverted from disposal. Under GRI 306-5 it counts as disposal. Using the GRI definition, Electrolux's disposal figure goes from 1,318 t to 3,896 t, roughly three times as much.
3. **Electrolux fully reports 6 of 10 requirements, Husqvarna 3 of 10.** In 2025, Electrolux published a full, audited waste table, while Husqvarna assessed waste as not material and stopped publishing it, though it still collects the data internally.
4. **Broad categories hide detail.** About 73% of Husqvarna's 2024 hazardous waste (2,125 t) is listed as "other disposal operations".
5. **A shared gap.** Neither company shows whether its waste is treated on-site or off-site, which GRI 306 asks for.

**What I learned:** before comparing two numbers, check that they measure the same thing. Comparable waste reporting depends on shared definitions, clearly named treatment methods and a transparent methodology.

## Where the waste goes, as reported

| | Electrolux 2025 | Husqvarna 2024 |
|---|---|---|
| Total waste | 154,193 t | 24,013 t |
| Recycled | 97.5% | 71.3% |
| Other recovery | 1.7% | 5.2% |
| Disposed | 0.9% | 23.5% |
| Non-recycled (ESRS E5-5 §37d) | 3,896 t (2.5%, reported as 3%) | 6,894 t (29%) |
| Hazardous waste | 2,606 t | 2,898 t |

## What I did

1. Extracted every waste figure from three annual reports: Electrolux 2025 and Husqvarna 2024 and 2025
2. Rebuilt each company's waste table by type and treatment, and checked that every total adds up
3. Mapped each report against 10 requirements from GRI 306-3 to 306-5, ESRS E5-5 and the methodology, rating each as reported, partly reported, not reported or not material
4. Recalculated Electrolux's disposal figure using the GRI 306-5 definition
5. Wrote down every gap and insight in the mapping sheet

## Files

| File | What it is |
|---|---|
| `data/waste_reporting_comparison.xlsx` | My Excel workbook: sources, raw data with totals, and the full 10-requirement mapping with notes |
| `data/waste_by_operation.csv` | Both waste tables in one list, by company, waste type and treatment |
| `images/one_pager.png` | One-page summary |
| `images/one_pager.pdf` | The same summary as a PDF |
| `images/carousel_waste_reporting.pdf` | The 8-slide LinkedIn carousel |

## Sources

- Electrolux Group, *Annual Report 2025*, pages 105–106
- Husqvarna Group, *Annual Report 2024*, page 112
- Husqvarna Group, *Annual Report 2025*, pages 47, 55–56 and 72

## Limitations

- The mapping is my own assessment of what each published report discloses
- The two companies report different years, so the comparison shows reporting practice, not which company performs better
- I used only published annual reports, not company data or contact with the companies

## Tools

Excel · GRI 306 · ESRS E5-5 · public company reporting

---

*A self-directed learning project by Sumera Sulaiman S, MSc Science for Sustainable Development, Linköping University.*
