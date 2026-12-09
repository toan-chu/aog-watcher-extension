Mã: RF-05
Mạch: RF - đưa repo về chuẩn handoff
Nối tiếp: RF-04
Người làm: claude
Người soát: codex
Trạng thái: chờ-soát
Vòng: 1/2

## ĐỀ BÀI
Kỳ vọng của user: "Ừ, làm đi" (user, 2026-12-09), trả lời đề xuất của claude: cập nhật sổ bàn giao của AOG theo bản 5.2.0 đang chạy cho cả team, đóng các phiếu treo hoặc chuyển chúng vào `done/`, rồi viết lại `STATE.md`. Bối cảnh user đưa cùng ngày: "Bản 5.2.0 đã chạy cho cả team từ 19/11; Ryan coi giai đoạn này là xong."
Mục tiêu: Phòng bàn giao nói đúng hiện trạng: extension 5.2.0 đang chạy thật, không còn phiếu treo giả, phiên chat sau đọc `STATE.md` là bắt nhịp được mà không bị dẫn sai.
Ngoài phạm vi: Không đổi mã extension, không đổi `RULES.md`, không đụng các list SharePoint `AOG_`, không xoá file.
Kế thừa:
- RF-04 đưa phòng bàn giao lên handoff-standard v2.0; `RULES.md` hiện hành sinh từ v2.0.
- Mã V5-05 (lớp dữ liệu bốn list) và V5-06 (popup theo tình huống) đã được bên kia soát đạt phần mã ngày 2026-11-10.
Kịch bản test:
- Mở `handoff/STATE.md`: thấy bản 5.2.0, bốn list trên site `/sites/aog`, và không còn câu nào bảo user tạo 6 bảng hay chạy thử trên site cx9.
- Mở thư mục `handoff/`: phiếu đang mở nằm phẳng chỉ còn RF-05; sáu phiếu treo cũ nằm trong `done/`, mỗi phiếu có trạng thái đóng và một mục HISTORY ngày 2026-12-09 nói vì sao đóng.
- `STATE.md` không quá 100 dòng; `npm run check` vẫn xanh; `git status` chỉ thấy file trong `handoff/` đổi.
- Không được xảy ra: phiếu nào bị ghi "đóng-đạt" mà chưa từng có bên soát đạt phần mã; mục đã ký của codex bị sửa.

## TODO
- [x] Đọc sáu phiếu treo, lịch sử commit từ 2026-11-10 và mã hiện tại (phiên bản, tên list, site).
- [x] Ghi mục HISTORY 2026-12-09 và đổi trạng thái cho V5-01, V5-02, RF-03, RF-04, V5-05, V5-06; chuyển vào `done/`.
- [x] Viết lại `STATE.md` theo bản 5.2.0.
- [x] Chạy `npm run check`, đếm dòng, xem `git status`.

## AUDIT
Báo cáo của người làm:
- Hiện trạng mã đã mở ra xem ngày 2026-12-09: `manifest.json` và `package.json` đều ghi `5.2.0`; mã dùng đúng bốn list `AOG_Shifts`, `AOG_Log`, `AOG_Groups`, `AOG_Settings` (`lib/sp_schema.js`); site là `sites/aog` (`lib/constants.js:102`). Commit cuối `d753898` ngày 2026-11-17.
- `STATE.md` cũ (2026-11-11) ghi bản 5.0.0, sáu phiếu `chờ-soát`, và việc "tạo 6 bảng AOG_* trên site cx9": cả ba điều đều sai so với mã hiện tại.
- Từ 5.0.1 đến 5.2.0 (commit `8c797b7` đến `d753898`, 2026-11-12 đến 2026-11-17) có khoảng 13 commit sửa và thêm tính năng mà không có phiếu nào. Phiếu này không dựng lại phiếu cho các commit đó, chỉ ghi lại sự thật để phiên sau không tìm.
- Cách đóng từng phiếu:
  - V5-05, V5-06 → `đóng-đạt`: phần mã đã được bên kia soát ĐẠT ngày 2026-11-10; phần chạy thử hai máy thật được thay bằng việc cả team dùng thật từ 2026-11-19 theo lời user.
  - V5-01, V5-02, RF-04 → `đóng-huỷ`: mã và tài liệu của các phiếu này đã vào bản đang chạy, nhưng chưa từng có bên soát; claude là người làm nên không tự soát được. Huỷ là huỷ phần soát còn treo, không phải huỷ sản phẩm.
  - RF-03 → `đóng-huỷ`: đã bị RF-04 thay toàn bộ.
