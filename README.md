# Phân tích Giỏ hàng & Hành vi Mua sắm Khách hàng (Market Basket Analysis)

Dự án khai phá dữ liệu giao dịch bán lẻ nhằm phát hiện các sản phẩm thường được mua cùng nhau, phân tích xu hướng doanh thu theo nhân khẩu học – thời gian, và đề xuất chiến lược bán chéo (Cross-selling) bằng ba thuật toán **Apriori**, **FP-Growth** và **ECLAT**.

> **Học phần:** Kinh doanh thông minh — Trường Kinh tế, Đại học Công nghiệp Hà Nội (2026)  
> **Vai trò cá nhân :** Chạy code mô hình & phân tích insight bán hàng

---

## 1. Bối cảnh & Mục tiêu bài toán

Doanh nghiệp bán lẻ sở hữu lượng lớn dữ liệu hóa đơn hằng ngày nhưng mới dừng ở mức lưu trữ quản lý, chưa khai thác được mối liên hệ giữa các mặt hàng trong cùng một giỏ hàng. Dự án hướng tới 3 mục tiêu chính:
- Khám phá hành vi mua sắm (EDA) theo sản phẩm, thời gian, kích thước giỏ hàng và chân dung khách hàng.
- Áp dụng và so sánh hiệu năng 3 thuật toán khai phá luật kết hợp (**Apriori**, **FP-Growth**, **ECLAT**) trên cùng tập dữ liệu.
- Chuyển hóa các luật kết hợp có độ tin cậy cao thành khuyến nghị đóng gói combo, trưng bày và tối ưu giá trị đơn hàng trung bình (AOV).

---

## 2. Dữ liệu & Tiền xử lý

- **Tập dữ liệu:** `master_clean.csv` (AdventureWorks Sales Data) gồm **23.935 giao dịch** và **14 thuộc tính** (`OrderDate`, `OrderNumber`, `CustomerKey`, `Gender`, `MaritalStatus`, `AnnualIncome`, `EducationLevel`, `Occupation`, `HomeOwner`, `ProductKey`, `ProductName`, `ProductPrice`, `OrderQuantity`, `Age`).
- **Làm sạch & Biến đổi dữ liệu:**
  - Kiểm tra trùng lặp, xử lý giá trị khuyết thiếu bằng giá trị xuất hiện nhiều nhất (Mode), chuẩn hóa định dạng ngày và kiểu dữ liệu.
  - Tạo đặc trưng mới (*Feature Engineering*): `TotalAmount`, `AgeGroup` (Young / Middle / Old), `IncomeLevel` (Low / Medium / High) và `BasketSize` (trung bình **2,24 sản phẩm/đơn**, trung vị **2**, tối đa **8**).
  - Gom nhóm theo mã đơn hàng (`OrderNumber`) và chuyển đổi sang ma trận nhị phân **One-Hot Encoding** làm đầu vào cho mô hình.



---

## 3. Công cụ & Công nghệ sử dụng

- **Ngôn ngữ:** Python
- **Thư viện:** `pandas`, `matplotlib`, `seaborn`, `mlxtend` (Apriori, FP-Growth, Association Rules) & cài đặt thuật toán ECLAT
- **Môi trường:** Jupyter Notebook (`.ipynb`)

---

## 4. Kết quả thực nghiệm & So sánh mô hình

Thiết lập ngưỡng chung cho cả 3 thuật toán: **Minimum Support = 0,02** và **Minimum Confidence = 0,50**.

| Thuật toán | Thời gian chạy (giây) | Số Frequent Itemsets | Số Luật kết hợp | Support TB | Confidence TB | Lift TB |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Apriori** | **0,0340** | 37 | 8 | 0,0362 | 0,7205 | 8,547 |
| **FP-Growth** | 0,8402 | 37 | 8 | 0,0362 | 0,7205 | 8,547 |
| **ECLAT** | 7,0587 | 37 | 8 | 0,0363 | 0,7205 | 8,547 |

- Cả 3 thuật toán đều tìm ra cùng **37 tập mục phổ biến** và **8 luật kết hợp** chất lượng tương đương (Confidence trung bình **72,05%**, Lift trung bình **8,55**).
- **Apriori** đạt tốc độ nhanh nhất (**0,034 giây**) trên quy mô dữ liệu hiện tại, trong khi **FP-Growth** phù hợp hơn khi mở rộng lên tập dữ liệu rất lớn nhờ cấu trúc cây nén FP-Tree.



