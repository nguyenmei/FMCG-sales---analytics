# 🛒 Dự Án Phân Tích Dữ Liệu Bán Hàng Siêu Thị - FMCG Sales Analysis

## 📌 1. Bối Cảnh Dự Án (Project Background)
* Trong ngành bán lẻ và hàng tiêu dùng nhanh (FMCG), việc bóc tách dữ liệu giao dịch đóng vai trò sống còn để tối ưu hóa chi phí vận hành và nâng cao biên lợi nhuận. Dự án này tập trung phân tích hoạt động của một **chuỗi siêu thị FMCG đa quốc gia**, chuyên phân phối các ngành hàng thiết yếu bao gồm: đồ uống, gia vị, bánh kẹo, sữa, ngũ cốc, thịt, nông sản, hải sản và các mặt hàng tiêu dùng nhanh khác.
* Mạng lưới của chuỗi trải dài trên **hơn 200 thành phố thuộc gần 210 quốc gia** (theo hệ thống mã địa lý nội bộ), phục vụ hệ thống phân phối lớn và tập khách hàng thân thiết lên đến **gần 100.000 khách hàng cá nhân** đăng ký thẻ thành viên. Danh mục sản phẩm hiện tại (Catalog) đang vận hành **452 SKU thuộc 11 ngành hàng**, dưới sự xử lý giao dịch trực tiếp từ đội ngũ **23 nhân viên thu ngân chủ lực**.
* **Phạm vi dữ liệu:** Dự án xử lý một Snapshot gồm **4 tháng giao dịch năm 2018** (giai đoạn từ 01/2018 đến 05/2018). Đây là lát cắt dữ liệu khổng lồ với quy mô **khoảng 6,75 triệu dòng bán hàng (records)**, ghi lại chi tiết từng line-item của mỗi hóa đơn. Tập dữ liệu này được trích xuất đặc biệt nhằm phục vụ cho chiến dịch tối ưu hóa vận hành và cấu trúc lại bài toán kinh doanh trong quý kế tiếp.

---

## 🎯 2. Mục Tiêu Dự Án (Project Objectives)
* **Toàn cảnh Kinh doanh:** Đánh giá tổng quan hiệu suất doanh thu thực tế sau chiết khấu (đạt hơn **\$4.33 tỷ đô**) và số lượng đơn hàng (hơn **6.75 triệu đơn**) qua dòng thời gian 4 tháng nhằm tìm ra các điểm nghẽn hoặc xu hướng biến động định kỳ.
* **Tối ưu Danh mục & Thuộc tính Sản phẩm:** Phân tích hiệu suất của **452 SKU thuộc 11 ngành hàng** theo sản lượng và doanh số. Đánh giá sâu đóng góp của các nhóm phân loại (`High`, `Medium`, `Low Class`) để cơ cấu lại danh mục tồn kho.
* **Phân khúc & Thấu hiểu Khách hàng:** Ứng dụng mô hình **RFM (Recency, Frequency, Monetary)** trên tệp gần 100.000 thành viên nhằm phân loại rõ nhóm khách hàng cốt lõi (`Loyal`, `Cannot Lose Them`) và các nhóm có dấu hiệu rời bỏ (`At Risk`, `Hibernating`).
* **Đánh giá Hiệu suất Nhân sự:** Thẩm định năng lực, tính ổn định và xu hướng doanh số đóng góp từ **23 nhân viên thu ngân chủ lực** qua chuỗi thời gian để tối ưu ca kíp và định biên nhân sự.
* **Quản trị Vùng miền:** Xác định các khu vực/thành phố trọng điểm (như `Tucson`) tạo ra giá trị cao, tách biệt với các vùng đang lạm dụng chiết khấu để bảo vệ biên lợi nhuận.
* **Chuyển hóa Insights thành Hành động:** Đề xuất danh sách nhiệm vụ (Task list) hành động cụ thể cho các phòng ban Marketing, Operations, và Product Team.

---

## 🛠️ 3. Công Cụ Sử Dụng (Tech Stack)
* **Ngôn ngữ lập trình chính:** `Python`
* **Xử lý & Tính toán dữ liệu lớn:** `NumPy` và `Pandas` (giúp tối ưu hóa vector/ma trận để xử lý mượt mà snapshot gần 6.75 triệu dòng dữ liệu line-item).
* **Trực quan hóa dữ liệu (Data Visualization):** `Matplotlib` (kết hợp với `Seaborn`) để vẽ các biểu đồ phân phối, biểu đồ xu hướng theo thời gian, ma trận tương quan và biểu đồ phân vị cho mô hình RFM.

---

## 📊 4. Insights Chiến Lược (Strategic Insights)

