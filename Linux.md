## 网络诊断工具

### nslookup

名称服务器查询（Name Server Lookup）：用于**查询DNS（域名系统）记录**的命令。它绕过本地hosts文件和操作系统缓存（与 `ping` 或浏览器不同），直接与DNS服务器通信，因此常用于**排查DNS问题**

- **正向DNS查询**
  将域名转换为IP地址。
  例如：`nslookup example.com` → 返回 `93.184.216.34`
- **反向DNS查询**
  将IP地址转换为主机名（如果存在PTR记录）。
  例如：`nslookup 8.8.8.8` → 可能返回 `dns.google`
- **查询特定类型的DNS记录**，如：
  - MX（邮件交换服务器）： `nslookup -type=mx google.com`
  - CNAME（别名记录）
  - TXT（文本记录，常用于SPF、DKIM等）
  - NS（域名服务器）
  - SOA（起始授权记录）



### dig

Domain Information Groper

在较新的系统中，`nslookup` 被认为是“老旧”工具，`dig`是比 `nslookup` 更强大、更灵活的 **DNS 查询工具**，由 BIND（Berkeley Internet Name Domain）项目提供，输出结构清晰、信息丰富，支持调试 DNS 问题、验证记录、追踪解析路径等高级功能。

语法

```dig [@dns服务器] 域名 [记录类型] [选项]```

返回的信息字段：

- QUESTION SECTION（查询内容）
- ANSWER SECTION（答案）
- AUTHORITY SECTION（权威服务器）
- ADDITIONAL SECTION（附加信息，如 IP 地址）



### traceroute

网络诊断工具，用于显示数据包从源主机到目标主机所经过的路由路径。

发送数据包并设定TTL为1，然后逐步递增TTL值，来让沿途的路由器依次返回ICMP超时消息，从而让每一跳的路由器暴露自己的IP地址。



### ping

用于测试主机与目标主机之间的连通性。基于ICMP 协议工作,通过发送 Echo Request（回显请求）数据包并等待 Echo Reply（回显应答）来判断网络是否通畅。
