# 基本操作

```bash
pwd # 显示当前目录
cd # 切换工作目录
ls  -l #列表形式显示，可以查看属性
		-1 # 以列表形式显示，但不展示属性
		-a #显示隐藏目录
mv # 移动文件路径或重命名
```

**进程管理**

```bash
crtl + z # 挂起当前工作到后台
bg # 挂起进程并在后台继续执行, 对于指定进程使用 bg %任务编号
jobs # 查看当前终端下所有被挂起或在后台运行的任务及其编号
fg # 将挂起的进程重新调回前台继续运行，对于指定进程使用 fg %任务编号
kill -[信号] PID
		15（默认）：SIGTERM（优雅终止），通知进程自行清理并退出。
		9：SIGKILL（强制终止），立即终止进程，不给予清理机会。
```



### grep

 Linux 和 Unix 系统中一个强大的文本搜索工具，英文全称是Globally search with Regular Expressions and Print，用于根据给定的正则表达式搜索文本，并将匹配的行打印出来。

基本语法：

```shell
grep [选项] 模式 [文件...]
```

```shell
# 常用的选项有
-E  # 启用正则扩展
-i  # 匹配时无视字母大小写区别
-c  # 输出匹配结果的计数
-n	# 显示行号
-v  # 反向匹配，仅显示不匹配模式的结果
-w  # 仅匹配整个单词，被匹配的文本前后必须不能有“单词字符”
```

示例：

```shell
grep hello file.txt
grep -E '[0-9]$' app.log
```

常搭配管道使用：

```shell
echo "hello world" | grep -c world  # 在标准输入中查找字符串 "world"，并只打印匹配的行数
history | grep brew  # 查找过去与brew相关的命令
```



### glob

Glob是一种**文件路径匹配模式**，用于匹配符合特定规则的文件或目录。它的名字来源于 "global"（全局）的缩写。其使用特殊的通配符来批量匹配文件名，类似于正则表达式，但更简单、更直观，专门用于文件系统路径。

在以下场景会经常用到glob：

- Node.js 文件操作

- Webpack， Vite， Rollup等构建工具配置

- ESLint/Prettier 配置

- Git 的 `.gitignore`

- 测试框架（Jest， Mocha）



# 网络诊断工具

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



# SCP传输文件

```bash
# SCP传输

#上传文件夹
scp -r directory_name z1234567@cse.unsw.edu.au:~/Documents/
#-r rerusion
# a 文件夹名 
# : 当前主机向后查找

#上传文件
scp filename.txt z1234567@cse.unsw.edu.au:~/Documents/
#不再需要-r
#例如：scp Q3b_fibonacci.c z5436829@cse.unsw.edu.au:~/COMP9024/Week3/

#下载文件夹
scp -r z1234567@cse.unsw.edu.au:~/Documents/directory_name ./

#下载文件
scp z1234567@cse.unsw.edu.au:~/Documents/filename.txt ./
#例如： ➜   scp z5436829@cse.unsw.edu.au:~/cs6991.assign01_rslogo.mrk ./ 
	#下载根目录下的文件
```

