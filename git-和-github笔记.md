#git 和 github笔记
###1. Mac OSX 上安装git

Mac上已经安装了git了，目前OSX的版本是10.10.4，我们可以用`brew`命令来更新到最新版。`brew`命令类似于RHEL的`yum`和ubuntu的`apt-get`命令
OSX没有自带`brew`，登陆[Homebrew](http://brew.sh)网站，找到`ruby`代码来安装`brew`
目前的安装代码是：
```ruby
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
安装好`brew`后，就可以用`brew`来安装`git`的最新版本了，而且会自动下载依赖包：

```
$ brew install git
```
查看`git`的版本：
```
$ git -- version
git version 2.4.6
```

###2. 本机git初始设置
####2.1 设置姓名和邮箱地址
终端输入：
```
$ git config --global user.name "Firstname Lastname"
$ git config --global user.email "your_email@your_example.com"
```
命令会在`~/.gitconfig`文件里生成以下内容
```
[user]
name = Yu Longjun
email = tianshoulong@sina.com
```
####2.2 高亮命令输出的文字
把color.ui设置成auto
```
$ git config --global color.ui auto
```
`~/.gitconfig`会增加下面一行：
```
[color]
ui = auto
```
#3.github设置
登陆https://github.com 注册并设置个人信息
####3.1 设置ssh key
```
[yulongjun@rhel6u6 ~]$ ssh-keygen -t rsa -C "tianshoulong@sina.com"
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/yulongjun/.ssh/id_rsa): `按回车键`
Enter passphrase (empty for no passphrase): `输入密码`
Enter same passphrase again: `再次输入密码`
Your identification has been saved in /Users/yulongjun/.ssh/id_rsa.
Your public key has been saved in /home/yulongjun/.ssh/id_rsa.pub.
The key fingerprint is:
28:15:a9:38:93:c5:3f:36:b1:6f:76:3f:af:28:45:77 tianshoulong@sina.com
The key's randomart image is:
+--[ RSA 2048]----+
|   .  ..         |
|    o o.         |
|   + o.o         |
`略`
```
####3.2 把本机生成的公开密钥添加到github中
```
$ cat ~/.ssh/id_rsa.pub
$ ssh-rsa 公共密钥内容 tianshoulong@sina.com
```
打开github登陆后，点击自己头像下箭头，找到`settings`（设置），在左边栏目里面选择`SSH keys`,然后点击`Add SSH key`，随便填一个`Title`，把上面把`cat`出来的内容全部添加到`key`文本框里，然后点击`add key`。

添加成功后，创建github时用到的邮箱会收到GitHub发的一个`"A new public key was add to your account"`的邮件。

####3.3 使用私人密钥与GitHub进行认证和通信
```
$ ssh -T git@github.com

The authenticity of host 'github.com (192.30.252.130)' can't be established.
RSA key fingerprint is 16:27:ac:a5:76:28:2d:36:63:1b:56:4d:eb:df:a6:48.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'github.com,192.30.252.130' (RSA) to the list of known hosts.
Enter passphrase for key '/Users/yulongjun/.ssh/id_rsa': #输入3.1步骤中的密码`
```
出现如下结果，表示成功：
```
Hi yulongjun! You've successfully authenticated, but GitHub does not provide shell access.
```

###4. Git基本命令和操作

####4.1 git int（初始化仓库）
```
$ mkdir Git-GitHub-Note
$ cd Git-GitHub-note
$ git init
Initialized empty Git repository in /Users/yulongjun/Git-GitHub-Note/.git/
```

####4.2 git status（查看仓库状态）
```
$ git status

On branch master #在master分支

Initial commit   #初始化提交

nothing to commit(create/copy files and use "git add" to track)  #没有文件提交（创建/复制文件 或者用git add 来添加文件）
```
创建一个README.md文件后，再查看状态：
```
$ touch README.md
$ git status

On branch master  #在master分支

Initial commit    #初始化提交

Untracked files:  #未追踪的文件：
  (use "git add <file>..." to include in what will be committed) 
  #用 "git add <file>..."去添加用来提交的文件

	README.md   

nothing added to commit but untracked files present (use "git add" to track)
#没有文件添加到提交，但是有未跟踪的文件（用"git add"来追踪）
```
####4.3 git add（向暂存区中添加文件）
把4.2中的untracked files添加到暂存区
```
$ git add README.md
$ git status

On  branch master    #在master分支

Initial commit       #初始化提交

Changes to be committed: #提交改变：
  (use "git rm --cached <file>..." to unstage)
  # 用"git rm --cache <file>..."来去掉暂存文件
  
	new file:   README.md  #新文件：README.md
```

####4.4 git commit(提交仓库的历史记录）
`git commit` 后跟的`-m`的意思是`message`，意味着添加一段描述性文字描述此次提交。
```
$ git commit -m "First commit"

[master (root-commit) 7919beb] First commit
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 README.md
```
提交完后看状态：
```
$ git status

