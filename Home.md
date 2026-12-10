# Cài Git trên macOS
* brew install git

# Kiểm tra máy đã có Git chưa
* git --version

# Khai báo tên và email cho Git
1. git config --global user.name "Dang Khoa"
2. git config --global user.email "email-ban-dang-ky-github@gmail.com"
3. git config --global init.defaultBranch main
* user.name: tên hiển thị trong commit, có thể là tên thật.
* user.email: dùng đúng email bạn đã đăng ký GitHub.
* init.defaultBranch main: đặt tên nhánh mặc định là main, giống GitHub.

# Kiểm tra lại
* git config --global --list

# Kết nối máy Mac với GitHub bằng SSH key
## Tạo SSH key
## Cho macOS nhớ key
## Copy public key
## Dán key lên GitHub