# Hotel Booking Cancellation Analysis

## 1. Project Overview

This project analyzes hotel booking data to understand booking patterns, cancellation behavior, customer characteristics, and factors associated with hotel booking cancellations.

The project is developed as part of the MCA Semester I Capstone Project for **Data Analysis with Power BI & KNIME (SECSE001)**.

The project uses:

- **Power BI** for data preparation, data modeling, DAX measures, dashboards, trends, and business insights.
- **KNIME Analytics Platform** for data cleaning, exploratory data analysis, correlation analysis, Decision Tree classification, K-Means clustering, and output generation.

---

## 2. Business Problem

Hotel booking cancellations can affect room availability, revenue planning, staffing, and overall hotel operations.

The objective of this project is to analyze historical hotel booking data and identify patterns related to cancellations so that hotels can make better operational and business decisions.

---

## 3. Objectives

The main objectives of the project are:

1. Clean and prepare the hotel booking dataset.
2. Analyze hotel booking and cancellation patterns.
3. Calculate important booking and cancellation KPIs.
4. Build interactive Power BI dashboards.
5. Perform exploratory data analysis using KNIME.
6. Identify relationships between numerical booking variables using correlation analysis.
7. Build a Decision Tree model to predict booking cancellations.
8. Evaluate the classification model using a confusion matrix and performance measures.
9. Apply K-Means clustering to segment hotel bookings.
10. Generate business insights and recommendations.

---

## 4. Dataset

### Dataset Name

`hotel_bookings (1).csv`

### Dataset Description

The dataset contains hotel booking records with information about:

- Hotel type
- Booking status
- Lead time
- Arrival date
- Length of stay
- Number of guests
- Market segment
- Customer type
- Previous cancellations
- Booking changes
- Average Daily Rate (ADR)
- Special requests
- Reservation status

The dataset contains approximately **119,390 rows and 32 columns** before data preparation.

---

## 5. Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Data analysis, DAX, dashboards and visualization |
| Power Query | Data transformation and preparation |
| KNIME Analytics Platform | Data cleaning, EDA, machine learning and clustering |
| CSV | Input and output data format |

---

## 6. Project Structure

The project folder is organized as follows:

```text
Hotel_Booking_Capstone/
│
├── Raw_Data/
│   └── hotel_bookings (1).csv
│
├── PowerBI/
│   └── Hotel_Booking_Capstone.pbix
│
├── KNIME/
│   └── Hotel_Booking_Capstone.knwf
│
├── Outputs/
│   ├── Cleaned_Data.csv
│   ├── Predictions.csv
│   └── Clusters.csv
│
├── Report/
│   └── Hotel_Booking_Capstone_Report.pdf
│
└── README.md
```

---

## 7. Power BI Implementation

The dataset was imported into Power BI and prepared using Power Query.

The Power BI analysis includes:

- Data quality checking
- Data type verification
- Data transformation
- Data modeling
- DAX measures
- KPI cards
- Hotel-wise cancellation analysis
- Cancellation trends
- Market segment analysis
- Customer type analysis
- Interactive hotel filter

### DAX Measures

#### Total Bookings

```DAX
Total Bookings =
COUNTROWS('hotel_bookings (1)')
```

#### Cancellation Rate

```DAX
Cancellation Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS('hotel_bookings (1)'),
        'hotel_bookings (1)'[is_canceled] = 1
    ),
    COUNTROWS('hotel_bookings (1)'),
    0
)
```

#### Cancelled Bookings

```DAX
Cancelled Bookings =
CALCULATE(
    COUNTROWS('hotel_bookings (1)'),
    'hotel_bookings (1)'[is_canceled] = 1
)
```

#### Average ADR

```DAX
Average ADR =
AVERAGE('hotel_bookings (1)'[adr])
```

---

## 8. Power BI Report Pages

The Power BI report contains the following analysis pages:

### Page 1 – Hotel Booking Overview

This page provides an overall view of hotel booking performance using KPI cards and hotel-wise/month-wise cancellation analysis.

### Page 2 – Cancellation Analysis

This page focuses on booking cancellation behavior using:

- Hotel-wise cancellation analysis
- Booking status distribution
- Cancellation trend over time
- Overall cancellation rate

### Page 3 – Insights & Trends

This page analyzes cancellation patterns by:

- Year
- Market segment
- Customer type

---

## 9. KNIME Workflow

The KNIME workflow performs data preparation, exploratory analysis, predictive modeling, clustering, and output generation.

### Main Workflow Steps

