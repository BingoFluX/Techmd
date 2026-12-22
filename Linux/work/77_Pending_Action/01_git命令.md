# 一、Git 基础语法与常用操作

> 目的：把 Git 从“初始化、提交、推送”到“分支、合并、回退”的常用命令整理成可速查笔记。
> 适用场景：个人笔记仓库、公司项目协作、Linux/Windows 双端同步。
> 最后更新：2026-12-22

---

## 目录

[TOC]

---

## 一、安装与全局配置

### 1.1 查看 Git 版本

```bash
# 查看 Git 版本：能正常输出版本号就说明安装成功
git --version
```

### 1.2 配置提交身份（全局 / 仅当前仓库）

```bash
# 设置全局用户名，后续所有仓库默认使用该名字
git config --global user.name "window"

# 设置全局邮箱，邮箱最好与代码平台注册邮箱一致，方便追踪提交记录
git config --global user.email "1840892765@qq.com"

# 查看全局配置是否生效
git config --global --list
```

> **💡 说明**
> 
> 1. `user.name` / `user.email` 只是提交记录里的作者标识，可以任意填写，但最好保持统一；
> 2. 加上 `--global`：对本机所有仓库生效；不加：只对当前仓库生效；
> 3. 它只标记“这次提交是谁写的”，并不等于 GitHub / Gitee 的登录账号，也不负责账号鉴权。

只对当前仓库配置另一套身份（公司项目和个人项目混用时很方便）：

```bash
# 在当前仓库中覆盖全局配置
git config user.name "company_name"
git config user.email "company_email@example.com"

# 查看当前仓库实际生效的配置
git config --list
```

### 1.3 常用全局配置

```bash
# 新建仓库时默认使用 main 分支，避免继续使用旧的 master
git config --global init.defaultBranch main

# 让 Git 正常显示中文文件名，而不是显示成 \xxx 转义字符
git config --global core.quotepath false

# Windows 推荐：检出时自动转成 CRLF，提交时再转为 LF
git config --global core.autocrlf true

# Linux / macOS 推荐：提交时把 CRLF 转为 LF，检出时不转换
# git config --global core.autocrlf input
```

> **⚠️ 注意**：跨 Linux / Windows 协作时，换行符配置容易造成整份文件“假修改”。长期方案是在仓库根目录增加 `.gitattributes`，统一规定文本文件的换行格式。

---

## 二、创建与克隆仓库

### 2.1 初始化本地仓库

```bash
# 把当前文件夹初始化为 Git 仓库
git init

# 新建仓库时直接指定主分支为 main（较新的 Git 支持）
git init -b main

# 查看仓库当前状态
git status
```

执行 `git init` 后会生成隐藏目录 `.git`，里面保存版本历史、分支、远程地址等核心数据，**不要随意删除**。

### 2.2 克隆远程仓库

```bash
# 标准写法：把远程仓库克隆到当前目录下
git clone <仓库地址>

# 克隆并指定本地目录名
git clone <仓库地址> <本地目录名>

# 只克隆指定分支，并且只拉取最近 1 次提交，适合只需要看代码的场景
git clone -b <分支名> --depth 1 <仓库地址>
```

```bash
# 本地没有 Git 仓库时，可以直接把远程仓库克隆到本地
# clone 得到的目录本身就是完整 Git 仓库，不需要再执行 git init
# clone 还会自动添加名为 origin 的远程仓库
git clone git@github.com:BingoFluX/Techmd.git

cd Techmd

# 查看当前仓库状态和当前分支
git status
```

### 2.3 公司项目推荐入口流程

```bash
# 1. 克隆公司主干代码到本地
git clone git@git.company.com:team/project.git
cd project

# 2. 切换到主干 main，并拉取最新代码
git switch main
git fetch origin
git pull origin main

# 3. 从主干新建个人开发分支，不要直接在 main 上长期修改
git switch -c my_debug

# 旧版 Git 可以使用下面两条等价命令
# git checkout main
# git checkout -b my_debug
```

> **💡 为什么先开个人分支**
> 
> 个人分支中的临时修改、调试注释、未完成代码只有在主动合并后才会进入 `main`。这样既能保留实验过程，也不会影响主干稳定性。

---

## 三、日常工作流

### 3.1 修改后的固定提交顺序

```bash
# 1. 查看哪些文件被修改、哪些文件还没被 Git 跟踪
git status

# 2. 查看尚未暂存的具体改动
git diff

# 3. 把所有修改加入暂存区
git add .

# 只暂存指定文件或目录，适合一次提交不要混入无关改动
# git add file1.c file2.c
# git add src/

# 4. 再次确认即将提交的内容
git status
git diff --staged

# 5. 提交到本地仓库
git commit -m "备注：本次提交标识"

# 6. 推送到远程分支
git push origin
```

