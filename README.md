# The Cinema Strategy: Data-Driven Entry into Modern Film
**Author:** Sarah Owendi 
**Tools:** Python (Pandas, Scikit-Learn), Tableau, Matplotlib/Seaborn  
**Interactive Dashboard:** https://public.tableau.com/authoring/movie_investmentanalysis/Dashboard2#1

---

## 🎯 1. Business Problem
A major company is entering the movie industry with a new studio but lacks historical expertise. My task was to analyze current box office trends to "de-risk" a $100M+ initial investment. I translated raw film data into actionable insights for the Head of Studio to decide which films to greenlight.

## 🔍 2. Data & Methodology
I integrated three massive datasets (Box Office Mojo, Rotten Tomatoes, and TMDB) to analyze over 2,000 films.
* **Cleaning:** Handled currency conversions, missing values, and merged datasets via fuzzy title matching.
* **Modeling:** Built a **Random Forest Regressor** to predict Net Profit. 
    * *Achievement:* Improved prediction accuracy ($R^2$) from **0.41 (Linear Regression)** to **0.52 (Random Forest)**, a **11% performance jump**.

## 📊 3. Key Interactive Insights (Tableau)
The project culminates in a **Business Intelligence Dashboard** that allows stakeholders to simulate different budget scenarios.

### Strategic Findings:
1. **The 'Safe Havens':** **Animation and Adventure** consistently yield the highest ROI, even when budgets exceed $100M.
2. **Hype vs. Quality:** Audience **Popularity** is a 2x stronger predictor of revenue than **Critical Scores**. The studio should prioritize marketing "trendability" over award-season appeal.
3. **Threshold Analysis:** Using a dynamic threshold slider, I demonstrated that "Horror" is the most efficient low-budget entry point, while "Action" requires massive scale to turn a significant profit.

## 🔚 4. Executive Recommendations
Based on the data, the studio should follow a 3-Phase roadmap:
* **Phase 1:** Launch with a **High-Budget Animated Adventure** for global scalability.
* **Phase 2:** Allocate **40% of budget to Digital Marketing** to drive the "Popularity" metrics that correlate with profit.
* **Phase 3:** Invest in **Sports Documentaries** for brand building—this niche shows the highest critical acclaim for the lowest production cost.

## ⚠️ 5. Project Challenges & Limitations
* **The 'Hit' Factor:** Film success is highly volatile; the model explains 52% of variance, acknowledging that "viral" success is hard to quantify.
* **Data Recency:** Future analysis should incorporate Streaming (OTT) data to see how theatrical trends shift in the post-pandemic era.

---