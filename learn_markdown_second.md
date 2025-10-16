# 列表
## 无序列表
    - 第一项    `- 文本`
    + 第二项    `+ 文本`
    * 第三项    `* 文本`
> ***注意：建议统一使用`-`号使文档保持一致的标记方式，需注意`- / + / *`与文本之间有个空格***

## 有序列表
    1. 第一 `1. 文本`
    2. 第二 `2. 文本
    3. 第三 `3. 文本`
    4. 第三 `4. 文本`
    7. 第七 `7. 文本`
>**数字可以不连续哦，也可以从指定数字开始**

## 嵌套语句
### 无序嵌套
 - 水果
    - 苹果
        - 红苹果
        - 绿苹果
     - 香蕉   
     - 橙子

### 有序嵌套
1. 准备阶段
    1. 收集资料
    2. 制定计划
2. 执行阶段
    1. 开始实施
    2. 监控进度
3. 总结阶段

### 混合嵌套
1. 主要任务
    - 子任务A
    - 子任务B
        1. 详细步骤A
        2. 详细步骤B

***以上嵌套可以理解为for循环语句或者if条件判断语句嵌套，加缩进就可以进行嵌套（可以无限嵌套，但建议不超过3层）***

## 任务列表(复选框列表)
- [ ] 未完成的任务
- [x] 已完成的任务
- [ ] 另一个未完成的任务

- *以上的格式为 `- [ ] 文本`表示不勾选，`- [x]文本`表示勾选*
***注意: []内要加空格，`-(空格)[ ](空格)文本的形式`***

# 引用块
> 区块引用
> 菜鸡教程
> 学的不仅是技术，更是梦想

格式：`> 文本`,>后注意加空格
-下面是简化写法，效果是一样的
> 区块引用
菜鸡教程
学的不仅是技术，更是梦想

只在第一行写`> 文本`，下一行的文本自动会进入引入块

**注意：若是要退出引入块，只需换行后不写文本，即引入空的行，就可以将之后的文本退出引入块**

## 多级嵌套
> 最外层
> > 第一层嵌套
> > > 第二层嵌套

> `> `文本
    `> > `文本
    `> > >`文本
    等等

***区块中可以使用列表，列表中也可以使用区块，效果如下***

- 列表中使用区块
    > 菜鸡教程
        学的不仅是技术，更是梦想
- 第二项

> 区块中使用列表
    - 第一项
    - 第二项

***引用块内可以包含几乎所有Markdown元素，尽情发挥自己的创造力来编写文档吧***

### 代码区块
```C#
typedef struct
{
    enum ID;
    int a;
}name_struct;

```
> ***使用***
` ```(可选)(指定一种语言如C) `
代码
` ``` `

> 常用语言标识符列表(` ```可后接的语言标识 `)
javascript -->  js / JavaScript
python --> py / Python
html -->HTML
css --> CSS
sql --> SQL
json --> JSON
xml --> XML
yaml / yml --> YAML
bash / shell --> Shell
java --> Java
cpp / c++ --> C++
csharp / c# --> C#
php --> PHP
ruby / rb --> Ruby
go --> Go
rust --> Rust
typescript / ts --> TypeScript

# 链接
`[链接名称](链接地址)`或者`[链接名称](链接地址 "可选的标题")`

