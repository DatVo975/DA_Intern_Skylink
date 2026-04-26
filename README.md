🎮 Game Monetization A/B Testing: Balancing Ad Revenue and IAP
📌 Bối cảnh dự án (Business Context)
Trong ngành công nghiệp Mobile Game (cụ thể là dòng game Puzzle Match-3), việc cân bằng giữa trải nghiệm người dùng (UX) và doanh thu (Monetization) là bài toán sống còn. Dự án này phân tích kết quả của một chiến dịch A/B Testing nhằm mục tiêu gia tăng Doanh thu Quảng cáo (Ad Revenue) và Giá trị Vòng đời khách hàng (LTV/ARPU) trong 2 ngày đầu tiên (Day 0 & Day 1).

🧪 Thiết kế Thử nghiệm (A/B Test Design)
Tập người dùng mới được chia làm 2 nhóm để kiểm chứng tần suất hiển thị quảng cáo (Interstitial Ads):

Variant A (Control - Cooldown 2 phút): Hiển thị quảng cáo sau khi hoàn thành level, nhưng có khoảng nghỉ (cooldown) bắt buộc 2 phút giữa 2 lần hiển thị.

Variant B (Treatment - Aggressive): Hiển thị quảng cáo liên tục và dồn dập ngay sau khi hoàn thành mỗi level (không có thời gian chờ).

📊 Dashboard Visualization
Hệ thống Dashboard được xây dựng để trực quan hóa toàn bộ hành vi tiêu dùng và hiệu suất tài chính của hai nhóm thử nghiệm.

1. Financial Impact
![Financial_Impact.png](/Images/Dashboard1.png)

2. Behavioral Impact
![Behavioral_Impact.png](/Images/Dashboard2.png)

🛠️ Công cụ & Công nghệ (Tech Stack)
Phân tích: Python 3 (pandas, numpy, scipy.stats)

Trực quan hóa: matplotlib, seaborn

BI Tool: Power BI (Dùng để thiết kế Dashboard báo cáo cuối cùng)

📂 Cấu trúc Repository (Repository Structure):

01_Data_Processing.ipynb: Tiền xử lý dữ liệu thô, chuẩn hóa eCPM và gộp nhóm User.

02_EDA_and_Statistical_Testing.ipynb: Kiểm định thống kê (Welch's T-Test, Mann-Whitney U) và EDA.

Data Intern.pbix: File báo cáo Power BI chi tiết (Chứa các dashboard tương tác).

/images: Thư mục chứa hình ảnh các dashboard.