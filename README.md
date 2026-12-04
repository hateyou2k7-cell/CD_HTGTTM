# Green Wave · Mô phỏng làn sóng xanh trên tuyến 4 giao lộ

Đồ án cuối kỳ môn **Hệ thống giao thông thông minh**, nhóm 2. Ứng dụng Python/Pygame mô phỏng tuyến một chiều A → B → C → D để trả lời câu hỏi: với cùng chu kỳ đèn và cùng lịch xe vào tuyến, thay đổi thời điểm bắt đầu pha xanh ở từng giao lộ ảnh hưởng thế nào đến thời gian hành trình, thời gian chờ và số lần dừng?

## Thành viên và phân công của Nhóm 2

| STT | Họ và tên | MSSV | Vai trò và nội dung phụ trách | Đóng góp |
|---:|---|---|---|---:|
| 1 | Đậu Văn Hoàng | `074207006871` | Trưởng nhóm. Phụ trách Chương 1 và Chương 6, hỗ trợ phát triển demo và biên soạn tiểu luận. | 100% |
| 2 | Lê Minh Như | `077306006704` | Phụ trách Chương 2 và phát triển chính ứng dụng mô phỏng. | 100% |
| 3 | Hoàng Công Minh Tâm | `045206008142` | Phụ trách Chương 3 về phân tích và thiết kế hệ thống mô phỏng. | 100% |
| 4 | Đỗ Văn Long | `054205002454` | Phụ trách Chương 4 về cài đặt hệ thống, kiểm thử và cải tiến demo. | 100% |
| 5 | Huỳnh Nguyễn Bảo Long | `077205002692` | Phụ trách Chương 5 về kiểm thử và đánh giá kết quả mô phỏng. | 100% |

## 1. Chạy trên Windows

**Nếu đã tải `Chay_GreenWave.cmd` cho máy HOANG PC**, nhấp đúp tệp rồi nhấn **Enter** khi cửa sổ Green Wave mở. Tệp chạy sử dụng thư mục demo dưới đây.

**Nếu dùng PowerShell**, mở một cửa sổ mới. Dự án yêu cầu Python 3.10 trở lên. Cấu hình nhóm ghi nhận là Python 3.12.10 và Pygame 2.6.1. Chạy từng dòng trong lần cài đầu:

```powershell
cd "C:\Users\HOANG PC\Downloads\GreenWave\GreenWave\green_wave_demo"
Get-Item .\main.py, .\config\settings.py, .\requirements.txt
python -m venv .venv-hoang
.\.venv-hoang\Scripts\python.exe -m pip install -r .\requirements.txt
.\.venv-hoang\Scripts\python.exe .\main.py
```

Trên máy khác, mở thư mục chứa `main.py` trong File Explorer, gõ `powershell` vào thanh địa chỉ rồi nhấn Enter. Bắt đầu từ dòng `Get-Item`. Nếu máy dùng trình khởi chạy `py` và có Python 3.12, dùng `py -3.12 -m venv .venv-hoang` ở bước tạo môi trường.

**Những lần sau**, mở PowerShell tại thư mục chứa `main.py` và chạy:

```powershell
.\.venv-hoang\Scripts\python.exe .\main.py
```

| Thông báo trên Windows | Cách xử lý |
|---|---|
| Không tìm thấy `main.py` hoặc `requirements.txt` | Mở thư mục con chứa cả hai tệp rồi chạy lại. |
| `ModuleNotFoundError: No module named 'config'` | Kiểm tra `config\settings.py` nằm cạnh `main.py` theo đường dẫn tương đối này. Nếu thiếu, giải nén lại toàn bộ dự án. |
| `No Python at ...\Users\MSI\...` | Môi trường được chép từ máy khác. Mở PowerShell mới, tạo và dùng `.venv-hoang` bằng các lệnh trên. |

## 2. Hai lượt chạy để trình bày demo

1. **Kiểm chứng một xe.** Nhấn **1 → G → Enter**. Quan sát thanh hành trình khi xe qua B và khi hoàn thành tại D. Với cấu hình mặc định, kết quả ghi hình là A ở 0 s, B ở 50 s, C ở 100 s, D ở 150 s. Xe đi 1.500 m trong 150 s và dừng 0 lần.
2. **Đánh giá nhiều xe.** Chọn **Nhiều xe → So sánh 2 tuyến → HIGH → Chạy/Tiếp tục**. Tuyến trên chạy Baseline, tuyến dưới chạy Green Wave. Hai tuyến dùng chung đồng hồ và lưu lượng đầu vào. Nhấn **Space** để đọc hàng chờ ở cùng thời điểm. Tiếp tục đến 600 s rồi nhấn **E** nếu cần số liệu cuối lượt.

| Thao tác | Phím |
|---|---|
| Chạy hoặc tiếp tục / bật tạm dừng | Enter để chạy, Space để chạy hoặc tạm dừng |
| Đặt lại đồng hồ và thống kê | R |
| Một xe / nhiều xe | 1 / 2 |
| Baseline / Green Wave / so sánh hai tuyến | B / G / C |
| Đổi mức lưu lượng ở chế độ nhiều xe | F hoặc nhấp LOW, MEDIUM, HIGH |
| Giảm / tăng tốc độ phát từ 1× đến 20× | ↓ / ↑ |
| Xuất CSV / lưu cấu hình JSON / tải cấu hình JSON | E / S / L |
| Thoát | Esc |

Tốc độ phát chỉ thay đổi tốc độ quan sát. Lưu JSON ghi tham số vào `results/scenario.json`; tải JSON tạo lượt mới ở trạng thái tạm dừng, đồng hồ về 0.

