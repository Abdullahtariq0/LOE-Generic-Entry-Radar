# LOE & Generic Entry Radar

**US patent cliff, lawsuits, settlements and generic launches, linked to Medicare spend.**

Patent expiry rarely equals generic entry. Lawsuits, settlements, pediatric extensions and partial launches move it by years. This dataset gives one row per FDA New Drug Application (NDA) with its generic entry status, the checked court, settlement and launch events behind that status (each with a source link), and the 2024 Medicare spend at stake.

---

## Contents

- [At a glance](#at-a-glance)
- [Table](#table)
- [Data dictionary](#data-dictionary)
- [Entry events](#entry-events)
- [Sample queries](#sample-queries)
- [Known limits](#known-limits)
- [Sources](#sources)
- [Refresh](#refresh)

---

## At a glance

| Measure | Value |
| --- | --- |
| Rows (one per FDA NDA) | 5,551 |
| 2024 Medicare spend linked (Part D + Part B) | $206.8B |
| Spend still without full generic competition | $163.4B |
| Share of that spend with a checked entry status | about 71% |
| Spend with a high-confidence parent company | 93.5% |

Generic status of applications with active products:

| market_status | Applications | 2024 spend ($B) |
| --- | --- | --- |
| no_generic | 1,183 | 81.85 |
| generic_approved_not_launched | 285 | 67.43 |
| generic_sold | 936 | 40.35 |
| generic_sold_some_strengths | 103 | 7.96 |
| authorized_generic_only | 68 | 6.16 |

---

## Table

`SPINE.GENERIC_ENTRY_RADAR`: one row per FDA NDA, keyed by `NDA` (6 digits). Dates are `DATE`, spend is USD (`FLOAT`), `ENTRY_EVENTS` is a `VARIANT` array.

---

## Data dictionary

### Identity

| Column | Type | Description |
| --- | --- | --- |
| NDA | VARCHAR | FDA application number, 6 digits |
| BRAND | VARCHAR | Brand name(s) on the application |
| ACTIVE_INGREDIENT | VARCHAR | Ingredient(s) as listed in the FDA Orange Book |
| DOSAGE_FORM_ROUTE | VARCHAR | Dosage form and route |
| APPLICANT | VARCHAR | FDA applicant (often a subsidiary) |
| PARENT_COMPANY | VARCHAR | Company that owns the applicant |
| PARENT_CONFIDENCE | VARCHAR | High, Medium, Low or not_in_map |
| HAS_ACTIVE_PRODUCTS | BOOLEAN | TRUE if any product on the application is still marketed |

### Generic status

| Column | Type | Description |
| --- | --- | --- |
| MARKET_STATUS | VARCHAR | `generic_sold`, `generic_sold_some_strengths`, `authorized_generic_only`, `generic_approved_not_launched`, `no_generic`. "Sold" means a checked launch or Medicaid sales seen since 2020 |
| FIRST_GENERIC_LAUNCH | DATE | First generic sale. Empty when sales predate the 2020 Medicaid window |
| FIRST_GENERIC_LAUNCH_BASIS | VARCHAR | `checked_launch_source` (dated public source), `first_medicaid_quarter` (start of first quarter with Medicaid sales) or `sold_in_or_before_2020q1` (sales already present when the data starts) |
| PRODUCTS_LISTED | NUMBER | Brand products (strengths and forms) in the Orange Book |
| PRODUCTS_WITH_GENERIC_APPROVED | NUMBER | Of those, how many have an approved generic |
| PRODUCTS_WITH_GENERIC_SALES_SINCE_2020 | NUMBER | Of those, how many have generic Medicaid sales since 2020 |
| AUTHORIZED_GENERIC_SOLD_SINCE_2020 | BOOLEAN | TRUE if an authorized generic shows Medicaid sales since 2020 |
| FIRST_AUTHORIZED_GENERIC_QUARTER | DATE | First quarter of authorized-generic sales; empty if before 2020 |

### Entry status

| Column | Type | Description |
| --- | --- | --- |
| ENTRY_STATUS | VARCHAR | `generic_launched`, `partial_generic_launched`, `generic_entry_permitted`, `entry_date_known`, `blocked_by_court_ruling`, `litigation_pending`, `settled_date_confidential`, `no_challenge_found`, `not_curated` |
| NEXT_KNOWN_ENTRY_DATE | DATE | Next future date generics are allowed in, when public |
| ENTRY_EVENTS | VARIANT | Array of checked events with sources; see [Entry events](#entry-events) |

### Patents, exclusivity and challenges

| Column | Type | Description |
| --- | --- | --- |
| KEY_PATENT_END | DATE | End of the patent that blocks generics of the molecule |
| KEY_PATENT_END_WITH_PEDIATRIC | DATE | Same date plus the 6-month pediatric extension, where granted |
| KEY_PATENT_BASIS | VARCHAR | How the key patent was chosen: curated source, USPTO term extension, expired, or none found |
| KEY_PATENT_NUMBER | VARCHAR | Patent number(s) behind that date |
| LATEST_EXCLUSIVITY_END | DATE | Last FDA exclusivity end date on file |
| ACTIVE_EXCLUSIVITY_CODES | VARCHAR | FDA exclusivity codes still in force |
| PARAGRAPH_IV_ROWS | NUMBER | Paragraph IV challenge records against the application |
| FIRST_PARAGRAPH_IV_DATE | DATE | Earliest dated challenge |
| PARAGRAPH_IV_BEFORE_2003 | BOOLEAN | TRUE if a challenge predates Dec 2003 (FDA lists no exact date) |
| MAX_CHALLENGERS_ONE_STRENGTH | NUMBER | Most generic filers on a single strength |
| COURT_LABEL | VARCHAR | `cases_linked`, `para_iv_filed_no_case_linked`, `no_case_linked` |

### Spend

| Column | Type | Description |
| --- | --- | --- |
| PARTD_SPEND_2024 | FLOAT | 2024 Medicare Part D spend credited to this application |
| PARTB_SPEND_2024 | FLOAT | 2024 Medicare Part B spend credited to this application |
| SPEND_2024 | FLOAT | Part D + Part B. Sum this column; never the brand-level CMS figure |
| SPEND_LINK | VARCHAR | How spend was linked (Part D name-match tier, Medicaid split, Part B HCPCS code) |
| PARTD_BRAND_NAMES | VARCHAR | CMS Part D brand names matched |
| PARTB_HCPCS_CODES | VARCHAR | HCPCS codes matched |
| DATA_BUILD_DATE | DATE | Build date of this release |

---

## Entry events

`ENTRY_EVENTS` is an array of objects. Rows without checked events hold an empty array `[]`.

| Field | Meaning |
| --- | --- |
| event | `first_actual_launch`, `earliest_permitted_entry`, `compound_patent_end`, `blocked_by_court_ruling`, `litigation_pending`, `settlement`, `no_known_challenge` |
| entry_type | `full`, `strength_limited`, `volume_limited`, `authorized_generic`, `confidential`, `none`, `unknown` |
| entry_date | Date of the event (`YYYY-MM-DD`, `YYYY-MM` or `YYYY`) |
| date_precision | `day`, `month` or `year` |
| basis | What happened, in one line |
| applies_to | Strengths or forms covered |
| source_title, source_url, source_date | Where the event is documented |
| confidence | `high` or `medium` |
| note | Extra context |

---

## Sample queries

**Largest Medicare spend without full generic competition**

```sql
SELECT NDA, BRAND, PARENT_COMPANY, MARKET_STATUS, ENTRY_STATUS,
       NEXT_KNOWN_ENTRY_DATE, KEY_PATENT_END, ROUND(SPEND_2024/1e6) AS SPEND_2024_M
FROM SPINE.GENERIC_ENTRY_RADAR
WHERE HAS_ACTIVE_PRODUCTS
  AND MARKET_STATUS IN ('no_generic','generic_approved_not_launched',
                        'generic_sold_some_strengths','authorized_generic_only')
ORDER BY SPEND_2024 DESC
LIMIT 50;
```

**Public generic entry dates in the next 24 months**

```sql
SELECT BRAND, PARENT_COMPANY, NEXT_KNOWN_ENTRY_DATE, ROUND(SPEND_2024/1e6) AS SPEND_2024_M
FROM SPINE.GENERIC_ENTRY_RADAR
WHERE NEXT_KNOWN_ENTRY_DATE BETWEEN CURRENT_DATE AND DATEADD(month, 24, CURRENT_DATE)
ORDER BY NEXT_KNOWN_ENTRY_DATE;
```

**Spend still protected, by parent company**

```sql
SELECT PARENT_COMPANY, COUNT(*) AS APPLICATIONS, ROUND(SUM(SPEND_2024)/1e9, 2) AS SPEND_2024_B
FROM SPINE.GENERIC_ENTRY_RADAR
WHERE HAS_ACTIVE_PRODUCTS AND MARKET_STATUS <> 'generic_sold'
GROUP BY PARENT_COMPANY
ORDER BY SPEND_2024_B DESC;
```

**The evidence behind one drug's status**

```sql
SELECT BRAND,
       e.value:event::STRING       AS EVENT,
       e.value:entry_date::STRING  AS EVENT_DATE,
       e.value:basis::STRING       AS BASIS,
       e.value:source_url::STRING  AS SOURCE
FROM SPINE.GENERIC_ENTRY_RADAR, LATERAL FLATTEN(ENTRY_EVENTS) e
WHERE BRAND ILIKE '%OZEMPIC%';
```

---

## Known limits

| Limit | What it means |
| --- | --- |
| NDA small molecules only | Biologics (BLAs) such as Keytruda, Humira and Eylea are not in this table |
| Entry status checked for about 71% of still-protected spend | `not_curated` rows have patent, exclusivity and Paragraph IV data but no checked lawsuit or settlement status |
| Settlement dates are often confidential | `settled_date_confidential` shows that a deal exists, not its date |
| Recent launches can be missing | Medicaid data lags about two quarters; a launch shows once it reaches Medicaid data or is added from a checked source |
| "Sold" is not proof of current sales | It means sales were seen since 2020 or a checked launch; a checked authorized-generic launch counts as sold |
| Generic matching | A generic is credited to a brand by ingredient, dosage form and strength, so brands sharing all three share their generics |
| Part D linked by name | Part D spend is matched by brand name; about 5% of Part D spend (vaccines, immune globulins, devices) has no application match |
| Part B coverage | About 18% of Part B spend (mostly skin substitutes and vaccines) has no application link |
| Spend year | 2024, the latest full year CMS has published |
| Parent company | 6.5% of spend has a medium, low or unmapped parent; mergers after the build date may lag |
| Event sources | Most events cite court records, SEC filings or company releases; some cite secondary summaries (legal news, drug-information sites) |
| Not legal advice | Entry events summarize public filings and reports; they are not a legal opinion on any patent |

---





© The Data Developers LLC, 1001 S. Main St. Ste 500, Kalispell, MT 59901, United States.
