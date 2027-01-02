# Data sources

## 1. Medicare Physician & Other Practitioners, by Provider and Service

- **Publisher:** Centers for Medicare & Medicaid Services (CMS)
- **Page:** https://data.cms.gov/provider-summary-by-type-of-service/medicare-physician-other-practitioners/medicare-physician-other-practitioners-by-provider-and-service
- **API:** https://data.cms.gov/data-api/v1/dataset/92396110-2aed-4d63-a6a2-5d6207d46a29/data
- **Latest data year:** 2024, updated yearly
- **Checked on:** 2027-01-01
- **One row is:** one provider, one procedure code and one place of service

### Main columns

| Column | Meaning |
|---|---|
| `Rndrng_NPI` | Provider ID |
| `Rndrng_Prvdr_Type` | Specialty |
| `Rndrng_Prvdr_State_Abrvtn` | State |
| `HCPCS_Cd` | Procedure code |
| `Place_Of_Srvc` | Facility (F) or office (O) |
| `Tot_Srvcs` | Number of services |
| `Avg_Sbmtd_Chrg` | Average amount charged |
| `Avg_Mdcr_Alowd_Amt` | Average amount Medicare allows |
| `Avg_Mdcr_Pymt_Amt` | Average amount Medicare paid |

### Notes

- The API returns numbers as text, so silver must convert them.
- The first load will use Arizona only.
- Procedure descriptions may be copyrighted (CPT, AMA), so this repo uses codes only.