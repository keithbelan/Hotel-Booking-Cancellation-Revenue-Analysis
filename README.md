# Hotel Booking Cancellation & Revenue Analysis

An exploratory data analysis and visualization project built in Python using **Pandas**, **Seaborn**, and **Matplotlib** on the Hotel Booking Demand dataset (`119,390` raw records cleaned to `87,396` unique bookings). The project analyzes booking lead times, room pricing (`adr`), stay length, guest requests, customer types, and market segments to identify key patterns behind booking cancellations and practical ways to support revenue and occupancy planning.

## What This Project Covers
* **Data Cleaning & Preparation:** Removed duplicate bookings, handled missing values in `country`, `children`, `agent`, and `company`, converted data types, treated extreme values, and created `total_nights_stayed` (`stays_in_weekend_nights` + `stays_in_week_nights`).
* **Univariate, Bivariate & Multivariate Analysis:** Compared booking volume and cancellation rates across City Hotels and Resort Hotels, customer types, deposit types, and market segments, and examined how lead time, `adr`, stay duration, and special requests relate to cancellations.
* **Key Findings & Recommendations:** Highlighted higher cancellation rates among longer-lead bookings, higher-rate stays, City Hotels, Transient guests, and Online TA bookings, followed by practical steps around pre-arrival confirmation, direct-booking incentives, and pre-arrival guest customization.

## Tech Stack & Files
* **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`
