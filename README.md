<h1 align="center">Shubhi Khandelwal</h1>

<p align="center">
  <strong>B.Tech in Artificial Intelligence &amp; Data Science</strong><br>
  SVKM’s NMIMS, Indore &nbsp;·&nbsp; Class of 2028
</p>

<p align="center">
  Machine Learning &nbsp;·&nbsp; Data Analytics &nbsp;·&nbsp; Business Intelligence
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shubhi-khandelwal-a6811636a/">LinkedIn</a>
  &nbsp; · &nbsp;
  <a href="mailto:shubhikhandelwalnmims7@gmail.com">Email</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Shubhikhandelwal07?tab=repositories">Repositories</a>
</p>

---

## About me

I’m a third-year Artificial Intelligence and Data Science undergraduate
at NMIMS Indore, with a particular interest in applied machine learning,
financial analytics and optimisation.

I enjoy exploring questions through data, comparing different approaches
and building applications that make the results easier to understand.

My projects have taken me from analysing Indian IPO performance and
optimising student freelance schedules to understanding customer
behaviour, retail operations and household finances.

I’m especially interested in understanding why models perform the way
they do, where their limitations lie and how analytical findings can
support practical decisions.

## Selected work

### [EduWork Balance](https://github.com/Shubhikhandelwal07/eduwork-balance)

*Artificial Intelligence · Optimisation · Interactive Web Application*

How much freelance work can a student realistically fit around
an academic schedule?

I built EduWork Balance to explore this question through an
interactive planner that considers academic commitments,
available working hours, individual skills and income goals.

- Compared Hill Climbing and Genetic Algorithms against an exact solution.
- Used aggregated statistics from **2,000 sample gig records** alongside illustrative rates.
- Incorporated academic workload and working-hour constraints into the optimisation process.
- Developed seven interactive views covering income, workload,
  savings, skill rankings and algorithm comparisons.
- Deployed the application using Streamlit Community Cloud.

`Python` `Streamlit` `Plotly` `Pandas` `NumPy` `Optimisation`

