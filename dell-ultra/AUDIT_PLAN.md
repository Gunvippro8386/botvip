# DELL ULTRA – Giai đoạn 1 (Kiểm toán) & Giai đoạn 2 (Kế hoạch)

File gốc: `Dung_XUAN01.mq5` – header `DELL_TREND_M5_HF_SIEU_V4`, `#property version "18.20"`, 2511 dòng, 1 file duy nhất (không có .mqh).
Đã đọc toàn bộ 2511 dòng. Chưa compile (môi trường này không có MetaEditor).

---

## GIAI ĐOẠN 1 – PHÂN TÍCH

### 1.1 Kiến trúc hiện tại

Một EA đơn chart quản lý 2 symbol (XAUUSDm, BTCUSDm) qua mảng `Pairs[2]`.

| Sự kiện | Việc làm |
|---|---|
| `OnInit` | Chống chạy trùng (GlobalVariable OWN/HB), phát hiện Hedging, tạo handle chỉ báo, nạp trạng thái ngày, tạo nút, `EventSetTimer(1)` |
| `OnTimer` (1 giây) | Quét bot khác → spread TB → khóa ngày → dọn GV → **quản lý lệnh** → dashboard → **tìm tín hiệu** cả 2 cặp |
| `OnTick` | Khóa ngày + quản lý lệnh |
| `OnTradeTransaction` | Khi đóng lệnh: ghi dữ liệu học + CSV |
| `OnChartEvent` | Nút "MO LAI BOT" / "TAM DUNG VAO LENH" |

Dữ liệu bền vững lưu bằng **GlobalVariables** (R ban đầu, đỉnh lợi nhuận, SL ảo, partial, MAE, trạng thái ngày, bộ nhớ học).

Chỉ báo: EMA200 H1, EMA20/50 M15, EMA9/21 + ADX14 + RSI14 + ATR14 trên khung tín hiệu (**M3** mặc định).

### 1.2 Chiến lược hiện tại

Ba kiểu vào lệnh trên nến đã đóng của khung tín hiệu:
1. **Trend** – EMA9 > EMA21 (+ tùy chọn H1/M15), điểm 0–4 (giá>EMA21, +DI>-DI, RSI>50, ADX) ≥ `InpMinScore`.
2. **Pullback** – râu nến chạm EMA9, đóng trên EMA9, nến xanh.
3. **Reversal** – giá ở ≤20% / ≥80% con sóng swing M15, nến quay đầu, RSI, ADX không quá mạnh ngược chiều.

Bộ lọc: tin USD (Calendar), phiên, spread (4 lớp), ATR chết, EMA dính, đi ngang, chuỗi thua, chống đuổi giá, "vị trí trong con sóng", nến H1/H4 rút râu (nới điều kiện + cho thêm 3 lệnh).

Quản lý lệnh: SL ATR + râu nến + sau swing (trần 2.2 ATR, sàn $3 vàng), TP cố định 1.3R, hòa vốn 0.5R, khóa nấc 2 ở 0.65R, trailing ATR/EMA/đáy-đỉnh nến, khóa 55% đỉnh lợi nhuận, kéo TP xa khi xu hướng còn, SL ảo dự phòng, chốt 50% ở 1R.

### 1.3 Chức năng TỐT – nên giữ

| # | Chức năng | Vị trí |
|---|---|---|
| G1 | SL thật gửi kèm lệnh; nếu lệnh mở ra không có SL → đóng ngay | 1413, 1427, 2074 |
| G2 | SL chỉ di chuyển theo hướng giảm rủi ro (target khởi đầu = oldSL, chỉ cải thiện) | 2155–2228 |
| G3 | Kiểm tra Stop Level + Freeze Level khi đặt/sửa SL | 308, 2265 |
| G4 | Chặn mở lệnh ngược chiều cùng cặp; Netting → tối đa 1 vị thế/cặp | 568, 591 |
| G5 | Chống chạy trùng instance + khóa slot nguyên tử `GlobalVariableSetOnCondition` | 921–956 |
| G6 | Lọc spread nhiều lớp (theo ATR, % SL, đột biến so với TB) | 1737–1758 |
| G7 | Smart SL: ATR + râu nến TB + sau swing, có trần/sàn | 1307 |
| G8 | Hòa vốn / khóa nấc / khóa theo % đỉnh lợi nhuận / trailing ATR-EMA-nến | 2176–2225 |
| G9 | Chống đuổi giá (5 kiểm tra) – hiện đang TẮT | 1462 |
| G10 | Swing fractal khung M15 | 1582 |
| G11 | Nến H1/H4 rút râu (nên giữ làm **thành phần điểm**, bỏ phần "thêm lệnh") | 1623 |
| G12 | Khóa ngày theo % + nút Mở lại / Tạm dừng | 822, 865 |
| G13 | Lý do chặn lệnh `BlockReason` (nền tảng tốt cho mục 9) | 244 |
| G14 | Kiểm tra margin trống, trần tổng rủi ro mở | 1372–1386 |
| G15 | Giải phóng handle chỉ báo khi OnDeinit | 2499 |
| G16 | Cắt lệnh vàng chiều thứ 6 | 485, 2067 |

