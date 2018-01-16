Scala 默认关闭了一些高级语言特性，如果代码中涉及到，会有相应提示，此时需要显式打开开关：

1. 隐式转换
  * 提示：`advanced language feature: implicit conversion`
  * 解决：`import scala.language.implicitConversions`
1. 高阶类型
  * 提示：`advanced language feature: higher-kinded type`
  * 解决：`import scala.language.higherKinds`
