<div align="center">

<h1>💼 LinkedIn Job Postings Analytics</h1>
<h3>SQL & Python analysis of 20,500+ real-world job postings across 108 countries</h3>

<p>
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
</p>

</div>

<hr/>

<h2>📖 Overview</h2>

<p>This project analyzes a real-world dataset of <b>20,519 LinkedIn job postings</b> (cleaned from 31,597 raw scraped rows) spanning <b>108 countries, 6,656 companies, and 24 months</b> (May 2021 – April 2023). It follows a complete analytics workflow: cleaning messy scraped data in Python, modeling it into a SQL Server star schema, analyzing it through 13 progressive SQL scripts, and consolidating findings into reusable reporting views.</p>

<p>The goal: turn raw, duplicate-heavy job listing data into a clear, queryable picture of where hiring is happening, which industries are driving it, and what the data/analytics job market looks like specifically.</p>

<hr/>

<h2>🔄 Pipeline</h2>

<table>
<tr><td width="50">1️⃣</td><td><b>Raw scraped LinkedIn export</b> — 31,597 rows, 9 columns, 34.9% duplicates</td></tr>
<tr><td width="50">2️⃣</td><td><b>Python (pandas) cleaning</b> — strip whitespace/HTML artifacts, drop exact duplicates, split <code>hiring_status</code> into status + benefits count, null out mis-scraped seniority values, parse location into city/region/country</td></tr>
<tr><td width="50">3️⃣</td><td><b>Gold layer build</b> — generate surrogate keys, split into <code>fact_postings</code> / <code>dim_companies</code> / <code>dim_locations</code></td></tr>
<tr><td width="50">4️⃣</td><td><b>SQL Server</b> — 20,519 cleaned rows loaded into a star-schema Gold layer</td></tr>
<tr><td width="50">5️⃣</td><td><b>Analysis</b> — 11 exploratory/analytical SQL scripts + 2 reusable reporting views</td></tr>
<tr><td width="50">6️⃣</td><td><b>Power BI dashboard</b> — final visualization layer</td></tr>
</table>

<hr/>

<h2>🗂️ Data Model</h2>

<p>Star-schema design, three Gold-layer tables:</p>

<table>
<tr><th>Table</th><th>Grain</th><th>Key Columns</th></tr>
<tr>
<td><code>gold.fact_postings</code></td>
<td>one row per job posting</td>
<td><code>posting_id</code>, <code>company_key</code>, <code>location_key</code>, <code>post_date</code>, <code>hiring_status</code>, <code>benefits_count</code>, <code>seniority_level</code>, <code>job_function</code>, <code>employment_type</code>, <code>industry</code>, <code>is_data_role</code></td>
</tr>
<tr>
<td><code>gold.dim_companies</code></td>
<td>one row per company</td>
<td><code>company_key</code>, <code>company_name</code></td>
</tr>
<tr>
<td><code>gold.dim_locations</code></td>
<td>one row per city/region/country</td>
<td><code>location_key</code>, <code>city</code>, <code>region</code>, <code>country</code></td>
</tr>
</table>

<hr/>

<h2>🧠 Analysis Themes</h2>

