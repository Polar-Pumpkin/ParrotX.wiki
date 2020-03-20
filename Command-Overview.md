ParrotX 提供了一个接口用于子命令的实现，

然后在 `CommandHanlder` 类通过调用 `registerSubCommand(String cmd, PCommand executor)` 方法来注册该子命令，

通过这样的方式可以分布处理不同的子命令，分散 `onCommand()` 方法中的子命令处理代码，使不同的子命令更易维护。

- - -

通过对 PCommand 接口中一些方法的实现，您可以通过 ParrotX 来实现自动生成帮助列表，更方便的实现 Tab 自动填充等特性。

- - -

### 更多信息
- [[CommandHandler 命令执行器(CommandExecutor)|Command/CommandHandler]]
- [[PCommand 子命令接口|Command/PCommand]]

- - -

### 相关资料：
- [[UD]更方便，更快捷的命令注册方式](https://www.mcbbs.net/thread-716349-1-1.html) - 魂葬
- [[基础插件教程][Bukkit]让插件命令支持Tab自动补全](https://www.mcbbs.net/thread-818199-1-1.html) - gooding300