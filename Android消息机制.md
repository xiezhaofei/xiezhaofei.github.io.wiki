# Android消息机制 #
> Handler,MessageQueue,Looper运行原理分析
### 在Android开发中,Handller经常会被用到。作为菜鸟的我，Hnaldler用得最多的地方是在子线程中发送消息，在UI线程中更新界面。Android系统中不能在子线程中更新UI，这是众所周知的（虽然刚接触的时候傻傻搞不懂~~~）。为什么不让我们在子线程中修改UI??(麻蛋，有不是我写的，我怎么知道~~)，大概原因是这样的，如果多个线程同时修改UI，那么UI将处于不可预期的状态，Android系统也许就不那么健壮了~（虽然目前也不怎么健壮！） ，有一个解决的方法是给UI控件加互斥锁，但这会影响线程并发性，性能也是硬伤~~  于是乎，Android采用了只有主线程可以修改UI的策略，其他线程想修改UI必须委托UI线程，于是乎，Handler机制就出现了~~###

## Looper运行原理 ##
我们都知道，在子线程中不能直接创建Handler对象，创建前需要调用Looper.prepare().那么在这个方法中执行了什么？？？为什么执行了这行代码就可以使用handler了？？以下是prepare函数源码：

    public static void prepare() {
        prepare(true);
    }
<p>调用了掉参数的prepare(boolean);

    private static void prepare(boolean quitAllowed) {
    	if (sThreadLocal.get() != null) {
    		throw new RuntimeException("Only one Looper may be created per thread");
    	}
    	sThreadLocal.set(new Looper(quitAllowed));
    }

这里涉及到一个ThreadLocal<Looper>类型的一个对象。ThreadLocal是一个线程本地的存储类，存储线程里面的数据。在条件语句里面，判断线程是否已经有了Looper对象，如果已经有了Looper对象，那么会抛出异常，因为一个线程中只能创建一个Looper对象。（从这里我们可以知道，在子线程里面调用Looper.prepare,不能写在构造函数里面，因为线程的构造函数是在创建这个线程的线程中执行的！！！！！，正确的写法是在run方法中执行）。如果还没有Looper对象，那么创建一个Looper对象，并把他存入ThreadLocal中。这里调用了Looper(quitAllowed)构造函数。看看里面干了什么？

     private Looper(boolean quitAllowed) {
    	mQueue = new MessageQueue(quitAllowed);
    	mThread = Thread.currentThread();
     }
看到这里，答案也就出来了，这里创建了一个MessageQueue对象。参数的意思是：停止时是马上停止还是先把MessageQueue里面的message处理完在停止。子线程默认是没有MessageQueue的，因此创建handler会异常，必须先创建MessageQueue。当然，这样说还没有说服力，我们用源码说话。看看new Handler()的时候做了什么？以下是源码

    public Handler() {
        this(null, false);
    }
	public Handler(Callback callback, boolean async) {
        if (FIND_POTENTIAL_LEAKS) {
            final Class<? extends Handler> klass = getClass();
            if ((klass.isAnonymousClass() || klass.isMemberClass() || klass.isLocalClass()) &&
                    (klass.getModifiers() & Modifier.STATIC) == 0) {
                Log.w(TAG, "The following Handler class should be static or leaks might occur: " +
                    klass.getCanonicalName());
            }
        }

        mLooper = Looper.myLooper();☆☆☆☆☆☆☆☆☆☆☆
        if (mLooper == null) {
            throw new RuntimeException(
                "Can't create handler inside thread that has not called Looper.prepare()");
        }
        mQueue = mLooper.mQueue;
        mCallback = callback;
        mAsynchronous = async;
    }

Handler(),里面调用了Handler(callback,boolean);我们看标了五角星的代码。

    public static Looper myLooper() {
        return sThreadLocal.get();
    }

