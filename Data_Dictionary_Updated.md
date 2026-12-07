# Vexere — Phase 3 Analytical Model Data Dictionary

## 1. Phạm vi & quy ước

- **Model:** 4 facts (`fact_events`, `fact_sessions`, `fact_orders`, `fact_searches`) và 1 dimension Python (`dim_route`). **Không tạo `dim_date`** trong Python: sẽ tạo ở Power BI.
- **Input:** `vexere_cleaned_events.parquet` từ Cleaning; 398.117 events theo output notebook. Sau chỉnh sửa, Modeling chỉ tạo thêm foreign key `route_key`; `trip_search_type` được giữ trực tiếp trong các Fact phù hợp.
- **PK:** Primary Key; **FK:** Foreign Key. Các nhãn `inferred`, `observed`, `representative` quan trọng để tránh diễn giải quá mức.
- **Kiểu dữ liệu:** kiểu Pandas dự kiến dựa trên code, có thể đổi khi export CSV/import Power BI. `object`/`string` và `Int64` nullable được phân biệt khi cần.
- **Null:** Một số cột chỉ áp dụng cho event đặc thù. Không quy đổi null thành 0 hoặc thất bại nếu code không làm điều đó.

## 2. Tổng quan các bảng

| Table | Grain (1 row =) | Primary key | Ghi chú |
|---|---|---|---|
| `fact_events` | 1 tracking event | `id` | Sao chép toàn bộ dữ liệu sạch + `route_key`; **61 cột** nếu dữ liệu Cleaning vẫn có 60 cột |
| `fact_sessions` | 1 inferred session | `session_id_inferred` | Chỉ events có session; **12 cột** |
| `fact_orders` | 1 distinct observed `order_id` | `order_id` | Trạng thái là *observed*; **12 cột** |
| `fact_searches` | 1 inferred search episode / leg | `search_id_inferred` | Không phải booking request; **15 cột** |
| `dim_route` | 1 distinct directed route | `route_key` | Tên địa điểm theo dữ liệu nhập; **4 cột** |

## 3. `dim_route`

**Grain:** Một tuyến đi có hướng (điểm đi và điểm đến). `route_pair` hiển thị dưới dạng `Điểm đi - Điểm đến`; hai chiều ngược nhau là hai tuyến khác nhau.

| Column | Data type | Role | Ý nghĩa / cách tính hoặc điều kiện |
|---|---|---|---|
| `route_key` | `int64` | PK · surrogate | Lấy các tuyến không trùng, không thiếu; sắp xếp theo thứ tự chữ cái rồi đánh số lần lượt từ 1. Khóa có thể đổi khi tập tuyến thay đổi. |
| `route_pair` | `string` | Business key | Mỗi giá trị tuyến có hướng khác nhau chỉ được giữ một lần từ tập event đã làm sạch. |
| `from_search_name` | `string` | Route attribute | Điểm đi lấy từ bản ghi đầu tiên đại diện cho mỗi tuyến có hướng. |
| `to_search_name` | `string` | Route attribute | Điểm đến lấy từ bản ghi đầu tiên đại diện cho mỗi tuyến có hướng. |

## 5. `fact_events`

**Grain:** Một tracking event. Giữ toàn bộ dữ liệu sạch, thêm khóa tuyến; bao gồm cả JSON gốc và các trường được trích xuất. Cột `trip_search_type` vẫn giữ nguyên để phân tích loại hành trình.

