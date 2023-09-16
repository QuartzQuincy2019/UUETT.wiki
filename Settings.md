# 设置
`.\js\dv.js`充当**设置文件**。所有可设置项都在这里修改。
## 设置方法
用记事本等文本编辑器打开文件`dv.js`，参考本条目修改其中的内容。<br>
然后**保存**文件，重新打开（或刷新）`UU.html`，则设置应用成功。
## 首选项列表
本词条格式：**`选项`/`默认值`：选项作用说明**
### 一般全局设置
* `_VERSION`：当前版本号。_只有贡献者对此有解释权。_
* `__INTERFACE_LANGUAGE`：界面语言(`v7.5.0`)，其值为国际标准化组织( **ISO** )规定的语言代码或者是语言名称。设置为`"zh-CN"`，即可将界面设置为简体中文。设置为`"en-US"`，即可将界面设置为英文。设置为`"zh-TW"`，即可将界面设置为繁体中文。
### [望远镜](https://github.com/QuartzQuincy2019/UUTT_HJ105/wiki/Telescope)设置
* `__IS_TELESCOPE_ALWAYS_DISPLAY`/`true`：是否始终显示望远镜。若为`true`，则始终显示望远镜；若为`false`，则仅当输入区域**部分或全部在视口以下**时，显示望远镜。
* `__MAX_TELESCOPE_CHARACTER`/`15`：望远镜最多能显示的字符，控制望远镜的**宽度**，默认值为`15`。不宜超过**15**，否则会导致望远镜过宽。
* `__TELESCOPE_BREAKLINE`/`"↲"`：望远镜对换行符的替代字符。_不允许包含`<`、`>`、`&<words>;`和`&#<numbers>;`及其他特殊字符。_
* `__TELESCOPE_SPACE`/`"•"`：望远镜对空格的替代字符。_不允许包含`<`、`>`、`&<words>;`和`&#<numbers>;`及其他特殊字符。_
* `__DEFAULT_TELESCOPE_FONT_SIZE`/`48`：望远镜默认字体大小，单位为`px`（像素）。其值不随调整字体大小功能而改变，为了显眼，建议设置为`48`。
### 打字记录列表(TRL)设置
**请注意：打字记录列表中的文本不受界面语言影响。**<br>
* `__LIST_HEIGHT`/`4`：列表的默认**高度**，单位为em(字高)。该值是多少，就显示几行数据。请注意：由于作者技术水平过低，暂时无法修复当该值大于4时实际高度显示不准确的bug，请谅解。(2023/8/13) _列表可以上下左右滚动_
* `__LIST_TEXT_ATCG`/`"AtcG."`:列表中表示**文章组**的文本。_文章组索引从0开始_
* `__LIST_TEXT_ATCN`/`"AtcN."`:列表中表示**文章编号**的文本。_文章编号索引从0开始_
* `__LIST_TEXT_ATCL`/`"AtcL."`：列表中表示**文章长度**的文本。_文章长度计所有按键（包括空格和回车）_
* `__LIST_TEXT_TIMEC`/`"Time"`：列表中表示**花费时间**的文本。
* `__LIST_TEXY_SPD`/`"Speed"`：列表中表示**打字速度**的文本。包括**字母/秒**和**字母/分钟**。
* `__LIST_TEXT_U_LS`/`"Ltr./s"`：列表中表示**字母/秒**的文本。
* `__LIST_TEXT_U_LM`/`"Ltr./min"`：列表中表示**字母/分钟**的文本。
### 皮肤设置
* `MAX_SKIN_ID`：最大皮肤ID。
* `FILE_HEADER`/`"uu"`：`.\css`目录下的皮肤文件的前部标识。
* `__SKIN_HINTS`：切换皮肤按钮上显示的文本。
* `__SKIN_NAMES`: 显示的皮肤名称。
### 打字区域设置
* `__CURSOR_STRING`/`"▮"`：输入区域的默认光标，同时作为望远镜的光标。**强烈建议使用半角字符，若字符过宽可能会不可见（`.\css\general.css: 'overflow: hidden'`）**。
* `__DEFAULT_IO_FONT_SIZE`/`40`：默认输入区域的字体大小，单位：px（像素）。（最小值为12像素）
* `__FONT_SIZE_ADJUSTMENT_RANGE`/`4`：调整字体大小的幅度，不宜超过6。单位：px（像素）。
* `__DEFAULT_FONT_TYPING`/`"Consolas, '华文中宋'"`：打字区域显示字体，**强烈建议使用等宽字体，如`Consolas`、`Courier New`、`monospace`等**。
* `__DEFAULT_FONT_OTHER`/`"'Times New Roman', '华文中宋', '宋体'"`：其他区域显示字体。_“不要使用`Wingding`”_
### 功能键（快捷键）设置
详见：[_**Wiki：功能键页面**_](https://github.com/QuartzQuincy2019/UUETT/wiki/FunctionalKeys#%E5%8A%9F%E8%83%BD%E9%94%AE)
### 文章组设置
详见：[_**Wiki：文章组使用方法**_](https://github.com/QuartzQuincy2019/UUETT/wiki/Tasks#%E4%BA%8C%E6%96%87%E7%AB%A0%E7%BB%84%E5%8A%9F%E8%83%BD%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95)