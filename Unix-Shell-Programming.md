# Unix Shell 编程

## 一、注意事项
#### 1.1 在调用之前声明
必须在调用函数地方之前，声明函数，shell 脚本是逐行运行。不会像其它语言一样先预编译。一次必须在使用函数前先声明函数。

## 特殊变量
| Name                     | Description                              |
| :----------------------- | :--------------------------------------- |
| :----------------------- | :--------------------------------------- |

## 常用场景
- 判断命令是否存在
```shell
#!/bin/bash

if ! [ -x "$(command -v git)" ]; then
  echo 'Error: git is not installed.' >&2
  exit 1
fi
```

- 判断命令是否执行成功
```shell
#!/bin/bash

if [ $? -eq 0 ]; then
  命令正确的分支
else
  命令失败的分支
fi
```

- 使用 `getopts` 来读取参数
```shell
#!/bin/bash

while getopts "a:bc" arg #选项后面的冒号表示该选项需要参数
do
    case $arg in
         a)
            echo "a's arg:$OPTARG" #参数存在$OPTARG中
            ;;
         b)
            echo "b"
            ;;
         c)
            echo "c"
            ;;
         ?)  #当有不认识的选项的时候arg为?
        echo "unkonw argument"
    exit 1
    ;;
    esac
done
```