| Column | Data type | Role | Ý nghĩa / cách tính hoặc điều kiện |
|---|---|---|---|
| `id` | `int64` | PK · Event | ID duy nhất của tracking event; lấy từ CSV gốc. |
| `device_id` | `string/object` | Device ID | Định danh thiết bị ẩn danh; có thể null, không phải user ID. |
| `event_name` | `string` | Event category | Tên hành động tracking (`view_load`, `checkout`, `server_cancel`, v.v.). |
| `screen_name` | `string` | Screen | Màn hình ghi nhận event (`route`, `payment_method`, `payment_result`). |
| `event_time` | `datetime` | Event timestamp | Thời điểm ghi nhận event; chuyển sang định dạng ngày giờ. Giá trị không chuyển đổi được sẽ trở thành thiếu. |
| `from_search_name` | `string` | Search origin | Điểm đi được tìm kiếm; bỏ khoảng trắng thừa ở đầu/cuối và gộp các khoảng trắng liên tiếp thành một. |
| `to_search_name` | `string` | Search destination | Điểm đến được tìm kiếm; chuẩn hóa khoảng trắng tương tự origin. |
| `trip_search_date` | `datetime` | Intended travel date | Ngày/giờ dự định đi, không phải thời điểm tracking; parse datetime. |
| `trip_search_type` | `string` | Trip type source | Loại hành trình `one_way` hoặc `round_trip`. |
| `route_way` | `string` | Trip leg | Chiều `departure`/`return`, chủ yếu áp dụng khứ hồi; có thể null. |
| `adult_quantity` | `float64` | Passenger quantity | Số hành khách người lớn ghi trong event. |
| `children_quantity` | `float64` | Passenger quantity | Số hành khách trẻ em ghi trong event. |
| `senior_quantity` | `float64` | Passenger quantity | Số hành khách cao tuổi ghi trong event. |
| `student_quantity` | `float64` | Passenger quantity | Số hành khách sinh viên ghi trong event. |
| `union_member_quantity` | `float64` | Passenger quantity | Số hành khách thuộc nhóm công đoàn ghi trong event. |
| `trip_departure_time` | `datetime` | Scheduled departure | Thời điểm khởi hành theo lịch của chuyến tàu, parse datetime; không phải event time. |
| `trip_arrival_time` | `datetime` | Scheduled arrival | Thời điểm đến theo lịch của chuyến tàu, parse datetime. |
| `duration` | `float64` | Trip duration | Thời lượng chuyến tàu (phút) từ dữ liệu gốc. |
| `trip_from_station_code` | `string` | Departure station code | Mã ga đi của chuyến tàu được hiển thị/chọn. |
| `trip_from_station_name` | `string` | Departure station name | Tên ga đi. |
| `trip_from_district` | `string` | Departure district | Quận/huyện của ga đi. |
| `trip_from_state` | `string` | Departure province | Tỉnh/thành của ga đi. |
| `trip_to_station_code` | `string` | Arrival station code | Mã ga đến. |
| `trip_to_station_name` | `string` | Arrival station name | Tên ga đến. |
| `trip_to_district` | `string` | Arrival district | Quận/huyện của ga đến. |
| `trip_to_state` | `string` | Arrival province | Tỉnh/thành của ga đến. |
| `product_trip` | `string/JSON` | Raw nested context | Chuỗi JSON về chuyến tàu / giá / ghế; giữ nguyên từ nguồn. |
| `sort` | `string/JSON` | Raw nested context | Chuỗi JSON lựa chọn sort; giữ nguyên. |
| `filter` | `string/JSON` | Raw nested context | Chuỗi JSON filter; giữ nguyên. |
| `route_page_result` | `string/JSON` | Raw nested context | Chuỗi JSON tổng hợp kết quả trang tuyến. |
| `order_id` | `string` | Order business ID | Mã đơn ẩn danh trên event liên quan checkout/payment; có thể null. |
| `transaction_status` | `string` | Payment status source | Trạng thái được ghi nhận trên event, ví dụ `successful`; null không đồng nghĩa thất bại. |
| `coupon_code` | `string` | Coupon code | Mã coupon từ nguồn; có thể ở dạng bytes-encoded string. |
| `coupon_status` | `string` | Coupon result | Trạng thái áp coupon ghi trong event. |
| `product_trip__train_total_seat__NAC` | `float64` | JSON extracted | Tổng số ghế ghi nhận cho mã loại ghế `NAC`; trích từ `product_trip` → `train_total_seat` → `NAC`, không tổng hợp theo order. |
| `product_trip__train_total_seat__NAM` | `float64` | JSON extracted | Tổng số ghế ghi nhận cho mã loại ghế `NAM`; trích từ `product_trip` → `train_total_seat` → `NAM`, không tổng hợp theo order. |
| `product_trip__train_total_seat__NGM` | `float64` | JSON extracted | Tổng số ghế ghi nhận cho mã loại ghế `NGM`; trích từ `product_trip` → `train_total_seat` → `NGM`, không tổng hợp theo order. |
| `product_trip__train_ticket_price__NAC` | `float64` | JSON extracted | Giá vé ghi nhận (VND) cho mã loại ghế `NAC`; trích từ `product_trip` → `train_ticket_price` → `NAC`, không tổng hợp theo order. |
| `product_trip__train_ticket_price__NAM` | `float64` | JSON extracted | Giá vé ghi nhận (VND) cho mã loại ghế `NAM`; trích từ `product_trip` → `train_ticket_price` → `NAM`, không tổng hợp theo order. |
| `product_trip__train_ticket_price__NGM` | `float64` | JSON extracted | Giá vé ghi nhận (VND) cho mã loại ghế `NGM`; trích từ `product_trip` → `train_ticket_price` → `NGM`, không tổng hợp theo order. |
| `product_trip__train_available_seat__NAC` | `float64` | JSON extracted | Số ghế còn khả dụng ghi nhận cho mã loại ghế `NAC`; trích từ `product_trip` → `train_available_seat` → `NAC`, không tổng hợp theo order. |
| `product_trip__train_available_seat__NAM` | `float64` | JSON extracted | Số ghế còn khả dụng ghi nhận cho mã loại ghế `NAM`; trích từ `product_trip` → `train_available_seat` → `NAM`, không tổng hợp theo order. |
| `product_trip__train_available_seat__NGM` | `float64` | JSON extracted | Số ghế còn khả dụng ghi nhận cho mã loại ghế `NGM`; trích từ `product_trip` → `train_available_seat` → `NGM`, không tổng hợp theo order. |
| `sort__sort_type` | `string` | JSON extracted | Giá trị `sort_type` trích từ JSON `sort`; có thể null khi không áp dụng. |
| `filter__train_seat_type` | `string` | JSON extracted | Giá trị `train_seat_type` trích từ JSON `filter`. |
| `filter__price_range_filter` | `string/object` | JSON extracted | Giá trị `price_range_filter` trích từ JSON `filter`; giữ định dạng nguồn. |
| `filter__time_range_filter_v2` | `string/object` | JSON extracted | Giá trị `time_range_filter_v2` trích từ JSON `filter`; giữ định dạng nguồn. |
| `route_page_result__total_trip` | `float64` | JSON extracted | Số chuyến trả về trên route page, trích từ `route_page_result` → `total_trip`; không phải số booking. |
| `event_date` | `date (Python object)` | Derived · Date FK candidate | Lấy phần ngày (không gồm giờ) từ thời điểm event; dùng làm khóa ngày khi nối bảng lịch trong Power BI. |
| `event_hour` | `int32/int64` | Derived | Lấy giờ trong ngày từ thời điểm event, trong khoảng 0 đến 23. |
| `event_day_of_week` | `string` | Derived | Lấy tên thứ trong tuần từ ngày xảy ra event (tiếng Anh). |
| `route_pair` | `string` | Derived | Khi có đủ điểm đi và điểm đến, ghép thành “Điểm đi - Điểm đến” (một dấu gạch ngang có khoảng trắng hai bên); nếu thiếu một trong hai thì để trống. Có phân biệt chiều và chưa chuẩn hóa các tên đồng nghĩa. |
| `booking_window_days` | `float64` | Derived | Lấy ngày dự định đi trừ ngày phát sinh event (bỏ phần giờ); kết quả tính bằng số ngày. Giá trị âm nghĩa là ngày dự định đi sớm hơn ngày ghi event. |
| `booking_window_group` | `category` | Derived | Phân nhóm thời gian tìm trước ngày đi: 0–1 ngày = Last-minute; 2–7 = Short; 8–14 = Medium; 15–30 = Long; trên 30 = Very early. Giá trị âm hoặc thiếu không được phân nhóm. |
| `total_passengers` | `float64` | Derived | Cộng số lượng người lớn, trẻ em, cao tuổi, sinh viên và thành viên công đoàn trong cùng event. Nếu cả năm đều thiếu thì kết quả thiếu; chưa xác minh các nhóm có chồng lặp hay không. |
| `has_valid_device_id` | `bool` | Derived | Đúng khi cả mã thiết bị và thời điểm event đều không thiếu; sai nếu thiếu ít nhất một trường. Không xác minh mã thiết bị có hợp lệ thực tế hay không. |
| `session_id_inferred` | `string` | Derived · Session FK candidate | Với mỗi thiết bị, sắp xếp event theo thời gian (dùng ID event để phân định khi trùng thời điểm). Bắt đầu phiên đầu tiên hoặc phiên mới nếu cách event trước quá 30 phút. Mã phiên gồm mã thiết bị và số thứ tự phiên tăng dần; thiếu thiết bị/thời gian thì để trống. |
| `funnel_stage` | `string/object` | Derived | Gán giai đoạn theo loại event và màn hình: xem trang tuyến = Route View; chọn chuyến = Trip Select; chọn ghế = Seat Select; điền thông tin = Information Fill; chọn phương thức thanh toán = Payment Method Select; bắt đầu checkout = Checkout; trang kết quả có trạng thái thành công = Successful Payment. Event khác để trống; chưa chứng minh các bước diễn ra tuần tự. |
| `funnel_stage_order` | `float64` | Derived | Gán số thứ tự từ 1 đến 7 tương ứng với bảy giai đoạn funnel; event ngoài funnel để trống. |
| `is_successful_order` | `bool` | Derived · event flag | Đúng nếu event thuộc trang kết quả thanh toán, trạng thái ghi nhận là thành công và có mã đơn; sai trong các trường hợp còn lại. Đây là cờ của event, không phải kết luận cuối cùng của order. |
| `route_key` | `Int64 (nullable)` | Derived · FK | Đối chiếu chuỗi tuyến của event với bảng tuyến để lấy khóa tương ứng; để trống nếu không tìm thấy tuyến. |

