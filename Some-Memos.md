## 备忘录

### 01. convert int[] into List<Integer> or List<Integer> to int[]

Java 16 之前：

```Java
int[] ints = {1, 2, 3};
List<Integer> list = Arrays.stream(ints).boxed().collect(Collectors.toList());
```

Java 16 之后：

```Java
List<Integer> list = Arrays.stream(ints).boxed().toList();
```

#### List<Integer> 转 int[]：

```Java
List<Integer> list = Arrays.asList(1, 2);
int[] ints = list.stream().mapToInt(Integer::intValue).toArray();
```

### 02. ArrayList 初始化

- 匿名内部内进行初始化

```Java
List<Integer> list = new ArrayList<Integer>(){{
    add(1);
    add(2);
}};
```

- Arrays.asList

```Java
List<Integer> list = Arrays.asList(1, 2);
```

### 03. print int[]

```Java
int[] ints = {1, 2, 3};
System.out.println(Arrays.toString(ints));
```

### 04. sum int[]

```Java
int[] ints = {1, 2, 3};
Arrays.stream(ints).sum();
```

### 05. print int[][]

```Java
int[] matrix = {{1, 2, 3}, {4, 5, 6}};
Arrays.deepToString(matrix);
```

### 05. copy int[]

使用 `System` 类：

```Java
int[] array = {23, 43, 55};
int[] copiedArray = new int[3];

System.arraycopy(array, 0, copiedArray, 0, 3);
```

或者使用 `Arrays` 类：

```Java
int[] array = {23, 43, 55, 12};
int newLength = array.length;

int[] copiedArray = Arrays.copyOf(array, newLength);
```