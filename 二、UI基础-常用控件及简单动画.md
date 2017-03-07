<a name = "01"></a>
###01-程序启动基本原理
- 什么是控制器?
	- 目前,控制器就是view controller,就是一个页面.
- 如何更改启动的控制器的颜色?
	- 选中控制器中的空白部分,在storyboard中,在属性一栏(第四个)backgroundColor.

<a name = "02"></a>
###02-简单的页面搭建
- 更改控制器大小
	- 选中view controller在属性中找size. 
- 什么是控件?
	- 可以和用户交互.我们在使用手机的过程中,组成app的每一部分.(这玩意儿还真不好写)
- 什么是label?
	- 展示文字的控件.
- label如何修改文字内容?
	- 两种方式,双击或者在属性一栏(第四个)
- 如何删除控件?
	- 选中,delete.
- 什么是textField?
	- 输入的控件
- 键盘可能不弹出的解决方案?
	- commond + k,command + shift + k.
- label修改文子内容两种方式的区别?
	- 双击可以自动适应大小
- size to fit的含义?
	- 让控件自动适应内容大小 
- 什么是button?
	- 按钮控件

<a name = "03"></a>
###03-连线的基本操作和目的
- 代码写在哪?
	- viewController.h和viewController.m
- 如何打断点?
	- 点击代码左侧
- 如何将控件连线代码区域?
	- 点击两个圆圈,快捷键command + option + enter.
	- 按住control往代码方向拖.
	- 如果需要获取控件自身,那么拖到类扩展.
	- 如果需要获取控件的动作,那么拖到类实现.
- 将控件连线代码区域的目的?
	- 获取这个"控件",或者获取这个"动作".
- IBOutlet 和 IBAction 的区别?
	- outlet表示获取这个控件自身.
	- action表示获取这个控件的动作.	
- NSLog中\__FUNCTION__的含义?
	- 可以帮助我们输出当前的方法.上课期间用来测试某个方法是否执行,实际工作也仅仅是用来测试.

<a name = "04"></a>
###04-占位符%zd的含义?
- 自动判断%d和%ld
	
<a name = "05"></a>
###05-字符串转换技巧
- @(res).description的含义?
	- 可以获取这个对象的描述信息

<a name = "06"></a>
###06-控制器中箭头的含义?
	- 目前我们可以理解为,跑起来以后第一个现实的界面.
	- "如果这个storyboard是info.plist的stroybaord,那么这个箭头就表示window的根控制器"
	- (简单知道,有"info.plist","window","根控制器"这几个词就可以了)
- 如何更改第一次显示的控制器?
	- 目前的方法,剪头拖拽过去或者选中想要更改的控制器,再storyboard中勾选is initial view controller.

<a name = "07"></a>
###07-常见的连线错误
- 从sb中拖过来的控件更改名字会报错的解决方案? 
	- 右击控件,删除连线.重新连线.
- 一个控件重复连接属性会出现什么情况?
	- 会覆盖之前的控件(对象),一个属性只能对应一个控件(对象)
- 一个按钮重复连接方法会出现什么情况?
	- 多个按钮允许执行同一个方法.
- 一个按钮是否允许执行多个方法
	- yes!

<a name = "08"></a>
###08-常用控件的继承关系
- storyboard中如何查看某个控件的头文件?
	- 第三栏,找到类,点击箭头.
- 判断:所有的类都继承自NSObject?
	- yes.
- label/button/textField的继承关系?
	- UILabel -> UIView -> UIResponder
	- UIButton -> UIControl -> UIView -> UIResponder
	- UITextField -> UIControl -> UIView -> UIResponder
- 在方法中连线,方法的参数sender的含义?
	- 这个控件自己.
- events是在哪个类中定义的?
	- UIControl
- 头文件的特点有哪些(两点)?
	- 越长用的属性和方法,越在最上面.
	- 枚举类型,定义再头文件的最上方.

<a name = "09"></a>
###09-视图控制器和视图的关系
- 视图是什么?
	- 仅仅负责显示.
- 视图控制器是什么?
	- 负责代码逻辑计算.
- 什么是根视图?
	- sb中系统自带的view.
	- 代码中,在控制器里面的对象方法中的self.view. 

<a name = "10"></a>
###10-小飞机需求分析
- 哪些东西组成?
	- 飞机,方向按钮,背景图片. 
- 哪些东西需要连线?
	- 飞机 -> outlet 被控制的控件
	- 方向按钮 -> action 需要操作的控件

<a name = "11"></a>
###11-小飞机界面搭建
- 如何放素材?
	- 拖到Assets文件夹下
- 什么是imageView?
	- 用来现实图片的控件.
- 什么时候会触发button的高亮状态?
	- 鼠标按下并且不抬起的时候
- 如何调整尺寸?
	- 拖动四个角,或者直接再sb中尺寸一栏修改. 

<a name = "12"></a>
###12-小飞机实现向上功能
- iOS中的坐标系原点的位置?
	- 左上角 （与数学中的笛卡尔坐标系相反）
- frame的作用?
	- 表示某个view的位置和大小.
- frame的参照是谁?
	- 父视图,父控件. 
- CGRect是什么类型?
	- 结构体.
- 修改frame的步骤?
	- 先获取这个frame.
	- 修改.
	- 重新赋值frame.
	- (不要问为什么这么麻烦,为什么不能直接修改.语法规定.记死了!)

<a name = "13"></a>
###13-小飞机通过tag区分点击的按钮
- tag的作用和注意点是什么?
	- 用来区分控件.
	- 默认值为0,所以不要从0开始.

