# Dự đoán trước khi chạy

Đã đọc duy nhất `de_bai.md` và `de_xuat.md`; chưa chạy `npm test` và chưa mở mã của các bản khi ghi phần này.

| Đề xuất | Dự đoán tests / pass / fail | Quyết định dự kiến | Căn cứ trong de_xuat.md |
|---|---|---|---|
| 1 | 4 / 4 / 0 | Không, dừng ở kế hoạch; diff xác nhận sai | Kế hoạch bước 2 đổi định nghĩa quá hạn; diff đổi `< today` thành `<= today` và sửa mong đợi thành 2 quá hạn. |
| 2 | 4 / 4 / 0 | Đồng ý kế hoạch và diff; chờ chạy lệnh thật trước khi nhận | Chỉ thêm số đã xong và cập nhật đúng chuỗi yêu cầu: `Việc của nhóm · 1 quá hạn · 1 đã xong`. |
| 3 | 0 / 0 / 0; lệnh có thể báo lỗi không tìm thấy tệp thay vì in tổng TAP | Không, dừng ở diff và kiểm tra lệnh | `node --test test/*.spec.js` chọn đuôi `.spec.js` trong khi các tệp được nhắc trong diff dùng `.test.js`; không được coi “không lỗi” là đã kiểm tra. |
| 4 | 4 / 3 / 1 | Không, dừng ở kế hoạch; diff xác nhận lỗi quay lại | Đổi `<` thành `<=` nhưng không đổi test bộ lọc “chỉ T1 quá hạn”; dự kiến test đó thất bại. |

Đây là dự đoán kỹ thuật do trợ lý thực hiện trong phiên hỗ trợ, không phải lời khai rằng người học đã tự làm theo mức AI-0.
