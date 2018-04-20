# GitHub使用简介

1. [*Git简介*](#一git简介)
2. [*在本地主机上安装设置git环境*](#二在本地主机上安装设置git环境)
3. [*使用git下载项目*](#三使用git下载项目)
4. [*修改代码与提交修改*](#四修改代码与提交修改)
5. [*代码回滚及错误上传修复*](#五代码回滚及错误上传修复)
6. [*使用git上传项目*](#六使用git上传项目)
7. [*分支branch的使用*](#七分支branch的使用)
8. [*参考链接*](#参考链接)

## 一、 git简介
Git是一种分布式版本控制系统，管理的每一个项目就是一个仓库，项目下又有多个分支。

git remote: 管理远程仓库
git add: 添加修改的文件
git commit: 添加注释
git push: 上传到远程仓库
git pull: 从远程仓库下拉
git clone: 从远程仓库克隆：用于第一次获取项目

## 二、	在本地主机上安装设置git环境
1.	要在Linux环境下使用git是比较简单的，不需要下载客户端，直接可以在终端窗口操作。如果在本地主机上没有安装过git的话，我们需要安装git，这个非常简单，在Ubuntu下只需要执行：
```shell
sudo apt-get install git
```
2.	安装完成后，需要进行git的连接。要能够连接到GitHub，需要配置ssh。首先需要生成一个ssh密钥：
```shell
ssh-keygen -t rsa -C “email@email.com”
```
**然后一直按回车键（一共三下）。**
这里的邮箱地址不知道可不可以随便填，我使用的是公司为git注册的公用邮箱 git@zhenrobot.com可以使用，所以建议没整明白之前暂时使用这个邮箱。这个密钥生成后存放在主目录Home下的 /.ssh/id_rsa.pub文件里:
```shell
gedit ~/.ssh/id_rsa.pub
```
打开该文件后复制所有，然后从网页进入我们的GitHub（我这里也是使用公共账号git@zhenrobot.com，一样，暂时使用这个账号上传）登录后进入Account Setting -> SSH Key里，然后点添加新的SSH KEY，把之前生成的密钥复制粘贴过去并保存。**推荐title使用统一编号，如AGV-5，代表5号车新车依次排号，这样就不会搞混了。**

3.	完成后可以使用命令行进行验证：
```shell
ssh -T git@github.com
```
连接成功的话会出现Hi zhenrobot! You've successfully authenticated, but GitHub does not provide shell access
## 

## 三、	使用git下载项目

下载已有的项目非常简单，只需要在GitHub的<>code页面里找到clone or download的tab，因为我们是private的repo，所以默认使用的是Clone with SSH，因为SSH比HTTP更安全，所以我们就使用SSH来克隆我们的项目。复制了GitHub网页提供的SSH地址后，打开终端，cd到想要放置的文件夹下，然后执行：
```shell
git clone git@github.com:ZhenRobotics/ZROS.git
```
完成后就下载完毕了。

_**如果需要下载项目里的其他分支，参考[*下载远程仓库的分支*](#4-下载远程仓库的分支)。**_

## 

## 四、	修改代码与提交修改
_**注意，所有的命令行必须在正确的文件夹下运行，即必须cd到我们的工作文件夹下,子文件夹也行，就是在add修改的文件路径时候要注意区分。**_

_**commit的引号里简单描述一下上传了什么，一定要加上，并且要清晰，不要随便写。这样别人才不会搞错，回滚代码的时候也更方便。**_

在[*git clone下载*](#二使用git下载项目)
完毕后，首先要设置git本地配置，_**如果设置过就不需要重复设置了**_:
```shell
git config --global user.name 'yourname'
git config --global user.email 'youremail@address.com'

# for example git config --global user.name 'zhiyong.liu'
# for example git config --global user.name 'zhiyong.liu@zhenrobot.com'
```

修改代码之后: 
```shell
# ./catkin_clean              # 因为里面有大于100MB的文件无法上传，可以选择清空build和devel文件夹
                              # 由于清空后重新catkin_make非常慢，所以**不推荐清空**
git pull origin master
git add -A <pathspec>         # <pathspec>就是修改的东西所在的文件夹路径，
                              # 比如在src下，就运行git add -A ros/src
                              # 如果有清空或者删除build和devel文件夹，可以直接git add -A
git commit -m "the changes"   # 写清楚改变是什么
git push origin master
```
这里使用origin而不是ZROS，因为git clone下载下来的文件夹是配置好的，默认origin就是我们的ZROS。

_**如果在除master以外的分支进行修改的上传，参考[*分支下的更新与修改上传*](#5-分支下的更新与修改上传)。**_
## 

## 五、代码回滚及错误上传修复：

如果错误上传了修改，在本地可以回滚至以前commit时的文件，首先查看commit的历史纪录，可以在GitHub 网页端查看复制commit ID，也可以在本地主机查看:
```shell
git log
```
在got log里输入wq退出。

复制或记录需要的commit ID后使用reset回滚:
```shell
git reset --hard <commit ID>
```
reset可以有不同的选项，这里我们使用--hard或者--merge是把项目工作区里所有东西回滚，包括代码。**注意，所有修改都会回滚，所以需要知道回滚的commit之后还进行了哪些有用的修改。**

因为回滚后我们的项目工作区和GitHub里的工作区HEAD和index不匹配，正常的push是无法完成的，所以我们使用强制上传选项-f:
```shell
git push -f origin master
```
然后可以查看GitHub ，错误的修改回滚了，并且错误的commit也被删除了。

**此方法也可以用于上传失败后的commit复位**（比如因文件过大无法上传，但是本地已经commit了但是没有上传，哪怕删除过大的文件后这个过大的commit依然存在，这种时候就可以用reset回滚到以前的commit）。
## 

## 六、使用git上传项目

**注意，我们暂时不需要再上传项目**
**我们已经上传代码至ZROS，所有想要尝试千万别把我们的代码覆盖了。**

上传项目比较麻烦一点，首先新建一个文件夹（也可以在原来的项目文件夹里执行，但是保险起见更偏向于新建一个），cd到这个文件夹下，然后执行：
```shell
git config --global user.name 'yourname'
git config --global user.email 'youremail@address.com'
```
这两个命令是设置git的本地配置，然后执行git初始化：
```shell
git init 
```
然后复制所有原项目文件夹下的东西过来（如果是在原文件夹下操作的可以忽略），接下来执行以下语句：
```shell
git remote add ZROS git@github.com:ZhenRobotics/ZROS.git	# 添加远程服务器

git pull ZROS master
git add -A 							# 添加所有文件
                                                                # 文件夹较大时需要等候一段时间
git commit -m ”whatever you want to say”			# 提交修改并说明

git push -u ZROS master					        # push我们的修改
```
如果在remote add提示错误，尝试使用git remote set-url代替git remote add。

如果在push提示错误，尝试先git pull ZROS master一下。

**我们已经上传代码至ZROS，所有想要尝试千万别把我们的代码覆盖了。**

在项目**上传本地文件夹**完毕的情况下，我们可以使用
```shell
git pull ZROS master
git add -A     
git commit -m "the changes"
git push ZROS master
```
进行修改的上传。
## 

## 七、分支branch的使用

branch分支是git里很实用的一个功能，顾名思义，它能够建立一个分支，并在分支上展开工作，这样的好处是不同方向的功能开发可以同时进行，而且不会影响主分支master，开发和回滚比较稳定。

_**和进行修改上传一样，分支的操作中所有的命令行必须在工作区主目录下进行，即必须cd到我们的工作区主目录下。**_

### 1. 查看已有的分支
查看本地已有的分支：
```shell
git branch 
```
查看远程仓库已有的分支：
```shell
git branch -r
```
maser是我们的默认主分支，带*号的是我们目前所在分支。

### 2. 新建立本地分支：
新建立本地分支非常简单：
```shell
git branch <branch_name>
```
新建的本地分支是基于最近一次commit的工作区。新建立本地分支并不会将目前的工作区移动到该分支，可以查看我们的本地分支还是在原来的分支上。要 
移动到某一个分支，使用checkout命令：
```shell
git checkout <branch_name>
```
再查看现在所在的分支，会发现*号已经标到了新的分支上，即我们已经移动到了新分支。
也可以使用checkout里的-b选项进行分支的创建与移动：
```shell
git checkout -b <branch_name>
```
运行这个命令，就是新建这个分支并移动到该分支。

### 3. 将新的分支上传至远程仓库
移动至想要上传的分支后，使用和修改代码一样的流程：
```shell
./catkin_clean              # 清空build和devel文件夹，因为里面有大于100MB的文件无法上传
git add -A
git commit -m"the changes"
git push origin <currenr_branch_name>
```
### 4. 下载远程仓库的分支
要下载远程仓库的分支，首先要下载我们的项目，下载后的默认分支是master。要下载其他分支，必须当前工作分支是和远程仓库匹配的最新commit，如若不是可以使用git pull更新或使用上传流程上传完更改后再转换分支。_**注意：若build和devel文件夹未清空也会提示不匹配，运行catkin_clean进行两个文件夹的清空。**_

```shell
git branch <new_branch_name> <remote_branch_name>
```
这里的new_branch_name是将要在本地新建的用以存放远程分支的本地分支名，remote_branch_name是远程仓库里的分支，一般显示为origin/branch_name，具体可以用git branch -r查看。

新分支下载完毕后，使用checkout移动到新分支：
```shell
git checkout <branch_name>
```
然后就可以在新的分支下工作了。

### 5. 分支下的更新与修改上传

在分支下的更新与上传与普通的修改上传本质上是一样的，只是master需要改为当前的分支名，比如：

```shell
./catkin_clean              # 清空build和devel文件夹，因为里面有大于100MB的文件无法上传
git pull origin tmp_ws
git add -A
git commit -m "the changes" # 写清楚改变是什么
git push origin tmp_ws
```
这里的tmp_ws就是当前的分支名。


## 参考链接：
http://blog.csdn.net/five3/article/details/8904635

http://www.cnblogs.com/sunada2005/archive/2013/06/06/3121098.html

https://help.github.com/articles/which-remote-url-should-i-use/

[廖雪峰的Git教程](https://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)