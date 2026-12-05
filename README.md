# MuseumBase: Exploratory Data Analysis & Statistical Hypothesis Testing in R

## Project Overview
This repository presents an end-to-end Exploratory Data Analysis (EDA), non-parametric statistical hypothesis testing, and relational database analytics workflow built for a Natural History Museum management system (**MuseumBase**). Originally developed as an academic database and statistical analytics project (IST413), the study evaluates visitor traffic patterns, exhibition preferences, artifact distributions, and staff allocations across a 400-record relational dataset.

## Dataset Architecture
The relational schema consists of four core tables (100 records each, 400 records total):
* **`Sergiler` (Exhibitions):** `Sergi ID` (PK), `Sergi Adı`, `Kategori`, `Başlangıç Tarihi`, `Bitiş Tarihi`
* **`Eserler` (Artifacts):** `Eser ID` (PK), `Eser Kategorisi`, `Sergi ID` (FK), `Bulunduğu Yer`, `Eser Yaşı`
* **`Personel` (Staff):** `Personel ID` (PK), `Personel Ad Soyad`, `Uzmanlık Alanı`, `Maaşı`, `Sorumlu Olduğu Sergi ID` (FK)
* **`Ziyaretçiler` (Visitors):** `Gün`, `Ziyaretçi Sayısı`, `Sergi ID` (FK), `Favori Sergi`, `Ziyaretçiden Sorumlu Personel ID` (FK)

*(Note: To ensure full reproducibility without external database dependencies, the dataset is reconstructed programmatically inside the R Markdown workflow using a fixed random seed (`set.seed(413)`) that preserves the original schema distributions and summary parameters.)*

## Methodology & Workflow
1. **Reproducible Data Generation:** Programmatic reconstruction of all four relational tables (`sergiler`, `eserler`, `personel`, `ziyaretciler`) matching exact categorical frequencies and numeric bounds.
2. **Custom EDA Functions:** Reusable R functions (`generate_frequency_and_percentage()` and `summarize_numeric_variables()`) to automate frequency/percentage breakdowns and descriptive statistics (Mean, Median, SD, Min, Max, Q1, Q3).
3. **Exploratory Visualizations:** Custom-styled `ggplot2` bar charts and boxplots inspecting artifact categories, staff specializations, favorite exhibition frequencies, and daily visitor distributions across exhibition themes.
4. **Statistical Hypothesis Testing:**
   * **Normality Assessment:** Shapiro-Wilk tests across favorite exhibition groups.
   * **Variance Homogeneity:** Levene's test (`car::leveneTest`) across groups.
   * **Group Comparison:** Non-parametric Kruskal-Wallis test evaluating whether daily visitor volume differs significantly by visitors' favorite exhibition category.

## Key Analytical Findings
* **Visitor Traffic Metrics:** Daily museum attendance averages **279.37 visitors** (Median: **295.50**, SD: **135.78**, Min: **56**, Max: **496**).
* **Normality & Variance Checks:** Shapiro-Wilk tests across favorite exhibition groups indicated non-normal distributions for *Antik Mısır* (*p* < 0.05) and *Denizaltı Dünyası* (*p* < 0.05), while Levene's test confirmed homogeneity of variance across groups (*p* > 0.05).
* **Exhibition Preference Impact (Kruskal-Wallis Test):** The non-parametric Kruskal-Wallis test (*p* > 0.05) found no statistically significant difference in daily visitor counts across favorite exhibition categories, indicating balanced visitor engagement across museum themes.
* **Collection & Operations Insights:** *Bitki Örneği* (23%) and *Resim* (20%) represent the largest artifact categories, while relational SQL queries identified *Yerküre Keşfi* as the highest-traffic exhibition overall (**7,182** cumulative visitors).

## Repository Structure
```text
├── README.md                    # Project documentation and analytical summary
├── museum_visitor_eda.Rmd       # R Markdown source code (data generation, EDA, visualizations, hypothesis tests)
├── museum_visitor_eda.md        # Knitted GitHub-flavored Markdown report with outputs
└── museum_visitor_eda_files/    # Rendered ggplot2 chart assets
```

## How to Reproduce
1. Clone this repository or download `museum_visitor_eda.Rmd`.
2. Open the file in RStudio and ensure required packages (`ggplot2`, `dplyr`, `car`) are installed.
3. Click **Knit** to execute the analysis and regenerate `museum_visitor_eda.md` along with all visual outputs.

## Tools & Libraries
* **Language:** R (`ggplot2`, `dplyr`, `car`)
* **Database & Querying:** MS Access, SQL (`INNER JOIN`, `GROUP BY`, Subqueries)
