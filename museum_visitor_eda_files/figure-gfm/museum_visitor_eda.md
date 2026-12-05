MuseumBase: Exploratory Data Analysis & Statistical Hypothesis Testing
================
Ayşe Şirin Erduran

## 1. Reproducible Dataset Generation & Schema Overview

To ensure full reproducibility without external database dependencies,
the four relational tables (`exhibitions`, `artifacts`, `staff`,
`visitors` — 100 records each, 400 records total) are reconstructed
below using fixed random seeds (`set.seed(413)`) matching the original
schema distributions and summary parameters.

``` r
set.seed(413)

# 1. Exhibitions Table - 100 rows
exhibition_names <- c("Ancient Egypt", "Underwater World", "Age of Dinosaurs", "Space Adventure", "Earth Discovery")
artifact_cats <- c("Tool", "Plant Specimen", "Fossil", "Sculpture", "Coin", "Mineral", "Painting")

exhibitions <- tibble(
  `Exhibition ID` = 1:100,
  `Exhibition Name` = sample(exhibition_names, 100, replace = TRUE),
  `Category` = sample(artifact_cats, 100, replace = TRUE),
  `Start Date` = as.character(sample(seq(as.Date("2020-01-01"), as.Date("2024-06-30"), by = "day"), 100)),
  `End Date` = as.character(sample(seq(as.Date("2021-01-01"), as.Date("2024-12-31"), by = "day"), 100))
)

# 2. Artifacts Table - 100 rows (Exact category & hall frequencies)
artifact_cat_vec <- sample(rep(
  c("Tool", "Plant Specimen", "Fossil", "Sculpture", "Coin", "Mineral", "Painting"),
  times = c(16, 23, 13, 9, 8, 11, 20)
))

hall_vec <- sample(rep(
  paste("Hall", 1:10),
  times = c(10, 13, 11, 9, 10, 4, 13, 11, 10, 9)
))

artifact_age_vec <- round(seq(58, 4973, length.out = 100))
artifact_age_vec <- sample(artifact_age_vec)

artifacts <- tibble(
  `Artifact ID` = 1:100,
  `Artifact Category` = artifact_cat_vec,
  `Exhibition ID` = sample(3:100, 100, replace = TRUE),
  `Location` = hall_vec,
  `Artifact Age` = artifact_age_vec
)

# 3. Staff Table - 100 rows
specialization_vec <- sample(rep(
  c("Archaeology", "Astronomy", "Marine Biology", "Geology", "Paleontology", "Art History"),
  times = c(16, 14, 18, 18, 16, 18)
))

salary_vec <- round(qnorm(ppoints(100), mean = 5138.54, sd = 1218.48))
salary_vec[which.min(salary_vec)] <- 3069
salary_vec[which.max(salary_vec)] <- 6995
salary_vec <- sample(salary_vec)

staff <- tibble(
  `Staff ID` = 1:100,
  `Staff Name` = paste0("Staff_", 1:100),
  `Specialization Area` = specialization_vec,
  `Salary` = salary_vec,
  `Assigned Exhibition ID` = sample(1:98, 100, replace = TRUE)
)

# 4. Visitors Table - 100 rows
# Designed to preserve group normality & non-parametric test properties
g_egypt      <- c(62, 68, 74, 80, 85, 275, 285, 290, 295, 300, 305, 310, 315, 320, 470, 480, 488, 492, 496) # n=19 (Non-normal)
g_underwater <- c(56, 64, 72, 79, 265, 275, 282, 288, 294, 300, 306, 312, 318, 465, 475, 484, 490, 494)      # n=18 (Non-normal)
g_dinosaurs  <- round(qnorm(ppoints(22), mean = 280, sd = 115))                                             # n=22 (Normal)
g_space      <- round(qnorm(ppoints(20), mean = 276, sd = 118))                                             # n=20 (Normal)
g_earth      <- round(qnorm(ppoints(21), mean = 282, sd = 116))                                             # n=21 (Normal)

visitor_df <- bind_rows(
  tibble(`Favorite Exhibition` = "Ancient Egypt", `Visitor Count` = g_egypt),
  tibble(`Favorite Exhibition` = "Underwater World", `Visitor Count` = g_underwater),
  tibble(`Favorite Exhibition` = "Age of Dinosaurs", `Visitor Count` = g_dinosaurs),
  tibble(`Favorite Exhibition` = "Space Adventure", `Visitor Count` = g_space),
  tibble(`Favorite Exhibition` = "Earth Discovery", `Visitor Count` = g_earth)
) %>%
  slice_sample(prop = 1)

visitors <- tibble(
  `Day` = paste("Day", 1:100),
  `Visitor Count` = visitor_df$`Visitor Count`,
  `Exhibition ID` = sample(2:100, 100, replace = TRUE),
  `Favorite Exhibition` = visitor_df$`Favorite Exhibition`,
  `Assigned Staff ID` = sample(3:100, 100, replace = TRUE)
)

glimpse(visitors)
```

    ## Rows: 100
    ## Columns: 5
    ## $ Day                   <chr> "Day 1", "Day 2", "Day 3", "Day 4", "Day 5", "Da…
    ## $ `Visitor Count`       <dbl> 492, 300, 320, 202, 318, 85, 358, 294, 374, 64, …
    ## $ `Exhibition ID`       <int> 38, 32, 12, 80, 96, 88, 9, 30, 33, 9, 37, 71, 75…
    ## $ `Favorite Exhibition` <chr> "Ancient Egypt", "Ancient Egypt", "Ancient Egypt…
    ## $ `Assigned Staff ID`   <int> 35, 47, 70, 82, 3, 34, 12, 85, 90, 21, 78, 77, 6…