### 1.4 Lỗi logic / kỹ thuật phát hiện được

**Mức nghiêm trọng (ảnh hưởng an toàn vốn / sai spec):**

| # | Lỗi | Dòng | Hậu quả |
|---|---|---|---|
| L1 | `CalcLot`: `if(lot < InpFixedLot) lot = InpFixedLot` – luôn ép lên lot tối thiểu dù vượt ngân sách rủi ro | 369 | Vi phạm yêu cầu "0.01 vượt 0.5% thì KHÔNG mở lệnh" |
| L2 | Bot tự học **tăng lot** ×1.25 khi bối cảnh tốt | 1223, 1365 | Vi phạm "không tự tăng lot" |
| L3 | Nhồi lệnh mặc định không cần lệnh trước có lãi/SL dương (`InpStrictPyramid=false`), cách nhau chỉ 0.05 ATR, tối đa 10 lệnh/cặp, cooldown 0 giây | 32–36 | Có thể mở 10 lệnh gần như cùng giá → rủi ro dồn; vi phạm mục 6 |
| L4 | EA khác: mặc định `OTHER_CLOSE_ALL` (đóng chart có bất kỳ EA nào) + tùy chọn đóng lệnh của bot khác | 133, 137 | Vi phạm mục 14 (mặc định chỉ cảnh báo). Hiện tại an toàn chỉ vì `InpScanOtherBots=false` |
| L5 | Bộ cấu hình đang ở chế độ "TEST" rất lỏng: ADX ≥ 5, điểm ≥ 1/4, tắt lọc H1, tắt chống đuổi giá, tắt lọc đi ngang, không nghỉ sau chuỗi thua | 44–67, 115 | Vào lệnh gần như mọi nến → nhiễu, phí spread cao |
| L6 | Daily Loss Limit 10% (spec 5%) | 203 | |
| L7 | `ResolveSymbolName` tự đổi `XAUUSDm` → `XAUUSDM` hoặc tên khác hoa/thường | 271 | Vi phạm "chỉ giao dịch chính xác XAUUSDm/BTCUSDm" |

**Mức trung bình (sai chức năng):**

| # | Lỗi | Dòng | Hậu quả |
|---|---|---|---|
| L8 | Chốt 50% ở 1R với lot 0.01: `NormalizeVol(0.005)` bị ép lên 0.01 → phần còn lại = 0 → bỏ qua, **không bao giờ chốt một phần** | 2141–2150, 336 | Chốt từng phần hiện không hoạt động với lot 0.01 |
| L9 | `CleanupClosedRiskVars` (OnTimer) xóa biến đỉnh lợi nhuận `DTM15_K_` có thể **trước** khi `OnTradeTransaction` đọc nó → MFE = 0 | 448, 2312 | Dữ liệu học TP sai |
| L10 | Biến MAE `DTM15_LA_<ticket>` và `DTM15_V_`… không được dọn nếu tắt học → rò rỉ GlobalVariables | 2108 | GV tích lũy dần |
| L11 | `ExecuteEntry` tìm vé bằng "vị thế mới nhất cùng chiều" thay vì `trade.ResultDeal()` → có thể gắn R/dữ liệu học vào nhầm vị thế | 1422 | |
| L12 | Khoảng SL dùng cho lọc spread (`atr*slMult`) khác khoảng SL thật (`SmartStopDist`) | 1735 vs 1361 | Lọc spread không nhất quán |
| L13 | `MathRand()` không có `MathSrand()` → "explore 10%" luôn ra cùng chuỗi | 1210 | |
| L14 | Lọc tin: trong Strategy Tester và khi Calendar lỗi trả về 0 → coi như "không có tin", không báo NEWS DATA UNAVAILABLE | 673 | |
| L15 | Rủi ro tính theo Balance (không theo Equity); không kiểm tra rủi ro theo % cho từng lệnh khi dùng lot cố định | 365, 1374 | |
| L16 | Học thống kê: không tách phiên/loại lệnh trong đánh giá, không có out-of-sample, không có nút khôi phục mặc định, lưu ở GV (bị xóa sau 4 tuần không truy cập) | 1135–1305 | |

**Mức nhẹ:**
- L17 `NormalizeVol` dùng `NormalizeDouble(v,2)` – sai với broker có volume step 0.001.
- L18 `ConsecLosses` đếm cả deal chốt một phần là 1 "lệnh".
- L19 CSV: cột tiêu đề không khớp dòng CLOSE.
- L20 `CloseAllBotPositions` không kiểm tra retcode / thử lại.
- L21 Dashboard không có Win Rate, Profit Factor, Realized P/L hôm nay, Drawdown.
- L22 Tín hiệu chỉ quét trong `OnTimer` (1 giây) – chấp nhận được, nhưng nên quét khi có nến mới trong `OnTick`.
- L23 `#property strict` là của MQL4 – vô hại trong MQL5.