### 3.2 `git add` 的写法区别

| 命令             | 作用                 | 使用建议                     |
| -------------- | ------------------ | ------------------------ |
| `git add .`    | 暂存当前目录下的所有新增、修改、删除 | 最常用，但提交前必须看 `git status` |
| `git add <文件>` | 只暂存指定文件            | 推荐，适合一个提交只做一件事           |
| `git add -u`   | 只暂存已跟踪文件的修改和删除     | 不会加入新建文件                 |
| `git add -A`   | 暂存整个仓库的新增、修改、删除    | 仓库范围较大时注意检查              |

### 3.3 提交信息建议

```bash
# 简短提交
git commit -m "修复串口接收丢包问题"

# 一次提交包含多个说明时，可以写多行
git commit -m "完善 Git 命令笔记" -m "补充分支、合并和 SSH 配置说明"
```

常见提交类型：

| 类型         | 含义       | 示例                    |
| ---------- | -------- | --------------------- |
| `feat`     | 新功能      | `feat: 增加 MQTT 重连逻辑`  |
| `fix`      | 修复问题     | `fix: 修复串口接收越界`       |
| `docs`     | 修改文档     | `docs: 补充 Git 常用命令`   |
| `refactor` | 重构，不改变功能 | `refactor: 拆分设备初始化流程` |
| `chore`    | 构建、配置、杂项 | `chore: 更新编译脚本`       |

---

## 四、分支管理

### 4.1 查看分支

```bash
# 查看本地分支，当前分支前面会显示 *
git branch

# 查看本地分支最近一次提交
git branch -v

# 查看本地分支及其上游远程分支
git branch -vv

# 查看远程分支
git branch -r

# 查看本地分支和远程分支
git branch -a
```

### 4.2 切换和创建分支

```bash
# 切换到已有分支 main
git switch main

# 创建并切换到新分支 wb_test
git switch -c wb_test

# 旧版 Git 的等价写法
# git checkout main
# git checkout -b wb_test
```

### 4.3 重命名分支

```bash
# 重命名当前分支
git branch -m <新分支名>

# 重命名指定分支
git branch -m <旧分支名> <新分支名>
```

### 4.4 删除分支

```bash
# 删除已经合并到当前分支的本地分支；当前所在分支不能删除
git branch -d my_debug_note

# 强制删除未合并的本地分支，分支上的提交可能丢失
git branch -D my_debug_note

# 删除远程 origin 上的 wb_best 分支
git push origin --delete wb_best
```

> **⚠️ 注意**
> 
> 1. `git branch -d` 后面必须写分支名，单独执行不会删除任何分支；
> 2. 删除本地分支不会删除远程分支，删除远程分支必须使用 `git push origin --delete`；
> 3. 不确定是否已合并时，先用 `git branch -vv` 和 `git log` 确认，不要直接使用 `-D`。

---

## 五、远程仓库管理

### 5.1 查看和添加远程仓库

```bash
# 查看当前仓库绑定的所有远程仓库及地址
git remote -v

# 添加公司远程仓库，别名为 origin
git remote add origin git@git.company.com:team/project.git

# 添加个人远程仓库，别名为 personal
git remote add personal git@gitee.com:yourname/project.git
```

### 5.2 修改和删除远程仓库

```bash
# 替换 origin 的仓库地址，例如 HTTPS 改成 SSH
git remote set-url origin git@github.com:BingoFluX/Techmd.git

# 重命名远程仓库别名
git remote rename personal gitee

# 删除指定远程仓库关联
git remote remove origin

# 简写写法，与 git remote remove 等价
git remote rm personal
```

> **💡 多远程仓库怎么用**
> 
> `origin` 只是默认别名，不代表必须是 GitHub。公司项目用 `origin`、个人镜像用 `personal` 时，可以明确执行 `git push personal main` 或 `git pull origin main`。

---

## 六、拉取、推送与同步

### 6.1 首次推送本地分支

```bash
# 第一次把本地分支推送到远程，并建立本地分支与远程分支的跟踪关系
git push -u origin wb_test

# 后续该分支可以直接简写为
git push
```

> `-u` 等价于 `--set-upstream`：把本地 `wb_test` 与远程 `origin/wb_test` 关联起来。设置一次后，后续直接执行 `git push` / `git pull` 即可。

