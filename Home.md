
# PXE部署
目标机器，内存与硬盘不能小于 pxe服务器的配置！！
PXE：  Pre-Boot Execution Environment
PXE启动过程：
1.客户端启动系统,选择从网卡启动
2.从DHCP服务器中获取到IP地址等信息(192.168.6.11)
3.还获取到了 tftp server(192.168.699)及网络引导程序pxelinux.0-提前在tftp配置完成
4.通过网卡读取到 tftp server(/var/li/tftpboot)上的pxelinux.0,读取到内存中
5.在内存中执行引导程序
6.读取引导程序的配置文件(/var/lib/tftpboot/pxelinux.cfg/default)
7读取default中的内容
vmlinuz内核    initrd.img驱动程序(一定要匹配OS不通用)


步骤一：配置yum源，安装基础软件(不出网的情况)：
   我测试环境能够出外网，没有使用光盘安装。

关闭防火墙,禁用selinux
关闭防火墙，设置开机不启动
sed  -i 's/^SELINUX=.*$/SELINUX=disabled/g'   /etc/selinux/config 
setenforce    0
systemctl  stop   firewalld 
systemctl  disable  firewalld

systemctl status firewalld		# 查看防火墙的状态
systemctl stop firewalld			# 关闭防火墙
systemctl disable firewalld		# 设置开机不启动
systemctl is-enabled firewalld	    # 查看是否设置开机启动
步骤二：安装dhcp 与tftp
       因为dhcp先提供IP
       tftp提供引导文件
yum install  -y tftp-server tftp*  syslinux   dhcp  xinetd  net-tools
             #tfp服务       自动生成引导文件  xinet管理tftp         

vi /etc/xinetd.d/tftp
service tftp
{
        socket_type             = dgram
        protocol                = udp
        wait                    = yes
        user                    = root
        server                  = /usr/sbin/in.tftpd
        server_args             = -s /var/lib/tftpboot  #tftp根目录
        disable                 = no     #将yes改为 no,即启用
        per_source              = 11
        cps                     = 100 2
        flags                   = IPv4
}



[root@localhost yum.repos.d]# systemctl start tftp                #启动TFTP服务
[root@localhost yum.repos.d]# systemctl enable tftp

# vi    /etc/dhcp/dhcpd.conf   
追加：
subnet 192.168.116.0  netmask 255.255.255.0 {
        range 192.168.116.100 192.168.116.200;     #IP地址池
        option routers 192.168.116.1;       #网关
        next-server 192.168.100.130;       #提供服务的IP，即本机IP
        filename "pxelinux.0";             #引导文件，为tftp根目录下的pxelinux.0
}
 
[root@localhost yum.repos.d]# systemctl start dhcpd
[root@localhost yum.repos.d]# systemctl enable dhcpd

#增加引导配置文件
yum install  httpd  -y

#挂载目录:
cd  /var/www/html
mkdir   CentOS7
mount   /dev/cdrom    /var/www/html/CentOS7/
写入/etc/fstab:  磁盘格式是 iso9660
 
#添加tftp引导文件:

cp /usr/share/syslinux/pxelinux.0  /var/lib/tftpboot/
cp /var/www/html/CentOS7/images/pxeboot/{vmlinuz,initrd.img}  /var/lib/tftpboot/
cp /var/www/html/CentOS7/isolinux/{boot.msg,vesamenu.c32,splash.png}  /var/lib/tftpboot/

mkdir /var/lib/tftpboot/pxelinux.cfg     #创建目录
cp /var/www/html/CentOS7/isolinux/isolinux.cfg  /var/lib/tftpboot/pxelinux.cfg/default
#default配置文件可以使用附件文件
Default注意点：
(1)	timeout 600   #这里表示60s, 如果需要把倒计时改短 改为60 即表示 6秒(时间是1/10秒)
(2)	label linux
  menu label ^Install CentOS 7
  menu default                    #只能有一处，会自动安装
  kernel vmlinuz
  append initrd=initrd.img inst.ks=http://192.168.0.1/ks.cfg   #ks:表示自动安装的引导文件

步骤三：设置全自动安装:
yum install system-config-kickstart -y
#yum groupinstall -y 'X Window System'   #需要使用system-config-kickstart命令就安装此行

安装完成重新打开一个窗口，敲入命令：system-config-kickstart 开始配置，或者打开附件文件开始配置

姿势(1)拷贝 /root/anaconda-ks.cfg  到  /var/www/html/CentOS7 目录下，修改几处配置：
# Use CDROM installation media   |  # Use network  installation media                                                            
  cdrom                          |  url  --url="http://192.168.187.130/CentOS7"   
第二处：
network  --bootproto=dhcp  --device=ens33 --onboot=off --ipv6=auto --no-activate 
network  --bootproto=dhcp  --device=eth0  --onboot=yes  --ipv6=auto --no-activate 
第三处:
firstboot --disable                                                                                                                                  
firstboot --enable

姿势(2)上传附件ks.cfg到 /var/www/html/CentOS7 目录下； 修改ks.cfg 里面的ip配置
注意磁盘分区是否满足要求；
后处理部分，可以自定义执行的脚本内容：
%post
##
cd   /etc/yum.repos.d
mkdir  bak
mv   *.repo    bak/

cat >>/etc/yum.repos.d/dvd.repo <<EOF#自定义yum源，名字要是development，不能随便改
[development]
name=centos7
baseurl=http://192.168.187.130/CentOS7
enabled=1
gpgcheck=0
EOF

yum  makecache
yum install wget -y
yum install httpd  -y
yum install vim -y
%end

%packages
@core
%end


启动服务：
systemctl enable  dhcpd 
systemctl enable  xinetd 
systemctl enable  tftp 
systemctl enable  httpd


systemctl restart  dhcpd 
systemctl restart  xinetd 
systemctl restart  tftp 
systemctl restart  httpd




如下错误：
(1)	内存太小
(2)	Ks.cfg 中间的 url地址要配置正确 url  --url="http://192.168.187.130/CentOS7"
 


yum provides(不知道命令在哪个包) ：
 