**Chú ý:** `fact_events` chứa `is_successful_order` ở event-level; phép `SUM` trên cột này đếm successful *events*, không đếm distinct successful *orders*.

## 6. `fact_sessions`

**Grain:** Một phiên hoạt động suy luận. Chỉ tổng hợp các event có mã phiên.

| Column | Data type | Role | Ý nghĩa / cách tính hoặc điều kiện |
|---|---|---|---|
| `session_id_inferred` | `string` | PK | Mã duy nhất của phiên suy luận được tạo ở Phase 2; mỗi mã phiên chỉ xuất hiện một dòng. |
| `device_id` | `string` | Dimension attribute | Lấy mã thiết bị ghi nhận đầu tiên trong phiên. |
| `session_start` | `datetime` | Derived | Thời điểm sớm nhất của các event thuộc phiên. |
| `session_end` | `datetime` | Derived | Thời điểm muộn nhất của các event thuộc phiên. |
| `total_events` | `int64` | Derived | Đếm tất cả bản ghi event trong phiên, kể cả khi cùng loại thao tác được ghi nhận nhiều lần. |
| `unique_event_types` | `int64` | Derived | Đếm số loại event khác nhau xuất hiện trong phiên. |
| `max_observed_funnel_stage` | `float64` | Derived | Lấy số thứ tự funnel cao nhất từng được ghi nhận trong phiên; **không** chứng minh phiên đã đi qua đầy đủ các bước trước đó. |
| `distinct_observed_stages` | `int64` | Derived | Đếm số giai đoạn funnel khác nhau có ghi nhận trong phiên; không tính event ngoài funnel và không xét thứ tự. |
| `observed_success_event_count` | `int64` | Derived | Đếm các event trong phiên được đánh dấu thanh toán thành công; một đơn có thể tạo nhiều event. |
| `session_date` | `date` | Derived · Date FK | Lấy phần ngày từ thời điểm bắt đầu phiên. |
| `session_duration_minutes` | `float64` | Derived | Lấy thời điểm kết thúc trừ thời điểm bắt đầu phiên, quy đổi ra phút; không phản ánh toàn bộ thời gian tương tác thực tế. |
| `distinct_observed_order_ids` | `int64` | Derived | Đếm số mã đơn khác nhau được quan sát trong phiên, bỏ qua mã thiếu; không phải số đơn thành công. |