### 6.2 `fetch`、`pull` 和 `push` 的区别

| 命令          | 是否修改本地分支 | 作用                   |
| ----------- | -------- | -------------------- |
| `git fetch` | 否        | 只把远程最新提交下载到本地远程跟踪分支  |
| `git pull`  | 是        | 先执行 fetch，再合并到当前本地分支 |
| `git push`  | 否，修改远程   | 把本地已提交内容上传到远程仓库      |

推荐先看清变化，再决定是否合并：

```bash
# 1. 下载远程最新信息，但不动当前工作区
git fetch origin

# 2. 比较本地 main 与远程 origin/main
git diff main origin/main

# 3. 确认没有问题后，再把远程改动合并到当前分支
git merge origin/main
```

> **💡 只同步远程分支信息**
> 
> 只想更新远程分支信息、不改动当前分支时，直接执行 `git fetch origin`；加上 `--prune` 可以顺便清理远程已删除、本地还保留的远程分支引用：`git fetch --prune origin`。

日常同步（当前在 main）：

```bash
git fetch origin
git pull origin main
```

### 6.3 推送失败时的正确处理

```bash
# 错误通常类似：! [rejected] main -> main (non-fast-forward)
# 说明远程分支有你本地没有的提交，不能直接覆盖
git pull --no-rebase origin main

# 解决冲突并完成提交后，再重新推送
git push origin main
```

> **⚠️ 不要习惯性执行 `git push -f`**
> 
> 强制推送会覆盖远程历史，可能让别人已经提交的内容丢失。只有确认是个人分支且必须重写历史时，才考虑 `git push --force-with-lease`。

---

## 七、合并与冲突处理

### 7.1 把功能分支合并到 main

```bash
# 1. 切到 main，同步远程最新代码
git switch main
git fetch origin
git pull origin main

# 2. 合并功能分支并推送
git merge wb_test
git push origin main
```

### 7.2 本地 main 落后远程，又已有本地提交

远程 `main` 有别人新提交，本地还基于旧提交改过、也有自己的提交，用 `rebase` 保持一条直线：

```bash
# 1. 只更新远程跟踪分支，不动本地代码
git fetch origin

# 2. 把本地提交重新接到最新 origin/main 之后
git rebase origin/main

# 3. 冲突按 7.3 处理完后推送
git push origin main
```

结果是一条直线：`他人新提交 → 本地提交`，不会产生合并提交。

> **💡 为什么是 `origin/main`**
>
> 本地 `main` 上就有自己的提交，`git rebase main` 等于接自己，什么都不做。必须先 `fetch`，再把本地提交变基到 `origin/main`。

> **⚠️ 只对还没推送的提交 rebase**
>
> `rebase` 会改写提交哈希。如果这些提交已经推到远程，只能 `git push --force-with-lease`，且会影响其他协作者。

### 7.3 冲突处理

`git status` 查看冲突文件，手动删掉 `<<<<<<<`、`=======`、`>>>>>>>` 标记后：

```bash
# 把解决后的文件加入暂存区
git add <冲突文件>

# merge 冲突：提交合并结果
git commit -m "merge: 合并 wb_test 到 main"

# rebase 冲突：继续变基（这里不用 git commit）
git rebase --continue
```

```bash
# 放弃本次合并 / 变基
git merge --abort
git rebase --abort

# 跳过 rebase 中的当前提交（确认不需要保留这个提交时）
git rebase --skip
```

---

## 八、暂存现场（stash）

```bash
# 临时保存当前未提交的修改，包含未跟踪文件
git stash push -u -m "临时保存调试注释，未完成"

# 查看所有 stash 存档
git stash list

# 查看某个 stash 的具体内容
git stash show -p stash@{0}

# 恢复最近一次 stash，并从列表中删除
git stash pop

# 恢复指定 stash，但保留记录不删除
git stash apply stash@{0}

# 删除指定 stash
git stash drop stash@{0}

# 清空全部 stash，谨慎使用
git stash clear
```

> **💡 `pop` 和 `apply` 的区别**
> 
> `git stash pop` = 恢复后删除该存档；`git stash apply` = 恢复后保留该存档。冲突时建议使用 `apply`，确认无误后再手动 `drop`。

---

## 九、查看历史与版本回退

### 9.1 查看提交历史

```bash
# 查看完整提交日志
git log

# 单行显示，图形化显示分支关系，并显示分支和标签
git log --oneline --graph --decorate --all

# 查看最近 5 条提交
git log -5 --oneline

# 查看某次提交的详细内容
git show <commit哈希>
```

