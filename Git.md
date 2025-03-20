Welcome to the blog wiki!
## 忽略文件权限

```shell
git config core.filemode false
```


## 保存用户名和密码

先用 git 拉一次东西，拉的时候会提醒你输入帐号的密码

输入正确的帐号和密码后，等东西拉完以后输入

```shell
git config --global credential.helper store
```

以后就不用输入帐号和密码了

## 放弃本地更改

```shell
git fetch --all
git reset --hard origin/master 
git pull
```

## 全局安全目录

```shell
git config --global --add safe.directory "*"
```

## 报错: fatal: refusing to merge unrelated histories

在操作命令后面加 `--allow-unrelated-histories`

如:
```shell
git merge master --allow-unrelated-histories
git pull origin master --allow-unrelated-histories
```

## 常用命令

![git](https://github.com/user-attachments/assets/18c991cc-1b76-4c35-ad3a-118d56e1f691)


## 异常 

```
kex_exchange_identification: Connection closed by remote host
Connection closed by 20.205.243.166 port 22
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

解决方案:

要在 SSH 配置文件中设置此行为，请在 ~/.ssh/config 编辑该文件，并添加以下部分：

```
Host github.com
    Hostname ssh.github.com
    Port 443
    User git
```

你可以通过再次连接到 GitHub.com 来测试这是否有效：

```shell
$ ssh -T git@github.com
# Hi USERNAME! You've successfully authenticated, but GitHub does not
# provide shell access.
```

[官方文档](https://docs.github.com/zh/authentication/troubleshooting-ssh/using-ssh-over-the-https-port)


## 仅为 GitHub 设置代理

### git 代理
设置 `git config --global http.https://github.com.proxy socks5://127.0.0.1:10808`  
设置完成后, `~/.gitconfig` 文件中会增加以下条目:
```
[http "https://github.com"]
    proxy = socks5://127.0.0.1:1086
```

### ssh 代理
修改 `~/.ssh/config` 文件
```
Host github.com
    User git
    ProxyCommand nc -v -x 127.0.0.1:10808 %h %p
```
