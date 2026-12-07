# C3. Lý do chọn từng hàng trong bảng trường hợp

- **A 09:00 07/12** (`'T2,T4,T6'`): Kiểm tra trường hợp ban ngày thông thường có cả việc hạn hôm nay (T2), việc hạn ngày mai (T4, T6), việc đã xong cùng ngày (T5) và việc quá hạn (T1) để bắt lỗi quên lọc `done`, chỉ lấy hôm nay, chỉ lấy ngày mai hoặc lấy nhầm việc quá hạn.
- **B 02:00 07/12** (`'T2,T4,T6'`): Kiểm tra thời điểm sáng sớm trước 07:00 theo giờ Việt Nam để bắt bản sai lấy ngày theo giờ UTC (khi đó UTC vẫn là 06/12 nên sẽ trả về `T1,T2`).
- **C 10:00 31/12** (`'T7'`): Kiểm tra ngày cuối tháng kiêm cuối năm để bắt bản sai tính ngày mai bằng cách cộng 1 trực tiếp vào số ngày (`2026-12-32`) khiến bỏ sót việc T7 có hạn `2027-01-01`.
- **D 09:00 10/12** (`''`): Kiểm tra thời điểm không có việc nào đến hạn hôm nay hoặc ngày mai để đảm bảo hàm trả về rỗng và không lấy nhầm việc quá hạn, việc tương lai xa hay việc có `due: null` (T8).
- **E 23:30 06/12** (`'T1,T2'`): Kiểm tra thời điểm sát nửa đêm để bắt bản sai đổi sang UTC ở múi giờ âm (như New York đã sang ngày 07/12) hoặc so sánh mốc giờ thay vì so sánh theo ngày địa phương.
