# 簡報製作、預覽與交付

## 選擇目前環境做得到的路線

從 00 盤點到研究、製檔與預覽，使用工具前先確認資料會傳到哪裡。內部素材只在本機或已獲授權處理該素材的環境使用。無法確認傳輸方式或授權時，不傳送內部素材，改用非敏感範例或請操作者提供安全環境。

在 00 盤點本次需要的能力；等逐頁企劃已確認且要製檔時，才用非敏感內容試做一頁。遇到缺項就走替代路線：

| 能力 | 確認方式與替代手段 |
| --- | --- |
| 檔案與研究 | 確認能讀指定附件、能在授權位置寫檔。附件讀不到，先請對方提供必要摘錄；仍可依已確認的資料做頁稿。盤點可查閱的來源，依[企劃指引](planning.md)判斷何時能查、哪些能用。 |
| 字型、素材、母片 | 指定母片用副本製作，保留版型。指定字型、母片或原圖缺少時，先確認替代方案；未指定範本才從空白頁統一比例、頁邊、標題與來源位置。以繁中文字、數字與符號試排。 |
| 製檔 | 有簡報編輯器就建立原生物件；有本機 CLI、函式庫或既有範本流程就試輸出 `.pptx`，重開確認文字、物件與圖表資料可編輯。用圖表資料表做一筆測試最直接；若圖表只能看、不能改數值，換能嵌入資料的製檔路線。 |
| 預覽 | 優先用交付端相同的簡報引擎重開最終檔案，逐頁看投影片，或將每頁匯出成 PNG／PDF 後逐頁打開檢查。無該引擎時，可用相容的簡報引擎匯出並註明引擎；只有瀏覽器時，HTML／SVG 預覽只代表草稿。 |

不能製作 `.pptx` 時，交付逐頁企劃稿：每頁列頁名與目的、可貼入的文案、版面順序和物件、圖表資料／單位／來源，以及講者備註（如果需要）。交代卡在哪一步、接手需要什麼（例如能寫入附件位置、能輸出原生圖表及內嵌資料的編輯器），並標明目前只有頁稿或草稿預覽。能製檔但不能預覽時，交付實際檔案並只說明已確認的結果，不列未驗證清單或宣稱驗收完成。

## 原生物件、SVG 與 HTML

- **原生文字、圖表與形狀**：適合讓接手人改字、換數據、移動物件。資料圖表用原生圖表加內嵌資料，避免外部資料檔隨移交中斷。交付前重開確認相容性。
- **SVG**：適合需要保留向量外觀的插圖或圖示，也可用來快速試排整頁。例如用 `1280 × 720` 畫布，左右卡片中間留至少 `20 px`（如左卡 `x=80`、寬 `550`，右卡 `x=650`），再依內容調整；這是單一版面示例。整頁 SVG 即使能縮放，匯入後若是單一圖像物件，就不能逐元素編輯。轉成簡報物件再預覽時，特別檢查圓角、文字換行與字型、圖示是否變形或遺失（原參考資料第 46、153 頁）。需要後續修改的文字與圖表可留為原生物件，只嵌入必要的向量插圖。
- **HTML**：適合用瀏覽器以固定畫布比較資訊順序、位置和尺寸；可把各頁 HTML 開在相同視窗尺寸逐頁檢查。HTML 中呈現的字型與排版可能和 PPTX 不同，轉檔後仍須檢查最終檔案。

## 逐頁預覽：固定六項

對最終版本逐頁實際查看；預設只查下列六項：

1. **文字溢出**：字被框線或頁緣裁切、漏字，或換行擠出文字框。
2. **非刻意元素重疊**：文字、圖表、圖示或來源彼此遮擋。
3. **字型**：繁中文字、數字和符號正常顯示，沒有非預期的字型替換或缺字。
4. **可讀性**：在預期展示尺寸下，文字、資料標籤與來源都讀得到，對比足夠。
5. **圖表正確性**：對照原資料核對數值、行列與類別映射、標籤、單位和來源。
6. **全篇一致性**：核對頁比例、邊距、標題／來源位置、顏色與同義用語是否沿用已確認的規格。

先記錄問題頁與對應項目，修完只重看受影響頁及項目。例如移開第 2 頁的來源註記，就重看該頁的溢出、重疊與可讀性；若也改了共同頁尾位置，才複檢受影響頁的全篇一致性。符合原標準即停止。交付時回報檔案、實際預覽的方式和頁數、確認結果及已知未解問題。未預覽不得宣稱通過。

## 示範：主管週會，3 分鐘兩頁

製檔前已確認：請主管決定是否再試兩家門市；只用給定附件，不外查。此示例另要求講者備忘稿。附件試辦紀錄 §1：同一門市每週平均等候時間，試辦前 `12` 分鐘、試辦後 `8` 分鐘。§2：僅一家門市，尚無成本資料。

| 頁次 | 頁面與物件 | 講者備註 |
| --- | --- | --- |
| 1 | 標題「建議再試兩家門市」；決策句「請主管決定：是否同意再試兩家門市？」；放入 `12 → 8 分鐘` 與「目前僅一家門市有試辦結果，尚無成本資料」；頁尾標示「來源：附件試辦紀錄 §1–2」。 | `0:00–1:30` 先請主管做決策，口頭補充同店前後比較的限制。轉場：「下一頁對照同一門市的數字。」 |
| 2 | 標題「同一門市每週平均等候時間」；原生直條圖，單一數列「平均等候時間」，類別「試辦前」「試辦後」，數值依序 `12`、`8`，縱軸從 `0` 起；圖上方標「單位：分鐘」，下方標「來源：附件試辦紀錄 §1（僅一家門市；尚無成本資料，見 §2）」。 | `1:30–3:00` 說明數字並重申決策問題。備答：「能推廣嗎？」現有資料不足，建議先試兩家；「成本多少？」尚無資料，若獲同意，下輪一併記錄。 |

