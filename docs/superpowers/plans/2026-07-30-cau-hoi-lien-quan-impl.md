# Câu hỏi liên quan — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Chèn một section mới gồm hai cặp hỏi–đáp ("Optane hiện nay" và "SCM có giải quyết nghẽn băng thông cho AI?") vào `report.tex`, ngay trước khối tài liệu tham khảo; biên dịch hai pass bằng `pdflatex` để xác nhận tham chiếu chéo và mục lục ổn.

**Architecture:** Một lần chèn LaTeX duy nhất tại một vị trí cố định trong `report.tex`. Section mới dùng các gói lệnh đã khai báo (`hyperref`, `titlesec`), tham chiếu ngược các nhãn đã có (`sec:optane`, `tab:scm-comparison`, `tab:optane-results`), không thêm package mới, không thêm `\bibitem`, không thêm hình/bảng. Biên dịch kiểm tra hai pass để TOC và `ref` ổn định.

**Tech Stack:** LaTeX (`pdflatex` ưu tiên; nếu không có, dùng bất kỳ engine nào trong {`xelatex`, `lualatex`, `tectonic`}). Giao tiếp bằng CLI.

---

## File Structure

- **Modify** `report.tex` — chèn một block LaTeX mới (~45 dòng) ngay trước dòng `\renewcommand{\refname}{Tài liệu tham khảo}` (hiện ở dòng 363). Không tạo file mới, không sửa file khác.
- **Output** `report.pdf` — file PDF được sinh ra sau biên dịch; không commit file này (chỉ dùng để kiểm tra cục bộ).

## Task 1: Chèn section "Câu hỏi liên quan" vào `report.tex`

**Files:**
- Modify: `report.tex:362` (chèn ngay trước `% =====` ngăn cách khối tài liệu tham khảo)

- [ ] **Step 1.1: Mở `report.tex` và xác định điểm chèn**

Điều kiện tiên quyết: file `report.tex` phải ở trạng thái giống commit `767bcdd` (chưa commit nội dung mới). Dùng công cụ `Read` để xác nhận nội dung 3 dòng quanh vị trí chèn:

```
362	% ======================================================================
363	\renewcommand{\refname}{Tài liệu tham khảo}
```

Nếu dòng khác, **dừng và báo người dùng**; không chèn vào vị trí khác.

- [ ] **Step 1.2: Chèn block section mới**

Dùng công cụ `Edit` với `old_string` là 2 dòng trên và `new_string` là 2 dòng trên theo sau bởi block dưới đây. Nội dung cần chèn chính xác (giữ nguyên dấu tiếng Việt, khoảng trắng, escape ký tự LaTeX):

