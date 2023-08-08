# 望远镜
望远镜(***Telescope***)是显示一定长度的已输入文本的尾部文字的元素。位置在页面的正下方，具有纠错功能。<br>
望远镜的元素变量在`.\js\core.js`中规定如下：`var telescope = document.getElementById("telescope");`<br>
功能增加时间：2023年8月8日 `v5.0.0`
## 望远镜设置
所有望远镜设置都在`.\js\dv.js`中进行。<br>
`__IS_TELESCOPE_ALWAYS_DISPLAY`：是否始终显示望远镜。默认值为`true`，即始终显示望远镜。若为`false`，则望远镜仅在输入区域**部分或全部在视口以下时**出现。<br>
`__MAX_TELESCOPE_CHARACTER`：望远镜显示的已输入文本尾部文字的个数，默认值为`10`。值不宜超过`15`，否则望远镜会过宽导致与其他元素重叠。<br>
`__TELESCOPE_BREAKLINE`：望远镜对换行符`<br>`的替代字符串，默认值为`"□"`。不宜采用多个字符，否则会影响体验效果。<br>
`__DEFAULT_TELESCOPE_FONT_SIZE`：望远镜的字体大小，单位为`px`（像素），默认值为`30`。