**實作例：本機 `officecli` 製檔，原生簡報引擎出圖。** 其他能建立同等原生物件、嵌入資料並預覽的工具也適用。以下為 PowerShell 分步示例，非一鍵腳本。先查當地版本的說明，在新的空白暫存目錄操作；任一步失敗先停下，勿覆寫原始素材。

1. 在此 PowerShell 工作階段設定 `$env:OFFICECLI_NO_AUTO_RESIDENT = '1'`。執行 `officecli create weekly-pilot.pptx --locale zh-TW`，再用 `officecli set weekly-pilot.pptx / --prop slideSize=widescreen` 設定 16:9。執行 `officecli add weekly-pilot.pptx / --type slide --prop layout=Blank --prop background=F5F8FB` **兩次**，每次新增一頁。兩頁均用左邊距 `2cm`、同一繁中字型；示範字型為 `Microsoft JhengHei`。在 `/slide[1]`、`/slide[2]` 依上表新增可編輯文字方塊及備註，例如：

   ```powershell
   officecli add weekly-pilot.pptx '/slide[1]' --type textbox --prop 'text=建議再試兩家門市' --prop 'font=Microsoft JhengHei' --prop size=36 --prop bold=true --prop x=2cm --prop y=3.25cm --prop width=29.8cm --prop height=2.2cm
   officecli add weekly-pilot.pptx '/slide[1]' --type notes --prop 'text=0:00–1:30。先請主管決策；下一頁對照同一門市的數字。' --prop lang=zh-TW
   ```

2. 在第 2 頁加直條圖。圖從 `y=6.8cm` 開始，上方留單位文字，下方在 `y=17.3cm` 放來源。先讀回圖表，確認資料方向正確。

   ```powershell
   officecli add weekly-pilot.pptx '/slide[2]' --type chart --prop chartType=column --prop 'categories=試辦前,試辦後' --prop 'data=平均等候時間:12,8' --prop anchor=2cm,6.8cm,29.8cm,10cm --prop axismin=0 --prop axismax=15 --prop majorunit=5 --prop datalabels=outsideEnd --prop legend=none
   officecli get weekly-pilot.pptx '/slide[2]/chart[1]'
   ```

3. 確認圖表能修改數值。已內嵌可編輯資料就跳到讀回。只有快取值時，優先用簡報編輯器插入原生直條圖、填入內嵌資料；本例走封裝路線，僅適用於這份自行建立的範例，勿照抄部件路徑或關聯編號到既有簡報：

   - 用 `officecli create chart-data.xlsx --locale en-US` 建立工作簿，在 `Sheet1` 的 A 欄放階段、B 欄放數值。各格用 `officecli set chart-data.xlsx /Sheet1/B2 --prop value=12` 這種方式填寫。首列是欄名 `階段／平均等候時間`，第 2、3 列依序填 `試辦前／12`、`試辦後／8`，數值用數字儲存格。
   - 以 ZIP 工具處理 `.pptx`。依第 2 頁的關聯找到圖表 XML；本例是 `ppt/slides/charts/chart1.xml`。把數列的 `cat/strLit`、`val/numLit` 改為 `cat/strRef`、`val/numRef`，在 `c:f` 填入 `Sheet1!$A$2:$A$3`、`Sheet1!$B$2:$B$3`，將原資料保留在 `c:strCache`、`c:numCache`。
   - 在 `c:chartSpace` 加入 `c:externalData r:id="rId1"`，在 `ppt/slides/charts/_rels/chart1.xml.rels` 建 `Id="rId1"`、`Type` 為 `http://schemas.openxmlformats.org/officeDocument/2006/relationships/package` 的內部關聯，`Target` 是 `../../embeddings/chart-data.xlsx`。將工作簿放到 `ppt/embeddings/chart-data.xlsx`，在 `[Content_Types].xml` 為該部件登記 `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`，重新封裝。
   - 讀回類別、數值與引用的儲存格。複製成 `edit-check.pptx`，只在測試副本改一筆資料，確認圖表與內嵌工作簿一起更新。例如用 `officecli set edit-check.pptx '/slide[2]/chart[1]/series[1]' --prop 'values=12,9'`，再查圖表快取與工作簿 `B3` 都是 `9`；正式檔仍應為 `8`。

4. 原生匯出並**打開**兩張圖，按六項檢查。此本機命令以已安裝的原生渲染引擎執行；不能出圖時改用上方的預覽替代手段。

   ```powershell
   officecli validate weekly-pilot.pptx
   1..2 | ForEach-Object {
       officecli view weekly-pilot.pptx screenshot --render native --page $_ --screenshot-width 1280 --screenshot-height 720 -o "slide-$_.png"
   }
   ```

本例產出的 PPTX 逐頁以原生引擎渲染為 `1280 × 720` PNG 並查看。兩頁未見溢出、遮擋或缺字；決策問題、限制、直條標籤與來源可讀，標題及頁尾同一基準線。第 2 頁以 `0` 起算，前後數值是 `12`、`8` 分鐘，對應 §1；單店及無成本資料限制標回 §2。兩頁有講者備註。圖表數列和內嵌資料對應，測試副本已確認可修改數值。
