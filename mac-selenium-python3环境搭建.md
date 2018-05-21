前提：python3已安装

1.建立selenium虚拟环境

2.激活selenium虚拟环境：source ./activite 

3.在该环境下安装selenium：pip install -selenium(忘了，不一定对 哈哈哈）

4.安装Chromedriver，查看自己的Chrome浏览器版本 并且去官网下载与Chrome版本+mac系统位对应的Chromedriver驱动

5.将下载后的zip解压，在放入usr/bin文件夹
注意：usr/bin文件夹有权限限制放不进去，这是要reboot macOS，在reboot过程中按住commen+R建进入recovery模式
在该模式下点击（如果你用的是触控板，注意这里必须是点按，轻点在该模式下不起作用）右上角实用工具-终端，在终端中输入csrutil disable; reboot
之后便能进行复制了。

6.完成以上步骤后可以去网络上找到测试环境的代码，在selenium虚拟环境中键入。