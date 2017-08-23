### old

父元素使用dipsplay:inline-block,子元素使用display:block 
若在父元素中规定高度和宽度,则子元素将完全继承父元素的高度和宽度

### 8.23

> 文章来源：http://www.zhangxinxu.com/wordpress/2010/01/css-float%E6%B5%AE%E5%8A%A8%E7%9A%84%E6%B7%B1%E5%85%A5%E7%A0%94%E7%A9%B6%E3%80%81%E8%AF%A6%E8%A7%A3%E5%8F%8A%E6%8B%93%E5%B1%95%E4%B8%80/

display:inline-block某种意义上的作用就是包裹(wrap),下文同样是实现按钮自动包裹在文字外面：

html

`<a href="javascript:void(0);" class="btn1"><cite>inline-block方法</cite></a>`

CSS

`.btn1{display:inline-block; background:url(http://www.zhangxinxu.com/study/image/sina_gray_btn.png) no-repeat left top; padding-left:3px; color:#000000; font-size:12px; text-decoration:none;}
.btn1 cite{display:block; line-height:26px; padding:0 13px 0 10px; background:url(http://www.zhangxinxu.com/study/image/sina_gray_btn.png) no-repeat right top;}`

使用浮动也可以实现：

html

`<a href="javascript:void(0);" class="btn1"><cite>inline-block方法</cite></a>`

CSS

`.btn1{float:left; background:url(http://www.zhangxinxu.com/study/image/sina_gray_btn.png) no-repeat left top; padding-left:3px; color:#000000; font-size:12px; text-decoration:none;}
.btn1 cite{display:block; line-height:26px; padding:0 13px 0 10px; background:url(http://www.zhangxinxu.com/study/image/sina_gray_btn.png) no-repeat right top;}`

用浮动实现的包裹，有待考证...