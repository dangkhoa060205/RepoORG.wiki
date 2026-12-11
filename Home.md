# 1. Cài Git trên macOS
* brew install git

# 2. Kiểm tra máy đã có Git chưa
* git --version

# 3. Khai báo tên và email cho Git
3.1. git config --global user.name "Dang Khoa"
3.2. git config --global user.email "email-ban-dang-ky-github@gmail.com"
3.3. git config --global init.defaultBranch main
* user.name: tên hiển thị trong commit, có thể là tên thật.
* user.email: dùng đúng email bạn đã đăng ký GitHub.
* init.defaultBranch main: đặt tên nhánh mặc định là main, giống GitHub.

# 4. Kiểm tra lại
* git config --global --list

# 5. Kết nối máy Mac với GitHub bằng SSH key
## Tạo SSH key
ssh-keygen -t ed25519 -C "email-ban-dang-ky-github@gmail.com"
## Cho macOS nhớ key
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
## Copy public key
pbcopy < ~/.ssh/id_ed25519.pub
## Copy private key
cat ~/.ssh/id_ed25519

# 6. Clone về máy
* git clone git@github.com:dangkhoa060205/hello-git.git
* git clone https://github.com/dangkhoa060205/RepoORG.git
# 7. xem trạng thái 
* git status
# 8. Cho vào khu vực chờ
* git add .,git add file.txt,...
# 9. Chụp snapshot
* git commit
# 10. push lên github
* git push ( main hoặc nhánh đã push lần 2 )
* git push -u origin tennhanh
# 11. pull về máy
* git pull ( sau khi đã clone )
# 12. tạo nhánh
* git switch -c tennhanh
# 13. xem nhánh
* git branch
# 14. switch nhánh
* git switch tennhanh
# 15. xem thay đổi
* git diff ( xem thay đổi nhưng chưa git add )
* git diff --staged ( xem thay đổi nhưng chưa commit )