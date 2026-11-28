# 氛围天气

为 ColorOS 系统天气添加可交互的雨雪、花瓣、落叶、蝴蝶、风和玻璃起雾特效。可跟随当前城市实况，也可手动切换场景。安装后，在天气右上角的三点菜单选择「特效」。

[下载 APK](https://github.com/Xposed-Modules-Repo/cc.csxcl.fkambientweather/releases/latest) · [实机截图与动图](#实机截图与动图) · [安装与启用](#安装与启用) · [反馈](#反馈)

## 实机截图与动图

<table>
  <tr>
    <td align="center" valign="top" width="25%">
      <img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/cc.csxcl.fkambientweather/HEAD/assets/screenshots/clear.jpg" width="180" alt="晴空，微风和蝴蝶"><br>
      <b>晴空</b><br><sub>微风和蝴蝶</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/cc.csxcl.fkambientweather/HEAD/assets/screenshots/blossom.jpg" width="180" alt="花开，花瓣掠过温度和天气卡片"><br>
      <b>花开</b><br><sub>花瓣掠过温度和天气卡片</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/cc.csxcl.fkambientweather/HEAD/assets/screenshots/autumn.jpg" width="180" alt="秋叶，暖色天空与飘落的叶片"><br>
      <b>秋叶</b><br><sub>暖色天空与飘落的叶片</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/cc.csxcl.fkambientweather/HEAD/assets/screenshots/winter.jpg" width="180" alt="雪天，积雪落在文字和卡片边缘"><br>
      <b>雪天</b><br><sub>积雪落在文字和卡片边缘</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top" width="25%">
      <img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/cc.csxcl.fkambientweather/HEAD/assets/screenshots/rain-drips.gif" width="180" alt="季风，雨滴沿卡片边缘滑落" loading="lazy"><br>
      <b>季风</b><br><sub>雨滴沿卡片边缘滑落</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/cc.csxcl.fkambientweather/HEAD/assets/screenshots/petals-and-butterflies.gif" width="180" alt="花瓣与蝴蝶，随风穿过原生天气界面" loading="lazy"><br>
      <b>花瓣与蝴蝶</b><br><sub>随风穿过原生天气界面</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/cc.csxcl.fkambientweather/HEAD/assets/screenshots/snow-scroll.gif" width="180" alt="卡片积雪，预报滚动时，积雪跟着卡片移动" loading="lazy"><br>
      <b>卡片积雪</b><br><sub>预报滚动时，积雪跟着卡片移动</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/cc.csxcl.fkambientweather/HEAD/assets/screenshots/fog-wipe.gif" width="180" alt="玻璃起雾，滑动擦开屏幕上的雾气" loading="lazy"><br>
      <b>玻璃起雾</b><br><sub>滑动擦开屏幕上的雾气</sub>
    </td>
  </tr>
</table>

画面取自一加 13 的 ColorOS 系统天气 17.9.4，使用上海市演示。

## 功能亮点

- **跟随实况**自动选取当前城市的特效，也可手动切换场景或叠加多种效果。
- **触摸互动**可以抖落积水、推开积雪和擦去雾气。支持手动或感应倾斜。
- **使用氛围布局**可重排首屏，让天空和实况卡随场景切换配色。关闭后恢复系统天气原有布局。

## 安装与启用

1. 安装 Releases 中的 APK。
2. 在 LSPosed 启用「氛围天气」，勾选「天气」作用域 `com.coloros.weather2`。
3. 结束系统天气进程后重新打开。在右上角的三点菜单选择「特效」，也可以从桌面图标打开完整设置。

氛围天气可独立安装。桌面设置支持 Android 13 及以上。天气叠加已在 ColorOS 天气 17.9.4 验证，并核对了 17.9.10 的 Hook 锚点。使用同一签名的 0.5.5 可直接覆盖升级。

## 反馈

如果系统天气更新后「特效」入口消失，反馈时请附上机型、系统和天气版本，以及 LSPosed 中含 `FKAmbientWeather` 的日志。 [酷安开发者主页](https://www.coolapk.com/u/430423)
