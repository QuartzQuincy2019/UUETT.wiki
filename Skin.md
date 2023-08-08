# 皮肤系统
`.\js\skin.js`中定义了所有有关皮肤的函数。<br>
`.\css\uu-<number>.css`是对应皮肤ID为`<number>`的皮肤CSS文件。
## 皮肤数组
皮肤数组包括**皮肤ID数组**和**皮肤路径数组**。<br>
这两个数组会根据`.\js\dc.js`和`.\css\`中用户提供的信息自动计算，而不需要手动指定。
### 皮肤ID数组
`skin.js`中的数组变量`skinId`，数组索引为`0`的元素是`null`。<br>
数组索引为`n`的元素为对应的皮肤ID。
### 皮肤路径数组
`skin.js`中的数组变量`skinPath`，数组索引为`0`的元素是`null`。<br>
数组索引为`n`的元素为对应皮肤ID的皮肤文件路径。
## 皮肤切换
**默认情况下，按`F10`或点击对应按钮来切换皮肤。**<br>
`core.js`获取了决定页面皮肤的标签`<link>`，即`UU.html`中的`<link id="SKINLINK" rel="stylesheet" type="text/css" href=".\css\uu-1.css" />`。`core.js`将它命名为`SKINLINK`。<br>
**皮肤切换的根本工作原理：通过设置`SKINLINK`的`href`属性来链接不同的外部CSS文件。**<br>该原理在`skin.js`中的`changeSkin()`的定义中体现。<br>
点击按钮运行的是`skin.js`中的`moveSkin()`函数，该函数将当前皮肤ID加1，对应到`skinPath`的一个皮肤路径，再利用`changeSkin(id)`实现“切换到下一个皮肤”的功能。若当前皮肤ID已经是最大值，则切换到ID为1的皮肤。
## 皮肤文件
所有皮肤文件的命名规则是`uu-<number>.css`。<br>
**用户不被允许在皮肤文件中修改任何元素的位置属性，若要修改，请在布局CSS文件`.\css\general.css`中修改。**<br>
所有皮肤文件都规定了元素的颜色、背景、阴影等。<br>
用户可以新增皮肤，这需要用户掌握一定CSS知识。此外，每次新增皮肤都要在`.\js\dv.js`中改变`MAX_SKIN_ID`的数值；增加`__SKIN_HINTS`的内容。