**Quan trọng:** `max_observed_funnel_stage` và `distinct_observed_stages` là chỉ số dựa trên sự hiện diện của event; **không** chứng minh một session hoàn thành từng bước theo trình tự. Không có `route_key` trong session vì một session có thể tìm nhiều tuyến.

## 7. `fact_orders`

**Grain:** Một mã đơn khác nhau và không thiếu; tổng hợp tất cả event có cùng mã đơn.

| Column | Data type | Role | Ý nghĩa / cách tính hoặc điều kiện |
|---|---|---|---|
| `order_id` | `string` | PK | Mỗi mã đơn khác nhau và không thiếu chỉ có một dòng, tổng hợp từ các event cùng mã. |
| `first_observed_time` | `datetime` | Derived | Thời điểm event sớm nhất quan sát được cho đơn. |
| `last_observed_time` | `datetime` | Derived | Thời điểm event muộn nhất quan sát được cho đơn. |
| `total_order_events` | `int64` | Derived | Tổng số event gắn với mã đơn. |
| `observed_success` | `bool` | Derived | Đúng nếu có ít nhất một event của đơn thuộc màn hình kết quả thanh toán và có trạng thái thành công; ngược lại sai. |
| `observed_cancel` | `bool` | Derived | Đúng nếu đơn có ít nhất một event hủy bởi hệ thống; ngược lại sai. |
| `successful_payment_events` | `int64` | Derived | Đếm số event của đơn thuộc màn hình kết quả thanh toán và có trạng thái thành công; một đơn có thể có nhiều event như vậy. |
| `distinct_devices` | `int64` | Derived | Đếm số mã thiết bị khác nhau xuất hiện ở các event của đơn, bỏ qua giá trị thiếu. |
| `distinct_sessions` | `int64` | Derived | Đếm số phiên suy luận khác nhau ghi nhận đơn, bỏ qua mã phiên thiếu. |
| `order_date` | `date` | Derived · Date FK | Lấy phần ngày từ thời điểm đầu tiên quan sát được đơn; không nhất thiết là ngày thanh toán. |
| `session_id_inferred` | `string (nullable)` | Derived · attribution metadata | Chỉ ghi mã phiên khi đơn được quan sát trong đúng một phiên hợp lệ; nếu không có hoặc có nhiều phiên thì để trống. Không mặc định đây là quan hệ Fact–Fact đã xác minh. |
| `order_status_observed` | `string` | Derived | Nếu quan sát cả thành công và hủy thì gán “success_and_cancel_observed”; chỉ thành công thì “successful_observed”; chỉ hủy thì “cancel_observed”; không có cả hai thì “unknown_or_incomplete”. Đây không phải trạng thái cuối cùng được xác minh. |

