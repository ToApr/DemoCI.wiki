$ssh git@github.com
PTY allocation request failed on channel 0
Hi ToApr! You've successfully authenticated, but GitHub does not provide shell access.
Connection to github.com closed.


# 1. 输入命令 查看
`$git remote -v`
`origin  https://github.com/ToApr/DemoCI.git (fetch)`
`origin  https://github.com/ToApr/DemoCI.git (push)`

 #  生成密钥，把公钥配置到SSH 中

# 2.修改链接方式为ssh
$ git remote set-url origin git@github.com:ToApr/DemoCI.git
# 3.再次查看
$ git remote -v
origin  git@github.com:ToApr/DemoCI.git (fetch)
origin  git@github.com:ToApr/DemoCI.git (push)
# 4.链接到git ,ssh链接到机器
$ ssh git@github.com
PTY allocation request failed on channel 0
Hi ToApr! You've successfully authenticated, but GitHub does not provide shell access.
Connection to github.com closed.
# 5.推送
$git pull 
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 1), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), done.
## ## From github.com:ToApr/DemoCI
   df314a3..86edc2a  master     -> origin/master
Updating df314a3..86edc2a
Fast-forward
 testssh | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 testssh

