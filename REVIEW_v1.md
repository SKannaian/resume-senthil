# Resume review: Senior Data Engineer target (v1)

Source: `original/Senthil_Resume_2026.pdf` → Output: `v1/Senthilkumar_Sellappan_Resume_v1.{html,docx,pdf}`

## Overall verdict

The experience fits a Senior Data Engineer role well (Snowflake, IICS, SSIS, EDW, SQL, pipelines,
regulatory reporting, 15+ years of payer data). The original *positioning* undersold it: it opened as
"Technical Consultant and QNXT SME," led the skills list with application and domain items in the
summary, and spent space on delivery management and .NET work. v1 keeps every fact and reframes the
resume around data engineering.

## Changes made in v1

| # | Issue in original | Change in v1 |
|---|---|---|
| 1 | No target title; summary opens with "Technical Consultant and QNXT SME" | Added the headline "Senior Data Engineer \| Snowflake · Informatica IICS · SQL · Healthcare Payer Data"; the summary now opens as a Senior Data Engineer |
| 2 | The best metrics (millions of records daily, 35% faster) were buried in bullets | Moved them into the summary |
| 3 | "Familiar with Generative AI…" sounds weak | Reworded as active use of AI-assisted tools; now its own skills line |
| 4 | Skills ordered by mixed priorities | Reordered: cloud data platforms and ETL first, then warehousing and data management, languages and databases, APIs, domain, DevOps and BI, AI |
| 5 | SQL, Python, and databases hidden inside other lines | New "Languages & Databases" line (SQL Server and Oracle were only in the experience section) |
| 6 | Duplicated text: "Automated Data Pipelines & Compliance Reporting: Automated Data Pipelines & Compliance Reporting:" | Fixed |
| 7 | CareSource role led with management and delivery | Reordered so the data pipeline and reporting bullet comes first; "Oversaw" changed to "Led the build and automation" |
| 8 | 2015–2021 role led with APIs and ASP.NET | EDW/ETL and the QNXT claims payment pipeline now come first; API and MVC bullets merged into one |
| 9 | Older roles (2011–2015) had 7 bullets | Cut to 4 bullets, keeping data migration and validation and SQL work |
| 10 | Long bold labels ("Team Leadership & Cloud Migration:") | Shorter, keyword-first labels |
| 11 | Inconsistencies: "L. A. Care" vs "L.A. Care", "Care Source", mixed `-` and `–` in dates, "missioncritical" | Standardized to "L.A. Care" and "CareSource", with en dashes throughout |
| 12 | The phone icon renders as a broken glyph (□), and "linkedin" is bare link text | Removed the icon and wrote out the full LinkedIn URL (ATS-safe) |
| 13 | "Master of Computer Applications" only | Added "(MCA)" abbreviation |

### Revision: less .NET, plainer healthcare wording

- **.NET:** removed .NET Core, ASP.NET MVC, microservices, and SOA from the skills and summary. C# stays as one
  language in the list. The API bullet no longer names the framework. The 2011–2013 role is cut to one SQL bullet;
  the job title stays ".NET Developer" because it was the actual title.
- **Healthcare:** kept as a strength but no longer the headline. The headline now ends with "Cloud Data Migration"
  instead of "Healthcare Payer Data". Domain knowledge is one "Domain" line at the bottom of the skills.
- **Jargon removed:** EDI code list (820/834/835/…), CCA in the skills, PCP, PEND, Provider Directory attestations,
  sanction and exclusion mandates, the KomodoFCB, Rule Manager, and Lookup Manager names, premium billing, and
  utilization management.
- **Rewording:** bullets now describe data work in general terms (e.g. "vendor data integration," "payment data
  pipeline"), so they read well for data engineering roles outside healthcare too.
- **For a health plan or health-tech job:** the more domain-heavy wording is in git history (commit `83a9c69`).

No new claims were added. Every bullet is a reworded version of something in the original.

## Recommended for v2 (needs input from you; not added, to avoid inventing anything)

1. **Quantify more.** Which numbers can you give?
   - Team size at L.A. Care (e.g., "team of 6 engineers") and how many pipelines or tables have been migrated to Snowflake.
   - Data volume (rows per day, TB), number of IICS mappings or taskflows, and how many legacy SSIS packages have been retired.
   - Regulatory reports: how many reports and which agencies (DHCS, CMS), plus the acceptance rate before and after.
   - The 5,000 checks: per month, per cycle, or total? Any dollar amount?
   - The REST API ingestion pipeline: source system (e.g., a contact-center platform), language used (Python?), and record volume.
2. **Modern data engineering keywords that recruiters screen for.** Add only what you have actually used:
   Snowflake features (Snowpipe, Streams/Tasks, Time Travel, RBAC), dimensional modeling (star schema,
   SCD Type 2), Python for data (pandas), orchestration (Airflow, IICS taskflows), CDC or incremental loads,
   data quality frameworks, dbt, Azure Data Factory, Spark or Databricks, AWS or Azure storage.
3. **Certifications.** If you hold any of these, add a section; if not, SnowPro Core is a fast, high-value one to get:
   SnowPro Core, Informatica IICS, Azure Data Engineer (DP-203 or successor).
4. **Location.** Add your city and state (e.g., "Los Angeles, CA"). Many recruiters filter by location.
5. **Tailor per job.** Change the headline and the top skills line to match each posting.
6. **Python.** It appears only in skills. If you use it in pipelines, say so in at least one bullet.

## Files

- `v1/Senthilkumar_Sellappan_Resume_v1.html` is the editable source. Edit this file, then regenerate the other two.
- `v1/Senthilkumar_Sellappan_Resume_v1.docx` is the Word version, for recruiters and job portals.
- `v1/Senthilkumar_Sellappan_Resume_v1.pdf` is the PDF to submit (2 pages).
