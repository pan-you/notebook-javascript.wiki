<h1 align="center">javascript高级程序设计笔记</h1>
<br/>
<h2>第二章--在 HTML 中使用 JavaScript<h2>
<p>
<ol>
<li>defer属性</li>
延迟脚本  <script type="text/javascript" defer="defer" src="example1.js"></script>
<li>noscript</li>
noscript
<p> 本页面需要浏览器支持（启用）JavaScript 。
/noscript></p>
<li>注释</li>
注释符号：//单行注释
/* */块级注释
<li>var变量</li><p>
用 var 操作符定义的变量将成为定义该变量的作用域中的局部变量。也就是说，如果在函数中使用 var 定义一个变量，那么这个变量在函数退出后就会被销毁。如下行：
`
function test(){
var message = "hi"; // 局部变量
}
test();
alert(message); // 错误！
`
<li>nav与任何值都不相等，包括nav <br/>alert(NaN == NaN); //false</li>
</p>

var num1 = Number("Hello world!"); //NaN
var num2 = Number(""); //0
var num3 = Number("000011"); //11
var num4 = Number(true); //1
var num1 = parseInt("1234blue"); // 1234
var num2 = parseInt(""); // NaN
var num3 = parseInt("0xA"); // 10（十六进制数）
var num4 = parseInt(22.5); // 22
var num5 = parseInt("070"); // 56（八进制数）
var num6 = parseInt("70"); // 70（十进制数）
var num7 = parseInt("0xf"); // 15（十六进制数）


</ol>
