# Kiến trúc máy tính · Nhóm 6

**Mô phỏng hệ thống cache đa cấp L1, L2**

Mỗi bạn viết một chương. Mở cả thư mục chứa `main.tex` trong VS Code rồi chọn tệp của mình. Viết dưới dòng `\label{...}` và tự thêm đề mục bằng `\section{Tên mục}`. Giữ nguyên dòng đầu tệp để VS Code tìm được báo cáo chính.

| Chương | Tệp cần sửa | Thư mục hình |
| --- | --- | --- |
| 1. Bối cảnh và giới thiệu đề tài | [chapter1.tex](section/chapter1.tex) | `image/chapter1/` |
| 2. Cơ sở lý thuyết | [chapter2.tex](section/chapter2.tex) | `image/chapter2/` |
| 3. Phạm vi và kiến trúc hệ thống | [chapter3.tex](section/chapter3.tex) | `image/chapter3/` |
| 4. Thiết kế và hiện thực hệ thống bằng Verilog | [chapter4.tex](section/chapter4.tex) | `image/chapter4/` |
| 5. Mô phỏng và kiểm thử hệ thống cache | [chapter5.tex](section/chapter5.tex) | `image/chapter5/` |

## Xem báo cáo của cả nhóm

Cả nhóm làm chung trên `main`. Trong VS Code, mở **Source Control → … → Pull** để lấy các chương mới nhất. Mở tệp chương của bạn, bấm **▶ Build LaTeX project** rồi bấm **View LaTeX PDF** ngay bên cạnh. Tệp `main.pdf` hiển thị cả 5 chương.

- **VS Code** cần MiKTeX hoặc TeX Live và tiện ích LaTeX Workshop. Lưu tệp chương để chạy pdfLaTeX hai lượt. Có thể nhấn `Ctrl+Alt+B` để biên dịch và `Ctrl+Alt+V` để xem `main.pdf` trên Windows.
- **Terminal** chạy hai lệnh sau từ thư mục chứa `main.tex` để cập nhật mục lục và số trang.

```sh
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

Khi thêm hoặc bớt nhiều trang, nếu LaTeX còn báo cần cập nhật tham chiếu, biên dịch thêm một lần. Nếu MiKTeX hỏi cài gói còn thiếu, chọn cài gói rồi biên dịch lại.

## Chèn hình và tham chiếu

Ví dụ cho chương 3, lưu hình vào `image/chapter3/so-do.png` rồi chèn đoạn sau. Đường dẫn tính từ thư mục chứa `main.tex`. Đổi tên tệp, chú thích và nhãn cho từng hình.

```tex
\begin{figure}[htbp]
  \centering
  \includegraphics[width=0.85\linewidth]{image/chapter3/so-do.png}
  \caption{Tên hình}
  \label{ch3:so-do}
\end{figure}
```

Dùng `Hình~\ref{ch3:so-do}` để tham chiếu hình và `Chương~\ref{ch3}` để tham chiếu chương. Mỗi nhãn chỉ khai báo một lần. Có thể dùng `\subsection{Tên mục con}` để chia nhỏ một mục.

## Cập nhật chương của bạn trên GitHub

1. Bấm **Pull** trước khi viết. Chỉ sửa tệp chương và thư mục ảnh của bạn.
2. Lưu tệp, biên dịch và kiểm tra PDF.
3. Trong **Source Control**, bấm **+** cạnh các tệp cần gửi, nhập mô tả rồi bấm **Commit**.
4. Bấm **Sync Changes** để nhận thay đổi của các bạn khác và đẩy phần của bạn lên `main`.

Nếu dùng Terminal, sau khi viết xong chương 3, bạn có thể chạy các lệnh sau. Đổi số chương cho đúng phần của mình.

```sh
git add section/chapter3.tex image/chapter3/
git commit -m "Cập nhật chương 3"
git pull --rebase origin main
git push origin main
```

`.gitignore` đã loại các tệp biên dịch và `main.pdf`. Có thể thêm hình PDF trong `image/`.

Người tổng hợp sửa [thông tin bìa](config/info.tex) và [lời nói đầu](section/preface.tex). Ngày trên bìa lấy theo tháng và năm biên dịch. Chỉ sửa [định dạng chung](config/format.tex) hoặc [tệp chính](main.tex) khi cần thay đổi cho cả nhóm.
