# Git是什么

*Git 是一个开源的分布式版本控制系统*

- 分布式储存：每个开发者拥有完整仓库和提交记录，可以离线工作，无需中央服务器。只有在需要与他人共享代码时，才需要进行推送、拉取、合并
- 版本控制：以详尽且系统的方式追踪我们代码随时间发生的变化（就像航海日志和/或时光机一样）
- 并发编程：有效地让多人能够同时处理相同的文件或一系列文件，并将更改无缝整合在一起（就像谷歌文档但用于代码）

# 基本概念

- **工作区（Working Directory）**：在电脑里看到的目录，在此进行文件的创建、修改和删除操作
- **暂存区（stage/index）**：暂存区是一个临时存储区域，它包含了即将被提交到版本库中的文件快照。一般存放在 .git 目录下的 index 文件（.git/index）中，有时也叫作索引（index）
- **版本库（Repository/Repo）**：版本库包含项目的所有版本历史记录。每次提交都会在版本库中创建一个新的快照，这些快照是不可变的，确保了项目的完整历史记录。工作区中显示为隐藏目录 .git，是Git 的版本库。
- **提交（Commit）**： **提交是 Git 的核心单元**，它记录了代码库在某个时间点的完整快照。
  - `HEAD` 是一个特殊指针，指向当前所在的分支
  - 快照而非差异：提交存储的是文件的完整状态，而不仅仅是与前一个版本的差异
  - 唯一标识：每个提交都有一个唯一的 SHA-1 哈希值（如 `a1b2c3d...`）
  - 包含元数据：提交者、提交时间、提交消息、父提交指针
  - 不可变：一旦创建就不能修改（可以创建新的提交来修正）
  
- **分支（Branches）**：分支是一个指向特定提交的指针，代表一个独立的发展线
  - 轻量级：分支只是一个指向提交的指针（40字节的文本文件）
  - 可移动：分支指针随着新提交的加入而向前移动
  - 每个分支都有自己的提交历史

- **标签（Tags）**：给特定的提交打上标记，通常用于版本发布
  - 也是指向提交的指针，但通常是静态的不移动
  - tags不会自动推送本地标签到远程仓库，需要手动执行专门的推送命令

# 底层结构

Git底层共包含**4 种核心基本对象**：Blob（Binary Large Object）、Tree、Commit、Tag

- Commit
  - 引用Tree对象：表示项目根目录在本次提交时的状态
  - 指向父提交：一个或多个，用于形成提交历史
- Tree
  - 模拟文件系统的目录结构，记录目录中包含的文件和子目录
  - 记录：文件权限模式、对象类型（blob或tree)、对象哈希值、文件名及目录名
  - Tree可以嵌套（指向其他Tree），形成目录层次
- blob
  - 每个文件的**内容**被压缩后存储为一个 Blob对象
  - Blob 的名称由文件内容通过SHA-1算法生成（现已支持SHA-256）
  - 每个对象（包括Blob）以哈希值的前两位作为子目录名，后38位作为文件名，存储在`.git/objects/`中

![Git_repository_overview](./Assets/Git_assets/Git_repository_overview.png)

# 分支结构

<img src="./Assets/Git_assets/Git_branch.png" alt="Git_branch" style="zoom: 50%;" />

commit包含一个指向父提交的指针（除了第一个commit），分支指针指向特定commit，Head指向当前的分支



# 基本工作流

```shell
# 基本工作流
git init                # 初始化仓库
git clone <url>         # 克隆远程仓库

# 状态与更改
git status              # 查看状态
git diff                # 查看未暂存的更改
git diff --staged       # 查看已暂存的更改

# 提交流程
git add <file>          # 暂存文件
git commit -m "消息"     # 提交更改
git commit              # 在终端默认文本编辑器中写详细说明
git log                 # 查看提交历史

# 分支管理
git branch              # 列出分支
git branch <name>       # 创建分支
git branch -m <新分支名>  # 重命名分支
git switch <branch>     # 切换分支
git branch -d <分支名>   # 删除分支
git merge <branch>      # 合并分支

# 远程操作
git remote -v           # 查看远程仓库
git remote add <url>    # 连接到远程仓库
git push                # 推送到远程
git pull                # 从远程拉取
```



