<h1 align="center">🏦 Bank Loan Analysis: End-to-End Data Analytics Project</h1>

<p align="center">
  <b>How many loans are issued, how much is collected, and which loans are good or bad?</b><br>
  An analysis of bank loan data using SQL, Python, an Excel dashboard and a Power BI dashboard.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Excel-Dashboard-217346?logo=microsoftexcel&logoColor=white" alt="Excel">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/SQL-Queries-4C72B0" alt="SQL">
  <img src="https://img.shields.io/badge/Python-Notebook-3776AB?logo=python&logoColor=white" alt="Python">
</p>

<hr>

<h2>📑 Table of Contents</h2>

<ol>
  <li><a href="#overview">Overview</a><br></li>
  <li><a href="#problem">Problem Statement</a><br></li>
  <li><a href="#questions">The Questions</a><br></li>
  <li><a href="#tools">Tools I Used</a><br></li>
  <li><a href="#structure">Project Structure</a><br></li>
  <li><a href="#kpis">KPIs and Definitions</a><br></li>
  <li><a href="#excel">Excel Dashboard</a><br></li>
  <li><a href="#powerbi">Power BI Dashboard</a><br></li>
  <li><a href="#insights">Key Insights</a><br></li>
  <li><a href="#learned">What I Learned</a><br></li>
  <li><a href="#challenges">Challenges I Faced</a><br></li>
  <li><a href="#run">How to Use This Project</a><br></li>
  <li><a href="#conclusion">Conclusion</a></li>
</ol>

<hr>

<h1 id="overview">🔎 Overview</h1>

<h3>Welcome to my Bank Loan Analysis project.</h3>

<p>
This project analyzes bank loan applications from start to finish.
I explored the data with <b>Python</b>, answered business questions with <b>SQL</b>, built an interactive <b>Excel dashboard</b>,
and created a second interactive dashboard in <b>Power BI</b> with <b>DAX</b> measures.
Both dashboards track <b>loan applications, funded amount, amount received, interest rate and debt-to-income ratio (DTI)</b>,
and separate <b>good loans</b> from <b>bad loans</b>.
</p>

<br>

<h1 id="problem">📌 Problem Statement</h1>

<p>
The bank wants to monitor its lending performance and understand which loans carry more risk.
The full problem statement is in
<a href="Problem%20Statement.pptx"><code>Problem Statement.pptx</code></a>.
</p>

<br>

<h1 id="questions">❓ The Questions</h1>

<ol>
  <li><b>How many loan applications were received, how much money was funded, and how much was received?</b></li>
  <br>
  <li><b>What are the average interest rate and the average DTI?</b></li>
  <br>
  <li><b>How does the current month compare with the previous month?</b></li>
  <br>
  <li><b>What share of loans are good loans and what share are bad loans?</b></li>
  <br>
  <li><b>How do loan status groups (Fully Paid, Charged Off, Current) differ in amount, interest rate and DTI?</b></li>
  <br>
  <li><b>How does lending vary by grade, purpose, state and loan term?</b></li>
</ol>

<br>

<h1 id="tools">🛠️ Tools I Used</h1>

<table align="center">
  <thead>
    <tr><th align="left">Tool</th><th align="left">Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td><b>🗄️ SQL</b></td><td>Answering business questions and calculating KPIs</td></tr>
    <tr><td><b>🐍 Python (Jupyter Notebook)</b></td><td>Data exploration and analysis</td></tr>
    <tr><td><b>📗 Excel</b></td><td>Interactive dashboard with KPI cards, charts, slicers and navigation buttons</td></tr>
    <tr><td><b>📈 Power BI</b></td><td>Interactive dashboard with slicers and page navigation</td></tr>
    <tr><td><b>🧮 DAX</b></td><td>KPI, Month-to-date (MTD) and Year-over-year (YoY) measures in Power BI</td></tr>
    <tr><td><b>🔀 Git &amp; GitHub</b></td><td>Version control and sharing the project</td></tr>
  </tbody>
</table>

<br>

<h1 id="structure">📁 Project Structure</h1>

