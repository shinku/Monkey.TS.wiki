### MF_ImageScroller
## 父类：MF_EVENT.EventDispatcher
## 构造函数：
` constructor(parenttagname:any,width:number,height:number) {
}`
# 参数介绍：

parenttagname://父级 id 或 父级 div dom对象；

width：//图片上传区域宽度

height：//图片上传区域高度

## 其他方法：
x
`set/get`
设置canvas内画的图片的x坐标值

y
`set/get`
设置canvas内画的图片的y坐标值

scale
`set/get`
设置canvas内画的图片的缩放值

rotation
`set/get`
设置canvas 内画的图片的旋转角度

load()

开始加载本地图像

pngData
`get`
获取图片的png 格式base64内容

JpgData
`get`
获取图片的jpg 格式base64内容