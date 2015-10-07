2015年10月07日16:04:57 更新

```python
.
├── API  # 负责豆瓣fm的API
│   ├── __init__.py
│   ├── api.py
│   ├── json_utils.py
│   ├── login.py
│   └── netease_api.py
├── __init__.py
├── colorset  # 存储颜色主题
│   ├── __init__.py
│   ├── colors.py
│   ├── theme.py
├── config.py  # 获取本地或者网络config
├── controller  # 界面及播放器控制
│   ├── __init__.py
│   ├── help_controller.py
│   ├── lrc_controller.py
│   ├── main_controller.py
│   ├── manager_controller.py
│   └── quit_controller.py
├── dal  # 图层的处理
│   ├── __init__.py
│   ├── dal_help.py
│   ├── dal_lrc.py
│   ├── dal_main.py
│   ├── dal_manager.py
│   └── dal_quit.py
├── douban.py  # 主程序
├── getch.py  # 按键获取
├── lrc2dic.py  # 歌词处理
├── model.py  # 处理底层数据
├── player.py  # 播放器控制
└── views  # 图层显示
    ├── __init__.py
    ├── base_view.py
    ├── help_view.py
    ├── history_view.py
    ├── lrc_view.py
    ├── main_view.py
    ├── manager_view.py
    └── quit_view.py
```
![](https://raw.githubusercontent.com/taizilongxu/douban.fm/master/img/doubanfm.jpg)