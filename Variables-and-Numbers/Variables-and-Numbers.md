```python
#整数の定義
int1 = 7
int2 = 3

#浮動小数点数の定義
float1 = 7.0
float2 = 3.5

#文字列の定義
str = "Hello world."

#整数と小数の和
sum1 = int1 + int2
sum2 = float1 + float2
sum3 = int1 + float2

print(int1, float1, sum1, sum2, sum3)
print(str)
```

- 数値なら、データ型が違っても計算できるらしい

```python
#Exercise

mystring = "hello everyone"
myfloat = 10.0
myint = 20

if mystring == "hello everyone" :
    print("String : %s" % mystring)

if isinstance(myfloat, float) and myfloat == 10.0 :
    print("Float : %f" % myfloat)

if isinstance(myint, int) and myint == 20 :
    print("Integer : %d" % myint)
```
- print関数の引数に変数入れ込めるの便利
- f文字列も似たような感じだけどどう使い分けるんだろう
- f文字列の方が自由度が大きい？