[Live Demo](https://eduwork-balance.streamlit.app/) &nbsp;·&nbsp;
[Source Code](https://github.com/Shubhikhandelwal07/eduwork-balance) &nbsp;·&nbsp;
[Algorithms](https://github.com/Shubhikhandelwal07/eduwork-balance/blob/main/planner.py)

---

### [Indian IPO Listing Gain Analysis](https://github.com/Shubhikhandelwal07/indian-ipo-listing-gain-analysis)

*Predictive Modelling · Financial Analytics · Academic Research*

I analysed **652 Indian IPOs between 2010 and 2026** to investigate
the relationship between investor demand, issue characteristics
and listing-day performance.

Using SAS Viya Model Studio, I developed and evaluated two
predictive modelling pipelines to compare their ability to
estimate listing gains.

| Evaluation | Custom Pipeline | Prebuilt Pipeline |
|---|---|---|
| Champion Model | Gradient Boosting | Ensemble |
| Test ASE | 430.37 | 468.13 |
| R² | 0.42 | 0.37 |

Gradient Boosting achieved **8.07% lower test ASE** than the
Ensemble model. However, the results also highlighted the
difficulty of predicting listing-day performance, with a
substantial portion of the variation remaining unexplained.

The project helped me develop a deeper understanding of model
evaluation, financial datasets and the limitations of predictive
analysis in uncertain markets.

`SAS Viya` `Regression` `Machine Learning` `Statistical Analysis`

[Repository](https://github.com/Shubhikhandelwal07/indian-ipo-listing-gain-analysis) &nbsp;·&nbsp;
[Research Paper](https://github.com/Shubhikhandelwal07/indian-ipo-listing-gain-analysis/blob/main/reports/Indian_IPO_Listing_Gain_Analysis.pdf) &nbsp;·&nbsp;
[Model Results](https://github.com/Shubhikhandelwal07/indian-ipo-listing-gain-analysis/tree/main/model-results) &nbsp;·&nbsp;
[Dataset](https://github.com/Shubhikhandelwal07/indian-ipo-listing-gain-analysis/tree/main/dataset)

---

### [Food Delivery Analytics](https://github.com/Shubhikhandelwal07/food-delivery-analytics)

*Business Intelligence · Data Visualisation · Customer Analytics*

What happens to customer ratings when deliveries arrive late?
How frequently do customers return, and how often do they use
promotional offers?

I explored these questions through **1,000 simulated food delivery
orders across six Indian cities**, covering January to June 2026.

The project combines Power BI reporting with an interactive
web dashboard that allows users to explore order patterns,
delivery performance and customer behaviour.

- Developed a three-page Power BI report with **20 DAX measures**.
- Built a relational data model connecting seven analytical tables.
- Analysed purchasing patterns, repeat customers and promotional usage.
- Evaluated delivery delays, cancellation rates and customer satisfaction.
- Developed and deployed an interactive dashboard using JavaScript
  and GitHub Pages.

| Key Performance Indicator | Result |
|---|---:|
| Total Orders | 1,000 |
| Total Order Value | ₹4,39,893 |
| Completed Order Value | ₹4,13,000 |
| Order Completion Rate | 93.70% |
| Repeat Customer Rate | 94.95% |
| Promotion Usage Rate | 58.06% |
| Average Delivery Time | 28.66 minutes |
| Average Customer Rating | 4.09 / 5 |

Late deliveries received an average rating of **2.98 out of 5**,
compared with **4.17 for on-time deliveries**. The analysis also
identified a negative correlation between delivery time and
customer ratings (r = −0.28).

These findings describe the simulated dataset and illustrate
how operational data can help identify areas for further investigation.

`Power BI` `DAX` `Excel` `JavaScript` `Business Intelligence`

[Live Dashboard](https://shubhikhandelwal07.github.io/food-delivery-analytics/) &nbsp;·&nbsp;
[Source Code](https://github.com/Shubhikhandelwal07/food-delivery-analytics) &nbsp;·&nbsp;
[Power BI Template](https://github.com/Shubhikhandelwal07/food-delivery-analytics/blob/main/powerbi/Food_Delivery_Analytics.pbit) &nbsp;·&nbsp;
[DAX Measures](https://github.com/Shubhikhandelwal07/food-delivery-analytics/blob/main/powerbi/Measures.dax) &nbsp;·&nbsp;
[Presentation](https://github.com/Shubhikhandelwal07/food-delivery-analytics/blob/main/docs/Food_Delivery_Insights.pptx)

---

### [QuickCommerce Management System](https://github.com/Shubhikhandelwal07/quick-commerce-management-system)

*Full-Stack Development · Relational Databases · Business Analytics*

A full-stack grocery commerce application connecting customer
shopping, inventory management, order fulfilment and sales
analytics through a relational MySQL database.

I developed this project to understand how transactional databases
support everyday business operations and how the same data can
be used to generate meaningful business insights.

- Designed a relational database supporting **124 products,
  5 categories and 15 subcategories** in the demo catalogue.
- Implemented inventory management, stock validation, expiry
  tracking and delivery partner assignment.
- Developed separate customer and seller interfaces.
- Used database transactions and rollback mechanisms to maintain
  consistency during checkout.
- Built an interactive sales dashboard with **six key performance
  indicators and five visualisations**.
- Applied SQL joins, aggregate functions and window functions
  to analyse revenue, product demand and delivery performance.

| Analytics Area | Business Insights |
|---|---|
| Revenue | Confirmed revenue and average order value |
| Customer Activity | Order volume and unique customers |
| Product Performance | Best-selling products and category demand |
| Inventory | Stock valuation, expiry and replenishment |
| Order Fulfilment | Delivery completion and payment status |

`MySQL` `Node.js` `Express.js` `JavaScript` `Chart.js` `SQL`

[Source Code](https://github.com/Shubhikhandelwal07/quick-commerce-management-system) &nbsp;·&nbsp;
[Application Preview](https://github.com/Shubhikhandelwal07/quick-commerce-management-system/blob/main/docs/screens.md) &nbsp;·&nbsp;
[Database Design](https://github.com/Shubhikhandelwal07/quick-commerce-management-system/blob/main/docs/database.md) &nbsp;·&nbsp;
[SQL Analytics](https://github.com/Shubhikhandelwal07/quick-commerce-management-system/blob/main/database/03-reports.sql) &nbsp;·&nbsp;
[ER Diagram](https://github.com/Shubhikhandelwal07/quick-commerce-management-system/blob/main/docs/schema.svg)

---

### [CivicConnect](https://github.com/Shubhikhandelwal07/civicconnect-android)

*Android Development · Civic Technology · UI/UX Design*

An Android application designed to simplify civic issue reporting
and complaint management through dedicated citizen and
administrative interfaces.

The application allows citizens to report local infrastructure
and public service issues while providing officials with tools
to monitor and manage complaints.

- Category-based complaint registration with photographic evidence.
- Complaint tracking through unique identification numbers.
- Visual dashboards displaying resolution rates, complaint
  distribution and severity levels.
- Location-based analysis and local data storage using SQLite.
- Dedicated interfaces for citizens and administrative officials.

`Java` `XML` `SQLite` `Android Studio` `UI/UX`

[Source Code](https://github.com/Shubhikhandelwal07/civicconnect-android) &nbsp;·&nbsp;
[Application Preview](https://github.com/Shubhikhandelwal07/civicconnect-android/tree/main/docs/screenshots) &nbsp;·&nbsp;
[Interface Layouts](https://github.com/Shubhikhandelwal07/civicconnect-android/tree/main/app/src/main/res/layout)

---

### Virtual CA Assistant &nbsp;·&nbsp; *In progress*

*Machine Learning · Household Finance · Income Estimation*

I’m exploring whether household characteristics and expenditure
patterns can help estimate total household income.

Working with **41,544 household records and 60 variables**, I’m
comparing multiple regression approaches using K-Fold
Cross-Validation.

| Component | Approach |
|---|---|
| Target Variable | Total Household Income |
| Dataset Size | 41,544 household records |
| Variables | 60 |
| Models | Decision Tree, KNN and Support Vector Regression |
| Validation | K-Fold Cross-Validation |

My current focus is understanding how consistently these models
perform across different samples and identifying the factors
that contribute to prediction errors.

`Python` `Machine Learning` `Regression` `Cross-Validation` `Data Analysis`

---

## Design experience

**AI-Based Travel Planner**

Designed an interactive Figma prototype exploring personalised
travel recommendations, destination discovery and itinerary
planning, with an emphasis on intuitive navigation and user
experience.

## Technical skills

| Area | Technologies & Concepts |
|---|---|
| Programming | Python, Java, JavaScript, SQL |
| Machine Learning | Regression, Decision Trees, KNN, SVM, Ensemble Learning, Cross-Validation |
| Artificial Intelligence | Hill Climbing, Genetic Algorithms, Constraint-Based Optimisation |
| Data Analysis | Pandas, NumPy, Excel, SAS Viya |
| Business Intelligence | Power BI, DAX, Data Modelling, KPI Analysis |
| Data Visualisation | Plotly, Chart.js, Interactive Dashboards |
| Database Management | MySQL, SQLite, Relational Modelling, SQL Joins, Transactions |
| Web Development | HTML, CSS, JavaScript, Node.js, Express.js, Streamlit |
| Mobile Development | Android Studio, Java, XML |
| Tools & Design | Git, GitHub, VS Code, MySQL Workbench, Figma |
| Deployment | Streamlit Community Cloud, GitHub Pages |

## Currently exploring

- Explainable machine learning and model interpretation
- Generative AI and large language models
- Financial analytics and decision-support systems
- Predictive modelling and feature engineering
- Business intelligence and analytical storytelling

---

<p align="center">
  <strong>Open to Internship Opportunities</strong><br><br>
  Machine Learning &nbsp;·&nbsp; Artificial Intelligence &nbsp;·&nbsp; Data Analytics &nbsp;·&nbsp; Business Intelligence
</p>

<p align="center">
  I’m particularly interested in opportunities where I can work
  with real-world datasets, evaluate predictive models and
  develop applications that support informed decision-making.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shubhi-khandelwal-a6811636a/">Connect on LinkedIn</a>
  &nbsp; · &nbsp;
  <a href="mailto:shubhikhandelwalnmims7@gmail.com">Get in touch</a>
</p>
