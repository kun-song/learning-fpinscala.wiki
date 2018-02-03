`val xs = 1 :: 2 :: 3 :: Nil`，将每个元素 * 2，然后返回新列表，用 `map` 实现如下：

```scala
xs.map(_ * 2)
```

其中 `map` 可以用 `for` 解析替代，两者完全等价：

```
for {
  x ← xs
} yield x * 2
```