# Quy Tắc Evidence Và Traceability

## 1. Mỗi tài liệu phải chỉ ra nguồn bằng chứng

Khi mô tả một kết luận, ưu tiên chỉ ra tối thiểu một trong các loại evidence sau:

- đường dẫn file
- tên class/hàm
- endpoint route
- model/entity/table
- migration
- config key
- test hiện có

## 2. Khi nào được phép kết luận

Được kết luận khi:

- logic thể hiện rõ trong code
- schema hoặc migration xác nhận cấu trúc dữ liệu
- controller/router/validator xác nhận contract
- service/use-case xác nhận business flow

Không được kết luận nếu:

- chỉ suy ra từ tên file mơ hồ
- chỉ có comment nhưng không có logic tương ứng
- repo thiếu lớp code cần thiết để xác minh

## 3. Chuẩn ghi nhận giới hạn

Dùng các cụm sau khi thiếu bằng chứng:

- `Chưa đủ bằng chứng từ code để kết luận`
- `Chưa xác minh được từ artifact hiện có`
- `Nội dung này cần xác nhận thêm từ nghiệp vụ hoặc tài liệu ngoài repo`

## 4. Truy vết giữa các đầu ra

Nên duy trì chuỗi truy vết:

- code -> review report
- code -> architecture/API/DB/feature/sequence docs
- docs -> manual test cases
- review findings -> manual test priorities

## 5. Quy tắc cho test case

Mỗi test case nên truy vết ngược về ít nhất một nguồn:

- feature spec
- API spec
- DB spec
- sequence flow
- review finding

Nếu không truy vết được, phải ghi rõ lý do.
