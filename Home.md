1. 欢迎来到宾格开发的页面，这个框架目前在开发中。初步实现splash页面只要替换UI资源，实现定制几页。
2. 登录从网络请求，根据不同的账号进入不同的页面布局，目前初步设想下面按钮只需要更新一个数字，实现几个按钮的定制化
3.添加了常用的工具类
     ToastUtils工具类，实现showShortSystemToast（系统短吐司），showLongSystemToast（系统长吐司），showDurationToast（自定义时长吐司），showShortByIdSystemToast（通过ID设置），showShortLocationToast(自定义toast位置)，cancelToast（取消吐司），所有吐司方法都调用了私有的线程判断方法，不用考虑在子线程不能使用的问题。