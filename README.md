# Hotel Booking Cancellation Prediction

## CS3072 – Data Science Using Python
Fall 2026

## Group Members
- Nourah Alomar
- Soumaya Ishaq

## Project Overview

This project investigates whether machine learning can
predict hotel booking cancellations using reservation
and customer characteristics.

The analysis compares Logistic Regression and Random
Forest against a Dummy Classifier baseline.

## Research Question

Can machine learning predict whether a hotel booking
will be canceled using reservation and customer
characteristics?

## Dataset

The dataset contains 119,390 reservations from two
hotels in Portugal between July 2015 and August 2017.

- H1.csv: Resort Hotel (40,060 reservations)
- H2.csv: City Hotel (79,330 reservations)

After data cleaning, 119,208 reservations remained.

## Dataset Source

António, N., de Almeida, A., & Nunes, L. (2019).
Hotel booking demand datasets. Data in Brief, 22, 41–49.

https://doi.org/10.1016/j.dib.2018.11.126

## Repository Structure

- data/H1.csv – Resort Hotel dataset
- data/H2.csv – City Hotel dataset
- Hotel_Booking_Cancellation_Prediction.ipynb – Complete analysis and final report
- README.md – Project documentation and variable codebook

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Methodology

1. Data collection and integration
2. Data exploration and cleaning
3. Exploratory data analysis
4. Feature engineering
5. Data preprocessing and encoding
6. Model training
7. Model evaluation and comparison
8. Feature importance and additional validation

## Variable Codebook

| Variable | Description | Type |
|---|---|---|
| IsCanceled | 0 = Not canceled, 1 = Canceled | Binary |
| Hotel | City Hotel or Resort Hotel | Categorical |
| LeadTime | Days between booking and arrival | Numerical |
| ArrivalDateMonth | Scheduled arrival month | Categorical |
| Meal | Selected meal package | Categorical |
| MarketSegment | Booking market segment | Categorical |
| DistributionChannel | Booking distribution channel | Categorical |
| IsRepeatedGuest | 0 = New guest, 1 = Repeated guest | Binary |
| PreviousCancellations | Number of previous cancellations | Numerical |
| PreviousBookingsNotCanceled | Previous non-canceled bookings | Numerical |
| ReservedRoomType | Originally reserved room category | Categorical |
| CustomerType | Customer booking category | Categorical |
| Adults | Number of adults | Numerical |
| Children | Number of children | Numerical |
| Babies | Number of babies | Numerical |
| StaysInWeekendNights | Number of weekend nights | Numerical |
| StaysInWeekNights | Number of weekday nights | Numerical |
| TotalGuests | Total number of guests | Numerical |
| TotalNights | Total number of nights | Numerical |
| ADR | Average daily rate in euros | Numerical |
| BookingValue | Estimated total booking value in euros | Numerical |
| DepositType | Type of booking deposit | Categorical |
| RequiredCarParkingSpaces | Requested parking spaces | Numerical |
| TotalOfSpecialRequests | Number of special requests | Numerical |

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---|---|---|---|
| Dummy Classifier | 62.92% | 0% | 0% | 0% |
| Logistic Regression | 77.85% | 75.86% | 59.07% | 66.42% |
| Random Forest | 83.51% | 80.72% | 72.96% | 76.64% |

## Key Findings

- Approximately 37.08% of bookings were canceled.
- City Hotel had a higher cancellation rate than Resort Hotel.
- Lead time was the most influential predictor.
- Random Forest achieved the highest overall performance.
- Random Forest accuracy decreased to 76.74% on previously
  unseen booking patterns.

## How to Run the Project

1. Open the notebook in Google Colab.
2. Make sure the required Python libraries are available.
3. Select Runtime and Run all.
4. The datasets are loaded directly from the GitHub repository.

## Limitations

The dataset contains historical reservations from only
two hotels. Model performance may vary across other
hotels, locations and time periods.
