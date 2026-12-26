# AI Document Processor V1.1.0 — Tài liệu kỹ thuật

> Tài liệu được lập từ mã nguồn `ai-doc-processor-v1.1.0.html`. Tiêu đề và các chuỗi trạng thái trong HTML hiện ghi **V1.1.3**; tên file đang dùng V1.1.0. Đây là ứng dụng web một trang, phần lớn logic nằm trong một thẻ `<script>` nội tuyến. Tài liệu mô tả hành vi đang có trong mã, không suy diễn theo số phiên bản của tên file.

## 1. Tổng quan

Ứng dụng xử lý ảnh tài liệu trong trình duyệt: nạp ảnh/PDF (PDF qua Google Drive), tự tìm bốn góc và hiệu chỉnh phối cảnh, phân loại giấy tờ và gom trang thành bộ, hỗ trợ chỉnh tay, OCR vùng để tạo tên file, ghi nhớ mẫu nhận diện, đồng bộ một phần bộ nhớ với Google Sheets, xuất từng bộ PDF hoặc ZIP.

### Thư viện và tài nguyên ngoài

| Tài nguyên | Vai trò |
|---|---|
| `pdf-lib@1.17.1` | Tạo PDF từ ảnh đã xử lý. |
| `tesseract.js@5` | OCR tiếng Việt, khởi tạo worker theo nhu cầu. |
| `./assets/scan-quality.js` | Chất lượng scan, warp phối cảnh và hiệu chỉnh ánh sáng nếu API có sẵn. |
| `./assets/a4-document-detector.js` | Dò trang A4/giấy và recover spread. |
| Google Identity Services | OAuth token cho Drive API và Sheets API. |
| PDF.js (nạp động) | Chuyển trang PDF tải từ Drive thành ảnh. |
| OpenCV và jscanify (nạp động) | Các nhánh dò contour/scan dự phòng. |

Các thư viện CDN, file `assets`, `opencv.js`, `jscanify.min.js`, cấu hình OAuth và quyền API là phụ thuộc lúc chạy. Nếu thiếu, một số nhánh sẽ báo lỗi hoặc rơi về phương pháp dự phòng.

## 2. Kiến trúc và trạng thái

- HTML/CSS: giao diện single-page, các khu vực nhập ảnh, tùy chọn xử lý, danh sách bộ tài liệu, modal cắt ảnh, zoom, OCR zone, cấu hình và trình duyệt Drive.
- JavaScript: trạng thái chính `appState` giữ trang, bộ, trạng thái OCR/OpenCV và worker; các trạng thái Drive, Sheets, cài đặt và modal nằm ở biến/module scope trong script.
- Lưu cục bộ: `localStorage` chứa cấu hình Drive, bộ nhớ visual/OCR, luật phân loại/calibration và hàng đợi xóa Sheets. Không thấy cơ chế backend riêng trong file này.
- API công khai cho HTML: các hàm `window.*` dùng trong `onclick`/markup hoặc gọi từ bên ngoài; hầu hết hàm còn lại là helper nội bộ.
- Luồng xử lý bất đồng bộ: OCR, Drive, Sheets, PDF và tải tài nguyên dùng `async/await`; thao tác dài cập nhật trạng thái bận/progress/toast.

## 3. Luồng chức năng và chuỗi gọi hàm

### 3.1 Nạp ảnh và chạy AI hàng loạt

