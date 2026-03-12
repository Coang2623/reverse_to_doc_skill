---
name: project-documentation
description: Dùng khi cần reverse-engineer codebase thành bộ tài liệu kỹ thuật chi tiết bằng tiếng Việt, chỉ dựa trên bằng chứng từ code và artifact trong repo.
---

# Project Documentation Skill

Skill này dùng để biến một codebase thành bộ tài liệu kỹ thuật chi tiết.

## Mục tiêu

Sinh các tài liệu sau khi có đủ bằng chứng:

- `architecture.md`
- `api-spec.md`
- `db-spec.md`
- `feature-spec.md`
- `sequence-flow.md`
- `screen-spec.md` nếu repo có UI

## Khi nào dùng

- Khi cần hiểu nhanh một hệ thống hiện có
- Khi cần tạo tài liệu bảo trì từ source code
- Khi cần chuẩn bị đầu vào cho manual test design
- Khi cần phân tích thiết kế và đặc tả từ codebase

## Đầu vào kỳ vọng

Skill hoạt động tốt nhất khi repo có một phần hoặc toàn bộ:

- source code
- config
- migration hoặc schema
- route/controller
- DTO/schema/validator
- model/entity/repository
- UI artifact nếu có frontend
- docs nội bộ có sẵn trong repo

## Nguyên tắc bắt buộc

Đọc và tuân thủ:

- `../../shared/common-principles.md`
- `../../shared/evidence-and-traceability.md`
- `../../shared/output-file-map.md`

Tham chiếu output mẫu:

- `../../examples/architecture.md`
- `../../examples/api-spec.md`
- `../../examples/db-spec.md`
- `../../examples/feature-spec.md`
- `../../examples/sequence-flow.md`
- `../../examples/screen-spec.md`

Nếu repo có UI, tham chiếu thêm file đích `screen-spec.md` theo cùng nguyên tắc evidence-first.

## Bộ tài liệu bắt buộc

Khi có đủ bằng chứng, skill phải sinh các tài liệu sau:

- `architecture.md`
- `api-spec.md`
- `db-spec.md`
- `feature-spec.md`
- `sequence-flow.md`

Tài liệu `screen-spec.md` chỉ sinh khi repo có UI hoặc artifact UI rõ ràng.

## Quy trình làm việc

1. Xác định loại hệ thống và phạm vi repo
2. Tách các thành phần kiến trúc chính
3. Trích xuất API từ controller/router/schema
4. Trích xuất DB từ model/entity/migration/query
5. Gom nhóm business capability thành feature spec
6. Mô tả sequence flow cho các luồng chính
7. Chỉ tạo `screen-spec.md` nếu repo có bằng chứng UI rõ ràng
8. Ghi rõ giới hạn nếu một loại tài liệu không thể hoàn thành do thiếu evidence

## Cách trích xuất theo loại tài liệu

### architecture.md

- xác định thành phần chính
- mô tả vai trò của từng thành phần
- ghi quan hệ phụ thuộc và luồng tương tác mức cao

### api-spec.md

- liệt kê endpoint
- mô tả request, response, validation, auth
- nêu handler hoặc route source tương ứng

### db-spec.md

- liệt kê bảng hoặc entity
- mô tả cột, quan hệ, key, index nếu xác minh được
- nêu business rule suy ra từ code khi có bằng chứng đủ mạnh

### feature-spec.md

- gom nhóm code thành capability nghiệp vụ
- mô tả luồng chính, điều kiện lỗi, rules
- không suy diễn ngoài hành vi thể hiện trong source

### sequence-flow.md

- ưu tiên các flow chính và flow nhiều bước
- dùng sequence narrative hoặc mermaid tùy evidence

### screen-spec.md

- chỉ dùng cho repo có UI
- mô tả màn hình, thành phần giao diện, hành vi và API liên quan

## Cách gom nhóm feature

Không gom feature theo cảm tính. Chỉ gom khi có evidence như:

- route cùng phục vụ một nghiệp vụ
- service/use-case cùng xử lý một capability
- màn hình hoặc component cùng phục vụ một luồng rõ ràng

## Yêu cầu đầu ra

Mỗi tài liệu phải:

- viết bằng tiếng Việt
- có evidence rõ ràng
- ghi chú giới hạn phân tích nếu thiếu bằng chứng
- không sao chép nguyên xi code dài không cần thiết

## Điều kiện phải nói rõ "chưa đủ bằng chứng"

Phải ghi chú giới hạn khi:

- không xác định được response shape chắc chắn
- không xác định được relationship dữ liệu từ model/migration/query
- không truy vết được luồng nghiệp vụ từ entrypoint đến persistence
- không có UI artifact nhưng người dùng vẫn muốn screen spec

## Không được làm

- Không bịa screen spec cho repo backend-only
- Không mô tả nghiệp vụ ngoài những gì code chứng minh được
- Không gộp review findings thành một phần chính của documentation
- Không điền placeholder như một kết luận thật
- Không lấp chỗ trống bằng kiến thức framework chung nếu repo chưa chứng minh
