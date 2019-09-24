最近工作中需要使用openvas进行主机扫描，而服务器却是CentOS，Openvas对Ubuntu比较友好，对CentOS却不那么亲切。借鉴了网上各家的经验帖，经过多次尝试，仍然存在很多问题，也很多疑惑，比如：
1）怎么没有openvas-check-setup --v9？
2）安装成功后怎么没有9392端口？
3）是否已经安装了OpenVAS-scanner和OpenVAS-manager服务，怎么找不到？
4）安装了启动任务时，出现Service temporarily down的问题，如何解决？
5）扫描插件如何更新？
....

openvas 9和10之后版本成为GVM（Greenbone Vulnerability Manager），新的安装包名称 ‘greenbone-vulnerability-manager’ 和‘gvm-libs’ 会代替之前的‘openvas’和‘libraries’，

# 安装 OpenVAS 9的步骤
## 环境准备
  CentOS 7， 2 CPUs， 3GB内存，30GB硬盘
## 配置CentOS
### 修改安全模式
  #vim /etc/selinux/config  
  修改 SELINUX=disabled
### 配置防火墙
  防火墙开放gvm服务使用的端口  
  firewall-cmd --zone=public --add-port=9392/tcp --permanent  
  firewall-cmd --reload  
### 系统更新和重启
  yum -y update && reboot
## 安装下载必要软件
  #wget获取网络资源，net-tools为了使用netstat命令  
  yum -y install wget net-tools  
  #安装源站  
  wget -q -O - https://updates.atomicorp.com/installers/atomic | sh  
## 安装和配置GVM
  1.安装greenbone-vulnerability-manager和其依赖项  
  yum -y install greenbone-vulnerability-manager  
  
  2.修改redis的配置文件  
  vim /etc/redis.conf  
  将如下信息的注释符#号去掉：  
  # unixsocket /tmp/redis.sock  
  # unixsocketperm 700  
  或者可以使用如下命令进行配置：  
  sed -i '/^#.*unixsocket/s/^# //' /etc/redis.conf  
   

参考：https://www.linuxincluded.com/installing-openvas-on-centos-7/
