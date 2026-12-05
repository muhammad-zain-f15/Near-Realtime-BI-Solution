**DS3003: DATA WAREHOUSING AND BUSINESS INTELLIGENCE LAB**

**OPEN ENDED LAB: COMPLEX COMPUTING PROBLEM**

**_Real-Time BI for a Brazilian E-Commerce Marketplace_**

**1\. Purpose**

This lab has no single correct answer. You are given a business problem, a real public dataset, and a set of constraints that pull against each other. You must design, build, and defend a working real-time BI solution that combines the real-time data warehousing from Lab 14 (real-time ETL, real-time transformation with master data, and stream-based joins) with the big data and business intelligence concepts summarised in Section 3. You are graded on the quality of your decisions and the evidence behind them as much as on the code.

**2\. The Scenario**

Olist is a Brazilian marketplace that connects small sellers to large online stores. It has released real, anonymised data on about 100,000 orders placed between 2016 and 2018. In this lab you are its data team.

Assume that today is Tuesday, 7 August 2018. Every order purchased before today is history, already sitting in the company's records. Until now the warehouse was loaded once a night; the company now wants real-time BI. Four groups have asked for different things:

- **Operations:** a live dashboard of orders, revenue, approvals, and deliveries that is never more than 5 minutes behind reality
- **Finance:** a balanced scorecard comparing live KPIs with the targets in Section 4.2, with Green, Amber, and Red statuses
- **Risk team:** automated alerts for suspicious payments and for orders likely to be delivered late, without flooding the team with false alarms
- **Analysts:** who run heavy queries on the historical orders all day and do not want those queries slowed down by today's data

**3\. Background: Big Data and Business Intelligence**

**3.1 Big Data**

Big data usually includes data sets with sizes beyond the ability of commonly used software tools to capture, manage, and process them within a tolerable elapsed time. It is also described as a set of techniques and technologies that require new forms of integration to uncover large hidden values from large, diverse, complex datasets. Progress is no longer limited by the ability to collect data, but by the ability to manage, analyze, summarize, visualize, and discover knowledge from it in a timely and scalable way.

The scale is enormous: the lecture cites Google processing 100 PB a day, Facebook storing 300 PB and adding 500 TB a day, YouTube serving 4 billion views a day, and US credit cards making 20 billion transactions a year. The model has also changed: in the old model a few companies generated data and everyone else consumed it; today everyone generates data.

| **Characteristic** | **Challenge**                                                                                                                                                                                                                             |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Volume             | Data volume grows exponentially; storing and processing it needs scalable systems                                                                                                                                                         |
| Variety            | Many formats, types, and structures (text, numbers, images, audio, video, time series, social media, multidimensional arrays), static and streaming; one application may collect many types, and they must be linked to extract knowledge |
| Velocity           | Data is generated fast and must be processed fast (online analytics); late decisions mean missed opportunities, for example location-based e-promotions or healthcare sensors that need immediate reaction                                |

Big data analytics creates value in healthcare, smart cities (easing transport congestion), social media (where 80% of data is unstructured), and retail. In this problem, velocity is the characteristic you meet most directly: a real-time DW is one answer to it.

**3.2 Business Intelligence**

Business intelligence (BI) is the process, technologies, and tools needed to turn data into information, information into knowledge, and knowledge into plans that drive profitable business action. BI comprises data warehousing, business analytic tools, and content and knowledge management.

Typical BI applications:

| **Application**        | **Business question**                                                               | **Goal**                                                             |
| ---------------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Customer segmentation  | What market segments do my customers fall into, and what are their characteristics? | Personalize relationships for higher satisfaction and retention      |
| Propensity to buy      | Which customers are most likely to respond to my promotion?                         | Target the right customers and increase campaign profitability       |
| Customer profitability | What is the lifetime profitability of my customer?                                  | Base individual business decisions on overall customer profitability |
| Fraud detection        | Which transactions are likely to be fraudulent?                                     | Detect fraud quickly and act immediately to minimize damage          |
| Customer attrition     | Which customer is at risk of leaving?                                               | Keep high-value customers and let go of lower-value ones             |
| Channel optimization   | What is the best channel to reach my customers in each segment?                     | Interact through the preferred channel while managing cost           |

BI tools:

- **Automated decision tools:** rule-based systems that solve a specific, repetitive management problem in one functional area, for example automated loan approval or intelligent price setting
- **Business performance management (BPM):** based on the balanced scorecard, a framework for defining, implementing, and managing strategy by linking objectives with factual measures
- **Dashboards:** a comprehensive visual view of corporate performance measures, trends, and exceptions across business areas, so executives can see hot spots in seconds and explore them

**4\. Dataset**

Download the Brazilian E-Commerce Public Dataset by Olist from Kaggle: <https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce>.

**4.1 The Stream**

The dataset has no stream file; you build it. Every order goes through up to four events: purchase, approval, handed to carrier, and delivered, each with its own timestamp. Today's stream is every one of these events whose timestamp falls on 7 August 2018, replayed in time order. Many of today's events belong to orders purchased days or weeks earlier, so the stream updates history as well as adding to it.