```latex
% ======================================================================
\section{Câu hỏi liên quan}
% ======================================================================

Bổ sung hai cặp hỏi--đáp mở rộng phạm vi thảo luận của báo cáo tới các
vấn đề thực tiễn và xu hướng gần đây của Storage-Class Memory.

\subsection{Câu hỏi 1 --- Tình trạng sử dụng Intel Optane hiện nay}

\textbf{Câu hỏi:} Intel Optane hiện nay còn được sử dụng rộng rãi không?
Được dùng ở đâu? Nếu không còn phổ biến, nhóm có thể nêu lý do tại sao
Optane thất bại trên thị trường?

\textbf{Trả lời.} Intel Optane (cả dòng DC Persistent Memory Module cho
máy chủ lẫn M10/M15 cho client) không còn được sản xuất mới kể từ khi
Intel tuyên bố ngừng kinh doanh mảng bộ nhớ vào năm 2022, sau khi đã
dừng phát triển công nghệ 3D XPoint từ 2020. Tuy vậy, các module Optane
vẫn được săn đón ở thị trường second-hand và cộng đồng homelab nhờ độ
bền ghi cao, độ trễ đọc/ghi thấp hơn NAND Flash nhiều bậc, và mức tiêu
thụ điện năng idle gần bằng 0. Những đặc tính này khiến Optane trở
thành lựa chọn lý tưởng cho boot drive của máy chủ, router, firewall;
ví dụ cá nhân, một module Intel Optane M10 16\,GB M.2 đang được dùng
làm boot drive cho router/firewall OPNsense. Ba nguyên nhân chính khiến
Optane thất bại thương mại: (i)~\emph{Giá thành và thời điểm ra mắt
không thuận lợi:} giai đoạn 2020--2022 trùng với lúc giá DRAM và NAND
Flash giảm xuống mức kỷ lục, nên các datacenter có thêm ngân sách đã
dành toàn bộ cho DRAM thuần, vốn cho hiệu năng cao hơn rõ rệt so với
những gì Optane mang lại, như đã phân tích ở mục~\ref{sec:optane};
(ii)~\emph{Hệ sinh thái khép kín:} Optane hoạt động tối ưu chỉ trên
nền tảng Intel, dùng giao thức DDR-T và bộ điều khiển bộ nhớ tích hợp
trên CPU Cascade Lake/Ice Lake, không tương thích với các giao thức mở
đang nổi lên như CXL; (iii)~\emph{Băng thông và dải ứng dụng hẹp:}
như bảng~\ref{tab:optane-results} cho thấy, latency đọc ngẫu nhiên của
Optane cao gấp khoảng ba lần DRAM và bất đối xứng đọc/ghi đạt
$\sim$2{,}9 lần, khiến Optane không thể thay thế DRAM cho phần lớn
workload đa dụng.

\subsection{Câu hỏi 2 --- SCM có giải quyết nghẽn băng thông RAM/KV cache cho AI?}

\textbf{Câu hỏi:} Trong các công nghệ SCM (ReRAM, PCM, \ldots), công
nghệ nào giải quyết tốt nhất bài toán nghẽn băng thông RAM và KV cache
cho các tác vụ AI hiện nay?

\textbf{Trả lời.} Không có công nghệ SCM đơn lẻ nào --- kể cả PCM hay
ReRAM --- giải quyết được bài toán băng thông bộ nhớ cho các tác vụ AI
ở thời điểm hiện tại. Nguyên nhân cốt lõi là bản chất của SCM nằm giữa
DRAM truyền thống và NAND Flash (bảng~\ref{tab:scm-comparison}), nên
thông lượng của mọi SCM vẫn thấp hơn DRAM. Trong khi đó, các workload
AI hiện đại (training mô hình lớn, suy luận với batch cao,
retrieval-augmented generation) đòi hỏi băng thông vượt quá khả năng
của cả DRAM thông thường, buộc ngành phải chuyển sang các kiến trúc
bộ nhớ băng thông cao hơn như Unified Memory trong Apple Silicon,
HBM3e và HBM4 trong các accelerator của NVIDIA/AMD, hoặc các fabric
mở như CXL --- đều là những hướng vượt ra ngoài phạm vi của tầng
storage-class. Kết quả đo thực trên Optane DC PMM ở
mục~\ref{sec:optane} cũng củng cố nhận định này: băng thông đọc tối đa
đạt 39{,}4 GB/s trên 6 DIMM, thấp hơn nhiều so với băng thông của
HBM3e trong cùng giai đoạn. Như vậy, SCM hiện nay phù hợp với vai trò
mở rộng dung lượng bộ nhớ bền vững hơn là giải quyết nghẽn băng thông
cho AI.

```

Lưu ý kỹ thuật:
- Dùng `---` (ba dấu gạch ngang) thay vì ký tự em-dash trong tiêu đề để tránh phải tải gói `babel`/`inputenc` mới.
- Dấu phẩy thập phân `2{,}9` và `39{,}4` dùng nhóm `{,}` để giữ khoảng trắng mỏng sau dấu phẩy, khớp cách trình bày số trong phần còn lại của báo cáo.
- Các tham chiếu `\ref{sec:optane}`, `\ref{tab:scm-comparison}`, `\ref{tab:optane-results}` dùng nhãn đã có — không thêm `\label` mới.

- [ ] **Step 1.3: Xác minh thay đổi bằng `git diff`**

Chạy:
```bash
git -C /Users/minhphan46/Desktop/Projects/storage-class-memory diff --stat report.tex
```

Kỳ vọng: `report.tex | 1 file changed, ~50 insertions(+)` (chính xác con số có thể ±2 do đếm từ). Nếu `git diff` rỗng, **dừng và báo lỗi**: vì `report.tex` chưa từng được commit, lệnh này sẽ so sánh với staging rỗng và phải hiển thị thay đổi.

Nếu môi trường chưa có `report.tex` trong git (file `??` trong `git status`), dùng cách khác:
```bash
git -C /Users/minhphan46/Desktop/Projects/storage-class-memory status --short report.tex
```
Kỳ vọng: `?? report.tex`. Lúc đó xác minh bằng `grep` rằng section mới đã xuất hiện:
```bash
grep -n 'Câu hỏi liên quan' /Users/minhphan46/Desktop/Projects/storage-class-memory/report.tex
```
Kỳ vọng: in ra đúng một dòng với số dòng ~363.

- [ ] **Step 1.4: Commit**

```bash
cd /Users/minhphan46/Desktop/Projects/storage-class-memory
git add report.tex
git commit -m "Add 'Cau hoi lien quan' section with two Q&A pairs

- Q1: Optane现状 after Intel EOL in 2022 + 3 reasons for market failure
- Q2: SCM cannot solve AI bandwidth bottleneck; HBM3e/HBM4/CXL take over
- Reuses existing labels (sec:optane, scm-comparison, optane-results)
- No new bibliography; no new packages

Co-Authored-By: Claude <noreply@anthropic.com>"
```

Kỳ vọng: commit thành công, `git log -1 --oneline` in ra hash mới với message bắt đầu bằng "Add 'Cau hoi lien quan'".

---

## Task 2: Biên dịch kiểm tra hai pass với `pdflatex`

**Files:** Không sửa file nào. Chỉ chạy công cụ để xác minh.

