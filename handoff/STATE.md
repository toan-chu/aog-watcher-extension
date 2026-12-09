Cập nhật: 2026-12-09 10:25 +0700 - bởi claude

## Việc đang mở
RF-05 - người làm claude - chờ-soát - vòng 1/2 (đồng bộ sổ bàn giao với bản 5.2.0; chờ codex soát)

Extension bản 5.2.0 (commit `d753898`, 2026-11-17) chạy thật cho cả team từ 2026-11-19. User coi giai đoạn phát triển này là xong; hiện tạm dừng phát triển.
Dữ liệu: bốn list trên site SharePoint `/sites/aog` — `AOG_Shifts` (khung trực, các cột đếm là căn cứ tính tiền trực đêm), `AOG_Log` (nhật ký, tự xoá sau 90 ngày), `AOG_Groups` (nhóm chat cần canh), `AOG_Settings` (cài đặt chung).

## Hôm qua
- 2026-12-09: RF-05 đóng sáu phiếu treo từ tháng 9–11 (V5-05, V5-06 đóng-đạt; V5-01, V5-02, RF-03, RF-04 đóng-huỷ phần soát vì chưa từng có bên soát) và viết lại file này; `MAP.md` lên 5.2.0.
- Từ 5.0.1 đến 5.2.0 (2026-11-12 đến 2026-11-17) có khoảng 13 commit không có phiếu: lịch trực đêm, Test tab, canh thư mục nhóm AOG trong Outlook, side panel, khớp Outlook và WhatsApp tiếng Việt.
- `npm run check` trên máy Windows của user ngày 2026-12-09: 42/42 tệp, 330/330 test đạt.

## Vừa đóng
RF-05 dọn ngày 2026-12-09: V5-05, V5-06 - đóng-đạt; V5-01, V5-02, RF-03, RF-04 - đóng-huỷ
V5-09, V5-08 - đóng-đạt - 2026-11-11
V5-07 - đóng-hỏng - 2026-11-11

## Đang treo, cần user
- Góp ý của team về 5.1.0 (bốn mục, tóm trong AUDIT của RF-05): số 1, 3, 4 đã được 5.2.0 nhắm tới; số 2 (vào ca thì reo một loạt tin cũ) chưa có bằng chứng đã hết. Team còn gặp lỗi số 2 không?
- Dùng cột `ChatType` của `AOG_Groups` để tách nhóm `Flyer` và nhóm `Customer`: khi nào cần?
- Đề xuất luật cho `RULES.md`:
  - "Phải chụp lại đủ mọi trạng thái màn hình rồi mới giao một thay đổi giao diện" (bài học V5-02).
  - "Mỗi lần nâng phiên bản extension phải có phiếu và phải viết lại `STATE.md` trong cùng lượt" (bài học RF-05).
  - "Mọi truy vấn `AOG_Log` phải lọc theo `RecordType`, vì dòng Event cũng mang `MachineId`."
  - "Nguồn vừa gửi alert được tính là còn sống; không được chỉ dựa vào nhịp CONTENT_HEALTH."
  - "CSS có `display` riêng đè thuộc tính `hidden`; phải giữ luật `[hidden] { display: none !important }`."

## Bẫy đã biết
- Máy của user chạy được `npm run check` thẳng trên Windows (Node 24); phiên chạy từ Linux vẫn phải dùng bản sao riêng theo `RULES.md`.
- Commit không phiếu làm sổ bàn giao trôi khỏi hiện trạng: trước khi tin `STATE.md`, so phiên bản trong `manifest.json` với dòng đầu file này.
- Không đụng các list `AOG_` khi làm repo Control Tower Workspace.
- File Excel của team đặt trong `handoff/docs/` chỉ nằm trên máy (`.gitignore` chặn `handoff/docs/*.xlsx`); muốn agent khác đọc thì tóm nội dung vào phiếu.

## Báo lỗi giả
Tháng này: 0
