# Git 协作指南

适用项目：`Livel00/OS-Design`（三人、每人负责一个任务）。

这份指南配合 [README](README.md) 的分工表使用。命令在 Git Bash、PowerShell 或 VS Code 终端里都能运行；尖括号 `<...>` 只是说明性占位，不要原样复制。文中的成员 A/B/C 分别对应任务 1/2/3 的负责人。

## 1. 先约定五条规则

1. **`main` 是可交付主分支**：始终可运行，只通过 Pull Request（PR）合入，不直接向它提交或推送。
2. **每人只写自己的分支**：A 用 `feature/task1-resource-model`，B 用 `feature/task2-banker-recovery`，C 用 `feature/task3-gui-tests`。不要向别人的功能分支直接提交；发现别人的代码有问题，通过 PR 评论或请负责人修改。
3. **一项任务拆成多个小 PR**：先合接口和小功能，再迭代。不要把整个任务攒到最后一次合入。
4. **非作者评审并批准后再合并**：评审人按 README 的交叉评审表，A 的 PR 由 B 看，B 的由 C 看，C 的由 A 看。作者可以自己点合并，但批准必须来自另一位成员。
5. **不要强制推送共享分支**：不要对 `main` 或已经推送的功能分支使用 `git push --force`；也不要随手用 `git reset --hard`，它会永久丢掉未提交的修改。

本流程只有一条长期主干 `main`。三位成员都在同一个 GitHub 仓库里工作，不需要各自维护 fork，也不需要再加一条长期 `develop` 分支。

## 2. 第一步：仓库所有者完成初始化（只做一次）

本次已经由所有者完成建库、初始提交并推送 `main`，三条远端功能分支也已从 `main` 建好。下面两步保留作为建库记录和以后重建仓库时的参考；日常开发直接从第 3 节开始。

### 2.1 在 GitHub 邀请另外两人

1. 所有者打开 `https://github.com/Livel00/OS-Design`。
2. 进入 **Settings → Collaborators**（或仓库首页的“邀请合作伙伴”），邀请另外两位成员的 GitHub 账号，角色选 **Write**。
3. 两位成员分别在 GitHub 通知或邮件中接受邀请。没有接受邀请就推送，会收到 `403` / `Permission denied`。

### 2.2 在本机建立 `main` 并推送首个提交

仓库的 `main` 分支和三条功能分支由所有者先建立。初始化仓库只需执行一次：

```bash
# 仅在第一次建库时执行；已有 .git 时跳过这两条
git init -b main
git remote add origin https://github.com/Livel00/OS-Design.git

# 仅对此仓库设置作者身份
git config user.name "你的 GitHub 用户名或真实姓名"
git config user.email "你的 GitHub 邮箱"

# 本目录已经是 main 分支
git add README.md .gitignore .gitattributes .github Git协作指南.md 分工文档.txt "题目7：资源分配与死锁检测系统-任务书 (1).doc"
git commit -m "docs: 初始化课程设计资料与 Git 协作规范"
git push -u origin main
```

- `user.email` 建议用 GitHub 已验证的邮箱；若开启了邮箱隐私保护，可用 GitHub **Settings → Emails** 里给出的 `...@users.noreply.github.com` 地址。
- 推送时若弹出浏览器登录，用仓库所有者账号授权即可。GitHub 不再接受账户密码直接推送，按 Git Credential Manager 的浏览器登录提示操作，不要把个人令牌写进仓库或远程 URL。
- `git add .` 在首次提交时通常也安全，因为 `.gitignore` 已排除构建产物；之后请养成只 `git add` 本次相关文件的习惯。
- 仓库必须由**一个人、在一个地方**建立初始提交。另外两人不要各自 `git init`、`git commit -m "first commit"` 再 `git push`，否则会产生两段无共同祖先的历史，第一次合并就要处理 `unrelated histories`。

### 2.3 保护 `main`

所有者进入仓库 **Settings → Branches / Rules → Rulesets**（新版界面）或 **Branches → Add branch protection rule**（经典界面），针对 `main` 设置：

- 要求通过 PR 才能合并（Require a pull request before merging）；
- 至少需要 **1** 个批准（Required approvals = 1）；
- 禁止删除 `main`、禁止强制推送（Block force pushes）。

目前没有 CI，暂时不要勾选“必须通过状态检查”，否则 PR 会一直等一个不存在的检查。所有者不要利用管理员权限绕过自己定的规则。

## 3. 另外两位成员首次克隆并切换到自己的分支

被邀请的成员，以及换了电脑的老成员，只需克隆这个 GitHub 仓库：

```bash
git clone https://github.com/Livel00/OS-Design.git
cd OS-Design

git config user.name "你的 GitHub 用户名或真实姓名"
git config user.email "你的 GitHub 邮箱"
```

三条远端分支 `feature/task1-resource-model`、`feature/task2-banker-recovery`、`feature/task3-gui-tests` 已经由所有者从 `main` 建好并推送到 GitHub。每位成员克隆后，只切换到**自己的**那一条，Git 会自动建立与远端同名的本地跟踪分支：

