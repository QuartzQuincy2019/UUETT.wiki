# 欢迎来到 UUTT Wiki！
> **UU** English **T**yping **T**rainer —— UU英文打字练习器<br>

UUTT用`HTML`、`CSS`和`Javascript`语言共同编写。<br>
**作者**——***QuartzQuincy2019 "Quincy K."***<br>
**创建日期**——***Aug. 2nd, 2023***

*** 
## 使用方法
前往本仓库[**最新发布页面**](https://github.com/QuartzQuincy2019/UUETT/releases/latest)，点击Assets、Source Code (Zip)，下载最新的源代码。<br>
将源代码解压之后，用**电脑**浏览器（**建议使用Microsoft Edge**）打开`UU.html`即可使用。

## 新手指南
如果您是第一次使用UU英文打字练习器，建议参考[***新手指南***](https://github.com/QuartzQuincy2019/UUETT/wiki/NewbieGuide)。

## 跳转
- 返回本仓库[***主页***](https://github.com/QuartzQuincy2019/UUETT)
- 了解界面内容，请跳转：[***界面页面***](https://github.com/QuartzQuincy2019/UUETT/wiki/Interface)
- 了解快捷键（功能键）有关内容，请跳转：[***功能键页面***](https://github.com/QuartzQuincy2019/UUETT/wiki/FunctionalKeys)
- 了解任务文本和添加规则有关内容，请跳转：[***任务文本页面***](https://github.com/QuartzQuincy2019/UUETT/wiki/Tasks)
- 了解输入模式（沙盒模式、任务模式）有关内容，请跳转：[***输入模式界面***](https://github.com/QuartzQuincy2019/UUETT/wiki/InputMode)
- 了解皮肤系统，请跳转：[***皮肤系统页面***](https://github.com/QuartzQuincy2019/UUETT/wiki/Skin)
- 了解`v5.0.0`更新的新功能**望远镜**，请跳转：[***望远镜页面***](https://github.com/QuartzQuincy2019/UUETT/wiki/Telescope)
- 了解用户自定义内容，请跳转：[***设置页面***](https://github.com/QuartzQuincy2019/UUETT/wiki/Settings)
- 了解本仓库历史，请跳转：[***历史页面***](https://github.com/QuartzQuincy2019/UUETT/wiki/History)
- 了解`v7.12.0`之后的字符转义和纠错原理，请跳转：[***转义原理页面***](https://github.com/QuartzQuincy2019/UUETT/wiki/Escaping)

## 源代码结构
`UU.html`为主文件。<br>

所有`.css`文件都在`.\css`目录下。<br>
所有`.js`文件都在`.\js`目录下。<br>
所有`.ini`文件对功能没有任何影响，仅更改文件夹图标，可以随意删除。
### CSS文件结构
`uu-<number>.css`为皮肤文件，`<number>`对应皮肤ID。<br>
`general.css`为布局文件，描述所有元素的布局。
### JS文件结构
`dv.js`含有版本号、用户可以修改和自定义的变量，具体参见：[***设置页面***](https://github.com/QuartzQuincy2019/UUETT/wiki/Settings)<br>
`core.js`含有所有元素的变量、计时器、从原型继承的特殊方法和输入模式方法。<br>
`database.js`含有按键映射数组等数据。<br>
`skin.js`含有皮肤方法。具体参见：[***皮肤系统页面***](https://github.com/QuartzQuincy2019/UUETT/wiki/Skin)<br>
`display.js`含有刷新页面文本、速度计算、望远镜等方法。<br>
`il.js`含有刷新默认文本和布局重置等方法。<br>
`typing.js`含有打字和功能键方法。<br>
`tasks.js`含有任务文本，具体参见：[***任务文本页面***](https://github.com/QuartzQuincy2019/UUETT/wiki/Tasks)<br>
`lang.js`含有不同语言的文本集合。