# 2026-12-01｜HashMap 频次统计与 getOrDefault

> 哈希表 · Java · 建议用时 25–35 分钟 · 发布内容不表示已经完成。

## 今日目标

- 用 `HashMap<String, Integer>` 表示“单词 → 出现次数”。
- 用 `getOrDefault(key, 0) + 1` 完成累加。
- 完成 D+1 HashMap、D+7 递归、D+30 单链表主动回忆。

## 核心原理

频次统计需要反复回答两个问题：某个键以前出现过吗？它当前的次数是多少？`getOrDefault(key, 0)` 在键不存在时返回默认值 0，因此一次 `put` 就能完成新增或累加：

```java
counts.put(key, counts.getOrDefault(key, 0) + 1);
```

`HashMap` 不保证遍历顺序，所以测试不应依赖打印出来的键顺序。可直接按键检查次数，或比较映射内容。

## 可运行示例

```java
import java.util.HashMap;
import java.util.Map;

public class WordFrequencyCounter {
    public static Map<String, Integer> countWords(String[] words) {
        if (words == null) {
            throw new IllegalArgumentException("words must not be null");
        }
        Map<String, Integer> counts = new HashMap<>();
        for (String word : words) {
            if (word == null || word.isBlank()) continue;
            String key = word.toLowerCase();
            counts.put(key, counts.getOrDefault(key, 0) + 1);
        }
        return counts;
    }
}
```

对 `{"Java", "map", "JAVA"}`，检查 `java → 2`、`map → 1`。空数组返回空映射；空白或 `null` 元素被跳过；整个数组为 `null` 时抛出异常。

## 复杂度

设共有 n 个单词。平均情况下，每次 `getOrDefault` 与 `put` 为 O(1)，总时间 O(n)，映射最多保存 k 个不同单词，额外空间 O(k)。不要把平均 O(1) 误说成任何情况下都绝对 O(1)。

## 易错点

- 写成 `counts.get(key) + 1`：首次出现时 `get` 得到 `null`，会发生拆箱错误。
- 依赖 `HashMap` 的输出顺序：顺序不保证稳定。
- 忘记统一大小写：`Java` 与 `JAVA` 会成为不同键。
- 在遍历中用错误键更新：必须对规范化后的 `key` 读写同一项。

## 到期复习

- **D+1（2026-11-30）**：重复 `put` 同一个键会替换旧值；键仍保持唯一。
- **D+7（2026-11-24）**：递归必须有可到达的终止条件，且参数向终止条件推进。
- **D+30（2026-11-01）**：单链表查找仍需从 `head` 顺序前进，时间为 O(n)。

## 动手练习

1. 统计 `{"a", "b", "a"}`。
2. 验证空数组、空白字符串和大小写。
3. 不依赖映射打印顺序，逐键断言结果。

## 验收清单

- [ ] 能解释 `getOrDefault(key, 0) + 1`。
- [ ] 能说明平均时间与空间复杂度。
- [ ] 能完成三个到期复习点。

## 参考

- [Java Map API：getOrDefault](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#getOrDefault(java.lang.Object,V))
- [Oracle Java Tutorials：Map 与频次表](https://docs.oracle.com/javase/tutorial/collections/interfaces/map.html)
- [课程笔记：递归阶乘与调用栈](../2026-11/2026-11-24_递归阶乘与调用栈.md)
- [课程笔记：单链表章节验收](../2026-11/2026-11-01_周末项目三单链表章节验收.md)
