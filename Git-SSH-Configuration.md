## SSH和HTTPS方式对比
Waiting for editing...
## SSH配置和使用
1. 设置username和email  
`$ git config --global user.name "tenji"`  
`$ git config --global user.email "shentianzhi@126.com"`
2. 生成SSH Key  
`ssh-keygen -t rsa -C "shentianzhi@126.com"`  
连续三个回车之后，可以得到两个文件：**id_rsa**和**id_rsa.pub**  
![](https://github.com/tenji/ks/blob/master/wiki/version%20control/ssh%20configuration/Generate-ssh-key.jpg)
3. 添加SSH Key到GitHub  
登陆GitHub，把**id_rsa.pub**文件里的内容添加到SSH Keys中，路径：**Setting >> SSH and GPS keys >> New SSH key**
4. 测试是否可用  
`$ ssh -T git@github.com`  
看到以下提示说明SSH已经可用：  
> Warning: Permanently added the RSA host key for IP address '192.30.255.113' to the list of known hosts.  
> Hi tenji! You've successfully authenticated, but GitHub does not provide shell access.
5. 修改已有HTTPS工程的URL  
修改**.git**文件夹下**config**中的**url**  
修改前：  
> [remote "origin"]  
> 　url = https://github.com/tenji/ks.git  
> 　fetch = +refs/heads/*:refs/remotes/origin/*
  
　　修改后：  
> [remote "origin"]  
> 　url = git@github.com:tenji/ks.git  
> 　fetch = +refs/heads/*:refs/remotes/origin/*