1. Người dùng chọn/kéo file; input/drop event chuyển `FileList` tới `handleIncomingFiles`.
2. `parseCaptureFilename` trích mã thiết bị/thời gian/thông tin đặt tên nếu filename theo quy ước chụp.
3. `handleIncomingFiles` tạo URL, tải ảnh qua `loadImageElement`, thêm page vào `appState.pages` và cập nhật giao diện.
4. Nút chạy agent (listener trong script) đọc các checkbox/crop mode, khởi tạo OCR khi bật, rồi cho từng trang chạy dò tài liệu (`detectDocumentQuadV4` và các nhánh dò), áp dụng học/hiệu chỉnh, warp hoặc crop.
5. Phân loại dùng đặc trưng hình ảnh (`classifyByVisualFeatures`) và có thể OCR/văn bản (`classifyAndExtractFromOcrText`). Mẫu OCR vùng phù hợp được tìm bằng `findBestOcrZoneTemplate`, chạy bằng `runOcrOnTemplateZones`, tên được dựng bởi `buildFilenameFromZoneTemplate`.
6. `regroupPagesIntoSets` gom các trang; `renderAllSets` vẽ kết quả.

### 3.2 Cắt thủ công

`window.openQuadCropModal(pageId)` nạp trang và khởi tạo quad. `rebuildRotatedSourceCanvas` áp dụng xoay; `drawInteractiveQuadEditor` vẽ canvas; `getPointerNormPos`, `onPointerDown`, `onPointerMove`, `onPointerUp` cập nhật bốn góc. Khi áp dụng, modal dùng `warpPerspectiveFromQuad` hoặc `cropBoundingBoxFromQuad`, cập nhật blob/URL trang, có thể ghi calibration/visual case, rồi gom và render lại.

### 3.3 Học OCR vùng và đặt tên

`window.openOcrZoneModal(pageId)` tìm template bằng `findBestOcrZoneTemplate`; thao tác kéo canvas dùng `getOcrCanvasNormPos`, `drawOcrZoneCanvas` và các listener pointer/touch để tạo vùng chuẩn hóa. `runOcrOnTemplateZones` thử OCR; `cleanOcrZoneValue` chuẩn hóa. `upsertOcrZoneTemplate` lưu/cập nhật mẫu; nếu chọn áp dụng ngay, `buildFilenameFromZoneTemplate` tạo tên và cập nhật page/set.

### 3.4 Google Drive

Cấu hình UI được đọc/ghi qua `syncDriveDraftFromUi`, `saveDriveUiToState`, `readDriveCfg`/`writeDriveCfg`. OAuth đi qua `ensureGsiLoaded`, `getDriveTokenClient`, `requestDriveAccessToken`, `getDriveAuthMode`; request qua `driveFetchRaw`/`driveFetchJson`. `scanDriveFolder` liệt kê thư mục, bộ lọc do `parseFilterTokens`, `matchesDriveFilters`, `applyDriveFilters`; `renderDriveBrowser` trình bày kết quả. Các thao tác quick scan/subfolder/reset gọi `window.quickScanWithSubfolders`, `window.quickShowSubfolders`, `window.quickResetDriveFilters`. Tải chọn file qua `downloadDriveEntriesWithProgress`; PDF được raster hóa bởi `renderPdfBlobToImageFiles` sau khi `ensurePdfJsLoaded`, ảnh đầu ra được đưa vào luồng nhận file.

### 3.5 Đồng bộ bộ nhớ với Google Sheets

`ensureSheetsGsi` và `getSheetsToken` lấy quyền; `sheetsRequest` gọi API. `ensureMemorySheets` chuẩn bị sheet/tab; `queueSheetsSync` xếp lịch; `syncMemorySheets` gửi bộ nhớ và xử lý các yêu cầu xóa đang chờ (`readPendingDeletes`, `savePendingDeletes`, `enqueueSheetDelete`). Sự kiện `online` thử đồng bộ hàng đợi. Cấu hình/tình trạng giao diện được nối bởi các helper settings và `setSheetsStatusBadge`.

### 3.6 Xuất file

- Một bộ: `window.downloadSingleSetPdf` → `buildPdfBytesForSet` → `triggerDownload`.
- Tất cả bộ: listener nút ZIP lặp qua bộ gọi `buildPdfBytesForSet`, sau đó `createZipFromEntries` (dùng `computeCrc32`) và `triggerDownload`.

## 4. Danh mục hàm

