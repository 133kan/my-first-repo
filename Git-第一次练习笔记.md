# Git / GitHub 第一次实践笔记

> 记录从「本地建仓」到「推送到 GitHub」的完整流程，以及过程中踩坑与解决记录。

## 一、环境信息

| 项目 | 信息 |
|------|------|
| 操作系统 | Windows |
| Git 版本 | 2.55.0 |
| GitHub 账号 | 133kan |
| 仓库地址 | https://github.com/133kan/my-first-repo |
| 传输协议 | HTTPS |

## 二、完整操作流程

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

## 三、踩坑记录（Windows 证书问题）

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

## 四、核心概念总结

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

## 五、日常速查（Cheat Sheet）

```bash
# 状态与历史
git status              # 查看当前状态（最常用）
git log --oneline       # 查看提交历史（精简版）
git diff                # 查看未暂存的改动内容
git remote -v           # 查看远程仓库配置

# 日常三步
git add .
git commit -m "说明"
git push

# 拉取远程更新
git pull
```

---

*记录日期：2027-01-01*
