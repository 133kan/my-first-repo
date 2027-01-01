# Git 合并冲突实践笔记

> 记录「两个分支修改同一处 → 触发冲突 → 手动解决」的完整过程与核心概念。

## 一、冲突是怎么产生的

当两个分支**同时修改同一个文件的同一处内容**，Git 无法自动判断保留哪一边，就会产生冲突，停下来让你手动解决。

**触发条件**：两个分支从同一提交分叉后，各自都产生了新提交（与 `Fast-forward` 快进合并相反）。

```
        main 分支 ────→ 把标题改成「A」──┐
                                         ├──→ 合并 → 冲突！
feature 分支 ────→ 把标题改成「B」──┘
```

## 二、冲突标记的结构

冲突发生后，Git 会在文件中插入三组标记：

```
<<<<<<< HEAD                    ← 冲突区开始，HEAD 指「当前所在分支」的内容
【main 分支版本】这是主分支修改的说明文字。
=======                          ← 分隔线，上面是当前分支，下面是对方分支
【feature 分支版本】这是修复分支修改的说明文字。
>>>>>>> feature-fix             ← 冲突区结束，标注了「对方分支」的名字
```

**解决冲突的本质**：删掉这些标记，留下你决定保留的内容。

## 三、完整解决流程（本次实操）

### 1. 制造冲突

在 `main` 上修改 `login.md` 的同一行并提交：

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

### 2. 触发冲突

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

### 3. 手动解决

编辑文件，删除冲突标记，替换为自己决定的内容（本次采用「手动合并两边」的方式）：

```
【已解决冲突】综合 main 与 feature 两个分支的修改，最终保留这句说明。
```

### 4. 提交并完成合并

```bash
git add login.md
git commit -m "解决 login.md 的合并冲突"
git branch -d feature-fix   # 删除已完成使命的分支
git push
```

## 四、核心概念

### 1. 解决冲突的三种选择

| 选择 | 做法 |
|------|------|
| 只保留当前分支（HEAD） | 删掉对方的内容和标记 |
| 只保留对方分支 | 删掉当前分支的内容和标记 |
| 手动合并（本次采用） | 综合两边，写成新内容 |

### 2. Fast-forward vs 合并提交

| | Fast-forward | 合并提交（本次） |
|---|---|---|
| 触发条件 | 目标分支没有新提交 | 两边都有新提交 |
| 历史形态 | 一条直线 | 分叉 + 汇合节点 |
| 有无冲突 | 无 | 可能冲突 |

### 3. 关键命令：查看分支图

```bash
git log --oneline --graph --all
```

用图形直观展示分叉与合并结构。

本次产生的分支图：

```
*   4e27011 解决合并冲突（合并提交）
|\
| * 4fa9508  feature 分支的修改
* | 96a085d  main 分支的修改
|/
* 7dba6ee  （共同起点）
```

## 五、关键提醒

1. **冲突是正常的，不是错误**。Git 无法替你决定取舍，停下来是它的「安全机制」。
2. **解决冲突前先 `git status`**，确认是哪个文件冲突了。
3. **解决后必须 `git add` 再 `commit`**，冲突合并才算完成。
4. **不要在有冲突未解决时切换分支或做其他操作**，先把当前冲突解决干净。

---

*记录日期：2027-01-01*
