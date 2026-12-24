# Dung Repository

Kho APT dành cho Sileo, được xuất bản bằng GitHub Pages.

## Trạng thái

Nguồn hiện đã có bộ khung APT và chưa chứa gói tweak. Gói `.deb` sẽ được bổ sung sau.

## Địa chỉ nguồn Sileo

Sau khi bật GitHub Pages và workflow triển khai thành công:

`https://tiendungcsgt1-gif.github.io/Dung-Repository/`

## Cấu trúc

- `docs/dists/stable/`: metadata APT.
- `debs/`: nơi lưu các gói tweak (sẽ bổ sung sau).
- `.github/workflows/publish-repository.yml`: tự động tạo metadata và xuất bản GitHub Pages.

## Lưu ý

Repository khai báo hai kiến trúc APT phổ biến:
- Rootless: `iphoneos-arm64`
- Rootful: `iphoneos-arm`

Chỉ cài gói .deb phù hợp với môi trường jailbreak và thiết bị.
