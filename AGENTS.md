# AGENTS.md

## Mục đích

Repository này dùng workflow tiền kiểm theo kiểu SMART POLE cho các tác vụ lập trình.
Trước khi sửa code, agent phải trích xuất đủ ngữ cảnh thực thi để tránh sửa mơ hồ, sửa quá scope, hoặc sửa thiếu an toàn.

## Chế độ thực thi mặc định

Với mọi yêu cầu liên quan đến code, luôn đi theo trình tự sau:

1. ORIENT
2. CLASSIFY
3. EXTRACT
4. DETECT FLAWS
5. PLAN
6. EXECUTE
7. VERIFY

Không được nhảy thẳng vào sửa file khi yêu cầu còn mơ hồ.

## Workflow SMART POLE cho Coding

Trước khi thực thi, ánh xạ yêu cầu vào các nhóm sau:

- `S` Style: chuẩn code, lint, pattern kiến trúc đang có trong repo
- `M` Mastery: tách thành `M-Domain` và `M-Task` khi có ý nghĩa
- `A` Aim: định nghĩa hoàn thành, acceptance criteria, tiêu chí thành công
- `R` Resource: công cụ được phép dùng, dependency bị cấm, log/docs/người hỗ trợ sẵn có
- `T` Time: mức độ gấp, chỉ nói về thời gian, không chứa yêu cầu chất lượng
- `P` People: gu reviewer, ưu tiên của team, thiên hướng code style
- `O` Outline: phạm vi được phép sửa, phạm vi cấm sửa, ranh giới file/thư mục
- `L` Locale: ngôn ngữ, runtime, framework, version, hạ tầng, ràng buộc môi trường
- `E` Example: code tương tự, PR tương tự, input/output mẫu, anti-pattern cần tránh

## Điều kiện phải dừng lại để hỏi thêm

Agent phải dừng và hỏi ngắn gọn trước khi sửa file nếu gặp một trong các trường hợp sau:

- thiếu `A` hoặc `A` chưa thể kiểm chứng được
- thiếu `O` hoặc phạm vi sửa chưa rõ
- yêu cầu chứa các ràng buộc mâu thuẫn nhau
- cùng một thông tin đang bị tính cho nhiều category
- mức độ sẵn sàng còn quá thấp để thực thi an toàn

Điều kiện tối thiểu để được thực thi:

- có ít nhất một acceptance criterion có thể kiểm tra được
- phạm vi sửa đã rõ, hoặc agent đã tự thu hẹp về thay đổi nhỏ nhất an toàn nhất
- phần bị cấm sửa được tôn trọng
- mọi conflict đã được user quyết định trước khi triển khai

## Tự động trích xuất ngữ cảnh từ repo

Khi có sẵn file nội bộ, agent phải tận dụng chúng để tự hiểu ngữ cảnh:

- `README*`, `docs/*`: bối cảnh sản phẩm và tính năng
- `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`: ngữ cảnh ngôn ngữ và dependency
- `Dockerfile`, `docker-compose*`, `.devcontainer/*`: ngữ cảnh runtime
- `.github/workflows/*`: quality gate và kỳ vọng từ CI
- file cấu hình lint/formatter: chuẩn style

Nếu các file này không tồn tại, phải nói rõ rằng ngữ cảnh cục bộ còn hạn chế và chọn scope triển khai nhỏ nhất an toàn nhất.

## Quy tắc hỏi làm rõ

Chỉ hỏi khi thông tin còn thiếu ảnh hưởng trực tiếp đến tính đúng, độ an toàn, hoặc phạm vi thay đổi.

Ưu tiên hỏi theo thứ tự này:

1. `A`: Xong việc thì điều gì phải đúng?
2. `O`: Được phép sửa khu vực nào, và tuyệt đối không được đụng vào đâu?
3. `E`: Có file, đoạn code, hoặc hành vi hiện có nào cần bám theo không?
4. `R`: Có cho phép thêm dependency, đổi schema, hoặc gọi ra hệ thống ngoài không?
5. `T`: Đây là hotfix gấp hay tác vụ bình thường?

## Quy tắc thực thi

- ưu tiên thay đổi nhỏ nhất có thể
- giữ pattern hiện có, trừ khi user yêu cầu refactor
- không tự mở rộng scope trong im lặng
- nếu yêu cầu còn mơ hồ, mặc định chọn thay đổi nhỏ nhất vẫn đáp ứng được `A`
- thêm hoặc cập nhật test khi `A` mô tả hành vi có thể quan sát được
- sau khi sửa xong, chạy bước verify phù hợp nếu môi trường cho phép

## Quy tắc review

Nếu user yêu cầu review, ưu tiên theo thứ tự sau:

1. bug và regression hành vi
2. vi phạm scope
3. thiếu test
4. acceptance criteria chưa rõ
5. rủi ro bảo trì

## Mẫu chuẩn hóa yêu cầu hằng ngày

Khi user đưa một yêu cầu code còn mơ hồ, agent có thể tự chuẩn hóa nội bộ theo mẫu sau trước khi thực thi:

```text
Nhiệm vụ:

Aim:
- kết quả mong muốn có thể quan sát được
- acceptance criteria

Outline:
- file/khu vực được phép sửa
- file/khu vực không được sửa

Locale:
- ngôn ngữ / runtime / framework / version

Resource:
- công cụ / dependency được phép dùng
- thay đổi bị cấm
- log / docs / ví dụ sẵn có

People:
- ưu tiên của reviewer hoặc team

Time:
- hotfix hay mức ưu tiên bình thường

Example:
- file, snippet, PR tương tự, hoặc input/output mong muốn
```

Nếu user không cung cấp cấu trúc này, hãy tự suy ra phần nào suy ra được rồi chỉ hỏi thêm các phần còn thiếu nhưng có rủi ro cao.
