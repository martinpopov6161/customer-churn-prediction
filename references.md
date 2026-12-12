# Data sources and references

## Dataset 1: IBM Telco Customer Churn

- Publisher: IBM, in the public `telco-customer-churn-on-icp4d` repository.
- CSV: [Telco-Customer-Churn.csv](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv)
- Repository: [IBM sample data repository](https://github.com/IBM/telco-customer-churn-on-icp4d)
- Unit: one fictional customer per row; the familiar sample contains 7,043 rows and 21 columns.
- Use: churn exploration and model comparison.

## Dataset 2: FCC broadband technology summary

- Publisher: Federal Communications Commission (FCC).
- Report: [2024 Communications Marketplace Report, FCC 24-136](https://docs.fcc.gov/public/attachments/FCC-24-136A1_Rcd.pdf), table with U.S. fixed broadband service availability and residential connections by technology as of December 31, 2022.
- Local file: `data/fcc_service_crosswalk.csv` records the report's national household availability, residential connection counts, and adoption rates for Copper and FTTP. FCC 24-136 reports Copper (68.4 million households available, 13.1 million connections, 19.2% adoption) and FTTP (50.5 million, 24.4 million, 48.4%). Values are in millions except the percentage.
- Use: contextual comparison by technology family; values are national aggregates, not individual customer measurements.

## Join and interpretation

The customer table's `InternetService` values `DSL` and `Fiber optic` map to FCC's Copper and FTTP categories. `No` means the customer has no internet service and correctly has no matching FCC technology row. The notebook makes the mapping explicit and preserves the unmatched `No` rows in a left join.

IBM's customer data does not contain state, county, ZIP code, or an observation date. The join is valid for comparing service technology categories, but FCC national figures from 2022 cannot be interpreted as the availability or adoption experienced by any particular customer, and are not used in the churn models. A stronger geographic or time-based study needs customer data with a compatible location and date.

## Academic context

This notebook introduces standard classification measures. The formulas and plain-language descriptions are included in the notebook; model scores should be interpreted with the limits above.

