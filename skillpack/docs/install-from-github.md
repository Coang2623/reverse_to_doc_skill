# Hướng Dẫn Cài Bộ Skill Từ GitHub

Tài liệu này hướng dẫn cài bộ skill từ chính repository GitHub này vào Codex bằng `skill-installer`.

## 1. Điều kiện

- Đã push repository này lên GitHub
- Máy đang có Codex và thư mục `~/.codex/skills`
- Đã có sẵn skill hệ thống `skill-installer`

## 2. Cài toàn bộ bộ skill

Thay `YOUR_GITHUB_REPO` bằng dạng `owner/repo`.

```powershell
python "C:\Users\nguye\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo YOUR_GITHUB_REPO `
  --path skillpack/skills/project-review skillpack/skills/project-documentation skillpack/skills/project-manual-test-design
```

Ví dụ:

```powershell
python "C:\Users\nguye\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo myname/smart-pole `
  --path skillpack/skills/project-review skillpack/skills/project-documentation skillpack/skills/project-manual-test-design
```

## 3. Cài từng skill riêng lẻ

### project-review

```powershell
python "C:\Users\nguye\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo YOUR_GITHUB_REPO `
  --path skillpack/skills/project-review
```

### project-documentation

```powershell
python "C:\Users\nguye\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo YOUR_GITHUB_REPO `
  --path skillpack/skills/project-documentation
```

### project-manual-test-design

```powershell
python "C:\Users\nguye\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo YOUR_GITHUB_REPO `
  --path skillpack/skills/project-manual-test-design
```

## 4. Gỡ và cài lại

`skill-installer` sẽ dừng nếu thư mục skill đã tồn tại. Muốn cài lại:

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.codex\skills\project-review"
Remove-Item -Recurse -Force "$env:USERPROFILE\.codex\skills\project-documentation"
Remove-Item -Recurse -Force "$env:USERPROFILE\.codex\skills\project-manual-test-design"
```

Sau đó chạy lại lệnh cài.

## 5. Kiểm tra sau khi cài

Xác nhận các thư mục sau đã xuất hiện:

- `~/.codex/skills/project-review`
- `~/.codex/skills/project-documentation`
- `~/.codex/skills/project-manual-test-design`

Sau khi cài xong, khởi động lại Codex để skill mới được nhận diện ổn định.
