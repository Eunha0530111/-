# 412630054 — LaTeX 作業

本資料夾採用 MDPI 官方 ACS LaTeX class，包含 `Definitions/` 依賴、論文原始檔、目錄、淡江大學校徽與 PDF。內文為繁體中文，保留指定作者、股價表格、圖片與 Python 程式碼。程式碼區塊由 `listings` 自動編號；正文行號已關閉，MDPI 範本產生的 DOI 網址亦已隱藏。

## 編譯

MDPI 官方 class 為 pdfLaTeX 版本，中文透過 `ctex` 排版；使用 MiKTeX 的 pdfLaTeX，在此資料夾執行兩次以更新交互參照：

```powershell
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

此版採用 MDPI `submit` 樣式並停用正文行號。若課程硬性要求 XeLaTeX，請改回原先 XeLaTeX 版本或提供課堂 week13 專用模板；MDPI 官方 class 本身是 pdfLaTeX class。

## GitHub 版本控管

版本庫追蹤 LaTeX 原始檔、校徽素材、README 與交付 PDF；編譯暫存檔、預覽圖及 ZIP 封存檔由 `.gitignore` 排除。每次完成一項修改後，先檢查變更並提交，再將 `main` 分支推送至已設定的 GitHub 遠端 `origin`。

## 備註

MDPI 官方範本來源：[Preparing Manuscripts in LaTeX](https://www.mdpi.com/authors/latex)。校徽圖片取自[淡江大學官方網站](https://www.tku.edu.tw/tku/wp-content/uploads/tku-logo4footer.png)。
