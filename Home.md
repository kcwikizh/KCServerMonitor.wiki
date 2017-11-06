**Welcome to the KCServerMonitor wiki!**
### 软件说明：
KCServerMonitor为DMM游戏：《舰队collection》 的拆包工具。

### KCServerMonitor功能：（按模块添加时间排序）
* 游戏 `Api_Start2` 内容 Diff功能
* 游戏文件 下载功能
    *  游戏舰娘语音和地图（通过 `Core.swf` 内混淆代码计算下载文件名）
    *  游戏装备、舰娘、道具（通过分析 `Api_Start2` ）
* 舰娘百科装备及舰娘的 `LuaTable文本` 生成功能
* 服务器 `swf文件` 解包功能
    *  获取舰娘百科所需的特定命名格式的图片
    *  diff `swf文件` 内的图片和as脚本
* 角川游戏服务器更新文件 监控功能
    *  获取差分文件
    *  活动前期拆包


### 感激
感谢以下 `个人/团队`  `直接/间接` 提供的帮助，特此感谢：

* [Core代码反混淆](https://github.com/yukixz) 
* [登录DMM](https://github.com/acgx/ooi3)
* [Api情报提供](https://github.com/andanteyk/ElectronicObserver)
* [swf文件情报提供](https://github.com/KodamaSakuno)
