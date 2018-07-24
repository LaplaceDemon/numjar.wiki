## 使用NumJar

NumJar对象是整个numjar所有方法的入口对象。全局单实例。

```java
import sjq.light.numjar;

public class Test {
    public static void main(String[] args) {
    	// 使用numjar，NumJar全局
        NumJar nj = NumJar.as();
    }
}
```



## 创建Array

Array1D、Array2D是numjar的基本数据结构。本质就是一维数组与二维数组。在这里二维数组一般也被称为矩阵。

```java
double[] x = {1,2,2,4,8,32};
Array1D array = nj.array(x);

double[][] x = {{1,2,3,4},{4,5,6,7},{7,8,9,10}};
Array2D array = nj.array(x);
```



### 一维数组的生成

```java
// 生成：[10.0, 12.0, 14.0, 16.0, 18.0]
Array1D arange0 = nj.arange(10, 20, 2);

// [9.0, 11.0, 13.0, 15.0, 17.0, 19.0]
Array1D arange1 = nj.arange(9, 20, 2);

// 生成：[10.0, 15.0, 20.0, 25.0, 30.0]
Array1D linspace = nj.linspace(10, 30, 3);
```



### 生成所有元素都为0的矩阵

```java
Array2D array = nj.zeros(2, 3);

/* 生成：
[
  [0.0, 0.0, 0.0]
  [0.0, 0.0, 0.0]
]
*/
```



### 生成所有元素都为1的矩阵

```java
Array2D array = nj.ones(2, 3);

/* 生成：
[
  [1.0, 1.0, 1.0]
  [1.0, 1.0, 1.0]
]
*/
```



### 复制矩阵

```java
// 创建矩阵。
Array2D array = nj.ones(3, 2);

// 复制出一个新矩阵。
Array2D copyArray = array.copy();
```



## 数学计算

### 对每个元素进行数学计算
 
```java
// 创建矩阵
double[][] x = {{1,2},{3,4}};
Array2D array = nj.array(x);

// 对每个元素求exp
Array2D exp = nj.exp(array);

// 对每个元素求sqrt
Array2D sqrt = nj.sqrt(array);

// 对每个元素求sin
Array2D sin = nj.sin(array);

// 对每个元素求cos
Array2D cos = nj.cos(array);

// 对每个元素求tan
Array2D tan = nj.tan(array);
```



### 矩阵乘法

```java
// 创建矩阵
Array2D a0 = nj.array(new double[][]{{0,1,2},{3,4,5},{6,7,8}});
Array2D a1 = nj.array(new double[][]{{0,1,2},{3,4,5},{6,7,8}});

// 相乘，产生一个新矩阵。
Array2D dot = nj.dot(a0, a1);
```



### 求行列式的值

```java
// 创建矩阵
double[][] x = {{1,1,3,6},{4,-5,6,9},{7,8,9,212},{7,8,9,1}};
Array2D array = nj.array(x);

// 求行列式的值
double det = nj.linalg.det(array);
```



### 矩阵求逆

```java
// 创建矩阵
double[][] x = {{4, 2, 1, 5},{8,7,2,10},{4,8,3,6},{6,8,4,9}};
Array2D array = nj.array(x);

// 对矩阵求逆
Array2D invArray = nj.linalg.inv(array);
```


### 矩阵的LU分解

```java
// 创建矩阵
double[][] x = {{9,1,3},{4,5,6},{7,8,9}};
Array2D array = nj.array(x);

// LU分解
Array2D[] lu = nj.linalg.LU(array);

// 获取L矩阵与U矩阵
Array2D l = lu[0];
Array2D u = lu[1];
```












