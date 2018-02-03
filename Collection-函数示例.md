## `Seq`

创建：

```scala
// sequence: Seq[Int] = List(1, 2, 3)
val sequence = Seq(1, 2, 3)
```
* `Seq` 顺序固定
* `Seq` 默认实现为 `List`，所以 `sequence` 类型为 `Seq[Int]`，但实现为 `List[Int]`

索引访问：

```scala
// res0: Int = 1
sequence(0)

// res1: Int = 3
sequence.apply(2)  // sugared syntax
```
* `sequence(index)` 索引为 `Int`，从 0 开始

头尾：

```scala
// res2: Int = 1
sequence.head

// None
Seq().headOption

// res3: Seq[Int] = List(2, 3)
sequence.tail
```
* 在空 `Seq` 执行 `head` `tail` 会抛异常，可以使用 `headOption` 取代 `head`，但 `tail` 没有 `tailOption` 版本


