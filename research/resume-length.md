# Resume length by country and career stage

**Question.** How long are real resumes, and does length vary with career stage and with where the person is?

This is a descriptive study. It reports how many pages the PDF resumes of people who used the ResumeAtlas ATS checker ran to. It does not say what length is better.

Sample: <!-- GENERATED:length-n -->1,294<!-- /GENERATED --> PDF resumes.

## How it was measured

<!-- GENERATED:length-method -->

- **Eligible sample:** ats_check events from the in-browser ATS checker where the uploaded file was a PDF with a readable page count, re-validated with the capture-layer allowlist and deduplicated by content hash (one row per distinct resume).
- **Window:** 2026-09-21 to 2026-12-07; extracted 2026-12-07T07:50:55.813Z.
- **Counts:** 4,388 capture events read, 1,621 checker events, 327 excluded as Word or text files, 0 PDFs without a page count, 0 duplicates, **1,294 eligible**.
- **Missing fields:** 19 resumes without a country are left out of country cuts; 22 without a usable experience range are left out of career cuts.
- **Gate:** a cell is reported only with 30 or more resumes; thinner cells print as "not shown".
- **Intervals:** Wilson 95% intervals on the one-page share.

<!-- /GENERATED -->

Rules that fixed the cuts before any result was generated:

- **Career bands** are half-open and mutually exclusive: 0-2, 3-7, 8-15 and 16 or more years, taken from the earliest and latest year written in the resume. One pre-declared headline cut separates 0 to 7 years from 8 or more.
- **Country groups** are: US and India together, France, and every other country pooled. The pooled group contains every other country that has a country code, including countries too small to report alone. No country, the UK included, is reported on its own.
- **Reporting gate:** a cell is published only when it has enough resumes (see the gate above). A thin cell is never merged into another after the fact.

## What the data shows

### Headline cut

<!-- GENERATED:length-headline -->

| Cut | Resumes (n) | One page (95% range) | Three pages or more |
| --- | --- | --- | --- |
| All PDF resumes | 1,294 | **48.1%** (45.4% to 50.9%) | 10.6% |
| 0 to 7 years of experience | 599 | **65.4%** (61.5% to 69.1%) | 3.3% |
| 8 or more years of experience | 673 | **31.8%** (28.4% to 35.4%) | 16.9% |

*1,272 resumes carry an estimated career length. Window 2026-09-21 to 2026-12-07.*

<!-- /GENERATED -->

### By career length

<!-- GENERATED:length-bands -->

| Years of experience | Resumes (n) | One page (95% range) | Three pages or more |
| --- | --- | --- | --- |
| 0-2 years | 90 | **70.0%** (59.9% to 78.5%) | 2.2% |
| 3-7 years | 509 | **64.6%** (60.4% to 68.7%) | 3.5% |
| 8-15 years | 364 | **42.9%** (37.9% to 48.0%) | 10.7% |
| 16+ years | 309 | **18.8%** (14.8% to 23.5%) | 24.3% |

<!-- /GENERATED -->

### By country group

<!-- GENERATED:length-groups -->

| Country group | Resumes (n) | One page (95% range) | Three pages or more |
| --- | --- | --- | --- |
| US + India | 487 | **68.0%** (63.7% to 72.0%) | 5.1% |
| France | 140 | **29.3%** (22.4% to 37.3%) | 0.7% |
| All other countries (pooled) | 648 | **38.0%** (34.3% to 41.8%) | 15.9% |

- **US + India** (2 countries): IN 291, US 196
- **France** (1 country): FR 140
- **All other countries (pooled)** (72 countries): EG 41, CA 37, DE 37, AE 32, AU 32, SA 32, TH 32, PK 26, GB 24, TR 24, ...

<!-- /GENERATED -->

### Country group by career stage

<!-- GENERATED:length-group-stage -->

