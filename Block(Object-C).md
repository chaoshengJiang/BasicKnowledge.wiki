## block
简介：译为块(C、 OC和C++), 在OC属于对象，也就是说可以被添加到像NSArray 和 NSDictionary这样的集合中，还具有从封闭范围捕获值的能力。
块是一个独立的代码片段，始终存在于另一个编程结构的范围内,如在一个方法的主体。块可以捕获 快外变量的值，但外部对于块内发生的事情一无所知。在块内如果要修改局部变量的值，需要用__block修饰局部变量。

功能:创建不同的代码段,可以像传值一样传递给方法或函数。

### 一声明、定义、赋值和调用<br/>
**1.1 声明**<br/>
定义返回值类型(^block变量名) (形参列表) = ^(形参列表) { ... };<br/>
int (^myBlock) (int) = ^(int paraOne, int paraTwo,...) { return 0 };<br/>
返回值类型通常省略，根据返回值的类型来决定最终类型，如果没有return语句，则返回类型默认为void。block声明的语法和C函数非常相似，不同之处在于block有脱字符^。</br>
>int (^myBlock1) (NSString *paramOne, int paramTwo); //返回int 类型NSString 名称paramOne;类型NSString 名称paramTwo<br/>
void (^myBlock2) (NSString *content); //无返回类型，参数类型NSString 参数名称content<br/>
void (^myBlock3) (void);//无返回类型，无参数<br/>
NSString  (^myBlock4) (void);//返回int，无参数<br/>
NSString  (^myBlock5) (NSString *, int);//返回类型为NSString， 参数名称省略，类型为NSString, int
>
**1.2 定义**<br/>
^返回值类型(参数列表) {<br/>
&emsp;...主体...<br/>
&emsp;return 返回值<br/> 
};<br/>
* 返回值类型：一般省略。返回类型和块声明时返回类型相同。<br/>
* 参数列表：与块的声明不同的是这里参数名称不可省略。如果参数列表有多个参数，则声明和定义的参数顺序应相同。<br/>
* 块主体：大括号{}标志块的开始和结束。如果有返回值，结束时会return返回值。因为整个block被视为一个变量，结束处大括号的分号';',不可省略。<br/>
简单示例：<br/>
^(double value1, int value2) {
&emsp;return value1 * value2);<br/>
}

**1.3 赋值与调用**<br/>
//声明一个块变量<br/>
double (^multiplyTwoValues)(double, double);<br/>
//赋值<br/>
multiplyTwoValues = ^(double value1, double value2) {<br/>
&emsp;return value1 + value2;<br/>
};<br/>
//调用<br/>
double value = multiplyTwoValue(1, 2);  

### Block调用局部变量  
除了包含可执行代码，block还能具有调用其以外的值的能力，如果在一个方法内声明了一个块，该块可以获取方法内任何变量，也就是说可以获取局部变量。  
1.可以捕获局部变量的值；但是不能修改局部变量的值。  
2.在定义的时候具有了值。  
> int value = 10;  
void(^myBlock)(void) = ^(void){  
&emsp;&emsp;NSLog（@”value:%d", value);    
}  
value = 11;  
myBlock();  
>打印结果：value:10;  





















