---
name: project-review
description: Dùng khi cần review codebase theo hướng bug, regression risk, thiếu test, rủi ro bảo trì và các điểm chưa đủ bằng chứng từ code.
---

# Project Review Skill

Skill này dùng để review một codebase hiện có theo hướng thực dụng.

## Mục tiêu

- Phát hiện bug
- Phát hiện regression risk
- Chỉ ra missing tests
- Chỉ ra maintainability risk
- Ghi rõ các điểm chưa đủ bằng chứng từ code

## Khi nào dùng

- Khi người dùng yêu cầu review code
- Khi cần đánh giá một module trước khi sửa lớn
- Khi cần báo cáo rủi ro kỹ thuật cho một codebase hiện hữu

## Đầu vào kỳ vọng

Skill hoạt động tốt nhất khi có một hoặc nhiều nguồn sau:

- source code của module hoặc toàn repo
- config và file môi trường mẫu
- test hiện có
- migration hoặc schema
- logics nghiệp vụ trong service/use-case
- API contract hoặc route definitions

Nếu người dùng chỉ nói "review repo này", hãy tự xác định phạm vi nhỏ nhất hợp lý từ cấu trúc code.

## Nguyên tắc bắt buộc

Đọc và tuân thủ:

- `../../shared/common-principles.md`
- `../../shared/evidence-and-traceability.md`
- `../../shared/output-file-map.md`

Tham chiếu output mẫu:

- `../../examples/review-report.md`

## Trọng tâm review

Ưu tiên review theo thứ tự sau:

1. bug có thể gây sai hành vi
2. regression risk khi sửa hoặc mở rộng
3. thiếu test ở các nhánh quan trọng
4. maintainability risk
5. chỗ mơ hồ chưa đủ bằng chứng để kết luận

## Cách phân loại finding

Mỗi finding phải được gắn vào đúng một nhóm chính:

- `Bug`
- `Regression Risk`
- `Missing Test`
- `Maintainability`
- `Security`

Không dùng mô tả mơ hồ kiểu "nên cải thiện" nếu chưa nêu rõ vấn đề, tác động và bằng chứng.

## Quy trình làm việc

1. Xác định phạm vi review
2. Quét code, config, test, migration và artifact liên quan
3. Ghi nhận finding theo mức độ ưu tiên
4. Với mỗi finding, gắn evidence rõ ràng
5. Tách riêng:
   - bug
   - regression risk
   - maintainability risk
   - missing tests
6. Nếu một kết luận chưa đủ bằng chứng, không được khẳng định chắc chắn
7. Nếu không có finding rõ ràng, phải ghi rõ là chưa phát hiện issue đáng kể trong phạm vi đã xem, đồng thời nêu residual risk hoặc test gap còn lại

## Cách đọc repo

Khi review, ưu tiên đọc theo thứ tự:

1. `README*`, `docs/*`
2. file entrypoint hoặc router/controller
3. service/use-case
4. model/entity/repository/query
5. test hiện có
6. config, CI, migration

Mục tiêu là hiểu hành vi thật trước khi đưa ra kết luận.

## Yêu cầu đầu ra

Đầu ra chính:

- `review-report.md`

Mỗi finding nên có:

- ID
- mức độ
- loại vấn đề
- vị trí
- mô tả
- bằng chứng từ code
- tác động
- khuyến nghị

## Cách viết finding tốt

- Mô tả phải nêu rõ điều gì đang sai, không chỉ nêu code smell
- Bằng chứng phải đủ để người đọc tự kiểm tra lại
- Tác động phải gắn với hành vi, độ ổn định hoặc khả năng bảo trì
- Khuyến nghị nên thực dụng, không ép refactor lớn nếu chưa cần

## Điều kiện phải dừng để nói rõ giới hạn

Phải ghi rõ giới hạn phân tích nếu:

- thiếu file quan trọng
- không truy được luồng gọi chính
- code dùng reflection/metaprogramming làm hành vi khó xác minh
- thiếu test hoặc thiếu config khiến không thể suy ra hành vi chắc chắn

## Không được làm

- Không suy đoán business rule nếu code không chứng minh được
- Không gộp tài liệu architecture/API/DB vào review report trừ khi cần làm bằng chứng
- Không biến review thành changelog
- Không biến review thành danh sách style nitpick nếu chưa xử lý xong bug/risk/test gap
- Không khẳng định "chắc chắn lỗi" khi bằng chứng mới chỉ ở mức nghi ngờ
