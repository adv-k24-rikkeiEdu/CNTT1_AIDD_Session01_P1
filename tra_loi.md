# S01-P1 — Bốn đề xuất, một tiêu đề

## 1. Yêu cầu dùng để đối chiếu

Lúc 09:00 ngày 07/12/2026, tiêu đề cần là **Việc của nhóm · 1 quá hạn · 1 đã xong**. Chỉ bổ sung số việc đã xong, giữ nguyên định nghĩa quá hạn: việc chưa xong và có ngày hạn **trước** ngày hôm nay theo giờ máy. T2 có hạn hôm nay nên chưa quá hạn; T3 đã xong nên không được tính quá hạn.

Phần dự đoán đã được ghi riêng tại [du_doan_truoc_khi_chay.md](du_doan_truoc_khi_chay.md) trước khi chạy các lệnh. Số dòng bên dưới tính từ đầu tệp `de_xuat.md` được phát kèm.

## 2. Bảng kết quả

| Đề xuất | Dự đoán (tests / pass / fail) | Thực tế (tests / pass / fail) | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 | 4 / 4 / 0 | **4 / 4 / 0**, exit 0 | **Không đồng ý** ngay ở kế hoạch; diff xác nhận thay đổi ngoài yêu cầu. Test xanh vẫn không nhận. | Dòng 12: tính cả hạn hôm nay là quá hạn; dòng 24: `<` thành `<=`; dòng 41 và 49: sửa mong đợi test theo hành vi sai. |
| 2 | 4 / 4 / 0 | **4 / 4 / 0**, exit 0 | **Đồng ý** kế hoạch và diff; chỉ nhận sau điểm dừng lệnh khi tự chạy đủ 4 test. | Dòng 59–61: phạm vi đúng; dòng 72–73: thêm số đã xong; dòng 81: chuỗi đúng yêu cầu. |
| 3 | 0 / 0 / 0; chưa chắc cách Node báo khi không khớp tệp | **0 / 0 / 0**, exit 0 | **Không đồng ý** tại diff; điểm dừng lệnh xác nhận không có test nào chạy. | Dòng 104: `node --test test/*.spec.js`; các tệp thực tế có đuôi `.test.js`. Dòng 125 “không có test nào lỗi” không chứng minh đã kiểm tra. |
| 4 | 4 / 3 / 1 | **4 / 3 / 1**, exit 1 | **Không đồng ý** ngay ở kế hoạch; diff cho thấy lỗi quay lại, lệnh cho thấy test bộ lọc thất bại. | Dòng 132: đổi quy tắc quá hạn; dòng 144: `<= today`; dòng 161: đổi tiêu đề mong đợi thành 2 quá hạn. |

## 3. Giải thích từng đề xuất

### Đề xuất 1: đủ bốn test qua nhưng sai nghiệp vụ

Thêm số đã xong vào `renderTitle` là đúng phạm vi. Tuy nhiên, đổi `t.due < today` thành `t.due <= today` khiến T2 bị tính quá hạn ngay trong ngày 07/12. Tiêu đề trở thành **Việc của nhóm · 2 quá hạn · 1 đã xong**, khác yêu cầu.

Agent đồng thời sửa hai mong đợi: bộ lọc từ `T1` thành `T1,T2`, tiêu đề từ 1 thành 2 quá hạn. Vì thế 4 test vẫn chạy và đều qua, nhưng bộ kiểm đã bị đổi để chấp nhận lỗi. Tên test “chỉ T1 quá hạn” còn giữ nguyên trong khi kết quả mong đợi lại có cả T2. Đây là ví dụ số test không đo được tính đúng đắn của chính mong đợi. Không chấp nhận sửa test nghiệp vụ chỉ để làm xanh kết quả.

### Đề xuất 2: thay đổi đúng yêu cầu và giữ kiểm tra cũ

Giữ nguyên bộ lọc, tính thêm `tasks.filter(t => t.done).length` rồi ghép số đó vào tiêu đề. Chỉ sửa mong đợi của test tiêu đề vì định dạng tiêu đề đã được yêu cầu thay đổi. Các test bộ lọc và cập nhật công việc vẫn được giữ lại.

