

## 开始之前 - 认识Python

### Python是什么？
Python（读音：派森）是一种编程语言，就像你学的中文、英文一样，只不过它是用来和电脑交流的。你用Python告诉电脑做什么，电脑就帮你做。

### 为什么叫Python？
Python的意思是"蟒蛇"🐍，但它的名字其实来自一个英国喜剧节目，和蛇没关系。只是logo用了蛇的形象而已！

---

## 第一章：最最基础 - 认识代码的样子

### 1.1 第一个程序

```python
print("Hello World")
```

**单词解释：**
- `print` - 打印、输出的意思（读音：普润特）
- 这就像电脑的"喇叭"，你想说什么，就用print说出来

**符号说明：**
- `()` 小括号 - 叫做"圆括号"或"括号"，用来包住print要说的内容
- `""` 双引号 - 表示这是文字，电脑会原样输出

**练习1：让电脑说你的名字**
```python
print("我的名字是小明")  # 把小明改成你的名字
```

---

### 1.2 注释 - 给自己看的小纸条

```python
# 这是注释，电脑会忽略这行，只有人能看到
print("Hello")  # 这也是注释，可以写在代码后面
```

**符号说明：**
- `#` 井号 - 后面的内容都是注释，电脑不会执行
- 注释就像你在课本上做的笔记，只给自己看，不影响程序运行

**为什么需要注释？**
就像你写作业时会在旁边做笔记，提醒自己"这题考什么"。写代码时也需要注释，提醒自己或别人"这段代码是干什么的"。

---

## 第二章：标点符号大全 - Python的"语文规则"

### 2.1 各种括号的用法

#### 小括号 `()` - 最常用
```python
print("你好")           # 函数调用，必须用小括号
result = (10 + 5) * 2  # result: 结果，计算时表示优先级
```
**什么时候用小括号？**
1. 调用函数时：`print()`, `input()`, `len()`
2. 数学运算时表示先算：就像数学课学的先算括号里的
3. 元组（后面会学）

#### 方括号 `[]` - 列表专用
```python
shopping_list = ["苹果", "香蕉", "橙子"]  # shopping_list: 购物清单
first_item = shopping_list[0]  # first_item: 第一个物品
```
**什么时候用方括号？**
1. 创建列表（购物清单、成绩单等）
2. 访问列表中的某一项

#### 大括号 `{}` - 字典专用
```python
student = {"name": "小明", "age": 13}  # student: 学生, name: 姓名, age: 年龄
```
**什么时候用大括号？**
创建字典时（像通讯录，有名字对应信息）

---

### 2.2 冒号 `:` - 代码块的开始信号

```python
if score >= 60:      # if: 如果, score: 分数
    print("及格了")   # 注意这行往右缩进了
    print("真棒")     # 这行也缩进了
```

**冒号的规则：**
- 出现在 `if`、`for`、`while`、`def`、`class` 后面
- 冒号后面必须换行
- 换行后必须缩进（往右空4格）

**为什么要用冒号？**
就像你写作文分段，冒号告诉电脑"接下来的内容是一个整体"。比如：
```
如果下雨：（冒号）
    带雨伞（这是下雨要做的事）
    穿雨衣（这也是下雨要做的事）
```

---

### 2.3 引号的使用

#### 单引号 `'` 和双引号 `"` - 都是表示文字
```python
name = "小明"      # name: 名字
hobby = '打篮球'   
message = "他说'你好'"  # message: 消息，外双内单
```

**规则：**
- 单引号和双引号效果一样
- 但如果文字里有引号，就要内外不同
- 推荐：平时都用双引号 `"`

#### 三引号 `'''` 或 `"""` - 多行文字
```python
poem = """
床前明月光，
疑是地上霜。
"""
print(poem)
```

---

### 2.4 其他重要符号

```python
# 等号 = （赋值，不是数学里的等于）
age = 13          # age: 年龄，表示把13放进age这个盒子

# 双等号 == （判断是否相等）
if age == 13:     # 判断age是不是13
    print("13岁")

# 逗号 , （分隔多个东西）
print("姓名", "年龄", "成绩")  # 输出多个内容，用逗号分开

# 加号 + （连接文字或相加）
result = "我" + "爱" + "Python"  # result: 结果
total = 10 + 5    # total: 总数

# 点 . （访问方法或属性）
text = "hello"    # text: 文本
big_text = text.upper()  # upper: 大写，把文字变大写
```

---

## 第三章：缩进 - Python最特别的规则

### 3.1 什么是缩进？

**缩进就是行首的空格。**

```python
# 没有缩进（顶格写）
print("我是老大")

# 有缩进（空4格或按1次Tab键）
    print("我缩进了")
```

### 3.2 为什么需要缩进？

**Python用缩进表示代码的"层级关系"，就像写信的格式：**

```
亲爱的小明：（称呼顶格写）
    你好！（正文缩进）
    最近过得怎么样？（正文缩进）
    
    祝：（祝福语缩进）
        身体健康（更深的缩进）
        学习进步（更深的缩进）
```

**Python的缩进：**
```python
if hungry:         # hungry: 饥饿的，如果饿了（顶格）
    print("去吃饭")   # 这是"饿了"要做的事（缩进1层）
    if have_money:   # have_money: 有钱，如果有钱（缩进1层）
        print("去餐厅")  # 这是"有钱"要做的事（缩进2层）
```

### 3.3 缩进规则（重要！）

**必须缩进的情况：**
1. 冒号 `:` 后面的下一行
2. 同一层级要对齐

```python
# 正确示例
if score > 60:        # score: 分数
    print("及格")      # 缩进4格
    print("开心")      # 也缩进4格

# 错误示例（电脑会报错）
if score > 60:
print("及格")          # 忘记缩进，错误！
  print("开心")        # 缩进不对齐，错误！
```

**记忆方法：**
- 看到冒号 `:` 就知道下一行要缩进
- 一般缩进4个空格，或按1次Tab键
- 同一"家庭"的代码要对齐

**练习2：修正缩进错误**
```python
# 下面的代码有错误，请改正
if age > 12:       # age: 年龄
print("是中学生")   # 这行少了缩进
    print("要好好学习")  # 这行多了缩进
```

---

## 第四章：关键词大全 - Python的"专用词汇"

### 4.1 什么是关键词？

关键词是Python保留的特殊单词，有固定含义，**不能用来做变量名**。

### 4.2 输入输出关键词

#### `print` - 打印/输出
```python
print("你好")      # 在屏幕上显示"你好"
print(100)        # 显示数字100
print("年龄", 13)  # 可以同时输出多个，用逗号分开
```

#### `input` - 输入/接收
```python
name = input("请输入你的名字：")  # name: 名字
print("你好", name)
```

**解释：**
- `input()` 会让程序暂停，等你输入内容并按回车
- 输入的内容会保存到变量里

---

### 4.3 条件判断关键词

#### `if` - 如果
```python
age = 13       # age: 年龄
if age >= 12:  # 如果年龄大于等于12
    print("是中学生")
```

#### `elif` - 否则如果（else if的缩写）
```python
score = 85     # score: 分数
if score >= 90:
    print("优秀")
elif score >= 60:  # 否则如果大于等于60
    print("及格")
```

#### `else` - 否则
```python
weather = "晴天"  # weather: 天气
if weather == "下雨":
    print("带雨伞")
else:              # 否则（不下雨）
    print("不用带伞")
```

**完整例子：**
```python
temperature = 25  # temperature: 温度

if temperature > 35:
    print("太热了")
elif temperature > 25:
    print("有点热")
elif temperature > 15:
    print("刚刚好")
else:
    print("有点冷")
```

---

### 4.4 逻辑关键词

#### `and` - 并且（两个条件都要满足）
```python
age = 13               # age: 年龄
finished_homework = True  # finished_homework: 完成作业

# 年龄大于12 并且 作业完成了
if age > 12 and finished_homework:
    print("可以玩游戏")
```