进入 `git log` 分页界面后：

| 操作      | 作用        |
| ------- | --------- |
| `q`     | 退出日志界面    |
| `Space` | 下一页       |
| `b`     | 上一页       |
| `/关键词`  | 搜索关键词     |
| `n`     | 跳到下一个搜索结果 |

### 9.2 临时查看旧版本

```bash
# 临时检出某个提交，当前会进入 detached HEAD 状态
git switch --detach <commit哈希>

# 旧版 Git 的等价写法
# git checkout <commit哈希>

# 查看完成后，切回正常分支继续开发
git switch main
```

> **⚠️ `detached HEAD` 不是普通分支**
> 
> 它只是临时处于某个提交上。此时可以查看、编译、测试，但不要直接在里面长期开发；需要保留修改时，应先新建分支。

### 9.3 撤销一次 `add`（取消暂存）

一次 `git add` 加进了错误的文件，或者想重新挑要提交的改动时，只要把文件移出暂存区即可，工作区里的代码不会丢：

```bash
# 先看当前暂存区和工作区的状态
git status

# 撤销一次 add：取消指定文件的暂存，工作区中的修改原样保留
git restore --staged <文件>

# 取消全部暂存，回到“已修改但未暂存”的状态
git restore --staged .

# 旧版 Git 的等价写法
# git reset HEAD <文件>
# git reset <文件>
```

> **💡 两个 `restore` 别弄反**
> 
> | 命令                          | 作用                         | 改动会丢吗      |
> | --------------------------- | -------------------------- | ---------- |
> | `git restore <文件>`          | 丢弃**工作区**里尚未暂存的修改，恢复成暂存区版本 | 会丢         |
> | `git restore --staged <文件>` | 只把文件移出**暂存区**              | 不丢，改动仍在工作区 |
> 
> 只想“撤销 add”，就用带 `--staged` 的那条。

### 9.4 撤销最近一次本地 `commit`

提交只在本地、还没有 `push` 时，用 `reset` 把分支指针往回退一次；改动最终停在哪儿，由 `--soft` / `--mixed` / `--hard` 决定：

```bash
# --soft：撤销这次提交，改动全部留在暂存区（相当于只反掉 commit 这一步）
git reset --soft HEAD~1

# --mixed：撤销提交，改动退回工作区并取消暂存（reset 的默认行为）
git reset --mixed HEAD~1

# --hard：撤销提交，同时丢弃所有相关改动，危险，确认这些代码都不要时才用
# git reset --hard HEAD~1
```

| 命令                         | 改动退回到哪   | 典型场景                  |
| -------------------------- | -------- | --------------------- |
| `git reset --soft HEAD~1`  | 暂存区      | 只是写错了提交信息，或想把这次提交拆成几次 |
| `git reset --mixed HEAD~1` | 工作区（未暂存） | 想重新挑文件、重新组织这次提交       |
| `git reset --hard HEAD~1`  | 直接丢弃     | 确定这次提交的内容全部不要         |

> `HEAD~1` 表示“当前提交的上一个提交”，也可以写成 `HEAD^`；一次退回多个提交就用 `HEAD~2`、`HEAD~3`。

### 9.5 撤销已经推送的提交

已经 `push` 到公共分支的提交，不要用 `reset` 改写历史（会和别人的历史对不上），改用 `revert` 生成一条反向提交：

```bash
# 生成一次“撤销指定提交”的新提交，原历史保持不变
git revert <commit哈希>
```

> **⚠️ 高风险命令**
> 
> `git reset --hard`、`git clean -fd` 都可能不可逆地删除工作区内容。执行前先 `git status`，确认没有未保存修改，必要时先 `git stash` 或备份分支。

---

## 十、SSH 配置与首次推送

### 10.1 生成 SSH 密钥

```bash
# 推荐生成 ed25519 密钥，替换成自己的代码平台邮箱
ssh-keygen -t ed25519 -C "1840892765@qq.com"
```

连续回车可以不设置密钥密码：

- 公钥：`~/.ssh/id_ed25519.pub`，需要复制到 GitHub / Gitee；
- 私钥：`~/.ssh/id_ed25519`，只保存在本地，禁止外泄。

### 10.2 上传公钥

```bash
# Linux / Git Bash 查看公钥内容
cat ~/.ssh/id_ed25519.pub
```

平台操作：

1. GitHub：头像 → `Settings` → `SSH and GPG keys` → `New SSH key`；
2. Gitee：设置 → 安全设置 → SSH 公钥；
3. 把完整的公钥内容粘贴进去并保存。

