# Exploratory Data Analysis

## 🧭 Introduction

This project focuses on exploratory data analysis (EDA) using a global layoffs dataset.  
Rather than starting with predefined hypotheses, the goal of this analysis is to explore the data organically—asking questions as patterns emerge and letting the dataset guide the insights.

The analysis primarily focuses on two key metrics:

- **total_laid_off** — the number of employees laid off  
- **percentage_laid_off** — the proportion of a company’s workforce affected  

Through this exploration, the aim is to understand which companies, industries, stages, countries, and time periods experienced the most significant layoffs.

**⚠️ Data Privacy Notice:**  
The dataset used in this project is anonymized and/or simulated. No confidential or proprietary company data is exposed.

---

## 🎯 Objectives of the Exploration

- Identify extreme layoff events  
- Understand which companies experienced full workforce layoffs  
- Analyze layoffs across time (yearly and monthly)  
- Discover which industries, countries, and company stages were most impacted  
- Identify top companies by layoff volume per year  

---

## 🔍 Exploring the Data

### 1️⃣ Maximum Layoffs in a Single Day

The first question explored was:

**What is the maximum number of employees a single company laid off in one day?**

📌 **Finding:**

![image](/Images/a.png)

This highlights extreme layoff events where companies executed large workforce reductions at once.

---

### 2️⃣ Companies That Laid Off 100% of Their Workforce

Next, I examined companies that laid off **all of their employees**.

📌 **Finding:**

![image](/Images/b.png)

These cases typically indicate company shutdowns, bankruptcies, or complete operational closures.

---

### 3️⃣ Total Layoffs from Companies with 100% Workforce Reduction

To understand the human impact, I analyzed:

**How many total workers were affected by companies that laid off 100% of their staff?**

📌 **Finding:**

![image](/Images/c.png)

This shows that even small-to-mid-sized companies can contribute significantly to overall layoff numbers when closures are involved.

---

### 4️⃣ Companies with the Highest Total Layoffs (All Time)

I aggregated layoffs by company to identify the largest contributors overall.

📌 **Finding:**

![image](/Images/d.png)

This reveals which organizations had the greatest cumulative impact on global layoffs.

---

### 5️⃣ Dataset Date Range

To understand the time span of the dataset, I checked the minimum and maximum dates.

📌 **Finding:**

![image](/Images/e.png)

The dataset spans approximately **three years**, covering periods before, during, and after the height of the COVID-19 pandemic.

---

### 6️⃣ Industries with the Highest Total Layoffs

Next, I explored layoffs by industry.

📌 **Finding:**

![image](/Images/f.png)

**Insight:**  
Consumer and retail industries experienced the highest layoffs.  
A likely explanation is the significant impact of the COVID-19 pandemic, lockdowns, and shifts in consumer behavior on these sectors.

---

### 7️⃣ Countries with the Most Layoffs

I then analyzed layoffs by country.

📌 **Finding:**

![image](/Images/g.png)

This highlights how the economic impact varied geographically, likely influenced by local policies, market size, and industry concentration.

---

### 8️⃣ Layoffs per Year

To understand trends over time, I examined layoffs by year.

📌 **Finding:**

![image](/Images/h.png)

**Insight:**  
Layoffs show a clear upward trend, with each year contributing more layoffs than the previous one.

---

### 9️⃣ Layoffs by Company Stage

Next, I explored which company stages experienced the most layoffs.

📌 **Finding:**

![image](/Images/i.png)

**Insight:**  
Most layoffs occurred in **Post-IPO companies**, suggesting that even mature, publicly traded firms were not immune to economic pressures.

---

### 🔄 Rolling Total of Layoffs by Month

To visualize momentum over time, I calculated a rolling cumulative total of layoffs by month.

📌 **Finding:**

![image](/Images/j.png)

**Insights:**

- **2020:** Started with ~9,000 layoffs and ended close to **89,000**
- **2021:** Increased modestly from ~89,000 to ~96,000  
  → Only about **7,000 additional layoffs**, indicating a relatively stable year
- **2022:** Layoffs surged dramatically from ~96,000 to ~257,000  
  → An increase of approximately **161,000 layoffs**
- **2023:** Continued rising from ~342,000 to ~383,000  

This suggests that layoffs accelerated sharply post-2021, likely driven by economic tightening and post-pandemic corrections.

---

### 🏆 Top 5 Companies per Year by Layoffs

Finally, I explored the **top 5 companies per year** with the highest number of layoffs.

📌 **Finding:**

![image](/Images/k.png)

**🔎 Key Insights**

**2020:**
- Uber ranked #1, followed by Booking.com and Groupon  
- Layoffs were concentrated in travel, mobility, and on-demand services, which were heavily disrupted by COVID-19

**2021:**
- Bytedance led layoffs, followed by Katerra and Zillow  
- Indicates continued instability in tech and construction-related companies

**2022:**
- Meta and Amazon dominated layoffs, with over **10,000 employees each**  
- Reflects major restructuring in large tech firms despite strong revenues

**2023:**
- Google and Microsoft ranked highest, followed by Ericsson and Amazon  
- Demonstrates that even the largest and most stable tech companies reduced workforce significantly

---

## 📌 Overall Insight

Layoffs shifted from **pandemic-impacted industries (2020)** to **large-scale tech corrections (2022–2023)**, highlighting a broader structural adjustment in the global economy.

---

## 🏁 Conclusion

This exploratory analysis reveals how layoffs evolved across companies, industries, regions, and time. What began as pandemic-driven disruption in 2020 transitioned into widespread restructuring among large, established organizations in later years.

By exploring the data without rigid assumptions, this project demonstrates how EDA can uncover trends, validate intuition, and reveal unexpected patterns—forming a strong foundation for deeper analysis or visualization in future projects.
