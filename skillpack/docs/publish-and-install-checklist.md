# Checklist Publish Và Cài Thử

## 1. Kiểm tra cấu trúc repo

Repository nên có:

- `README.md`
- `AGENTS.md`
- `skillpack/shared/`
- `skillpack/examples/`
- `skillpack/skills/project-review/`
- `skillpack/skills/project-documentation/`
- `skillpack/skills/project-manual-test-design/`

## 2. Khởi tạo git repo cục bộ

Nếu thư mục hiện tại chưa là git repo riêng:

```powershell
git init
git branch -M main
```

## 3. Commit lần đầu

```powershell
git add .
git commit -m "Add Codex skill pack for review, documentation, and manual test design"
```

## 4. Tạo GitHub repository

Tạo một repository mới trên GitHub, ví dụ:

- `smart-pole`

## 5. Thêm remote và push

```powershell
git remote add origin https://github.com/<owner>/<repo>.git
git push -u origin main
```

Nếu đã có remote `origin` không đúng:

```powershell
git remote remove origin
git remote add origin https://github.com/<owner>/<repo>.git
git push -u origin main
```

## 6. Cài thử bằng skill-installer

```powershell
python "C:\Users\nguye\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo <owner>/<repo> `
  --path skillpack/skills/project-review skillpack/skills/project-documentation skillpack/skills/project-manual-test-design
```

## 7. Kiểm tra trong Codex

Sau khi cài:

- khởi động lại Codex
- xác nhận skill xuất hiện trong `~/.codex/skills`
- thử invoke:
  - `$project-review`
  - `$project-documentation`
  - `$project-manual-test-design`
