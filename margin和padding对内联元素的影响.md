### padding对内联元素的影响

* padding-left和padding-right，分别是上部和下部的背景颜色移动，不同浏览器出现怪异的识别面积，原因未知

* padding-top和padding-bottom，没有任何效果

（注释：background-color对内联元素是无效的，但如果设置了padding-left和padding-right背景颜色就会出现）

### margin对内联元素的影响

* margin-left和margin-right，有位置移动，但是是上下移动，原因未知

* margin-top和margin-bottom，没有任何效果

结论：不要给内联元素使用margin和padding属性，否则会造成不可预计的后果