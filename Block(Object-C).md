## block
简介：译为块(C、 OC和C++), 在OC属于对象，也就是说可以被添加到像NSArray 和 NSDictionary这样的集合中，还具有从封闭范围捕获值的能力。
块是一个独立的代码片段，始终存在于另一个编程结构的范围内,如在一个方法的主体。块可以捕获 块外变量的值，但外部对于块内发生的事情一无所知。在块内如果要修改局部变量的值，需要用__block修饰局部变量。

功能:创建不同的代码段,可以像传值一样传递给方法或函数。

###  声明、定义、赋值和调用<br/>
**1 声明**<br/>
定义返回值类型(^block变量名) (形参列表) = ^(形参列表) { ... };<br/>
int (^myBlock) (int) = ^(int paraOne, int paraTwo,...) { return 0 };<br/>
返回值类型通常省略，根据返回值的类型来决定最终类型，如果没有return语句，则返回类型默认为void。block声明的语法和C函数非常相似，不同之处在于block有脱字符^。</br>
>int (^myBlock1) (NSString *paramOne, int paramTwo); //返回int 类型NSString 名称paramOne;类型NSString 名称paramTwo<br/>
void (^myBlock2) (NSString *content); //无返回类型，参数类型NSString 参数名称content<br/>
void (^myBlock3) (void);//无返回类型，无参数<br/>
NSString  (^myBlock4) (void);//返回int，无参数<br/>
NSString  (^myBlock5) (NSString *, int);//返回类型为NSString， 参数名称省略，类型为NSString, int
>
**2 定义**<br/>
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

**3 赋值与调用**  
//声明一个块变量  
double (^multiplyTwoValues)(double, double);<br/>
//赋值<br/>
multiplyTwoValues = ^(double value1, double value2) {<br/>
&emsp;return value1 + value2;<br/>
};<br/>
//调用<br/>
double value = multiplyTwoValue(1, 2);  

### Block调用局部变量  
除了包含可执行代码，block还能具有调用其以外的值的能力，如果在一个方法内声明了一个块，该块可以获取方法内任何变量，也就是说可以获取局部变量。  
* 可以捕获局部变量的值；但是不能修改局部变量的值。  
* 在定义的时候具有了值。  
> int value = 10;  
void(^myBlock)(void) = ^(void){  
&emsp;&emsp;NSLog（@”value:%d", value);    
}  
value = 11;  
myBlock();  
打印结果：value:10；而非 value:11。  
>  
* 用__block修改局部变量。  
1. 如果需要在块中修改局部变量的值，可以使用__block修饰局部变量的值。修饰后的局部变量保存于块和局部变量的共享存储中。  
例如:  
>__block int value = 10;  
    void(^myBlock)(void) = ^(void) {  
&emsp;&emsp;NSLog(@"value:%d", value);  
    };  
    value = 11;  
    myBlock();  
打印结果：value:11。 
>  
2. block修饰的局部变量值也可以在块中修改。  
>__block int value = 10;  
    void(^myBlock)(void) = ^(void) {  
&emsp;&emsp;value = 11;  
    };  
    myBlock();  
    NSLog(@"value:%d", value);  
打印结果:value:11。  
>  
### block内捕获全局变量  
* 在block中可以捕获全局变量的值。  
* 在block中可以直接修改全局变量的值(不需要在全局变量前添加修饰)。  
* 在定义block后，调用前改变全局变量的值，在调用block时，全局变量值是修改后的值。  

### block内捕获静态变量  
用块获取静态变量的值、修改静态变量的值等与处理全局变量的值方法一致。  
* 在block中可以获取静态变量的值。  
* 在block中可以直接修改静态变量的值。  
* 在block定义前、调用前修改静态变量的值，调用的静态变量的值是修改后的值。  
>总结:  
>1. 全局变量和静态变量不需修饰，直接可以获取并且修改；局部变量可以获取，但是不能直接修改，需要__block修饰才能修改。  
>2. 在块定义后、调用前修改变量的值，调用时全局变量和静态变量统一为修改后的值；而对于局部变量，有__block修饰的局部变量，则为修改后的值，反之为修改前的值。

