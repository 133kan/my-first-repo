# Git / GitHub 完整学习笔记

> 按学习顺序整合：基础操作 → 推送到 GitHub → 分支 → 合并冲突，附带踩坑记录与速查表。

## 目录

1. [环境信息](#一环境信息)
2. [基础操作流程](#二基础操作流程)
3. [分支与合并](#三分支与合并)
4. [合并冲突](#四合并冲突)
5. [核心概念总结](#五核心概念总结)
6. [踩坑记录](#六踩坑记录)
7. [日常速查](#七日常速查)

---

## 一、环境信息

| 项目 | 信息 |
|------|------|
| 操作系统 | Windows |
| Git 版本 | 2.55.0 |
| GitHub 账号 | 133kan |
| 仓库地址 | https://github.com/133kan/my-first-repo |
| 传输协议 | HTTPS |

## 二、基础操作流程

### 1. 配置身份（只需一次）

```bash
git config --global user.name "lql"
git config --global user.email "212064613@qq.com"
```

说明：`--global` 表示全局生效，今后所有项目自动使用。用户名和邮箱会记录在每次提交里。

### 2. 初始化仓库

```bash
git init
```

说明：在当前目录创建 `.git` 文件夹，开始版本控制。

### 3. 将默认分支改为 main

```bash
git branch -m main
git config --global init.defaultBranch main   # 设为主分支默认名，以后新建仓库自动用 main
```

说明：新版 Git 默认分支名是 `master`，业界通用 `main`，与 GitHub 默认保持一致。

### 4. 暂存文件

```bash
git add README.md
```

说明：把文件从「工作区」放入「暂存区」。

### 5. 提交

```bash
git commit -m "第一次提交：初始化仓库并添加 README"
```

说明：从「暂存区」生成一个「存档点」（快照）。

### 6. 关联远程仓库

```bash
git remote add origin https://github.com/133kan/my-first-repo.git
```

说明：给远程仓库起个别名 `origin`（约定俗成）。

### 7. 首次推送

```bash
git push -u origin main
```

说明：`-u` 建立本地 `main` 与远程 `main` 的跟踪关系，之后只需 `git push`。

### 8. 日常修改循环

```bash
git add .               # 暂存所有修改
git commit -m "说明"    # 提交
git push                # 推送（已跟踪，无需再指定远程）
```

## 三、分支与合并

### 1. 分支工作流

```bash
git branch feature-login     # 创建分支
git switch feature-login      # 切换到该分支（或 git switch -c 一次完成创建+切换）
# ... 在分支上开发并提交 ...
git switch main               # 切回主分支
git merge feature-login       # 合并分支
git branch -d feature-login   # 删除已合并的分支
```

### 2. 新旧命令对照

| 新命令（推荐） | 旧命令（等价） |
|---------------|---------------|
| `git switch xxx` | `git checkout xxx` |
| `git switch -c xxx`（创建并切换） | `git checkout -b xxx` |
| `git branch -d xxx` | `git branch -d xxx`（相同） |

## 四、合并冲突

### 1. 冲突是怎么产生的

当两个分支**同时修改同一个文件的同一处内容**，Git 无法自动判断保留哪一边，就会产生冲突，停下来让你手动解决。

**触发条件**：两个分支从同一提交分叉后，各自都产生了新提交（与 `Fast-forward` 快进合并相反）。

```
        main 分支 ────→ 把标题改成「A」──┐
                                         ├──→ 合并 → 冲突！
feature 分支 ────→ 把标题改成「B」──┘
```

### 2. 冲突标记的结构

冲突发生后，Git 会在文件中插入三组标记：

```
<<<<<<< HEAD                    ← 冲突区开始，HEAD 指「当前所在分支」的内容
【main 分支版本】这是主分支修改的说明文字。
=======                          ← 分隔线，上面是当前分支，下面是对方分支
【feature 分支版本】这是修复分支修改的说明文字。
>>>>>>> feature-fix             ← 冲突区结束，标注了「对方分支」的名字
```

**解决冲突的本质**：删掉这些标记，留下你决定保留的内容。

### 3. 完整解决流程（本次实操）

**制造冲突**——在 `main` 上修改同一行并提交：

```bash
git switch main
# 编辑 login.md 某一行 → 改成【main 分支版本】
git add login.md
git commit -m "main 分支修改 login.md 的说明行"
```

从分叉点创建另一分支，改同一行成不同内容：

```bash
git switch -c feature-fix HEAD~1   # 从 main 上一个提交（分叉点）建分支
# 编辑 login.md 同一行 → 改成【feature 分支版本】
git add login.md
git commit -m "feature 分支修改 login.md 的同一行"
```

**触发冲突**：

```bash
git switch main
git merge feature-fix
```

输出关键信息：

```
Auto-merging login.md
CONFLICT (content): Merge conflict in login.md
Automatic merge failed; fix conflicts and then commit the result.
```

**手动解决**——删除冲突标记，替换为自己决定的内容：

```
【已解决冲突】综合 main 与 feature 两个分支的修改，最终保留这句说明。
```

**提交并完成合并**：

```bash
git add login.md
git commit -m "解决 login.md 的合并冲突"
git branch -d feature-fix   # 删除已完成使命的分支
git push
```

## 五、核心概念总结

### 1. 三层结构

```
工作区（working）→ 暂存区（staging）→ 仓库（repository）
   修改文件            git add              git commit
```

- **工作区**：你正在编辑的文件。
- **暂存区**：准备提交的修改集合。
- **仓库**：已经固化的提交历史。

### 2. 两步提交

`add`（进暂存区）→ `commit`（生成存档），缺一不可。`git status` 会明确提示当前处于哪一步。

### 3. 提交 vs 推送

- **提交（commit）**：记录在**本地**，别人看不到。
- **推送（push）**：上传到**云端**（GitHub），之后才共享出去。

### 4. 分支跟踪

`git push -u origin main` 建立跟踪后，本地与远程分支关联，日常只需 `git push` / `git pull`。

### 5. Fast-forward vs 合并提交（对比）

| | Fast-forward | 合并提交 |
|---|---|---|
| 触发条件 | 目标分支没有新提交 | 两边都有新提交 |
| 历史形态 | 一条直线 | 分叉 + 汇合节点 |
| 有无冲突 | 无 | 可能冲突 |

本次冲突产生的分支图：

```
*   4e27011 解决合并冲突（合并提交）
|\
| * 4fa9508  feature 分支的修改
* | 96a085d  main 分支的修改
|/
* 7dba6ee  （共同起点）
```

### 6. 解决冲突的三种选择

| 选择 | 做法 |
|------|------|
| 只保留当前分支（HEAD） | 删掉对方的内容和标记 |
| 只保留对方分支 | 删掉当前分支的内容和标记 |
| 手动合并 | 综合两边，写成新内容 |

## 六、踩坑记录

### Windows 证书问题

推送时连续遇到 3 个 HTTPS 证书相关报错，最终解决方式如下：

| 序号 | 报错 | 尝试的办法 | 结果 |
|------|------|-----------|------|
| ① | `CRYPT_E_NO_REVOCATION_CHECK` 证书吊销检查失败 | `http.schannelCheckRevoke false` | 未解决 |
| ② | `unable to get local issuer certificate` | 切换 `http.sslBackend openssl` | 未解决，报错变化 |
| ③ | 最终解决 | 显式配置 CA 证书路径 + 切回 schannel | ✅ 成功 |

最终生效的配置：

```bash
git config --global http.sslcainfo "D:/Program Files/WorkBuddy/versions/5.14.2/resources/vendor/PortableGit/mingw64/etc/ssl/certs/ca-bundle.crt"
git config --global http.sslbackend schannel
git config --global http.schannelCheckRevoke false
```

**核心原因**：WorkBuddy 内置的 PortableGit 未正确关联到 CA 证书文件，显式指定 `http.sslcainfo` 路径后即可。

## 七、日常速查（Cheat Sheet）

```bash
# 状态与历史
git status              # 查看当前状态（最常用）
git log --oneline       # 查看提交历史（精简版）
git log --graph --all   # 查看分支图（分叉与合并结构）
git diff                # 查看未暂存的改动内容
git remote -v           # 查看远程仓库配置

# 日常三步
git add .
git commit -m "说明"
git push

# 分支操作
git branch              # 列出分支
git switch xxx          # 切换分支
git switch -c xxx       # 创建并切换分支
git merge xxx           # 合并分支
git branch -d xxx       # 删除已合并分支

# 拉取远程更新
git pull
```

## 关键提醒

1. **冲突是正常的，不是错误**。Git 无法替你决定取舍，停下来是它的「安全机制」。
2. **解决冲突前先 `git status`**，确认是哪个文件冲突了。
3. **解决后必须 `git add` 再 `commit`**，冲突合并才算完成。
4. **不要在有冲突未解决时切换分支或做其他操作**，先把当前冲突解决干净。

---

*整合日期：2027-01-01*