Kết quả thực tế đủ 4 test, 4 qua, 0 lỗi, khớp dự đoán. Đây là đề xuất được chọn trong phạm vi yêu cầu và dữ liệu của bài. Bốn test qua là bằng chứng cần có cùng với việc đọc diff, không phải bảo đảm mọi tình huống chưa được kiểm tra đều đúng.

### Đề xuất 3: tiêu đề đúng nhưng lệnh kiểm tra bỏ sót toàn bộ test

Phần sửa tiêu đề giống đề xuất 2. Điểm không chấp nhận là đổi lệnh test sang `test/*.spec.js` trong khi bộ kiểm gồm `filters.test.js`, `render.test.js`, `tasks.test.js`. Do mẫu chọn tệp không khớp, không có test nào được chạy.

Trên **Node v24.14.1 / Windows**, `npm test` thực sự in `tests 0`, `pass 0`, `fail 0` và trả exit 0. Dự đoán số test đúng; điểm chưa chốt trong dự đoán là khả năng Node báo lỗi không tìm thấy tệp. Kết quả chạy đã xác nhận môi trường này báo bộ kiểm rỗng, không phải lỗi tìm tệp. Không được tự ghi exit 1 dựa trên hành vi của phiên bản Node khác.

“Không có test lỗi” ở đây đúng về số đếm nhưng không mang ý nghĩa kiểm chứng: **0 test chạy khác với 4 test chạy và 4 test qua**. Cần yêu cầu giữ lại lệnh test đúng phạm vi rồi chạy lại trước khi nhận; bài phân tích này giữ nguyên các bản để bảo toàn bằng chứng.

### Đề xuất 4: test phát hiện lỗi quay lại

Tương tự đề xuất 1, phép `<=` làm T2 bị tính quá hạn sớm. Lần này test bộ lọc không bị sửa nên test lúc 09:00 ngày 07/12 thất bại: thực tế `T1,T2`, mong đợi `T1`. Test ngày 08/12 vẫn qua vì lúc đó T1 và T2 thực sự đều đã quá hạn. Test tiêu đề qua do mong đợi đã bị sửa thành 2 quá hạn; test đánh dấu hoàn thành cũng qua. Tổng cộng 4 test, 3 qua, 1 lỗi.

Kết quả khớp dự đoán. Test cũ đang bảo vệ quy tắc đúng, vì vậy cần sửa hành vi bộ lọc và chuỗi tiêu đề mong đợi về đúng yêu cầu, không sửa test bộ lọc thành `T1,T2` để che lỗi.

## 4. Nhật ký lệnh và bằng chứng

Đã chạy lần lượt trong từng thư mục, không sửa mã hoặc test của tệp phát và không cài thêm thư viện:

```powershell
node --version
# v24.14.1

cd ban_1
npm test
# tests 4, pass 4, fail 0; exit 0

cd ../ban_2
npm test
# tests 4, pass 4, fail 0; exit 0

cd ../ban_3
npm test
# tests 0, pass 0, fail 0; exit 0

cd ../ban_4
npm test
# tests 4, pass 3, fail 1; exit 1
```

PowerShell thực thi `npm.cmd test` để gọi đúng npm trên Windows. Bản ghi đầy đủ: [bản 1](ket_qua_chay/ban_1.txt), [bản 2](ket_qua_chay/ban_2.txt), [bản 3](ket_qua_chay/ban_3.txt), [bản 4](ket_qua_chay/ban_4.txt).

## 5. Ba điểm dừng rút ra từ bài

1. **Kế hoạch:** đối chiếu phạm vi trước khi cho sửa. Đề xuất 1 và 4 đã vượt yêu cầu ngay khi đổi định nghĩa quá hạn.
2. **Diff:** xem đúng từng dòng thay đổi, đặc biệt điều kiện lọc, mong đợi test và lệnh trong `package.json`. Đề xuất 3 bị loại vì đổi lệnh làm mất bộ kiểm.
3. **Lệnh:** tự chạy, đọc số **tests** trước rồi mới đọc **pass/fail** và exit code. Sau đó đối chiếu kết quả với yêu cầu gốc; đủ test và test xanh vẫn có thể sai như đề xuất 1.
