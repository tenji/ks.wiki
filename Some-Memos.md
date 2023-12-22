## 备忘录

### 01. convert int[] into List<Integer>

Java 16 之前：

```Java
int[] ints = {1, 2, 3};
List<Integer> list = Arrays.stream(ints).boxed().collect(Collectors.toList());
```

Java 16 之后：

```Java
List<Integer> list = Arrays.stream(ints).boxed().toList();
```