### 📈 4.1. Hiệu Suất Kinh Doanh & Điểm Nghẽn Danh Mục (452 SKU / 11 Ngành Hàng)
* **Bức tranh tổng quan:** Toàn hệ thống ghi nhận tổng doanh thu thực tế sau chiết khấu là **\$4,332,445,646** từ **6,758,125 đơn hàng**. Tỷ trọng doanh thu giữa các ngành hàng giữ mức chạy song song và cực kỳ ổn định qua các tháng, không có sự đột biến đột ngột.
* **Nhóm Trụ cột (Ngôi sao):** Ngành hàng Bánh kẹo (`Confections` luôn dẫn đầu với tỷ trọng `>12.8%`), theo sau sát sao bởi Thịt (`Meat`) và Gia cầm (`Poultry`). Đây là 3 nhóm tạo ra giá trị kinh doanh lớn nhất.
* **Nhóm Kém hiệu quả:** Đồ uống (`Beverages`), Sữa (`Dairy`), Hải sản (`Seafood`), Ngũ cốc (`Grain`), và Giáp xác (`Shellfish`) có doanh thu thấp hơn hẳn.
* **Nghịch lý "Bán lấy số lượng":** Các ngành hàng như `Seafood`, `Shellfish`, `Grain`, `Dairy`, và `Beverages` đang rơi vào tình trạng lượng bán ra (sản lượng) rất cao nhưng doanh thu thực tế mang lại rất thấp. Nguyên nhân cốt lõi là do sản phẩm đang bị áp mức chiết khấu quá sâu hoặc định giá chưa tối ưu, gây lãng phí lớn chi phí vận hành kho vận.
* **Insights từ thuộc tính phân loại (Class):** Nhóm `High Class` mang lại doanh thu cao nhất (`33.8%`) mặc dù sản lượng tiêu thụ là thấp nhất (`31.7%`) — chứng minh khả năng tạo giá trị tốt nhất trên mỗi SKU. Ngược lại, nhóm `Medium Class` chiếm sản lượng bán ra lớn nhất (`34.5%`) nhưng lại có tỷ trọng đóng góp doanh thu thấp nhất (`32.6%`).

### 👥 4.2. Chân Dung Khách Hàng (Tệp 100.000 Thành Viên) & Thu Ngân
* **Giỏ hàng quy mô lớn:** Chỉ số giá trị đơn hàng trung bình (AOV) đạt mức rất cao **\$641.08** với kích thước giỏ hàng trung bình là **13 sản phẩm/đơn hàng**, cho thấy hành vi mua sắm tập trung hoặc phân phối số lượng lớn của tệp khách hàng.
* **Phân khúc RFM:** Nhóm khách hàng `Cannot Lose Them` và `Loyal` là bệ đỡ doanh thu ổn định cho chuỗi nhờ tần suất và giá trị vượt trội. Tuy nhiên, nhóm `At Risk` (Rủi ro rời bỏ) đang chiếm số lượng lớn nhưng giá trị đơn hàng giảm dần, báo động sự sụt giảm gắn kết với thương hiệu.
* **Hiệu suất Thu ngân:** Doanh số xử lý từ 23 nhân viên thu ngân chủ lực có sự biến động đồng đều và có xu hướng giảm đồng loạt vào tháng 5/2018, cho thấy sự ảnh hưởng từ yếu tố vận hành chung của hệ thống hoặc tính mùa vụ của thị trường chứ không do năng lực cá nhân.

### 🗺️ 4.3. Quản Trị Địa Lý
* Doanh thu phân bổ khá cân bằng giữa các khu vực địa lý, dẫn đầu bởi các thành phố trọng điểm như `Tucson`.
* **Phân tách rõ ma trận chiến lược:** Vùng "Ngôi sao" có doanh thu tốt và AOV cao đối lập hoàn toàn với nhóm vùng "Cần tối ưu" — nơi tạo ra doanh thu bề nổi lớn nhưng biên lợi nhuận bị bào mòn do lạm dụng chương trình giảm giá và chiết khấu.

---

## 🚀 5. Khuyến Nghị Chiến Lược (Strategic Recommendations)

### 📣 1. MARKETING TEAM
* **Tập trung ngân sách:** Ưu tiên dồn ngân sách quảng cáo và đẩy mạnh các chiến dịch combo/bán chéo (Bundling) tập trung hoàn toàn vào 3 ngành hàng chủ lực: `Confections`, `Meat`, và `Poultry`.
* **Cá nhân hóa theo phân khúc RFM:**
  * Thiết lập đặc quyền VIP và ưu đãi độc quyền để giữ chân nhóm `Loyal` và `Cannot Lose Them` trong tệp 100.000 thành viên.
  * Triển khai các chiến dịch tái kích hoạt tự động (Re-engagement Automation) chi phí thấp hướng tới nhóm `At Risk` và `Hibernating` nhằm kéo họ quay lại luồng giao dịch.

### ⚙️ 2. OPERATIONS TEAM
* **Điều tiết kho vận thông minh:** Tối ưu hóa chuỗi cung ứng và ưu tiên vị trí trưng bày, lưu kho tại các thành phố trọng điểm đóng góp doanh thu lớn (như `Tucson`). Tuyệt đối không dàn trải nguồn lực logistics cho các khu vực thuộc nhóm "Cần tái cấu trúc" (doanh thu kém, hiệu quả kinh doanh thấp).
* **Quản trị ca kíp thu ngân:** Rà soát lại quy trình vận hành và xu hướng sụt giảm doanh số vào tháng 5/2018 của đội ngũ 23 thu ngân để điều chỉnh ca kíp phù hợp với lưu lượng khách hàng thực tế.

### 📦 3. PRODUCT TEAM (QUẢN TRỊ DANH MỤC SẢN PHẨM)
* **Xử lý điểm nghẽn Ngành hàng:** Tiến hành đánh giá lại ngay lập tức chiến lược giá và vị trí quầy kệ đối với ngành hàng Đồ uống (`Beverages`) vì đây đang là "điểm nghẽn" kìm hãm doanh thu tổng.
* **Tái cấu trúc biên lợi nhuận:**
  * Cắt giảm bớt các chương trình chiết khấu không cần thiết đối với các ngành hàng đang bị tình trạng "bán lấy số lượng" nhưng doanh thu thấp (`Seafood`, `Shellfish`, `Grain`).
  * Tận dụng lợi thế kích thước giỏ hàng lớn (Basket size = 13) để thiết kế các gói combo sản phẩm `High Class` đi kèm sản phẩm `Medium Class`, giúp tối ưu hóa doanh thu trên từng SKU và cải thiện biên lợi nhuận tổng thể cho chiến dịch quý tới.