```text
CSV Reader
    ↓
Missing Value
    ↓
Column Filter
    ├──→ Cleaned_Data.csv
    ├──→ Linear Correlation
    ├──→ GroupBy / EDA
    └──→ Number to String
              ↓
        Partitioning
          ↙       ↘
Decision Tree   Test Data
   Learner         ↓
      ↓      Decision Tree Predictor
      └─────────────┬──────────────
                    ↓
                  Scorer
                    ↓
             Predictions.csv
```

The Column Filter branch is also used for:

```text
Column Filter
     ↓
   K-Means
     ↓
 Clusters.csv
```

---

## 10. Data Preparation in KNIME

The following KNIME nodes were used for data preparation:

### CSV Reader

Loads the original hotel booking CSV dataset.

### Missing Value

Handles missing values in the dataset.

### Column Filter

Removes unnecessary columns for the modeling workflow and avoids target leakage by excluding reservation status fields from the predictive modeling branch.

### Number to String

Converts the `is_canceled` target column to String format for Decision Tree classification.

### Partitioning

Splits the dataset into training and testing data using an 80:20 ratio.

---

## 11. Exploratory Data Analysis

KNIME was used for exploratory data analysis.

The EDA workflow includes:

- Hotel-wise booking aggregation
- Hotel-wise booking visualization
- Correlation analysis
- GroupBy analysis
- Bar chart visualization

The Linear Correlation node was used to analyze relationships among selected numerical variables such as lead time, length of stay, guest counts, ADR, previous cancellations, booking changes, waiting-list days, and special requests.

---

## 12. Decision Tree Classification

A Decision Tree model was developed to predict whether a hotel booking would be cancelled.

### Target Variable

`is_canceled`

### Data Split

- Training data: 80%
- Testing data: 20%

### Model Evaluation

The Decision Tree model was evaluated using the KNIME **Scorer** node.

The evaluation included:

- Confusion Matrix
- Accuracy
- Precision
- Recall
- Cohen's Kappa

The model achieved approximately **83.1% accuracy** on the test data.

The confusion matrix and detailed performance statistics are included in the project report.

---

## 13. K-Means Clustering

K-Means clustering was applied to the numerical booking attributes.

### Number of Clusters

**3 clusters**

The clustering output was exported as:

```text
Clusters.csv
```

The resulting clusters can be analyzed to identify different booking patterns and customer/booking segments.

---

## 14. Output Files

The KNIME workflow generates the following files:

### Cleaned_Data.csv

Contains the cleaned and filtered dataset used for further analysis.

### Predictions.csv

Contains Decision Tree predictions for the test dataset.

### Clusters.csv

Contains the K-Means cluster assignments.

---

## 15. Key Business Questions

The project focuses on answering the following business questions:

1. What proportion of hotel bookings are cancelled?
2. Which hotel types, market segments, and customer types show higher cancellation patterns?
3. Which booking characteristics are associated with cancellation behavior?

The detailed answers and numerical evidence are provided in the final project report.

---

## 16. Business Recommendations

Based on the analysis, hotels can consider the following actions:

1. Monitor booking segments and customer groups with higher cancellation rates.
2. Use cancellation prediction models to identify bookings that may require additional attention.
3. Improve reservation policies for high-risk bookings.
4. Analyze lead time and previous cancellation behavior when designing booking strategies.
5. Use dashboard-based monitoring for continuous cancellation analysis.

---

## 17. How to Reproduce the Project

### Power BI

1. Open the `.pbix` file in Microsoft Power BI Desktop.
2. Verify the dataset source.
3. Refresh the data if required.
4. Navigate through the report pages to view the analysis.

### KNIME

1. Open KNIME Analytics Platform.
2. Open the `Hotel_Booking_Capstone` workflow.
3. Reset the workflow.
4. Execute all nodes.
5. Verify that the workflow executes without errors.
6. Check the generated output files in the `Outputs` folder.

---

## 18. Project Deliverables

The final submission should contain:

- `Hotel_Booking_Capstone.pbix`
- `Hotel_Booking_Capstone.knwf`
- `Cleaned_Data.csv`
- `Predictions.csv`
- `Clusters.csv`
- `Hotel_Booking_Capstone_Report.pdf`
- `README.md`
- Original dataset or source link

---

## 19. Conclusion

This project demonstrates the use of Power BI and KNIME for end-to-end hotel booking cancellation analysis.

Power BI provides interactive dashboards and business-focused visual analysis, while KNIME provides data preparation, exploratory analysis, predictive modeling, and clustering capabilities.

Together, these tools provide a comprehensive analytical workflow for understanding hotel booking cancellations and supporting data-driven business decisions.