# 远程推送/拉取

## 推送

`git push`完整格式是

```shell
git push <远程仓库名> <本地分支名>:<远程分支名>
```

但一般远程和本地分支名是一致的，此时远程分支名可省略

```shell
git push <远程仓库名> <本地分支名>
git push origin main # 示例
```

更推荐的方式是，在第一次推送时使用-u参数（`--set-upstream` 的简写），为当前本地分支与远程分支建立上游关联（upstream tracking）。简单说，就是告诉 Git：“这个本地分支默认对应某个远程仓库的某个分支，后续的推送、拉取操作可以直接关联这个对应关系，不用再手动指定”。

```shell
# 第一次推送（建立关联）
# 格式：git push -u 远程仓库名 本地分支名:远程分支名（本地与远程分支名相同时可省略冒号及后面部分）
git push -u origin main

# 后续推送
git push
```



## 拉取

`git pull` 默认会做`git fetch`和`git merge`

`git fetch`将远程仓库的最新提交、分支等数据下载到本地仓库，**不会**改变你正在工作的代码。



# 分支管理

`git merge`默认的行为是：优先**快进合并**，无法快进（分叉点后各有新的提交）则创建合并提交

## 三方合并

使用`git merge`合并一个分支到另一个分支（一般是feature到main），将两个分支的历史合并在一起，创建一个新的“合并提交”。采用的模式叫做**三方合并（three-way merge）** 

```      text
A---B---C---D  (main)     <-HEAD
     \     
      E---F   (feature)

merge 后：

A---B---C---D---M
     \         /
      E-------F
```

三方合并中的“三方”是：

1. **共同祖先提交（merge base）**：两个分支最后一次分叉的那个提交 -- 上图中是B
2. **当前分支（HEAD）** -- 上图中是D
3. **要合并进来的分支**  -- 上图中是F

对每一个文件，Git 会做如下比较：

- 对比「共同祖先」→「当前分支」的改动
- 对比「共同祖先」→「目标分支」的改动
- 尝试把两边的改动**自动合并**

合并结果分三种情况：

1. **只一边改动**

   → 直接采用改动

2. **两边改动但不冲突（改的是不同地方）**

   → 自动合并

3. **两边改动同一部分内容**

   → 产生冲突，标记冲突区域，需人工解决

## 快进合并

 Git 在特定条件下执行的一种特殊合并方式。当源分支的最新提交和当前分支没有分叉，可以直接执行快进合并

```text
初始状态：
main:    A---B
              \
feature:        C---D

执行 git checkout main
执行 git merge feature

结果（快进）：
main:    A---B---C---D
                    ↑
                 feature
```

如果产生了分叉就不可以

```text
初始状态：
main:    A---B---E
              \
feature:       C---D
```

在执行完快进合并后，不会产生合并提交，feature分支提交会直接“缝合”在主分支后，主分支提交记录显示为一串线性提交。分支历史会消失：不再记录何时建立feature，何时合并feature，哪些是属于feature的提交...



**merge的三种模式**

- `--ff`（默认模式）
  
  ```bash
  git merge --ff feature
  ```
  - 行为：如果可以快进就快进，否则创建合并提交
  
  - 这是不加参数的默认行为，所以通常不需要显式指定
  
- `--ff-only`（只允许快进）
  ```bash
  git merge --ff-only feature
  ```
  - 行为：如果可以快进就快进，否则拒绝合并
  - 用途：确保不会意外创建合并提交

