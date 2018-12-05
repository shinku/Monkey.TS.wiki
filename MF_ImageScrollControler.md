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

`hitTest(x,y) 返回canvasLayerOption 对象`

参数介绍：

x：x坐标

y:y坐标

功能介绍：该功能是用于检测碰撞。

当画布上通过addLayer方法添加了很多图像元素的时候，通过该方法可以找到特定坐标点位置的元素。

然后做下一步的操作。


`setLayerToTheTop(layer:canvasLayerOption)`

将某个元素的layer对象置顶。可结合hitTest(x,y) 方法获取对象，并将元素置顶。

注意：MF_ImageScrollControler 对象本身集成了用户点击操作。对用户上传的单张照片进行重传和替换。

addLayer 方法用于在该照片的层级之上不断添加新的层级。如需要实现画布上layer元素的拖拽，建议禁用掉MF_ImageScrollControler本身鼠标交互功能useFc=false;
代码如下：
`all.imgs=new MF_ImageScrollControler(document.getElementById('TEST'),750,600,false,3);`

**sample：**

`
document.getElementById('TEST').addEventListener('click',function(e){

        var x=e.offsetX;

        var y=e.offsetY;

        var obj=all.imgs.hitTest(x,y);
        if(obj)
        {
            
            all.imgs.setLayerToTheTop(obj);//选中元素置顶
            obj._rotation+=1;//选中元素旋转角度+1
            obj._scale+=0.1;//选中元素缩放+0.1
            all.imgs.update();//调用update方法，实现界面更新
        }

    });`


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
