## Java 排序 API 用法整理

Java 中排序相关的 API 散落在 `Arrays`、`Collections`、`List`、`Stream` 等多个类中，加上 `Comparable` 与 `Comparator` 两套排序规则体系，初学者很容易搞混。本文对 Java 常用排序 API 做一次**系统整理**，帮助快速查阅。

---

### 一、Comparable vs Comparator

这是排序的基础，先搞清楚这两个接口的区别。

| 对比项 | Comparable | Comparator |
| --- | --- | --- |
| 所在包 | `java.lang` | `java.util` |
| 核心方法 | `compareTo(T o)` | `compare(T o1, T o2)` |
| 排序规则 | 定义在类内部，是"自然排序" | 定义在类外部，是"定制排序" |
| 修改成本 | 需要修改类源码 | 无需修改类源码 |
| 数量限制 | 一个类只能有一种自然排序 | 可以定义任意多个 Comparator |

#### Comparable 示例

```java
public class Student implements Comparable<Student> {
    private String name;
    private int age;

    @Override
    public int compareTo(Student other) {
        return this.age - other.age; // 按年龄升序
    }
}
```

#### Comparator 示例

```java
// 按姓名排序（不需要修改 Student 类）
Comparator<Student> byName = (s1, s2) -> s1.getName().compareTo(s2.getName());

// Java 8+ 推荐写法
Comparator<Student> byAge = Comparator.comparingInt(Student::getAge);
```

---

### 二、Arrays.sort()

用于**数组**排序，是最底层、最常用的排序 API。

#### 1. 基本类型数组

```java
int[] arr = {5, 3, 1, 4, 2};
Arrays.sort(arr);
// arr = [1, 2, 3, 4, 5]
```

> 底层实现：基本类型使用**双轴快速排序（Dual-Pivot Quicksort）**，不稳定排序。

#### 2. 对象数组

```java
String[] names = {"Charlie", "Alice", "Bob"};
Arrays.sort(names);
// names = ["Alice", "Bob", "Charlie"]（按自然排序，即字母序）
```

> 底层实现：对象数组使用 **TimSort**，稳定排序。

#### 3. 指定区间排序

```java
int[] arr = {5, 3, 1, 4, 2};
Arrays.sort(arr, 1, 4); // 对索引 [1, 4) 区间排序
// arr = [5, 1, 3, 4, 2]
```

#### 4. 自定义 Comparator 排序

```java
Integer[] arr = {5, 3, 1, 4, 2};
Arrays.sort(arr, Comparator.reverseOrder()); // 降序
// arr = [5, 4, 3, 2, 1]
```

> ⚠️ **注意**：`Arrays.sort(T[], Comparator)` 只适用于**对象数组**，不能用于 `int[]` 等基本类型数组。想对 `int[]` 降序，需要先转为 `Integer[]` 或使用 Stream。

#### 5. 并行排序

```java
int[] arr = {5, 3, 1, 4, 2};
Arrays.parallelSort(arr);
```

> 数据量较大时（阈值为 8192），`parallelSort` 会利用多线程进行归并排序，性能更优。

---

### 三、Collections.sort()

用于 **List** 排序。

#### 1. 自然排序

```java
List<Integer> list = new ArrayList<>(Arrays.asList(5, 3, 1, 4, 2));
Collections.sort(list);
// list = [1, 2, 3, 4, 5]
```

#### 2. 自定义 Comparator

```java
List<String> list = new ArrayList<>(Arrays.asList("banana", "apple", "cherry"));
Collections.sort(list, Comparator.comparingInt(String::length));
// list = ["apple", "banana", "cherry"]（按长度排序）
```

> `Collections.sort()` 底层调用的是 `List.sort()`，本质上也是 TimSort。

---

### 四、List.sort()（Java 8+）

Java 8 在 `List` 接口上直接添加了 `sort` 默认方法，可以替代 `Collections.sort()`。

```java
List<Integer> list = new ArrayList<>(Arrays.asList(5, 3, 1, 4, 2));

list.sort(null);                       // 自然排序（传 null 等同于自然排序）
list.sort(Comparator.naturalOrder());  // 等价写法
list.sort(Comparator.reverseOrder());  // 降序
```

> **推荐使用 `list.sort()` 替代 `Collections.sort()`**，代码更简洁，且调用链更符合面向对象风格。

