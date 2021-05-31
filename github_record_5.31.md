
1、	初始化项目：git  init
2、	新建a.java : touch a.java
3、	添加文件到缓冲区：git add a.java
4、	提交文件到本地仓库：git commit –m  ‘注释 ’
5、	输入用户名 密码
6、	查看日志文件：git reflog 一行显示：git log --oneline
7、	在本地删除 ：rm b.java
8、	在缓冲区删除 ：git rm b.java
9、	提交操作：git commit –m’注释’
10、	恢复某个到某个操作前：git reset –hard id号
11、	上传到git push
12、	查看状态 git Status
13、	编辑a.java文件 Vim a.java （退出esc shift+: wq）


二、主干与分支
1.git diff a.java 查看a.java工作区和缓冲区的不同之处
2．Git branch –v 查看主干
3.git branch banch01 创建分支
4.git checkout branch01切换成主支

