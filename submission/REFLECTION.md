# Phản tư kỹ thuật

**Học viên Lê Quốc Khánh**

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Phép kiểm `test_q01_unmatched_reference_is_violation` yêu cầu ghi nhận cả lần nhận không có ledger. Khi so hai cách nối trên fixture chẩn đoán, `INNER JOIN` chỉ trả `q01-wrong`, còn `LEFT JOIN` trả thêm `q01-unmatched`. Truy vấn cuối dùng `LEFT JOIN` và xét thiếu đối chứng cùng sai lệch số tiền. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Detector ghi chú dựa trên mẫu. Chữ số viết bằng chữ hoặc định dạng ngoài mẫu có thể lọt qua dù bộ fixture công khai đạt precision và recall 1,0. Các trường có cấu trúc vẫn được kiểm soát bằng nhãn và danh sách cột của view. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | OpenAI Codex được dùng để triển khai CP1–CP5, chạy pipeline và soạn hai tệp CP6 từ bằng chứng sinh tự động. Các phép kiểm dùng để đối chứng gồm `run.py check CP1` đến `CP5`, `run.py test`, `run.py all` và `evaluate.py`. Số liệu trong báo cáo đối chiếu trực tiếp với các tệp trong `results/`. |
