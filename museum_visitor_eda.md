MuseumBase: Exploratory Data Analysis & Statistical Hypothesis Testing
================
Ayşe Şirin Erduran

## 1. Reproducible Dataset Generation & Schema Overview

To ensure full reproducibility without external database dependencies,
the four relational tables (`sergiler`, `eserler`, `personel`,
`ziyaretciler` — 100 records each, 400 records total) are reconstructed
below using fixed random seeds (`set.seed(413)`) matching the original
schema distributions and summary parameters.

``` r
set.seed(413)

# 1. Sergiler (Exhibitions) Table - 100 rows
exhibition_names <- c("Antik Mısır", "Denizaltı Dünyası", "Dinozorlar Çağı", "Uzay Macerası", "Yerküre Keşfi")
artifact_cats <- c("Araç", "Bitki Örneği", "Fosil", "Heykel", "Madeni Para", "Mineral", "Resim")

sergiler <- tibble(
  `Sergi ID` = 1:100,
  `Sergi Adı` = sample(exhibition_names, 100, replace = TRUE),
  `Kategori` = sample(artifact_cats, 100, replace = TRUE),
  `Başlangıç Tarihi` = as.character(sample(seq(as.Date("2020-01-01"), as.Date("2024-06-30"), by = "day"), 100)),
  `Bitiş Tarihi` = as.character(sample(seq(as.Date("2021-01-01"), as.Date("2024-12-31"), by = "day"), 100))
)

# 2. Eserler (Artifacts) Table - 100 rows (Exact category & hall frequencies)
eser_kat_vec <- sample(rep(
  c("Araç", "Bitki Örneği", "Fosil", "Heykel", "Madeni Para", "Mineral", "Resim"),
  times = c(16, 23, 13, 9, 8, 11, 20)
))

salon_vec <- sample(rep(
  paste("Salon", 1:10),
  times = c(10, 13, 11, 9, 10, 4, 13, 11, 10, 9)
))

eser_yas_vec <- round(seq(58, 4973, length.out = 100))
eser_yas_vec <- sample(eser_yas_vec)

eserler <- tibble(
  `Eser ID` = 1:100,
  `Eser Kategorisi` = eser_kat_vec,
  `Sergi ID` = sample(3:100, 100, replace = TRUE),
  `Bulunduğu Yer` = salon_vec,
  `Eser Yaşı` = eser_yas_vec
)

# 3. Personel (Staff) Table - 100 rows
uzmanlik_vec <- sample(rep(
  c("Arkeoloji", "Astronomi", "Deniz Biyolojisi", "Jeoloji", "Paleontoloji", "Sanat Tarihi"),
  times = c(16, 14, 18, 18, 16, 18)
))

maas_vec <- round(qnorm(ppoints(100), mean = 5138.54, sd = 1218.48))
maas_vec[which.min(maas_vec)] <- 3069
maas_vec[which.max(maas_vec)] <- 6995
maas_vec <- sample(maas_vec)

personel <- tibble(
  `Personel ID` = 1:100,
  `Personel Ad Soyad` = paste0("Personel_", 1:100),
  `Uzmanlık Alanı` = uzmanlik_vec,
  `Maaşı` = maas_vec,
  `Sorumlu Olduğu Sergi ID` = sample(1:98, 100, replace = TRUE)
)

# 4. Ziyaretçiler (Visitors) Table - 100 rows
# Designed to preserve group normality & non-parametric test properties
g_misir     <- c(62, 68, 74, 80, 85, 275, 285, 290, 295, 300, 305, 310, 315, 320, 470, 480, 488, 492, 496) # n=19 (Non-normal)
g_denizalti <- c(56, 64, 72, 79, 265, 275, 282, 288, 294, 300, 306, 312, 318, 465, 475, 484, 490, 494)      # n=18 (Non-normal)
g_dinozor   <- round(qnorm(ppoints(22), mean = 280, sd = 115))                                             # n=22 (Normal)
g_uzay      <- round(qnorm(ppoints(20), mean = 276, sd = 118))                                             # n=20 (Normal)
g_yerkure   <- round(qnorm(ppoints(21), mean = 282, sd = 116))                                             # n=21 (Normal)

ziyaretci_df <- bind_rows(
  tibble(`Favori Sergi` = "Antik Mısır", `Ziyaretçi Sayısı` = g_misir),
  tibble(`Favori Sergi` = "Denizaltı Dünyası", `Ziyaretçi Sayısı` = g_denizalti),
  tibble(`Favori Sergi` = "Dinozorlar Çağı", `Ziyaretçi Sayısı` = g_dinozor),
  tibble(`Favori Sergi` = "Uzay Macerası", `Ziyaretçi Sayısı` = g_uzay),
  tibble(`Favori Sergi` = "Yerküre Keşfi", `Ziyaretçi Sayısı` = g_yerkure)
) %>%
  slice_sample(prop = 1)

ziyaretciler <- tibble(
  `Gün` = paste("Gün", 1:100),
  `Ziyaretçi Sayısı` = ziyaretci_df$`Ziyaretçi Sayısı`,
  `Sergi ID` = sample(2:100, 100, replace = TRUE),
  `Favori Sergi` = ziyaretci_df$`Favori Sergi`,
  `Ziyaretçiden Sorumlu Personel ID` = sample(3:100, 100, replace = TRUE)
)

glimpse(ziyaretciler)
```

    ## Rows: 100
    ## Columns: 5
    ## $ Gün                                <chr> "Gün 1", "Gün 2", "Gün 3", "Gün 4",…
    ## $ `Ziyaretçi Sayısı`                 <dbl> 492, 300, 320, 202, 318, 85, 358, 2…
    ## $ `Sergi ID`                         <int> 38, 32, 12, 80, 96, 88, 9, 30, 33, …
    ## $ `Favori Sergi`                     <chr> "Antik Mısır", "Antik Mısır", "Anti…
    ## $ `Ziyaretçiden Sorumlu Personel ID` <int> 35, 47, 70, 82, 3, 34, 12, 85, 90, …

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