哈哈，看到这里就可以了，这里调用了我们刚刚说过的ThreadLocal的get方法，返回的是Looper对象，如果我们刚刚没有调用Looper.prepare(),那么这里返回为空，mLooper就为空，会抛出Can't create handler inside thread that has not called Looper.prepare()异常。现在知道这个异常从哪里抛出来的了吧~~~。

调用Looper.prepare()方法后，还需要调用Looper.loop()开启消息循环，我们看看里面做了什么东西。

    public static void loop() {
        final Looper me = myLooper();
        if (me == null) {
            throw new RuntimeException("No Looper; Looper.prepare() wasn't called on this thread.");
        }
        final MessageQueue queue = me.mQueue;

        // Make sure the identity of this thread is that of the local process,
        // and keep track of what that identity token actually is.
        Binder.clearCallingIdentity();
        final long ident = Binder.clearCallingIdentity();

        for (;;) {
            Message msg = queue.next(); // might block
            if (msg == null) {
                // No message indicates that the message queue is quitting.
                return;
            }

            // This must be in a local variable, in case a UI event sets the logger
            Printer logging = me.mLogging;
            if (logging != null) {
                logging.println(">>>>> Dispatching to " + msg.target + " " +
                        msg.callback + ": " + msg.what);
            }

            msg.target.dispatchMessage(msg)处理消息的逻辑在这里！！！！！！！！！

            if (logging != null) {
                logging.println("<<<<< Finished to " + msg.target + " " + msg.callback);
            }

            // Make sure that during the course of dispatching the
            // identity of the thread wasn't corrupted.
            final long newIdent = Binder.clearCallingIdentity();
            if (ident != newIdent) {
                Log.wtf(TAG, "Thread identity changed from 0x"
                        + Long.toHexString(ident) + " to 0x"
                        + Long.toHexString(newIdent) + " while dispatching to "
                        + msg.target.getClass().getName() + " "
                        + msg.callback + " what=" + msg.what);
            }

            msg.recycleUnchecked();资源回收！！！！！！提高性能
        }
    }

前面的代码都比较简单，注意for循环里面的代码就可以，这个for循环是一个无限循环，很容易理解，开启消息循环，不断的去访问MessageQueue队列，如果有消息，那么处理消息。
<p>
处理消息的逻辑代码已经在上面标出了，接下来涉及到的是Handler的工作原理。这里msg.recycleUnchecked()这行代码值得注意。我们查看源码：

    void recycleUnchecked() {
        // Mark the message as in use while it remains in the recycled object pool.
        // Clear out all other details.
        flags = FLAG_IN_USE;
        what = 0;
        arg1 = 0;
        arg2 = 0;
        obj = null;
        replyTo = null;
        sendingUid = -1;
        when = 0;
        target = null;
        callback = null;
        data = null;

        synchronized (sPoolSync) {
            if (sPoolSize < MAX_POOL_SIZE) {
                next = sPool;
                sPool = this;
                sPoolSize++;
            }
        }
    }

这里利用一个缓冲池，把使用过的Message对象缓冲起来，达到重复利用的目的。在日常开发中常见到这种优化方法！！！

## Handler的运行原理 ##
通过前面的Looper，我们已经大概知道消息是怎么处理的，那就是不断的从消息队列中取出取出消息，然后在dispatchmessage里面处理。
### 首先消息是如何被放到messagequeue里面的 ###
#### 这里简要介绍Message对象 ####
Message类里面封装了很多变量，包括我们刚提到的，为了提高性能而Message对象回收池。还有不得不提的一个变量，Message.target;这个target变量是一个Handler类型，这也就是变相的告诉我们，这个message要由这个handler对象处理。（message中有很多好东西，可以自己看看源码）。

#### Handler获取message对象 ####
获取message对象的方法很多，这里看一种常用的。。。。。。。

    Message msg1 = handler.obtainMessage();
    Message msg1 = handler.obtainMessage(int what);

