# 韩信升级工具
## 功能介绍
* 自动执行数据库脚本
* 自动进行前后台服务包替换，支持多服务同时发布
* 自动清除废弃文件
* 执行记录版本信息，自动进行版本依赖校验、数据库文件校验。
* 支持升级失败后，再次升级。
* 可利用hudson版本自动构建，只需要将工程xml文件放到工程根目录进行发布即可。

## 使用说明：
> 下载全量版本hxaow-commandline-1.0.0.zip<a href="https://github.com/ydzcowboy/hxaow/raw/master/version/hxaow-commandline-1.0.0.zip">点击下载</a>

> 下载增量升级包，替换安装工具lib 包下hxaow-commandline-1.0.0.jar <a href="https://github.com/ydzcowboy/hxaow/raw/master/version/hxaow-commandline-1.0.0.jar">点击下载</a>
1. 解压进入安装目录
2. 将升级版本工程放到update下(CZYTH2016.12.30.00 为测试版本需删除)
3. 修改conf/hxaow.conf 配置文件（具体参见[配置文件说明](https://github.com/ydzcowboy/hxaow/wiki/1.1-hxaow-配置文件说明))
4. 使用CMD 进入安装目录下。
   * 执行如下命令： hxaow migrate 。  依照提示进行升级。 
     只有提示对应升级版本或套件【操作成功】后，说明操作成功。如下图：
[[https://github.com/ydzcowboy/hxaow/blob/master/image/success.png|alt=octocat]]
   * linux 系统， 使用： ./hxaow migrate 命令。（如果权限不足，进行权限授权：chmod u+x hxaow）
   * hxaow info 查看版本信息
[[https://github.com/ydzcowboy/hxaow/blob/master/image/info.png]]
   * hxaow repair 当出现如下脚本错误，进行脚本修复后，需要执行此命令进行错误脚本的修复。修复后再次进行升级。
[[https://github.com/ydzcowboy/hxaow/blob/master/image/error_version.png]]
5. 执行升级后，会在安装目录，logs文件夹下，按日期生成升级文件日志。