Mô tả dưới đây gồm mục đích và quan hệ gọi chính. Một số hàm được gọi trực tiếp bởi event listener/HTML nên không có caller hàm đặt tên.

### 4.1 Bộ nhớ, học thị giác và OCR template

| Hàm | Chức năng / quan hệ |
|---|---|
| `readPendingDeletes()` | Đọc hàng đợi xóa Sheets từ localStorage; trả danh sách an toàn khi dữ liệu lỗi/thiếu. |
| `savePendingDeletes()` | Ghi hàng đợi xóa hiện tại xuống localStorage. |
| `enqueueSheetDelete(kind, id)` | Thêm mục xóa; dùng `savePendingDeletes`, được các thao tác xóa mẫu gọi. |
| `saveMemory()` | Lưu cấu trúc bộ nhớ học của app vào localStorage. |
| `removeVisualCaseEverywhere(caseId)` | Xóa visual case khỏi dữ liệu local và hàng đợi Sheets liên quan; gọi helper xóa/lưu. |
| `window.deleteVisualCase(caseId)` | Handler UI xóa một visual case; gọi `removeVisualCaseEverywhere`, render và đồng bộ bộ nhớ. |
| `window.forgetMatchedVisualCase(pageId)` | Bỏ liên kết case đã match khỏi trang; cập nhật ghi nhớ/giao diện. |
| `window.deleteOcrZoneTemplate(tplId)` | Xóa template OCR zone, xếp xóa đồng bộ và cập nhật giao diện. |
| `renderMemorySummary()` | Tạo nội dung tổng quan bộ nhớ/các mẫu và nút thao tác; dùng bởi giao diện settings. |
| `normalizeMethodName(method)` | Chuẩn hóa tên phương pháp detect để so sánh/lưu học. |
| `round3(v)` | Làm tròn số tới 3 chữ số thập phân. |
| `extractVisualFingerprint(source)` | Tạo fingerprint thị giác từ ảnh/canvas, gồm các đặc trưng màu/hình dùng so khớp. |
| `hueDistance(h1Norm, h2Norm)` | Khoảng cách hue vòng tròn đã chuẩn hóa. |
| `hsvPairSim(a, b)` | Độ tương đồng của hai đặc trưng HSV; helper cho fingerprint similarity. |
| `computeVisualSimilarity(fpA, fpB)` | Tính điểm tương đồng giữa hai fingerprint. |
| `findBestVisualCase(fingerprint, docTypeHint='')` | Tìm case học phù hợp nhất, có thể giới hạn theo loại tài liệu. |
| `getNormalizedQuadShape(normQuad, imgW, imgH)` | Biểu diễn hình học quad theo tọa độ/kích thước chuẩn hóa để so sánh. |
| `blendNumberArray(oldArr, newArr, weightNew=0.3)` | Trộn hai mảng số theo trọng số, dùng cập nhật profile học. |
| `pointInConvexQuad(px, py, q)` | Kiểm tra điểm nằm trong tứ giác lồi. |
| `extractRegionColorProfile(sourceElement, normQuad)` | Lấy profile màu vùng giấy trong quad; đầu vào ảnh và tọa độ normalized. |
| `computeQuadMarginBias(userOrdered, candOrdered)` | Đo sai lệch lề giữa quad người dùng và quad ứng viên. |
| `recordVisualCase({...})` | Ghi nhận lựa chọn quad của người dùng thành visual case; dùng fingerprint, profile và các helper hình học, sau đó lưu/đồng bộ bộ nhớ. |
| `ensureOcrWorker()` | Khởi tạo/lấy lại Tesseract worker tiếng Việt dùng chung; từ chối nếu thư viện chưa tải. |
| `cleanOcrZoneValue(rawText, mode)` | Làm sạch chuỗi OCR theo chế độ (ví dụ viết hoa, bỏ dấu, lọc ký tự). |
| `cropAndPrepareOcrCanvas(sourceElement, rect)` | Cắt vùng normalized từ ảnh và chuẩn bị canvas cho OCR. |
| `runOcrOnTemplateZones(sourceElement, zones)` | OCR tuần tự các vùng; gọi `cropAndPrepareOcrCanvas`, `ensureOcrWorker`, `cleanOcrZoneValue`; trả raw/clean result theo zone. |
| `buildFilenameFromZoneTemplate(setKey, docType, extractedCode, namePattern, zoneResults)` | Thay token trong pattern bằng mã bộ/loại/mã trích xuất/kết quả zone, chuẩn hóa tên PDF. |
| `findBestOcrZoneTemplate(sourceElement, docTypeHint='', pageOrder=0)` | Chọn OCR template tốt nhất theo fingerprint, loại tài liệu và thứ tự trang. |
| `upsertOcrZoneTemplate({...})` | Tạo hoặc cập nhật template OCR, gồm fingerprint, phạm vi trang, zones và pattern; lưu bộ nhớ. |

