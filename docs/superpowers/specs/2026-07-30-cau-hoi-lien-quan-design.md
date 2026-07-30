# Câu hỏi liên quan — Design

**Ngày:** 2026-07-30
**Phạm vi:** Chỉnh sửa `report.tex` (file chưa được commit; nằm ngoài git trước đó).
**Mục tiêu:** Bổ sung một section "Câu hỏi liên quan" gồm 2 cặp hỏi–đáp, theo phong cách học thuật, dùng lập luận và dữ liệu đã có trong 5 nguồn tham khảo của báo cáo. Không thêm tài liệu tham khảo mới.

## Vị trí chèn

- Mở `report.tex`, chèn ngay **trước** khối `\renewcommand{\refname}{Tài liệu tham khảo}` (khoảng dòng 362).
- Section mới đánh số tiếp theo section "Kết luận và xu hướng tương lai" (đã có `\section{Kết luận và xu hướng tương lai}`), nên section mới sẽ là **section 8**.
- Tựa đề section: `\section{Câu hỏi liên quan}`.
- Hai subsection con theo cấu trúc:
  - `\subsection{Câu hỏi 1 — Tình trạng sử dụng Intel Optane hiện nay}`
  - `\subsection{Câu hỏi 2 — SCM có giải quyết nghẽn băng thông RAM/KV cache cho AI?}`
- Mỗi subsection mở đầu bằng `\textbf{Câu hỏi:}` in đậm, tiếp theo đoạn trả lời.

## Nội dung

### Câu hỏi 1

> **Câu hỏi:** Hiện nay Intel Optane còn được sử dụng rộng rãi không? Được dùng ở đâu? Nếu không còn phổ biến, nhóm có thể nêu lý do tại sao Optane thất bại trên thị trường?

> **Trả lời (chuẩn hóa):**
> Intel Optane (cả dòng DC Persistent Memory Module cho máy chủ lẫn M10/M15 cho client) không còn được sản xuất mới kể từ khi Intel tuyên bố ngừng kinh doanh mảng bộ nhớ vào năm 2022, sau khi đã dừng phát triển công nghệ 3D XPoint từ 2020. Tuy vậy, các module Optane vẫn được săn đón ở thị trường second-hand và cộng đồng homelab nhờ độ bền ghi cao (ghi tới hàng chục PBW trên DCPMM), độ trễ đọc/ghi thấp hơn NAND Flash nhiều bậc, và mức tiêu thụ điện năng idle gần bằng 0. Những đặc tính này khiến Optane trở thành lựa chọn lý tưởng cho boot drive của máy chủ, router, firewall (ví dụ cá nhân, một module Intel Optane M10 16 GB M.2 đang được dùng làm boot drive cho router/firewall OPNsense). Ba nguyên nhân chính khiến Optane thất bại thương mại:
>
> 1. *Giá thành và thời điểm ra mắt không thuận lợi.* Giai đoạn 2020–2022 trùng với lúc giá DRAM và NAND Flash giảm xuống mức kỷ lục; các datacenter có thêm ngân sách dành toàn bộ cho DRAM thuần, vốn cho hiệu năng cao hơn rõ rệt so với những gì Optane mang lại, như đã phân tích ở mục~\ref{sec:optane}.
> 2. *Hệ sinh thái khép kín.* Optane hoạt động tối ưu chỉ trên nền tảng Intel, dùng giao thức DDR-T và bộ điều khiển bộ nhớ tích hợp trên CPU Cascade Lake/Ice Lake, không tương thích với các giao thức mở đang nổi lên như CXL.
> 3. *Băng thông và dải ứng dụng hẹp.* Như bảng~\ref{tab:optane-results} cho thấy, latency đọc ngẫu nhiên của Optane cao gấp khoảng ba lần DRAM và bất đối xứng đọc/ghi đạt ~2,9 lần, khiến Optane không thể thay thế DRAM cho phần lớn workload đa dụng.

### Câu hỏi 2

> **Câu hỏi:** Trong các công nghệ SCM (ReRAM, PCM, ...), công nghệ nào giải quyết tốt nhất bài toán nghẽn băng thông RAM và KV cache cho các tác vụ AI hiện nay?

> **Trả lời (chuẩn hóa):**
> Không có công nghệ SCM đơn lẻ nào — kể cả PCM hay ReRAM — giải quyết được bài toán băng thông bộ nhớ cho các tác vụ AI ở thời điểm hiện tại. Nguyên nhân cốt lõi là bản chất của SCM nằm giữa DRAM truyền thống và NAND Flash (bảng~\ref{tab:scm-comparison}), nên thông lượng của mọi SCM vẫn thấp hơn DRAM. Trong khi đó, các workload AI hiện đại (training mô hình lớn, suy luận với batch cao, retrieval-augmented generation) đòi hỏi băng thông vượt quá khả năng của cả DRAM thông thường, buộc ngành phải chuyển sang các kiến trúc bộ nhớ băng thông cao hơn như Unified Memory trong Apple Silicon, HBM3e và HBM4 trong các accelerator của NVIDIA/AMD, hoặc các fabric mở như CXL — đều là những hướng vượt ra ngoài phạm vi của tầng storage-class. Kết quả đo thực trên Optane DC PMM ở mục~\ref{sec:optane} cũng củng cố nhận định này: băng thông đọc tối đa đạt 39,4 GB/s trên 6 DIMM, thấp hơn nhiều so với băng thông của HBM3e trong cùng giai đoạn. Như vậy, SCM hiện nay phù hợp với vai trò mở rộng dung lượng bộ nhớ bền vững hơn là giải quyết nghẽn băng thông cho AI.

## Định dạng & ràng buộc

- Dùng các gói lệnh đã khai báo trong `report.tex`: `amsmath`, `hyperref`, `enumitem` (chỉ dùng nếu cần danh sách).
- Không tạo bảng mới, không thêm hình, không tải thêm package.
- Không chèn `\label` mới trong section này; chỉ tham chiếu ngược `\ref{sec:optane}`, `\ref{tab:scm-comparison}`, `\ref{tab:optane-results}`.
- Giữ độ dài mỗi câu trả lời tương đương 1–2 đoạn văn bản của báo cáo.
- Không thêm `\bibitem` mới vì nội dung dựa hoàn toàn vào 5 nguồn đã liệt kê.

## Kiểm thử

Sau khi chỉnh sửa, dịch `report.tex` hai lần với `latexmk -pdf` (hoặc `pdflatex` hai pass) để đảm bảo:
- Mục lục tự cập nhật và hiển thị đúng số trang.
- Không có lỗi tham chiếu chéo (`??` thay cho số) trong ba tham chiếu đã nêu.
- Ký tự tiếng Việt hiển thị đúng (font Times New Roman / `newtxtext` như phần preamble).

## Skipped / Add when

- **Skipped:** so sánh định lượng Optane vs HBM3e/HBM4 trong bảng riêng — cần dữ liệu ngoài 5 nguồn, dễ kéo báo cáo ra khỏi phạm vi đề tài. **Add when** báo cáo được mở rộng sang phần "bộ nhớ cho AI accelerator" và bổ sung nguồn HBM.
- **Skipped:** đề cập chi tiết CXL fabric — nằm ngoài 5 tài liệu tham khảo hiện dùng. **Add when** bổ sung nguồn khảo sát về CXL.
- **Skipped:** lập bảng tổng hợp "tại sao Optane thất bại" — không cần thiết vì 3 nguyên nhân đã được trình bày đủ trong đoạn văn. **Add when** muốn dùng cho slide thuyết trình.