```bash
# 成员 A：任务 1
git switch feature/task1-resource-model
# 成员 B：任务 2
git switch feature/task2-banker-recovery
# 成员 C：任务 3
git switch feature/task3-gui-tests
```

**每个成员只运行自己对应的那一条 `switch`**。已经建立好的分支不要再用 `git switch -c` 创建同名分支，也不要重新推送一次初始提交。切换后 `git status` 应显示 `Your branch is up to date with 'origin/feature/...'`，之后在这个分支里直接 `git push` 即可。所有者也在自己的项目目录里切换到负责的那一条。

如果 `git push` 报远端不存在或找不到仓库：先确认所有者已经完成 `git push -u origin main`，并确认自己是已接受邀请的合作者；并核对仓库地址确实是 `Livel00/OS-Design`。如果仓库尚未真正建好，先在 GitHub 创建空仓库，不要勾选自动生成 README，否则初始推送还需要先整合远程提交。

## 4. 每次写代码的标准循环

每次开始一项小改动，都按下面顺序做。假设 B 在自己的电脑上：

```bash
# 1. 确认当前在“自己的”功能分支，并看工作区是否干净
git switch feature/task2-banker-recovery
git status

# 2. 获取远端信息，把已经合入 main 的最新改动带进自己的分支
git fetch origin
git merge origin/main

# 3. 修改代码、构建并测试（具体命令在选定技术栈后补到 README）
#    ...编辑、运行、测试...

# 4. 检查自己改了什么
git status
git diff

# 5. 只暂存本次相关的源码、测试和文档
git add 本次修改的文件1 本次修改的文件2
git commit -m "task2: 实现安全性检查并返回安全序列"

# 6. 推送；首次之后不再需要写 origin 和分支名
git push
```

注意：

- 第 2 步是“把主干的更新合进功能分支”，不是把功能分支推进 `main`。只有通过 PR 才会进入 `main`。
- 如果 `git status` 显示有未提交的修改，先提交它们再合并；还没写完也可以在自己的分支提交一个 `wip(task2): ...`，功能分支允许这种中间提交。
- 提交前用 `git diff --cached` 再看一眼暂存内容；`git add .` 可能把不想提交的文件一起带上。提交信息用 `task1: ...` / `task2: ...` / `task3: ...` 开头，一眼能看出归属。
- 不要提交 `build/`、`target/`、`.exe`、IDE 本地配置、密码/令牌、大型视频。`.gitignore` 已经挡掉常见项；如果某个生成文件仍出现在 `git status`，先判断是否真的需要版本管理。
- 直接 `git push` 只用于自己的功能分支。如果 Git 提示 `rejected ... non-fast-forward`，说明远端同名分支有你本地没有的提交；先 `git pull --no-rebase` 看差异，不要用 `--force` 覆盖。

### 提交示例

| 分支 | 建议的小提交 |
| --- | --- |
| 任务 1 | `task1: 定义资源与进程数据结构`、`task1: 实现资源申请和空闲不足阻塞`、`task1: 补充资源申请边界测试` |
| 任务 2 | `task2: 实现安全性检查并返回安全序列`、`task2: 实现按优先级撤销进程`、`task2: 实现从非死锁进程剥夺资源` |
| 任务 3 | `task3: 搭建主界面并展示资源矩阵`、`task3: 展示死锁标记和解除后状态`、`task3: 增加三进程两资源测试场景` |

## 5. 用 Pull Request 提交给 `main`

完成一个小功能并测试通过后，在自己的功能分支执行 `git push`，然后：

1. 打开 `https://github.com/Livel00/OS-Design`，进入 **Pull requests → New pull request**。
2. 设置 **base: `main`**，**compare: 你的 `feature/...` 分支**。确认 Files changed 里只有自己的改动。
3. 填写标题，如 `[任务2] 实现安全性检查并返回安全序列`；按模板写清改了什么、怎么验证、是否改公共接口。
4. 在 Reviewers 中选择 README 表中指定的交叉评审人，提交 PR。不要合并自己的 PR 给自己批准。
5. 评审人查看代码并实际构建/运行受影响的功能或测试，提出问题就在 PR 评论里讨论；作者在自己的功能分支继续提交并 `git push`，同一个 PR 会自动更新。
6. 批准后，作者选择 **Create a merge commit** 合入 `main`。不要选 Squash 后还继续复用同一个功能分支，也不要选 Rebase 后直接强推旧分支。
7. 合并后，其他成员下次同步时就会拿到这项改动。

建议的评审关注点：

- **评审任务 1 的 PR（B 评审）**：资源数量关系是否为“总量 = 已分配 + 空闲”，请求超过需求/超过可用量如何处理，阻塞与释放后的状态是否正确。
- **评审任务 2 的 PR（C 评审）**：安全序列判定、需求矩阵计算、撤销顺序和资源剥夺是否有测试覆盖，是否误改模型或界面。
- **评审任务 3 的 PR（A 评审）**：展示的数据是否直接来自模型/算法，死锁标记与解除后重分配是否随状态更新，测试场景是否覆盖任务书例子。