第一行得到一个没有what表示的message，第二行得到message的时候给what属性赋值了。仅仅查看第一行的代码。

    public final Message obtainMessage()
    {
    	return Message.obtain(this);
    }
    public static Message obtain(Handler h)
    {
    	Message m = obtain();
        m.target = h;
        return m;
    }
	public static Message obtain() {
        synchronized (sPoolSync) {
            if (sPool != null) {
                Message m = sPool;
                sPool = m.next;
                m.next = null;
                m.flags = 0; // clear in-use flag
                sPoolSize--;
                return m;
            }
        }
        return new Message();
    }

如果message池有message对象，直接返回利用，否则重新创建一个。

#### 发送消息到任务队列 ####
获取到message对象之后，把message发送到任务队列，发送的方法有多个，比如：Message.sendToTarget(); Handler.sendMessage();

	public void sendToTarget() {
        target.sendMessage(this);
    }
发现Message.sendToTarget()也是通过Handler.sendMessage()实现的。

	public final boolean sendMessage(Message msg)
    {
        return sendMessageDelayed(msg, 0);
    }

	public final boolean sendMessageDelayed(Message msg, long delayMillis)
    {
        if (delayMillis < 0) {
            delayMillis = 0;
        }
        return sendMessageAtTime(msg, SystemClock.uptimeMillis() + delayMillis);
    }

	public boolean sendMessageAtTime(Message msg, long uptimeMillis) {
        MessageQueue queue = mQueue;
        if (queue == null) {
            RuntimeException e = new RuntimeException(
                    this + " sendMessageAtTime() called with no mQueue");
            Log.w("Looper", e.getMessage(), e);
            return false;
        }
        return enqueueMessage(queue, msg, uptimeMillis);
    }

	private boolean enqueueMessage(MessageQueue queue, Message msg, long uptimeMillis) {
        msg.target = this;
        if (mAsynchronous) {
            msg.setAsynchronous(true);
        }
        return queue.enqueueMessage(msg, uptimeMillis);
    }

我们发现这些函数，我调你，你调他~~调得不亦乐乎。看到末尾，我们看到只有价值的一行代码，return enqueueMessage(queue, msg, uptimeMillis)。参数的意思是，在uptimeMillis这个时间往queue这个队列发送msg，这个消息。这明显就是一个入队的操作。至此，已经完成将一个message压人队列。
<p>
## MessageQueue工作原理 ##
前面我们看到，把消息压入消息队列最终会调用MesssageQueue.enqueueMessage(Message msg,long when),
这个函数的源码如下：

    boolean enqueueMessage(Message msg, long when) {
        if (msg.target == null) {
            throw new IllegalArgumentException("Message must have a target.");
        }
        if (msg.isInUse()) {
            throw new IllegalStateException(msg + " This message is already in use.");
        }

        synchronized (this) {
            if (mQuitting) {
                IllegalStateException e = new IllegalStateException(
                        msg.target + " sending message to a Handler on a dead thread");
                Log.w("MessageQueue", e.getMessage(), e);
                msg.recycle();
                return false;
            }

            msg.markInUse();
            msg.when = when;
            Message p = mMessages;
            boolean needWake;
            if (p == null || when == 0 || when < p.when) {
                // New head, wake up the event queue if blocked.
                msg.next = p;
                mMessages = msg;
                needWake = mBlocked;
            } else {
                // Inserted within the middle of the queue.  Usually we don't have to wake
                // up the event queue unless there is a barrier at the head of the queue
                // and the message is the earliest asynchronous message in the queue.
                needWake = mBlocked && p.target == null && msg.isAsynchronous();
                Message prev;
                for (;;) {
                    prev = p;
                    p = p.next;
                    if (p == null || when < p.when) {
                        break;
                    }
                    if (needWake && p.isAsynchronous()) {
                        needWake = false;
                    }
                }
                msg.next = p; // invariant: p == prev.next
                prev.next = msg;
            }

            // We can assume mPtr != 0 because mQuitting is false.
            if (needWake) {
                nativeWake(mPtr);
            }
        }
        return true;
    }

