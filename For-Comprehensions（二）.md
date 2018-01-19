```scala
case class Id[A](v: A) {
  def map[B](f: A => B): Id[B] = Id(f(v))
  def flatMap[B](f: A => Id[B]): Id[B] = f(v)
}

for {
  a <- Id("hello")
  b <- Id(" world")
} yield a + b

Id("hello") flatMap {
  a => Id(" world") flatMap {
    b => Id(a + b)
  }
}

Id("hello") flatMap {
  a => Id(" world") map {
    b => a + b
  }
}
```