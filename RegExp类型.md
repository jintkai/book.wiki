# RegExp
`var expression=/pattern/flag`
### pattern：正则表达式。
### flag 3个标志：
* g：全局模式，表示被引用于所有字符串，并非在发现第一个匹配就停止。
* i：区分大小写。
* m：多行模式，表示下一行继续查找。
`/**
*匹配第一个bat或cat，不区分大小写
*/
`
`var pattern1=/[bc]at/i;`
`var pattern2=new RegExp("[bc]at","i");`