首先是一些判断，核心代码主要在for循环中，即根据时间插入到队列的合适位置。

## 处理消息 ##
通过前面我们已经了解到，Handler如何把Message压入MessageQueue中，Looper如何通过死循环从MessageQueue取出Message。取出消息后由Handler处理。（通过代码可以看到默认情况下message由哪一个handler压入队列，取出后就由哪个handler处理。message通过自身的target属性与一个handler联系在了一起。那么不同的message可以跟不同的handler相关联，因此我们可以断定，同一个线程中可以有不同的handler对象。。。麻蛋，以前面试的时候被问到，答不上来！！）
<p>
通过前面我们已经知道取出消息后，调用了handler.dispatchMessage(msg);
我们查看他的源码，如下：

    /**
     * Handle system messages here.
     */
    public void dispatchMessage(Message msg) {
        if (msg.callback != null) {
            handleCallback(msg);  <--- A
        } else {
            if (mCallback != null) { <----- B
                if (mCallback.handleMessage(msg)) {
                    return;
                }
            }
            handleMessage(msg);  <--- C
        }
    }

msg.callback,是个runnable对象~~，这个对象是个什么东西？？？看下面代码就知道了！！

    public final boolean post(Runnable r)
    {
       return  sendMessageDelayed(getPostMessage(r), 0);
    }
<P>

    private static Message getPostMessage(Runnable r) {
        Message m = Message.obtain();
        m.callback = r;
        return m;
    }

<P>

    public final boolean sendMessageDelayed(Message msg, long delayMillis)
    {
        if (delayMillis < 0) {
            delayMillis = 0;
        }
        return sendMessageAtTime(msg, SystemClock.uptimeMillis() + delayMillis);
    }

代码是程序猿的语言，message的runnable对象是我们通过post方法传进去的runnable对象、也就是说，通过handler.post方法发送的runnable对象会在这里执行，执行完后结束。（post系列有很多函数，比如postAtTime(Runnable r, long uptimeMillis)；postAtTime(Runnable r, Object token, long uptimeMillis)；postDelayed(Runnable r, long delayMillis)；postAtFrontOfQueue(Runnable r)；这些函数原理差不多，这里只是那了post的源码作为例子。上面情况也一样）

<p>接下来，对于B行语句，mCallback是什么东西？

     public Handler(Callback callback) {
        this(callback, false);
    }

	public Handler(Callback callback, boolean async) {
        if (FIND_POTENTIAL_LEAKS) {
            final Class<? extends Handler> klass = getClass();
            if ((klass.isAnonymousClass() || klass.isMemberClass() || klass.isLocalClass()) &&
                    (klass.getModifiers() & Modifier.STATIC) == 0) {
                Log.w(TAG, "The following Handler class should be static or leaks might occur: " +
                    klass.getCanonicalName());
            }
        }

        mLooper = Looper.myLooper();
        if (mLooper == null) {
            throw new RuntimeException(
                "Can't create handler inside thread that has not called Looper.prepare()");
        }
        mQueue = mLooper.mQueue;
        mCallback = callback;
        mAsynchronous = async;
    }

mCallback是构造函数中传进去的Callback对象。Callback是一个接口，代码如下：

    public interface Callback {
        public boolean handleMessage(Message msg);
    }

这样做的目的时可以不用通过重新handler的handlemessage函数。如果mCallback的handleMessage返回的结果是true。那么就执行不到Hanlder的handlemessage函数了。如果有幸执行到C，那么执行执行到的就是我们在重新handler是重写的handlemessage方法了！！。

<p>整个过程的流程图大概如下：
![](http://i.imgur.com/exzS0a7.png)



## 总结 ##
handler消息处理机制作用是很大的，主线程与子线程的通信是其中之一。其实整个过程是很简单的，如A跟B线程通信，A用在B中的Handler往B的messagequeue中发送了消息~  然后A就可以睡大觉去了，B的looper会从messagequeue中取出消息进行处理。





    