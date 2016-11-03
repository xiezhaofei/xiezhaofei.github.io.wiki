# java wait,notify,notifyall机制 #
从事开发时，经常会使用到互斥机制。wait,notify成为了我们进行线程同步的常用工具。wait,notify，sleep之间的工作原理与差别在网上的资料也是随处可见。本人在从事开发的过程中，从数次理清他们之间的关系，但一直没有总结成书面语言，时间一长记忆就模糊了。看来该总结的时候还是不能偷懒的。

## synchronized ##
java语言中提供了synchronized关键字，synchronized关键字中的代码我们常常称之为临界区，或者同步代码块。synchronized对一个对象进行加锁。锁可以分为对象锁跟类锁。对象锁，是对一个实例化的对象进行加锁。如Object object = new Object();synchronized（object）{};类锁是对一个类的class文件进行加锁。我们都知道，同一个class文件被jvm加载的时候只会加载一次（一般来说）。class文件在内存模型中的方法区中。使用类锁进行同步，所以线程想要进入临街区都必须先获得类锁。对静态的方法加锁等同于对类加锁。如下：

    public static synchronized void gets()
    {
		System.out.println("hello world!!!");
        
    }

如果不是静态方法，那么相当于锁加在this上面。即某个实例化的对象的本身。如下：

    public synchronized void gets()
    {
        System.out.println("hello world!!!");
    }

## wait,notify,notifyAll ##
wait,notify,notifyAll在线程同步是我们经常用到，但是要弄清楚一点，这三个方法并不是Thread类的方法，他们是object类的方法。所以Java中一切对象都有这三个方法。以下我默认使用的是对象锁，类锁也是同样的道理。
####(1)wait
wait是要释放对象锁，进入等待池。既然是释放对象锁，那么肯定是先要获得锁。所以wait必须要写在synchronized代码块中，否则会报异常。（我们只需牢牢记住，要释放锁，必须要先获得锁。）

####（2）notify,notifyAll
notify跟notifyAll,作用很相似。他们也需要写在synchronized代码块中，调用对象的这两个方法也需要先获得该对象的锁。notify，notifyAll，唤醒等待该对象同步锁的线程。notify唤醒对象等待池中的一个线程，将这个线程放入该对象的锁池中。对象的锁池中线程可以去竞争得到对象锁，然后开始执行。notify去唤醒线程的时候是随机的，没有优先级之分，也不会因为先到就先被唤醒。notifyAll唤醒对象等待池中的所有线程，把这些线程都加到对象的锁池中，让他们去竞争锁。notify，notifyAll调用时并不会释放对象锁。所以，如下代码：

    public void test()
    {
        Object object = new Object();
        synchronized (object){
            object.notifyAll();
            while (true){
                
            }
        }
    }

虽然调用了notifyAll，但是紧接着进入了一个死循环。导致一直不能出临界区，一直不能释放对象锁。所以，即使它把所以在等待池中的线程都唤醒放到了对象的锁池中，但是锁池中的所有线程都不会运行，因为他们都拿不到锁。

####对象的等待池，对象的锁池。
前面我一直提到两个概念，等待池，锁池。这两者是不一样的。

#####锁池:
假设线程A已经拥有了某个对象(注意:不是类)的锁，而其它的线程想要调用这个对象的某个synchronized方法(或者synchronized块)，由于这些线程在进入对象的synchronized方法之前必须先获得该对象的锁的拥有权，但是该对象的锁目前正被线程A拥有，所以这些线程就进入了该对象的锁池中。

#####等待池:
假设一个线程A调用了某个对象的wait()方法，线程A就会释放该对象的锁(因为wait()方法必须出现在synchronized中，这样自然在执行wait()方法之前线程A就已经拥有了该对象的锁)，同时线程A就进入到了该对象的等待池中。如果另外的一个线程调用了相同对象的notifyAll()方法，那么处于该对象的等待池中的线程就会全部进入该对象的锁池中，准备争夺锁的拥有权。如果另外的一个线程调用了相同对象的notify()方法，那么仅仅有一个处于该对象的等待池中的线程(随机)会进入该对象的锁池.

如下代码：


	Object object = new Object();
    public void test()
    { 
        synchronized (object){ =======A
            try {
                object.wait(); =======B
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }

线程1如果卡在A处，那么他会被放入object的锁池。如果在B处调用了wait方法，会释放对象锁，被放入object的等待池。等待其他线程调用了object.notifyAll(),才会被唤醒，放入object的锁池去竞争锁。也就是说，在锁池中才有资格去竞争锁。在等待池中是没有的，只能先等待别人把它唤醒。






    