> Windows 默认路径通常为 `C:\Users\<用户名>\.ssh\id_ed25519.pub`，可以用记事本打开复制。

### 10.3 测试 SSH 连接并切换远程地址

```bash
# 测试 GitHub SSH 是否配置成功
ssh -T git@github.com

# 测试 Gitee SSH 是否配置成功
ssh -T git@gitee.com
```

首次连接会询问是否确认主机指纹，输入 `yes` 后回车。出现带用户名的成功欢迎信息，说明 SSH 配置正常。

连接正常后，把远程地址从 HTTPS 换成 SSH，再推送即可（查看、修改远程地址见第五章 5.1 / 5.2，推送见第六章 6.1）：

```bash
# 把 origin 改成 SSH 地址
git remote set-url origin git@github.com:BingoFluX/Techmd.git

# 首次推送并关联远程分支
git push -u origin main
```

首次 HTTP 推送示意：

![首次 HTTP 推送示意](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Typora/20260723_00-45_ab68e180d103b309215c38dc19f12bde.png)

---

## 十一、常见报错排查

| 报错/现象                                     | 原因                     | 处理方式                                              |
| ----------------------------------------- | ---------------------- | ------------------------------------------------- |
| `not a git repository`                    | 当前目录不是 Git 仓库或进入了错误目录  | `cd` 到仓库根目录，或执行 `git init`                        |
| `no upstream branch`                      | 当前分支没有绑定远程分支           | `git push -u origin <分支名>`                        |
| `rejected ... non-fast-forward`           | 远程有新提交，本地历史落后          | 先 `git pull --no-rebase origin <分支名>`，解决后再推送      |
| `Permission denied (publickey)`           | SSH 公钥未上传、密钥错误或未使用对应私钥 | 重新上传公钥并执行 `ssh -T git@github.com` 测试              |
| `remote origin already exists`            | 已经绑定过同名远程仓库            | `git remote set-url origin <新地址>`                 |
| `Your local changes would be overwritten` | 当前修改与拉取内容冲突            | 先提交，或 `git stash` 后再拉取                            |
| 合并冲突                                      | 两个分支修改了同一位置            | `git status` 查看冲突文件，编辑后 `git add`、`git commit`    |
| `detached HEAD`                           | 当前检出了某个提交，不在正常分支上      | `git switch -c <新分支>` 保存工作，或 `git switch main` 返回 |

---

## 十二、日常速查

| 想做什么           | 命令                                           |
| -------------- | -------------------------------------------- |
| 查看状态           | `git status`                                 |
| 查看未暂存改动        | `git diff`                                   |
| 查看已暂存改动        | `git diff --staged`                          |
| 暂存全部改动         | `git add .`                                  |
| 提交             | `git commit -m "说明"`                         |
| 撤销暂存（撤销一次 add） | `git restore --staged <文件>`                  |
| 撤销最近一次本地提交     | `git reset --soft HEAD~1`                    |
| 撤销已推送的提交       | `git revert <commit哈希>`                      |
| 首次推送分支         | `git push -u origin <分支名>`                   |
| 后续推送           | `git push`                                   |
| 拉取远程（不合并） | `git fetch origin`                           |
| 拉取并合并          | `git pull origin main`                       |
| 创建并切换分支        | `git switch -c <分支名>`                        |
| 切回主分支          | `git switch main`                            |
| 查看分支           | `git branch -vv`                             |
| 合并分支           | `git merge <分支名>`                            |
| 变基到最新远程     | `git rebase origin/main`                     |
| 中断变基           | `git rebase --abort`                         |
| 暂存修改           | `git stash push -u -m "说明"`                  |
| 恢复暂存修改         | `git stash pop`                              |
| 查看简洁历史         | `git log --oneline --graph --decorate --all` |

---

## 十三、后续逐步扩充

- [ ] `reset` / `revert` / `reflog` 的完整恢复流程
- [x] `rebase` 基本用法、冲突处理与选型（见第七章）
- [ ] `cherry-pick` 的使用场景和风险
- [ ] `.gitignore` 规则与 `git rm --cached` 用法
- [ ] 标签和版本发布：`git tag` / `git push --tags`
- [ ] Submodule、Git LFS、Worktree 等进阶功能
- [ ] Git hooks、CI/CD 中的自动化检查
- [ ] 公司项目常见分支规范与提交规范

---

> **一句话总结**：日常开发记住 `status → diff → add → commit → push`；切分支用 `switch`，合并前先同步，高风险操作先备份或 `stash`。
