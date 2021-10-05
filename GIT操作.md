## 配置账户
git config --global user.name "liuxiaoming0" <br>
git config --global user.email "982609580@qq.com"
vim ~/.gitconfig
git config --global color.ui auto

## 添加SSH公钥
ssh-keygen -t rsa -C "982609580@qq.com"
cd ~/.ssh
拷贝id_rsa.pub到github
ssh -T git@github.com建立连接