#### `or` - 或者（满足一个就行）
```python
day = "周六"  # day: 日子

# 是周六 或者 是周日
if day == "周六" or day == "周日":
    print("是周末，可以休息")
```

#### `not` - 不是/否定
```python
raining = False  # raining: 下雨（False表示没下雨）

# 如果不下雨
if not raining:
    print("可以出去玩")
```

#### `in` - 在...里面
```python
fruits = ["苹果", "香蕉", "橙子"]  # fruits: 水果

# 如果"苹果"在水果清单里
if "苹果" in fruits:
    print("有苹果")
```

---

### 4.5 循环关键词

#### `for` - 为了/遍历（每个都要处理）
```python
# 打印1到5
for i in range(1, 6):  # i 是临时变量，range: 范围
    print(i)
    
# 遍历列表
fruits = ["苹果", "香蕉", "橙子"]  # fruits: 水果
for fruit in fruits:    # fruit: 水果（单数）
    print("我喜欢", fruit)
```

**解释：**
- `for` 循环会自动取出每一项
- `range(1, 6)` 生成 1, 2, 3, 4, 5（不包括6）

#### `while` - 当...的时候（满足条件就一直做）
```python
count = 1  # count: 计数

while count <= 5:  # 当count小于等于5时
    print(count)
    count = count + 1  # 每次加1
```

#### `break` - 打断/跳出循环
```python
for i in range(1, 11):
    if i == 5:
        break  # 遇到5就停止循环
    print(i)
# 只会打印1, 2, 3, 4
```

#### `continue` - 继续/跳过这次
```python
for i in range(1, 6):
    if i == 3:
        continue  # 跳过3
    print(i)
# 会打印1, 2, 4, 5（跳过了3）
```

---

### 4.6 函数相关关键词

#### `def` - 定义（define的缩写）
```python
def say_hello():  # 定义一个叫say_hello的函数
    print("你好")
    
say_hello()  # 调用函数
```

#### `return` - 返回
```python
def add(a, b):     # add: 加法
    result = a + b  # result: 结果
    return result   # 返回结果
    
total = add(10, 5)  # total: 总数，接收返回值
print(total)        # 输出15
```

**解释：**
- `return` 把结果返回给调用者
- 函数遇到 `return` 就结束

#### `pass` - 占位符（什么都不做）
```python
def do_nothing():  # 定义函数但还没想好写什么
    pass           # 先用pass占位，防止报错
```

---

### 4.7 导入相关关键词

#### `import` - 导入/引入（把工具箱拿来用）
```python
import random      # random: 随机，导入随机数模块

number = random.randint(1, 10)  # randint: 随机整数
print(number)
```

#### `from...import` - 从...导入（只拿需要的工具）
```python
from random import randint  # 只导入randint这个工具

number = randint(1, 10)  # 可以直接用，不用写random.
print(number)
```

#### `as` - 作为/取别名（给工具起个简单的名字）
```python
import random as rd  # 把random简写成rd

number = rd.randint(1, 10)
print(number)
```

---

### 4.8 类相关关键词

#### `class` - 类（创建一个模板）
```python
class Student:     # Student: 学生，定义学生类
    def __init__(self, name):  # __init__: 初始化
        self.name = name  # self: 自己，name: 姓名
        
xiaoming = Student("小明")  # 创建一个学生对象
```

---

### 4.9 其他重要关键词

#### `True` 和 `False` - 真和假
```python
is_student = True   # is_student: 是学生吗？真的
is_teacher = False  # is_teacher: 是老师吗？假的

if is_student:      # True不用写== True
    print("我是学生")
```

#### `None` - 空/什么都没有
```python
result = None  # result: 结果，表示还没有结果
```

#### `is` - 判断是不是同一个东西
```python
a = None
if a is None:  # 判断a是不是None
    print("a是空的")
```

---

### 4.10 关键词总表（记不住就查这里）

| 关键词 | 中文意思 | 用途 | 例子 |
|--------|---------|------|------|
| `print` | 打印 | 输出内容 | `print("你好")` |
| `input` | 输入 | 接收输入 | `name = input()` |
| `if` | 如果 | 条件判断 | `if age > 12:` |
| `elif` | 否则如果 | 多条件判断 | `elif age > 6:` |
| `else` | 否则 | 其他情况 | `else:` |
| `for` | 对于/遍历 | 循环每一项 | `for i in range(5):` |
| `while` | 当...时 | 条件循环 | `while count < 10:` |
| `break` | 打断 | 跳出循环 | `break` |
| `continue` | 继续 | 跳过本次 | `continue` |
| `def` | 定义 | 定义函数 | `def say_hi():` |
| `return` | 返回 | 返回结果 | `return result` |
| `import` | 导入 | 导入模块 | `import random` |
| `from` | 从 | 指定导入源 | `from random import` |
| `as` | 作为 | 取别名 | `import random as rd` |
| `class` | 类 | 定义类 | `class Student:` |
| `and` | 并且 | 逻辑与 | `if a and b:` |
| `or` | 或者 | 逻辑或 | `if a or b:` |
| `not` | 不是 | 逻辑非 | `if not a:` |
| `in` | 在...里 | 成员判断 | `if "a" in list:` |
| `True` | 真 | 布尔值真 | `is_ok = True` |
| `False` | 假 | 布尔值假 | `is_ok = False` |
| `None` | 空 | 空值 | `result = None` |
| `is` | 是 | 身份判断 | `if a is None:` |
| `pass` | 通过 | 占位符 | `pass` |

---

## 第五章：变量 - 给数据贴标签

### 5.1 什么是变量？

**变量就像贴了标签的盒子**，你可以往里面放东西，也可以随时换掉里面的东西。

```python
age = 13  # age: 年龄，创建一个叫"年龄"的盒子，放入13
```

### 5.2 变量命名规则（必须遵守）

**可以用的字符：**
- 英文字母（a-z, A-Z）
- 数字（0-9）但不能开头
- 下划线（_）

```python
# 正确的变量名
name = "小明"        # name: 名字
age_13 = 13         # 可以用下划线和数字
student_1 = "张三"   # student: 学生
_secret = "密码"     # 可以用下划线开头

# 错误的变量名（会报错）
1st_place = "第一名"  # 不能以数字开头
my-age = 13         # 不能用减号
my age = 13         # 不能有空格
class = "一班"       # 不能用关键词
```

**命名建议：**
1. 用小写字母
2. 多个单词用下划线分开
3. 名字要有意义

```python
# 好的命名
student_name = "小明"    # student_name: 学生姓名
total_score = 95         # total_score: 总分
is_passed = True         # is_passed: 是否及格

# 不好的命名（虽然不报错，但看不懂）
a = "小明"
x = 95
b = True
```

---

### 5.3 数据类型 - 盒子里能装什么？

#### 整数（int）- 完整的数字
```python
age = 13           # age: 年龄
score = 95         # score: 分数
year = 2025        # year: 年份
temperature = -5   # temperature: 温度，可以是负数
```

#### 小数（float）- 带小数点的数字
```python
height = 1.65      # height: 身高（米）
price = 9.9        # price: 价格（元）
pi = 3.14          # pi: 圆周率
```

#### 字符串（str）- 文字
```python
name = "小明"           # name: 姓名
message = "你好呀"      # message: 消息
empty = ""             # empty: 空的，空字符串
multi = "第一行\n第二行"  # \n表示换行
```

#### 布尔值（bool）- 真或假
```python
is_student = True      # is_student: 是学生吗
is_raining = False     # is_raining: 下雨了吗
passed_exam = True     # passed_exam: 通过考试了吗
```

**记忆方法：**
- int（整数） - integer的缩写
- float（浮点数/小数） - 浮动的点
- str（字符串） - string的缩写
- bool（布尔） - Boolean的缩写

---

### 5.4 查看和转换类型