On branch master  #在master分支
nothing to commit, working directory clean
#无东西提交，工作目录干净的。
```
####4.5 git log（查看提交日志）
```
$ git log

commit 7919bebdb5a7635238719556dfc9e2a0d1
Author: Yu Longjun <tianshoulong@sina.com>#作者
Date:   Thu Jul 30 15:35:25 2015 +0800 #日期

    第一次提交
```
单独查看某个文件或某个目录的权限，比如只查看README.md的日志
```
$ git log README.md
```
想查看提交前后的改动，可以用下面命令：
```
$ git log -p
```
当然，单独某个文件或文件夹，也可以查看改动
```
$ git log -p  README.md
```
####git diff（查看更改前后的不同）
更改了文件后，未`git add`，也未`git commit`，此时用`git diff`命令可以查看不同之处。
```
$ git diff

diff --git a/README.md b/README.md
index e69de29..74ab05b 100644
--- a/README.md
+++ b/README.md
@@ -0,0 +1 @@
+Git 教程
```
更改了文件后，用`git add`添加到缓存区了，但是未`git commit`，此时用`git diff HEAD`命令可以查看不同之处。
```
$ git diff HEAD

diff --git a/README.md b/README.md
index e69de29..74ab05b 100644
--- a/README.md
+++ b/README.md
@@ -0,0 +1 @@
+Git 教程
```
把图中红框的SSH clone URL复制一下，URL的格式为：`git@github.com:用户名/仓库名`。

在终端输入`git clone`+`复制内容`，就把此仓库clone下来了

例如：
```
$ git clone git@github.com:yulongjun/A-Byte-of-Markdown.git

Cloning into 'A-Byte-of-Markdown'...
remote: Counting objects: 33, done.
remote: Compressing objects: 100% (31/31), done.
remote: Total 33 (delta 13), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (33/33), 25.87 KiB | 6.00 KiB/s, done.
Resolving deltas: 100% (13/13), done.
Checking connectivity... done.
```

###5. Git分支操作
####5.2 git branch（显示分支一览表或者创建一个新分支）
```
$ git branch
* master
#显示分支一览表，当前只有一个分支master

$ git branch feature-A
#创建分支feature-A

$ git branch
  feature-A
* master
# 显示分支一览表，有两个分支，当前处于master分支
```
`* 分支`表示当前所处的分支。
####5.3 git checkout （切换、创建分支）
```
$ git checkout feature-A

M	README.md
Switched to branch 'feature-A'
#切换到 ‘feature-A’分支

$ git branch

* feature-A
  master
#显示当前分支一览表，切换到了‘feature-A’分支

$ git checkout -b fix-B

M	README.md
Switched to a new branch 'fix-B'
#新建并切换到‘fix-B’

$ git branch

  feature-A
* fix-B
  master
```
让我们看看切换分支编辑的效果
```
$ git checkout feature-A

M	README.md
Switched to branch 'feature-A'
#切换到分支`feature-A`

$ git branch

* feature-A
  fix-B
  master
 #查看当前分支一览表
  
$ vim README.md 

#在文档里添加一行`- feature-A`


$ git add README.md 
#添加`README.md`到暂存区

$ git commit -m "Add feature-A"

[feature-A 944df3c] Add feature-A
 1 file changed, 1 insertions(+)
#提交更改
$ git checkout master

Switched to branch 'master'
#切换到`master`分支

$ cat README.md

Git教程
只显示原来的哪一行

$ git checkout -
#切换至上一个分支，即分支`feature-A`
```
####5.4 git merge（合并分支）
```
$ git checkout master
#切换到`master`主干分支

$ git merge --no-ff feature-A
# `master`分支合并`feature-A`分支,出现的填写信息框，`：wq`保存退出就合并完成，如果想写点合并的原因，可以自行编辑。

#出现以下内容就表示合并完毕
Merge made by the 'recursive' strategy.#用递归策略合并
 README.md | 1 +
 1 file changed, 1 insertion(+)

```
####5.5 git log --graph （以图标的形式查看分支）
```
$ git log --graph

*   commit 64d2d5e9f8f32e890b04ba3c684f803767e650e1
|\  Merge: 6ba50f6 399cae8
| | Author: Yu Longjun <tianshoulong@sina.com>
| | Date:   Thu Jul 30 21:56:05 2015 +0800
| | 
| |     Merge branch 'feature-A'
| |   
| * commit 399cae80e4f5a1ec3a24b697c5222d89763c08a8
|/  Author: Yu Longjun <tianshoulong@sina.com>
|   Date:   Thu Jul 30 21:44:57 2015 +0800
|   
|       Add feature-A
|  
* commit 6ba50f6beddfa8cc5d0d2c6ead46c8dd293a8f20
| Author: Yu Longjun <tianshoulong@sina.com>
| Date:   Thu Jul 30 21:41:17 2015 +0800
| 
|     Add index
|  
* commit a357886ac799f3e7d2ccff329ab1b7ef2a9a9f70
  Author: Yu Longjun <tianshoulong@sina.com>
  Date:   Thu Jul 30 21:39:43 2015 +0800
  
      First commit
