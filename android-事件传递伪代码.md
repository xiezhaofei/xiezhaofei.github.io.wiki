# android 事件传递伪代码


```
(1)
down事件往下传递的过程。(是一个深度优先遍历的过程。找到目标的view,即要处理点击事件的view。dispatchTouchEvent返回true就是表示要处理点击事件，消耗了事件)
public boolean dispatchTouchEvent(MotionEvent event){
    boolean consume = false;
    if(onInterceptTouchEvent(event)){
        consume = onTouchEvent(event);
    }else{
        for(View child:children){
            consume = child.dispatchTouchEvent(event);
            if(consume){
                break;
            }
        }
    }
    return consume;
}
```


```
(2)
如果没有没有找到目标view.(子view（ViewGroup）中没有要消耗down事件的)
那么把自己当初普通的view，自己消耗此事件。

public boolean dispatchTouchEvent(MotionEvent event){
    boolean consume = false;
    View targetview = null;
    boolean isIntercept;
    isIntercept = onInterceptTouchEvent(event);
    if(!isIntercept){
        for(View child:children){
            consume = child.dispatchTouchEvent(event);
            if(consume){
                targetview = child;
                break;
            }
        }
    }
    if(targetview == null){
        consume = onTouchEvent(event);
    }
    return consume;
}


```


