## 设置默认 root 登录

设置 root 密码

```bash
sudo passwd root
```

设置默认用户

```cmd
ubuntu config --default-user root
```

<br>

## 宿主机访问不到 `WSL` 内 `Docker` 的端口, 比如 3006 / 6379

关闭 `WSL` 防火墙:

```shell
ufw disable
```

<br>

## 间隔一段时间后, 第一个请求响应慢

> 来自网络搜索结果, 貌似并没有生效🤔

关闭: `fastcgi_buffering`

```nginx
server {
    ...
    location ~ \.php$ {
        ...
        fastcgi_buffering off;
        ...
    }
}
```

修改 nginx 配置中 worker_connections 的值， 原来10240 改为65535，修改后重启。

```nginx
events {
  worker_connections 65535;
}
```

<br>

## `.wslconfig` 配置

该配置是 `WSL` 的全局配置 -> [官方文档](https://learn.microsoft.com/zh-cn/windows/wsl/wsl-config#wslconfig)

推荐配置:
```
[wsl2]
networkingMode=mirrored # 开启镜像网络
dnsTunneling=true # 开启 DNS Tunneling
firewall=false #  Windows 防火墙
autoProxy=true # 自动同步代理

[experimental]
hostAddressLoopback=true
```

## 常用软件 (Ubuntu)

### zsh

```shell
apt install zsh
```

### oh-my-zsh

#### 安装

```shell
# curl
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# wget
sh -c "$(wget https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh -O -)"
```

更改 `~/.zshrc`  文件中的主题配置

#### 主题: `powerlevel10k`

[项目地址](https://github.com/romkatv/powerlevel10k)

- 字体
    - [MesloLGS NF Regular.ttf](https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Regular.ttf)
    - [MesloLGS NF Bold.ttf](https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Bold.ttf)
    - [MesloLGS NF Italic.ttf](https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Italic.ttf)
    - [MesloLGS NF Bold Italic.ttf](https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Bold%20Italic.ttf)

```shell
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
```

执行 `source ~/.zshrc` 触发主题配置

#### 插件: `zsh-autosuggestions`

[项目地址](https://github.com/zsh-users/zsh-autosuggestions)

```shell
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
```

#### 插件: `zsh-syntax-highlighting`

[项目地址](https://github.com/zsh-users/zsh-syntax-highlighting)

```shell
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

#### eza

[eza](https://github.com/eza-community/eza)

#### 修改配置

```zsh
plugins=( git eza z zsh-syntax-highlighting zsh-autosuggestions)
```

### nvm

```shell
# curl
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash

# wget
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
```

### vim

[vimrc](https://github.com/slowlyo/blog/discussions/6)