### 将块作为方法或函数的参数传递  
框架中典型使用块的示例：  
* 当现实模态视图控制器时，如果要在视图控制器显示之后处理某些内容。
>[self presentViewController:viewController animated:YES completion:^{  
&emsp;// Other code related to view controller presentation.  
}]; 
* 执行UIView动画。   
>[UIView animateWithDuration:0.5  
&emsp;&emsp;        animations:^{  
&emsp;&emsp;&emsp;&emsp;// Animation related code here...  
&emsp;&emsp;        }  
&emsp;&emsp;        completion:^(BOOL finished) {  
&emsp;&emsp;&emsp;&emsp;// Any completion handler related code here...  
&emsp;&emsp;        }];  
>
学习完成处理程序，通过完成处理程序返回结果，而不是将结果返回给调用者。  
定义方法:  
> -(void)addNumber:(int)number1 withNumber:(int)number2 andCompletionHandler:(void(^)(int result))completionHandler;  
>
实现方法:  
> -(void)addNumber:(int)number1 withNumber:(int)number2 andCompletionHandler:(void (^)(int))completionHandler{  
&emsp;int result = number1 + number2;  
&emsp;completionHandler(result);  
}  
>
调用方法:  
>[Object addNumber:1 withNumber:2 andCompletionHandler:^(int result) {  
&emsp;NSLog(@"result: %i",result);  
 }];  
输出结果:result:3。  
>
最好的做法是只对方法使用一个块参数。如果该方法还需要其他非块参数，则该块应该是最后一个参数。  
### block避免循环引用  
如果在块中使用self，需要考虑其对内存管理的影响。  
块对捕获的任何对象都是强引用(包括self)，如果对象内部有一个block属性，而在block内部有访问了该对象(self),会造成循环引用。  
示例:  
>@interface ViewController()  
@property(copy) void(^myBlock)(void);  
@end  
***
>-(void)initMyBlock{   
&emsp;self.myBlock = ^ {  
&emsp; &emsp;[self 方法1];// Capturing a strong reference to self; Create strong reference cycle  
&emsp;};   
}  
>
在上面的代码中，编译器会在[self doSomething]处发出警告，提醒循环引用。更复杂的示例可能涉及到对象间的多个循环引用，从而使其更难以诊断。  
_**解决方案:最好的方法是捕获一个弱引用的self。**_ 
> -(void)initMyBlock{  
&emsp;ViewController *__weak weakSelf = self;  
&emsp;self.myBlock = ^{  
&emsp;&emsp;[weakSelf 方法];//Capture the weak reference to avoid the reference cycle  
&emsp;};   
}
>  
通过捕获self的弱指针，myBlock对ViewController对象成为弱引用。如果在调用块之前释放ViewController对象，weakSelf指针会被设为nil。  
>与__weakSelf相反的是__strong，因为__strong是默认的属性，所以不需要明确的指出。  

如果在块内多次使用到weakSelf,第一次调用weakSelf时weakSelf存在，但后面再次调用weakSelf时，weakSelf可能已被释放，这时就需要把weakSelf转换为强引用类型，不再需要时需要手动释放vc。如下所示:  
>ViewController *__weak weakSelf = self;  
ViewController *vc = wealSelf;  
if(vc) {  
&emsp;[self.propertyAnimator addCompletion:^(UIViewAnimationPosition finalPosition){    
&emsp;&emsp;...  
&emsp;};  
}  
vc = nil;  

在上面的代码中，需要先将weakSelf转换为强引用的vc，判断vc是否存在。不能先判断weakSelf是否存在，后转换为vc，因为可能判断时weakSelf存在，转换时已被释放。 

### block的分类  
1. NSGlobalBlock:类似函数，位于text段。  
>int(^block1)(int, int) = ^ int (int a, int b) {  
&emsp;&emsp;return a + b;  
};  
NSLog(@"%@", block1);  
打印结果:<__NSGlobalBlock__: 0x10e6b0090>; 使用全局变量或者静态变量也为NSGlobalBlock。

2. NSMallocBlock:位于堆内存。  
>int base = 100;  
int(^block2)(int, int) = ^ int (int a, int b) {  
&emsp;&emsp;return base + a + b;  
};  
NSLog(@"%@", block2);  
打印结果:<__NSMallocBlock__: 0x61000005a9a0>;使用类变量也为NSMallocBlock。  

为什么block1类型是NSGlobalBlock，而block2类型是NSMalloc?  
它们的区别在于，block1没有使用block以外的任何外部变量，block不需要建立局部变量值的快照，这使它与函数没有任何区别。  

***

基础知识:  
1.ARC和MRC都是基于引用计数的内存管理，其本质是一样的，只不过ARC在编译期自动化的做了内存引用计数的管理，使得系统可以在适当的时候保留内存，适当的时候释放内存。  
>
参考资料:  
* [Block的用法](https://github.com/pro648/tips/wiki/Block的用法)