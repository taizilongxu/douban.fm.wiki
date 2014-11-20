主要分为3个部分,

1. cli.py : shell滚动界面
2. douban.py : 主程序
3. token_douban.py : 网络连接

其他的,getch.py负责不同os的按键获取,lrc2dic.py负责歌词转换.

在douban.py中类Win继承cli.py模块的类Cli.

Win接受一个来自token_douban.py模块的Doubanfm的实例,这个实例保存了网络中返回的所有信息,以供调用.

Cli中有3个线程,分别负责歌曲连续播放,歌曲时间计算,歌词显示.主程序为一个while循环负责监听按键并进行响应.



