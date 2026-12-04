# Image Studio

**English** | [繁體中文](#繁體中文)

A single-file, fully local image tool: merge multiple images, add padding, slice with freely draggable grid lines, and export a ZIP of JPG/PNG pieces. No backend — images never leave your browser.

**Live demo:** https://Ngqid.github.io/local-image-studio/

## Features
- Add images any time — new images are **appended** to the existing ones, never overwriting them (exact duplicates are skipped)
- Merge vertically or horizontally; reorder by filename, upload order, or drag-and-drop
- Padding with custom background color
- Grid slicing plus free vertical/horizontal lines you can drag
- Auto-detect: finds blank bands (separators / whitespace) running across the image and places grid lines at their centers; adjustable minimum gap
- Merging scales every image to the narrowest width (vertical) or shortest height (horizontal) proportionally, so there are no empty side margins; no image is ever narrower than 700 px (smaller ones, including a single image, are scaled up proportionally)
- Canvas size limit is detected from the browser instead of a fixed 32,767 px cap (Chrome/Edge handle taller stacks; a clear warning appears if the limit is exceeded)
- Adding a file identical to one already loaded asks whether to add another copy (OK) or skip it (Cancel); upload messages show right under the upload area
- Click a thumbnail to jump the preview to that image (briefly highlighted)
- Remove any single imported image with the "🗑 Delete" button on its thumbnail or the ✕ at the top-right corner of each image in the preview (asks for confirmation; grid lines reset because the merged canvas changes; zoom is kept)
- Click a grid line to select it, then delete it (✕ on the line, sidebar button, or Delete key) if you added one by mistake
- Pixel magnifier while dragging a grid line (10×, shows the exact cut coordinate) for precise manual adjustment
- Export JPG (quality + max width) or lossless PNG (optional original size) as ZIP
- "Clear all" asks for confirmation
- Video compressor tab: re-encodes one video to MP4 (H.264 + AAC) in the browser with quality presets or a target size, optional downscale (1080p/720p/480p) and mute; needs a WebCodecs-capable browser (latest Chrome/Edge recommended); videos are never uploaded; AAC audio at or below 128 kbps is copied untouched, other audio is encoded to AAC at 128 kbps; selecting or dropping a video shows its media info right away, and after compressing the table compares original and output (container, size, duration, resolution, frame rate, bitrates, codecs, sample rate, channels)

## Run locally
Open `index.html` in a browser. Internet access is needed to load Tailwind CSS, JSZip and (for video compression) Mediabunny from CDNs.

## Deploy
Served by GitHub Pages from the `main` branch root.

## License
MIT

---

## 繁體中文

單一檔案、完全本機運作的圖片工具：多圖拼接、版面留白、可自由拖曳格線切圖，並以 ZIP 匯出 JPG／PNG。無後端，圖片不會離開你的瀏覽器。

**線上使用：** https://Ngqid.github.io/local-image-studio/

### 功能
- 隨時可新增圖片：新圖片會**加入**現有圖片，不會覆蓋（完全相同的檔案會自動略過）
- 垂直或水平拼接；可依檔名、上傳順序或拖曳排序
- 四邊留白與自訂背景色
- 網格切圖，並可自由新增、拖曳水平／垂直格線
- 自動偵測：找出橫貫／縱貫整張圖的空白帶（分隔線、留白），在中央自動放格線；可調最小空白間距
- 拼接時所有圖片以「最小寬度」（水平拼接則為最小高度）等比縮放，不會再有兩側多餘空白；圖片寬度最低 700px，不足時（含單張圖）等比放大
- 畫布尺寸上限改為依瀏覽器實際能力偵測，不再固定 32,767 px（Chrome／Edge 可處理更長的長圖，超過時會明確提示）
- 加入與已載入檔案完全相同的圖片時，會詢問要再加入一份（確定）或略過（取消）；上傳提示直接顯示在上傳區下方
- 點縮圖即可讓預覽跳到該圖片的位置（並短暫標示）
- 可刪除單張已匯入的圖片：縮圖上的「🗑 刪除這張」，或預覽圖中每張圖片右上角的 ✕（會先確認；合併畫布改變，格線會重設；縮放比例維持不變）
- 點選格線即可刪除（線上 ✕、側邊按鈕或 Delete 鍵），加錯線可立即移除
- 拖曳格線時自動顯示像素級放大鏡（10 倍，並標示切點座標），手動調整更精準
- 匯出 JPG（可調品質與最大寬度）或無損 PNG（可保留原尺寸）ZIP
- 「清除全部」會先跳出確認
- 「影片壓縮」分頁：在瀏覽器內把影片轉成 MP4（H.264＋AAC），可選畫質或指定目標大小、縮小解析度（1080p／720p／480p）、移除聲音；需支援 WebCodecs 的瀏覽器（建議最新版 Chrome／Edge）；影片不會上傳；原聲音是 AAC 且不高於 128 kbps 時直接沿用，其他聲音以 128 kbps 轉成 AAC；拖入或選擇影片即顯示原始媒體資訊，壓縮後以表格並排顯示原始與輸出（格式、大小、長度、解析度、幀率、位元率、編碼、取樣率、聲道數）

### 本機使用
直接用瀏覽器開啟 `index.html`。需要網路以載入 Tailwind CSS、JSZip 與影片壓縮用的 Mediabunny（CDN）。

### 部署
透過 GitHub Pages，由 `main` 分支根目錄提供。

### 授權
MIT
