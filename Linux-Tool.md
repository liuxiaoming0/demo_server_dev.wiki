### mac的tree命令
````
vim ~/.bash_profile
alias tree="find . -print | sed -e 's;[^/]*/;|____;g;s;____|; |;g'"
cd ~/; source bash_profile; 
tree
````

TODO
- [x] CPU物理核数
- [ ] 完成网络常用命令
