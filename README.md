
# Ecommerce-Analytics

## 1. Project Overview

Dự án phân tích dữ liệu tracking hành trình tìm kiếm và đặt vé tàu (Train Product) tại Vexere, nhằm hỗ trợ Product Owner và Marketing Team đánh giá hiệu suất sản phẩm và xác định cơ hội cải thiện trải nghiệm đặt vé.

**Nguồn dữ liệu:** Dữ liệu test thực tế được đề xuất bởi Vexere (nền tảng đặt vé trực tuyến hàng đầu tại Việt Nam, kết nối hành khách với các nhà xe, hãng tàu và hãng hàng không, giúp đặt vé nhanh chóng, tiện lợi và an toàn)

Phân tích tập trung vào ba hướng chính:

1. **Product Usage:** Quy mô hoạt động, xu hướng thiết bị hoạt động và mức độ tương tác.
2. **Booking Funnel:** Các bước trong hành trình đặt vé, tỷ lệ chuyển đổi và tỷ lệ rơi rụng.
3. **Search & Travel Demand:** Tuyến đường được tìm kiếm, loại hành trình, thời gian tìm trước ngày đi và số lượng hành khách.

**Deliverables:**
- Analysis Report (PDF): Tổng hợp findings, business opportunities, recommendations và data limitations.
- Power BI Dashboard (.pbix): Trực quan hóa kết quả phân tích.
- Python Notebooks (.ipynb): Khám phá, làm sạch và mô hình hóa dữ liệu.

---

## 2. Project Structure

Cấu trúc thư mục đề xuất khi đóng gói bài nộp:

```text
Ecommerce-Analytics/
│
├── README.md
│
├── EDA.ipynb
├── Cleaning.ipynb
├── Modeling.ipynb
│
├── Data_Dictionary_Updated.md
│
├── Report.pdf
└── Ecommerce-Analytics.pbix
```

---

## 3. Technologies & Requirements

### Công nghệ sử dụng

| Tool | Purpose |
|---|---|
| Python | Data profiling, cleaning, feature engineering |
| Pandas / NumPy | Data manipulation |
| PyArrow | Parquet processing |
| Power BI Desktop | Data modeling, DAX, visualization |

---

## 4. How to Run

### Step 1 — Thứ tự chạy
Mở notebook:
```text
EDA.ipynb
```

Chọn Python kernel phù hợp và chạy **Run All**.

Các nội dung chính:

- Kiểm tra cấu trúc dữ liệu.
- Kiểm tra missing values và duplicates.
- Phân tích phân bố event types.
- Kiểm tra các trường thời gian và dữ liệu phân loại.
- Khám phá các trường JSON.

**Output:** Kết quả data profiling và các vấn đề chất lượng dữ liệu được phát hiện.

Notebook EDA phục vụ khám phá dữ liệu; không phải đầu vào file bắt buộc cho Cleaning.


Mở notebook:
```text
Cleaning.ipynb
```

Chạy các cell theo thứ tự từ trên xuống.

Các bước chính:

1. Kiểm tra dữ liệu bất thường.
2. Chuẩn hóa datetime và categorical fields.
3. Trích xuất các trường JSON.
4. Tạo các biến phân tích bổ sung.
5. Suy luận session từ device_id và event_time.
6. Xuất dữ liệu đã làm sạch.

Một số feature được tạo:

| Feature | Description |
|---|---|
| event_date | Ngày phát sinh event |
| event_hour | Giờ phát sinh event |
| route_pair | Tuyến đi - đến |
| booking_window_days | Số ngày từ thời điểm tìm đến ngày đi |
| session_id_inferred | Mã phiên suy luận |
| funnel_stage | Giai đoạn booking funnel |
| is_successful_order | Cờ sự kiện thanh toán thành công |

**Output:**

```text
vexere_cleaned_events.parquet
```

Mở notebook:

```text
Modeling.ipynb
```

Đảm bảo file sau cleaning đã tồn tại:

```text
vexere_cleaned_events.parquet
```

Sau đó chạy **Run All**.

Notebook sẽ xây dựng các bảng phân tích theo từng đơn vị dữ liệu (grain).

| Table | Grain | Purpose |
|---|---|---|
| fact_events | 1 tracking event | Product Usage |
| fact_sessions | 1 inferred session | Session Activity |
| fact_orders | 1 observed order_id | Order Analysis |
| fact_searches | 1 inferred search episode/leg | Search Demand |
| dim_route | 1 directed route | Route Dimension |

**Output:**

```text
powerbi_model/
```

Thư mục này chứa các file CSV và Parquet để sử dụng trong Power BI.

### Step 2 — Power BI Dashboard

Mở file Power BI:

```text
Train_Analytics.pbix
```

Dashboard được tổ chức thành ba trang:

**Page 1 — Product Usage**
- Total Events
- Active Devices
- Inferred Sessions
- Daily Active Devices Trend
- Event Distribution
- Active Days Distribution

**Page 2 — Booking Funnel**
- Inferred Sessions
- Checkout Sessions
- Observed Orders
- Observed Successful Orders
- Sequential Booking Funnel
- Stage Drop-off Analysis
- Order Status Distribution

**Page 3 — Search & Travel Demand**
- Inferred Search Episodes
- Searching Devices
- Top Searched Routes
- Trip Type Distribution
- Search Lead Time
- Passenger Demand

**Lưu ý:** `Modeling.ipynb` không tự tạo bảng `dim_date`, các DAX measures hoặc logic Sequential Funnel. Các thành phần này được xây dựng trong Power BI.

---

## 5. Analytical Methodology

### A. Product Usage

Phân tích hành vi tương tác dựa trên:

- Total Events
- Unique Active Devices
- Daily Active Devices
- Events per Device
- Inferred Sessions

Lưu ý: `device_id` đại diện cho thiết bị ẩn danh, không tương đương người dùng thực tế.

### B. Booking Funnel

Booking Funnel được định nghĩa qua các giai đoạn:

```text
Route View
    ↓
Trip Select
    ↓
Seat Select
    ↓
Information Fill
    ↓
Payment Method Select
    ↓
Checkout
    ↓
Successful Payment
```

Các chỉ số chính:

**Step Conversion Rate:**

```text
Sessions Reaching Next Stage
-------------------------------- × 100%
Sessions Reaching Current Stage
```

**Drop-off Rate:**

```text
Drop-off Rate = 1 - Step Conversion Rate
```

Sequential Funnel cần dựa trên thứ tự các event theo thời gian trong từng session.

Chỉ sự hiện diện của các funnel stages trong cùng session không đủ để khẳng định người dùng đã thực hiện đúng trình tự.

### C. Search & Travel Demand

Phân tích nhu cầu tìm kiếm dựa trên:

- Search Volume
- Popular Routes
- Trip Type
- Search Lead Time
- Passenger Demand

Search Lead Time được tính bằng:

```text
Search Lead Time =
Intended Travel Date - Search Event Date
```

Các nhóm thời gian:

| Group | Days |
|---|---|
| Last-minute | 0–1 |
| Short | 2–7 |
| Medium | 8–14 |
| Long | 15–30 |
| Very early | >30 |

Các giá trị âm hoặc không hợp lệ được loại khỏi phân tích phân nhóm lead time.

---

## 6. Reference Documents

Các tài liệu phục vụ quá trình xây dựng dự án:

- `2026 - Test - Data Analyst.pdf`: Đề bài và data dictionary từ Vexere.
- `Data_Dictionary_Updated.md`: Data model và metric definitions.

---