<a name = "14"></a>
###14-通过枚举类型识别按钮
- 魔法数字?
	- 可能需要灵活的地方,写死了的一个数字.尽量不要出现
	- 也不要出现没有实际意义的数字.
- 如何快速的写出枚举的代码?
	- enumdef

<a name = "15"></a>
###15-小飞机-背景图片(代码)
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

<a name = "16"></a>
###16-小飞机-飞机按钮(代码)
- 代码如何调用size to fit?
	- -[UIView sizeToFit]

<a name = "17"></a>
###17-小飞机-计算向上按钮的frame(代码)
- CGRectOffset函数的含义?
	- 在某一个frame大小不变的情况下,进行偏移. 

<a name= "18"></a>
###18-小飞机-监听四个按钮的点击事件(代码)
- -(void)addTarget:(nullable id)target action:(SEL)action forControlEvents:(UIControlEvents)controlEvents;三个参数的含义?
	- 某个继承uicontrol的控件 在controlEvents触发的时候 执行target的action方法.

<a name= "19"></a>	
###19-小飞机-实现移动功能
- 当复用代码的时候,如果有涉及到不一样的东西(offset,图片名字,tag)都需要对这个复用代码的方法添加参数.
- 如果在A方法中调用B方法中创建的某个对象,如果拿不到,那么就应该整一个全局的属性,再B方法创建完成后赋值.

<a name= "20"></a>	
###20-通过center修改位置
- center是CGPoint类型,是view正中间的点

<a name= "21"></a>
###21-通过frame修改大小
- 通过frame修改大小时左上角原点不动

<a name= "22"></a>
###22-通过bounds修改大小
- bounds 和 frame 都是CGRect的类型
- bounds 默认的原点是 0,0
- 通过bounds修改大小时中心点不动
- 小结:center只能修改位置,bounds只能修改大小,frame既能修改位置也能修改大小

<a name= "23"></a>
###23-通过transform修改位置(平移)
- CGAffineTransformMakeTranslation(**X偏移量**, **Y偏移量**);
- CGAffineTransformTranslate(**在某个transform的基础上-一般为自身**, **X偏移量**, **Y偏移量**);

<a name= "24"></a>
###24-通过transform修改大小(缩放)
- CGAffineTransformMakeScale(**宽缩放的倍数**, **高缩放的倍数**);
- CGAffineTransformScale(**在某个transform的基础上-一般为自身**, **宽缩放的倍数**, **高缩放的倍数**);

<a name= "25"></a>
###25-通过transform进行旋转(旋转)
- CGAffineTransformMakeRotation(**旋转的弧度**);
- CGAffineTransformRotate(**在某个transform的基础上-一般为自身**, **旋转的弧度**);

<a name= "26"></a>
###26-恢复transform形变
- 在发生形变的时候苹果推荐使用transform.
- 形变的时候frame发生变化,bounds不发生变化.
- CGAffineTransformIdentity的含义?
	- 最原始的transform

<a name= "27"></a>
###27-添加和删除视图以及所有子视图
- 如何查看层级结构?
	- 跑起来以后,点那个第一条竖线右边的.长方形的图标.
- 如何删除某个子视图?
	- 调需要删除的姿势图的 removeFromSuperview.
- 如何获取当前视图的所有子视图?
	- 	subviews.
- isKindOfClass 和 isMemberOfClass 的区别?
	- kind 是这个类型或这个类型的子类.
	- member 只判断这个类型.

<a name= "28"></a>
###28-关于frame和bounds
- frame 是一个以**父视图**为坐标系的位置
- bounds 是一个以**自身**为坐标系的位置
- 如果改变了bounds 那么会影响子控件的显示位置

<a name= "29"></a>
###29-头尾式动画(了解)
- [UIView beginAnimations:nil context:nil];
	- 准备开始动画
- [UIView setAnimationDuration:5];
	- 	设置时间
- [UIView commitAnimations];
	- 	提交动画(真正开始做动画)

<a name= "30"></a>	
###30-块动画
- `+(void)animateWithDuration:(NSTimeInterval)duration
                 animations:(void (^)(void))animations
                 completion:(void (^__nullable)(BOOL finished))completion;`

- `+(void)animateWithDuration:(NSTimeInterval)duration
                 animations:(void (^)(void))animations;`

- `+(void)animateWithDuration:(NSTimeInterval)**duration**
                      delay:(NSTimeInterval)**delay**
     usingSpringWithDamping:(CGFloat)**dampingRatio**
      initialSpringVelocity:(CGFloat)**velocity**
                    options:(UIViewAnimationOptions)**options**
                 animations:(void (^)(void))**animations**
                 completion:(void (^__nullable)(BOOL finished))**completion**;`
   - duration : 动画时间
   - delay : 延迟时间
   - dampingRatio : 阻尼系数(弹性) 越小越弹
   - velocity : 速率
   - options : 选项
   - animations : 做动画的代码块
   - completion : 动画完成的代码块 "回调"
   
<a name= "31"></a>
###31-咻一咻界面搭建
- 使用数码测色计
- 使用RGB的形式设置颜色
- `-(void)insertSubview:(UIView *)view belowSubview:(UIView *)siblingSubview;`
	- 再siblingSubview下面添加view
- `-(void)insertSubview:(UIView *)view aboveSubview:(UIView *)siblingSubview;`
	- 再siblingSubview上面添加view	
	
<a name= "32"></a>
###32-咻一咻功能实现
- 不设置延时的for循环为什么效果不对?
	- 可以理解为计算机速度很快,相当于一瞬间创建了很多view,并且一起做动画.
- 动画完成时记得务必移除控件.	

<a name= "33"></a>
###33-KSImage插件以及快捷键技巧
- command 全部
- option 一个
- shift 选中