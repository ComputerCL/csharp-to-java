# C# 和 Java 中的枚举（enum）

在C#中我们使用枚举的时候，经常会把枚举转成 `int`，或者把 `int` 转成枚举。

比如 `1` 表示禁用，`2` 表示启用。在C#中我们直接写 `(Status)1` 就可以了。那在Java中写成 `Status.values()[1]` 可不可以呢？

## 1. 枚举和 int 互转

在C#中我们一般这么写，先把 1 转成枚举，然后再转回 `int`。

```csharp
using System;

enum Status
{
    Disabled = 1,
    Enabled = 2
}

class Program
{
    // 用数字 1 取到对应的枚举，再把这个枚举转回 int。
    static void Main()
    {
        // 这里的 1 就是我们定义枚举时给 Disabled 赋的值。
        Status status = (Status)1;
        Console.WriteLine(status);      // Disabled
        Console.WriteLine((int)status); // 1
    }
}
```

换成Java，我们先按原来的顺序把两个枚举值写上去，保存为 `EnumDemo.java`。

```java
enum Status {
    DISABLED,
    ENABLED
}

public class EnumDemo {
    /** 看下标为 1 的位置放的是哪个枚举，再打印它的序号。 */
    public static void main(String[] args) {
        // values() 返回的数组从 0 开始，所以下标 1 取到的是第二个元素。
        Status status = Status.values()[1];
        System.out.println(status);           // ENABLED
        System.out.println(status.ordinal()); // 1
    }
}
```

如果我们只看最后一行，两边打印出来的都是 `1`，好像没什么问题。大家再往上看一行，怎么禁用变成启用了？

C#的[枚举](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/builtin-types/enum)默认用 `int` 作为底层类型。我们不指定值的时候，第一个是 0，后面依次加 1。上面我们自己给 `Disabled` 赋了 1，所以 `(Status)1` 得到的就是 `Disabled`。

