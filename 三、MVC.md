###02-序列帧动画概念和拖拽文件细节
- 拖拽文件的时候勾选copy item if needed,creat group,targets

###03-序列帧动画实现
- 方法1
	- -[UIImage animatedImageWithImages:**动画数组** duration:**持续时间**]; // 可以获取一个能做动画的UIImage对象
- 方法2
	- self.imageView.animationImages = array; // 装图片的数组(需要做动画的图片数组)
    - self.imageView.animationDuration = 2; // 动画时间
    - self.imageView.animationRepeatCount = 1; // 重复次数 0 表示重复 
    - [self.imageView startAnimating]; // 开始序列帧动画

###04-图片浏览器-需求分析和plist
- plist能用来存数据.

###05-图片浏览器-界面搭建和多行label细节
- 使用多行label需要修改number of lines为0 并且 要有足够的frame

###06-图片浏览器-NSBundle介绍
- [NSBundle mainBundle]是iOS程序的"包".
- 包含所有的素材,plist,可执行文件,编译后的sb.

###07-图片浏览器-两种加载plist的方式
- // 方法1，通过文件路径加载（本地）
- NSString *path = [[NSBundle mainBundle] pathForResource:@"images.plist" ofType:nil];
- NSArray *images = [NSArray arrayWithContentsOfFile:path];
- // 方法2，通过文件 URL 加载(本地／网络)
- NSURL *url = [[NSBundle mainBundle] URLForResource:@"images.plist" withExtension:nil];
- NSArray *images = [NSArray arrayWithContentsOfURL:url];

###08-图片浏览器-代码连线和拖图片素材

###09-图片浏览器-实现第一张图片和描述信息

###10-图片浏览器-实现功能

###11-图片浏览器-内存问题
- 通过imageNamed: 方法建立的图片,系统会进行缓存,程序员无法销毁.
- 通过imageWithContentsOfFile: 建立的图片,使用完成之后,会自动被释放.
- 如何选择图像方法：
    - 常用的图像，(小的按钮／背景)素材，放在 Assets 中，使用 imageNamed 加载，性能高
    - 临时使用的图像，放在 Bundle 中，获取其他本地路径(后续会讲)，使用 imageWithContentsOfFile 加载，使用完成立即释放！
    
###12-MVC简单介绍和类前缀
- 模型 : 数据
- 视图 : 负责显示
- 控制器 : 处理逻辑,如跳转界面
- 类前缀苹果推荐使用三个或三个以上字母,防止重名

###13-应用管理-需求分析
- 九宫格概念
- 每一块儿分为 imageView,label,button

###14-应用管理-项目准备和xib简介
- sb:描述控制器
- xib:描述视图

###15-应用管理-定义xib视图
- 新建一个user interface -> empty

###16-应用管理-两种加载xib的方式
- 从 NSBundle加载XIB,只需要在第一个参数传入 XIB 的文件名，注意：没有扩展名
- 方法1，iOS 2.0 的方法
	- UIView *appView = [[NSBundle mainBundle] loadNibNamed:@"CZAppView" owner:nil options:nil].lastObject;
- 方法2，iOS 4.0 的方法，做了内存优化
	- 1.XIB 的文件名
	- UINib *nib = [UINib nibWithNibName:@"CZAppView" bundle:nil];
	- 2.Bundle 名，如果传入 nil，会自动从 mainBundle 获取
	- UIView *appView = [nib instantiateWithOwner:nil options:nil].lastObject;
	
###17-应用管理-使用类方法加载xib
- 在自定义View中,新建类方法返回自己的实例,然后加载xib.
- MVC中V负责显示,C只需要拿到这个视图,至于这个视图是怎么来的,C不需要关心.

###18-应用管理-九宫格布局

###19-应用管理-加载plist
- 从.m中,把已经连过线的属性直接复制粘贴到.h，连线不会受到影响
- 有多少个小的view是根据数据来决定的.

###20-应用管理-通过字典设置数据
- 显示数据应该是view做的事情.

###21-应用管理-通过模型设置数据


###22-捋一遍
- 作为模型
	- 有和字典一样的属性
	- 有一个根据字典返回自己的方法 
- 作为view
	- 有一个返回自己的实例的方法(至于怎么创建的 无所谓) 
	- 在.h 里面有一个用来接收模型类型的属性
	- 在.m 里面应该有需要显示值的子控件
	- 重写set模型的方法,先模拟系统的_xx=xx,把数据放在子控件当中
- 作为controller
	- 解析数据,注意转化成模型.步骤(路径,解析临时数组,创建可变数组,遍历获取字典,字典转模型,把模型添加到可变数组中,返回).
	- 根据view提供的方法添加到视图上(c不关心view具体是如何创建的),并且,把解析的模型数据复制给view.h里面用来接收模型类型的属性
