****__### **openVPN客户端分流设置**__****

1： 这里不做openvpn服务器端介绍

2： 导出有效的 xxx.ovpn配置文件到客户端上，测试连接是否有效
    这时所有的客户端流量都将经过vpn服务器转发


3： 重点在这里
    
    配置客户端 xxx.ovpn 修改如下

 client
 dev tun
 proto tcp
 sndbuf 0
 rcvbuf 0
 remote 123.123.123.123  12345   #123.123.123.123 openvpn服务器为示例IP 12345为示例端口#


 route-nopull                    
 route-metric 150    
 route 66.66.66.66  255.255.255.255 vpn_gateway  

 #route-nopull 禁止openvpn服务器路由推送-(openvpn服务器默认全部转发)#
 #设置route-metric 设置路由跳数  设置大一些，不然route-nopull设置无效#
 #设置 访问66.66.66.66的目标ip 走openvpn通道，其他走本地网络#


 resolv-retry infinite
 nobind


 其他xxx.ovpn配置不变  主要是添加 route-nopull /  route-metric  /  route ip mask vpn_gateway三个参数即可让目标IP分流到ovpn服务器