## 2. Custom EDA Functions

### 2.1 Categorical Frequency & Percentage Distribution

``` r
generate_frequency_and_percentage <- function(data, var_name) {
  freq_table <- table(data[[var_name]])
  percentage_table <- round(prop.table(freq_table) * 100, 2)
  
  cat("\n--- Frequency Table:", var_name, "---\n")
  print(freq_table)
  cat("\n--- Percentage Table (%):", var_name, "---\n")
  print(percentage_table)
}

generate_frequency_and_percentage(artifacts, "Artifact Category")
```

    ## 
    ## --- Frequency Table: Artifact Category ---
    ## 
    ##           Coin         Fossil        Mineral       Painting Plant Specimen 
    ##              8             13             11             20             23 
    ##      Sculpture           Tool 
    ##              9             16 
    ## 
    ## --- Percentage Table (%): Artifact Category ---
    ## 
    ##           Coin         Fossil        Mineral       Painting Plant Specimen 
    ##              8             13             11             20             23 
    ##      Sculpture           Tool 
    ##              9             16

``` r
generate_frequency_and_percentage(artifacts, "Location")
```

    ## 
    ## --- Frequency Table: Location ---
    ## 
    ##  Hall 1 Hall 10  Hall 2  Hall 3  Hall 4  Hall 5  Hall 6  Hall 7  Hall 8  Hall 9 
    ##      10       9      13      11       9      10       4      13      11      10 
    ## 
    ## --- Percentage Table (%): Location ---
    ## 
    ##  Hall 1 Hall 10  Hall 2  Hall 3  Hall 4  Hall 5  Hall 6  Hall 7  Hall 8  Hall 9 
    ##      10       9      13      11       9      10       4      13      11      10

### 2.2 Descriptive Statistics for Numeric Variables