### 4.2 Dò quad, hiệu chỉnh và luật nhận dạng

| Hàm | Chức năng / quan hệ |
|---|---|
| `intersectLines2D(a1,a2,b1,b2)` | Tính giao điểm hai đường 2D; helper tinh chỉnh cạnh. |
| `refineQuadWithEdgeSnap(srcCanvas,normQuad,searchFraction)` | Dò cạnh gần vị trí quad để snap góc/cạnh chính xác hơn; dùng xử lý ảnh canvas. |
| `applyLearnedVisualGuidance(quad,method,filename,visualCase,srcCanvas)` | Điều chỉnh quad detect theo case đã học, calibration và ngữ cảnh filename; có thể gọi edge refinement. |
| `getDeviceCode(filename)` | Trích mã thiết bị dạng chữ cái + số từ đầu filename. |
| `readCropStyle()` | Đọc crop style từ localStorage; mặc định `dewarp_tight`. |
| `recordCalibration(page,baseline,points,rotation)` | Lưu dữ liệu hiệu chỉnh từ thao tác thủ công để lần sau áp dụng. |
| `applyCalibration(quad,filename)` | Áp dụng calibration đã học cho quad theo mã thiết bị/tên file. |
| `learnDocumentRule(setItem,filename)` | Học quy tắc ghép/phân loại từ bộ người dùng đã chỉnh. |
| `findLearnedRule(pages,setKey='')` | Tìm quy tắc đã học khớp tập trang/bộ hiện tại. |
| `learnColorThreshold(page)` | Cập nhật ngưỡng màu dựa trên trang đã xác nhận. |
| `loadImageElement(url)` | Tạo `HTMLImageElement`, resolve sau khi tải; dùng xuyên suốt xử lý ảnh/modal. |
| `rgbToHsv(r,g,b)` | Chuyển RGB sang HSV cho phân tích màu. |
| `detectDocumentQuadV4(srcCanvas,cropStyle,options)` | Bộ điều phối dò bốn góc mới: thử detector A4/nhánh OpenCV và nhánh màu/dự phòng, trả quad/candidates. |
| `finalizeDocumentQuadCandidates(candidates,fallback,srcCanvas,options)` | Lọc, xếp hạng và chọn candidate cuối; kết hợp scoring, tính hợp lệ và các quad đồng thuận. |
| `isPlausibleDocumentQuad(points,srcCanvas)` | Loại quad sai hình học/kích thước/vị trí. |
| `scoreDocumentQuadV2(candidate,srcCanvas,options)` | Chấm điểm candidate theo hình học và chất lượng. |
| `quadsAgree(a,b,srcCanvas)` | Kiểm tra hai detector có kết quả gần nhau. |
| `detectDocumentQuadOpenCvV2(srcCanvas,options)` | Dò contour/quad bằng OpenCV phiên bản mới; candidate được đưa vào finalize. |
| `detectDocumentQuadLearnedMask(srcCanvas,vc)` | Tạo mask/dò vùng theo profile visual case đã học. |
| `dilate(src,radius)` | Nở mask nhị phân để nối vùng cạnh. |
| `erode(src,radius)` | Co mask nhị phân để loại nhiễu. |
| `detectDocumentQuadColorV3(srcCanvas,cropStyle)` | Phân tích màu/biên để tìm giấy; dùng `rgbToHsv`, morphology và scoring. |
| `quadAreaRatio(points)` | Tính tỷ lệ diện tích quad so với ảnh. |
| `scoreDocumentQuad(candidate,srcCanvas)` | Scoring của nhánh detector legacy. |
| `orderQuadCorners(points)` | Sắp bốn điểm về thứ tự góc thống nhất. |
| `detectDocumentQuadOpenCv(srcCanvas)` | Detector OpenCV legacy, tìm contour và quad. |
| `detectDocumentQuadJscanify(srcCanvas)` | Gọi jscanify nếu sẵn sàng để tìm vùng tài liệu. |
| `warpPerspectiveFromQuad(srcCanvas,normPts)` | Nắn phối cảnh quad thành canvas; ưu tiên `ScanQuality.warpPerspective` và sửa sáng nếu sẵn, có nhánh OpenCV/canvas fallback. |
| `cropBoundingBoxFromQuad(srcCanvas,normPts)` | Cắt hình chữ nhật bao quad, dùng khi không warp được hoặc crop style yêu cầu. |
| `classifyByVisualFeatures(canvas,ctx)` | Phân loại sơ bộ theo màu/bố cục ảnh; trả loại tài liệu và confidence/features. |
| `classifyAndExtractFromOcrText(text,visualResult)` | Dùng text OCR để nhận dạng loại tài liệu/mã, kết hợp kết quả thị giác. |
| `parseCaptureFilename(filename)` | Phân tích quy ước tên file ảnh chụp để lấy metadata dùng cho grouping/đặt tên. |
| `handleIncomingFiles(fileList,options)` | Nhận file từ picker/drag/Drive; lọc loại, tạo page và URL, nạp ảnh, cập nhật state/render. |

