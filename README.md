# 🎬 Phân tích và tối ưu hoạt động bán vé của rạp chiếu phim

> Làm sạch và hợp nhất dữ liệu bán vé, khách hàng và danh mục phim của **tháng 5/2019** bằng Python, khám phá dữ liệu (EDA), rồi xây dựng **3 bảng điều khiển Tableau** để trả lời: *doanh thu hình thành khi nào, từ ai và từ phim nào, và rạp nên điều chỉnh gì.*

### [▶ Xem bảng điều khiển trên Tableau Public](https://public.tableau.com:9443/views/Cap1_17767981198370/HiuquphimKhngi?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
---

## 📊 Tổng quan 3 bảng điều khiển

Dự án gồm 3 dashboard, cung cấp góc nhìn về hiệu quả kinh doanh, hành vi khách hàng và hiệu suất phim.

### 1. Hiệu quả vận hành bán vé (Sales & Operations)

Phân tích doanh thu, số vé, số đơn hàng và xu hướng bán vé theo thời gian để nhận diện khung giờ kinh doanh trọng điểm.

![Bảng điều khiển vận hành bán vé](images/dashboard1_van_hanh_ban_ve.png)

### 2. Hành vi khách hàng (Customer Behavior)

Khám phá đặc điểm mua vé, tần suất giao dịch, giá trị đơn hàng và mức độ đóng góp doanh thu của từng nhóm khách hàng.

![Bảng điều khiển hành vi khách hàng](images/dashboard2_hanh_vi_khach_hang.png)

### 3. Hiệu suất phim (Movie Performance)

Đánh giá doanh thu và số vé bán ra theo phim, thể loại nhằm nhận diện những bộ phim đóng góp lớn vào kết quả kinh doanh.

![Bảng điều khiển hiệu suất phim](images/dashboard3_hieu_suat_phim.png)

## 📖 Mục lục