- 这是学习参考的教程链接[菜鸟教程](https://www.runoob.com/markdown/md-link.html "学无止境")

- markdown联系我： [发送邮件](mailto: example@email.com)
- 电话联系：[拨打电话](tel: +86-138-0013-800)

***以上效果是这样写的:***
- 这是学习参考的教程链接`[菜鸟教程](https://www.runoob.com/markdown/md-link.html "学无止境")`

- markdown联系我： `[发送邮件](mailto: example@email.com)`
- 电话联系：`[拨打电话](tel: +86-138-0013-800)`

# 图片
`![替代文字](图片路径)` 或 `![替代文字](图片路径 "图片标题")`

- 相对路径示例：
> `![项目截图](./images/screenshot.png)
![用户界面](../assets/ui-demo.jpg "用户界面演示")
![图标](images/icon.svg "应用图标")`

- 绝对路径示例：
> `![本地图片](/Users/username/Documents/image.png)
![系统截图](C：\Users\username\Pictures\screenshot.png)`

# 表格
|    表头    |    表头    |
|    :---:    |   :---:    |
| 单元格 | 单元格 |
| 单元格 | 单元格 |

***注意：表头和数据行之间必须有分隔线，分割线至少需要三个连字符`---`(连字符中间不能加空格)，两端的竖线是可选的，但建议保留以提高可读性，不需要严格对齐，但对齐后更美观***

## 对齐方式
- 我们可以设置表格的对齐方式(***连字符之间不要加空格***)：
- `---:`设置内容和标题栏居右对齐
- `:---`设置内容和标题栏居左对齐
- `:---:`设置内容和标题栏居中对齐

> 表格中可以加链接，可以加表情，但有些特殊符号要用引用来引出，防止被识别成指令内容

# 数学公式
> 基本语法结构：
命令：用反斜杠`\`开头
参数：用花括号`{}`包围
小标：使用` _`,如x_1
上标：使用`^`,如x^2
分组：用花括号将多个字符组合  ,   如x_{i+1}

> 常用的LaTeX命令：
\alpha    \beta    \gamma    (希腊字母)
\sum    \prod    \int    (求和，乘积，积分)
\frac{分子}{分母}    (分数)
\sqrt{表达式}    (平方根)
\sqrt[n]{表达式}    (n次根)

## 行内公式
- 文本中的变量 $x=5$ 和函数 $f(x)=x^2 + 2x +1$
- 命令格式为：`$x=5$` 和 `$f(x)=x^2+2x+1$`(公式里面加空格并不影响命令的识别，最后的效果都是一样的)

## 块级公式
$$ E=mc^2$$
$$\int_{-infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}$$

> 示例的命令为:
`$$ E=mc^2$$`
`$$\int_{-infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}$$`

## 多行公式
使用 align 环境创建多行对齐公式：
$$
\begin{align}
f(x) &= ax^2+bx+c \\
f'(x) &=2ax+b \\
f''(x) &=2a
\end{align}
$$

> 示例的命令为:
`$$`
`\begin{align}`
`f(x) &= ax^2+bx+c \\`
`f'(x) &=2ax+b \\`
`f''(x) &=2a`
`\end{align}`
`$$`

## 常用数学符号:(需配上`$`用)
加减乘除：+, -
分数：$\frac{a}{b}$    `$\frac{a}{b}$`
根号：$\sqrt{x}$,$\sqrt[n]{x}$  `$\sqrt{x}$` `$\sqrt[n]{x}$`
指数：$x^2$, $e^{i\pi} $  `$x^2$` `$e^{i\pi}$` 
等于：$=$  `$=$`
大小：$<$, $>$  `$<$` `$>$`   
约等于：$\approx$ ` $\approx$`
属于：$\in$ `$\in$`
包含：$\subset$ `$\subset$`
交并：$\cap$ `$\cap$`
空集：$\emptyset$ `$\emptyset$`
三角函数：$\sin{\theta}$, $\cos{\theta}$, $\tan{\theta}$ 
`$\sin{\theta}$` `$\cos{\theta}$` 
`$\tan{\theta}$`
对数：$\log{x}$,$ \ln{x}$  `$\log{x}$` `$ \ln{x}$`
极限：$\lim_{x \to 0}  x$  `$\lim_{x \to 0} x$`
求和：$\sum_{i=1}^{n}$ `$\sum_{i=1}^{n}$`
积分：$\int_{a}^{b}$  `$\int_{a}^{b}$`
无穷：$\infty$  `$\infty$`

## 希腊字母:
|希腊字母|希腊字母命令|希腊字母|希腊字母命令|
|:---:|:---:|:---:|:---:|
|$\alpha$| `$/alpha$`|$\nu$|`$\nu$`|
|$\beta$|`$\beta$`|o|`o`|
|$\gamma$|`$\gamma$`|$\pi$|`$\pi$`|
|$\delta$|`$\delta$`|$\rho$|`$\rho$`|
|$\epsilon$|`$\epsilon$`|$\sigma$|`$\sigma$`|
|$\theta$|`$\theta$`|$\tau$|`$\tau$`|
|$\lambda$|`$\lambda$`|$\phi$|`$\phi$`|
|$\mu$|`$\mu$`|$\omega$|`$\omega$`|

## 矩阵表示
$$
\begin{pmatrix}
a&b \\
c&d
\end{pmatrix}
$$

- 示例中的命令为：
`$$`
`\begin{pmatrix}`
`a&b \\`
`c&d`
`\end{pmatrix}`
`$$`

***不同类型的矩阵:***
$\begin{pmatrix} a & b \\ c & d \end{pmatrix}$
`$\begin{pmatrix} a & b \\ c & d \end{pmatrix}$`
$\begin{bmatrix} a & b \\ c & d \end{bmatrix}$
`$\begin{bmatrix} a & b \\ c & d \end{bmatrix}$`
$\begin{vmatrix} a & b \\ c & d \end{vmatrix}$
`$\begin{vmatrix} a & b \\ c & d \end{vmatrix}$`





