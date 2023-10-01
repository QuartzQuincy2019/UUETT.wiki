# 转义
**UUTT`v7.12.0`(Sep 30 2023)更新了字符转义原理。**

***

## 转义思路
为了减少用户在编辑任务文本时的各种限制，减小用户编辑任务文本的难度，程序需要提高**鲁棒性**。
于是**简易的程序纠错步骤**就与**复杂的文本转义步骤**产生了冲突。为了确保程序的鲁棒性能成功提升，程序必须更改字符转义原理。<br>
`v7.12.0`的新字符转义原理体现了**由多样到统一，从繁杂变简洁**的思路特征。
### 一、纠正：纠正集发挥作用
用户输入的任务文本中可能含有的全角中文字符如`？`、`！`、`。`、`，`、`—`（破折号）、`￥`等，将通过**纠正集**统一映射成为可输入英文半角字符`?`、`!`、`.`、`,`、`-`、`$`等。
### 二、替换：利用正则表达式替换转义
`core.js`中的`getTypingNewArray()`中代码如下：
> ```javascript
> restString = restString
>        .replace(/<br \\>|<br>/g, "<br>")
>        .replace(/&#62;|&gt;|((?<!<br)(?<!<br \\)>)/g, "&gt;")
>        .replace(/&#60;|&lt;|(<(?!br>)(?!br \\>))/g, "&lt;")
>        .replace(/&#160;|&nbsp;| /g, "&nbsp;")
>        .replace(/&#34;|&quot;|\"/g, "&quot;")
>        .replace(/&#39;|&apos;|'|\'/g, "&apos;")
>        .replace(/&#38;|&amp;|(&(?!\w)(?!#\d))/g, "&amp;")
> ```

以上代码将纠正集作用之后的任务文本进行了如下的替换操作：<br>
* 所有的`<br \\>`和`<br>`替换为`<br>`
* 所有的`&#62;`、`&gt;`和**不在`<br`与`<br \\`之后的`>`** 替换为`&gt;`
* 所有的`&#60;`、`&lt;`和**不在`br>`与`br \\>`之前的`<`** 替换为`&lt;`
* 所有的`&#160;`、`&nbsp;`和` `替换为`&nbsp;`
* 所有的`&#34;`、`&quot;`和`\"`替换为`&quot;`
* 所有的`&#39;`、`&apos;`、`'`和`\'`替换为`&apos;`
* 所有的`&#38;`、`&amp;`和**不在`字母`和`#数字`之前的`&`** 替换为`&amp;`

这样，所有的特殊字符都被替换成名称实体转义。
### 三、分隔：创造文本单位
`core.js`中的`getTypingNewArray()`中代码如下：
```javascript
while (restString.length > 0) {
        var START = 0;
        var END = 0;
        //索引映射处理
        for (var j = 1; j < reg.length; j++) {
            matches[j] = reg[j].exec(restString);
            //console.log(matches[j]);
            if (matches[j]) {
                reg_startIdx[j] = matches[j].index;//令第j个reg_startIdx的值为匹配到字符串的起始索引
                reg_endIdx[j] = reg_startIdx[j] + matches[j][0].length - 1;//令第j个reg_endIdx的值为匹配到字符串的末位置索引
            } else {
                //若没找到匹配对象，则令第j个索引映射集为-1
                reg_startIdx[j] = -1;
                reg_endIdx[j] = -1;
            }
        }
        //新数组录入处理
        if ((!reg_startIdx.includes(0))) {//若起始索引数组中的元素不含0，即剩余字符串的第一个字符不是特殊字符的开头
            newArray.push(restString[0]);//录入剩余字符串的第一个字符
            restString = restString.slice(1);//缩减剩余字符串，数组重新映射
        } else {//剩余字符串的第一个字符是特殊字符串的开头
            //console.log("reg_startIdx: " + reg_startIdx + "\nreg_endIdx: " + reg_endIdx);
            //包括0
            var __MODE = -1;//判断到了表达式的序号
            //在reg_startIdx中寻找第n（几）项不是0。这一项为0，代表着剩余字符串的开头是正则表达式中的第n项
            for (var j = 1; j < reg_startIdx.length; j++) {
                if (reg_startIdx[j] == 0) {
                    __MODE = j;
                }
            }
            //项已确认，开始处理
            START = 0;
            END = reg_endIdx[__MODE];
            var result = restString.slice(START, END + 1);//获取特殊字符串整体
            newArray.push(result);
            restString = restString.slice(END + 1);
        }
    }
```

这一大段代码将对替换后的任务文本进行如下操作：
1. 查找`restString`中最靠前的转义字符并记录其起始位置和结束位置。（若字符不是转义字符）
1. 通过上一步的位置索引，将**转义字符**从`restString`整个地截取下来，存储到`newArray`数组中，作为一个**单位**。（则直接把单个的字符截取下来，存储到`newArray`数组中，作为一个**单位**）
1. 重复以上操作，直到`restString`的长度被截取到0。

这样，整个任务文本将以字符**单位**的形式化为一个数组（`newArray`）。函数`getTypingNewArray()`即返回这个数组。<br>
每个单位对应着唯一的按键，这样做是为了简化之后的纠错操作。
### 四、映射：字符—按键映射发挥作用
`typing.js`中的`launchTask()`中代码如下：
```javascript
    var _TASK_STRING = str.getTypingNewArray();//事先准备好新数组，减少运算次数
    _TASK_STRING_LENGTH = _TASK_STRING.length;//事先准备好数组长度，减少运算次数
    var each;
    var calculatedKey;
    for (var i = 0; i < _TASK_STRING_LENGTH; i++) {
        each = _TASK_STRING[i];//直接访问新数组，而不是重新运算，解决了卡顿问题
        calculatedKey = extractValue(CHARACTER, KEY, each);
        if (isInArrayMap(CHARACTER, KEY, each, calculatedKey)) {
            displayElement.innerHTML += "<span id=\"TYPING_TASK_CHARACTER_" + i + "\" class=\"TTC_none\">" + each + "</span>";
            keyTipArray.push(calculatedKey);
        }
    }
```
`launchTask()`使用了`getTypingNewArray()`的返回值`newArray`数组，作为`_TASK_STRING`的值。<br>
随后，`launchTask()`对每一个`_TASK_STRING`中的元素进行了**字符->按键**的**映射**，刷新了本次任务的`keyTipArray`（正确按键顺序数组）。
### 五、纠错
纠错部门利用`launchTask()`刚刷新的`keyTipArray`。这样，纠错部门只需要**比对用户的按键顺序和正确按键顺序**来判断用户**是否输入错误和输错了哪个字符**，而不是兼顾**字符—按键映射和纠错**两个工作。<br>
对于**望远镜**，望远镜是一个特殊纠错部门。**望远镜通过比对屏幕上的原文和用户输入来纠错**，在`v7.12.0`以前，随着数据库中的映射变得越来越复杂，望远镜**无法适应**过于多样化的文本。比如屏幕原文是`&apos;`，用户输入是`&#39;`，两者是同一个东西（撇号`'`），但望远镜却无法辨别。<br>
`v7.12.0`更新之后，用户输入和屏幕原文**统一**成了名称实体转义，屏幕原文和用户输入都变成了`&apos;`，这样望远镜的纠错功能才正常生效。