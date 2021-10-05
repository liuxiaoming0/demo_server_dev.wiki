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
**`本地私钥加密密码，github公钥解密密码`**

## 操作
### github新建项目，本地新分支提交代码
git clone git@github.com:liuxiaoming0/demo_server_dev.git <br>
git checkout -b test_git <br>
git status <br>
git add test.cpp <br>
git commit -m "test" <br>
git push --set-upstream origin test_git // 创建远程分支 <br>

### 本地新项目




