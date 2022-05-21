# 使用联网API

提供一套实用、可靠的联网API不是本项目的主要目标,但本项目的联网模块是与其他模块完全解耦的,可以当作独立模块来使用。

## API

本项目的联网API封装在 `io.github.winterreisender.jkdrcom.core` 子模块中的 `JKDrcomTask` 类里

```kt
class JKDrcomTask(
    val username: String, //用户名
    val password: String, //密码
    val hostInfo: HostInfo, //主机信息
    val maxRetry :Int = Constants.DEFAULT_MAX_RETRY, //重试次数
    val communication :JKDCommunication, //共享对象
) : Runnable {
    //具体实现
}
```

其中`HostInfo`是`core`中的类: 
```kt
class HostInfo(
    var hostname: String,  //计算机名,可随意填写
    macHex: String, // MAC地址: XX-XX-XX-XX-XX-XX形式
    displayName :String = "" // 显示名称,DrcomJava遗留代码,已没有作用
)
```

`JKDCommunication`是与主线程共享的对象
```kt
open class JKDCommunication {
    @set:Synchronized
    @get:Synchronized
    var notifyLogout = false //将其设为true来"通知"联网线程注销

    @Synchronized
    open fun emitNotification(notification :JKDNotification) {} //联网线程消息的回调函数
}
```

## 示例

具体实例: [CLI](https://github.com/Winterreisender/JKDrcom/blob/master/src/main/java/io/github/winterreisender/jkdrcom/cli/Main.kt)