```python
# 查看类型
age = 13
print(type(age))  # type: 类型，输出：<class 'int'>

# 转换类型
number_str = "123"           # number_str: 数字字符串
number_int = int(number_str)  # 转成整数
print(number_int + 1)        # 输出124

age_int = 13
age_str = str(age_int)       # 转成字符串
print("我" + age_str + "岁")   # 字符串可以用+连接

price_float = float("9.9")   # 转成小数
```

**练习3：类型转换练习**
```python
# 用户输入的都是字符串，要转成数字才能计算
num1 = input("输入第一个数字：")
num2 = input("输入第二个数字：")

# 转成整数再相加
total = int(num1) + int(num2)  # total: 总数
print("总和是：", total)
```

---

## 第六章：运算符 - 让电脑算数学题

### 6.1 算术运算符

```python
a = 10
b = 3

print(a + b)   # 加法：13
print(a - b)   # 减法：7
print(a * b)   # 乘法：30 （星号表示乘）
print(a / b)   # 除法：3.333... （结果是小数）
print(a // b)  # 整除：3 （只要整数部分）
print(a % b)   # 取余数：1 （10除以3余1）
print(a ** b)  # 幂运算：1000 （10的3次方）
```

**记忆方法：**
- `+` `-` 和数学一样
- `*` 星号是乘号（因为×容易混淆）
- `/` 斜杠是除号
- `//` 两个斜杠是整除
- `%` 百分号取余数
- `**` 两个星号是次方

**实际例子：**
```python
# 买东西算钱
chips = 5      # chips: 薯片
drink = 3      # drink: 饮料
quantity = 2   # quantity: 数量

total = (chips + drink) * quantity  # total: 总计
print("总共要付：", total, "元")  # 输出：16元

# 判断奇数偶数
number = 7     # number: 数字
if number % 2 == 0:  # 除以2余数是0就是偶数
    print("偶数")
else:
    print("奇数")
```

---

### 6.2 比较运算符

```python
a = 10
b = 5

print(a > b)   # 大于：True
print(a < b)   # 小于：False
print(a >= b)  # 大于等于：True
print(a <= b)  # 小于等于：False
print(a == b)  # 等于：False （两个等号！）
print(a != b)  # 不等于：True
```

**注意：**
- `=` 是赋值（把右边的值放进左边）
- `==` 是判断相等（两个等号）

```python
# 错误示例
if age = 13:  # 错误！应该用==

# 正确示例
if age == 13:  # 正确！判断是否等于13
    print("13岁")
```

---

### 6.3 赋值运算符（简写）

```python
score = 80    # score: 分数

# 加上10分
score = score + 10  # 完整写法
score += 10         # 简写，效果一样

# 其他简写
score -= 5   # score = score - 5
score *= 2   # score = score * 2
score /= 2   # score = score / 2
```

**练习4：计算器**
```python
# 制作一个简单计算器
num1 = int(input("输入第一个数："))
num2 = int(input("输入第二个数："))

print("加法结果：", num1 + num2)
print("减法结果：", num1 - num2)
print("乘法结果：", num1 * num2)
print("除法结果：", num1 / num2)
```

---

## 第七章：条件判断 - 让程序做选择

### 7.1 if语句 - 如果...就...

**格式（必须遵守）：**
1. `if` 后面跟条件
2. 条件后面加冒号 `:`
3. 下一行必须缩进

```python
age = 13  # age: 年龄

if age >= 12:          # 如果年龄大于等于12
    print("你是中学生")   # 缩进4格
    print("要好好学习")   # 同样缩进4格
```

**实际例子：**
```python
# 判断能否看电影
movie_rating = "PG-13"  # movie_rating: 电影分级
user_age = 15           # user_age: 用户年龄

if user_age >= 13:
    print("可以看这部电影")
    print("祝观影愉快！")
```

---

### 7.2 if-else - 如果...否则...

```python
score = 85  # score: 分数

if score >= 60:
    print("及格了")
else:              # 否则（小于60）
    print("不及格")
    print("要加油哦")
```

**实际例子：**
```python
# 判断天气决定活动
weather = "晴天"  # weather: 天气

if weather == "晴天":
    print("去户外玩")
else:
    print("在家看书")
```

---

### 7.3 if-elif-else - 多个条件

```python
score = 85  # score: 分数

if score >= 90:
    print("优秀 🌟")
elif score >= 80:      # 否则如果大于等于80
    print("良好 👍")
elif score >= 60:
    print("及格 😊")
else:                  # 以上都不满足
    print("不及格 💪")
```

**流程图理解：**
```
开始
  ↓
分数>=90？ --是--> 优秀
  ↓ 否
分数>=80？ --是--> 良好
  ↓ 否
分数>=60？ --是--> 及格
  ↓ 否
不及格
```

**实际例子：BMI计算器**
```python
# BMI = 体重(kg) / 身高(m)²
weight = 50     # weight: 体重
height = 1.65   # height: 身高

bmi = weight / (height ** 2)  # bmi: 身体质量指数

print("你的BMI是：", round(bmi, 2))  # round: 四舍五入，保留2位小数

if bmi < 18.5:
    print("偏瘦，要多吃点")
elif bmi < 24:
    print("正常，保持住")
elif bmi < 28:
    print("偏胖，要注意饮食")
else:
    print("肥胖，要减肥了")
```

---

### 7.4 嵌套条件 - 条件里面还有条件

```python
age = 15             # age: 年龄
has_ticket = True    # has_ticket: 有票吗

if age >= 12:                    # 第一层：判断年龄
    print("年龄符合")
    if has_ticket:               # 第二层：判断是否有票
        print("可以入场")
    else:
        print("需要买票")
else:
    print("年龄不够")
```

**理解嵌套：**就像俄罗斯套娃，一层套一层：
```
如果年龄够：
    如果有票：
        入场
    否则：
        买票
否则：
    不能入场
```

**练习5：红绿灯系统**
```python
light = "绿灯"     # light: 灯光
has_car = True    # has_car: 有车吗

# 请完成代码
if light == "红灯":
    print("停车等待")
elif light == "黄灯":
    print("减速慢行")
else:  # 绿灯
    if has_car:
        print("注意避让")
    print("可以通行")
```

---

## 第八章：循环 - 让电脑做重复的事

### 8.1 为什么需要循环？

**不用循环的写法：**
```python
print("第1遍")
print("第2遍")
print("第3遍")
print("第4遍")
print("第5遍")
# 如果要100遍，得写100行！
```

**用循环的写法：**
```python
for i in range(1, 6):  # i: 计数变量，range: 范围
    print("第", i, "遍")
# 只要2行就搞定！
```

---

### 8.2 for循环 - 指定次数的循环

**基本格式：**
```python
for 变量 in 范围:
    要重复的代码
```

**range()函数详解：**
```python
# range(结束)：从0开始
for i in range(5):
    print(i)  # 输出：0, 1, 2, 3, 4

# range(开始, 结束)：指定开始和结束
for i in range(1, 6):
    print(i)  # 输出：1, 2, 3, 4, 5（不包括6）

# range(开始, 结束, 步长)：指定间隔
for i in range(0, 11, 2):
    print(i)  # 输出：0, 2, 4, 6, 8, 10（每次跳2个）
```

**实际例子：**
```python
# 打印乘法表
number = 5  # number: 数字
for i in range(1, 11):
    result = number * i  # result: 结果
    print(f"{number} × {i} = {result}")
```

**练习6：倒计时**
```python
# 从10倒数到1
for i in range(10, 0, -1):  # 步长是-1，表示倒着数
    print(i)
print("发射！🚀")
```

---

### 8.3 while循环 - 条件循环

**基本格式：**
```python
while 条件:
    要重复的代码
```

**和for的区别：**
- `for`：知道要重复多少次
- `while`：不知道要重复多少次，只知道什么时候停

