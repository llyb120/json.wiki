## 基本说明
Obj是Map的实现，表示JSON中的{}，使用o(Object ...objects)进行构造，并有如下特性
* 通常，参数的个数为偶数个，奇数为表示为key，偶数为表示为value
* 当某个key为Map类型时，则会展开这个Map，此时不计算key的位置
* 当某个key为undefined或null时，无论value为何值都将略过这一键值对
* 当某个value为undefined时，无论key为何值都将略过这一键值对
* 当某个key为生成器时，会展开生成器返回的每一项
```java
Obj obj = o();
```



