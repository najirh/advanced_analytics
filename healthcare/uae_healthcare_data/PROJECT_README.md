# Fabric Healthcare Analytics — End-to-End Portfolio Project

## Project owner brief
A multi-facility healthcare network is struggling to answer five questions reliably:
1. Where are appointment delays and no-shows increasing?
2. Which doctors/departments have capacity and productivity issues?
3. Which chronic diseases are driving repeat utilization and cost?
4. Why do finance and operational reports disagree?
5. Can leadership trust a single governed KPI layer?

The source data intentionally contains duplicates, nulls, orphan keys, inconsistent text, invalid ranges, conflicting source systems and timing anomalies.

## Target architecture
GitHub CSVs -> Fabric Data Factory / Pipelines -> Bronze Lakehouse (raw/immutable) -> Silver Lakehouse (Delta, cleansed/conformed) -> Gold Lakehouse (business-ready star schema) -> Fabric Warehouse -> Semantic Model -> Power BI Dashboard

## Recommended medallion layers
Bronze:
- Preserve source exactly
- Add ingestion timestamp, file name, batch ID, source system
- Store as Delta
- No business transformations

Silver:
- Deduplicate using encounter_id / business keys
- Standardize casing and whitespace
- Resolve missing/orphan doctor and facility keys
- Enforce data types
- Validate date/time logic
- Cap/reject impossible wait times and satisfaction scores
- Add data-quality flags rather than silently deleting records
- Build conformed dimensions

Gold:
- DimPatient, DimDoctor, DimFacility, DimDate, DimDepartment, DimDiagnosis
- FactEncounter, FactAppointment, FactLabResult, FactMedication
- KPI-ready aggregates for operational performance and chronic-care analysis

Warehouse:
- Star schema optimized for BI
- Views for executive KPI definitions
- Stored procedures / SQL transformations where appropriate
- Separate schemas for staging, dimensions, facts and reporting views

Semantic model:
- Import mode for curated facts
- Star schema, single-direction relationships
- Explicit measures only
- Calculation groups where useful
- RLS by facility/department/role
- Object-level security for sensitive fields if available in your environment
- Certified / promoted dataset governance

## Dashboard workstreams
1. Executive Operations
   - encounters, revenue, no-show %, average wait, utilization
2. Patient Access
   - booking lead time, cancellation, no-show by channel/facility
3. Clinical Quality
   - readmission, abnormal labs, chronic disease burden
4. Physician Performance
   - encounters/hour, wait time, satisfaction, case mix
5. Financial
   - charges, payer mix, denied/pending payments, revenue leakage
6. Data Quality / Governance
   - null %, duplicate %, orphan keys, invalid values, freshness SLA

## Advanced PySpark challenge set
- Incremental ingestion using watermark / high-water-mark
- Schema enforcement and schema evolution
- Window functions for latest-record selection
- Null profiling and rule-based remediation
- Fuzzy / normalized name matching
- Referential-integrity checks
- Outlier detection with percentile/IQR logic
- Slowly Changing Dimension Type 2 for doctor/facility attributes
- Delta MERGE for upserts
- Partition strategy and small-file optimization
- OPTIMIZE / VACUUM strategy where supported
- Audit columns and pipeline batch IDs
- Data-quality score per dataset
- Quarantine invalid rows instead of dropping them
- CDC-style change detection using hashes
- Parameterized notebooks
- Metadata-driven pipeline execution
- Failure logging and retry design

## Governance / security
- Workspace / domain separation
- Medallion lakehouse permissions
- Sensitivity labels
- Endorsement / certification
- Lineage from GitHub -> pipeline -> lakehouse -> warehouse -> semantic model -> report
- RLS: Facility Manager sees own facility; Department Head sees own department; Executive sees all
- Mask or exclude patient_name from broad-access reporting models
- Audit access and refresh history
- Data retention and deletion strategy

## Suggested KPIs
No-show Rate = No Shows / Scheduled Appointments
Average Wait Time = Total Valid Wait Minutes / Completed Encounters
Revenue per Encounter = Net Paid / Completed Encounters
Provider Utilization = Consultation Minutes / Available Provider Minutes
30-Day Readmission Rate = Readmissions / Eligible Discharges
Data Quality Score = weighted score across completeness, uniqueness, validity and referential integrity

## Portfolio outcome
Build this as if you are a Senior Data Engineer / Analytics Engineer supporting a large healthcare organization. Demonstrate engineering depth, not just dashboarding.


Orchestration
                    GITHUB
                       │
                       ▼
             Raw Healthcare CSVs
                       │
                       ▼
             ┌──────────────────┐
             │ Fabric Pipeline  │
             │ Data Factory     │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │ BRONZE LAKEHOUSE │
             │ Raw / Immutable  │
             └────────┬─────────┘
                      │
                 PySpark
                      │
                      ▼
             ┌──────────────────┐
             │ SILVER LAKEHOUSE │
             │ Clean / Conform  │
             └────────┬─────────┘
                      │
                 PySpark
                      │
                      ▼
             ┌──────────────────┐
             │  GOLD LAKEHOUSE  │
             │ Business Ready   │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │ FABRIC WAREHOUSE │
             │ Star Schema      │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │ SEMANTIC MODEL   │
             │ DAX + RLS        │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │    POWER BI      │
             │ Executive BI     │
             └──────────────────┘