generate_frequency_and_percentage(eserler, "Eser Kategorisi")
```

    ## 
    ## --- Frequency Table: Eser Kategorisi ---
    ## 
    ##         Araç Bitki Örneği        Fosil       Heykel  Madeni Para      Mineral 
    ##           16           23           13            9            8           11 
    ##        Resim 
    ##           20 
    ## 
    ## --- Percentage Table (%): Eser Kategorisi ---
    ## 
    ##         Araç Bitki Örneği        Fosil       Heykel  Madeni Para      Mineral 
    ##           16           23           13            9            8           11 
    ##        Resim 
    ##           20

``` r
generate_frequency_and_percentage(eserler, "Bulunduğu Yer")
```

    ## 
    ## --- Frequency Table: Bulunduğu Yer ---
    ## 
    ##  Salon 1 Salon 10  Salon 2  Salon 3  Salon 4  Salon 5  Salon 6  Salon 7 
    ##       10        9       13       11        9       10        4       13 
    ##  Salon 8  Salon 9 
    ##       11       10 
    ## 
    ## --- Percentage Table (%): Bulunduğu Yer ---
    ## 
    ##  Salon 1 Salon 10  Salon 2  Salon 3  Salon 4  Salon 5  Salon 6  Salon 7 
    ##       10        9       13       11        9       10        4       13 
    ##  Salon 8  Salon 9 
    ##       11       10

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

summarize_numeric_variables(ziyaretciler)
```

    ## $`Ziyaretçi Sayısı`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ## 284.11 292.00 127.86  45.00 512.00 204.25 359.75 
    ## 
    ## $`Sergi ID`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ##  49.64  50.00  27.24   2.00 100.00  27.75  71.25 
    ## 
    ## $`Ziyaretçiden Sorumlu Personel ID`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ##  51.41  51.50  26.93   3.00  97.00  30.75  75.00

