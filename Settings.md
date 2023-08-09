# 设置
`.\js\dv.js`充当设置文件。所有可设置项都在这里修改。
## 首选项列表
### 一般全局设置
* `_VERSION`：当前版本号。_只有贡献者对此有解释权。_
### 望远镜设置
* `__IS_TELESCOPE_ALWAYS_DISPLAY`/`true`：是否始终显示望远镜。若为`true`，则始终显示望远镜；若为`false`，则仅当输入区域部分或全部在视口以下时，显示望远镜。
* `__MAX_TELESCOPE_CHARACTER`/`15`：望远镜最多能显示的字符。不宜超过15，否则会导致望远镜过宽。
* `__TELESCOPE_BREAKLINE`/`"↲"`：望远镜对换行符的替代字符。_不允许包含大于号和小于号及其他特殊字符。_
* `__TELESCOPE_SPACE`/`"•"`：望远镜对空格的替代字符。_不允许包含大于号和小于号及其他特殊字符。_
* `__DEFAULT_TELESCOPE_FONT_SIZE`/`30`：望远镜默认字体大小，其值不随调整字体大小功能而改变。
### 打字记录列表(TRL)设置
* `__LIST_HEIGHT`/`3`：列表的默认宽度，单位为em(字高)。该值是多少，就显示几列数据。_列表可以上下滚动_
* `__LIST_TEXT_ATCN`/`"AtcN."`:列表中表示**文章编号**的文本。_文章编号从0开始_
* `__LIST_TEXT_ATCL`/`"AtcL."`：列表中表示**文章长度**的文本。_文章长度计所有按键（包括空格和回车）_
* `__LIST_TEXT_TIMEC`/`"Time"`：列表中表示**花费时间**的文本。
* `__LIST_TEXY_SPD`/`"Speed"`：列表中表示**打字速度**的文本。包括**字母/秒**和**字母/分钟**。
* `__LIST_TEXT_U_LS`/`"Ltr./s"`：列表中表示**字母/秒**的文本。
* `__LIST_TEXT_U_LM`/`"Ltr./min"`：列表中表示**字母/分钟**的文本。
### 皮肤设置
* `MAX_SKIN_ID`：最大皮肤ID。
* `FILE_HEADER`/`"uu"`：`.\css`目录下的皮肤文件的前部标识。
* `__SKIN_HINTS`：切换皮肤按钮上显示的文本。
### 打字区域设置
* `__CURSOR_STRING`/`"▮"`：默认光标，同时作为望远镜的光标。**强烈建议使用半角字符**。
* `__DEFAULT_FONT_TYPING`/`"Consolas"`：打字区域显示字体，**强烈建议使用等宽无衬线字体**。
* `__DEFAULT_FONT_OTHER`/`'Times New Roman'`：其他区域显示字体。
### 功能键（快捷键）设置
详见：[_**Wiki：功能键页面**_](https://github.com/QuartzQuincy2019/UUTT_HJ105/wiki/FunctionalKeys#%E5%8A%9F%E8%83%BD%E9%94%AE)