```python
# 猜数字游戏
secret = 7      # secret: 秘密数字
guess = 0       # guess: 猜测

while guess != secret:  # 当猜的不对时，一直循环
    guess = int(input("猜一个1-10的数字："))
    
    if guess < secret:
        print("太小了")
    elif guess > secret:
        print("太大了")
    else:
        print("猜对了！🎉")
```

**实际例子：输入验证**
```python
# 要求输入正数
number = -1  # number: 数字

while number < 0:  # 当输入的是负数时
    number = int(input("请输入一个正数："))
    if number < 0:
        print("错误！必须是正数")

print("你输入的是：", number)
```

---

### 8.4 break - 提前结束循环

```python
# 找到第一个能被7整除的数就停止
for i in range(1, 101):
    if i % 7 == 0:  # 能被7整除
        print("找到了：", i)
        break  # 跳出循环
        
# 输出：找到了：7
```

**实际例子：密码验证**
```python
password = "abc123"  # password: 密码
attempts = 3         # attempts: 尝试次数

for i in range(attempts):
    user_input = input("请输入密码：")  # user_input: 用户输入
    
    if user_input == password:
        print("密码正确！")
        break  # 密码对了就退出
    else:
        remaining = attempts - i - 1  # remaining: 剩余次数
        print(f"密码错误！还有{remaining}次机会")
```

---

### 8.5 continue - 跳过本次循环

```python
# 打印1-10中的奇数
for i in range(1, 11):
    if i % 2 == 0:  # 如果是偶数
        continue    # 跳过，不执行下面的代码
    print(i)        # 只有奇数才会执行这里

# 输出：1, 3, 5, 7, 9
```

**break和continue的区别：**
- `break`：直接结束整个循环
- `continue`：只跳过这一次，继续下一次

```python
# 对比
print("=== break示例 ===")
for i in range(1, 6):
    if i == 3:
        break  # 遇到3就停止
    print(i)
# 输出：1, 2

print("=== continue示例 ===")
for i in range(1, 6):
    if i == 3:
        continue  # 遇到3就跳过
    print(i)
# 输出：1, 2, 4, 5
```

---

### 8.6 循环嵌套 - 循环里面还有循环

```python
# 打印图案
for i in range(1, 4):      # 外层循环：控制行数
    for j in range(1, 4):  # 内层循环：控制列数
        print("*", end="")  # end="": 不换行
    print()  # 每行结束后换行

# 输出：
# ***
# ***
# ***
```

**实际例子：九九乘法表**
```python
for i in range(1, 10):          # i: 行（被乘数）
    for j in range(1, i + 1):   # j: 列（乘数）
        result = i * j          # result: 结果
        print(f"{j}×{i}={result}", end="\t")  # \t: 制表符（对齐）
    print()  # 换行

# 输出：
# 1×1=1
# 1×2=2  2×2=4
# 1×3=3  2×3=6  3×3=9
# ...
```

**练习7：打印图案**
```python
# 打印直角三角形
# *
# **
# ***
# ****
# *****

for i in range(1, 6):
    for j in range(i):  # 第i行打印i个星星
        print("*", end="")
    print()
```

---

## 第九章：列表 - 装多个东西的盒子

### 9.1 什么是列表？

列表就像一个**购物清单**，可以装很多东西，而且每个东西有自己的位置。

```python
# 创建列表：用方括号[]
fruits = ["苹果", "香蕉", "橙子"]  # fruits: 水果

# 空列表
empty_list = []  # empty_list: 空列表
```

---

### 9.2 访问列表元素 - 取出某个东西

**重要：列表的位置从0开始数！**

```python
fruits = ["苹果", "香蕉", "橙子", "葡萄"]
#         0      1      2      3    <- 这是位置（索引）

# 访问元素
print(fruits[0])   # 第1个：苹果
print(fruits[1])   # 第2个：香蕉
print(fruits[3])   # 第4个：葡萄

# 倒着数（负数索引）
print(fruits[-1])  # 最后1个：葡萄
print(fruits[-2])  # 倒数第2个：橙子
```

**为什么从0开始？**
程序员的习惯，就像楼层：
- 英国：Ground Floor(0层), First Floor(1层)
- Python：第0个，第1个，第2个...

---

### 9.3 修改列表

```python
shopping_list = ["苹果", "牛奶", "面包"]  # shopping_list: 购物清单

# 修改某个元素
shopping_list[1] = "酸奶"  # 把"牛奶"改成"酸奶"
print(shopping_list)  # ['苹果', '酸奶', '面包']

# 添加元素：append()
shopping_list.append("鸡蛋")  # append: 追加，在末尾添加
print(shopping_list)  # ['苹果', '酸奶', '面包', '鸡蛋']

# 插入元素：insert(位置, 内容)
shopping_list.insert(1, "香蕉")  # insert: 插入，在位置1插入
print(shopping_list)  # ['苹果', '香蕉', '酸奶', '面包', '鸡蛋']

# 删除元素：remove()
shopping_list.remove("面包")  # remove: 移除，删除指定内容
print(shopping_list)  # ['苹果', '香蕉', '酸奶', '鸡蛋']

# 删除指定位置：del
del shopping_list[0]  # del: 删除，删除位置0
print(shopping_list)  # ['香蕉', '酸奶', '鸡蛋']

# 取出最后一个：pop()
last_item = shopping_list.pop()  # pop: 弹出，取出最后一个
print(last_item)      # 鸡蛋
print(shopping_list)  # ['香蕉', '酸奶']
```

---

### 9.4 列表常用操作

```python
numbers = [3, 1, 4, 1, 5, 9, 2, 6]  # numbers: 数字

# 长度：len()
print(len(numbers))  # len: length长度，输出：8

# 排序：sort()
numbers.sort()  # sort: 排序，从小到大
print(numbers)  # [1, 1, 2, 3, 4, 5, 6, 9]

# 反转：reverse()
numbers.reverse()  # reverse: 反转
print(numbers)  # [9, 6, 5, 4, 3, 2, 1, 1]

# 最大值、最小值、总和
print(max(numbers))  # max: 最大，输出：9
print(min(numbers))  # min: 最小，输出：1
print(sum(numbers))  # sum: 求和，输出：31

# 计数：count()
print(numbers.count(1))  # count: 计数，1出现了几次：2

# 查找位置：index()
print(numbers.index(5))  # index: 索引，5在哪个位置：2
```

---

### 9.5 遍历列表 - 处理每个元素

```python
fruits = ["苹果", "香蕉", "橙子"]  # fruits: 水果

# 方法1：直接遍历
for fruit in fruits:  # fruit: 水果（单数）
    print("我喜欢", fruit)

# 方法2：通过索引遍历
for i in range(len(fruits)):
    print(f"第{i+1}个水果是：{fruits[i]}")

# 方法3：同时获取索引和元素
for index, fruit in enumerate(fruits):  # enumerate: 枚举
    print(f"{index}: {fruit}")
# 输出：
# 0: 苹果
# 1: 香蕉
# 2: 橙子
```

---

### 9.6 列表切片 - 取一部分

```python
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

# 切片格式：[开始:结束]（不包括结束位置）
print(numbers[2:5])   # [2, 3, 4]（位置2到4）
print(numbers[:3])    # [0, 1, 2]（从开头到2）
print(numbers[7:])    # [7, 8, 9]（从7到结尾）
print(numbers[:])     # 全部复制

# 带步长：[开始:结束:步长]
print(numbers[::2])   # [0, 2, 4, 6, 8]（每隔1个取1个）
print(numbers[::-1])  # [9, 8, 7, ...0]（倒序）
```

**练习8：成绩统计**
```python
scores = [85, 92, 78, 90, 88, 76, 95, 89, 82, 91]  # scores: 分数

# 1. 计算平均分
average = sum(scores) / len(scores)  # average: 平均数
print("平均分：", round(average, 2))

# 2. 找出最高分和最低分
highest = max(scores)  # highest: 最高的
lowest = min(scores)   # lowest: 最低的
print("最高分：", highest)
print("最低分：", lowest)

# 3. 统计90分以上的人数
excellent = 0  # excellent: 优秀的
for score in scores:
    if score >= 90:
        excellent += 1
print("优秀人数：", excellent)

# 4. 对分数排序
scores.sort(reverse=True)  # reverse: 反转，从大到小
print("分数排名：", scores[:5])  # 只显示前5名
```