| Group and career stage | Resumes (n) | One page (95% range) | Three pages or more |
| --- | --- | --- | --- |
| US + India, 0-7 years | 238 | **81.1%** (75.6% to 85.6%) | 1.3% |
| US + India, 8+ years | 237 | **54.0%** (47.6% to 60.2%) | 8.4% |
| France, 0-7 years | 94 | **30.9%** (22.4% to 40.8%) | 0.0% |
| France, 8+ years | 45 | **24.4%** (14.2% to 38.7%) | 2.2% |
| All other countries (pooled), 0-7 years | 264 | **63.3%** (57.3% to 68.8%) | 6.4% |
| All other countries (pooled), 8+ years | 375 | **19.5%** (15.8% to 23.8%) | 22.7% |

<!-- /GENERATED -->

### Country group by four career bands

<!-- GENERATED:length-group-bands -->

| Group and career band | Resumes (n) | One page (95% range) | Three pages or more |
| --- | --- | --- | --- |
| US + India, 0-2 years | 44 | **70.5%** (55.8% to 81.8%) | 4.5% |
| US + India, 3-7 years | 194 | **83.5%** (77.6% to 88.1%) | 0.5% |
| US + India, 8-15 years | 173 | **57.2%** (49.8% to 64.4%) | 5.2% |
| US + India, 16+ years | 64 | **45.3%** (33.7% to 57.4%) | 17.2% |
| France, 0-2 years | 2 | not shown (n = 2, under 30) | n/a |
| France, 3-7 years | 92 | **31.5%** (22.9% to 41.6%) | 0.0% |
| France, 8-15 years | 6 | not shown (n = 6, under 30) | n/a |
| France, 16+ years | 39 | **17.9%** (9.0% to 32.7%) | 2.6% |
| All other countries (pooled), 0-2 years | 43 | **72.1%** (57.3% to 83.3%) | 0.0% |
| All other countries (pooled), 3-7 years | 221 | **61.5%** (55.0% to 67.7%) | 7.7% |
| All other countries (pooled), 8-15 years | 170 | **30.0%** (23.6% to 37.3%) | 13.5% |
| All other countries (pooled), 16+ years | 205 | **10.7%** (7.2% to 15.7%) | 30.2% |

<!-- /GENERATED -->

## What it means

Among the people who used this checker, resume length is not a single rule: the share of one-page resumes changes with career stage, and it differs between country groups even when career stage is held roughly constant. Read the tables above for the figures and their ranges.

## What it does not show

<!-- GENERATED:length-limits -->

- Observational data from people who chose to run the free ResumeAtlas checker on a PDF; self-selected and skewed toward software, data and engineering roles.
- Country is the requester's location from the edge header, not the job market the resume targets.
- Experience span is estimated from the earliest and latest year in the resume text and is approximate.
- Page count is read from the PDF file. Word and plain-text uploads are not included.
- The data cannot show that any length is better, that any hiring market prefers one page, or that length affects interviews.
- PDFs uploaded to the converter were one page 37.5% of the time (n = 1,809, 2026-09-21 to 2026-12-07), against 48.1% for the checker. They are different groups of users, so the figures are not a controlled comparison.

<!-- /GENERATED -->

This study cannot show that any length is better, that any country or hiring market prefers a particular length, or that length affects interviews or offers. There is no hiring-outcome data in this sample.

## Data and citation

- Aggregate CSV: [`datasets/resume-length-2026.csv`](../datasets/resume-length-2026.csv)
- Full snapshot with every denominator: [`datasets/resume-length-study-2026.json`](../datasets/resume-length-study-2026.json)
- Live page: https://resumeatlas.io/resume-insights#resume-length-study

Suggested citation:

<!-- GENERATED:length-citation -->

> ResumeAtlas. Resume Length by Country and Career Stage: Findings from 1,294 Real Resumes. Data window 2026-09-21 to 2026-12-07. https://resumeatlas.io/resume-insights#resume-length-study

<!-- /GENERATED -->
