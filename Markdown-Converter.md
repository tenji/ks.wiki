# Markdown 格式转换
## 一、Markdown to Doc
## 二、Markdown to Pdf
## 三、Tools
### 3.1 [pandoc](http://www.pandoc.org/)

#### 3.1.1 Markdown to Html

```
pandoc --standalone --self-contained --css D:\temp\pandoc.css 2023.md --output 2023.html
```

> 目标 HTML 文件如果使用默认的 CSS 文件，那么展现效果非常丑陋，因而需要使用独立的 CSS 文件，可以网上搜索下可用的 CSS 文件。

#### 3.1.2 Html to Docx

```
pandoc -s 2023.html -o 2023.docx
```

## 参考链接
[markdown文本转换word格式](http://www.jianshu.com/p/9cef7044a8d2)