---

## 第十章：字符串 - 文字的魔法

### 10.1 字符串基础

```python
# 创建字符串
message = "Hello"      # message: 消息
name = '小明'          # 单引号也可以
poem = """
床前明月光，
疑是地上霜。
"""  # 三引号可以多行

# 字符串就像列表，也有位置
text = "Python"  # text: 文本
print(text[0])   # P
print(text[-1])  # n
print(text[1:4]) # yth
```

---

### 10.2 字符串拼接

```python
# 用 + 连接
first_name = "张"    # first_name: 名
last_name = "三"     # last_name: 姓
full_name = first_name + last_name  # full_name: 全名
print(full_name)  # 张三

# 用 * 重复
print("哈" * 5)  # 哈哈哈哈哈

# 字符串和数字不能直接连接
age = 13
# print("我" + age + "岁")  # 错误！
print("我" + str(age) + "岁")  # 正确！要转成字符串
```

---

### 10.3 字符串格式化 - 插入变量

**方法1：f-string（最推荐！）**
```python
name = "小明"  # name: 名字
age = 13       # age: 年龄
score = 95.5   # score: 分数

# 在字符串前加f，用{}插入变量
message = f"{name}今年{age}岁，考了{score}分"
print(message)  # 小明今年13岁，考了95.5分

# 可以在{}里计算
print(f"明年{age+1}岁")  # 明年14岁
```

**方法2：format()方法**
```python
message = "{}今年{}岁".format(name, age)
print(message)
```

**方法3：%格式化（旧方法）**
```python
message = "%s今年%d岁" % (name, age)
print(message)
```

---

### 10.4 字符串方法

```python
text = "Hello Python"  # text: 文本

# 转大写/小写
print(text.upper())  # upper: 大写，HELLO PYTHON
print(text.lower())  # lower: 小写，hello python

# 首字母大写
print(text.title())  # title: 标题，Hello Python
print(text.capitalize())  # capitalize: 首字母大写，Hello python

# 替换
new_text = text.replace("Python", "World")  # replace: 替换
print(new_text)  # Hello World

# 分割成列表
words = text.split(" ")  # split: 分割，按空格分割
print(words)  # ['Hello', 'Python']

# 去除空格
messy = "  空格太多  "  # messy: 凌乱的
clean = messy.strip()   # strip: 剥离，去除两端空格
print(clean)  # "空格太多"

# 查找
print(text.find("Python"))  # find: 查找，返回位置：6
print(text.find("Java"))    # 找不到返回-1

# 判断
print(text.startswith("Hello"))  # startswith: 以...开头，True
print(text.endswith("Python"))   # endswith: 以...结尾，True
print("123".isdigit())  # isdigit: 是数字吗，True
print("abc".isalpha())  # isalpha: 是字母吗，True
```

---

### 10.5 转义字符 - 特殊字符

```python
# \n - 换行
print("第一行\n第二行")

# \t - 制表符（Tab键，对齐用）
print("姓名\t年龄\t成绩")
print("小明\t13\t95")
print("小红\t14\t88")

# \\ - 反斜杠本身
print("路径：C:\\Users\\Desktop")

# \' - 单引号
print('他说\'你好\'')

# \" - 双引号
print("他说\"你好\"")
```

**制表符的实际用途：**
就像Word里按Tab键，让文字对齐：
```python
print("商品\t\t价格\t数量")
print("苹果\t\t5元\t3个")
print("香蕉\t\t3元\t5个")
print("橙子\t\t4元\t2个")

# 输出：
# 商品		价格	数量
# 苹果		5元	3个
# 香蕉		3元	5个
# 橙子		4元	2个
```

**练习9：格式化输出**
```python
# 打印学生信息表
students = [
    {"name": "小明", "age": 13, "score": 95},
    {"name": "小红", "age": 14, "score": 88},
    {"name": "小刚", "age": 13, "score": 92}
]

print("姓名\t年龄\t成绩")
print("-" * 20)
for student in students:
    print(f"{student['name']}\t{student['age']}\t{student['score']}")
```

---

## 第十一章：字典 - 带标签的盒子

### 11.1 什么是字典？

字典就像**通讯录**，通过"名字"找到对应的"信息"。

```python
# 创建字典：用大括号{}，格式是 键:值
student = {
    "name": "小明",      # name: 名字
    "age": 13,          # age: 年龄
    "grade": "初一",     # grade: 年级
    "score": 95         # score: 分数
}

# 空字典
empty_dict = {}  # empty_dict: 空字典
```

**字典 vs 列表：**
- 列表：用数字找东西（第0个、第1个...）
- 字典：用名字找东西（"name"、"age"...）

---

### 11.2 访问和修改字典

```python
student = {"name": "小明", "age": 13, "score": 95}

# 访问值
print(student["name"])   # 小明
print(student["age"])    # 13

# 修改值
student["age"] = 14      # 把年龄改成14
print(student["age"])    # 14

# 添加新键值对
student["class"] = "一班"  # class: 班级，添加新项
print(student)

# 删除键值对
del student["score"]     # 删除分数
print(student)

# 安全访问：get()
print(student.get("name"))     # 小明
print(student.get("hobby"))    # None（不存在返回None）
print(student.get("hobby", "没有"))  # 没有（可以指定默认值）
```

---

### 11.3 字典方法

```python
student = {"name": "小明", "age": 13, "score": 95}

# 获取所有键
keys = student.keys()  # keys: 键
print(keys)  # dict_keys(['name', 'age', 'score'])

# 获取所有值
values = student.values()  # values: 值
print(values)  # dict_values(['小明', 13, 95])

# 获取所有键值对
items = student.items()  # items: 项
print(items)  # dict_items([('name', '小明'), ('age', 13), ('score', 95)])

# 判断键是否存在
if "name" in student:
    print("有名字")

# 清空字典
student.clear()  # clear: 清除
print(student)   # {}
```

---

### 11.4 遍历字典

```python
scores = {"语文": 85, "数学": 92, "英语": 88}  # scores: 分数

# 遍历键
for subject in scores:  # subject: 科目
    print(subject)

# 遍历值
for score in scores.values():
    print(score)

# 同时遍历键和值
for subject, score in scores.items():
    print(f"{subject}：{score}分")

# 输出：
# 语文：85分
# 数学：92分
# 英语：88分
```

---

### 11.5 字典嵌套 - 复杂数据

```python
# 班级通讯录
classmates = {
    "小明": {
        "age": 13,
        "phone": "138****1234",
        "hobby": "篮球"
    },
    "小红": {
        "age": 14,
        "phone": "139****5678",
        "hobby": "画画"
    }
}

# 访问嵌套数据
print(classmates["小明"]["phone"])  # 138****1234
print(classmates["小红"]["hobby"])  # 画画

# 修改嵌套数据
classmates["小明"]["age"] = 14
```

**练习10：学生管理系统**
```python
students = {}  # 存储所有学生

while True:
    print("\n===== 学生管理系统 =====")
    print("1. 添加学生")
    print("2. 查看学生")
    print("3. 退出")
    
    choice = input("请选择(1-3)：")  # choice: 选择
    
    if choice == "1":
        name = input("姓名：")
        age = int(input("年龄："))
        score = float(input("成绩："))
        
        students[name] = {
            "age": age,
            "score": score
        }
        print(f"{name}添加成功！")
        
    elif choice == "2":
        name = input("要查看的学生姓名：")
        if name in students:
            info = students[name]
            print(f"姓名：{name}")
            print(f"年龄：{info['age']}")
            print(f"成绩：{info['score']}")
        else:
            print("学生不存在！")
            
    elif choice == "3":
        print("再见！")
        break
```