**This is real data and it has not been cleaned.** Part of the problem is discovering what is wrong with it, deciding what to do about each issue, and proving that nothing was lost without a trace. Do not assume that keys, timestamps, statuses, or totals are consistent with each other.

**4.2 KPI Targets**

The KPI targets are not part of the Kaggle dataset. They are the company's own targets for today, given here. Create a kpi_targets table from them in your warehouse. Direction says whether a higher or a lower value is better.

| **KPI**                                               | **Perspective**     | **Target** | **Unit** | **Direction**    |
| ----------------------------------------------------- | ------------------- | ---------- | -------- | ---------------- |
| Daily gross merchandise value                         | Financial           | 60,000     | BRL      | Higher is better |
| Average order value                                   | Financial           | 150        | BRL      | Higher is better |
| Share of deliveries arriving after the estimated date | Customer            | 5          | percent  | Lower is better  |
| Median time from purchase to approval                 | Internal process    | 0.3        | hours    | Lower is better  |
| Share of orders from returning customers              | Learning and growth | 5          | percent  | Higher is better |

**5\. What Your Solution Must Do**

The requirements below say what must be achieved, not how. Every design choice is yours, and every choice must be justified.

1. **R1. Static warehouse with conformed keys.** Load the historical orders into a warehouse design of your choice. In this dataset customer_id changes with every order, so decide how to identify a real customer across orders. Conform product categories to one English name each, and decide what to do with products whose category is missing or has no translation.
2. **R2. Real-time ingestion.** Build the stream for 7 August 2018 and replay it from Python with a simulated clock (for example, one hour of the day per minute of replay). Choose one real-time ETL approach from the lecture (microbatch, direct trickle-feed, trickle & flip, or ERDC), and measure, in simulated time, the lag between an event happening and it becoming queryable. Decide how events that update historical orders are handled.
3. **R3. Real-time transformation.** Enrich each purchase with seller and product master data, including the English category, using a stream-based join (INLJ, MESHJOIN, CACHEJOIN, or your own variant). Measure how many lookups on master data your join makes and its cache hit ratio, if you use a cache.
4. **R4. Data quality and reconciliation.** Define and apply a policy for every data quality issue you find. Produce a reconciliation that accounts for every event in the stream as loaded, rejected, or quarantined, with a reason.
5. **R5. BI dashboard and scorecard.** Produce a dashboard as JSON that includes the live KPIs from Section 4.2 with their scorecard status (respecting each KPI's direction), and an hourly trend comparing today with the average of the previous three Tuesdays, as in the lecture's example.
6. **R6. Automated decisions.** Implement rule-based alerts, each with a reason, for at least two cases: suspicious payments, and orders at risk of late delivery. Estimate how many of your alerts are likely to be false.

**6\. Constraints**

These constraints are deliberately in tension. You cannot satisfy all of them perfectly, so state which ones you favoured and why.

| **ID** | **Constraint**                                                                                                                                                              |
| ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **C1** | Freshness: an event must be queryable within 5 minutes (simulated time) of its timestamp.                                                                                   |
| **C2** | Analyst protection: the historical fact table must not be written to between 08:00 and 22:00 (simulated time), even though many of today's events update historical orders. |
| **C3** | Memory budget: any in-memory cache of master data may hold at most 100 sellers, although there are 3,095.                                                                   |
| **C4** | Completeness: events in the stream = loaded + rejected + quarantined, with zero unexplained differences.                                                                    |
| **C5** | Alert budget: the risk team can review at most 5% of today's orders, so your alerts must stay within that.                                                                  |
| **C6** | Tools: MySQL and Python only (pandas and mysql-connector-python). No other servers or cloud services.                                                                       |

**7\. Deliverables**

- **SQL scripts:** all DDL, master data, loads, views, and queries, runnable in order on a fresh database
- **Python notebook:** the stream replay, real-time ETL, stream join, and any analysis, with outputs saved in the notebook
- **Design report (4 to 6 pages):** an architecture diagram; each decision with the alternatives you rejected and why; measurements (lag, lookups, cache hit ratio, alert counts); the data quality policy and reconciliation; and the limitations of your solution
- **Dashboard JSON:** the final dashboard document produced by your solution
- **Demo and viva:** a 10-minute live run of your pipeline followed by questions on your choices

This is an individual lab. Submit one ZIP file named with your roll number, for example 22I-1234_OEL.zip.

**Rubric :**

| **Questions** | **Marks**     |
| ------------- | ------------- |
| Viva          | 4             |
| R1            | 1 + 1 = 2     |
| R2            | 1 + 1 + 1 = 3 |
| R3            | 1 + 1 + 1 = 3 |
| R4            | 1 + 1 + 1 = 3 |
| R5            | 1 + 1 + 1 = 3 |
| R6            | 1 + 1 = 2     |
| Total         | **20**        |

**QUOTE OF THE DAY _"There is no right answer, only a defended one."_**