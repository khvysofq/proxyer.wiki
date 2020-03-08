# Proxyer安装使用教程

Proxyer首先需要安装服务端，服务端安装完成之后，后面使用就简单了。Proxyer的安装当前版本使用Docker来进行部署。整体安装步骤如下

1. 安装并且启动docker
2. 安装docker-compose
3. 使用docker-compose自动安装服务端

## 服务器准备以及最低配置

服务端使用Docker安装，本质上支持所有的操作系统，但是目前只是在Ubuntu或者CentOS两个操作系统上面验证过

- Ubuntu或者CentOS操作系统
- 服务器最低配置
    - 1G及以上内存，主要是为了最小安装Docker
    - 对CPU和硬盘要求不高
-  服务器端口
    - **服务器端口6789、6544**命令端口需要开放
    - **根据映射的情况，开放映射的端口（客户端可以指定映射端口）**
    - **如果选择了随机映射端口，需要开放服务器的 30000 - 65530 端口**

### Docker 和 Docker-compose安装

如果你的服务器已经安装过Docker和Docker-compose，可以忽略这个步骤

#### docker可以使用如下的命令一键安装


```
# 1. 一键安装Docker
curl -sSL https://get.daocloud.io/docker | sh
# 2. 启动Docker服务
sudo service docker restart
```

特别注意

- 如果是在CentOS，建议先升级`containerd.io`, 可以使用如下的命令直接安装
```
dnf install https://download.docker.com/linux/centos/7/x86_64/stable/Packages/containerd.io-1.2.6-3.3.el7.x86_64.rpm
```
- 安装Docker的时候，有时间由于网络原因可能会比较慢，卡在最后的步骤没有响应，不需要担心，这是正常现象，只是因为下载Docker比较慢的原因（最长等过十分钟）。
- 如果上面的方案不行，你可以使用其它的方法来安装Docker，网上各种方法很多。

#### 一键安装docker-compose

```
# 下载docker-compose到/usr/local/bin 目录
sudo curl -L "https://get.daocloud.io/docker/compose/releases/download/1.24.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
# 为docker-compose设置执行权限
sudo chmod +x /usr/local/bin/docker-compose
```

## 安装Proxyer服务

```
# 下载docker-compose.yml到本地
curl -sSL https://gitee.com/guangleihe/proxyer/raw/master/docker-compose.yaml -o docker-compose.yml
```

接下来就可以使用docker-compose.yml来下载镜像并且运行服务了。在运行服务之前proxyer需要你设置一个服务器对外的IP地址或者域名，通过环境变量`PROXYER_PUBLIC_HOST`来设置。您可以使用下面的方式简单的设置并且启动服务.

```
PROXYER_PUBLIC_HOST={你的公网IP地址或者域名} docker-compose up -d
```

假设您的公网服务器地址是`121.11.111.111`那么您的安装命令是

```
PROXYER_PUBLIC_HOST=121.11.111.111 docker-compose up -d
```

如果一切正常，您将会看到如下的打印

```
root@pdns-server:~# PROXYER_PUBLIC_HOST=121.11.111.111 docker-compose up -d
Starting root_etcd_1      ... done
Recreating root_install_1 ... done
Starting root_pdns_1      ... done
Recreating root_stp_1     ... done
```

## 使用并设置服务端

如果安装成功，那么您就可以通过浏览器来访问服务器的6789端口，并且设置服务端。以上面的例子为例，您可以通过
```
http://121.11.111.111:6789/
```
来设置服务端,打开界面设置，会首先让你设置一个服务端的访问密码

![settings_password](https://gitee.com/guangleihe/proxyer/raw/master/img/set_password.png)

设置完成之后，您就可以下载客户端并且使用了

![mapping](https://gitee.com/guangleihe/proxyer/raw/master/img/mapping.png)

## 客户端使用

客户端使用也极其简单，客户端只有一个可执行程序，不会依赖其它配置和第三方文件。下载了对应的客户端之后，运行，可以通过本机的`http://127.0.0.1:9876`来打开界面。

- Windows界面客户端会打开浏览器，然后最小化到右下脚。未来可以继续操作
- 控制台界面，会打印可以访问的地址，用浏览器访问这个地址即可
- 打开网页的第一件事，会提示您输入刚刚设置的服务器授权密码


![mapping](https://gitee.com/guangleihe/proxyer/raw/master/img/client.png)

每一台设备都会有一个唯一的设备序列号，每一个映射的端口都会有一查询序列号，您可以使用这个序号在服务器上面查询映射出来的地址。

## 其它

1. 所有的数据都会挂载到`/mnt/data/proxyer`下面，如果想清空服务器数据，重新安装，可以先将这个目录下面所有的数据删除
2. docket-compse stop可以停止服务