---

## 第十二章：函数 - 制作自己的工具

### 12.1 什么是函数？

函数就像一个**小机器**，你告诉它输入什么，它就输出什么。

**为什么需要函数？**
避免重复写相同的代码！

```python
# 不用函数（重复代码）
print("====================")
print("欢迎来到Python世界")
print("====================")

print("====================")
print("感谢使用")
print("====================")

# 用函数（代码复用）
def print_box(message):  # def: 定义函数，message: 消息
    print("====================")
    print(message)
    print("====================")

print_box("欢迎来到Python世界")
print_box("感谢使用")
```

---

### 12.2 定义和调用函数

**基本格式：**
```python
def 函数名(参数):
    函数体（要执行的代码）
    return 返回值
```

**简单例子：**
```python
# 定义函数
def say_hello():  # say_hello: 说你好
    print("你好！")
    print("很高兴认识你")

# 调用函数
say_hello()
say_hello()  # 可以调用多次
```

---

### 12.3 参数 - 给函数传递信息

```python
# 带参数的函数
def greet(name):  # greet: 问候，name: 名字（参数）
    print(f"你好，{name}！")
    print("很高兴认识你")

# 调用时传入参数
greet("小明")  # 你好，小明！
greet("小红")  # 你好，小红！

# 多个参数
def introduce(name, age, hobby):  # introduce: 介绍
    print(f"我叫{name}")
    print(f"今年{age}岁")
    print(f"喜欢{hobby}")

introduce("小明", 13, "篮球")
```

**默认参数：**
```python
def greet(name, greeting="你好"):  # greeting: 问候语，有默认值
    print(f"{greeting}，{name}！")

greet("小明")          # 你好，小明！（用默认值）
greet("小红", "早上好")  # 早上好，小红！（用新值）
```

---

### 12.4 返回值 - 函数的结果

```python
# 带返回值的函数
def add(a, b):  # add: 加法
    result = a + b  # result: 结果
    return result   # 返回结果

# 接收返回值
total = add(10, 5)  # total: 总数
print(total)        # 15

# 直接使用返回值
print(add(20, 30))  # 50
```

**多个返回值：**
```python
def calculate(a, b):  # calculate: 计算
    add_result = a + b      # 加法结果
    sub_result = a - b      # 减法结果
    mul_result = a * b      # 乘法结果
    return add_result, sub_result, mul_result  # 返回多个值

# 接收多个返回值
add_r, sub_r, mul_r = calculate(10, 5)
print(f"加：{add_r}, 减：{sub_r}, 乘：{mul_r}")
```

---

### 12.5 函数的实际应用

**例子1：判断奇偶数**
```python
def is_even(number):  # is_even: 是偶数吗
    if number % 2 == 0:
        return True
    else:
        return False
    # 简写：return number % 2 == 0

# 使用
num = 8
if is_even(num):
    print(f"{num}是偶数")
else:
    print(f"{num}是奇数")
```

**例子2：计算平均分**
```python
def calculate_average(scores):  # calculate_average: 计算平均
    total = sum(scores)  # total: 总分
    count = len(scores)  # count: 数量
    average = total / count  # average: 平均
    return average

# 使用
my_scores = [85, 92, 78, 88, 95]
avg = calculate_average(my_scores)
print(f"平均分：{avg:.2f}")  # .2f表示保留2位小数
```

**例子3：密码强度检查**
```python
def check_password(password):  # check_password: 检查密码
    """检查密码是否安全"""
    
    # 检查长度
    if len(password) < 6:
        return "太短"
    
    # 检查是否包含数字
    has_digit = False  # has_digit: 有数字吗
    for char in password:  # char: 字符
        if char.isdigit():
            has_digit = True
            break
    
    if not has_digit:
        return "需要包含数字"
    
    return "安全"

# 使用
pwd = input("输入密码：")
result = check_password(pwd)
print(f"密码强度：{result}")
```

**练习11：制作计算器函数**
```python
def calculator(num1, num2, operator):  # operator: 运算符
    """简单计算器"""
    if operator == "+":
        return num1 + num2
    elif operator == "-":
        return num1 - num2
    elif operator == "*":
        return num1 * num2
    elif operator == "/":
        if num2 != 0:
            return num1 / num2
        else:
            return "不能除以0"
    else:
        return "未知运算符"

# 测试
print(calculator(10, 5, "+"))   # 15
print(calculator(10, 5, "-"))   # 5
print(calculator(10, 5, "*"))   # 50
print(calculator(10, 5, "/"))   # 2.0
```

---

## 第十三章：模块 - 使用别人的工具

### 13.1 什么是模块？

模块就像**工具箱**，Python和其他程序员已经做好了很多工具，我们只需要拿来用就行。

---

### 13.2 导入模块的三种方法

**方法1：import 模块名**
```python
import math  # math: 数学模块

# 使用时要加"模块名."
print(math.pi)        # pi: 圆周率，3.141592653589793
print(math.sqrt(16))  # sqrt: 平方根，4.0
```

**方法2：from 模块名 import 功能名**
```python
from math import pi, sqrt

# 直接使用，不需要加"math."
print(pi)       # 3.141592653589793
print(sqrt(16)) # 4.0
```

**方法3：import 模块名 as 别名**
```python
import math as m  # 给math取个短名字m

print(m.pi)
print(m.sqrt(16))
```

---

### 13.3 random模块 - 随机数

```python
import random  # random: 随机

# 随机整数：randint(最小值, 最大值)
dice = random.randint(1, 6)  # dice: 骰子，1-6的随机数
print(f"骰子点数：{dice}")

# 随机小数：random() 返回0-1之间的小数
number = random.random()
print(f"随机小数：{number}")

# 随机选择：choice(列表)
fruits = ["苹果", "香蕉", "橙子"]
today = random.choice(fruits)  # today: 今天
print(f"今天吃：{today}")

# 随机打乱：shuffle(列表)
cards = [1, 2, 3, 4, 5]  # cards: 卡片
random.shuffle(cards)  # shuffle: 洗牌
print(f"洗牌后：{cards}")
```

**实际应用：抽奖程序**
```python
import random

def lottery():  # lottery: 抽奖
    """班级抽奖"""
    students = ["小明", "小红", "小刚", "小丽", "小华"]
    
    print("参与抽奖的同学：", students)
    print("抽奖中...")
    
    winner = random.choice(students)  # winner: 获胜者
    print(f"🎉 恭喜 {winner} 中奖！")

lottery()
```

---

### 13.4 time模块 - 时间相关

```python
import time  # time: 时间

# 当前时间戳（从1970年1月1日到现在的秒数）
timestamp = time.time()  # timestamp: 时间戳
print(timestamp)

# 暂停程序：sleep(秒数)
print("开始")
time.sleep(2)  # sleep: 睡眠，暂停2秒
print("2秒后")

# 获取当前时间
current_time = time.localtime()  # localtime: 本地时间
print(f"年：{current_time.tm_year}")
print(f"月：{current_time.tm_mon}")
print(f"日：{current_time.tm_mday}")
print(f"时：{current_time.tm_hour}")
print(f"分：{current_time.tm_min}")
```

**实际应用：倒计时**
```python
import time

def countdown(seconds):  # countdown: 倒计时，seconds: 秒
    """倒计时程序"""
    for i in range(seconds, 0, -1):
        print(f"剩余：{i}秒", end="\r")  # \r让输出覆盖上一行
        time.sleep(1)
    print("时间到！    ")

countdown(5)  # 5秒倒计时
```

---

### 13.5 datetime模块 - 日期时间

