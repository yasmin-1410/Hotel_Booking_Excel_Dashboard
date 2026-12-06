# 🏨 Hotel Bookings Dashboard (Excel)

An interactive 3-page Excel dashboard that analyzes **119,390 hotel bookings** (July 2015 – August 2017) across a City Hotel and a Resort Hotel. It covers revenue, cancellations, and guest behavior, and it is built with **Power Query**, the **Data Model (DAX measures)**, **PivotTables**, and **Slicers**.

![Dashboard overview](Hotel_Booking_Dashboard.png)

---

## 📌 Project Goals

- Show how much the hotels earn, and where the revenue comes from.
- Find out **why bookings get cancelled** and how much revenue is lost.
- Understand who the guests are and how they book.

## 📊 Dashboard Pages

### 1. Hotel Bookings Dashboard (Overview)
| KPI | Value |
|---|---|
| Total Bookings | 119.4K |
| Total Revenue | 26.0M |
| Cancellation Rate | 37% |
| Lost Revenue | 16.7M |
| Avg Stay (Nights) | 3.39 |

Charts: Revenue Trend, Booking Status (Cancelled vs Not Cancelled), Bookings by Hotel, Revenue by Hotel, Top 10 Countries.

![Page 1](Hotel_Booking_Dashboard.png)

### 2. Cancellation Analysis
KPIs: Cancellation Rate, Lost Revenue, Cancelled Bookings (44,224), No-Show Rate (1.01%).

Charts: Cancellation by Lead Time, Payment Risk, Cancellation by Deposit Type, Special Requests vs Cancellation, Booking Changes vs Cancellation, Cancellation by Market Segment.

![Page 2](Cancellation_Analysis_Dashboard.png)

### 3. Customer Analysis
KPIs: Repeat Guest Rate (3.19%), Avg Guests per Booking (2), Avg Lead Time (104 days).

Charts: Guest Types, Customer Type, Meal Plans, Repeat Guests vs Cancellation.

![Page 3](Customer_Analysis_Dashboard.png)

All pages share the same **Slicers**: Hotel, Year, Market Segment, and Guest Type.

---

## 🔍 Key Insights

- **37% of bookings are cancelled**, which is about **16.7M** in potential lost revenue (an estimate, because cancelled rooms can sometimes be resold).
- **Lead time matters:** cancellation rises from **18%** (short lead time) to **38%** (medium) and **51%** (long).
- **Special requests reduce cancellations:** bookings with no special requests are cancelled **48%** of the time, compared with **22%** for one or two requests and **5%** for five requests.
- **Modified bookings are cancelled less:** **41%** cancellation with no booking changes, versus **14–20%** for bookings that were changed.
- **Non Refund deposits show a 99% cancellation rate**, which is unexpected. This pattern is known in this dataset and needs further investigation (for example by market segment or agent) before drawing conclusions.
- **Portugal (PRT)** is the top source country with about **48.6K** bookings, and **couples** are the largest guest group.
- Only **3.19%** of guests are repeat guests.

---

## 🛠️ Tools & Techniques

- **Excel**: PivotTables, PivotCharts, Slicers, custom number formats
- **Power Query**: cleaning and feature engineering
- **Power Pivot / DAX**: measures (`Cancelled_Rate`, `Repeated_Rate`, `No_Show_Rate`, and others)
- Custom dashboard background and layout (hotel-themed, mint green and coral palette)

### Data Cleaning (Power Query)
- Removed personal columns (`email`, `phone-number`, `credit_card`) and anonymized guest names.
- Replaced missing `children` values with `0`, and missing `agent` / `company` values with `0` (meaning no agent or company).
- Converted year, month, and day into a real `arrival_date` column.
- Fixed data types.

### Engineered Columns
| Column | Logic |
|---|---|
| `Total_Stay_Nights` | `stays_in_weekend_nights + stays_in_week_nights` |
| `Total_number_of_individuals` | `adults + children + babies` |
| `Guest_Type` | Single / Couple / Family / Other, based on the number of guests |
| `Revenue_per_Booking` | `adr × Total_Stay_Nights` for non-cancelled bookings, otherwise `0` |
| `Lost_Revenue` | `adr × Total_Stay_Nights` for cancelled bookings, otherwise `0` |
| `Payment_Risk` | `High Risk` for No Deposit, otherwise `Low Risk` |
| `Lead_Time_Category` | Short / Medium / Long |
| `booking_change_seg` | Grouped `booking_changes` |
| `Booking_Type` | Cancelled / Not Cancelled |
| `Repeat_Type` | Repeated / Not repeated |

### Main DAX Measures
```DAX
Cancelled_Rate := AVERAGE(hotel_booking[is_canceled])

Repeated_Rate  := AVERAGE(hotel_booking[is_repeated_guest])

No_Show_Rate   := DIVIDE(
                    CALCULATE(COUNTROWS(hotel_booking), hotel_booking[reservation_status] = "No-Show"),
                    COUNTROWS(hotel_booking))
```

---

## ▶️ How to Use

1. Download `Hotel_Bookings_Dashboard.xlsx`.
2. Open it in **Excel for Windows** (Desktop). The Data Model and Slicers need the desktop version.
3. Use the **Slicers** on the left side to filter every chart at once.
4. If the charts don't update, go to **Data → Refresh All**.

## 📂 Data Source

Hotel booking demand dataset (Antonio, Almeida & Nunes, 2019), available on [Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand). Replace this link if you used a different source. Fields such as guest name, email, phone, and card number were removed or anonymized.

## ⚠️ Notes & Limitations

- 2015 (from July) and 2017 (until August) are partial years, so totals should not be compared year to year directly.
- `Lost Revenue` is a potential figure, because cancelled rooms may be resold.
- Occupancy and RevPAR could not be calculated, because the number of available rooms is not in the data.

## 👤 Author

**Yasmin Kamal**
[LinkedIn]([https://www.linkedin.com/](https://www.linkedin.com/in/yasmin-kamal-72286827b/)](https://www.linkedin.com/in/yasmin-kamal-72286827b/)) · [GitHub](https://github.com/yasmin-1410)