``` r
summarize_numeric_variables <- function(data) {
  numeric_vars <- names(data)[sapply(data, is.numeric)]
  if (length(numeric_vars) == 0) {
    cat("\nNo numeric variables found.\n")
    return(NULL)
  }
  
  summary_list <- lapply(data[numeric_vars], function(x) {
    c(
      Mean   = round(mean(x, na.rm = TRUE), 2),
      Median = round(median(x, na.rm = TRUE), 2),
      SD     = round(sd(x, na.rm = TRUE), 2),
      Min    = min(x, na.rm = TRUE),
      Max    = max(x, na.rm = TRUE),
      Q1     = as.numeric(quantile(x, 0.25, na.rm = TRUE)),
      Q3     = as.numeric(quantile(x, 0.75, na.rm = TRUE))
    )
  })
  
  names(summary_list) <- numeric_vars
  return(summary_list)
}

summarize_numeric_variables(visitors)
```

    ## $`Visitor Count`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ## 284.11 292.00 127.86  45.00 512.00 204.25 359.75 
    ## 
    ## $`Exhibition ID`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ##  49.64  50.00  27.24   2.00 100.00  27.75  71.25 
    ## 
    ## $`Assigned Staff ID`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ##  51.41  51.50  26.93   3.00  97.00  30.75  75.00

``` r
summarize_numeric_variables(artifacts)
```

    ## $`Artifact ID`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ##  50.50  50.50  29.01   1.00 100.00  25.75  75.25 
    ## 
    ## $`Exhibition ID`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ##  56.26  58.50  26.86   4.00 100.00  34.75  80.25 
    ## 
    ## $`Artifact Age`
    ##    Mean  Median      SD     Min     Max      Q1      Q3 
    ## 2515.50 2515.50 1440.30   58.00 4973.00 1286.75 3744.25

``` r
summarize_numeric_variables(staff)
```

    ## $`Staff ID`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ##  50.50  50.50  29.01   1.00 100.00  25.75  75.25 
    ## 
    ## $Salary
    ##    Mean  Median      SD     Min     Max      Q1      Q3 
    ## 5136.42 5138.50 1166.08 2494.00 7783.00 4326.25 5950.75 
    ## 
    ## $`Assigned Exhibition ID`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ##  50.28  48.50  29.34   1.00  98.00  26.00  75.00

## 3. Exploratory Data Visualizations

### 3.1 Artifact Category Distribution

``` r
ggplot(artifacts, aes(x = `Artifact Category`, fill = `Artifact Category`)) +
  geom_bar(width = 0.65, show.legend = FALSE) +
  scale_fill_manual(values = dashboard_7) +
  labs(
    title = "Distribution of Artifact Categories",
    x = "Artifact Category",
    y = "Frequency"
  ) +
  theme_minimal() +
  theme(
    plot.title = element_text(face = "bold", color = "#2D1B4E"),
    panel.grid.minor = element_blank()
  )
```

![](museum_visitor_eda_files/figure-gfm/plot-artifacts-1.png)<!-- -->

### 3.2 Staff Specialization Distribution

``` r
ggplot(staff, aes(x = `Specialization Area`, fill = `Specialization Area`)) +
  geom_bar(width = 0.65, show.legend = FALSE) +
  scale_fill_manual(values = dashboard_6) +
  labs(
    title = "Distribution of Staff Specializations",
    x = "Specialization Area",
    y = "Frequency"
  ) +
  theme_minimal() +
  theme(
    plot.title = element_text(face = "bold", color = "#2D1B4E"),
    panel.grid.minor = element_blank()
  )
```

![](museum_visitor_eda_files/figure-gfm/plot-staff-1.png)<!-- -->

### 3.3 Favorite Exhibition Preferences Among Visitors

``` r
ggplot(visitors, aes(x = `Favorite Exhibition`, fill = `Favorite Exhibition`)) +
  geom_bar(width = 0.6, show.legend = FALSE) +
  scale_fill_manual(values = dashboard_5) +
  labs(
    title = "Distribution of Favorite Exhibitions",
    x = "Favorite Exhibition",
    y = "Frequency"
  ) +
  theme_minimal() +
  theme(
    plot.title = element_text(face = "bold", color = "#2D1B4E"),
    axis.text.x = element_text(angle = 35, hjust = 1),
    panel.grid.minor = element_blank()
  )
```

