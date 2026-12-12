# WxHelper

WxHelper 是一个用于 Windows 微信客户端的 Python 自动化与机器人框架。它通过项目附带的 `wxhelper.dll` 与启动工具连接微信，并将微信消息和操作封装成 Python API，方便开发者编写消息处理逻辑和自动化程序。

> **运行环境：** 当前项目针对 Windows 微信 **3.9.2.23** 编写，使用前请确认客户端版本与运行环境兼容。

## 功能

- **消息处理：** 注册消息事件回调，处理文本、图片、语音、视频、文件、联系人卡片、位置、XML 等消息；可配置 webhook。
- **消息操作：** 发送文本、图片、文件、群聊 `@` 消息，转发或撤回消息，并置顶或取消置顶群消息。
- **联系人与群聊：** 获取好友列表、联系人信息、群详情和成员列表；搜索或添加好友、处理好友验证、管理群成员及群昵称。
- **微信状态与数据：** 检查登录状态、获取登录用户信息和二维码、读取数据库信息、执行查询、下载消息附件、解码图片及 OCR。
- **其他操作：** 获取朋友圈内容、处理收款消息、退出登录。

## 环境要求

- Windows
- Python 3.8 或更高版本
- 与当前项目兼容的 Windows 微信客户端（默认目标版本为 3.9.2.23）

## 安装

```bash
pip install wxhelper
```

## 快速开始

```python
from wxhelper import Bot, events
from wxhelper.model import Event


def on_login(bot: Bot, event: Event):
    print("微信登录成功")


bot = Bot(on_login=on_login)


@bot.handle(events.TEXT_MESSAGE)
def on_text_message(bot: Bot, event: Event):
    print(f"收到消息：{event.content}")
    bot.send_text("filehelper", "Hello, World!")


bot.run()
```

`Bot` 支持 `on_start`、`on_login`、`on_stop`、`on_before_message` 和 `on_after_message` 生命周期回调。完整的消息类型常量和 API 可参考 `wxhelper/events.py` 与 `wxhelper/core.py`。

## 注意事项

本项目通过 DLL 注入和客户端接口实现自动化，可能受到微信版本更新影响。请仅在你有权使用的设备和账号上运行，并自行评估相关行为是否符合微信的服务条款及适用法律法规。

## 致谢

[ttttupup/wxhelper](https://github.com/ttttupup/wxhelper)
