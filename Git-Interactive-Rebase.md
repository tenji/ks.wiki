# 使用 Rebase 合并多个 Commit
大家都知道 Git 是一种分布式的版本控制工具。正因为它有「分布式」这个特性，所以理论上我们其实可以不需要连接网络，就可以进行版本管理。
## 命令行操作
先执行以下命令获得四个commit：

    mkdir test
    cd test
    
    git init
    
    echo "0" >> a
    git add a
    git commit -m "Commit-0"
    
    echo "1" >> a
    git add a
    git commit -m "Commit-1"
    
    echo "2" >> a
    git add a
    git commit -m "Commit-2"
    
    echo "3" >> a
    git add a
    git commit -m "Commit-3"

以下是Git的提交历史：

    * b1b8189 - (HEAD -> master) Commit-3
    * 5756e15 - Commit-2
    * e7ba81d - Commit-1
    * 5d39ff2 - Commit-0

那么如何把`e7ba81d(Commit-1)`、`5756e15(Commit-2)`、`b1b8189(Commit-3)`合并到一起，并且只保留`e7ba81d(Commit-1)`的 Git message `Commit-1`呢？

这个时候我们就要祭出我们这篇文章的主角 - `git rebase -i`了！

`-i`实际上就是`--interactive`的简写，在使用`git rebase -i`时，我们要在后面再添加一个参数，这个参数应该是**最新的一个想保留的 Commit**。这句话读起来有点坳口，所以这个情况下通常需要举个例子。就我们前面提到的那个例子中，这个「最新的一个想保留的 Commit」就是 `5d39ff2(Commit-0)`，于是我们的命令看起来就长这样：

    git rebase -i 5d39ff2

当然，我们也可以通过`HEAD~3`来指定该 Commit：

    git rebase -i HEAD~3

按下回车后，我们会进入到这么一个界面：

    pick e7ba81d Commit-1
    pick 5756e15 Commit-2
    pick b1b8189 Commit-3
    
    # Rebase 5d39ff2..b1b8189 onto 5d39ff2 (3 command(s))
    #
    # Commands:
    # p, pick = use commit
    # r, reword = use commit, but edit the commit message
    # e, edit = use commit, but stop for amending
    # s, squash = use commit, but meld into previous commit
    # f, fixup = like "squash", but discard this commit's log message
    # x, exec = run command (the rest of the line) using shell
    #
    # These lines can be re-ordered; they are executed from top to bottom.
    #
    # If you remove a line here THAT COMMIT WILL BE LOST.
    #
    # However, if you remove everything, the rebase will be aborted.
    #
    # Note that empty commits are commented out

前面三行是我们需要操作的三个 Commit，每行最前面的是对该 Commit 操作的 Command。关于每个 Command 具体做什么，下面的注释写得非常清楚。为了完成我们的需求，我们可以关注到这两个命令：

    s, squash = use commit, but meld into previous commit
    f, fixup = like "squash", but discard this commit's log message

为了让大家看得更明白，我不厌其烦地翻译一下：

- `squash`：使用该 Commit，但会被合并到前一个 Commit 当中
- `fixup`：就像`squash`那样，但会抛弃这个 Commit 的 Commit message


## SourceTree
## 参考链接
[如何优雅地合并多个 Commit](https://github.com/Jisuanke/tech-exp/issues/13)

[Git Interactive Rebase, Squash, Amend and Other Ways of Rewriting History](https://robots.thoughtbot.com/git-interactive-rebase-squash-amend-rewriting-history)