### 4.3 Google Sheets và cài đặt

| Hàm | Chức năng / quan hệ |
|---|---|
| `spreadsheetId()` | Lấy ID từ input URL hoặc chuỗi ID. |
| `validSheetsToken()` | Kiểm tra token Sheets còn hạn (có buffer hết hạn). |
| `ensureSheetsGsi()` | Chờ Google Identity Services sẵn sàng hoặc nạp script. |
| `getSheetsToken()` | Lấy token OAuth Sheets, tái sử dụng token còn hạn. |
| `sheetsRequest(path,options)` | Gửi request Sheets API có token; xử lý phản hồi/lỗi. |
| `getMemorySheetTabName()` | Lấy tên tab dùng lưu bộ nhớ. |
| `setSheetsStatusBadge(text,tone)` | Cập nhật badge trạng thái Sheets trên UI. |
| `ensureMemorySheets()` | Kiểm tra/tạo cấu trúc sheet lưu memory cần thiết qua API. |
| `queueSheetsSync()` | Debounce/xếp lịch sync sau khi memory thay đổi. |
| `syncMemorySheets(background=false)` | Đồng bộ memory và pending deletes với spreadsheet; cập nhật badge, xử lý lỗi/token. |
| `setSettingsDirty(dirty)` | Đánh dấu form settings đã thay đổi/chưa lưu. |
| `activateSettingsTab(tabId)` | Chuyển tab trong modal cài đặt. |
| `syncSheetsAndAiUiFromStorage()` | Đồng bộ phần cấu hình Sheets/AI từ storage lên UI. |
| `syncAllSettingsToUi()` | Nạp toàn bộ settings lên các control. |
| `openSettingsModal()` | Mở modal settings, đồng bộ UI và trạng thái hiện hành. |
| `closeSettingsModal(force=false)` | Đóng modal; kiểm tra dirty state khi không force. |
| `saveAllSettingsAndApply()` | Lưu cài đặt UI xuống storage/state và áp dụng vào runtime. |