Java中 `Status.values()` 返回的是一个数组，后面跟的 `[1]` 是数组下标，取出来的当然就是第二个元素 `ENABLED`。再看下 [`ordinal()`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Enum.html#ordinal())，它返回的是枚举常量的声明顺序，从 0 开始算，排在第二个的 `ENABLED` 序号刚好就是 1。

那我取的时候减个 1，写成 `Status.values()[code - 1]` 总可以了吧？

就上面这两个值来说，确实可以。但是如果我们在中间加一个状态，原来传 2 取到的是启用，现在取到的就是新加的那个状态了。

## 2. Java中怎么给枚举赋值

我们在C#中可以直接写 `Disabled = 1`，Java中没有这种写法。不过Java的枚举是一个特殊的类，可以在里面定义字段、写构造方法。

比如我们把原来的数字放在 `code` 里面。把上面的 `EnumDemo.java` 换成下面这段代码再运行一下。

```java
enum Status {
    DISABLED(1),
    ENABLED(2);

    // 保留原来 C# 中定义的数值，和枚举声明的先后顺序无关。
    private final int code;

    /** 创建枚举常量时，把括号里传进来的数字保存下来。 */
    Status(int code) {
        this.code = code;
    }

    /** 返回当前枚举对应的数字，作用和前面 C# 中的 (int)status 一样。 */
    public int getCode() {
        return code;
    }

    /** 根据原来的数值查找枚举。没有定义这个值时，抛出异常。 */
    public static Status fromCode(int code) {
        // 比较自己定义的 code，哪怕调换两个枚举的位置也能找到。
        for (Status status : values()) {
            if (status.code == code) {
                return status;
            }
        }

        // 不认识的值单独报出来，避免把它当成某个已有状态。
        throw new IllegalArgumentException("未定义的状态值 " + code);
    }
}

public class EnumDemo {
    /** 同时打印枚举名称、自己定义的值和 Java 给的序号。 */
    public static void main(String[] args) {
        // 这次拿 1 去查 code，对应的就是禁用。
        Status status = Status.fromCode(1);
        System.out.println(status);           // DISABLED
        System.out.println(status.getCode()); // 1
        System.out.println(status.ordinal()); // 0
    }
}
```

大家可以把 `DISABLED(1)` 和 `ENABLED(2)` 的位置调换一下，再运行一次。最后一行从 0 变成了 1，前面两行都没变。

如果原来数据库里面存的是 1 和 2，那我们读出来就用 `fromCode`，写回去就用 `getCode`。这两个方法都是我们自己写的。比如这里传一个 3 进来，找不到对应的状态，我就直接抛了个异常。

顺便提一下，如果我们要把枚举全部取出来，C#的 [`Enum.GetValues(typeof(Status))`](https://learn.microsoft.com/en-us/dotnet/api/system.enum.getvalues) 按枚举值的无符号大小排序，Java的 [`Status.values()`](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.9.3) 按声明的先后顺序返回。

## 3. 判等和默认值

前面讲 [decimal](decimal.md) 的时候，我们说过在Java中不能直接用 `==` 来判断两个 `BigDecimal` 的数值是否相等。那枚举是不是也要改成 `equals` 呢？

这里跟C#一样，直接用 `==` 就可以了。第 3、4 节的代码分别接在前面C#的 `Main` 和第二段Java代码的 `main` 里。

```csharp
// status 是前面用 (Status)1 得到的值。
Console.WriteLine(status == Status.Disabled); // True

// 新建一个数组，不给第一个元素赋值，直接看下它的默认值。
Status[] items = new Status[1];
Console.WriteLine(items[0]); // 0
```

```java
// 两种方式拿到的都是同一个 DISABLED 对象。
System.out.println(status == Status.DISABLED);      // true
System.out.println(status.equals(Status.DISABLED)); // true

// 没有赋值的数组元素默认为 null。
Status[] items = new Status[1];
System.out.println(items[0]);                    // null
System.out.println(items[0] == Status.DISABLED); // false
```

Java中[每个枚举常量只有一个实例](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.9.1)。我们不管是直接写 `Status.DISABLED`，还是通过刚才的 `fromCode(1)` 去找，拿到的都是同一个对象。

再看下C#打印的 `0`。我们明明只定义了 1 和 2，这个 0 是哪里来的？

C#的枚举是值类型，`default(Status)` 就是 `(Status)0`。我们有没有定义 0，都不影响这个结果。要允许为空，可以写成 `Status?`。

Java的枚举是引用类型，没有赋初值的字段和数组元素默认是 [`null`](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.12.5)。所以最后一行用 `==` 判断没有问题，如果改成 `items[0].equals(Status.DISABLED)`，这里就会报 `NullPointerException`。

## 4. 字符串转枚举

在C#中我们经常会用 `Enum.TryParse`。下面这几行代码大家可以先看下，尤其是最后一次传进去的 `"3"`。

```csharp
// 传枚举名称或者数字字符串，都可以解析成 Disabled。
Status result;
Console.WriteLine(Enum.TryParse("Disabled", out result)); // True
Console.WriteLine(Enum.TryParse("1", out result));        // True
Console.WriteLine(result);                               // Disabled

// Status 中只定义了 1 和 2，再试一个没有定义的值。
Console.WriteLine(Enum.TryParse("3", out result));         // True
Console.WriteLine((int)result);                          // 3
Console.WriteLine(Enum.IsDefined(typeof(Status), result)); // False
```

这里有意思的地方就在于，我们在Java中自己写的 `fromCode(3)` 会报错，C#中用 `TryParse` 传个 `"3"` 进去，居然返回了 `True`。

因为 [`TryParse`](https://learn.microsoft.com/en-us/dotnet/api/system.enum.tryparse) 可以把 `"3"` 解析成底层的整数值 3，直接写 `(Status)3` 也不会报错。至于 `Status` 里面到底有没有定义 3，还得再用 `Enum.IsDefined` 判断一下。

在Java中我们可以用 `valueOf`，不过这里传的是枚举名称。

```java
// name() 取出声明时的名称，valueOf 再根据名称找到对应的枚举。
System.out.println(status.name());                      // DISABLED
System.out.println(Status.valueOf("DISABLED") == status); // true

// 如果拿到的是数字字符串，先转成 int，再调用自己写的 fromCode。
System.out.println(Status.fromCode(Integer.parseInt("1"))); // DISABLED
```

| 传进来的字符串 | C# 的 `Enum.TryParse` | Java 的 `Status.valueOf` |
| --- | --- | --- |
| `"Disabled"` | `True`，得到 `Disabled` | 抛出 `IllegalArgumentException` |
| `"DISABLED"` | `False` | 得到 `DISABLED` |
| `"1"` | `True`，得到 `Disabled` | 抛出 `IllegalArgumentException` |
| `"3"` | `True`，得到数值 3 | 抛出 `IllegalArgumentException` |

前两行刚好反了，因为我们在C#中写的是 `Disabled`，Java中写的是 `DISABLED`。C#可以用 `Enum.TryParse("DISABLED", true, out result)` 忽略大小写，Java的 [`valueOf`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Enum.html#valueOf(java.lang.Class,java.lang.String)) 要求名称完全一致。

比如原来的接口传过来的就是 `"Disabled"`，我们把Java的枚举名称改成了大写，接口传过来的内容可不会跟着我们一起改。这个时候就要保留原来的名称，或者自己做一下对应关系。

## 5. 一个变量表示多个枚举值

那我们是不是每次用完 `TryParse`，都要加个 `Enum.IsDefined` 判断一下？还是刚才那个 3，换个地方还真不能把它过滤掉。

比如在C#中我们用 [`[Flags]`](https://learn.microsoft.com/en-us/dotnet/api/system.flagsattribute) 表示读写权限。一般会给单个权限分别赋值为 1、2、4、8，大家可以看下为什么要跳过 3。下面两段代码可以单独运行。

```csharp
using System;

[Flags]
enum Permission
{
    None = 0,
    Read = 1,
    Write = 2
}

class Program
{
    // 把读和写组合到一起，再分别判断是否包含读和写。
    static void Main()
    {
        // 这里用的是按位或，1 和 2 组合以后得到 3。
        Permission p = Permission.Read | Permission.Write;
        Console.WriteLine((int)p);                     // 3
        Console.WriteLine(p.HasFlag(Permission.Read));  // True
        Console.WriteLine(p.HasFlag(Permission.Write)); // True

        // 没有单独定义值为 3 的成员。
        Console.WriteLine(Enum.IsDefined(typeof(Permission), p)); // False
    }
}
```

`Read` 是 1，`Write` 是 2，按位或以后 `1 | 2` 得到的就是 3。我们没有单独定义一个值为 3 的成员，所以 [`Enum.IsDefined`](https://learn.microsoft.com/en-us/dotnet/api/system.enum.isdefined) 返回 `False`。如果再加一个删除权限，给它赋值为 3，那怎么区分是有删除权限，还是同时有读和写的权限呢？所以这里下一个单独的权限要用 4。

Java中两个枚举常量不能直接用 `|` 组合。我们只是想知道有哪些权限的话，可以用 [`EnumSet`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/EnumSet.html)。

```java
import java.util.EnumSet;

enum Permission {
    READ(1), WRITE(2);

    // 每个权限占一位，沿用 C# 中的 1 和 2。
    final int bit;

    /** 把原来的权限值保存在对应的枚举常量中。 */
    Permission(int bit) {
        this.bit = bit;
    }
}

public class PermissionDemo {
    /** 把读和写放到同一个集合里，分别判断是否包含这两个权限。 */
    public static void main(String[] args) {
        // 组合权限用 of，判断单个权限用 contains。
        EnumSet<Permission> permissions = EnumSet.of(Permission.READ, Permission.WRITE);
        System.out.println(permissions.contains(Permission.READ));  // true
        System.out.println(permissions.contains(Permission.WRITE)); // true

        // 写回原来的整数字段时，把选中的权限按位或起来。
        int mask = 0;
        for (Permission permission : permissions) {
            mask |= permission.bit;
        }
        System.out.println(mask); // 3
    }
}
```

如果我们只是在Java代码里面判断有没有读权限，写到 `permissions.contains(Permission.READ)` 就可以了。后面那几行是为了把两个权限再转回原来的 3。

所以同样是从数据库里面读出来一个 3，放在前面的 `Status` 里面，我们要看有没有哪个状态的值等于 3。放在这里的 `Permission` 里面，我们要分别判断 `(mask & 1) != 0` 和 `(mask & 2) != 0`，看它包含哪几个权限。

[返回文章目录](../README.md#文章目录)
