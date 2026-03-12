# Nguyên Tắc Chung Cho Bộ Skill

Tài liệu này là lõi nguyên tắc dùng chung cho toàn bộ bộ skill.

## 1. Ngôn ngữ đầu ra

- Toàn bộ đầu ra mặc định viết bằng tiếng Việt.
- Chỉ dùng tiếng Anh cho tên kỹ thuật, tên file, API path, schema, keyword framework hoặc khi source code dùng tiếng Anh.

## 2. Nguồn sự thật

Chỉ sử dụng các nguồn có thể kiểm chứng trong repo hoặc artifact đi kèm:

- source code
- config
- migration
- schema
- API contract
- UI artifact
- docs có trong repo
- test hiện có

Không được bịa requirement hoặc suy đoán business rule khi code không chứng minh được.

## 3. Ưu tiên độ chính xác

- Ưu tiên độ chính xác hơn tốc độ.
- Nếu chưa đủ bằng chứng để kết luận, phải ghi rõ:
  - chưa đủ bằng chứng từ code
  - chưa xác minh được từ artifact hiện có
  - giới hạn phân tích

## 4. Evidence-first

Mọi kết luận quan trọng phải có bằng chứng đi kèm:

- file
- class/hàm
- endpoint
- entity/model
- migration
- config

## 5. Không suy đoán thay người dùng

- Không tự điền business context nếu repo không có.
- Không tự suy ra screen flow nếu repo là backend-only.
- Không gán ý nghĩa dữ liệu nếu tên field hoặc query không đủ rõ.

## 6. Tính nhất quán giữa các skill

Ba skill phải dùng chung:

- triết lý phân tích
- chuẩn ghi chú giới hạn
- cách gắn evidence
- cách đặt tên file đầu ra
- quy tắc truy vết từ code sang tài liệu và test case

## 7. Quy tắc cho repo backend-only

Nếu repo không có bằng chứng UI:

- bỏ qua `screen-spec.md`
- không mô tả hành vi màn hình
- nếu cần, ghi rõ là không có bằng chứng UI trong repo