### Chi tiết điều kiện `order_status_observed`

| observed_success | observed_cancel | `order_status_observed` | Ý nghĩa |
|---|---|---|---|
| True | True | `success_and_cancel_observed` | Cùng order ghi nhận success và cancel; cần xem trình tự |
| True | False | `successful_observed` | Có bằng chứng success, không quan sát cancel |
| False | True | `cancel_observed` | Có sự kiện cancel, không quan sát success |
| False | False | `unknown_or_incomplete` | Không có đủ bằng chứng, **không** đồng nghĩa payment failed |

`observed_success` trong `fact_orders` được tính chỉ từ `screen_name` và `transaction_status`; khác với flag `is_successful_order` của `fact_events` vốn còn yêu cầu `order_id.notna()` (trên nhóm `order_src` thì order_id đã không null).

## 8. `fact_searches`

**Grain:** Một đợt tìm kiếm/chiều hành trình suy luận từ event mở trang tuyến, có mã phiên và tuyến hợp lệ. Không tương đương toàn bộ yêu cầu tìm kiếm thực tế.

| Column | Data type | Role | Ý nghĩa / cách tính hoặc điều kiện |
|---|---|---|---|
| `search_id_inferred` | `string` | PK · inferred | Trong mỗi phiên, xem các lần mở trang tuyến có tuyến hợp lệ. Tạo đợt tìm kiếm mới ở lần đầu, khi hai lần mở trang tuyến cách nhau quá 10 phút, hoặc khi tuyến, loại hành trình, ngày dự định đi hay chiều đi/về thay đổi. Mã tìm kiếm gồm mã phiên và số thứ tự đợt tìm kiếm. |
| `session_id_inferred` | `string` | Session reference | Lấy mã phiên đầu tiên của nhóm event thuộc đợt tìm kiếm; phiên được suy luận theo ngưỡng 30 phút. |
| `device_id` | `string` | Device reference | Lấy mã thiết bị đầu tiên trong nhóm event của đợt tìm kiếm. |
| `search_time` | `datetime` | Derived | Thời điểm mở trang tuyến sớm nhất trong đợt tìm kiếm. |
| `last_route_view_time` | `datetime` | Derived | Thời điểm mở trang tuyến muộn nhất trong đợt tìm kiếm. |
| `route_view_events` | `int64` | Derived | Đếm số event mở trang tuyến được gộp vào đợt tìm kiếm; không phải số lượt tìm kiếm độc lập. |
| `route_key` | `Int64 (nullable)` | FK | Lấy khóa tuyến đầu tiên trong nhóm, đối chiếu với bảng tuyến. |
| `trip_search_type` | `string` | Representative attribute | Lấy loại hành trình (`one_way` hoặc `round_trip`) đại diện đầu tiên của nhóm; được giữ trực tiếp trong bảng Fact, không ánh xạ qua Dimension riêng. |
| `trip_search_date` | `datetime` | Representative attribute | Lấy ngày dự định khởi hành đầu tiên trong đợt tìm kiếm; không phải ngày thực hiện tìm kiếm. |
| `route_way` | `string` | Representative attribute | Lấy chiều hành trình đầu tiên trong đợt tìm kiếm (chiều đi/chiều về), có thể thiếu. |
| `booking_window_days` | `float64` | Representative feature | Lấy số ngày tìm trước ngày đi từ event đại diện đầu tiên trong nhóm; có thể âm hoặc thiếu. |
| `booking_window_group` | `category` | Representative feature | Lấy nhóm khoảng thời gian tìm trước ngày đi của event đại diện đầu tiên, theo các ngưỡng ở Phase 2. |
| `total_passengers` | `float64` | Representative feature | Lấy tổng số hành khách của event đại diện đầu tiên; chưa xác minh các nhóm hành khách có trùng lặp hay không. |
| `search_date` | `date` | Derived · Date FK | Lấy phần ngày từ thời điểm bắt đầu đợt tìm kiếm. |
| `booking_window_valid` | `bool` | Derived | Đúng khi số ngày tìm trước ngày đi không âm; sai khi giá trị âm hoặc thiếu. |

