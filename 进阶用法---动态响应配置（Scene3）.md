### 注意事项
> 动态响应功能需要保证微工具箱一直处于后台运行状态。  
> 且手机界面上的悬浮窗（如悬浮球、性能监视器、边缘手势、加速球等）会一直被认为是前台应用，导致无法判定当前实际的前台应用，从而导致动态响应功能失效，因此你需要把悬浮窗应用添加到“忽略列表”。  
> 同样，分屏也会影响动态响应的效果

本篇介绍：自定义你的“动态响应”模式配置文件

### 方式1：自定义配置
1. 创建脚本文件，格式如：[配置格式示例](https://github.com/helloklf/vtools/blob/scene3/app/src/main/assets/powercfg-template/active.sh)。  
2. 启动Scene，在 **[性能配置]** 界面，通过 **[本地导入]** 导入脚本
   > 或者，手动放到 `/data/powercfg.sh`，设置权限为`755`
3. 打开 Scene的 **[性能调节]** 开关

### 方式2：配置集成
1. 通过 ``getprop ro.board.platform`` 命令查看soc名称
2. 在应用源码或apk包 ``assets/powercfg`` 下创建与soc同名的文件夹
   > 如：骁龙820设备执行``getprop ro.board.platform``显示``msm8996``，因此配置文件放在``assets/msm8898``目录中
3. 根据 ``powercfg-template`` 的示例，完成四个文件的编写
4. 源码编译或重新打包apk

### 脚本格式
- 配置脚本，需要响应 `init` `powersave` `balance` `performance` `fast` 五个动作
- 其中 `init` 会在场景模式启动后执行一次，可以在此动作时执行一些基础参数调整
- 而令四个动作则对应Scene的四个模式（省电、均衡、性能、极速）

- 示例模板

```sh

action=$1

if [[ "$action" = "init" ]] && [[ -f '/data/powercfg-base.sh' ]]; then
	sh /data/powercfg-base.sh
	exit 0
fi

if [[ "$action" = "powersave" ]]; then
	#powersave

	exit 0
elif [[ "$action" = "balance" ]]; then
	#balance

	exit 0
elif [[ "$action" = "performance" ]]; then
	#performance

	exit 0
elif [[ "$action" = "fast" ]]; then
	#fast
	
	exit 0
fi
```

