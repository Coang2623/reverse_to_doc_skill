# Smart Pole Skill Pack for Codex

Bộ repository này chứa 3 skill chuyên biệt cho Codex:

- `project-review`
- `project-documentation`
- `project-manual-test-design`

Mục tiêu của bộ skill:

- review code theo hướng thực dụng
- reverse-engineer codebase thành tài liệu kỹ thuật chi tiết
- sinh manual test cases có độ phủ lớn dựa trên bằng chứng từ code

Nguyên tắc cốt lõi:

- Viết bằng tiếng Việt
- Chỉ ghi điều gì chứng minh được từ code hoặc artifact trong repo
- Không suy đoán khi thiếu dữ liệu
- Nếu thiếu bằng chứng, phải ghi rõ giới hạn phân tích
- Ưu tiên độ chính xác hơn tốc độ

## Cấu trúc

```text
skillpack/
  skills/
    project-review/
    project-documentation/
    project-manual-test-design/
  shared/
    common-principles.md
    evidence-and-traceability.md
    output-file-map.md
  examples/
    review-report.md
    architecture.md
    api-spec.md
    db-spec.md
    feature-spec.md
    sequence-flow.md
    screen-spec.md
    manual-test-cases.md
  docs/
```

## Skill hiện có

### 1. project-review

Sinh báo cáo review tập trung vào:

- bug
- regression risk
- maintainability risk
- missing tests
- điểm mơ hồ trong hành vi hoặc thiết kế

Đầu ra chính:

- `review-report.md`

### 2. project-documentation

Reverse-engineer codebase thành bộ tài liệu:

- `architecture.md`
- `api-spec.md`
- `db-spec.md`
- `feature-spec.md`
- `sequence-flow.md`
- `screen-spec.md` nếu repo có UI

### 3. project-manual-test-design

Sinh manual test cases theo định dạng truyền thống:

- ID
- Mục tiêu
- Precondition
- Steps
- Expected Result

Đầu ra chính:

- `manual-test-cases.md`
- Có thể tách thêm theo module nếu hệ thống lớn

## Ghi chú

- `screen-spec.md` phải bỏ qua nếu repo chỉ có backend.
- `review-report.md` thuộc riêng skill `project-review`, không gộp vào `project-documentation`.
- Các skill dùng chung nguyên tắc trong thư mục `skillpack/shared/` và bộ output mẫu trong thư mục `skillpack/examples/`.
