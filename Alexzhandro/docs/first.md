# (1) Alexzhandro Wei
# 2025326660066
## Software Engineering 
### Chinese
#### Chinese Culture 
##### Wuhan University

--------------------------------------
**************************************
______________________________________
# (2) Paragraph

First paragraph

***Bold and Italic words***
**Bold word**
*Italic Word*
~~Delete some words~~


Second paragraph
1.Learning Chinese<br>2. Devops<br>3. Timor-Leste


Third Paragraph
>Failure is the mother of success

The above words is said by some body

There is a question below, can you give your answer that what is the price of Doufu 
>The price of Doufu is One kuai Two kuai 
>豆腐的价格是一块二块
--------------------------------------

# (3) List
* Item1
  * item1-1
  * item1-2
  
* Item2

+ Item3
  + item3-1
  + item3-2
  
+ Item4
  
- Item5
  - item5-1
  - item5-2
- Item6

1. Item6
   1. item6-1
   2. item6-2
   
2. Item7
   - item7-1
   - item7-2
  
3. Item8


4. [x] item9
5. [x] item10
6. [ ] item11
   
--------------------------------------
# (4) Table
| Left            |     Center      |           Right |
| :-------------- | :-------------: | --------------: |
| Cell1-1 Content | Cell1-2 content | content Cell1-3 |
| Cell2-1 content | Cell2-2 content | Cell3-3 content |
| Cell3-1         |     Cell2-2     |         Cell3-3 |



--------------------------------------
# (5) Figure

![picture1](../img/dir-via-marker.png)
![picture2](../img/logo-whu.png "用户界面演示")



<div style="text-align: center;">
  <img src="../img/logo-whu.png" alt="center" style="max-width: 100%;">
</div>

<p align="center">
  <img src="../img/logo-whu.png" alt="center" width="400">
</p>


--------------------------------------
# (6) Code

`printf()` 函数

`function1（）{`
```
int a = 0;
```   
`}`

```javascript showLineNumbers
$(document).ready(function () {
    alert('RUNOOB');
});
```

```python{.line-numbers}
def calculate_area(radius):
    """计算圆的面积"""
    import math
    return math.pi * radius ** 2

# 使用函数
area = calculate_area(5)
print(f"圆的面积是: {area:.2f}")
```


```sql
SELECT u.name, u.email, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.created_at >= '2024-01-01'
GROUP BY u.id, u.name, u.email
ORDER BY order_count DESC
LIMIT 10;
```
--------------------------------------
# (7) Math
1. Basic Grammer
命令：以反斜杠 \ 开头，如 \alpha、\sum
参数：用花括号 {} 包围，如 \frac{a}{b}
下标：使用 _，如 x_1
上标：使用 ^，如 x^2
分组：用花括号将多个字符组合，如 x_{i+1}

2. usual latex command
\alpha{a}, \beta, \gamma  % 希腊字母
\sum, \prod, \int      % 求和、乘积、积分
\frac{分子}{分母}      % 分数
\sqrt{表达式}          % 平方根
\sqrt[n]{表达式}       % n次根

3. a line equation

(1) $f(x) = x^2 + 2x +1$

4. block equation
  
(1) $$E = mc^2$$

(2) $$\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}$$

(3)
$$
    \begin{align}
    f(x) &= ax^2 + bx + c \\
    f'(x)  &= 2ax + b \\
    f''(x)  &= 2a
    \end{align}
    $$
(4)
    $$
    \begin{pmatrix}
    a & b \\
    c & d
    \end{pmatrix}
    $$