### Quy tắc tạo `search_id_inferred`

1. Chọn những event có mã phiên, thuộc màn hình tuyến, là hành động tải trang và có khóa tuyến.
2. Trong từng phiên, sắp xếp các event theo thời điểm; dùng ID để phân thứ tự nếu trùng thời điểm.
3. So sánh hai lần mở trang tuyến liên tiếp trong cùng phiên theo tuyến (`route_key`), giá trị trực tiếp của `trip_search_type`, ngày dự định đi và chiều đi/về. Coi giá trị thiếu là một trạng thái riêng khi so sánh.
4. Tạo đợt tìm kiếm mới khi lần mở trang đầu tiên của phiên, khi khoảng cách giữa hai lần mở trang vượt 10 phút, **hoặc** khi bất kỳ thông tin ngữ cảnh nào nêu trên thay đổi.
5. Đánh số thứ tự các đợt tìm kiếm trong mỗi phiên, sau đó ghép mã phiên với số thứ tự để tạo mã đợt tìm kiếm.
6. Tổng hợp theo từng đợt tìm kiếm: lấy thời điểm sớm nhất, muộn nhất, số lần mở trang tuyến và giá trị đại diện đầu tiên của các thuộc tính còn lại.

**Hạn chế:** Các search thuộc round-trip có `departure` và `return` được tách thành leg riêng; các event thiếu session/route bị loại khỏi `fact_searches` nhưng vẫn có trong `fact_events`. `route_view_events` không phải số lần tìm kiếm thực.

## 9. Relationships khuyến nghị trong Power BI

