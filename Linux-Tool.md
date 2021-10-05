### mac的tree命令

vim ~/.bash_profile
**`alias tree="find . -print | sed -e 's;[^/]*/;|____;g;s;____|; |;g'"`**. <br>
cd ~/; source bash_profile; <br>
tree
