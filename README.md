🎮 Game Monetization A/B Testing: Balancing Ad Revenue and IAP
📌 Bối cảnh dự án (Business Context)
Trong ngành công nghiệp Mobile Game (cụ thể là dòng game Puzzle Match-3), việc cân bằng giữa trải nghiệm người dùng (UX) và doanh thu (Monetization) là bài toán sống còn. Dự án này phân tích kết quả của một chiến dịch A/B Testing nhằm mục tiêu gia tăng Doanh thu Quảng cáo (Ad Revenue) và Giá trị Vòng đời khách hàng (LTV/ARPU) trong 2 ngày đầu tiên (Day 0 & Day 1).

🧪 Thiết kế Thử nghiệm (A/B Test Design)
Tập người dùng mới được chia làm 2 nhóm để kiểm chứng tần suất hiển thị quảng cáo (Interstitial Ads):

Variant A (Control - Cooldown 2 phút): Hiển thị quảng cáo sau khi hoàn thành level, nhưng có khoảng nghỉ (cooldown) bắt buộc 2 phút giữa 2 lần hiển thị.

Variant B (Treatment - Aggressive): Hiển thị quảng cáo liên tục và dồn dập ngay sau khi hoàn thành mỗi level (không có thời gian chờ).

Mục tiêu phân tích: Đánh giá xem việc ép tần suất quảng cáo (Variant B) có thực sự mang lại Total ARPU cao hơn Variant A hay không, và tác động của nó lên nguồn thu cốt lõi từ việc bán vật phẩm (IAP) là như thế nào.

🛠️ Công cụ & Công nghệ (Tech Stack)
Ngôn ngữ: Python 3

Xử lý dữ liệu: pandas, numpy

Trực quan hóa: matplotlib, seaborn

Kiểm định Thống kê: scipy.stats (Chi-Square SRM Check, Welch's T-Test, Mann-Whitney U Test)

📂 Cấu trúc Repository (Repository Structure)
Dự án được chia thành 2 luồng công việc (Pipelines) tuyến tính:

01_Data_Processing.ipynb: Tiền xử lý dữ liệu thô từ log hệ thống (Event-based logs). Map giá vật phẩm, quy đổi doanh thu quảng cáo (eCPM), gộp nhóm tính toán LTV/ARPU và nhóm thử nghiệm cho từng User_ID.

02_EDA_and_Statistical_Testing.ipynb: Phân tích khám phá (EDA), kiểm tra tính hợp lệ của mẫu (SRM), phát hiện ngoại lệ (Whales), trực quan hóa hành vi tiêu dùng và chạy các thuật toán kiểm định tham số/phi tham số để chốt kết quả A/B Test.