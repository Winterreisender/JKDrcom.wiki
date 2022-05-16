# 命令行操作(CLI)

下载同样的JAR包,在启动时手动指定主类即可使用无窗口CLI界面

交互式CLI:

    java -classpath .\JKDrcom.jar io.github.winterreisender.jkdrcom.cli.MainKt

参数式CLI:

    java -classpath .\JKDrcom.jar io.github.winterreisender.jkdrcom.cli.MainKt [用户名] [MAC] [主机名] [密码]

## 注意

CLI不是本项目的重点,只提供最基本的支持.请自行处理自动重试、密码保存、系统服务等功能.