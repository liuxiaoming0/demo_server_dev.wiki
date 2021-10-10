## 配置账户
````
git config --global user.name "liuxiaoming0"
git config --global user.email "982609580@qq.com" 
vim ~/.gitconfig 
git config --global color.ui auto 
````
## 添加SSH公钥
````
ssh-keygen -t rsa -C "982609580@qq.com"
cd ~/.ssh
拷贝id_rsa.pub到github
ssh -T git@github.com建立连接
````
**本地私钥加密密码，github公钥解密密码**

## 新建项目
github新建项目，本地新分支提交代码
````
git clone git@github.com:liuxiaoming0/demo_server_dev.git 
git checkout -b test_git 
git status
git add test.cpp 
git commit -m "test" 
git push --set-upstream origin test_git // 创建远程分支 
````
本地新项目提交github 
````
mkdir demo_gi; cd demo_git;
git init; touch README.md;
git status; git add README.md;
git commit; // vim 编辑器输入提交内容，如果为空放弃提交到本地暂存区
````
git log 显示提交记录
````
git log; 
git log --pretty-short;
git log --pretty=oneline
git log README.md
git log -p README.md // 详情
git log --graph
````

git diff 显示工作区与暂存区或HEAD最新分支差别
````
git add README.md; git diff; // 没有git add的详情
git reset README.md // 撤销添加到暂存区的文件
git diff HEAD // 一般在commit前确认修改点
````

提交到GitHub
````
git remote add origin git@github.com:liuxiaoming0/demo_git.git
github创建工程，生成URL链接
git push -u origin master
````

## 合并分支
````
git branch feature-A // 新建分支
git checkout feature-A // 切换分支
git push --set-upstream origin feature-A // 创建远端分支并推送
git checkout master 
git merge --no-ff feature-A // feature-A 合并到master分支
git push
````

## 更改提交
````
git reflog  // 展示全部分支的操作记录，找到index（大于4位即可），包含reset这些
git log // 只展示当前及master分支的commit记录
git checkout master; git reset --hard [index];git checkout -b fix-A;  // 退回master的历史节点，并s生成新分支；在新分支do somethings
git checkout master；git pull； // 最新的HEAD（不回切到最新的HEAD，会有很严重后果！）
git merge --no-ff fix-A；git push
git commit --amend // 修改上次日志
git log; git rebase -i HEAD~2; git log; // 合并两次提交，通过git log 查看效果
````

## 远程操作
````
git checkout -b fix-A origin/fix-A
git checkout fix-A; git pull origin fix-A
````

## 删除分支
````
git banch -d local_branch_name
````

## 修改他人代码-Fork
github上他人项目，clone下来是没有pull权限的，需要fork复制项目到自己的仓库中
````
fork项目 // 可以执行compare或 Fetch Upstream
git clone git@github.com:liuxiaoming0/libevent.git
cd libevent
git remote add upstream https://github.com/libevent/libevent.git   // upstream 为原仓库的标识符
git fetch upstream
git remote -v 
git checkout master; git merge upstream/master  --allow-unrelated-histories // 合并到master分支
````

## 采纳pull request步骤
````
git clone https://github.com/libevent/libevent.git
git remote add liuxiaoming0 git@github.com:liuxiaoming0/libevent.git
git checkout -b liuxiaoming0_test
git remote -v 
git merge liuxiaoming0/master
测试当前分支功能
git branch -d liuxiaoming0_test
方法一：页面操作自动合并，Merge pull request 
方法二：手动合并
git checkout gh-pages
git merge liuxiaoming0/master
git diff origin/gh-pages
git push
````

## 关闭issue
在提交时，增加fix #33; close #33;

## 搭建的网站&gh-pages展示？
https://liuxiaoming0.github.io/

***

## 资料
一本书，介绍各种命令<br>
https://git-scm.com/book/zh/v2 <br>
<br>
树形结构，联系各种命令行 <br>
https://learngitbranching.js.org/?locale=zh_CN <br>
<br>

***

## 快捷键&技巧
1. github的仓库页面，t键全局搜索 <br>
2. github.com/liuxiaoming0/demo_server_dev/compare  // 显示差异 <br>
3. pull requests功能，显示差异<br>
   https://github.com/raw/liuxiaoming0/demo_server_dev/pull/1.diff <br>
   https://github.com/raw/liuxiaoming0/demo_server_dev/pull/1.patch **（邮件的格式）** <br>
   对于正在开发中的pull request 添加[WIP]。work in progress <br>
4. 表情输入以:自动补全，输入英文模糊查找<br>
5. https://pages.github.com/ // 静态托管HTML<br>
   https://jobs.github.com/<br>
   https://developer.github.com/<br>
6. 可能用到的工具 <br>
   * hub，简化github命令
   * Travis CI， 持续集成
   * Coveralls，代码覆盖率
   * Gemnasuim，通知依赖包升级
   * Code Climate， 收费检测代码质量
   * Jenkins，持续集成
   * github flow ？

## Q&A
* 开启2个IDE同时操作，文件被锁住。gcc gc 清楚正在提交中的缓存














