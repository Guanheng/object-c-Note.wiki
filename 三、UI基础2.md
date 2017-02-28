###01-复习预习

###02-提交代码的意义
- 演示sourceTree.
- Mou - markdown

###03-KSImage插件以及快捷键技巧
- command 全部
- option 一个
- shift 选中

###04-小飞机-背景图片(代码)
- image和imageView的区别?
	- image是图片(照片).
	- imageView是放图片的控件(相框).
- 创建控件显示到view上的标准步骤?
	- 创建对象.
	- 设置内容.
	- 设置大小.
	- addsubview
- 头文件和sb属性的关系?
	- 一般情况下,sb的中设置的属性的名字就是代码中应该敲的名字.

###05-小飞机-飞机按钮(代码)
- 代码如何调用size to fit?
	- -[UIView sizeToFit]

###06-小飞机-计算向上按钮的frame(代码)
- CGRectOffset函数的含义?
	- 在某一个frame大小不变的情况下,进行偏移. 
	
###07-小飞机-计算四个按钮的frame(代码)
- 优化代码

###08-小飞机-监听四个按钮的点击事件(代码)
- -(void)addTarget:(nullable id)target action:(SEL)action forControlEvents:(UIControlEvents)controlEvents;三个参数的含义?
	- 某个继承uicontrol的控件 在controlEvents触发的时候 执行target的action方法.
	
###09-小飞机-实现移动功能
- 当复用代码的时候,如果有涉及到不一样的东西(offset,图片名字,tag)都需要对这个复用代码的方法添加参数.
- 如果在A方法中调用B方法中创建的某个对象,如果拿不到,那么就应该整一个全局的属性,再B方法创建完成后赋值.
	
###10-通过center修改位置
- center是CGPoint类型,是view正中间的点

###11-通过frame修改大小
- 通过frame修改大小时左上角原点不动

###12-通过bounds修改大小
- bounds 和 frame 都是CGRect的类型
- bounds 默认的原点是 0,0
- 通过bounds修改大小时中心点不动
- 小结:center只能修改位置,bounds只能修改大小,frame既能修改位置也能修改大小

###13-通过transform修改位置(平移)
- CGAffineTransformMakeTranslation(**X偏移量**, **Y偏移量**);
- CGAffineTransformTranslate(**在某个transform的基础上-一般为自身**, **X偏移量**, **Y偏移量**);

###14-通过transform修改大小(缩放)
- CGAffineTransformMakeScale(**宽缩放的倍数**, **高缩放的倍数**);
- CGAffineTransformScale(**在某个transform的基础上-一般为自身**, **宽缩放的倍数**, **高缩放的倍数**);

###15-通过transform进行旋转(旋转)
- CGAffineTransformMakeRotation(**旋转的弧度**);
- CGAffineTransformRotate(**在某个transform的基础上-一般为自身**, **旋转的弧度**);

###16-恢复transform形变
- 在发生形变的时候苹果推荐使用transform.
- 形变的时候frame发生变化,bounds不发生变化.
- CGAffineTransformIdentity的含义?
	- 最原始的transform
	
###17-添加和删除视图以及所有子视图
- 如何查看层级结构?
	- 跑起来以后,点那个第一条竖线右边的.长方形的图标.
- 如何删除某个子视图?
	- 调需要删除的姿势图的 removeFromSuperview.
- 如何获取当前视图的所有子视图?
	- 	subviews.
- isKindOfClass 和 isMemberOfClass 的区别?
	- kind 是这个类型或这个类型的子类.
	- member 只判断这个类型.
	
###18-关于frame和bounds
- frame 是一个以**父视图**为坐标系的位置
- bounds 是一个以**自身**为坐标系的位置
- 如果改变了bounds 那么会影响子控件的显示位置

###19-头尾式动画(了解)
- [UIView beginAnimations:nil context:nil];
	- 准备开始动画
- [UIView setAnimationDuration:5];
	- 	设置时间
- [UIView commitAnimations];
	- 	提交动画(真正开始做动画)
	
###20-块动画
- +(void)animateWithDuration:(NSTimeInterval)duration
                 animations:(void (^)(void))animations
                 completion:(void (^__nullable)(BOOL finished))completion;

- +(void)animateWithDuration:(NSTimeInterval)duration
                 animations:(void (^)(void))animations;

- +(void)animateWithDuration:(NSTimeInterval)**duration**
                      delay:(NSTimeInterval)**delay**
     usingSpringWithDamping:(CGFloat)**dampingRatio**
      initialSpringVelocity:(CGFloat)**velocity**
                    options:(UIViewAnimationOptions)**options**
                 animations:(void (^)(void))**animations**
                 completion:(void (^__nullable)(BOOL finished))**completion**;
   - duration : 动画时间
   - delay : 延迟时间
   - dampingRatio : 阻尼系数(弹性) 越小越弹
   - velocity : 速率
   - options : 选项
   - animations : 做动画的代码块
   - completion : 动画完成的代码块 "回调"
   
###21-咻一咻界面搭建
- 使用数码测色计
- 使用RGB的形式设置颜色
- -(void)insertSubview:(UIView *)view belowSubview:(UIView *)siblingSubview;
	- 再siblingSubview下面添加view
- -(void)insertSubview:(UIView *)view aboveSubview:(UIView *)siblingSubview;
	- 再siblingSubview上面添加view	
	
###22-咻一咻功能实现
- 不设置延时的for循环为什么效果不对?
	- 可以理解为计算机速度很快,相当于一瞬间创建了很多view,并且一起做动画.
- 动画完成时记得务必移除控件.	
	
