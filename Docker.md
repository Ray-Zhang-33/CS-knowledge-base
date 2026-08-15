## Docker是什么

*一个开源的应用容器引擎，基于 Go 语言并遵从 Apache2.0 协议开源。*

*Docker 可以让开发者打包他们的应用以及依赖包到一个轻量级、可移植的容器中，然后发布到任何流行的 Linux 机器上，也可以实现虚拟化。*

核心优势：

- **跨平台一致性**：解决"在我机器上能跑"的问题，确保开发、测试、生产环境一致。
- **资源高效**：容器直接共享主机内核，无需虚拟化整个操作系统，节省内存和 CPU。
- **快速部署**：秒级启动容器，支持自动化扩缩容。
- **隔离性**：每个容器拥有独立的文件系统、网络和进程空间。

## 基本概念

### Container（容器）

- 容器是镜像的**运行实例**
- 它在镜像的只读层之上添加一个**可写层**（称为“容器层”），所有运行时修改（如写入日志、临时文件）都保存在这一层。
- 容器是一个隔离的进程，基于镜像的文件系统，并受限于 Linux 命名空间（Namespace）和控制组（CGroup）的隔离机制。

### Image（镜像）

- 一个只读的模版
- 它由多层（layers）文件系统叠加组成（每一层对应 Dockerfile 中的一条指令，如 **`COPY`**、**`RUN`**）。
- 这些层是只读的，通过联合文件系统（如 OverlayFS）合并为一个统一的文件系统视图。
- 镜像本身是静态的、不可修改的。

### Volumes（数据卷）

一种用于持久化存储数据的机制，它允许容器与宿主机或其他容器之间共享和保存数据，即使容器被删除，Volume 中的数据仍然可以保留。

## 配置文件

### Dockerfile文件

- 一个 Dockerfile 通常会生成
    - 一个 Docker 镜像（image）
    - 多个镜像，但是最终仅输出最后一阶段的镜像
    - 多个镜像，保存多个阶段的镜像

前端dockerfile示例

```docker
# Dockerfile for React frontend
FROM node:14  # 使用Node.js 14作为基础镜像

WORKDIR /app  # 设置工作目录为/app
COPY package*.json ./  # 复制package.json和package-lock.json到工作目录
RUN npm install  # 构建镜像时运行的命令 - 安装项目依赖
COPY . .  # 将当前目录所有文件复制到工作目录

EXPOSE 3000  # 暴露端口3000
CMD ["npm", "start"]  # 容器启动时运行的命令 - 运行npm start命令启动应用
```

其中：

- **`RUN`**
    - **仅在构建镜像时执行**（**`docker build`** 阶段）。
    - 用于在镜像中安装软件、创建目录、编译代码等**准备环境**的操作。
    - 每一条 **`RUN`** 都会生成一个新的镜像层。
- **`CMD`**
    - **在容器启动时执行**（**`docker run`** 阶段）。
    - 定义容器启动后的默认命令或参数，可被 **`docker run`** 后的命令覆盖。
    - 一个 Dockerfile 只能有一个有效的 **`CMD`**（若多次定义，仅最后一条生效）。
- **`ENTRYPOINT`**
    - 类似 **`CMD`**，但不会被 **`docker run`** 的参数直接覆盖（可通过 **`-entrypoint`** 修改）。
    - 通常与 **`CMD`** 结合使用，**`CMD`** 作为 **`ENTRYPOINT`** 的默认参数。

### Docker-compose.yml文件

示例和解释：

```bash
version: '3.8'
services:
  redis:
    image: "redis:alpine"
    ports:
      - "6379:6379"

  app:
    build: ./backend  # 根据此文件夹内的dockerfile构建镜像
    ports:
      - "5555:5000" # mapping the external port 5555 to container's internal port 5000
    environment:
      - REDIS_HOST=redis  # 环境变量
    depends_on:  # 同时定义了启动顺序，redis先于此容器启动
      - redis

  frontend:
    build: ./frontend  # Build the image based on the Dockerfile in this folder.
    ports:
      - "3901:3000"  # mapping the external port 3901 to container's internal port 3000
    environment:
      - REACT_APP_BACKEND_URL=http://app:5555  # this defines the URL the frontend makes requests to
    depends_on:
      - app  # this depends on the backend container (which we called app at the top of this file)
```

## 常用指令

### docker Run

用于启动一个交互式容器，或者运行一个服务

```c
docker run -t -i -p 3000:3000 3900_primer_ex1
```

参数解析：

1. **`t`**（**`-tty`**）
   
    分配一个伪终端（pseudo-TTY），允许用户与容器内的终端交互（通常与 **`-i`** 一起使用）。
    
2. **`i`**（**`-interactive`**）
   
    保持标准输入（**`stdin`**）打开，即使没有附加到终端。结合 **`-t`** 时，可以实现交互式操作（如输入命令）。
    
3. **`p 3000:3000`**（**`-publish`**）
   
    设置端口映射，格式为 **`主机端口:容器端口`**。
    
    - 这里将主机的 **`3000`** 端口映射到容器的 **`3000`** 端口，使得外部可以通过主机的 **`3000`** 端口访问容器内服务。
4. **`3900_primer_ex1`**
   
    指定要运行的镜像名称。Docker 会从本地查找该镜像，若不存在则尝试从远程仓库（如 Docker Hub）拉取。
    

### **docker compose up**

是一个复合命令，同时完成构建镜像（如果需构建）和启动容器，但具体行为取决于 **`docker-compose.yml`** 的配置。

部分常见参数：

| **`-d`** | 后台运行（ detached 模式） |
| --- | --- |
| **`--build`** | 强制重新构建镜像（即使镜像已存在） |
| **`--no-build`** | 禁止构建，仅使用现有镜像 |
| **`--force-recreate`** | 强制重新创建容器 |