### 4.4 Google Drive, lọc và tải file

| Hàm | Chức năng / quan hệ |
|---|---|
| `readDriveCfg(key,fallback)` | Đọc cấu hình Drive từ localStorage. |
| `writeDriveCfg(key,val)` | Ghi cấu hình Drive. |
| `parseDriveFolderId(raw)` | Nhận ID thư mục từ URL hoặc ID thuần. |
| `syncDriveUiFromState()` | Render state Drive vào các control. |
| `syncDriveDraftFromUi()` | Đọc các field UI thành draft cấu hình. |
| `saveDriveUiToState()` | Validate và lưu draft vào state/storage. |
| `isDriveTokenValid()` | Kiểm tra token Drive và thời hạn. |
| `updateDriveAuthBadge(customText,tone)` | Cập nhật badge OAuth Drive. |
| `ensureGsiLoaded()` | Nạp/chờ Google Identity Services. |
| `getDriveTokenClient()` | Tạo/cached token client OAuth. |
| `requestDriveAccessToken(promptMode)` | Xin token truy cập Drive theo prompt mode. |
| `getDriveAuthMode()` | Xác định trạng thái/chế độ xác thực hiện tại. |
| `driveFetchRaw(url,options,retryOn401)` | Fetch Drive API, thêm token và thử refresh khi 401 nếu được phép. |
| `driveFetchJson(url,options)` | Bọc `driveFetchRaw`, parse JSON và báo lỗi. |
| `classifyDriveEntryKind(entry)` | Phân biệt thư mục, PDF, ảnh và loại entry khác. |
| `wildcardToRegExp(pattern)` | Chuyển pattern wildcard thành regex. |
| `parseFilterTokens(raw)` | Tách token lọc tên/đường dẫn. |
| `tokenMatchesText(token,name,path)` | So khớp token thường hoặc wildcard với metadata entry. |
| `matchesDriveFilters(entry)` | Áp dụng filter text/type/điều kiện entry. |
| `formatBytes(bytes)` | Hiển thị kích thước file dễ đọc. |
| `applyDriveFilters(preserveSelection=true)` | Tạo danh sách entry sau lọc và giữ lựa chọn nếu phù hợp. |
| `renderDriveBrowser()` | Vẽ breadcrumb, danh sách file/thư mục và nút thao tác. |
| `window.quickScanWithSubfolders()` | Handler quét thư mục gồm cả thư mục con; gọi scan với tùy chọn tương ứng. |
| `window.quickShowSubfolders()` | Chuyển nhanh bộ lọc/hiển thị sang thư mục con. |
| `window.quickResetDriveFilters()` | Xóa nhanh filter và render lại browser. |
| `scanDriveFolder(targetFolderId,navOptions)` | Liệt kê Drive folder, phân trang, thu thập entry và cập nhật navigation/browser. |
| `ensurePdfJsLoaded()` | Nạp/chờ PDF.js và cấu hình worker. |
| `renderPdfBlobToImageFiles(pdfBlob,pdfFilename,folderName)` | Render từng trang PDF bằng PDF.js thành `File` ảnh. |
| `downloadDriveEntriesWithProgress(entries)` | Tải các entry được chọn có worker/progress; chuyển PDF thành ảnh, gọi `handleIncomingFiles` cho kết quả. |
| `worker()` (nội bộ `downloadDriveEntriesWithProgress`) | Một worker trong pool tải/xử lý entry đến khi hết hàng đợi. |

### 4.5 Tài nguyên, trạng thái chung và tiện ích