---

### 五、Stream.sorted()（Java 8+）

用于**流式处理**中的排序，**不修改原集合**，返回新的流。

#### 1. 自然排序

```java
List<Integer> list = Arrays.asList(5, 3, 1, 4, 2);
List<Integer> sorted = list.stream()
        .sorted()
        .collect(Collectors.toList());
// sorted = [1, 2, 3, 4, 5]，原 list 不变
```

#### 2. 自定义排序

```java
List<String> list = Arrays.asList("banana", "apple", "cherry");
List<String> sorted = list.stream()
        .sorted(Comparator.comparingInt(String::length).reversed())
        .collect(Collectors.toList());
// sorted = ["banana", "cherry", "apple"]（按长度降序）
```

---

### 六、Comparator 常用工厂方法（Java 8+）

Java 8 为 `Comparator` 提供了大量静态/默认方法，能够以链式调用的方式组合排序规则，非常实用。

| 方法 | 说明 | 示例 |
| --- | --- | --- |
| `Comparator.naturalOrder()` | 自然升序 | `list.sort(Comparator.naturalOrder())` |
| `Comparator.reverseOrder()` | 自然降序 | `list.sort(Comparator.reverseOrder())` |
| `Comparator.comparing(keyExtractor)` | 按指定字段排序 | `Comparator.comparing(Student::getName)` |
| `Comparator.comparingInt/Long/Double` | 按基本类型字段排序（避免装箱） | `Comparator.comparingInt(Student::getAge)` |
| `.reversed()` | 反转当前比较器 | `Comparator.comparing(Student::getName).reversed()` |
| `.thenComparing(...)` | 多字段排序（前一个字段相同时，按下一个字段排） | 见下方示例 |
| `Comparator.nullsFirst(comparator)` | null 值排在最前 | `Comparator.nullsFirst(Comparator.naturalOrder())` |
| `Comparator.nullsLast(comparator)` | null 值排在最后 | `Comparator.nullsLast(Comparator.naturalOrder())` |

#### 多字段排序示例

```java
List<Student> students = ...;

// 先按年龄升序，年龄相同再按姓名字母序
students.sort(
    Comparator.comparingInt(Student::getAge)
              .thenComparing(Student::getName)
);

// 先按年龄降序，年龄相同再按姓名升序
students.sort(
    Comparator.comparingInt(Student::getAge).reversed()
              .thenComparing(Student::getName)
);
```

#### null 安全排序示例

```java
List<String> list = Arrays.asList("b", null, "a", null, "c");
list.sort(Comparator.nullsLast(Comparator.naturalOrder()));
// list = ["a", "b", "c", null, null]
```

---

### 七、API 选择速查表

| 场景 | 推荐 API | 备注 |
| --- | --- | --- |
| `int[]` / `double[]` 等基本类型数组排序 | `Arrays.sort(arr)` | 只支持升序；降序需转包装类或用 Stream |
| `String[]` / 对象数组排序 | `Arrays.sort(arr, comparator)` | 支持自定义排序 |
| `List` 排序（修改原集合） | `list.sort(comparator)` | Java 8+，推荐 |
| `List` 排序（不修改原集合） | `stream().sorted().collect(...)` | 返回新集合 |
| 超大数组并行排序 | `Arrays.parallelSort(arr)` | 数据量大时更快 |
| 需要多字段排序 | `Comparator.comparing().thenComparing()` | 链式组合 |
| 需要处理 null | `Comparator.nullsFirst()` / `nullsLast()` | 包装已有比较器 |
| Map 按 Value 排序 | 转换为 `entrySet` 后用 Stream 排序 | 见下方示例 |

---

### 八、常见场景代码片段

#### 1. int[] 降序排序

```java
// 方式一：先升序排序，再反转
int[] arr = {5, 3, 1, 4, 2};
Arrays.sort(arr);
for (int i = 0, j = arr.length - 1; i < j; i++, j--) {
    int tmp = arr[i]; arr[i] = arr[j]; arr[j] = tmp;
}

// 方式二：使用 Stream（更简洁，但有装箱开销）
int[] desc = Arrays.stream(arr)
        .boxed()
        .sorted(Comparator.reverseOrder())
        .mapToInt(Integer::intValue)
        .toArray();
```

