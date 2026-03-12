# Sequence Flow - [Tên luồng]

## 1. Mô tả
- Mục tiêu của luồng:

## 2. Sơ đồ

```mermaid
sequenceDiagram
    participant Client
    participant Controller
    participant Service
    participant DB

    Client->>Controller: Request
    Controller->>Service: Validate and process
    Service->>DB: Query
    DB-->>Service: Result
    Service-->>Controller: Response DTO
    Controller-->>Client: HTTP Response
```

## 3. Giải thích từng bước
1. ...
2. ...
3. ...

## 4. Nhánh lỗi
- Nếu ...
- Nếu ...

## 5. Bằng chứng từ code
- File:
- Hàm:
- Điều kiện:

## 6. Điểm chưa đủ bằng chứng
- Bước chưa xác minh được:
