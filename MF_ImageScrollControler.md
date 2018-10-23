### MF_ImageScrollControler
## 父级：[MF_ImageScroller](https://github.com/shinku/Monkey.TS/wiki/MF_ImageScroller)
##构造函数

`constructor(_boxnametag:any,width:number,height:number,useFc:Boolean=true,rate=1) {}`

参照父级参数介绍

`useFc:Boolean 是否开启手势，默认为开启`

**方法**

`addLayer(img,x,y)`

方法介绍：在原有图片上传上增加覆盖物图层

参数介绍：

img：img对象或者新建 Image

x：覆盖物x坐标（left）

y：覆盖物y坐标（top）



`addMask(img,x,y)`

方法介绍：增加遮罩

参数介绍：

img：img对象或者新建 Image

x：覆盖物x坐标（left）

y：覆盖物y坐标（top）



`addBackGround(img,x,y)`

方法介绍：增加背景

参数介绍：

img：img对象或者新建 Image

x：覆盖物x坐标（left）

y：覆盖物y坐标（top）


`CanvasFilleStyle set方法`

`'cover'/'normal'`

cover ：图片做裁剪，已达到布满容器的效果

normal:完整地显示图片，容器边缘会出现黑边

**事件**

fileload事件：

资源加载完成后发布，在addEventListener中注册侦听

drawcomplete事件

画布完成绘制之后事件发布，在addEventListener中注册侦听

**模块功能介绍：**

MF_ImageScrollControler直接集成了手势，实现图片上传，缩放，旋转的功能。


**sample：**

`var img=new MF_ImageScrollControler(document.getElementById('uploader'),750,600);`

`img.addEventListener("fileloaded",function(e){`

	`console.log(e);`

	`alert('fileloaded');`

`})`

`img.CanvasFilleStyle='cover';`

`//MF_ImageScrollControler 发布 fileload事件，侦听后调用`

`var logo=new Image();`

`logo.src='http://www.lorealparis-mediacenter.com/Content/Front/loreal/images/logo_1.jpg';`

`img.addLayer(logo,200,0);//增加图片覆盖物`

`$("#submit").bind("click",function(){ `

	`img.load(); `

`});`
`//点击submit按钮是资源开始加载`

`$("#getImg").bind("click",function(){`

	`document.getElementById("imgplace").src=img.pngData; `

`})`
