QQ交流群：611902811，有兴趣的可以交流  [博客地址](http://blog.csdn.net/DyncKathline/article/details/55682053)  
 
# 最新代码[master](https://github.com/DyncKathline/LiveGiftLayout/tree/master)
1.新增自定义礼物动画，实现ICustormAnim接口，并giftControl.setCustormAnim(new CustormAnim());//这里可以自定义礼物动画  
2.新增礼物可以从某个数开始连击  
3.新增是否开启礼物动画隐藏模式（如果两个礼物动画同时显示，并且第一个优先结束，第二个礼物的位置会移动到第一个位置上去）  
4.修复了开启礼物动画隐藏模式时，当还有礼物时第一个礼物结束时，第二个礼物会闪一下的问题
5.优化代码，替换之前写死GiftFragmeLayout个数的代码，并可以随时获取正展示礼物的个数、正展示礼物的个数实例
# [v1.2](https://github.com/DyncKathline/LiveGiftLayout/tree/v1.2)   
1.优化了创建大量礼物时，内出增长特别大的问题  
2.给礼物头像提供了设置网络图片  
3.修复了内存泄漏的问题  
4.新增从网络获取礼物图片  
5.RecycleView点击事件替换  
6.移除RxJava库  
7.修复了在礼物消失的一瞬间礼物连击不显示的问题  
8.新增发送礼物显示礼物消息列表，方便查看发送的礼物是否对应  
9.修复了快速点击不同礼物造成礼物显示混乱的问题  
# [origin](https://github.com/DyncKathline/LiveGiftLayout/tree/orgin)  
这个库是最开始的，里面bug比较多，不建议使用  


