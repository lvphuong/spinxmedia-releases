# SpinxMedia Studio — bản cài desktop

SpinxMedia Studio là bản desktop của SpinxMedia Video Studio: biên tập video có sẵn hoặc dựng video
mới từ storyboard với AI (kịch bản, keyframe, video, giọng đọc), chỉnh trên timeline và xuất MP4.
Mọi dự án, media và khóa API nằm trên máy bạn; app không cần tài khoản hay máy chủ riêng.

Repo này chỉ chứa **bản cài đã biên dịch**. Mỗi phiên bản là một
[release](https://github.com/lvphuong/spinxmedia-releases/releases).

## Tải về

| Hệ điều hành | Tải bản mới nhất |
|---|---|
| macOS 12+ · Apple Silicon (M1 trở lên) | [`SpinxMedia-Studio_macos_arm64.dmg`](https://github.com/lvphuong/spinxmedia-releases/releases/latest/download/SpinxMedia-Studio_macos_arm64.dmg) |
| Windows 10/11 · x64 | [`SpinxMedia-Studio_windows_x64-setup.exe`](https://github.com/lvphuong/spinxmedia-releases/releases/latest/download/SpinxMedia-Studio_windows_x64-setup.exe) |

Tên file không đổi giữa các phiên bản, nên hai đường dẫn trên luôn trỏ tới bản mới nhất. Chưa có bản
cho Mac chip Intel và Linux.

## Cài đặt

Các bản hiện tại **chưa ký** (chưa có chứng chỉ Apple Developer ID và Authenticode), nên hệ điều hành
sẽ cảnh báo ở lần mở đầu tiên.

**macOS:** mở file `.dmg`, kéo **SpinxMedia Studio** vào **Applications**. Nếu macOS báo không mở
được app, chạy

```sh
xattr -dr com.apple.quarantine "/Applications/SpinxMedia Studio.app"
```

rồi mở lại, hoặc vào **System Settings → Privacy & Security** và bấm **Open Anyway**.

**Windows:** chạy file `-setup.exe`. Bản này cài cho người dùng hiện tại, không cần quyền admin. Nếu
SmartScreen cảnh báo, bấm **More info → Run anyway**. App dùng Microsoft Edge WebView2, có sẵn trên
Windows 10/11 cập nhật; nếu thiếu, bộ cài sẽ tự tải về.

FFmpeg đã đi kèm bộ cài, máy không cần cài thêm.

## Kết nối AI

Vào **Nhà cung cấp AI** để thêm khóa của bạn (OpenAI, Anthropic, Google AI / Vertex AI, OpenRouter,
fal.ai, Replicate, Runway, Kling AI, Luma, MiniMax, ElevenLabs, Google Cloud TTS). Khóa được mã hóa
AES-256-GCM trước khi lưu; khóa giải mã nằm trong macOS Keychain hoặc Windows Credential Manager.
Chi phí gọi API do nhà cung cấp tính trực tiếp vào tài khoản của bạn.

## Kiểm tra file tải về

Mỗi release có file `SHA256SUMS.txt`. Tải nó cùng thư mục với bản cài rồi chạy:

```sh
grep <tên-file> SHA256SUMS.txt | shasum -a 256 -c -
```

Trên Windows (PowerShell): `Get-FileHash .\SpinxMedia-Studio_windows_x64-setup.exe` rồi so với dòng
tương ứng trong `SHA256SUMS.txt`.

## Dữ liệu và gỡ cài đặt

Dự án, media đã tạo và cơ sở dữ liệu nằm trong thư mục dữ liệu của app:

- macOS: `~/Library/Application Support/com.spinxmedia.studio/`
- Windows: `%APPDATA%\com.spinxmedia.studio\`

Gỡ app không xóa thư mục này. Xóa nó nếu muốn làm sạch hoàn toàn. Khóa giải mã nằm trong keychain
với tên dịch vụ `com.spinxmedia.studio`.

## Phần mềm bên thứ ba

Bộ cài kèm `ffmpeg` và `ffprobe` chưa chỉnh sửa, là bản build GPL v3
([macOS](https://ffmpeg.martin-riedl.de), [Windows](https://github.com/BtbN/FFmpeg-Builds); mã nguồn
FFmpeg tại [ffmpeg.org](https://ffmpeg.org/download.html)). App gọi chúng như chương trình riêng, không
liên kết thư viện. Font Inter, DM Sans và Roboto Mono dùng giấy phép SIL Open Font License 1.1. Toàn văn
thông báo nằm trong thư mục `licenses` của app và trong file `THIRD-PARTY-NOTICES.txt` của mỗi release.

## Báo lỗi

Mở [issue](https://github.com/lvphuong/spinxmedia-releases/issues) trong repo này, ghi rõ phiên bản,
hệ điều hành và các bước gây lỗi. Đừng dán API key hay file service account vào issue.