```python
import datetime  # datetime: 日期时间

# 获取当前日期时间
now = datetime.datetime.now()  # now: 现在
print(now)  # 2025-10-21 15:30:45.123456

# 只获取日期
today = datetime.date.today()  # today: 今天
print(today)  # 2025-10-21

# 格式化输出
formatted = now.strftime("%Y年%m月%d日 %H:%M:%S")  # strftime: 格式化时间
print(formatted)  # 2025年10月21日 15:30:45

# 日期计算
tomorrow = today + datetime.timedelta(days=1)  # timedelta: 时间差
print(f"明天是：{tomorrow}")

# 距离某个日期还有多久
target = datetime.date(2025, 12, 31)  # 目标日期
diff = target - today  # diff: 差值
print(f"距离2025年底还有{diff.days}天")
```

**实际应用：生日倒计时**
```python
import datetime

def birthday_countdown(month, day):  # birthday_countdown: 生日倒计时
    """计算距离生日还有多少天"""
    today = datetime.date.today()
    birthday = datetime.date(today.year, month, day)
    
    # 如果今年生日已过，算明年的
    if birthday < today:
        birthday = datetime.date(today.year + 1, month, day)
    
    days = (birthday - today).days
    
    if days == 0:
        print("🎂 今天是你的生日！生日快乐！")
    else:
        print(f"距离你的生日还有 {days} 天")

# 使用
birthday_countdown(6, 1)  # 6月1日生日
```

---

### 13.6 math模块 - 数学计算

```python
import math

# 常用常数
print(math.pi)   # 圆周率：3.14159...
print(math.e)    # 自然常数：2.71828...

# 平方根
print(math.sqrt(16))   # sqrt: 平方根，4.0
print(math.sqrt(2))    # 1.414...

# 幂运算
print(math.pow(2, 3))  # pow: 幂，2的3次方：8.0

# 向上/向下取整
print(math.ceil(3.2))   # ceil: 天花板，向上取整：4
print(math.floor(3.8))  # floor: 地板，向下取整：3

# 四舍五入（用内置函数round更常用）
print(round(3.6))  # 4
print(round(3.4))  # 3

# 绝对值
print(abs(-5))    # abs: 绝对值，5

# 三角函数（角度要转成弧度）
print(math.sin(math.radians(90)))  # sin: 正弦，radians: 弧度
```

**实际应用：计算圆的面积和周长**
```python
import math

def circle_calculator(radius):  # circle_calculator: 圆形计算器，radius: 半径
    """计算圆的面积和周长"""
    area = math.pi * radius ** 2  # area: 面积
    perimeter = 2 * math.pi * radius  # perimeter: 周长
    
    print(f"半径：{radius}")
    print(f"面积：{area:.2f}")
    print(f"周长：{perimeter:.2f}")

circle_calculator(5)
```

**练习12：猜数字游戏**
```python
import random

def guess_number_game():  # guess_number_game: 猜数字游戏
    """猜数字游戏"""
    secret = random.randint(1, 100)  # secret: 秘密数字
    attempts = 0  # attempts: 尝试次数
    
    print("我想了一个1-100的数字，你来猜！")
    
    while True:
        guess = int(input("你猜："))  # guess: 猜测
        attempts += 1
        
        if guess < secret:
            print("太小了！")
        elif guess > secret:
            print("太大了！")
        else:
            print(f"🎉 恭喜猜对了！用了{attempts}次")
            break

guess_number_game()
```

---

## 第十四章：文件操作 - 保存和读取数据

### 14.1 为什么需要文件操作？

程序关闭后，变量里的数据就消失了。要永久保存数据，需要写入文件。

---

### 14.2 打开和关闭文件

**基本格式：**
```python
# 打开文件
file = open("文件名", "模式")  # open: 打开

# 操作文件
...

# 关闭文件
file.close()  # close: 关闭
```

**文件模式：**
- `"r"` - read，读取（文件必须存在）
- `"w"` - write，写入（会覆盖原内容，文件不存在会创建）
- `"a"` - append，追加（在文件末尾添加，文件不存在会创建）

**更好的方法：with语句（自动关闭文件）**
```python
with open("文件名", "模式") as file:
    # 操作文件
    ...
# 离开with块后自动关闭，不用写close()
```

---

### 14.3 写入文件

```python
# 写入文件（覆盖模式）
with open("diary.txt", "w", encoding="utf-8") as file:
    file.write("今天天气真好\n")  # \n表示换行
    file.write("我很开心\n")

# 追加内容（不覆盖原内容）
with open("diary.txt", "a", encoding="utf-8") as file:
    file.write("又学了Python\n")
```

**注意：**
- `encoding="utf-8"` 是为了支持中文
- `\n` 表示换行，不加的话所有内容会在同一行

---

### 14.4 读取文件

```python
# 读取整个文件
with open("diary.txt", "r", encoding="utf-8") as file:
    content = file.read()  # content: 内容
    print(content)

# 按行读取
with open("diary.txt", "r", encoding="utf-8") as file:
    for line in file:  # line: 行
        print(line.strip())  # strip()去除每行末尾的换行符

# 读取所有行到列表
with open("diary.txt", "r", encoding="utf-8") as file:
    lines = file.readlines()  # lines: 多行
    print(lines)
```

---

### 14.5 实际应用：简单日记本

```python
import datetime

def write_diary():  # write_diary: 写日记
    """写日记"""
    today = datetime.date.today()
    
    print(f"今天是：{today}")
    content = input("今天发生了什么？")
    mood = input("心情怎么样？")
    
    with open("my_diary.txt", "a", encoding="utf-8") as file:
        file.write(f"\n{'='*30}\n")
        file.write(f"日期：{today}\n")
        file.write(f"内容：{content}\n")
        file.write(f"心情：{mood}\n")
    
    print("✅ 日记保存成功！")

def read_diary():  # read_diary: 读日记
    """读日记"""
    try:
        with open("my_diary.txt", "r", encoding="utf-8") as file:
            print(file.read())
    except FileNotFoundError:  # FileNotFoundError: 文件未找到错误
        print("还没有写过日记哦~")

# 菜单
while True:
    print("\n===== 电子日记本 =====")
    print("1. 写日记")
    print("2. 读日记")
    print("3. 退出")
    
    choice = input("请选择(1-3)：")
    
    if choice == "1":
        write_diary()
    elif choice == "2":
        read_diary()
    elif choice == "3":
        print("再见！👋")
        break
    else:
        print("输入错误！")
```

---

### 14.6 异常处理 - 防止程序崩溃

**为什么需要异常处理？**
文件可能不存在、用户可能输入错误，我们要防止程序因为错误而崩溃。

```python
# 不处理异常（会崩溃）
file = open("不存在.txt", "r")  # 报错！

# 处理异常（不会崩溃）
try:
    file = open("不存在.txt", "r")  # try: 尝试
    content = file.read()
    file.close()
except FileNotFoundError:  # except: 除了...之外
    print("文件不存在！")
except Exception as e:  # Exception: 异常，e: 错误信息
    print(f"发生错误：{e}")
```

**完整格式：**
```python
try:
    # 可能出错的代码
    ...
except 错误类型1:
    # 处理错误1
    ...
except 错误类型2:
    # 处理错误2
    ...
else:
    # 没有错误时执行
    ...
finally:  # finally: 最后
    # 无论有没有错误都执行
    ...
```

**实际例子：安全的除法**
```python
def safe_divide(a, b):  # safe_divide: 安全除法
    """安全的除法计算"""
    try:
        result = a / b
        return result
    except ZeroDivisionError:  # ZeroDivisionError: 除以零错误
        print("错误：不能除以0！")
        return None
    except TypeError:  # TypeError: 类型错误
        print("错误：输入必须是数字！")
        return None

# 测试
print(safe_divide(10, 2))    # 5.0
print(safe_divide(10, 0))    # 错误：不能除以0！
print(safe_divide(10, "a"))  # 错误：输入必须是数字！
```

