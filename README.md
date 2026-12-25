# Layer-based digital maturity diagnosis of Ukraine's agri-food system: data

<!-- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX) -->

**English** | [Українська](README.uk.md)

<!-- Please cite this package: https://doi.org/10.5281/zenodo.XXXXXXX -->

Data for the paper

> Kondratiuk, D. Layer-based digital maturity diagnosis of Ukraine's agri-food system.

The package contains original data of the State Statistics Service of Ukraine (Derzhstat) and an Excel workbook that turns them into the tables and figures of the paper.

## Contents

```
data/raw/             18 CSV files, unchanged responses of the Derzhstat API
  MANIFEST.json       request URL, dataset update date, size and SHA-256 of each file
excel/
  agrifood_digital_maturity_workbook.xlsx      in English
  agrifood_digital_maturity_workbook.uk.xlsx   in Ukrainian
```

## How to check the results

Open the Excel workbook. The blue numbers on the Data sheet come from the files in `data/raw/`: the indicator code equals the file name, and the category, breakdown and NACE code are given next to it. All other sheets refer to these cells by formulas.

| Sheet | Contents |
|---|---|
| Data | time series of 17 indicators and of the share of enterprises with ICT specialists, 2018–2026 |
| Table_1 | Table 1: latest available values of the indicators by layer |
| Layers | mean and maximum of each layer, robustness of the layer order |
| Table_2 | Table 2: lead coefficient of food processing; additionally, the difference in shares |
| Fig_1 | Figure 1: six charts |
| Fig_2 | Figure 2: coverage map of the 21 ADMA statements for Section A |
| Section_A | machinery and technologies in 2025, investment in software |

## Data

| File in `data/raw/` | Derzhstat dataset | Contents |
|---|---|---|
| `SH_ENTRP_ERP_SOFTWARE.csv` | DF_INFORM_COMMUN_TECH_ENTRP | ERP systems |
| `SH_ENTRP_INTERNET_THINGS.csv` | DF_INFORM_COMMUN_TECH_ENTRP | Internet of Things (any purpose; in production) |
| `SH_ENTRP_HAVE_DOCUMENT.csv` | DF_INFORM_COMMUN_TECH_ENTRP | ICT security document |
| `ISOC_ENT_ICTT2_SH.csv` | DF_INFORM_COMMUN_TECH_ENTRP | ICT training of specialists and other staff |
| `SH_ENTRP_EXCHANG_DATA.csv` | DF_INFORM_COMMUN_TECH_ENTRP | data exchange in the supply chain |
| `SH_ENTRP_BIGDATA.csv` | DF_INFORM_COMMUN_TECH_ENTRP | data analytics |
| `SH_ENTRP_MOBILE_TELEPHONE.csv` | DF_INFORM_COMMUN_TECH_ENTRP | mobile internet for employees |
| `SH_ENTRP_CLOUD.csv` | DF_INFORM_COMMUN_TECH_ENTRP | paid cloud services |
| `SH_NMBR_ECOMMERCE.csv` | DF_INFORM_COMMUN_TECH_ENTRP | e-sales |
| `SH_ENTRP_WEBSITE.csv` | DF_INFORM_COMMUN_TECH_ENTRP | website |
| `SH_ENTRP_CRM_SOFTWARE.csv` | DF_INFORM_COMMUN_TECH_ENTRP | CRM systems |
| `SH_ENTRP_INV.csv` | DF_INFORM_COMMUN_TECH_ENTRP | e-invoices for automated processing |
| `SH_ENTRP_BI.csv` | DF_INFORM_COMMUN_TECH_ENTRP | business intelligence |
| `SH_ENTRP_AI_TECHNOLOGIES.csv` | DF_INFORM_COMMUN_TECH_ENTRP | artificial intelligence |
| `SH_ENTRP_BASIC_DIGITAL.csv` | DF_INFORM_COMMUN_TECH_ENTRP | basic digital intensity |
| `SH_ENTRP_ICT.csv` | DF_INFORM_COMMUN_TECH_ENTRP | enterprises with ICT specialists |
| `IFS_MAC_EQU_TEX_NR_INN_EQUIP.csv` | DF_AGR_MACHINERY_AVAILABILITY | enterprises using innovative machinery and technologies, 2025 |
| `CAP_INV_UAH_software.csv` | DF_CAPITAL_INVESTMENTS_A | capital investment, total and in software and databases |

The files were downloaded on 25 December 2026 through the Derzhstat SDMX API. Dataset update dates: 16.09.2026 (ICT), 03.06.2026 (machinery), 31.07.2026 (investment). Derzhstat may revise its data, so a later download may differ.

## Decisions and limitations

- **Populations.** Total covers enterprises with 10 or more employees in NACE sections C–N excluding section K, and group 95.1. Food processing is a part of it (NACE 10–12).
- **Reference years in Table 1 differ** because Derzhstat does not survey every indicator each year.
- **Excluded values.** Data analytics and CRM for 2022 are not used in Table 2, and CRM for 2022 is also excluded from Figure 1, because the definitions changed. The values themselves are on the Data sheet.
- **Digital intensity.** Some conditions of the index differ between even and odd years.
- **Proxies.** Indicators marked with an asterisk reflect the ADMA statement only indirectly.
- **Figure 2.** The statuses of the statements were assigned by the author in the audit; they are not Derzhstat data.
- **Territory.** Since 2022 the data exclude the territories temporarily occupied by the russian federation and part of the territories where military actions are or were conducted.

## Licence and citation

Excel workbook and descriptions: CC BY 4.0, see `LICENSE.md`. The files in `data/raw/` are official statistics of Derzhstat and are redistributed unchanged under the terms of the publisher. How to cite: `CITATION.cff`.
