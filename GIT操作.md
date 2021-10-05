## 配置账户
git config --global user.name "liuxiaoming0" <br>
git config --global user.email "982609580@qq.com" <br>
vim ~/.gitconfig <br>
git config --global color.ui auto <br>

## 添加SSH公钥
ssh-keygen -t rsa -C "982609580@qq.com" <br>
cd ~/.ssh <br>
拷贝id_rsa.pub到github <br>
ssh -T git@github.com建立连接 <br>