```text
📦 bank-loan-analysis
 ┣ 📂 images/                          # Dashboard screenshots
 ┣ 📄 Problem Statement.pptx           # Business problem and requirements
 ┣ 📄 SQL_Bank Loan Project.docx       # SQL queries and results
 ┣ 📓 Bank Loan Analysis.ipynb         # Python analysis
 ┣ 📗 Bank Loan Report .xlsx           # Excel dashboard (Data, Design, Summary, Overview)
 ┣ 📈 Bank Loan Report_Power BI.pbix   # Power BI dashboard (Summary, Overview, Details)
 ┗ 📄 README.md
```

<br>

<h1 id="kpis">📏 KPIs and Definitions</h1>

<table align="center">
  <thead>
    <tr><th align="left">KPI</th><th align="left">What it shows</th></tr>
  </thead>
  <tbody>
    <tr><td><b>Total Loan Applications</b></td><td>Number of loan applications received</td></tr>
    <tr><td><b>Total Funded Amount</b></td><td>Money the bank gave out</td></tr>
    <tr><td><b>Total Amount Received</b></td><td>Money collected from borrowers</td></tr>
    <tr><td><b>Average Interest Rate</b></td><td>Average rate charged on loans</td></tr>
    <tr><td><b>Average DTI</b></td><td>Average debt-to-income ratio of borrowers</td></tr>
    <tr><td><b>MTD</b></td><td>Month-to-date value for the latest month</td></tr>
    <tr><td><b>MoM</b></td><td>Month-over-month change compared with the previous month (Excel dashboard)</td></tr>
    <tr><td><b>YoY</b></td><td>Year-over-year change compared with the previous year (Power BI dashboard)</td></tr>
    <tr><td><b>Good Loans</b></td><td>Loans with status <b>Fully Paid</b> or <b>Current</b></td></tr>
    <tr><td><b>Bad Loans</b></td><td>Loans with status <b>Charged Off</b></td></tr>
  </tbody>
</table>

<br>

<h1 id="excel">📗 Excel Dashboard</h1>

<h3>The Excel workbook has these sheets:</h3>

<table align="center">
  <thead>
    <tr><th align="left">Sheet</th><th align="left">Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td><b>Data</b></td><td>The loan data used by the dashboards</td></tr>
    <tr><td><b>Design</b></td><td>Layout, colors, icons and buttons used to build the dashboards</td></tr>
    <tr><td><b>Summary</b></td><td>Dashboard with KPI cards, good vs bad loans and loan status results</td></tr>
    <tr><td><b>Overview</b></td><td>Dashboard with charts that break down lending</td></tr>
  </tbody>
</table>

<p>
Each dashboard has <b>navigation buttons</b> (Summary, Overview, Details) and <b>slicers</b> for loan grade and purpose, so the reader can filter every KPI and chart.
</p>

<h2>1️⃣ Summary Dashboard</h2>

<p align="center">
  <img src="images/1_excel_summary.png" width="850" alt="Excel Bank Loan Report Summary dashboard">
</p>
<p align="center"><i>Excel Summary dashboard: KPI cards with MTD and MoM, good vs bad loans, and results by loan status.</i></p>

<h2>2️⃣ Overview Dashboard</h2>

<p align="center">
  <img src="images/2_excel_overview.png" width="850" alt="Excel Bank Loan Report Overview dashboard">
</p>
<p align="center"><i>Excel Overview dashboard: lending broken down by different groups.</i></p>

<br>

<h1 id="powerbi">📈 Power BI Dashboard</h1>

<p>
The Power BI report has <b>3 pages</b> (Summary, Overview and Details). Every page has slicers for <b>Good vs Bad Loan</b>, <b>Grade</b> and <b>State</b>, and a navigation menu.
The KPI cards use DAX measures for <b>MTD</b> and <b>YoY</b>.
</p>

<h2>1️⃣ Summary</h2>
<p align="center">
  <img src="images/3_powerbi_summary.png" width="850" alt="Power BI Summary page">
</p>
<p align="center"><i>Power BI Summary page: KPIs, good vs bad loan split and loan status table.</i></p>

<h2>2️⃣ Overview</h2>
<p>Funded amount by month (with a measure selector), by state on a map, by loan term, by employment length, by purpose and by home ownership.</p>
<p align="center">
  <img src="images/4_powerbi_overview.png" width="850" alt="Power BI Overview page">
</p>
<p align="center"><i>Power BI Overview page: trend, state map and breakdown charts.</i></p>

