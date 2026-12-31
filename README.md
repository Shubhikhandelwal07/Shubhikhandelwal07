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
at NMIMS Indore, interested in applied machine learning, financial
analytics and optimisation.

I enjoy working through the entire process of a project, from exploring
a dataset and comparing algorithms to building an application that
someone can actually use.

My recent work explores household finances, Indian IPO performance,
student freelance planning, customer behaviour and retail operations.

I’m particularly interested in understanding where predictive models
fall short, how their results can be interpreted and how thoughtful
interface design can make complex information easier to understand.

## Explore my work

| Project | Domain | Application |
|---|---|---|
| **Expense Ease** | FinTech & Machine Learning | [Live Application ↗](https://expense-ease-ca.streamlit.app/) |
| **EduWork Balance** | Artificial Intelligence & Optimisation | [Live Application ↗](https://eduwork-balance.streamlit.app/) |
| **Food Delivery Analytics** | Business Intelligence | [Live Dashboard ↗](https://shubhikhandelwal07.github.io/food-delivery-analytics/) |
| **Indian IPO Analysis** | Financial Modelling | [Research Paper ↗](https://github.com/Shubhikhandelwal07/indian-ipo-listing-gain-analysis/blob/main/reports/Indian_IPO_Listing_Gain_Analysis.pdf) |

---

## Selected work

### [Expense Ease — Virtual CA Assistant](https://github.com/Shubhikhandelwal07/expense-ease)

*Machine Learning · Financial Analytics · FinTech · User-Centred Design*

How can someone with little financial knowledge understand their
spending, estimate their taxes and make sense of the calculations
behind them?

I developed Expense Ease as part of my Design Experience coursework
to explore this question through an interactive financial management
application for Indian households.

The application combines expense tracking, guided tax estimation,
spending forecasts and conversational assistance within a single
workspace.

- Implemented expense categorisation using character-level TF-IDF
  and cosine similarity.
- Integrated Isolation Forest and rule-based checks to identify
  unusual transactions.
- Compared three approaches to weekly spending forecasting.
- Developed a rule-based tax estimation engine with guided
  explanations and regime comparisons.
- Built a conversational assistant supporting selected English
  and Hinglish financial queries.
- Designed separate Beginner and Advanced modes to accommodate
  different levels of financial familiarity.
- Included **48 automated unit tests** with continuous integration
  through GitHub Actions.

#### Model Evaluation

| Evaluation Metric | Result |
|---|---:|
| Held-out Transaction Examples | 30 |
| Correct Keyword Baseline Matches | 5 |
| Correct Model Suggestions | 21 |
| Transactions Referred for Review | 9 |
| Correct Automatic Classification Coverage | 70% |

One of the most valuable lessons from this project was recognising
when a model should ask for clarification. Ambiguous transaction
descriptions are presented for manual review, giving users control
over uncertain classifications.

The evaluation uses a limited synthetic dataset, and tax calculations
cover selected individual scenarios for educational purposes.

`Python` `Scikit-learn` `Streamlit` `Pandas` `NumPy` `Plotly` `Machine Learning`

[Live Application](https://expense-ease-ca.streamlit.app/) &nbsp;·&nbsp;
[Source Code](https://github.com/Shubhikhandelwal07/expense-ease) &nbsp;·&nbsp;
[Design Case Study](https://github.com/Shubhikhandelwal07/expense-ease/blob/main/DESIGN.md) &nbsp;·&nbsp;
[Model Evaluation](https://github.com/Shubhikhandelwal07/expense-ease/blob/main/docs/METHODS.md) &nbsp;·&nbsp;
[Sample Report](https://github.com/Shubhikhandelwal07/expense-ease/blob/main/ExpenseEase-Sample.pdf)

---

### [Indian IPO Listing Gain Analysis](https://github.com/Shubhikhandelwal07/indian-ipo-listing-gain-analysis)

*Predictive Modelling · Financial Analytics · Academic Research*

I analysed **652 Indian IPOs between 2010 and 2026** to investigate
the relationship between investor demand, issue characteristics,
market expectations and listing-day performance.

Using SAS Viya Model Studio, I developed and evaluated two
predictive modelling pipelines to compare regression algorithms,
preprocessing techniques and ensemble learning approaches.

| Evaluation | Custom Pipeline | Prebuilt Pipeline |
|---|---|---|
| Models Evaluated | 3 | 6 |
| Champion Model | Gradient Boosting | Ensemble |
| Test ASE | **430.37** | 468.13 |
| R² | **0.42** | 0.37 |

Gradient Boosting achieved **8.07% lower test ASE** than the
Ensemble model.

The results also highlighted the difficulty of predicting
listing-day performance, with a substantial portion of the
variation remaining unexplained.

This project strengthened my interest in financial modelling,
particularly in understanding model limitations and evaluating
predictions under uncertain market conditions.

`SAS Viya` `Regression` `Ensemble Learning` `Statistical Analysis`

[Repository](https://github.com/Shubhikhandelwal07/indian-ipo-listing-gain-analysis) &nbsp;·&nbsp;
[Research Paper](https://github.com/Shubhikhandelwal07/indian-ipo-listing-gain-analysis/blob/main/reports/Indian_IPO_Listing_Gain_Analysis.pdf) &nbsp;·&nbsp;
[Model Results](https://github.com/Shubhikhandelwal07/indian-ipo-listing-gain-analysis/tree/main/model-results) &nbsp;·&nbsp;
[Dataset](https://github.com/Shubhikhandelwal07/indian-ipo-listing-gain-analysis/tree/main/dataset)

---

### [EduWork Balance](https://github.com/Shubhikhandelwal07/eduwork-balance)

*Artificial Intelligence · Optimisation · Interactive Web Application*

How much freelance work can a student realistically fit around
an academic schedule?

I built EduWork Balance to help students explore earning
opportunities while accounting for study commitments, available
working hours, individual skills and income goals.

- Compared Hill Climbing and Genetic Algorithms against an exact
  optimisation solution.
- Used aggregated statistics from **2,000 sample gig records**
  alongside illustrative hourly rates.
- Incorporated academic workload and weekly working-hour
  constraints into the scheduling process.
- Developed **seven interactive views** covering income,
  workload, savings, skill rankings and algorithm comparisons.
- Deployed the application using Streamlit Community Cloud.

The project allowed me to explore how different optimisation
algorithms approach the same scheduling problem and how closely
their solutions match the best achievable outcome.

`Python` `Streamlit` `Plotly` `Pandas` `NumPy` `Optimisation`

[Live Application](https://eduwork-balance.streamlit.app/) &nbsp;·&nbsp;
[Source Code](https://github.com/Shubhikhandelwal07/eduwork-balance) &nbsp;·&nbsp;
[Planner Algorithms](https://github.com/Shubhikhandelwal07/eduwork-balance/blob/main/planner.py)

---

### [Food Delivery Analytics](https://github.com/Shubhikhandelwal07/food-delivery-analytics)

*Business Intelligence · Data Visualisation · Customer Analytics*

What happens to customer ratings when deliveries arrive late?
How frequently do customers return, and how often do they use
promotional offers?

I explored these questions through **1,000 simulated food delivery
orders across six Indian cities**, covering January to June 2026.

The project combines Power BI reporting with an interactive web
dashboard that allows users to explore order patterns, delivery
performance and customer behaviour.

- Developed a three-page Power BI report with **20 DAX measures**.
- Built a relational data model connecting seven analytical tables.
- Analysed purchasing patterns, repeat customers and promotional usage.
- Evaluated delivery delays, cancellation rates and customer satisfaction.
- Built and deployed an interactive JavaScript dashboard using
  GitHub Pages.

#### Key Findings

| Performance Indicator | Result |
|---|---:|
| Total Orders | 1,000 |
| Total Order Value | ₹4,39,893 |
| Completed Order Value | ₹4,13,000 |
| Order Completion Rate | 93.70% |
| Promotion Usage Rate | 58.06% |
| Average Delivery Time | 28.66 minutes |
| Average Customer Rating | 4.09 / 5 |

Late deliveries received an average rating of **2.98 out of 5**,
compared with **4.17 for on-time deliveries**.

The analysis also identified a negative correlation between
delivery time and customer ratings (r = −0.28) within the
simulated dataset.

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
be used to generate analytical reports.

- Designed a relational database supporting **124 products,
  5 categories and 15 subcategories** in the demonstration catalogue.
- Developed separate customer and seller interfaces.
- Implemented inventory management, stock validation, expiry
  tracking and delivery partner assignment.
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

The application allows residents to report local infrastructure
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

## Design experience

### AI-Based Travel Planner

Designed an interactive Figma prototype exploring personalised
travel recommendations, destination discovery and itinerary
planning.

The design focused on intuitive navigation, information hierarchy
and simplifying the process of planning a trip from initial
destination discovery to a day-by-day itinerary.

`Figma` `Wireframing` `Prototyping` `UI/UX Design`

---

## Technical skills

| Area | Technologies and Concepts |
|---|---|
| Programming | Python, Java, JavaScript, SQL |
| Machine Learning | Scikit-learn, Regression, Decision Trees, KNN, SVM, Ensemble Learning, Cross-Validation |
| Artificial Intelligence | Hill Climbing, Genetic Algorithms, Constraint-Based Optimisation |
| Text Processing | TF-IDF, Cosine Similarity, Information Retrieval |
| Data Analysis | Pandas, NumPy, Excel, SAS Viya |
| Business Intelligence | Power BI, DAX, Data Modelling, KPI Analysis |
| Data Visualisation | Plotly, Chart.js, Interactive Dashboards |
| Database Management | MySQL, SQLite, Relational Modelling, SQL Joins, Transactions |
| Web Development | HTML, CSS, JavaScript, Node.js, Express.js, Streamlit |
| Mobile Development | Android Studio, Java, XML |
| Testing and Automation | Python unittest, GitHub Actions |
| Tools and Design | Git, GitHub, VS Code, MySQL Workbench, Figma |
| Deployment | Streamlit Community Cloud, GitHub Pages |

## Currently exploring

- Explainable machine learning and model interpretation
- Generative AI and large language models
- Financial analytics and decision-support systems
- Predictive modelling and feature engineering
- Time-series forecasting and anomaly detection
- Business intelligence and analytical storytelling

---

<p align="center">
  <strong>Open to Internship Opportunities</strong><br><br>
  Machine Learning &nbsp;·&nbsp; Artificial Intelligence &nbsp;·&nbsp; Data Analytics &nbsp;·&nbsp; Business Intelligence
</p>

<p align="center">
  I’m particularly interested in opportunities where I can work
  with real-world datasets, evaluate predictive models and
  develop applications that help people make informed decisions.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shubhi-khandelwal-a6811636a/">Connect on LinkedIn</a>
  &nbsp; · &nbsp;
  <a href="mailto:shubhikhandelwalnmims7@gmail.com">Get in touch</a>
</p>
