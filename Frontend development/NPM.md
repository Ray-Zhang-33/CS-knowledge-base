# NPM

一个随Nodejs一同安装的包管理器

与yarn相比，两者多数特性相似。yarn是facebook, google等公司开发的用于解决npm运行速度缓慢、下载依赖不一致和不能自动管理包版本等问题的包管理工具。不过目前两者性能和特性已十分接近。yarn对于互不依赖的包可以多线程下载

# 文件结构

文件中的很多内容是用于发布package而存在的，见下面的**`npm init` 。**

其中`"private": true,` 可防止packge被意外上传的npm网站

# 版本控制

`"version": "0.1.0"`

上例中的版本分为3部分：MAJOR.MINOR.PATCH

- **主版本号（MAJOR）** 的变更意味着对 API 进行了**不兼容**的修改。
- **次版本号（MINOR）** 的变更意味着以**向后兼容**的方式新增了功能。
- **修订号（PATCH）** 的变更意味着进行了**向后兼容**的问题修复。

以下几个符号代表对于版本的要求：

- `>1.2.3`：任何版本高于 1.2.3 的包，包括主版本号的升级。	
- `^1.2.3`：**锁定主版本号**（Major Version），允许次版本（Minor）和修订号（Patch）升级。(可使用主版本1中的最新版)
- `~1.2.3`：**锁定主版本号和次版本号**，只允许修订号（Patch）升级。（可使用次版本1.2中的最新版）

# npm init

会创建一个npm项目，在询问一系列问题后创建配置文件package.json。

```json
{
  "name": "example",
  "version": "1.0.0",
  "description": "",
  "type": "module",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}
```

使用`npm install`命令下载需要的包，npm会自动将其添加到package.json的依赖中去

```json
{
  "name": "example",
  "version": "1.0.0",
  "description": "",
  "type": "module",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
  "dependencies": {
	  "date-fns": "^2.29.3",
	  "other-apis": "^1.1.1",
	  ...
  }
}
```

# 文件结构

当运行了`npm init`，`npm install <package>`等命令后，文件夹内包如下文件

```bash
➜   ls
node_modules      package-lock.json   package.json
```

- **package.json**
    - **项目配置文件**，定义了项目的元信息（在init时回答的一些信息）和依赖的**版本范围**
    - 由用户和npm生成
    - 类似于菜谱，配方
    - 其变化须被提交到git
- **package-lock.json**
    - 储存依赖的版本信息，以保证每个使用项目的用户得到正确的版本
    - 记录当前项目安装的**确切版本树，**即每一个安装的包（**包括子依赖**）
    - 由npm自动生成
    - 其变化须被提交到git
- **node_modules/**
    - 本地存放包文件的文件夹，体积很大，上传时无需打包到项目中
    - 不要提交到git，需要添加到.gitignore

当其他用户clone项目文件时，只需要运行npm install就会自动根据package.json、package-lock.json下载需要的package

npm的结构和（package-lock.json  、package.json）这两个文件**保证了项目的环境是可以一键再配置**的

# 依赖的种类

- dependencies：项目运行时需要的依赖
- devDependencies：项目开发时需要的依赖
- peerDependencies：使用一个包时必须的另一个包，比如react和react-dom
- optionalDependencies：可选包。安装失败，并不会触发npm install失败

# 自定义脚本

```json
"scripts": {
	"test": "echo \"Error: no test specified\" && exit 1",
	"hayden": "echo 'Hi Hayden!'"
};
```

可以在package.json中自定义脚本并使用`npm run`运行

```bash
npm run hayden
```

其中key是npm命令参数，value是shell脚本



# PNPM

pnpm 也是 Node.js 的包管理工具，用于安装、管理项目依赖。但在**依赖安装方式、磁盘占用、性能和依赖隔离机制**上和npm有明显区别。从 Node 生态发展角度看，可以看作一个演化路线，本质上是在修复 node_modules 的历史设计缺陷。

```
npm (最早)
   ↓
yarn (解决npm慢的问题)
   ↓
pnpm (解决node_modules设计问题)
```

与npm总体对比：

| 维度         | npm        | pnpm     |
| ------------ | ---------- | -------- |
| 依赖存储     | 每项目一份 | 全局共享 |
| node_modules | 扁平结构   | 严格依赖 |
| 磁盘占用     | 较大       | 非常小   |
| 安装速度     | 一般       | 更快     |
| 幽灵依赖     | 可能存在   | 避免     |
| Monorepo     | 一般       | 很好     |

常见命令对比：

| 功能     | npm                 | pnpm              |
| -------- | ------------------- | ----------------- |
| 安装依赖 | npm install         | pnpm install      |
| 安装包   | npm install react   | pnpm add react    |
| 删除包   | npm uninstall react | pnpm remove react |
| 全局安装 | npm i -g            | pnpm add -g       |



## 与NPM的不同

### NPM

- 每个项目独立存储依赖，所以如果多个项目使用同一个依赖会重复下载，磁盘占用大
- 依赖树扁平，会出现“幽灵依赖”的问题
- 安装速度比较慢
- 对Monorepo（多包仓库）支持较弱



### PNPM

- 依赖只会在磁盘中保存一份，所有项目共享依赖。项目中的 node_modules 只是 硬链接（hard link）或符号链接（symlink）。
- 依赖关系严格，项目只能访问package.json 中声明的依赖，避免幽灵依赖的问题
- 安装速度更快
- 对 monorepo支持更好