<h2>3️⃣ Details</h2>
<p>A loan-level table by purpose, home ownership, grade and sub grade.</p>
<p align="center">
  <img src="images/5_powerbi_details.png" width="850" alt="Power BI Details page">
</p>
<p align="center"><i>Power BI Details page: table with slicers.</i></p>

<br>

<h1 id="insights">💡 Key Insights</h1>

<p>These figures come from the Summary dashboard.</p>

<ul>
  <li>The bank received <b>38.6K loan applications</b> and funded <b>$435.8M</b>. It received <b>$473.1M</b> back, which is more than the funded amount because borrowers repay with interest.</li>
  <li>The average interest rate is <b>12.05%</b> and the average DTI is <b>13.33%</b>.</li>
  <li>Month-to-date, the bank had <b>4.3K applications</b> (+6.9% MoM), <b>$54.0M funded</b> (+13.0% MoM) and <b>$58.1M received</b> (+15.8% MoM), so lending is growing.</li>
  <li><b>86.18%</b> of loans are good loans (33.2K applications, $370.2M funded). <b>13.82%</b> are bad loans (5.3K applications, $65.5M funded).</li>
  <li>Good loans returned <b>$435.8M</b> on <b>$370.2M</b> funded. Bad loans returned only <b>$37.3M</b> on <b>$65.5M</b> funded, about 57% of the money lent.</li>
  <li>Charged Off loans have a higher interest rate (<b>13.88%</b>) and higher DTI (<b>14.00%</b>) than Fully Paid loans (<b>11.64%</b> and <b>13.17%</b>).</li>
  <li>Current loans have the highest interest rate (<b>15.10%</b>) and the highest DTI (<b>14.72%</b>), so they are worth monitoring.</li>
</ul>

<br>

<h1 id="learned">🎓 What I Learned</h1>

<ol>
  <li><b>End-to-end workflow:</b> moving from a business problem to SQL, Python, Excel and Power BI.</li>
  <br>
  <li><b>Excel dashboards:</b> building KPI cards, charts, slicers and navigation buttons without code.</li>
  <br>
  <li><b>DAX:</b> creating MTD and YoY measures for time comparisons.</li>
  <br>
  <li><b>Business thinking:</b> choosing KPIs that a bank manager actually needs, and defining good and bad loans clearly.</li>
</ol>

<br>

<h1 id="challenges">🧗 Challenges I Faced</h1>

<ol>
  <li><b>Defining good and bad loans:</b> the groups depend on loan status, so the rule had to be clear and consistent.</li>
  <br>
  <li><b>Time comparisons:</b> MTD, MoM and YoY need a proper date table.</li>
  <br>
  <li><b>Matching results:</b> keeping SQL, Python, Excel and Power BI numbers consistent.</li>
  <br>
  <li><b>Dashboard design:</b> keeping the Excel layout clean, with aligned cards and readable colors.</li>
</ol>

<br>

<h1 id="run">▶️ How to Use This Project</h1>

<ol>
  <li>Read <code>Problem Statement.pptx</code> to understand the business goal.</li>
  <br>
  <li>Open <code>SQL_Bank Loan Project.docx</code> to see the SQL queries and results.</li>
  <br>
  <li>Run <code>Bank Loan Analysis.ipynb</code> in Jupyter Notebook or Google Colab.</li>
  <br>
  <li>Open <code>Bank Loan Report .xlsx</code> in <b>Excel</b> and go to the <b>Summary</b> sheet. Use the slicers and buttons.</li>
  <br>
  <li>Open <code>Bank Loan Report_Power BI.pbix</code> in <b>Power BI Desktop</b> (free) and explore the three pages.</li>
</ol>

<p>
<b>Note:</b> GitHub cannot preview Excel and Power BI files. Click the file, then the download icon, and open it on your computer.
</p>

<br>

<h1 id="conclusion">✅ Conclusion</h1>

<p>
This project follows a complete analytics workflow: a business problem, analysis in SQL and Python, and two interactive dashboards in Excel and Power BI.
It gives a bank a clear view of its lending performance and separates good loans from bad loans, so risk is easy to see.
</p>

<hr>

<p align="center">⭐ If you found this project useful, please consider giving it a star!</p>
