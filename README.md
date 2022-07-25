<<<<<<< HEAD
=======
<<<<<<< HEAD
>>>>>>> 68a7f87a03bf94705013bfba7124de34d0d59945
# python

[TOC]



# 变量

```python
name = 'hello world'
```

这里的name就是变量，这个变量储存的是地址。看下面这个图
![在这里插入图片描述](https://img-blog.csdnimg.cn/ccd4c0f418624d6781cf940d21fa8cdc.png)

>关于变量命名的规则：
>1.变量只能为字符，数字以及下划线，并且不能以数字开头
>2.变量不能为关键字
>3.当变量为内置函数名时，不会报错，但是会覆盖原来函数的功能

# 数据类型

数据类型包括**整型(int)，浮点型(float)，字符串类型(str)，布尔类型(bool)**

```python
a = 'abc'
b = 2
c = 2.3
d = True
print(type(a),type(b),type(c),type(d))
```

输出结果：
![在这里插入图片描述](https://img-blog.csdnimg.cn/e142326119ae476abbd27b8dd2fb86e5.png)

# 运算符

## 算术运算符

	+加	 -减	 *乘	 /除	 //整除	 %取余	 **幂运算


```python
print(4+2)
print(4-2)
print(4*2)
print(5/2)
print(5//2)
print(5%2)
print(2**4)
```

![在这里插入图片描述](https://img-blog.csdnimg.cn/df76026530ab48d6b5c503fc30542ea2.png)

## 赋值运算符

>=

## 比较运算符

	>=,<=,==,!=,>,<

## 布尔运算符

>and,or,not ,in

```python
a=True
b=False
print(a and b)
print(a or b)
c='abcd'
d='abcdef'
print(c in d)
print(c not in d)
```

![在这里插入图片描述](https://img-blog.csdnimg.cn/b82de6abfbc34e9ba01e46a93c5e29e0.png)

## 位运算符

	>>(右移，左边补0) ,<<（左移，右边补0）,|（只要是1运算的结果就为1）,&（只要有0运算的结果就为0）


```python
a=3
b=2
print(a>>1)
print(a<<1)
print(a|b)
print(a&b)
```

3的二进制`11`，右移1位`01`，左移一位`110`
2的二进制`10`,a|b为`11`，a&b为`10`
![在这里插入图片描述](https://img-blog.csdnimg.cn/c6e73f2559f1473d9d75cb9a1d6f9458.png)

# 分支语句

if else,elif

```python
age = int(input('请输入你的年龄'))
if age<18:
    print('未成年')
elif 18<=age<=60:
    print('壮年')
else:
    print('老年')
```

![在这里插入图片描述](https://img-blog.csdnimg.cn/4ac90be00b3a4447bb048dddab0409a1.png)

# 循环语句

<<<<<<< HEAD
`while`,`for`

`while else`,`for else`：这两种情况是没有遇到`break`的时候执行。

```python
d=1
while(d<10):
    print(d)
    d+=1
    if(d==5):
        break
else:
    print('终止')
print('.......................................')

d=1
while(d<10):
    print(d)
    d+=1
else:
    print('终止')
```

![image-20220725101120783](https://s2.loli.net/2022/07/25/JKUijXYbwzSyQBo.png)

内置函数`range`：

`range`的使用方法：

+ 当里面有一个参数的时候：表示生成从0到该参数的整数，左闭右开。步长为1.
+ 当里面有二个参数的时候：表示生成从第一个参数到第二个参数的整数，左闭右开。步长为1.
+ 当里面有三个参数的时候：表示生成从第一个参数到第二个参数的整数，左闭右开。步长为第三个参数。

```python
for i in range(5):
    print(i)

print('.......................................')

for i in range(1,5):
    print(i)
print('.......................................')
for i in range(1,5,2):
    print(i)
```

![image-20220725100244924](https://s2.loli.net/2022/07/25/ykLGPw53caC1fIR.png)

# 列表

列表相当于数组

里面可以储存很多数据。列表中的每一个元素都有对于的下标，

从左到右开始的时候：从0开始

从右到左开始的时候：从-1开始

```python
list=['a','b','c',1,2,3,4]
print(list[0])
print(list[1])
print(list[-1])
print(list[-2])
```

![image-20220725110558331](https://s2.loli.net/2022/07/25/8Q2B9FtVdwgELjM.png)

除了上面这种访问列表的元素外，还可以使用函数`index`获取该元素的下标。

```python
list=['a','b','c',1,2,3,4]
print(list.index('b'))
```

![image-20220725114313169](https://s2.loli.net/2022/07/25/kFRXKjOcAZ4Qzwh.png)

还可以在指定范围内查找

```python
list=['a','b','c',1,2,3,4]
print(list.index('c',1,5))
print(list.index('c',3,5))
```

![image-20220725114724715](https://s2.loli.net/2022/07/25/xbfpa5M7F3STdIq.png)

列表的简单内存布局：`list=[‘a’,1,2]`

<img src="https://s2.loli.net/2022/07/25/Yc3FZD9qwX5BajW.png" alt="image-20220725104209226" style="zoom:50%;" />

列表的切片操作：

`列表名[start:stop:step]`：左闭右开

当含有二个参数的时候，start=第一个参数,stop=第二个参数，step=1。

当step为负数的时候，start没有给定的时候，从最后一个元素开始。

```python
list=['a','b','c',1,2,3,4]

lis1=list[0:5]
print(lis1)
lis2=list[:2:-1]
print(lis2)
```

![image-20220725113444150](https://s2.loli.net/2022/07/25/jMYLI5OH9z2xV4G.png)

**列表元素的增加：**

==`append`在列表末尾添加一个元素==

```python
list=['a','b','c',1,2,3,4]
list.append(5)
print(list)
```

![image-20220725120401908](https://s2.loli.net/2022/07/25/lO1K47vcuCDymso.png)

==`extend`在列表末尾至少添加一个元素==

```python
list=['a','b','c',1,2,3,4]
list2=[12,13,14,15]
list.extend(list2)
print(list)
```

![](https://s2.loli.net/2022/07/25/Ybc4plKixqToa5u.png)

==`insert`在任意位置增加一个元素==

```python
list=['a','b','c',1,2,3,4]
list.insert(2,20)
print(list)
```

![image-20220725122022650](https://s2.loli.net/2022/07/25/TMOtxCobGeaBJYK.png)

==切片法增加：==

```python
list=['a','b','c',1,2,3,4]
list2=[6,8,'haha']
list[1:4]=list2
print(list)
```

![image-20220725122335787](https://s2.loli.net/2022/07/25/LimkuPG6jSJHQ1F.png)

**列表元素的删除：**

==`remove()`：移除一个元素，如果有重复，就依次第一次先出现的==

```python
list1=['a','b','c',1,2,3,1]
list1.remove(1)
print(list)
```

![image-20220725141949358](https://s2.loli.net/2022/07/25/YTMWCujsyX6gFIl.png)

==`pop()`：删除索引对应的元素。==

```python
list1=['a','b','c',1,2,3,1]
list1.pop(1)
print(list)
```

![image-20220725143539906](https://s2.loli.net/2022/07/25/WHXN4895KqcMkbj.png)

==`clear()`:清空列表==

```python
list1=['a','b','c',1,2,3,1]
list1.clear()
print(list)
```

![image-20220725143647942](https://s2.loli.net/2022/07/25/lhE9eqx38cn6CKf.png)

==`del`：删除列表==

```python
list1=['a','b','c',1,2,3,1]
del list1
print(list1)
```

![image-20220725144036722](https://s2.loli.net/2022/07/25/W8SpF5shzacAZl4.png)

==切片:==

```python
list1=['a','b','c',1,2,3,1]
list1[1:3]=[]
print(list1)
```

![image-20220725144246839](https://s2.loli.net/2022/07/25/U5eGmnSWIPbvqYV.png)

==排序==

`sort()`：永久排序

没有写参数默认是false。为正序排列。

```python
list1=[34,56,0,1,2,3,1]
list1.sort()
print(list1)
list1.sort(reverse=True)
print(list1)
```

![image-20220725145324728](https://s2.loli.net/2022/07/25/v49DOUAVl6Q8dbL.png)

`sorted()`:短暂排序

```python
list1=[34,56,0,1,2,3,1]
print(sorted(list1))
print(list1)
```

![image-20220725145740869](https://s2.loli.net/2022/07/25/GwydhIx3qC4uRP8.png)

`reverse()`:逆序

```python
list1=[34,56,0,1,2,3,1]
list1.reverse()
print(list1)
```

![image-20220725145940877](https://s2.loli.net/2022/07/25/tUnBdrZj8p6LMNG.png)
=======
while , for 

# 列表
=======
# py
python 学习笔记的记录
>>>>>>> 85a0f187b89689147b8996de83b7b3391bd7a400
>>>>>>> 68a7f87a03bf94705013bfba7124de34d0d59945