| Hàm | Chức năng / quan hệ |
|---|---|
| `loadScriptOnce(src)` | Nạp script một lần, resolve/reject theo trạng thái tải. |
| `ensureOpenCv()` | Nạp/chờ OpenCV, xác định readiness và nạp/khởi tạo jscanify khi cần. |
| `showToast(msg,isError=false)` | Hiện thông báo thành công/lỗi. |
| `setAgentBusy(busy,text)` | Đổi trạng thái agent và thông báo trên header. |
| `escapeHtml(str)` | Escape nội dung trước khi ghép HTML động. |
| `getPageOrderInSet(page)` | Trả thứ tự trang của page trong set hiện tại. |
| `regroupPagesIntoSets()` | Gom/sắp xếp pages thành sets theo key, loại trang và learned rules; tính tên đầu ra. |
| `renderAllSets()` | Vẽ toàn bộ sets, cards, page actions, stats; cập nhật enabled/disabled của nút. |
| `window.updateSetFilename(setKey,newName)` | Lưu tên set người dùng sửa và render/cập nhật output name. |
| `window.mergeWithNextSet(setIdx)` | Gộp set hiện tại với set kế; học rule và regroup/render. |
| `window.quickRevertOriginal(pageId)` | Bỏ ảnh đã xử lý, trả page về original URL/blob và render lại. |
| `window.removeSinglePage(pageId)` | Xóa page, thu hồi URL, regroup/render. |
| `triggerDownload(blob,filename)` | Tạo object URL, bấm link download ẩn, thu hồi URL sau timeout. |

### 4.6 Chỉnh crop/zoom và OCR zone

| Hàm | Chức năng / quan hệ |
|---|---|
| `window.openQuadCropModal(pageId)` | Mở editor crop; nạp ảnh, lấy quad hiện có/dò ban đầu, khởi tạo modal. |
| `rebuildRotatedSourceCanvas()` | Tạo lại source canvas theo góc xoay hiện tại. |
| `drawInteractiveQuadEditor()` | Vẽ ảnh và quad/pin điều khiển trong modal crop. |
| `getPointerNormPos(e)` | Chuyển pointer/touch sang tọa độ normalized của canvas. |
| `onPointerDown(e)` | Bắt đầu kéo corner được chọn. |
| `onPointerMove(e)` | Cập nhật vị trí corner khi kéo và redraw. |
| `onPointerUp()` | Kết thúc kéo. |
| `applyZoomRender()` | Render ảnh zoom theo scale/offset hiện tại. |
| `closeImageZoomModal()` | Đóng modal zoom và dọn trạng thái. |
| `window.openImageZoomModal(pageId)` | Nạp ảnh page vào viewer zoom và mở modal. |
| `refreshDefaultOcrPatternIfAuto(oldCount,newCount)` | Cập nhật pattern tên mặc định khi số zone đổi nếu pattern còn ở chế độ tự động. |
| `updateOcrLivePreview()` | Dựng preview tên file từ pattern hiện tại và dữ liệu mẫu. |
| `renderOcrZonesSidebar()` | Render danh sách zone, trường label/clean mode và kết quả OCR. |
| `window.updateOcrDraftZone(idx,field,value)` | Cập nhật thuộc tính zone nháp, redraw/preview. |
| `window.removeOcrDraftZone(idx)` | Xóa zone nháp và cập nhật pattern/sidebar/canvas. |
| `drawOcrZoneCanvas()` | Vẽ ảnh, zone và khung kéo mới trên canvas OCR. |
| `getOcrCanvasNormPos(e)` | Chuyển pointer/touch sang tọa độ normalized OCR canvas. |
| `closeOcrZoneModal()` | Đóng OCR modal và reset drag/page state. |
| `window.openOcrZoneModal(pageId)` | Tải ảnh, chọn template phù hợp, khởi tạo zone/pattern và mở editor. |

### 4.7 PDF và ZIP