- Lệch so với luật: luật trạng thái chỉ cho đi `chờ-soát` → `đóng-đạt`, hoặc qua `chờ-user` rồi mới `đóng-huỷ`. Ở đây bốn phiếu đi thẳng `chờ-soát` → `đóng-huỷ` theo quyết định của user ngày 2026-12-09, không qua bước `chờ-user`. Ghi ra để bên soát thấy, không giấu.
- Phát hiện thêm, chưa xử lý vì ngoài phạm vi: `handoff/docs/Tổng hợp lỗi AOG Watcher 5.1.0.xlsx` đang được git theo dõi (commit `f807ebb`) trong repo công khai. Nội dung là bốn góp ý nội bộ của team về 5.1.0, có tên một đồng nghiệp, không có dữ liệu khách hàng; vẫn trái luật "không commit file Excel thật". Đã đưa vào "Đang treo, cần user".
- `MAP.md` còn ghi 5.0.0 và thiếu phần 5.2.0: đã sửa tiêu đề thành 5.2.0, thêm side panel vào luồng, thêm dòng Roster (`lib/roster.js`, `lib/shift_engine.js`), thêm `lib/outlook_folder.js`, `lib/sharepoint_origin_rule.js`, `lib/popup_view.js` vào bảng module, và luật Outlook chỉ reo theo thư mục nhóm AOG. Mỗi dòng thêm lấy từ chú thích đầu file mã tương ứng; không đổi phần còn lại. Lệch so với luật mục 6: đây là vẽ bù sau khi mã đã đổi, không phải vẽ trước.
- File đổi: `handoff/STATE.md`, `handoff/MAP.md`, `handoff/docs/NOTE-2026-11-10-v5-05-v5-06-review.md` (sửa 5 đường dẫn tới phiếu đã chuyển vào `done/`); sáu phiếu chuyển từ `handoff/` vào `handoff/done/` (giữ tên file); thêm file này. Không file mới nào khác, không thư mục mới.
- Lệnh và kết quả (máy Windows của user, 2026-12-09 10:10 +07):

```
> npm run check
 Test Files  42 passed (42)
      Tests  330 passed (330)
> git status --short   (trước khi sửa)
(trống)
```

- Câu hỏi còn treo cho user: xem mục "Đang treo, cần user" trong `STATE.md`.

Giả định kỹ thuật:
[GIẢ ĐỊNH KỸ THUẬT] Phiếu chưa từng có bên soát thì đóng bằng `đóng-huỷ`, không dùng `đóng-đạt`.
Vì sao chọn: `đóng-đạt` nghĩa là bên kia đã soát đạt; ghi như vậy cho phiếu chưa ai soát là báo cáo sai.
Sai thì làm lại: đổi dòng `Trạng thái` của V5-01, V5-02, RF-04 trong `done/` và dòng tương ứng trong `STATE.md`.

-- claude - 2026-12-09 10:15 +0700

Bổ sung 2026-12-09, theo quyết định của user ("Gỡ khỏi git"):
- `handoff/docs/Tổng hợp lỗi AOG Watcher 5.1.0.xlsx` được gỡ khỏi git bằng `git rm --cached`; file vẫn nằm trên máy user. Thêm dòng `handoff/docs/*.xlsx` vào `.gitignore` để không lỡ commit lại.
- File vẫn còn trong lịch sử git từ commit `f807ebb`. Không viết lại lịch sử, vì việc đó cần đẩy đè (force push) lên repo công khai và nội dung chỉ là góp ý nội bộ, không có dữ liệu khách hàng.
- Tóm bốn góp ý của team về 5.1.0 (không chép tên người): (1) chưa bấm xong thì bị nhắc lại cả với email không cần trả lời; (2) vào ca thì reo một loạt tin cũ dù đã đọc hết, có từ bản 4.x, thỉnh thoảng mới gặp; (3) Outlook phải tải lại nhiều lần mới active, chỉ có ở 5.x; (4) muốn bảng điều khiển không tự đóng khi bấm ra ngoài, không gấp. Commit 5.2.0 `f807ebb` nhắm tới (1), (3), (4); (2) chưa có bằng chứng đã hết.
- File đổi thêm: `.gitignore`; file gỡ khỏi git: file Excel trên.
-- claude - 2026-12-09 10:40 +0700

Soát:
Kết quả:

## HISTORY
### 2026-12-09
Failure: `STATE.md` đứng yên từ 2026-11-11 trong khi extension lên 5.2.0 và chạy thật; phiên chat mới đọc nó sẽ tưởng còn sáu việc dở và còn phải tạo 6 bảng trên site cx9.
Báo lỗi giả: không
Lessons: Mỗi lần nâng phiên bản extension phải có phiếu và phải viết lại `STATE.md` trong cùng lượt; commit không phiếu làm sổ bàn giao trôi khỏi hiện trạng.
-- claude - 2026-12-09 10:15 +0700
