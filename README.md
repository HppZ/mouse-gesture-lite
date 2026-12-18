# Mouse Gesture Lite

**English** · [中文](#中文)

Mouse Gesture Lite is a Chrome extension for controlling the browser with your mouse. Hold the right button and draw a short stroke to go back, close a tab or switch tabs; drag text, links or images to search, open or save them.

It is free, with no paid or Pro version, no ads and no analytics.

- Install: [Mouse Gesture Lite on the Chrome Web Store](https://chromewebstore.google.com/detail/mouse-gesture-lite/dghcngcmfkdecgghblgbmfkkfnighghj)
- Privacy policy: [PRIVACY.md](PRIVACY.md)
- Feedback: [open an issue](https://github.com/HppZ/mouse-gesture-lite/issues/new/choose) or email haopengzi@outlook.com

## Quick start

1. After installing, reload any tabs that were already open. Gestures work on pages loaded after installation.
2. **Mouse gestures**: hold the right mouse button, draw a stroke, then release. A trail and the action name appear while you draw. A plain right-click still opens the normal context menu.
3. **Super drag**: select some text (or point at a link or image), drag it a short distance in one direction and drop it.
4. **Change gestures**: click the toolbar icon, then **Open options**. Every gesture and drag direction can be reassigned.
5. **Turn it off on a site**: click the toolbar icon, then **Turn off on this site**. You can also manage **Excluded sites** in the options, or pick a modifier key that pauses gestures while you hold it.

## Default mouse gestures

Hold the right button and draw:

| Gesture | Action |
|---|---|
| ← | Back |
| → | Forward |
| ↑ | Scroll up |
| ↓ | Scroll down |
| ↓ → | Close tab |
| ← ↑ | Reopen closed tab |
| → ↑ | Scroll to top |
| → ↓ | Scroll to bottom |
| ↑ ↓ | Reload |
| ↑ ↓ ↑ | Hard reload (bypass cache) |
| ↑ ← | Switch to the tab on the left |
| ↑ → | Switch to the tab on the right |
| ↓ → ↑ | New window |
| ↑ → ↓ | Close window |

In the options you can also assign: previous / next page of paginated sites, new tab, close tabs to the left / right, close other tabs, duplicate tab, new incognito window, copy page URL, and turn off gestures on the current page (24 actions in total).

## Default drag actions

Drag and drop in one direction:

| Direction | Selected text | Link | Image |
|---|---|---|---|
| ← | Search with Google in a background tab | Open in a background tab | Open in a background tab |
| → | Search with Google in a new tab | Open in a new tab | Open in a new tab |
| ↑ | — | Copy link URL | — |
| ↓ | Copy text | Copy link text | Save image |

Background tabs open to the left of the current tab; new tabs open to the right and are switched to. Selected text that looks like a web address is treated as a link.

Other drag actions you can assign: search by image (Google Lens, Yandex Images or TinEye) and copy image URL. Text search can use Google, Bing, Baidu, DuckDuckGo or Wikipedia.

## Other options

- **Right button + wheel** (off by default): hold the right button and scroll to switch to the tab on the left or right.
- Trail, direction hint and action name can each be turned off, and their colors and sizes adjusted.
- English and Simplified Chinese interface. Settings sync through Chrome Sync.

Chrome does not let extensions run on `chrome://` pages or the Chrome Web Store, so gestures don't work there.

## Privacy

Everything runs in your browser. The extension has no server and makes no network requests of its own. Selected text or an image address is sent only to the search service you chose, and only when you trigger a search. Details: [PRIVACY.md](PRIVACY.md).

The use of information received by Mouse Gesture Lite will adhere to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Feedback

[Open an issue](https://github.com/HppZ/mouse-gesture-lite/issues/new/choose) or email haopengzi@outlook.com.

This repository holds the documentation, privacy policy and issue tracker; the extension's source code is not published here.

---

## 中文

[English](#mouse-gesture-lite) · **中文**

Mouse Gesture Lite 是一个用鼠标操作浏览器的 Chrome 扩展：按住右键划一笔，就能后退、关闭或切换标签页；拖动文字、链接或图片，就能搜索、打开或保存。

本扩展免费，没有付费版或 Pro 版，没有广告和统计。

- 安装：[Chrome 应用商店里的 Mouse Gesture Lite](https://chromewebstore.google.com/detail/mouse-gesture-lite/dghcngcmfkdecgghblgbmfkkfnighghj)
- 隐私政策：[PRIVACY.md](PRIVACY.md#中文)
- 反馈：[提交 Issue](https://github.com/HppZ/mouse-gesture-lite/issues/new/choose)，或发邮件到 haopengzi@outlook.com

### 快速上手

1. 安装后，把之前已经打开的标签页刷新一下。手势只在安装后加载的页面上生效。
2. **鼠标手势**：按住鼠标右键划动，然后松开。划动时会显示轨迹和动作名称。普通的右键单击仍然弹出右键菜单。
3. **超级拖拽**：选中一段文字（或者把鼠标放在链接、图片上），朝一个方向拖一小段后松开。
4. **修改手势**：点工具栏上的扩展图标，再点 **打开设置**。每个手势和拖拽方向都可以重新指定动作。
5. **在某个网站停用**：点工具栏图标，再点 **在当前网站停用**。也可以在设置的 **排除的网站** 里管理，或者设置一个修饰键，按住它时暂停手势。

### 默认鼠标手势

按住右键划动：

| 手势 | 动作 |
|---|---|
| ← | 后退 |
| → | 前进 |
| ↑ | 向上滚动 |
| ↓ | 向下滚动 |
| ↓ → | 关闭当前标签页 |
| ← ↑ | 恢复已关闭标签页 |
| → ↑ | 滚动到顶部 |
| → ↓ | 滚动到底部 |
| ↑ ↓ | 刷新 |
| ↑ ↓ ↑ | 无缓存刷新 |
| ↑ ← | 切换到左侧标签页 |
| ↑ → | 切换到右侧标签页 |
| ↓ → ↑ | 新建窗口 |
| ↑ → ↓ | 关闭当前窗口 |

在设置里还可以指定这些动作：分页网站的上一页和下一页、新建标签页、关闭左侧或右侧标签页、关闭其他标签页、复制当前标签页、新建无痕窗口、复制当前页网址、在当前页面临时停用扩展（一共 24 个动作）。

### 默认拖拽动作

朝一个方向拖动后松开：

| 方向 | 选中的文字 | 链接 | 图片 |
|---|---|---|---|
| ← | 在后台标签页用 Google 搜索 | 在后台标签页打开 | 在后台标签页打开 |
| → | 在新标签页用 Google 搜索 | 在新标签页打开 | 在新标签页打开 |
| ↑ | — | 复制链接网址 | — |
| ↓ | 复制文字 | 复制链接文字 | 保存图片 |

后台标签页开在当前标签页左边，不切换过去；新标签页开在右边，并切换过去。看起来像网址的文字会被当作链接处理。

还可以指定的拖拽动作：以图搜索（Google Lens、Yandex 图片或 TinEye）、复制图片网址。搜索文字可以选 Google、Bing、百度、DuckDuckGo 或维基百科。

### 其他设置

- **右键加滚轮**（默认关闭）：按住右键滚动滚轮，切换到左侧或右侧标签页。
- 轨迹、方向提示、动作名称都可以分别关闭，也可以调整颜色和大小。
- 中英文界面。设置通过 Chrome 同步。

Chrome 不允许扩展在 `chrome://` 页面和 Chrome 应用商店里运行，所以这些页面上不能使用手势。

### 隐私

所有功能都在你的浏览器里运行。扩展没有服务器，自己不发出任何网络请求。只有你执行搜索时，选中的文字或图片地址才会发给你选择的搜索服务。详见 [PRIVACY.md](PRIVACY.md#中文)。

Mouse Gesture Lite 对所获信息的使用遵守 Chrome Web Store 用户数据政策，包括其中的有限使用（Limited Use）要求。

### 反馈

[提交 Issue](https://github.com/HppZ/mouse-gesture-lite/issues/new/choose)，或发邮件到 haopengzi@outlook.com。

本仓库只存放说明文档、隐私政策和问题反馈，扩展源码不在这里公开。