1. [📌 Tóm tắt điều hành](#tom-tat)
2. [📖 Bối cảnh và dữ liệu](#boi-canh)
3. [🧹 Tiền xử lý dữ liệu](#tien-xu-ly)
4. [🔎 Khám phá dữ liệu (EDA)](#eda)
5. [🕵️ Các phát hiện cốt lõi](#phat-hien)
6. [📊 Hệ thống 3 bảng điều khiển](#bang-dieu-khien)
7. [📈 Khuyến nghị ưu tiên](#khuyen-nghi)
8. [⚠️ Hạn chế](#han-che)
9. [🤗 Kỹ năng thể hiện](#ky-nang)

<a id="tom-tat"></a>
## 📌 1. Tóm tắt điều hành

Trong tháng 5/2019, rạp ghi nhận **1,68 tỷ đồng doanh thu** từ **35.378 vé** và **14.598 đơn hàng**. Giá vé gần như đồng nhất nên doanh thu mỗi đơn chủ yếu do **số vé mỗi đơn** quyết định; vì vậy muốn tăng doanh thu cần tác động vào **lưu lượng khách, giờ chiếu, giữ chân khách và cơ cấu phim**, không phải giá vé.

| # | Phát hiện | Bằng chứng chính | Hướng xử lý đề xuất |
|---|---|---|---|
| 1 | **Doanh thu dồn vào giờ vàng và cuối tuần** | Khung 18h–21h tạo 45,56% doanh thu; cuối tuần cao hơn ngày thường khoảng 64% mỗi ngày; giá trị đơn trung bình không khác biệt giữa hai nhóm ngày (p = 0,59) | Sắp xếp lịch chiếu theo bản đồ nhiệt thứ × khung giờ |
| 2 | **Giá trị khách hàng rất lệch** | 1,24% khách mua từ 8 đơn trở lên tạo 52,16% doanh thu; 62,08% khách chỉ mua một đơn nhưng chỉ tạo 19,18% doanh thu | Chương trình khách hàng thân thiết theo tầng, tập trung nhóm mua 2–3 đơn |
| 3 | **Doanh thu dồn vào vài phim** | 5 phim đầu bảng tạo 75,58% doanh thu; 10 phim đầu tạo 91,82% | Quản trị danh mục phim theo vai trò, không chỉ theo số lượng |
| 4 | **Thể loại kéo doanh thu khác thể loại giữ chân khách** | Kinh dị và hành động – khoa học viễn tưởng dẫn đầu doanh thu; tâm lý – tình cảm dẫn đầu tần suất quay lại | Cân bằng lịch chiếu giữa phim kéo doanh thu và phim kéo khách quay lại |
| 5 | **Khách mua theo cặp nhưng phần lớn chọn ghế đơn** | 58% đơn có đúng 2 vé; ghế đơn áp đảo ghế đôi ở mọi thể loại | Thử gói mua theo cặp và chọn ghế liền kề |
| 6 | **Bán kèm bắp nước gần như chưa khai thác** | Chỉ 0,62% đơn có bắp nước (cần thống nhất cách đo, xem mục Hạn chế) | Thử bộ vé kèm bắp nước theo ngữ cảnh, đo lại sau thử nghiệm |

<a id="boi-canh"></a>
## 📖 2. Bối cảnh và dữ liệu

Tệp dữ liệu gốc `Movie_Data2023.xlsx` gồm bốn bảng tính. Ba bảng đầu là nguồn để làm sạch và phân tích; bảng thứ tư là bảng tổng hợp hành vi xem phim có sẵn.

| Bảng | Kích thước gốc | Mỗi dòng là | Vai trò |
|---|---|---|---|
| `DulieuBanVe` | 35.474 × 15 | Một vé | Doanh thu, số vé, nhân viên, phòng chiếu, phim, bắp nước |
| `DulieuKH` | 35.474 × 10 | Một bản ghi khách hàng (một khách có thể lặp nhiều dòng) | Tuổi, giới tính, địa chỉ |
| `DulieuPhim` | 60 × 12 | Một phim | Bảng tham chiếu (thể loại, quốc gia, phân loại độ tuổi) |
| `Result - Hành vi xem phim` | 9.049 × 24 | Một bản ghi hành vi xem phim | Bảng tổng hợp có sẵn (kênh online/offline, khung giờ, tần suất mua) |

| Chỉ số (tháng 5/2019) | Giá trị |
|---|---|
| Doanh thu | 1,68 tỷ đồng (khoảng 56,08 triệu đồng mỗi ngày) |
| Vé bán ra / đơn hàng | 35.378 / 14.598 |
| Giá trị đơn trung bình | 115.240 đồng (trung vị 90.000 đồng); 2,42 vé mỗi đơn |
| Khách hàng | 4.479 khách duy nhất sau làm sạch; 4.451 khách phát sinh giao dịch |
| Phim đang chiếu / phim trong bảng tham chiếu | 19 / 60 |

<a id="tien-xu-ly"></a>
## 🧹 3. Tiền xử lý dữ liệu

Toàn bộ mã nằm trong [`notebooks/01_tien_xu_ly_va_eda.ipynb`](notebooks/01_tien_xu_ly_va_eda.ipynb).

```mermaid
flowchart LR
  A["DulieuBanVe<br/>35.474 dòng"] --> C["Bỏ 96 dòng thiếu mã hóa đơn<br/>chuẩn hóa kiểu dữ liệu<br/>→ 35.378 dòng"]
  B["DulieuKH<br/>35.474 dòng"] --> D["Giữ 1 dòng đầy đủ nhất mỗi khách<br/>làm sạch tuổi<br/>→ 4.479 khách"]
  C --> E["LEFT JOIN theo customercode<br/>kiểm tra quan hệ nhiều – một"]
  D --> E
  E --> F["Bảng hợp nhất<br/>35.378 dòng × 21 cột"]
  P["DulieuPhim<br/>60 phim"] --> G["Chuẩn hóa, dịch và gán<br/>thể loại chính theo quy tắc ưu tiên"]
  F --> H["EDA + 3 bảng điều khiển Tableau"]
  G -. "bảng tham chiếu" .-> H
```

### 3.1 Kiểm tra chất lượng dữ liệu ban đầu

| Bảng | Vấn đề phát hiện | Cách xử lý |
|---|---|---|
| `DulieuBanVe` | 96 dòng thiếu đồng thời mã hóa đơn, ngày bán, tổng tiền và bắp nước; 1 mã vé bị trùng; không có dòng trùng toàn bộ | Loại 96 dòng lỗi (0,27%) → còn 35.378 dòng. Mã vé trùng được ghi nhận, chưa loại vì chỉ 1 trên 35.378 dòng |
| `DulieuKH` | 30.991 dòng trùng toàn bộ; 30.995 mã khách bị lặp; ba cột trống gần như hoàn toàn (nghề nghiệp và hai cột không tên) | Giữ một dòng đầy đủ thông tin nhất cho mỗi khách → **4.479 khách duy nhất**; bỏ các cột trống |
| `DulieuKH` (tuổi) | Có tuổi bất thường (dưới 10 hoặc trên 80) hoặc thiếu | Tính lại từ ngày sinh (mốc 31/05/2019); nếu vẫn bất thường thì để trống → chỉ **0,7%** thiếu tuổi |
| `DulieuPhim` | Thể loại là chuỗi tiếng Anh nhiều nhãn; thiếu nhẹ đạo diễn (10), quốc gia (7), diễn viên (6) | Tách nhãn, dịch sang tiếng Việt, gán **một thể loại chính** theo quy tắc ưu tiên |
| `Result - Hành vi xem phim` | 1.612 dòng trống, 1.858 dòng trùng | Giữ nguyên làm bảng tham chiếu |

### 3.2 Làm sạch bảng vé

```python
# Chuẩn hóa chuỗi, đưa giá trị rỗng về NaN
for col in ["orderid", "cashier", "customercode", "ticketcode", "time",
            "slot", "film", "slot type", "ticket type", "popcorn"]:
    df_banve[col] = df_banve[col].astype(str).str.strip()
df_banve = df_banve.replace({"nan": np.nan, "None": np.nan, "": np.nan})

# Đổi kiểu dữ liệu
df_banve["saledate"] = pd.to_datetime(df_banve["saledate"], errors="coerce")
df_banve["date"] = pd.to_datetime(df_banve["date"], errors="coerce").dt.date
for col in ["total", "ticket price", "room"]:
    df_banve[col] = pd.to_numeric(df_banve[col], errors="coerce")

# Loại dòng lỗi không có mã hóa đơn, rồi đếm số vé trong mỗi hóa đơn
df_banve_clean = df_banve[df_banve["orderid"].notna()].copy()
df_banve_clean["Số vé/đơn"] = df_banve_clean.groupby("orderid")["ticketcode"].transform("nunique")
```

### 3.3 Làm sạch bảng khách hàng: mỗi khách một dòng, tuổi hợp lệ

```python
# Giữ dòng nhiều thông tin nhất cho mỗi khách
df_kh["_non_null_score"] = df_kh.notna().sum(axis=1)
df_kh["_has_address"] = df_kh["address"].notna().astype(int)
df_kh["_has_website"] = df_kh["Website"].notna().astype(int)

df_kh_clean = (
    df_kh.sort_values(
        by=["customercode", "_non_null_score", "_has_address", "_has_website", "Unnamed: 8"],
        ascending=[True, False, False, False, True])
    .drop_duplicates(subset=["customercode"], keep="first")
    .copy()
)

# Làm sạch tuổi: tuổi ngoài khoảng 10–80 hoặc thiếu thì tính lại từ ngày sinh
reference_date = pd.Timestamp("2019-05-31")
age_from_dob = ((reference_date - pd.to_datetime(df_kh_clean["DOB"], errors="coerce")).dt.days / 365.25).round()

invalid = df_kh_clean["Age"].isna() | (df_kh_clean["Age"] < 10) | (df_kh_clean["Age"] > 80)
df_kh_clean.loc[invalid, "Age"] = age_from_dob[invalid]
invalid = df_kh_clean["Age"].isna() | (df_kh_clean["Age"] < 10) | (df_kh_clean["Age"] > 80)
df_kh_clean.loc[invalid, "Age"] = np.nan
```

### 3.4 Chuẩn hóa thể loại phim

Mỗi phim có thể mang nhiều nhãn (ví dụ *action-adventure, science fiction*). Các nhãn được tách, chuẩn hóa chữ thường, dịch sang tiếng Việt, rồi gán **một thể loại chính** theo quy tắc ưu tiên từ trên xuống, để thống nhất với cách phân loại ở bảng hành vi xem phim:

| Thứ tự | Điều kiện (có nhãn) | Thể loại chính |
|---|---|---|
| 1 | horror, thriller hoặc mystery | Kinh dị |
| 2 | (science fiction hoặc superhero) và action-adventure | Hành động – Khoa học viễn tưởng |
| 3 | fantasy | Thần thoại – Giả tưởng |
| 4 | animation | Hoạt hình – Phiêu lưu |
| 5 | action-adventure | Hành động – Giật gân |
| 6 | comedy, musical, buddy hoặc dance | Hài hước |
| 7 | drama, romance hoặc coming of age | Tâm lý – Tình cảm |
| 8 | family | Tình cảm – Gia đình |
| 9 | các nhãn còn lại | Tài liệu, Tiểu sử, Âm nhạc... |

```python
def map_genre_main(tokens_norm):
    s = set(tokens_norm)
    if any(g in s for g in ["horror", "thriller", "mystery"]):
        return "Kinh Dị"
    if ("science fiction" in s or "superhero" in s) and ("action-adventure" in s):
        return "Hành động - Khoa học Viễn Tưởng"
    if "fantasy" in s:
        return "Thần thoại - Giả tưởng"
    if "animation" in s:
        return "Hoạt hình - Phiêu Lưu"
    if "action-adventure" in s:
        return "Hành động - Giật gân"
    # ... các quy tắc còn lại như bảng trên

df_phim_clean["movie_genre_main"] = df_phim_clean["genre_tokens_norm"].apply(map_genre_main)
```

### 3.5 Hợp nhất bảng vé với bảng khách hàng

```python
df_tu_join = df_banve_clean.merge(
    df_kh_clean,
    on="customercode",
    how="left",        # vé là bảng lõi: giữ toàn bộ giao dịch
    validate="m:1"     # nhiều vé – một khách; báo lỗi nếu khóa khách còn trùng
)
```

| Kiểm tra | Kết quả |
|---|---|
| Số dòng trước và sau khi nối | 35.378 → 35.378 (không nhân bản dòng) |
| Bảng hợp nhất | 35.378 dòng × 21 cột (mã hóa đơn, nhân viên, ngày bán, tổng tiền, mã khách, mã vé, giờ, ghế, phòng, phim, loại ghế, loại vé, giá vé, bắp nước, số vé mỗi đơn, ngày sinh, tuổi, giới tính, địa chỉ, website) |

**Quyết định quan trọng:** cột `total` là giá trị của cả hóa đơn nhưng lặp lại trên từng dòng vé. Cộng trực tiếp sẽ đếm lặp doanh thu, nên mọi chỉ số doanh thu và giá trị đơn đều được tính ở **cấp đơn hàng** (mỗi mã hóa đơn chỉ lấy `total` một lần, xem mục EDA).

### 3.6 Lưu ý khi công bố dữ liệu

Dữ liệu gốc có thông tin cá nhân (ngày sinh, địa chỉ, tên nhân viên bán vé, mã khách). Trước khi đưa lên repo công khai nên ẩn danh, ví dụ:

```python
import hashlib
def an_danh(x):
    return hashlib.sha256(str(x).encode()).hexdigest()[:10] if pd.notna(x) else x

df_da_join = df_da_join.drop(columns=["Ngày sinh", "Địa chỉ", "Website"])
for col in ["Mã", "Nhân viên bán", "Mã hóa đơn"]:
    df_da_join[col] = df_da_join[col].apply(an_danh)
```

<a id="eda"></a>
## 🔎 4. Khám phá dữ liệu (EDA)

![Khám phá dữ liệu bán vé tháng 5/2019](images/eda_tong_quan.png)

```python
# Cấp đơn hàng: mỗi mã hóa đơn chỉ lấy tổng tiền một lần
orders_eda = df_banve_clean.groupby("orderid").agg(
    total=("total", "first"),
    n_tickets=("ticketcode", "count"),
    date=("date", "first"),
).reset_index()
orders_eda["date"] = pd.to_datetime(orders_eda["date"], errors="coerce")
orders_eda["is_weekend"] = orders_eda["date"].dt.dayofweek >= 5

# Giá trị đơn trung bình và trung vị
aov = orders_eda["total"] / 1000
print(aov.mean(), aov.median())

# Số vé mỗi đơn
vc = orders_eda["n_tickets"].value_counts().sort_index()
print(vc[2] / len(orders_eda))

# So sánh giá trị đơn: cuối tuần và trong tuần
wkd = orders_eda[orders_eda["is_weekend"]]["total"] / 1000
wkn = orders_eda[~orders_eda["is_weekend"]]["total"] / 1000
_, p_val = sp.ttest_ind(wkd, wkn)

# Tương quan số vé và giá trị đơn
r_val = orders_eda["n_tickets"].corr(orders_eda["total"])
```

| # | Biểu đồ | Kết quả | Ý nghĩa |
|---|---|---|---|
| 1 | Tỷ lệ thiếu dữ liệu | Tuổi 0,7%; giới tính 0%; bắp nước 0% (sau làm sạch) | Đủ tin cậy để phân tích nhân khẩu học |
| 2 | Phân phối giá trị đơn | Trung bình khoảng 115 nghìn, trung vị 90 nghìn; đuôi phải dài tới gần 2 triệu | Phân phối lệch phải: một số đơn lớn kéo trung bình lên, nên dùng trung vị để mô tả đơn "điển hình" |
| 3 | Số vé mỗi đơn | Đơn 2 vé chiếm **58%** (khoảng 8.500 đơn), sau đó là 1 vé, 3 vé, 4 vé | Khách chủ yếu đi theo cặp |
| 4 | Giá trị đơn: trong tuần so với cuối tuần | Không khác biệt có ý nghĩa thống kê (kiểm định t, p = 0,5943) | Chênh lệch doanh thu giữa hai nhóm ngày đến từ **số đơn (lưu lượng)**, không phải chi tiêu mỗi đơn |
| 5 | Phân phối tuổi khách | Trung bình 23,0, trung vị 22 (n = 4.446); tập trung ở khoảng 18–28 tuổi | Tệp khách trẻ, nhiều học sinh – sinh viên |
| 6 | Số vé và giá trị đơn | Hệ số tương quan Pearson **r = 0,963**; điểm gần như nằm trên một đường thẳng | Giá vé gần như đồng nhất, nên giá trị đơn gần như bằng số vé nhân giá vé (trung vị 90 nghìn tương ứng đơn 2 vé, suy ra khoảng 45 nghìn mỗi vé) |

**Kết luận từ EDA:** đòn bẩy doanh thu không nằm ở giá vé hay chi tiêu mỗi đơn mà ở **số đơn và số vé mỗi đơn**. Phần phân tích bằng Tableau ở các mục sau vì thế tập trung vào *thời điểm, nhóm khách và phim nào kéo được lưu lượng*.

<a id="phat-hien"></a>
## 🕵️ 5. Các phát hiện cốt lõi

### 5.1 Doanh thu dồn vào giờ vàng và cuối tuần

| Khung giờ | Doanh thu | Tỷ trọng |
|---|---:|---:|
| Tối (18h–21h) | 766,5 triệu | **45,56%** |
| Chiều (15h–17h) | 371,1 triệu | 22,06% |
| Trưa (12h–14h) | 265,0 triệu | 15,75% |
| Sáng (7h–11h) | 197,2 triệu | 11,72% |
| Đêm muộn (22h trở đi) | 82,5 triệu | 4,90% |

- Cuối tuần đạt **79,37 triệu/ngày**, ngày thường **48,27 triệu/ngày** (cao hơn khoảng 64%). Ngày cao nhất 11/05 đạt 97,6 triệu; ngày thấp nhất 03/05 chỉ 7,4 triệu, chênh hơn 13 lần.
- Ô mạnh nhất trên bản đồ nhiệt là **Chủ nhật tối (135,3 triệu)** và **Thứ Năm tối (134,9 triệu)**: nhu cầu cuối tuần bắt đầu từ tối thứ Năm.
- Giá trị đơn theo ngày ổn định (khoảng 103–121 nghìn) và không khác biệt giữa ngày thường với cuối tuần (EDA), nên doanh thu lên xuống do **lưu lượng khách**.

**Suy luận và đề xuất thử nghiệm:** ưu tiên phim mạnh vào 19h–21h từ thứ Năm đến Chủ nhật, thử "suất khởi động tuần phim mới" vào tối thứ Năm, và đánh giá lại hiệu quả các suất từ 22h.

### 5.2 Giá trị khách hàng rất lệch

| Phân khúc theo số đơn | % số khách | % doanh thu |
|---|---:|---:|
| Mua một lần (1 đơn) | 62,08% | 19,18% |
| Thỉnh thoảng (2–3 đơn) | 29,63% | 19,05% |
| Thường xuyên (4–7 đơn) | 7,05% | 9,60% |
| **Trung thành (từ 8 đơn)** | **1,24%** | **52,16%** |

- Tệp khách: nữ 54,1% – nam 45,9%; hơn 60% khách ở mọi nhóm tuổi có tần suất mua thấp, nên *giữ chân* là đặc điểm chung của cả tệp khách. Nhóm thanh thiếu niên có tỷ lệ tần suất trung bình cao nhất (31,0%) và sinh viên 29,4%, là hai nhóm có tiềm năng nâng tần suất.
- Nhóm *thỉnh thoảng* (khoảng 30% khách) là vùng chuyển đổi quan trọng nhất: chuyển được một phần sang nhóm thường xuyên sẽ tăng doanh thu mà không cần mở rộng tệp khách.

### 5.3 Doanh thu dồn vào vài phim, thể loại kéo doanh thu khác thể loại giữ chân

- Top 2 phim = 48,54%, top 3 = 59,05%, **top 5 = 75,58%**, top 10 = 91,82% doanh thu. Ở đuôi, nhiều phim chỉ đạt vài triệu đồng, thấp nhất 180 nghìn đồng.

| Thể loại | Doanh thu | Số lần mua trung bình của khách | Vai trò |
|---|---:|---:|---|
| Kinh dị | 449,4 triệu | 2,50 | Kéo doanh thu |
| Hành động – Khoa học viễn tưởng | 431,8 triệu | 2,57 | Kéo doanh thu |
| Hoạt hình – Phiêu lưu | 183,5 triệu | 2,79 | Cân bằng |
| Hành động – Giật gân | 98,7 triệu | 2,86 | Cân bằng |
| Tâm lý – Tình cảm | 58,2 triệu | **3,08** | Kéo khách quay lại |
| Hài hước | 74,7 triệu | 2,59 | Kéo khách quay lại |
| Tình cảm – Gia đình | 47,2 triệu | 2,65 | Kéo khách quay lại |

Thể loại giữ chân tốt nhất **không phải** thể loại có doanh thu cao nhất. Giới tính không cứng nhắc theo thể loại: kinh dị có 1.403 lượt nữ so với 1.051 lượt nam; hành động – khoa học viễn tưởng nữ chiếm 51,23%.

### 5.4 Mua theo cặp nhưng chọn ghế đơn; bán kèm gần như bỏ trống

- Đơn 2 vé chiếm 58% (EDA) và 58,1% giao dịch là mua theo cặp, nhưng **ghế đơn áp đảo ghế đôi** ở mọi thể loại (hành động – khoa học viễn tưởng: 2.332 ghế đơn so với 184 ghế đôi; kinh dị: 2.190 so với 264). Khách đi hai người thường mua hai ghế đơn cạnh nhau.
- Chỉ 0,62% đơn có bắp nước. Tỷ lệ bán kèm không đồng biến với doanh thu vé: nhóm *cuối tuần – trước 17h* có tỷ lệ bán kèm cao nhất, trong khi nhóm doanh thu cao nhất (ngày thường sau 17h) thấp hơn.

### 5.5 Hiệu suất vận hành phân hóa mạnh

- Bốn nhân viên đứng đầu tạo khoảng **54,7%** doanh thu của đội ngũ bán vé; doanh thu bình quân mỗi nhân viên khoảng 112 triệu đồng, giá trị đơn bình quân khoảng 119.548 đồng.
- Phòng 4 hiệu quả nhất, rồi phòng 2, phòng 1, phòng 3; phòng 5 gần như không phát sinh giao dịch.

**Suy luận và đề xuất thử nghiệm:** đánh giá nhân viên bằng cặp chỉ số (doanh thu và giá trị đơn) có điều chỉnh theo ca làm việc; ưu tiên phòng 4 và 2 cho phim chủ lực ở khung đỉnh, và rà soát lý do phòng 5 không hoạt động.

<a id="bang-dieu-khien"></a>
## 📊 6. Hệ thống 3 bảng điều khiển

| # | Bảng điều khiển | Câu hỏi trả lời | Nội dung chính |
|---|---|---|---|
| 1 | **Vận hành bán vé** | Doanh thu hình thành khi nào, ở đâu? | Doanh thu theo ngày và lũy kế; hiệu suất nhân viên (doanh thu × giá trị đơn); bản đồ nhiệt thứ × khung giờ; doanh thu và số vé theo phòng chiếu |
| 2 | **Hành vi khách hàng** | Ai mua, ai quay lại, bán kèm ra sao? | Phân khúc khách theo số đơn; tần suất mua theo nhóm tuổi và thể loại; hiệu quả theo nhóm thời điểm và tỷ lệ bán kèm |
| 3 | **Hiệu quả danh mục phim** | Phim nào và thể loại nào đóng góp? | Doanh thu theo phim (Pareto); tần suất khách theo thể loại; giới tính và loại ghế theo thể loại |


<a id="khuyen-nghi"></a>
## 📈 7. Khuyến nghị ưu tiên

Đây là **các đề xuất thử nghiệm** rút ra từ phát hiện ở mục 5, không phải kết quả đã được chứng minh; tác động cần được đo bằng chỉ số tương ứng và, khi có thể, bằng thử nghiệm có đối chứng.

| Ưu tiên | Đề xuất thử nghiệm | Phát hiện làm căn cứ | Giả định cần kiểm chứng | Chỉ số theo dõi |
|---|---|---|---|---|
| 1 | Sắp xếp lịch chiếu theo bản đồ nhiệt: phim mạnh vào 19h–21h từ thứ Năm đến Chủ nhật, thu gọn suất từ 22h | 18h–21h tạo 45,56% doanh thu; 22h trở đi chỉ 4,90% | Phim mạnh ở khung đỉnh sẽ lấp đầy chỗ thay vì chỉ chuyển khách từ khung khác | Doanh thu và số vé theo khung giờ |
| 2 | Chương trình khách hàng thân thiết theo tầng (khách mới → quay lại lần hai → thường xuyên → trung thành) | 1,24% khách tạo 52,16% doanh thu; 62,08% khách chỉ mua một lần | Ưu đãi lần hai thật sự kéo khách quay lại | Tỷ lệ khách mua từ hai đơn, tần suất mua |
| 3 | Quản trị danh mục phim theo vai trò (kéo doanh thu, cân bằng, kéo khách quay lại) | Top 5 phim = 75,58% doanh thu; thể loại giữ chân khác thể loại kéo doanh thu | Phim giữ chân giúp tăng tần suất chứ không chỉ chia nhỏ khán giả | Doanh thu theo phim, tần suất theo thể loại |
| 4 | Thử bộ vé kèm bắp nước theo ngữ cảnh (ví dụ combo đôi cho phim tình cảm, hài; combo chia sẻ cho phim gia đình) | Bán kèm chỉ 0,62% đơn; tỷ lệ khác nhau theo nhóm thời điểm | Cách đo bán kèm đã thống nhất; khách có nhu cầu mà chưa được mời mua | Tỷ lệ đơn có bắp nước, doanh thu mỗi đơn |
| 5 | Thử gói mua theo cặp và chọn ghế liền kề (không đồng nhất với ghế đôi) | 58% đơn có 2 vé; ghế đơn áp đảo ghế đôi | Khách ngại ghế đôi hoặc chưa biết lựa chọn này | Số vé mỗi đơn, tỷ lệ ghế đôi |
| 6 | Chuẩn hóa đánh giá nhân viên bằng cặp chỉ số (doanh thu, giá trị đơn) theo ca | Bốn nhân viên đứng đầu tạo 54,7% doanh thu; giá trị đơn phân hóa | Chênh lệch do hành vi bán hàng chứ không chỉ do ca làm việc | Giá trị đơn theo nhân viên và ca |

<a id="han-che"></a>
## ⚠️ 8. Hạn chế

- **Dữ liệu chỉ một tháng (05/2019):** chưa kết luận được mùa vụ và xu hướng dài hạn; tháng này có nhiều phim lớn nên có thể mang tính đặc thù.
- **Hai cách đo bán kèm cho kết quả rất khác nhau** (0,62% trên toàn bộ đơn so với khoảng 12–13% theo nhóm thời điểm); cần thống nhất định nghĩa trước khi đặt mục tiêu.
- **Bảng phim không nối được tin cậy với bảng vé theo tên phim**, nên bảng phim chỉ dùng tham chiếu và phân tích thể loại dựa trên nhãn đã chuẩn hóa.
- **Dữ liệu kênh online và offline không nhất quán** giữa các bảng nên chưa dùng làm căn cứ chiến lược.
- **Không có chi phí vận hành** theo suất chiếu, phòng, nhân viên, nên khuyến nghị dựa trên doanh thu và hành vi, chưa phải lợi nhuận biên.
- **Tuổi khách** còn thiếu một phần (0,7%) và một số giá trị được tính lại từ ngày sinh; kiểm định t giả định phân phối gần chuẩn nên chỉ mang tính tham khảo với phân phối lệch phải của giá trị đơn.
- **Tương quan, không phải nhân quả:** các mẫu hình theo giờ, thể loại và nhóm khách mô tả điều đã xảy ra, không chứng minh tác động của can thiệp.

<a id="ky-nang"></a>
## 🤗 9. Kỹ năng thể hiện

- **Làm sạch dữ liệu bằng pandas:** loại dòng lỗi, chuẩn hóa kiểu dữ liệu, loại trùng theo quy tắc "dòng đầy đủ nhất", làm sạch tuổi bằng ngày sinh.
- **Nối dữ liệu có kiểm soát:** nối trái với kiểm tra quan hệ nhiều – một, đối chiếu số dòng trước và sau.
- **Xác định mức chi tiết của dữ liệu:** nhận ra rủi ro đếm lặp doanh thu khi giá trị hóa đơn nằm ở bảng cấp vé và tổng hợp lại ở cấp đơn hàng.
- **Phân tích khám phá và kiểm định:** phân phối, kiểm định t, tương quan Pearson, đọc kết quả có lưu ý về giả định.
- **Chuẩn hóa dữ liệu văn bản:** tách nhãn, dịch thuật ngữ, gán thể loại chính theo quy tắc ưu tiên.
- **Tableau:** thiết kế 3 bảng điều khiển (bản đồ nhiệt, biểu đồ phân tán có đường tham chiếu, Pareto).
- **Tư duy kinh doanh:** chuyển phát hiện thành đề xuất thử nghiệm có căn cứ, giả định và chỉ số theo dõi.

