<h1 align="center">🏦 Bank Loan Analysis: End-to-End Data Analytics Project</h1>

<p align="center">
  <b>How many loans are issued, how much is collected, and which loans are good or bad?</b><br>
  An analysis of bank loan data using SQL, Python, Excel and Power BI.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/SQL-Queries-4C72B0" alt="SQL">
  <img src="https://img.shields.io/badge/Python-Notebook-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Excel-Report-217346?logo=microsoftexcel&logoColor=white" alt="Excel">
</p>

<hr>

<h2>📑 Table of Contents</h2>

<ol>
  <li><a href="#overview">Overview</a><br></li>
  <li><a href="#problem">Problem Statement</a><br></li>
  <li><a href="#questions">The Questions</a><br></li>
  <li><a href="#tools">Tools I Used</a><br></li>
  <li><a href="#structure">Project Structure</a><br></li>
  <li><a href="#kpis">KPIs and Measures</a><br></li>
  <li><a href="#dashboard">The Power BI Dashboard</a><br></li>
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
I explored the data with <b>Python</b>, answered business questions with <b>SQL</b>, built a summary in <b>Excel</b>,
and presented everything in an interactive <b>Power BI</b> report with <b>DAX</b> measures.
The report helps a bank monitor <b>loan applications, funded amount, amount collected, interest rate and debt-to-income ratio (DTI)</b>,
and separate <b>good loans</b> from <b>bad loans</b>.
</p>

<br>

<h1 id="problem">📌 Problem Statement</h1>

<p>
The bank wants to track its lending performance and find out which groups of borrowers carry more risk.
The full problem statement is in
<a href="Problem%20Statement.pptx"><code>Problem Statement.pptx</code></a>.
</p>

<br>

<h1 id="questions">❓ The Questions</h1>

<ol>
  <li><b>How many loan applications were received, how much money was funded, and how much was collected?</b></li>
  <br>
  <li><b>What are the average interest rate and the average DTI?</b></li>
  <br>
  <li><b>How does this month compare with the previous month and the previous year?</b></li>
  <br>
  <li><b>What share of loans are good loans and what share are bad loans?</b></li>
  <br>
  <li><b>How does lending vary by state, loan term, employment length, purpose and home ownership?</b></li>
  <br>
  <li><b>Which loan grades and borrower groups have the most bad loans?</b></li>
</ol>

<br>

<h1 id="tools">🛠️ Tools I Used</h1>

<table align="center">
  <thead>
    <tr><th align="left">Tool</th><th align="left">Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td><b>🗄️ SQL</b></td><td>Answering business questions and calculating KPIs from the data</td></tr>
    <tr><td><b>🐍 Python (Jupyter Notebook)</b></td><td>Data exploration and analysis</td></tr>
    <tr><td><b>📗 Excel</b></td><td>Summary report</td></tr>
    <tr><td><b>📈 Power BI</b></td><td>Interactive dashboard with slicers and page navigation</td></tr>
    <tr><td><b>🧮 DAX</b></td><td>KPI, Month-to-date (MTD) and Year-over-year (YoY) measures</td></tr>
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
 ┣ 📗 Bank Loan Report .xlsx           # Excel report
 ┣ 📈 Bank Loan Report_Power BI.pbix   # Power BI dashboard
 ┗ 📄 README.md
```

<br>

<h1 id="kpis">📏 KPIs and Measures</h1>

<p>Each KPI has a total, a Month-to-date (MTD) value and a Year-over-year (YoY) comparison.</p>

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
    <tr><td><b>Good Loans</b></td><td>Applications, funded amount and collections for good loans</td></tr>
    <tr><td><b>Bad Loans</b></td><td>Applications, funded amount and collections for bad loans</td></tr>
  </tbody>
</table>

<details>
  <summary><b>👉 Click to see an example DAX measure</b></summary>
  <br>

```text
✏️ Paste one of your own DAX measures here, for example your Total Loan Applications or MTD measure.
```

</details>

<br>

<h1 id="dashboard">📈 The Power BI Dashboard</h1>

<p>The report has <b>3 pages</b>. Every page has slicers for <b>Good vs Bad Loan</b>, <b>Grade</b> and <b>State</b>, and a navigation menu to move between pages.</p>

<h2>1️⃣ Summary</h2>

<p>The Summary page shows all KPI cards with MTD and YoY values, donut charts for good and bad loans, and a table of results by loan status.</p>

<p align="center">
  <img src="images/1_summary.png" width="850" alt="Bank Loan Summary page">
</p>
<p align="center"><i>Summary page: KPIs, good vs bad loan split and loan status table.</i></p>

<hr>

<h2>2️⃣ Overview</h2>

<p>The Overview page shows the funded amount in different ways: by month (with a selector to switch the measure), by state on a map, by loan term, by employment length, by purpose and by home ownership.</p>

<p align="center">
  <img src="images/2_overview.png" width="850" alt="Bank Loan Overview page">
</p>
<p align="center"><i>Overview page: trend, state map and breakdown charts.</i></p>

<hr>

<h2>3️⃣ Details</h2>

<p>The Details page is a table of loans by purpose, home ownership, grade and sub grade, so a reader can look at the records behind the charts.</p>

<p align="center">
  <img src="images/3_details.png" width="850" alt="Bank Loan Details page">
</p>
<p align="center"><i>Details page: loan-level table with slicers.</i></p>

<br>

<h1 id="insights">💡 Key Insights</h1>

<p>✏️ Replace these prompts with your findings from the dashboard (numbers included):</p>

<ul>
  <li>📝 <b>Overall:</b> how many applications, how much funded, how much collected?</li>
  <li>📝 <b>Good vs bad loans:</b> what share of loans are bad, and how much money is linked to them?</li>
  <li>📝 <b>Trend:</b> which months had the highest funded amount, and how does MTD compare with the previous month?</li>
  <li>📝 <b>Geography:</b> which states have the highest funded amount?</li>
  <li>📝 <b>Borrowers:</b> which purpose, term, employment length or home ownership group has the most lending?</li>
  <li>📝 <b>Risk:</b> which grades have more bad loans?</li>
</ul>

<br>

<h1 id="learned">🎓 What I Learned</h1>

<ol>
  <li><b>End-to-end workflow:</b> moving from a business problem to SQL, Python, Excel and a final dashboard.</li>
  <br>
  <li><b>DAX:</b> creating MTD and YoY measures for time comparisons.</li>
  <br>
  <li><b>Dashboard design:</b> using a consistent layout, slicers and page navigation.</li>
  <br>
  <li><b>Business thinking:</b> choosing KPIs that a bank manager actually needs.</li>
</ol>

<br>

<h1 id="challenges">🧗 Challenges I Faced</h1>

<ol>
  <li><b>Defining good and bad loans:</b> the classification depends on loan status, so the rule had to be clear and consistent.</li>
  <br>
  <li><b>Time intelligence:</b> MTD and YoY measures need a proper date table.</li>
  <br>
  <li><b>Matching results:</b> keeping SQL, Python, Excel and Power BI numbers consistent.</li>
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
  <li>Open <code>Bank Loan Report_Power BI.pbix</code> in <b>Power BI Desktop</b> (free) and use the slicers and page buttons.</li>
</ol>

<br>

<h1 id="conclusion">✅ Conclusion</h1>

<p>
This project follows a complete analytics workflow: a business problem, data analysis in SQL and Python, an Excel report, and an interactive Power BI dashboard.
It gives a bank a clear view of its lending performance, and it separates good loans from bad loans so risk is easy to see.
</p>

<hr>

<p align="center">⭐ If you found this project useful, please consider giving it a star!</p>