### 任务做完或还想继续改

- **还要继续做**：保留同一个功能分支。合并 PR 后它不会失效，下次从第 4 节的循环继续；若 `main` 已有新提交，先 `git fetch origin` 再 `git merge origin/main`。
- **整个任务已完工**：可以在 GitHub 合并 PR 时删除远端分支。持有人在本地执行：

```bash
git switch main
git pull --ff-only
git branch -d feature/task2-banker-recovery
```

`git branch -d` 只删除已经合并的本地分支；如果 Git 拒绝删除，说明还有未合并提交，先确认是否真的不再需要，不要改用 `-D` 硬删。

## 6. 同步、冲突与常见情况

### 6.1 别人已经合进 `main`，我的分支落后了

在自己的功能分支、工作区干净时执行：

```bash
git fetch origin
git merge origin/main
git push
```

该 PR 若仍开着会自动更新。PR 页面出现冲突时也是同样的处理方法。

### 6.2 合并提示冲突

例如提示 `CONFLICT (content): Merge conflict in ...`，不要慌，也不要直接关掉终端：

1. `git status` 会列出冲突文件。
2. 打开冲突文件，找到 `<<<<<<<`、`=======`、`>>>>>>>` 标记，和改同一处的成员沟通后，保留/整合正确代码并删掉三行标记。
3. 重新构建、运行测试。
4. `git add 已解决冲突的文件`，再 `git commit`（Git 会自动生成合并提交说明），最后 `git push`。

想放弃这次合并、回到合并前，可以执行 `git merge --abort`。不要在没搞清冲突时随便选“接受我的全部/接受对方全部”。

### 6.3 把改动做到一半，想先同步主干

最省事的是先在自己的分支提交一个 WIP 检查点，再 `git fetch origin && git merge origin/main`；功能分支不要求每个提交都完美，只要推到远端前构建过更好。不要为了切换分支随意丢弃未提交文件。

### 6.4 我不小心把改动写在了本地 `main`

如果还没有提交，可以带着未提交改动直接切换到自己分支：`git switch feature/task1-resource-model`，改动会跟过去。不要在 `main` 上提交后再试图悄悄强推；把误提交移到功能分支并恢复本地 `main` 前，先执行 `git status`、`git log --oneline -5` 看清状态，或把现象发给队友/助教确认。

## 7. 按任务落地：接口先行，减少冲突

三个人虽然各管一块，但 B 依赖 A 的资源和进程状态，C 又同时依赖 A、B。**先合一个最小的公共接口，再并行开发**，比各自造一套结构体最后硬拼更省事。

### 第 0 步：共同确定技术栈和接口

- 三人先共同选定 C、C++ 或 Rust 之一，以及 GUI 框架和构建工具；任务书不允许用其他语言实现主体。把构建/运行/测试命令补到 README。
- 约定公共类型与接口：资源类型及总量/已分配/空闲；进程 PID、已占有资源、请求资源、状态；申请/释放的返回结果；安全序列与死锁结果的数据形式。建议由任务 1 负责人 A 先提一个小 PR 只放接口声明/数据结构和说明，B、C 都在上面评审确认，合入 `main` 后大家再开工。
- 接口变更也必须走 PR，并通知受影响的负责人。B、C 发现接口不够用时，先和 A 商量，不直接改 A 负责的文件。

### 各任务建议拆成的 PR

| 负责人 | PR 顺序建议 | 合并后的效果 |
| --- | --- | --- |
| A / 任务 1 | ① 资源/进程结构与接口说明 → ② 申请、释放、阻塞逻辑 → ③ 单元测试与边界情况 | B 有稳定的模型可调用，C 有状态数据可展示 |
| B / 任务 2 | ① 需求矩阵与安全性检查（纯逻辑）→ ② 安全序列/死锁结果与测试 → ③ 撤销与剥夺解除逻辑 | C 能显示检测结果，并在解除后读取新状态 |
| C / 任务 3 | ① 静态界面/线框与数据适配 → ② 绑定模型和安全序列 → ③ 实时标记死锁、解除后重新分配 → ④ 三进程两资源等场景测试 | 系统满足 GUI、可视化、场景验证要求 |

C 在 A、B 的接口还没合入时，可以先用约定的假数据搭界面，但不能把假算法或另一套状态逻辑留在最终代码里。A、B 也可以先写各自模块的单元测试，不必等 GUI 完成。谁发现跨模块缺陷，就在 PR/Issue 里写清复现步骤并 @ 对应负责人，由负责该模块的人在自己的分支修复。

## 8. 一页速查

```bash
# 每次开工
git switch feature/自己的任务分支
git status
git fetch origin
git merge origin/main

# 写完一小块并验证
git add 本次相关文件
git commit -m "taskX: 做了什么的简短描述"
git push

# 然后到 GitHub 开 PR：base=main，compare=自己的 feature，非作者批准后合并
```

只要记住：**main 只收 PR；每个人只改自己的 feature 分支；小步提交、先同步后推送、别人批准再合并。**