| Dimension (1) | Fact (*) | Key | Ý nghĩa |
|---|---|---|---|
| `dim_route` | `fact_events` | `route_key` | Tuyến có trên event |
| `dim_route` | `fact_searches` | `route_key` | Tuyến của search episode |
| `dim_date` *(Power BI)* | `fact_events` | `Date` → `event_date` | Ngày ghi event |
| `dim_date` *(Power BI)* | `fact_sessions` | `Date` → `session_date` | Ngày bắt đầu session |
| `dim_date` *(Power BI)* | `fact_orders` | `Date` → `order_date` | Ngày first observed order |
| `dim_date` *(Power BI)* | `fact_searches` | `Date` → `search_date` | Ngày bắt đầu search |

- Ưu tiên relationship một chiều từ Dimension sang Fact (1:*), khóa trong dimension phải duy nhất.
- `trip_search_date` là **ngày dự định khởi hành**, khác với `search_date`; nếu muốn lọc theo ngày đi cần role-playing date hoặc relationship inactive và measure phù hợp.
- `fact_sessions` và `fact_orders` **không có** `route_key` hay khóa loại hành trình. `fact_events` và `fact_searches` giữ `trip_search_type` trực tiếp, không có `trip_type_key`. Không tự gán các thuộc tính này theo suy đoán.
- Không thiết lập active bidirectional Fact ↔ Fact để tính funnel. Order có thể xuất hiện nhiều session; search–order attribution chưa được chứng minh.
- Slicer dùng `fact_searches[trip_search_type]` chỉ lọc bảng có trường này (và các bảng được liên kết hợp lệ theo mô hình), **không tự động** lọc `fact_events` qua một Dimension Trip Type chung; nếu cần lọc đồng thời nhiều Fact, phải thiết kế cơ chế lọc phù hợp.

## 10. Data quality & metric guardrails

| Vấn đề | Nguyên nhân/logic hiện tại | Cách sử dụng an toàn |
|---|---|---|
| Session không có ID gốc | Gap 30 phút theo `device_id` | Báo cáo *inferred sessions*, thử sensitivity 15/30/60 phút |
| Search không có ID gốc | Route view, context và gap 10 phút | Báo cáo *inferred search episodes/legs*, không gọi là distinct requests |
| Booking window âm | Ngày dự định đi trừ ngày ghi event có thể âm | Chỉ dùng các đợt tìm kiếm có thời gian tìm trước ngày đi hợp lệ khi tính nhóm lead time; không xóa event khỏi Product Usage |
| Total passengers | Cộng 5 quantity theo event | Xác minh nhóm người có loại trừ lẫn nhau trước khi dùng KPI tổng khách (chắc chắn là tổng cộng) |
| Success event lặp lại | Một order có thể có nhiều payment result events | Đếm distinct order IDs sau khi xác minh trạng thái; không SUM event flag để gọi bookings |
| Success và cancel cùng order | `order_status_observed` có nhãn xung đột | Xem event sequence; không áp đặt trạng thái cuối |
| Order ở nhiều session | Khi >1 session, mã phiên trong bảng đơn được để trống | Không dùng session FK này làm full attribution; ghi tỷ lệ chưa gán |
| JSON missing theo ngữ cảnh | Nhiều fields chỉ có ở event nhất định | Không tự động fill 0 hoặc loại event |
| Route naming | Không có mapping city/station chuẩn | `route_pair` dùng định dạng `Điểm đi - Điểm đến`; vẫn là tuyến có hướng và chưa chắc là tuyến đã chuẩn hóa địa lý. Vì tên địa điểm có thể chứa dấu gạch, không nên phân tích ngược origin/destination chỉ bằng cách tách chuỗi `route_pair`. |

## 11. Phạm vi chưa được mô hình hóa

- **Không có `dim_date` trong notebook:** tạo tại Power BI theo yêu cầu.
- **Chưa có sequential funnel fact:** Các nhãn funnel và chỉ số tổng hợp giai đoạn không xác minh các bước xảy ra đúng thứ tự.
- **Chưa có verified final transaction status:** không có bảng trạng thái đơn hàng authoritative trong notebook.
- **Surrogate keys:** `route_key` được tạo lại theo tập tuyến duy nhất đã sắp xếp nên có thể đổi giữa các lần refresh khác nhau; ổn với full refresh đồng bộ facts & dims, cần ổn định khóa nếu incremental refresh.