#### 2. Map 按 Value 排序

```java
Map<String, Integer> map = new HashMap<>();
map.put("apple", 3);
map.put("banana", 1);
map.put("cherry", 2);

// 按 value 升序
List<Map.Entry<String, Integer>> sorted = map.entrySet().stream()
        .sorted(Map.Entry.comparingByValue())
        .collect(Collectors.toList());
// [banana=1, cherry=2, apple=3]

// 按 value 降序
List<Map.Entry<String, Integer>> sortedDesc = map.entrySet().stream()
        .sorted(Map.Entry.<String, Integer>comparingByValue().reversed())
        .collect(Collectors.toList());
```

#### 3. 对象集合按多字段排序

```java
List<Student> students = Arrays.asList(
    new Student("Alice", 22),
    new Student("Bob", 20),
    new Student("Charlie", 22)
);

students.sort(
    Comparator.comparingInt(Student::getAge)
              .thenComparing(Student::getName)
);
// [Bob(20), Alice(22), Charlie(22)]
```

#### 4. TreeMap / TreeSet 自定义排序

```java
// TreeMap 按 key 降序
TreeMap<Integer, String> map = new TreeMap<>(Comparator.reverseOrder());
map.put(3, "c");
map.put(1, "a");
map.put(2, "b");
// 遍历顺序：3->c, 2->b, 1->a

// TreeSet 按字符串长度排序
TreeSet<String> set = new TreeSet<>(Comparator.comparingInt(String::length));
```

#### 5. PriorityQueue 自定义排序

```java
// 最大堆
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());

// 按对象某字段排序的优先队列
PriorityQueue<Student> pq = new PriorityQueue<>(
    Comparator.comparingInt(Student::getAge)
);
```

---

### 九、常见误区

#### 1. 基本类型数组不能用 Comparator

```java
int[] arr = {5, 3, 1, 4, 2};
// ❌ 编译报错！int[] 没有 sort(Comparator) 重载
// Arrays.sort(arr, Comparator.reverseOrder());

// ✅ 需要用 Integer[]
Integer[] arr2 = {5, 3, 1, 4, 2};
Arrays.sort(arr2, Comparator.reverseOrder());
```

#### 2. Comparator 整数比较避免溢出

```java
// ❌ 可能溢出（当 a 和 b 符号相反且绝对值很大时）
Comparator<Integer> bad = (a, b) -> a - b;

// ✅ 安全写法
Comparator<Integer> good = Integer::compare;
// 或
Comparator<Integer> good2 = Comparator.naturalOrder();
```

#### 3. reversed() 的陷阱

```java
// ❌ 这里 reversed() 会反转整个链，而非仅反转 age
students.sort(
    Comparator.comparingInt(Student::getAge)
              .thenComparing(Student::getName)
              .reversed()
);
// 实际效果：age 降序 + name 降序

// ✅ 如果只想 age 降序、name 升序
students.sort(
    Comparator.comparingInt(Student::getAge).reversed()
              .thenComparing(Student::getName)
);
```

#### 4. Collections.sort() 要求 List 可修改

```java
// ❌ Arrays.asList() 返回的 List 长度固定，但内部数组可修改，sort 可以工作
// 但 List.of()（Java 9+）返回不可变 List，sort 会抛 UnsupportedOperationException
List<Integer> immutable = List.of(3, 1, 2);
// immutable.sort(null); // ❌ 抛异常

// ✅ 需要先复制
List<Integer> mutable = new ArrayList<>(List.of(3, 1, 2));
mutable.sort(null);
```

---

### 十、排序稳定性与算法小结

| 排序方法 | 底层算法 | 稳定性 | 时间复杂度 |
| --- | --- | --- | --- |
| `Arrays.sort(int[])` | 双轴快速排序 | 不稳定 | O(n log n) |
| `Arrays.sort(Object[])` | TimSort | 稳定 | O(n log n) |
| `Collections.sort()` / `List.sort()` | TimSort | 稳定 | O(n log n) |
| `Arrays.parallelSort()` | 并行归并排序 | 稳定 | O(n log n) |
| `Stream.sorted()` | TimSort | 稳定 | O(n log n) |

> **稳定排序**意味着：值相等的元素在排序前后保持原有的相对顺序。在多字段排序场景中，稳定性很重要。