---

## 5. Chi tiết 8 Luật kết hợp khai phá được

| STT | Sản phẩm điều kiện (Antecedent) | Sản phẩm mua kèm (Consequent) | Support | Confidence | Lift |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 1 | Touring Tire | Touring Tire Tube | 0,0276 | **85,51%** | **15,90** |
| 2 | Touring Tire Tube | Touring Tire | 0,0276 | 51,30% | **15,90** |
| 3 | HL Road Tire | Road Tire Tube | 0,0248 | 68,12% | 7,48 |
| 4 | ML Road Tire | Road Tire Tube | 0,0221 | 61,94% | 6,80 |
| 5 | HL Mountain Tire | Mountain Tire Tube | 0,0371 | 69,77% | 5,80 |
| 6 | ML Mountain Tire | Mountain Tire Tube | 0,0309 | 67,83% | 5,64 |
| 7 | Road Bottle Cage | Water Bottle - 30 oz. | 0,0567 | **87,95%** | 5,55 |
| 8 | Mountain Bottle Cage | Water Bottle - 30 oz. | **0,0632** | 83,98% | 5,30 |



## 6. Phát hiện chính (Business Insights)

- **Sản lượng vs. Doanh thu:** Phụ kiện giá thấp như *Water Bottle - 30 oz.* (~3.400 sản phẩm), *Patch Kit/8 Patches* và *Mountain Tire Tube* (>2.500 sản phẩm) dẫn đầu về số lượng; trong khi các dòng xe đạp hoàn chỉnh như *Mountain-200* và *Road-250* là nguồn đóng góp doanh thu chủ lực.
- **Chân dung khách hàng:** Nhóm khách hàng đã kết hôn (`M`), trình độ `Bachelor's`, nhóm nghề `Professional`, đã sở hữu nhà (`Y`) và nhóm tuổi `Old` có mức đóng góp doanh thu cao hơn rõ rệt. Doanh thu tăng trưởng mạnh vào giai đoạn cuối năm (tháng 10–12).
- **Cơ hội bán chéo rõ nét:** Khách hàng mua lốp xe (*Touring / Road / Mountain Tire*) có xác suất mua kèm ruột xe tương ứng từ **61,9% – 85,5%**; khách hàng mua giá đỡ bình nước (*Bottle Cage*) có tới **84% – 88%** khả năng mua kèm bình nước *Water Bottle - 30 oz.*.

---

## 7. Khuyến nghị kinh doanh

1. **Đóng gói Combo bán chéo:** Tạo gói ưu đãi cặp sản phẩm bổ trợ trực tiếp (*Lốp + Ruột xe*, *Giá đỡ bình nước + Bình nước*) để tăng giá trị trung bình mỗi đơn hàng (AOV).
2. **Tối ưu trưng bày & Gợi ý sản phẩm:** Đặt các mặt hàng có Lift cao gần nhau tại quầy kệ và tích hợp tính năng *"Thường được mua cùng nhau"* trên trang bán hàng trực tuyến.
3. **Quản trị tồn kho & Chiến dịch Q4:** Duy trì tồn kho an toàn cho nhóm phụ kiện thay thế có tần suất mua cao và đẩy mạnh marketing cá nhân hóa vào mùa cao điểm cuối năm (tháng 10–12).

---

## 8. Cấu trúc thư mục

```text
├── images/                   # Ảnh biểu đồ EDA, so sánh mô hình và chỉ số Lift
│   ├── eda_overview.png
│   ├── model_runtime.png
│   └── apriori_lift.png
├── KDTM_Nhom3.ipynb          # Notebook tiền xử lý, EDA, chạy mô hình Apriori / FP-Growth / ECLAT
├── master_clean.csv          # Tập dữ liệu đã làm sạch (23.935 giao dịch, 14 thuộc tính)
├── Bao_cao_KDTM_Nhom3.docx   # Báo cáo chi tiết kết quả nghiên cứu
└── README.md                 # Tài liệu tổng quan dự án
