# 示范操作
## 第一部分
由于大陆无法直接访问 u2，使用本工具需要额外的代理设置，以下为 linux 和 mac 上的额外配置(本例子中使用的 7890 端口，如果大家使用的 ssr 或者 v2ray，请将 socks proxy 转化为 http proxy，工具有很多，这里不列出了)。如果路由器那一层做了自动代理，请忽略本配置。  
`export http_proxy=http://localhost:7890`  
`export https_proxy=$http_proxy`  
`export no_proxy=localhost,192.168.2.2`  
## 第二部分
假设BT客户端运行在局域网内的NAS主机上，IP为192.168.2.2。  
qB  
`输入APIKEY（站内查看API地址中的apikey=后面的部分）：略`  
`输入客户端地址（http://IP:端口）：http://192.168.2.2:8085`  
`输入客户端用户名：admin`  
`输入客户端密码：nopassword`  
Tr  
`输入APIKEY（站内查看API地址中的apikey=后面的部分）：略`  
`输入客户端IP：192.168.2.2`  
`输入客户端端口（通常为9091）：9091`  
`输入客户端用户名：admin`  
`输入客户端密码：nopassword`  
De  
`输入API地址（站内查看）：略`  
`输入客户端IP（http://IP）：http://192.168.2.2`  
`输入客户端后端端口（注释*）：58846`  
`输入客户端用户名（注释**）：admin`  
`输入客户端密码：nopassword`  
*非WebUI端口，Deluge – 首选项Preferences – 后台进程Daemon 里的端口。  
**Deluge账户信息储存在~/.config/deluge/auth，格式为username:password:level。其中level为权限级别，10为管理员权限，5为普通权限，1为只读权限。  