# Netflix Content & Audience Analytics Dashboard

**Created by:** Chinmayi C Gowda  
**Focus:** Data Analytics & Business Intelligence  
**Tool Used:** Tableau Public  
🌐 **[View Interactive Tableau Dashboard](https://public.tableau.com/app/profile/chinmayi.c.gowda/viz/NetflixContentAudienceAnalyticsDahsboard/NetflixContentAudienceAnalyticsDashboard)**

![Netflix Content and Audience Analytics Dashboard](screenshots/dashboard.png)

---

## About the Project
I built this project using **Tableau Public** to explore Netflix's content library and understand the patterns behind its Movies and TV Shows.

Using the `netflix_titles` dataset (`6,234` titles analyzed), I created an interactive dashboard comparing content types, tracking how catalogue additions changed over the years (`Date Added`), and identifying which maturity ratings appear most frequently. The goal was to turn a raw CSV dataset into visual views that are quick and intuitive to explore.

---

## Questions I Explored
1. **Movies vs. TV Shows:** How is Netflix's catalogue split between Movies and TV Shows?
2. **Catalogue Growth:** How did the number of titles added (`Date Added`) change across years, and when did additions peak?
3. **Rating Distribution:** Which maturity ratings (`TV-MA`, `TV-14`, `TV-PG`, etc.) make up the largest share?
4. **Interactive Comparison:** How do annual addition trends and rating counts shift when filtering specifically for Movies or TV Shows?

---

## Key Findings
- **Movies vs. TV Shows:** Movies make up **68.4%** of the analyzed catalogue (**4,265** Movies vs. **1,969** TV Shows).
- **Catalogue Growth (`Date Added`):** Content additions climbed steeply after **2015** and peaked in **2019**, with **1,546 Movies** and **803 TV Shows** (**2,349** titles total) added that year.
- **Content Ratings:** **`TV-MA`** (`2,027` titles) and **`TV-14`** (`1,698` titles) are the two largest maturity rating categories, followed by **`TV-PG`** (`700`) and **`R`** (`508`).

---

## Tableau Features Used
- **Bar & Horizontal Comparison Charts:** `Content by Type` bar chart and `Rating Distribution` horizontal bar chart sorted descending by title count.
- **Time-Series Line Chart:** `Content Trend Over Time` using `Year of Date Added` split by `Type` (`Movie` vs. `TV Show`).
- **Interactive Cross-Filtering:** Configured Tableau's **Use as Filter** action so selecting a content type dynamically updates the trend line and rating distribution.
- **Sorting & Formatting:** Ordered rating categories descending and formatted labels/legends for readability.

---

## What I Learned
- **Metric accuracy matters:** Checking `Year of Date Added` vs. release year taught me to label trends accurately as *catalogue additions* rather than *production growth*.
- **Chart selection:** Pairing a high-level category split (`Content by Type`), a time-series (`Date Added`), and a sorted distribution (`Rating`) answers three distinct questions on one screen without clutter.
- **Interactive exploration:** Using cross-filtering lets someone inspect Movies vs. TV Shows side-by-side without manually digging through 6,000+ rows.

---

## Connect With Me
- **Tableau Public:** [public.tableau.com/app/profile/chinmayi.c.gowda](https://public.tableau.com/app/profile/chinmayi.c.gowda)
- **LinkedIn:** [linkedin.com/in/chinmayicgowda](https://www.linkedin.com/in/chinmayicgowda/)
- **GitHub:** [github.com/chinmayigowda336-bit](https://github.com/chinmayigowda336-bit)
