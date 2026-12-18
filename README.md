# 412630054 — LaTeX 作業

本資料夾包含 XeLaTeX 論文原始檔、目錄、淡江大學校徽圖片與編譯後 PDF。中文使用標楷體（DFKai-SB）。內容涵蓋摘要、目錄、研究背景、理論基礎、資料與方法、Python 程式範例、結果、討論、研究限制、結論及參考文獻。程式碼使用 `listings` 自動標示行號；正文不顯示行號。

## 編譯

使用 MiKTeX 的 XeLaTeX，在此資料夾執行兩次以更新交互參照：

```powershell
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

文件未載入行號套件，因此輸出的 PDF 不會在右側顯示行號。

## GitHub 版本控管

版本庫追蹤 LaTeX 原始檔、校徽素材、README 與交付 PDF；編譯暫存檔、預覽圖及 ZIP 封存檔由 `.gitignore` 排除。每次完成一項修改後，先檢查 `git status`，再提交變更。連結 GitHub 遠端儲存庫後，使用 `git push` 發佈提交；目前尚未設定遠端 repository。

## 備註

收到的工作區未包含課堂 week13 MDPI 模板，因此 `main.tex` 是使用 XeLaTeX 可編譯的自包含學術論文排版版本，並非原始 MDPI class 模板。校徽圖片取自[淡江大學官方網站](https://www.tku.edu.tw/tku/wp-content/uploads/tku-logo4footer.png)。
