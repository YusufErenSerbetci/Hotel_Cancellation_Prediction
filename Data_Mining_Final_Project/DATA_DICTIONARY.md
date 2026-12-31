# Data Dictionary — Hotel Booking Demand Dataset

Each row in `data/hotel_bookings.csv` represents a single hotel booking record (`119,390` rows, `32` original columns). Columns removed due to target leakage, post-booking availability, or excessive missingness are marked in the **Role** column.

| Variable | Description | Type | Unit / Categories | % Missing | Role |
|---|---|---|---|---:|---|
| `hotel` | Type of hotel | Categorical | `Resort Hotel`, `City Hotel` | 0.00% | Feature |
| `is_canceled` | Whether the booking was canceled (`1`) or not (`0`) | Numeric (Binary) | `0`, `1` | 0.00% | **Target** |
| `lead_time` | Days between booking date and arrival date | Numeric | Days (`0`–`737`) | 0.00% | Feature |
| `arrival_date_year` | Year of arrival date | Numeric | `2015`–`2017` | 0.00% | Feature |
| `arrival_date_month` | Month of arrival date | Categorical | `January`–`December` (12) | 0.00% | Feature |
| `arrival_date_week_number` | Week number of year for arrival date | Numeric | Weeks (`1`–`53`) | 0.00% | Feature |
| `arrival_date_day_of_month` | Day of month of arrival date | Numeric | Days (`1`–`31`) | 0.00% | Feature |
| `stays_in_weekend_nights` | Number of weekend nights (Sat/Sun) booked | Numeric | Nights (`0`–`19`) | 0.00% | Feature |
| `stays_in_week_nights` | Number of week nights (Mon–Fri) booked | Numeric | Nights (`0`–`50`) | 0.00% | Feature |
| `adults` | Number of adults | Numeric | Count (`0`–`55`) | 0.00% | Feature |
| `children` | Number of children | Numeric | Count (`0`–`10`) | 0.00% (4 rows) | Feature |
| `babies` | Number of babies | Numeric | Count (`0`–`10`) | 0.00% | Feature |
| `meal` | Type of meal booked | Categorical | `BB`, `FB`, `HB`, `SC`, `Undefined` (5) | 0.00% | Feature |
| `country` | Country of origin (ISO 3166-1 alpha-3) | Categorical | 177 country codes (e.g. `PRT`, `GBR`) | 0.41% | Feature |
| `market_segment` | Market segment designation | Categorical | 8 segments (e.g. `Online TA`, `Offline TA/TO`) | 0.00% | Feature |
| `distribution_channel` | Booking distribution channel | Categorical | 5 channels (e.g. `TA/TO`, `Direct`) | 0.00% | Feature |
| `is_repeated_guest` | Whether guest is a repeated guest (`1`) or not (`0`) | Numeric (Binary) | `0`, `1` | 0.00% | Feature |
| `previous_cancellations` | Number of previous bookings canceled by the customer | Numeric | Count (`0`–`26`) | 0.00% | Feature |
| `previous_bookings_not_canceled` | Number of previous bookings not canceled by the customer | Numeric | Count (`0`–`72`) | 0.00% | Feature |
| `reserved_room_type` | Code of room type reserved | Categorical | 10 anonymized codes (`A`–`L`, `P`) | 0.00% | Feature |
| `assigned_room_type` | Code of room type finally assigned at check-in | Categorical | 12 anonymized codes | 0.00% | **Excluded (Leakage / Post-booking)** |
| `booking_changes` | Number of changes/amendments made to the booking | Numeric | Count (`0`–`21`) | 0.00% | **Excluded (Post-booking)** |
| `deposit_type` | Whether customer made a deposit to guarantee booking | Categorical | `No Deposit`, `Non Refund`, `Refundable` | 0.00% | Feature |
| `agent` | ID of the travel agency that made the booking | Categorical (ID) | Anonymized agency IDs (`1`–`535`) | 13.69% | Feature (treated as categorical) |
| `company` | ID of the company/entity responsible for booking | Identifier | Anonymized company IDs (`6`–`543`) | 94.31% | **Excluded (High Missingness)** |
| `days_in_waiting_list` | Days the booking was in the waiting list before confirmation | Numeric | Days (`0`–`391`) | 0.00% | **Excluded (Post-booking)** |
| `customer_type` | Type of booking | Categorical | `Transient`, `Transient-Party`, `Contract`, `Group` | 0.00% | Feature |
| `adr` | Average Daily Rate (lodging transactions / total nights) | Numeric | EUR/night (`-6.38`–`5400.0`) | 0.00% | Feature |
| `required_car_parking_spaces` | Number of car parking spaces required by customer | Numeric | Count (`0`–`8`) | 0.00% | Feature |
| `total_of_special_requests` | Number of special requests made by customer | Numeric | Count (`0`–`5`) | 0.00% | Feature |
| `reservation_status` | Final reservation status (`Check-Out`, `Canceled`, `No-Show`) | Categorical | 3 categories | 0.00% | **Excluded (Direct Target Leakage)** |
| `reservation_status_date` | Date at which the last status was set | Date | `YYYY-MM-DD` (926 unique dates) | 0.00% | **Excluded (Direct Target Leakage)** |
