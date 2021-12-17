# Git 备忘录

## 一、代理设置
### 1.1 修改全局代理设置
```console
git config --global http.proxy http://127.0.0.1:1080
git config --global https.proxy http://127.0.0.1:1080

git config --global --unset http.proxy
git config --global --unset https.proxy
```

### 1.2 修改当前项目代理设置
```console
git config http.proxy http://127.0.0.1:1080
git config https.proxy http://127.0.0.1:1080

git config --unset http.proxy
git config --unset https.proxy
```

### 1.3 取消 SSL 认证

```console
git config --global http.sslVerify false
```
## 二、修改提交作者和邮箱
### 2.1. 只最近一次提交
如果只需要最近一次提交，那么很简单直接使用`git commit --amend`就可以搞定：
```console
git commit --amend --author="NewAuthor <NewEmail@address.com>"
```
### 2.2. 修改多次提交
如果是多个修改，那么就需要使用到`git filter-branch`这个工具来做批量修改

待补充。。。

### 2.3. 修改当前项目的作者和邮箱
```console
git config --global user.name "YourName"
git config --global user.email "email@mail.com"
```

## 三、修改注解模板
### 3.1. 设置当前全局注释模板
```console
git config --globla commit.template [template_file_path]
```
### 3.2. 修改当前项目注释模板
```console
git config commit.template [模板文件名]
```
### 3.3. 查询当前项目注释模板
```console
git config commit.template
```

## 四、修改URL
### 4.1 由`ssh`修改为`https`
```console
git remote set-url origin [url]
```

## 五、HTTP方式免密提交
1. 新建文件并保存密码

```console
vim ~/.git-credentials
```

2. 添加内容

```
https://{username}:{passwd}@github.com
```

3. 添加 git 配置

```console
git config --global credential.helper store
```

## 六、迁移 Git 到新的仓库，且保存以前的提交记录

1. 从原仓库 clone

```console
git clone [origin-remote-git-address]
```

2. 添加新仓库作为新的远程仓库

```console
git branch --track [remote-repo-name] [target-remote-git-address]
```

3. 提交代码到新仓库

```console
git push [remote-repo-name] [local-branch-name]/[remote-branch-name]
```
## 七、恢复已提交到暂存区的删除文件

1. 先将被删除文件从暂存区恢复到工作区

```console
git reset HEAD [file-name]
```

2. 从工作区恢复

```console
git checkout -- [file-name]
```