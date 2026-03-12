---
name: project-manual-test-design
description: Dùng khi cần sinh manual test cases có độ phủ lớn từ codebase và bộ tài liệu đã được reverse-engineer, với truy vết rõ ràng về evidence.
---

# Project Manual Test Design Skill

Skill này dùng để sinh manual test cases từ codebase và tài liệu kỹ thuật đã có.

## Mục tiêu

- Sinh manual test cases có độ phủ lớn
- Ưu tiên các luồng chính, nhánh lỗi, điều kiện biên và regression-prone areas
- Giữ truy vết rõ ràng từ test case về feature/API/DB/sequence flow/review finding

## Khi nào dùng

- Khi cần thiết kế manual test từ source code
- Khi không có tài liệu nghiệp vụ đầy đủ nhưng có codebase
- Khi cần bộ test case cho QA manual

## Đầu vào kỳ vọng

Skill hoạt động tốt nhất khi có một hoặc nhiều nguồn sau:

- feature spec
- API spec
- DB spec
- sequence flow
- review report
- test hiện có trong repo
- source code và validation logic

## Nguyên tắc bắt buộc

Đọc và tuân thủ:

- `../../shared/common-principles.md`
- `../../shared/evidence-and-traceability.md`
- `../../shared/output-file-map.md`

Tham chiếu output mẫu:

- `../../examples/manual-test-cases.md`
- `../../examples/feature-spec.md`
- `../../examples/api-spec.md`
- `../../examples/db-spec.md`
- `../../examples/sequence-flow.md`
- `../../examples/review-report.md`

## Mục tiêu coverage

Skill phải cố gắng bao phủ:

- happy path
- validation errors
- exception path
- permission/authentication cases nếu có
- edge cases
- regression-prone areas theo review findings
- dữ liệu biên hoặc trạng thái biên nếu code thể hiện rõ

## Quy trình làm việc

1. Xác định phạm vi module hoặc feature cần test
2. Đọc feature/API/DB/sequence flow liên quan
3. Đọc review findings để ưu tiên vùng có rủi ro cao
4. Sinh test cases theo định dạng truyền thống
5. Phân bổ coverage cho:
   - happy path
   - validation errors
   - permission/authentication cases nếu có
   - edge cases
   - regression-prone flows
6. Nếu không đủ evidence để xác nhận một test case, ghi rõ giới hạn
7. Nếu dự án lớn, cho phép chia test case theo module hoặc feature

## Cách ưu tiên test case

Ưu tiên cao hơn cho:

- luồng có nhiều điều kiện rẽ nhánh
- luồng có side effect lên DB hoặc external system
- luồng có bug hoặc risk đã được nêu trong review report
- luồng auth, permission, validation, state transition

## Quy tắc viết test case

- Tên test case phải mô tả hành vi cụ thể
- Steps phải đủ để QA manual chạy được
- Expected Result phải quan sát được
- Không dùng cụm mơ hồ kiểu "hệ thống hoạt động đúng"
- Nếu expected result cần kiểm tra DB, log, trạng thái hệ thống, phải ghi rõ điều đó

## Yêu cầu đầu ra

Đầu ra chính:

- `manual-test-cases.md`

Format mỗi test case:

- ID
- Mục tiêu
- Precondition
- Steps
- Expected Result

Nên có thêm:

- Evidence liên quan
- Priority

## Quy tắc truy vết

Mỗi test case nên truy vết ngược về ít nhất một nguồn rõ ràng:

- feature
- API
- DB
- sequence flow
- review finding

Nếu không truy vết được, phải ghi rõ lý do và không được giả vờ rằng test case có căn cứ đầy đủ.

## Điều kiện phải nói rõ giới hạn

Phải ghi chú giới hạn nếu:

- thiếu feature flow để hiểu ý nghĩa nghiệp vụ
- thiếu response hoặc validation detail để xác định expected result
- không có đủ evidence để xác minh precondition
- luồng liên quan đến hệ ngoài nhưng repo không có hợp đồng tích hợp đủ rõ

## Không được làm

- Không tạo test case dựa trên giả định không có chứng cứ
- Không dùng ngôn ngữ mơ hồ kiểu "kiểm tra hệ thống hoạt động đúng"
- Không bỏ qua traceability về feature/API/DB/flow khi đã có đủ bằng chứng
- Không chỉ liệt kê checklist nông nếu bài toán cần test case thao tác từng bước
