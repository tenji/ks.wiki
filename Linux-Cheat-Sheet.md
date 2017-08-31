# Linux常用命令
## 磁盘
- 查看当前目录下所有文件和目录大小（-s, --summarize; -h, --human-readable）  
`$ du -sh * `
- 
## 搜索
#### 1. find
find命令的作用是在目录中根据*文件名*搜索文件。
- 查找当前目录下的所有文件名中包含Clock文件  
`$ find . -name "*Clock*"`
#### 2. grep
grep命令的作用是在目录中根据*文件内容*搜索文件。
- 查找当前目录下的所有文件中包含Clock字符串的文件，不查找子目录  
`$ grep "Clock" *`
- 查找当前目录下的所有文件中包含Clock字符串的文件，查找子目录  
`$ grep -r "Clock" *`
- 查找当前目录下的所有文件中包含Clock字符串的文件，查找子目录，并显示行号  
`$ grep -nr "Clock" *`
## 路由
## 抓包
#### 1. tcpdump
- 监听来自eth0适配卡且通信协议为port 22，来源主机为192.168.1.100的数据包资料  
`$ tcpdump -i eth0 -nn port 22 and src host 192.168.1.100`
- 抓取访问eth0适配卡且访问协议为tcp，端口为9080，目标主机为172.168.70.35的数据报资料  
`$ tcpdump -i eth0 dst 172.168.70.35 and tcp port 9080`  
- 抓取与主机192.168.43.23或着与主机192.168.43.24通信报文，并且显示在控制台上  
`$ tcpdump -X -s 1024 -i eth0 host \(192.168.43.23 or 192.168.43.24\) and host 172.16.70.35`
- 监听来自eth0适配卡且通信协议为port 22，目标主机为129.188.35.69的数据包资料，并写到mypcap.pcap文件  
`$ tcpdump -i eth0 -nn port 22 and dst 129.188.35.69 -w mypcap.pcap`

**相关参数：**

    -s 0 will set the capture byte to its maximum i.e. 65535, after this capture file will not truncate.
    -i eth0 is using to give Ethernet interface, which you to capture. Default is eth0, if you not use this option.
    port ftp or ssh is the filter, which will capture only ftp and ssh packets. You can remove this to capture all packets.
    -w mypcap.pcap will create that pcap file, which will be opened using wireshark.
## iptables
- 查询规则列表  
`$ iptables -L`
- 删除指定规则  
`$ iptables -D INPUT [规则的行号]`
- 添加指定规则（临时）  
`$ iptables -I INPUT -s [source_ip] -p tcp -j ACCEPT`
- 保存规则  
`$ service iptables save`
## 其它
- 查看进程启动时间  
`$ ps -p [PID] -o lstart`
- 查看文件被占用情况  
`$ fuser -uv [file]`