**练习13：成绩记录系统**
```python
def save_score():  # save_score: 保存成绩
    """保存学生成绩"""
    name = input("学生姓名：")
    
    try:
        score = float(input("成绩："))
        
        if score < 0 or score > 100:
            print("成绩必须在0-100之间！")
            return
        
        with open("scores.txt", "a", encoding="utf-8") as file:
            file.write(f"{name},{score}\n")
        
        print("✅ 成绩保存成功！")
        
    except ValueError:  # ValueError: 值错误
        print("错误：请输入数字！")

def show_scores():  # show_scores: 显示成绩
    """显示所有成绩"""
    try:
        with open("scores.txt", "r", encoding="utf-8") as file:
            print("\n===== 成绩单 =====")
            for line in file:
                name, score = line.strip().split(",")
                print(f"{name}：{score}分")
    except FileNotFoundError:
        print("还没有成绩记录！")

# 测试
save_score()
show_scores()
```

---

## 第十五章：综合练习项目

### 项目1：学生信息管理系统

```python
"""
学生信息管理系统
功能：添加、查询、修改、删除、显示所有学生
"""

students = {}  # 存储所有学生，格式：{"小明": {"age": 13, "score": 95}}

def add_student():  # add_student: 添加学生
    """添加学生信息"""
    name = input("学生姓名：")
    
    if name in students:
        print("该学生已存在！")
        return
    
    try:
        age = int(input("年龄："))
        score = float(input("成绩："))
        
        students[name] = {
            "age": age,
            "score": score
        }
        print(f"✅ {name} 添加成功！")
        
    except ValueError:
        print("错误：请输入正确的数字！")

def search_student():  # search_student: 查询学生
    """查询学生信息"""
    name = input("要查询的学生姓名：")
    
    if name in students:
        info = students[name]
        print(f"\n姓名：{name}")
        print(f"年龄：{info['age']}岁")
        print(f"成绩：{info['score']}分")
    else:
        print("学生不存在！")

def update_student():  # update_student: 更新学生
    """修改学生信息"""
    name = input("要修改的学生姓名：")
    
    if name not in students:
        print("学生不存在！")
        return
    
    try:
        age = int(input("新年龄："))
        score = float(input("新成绩："))
        
        students[name]["age"] = age
        students[name]["score"] = score
        print(f"✅ {name} 信息已更新！")
        
    except ValueError:
        print("错误：请输入正确的数字！")

def delete_student():  # delete_student: 删除学生
    """删除学生"""
    name = input("要删除的学生姓名：")
    
    if name in students:
        confirm = input(f"确定要删除 {name} 吗？(y/n)")
        if confirm.lower() == "y":
            del students[name]
            print(f"✅ {name} 已删除！")
    else:
        print("学生不存在！")

def show_all():  # show_all: 显示所有
    """显示所有学生"""
    if not students:
        print("暂无学生信息！")
        return
    
    print("\n" + "="*40)
    print(f"{'姓名':<10}{'年龄':<10}{'成绩':<10}")
    print("="*40)
    
    for name, info in students.items():
        print(f"{name:<10}{info['age']:<10}{info['score']:<10}")
    
    print("="*40)
    print(f"总人数：{len(students)}")

def main_menu():  # main_menu: 主菜单
    """主菜单"""
    while True:
        print("\n" + "="*40)
        print(" "*12 + "学生管理系统")
        print("="*40)
        print("1. 添加学生")
        print("2. 查询学生")
        print("3. 修改学生")
        print("4. 删除学生")
        print("5. 显示所有学生")
        print("6. 退出系统")
        print("="*40)
        
        choice = input("请选择(1-6)：")
        
        if choice == "1":
            add_student()
        elif choice == "2":
            search_student()
        elif choice == "3":
            update_student()
        elif choice == "4":
            delete_student()
        elif choice == "5":
            show_all()
        elif choice == "6":
            print("感谢使用！再见！👋")
            break
        else:
            print("输入错误，请重新选择！")

# 运行程序
main_menu()
```

---

### 项目2：简易记账本

```python
"""
记账本
功能：记录收入和支出，查看统计
"""
import datetime

records = []  # 存储所有记录

def add_income():  # add_income: 添加收入
    """记录收入"""
    try:
        amount = float(input("收入金额："))  # amount: 金额
        note = input("备注：")  # note: 备注
        
        record = {
            "type": "收入",
            "amount": amount,
            "note": note,
            "date": str(datetime.date.today())
        }
        
        records.append(record)
        print(f"✅ 收入 {amount}元 记录成功！")
        
    except ValueError:
        print("错误：请输入正确的金额！")

def add_expense():  # add_expense: 添加支出
    """记录支出"""
    try:
        amount = float(input("支出金额："))
        note = input("备注：")
        
        record = {
            "type": "支出",
            "amount": amount,
            "note": note,
            "date": str(datetime.date.today())
        }
        
        records.append(record)
        print(f"✅ 支出 {amount}元 记录成功！")
        
    except ValueError:
        print("错误：请输入正确的金额！")

def show_summary():  # show_summary: 显示摘要
    """显示统计信息"""
    if not records:
        print("暂无记录！")
        return
    
    total_income = 0   # total_income: 总收入
    total_expense = 0  # total_expense: 总支出
    
    for record in records:
        if record["type"] == "收入":
            total_income += record["amount"]
        else:
            total_expense += record["amount"]
    
    balance = total_income - total_expense  # balance: 余额
    
    print("\n" + "="*40)
    print(" "*15 + "财务统计")
    print("="*40)
    print(f"总收入：{total_income:.2f}元")
    print(f"总支出：{total_expense:.2f}元")
    print(f"结余：{balance:.2f}元")
    print("="*40)

def show_records():  # show_records: 显示记录
    """显示所有记录"""
    if not records:
        print("暂无记录！")
        return
    
    print("\n" + "="*50)
    print(f"{'日期':<12}{'类型':<8}{'金额':<10}{'备注':<20}")
    print("="*50)
    
    for record in records:
        print(f"{record['date']:<12}{record['type']:<8}"
              f"{record['amount']:<10.2f}{record['note']:<20}")
    
    print("="*50)

def main():  # main: 主函数
    """主程序"""
    while True:
        print("\n" + "="*40)
        print(" "*15 + "记账本")
        print("="*40)
        print("1. 记录收入")
        print("2. 记录支出")
        print("3. 查看统计")
        print("4. 查看明细")
        print("5. 退出")
        print("="*40)
        
        choice = input("请选择(1-5)：")
        
        if choice == "1":
            add_income()
        elif choice == "2":
            add_expense()
        elif choice == "3":
            show_summary()
        elif choice == "4":
            show_records()
        elif choice == "5":
            print("再见！👋")
            break
        else:
            print("输入错误！")

# 运行
main()
```

---

## 第十六章：学习建议和总结

### 16.1 关键概念回顾

**符号总结：**
```python
()  # 小括号：函数调用、优先级
[]  # 方括号：列表、索引
{}  # 大括号：字典、集合
:   # 冒号：代码块开始（if、for、def等后面）
=   # 单等号：赋值
==  # 双等号：判断相等
#   # 井号：注释
""  # 引号：字符串
\n  # 换行符
\t  # 制表符（对齐）
```

**关键词速查表：**
```python
# 输入输出
print()  # 输出
input()  # 输入

# 条件判断
if       # 如果
elif     # 否则如果
else     # 否则

# 循环
for      # 遍历
while    # 当...时
break    # 跳出循环
continue # 跳过本次

# 函数
def      # 定义函数
return   # 返回值

# 逻辑
and      # 并且
or       # 或者
not      # 不是
in       # 在...里

# 模块
import   # 导入
from     # 从
as       # 作为

# 其他
True     # 真
False    # 假
None     # 空
```

---

### 16.2 常见错误和解决方法

**1. 缩进错误（IndentationError）**
```python
# 错误
if age > 12:
print("中学生")  # 忘记缩进

# 正确
if age > 12:
    print("中学生")  # 缩进4格
```

**2. 变量名错误（NameError）**
```python
# 错误
print(nm# Python零基础入门指南 🐍
## 专为初中生设计的超详细教程

---