# Stockholm Short-Term Rental Marketplace: Spatial Pricing Drivers & Host Strategy Analysis

**Motivation:** Inspired by a simple question while booking stays in Stockholm—seeing many apartments run by commercial operators alongside individual hosts, I wanted to test with real data whether a **Superhost** badge truly commands a higher nightly rate and whether commercial operators actually deliver better guest value.

**Dataset & Time Scope:** Multi-table analysis of the **Inside Airbnb Stockholm snapshot (`25 September, 2026`)**, combining:
* **Listings (`listings.csv.gz`):** 4,574 active and inactive listings as of `2026-09-26`.
* **Forward Calendar (`calendar.csv.gz`):** 1.67M daily availability records covering the 365-day forward window (`2026-09-26` to `2027-09-26`).
* **Historical Reviews (`reviews.csv.gz`):** 163.5K guest reviews spanning `2011-07-30` to `2026-09-26` (using trailing 12-month counts for listing activity and full calendar years **2023–2025** for unbiased demand seasonality).

---

## Executive Summary & Key Findings

1. **The "Suburban Villa" Simpson's Paradox:** At first glance, outer districts like Farsta (median **2,181 SEK**, 8.6 km from T-Centralen) and Bromma (**2,079 SEK**, 6.4 km) appear pricier than inner-core Östermalm (**1,960 SEK**) and Norrmalm (**1,859 SEK**). Controlling for property size resolves the paradox: outer entire homes (6–10 km) average **2.54 bedrooms** (4.80 guests) vs. **1.48 bedrooms** (3.67 guests) within 2 km. Holding size and property type constant, nightly price decays by **−7.0% per km** from T-Centralen (**−4.9%** within-district).
2. **Commercial Hosts Play a High-Turnover Volume Game:** Commercial operators (5+ listings; 59 hosts controlling **19.2%** of active supply) sit closer to the city center (median 2.08 km vs. 4.61 km for individuals) yet price **27% lower** (1,454 SEK vs. 1,992 SEK). Even after controlling for location, size, and amenities, commercial hosts discount by **−7.5%** (**−10.1%** within-district) to capture **4.7x higher annual booking velocity** (median 14 reviews/yr vs. 3 for individuals).
3. **Isolating the True Superhost & Amenity Premiums (OLS Log-Linear Model, Adj. $R^2 = 0.70$):**
   * **Superhost badge:** Delivers a statistically significant **+7.1%** trust premium (**+5.9%** with district fixed effects, $p < 0.001$).
   * **High-value features:** Dishwasher (**+17.5%**, proxy for modern renovation), Free Parking (**+14.7%** / **+19.5%** within-district), and Sauna (**+9.4%**) drive significant premiums, whereas self check-in, dedicated workspace, and room-darkening shades show no statistically significant price lift.
4. **The Commercial "Value" Gap & Revenue Upside:** Across 1,951 listings with $\ge 5$ reviews, commercial hosts score lower than individual hosts on all 6 service dimensions—led by **Value (−0.18)**, **Communication (−0.14)**, and **Accuracy (−0.13)**. Using the district fixed-effects model as a pricing benchmark, **197 active, top-rated listings ($\ge 4.8$ stars)**—predominantly individual hosts—are priced **>20% below market fair value**, leaving a median **+479 SEK/night** revenue opportunity on the table.

---

## Data Pipeline & Methodology

* **Data Auditing & Cleaning Funnel:**
  * Started with **4,574** raw listings; standardized currency labels from `$` to **SEK**.
  * Excluded **1,617** inactive listings with missing prices (**92.1%** had `availability_365 == 0`), leaving **2,957** active listings.
  * Filtered to core residential formats (`Entire home/apt` and `Private room`, dropping 20 shared/hotel rooms) and trimmed the top 1% extreme price outliers (`>8,652 SEK`, 30 listings), yielding **2,907** clean listings (**2,905** complete cases for regression).
* **Feature Engineering (`pandas`, `numpy`, `json`):**
  * Computed Haversine distance (km) from each listing to **Stockholm Central Station (T-Centralen: 59.3302°N, 18.0586°E)**.
  * Parsed nested JSON `amenities` arrays to extract high-variance binary indicators (avoiding substring collisions such as `dishwasher` vs. `washer`).
  * Joined `reviews.csv.gz` and `calendar.csv.gz` on `listing_id` to construct trailing 12-month booking activity and chronological forward availability curves (`Oct 2026 – Sep 2027`).
* **Econometric Modeling (`statsmodels`):**
  * Estimated log-linear OLS models ($\log(\text{Price}_{\text{SEK}})$) with **HC3 heteroskedasticity-robust standard errors**, comparing a baseline spatial specification (Adj. $R^2 = 0.683$) against a **district fixed-effects specification** (Adj. $R^2 = 0.698$). Exact percentage effects are derived via $(e^{\hat{\beta}} - 1) \times 100\%$.

---

## Visual Walkthrough

### 1. Spatial Pricing & Distance Decay
![District Median Price](assets/01_district_median_price.png)
![Distance Decay by Room Type](assets/02_distance_decay_by_room_type.png)

### 2. Econometric Pricing Drivers (HC3 Robust OLS)
![Pricing Drivers Forest Plot](assets/03_pricing_drivers_forest_plot.png)

### 3. Seasonality & Multi-Table Supply-Demand Dynamics
![Seasonality Demand and Supply](assets/04_seasonality_demand_supply.png)

### 4. Guest Experience Gap & Underpriced Inventory Opportunity
![Quality Gap and Pricing Opportunity](assets/05_quality_gap_and_pricing_opportunity.png)

---

## Strategic Recommendations

* **For Individual Hosts (Dynamic & Benchmark Pricing):** Re-price under-monetized high-rated properties using neighborhood- and size-adjusted benchmarks, and introduce seasonal tiering ahead of Stockholm's **May–August demand surge** (which drives **34.4%** of annual stays at **2.5x** January trough volume).
* **For Commercial Operators (Closing the Expectation Gap):** Audit listing descriptions and automated check-in/messaging workflows to close the **−0.13 Accuracy** and **−0.14 Communication** gaps; improving guest experience toward Superhost standards unlocks an estimated **+6% to +7%** rate premium without sacrificing occupancy.

---

## Repository Structure

```text
├── notebooks/
│   └── stockholm_airbnb_pricing_analysis.ipynb   # Full Python data audit, feature engineering, OLS & plots
├── assets/
│   ├── 01_district_median_price.png
│   ├── 02_distance_decay_by_room_type.png
│   ├── 03_pricing_drivers_forest_plot.png
│   ├── 04_seasonality_demand_supply.png
│   └── 05_quality_gap_and_pricing_opportunity.png
└── README.md

Data Source: Inside Airbnb – Stockholm (25 September, 2026 snapshot: listings.csv.gz, calendar.csv.gz, reviews.csv.gz). 
