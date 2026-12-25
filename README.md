# Mẫu Báo Cáo Thuyết Trình LaTeX — CLB Thiên Văn USAC

Khoa Vật lý – Vật lý Kỹ thuật, Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM.

## 1. Cấu trúc thư mục
- `main.tex`: Thông tin trang bìa, bật/tắt các chương và danh mục.
- `usac_style.sty`: Định dạng chuẩn A4 (lề trái 3 cm; phải/trên/dưới 2 cm), phông Times (`tgtermes` + `mathptmx`), chữ đen thuần `#000000`, mục lục & khung bìa đôi.
- `references.bib`: Tài liệu tham khảo chuẩn BibTeX.
- `images/`: Chứa logo USAC (`usac_logo.jpg`) và hình minh họa của nhóm (`.png`, `.jpg`, `.pdf`).
- `sections/`: Từng phần riêng biệt để các thành viên chia nhau viết mà không xung đột:
  - `00_thanh_vien.tex`: Danh sách thành viên và phân công.
  - `01_loi_mo_dau.tex`: Lời mở đầu.
  - `02_chuong_1.tex`: Chương 1 (mẫu danh sách, hình ảnh, bảng số liệu, công thức).
  - `03_chuong_2.tex`: Chương 2 (khung mẫu lặp lại).
  - `04_loi_ket.tex`: Lời kết.
- `.github/workflows/build-pdf.yml`: Tự động biên dịch `main.tex` ra file PDF mỗi khi nhóm `push` hoặc tạo Pull Request lên nhánh `main`.

## 2. Cách cả nhóm làm việc chung trên GitHub
1. **Chia phần theo từng tệp:** Mỗi thành viên phụ trách sửa file chương riêng trong `sections/` và tải ảnh vào `images/`.
2. **Sửa trực tiếp trên web (hoặc GitHub Codespaces / VS Code):**
   - Sửa nhanh từng file trực tiếp trên giao diện web `github.com`, hoặc nhấn **Code → Codespaces → Create codespace on main** để mở VS Code + LaTeX đầy đủ ngay trên trình duyệt.
   - Nếu viết trên máy cá nhân: cài TeX Live / MiKTeX + VS Code (LaTeX Workshop) hoặc TeXstudio.
3. **Tải file PDF đã biên dịch tự động:**
   - Sau mỗi lần `Commit` / `Push` lên `main`, vào tab **Actions → Build USAC LaTeX PDF → lần chạy mới nhất → Artifacts → `BAO_CAO_USAC_PDF`** để tải file PDF hoàn chỉnh.

## 3. Các lệnh LaTeX hay dùng trong mẫu
- `\chapter{...}`, `\section{...}`, `\subsection{...}`: Tự động đánh số và đưa vào Mục lục.
- `\tieumuc{a) ...}`: Tiểu mục cấp 4 (không hiển thị trong Mục lục).
- `\khunghinhmau`: Khung đen trắng mẫu (khi có ảnh thật, xóa dòng này và mở comment `\includegraphics[width=0.72\textwidth]{images/ten_hinh.png}`).
- `\footnote{...}`: Chú thích cuối trang tự động đánh số.
- `\cite{key}`: Trích dẫn tự động từ `references.bib`.
- `\ref{...}`, `\eqref{...}`: Tham chiếu chéo Hình, Bảng, Phương trình.