### 1.5 Trùng lặp
- 3 cơ chế "chống mua đỉnh/bán đáy" chồng nhau: `AntiChaseBlock`, `InpUseLocation`, `InpMaxDistEMAATR`.
- 2 cơ chế chặn nến dài: `InpAC_MaxBarATR` và `InpLoc_MaxBarATR`.
- 5 cơ chế dời SL cùng lúc (BE, Lock2, ATR, EMA, nến, % đỉnh) – hoạt động đúng nhưng khó kiểm thử.
- `TP cố định 1.3R` + `chốt 50% ở 1R` + `kéo TP xa` mâu thuẫn với mô hình 3 tầng 30/30/40.

### 1.6 Chức năng spec yêu cầu nhưng CHƯA có
Breakout engine (phá đỉnh/đáy + nến thân mạnh + ATR mở rộng + chống false breakout), Market Regime, Entry Quality Score 0–100, TP 3 tầng, Entry Forecast (LOW/MEDIUM/HIGH/READY), giải thích PASS/FAIL theo từng điều kiện, Performance Analytics (24h/7d/30d/toàn bộ), trade log dễ đọc, Emergency Stop, dashboard đầy đủ.

---

## GIAI ĐOẠN 2 – KẾ HOẠCH

### 2.1 Cấu trúc file đề xuất
**Một file `DELL_ULTRA.mq5`** (dễ cài: chỉ chép vào `MQL5/Experts/`), chia 19 module bằng các `class`/khối rõ ràng theo mục 17 của spec. Ước tính 4.500–6.000 dòng.

### 2.2 Giữ nguyên (chỉnh tham số nếu cần)
G1–G16 ở trên. Các kiểu vào lệnh Trend/Pullback cũ giữ lại làm thành phần trong Smart Entry.

### 2.3 Sửa
| Hạng mục | Thay đổi |
|---|---|
| Lot | Lot cố định 0.01/vị thế; nếu rủi ro gói lệnh > 0.5% Equity → giảm số chân (3→2→1) hoặc **không vào** (L1) |
| Tự học | Chỉ điều chỉnh **trọng số điểm** và ngưỡng trong biên ±20%, không đụng lot/SL rộng hơn (L2, L16); lưu file trong `MQL5/Files`, cần ≥ 30 mẫu, có tắt/bật + reset |
| Nhồi lệnh | Bắt buộc 6 điều kiện mục 6, khoảng cách ≥ 1 ATR (L3) |
| EA Manager | Mặc định CẢNH BÁO; đóng chart/lệnh cần 2 input xác nhận riêng + log (L4) |
| Mặc định | Cấu hình an toàn theo spec (L5, L6) |
| Symbol | Chỉ đúng tên nhập vào, báo lỗi nếu không có/không cho giao dịch (L7) |
| Chốt lời | Thay chốt 50% + TP 1.3R bằng 3 tầng (L8) |
| Lỗi L9–L20 | Sửa hết |
| Khung | Tín hiệu M5 (thay M3), cấu trúc M15, xu hướng H1 |

### 2.4 Mới
Breakout Engine, Market Regime, Entry Score 0–100, TP 3 tầng, Emergency Stop, No-Trade Explanation (PASS/FAIL), Entry Forecast, Performance Analytics, Dashboard 60 giây, Trade Logger dễ đọc, News "DATA UNAVAILABLE".

### 2.5 Chức năng MQL5 KHÔNG làm được trực tiếp
| Yêu cầu | Giới hạn | Giải pháp |
|---|---|---|
| Ngừng giao dịch của EA khác mà không gỡ nó | MQL5 không có API bật/tắt EA khác | Chỉ cảnh báo; hoặc đóng chart chứa EA (`ChartClose`) khi được cho phép |
| Gỡ EA khỏi chart giữ nguyên chart | Không có API | `ChartClose` (đóng cả chart) – cần xác nhận |
| Biết Magic Number của EA khác | Không đọc được từ chart | Suy ra từ vị thế đang mở theo symbol |
| Tin tức trong Strategy Tester | Calendar không có dữ liệu lịch sử trong tester | Báo NEWS DATA UNAVAILABLE, không chặn |
| EA Manager trong tester | Tester chỉ có 1 chart | Chỉ kiểm thử trên Demo |

### 2.6 Xung đột tiềm ẩn
- Chạy cùng bản cũ trên cùng tài khoản: **phải đổi Magic Number** (mặc định mới khác 909093).
- GlobalVariables tiền tố `DTM15_` của bản cũ: bản mới dùng tiền tố khác, không đọc/xóa của bản cũ.
- Tài khoản Netting: 3 vị thế 0.01 không thể tồn tại riêng → dùng 1 vị thế 0.03 + đóng một phần 0.01 tại TP1/TP2 (cần kiểm thử trên Demo).
- Risk 0.5% với 3 × 0.01: xem mục câu hỏi bên dưới.

### 2.7 Kiểm thử (do người dùng chạy)
Compile trong MetaEditor → Strategy Tester "Every tick based on real ticks", XAUUSDm + BTCUSDm, ≥ 6 tháng, chia in-sample/out-of-sample → Demo ≥ 2 tuần.
