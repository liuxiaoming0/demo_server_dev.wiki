## 配置账户
* git config --global user.name "liuxiaoming0"
* git config --global user.email "982609580@qq.com" 
* vim ~/.gitconfig 
* git config --global color.ui auto 

## 添加SSH公钥
* ssh-keygen -t rsa -C "982609580@qq.com"
* cd ~/.ssh
* 拷贝id_rsa.pub到github
* ssh -T git@github.com建立连接

**`本地私钥加密密码，github公钥解密密码`**

## 操作
### 新建项目
github新建项目，本地新分支提交代码
* git clone git@github.com:liuxiaoming0/demo_server_dev.git 
* git checkout -b test_git 
* git status
* git add test.cpp 
* git commit -m "test" 
* git push --set-upstream origin test_git // 创建远程分支 

本地新项目提交github
* 