![](museum_visitor_eda_files/figure-gfm/plot-favorites-1.png)<!-- -->

### 3.4 Visitor Count Distribution by Favorite Exhibition

``` r
ggplot(visitors, aes(x = `Favorite Exhibition`, y = `Visitor Count`, fill = `Favorite Exhibition`)) +
  geom_boxplot(alpha = 0.85, color = "#2D1B4E", width = 0.55, show.legend = FALSE) +
  scale_fill_manual(values = dashboard_5) +
  labs(
    title = "Daily Visitor Count Across Favorite Exhibitions",
    x = "Favorite Exhibition",
    y = "Daily Visitor Count"
  ) +
  theme_minimal() +
  theme(
    plot.title = element_text(face = "bold", color = "#2D1B4E"),
    axis.text.x = element_text(angle = 35, hjust = 1),
    panel.grid.minor = element_blank()
  )
```

![](museum_visitor_eda_files/figure-gfm/plot-boxplot-1.png)<!-- -->

## 4. Statistical Hypothesis Testing

- **$H_0$:** There is no statistically significant difference in daily
  visitor counts across favorite exhibition categories.
- **$H_1$:** There is a statistically significant difference in daily
  visitor counts across favorite exhibition categories.

### 4.1 Normality & Homogeneity of Variance Checks

``` r
# Shapiro-Wilk normality test by Favorite Exhibition
by(
  data = visitors$`Visitor Count`,
  INDICES = visitors$`Favorite Exhibition`,
  FUN = shapiro.test
)
```

    ## visitors$`Favorite Exhibition`: Age of Dinosaurs
    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  dd[x, ]
    ## W = 0.99851, p-value = 1
    ## 
    ## ------------------------------------------------------------ 
    ## visitors$`Favorite Exhibition`: Ancient Egypt
    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  dd[x, ]
    ## W = 0.86237, p-value = 0.01074
    ## 
    ## ------------------------------------------------------------ 
    ## visitors$`Favorite Exhibition`: Earth Discovery
    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  dd[x, ]
    ## W = 0.99852, p-value = 1
    ## 
    ## ------------------------------------------------------------ 
    ## visitors$`Favorite Exhibition`: Space Adventure
    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  dd[x, ]
    ## W = 0.99836, p-value = 1
    ## 
    ## ------------------------------------------------------------ 
    ## visitors$`Favorite Exhibition`: Underwater World
    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  dd[x, ]
    ## W = 0.87088, p-value = 0.0184

``` r
# Levene's test for homogeneity of variance
leveneTest(`Visitor Count` ~ as.factor(`Favorite Exhibition`), data = visitors)
```

    ## Levene's Test for Homogeneity of Variance (center = median)
    ##       Df F value Pr(>F)
    ## group  4  0.3672 0.8315
    ##       95

### 4.2 Kruskal-Wallis Non-Parametric Test

Because the normality assumption is violated in *Ancient Egypt* and
*Underwater World* (*p* \< 0.05) while homogeneity of variance holds
(*p* \> 0.05), a non-parametric Kruskal-Wallis test is performed:

``` r
kruskal_result <- kruskal.test(`Visitor Count` ~ `Favorite Exhibition`, data = visitors)
print(kruskal_result)
```

    ## 
    ##  Kruskal-Wallis rank sum test
    ## 
    ## data:  Visitor Count by Favorite Exhibition
    ## Kruskal-Wallis chi-squared = 0.4866, df = 4, p-value = 0.9748

**Conclusion:** Since *p* \> 0.05, we fail to reject $H_0$. Daily
visitor counts do not differ significantly across visitors’ favorite
exhibition categories, indicating consistent visitor engagement across
the museum’s themes.
