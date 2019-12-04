# GIT分支管理模型
Waiting for Editing...
## 主要分支（The main branches）
从根本上说，开发模型的灵感来自于现有模型。中央存储库包含两个主要永久分支：
- master
- develop

每个 Git 用户都应该熟悉`origin`的`master`分支。 与`master`分支平行，存在另一个分支称为`develop`。

我们认为`origin/master`的`HEAD`源码是始终反映生产环境当前代码的主要分支。

我们认为`origin/develop`的`HEAD`源码是始终反映具有下一个版本的最新交付开发更改代码的主要分支。有人会称之为“集成分支”，每日自动化构建任务均应该从该处构建。

当`develop`分支中的源码达到稳定版本并准备发布时，所有更改都应以某种方式合并回`master`分支，然后用发布版本号打标签，具体怎么操作下面会谈到。

因此，每次将更改合并回`master`分支时，根据定义，这是一个新的生产版本。我们通常对此非常严格，因此从理论上讲，每当有新的提交合入`master`分支时，我们就可以使用 Git Hook Script 自动将代码构建和更新到生产服务器。

## 支撑分支（Supporting branches）
除了主要的`master`和`develop`分支之外，我们的开发模型还使用各种支撑分支（Supporting branches）来帮助团队成员之间进行并行开发，简化功能跟踪，为生产发布做准备并协助快速解决生产中的实际问题。 与主要分支（The main branches）不同，这些分支的生命周期总是有限的，因为它们最终将被删除。

我们可能使用的不同类型的分支是：
- Feature branches
- Release branches
- Hotfix branches

这些分支中的每一个都有特定的目的，并受严格的规则约束，即哪些分支可能是其原始分支，最终必须合入哪些目标分支。我们将在一分钟内逐步解决它们。

从技术的角度来看，这些分支绝不是“特殊的”。分支类型按我们的使用方式进行分类。它们当然是普通的旧 Git 分支。

### Feature branches
从以下分支拉取：
> develop

合入以下分支
> develop

分支命名规则
> 除了`master`, `develop`, `release-*`, `hotfix-*`之外都可以

#### 创建新的 feature branch
在开始开发新的特性时，从`develop`分支生成特性分支。

```console
$ git checkout -b myfeature develop
Switched to a new branch "myfeature"
```

#### 将已完成的 feature branch 合入 develop branch
可以将完成的特性合入到`develop`分支中，以确保将其添加到即将发布的版本中。

```console
$ git checkout develop
Switched to branch 'develop'
$ git merge --no-ff myfeature
Updating ea1b82a..05e9557
(Summary of changes)
$ git branch -d myfeature
Deleted branch myfeature (was 05e9557).
$ git push origin develop
```

### Release branches
从以下分支拉取：
> develop

合入以下分支
> develop 和 master

分支命名规则
> release-*

`release`分支为新产品版本做准备，允许在新版本发布的最后时刻做修修补补。此外，它们还允许进行较小的错误修复并为发布新版本准备元数据（版本号，构建日期等）。通过在`release`分支上完成所有这些工作，`develop`分支可以被解放出来进行下一个版本的特性开发。

从`develop`分支拉取`release`分支的关键时刻是`develop`（几乎）何时反映新版本的所需状态。此时至少要构建的发行版的所有功能必须合入到`develop`分支。面向将来发行版的所有特性可能不需要合入`develop`分支—它们必须等到`release`分支出来之后。

比较适合为即将发布的发行版本分配版本号的时间是刚刚拉取`release`分支的时候。直到那一刻，`develop`分支反映了“下一个发布版本”的更改，但是直到`relese`分支开始运行之前，“下一个发布版本”最终是`0.3`或`1.0`还不清楚。该决定是在`release`分支的开始时做出的，并且由项目版本号的命名规则来执行。

#### 创建新的 release branch
`release`分支是从`develop`分支创建的。例如，1.1.5 版本是当前的生产环境版本，我们即将发布一个大版本。`develop`分支状态已准备就绪，可用于“下一个发行版”，我们已经决定将版本号定为 1.2 （而不是 1.1.6 或 2.0）。 因此，我们拉取一个新的分支并给`release`分支起一个反映新版本号的名称：

```console
$ git checkout -b release-1.2 develop
Switched to a new branch "release-1.2"
$ ./bump-version.sh 1.2
Files modified successfully, version bumped to 1.2.
$ git commit -a -m "Bumped version number to 1.2"
[release-1.2 74d9424] Bumped version number to 1.2
1 files changed, 1 insertions(+), 1 deletions(-)
```



### Hotfix branches

从以下分支拉取：
> master

合入以下分支
> develop 和 master

分支命名规则
> hotfix-*

## 总结
Waiting for Editing...
## 参考链接
[A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)