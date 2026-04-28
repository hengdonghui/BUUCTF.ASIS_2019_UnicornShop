# 【Writeup】[ASIS 2019] Unicorn shop



## 一、题目信息

- 题目名称：Unicorn shop
- 来源：ASIS CTF Quals 2019
- 靶机地址：`http://209bf9a6-5343-40a5-9fad-f65127ac2f23.node5.buuoj.cn:81/`
- 题型：Web
- 核心考点：Unicode 数值欺骗、`unicodedata.numeric()` 不当使用、金额验证绕过

---

## 二、初步访问与信息收集

### 2.1 首页分析

访问 `http://209bf9a6-5343-40a5-9fad-f65127ac2f23.node5.buuoj.cn:81/`

页面展示 4 个商品：

|  ID  | 价格   | 商品名                  |
| :--: | ------ | ----------------------- |
|  1   | 2.0    | black and white unicorn |
|  2   | 5.0    | unicorn family          |
|  3   | 8.0    | warrior unicorn         |
|  4   | 1337.0 | ultra unicorn           |

底部有一个购买表单：

- `id`（商品 ID）
- `price`（支付价格）

**关键注意**：

- 第 4 个商品价格是 **1337.0**

- 源码中显式标注：

  ```html
  <meta charset="utf-8"><!--Ah,really important,seriously. -->
  ```

    说明后端会正确处理 UTF-8。

---

## 三、初步功能测试

### 3.1 尝试购买前 3 个商品

a. 在Price输入栏中输入1位数字时，屏幕返回：

```
操作失败。
Wrong commodity!
```

b. 在Price输入栏中输入2位数字或者2位数字以上时，屏幕返回：

```
操作失败。
Only one char(?) allowed!
```

### 3.2 尝试购买第 4 个商品

a. 在Price输入栏中输入1位数字时，屏幕返回：

```
操作失败。
You don't have enough money!
```

b. 在Price输入栏中输入2位数字或者2位数字以上时，屏幕返回：

```
操作失败。
Only one char(?) allowed!
```

---

## 四、发现输入限制

- `price` 参数只允许 **1 个字符**
- 这是一个非常奇怪的限制，因为单个数字字符最多是 `9`，远小于 `1337`

这明显在提示：**价格字符不是普通数字，而是具有数值含义的 Unicode 字符**。

---

## 五、后端逻辑推断

### 5.1 唯一的合理推断

结合：

- ✅ `charset=utf-8`
- ✅ 价格必须是 **1 个字符**
- ✅ 需要表示 ≥ 1337 的数值

我们可以推断出：后端必然使用了类似 **Python `unicodedata.numeric()`** 的函数。

这个函数的作用：

- 输入：**一个 Unicode 字符**
- 输出：该字符代表的数值

示例：

```python
import unicodedata

print(unicodedata.numeric('5'))    # 5.0
print(unicodedata.numeric('九'))   # 9.0
print(unicodedata.numeric('Ⅻ'))    # 12.0
```

运行结果：

```python
5.0
9.0
12.0

进程已结束，退出代码为 0
```

### 5.2 漏洞本质

系统没有限制 `price` 必须是 **ASCII 数字**，而只是限制了 **字符长度 = 1**。

攻击路径：

找一个 **单个 Unicode 字符**，其数值 ≥ 1337

---

## 六、实际攻击

### 6.1 寻找候选字符

在 Python 环境中测试：

```python
import unicodedata

candidates = ['万', '亿', '兆', '萬', '億', '䦸']
for c in candidates:
    try:
        print(c, unicodedata.numeric(c))
    except:
        pass
```

运行结果（根据 Unicode 标准）：

```python
万 10000.0
亿 100000000.0
兆 1000000.0
萬 10000.0
億 100000000.0
(没有值)
进程已结束，退出代码为 0
```

**我选择 `万`（U+4E07）**，数值 = 10000，远大于 1337。

### 6.2 构造攻击请求

直接使用 `万` 字符作为 `price` 值。

![image-20260428092735349](https://raw.gitcode.com/hengdonghui/pic-blog/raw/main/image-20260428092735349.png)

### 6.3 结果

返回内容中直接出现了 **flag**。

![unicorn_02-1777339984255-11.png](https://raw.gitcode.com/user-images/assets/9790468/e907a7f6-6e9a-4357-abb6-fe723bfc2a83/unicorn_02-1777339984255-11.png 'unicorn_02-1777339984255-11.png')

---

## 七、验证

为了确认不是 `id` 或其它参数问题，排除偶然性，我做了对照测试：

| 请求          | 结果                                                         |
| ------------- | ------------------------------------------------------------ |
| id=4&price=9  | 金额不足                                                     |
| id=4&price=万 | **成功，返回 flag**                                          |
| id=4&price=億 | 成功（数值更大，也能成功）                                   |
| id=1&price=万 | 因为 id 不等于 4，所以页面返回：<br>操作失败。<br>Wrong commodity! |

结论：

- 必须 `id=4`（超级独角兽）
- `price` 必须是单个 Unicode 数值字符 ≥ 1337

---

## 八、漏洞原理

1. **前端/预期逻辑**

   开发者可能认为“价格是 1 个字符” = “1 个 ASCII 数字字符”，从而错误限制了输入形式。

2. **实际后端实现**  

   ```python
   import unicodedata
   
   def check_price(price_char, actual_price):
       if len(price_char) != 1:
           return "Only one char(?) allowed!"
       price_value = unicodedata.numeric(price_char)
       if price_value >= actual_price:
           return "flag{success}"
       return "not enough money"
   
   # 调用函数测试
   result = check_price("万", 1337)
   print(result)
   ```

   运行结果：

   ```python
   flag{success}
   
   进程已结束，退出代码为 0
   ```

   

3. **攻击点**

   Unicode 中大量字符（汉字数字、罗马数字、特殊计数符号）被 `unicodedata.numeric()` 支持，但开发者没有显式拒绝。

4. **为什么这不是正常功能**

   正常用户不会用“万”去支付 1337 元的商品，这是逻辑漏洞，不是功能特性。

---

## 九、防御建议（基于本题反思）

- 不要用 `unicodedata.numeric()` 处理 **用户可控金额输入**
- 金额必须限制为 **ASCII 数字 + 可选小数点**
- 输入长度限制 ≠ 安全
- 对 `price` 做白名单校验：`[0-9.]`

---

✌✌✌

