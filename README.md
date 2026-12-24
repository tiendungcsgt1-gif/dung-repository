# TIENDUNG

Kho lưu trữ APT dành cho Sileo.

## Thông tin nguồn

- Tên hiển thị trong Sileo: **TIENDUNG**
- Địa chỉ nguồn: https://tiendungcsgt1-gif.github.io/Dung-Repository/
- Trạng thái: Đã khởi tạo kho; hiện chưa có gói tweak.

## Cấu trúc

- `docs/dists/stable/`: metadata APT được tạo tự động.
- `debs/`: nơi bổ sung các gói tweak `.deb` trong tương lai.
- `.github/workflows/publish-repository.yml`: tự động tạo metadata và xuất bản GitHub Pages.

## Kiến trúc

Kho khai báo:
- Rootless: `iphoneos-arm64`
- Rootful: `iphoneos-arm`

Chỉ cài các gói tương thích với môi trường jailbreak và thiết bị. Khi thêm gói `.deb`, cần bảo đảm control metadata và kiến trúc của gói chính xác.