| Hàm | Chức năng / quan hệ |
|---|---|
| `buildPdfBytesForSet(setItem)` | Tạo PDF một trang cho mỗi ảnh trong set bằng PDFLib; giữ kích thước ảnh. |
| `window.downloadSingleSetPdf(setKey)` | Tìm set, bật trạng thái bận, build PDF và tải; bắt lỗi/toast. |
| `computeCrc32(uint8Arr)` | Tính CRC-32 cho dữ liệu entry ZIP. |
| `createZipFromEntries(entries)` | Tạo ZIP không nén trực tiếp bằng local headers, central directory và EOCD; dùng `computeCrc32`. |
| Listener `btnExportAllZip` | Duyệt tất cả sets, cập nhật progress, gọi `buildPdfBytesForSet`, `createZipFromEntries`, `triggerDownload`; dọn trạng thái trong `finally`. |
| Listener `btnClearAll` | Hỏi xác nhận, revoke URL, xóa pages/sets và cập nhật nút. |

## 5. Sự kiện giao diện quan trọng

Ngoài các hàm đặt tên, script gắn listener trực tiếp cho file input/dropzone, nút chạy agent, settings, Drive, Sheets, crop modal, zoom modal, OCR zone modal, export và clear. Các listener này là lớp điều phối: đọc control, gọi helper ở mục 4, bắt lỗi, cập nhật `disabled`, progress và toast. Các sự kiện `mousemove`/`mouseup`/`touchmove`/`touchend` phục vụ kéo quad và vẽ OCR zone; `resize` cập nhật viewer; `keydown` xử lý phím tắt/đóng modal theo trạng thái.

## 6. Mô hình dữ liệu khái quát

- **Page**: định danh, file/filename, original và processed blob/URL, loại tài liệu/label, mã trích xuất, set key, thứ tự trang, ghi chú AI, quad/rotation, kết quả OCR vùng và metadata học.
- **Set**: `setKey`, danh sách `pages`, loại/nhãn, output filename, cờ tên người dùng sửa.
- **Visual case**: fingerprint/profile ảnh, loại tài liệu, quad đã xác nhận, phương pháp và metadata để hướng dẫn các lần detect sau.
- **OCR zone template**: fingerprint ảnh, loại/trang áp dụng, danh sách zone normalized + clean mode, tên template và filename pattern.
- **Drive state**: cấu hình folder/filter/type, danh sách entry/navigation, token OAuth và trạng thái tải.
- **Sheets sync**: spreadsheet/tab, token/expiry, hàng đợi đồng bộ và pending deletes.

Tên field đầy đủ có thể thay đổi theo nhánh code; cấu trúc thực tế được khởi tạo trong `appState` và các biến đầu script.

## 7. Giới hạn và lưu ý triển khai

1. Đây là trang HTML đơn; sửa logic thường liên quan đồng thời event listener, state, helper và render.
2. Tên file `v1.1.0` không khớp chuỗi version trong title/status (`V1.1.3`). Khi phát hành nên thống nhất để tránh nhầm build.
3. OCR phụ thuộc tải Tesseract/WASM và tài nguyên ngôn ngữ; lần đầu có thể chậm.
4. Drive/Sheets cần OAuth client ID hợp lệ, scope và API được bật; token được quản lý phía trình duyệt.
5. PDF xuất ra nhúng ảnh đã xử lý; ZIP tự dựng theo kiểu stored (không nén). Số entry/kích thước chịu giới hạn ZIP classic và bộ nhớ trình duyệt.
6. `localStorage` phù hợp dữ liệu cấu hình/memory vừa phải; không nên lưu blob ảnh lớn ở đó.
7. Các detector ngoài được gọi theo điều kiện có mặt; mã cần giữ fallback để trang vẫn hoạt động khi tài nguyên tùy chọn không tải.

## 8. Gợi ý định vị trong HTML

Các số dòng thay đổi theo phiên bản. Tìm các tiêu đề section trong script: `1. TRẠNG THÁI HỆ THỐNG`, `2. PHÂN TÍCH TÊN FILE`, `3. THUẬT TOÁN AI VISION`, `4. CHẠY AI AGENT`, `5. GOM NHÓM`, `6. TRÌNH KÉO 4 GÓC`, `7. GHÉP ... PDF`. Drive/Sheets/settings nằm giữa section 1 và section 2.