<table>
<tr><th>#</th><th>Script</th><th>What it does</th></tr>
<tr><td>01</td><td><code>database_exploration.sql</code></td><td>Schema/metadata exploration via <code>INFORMATION_SCHEMA</code></td></tr>
<tr><td>02</td><td><code>dimensions_exploration.sql</code></td><td>Distinct values across each dimension</td></tr>
<tr><td>03</td><td><code>date_range_exploration.sql</code></td><td>Temporal boundaries of the dataset</td></tr>
<tr><td>04</td><td><code>measures_exploration.sql</code></td><td>Headline KPIs — counts, averages</td></tr>
<tr><td>05</td><td><code>magnitude_analysis.sql</code></td><td>Totals grouped by a single dimension</td></tr>
<tr><td>06</td><td><code>ranking_analysis.sql</code></td><td>Top-N companies/industries using window-function ranking</td></tr>
<tr><td>07</td><td><code>change_over_time_analysis.sql</code></td><td>Monthly posting trends</td></tr>
<tr><td>08</td><td><code>cumulative_analysis.sql</code></td><td>Running totals and moving averages</td></tr>
<tr><td>09</td><td><code>performance_analysis.sql</code></td><td>Month-over-month growth via <code>LAG()</code></td></tr>
<tr><td>10</td><td><code>data_segmentation.sql</code></td><td><code>CASE</code>-based tiers (benefit tiers, company posting-volume tiers)</td></tr>
<tr><td>11</td><td><code>part_to_whole_analysis.sql</code></td><td>% contribution of each category to the total</td></tr>
<tr><td>12</td><td><code>report_companies.sql</code></td><td><code>gold.report_companies</code> view — High-Volume Recruiter / Regular Employer / One-Off Poster segments, recency, actively-hiring rate</td></tr>
<tr><td>13</td><td><code>report_industries.sql</code></td><td><code>gold.report_industries</code> view — High/Mid/Low-Demand industry segments, recency, average benefits listed</td></tr>
</table>

<hr/>

<h2>📊 Key Findings</h2>

<table>
<tr><td>🏢</td><td><b>Tech dominates hiring</b> — "Technology, Information and Internet," "IT Services and IT Consulting," and "Staffing and Recruiting" are the top 3 industries, ~31% of all postings combined</td></tr>
<tr><td>🌍</td><td><b>Geographic concentration</b> — India, the US, and the UK account for ~75% of all postings</td></tr>
<tr><td>📈</td><td><b>Seniority skews mid-career</b> — 42.6% Mid-Senior level vs. 29.9% Entry level</td></tr>
<tr><td>📊</td><td><b>Data/ML/Analytics roles = 11.3%</b> of all postings; the US narrowly outpaces India specifically for data roles, even though India leads in overall volume</td></tr>
<tr><td>⏱️</td><td><b>Hiring urgency is mixed</b> — only 42% of postings were flagged "Actively Hiring"; the majority were "Be an early applicant"</td></tr>
</table>

<hr/>

<h2>📁 Repository Structure</h2>

<table>
<tr><td><code>python/01_clean_and_analyze.py</code></td><td>Raw data cleaning pipeline</td></tr>
<tr><td><code>python/02_build_gold_layer.py</code></td><td>Surrogate keys, star-schema split</td></tr>
<tr><td><code>datasets/csv-files/</code></td><td>Gold-layer CSVs, ready for <code>BULK INSERT</code></td></tr>
<tr><td><code>docs/project_roadmap.md</code></td><td>Pipeline overview & architecture notes</td></tr>
<tr><td><code>scripts/</code></td><td>13 SQL analysis scripts, run in order</td></tr>
</table>

<hr/>

<h2>🚀 How to Run</h2>

<ol>
<li>Open SQL Server Management Studio (or Azure Data Studio) connected to a SQL Server 2019+ instance.</li>
<li>Run <code>scripts/00_init_database.sql</code>. This drops and recreates <code>LinkedInJobsAnalytics</code> — update the <code>BULK INSERT ... FROM</code> file paths to point to your local <code>datasets/csv-files/</code> folder first.</li>
<li>Run scripts <code>01</code> → <code>13</code> in order — each is independent and safe to re-run, except <code>00</code> (destructive) and <code>12</code>/<code>13</code> (which drop and recreate their views, also safe to re-run).</li>
<li>Query the two reporting views for a one-stop summary:
<pre>SELECT * FROM gold.report_companies ORDER BY total_postings DESC;
SELECT * FROM gold.report_industries ORDER BY total_postings DESC;</pre>
</li>
</ol>

<hr/>

<h2>🛠️ Tools Used</h2>

<p>
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoft-sql-server&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black"/>
  <img src="https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white"/>
</p>

<hr/>

<h2>🛡️ License</h2>

<p>This project is licensed under the <a href="LICENSE">MIT License</a>.</p>