## 3. Vì sao đèn D có độ lệch pha 30 s?

Ba đoạn AB, BC, CD đều dài 500 m. Ở vận tốc thiết kế 10 m/s (36 km/h), xe cần 50 s cho mỗi đoạn. Chu kỳ đèn là 120 s, gồm 40 s xanh, 3 s vàng và 77 s đỏ. Xe đến D ở giây 150, tức giây thứ 30 của chu kỳ tiếp theo. Do đó, khi lấy A làm mốc, độ lệch pha tại mỗi nút bằng **(khoảng cách từ A / vận tốc thiết kế) mod chu kỳ**.

| Phương án | Độ lệch pha A/B/C/D | Băng thông xanh theo hướng A → D |
|---|---|---|
| Baseline (Pretimed), bốn đèn đồng pha | 0/0/0/0 s | 0 s |
| Green Wave (TBC), phối hợp theo thời gian đi | 0/50/100/30 s | 40 s, bằng 33,3% chu kỳ |

Ở chế độ nhiều xe, LOW, MEDIUM và HIGH lần lượt đưa vào 180, 600 và 1.800 xe/h, tương ứng một xe mỗi 20, 6 và 2 giây. Đây là lưu lượng giả định. Mô hình dùng một làn, xe xếp hàng theo thứ tự đến, dừng ở đèn vàng hoặc đỏ và khởi hành tức thời. Kết quả áp dụng cho cấu hình mô phỏng này.

## 4. Lấy số liệu cho Chương 5

**Xuất tại thời điểm đang xem.** Nhấn **E** để ghi ba tệp CSV vào Downloads. Khi so sánh hai tuyến, ứng dụng ghi sáu tệp, mỗi phương án một bộ. Ghi lại thời điểm trên đồng hồ mô phỏng nếu xuất giữa lượt.

**Tạo bảng cuối lượt để vẽ biểu đồ.** Chạy từ thư mục dự án:

```powershell
.\.venv-hoang\Scripts\python.exe .\main.py --compare
```

Lệnh chạy tám kịch bản, mỗi lượt 600 giây mô phỏng: hai phương án một xe và hai phương án nhiều xe ở từng mức LOW, MEDIUM, HIGH. Bảng chung nằm ở `results/comparison.csv`. Mỗi lượt có thêm ba tệp chi tiết.

| Tệp | Dùng để trả lời câu hỏi nào? |
|---|---|
| `results/comparison.csv` | Sau cùng 600 s và cùng lưu lượng đầu vào, hai phương án chênh nhau bao nhiêu? Đây là nguồn cho bảng và biểu đồ cuối lượt. |
| `*_summary.csv` | Toàn tuyến có bao nhiêu xe hoàn thành, thời gian hành trình, số lần dừng, thông lượng và hàng chờ là bao nhiêu? |
| `*_vehicles.csv` | Một xe cụ thể mất bao lâu, chờ vào làn bao lâu, có đi suốt không dừng hay không? |
| `*_events.csv` | Xe đến vạch lúc nào, thực sự qua vạch lúc nào và lúc đó đèn màu gì? Dùng các mốc này để dựng lại hành trình qua bốn nút. |

**Đọc bảng kết quả.** Thời gian hành trình trung bình và số lần dừng trung bình được tính trên các xe đã hoàn thành. Dấu gạch ở các ô này khi chưa có xe về đích nghĩa là chưa có mẫu để tính. Lưu lượng đầu vào là lượng xe yêu cầu vào tuyến; thông lượng đầu ra là số xe hoàn thành quy đổi theo giờ. Khi so sánh, đọc thêm số xe hoàn thành và số xe chờ vào làn.

## 5. Đối chiếu hình trong tiểu luận

- **Phụ lục E.** E.1 ghi trạng thái ban đầu ở A. E.2 hiển thị sự kiện qua B lúc 50 s. E.3 phóng to thanh hành trình ghi xe qua C lúc 100 s. E.4 cho thấy xe qua D lúc 150 s, dù đồng hồ khi chụp đã là 173,70 s.
- **Hình 5.11.** Ở cùng giây 331,75 của lượt HIGH, giao diện ghi 137 xe đang dừng ở Baseline và 1 xe ở Green Wave. Đây là số đọc giữa lượt.
- **Hình 5.12.** Hai ảnh ghép được chụp tại 451,70 s và 531,50 s. Dùng hình để minh họa cách đọc bảng điều khiển; dùng Bảng 5.2 và CSV ở 600 s khi báo cáo mức cải thiện cuối lượt.
- **Nguồn hình.** Các mốc trích từ video `Recording 2026-12-04 120906.mp4` được liệt kê trong `README_hinh_anh.md` đi cùng bộ ảnh. Biểu đồ thời gian–không gian trong tiểu luận được dựng từ dữ liệu xuất.

## 6. Kiểm thử và tài liệu nhóm

```powershell
.\.venv-hoang\Scripts\python.exe -m unittest discover -v
```

Đọc kết quả ở cuối terminal để biết số phép thử đã chạy và trạng thái của bản đang dùng.

- [Cấu trúc dự án](docs/01_CAU_TRUC_DU_AN.md)
- [Luồng xử lý mô phỏng](docs/02_LUONG_XU_LY.md)
- [Các hàm cần đối chiếu với mã nguồn](docs/03_BANG_HAM_QUAN_TRONG.md)
- [Câu hỏi ôn vấn đáp](docs/05_HUONG_DAN_VAN_DAP.md)
- [Đối chiếu nội dung báo cáo](docs/08_DE_XUAT_SUA_BAO_CAO.md)
