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
  --path skillpack/skills/sp-code-review skillpack/skills/sp-documentation skillpack/skills/sp-manual-test-design
```

Ví dụ:

```powershell
python "C:\Users\nguye\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo myname/smart-pole `
  --path skillpack/skills/sp-code-review skillpack/skills/sp-documentation skillpack/skills/sp-manual-test-design
```

## 3. Cài từng skill riêng lẻ

### sp-code-review

```powershell
python "C:\Users\nguye\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo YOUR_GITHUB_REPO `
  --path skillpack/skills/sp-code-review
```

### sp-documentation

```powershell
python "C:\Users\nguye\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo YOUR_GITHUB_REPO `
  --path skillpack/skills/sp-documentation
```

### sp-manual-test-design

```powershell
python "C:\Users\nguye\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo YOUR_GITHUB_REPO `
  --path skillpack/skills/sp-manual-test-design
```

## 4. Gỡ và cài lại

`skill-installer` sẽ dừng nếu thư mục skill đã tồn tại. Muốn cài lại:

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.codex\skills\sp-code-review"
Remove-Item -Recurse -Force "$env:USERPROFILE\.codex\skills\sp-documentation"
Remove-Item -Recurse -Force "$env:USERPROFILE\.codex\skills\sp-manual-test-design"
```

Sau đó chạy lại lệnh cài.

## 5. Kiểm tra sau khi cài

Xác nhận các thư mục sau đã xuất hiện:

- `~/.codex/skills/sp-code-review`
- `~/.codex/skills/sp-documentation`
- `~/.codex/skills/sp-manual-test-design`

Sau khi cài xong, khởi động lại Codex để skill mới được nhận diện ổn định.
