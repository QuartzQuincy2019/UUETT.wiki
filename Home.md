# 欢迎来到 UUTT Wiki！
> **UU** **T**yping **T**rainer —— UU打字练习器<br>

UUTT用`HTML`、`CSS`和`Javascript`语言共同编写。<br>
**作者**——***QuartzQuincy2019 "Quincy K."***<br>
**创建日期**——***Aug. 2nd, 2023***

*** 
## 使用方法
前往本仓库[**发布页面**](https://github.com/QuartzQuincy2019/UUTT_HJ105/releases)，获取最新的源代码。<br>
将源代码解压之后，用浏览器（**建议使用Microsoft Edge**）打开`UU.html`即可使用。

## 页面剪影`v7.4.0`

![UUTT v7.4.0 页面剪影](https://github.com/QuartzQuincy2019/UUTT_HJ105/assets/79129150/05d97c0d-947d-470d-a22a-407ba7a45a36)

左上角：**标题区域**：标题、版本、文章信息显示区域<br>
正上方：**速度区域**：计时器、打字速度<br>
右上角：**计数区域**：按键计数器、字体大小显示器<br>

中间：**打字区域**/输入与显示区域(IO Area)<br><br>
左下部：**列表区域**：打字记录列表(TRL)<br>
左下角：**按键提示区域**：按键提示(Key Tip)<br>
正下方：**望远镜区域**：[望远镜](https://github.com/QuartzQuincy2019/UUTP_HJ105/wiki/Telescope)、打字进度<br>
右下角：**作者区域**：作者、计时器状态<br>
右下部：**按钮区域**：按钮区域<br>

绿色：输入了正确的字母<br>
红色：输入了错误的字母<br>
灰色：未输入的字母


## 跳转
- 返回本仓库[***主页***](https://github.com/QuartzQuincy2019/UUTT_HJ105)
- 了解快捷键（功能键）有关内容，请跳转：[***功能键页面***](https://github.com/QuartzQuincy2019/UUTP_HJ105/wiki/FunctionalKeys)
- 了解任务文本和添加规则有关内容，请跳转：[***任务文本页面***](https://github.com/QuartzQuincy2019/UUTP_HJ105/wiki/Tasks)
- 了解输入模式（沙盒模式、任务模式）有关内容，请跳转：[***输入模式界面***](https://github.com/QuartzQuincy2019/UUTP_HJ105/wiki/InputMode)
- 了解皮肤系统，请跳转：[***皮肤系统页面***](https://github.com/QuartzQuincy2019/UUTP_HJ105/wiki/Skin)
- 了解望远镜，请跳转：[***望远镜页面***](https://github.com/QuartzQuincy2019/UUTP_HJ105/wiki/Telescope)
- 了解用户自定义内容，请跳转：[***设置页面***](https://github.com/QuartzQuincy2019/UUTP_HJ105/wiki/Settings)

## 源代码结构
`UU.html`为主文件。<br>

所有`.css`文件都在`.\css`目录下。<br>
所有`.js`文件都在`.\js`目录下。<br>
所有`.ini`文件对功能没有任何影响，仅更改文件夹图标，可以随意删除。
### CSS文件结构
`uu-<number>.css`为皮肤文件，`<number>`对应皮肤ID。<br>
`general.css`为布局文件，描述所有元素的布局。
### JS文件结构
`dv.js`含有版本号、用户可以修改和自定义的变量，具体参见：[***设置页面***](https://github.com/QuartzQuincy2019/UUTP_HJ105/wiki/Settings)<br>
`core.js`含有所有元素的变量、计时器、从原型继承的特殊方法和输入模式方法。<br>
`database.js`含有按键映射数组等数据。<br>
`skin.js`含有皮肤方法。具体参见：[***皮肤系统页面***](https://github.com/QuartzQuincy2019/UUTP_HJ105/wiki/Skin)<br>
`display.js`含有刷新页面文本、速度计算、望远镜等方法。<br>
`il.js`含有刷新默认文本和布局重置等方法。<br>
`typing.js`含有打字和功能键方法。<br>
`tasks.js`含有任务文本，具体参见：[***任务文本页面***](https://github.com/QuartzQuincy2019/UUTP_HJ105/wiki/Tasks)