- `--no-ff`（禁止快进）
	```bash
  git merge --no-ff feature
  ```
  - 行为：总是创建新的合并提交，即使可以快进
  
  - 用途：保留分支历史信息

## 变基

**rebase** 是一种**改变提交历史结构**的合并方式，常见于把一个分支的提交“挪到”另一个分支的最新提交之后

- 变基后进行合并，不会产生合并提交。历史呈现为一条直线，不保留分叉历史
- 常用于出现分叉下的合并

```text
A---B---C---D  master
     \
      E---F---G  feature (要变基的分支)
git rebase master 后：

A---B---C---D---E'---F'---G'  master/feature
```



# 常用指令

## 取消更改

**撤销工作区中的更改**

恢复工作区中的文件的变化

```shell
git restore [file]
```



**移除暂存区中的更改**

取消git add的内容，但是保留工作区的更改

```shell
git restore --staged [file]

# 旧语法，更推荐上面的新语法
git reset HEAD [file]
```



**撤销本地仓库中的提交**

```shell
# 撤销最新提交，但保留更改在暂存区
git reset --soft HEAD~1

# 撤销最新提交，保留更改在工作区（未暂存）
git reset HEAD~1            # 等同于 --mixed（默认）

# 彻底删除最新提交（危险！丢失更改）
git reset --hard HEAD~1

# 安全撤销：创建新的"撤销提交"
git revert HEAD
```



## 显式重命名文件

由于mac os和windows系统不区分文件名称的字母大小写，git默认也不区分。

导致重命名文件时，如果只修改了字母的大小写会出现git记录没识别到，本地文件名冲突的问题

所以在git仓库下的文件命名，建议使用这个命令，显式地通过git重命名文件

```shell
git mv filename1 filename2
```



## 临时隐藏更改和清理工作区

在项目进行了一些工作后，想要切换到另一个分支又不想为做了一半的工作创建一次提交，可以使用隐藏（储藏）功能

`git stash`会处理工作目录的脏的状态，即**跟踪文件**的修改与暂存的改动。

- 将未提交的修改推入一个栈中，工作目录已追踪文件的修改恢复到上一个提交状态
- 后续可随时重新应用更改（即使不同分支）

**基本工作流**

```shell
# 隐藏更改
git stash
git stash push            # 与git stash基本一样
# 参数
 	# --include-untracked 或 -u     包含未跟踪的文件
	# --all 或 -a                   包含被忽略的文件

# 展示目前已储藏的内容
git stash list

# 示例
$ git stash list
stash@{0}: WIP on master: 049d078 added the index file
stash@{1}: WIP on master: c264051 Revert "added file_size"
stash@{2}: WIP on master: 21d80a5 added number to log

# 应用储存的更改
git stash apply

# 参数
	# -- index                       储存前位于暂存区的文件会回到暂存区
# 示例
$ git stash apply stash@{2}

# 移出储存的内容
git stash drop
# 弹出最近的一次存入并删除（遵循栈结构LIFO）
git stash pop
```



**跨分支储存**

这是一个非常有趣有用的功能，**stash 的内容是独立于分支的**，可以在任何分支上应用之前保存的 stash

可以快速将一个分支的更改应用到另一个分支



**清理工作目录**

对于不想隐藏，而是移除的文件，可以使用`git clean`命令

比如说为了移除由合并或外部工具生成的东西， 或是为了运行一个干净的构建而移除之前构建的残留

它会从**从工作目录中移除未被追踪的文件**

**谨慎使用**，被清理的文件可能无法恢复

```shell
git clean
	-f, --force         # 强制清理，
	                    # 在现代 Git 版本中默认开启clean.requireForce = true， 所以此选项必须显式加上才执行clean
  -d                  # 同时移除空子目录
  -n, --dry-run       # 预览将要移除的内容
  -x                  # 包含被忽略的文件
  -i, --interactive   # 交互模式
```

推荐先使用`-n`进行dryrun，再执行命令



- To-do:
  - tag
