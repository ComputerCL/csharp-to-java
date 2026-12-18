# C# 的 `decimal` 和 Java 的 `BigDecimal`

`decimal` 在我们使用表示金额的时候非常常用，但是在切换到Java代码的时候就可能会遇到一些问题，对于不太熟悉的同学非常容易踩坑，我们下面列举几个常见问题。

## 1. 判等

在C#中我们直接使用 == 就可以了，但是在 Java中不行。

那我们把 `==` 换成 `equals` 就可以了吗？

比如 `1.23` 和 `1.230`，在C#中我们用 `Equals` 判断，返回的是 `True`。但是在Java中用 `BigDecimal` 的 `equals` 判断，返回的却是 `false`。

- [`a == b`](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.21.3) 判断的是 `a` 和 `b` 是不是同一个对象。我们分别 `new` 了两个对象，哪怕传的都是 `"1.23"`，结果也是 `false`。
- [`a.equals(b)`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html#equals(java.lang.Object)) 除了比较数值，还会比较 `scale`。上面两个数，一个是两位小数，一个是三位小数，所以也不相等。
- `a.compareTo(b)` 只比较数值。`a` 小于 `b` 返回负数，等于 `b` 返回 0，大于 `b` 返回正数。

所以平时我们比较两个非空的金额，直接用 `a.compareTo(b) == 0` 就可以了。

## 2. 写法不同

在C#中 `decimal` 是 `System.Decimal` 的别名。小数字面量加 `m` 或 `M` 表示 `decimal`，例如 `1.23m`。直接写 `1.23`，默认类型是 `double`。

比如：

```csharp
using System;
using System.Collections.Generic;

class Program
{
    // 控制台入口。用两个小数位数不同的 decimal 测试运算、比较和列表查找。
    static void Main()
    {
        // 两个数只差小数末尾的一个零。
        decimal a = 1.23m;
        decimal b = 1.230m;
        Console.WriteLine(a + b);          // 2.460

        // decimal 比较数值，末尾的零不影响结果。
        Console.WriteLine(a == b);         // True
        Console.WriteLine(a.Equals(b));    // True
        Console.WriteLine(a.CompareTo(b)); // 0

        // 列表里只放 1.230m，用 1.23m 也能找到。
        var list = new List<decimal> { b };
        Console.WriteLine(list.Contains(a)); // True
    }
}
```

在Java中我们先用字符串来创建 `BigDecimal`，这样 `"1.230"` 末尾的 `0` 也会保留下来。

```java
import java.math.BigDecimal;
import java.util.List;

public class DecimalDemo {
    /** 程序入口。对照 C# 示例，依次输出加法、比较和列表查找的结果。 */
    public static void main(String[] args) {
        // 直接从十进制字符串构造，避免先转换成 double。
        BigDecimal a = new BigDecimal("1.23");
        BigDecimal b = new BigDecimal("1.230");
        System.out.println(a.add(b));       // 2.460

        // 分别比较对象引用、数值和标度、数值大小。
        System.out.println(a == b);         // false
        System.out.println(a.equals(b));    // false
        System.out.println(a.compareTo(b)); // 0

        // contains 按 equals 查找，因此找不到 1.23。
        List<BigDecimal> list = List.of(b);
        System.out.println(list.contains(a)); // false
    }
}
```

## 3. 运算

在C#中我们做累加，直接写 `a += b` 就可以了。换成Java，如果我们写成 `a.add(b)`，编译不会报错，运行也不会报错。

大家可以在上面那行 `System.out.println(a.add(b));` 后面加一行 `System.out.println(a);`。

上一行明明打印出来的是 `2.460`，怎么下一行又变成 `1.23` 了？

其实 `a` 的值一直都没变。`BigDecimal` 是不可变对象，`a.add(b)` 只把相加的结果返回给我们。所以打印两个数的和，上面的写法没问题。要做累加，还得把结果赋值给 `a`，也就是 `a = a.add(b)`。

| 操作 | C# | Java |
| --- | --- | --- |
| 加、减、乘 | `a + b`、`a - b`、`a * b` | `a.add(b)`、`a.subtract(b)`、`a.multiply(b)` |
| 累加 | `a += b` | `a = a.add(b)` |
| 比较大小 | `a < b`、`a > b` | `a.compareTo(b) < 0`、`a.compareTo(b) > 0` |
| 判断是否为零 | `a == 0m` | `a.signum() == 0` |

## 4. 精度和构造方式

前面 `1.23` 和 `1.230` 用 `equals` 判断不相等，有的同学可能会觉得是精度丢失了。其实我们用 `b.subtract(a)` 减一下，结果就是 `0.000`。

### 末尾加零和开头加零有什么区别？

我们把 `1.230` 最后的 `0` 放到前面，改成 `01.23`，再和 `1.23` 用 `equals` 比较，这次返回的就是 `true` 了。把这几个数打印出来看下就比较直观了。

| 构造参数 | `unscaledValue()` | `scale()` | `precision()` |
| --- | ---: | ---: | ---: |
| `"1.23"` | 123 | 2 | 3 |
| `"1.230"` | 1230 | 3 | 4 |
| `"01.23"` | 123 | 2 | 3 |
| `"0.000"` | 0 | 3 | 1 |

比如 `1.230`，去掉小数点得到 `1230`，这个整数有 4 位，所以精度 `precision()` 是 4。小数点往左移 3 位就得到了 `1.230`，所以标度 `scale()` 是 3。对应的公式是 `数值 = unscaledValue × 10^(-scale)`，零的精度按 1 算。

再看 `01.23` 和 `1.23`，这几列的值都是一样的，前面多写的 `0` 没有保留下来。

再比如刚才相减得到的 `0.000`，拿它跟 `BigDecimal.ZERO` 比，`scale` 一个是 3，一个是 0。所以 `new BigDecimal("0.000").equals(BigDecimal.ZERO)` 也会返回 `false`。我们平时判断是不是 0，直接用 `a.signum() == 0` 就可以了。

### 四组比较结果

上面我们在 `new BigDecimal(...)` 的时候，传进去的小数都加了引号。下面再试两组，一边加引号传字符串，另一边不加引号直接传 `double`。

| `a` 的构造参数 | `b` 的构造参数 | 两边的 `scale` | `a == b` | `a.equals(b)` | `a.compareTo(b)` |
| --- | --- | --- | --- | --- | ---: |
| `"1.23"` | `"1.230"` | 2 / 3 | false | false | 0 |
| `"01.23"` | `"1.23"` | 2 / 2 | false | true | 0 |
| `"1.5"` | `1.5` | 1 / 1 | false | true | 0 |
| `"0.1"` | `0.1` | 1 / 55 | false | false | -1 |

如果我们只拿 `1.5` 来测试，确实看不出加引号和不加引号有什么区别。但是换成 `0.1`，`scale` 怎么就变成 55 了？

我们直接把这两个数打印出来看下。后面的Java代码都可以放在 `DecimalDemo.main` 方法里。

```java
// 1.5 可以用二进制精确表示，0.1 只能取近似值。
System.out.println(new BigDecimal(1.5).toPlainString()); // 1.5
System.out.println(new BigDecimal(0.1).toPlainString());
// 0.1000000000000000055511151231257827021181583404541015625
```

不加引号的时候，Java会先把这个小数当作 `double`。`1.5` 用二进制可以精确表示，`0.1` 只能取近似值。`new BigDecimal(0.1)` 把这个近似值完整地转成了十进制，所以后面多了这么一串数字。它比我们用字符串传进去的 `"0.1"` 大了一点，`a.compareTo(b)` 自然就返回了 `-1`。

在C#中，[`decimal`](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types) 大约有 28～29 位十进制有效数字，[标度范围是 0～28](https://github.com/microsoft/referencesource/blob/main/mscorlib/system/decimal.cs)。Java中的 [`BigDecimal`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html) 支持任意精度，标度是 32 位有符号整数。即使 `BigDecimal` 能保留这么多位，前面用 `double` 计算时产生的误差也会一起保留下来。

比如在C#中我们写 `0.1m + 0.2m` 得到的是 `0.3m`，那Java中用 `BigDecimal.valueOf(0.1 + 0.2)` 呢？

```java
// 已有十进制文本，直接传字符串。已有整数 123，要缩放两位，可以指定标度。
System.out.println(new BigDecimal("1.230"));     // 1.230
System.out.println(BigDecimal.valueOf(123L, 2)); // 1.23

// 如果只能拿到 double，valueOf 按 Double.toString 的结果转换。
System.out.println(BigDecimal.valueOf(0.1));       // 0.1
System.out.println(BigDecimal.valueOf(0.1 + 0.2)); // 0.30000000000000004

// 先构造两个十进制数，再做加法。
System.out.println(new BigDecimal("0.1").add(new BigDecimal("0.2"))); // 0.3
```

看下这里的加号写在哪儿。调用 `valueOf` 之前，`0.1 + 0.2` 已经按 `double` 加完了。要得到 `0.3`，就跟最后一行一样，先把两个数转成 `BigDecimal` 再相加。

## 5. List 查找、去重和求和

比如C#中有这么一行代码 `list.Contains(a)`，翻译到Java的时候，我们把 `Contains` 的首字母改成小写就可以了吧？

大家可以回头看下第 2 节两段代码的最后一行。`list` 里面放的都是 `1.230`，我们拿 `1.23` 去查，C# 中的 [`List<decimal>.Contains`](https://github.com/microsoft/referencesource/blob/main/mscorlib/system/collections/generic/list.cs) 返回 `True`，Java 中的 [`List.contains`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html) 却返回了 `false`。

我们自己写判断的时候，知道要用 `compareTo`，但是 `contains` 里面用的还是 `equals`，`indexOf` 也是一样的。所以这里我们可以用 `anyMatch`，把比较条件自己写出来。

```java
// 沿用上面的 list，里面只有 b（1.230），用 a（1.23）查找。
System.out.println(list.indexOf(a)); // -1
System.out.println(list.stream().anyMatch(x -> x.compareTo(a) == 0)); // true

// 同时放入 1.23 和 1.230，默认去重会保留两个元素。
List<BigDecimal> values = List.of(a, b);
System.out.println(values.stream().distinct().count()); // 2

// 只统计不同的数值时，先去掉末尾的零，再去重。
long count = values.stream().map(BigDecimal::stripTrailingZeros).distinct().count();
System.out.println(count); // 1

// 对原列表求和，两个元素都会参与计算。
BigDecimal sum = values.stream().reduce(BigDecimal.ZERO, BigDecimal::add);
System.out.println(sum); // 2.460
```

去重也有同样的问题。在C#中引入 `System.Linq`，`new[] { 1.23m, 1.230m }.Distinct().Count()` 得到的是 1。Java中直接用 [`distinct()`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html#distinct()) 去重，这两个数都还在。要按数值去重，可以先用 `stripTrailingZeros()` 去掉小数末尾多余的零。

换成 `HashSet` 也一样，两个数都能放进去。用 `BigDecimal` 做 `HashMap` 的键，放进去的是 `1.230`，拿 `1.23` 去取也取不到。

可修改的 `List` 在调用 `remove(Object)` 的时候也是用 `equals` 判断的。不过大家如果直接拿上面的 `list` 来试，会报 `UnsupportedOperationException`，因为 `List.of` 创建的列表本身就不允许修改。

## 6. 除法和舍入

在C#中直接写 `1m / 3m` 就可以得到一个近似值。换成Java，写成 `BigDecimal.ONE.divide(BigDecimal.valueOf(3))`，运行的时候会报 `ArithmeticException`。因为 1 除以 3 除不尽，这个写法又要求返回精确的结果。

如果我们只给 `divide` 加上 `RoundingMode.HALF_UP`，还有一个地方要注意。拿前面的 `1.23` 和 `1.230` 分别除以 2 就能看出来。

下面的代码需要在文件开头加上 `import java.math.RoundingMode;`。

```java
// a 和 b 数值相同，标度分别为 2 和 3。
BigDecimal two = BigDecimal.valueOf(2);
System.out.println(a.divide(two, RoundingMode.HALF_UP)); // 0.62
System.out.println(b.divide(two, RoundingMode.HALF_UP)); // 0.615

// 需要固定的小数位数时，明确传入标度和舍入模式。
System.out.println(b.divide(two, 2, RoundingMode.HALF_UP)); // 0.62
System.out.println(BigDecimal.ONE.divide(BigDecimal.valueOf(3), 4, RoundingMode.HALF_UP)); // 0.3333
```

同样是除以 2，怎么一个结果是 `0.62`，另一个是 `0.615`？

因为我们只指定了怎么舍入，没指定保留几位小数。这个时候 `divide` 就沿用被除数的 `scale`。一个保留了两位，一个保留了三位。我们如果要求都保留两位，就像上面的 `b.divide(two, 2, RoundingMode.HALF_UP)` 一样，把小数位数也传进去。

另外，原来C#中用的是 [`Math.Round(x, 2)`](https://learn.microsoft.com/zh-cn/dotnet/api/system.math.round)，到了Java中直接写成 `x.setScale(2, RoundingMode.HALF_UP)`，结果也可能不一样。比如下面这两个数。

| C# | Java | `1.225` 保留两位 | `-1.225` 保留两位 |
| --- | --- | ---: | ---: |
| `Math.Round(x, 2)` | `x.setScale(2, RoundingMode.HALF_EVEN)` | 1.22 | -1.22 |
| `Math.Round(x, 2, MidpointRounding.AwayFromZero)` | `x.setScale(2, RoundingMode.HALF_UP)` | 1.23 | -1.23 |

`x` 是 `decimal` 的时候，C# 的 `Math.Round(x, 2)` 默认用的是 `ToEven`，刚好在中间的时候，保留的最后一位取偶数。所以 `1.225` 保留两位是 `1.22`，对应到Java中应该用 [`HALF_EVEN`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/RoundingMode.html)。原来指定了 `MidpointRounding.AwayFromZero` 的，才对应表里的 `HALF_UP`。

说到这里，有的同学可能会想，前面 `1.23` 和 `1.230` 用 `equals` 判断不相等，那我把两个数都保留两位小数再比较不就可以了？

这两个数确实可以。但是把 `1.230` 换成 `1.231` 再试下，舍入以后也是 `1.23`，这样本来不相等的两个数也相等了。

如果只允许补零或者去掉多余的零，可以用 `x.setScale(2, RoundingMode.UNNECESSARY)`。`1.230` 可以转成 `1.23`，`1.231` 就会报 `ArithmeticException`。如果只是想知道这两个数是不是相等，直接用 `compareTo` 就可以了。

[返回文章目录](../README.md#文章目录)
