# Vi & Vim
## 字符串替换
1. 替换当前行第一个 vivian 为 sky
```console
:s/vivian/sky/
```

2. 替换当前行所有 vivian 为 sky 
```console
:s/vivian/sky/g
```

3. 替换每一行的第一个 vivian 为 sky
```console
:%s/vivian/sky/
```

4. 替换每一行中所有 vivian 为 sky
```console
:%s/vivian/sky/g
```