## flex的首次执行流程
```
let options = {
    format:'yyyy-mm-dd'
}
new Flex(el,options)
```

1. 检查el
  * 是否存在
  * 存在input标签/或为virtual dom(暂不考虑)
 
2.检查options所有配置是否符合要求,然后合并配置到默认项。

3.uid和el推入store。

4.生成一个气泡框(datepicker)，append到body上面。默认是隐藏
 

