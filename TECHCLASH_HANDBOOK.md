# TECH CLASH LIVE RANKING — SỔ TAY VẬN HÀNH & TÁI SỬ DỤNG

Tài liệu tổng hợp toàn bộ kiến trúc, tính năng, cách vận hành và hướng dẫn deploy lại hệ thống **TECH CLASH 2026 (MindX Thái Nguyên)** cho các giải đấu tiếp theo.

---

## 1. Tổng quan các trang (Pages)
| Trang | Đường dẫn | Mục đích |
| :--- | :--- | :--- |
| **Admin / Trọng tài** | `/admin.html` | Bấm giờ 30s/90s, chấm điểm sa bàn, điều khiển OBS từ xa, phát video, cào Google Sheet, xuất Excel/PDF |
| **OBS Main (16:9)** | `/obs.html` | Màn hình phát livestream chính (Chroma Key / Camera Alpha / Video To / BXH / Kết quả / Video Full) |
| **Timer Rời** | `/timer.html` | Màn hình đồng hồ đếm ngược cỡ lớn cho sân khấu LED (tự hiện kết quả 10s sau khi hết giờ) |
| **Next Round Rời** | `/next-round.html` | Màn hình mời 2 đội tiếp theo chuẩn bị (hiển thị tên lớp, học sinh & badge `MÃ: A01..B19`) |

---

## 2. Các tính năng nổi bật đã hoàn thiện
1. **Chấm điểm 0ms & Đồng bộ Real-time (`SSE + REST`)**:
   - Chống lag khi bấm `++` liên tục nhờ cập nhật DOM trực tiếp tại chỗ, debounce `POST /api/state` 120ms và lọc phản hồi SSE tự dội ngược bằng `_senderId`.
   - Hỗ trợ đầy đủ **Bảng A (VEX GO)** và **Bảng B (VEX IQ - Xếp chồng cốc x2)**.
   - Đội phát sinh thêm tay chưa có trận trong lịch (`Trận #?`) có thể **nhập tay điểm Lượt 1 & Lượt 2** trực tiếp trên bảng Live Ranking.
2. **Phát Video Full Màn Hình & Màn Hình Chờ**:
   - Nút **`🔁 Màn Hình Chờ Thi Đấu (4 Video Xuyên Suốt)`** phát lặp vòng 4 video: *Hướng dẫn thi → Góc nhìn phụ huynh → Góc nhìn học sinh → Phỏng vấn nhà vô địch*.
   - Toàn bộ 4 video được `obs.html` tải trước vào RAM (`Blob URL`) ngay khi mở trang để phát mượt tức thì.
   - Trang Admin tắt toàn bộ âm thanh, chỉ phát trực tiếp trên các màn OBS.
3. **Nạp dữ liệu & Xuất báo cáo**:
   - `/api/scrape-sheet` tự động dò cột Bảng A & Bảng B từ Google Sheet; `parsePastedBracketData` lọc sạch cột nhiễu khi Copy-Paste.
   - Xuất PDF dùng font `Be Vietnam Pro` / `Segoe UI` chuẩn tiếng Việt, tách riêng **`💾 Lưu PDF Thi Đấu`** (ẩn cột `Đang thi / Chưa thi`) và **`🖨 In Lịch Thi Đấu`**.
4. **Hiệu ứng OBS**:
   - Viền sáng neon chạy quanh tất cả 4 khung (`@keyframes tcBorderChase`).
   - Transitions 1.5s + nút fun `Đá Bay MindX ➔ Lên Logo TN` + `Switch Backdrop`.

---

## 3. Chạy lại trên máy cá nhân (Local) hoặc Deploy Railway

### Chạy Local (không cần Internet):
```bash
cd D:\Workspace\techclash-live-ranking
node server.js
```
Mở `http://localhost:8088/admin.html` và `http://localhost:8088/obs.html`.

### Deploy lên Railway:
- **GitHub**: `bluewhale522/techclash-live-ranking` (`main`)
- **Railway Project ID**: `25bd068f-7e6d-4c8d-ba24-ee2c62f92566`
- **Railway Service ID**: `1afa4e7e-858a-4b37-a180-52b248c48c95`
- Lưu ý: Khi lưu `live-state.json` bằng PowerShell, **không được để UTF-8 BOM** (Node.js sẽ lỗi `JSON.parse` nếu có BOM, dù `server.js` đã có bước tự lọc `.replace(/^\uFEFF/, '')`).

---

## 4. Lưu ý trình duyệt khi mở `obs.html`
- Nếu mở `obs.html` bằng Chrome/Edge (thay vì Browser Source của OBS Studio), vào **Site Settings → Sound → Allow** để Chrome cho phép tự động phát tiếng video ngay khi Admin bấm nút mà không cần bấm nút Unmute.
