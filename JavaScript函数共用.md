> 为了减少重复的JavaScript，提供常用的函数共用方法

> 推荐使用jsLib和apply/call方法，片段只会执行一次，变量函数会保存在JS上下文中

## 存放函数片段
* 在线文件托管
* 本地文件
* 书源的备注字段`bookSourceComment`
* 书源的[jsLib](https://github.com/gedoor/legado/tree/master/app/src/main/assets/help/ruleHelp.md)字段
>> 阅读版本需要大于3.23.0503  
>> 需要注意的是如果直接填写js，jsLib的js上下文中**没有**阅读定义的变量，如`java`, `cache`等，需要使用`call` `apply`动态更改。例
```js
function method(arg) {
  // 从上下文获取java cache source 变量
  const { java, source, cookie } = this;
  /* Android L版本不支持解构
  let java = this.java, source = this.source
   */
  java.log(arg + "调用java.log")
}

```
## 执行
### [eval](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/eval)函数

`eval()` 函数会将传入的字符串当做 JavaScript 代码进行执行，不过速度较慢，有可能的话建议使用{{}}规则
```js
eval(String(source.bookSourceComment))
eval(String(java.importScript(url)))
```
### {{}}规则
> 注意书源某些字段不支持该规则  
> 阅读内部会将该规则替换成表达式的返回值，相当于手动复制粘贴

```js
{{source.bookSourceComment}}
{{java.importScript(url)}}
```
### [call](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Function/call) [apply](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)

```js
method.call(this, "call 方法")
method.apply(this, ["apply 方法"])
```


