
#回调--精妙的编程思想#
> 我们在学习工作中都会时常听说到回调，面向对象编程的语言中几乎处处是回调的痕迹。回调作为一种思想，应用十分广泛，也非常的精妙。

## 1.轮询与推送 ##

说到回调，不得不首先提一下轮询与推送，因为回调与推送有着异曲同工之妙，几乎可以说回调与推送的思想是一样的。轮询与推送都是为了协调两件或多件事情。当A做了某件事时，B也要跟着发生一件事。这时候就需要耍点手段去告诉B，A已经发生了。轮询与推送就是为了这种情况存在。
<p>
不说虚的，举个例子，我们用QQ撩妹时，有点软件常识的人都应该知道，聊天软件几乎都是CS模式，也就是说我们QQ客户端并不是与妹子的QQ客户端直接建立连接，而是我们的客户端跟妹子的客户端都连接到了服务器上，我们向服务器发送消息，服务器把我们的消息转发给妹子。当我们把消息发送给服务器时，妹子的客户端如何知道现在有发给她的消息了？？？？ 这时候有两种方法可以实现，首先就是使用轮询。即每隔一定的时间访问一下服务器，有没有数据，有数据就拿走。这时候轮询的时间间隔与用户体验息息相关。如果每1小时轮询一次，发了消息，妹子可能1个小时后才收到。哈哈，这时候肯定要骂娘了~~。另一种方式是推送，当服务器接收到消息后，主动把消息发送给妹子的客户端，这样妹子就可以接收到了。
<p>
回调的思想与推送很相似，我们把主动权交给A，当他发生时，让他去告诉B。这样便实现了A,B之间的协调。

## 回调函数 ##
经常可以听到回调函数这个词，回调函数运用了回调的思想。当用到回调函数时，我们并没有去显性的调用它，我们要做的往往只是重写它，当满足一定条件时，系统会自己去调用它（感觉很神秘，其实系统代码也是人写的，他会在代码中做判断，当某件事发生时，去调用你写的这个函数。比如说，音乐播放器播放结束时，有一个播放结束的回调，当音乐文件读到末尾时，调用你的函数~~~）。记起来了么？？？记不得就看下面的代码吧。
<p>
在Android开发中，使用SurfaceView时，要实现SurfaceHolder.Callback接口。这个接口中有以下三个方法。

    @Override
	public void surfaceChanged(SurfaceHolder holder, int format, int width,
			int height) {
		
		// TODO Auto-generated method stub
	}

	@Override
	public void surfaceCreated(SurfaceHolder holder) {
		// TODO Auto-generated method stub

	}

	@Override
	public void surfaceDestroyed(SurfaceHolder holder) {
	}
Android开发文档告诉我们，要我们在surfaceCreated中做初始化，告诉我们surfaceview被创建时会调用这样方法，surfaceDestroyed中做资源的回收工作，surfaceview销毁时会调用。然后，我们就乖乖的安装文档说的照做了，但是我们没有去调用呀~  其实根本不需要我们调用，系统帮我们完成。这些就是回调函数。当surfaceview被创建时，系统自动帮我们完成。（可以自己去阅读一下源码~~）

另一个回调函数的例子也是很常见的。我们使用Handler的时候，都要重写handleMessage函数，在这个函数中做处理消息的工作。handleMessage也是一个回调函数，我们只负责重写，系统在接收到消息之后会自动调用handleMessage函数。

## 编写回调 ##

当我们对调有一定了解之后，我们可以自己去编写一个回调。

    
    public class TestClass {
    	
    	private MyInterface mi;
    	public void test()
    	{
    		int i=0;
    		while(i<1000)
    		{			
    			if(i==0)
    			{
    				if(mi!=null)mi.start();
    			}
    			if(i==999)
    			{
    				if(mi!=null)mi.end();
    			}
    			i++;
    		}
    		
    	}
    	public void setListener(MyInterface mi)
    	{
    		this.mi = mi;
    	}
    	
    	
    	public interface MyInterface {
    		public void start();
    		public void end();
    
    	}
    }

<p>

    public class Main {
    	public static void main(String[] args)
    	{
    		
    		TestClass mTestClass = new TestClass();
    		TestClass.MyInterface mi = new TestClass.MyInterface() {
    			
    			public void start() {
    				// TODO Auto-generated method stub
    				System.out.println("开始了~~~，哈哈");
    			}
    			
    			public void end() {
    				// TODO Auto-generated method stub
    				System.out.println("结束了~~~，呜呜");
    			}
    		};
    		mTestClass.setListener(mi);
    		mTestClass.test();
    		
    		
    		
    		
    	}
    
    }

以上便是我们编写的一个很简单的回调。把对象mi的引用通过mTestClass.setListener(mi);传递给mTestClass对象，这样当mTestClass的test方法执行开始，结束时就会调用我们重写的的start,end方法。如果TestClass是系统的代码,Main是我们的代码，有没有发现我们没有调用start,end方法，但是他们也执行了，哈哈哈~~  其实是系统帮我们调用了。

<p>
看完以上代码，你有没有发现很熟悉~~~。没有，泥马~ 这不是跟Android，MFC中各种监听器的写法么？？？？发现新大陆呀~~ 别傻了~其实监听器就是来的，我们负责实现监听器对象，在里面在我们想做的事情，然后把句柄交个要监听的对象，当满足条件时，监听器的方法被调用。


		
		View.OnClickListener listener = new OnClickListener() {
			
			@Override
			public void onClick(View v) {
				
			}
		};
		
		button.setOnClickListener(listener);
		
## 总结 ##

用最简短，最庸俗的话去总结它~ 那就是：把控制权交给对方，把函数句柄交个对方，让对方负责调用，调用的时间由对方决定。


    


