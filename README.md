# MaxSAT-DDD Train Rescheduling - Report Presentation

Bộ thuyết trình (Beamer slide) cho bài báo cáo nghiên cứu:

> **"An Efficient MaxSAT-DDD Approach for Train Rescheduling via Precedence Propagation and Hybrid AMO Encodings"**

Trình bày phương pháp giải bài toán Train Rescheduling bằng cách kết hợp **MaxSAT** với **Dynamic Discretization Discovery**, đồng thời cải tiến encoding bằng **Sequential Counter cho ràng buộc AMO**, **Precedence propagation** và các kỹ thuật mã hoá hàm mục tiêu (**Totalizer / SCPB**).

---

## 📁 Cấu trúc repository

| Tệp                | Mô tả                                                |
| ------------------ | ---------------------------------------------------- |
| `presentation.tex` | Mã nguồn LaTeX của bài thuyết trình                  |
| `references.bib`   | Citations                                            |
| `presentation.pdf` | Bản PDF đã biên dịch (bài thuyết trình)              |
| `README.md`        | Tệp này                                              |
| `.gitignore`       | Danh sách các tệp phụ trợ LaTeX bị bỏ qua khi commit |

---

## ✅ Yêu cầu

Cần cài một bản phân phối LaTeX đầy đủ:

- **TeX Live** (Windows/Linux): [https://tug.org/texlive/](https://tug.org/texlive/)
- **MiKTeX** (Windows): [https://miktex.org/](https://miktex.org/)
- **MacTeX** (macOS): [https://tug.org/mactex/](https://tug.org/mactex/)

Ngoài ra nên cài `latexmk` (thường đi kèm với TeX Live / MiKTeX) để biên dịch tự động nhiều lượt.

---

## 🔨 Cách biên dịch

### Cách 1 — `latexmk` (khuyến nghị)

Chạy từ thư mục gốc của repo:

```bash
latexmk -pdf presentation.tex
```

`latexmk` tự chạy đủ số lượt `pdflatex` và `bibtex` cần thiết, tự động cập nhật mục lục, số tham chiếu và thư mục. Nếu có thay đổi, chạy lại lệnh trên là đủ.

Để xoá các tệp phụ trợ sau khi biên dịch:

```bash
latexmk -c
```

### Cách 2 — Thủ công (pdflatex + bibtex)

Khi đã **thêm/sửa thư mục**, bắt buộc chạy đủ 4 lượt theo đúng thứ tự:

```bash
pdflatex presentation.tex
bibtex presentation
pdflatex presentation.tex
pdflatex presentation.tex
```

- Lượt đầu: tạo file `.aux` và đánh dấu các `\cite`.
- `bibtex`: đọc `references.bib`, tạo `.bbl` (danh sách thư viện tham chiếu).
- Hai lượt `pdflatex` cuối: giải quyết tham chiếu chéo và trích dẫn.

---