```
###5 更改提交的操作
####5.1 git reset（回溯历史版本）
看上面最后一个`git log --graph`的图标，我们要把先回溯到`feature-A`分支创建前，然后创建一个fix-B分支。

* 回退到“Add index"时候的状态，用`git reset --hard 哈希值`
```
$ git reset --hard 6ba50f6beddfa8cc5d0d2c6ead46c8dd293a8f20

HEAD is now at 6ba50f6 Add index
```
*  创建`fix-B`分支
创建特性分支`fix-B`。
```
$ git checkout -b fix-B
Switched to a new branch 'fix-B'
```
* 修改`READ.md`文件，添加一行`- fix-B`。
```
Git教程
- fix-B
```
* 提交`READ.md`文件
```
$ git add README.md 
$ git commit -m "fix-B"

[fix-B 767957a] fix-B
 1 file changed, 1 insertion(+)
```
* 推进至feature-A分支合并后的状态
`git log`  只能查看当前状态为终点的历史日志。要查看整个仓库的所有操作日志，要用`git reflog`，找到回溯历史之前的哈希值，通过`git reset --hard`来恢复到回溯之前的状态。
```
$ git reflog

767957a HEAD@{0}: commit: fix-B
6ba50f6 HEAD@{1}: checkout: moving from master to fix-B
6ba50f6 HEAD@{2}: reset: moving to 6ba50f6beddfa8cc5d0d2c6ead46c8dd293a8f20
64d2d5e HEAD@{3}: merge feature-A: Merge made by the 'recursive' strategy.
6ba50f6 HEAD@{4}: checkout: moving from feature-A to master
399cae8 HEAD@{5}: checkout: moving from master to feature-A
6ba50f6 HEAD@{6}: checkout: moving from feature-A to master
399cae8 HEAD@{7}: commit: Add feature-A
6ba50f6 HEAD@{8}: checkout: moving from master to feature-A
6ba50f6 HEAD@{9}: checkout: moving from feature-B to master
6ba50f6 HEAD@{10}: checkout: moving from master to feature-B
6ba50f6 HEAD@{11}: commit: Add index
a357886 HEAD@{12}: commit (initial): First commit
```
* 看到第四行`64d2d5e HEAD@{3}: merge feature-A: Merge made by the 'recursive' strategy.`,是feature-A特性分支合并后的状态，对应的哈希值是`64d2d5e`，我们将HEAD、暂存区、工作树恢复到这个时间点的状态。
```
$ git checkout master

$ git reset --hard 64d2d5e

HEAD is now at 64d2d5e Merge branch 'feature-A'
```
####5.2 消除冲突
* 合并`fix-B`分支,发现`README.md`出现冲突
```
$ git merge --no-ff fix-B

Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```
* 查看冲突并解决
查看`README.md`,发现变成这个样子

>Git教程
><<<<<<< HEAD
>\- feature-A
>\=======
>\- fix-B
>\>>>>>>> fix-B
>\>

我们在编辑器将其编程想要的样子
>Git教程
>\- feature-A
>\- fix-B
* 提交结果
```
$ git add README.md 

$ git commit -m "Fix conflict"

[master 3df8965] Fix conflict

```

####5.3 git commit --amend（修改提交信息）
上次提交commit，信息记为"Fix conflict"，不妥，其实是fix-B分支的合并，解决冲突只是过程之一，标记不妥，修改一下
```
git commit --amend
```
执行上述命令后，编辑器启动,出现以下内容

> Fix conflict
> \# Please enter the commit message for your changes. Lines starting
> \# with '#' will be ignored, and an empty message aborts the commit.
> \#
> \# Date:      Fri Jul 31 10:49:28 2015 +0800
> \#
> \# On branch master
> \# Changes to be committed:
> \#       modified:   README.md

修改第一行为`Merge branch 'fix-B'`,保存退出。
终端出现以下内容表示修改该信息成功
```
 [master 5759a34] Merge branch 'fix-B'
Date: Fri Jul 31 10:49:28 2015 +0800
```

###6 远程仓库操作
* 添加远程仓库
首先在GitHub上创建一个空仓库：
![Alt text](./屏幕快照 2015-07-31 下午1.14.01.png)
复制GitHub上的仓库路径`git@github.com:yulongjun/Git-GitHub-Note.git`
![Alt text](./屏幕快照 2015-07-31 下午1.18.32.png)

运行命令：
```
$ git remote add origin git@github.com:yulongjun/Git-GitHub-Note.git
```
添加远程仓库并把远程仓库设置成origin标识符。

*  把master推送至远程仓库
```
$ git push -u origin master
```
*  推送master以外的分支。
```
$ git checkout -b feature-D #新建一个feature-D分支
$ git push -u origin feature-D #推送feature-D到origin远程仓库
```