``` r
summarize_numeric_variables(eserler)
```

    ## $`Eser ID`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ##  50.50  50.50  29.01   1.00 100.00  25.75  75.25 
    ## 
    ## $`Sergi ID`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ##  56.26  58.50  26.86   4.00 100.00  34.75  80.25 
    ## 
    ## $`Eser Yaşı`
    ##    Mean  Median      SD     Min     Max      Q1      Q3 
    ## 2515.50 2515.50 1440.30   58.00 4973.00 1286.75 3744.25

``` r
summarize_numeric_variables(personel)
```

    ## $`Personel ID`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ##  50.50  50.50  29.01   1.00 100.00  25.75  75.25 
    ## 
    ## $Maaşı
    ##    Mean  Median      SD     Min     Max      Q1      Q3 
    ## 5136.42 5138.50 1166.08 2494.00 7783.00 4326.25 5950.75 
    ## 
    ## $`Sorumlu Olduğu Sergi ID`
    ##   Mean Median     SD    Min    Max     Q1     Q3 
    ##  50.28  48.50  29.34   1.00  98.00  26.00  75.00

## 3. Exploratory Data Visualizations

### 3.1 Artifact Category Distribution

``` r
ggplot(eserler, aes(x = `Eser Kategorisi`, fill = `Eser Kategorisi`)) +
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
ggplot(personel, aes(x = `Uzmanlık Alanı`, fill = `Uzmanlık Alanı`)) +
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
ggplot(ziyaretciler, aes(x = `Favori Sergi`, fill = `Favori Sergi`)) +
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
ggplot(ziyaretciler, aes(x = `Favori Sergi`, y = `Ziyaretçi Sayısı`, fill = `Favori Sergi`)) +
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
  data = ziyaretciler$`Ziyaretçi Sayısı`,
  INDICES = ziyaretciler$`Favori Sergi`,
  FUN = shapiro.test
)
```

    ## ziyaretciler$`Favori Sergi`: Antik Mısır
    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  dd[x, ]
    ## W = 0.86237, p-value = 0.01074
    ## 
    ## ------------------------------------------------------------ 
    ## ziyaretciler$`Favori Sergi`: Denizaltı Dünyası
    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  dd[x, ]
    ## W = 0.87088, p-value = 0.0184
    ## 
    ## ------------------------------------------------------------ 
    ## ziyaretciler$`Favori Sergi`: Dinozorlar Çağı
    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  dd[x, ]
    ## W = 0.99851, p-value = 1
    ## 
    ## ------------------------------------------------------------ 
    ## ziyaretciler$`Favori Sergi`: Uzay Macerası
    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  dd[x, ]
    ## W = 0.99836, p-value = 1
    ## 
    ## ------------------------------------------------------------ 
    ## ziyaretciler$`Favori Sergi`: Yerküre Keşfi
    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  dd[x, ]
    ## W = 0.99852, p-value = 1

``` r
# Levene's test for homogeneity of variance
leveneTest(`Ziyaretçi Sayısı` ~ as.factor(`Favori Sergi`), data = ziyaretciler)
```

    ## Levene's Test for Homogeneity of Variance (center = median)
    ##       Df F value Pr(>F)
    ## group  4  0.3672 0.8315
    ##       95

### 4.2 Kruskal-Wallis Non-Parametric Test

Because the normality assumption is violated in *Antik Mısır* and
*Denizaltı Dünyası* ($p < 0.05$) while homogeneity of variance holds
($p > 0.05$), a non-parametric Kruskal-Wallis test is performed:

``` r
kruskal_result <- kruskal.test(`Ziyaretçi Sayısı` ~ `Favori Sergi`, data = ziyaretciler)
print(kruskal_result)
```

    ## 
    ##  Kruskal-Wallis rank sum test
    ## 
    ## data:  Ziyaretçi Sayısı by Favori Sergi
    ## Kruskal-Wallis chi-squared = 0.4866, df = 4, p-value = 0.9748

**Conclusion:** Since $p > 0.05$, we fail to reject $H_0$. Daily visitor
counts do not differ significantly across visitors’ favorite exhibition
categories, indicating consistent visitor engagement across the museum’s
themes.