- [ ] **Step 2.1: Đảm bảo có LaTeX engine**

Chạy:
```bash
command -v pdflatex || command -v xelatex || command -v lualatex || command -v tectonic
```

Kỳ vọng: in ra đường dẫn của một trong bốn engine. Nếu in ra **rỗng**, **dừng** và báo người dùng cần cài TeX Live (macOS: `brew install --cask mactex-no-gui`) hoặc `tectonic` (`brew install tectonic`); **không tiếp tục** vì không thể xác minh.

- [ ] **Step 2.2: Biên dịch pass 1**

Chạy từ thư mục dự án:
```bash
cd /Users/minhphan46/Desktop/Projects/storage-class-memory
pdflatex -interaction=nonstopmode -halt-on-error report.tex
```

Kỳ vọng: exit code 0. Log có dòng kiểu `Output written on report.pdf (X pages).` với X lớn hơn 1. Nếu có `! LaTeX Error` hoặc `! Undefined reference`, dừng và sửa — bước sửa phổ biến nhất là kiểm tra các nhãn `\ref{...}` đã tồn tại hay chưa (đã xác nhận tại cuối `report.tex` cũ trước khi chèn).

- [ ] **Step 2.3: Biên dịch pass 2 (để TOC và tham chiếu ổn định)**

Chạy lại đúng lệnh trên:
```bash
cd /Users/minhphan46/Desktop/Projects/storage-class-memory
pdflatex -interaction=nonstopmode -halt-on-error report.tex
```

Kỳ vọng: exit code 0, **không còn** cảnh báo `LaTeX Warning: Label(s) may have changed. Rerun to get cross-references right.` Nếu vẫn còn, chạy pass 3 (hiếm khi cần).

- [ ] **Step 2.4: Xác minh tham chiếu chéo đã được thay bằng số**

Chạy:
```bash
cd /Users/minhphan46/Desktop/Projects/storage-class-memory
grep -E 'mục [0-9]+\.[0-9]+|bảng [0-9]+' report.pdf >/dev/null 2>&1 && echo "OK: numbers present" || echo "WARN: not numbers — pass through pdftotext?"
```

Nếu cần kiểm tra sâu hơn:
```bash
which pdftotext && pdftotext report.pdf - | grep -E 'mục [0-9]|bảng [0-9]'
```

Kỳ vọng: thấy ít nhất 3 cụm số trong các cụm `mục 7` (trỏ tới `\ref{sec:optane}`), `bảng 1` (`\ref{tab:scm-comparison}`), `bảng 2` (`\ref{tab:optane-results}`). Nếu vẫn hiển thị `??` thay vì số, dừng và sửa.

- [ ] **Step 2.5: Xác minh mục lục đã cập nhật**

Mở file `report.pdf` bằng trình đọc PDF bất kỳ (Preview, Skim, hoặc qua CLI nếu có), hoặc dump:
```bash
pdftotext -layout report.pdf - | sed -n '/Mục lục/,/^[A-Z][a-z]/p' | head -40
```

Kỳ vọng: trong mục lục có dòng `8 Câu hỏi liên quan ........... NN` với số trang hợp lệ.

- [ ] **Step 2.6: Dọn file phụ trợ (không commit)**

```bash
cd /Users/minhphan46/Desktop/Projects/storage-class-memory
rm -f report.aux report.log report.out report.toc
```

Kỳ vọng: các file phụ trợ đã bị xóa, `report.pdf` còn lại (nếu muốn giữ thì commit nhưng thường không cần).

---

## Self-Review (đã chạy khi viết kế hoạch)

1. **Spec coverage:** Đặc tả yêu cầu (a) chèn section mới trước `\refname`; (b) hai subsection với nội dung chuẩn hóa; (c) tham chiếu `sec:optane`, `tab:scm-comparison`, `tab:optane-results`; (d) không thêm `\bibitem`; (e) biên dịch kiểm tra hai pass. Tất cả đã có trong Task 1 và Task 2.
2. **Placeholder scan:** Không có `TBD`/`TODO`/"add appropriate". Mọi nội dung chèn đều có sẵn đầy đủ trong Step 1.2.
3. **Type / label consistency:** Ba `\ref{...}` dùng đúng tên nhãn đã có trong `report.tex` (`sec:optane` tại dòng 278, `tab:scm-comparison` tại 234, `tab:optane-results` tại 297 — đã xác nhận khi đọc file).

## Skipped / Add when

- **Skipped:** viết test LaTeX tự động (ví dụ `latexdiff` hoặc `chktex` CI) — báo cáo là tài liệu học thuật một lần, không cần pipeline. **Add when** báo cáo được đưa vào quy trình xuất bản có CI.
- **Skipped:** dùng `tectonic` thay cho `pdflatex` để tránh lệ thuộc TeX Live — máy người dùng chưa có engine nào nên giữ phương án phổ biến nhất. **Add when** cần biên dịch trong môi trường không có TeX Live.
