# Reka
模块

Reka 原生模块（.rkmod），由 Surge 模块转换并适配 Reka 脚本运行时。

## PingMe 签到整合版

抓 Cookie + 签到 + 视频奖励，支持策略组参数。

导入链接：

```
https://raw.githubusercontent.com/mickeu/Reka/main/PingMe.rkmod
```

首次使用：保持「抓 Cookie 开关」开启，打开 PingMe 触发余额查询，收到「PingMe 获取成功」通知后可关闭抓参。签到默认每 3 小时运行，也可点首页 PingMe 面板手动运行。「PingMe 流量策略」按自己配置里的策略组选择。

## Youtube (Music) Enhance

适用于 Youtube & Youtube Music：屏蔽上传/选段/Shorts 按钮，字幕与歌词翻译，tailnet 入站设备放行。

导入链接：

```
https://raw.githubusercontent.com/mickeu/Reka/main/YouTube.Enhance.rkmod
```

「YouTube 策略组」按自己配置里的策略组选择。翻译语言填 Google Translate 语言代码，`off` 关闭。

## Surge 版（原图标）

`.rkmod` 原生模块图标只支持系统图标；要原彩色图标用 Surge 版，作者、分类、图标与原模块一致，脚本已适配 Reka 存储：

```
https://raw.githubusercontent.com/mickeu/Reka/main/PingMe.sgmodule
https://raw.githubusercontent.com/mickeu/Reka/main/YouTube.Enhance.sgmodule
```

在 Reka 导入后，策略组参数按自己配置选择。

## 拼多多打卡（自动获取 CK）

```
https://raw.githubusercontent.com/mickeu/Reka/main/Pinduoduo.rkmod
```

首次导入后打开拼多多「百亿补贴会员」打卡页一次自动抓 CK，之后每天 08:18 自动打卡，也可点首页面板手动运行。

## 百度贴吧签到整合版

```
https://raw.githubusercontent.com/mickeu/Reka/main/TieBa.rkmod
```

打开贴吧 App 点「我的」自动抓 Cookie，成功后关掉抓参开关；默认每天 0:30 和 12:30 自动签到，也可点首页面板手动签到。
