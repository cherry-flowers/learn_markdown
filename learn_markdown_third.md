# 图表绘制(只记录mermaid语法，兼容性最优)

## 流程图(flowchart)

```mermaid
graph TD
A[开始]-->B{条件判断}
B-->|Yes|C[执行操作A]
B-->|No|D[执行操作B]
C-->E[结束]
D-->E
```

- 上面示例的命令为
>` ```mermaid `

>`graph TD`

>`A[开始]-->B{条件判断}`

>`B-->|Yes|C[执行操作A]`

>`B-->|No|D[执行操作B]`

>`C-->E[结束]`

>`D-->E`

>` ``` `

> ***注意：***
- 流程图方向：

|方向|命令|方向|命令|
|:---:|:---:|:---:|:---:|
|从上到下|TD / TB|从下到上|BT|
|从右到左|RL|从左到右|LR|

- 节点形状：

|节点形状|命令|节点形状|命令|
|:---:|:---:|:---:|:---:|
|矩形|A[文本]|圆角矩形|A(文本)|
|菱形|A{文本}|圆形|A((文本))|
|旗帜形|A>文本]|NONE|NONE|

- 连接线类型：

|线类型|命令|线类型|命令|
|:---:|:---:|:---:|:---:|
|实线箭头|-->|虚线箭头|-.->|
|粗实线箭头|==>|实线|--|
|虚线|-.|NONE|NONE|

## 时序图(Sequence Diagram)
```mermaid
sequenceDiagram
participant A as 用户
participant B as 系统
participant C as 数据库
A->>B: 登录请求
B->>C: 验证用户信息
C-->>B: 返回验证结果
B-->>A: 登录成功/失败
```

- 示例的命令为:
>` ```mermaid `

>`sequenceDiagram`

>`participant A as 用户`

>`participant B as 系统`

>`participant C as 数据库`

>`A->>B: 登录请求`

>`B->>C: 验证用户信息`

>`C-->>B: 返回验证结果`

>`B-->>A: 登录成功/失败`

>` ``` `

- ***时序图语法要点***
- participant 定义参与者
- ->> 实线箭头
- -->> 虚线箭头
- note 添加注释

## 甘特图(有需求可以自行去了解)
## 饼图
```mermaid
pie
title 浏览器用户占比
"edge": 65
"Chrome": 15
"firefox": 7
"其他": 13
```
- 示例的命令为：

>` ``` `

>`pie`

>`title 浏览器市场份额`

>`"edge": 65`

>`"Chrome": 15`

>`"firefox": 7`

>`"其他": 13`

>` ``` `

# ***结语：本学习文档仅是记录学习markdown的过程和部分总结出来的经验，非常感谢菜鸟教程的教学文档，若有疑问，可上菜鸟教程查阅资料(https://www.runoob.com/markdown/md-draw.html)***