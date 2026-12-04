# Báo cáo công bố orders

**Học viên Lê Quốc Khánh**

## R1 · Chất lượng và đối soát

Nguồn số liệu gồm [quality.json](../results/quality.json) (khóa `integration`), [integration.json](../results/integration.json) và [gate.json](../results/gate.json) (`hold.order_diffs`).

Trên dữ liệu tích hợp, Q01 sai số tiền 32/4.054 đơn vị và Q02 lệch trạng thái 8/2.000 đơn vị, đều đưa lô về `HOLD`. Q03 thiếu mã khách 9/4.252 và Q04 sai miền hoặc kiểu 27/4.252 lần nhận, đều `QUARANTINE`. Q05 ghi 162/4.090 khóa trùng và trả `WARN`, còn Q06 có 60/4.252 lần nhận vi phạm cửa sổ thời gian nhưng vẫn `PASS` vì tỷ lệ đúng hạn đạt ngưỡng 95%. Nếu nâng Q05 lên `HOLD`, ngay cả lô chỉ có replay đã khử trùng cũng bị giữ, trong khi lô tích hợp này vốn đã bị giữ bởi Q01 và Q02. Gold đối chiếu số dòng và số tiền theo cutoff, ngày UTC, vùng và tiền tệ để phát hiện sai lệch giữa các nhóm có thể triệt tiêu ở tổng lô. Với O-1042, ứng viên đếm 480.000 VND trong khi Silver có 240.000 VND, nên ca hold giữ `gold-prev`, còn ca phục hồi trên dữ liệu tích hợp công bố 1.630 hàng, trị giá 358.429.000 VND.

## R2 · Nguồn đối chứng

Nguồn số liệu gồm [quarantine.jsonl](../results/quarantine.jsonl), [order_events.jsonl](../data/integration/order_events.jsonl) và [payments_ledger.csv](../data/integration/payments_ledger.csv).

Q01 cách ly lần nhận `orders:0:816`, tham chiếu `order_events.jsonl#L817`, của đơn `O-00141` tại seq 2. Bản ghi có trạng thái `paid` và số tiền nguyên không âm 261.500 VND nên qua Q04. Ledger của cùng khóa ghi 261.000 VND, thấp hơn 500 VND, nên Q01 phát hiện lỗi accuracy. Hệ thống thật cần ledger giao dịch độc lập từ hệ thống thanh toán, với khóa đối chứng cùng phiên bản sự kiện, để kiểm chứng số tiền theo từng lần cập nhật.

## R3 · Hợp đồng và RACI

Nguồn số liệu gồm [results.xml](../results/ci/results.xml), [summary.json](../results/ci/summary.json) và [ownership.yaml](../contracts/ownership.yaml).

JUnit ghi `BREAKING_REQUIRES_MAJOR` cho ca 1.5.0 vì bỏ `status` và thêm `order_status` bắt buộc làm hỏng consumer đang đọc cột cũ. Ca 2.0.0 thiếu duyệt nhận `MISSING_CONSUMER_APPROVAL`, còn ca đủ phê duyệt đúng phiên bản và SHA-256 nhận `MIGRATION_VERIFIED` sau khi alias, ánh xạ giá trị và fixture đều qua kiểm. Đề xuất phát hành 2.0.0 khi bỏ tên cũ, duy trì hai cột song song trong ít nhất hai chu kỳ phát hành thành công và chỉ cắt sau khi cả ba consumer đã xác nhận chuyển đổi. RACI cho thay đổi này có `orders_owner` (A), `orders_steward` và `platform_custodian` (R), `privacy_officer`, `revenue_dashboard`, `cancel_training_set` và `orders_agent` (C). Ba consumer này đồng thời phải phê duyệt candidate trong registry.

## R4 · Lineage và độ phủ

Nguồn số liệu gồm [deck/events.jsonl](../results/lineage/deck/events.jsonl), [deck/impact.json](../results/lineage/deck/impact.json) và [full/impact.json](../results/lineage/full/impact.json).

Run `normalize_orders` trong ca deck có ID `7924f02e-8cad-5692-bb04-7b3993fccb16` và input Bronze phiên bản `delta:14`. Đường cột đi từ `source.orders/status` qua `bronze.order_events/after.status` và `silver.orders/status` tới `serving.orders_agent/order_status`. Với độ phủ 2/3, tác động lên view là `POSSIBLE_IMPACT` từ nguồn và `CONFIRMED_IMPACT` từ Bronze. Ca full bổ sung cặp `START`–`COMPLETE` của `ingest_orders`, với ánh xạ cột nguồn sang Bronze trên `COMPLETE`, nâng độ phủ lên 3/3 và xác nhận tác động từ nguồn.

## R5 · Quyền đọc và lưu giữ

Nguồn số liệu gồm [audit.jsonl](../results/audit.jsonl), [access.json](../results/access.json), [pii.json](../results/pii.json) và [LEGAL_NOTES.md](../docs/LEGAL_NOTES.md).

`req-01` được `ALLOW_REGION` và đọc một hàng vùng NORTH qua một truy vấn, còn `req-03` cùng principal nhưng yêu cầu SOUTH nên nhận `REGION_DENIED` với 0 truy vấn. Detector khớp 78 span trên fixture công khai, với 0 báo nhầm và 0 bỏ sót. Khi detector bỏ sót, nhãn hợp đồng và projection vẫn bảo vệ cột định danh trực tiếp, còn việc che ghi chú tự do phụ thuộc vào chất lượng nhận diện span. Theo Điều 2 Luật 91/2025/QH15 và Điều 3 Nghị định 356/2025/NĐ-CP, họ tên, số điện thoại, số định danh, email và mã khách có thể liên kết với một người cần được bảo vệ. View giới hạn cột và vùng đọc, còn email đã che và mã đơn vẫn có thể liên kết với dữ liệu khác. Theo nguyên tắc lưu giữ phù hợp với mục đích tại Điều 3 của Luật, áp dụng đề xuất của lab là tối đa 30 ngày để đối soát hoặc phát lại, xóa sớm khi hoàn thành và ghi căn cứ, người duyệt khi cần lưu lâu hơn. [Luật 91/2025/QH15](https://congbao.cdnchinhphu.vn/CongBaoCP/VanBan/2025/6/45578/57730-1-2025971-97291-2025-qh15.pdf) · [Nghị định 356/2025/NĐ-CP](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/01/356-nd.signed.pdf)
